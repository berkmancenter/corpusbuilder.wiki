# CorpusBuilder

This document describes the architecture of the CorpusBuilder. It's meant to be an overview of how its different pieces work together from the technical stand-point.

The project's [README](https://github.com/berkmancenter/corpusbuilder/blob/master/README.md) contains some initial system level info on what it has been built with. There's an additional [Rolling Out](https://github.com/berkmancenter/corpusbuilder/wiki/Rolling-out) wiki page describing some steps needed for the rollout.

## Overview

The system constitutes a versioned transcriptions database of document scans. It's main goal is to provide a UI for post-correction of the text coming from different "backend" OCR engines. At the moment it supports the following backends:

* [Tesseract](https://github.com/tesseract-ocr/tesseract)
* [Kraken](https://github.com/mittagessen/kraken)

CorpusBuilder can't be used as a standalone app. It's meant to be used with an existing websites / application. The UI it provides comes as a JavaScript library, providing functions for injecting it into the website.

The user interface communicates with the CorpusBuilder's API via different end-points using JSON as the data format.

## The OCR pipeline

Recognizing texts through backend OCR tools is only one of the steps in the document creation process. Usually there's a need for some image preprocessing work. The work queue is being ran in the background. The process has a couple of stages — scans need to be preprocessed first. Backends respond with the hOCR structured data. Parsing of the data to be persisted is  its another step.

The general skeleton of the pipeline comes as an abstract `Pipeline` class ([app/models/pipeline.rb](https://github.com/berkmancenter/corpusbuilder/blob/master/app/models/pipeline.rb)). The only implementation that's in use as of now is the `Pipeline::Local` ([app/models/pipeline/local.rb](https://github.com/berkmancenter/corpusbuilder/blob/master/app/models/pipeline/local.rb)).

The pipeline acts as a state machine with the following states:

```ruby
[ :initial, :processing, :error, :success ]
```

When a new document is created, it's in the *initial* state (documents also follow a state machine for the set: `[ :initial, :processing, :error, :ready ]`). The system at this point has the images uploaded for the document and its metadata (title etc). The document also gets its pipeline initialized. This pipeline is then repeatedly being acted upon via a background job which calls `#forward!` each time it's being invoked. Those jobs only work on one pipeline state at a time — ensuring that parallel documents can be worked on at the same time (interleaving their pipeline stages in time).

## Versioned Database

One of the most important aspects of what CorpusBuilder gives to its user, is the **versioned** nature of the data it stores. It follows the way of work of the `git` version control system. CorpusBuilder has notions of branches, revisions, commits, revision-diffs and branch merges (along with merge conflicts and conflicts resolution). Those follow their `git` counterparts: branches are lightweight *pointers* to revisions. The changes within the system aren't stored as diff-patches like it is in `git` — it's a subtlety no user should be concerned with though.

### Surfaces, Lines and Graphemes
Let's have a bird-eye view look at the data-model in CorpusBuilder. The smallest information bit stored at the `PostgreSQL` table's row level is a `Grapheme`. These are used to model the Unicode [code-points](https://en.wikipedia.org/wiki/Code_point) along with the information about their spatial and logical ordering within a block of text they are contained in.

As an example: let's consider the word "dog". Having it come from the OCR'ed document, we'd not only get an information about the distinct three letters that comprise the word. We'd also get their spatial positioning on the page. Now knowing how the [Unicode bidirectional algorithm](https://www.w3.org/International/articles/inline-bidi-markup/uba-basics) works, we can notice that the text "الكلب" along with its spatial positioning values bring in one additional type of an information: the logical positioning. Arabic text is usually presented in the right-to-left order and this simple rule gets very complex in the presence of other script-characters in the sentence. The ordering of Unicode code-points coming from the OCR backend gives an an information on how to correctly reconstruct the data as a proper text no matter the processing we might decide to apply.

This is exactly what the `graphemes` table in the database models. The `Grapheme`  Ruby class in CorpusBuilder is an abstraction over that table's row - in a typical for a `Ruby On Rails` application manner.

We found it useful to group the individual line-level graphemes together. The database includes the `zones` table with the `Zone` class on the app's code side. We sometimes refer to those as "lines". The purpose of those is very straight forward — grouping graphemes together in a `1-*` manner via the `zone_id` foreign key on `graphemes`. The `zones` table introduces its own order with the use of the `position_weight` column. This made the abstraction very flexible, allowing for further work on e.g. layout analysis and improvements.

The yet-more-general grouping for graphemes is a "surface". It's modeled with the `surfaces` database table which is abstracted by the `Surface` class / model. It models individual document pages and groups lines together. It also holds an information about the scanned image given page was constructed from.

### Models

The following sections give an overview of the main models / tables used in CorpusBuilder. (this list isn't extensive)

#### App

Since CorpusBuilder is meant to be used as a service, it has a built in support for serving more than one app at a time. In order for the integrating app to host its UI, it needs to be added first to CorpusBuilder's database. Each app in CorpusBuilder has its own *token* and the *secret* used for authenticating calls. More on the subject in the "README" and the "Rolling Out" wiki page.

#### Document

It's the root abstraction over the scanned document to be OCR'ed and transcribed.

| Model | Relation | Model |
|:--|:--|:--|
| Document | has one | Pipeline |
| Document | has many | Branch |
| Document | has many | Surface (abstraction over the page) |
| Document | has many | Image |
| Document | belongs to | App |

#### Surface

Provides an abstraction over the "page". Contains  many lines (Zone). The API uses it to serve info about the background images and for joining with revisions and graphemes in the data retrieval.

| Model | Relation | Model |
|:--|:--|:--|
| Surface | belongs to | Document |
| Surface | belongs to | Image |
| Surface | has many | Zone (abstraction over the line) |
| Surface | has many | Grapheme |

#### Branch

Models a `git` branch as a named, lightweight "pointer" at the revision. Each document initially has just one branch: "main". Each branch technically points at two revisions at a time:

* the "official" one
* the "working" one

The working revision is being used whenever a user enters an "Edit" mode and provides changes without committing them. This mechanism mimics the notion of the "working tree" in `git`. The procedure of a "commit" creates a new "working" revision that looks the same as current "working" — and then it makes the "old working" into branch's "official".

The "working" revision always has the "official" as its parent.

| Model | Relation | Model |
|:--|:--|:--|
| Branch | belongs to | Revision |
| Branch | belongs to | "Working" Revision |
| Branch | belongs to | Editor (that's a user) |

#### Revision

Scopes a huge number of graphemes. Each revision gets its own "partition table" that stores ids of graphemes it contains. The actual PostgreSQL "partition tables" mechanism was found not to be needed, so there's no "master" table unifying revision "partition tables". The name at this point only coincides with that feature of PostgreSQL.

The reason for each revision having its own table is because of the performance considerations. There's a huge number (typically) of graphemes and the performance of linking them with revisions (along with updating the index) was otherwise hindered.

The above architecture loosely models the graph of data nodes (with graphemes and revisions being nodes). The removal of graphemes can't be physically done in the database (because there might be other revisions still pointing at it). Hence the need for simple "unlinking" of the grapheme from the revision. The space considerations bring in the need to share the grapheme nodes by many revisions. One grapheme can be linked with many revisions (usually is). Imagine a word that has been correctly recognized by the OCR — we want those graphemes to be linked with all the revisions. The partition tables allow this kind of lightweight graph-like linking between graphemes and revisions.

| Model | Relation | Model |
|:--|:--|:--|
| Revision | belongs to | "Parent" Revision (if not root) |
| Revision | belongs to | Document |
| Revision | has many | Branch (usually zero or just one but technically can have many) |
| Revision | has and belongs to many | Grapheme |
| Revision | has and belongs to many | Annotation |

#### Grapheme

The smallest unit of information within the graph of versioned document. Holds the Unicode code-point and its spatial position within the page (spatially scoped by Surface dimensions). It also contains the "position weight" — a floating point (of exact precision) providing the correct ordering given the bidi algorithm. There are action service objects responsible for grapheme persistence. Upon user edits, they make sure to keep those weights in-tact. The OCR backends usually provide the certainty level for each grapheme — they are stored in this model / table and later shown in the UI as confidence heat-map.

| Model | Relation | Model |
|:--|:--|:--|
| Grapheme | belongs to | Zone |
| Grapheme | has and belongs to many | Revision |

#### Annotation

Provides means of attaching user-provided meta-data. Annotations specify the spatial area as their target. The graphemes they point to can be indirectly inferred by finding spatial overlaps with grapheme's areas. The table and the model has been designed to accept rich-up-to-json-specification data. In the simplest case, the annotation payload contains just text. The spatial targeting supports multiple areas for a single annotation.

| Model | Relation | Model |
|:--|:--|:--|
| Annotation | has and belongs to many | Revision |
| Annotation | belongs to | Editor |

#### CorrectionLog

The audit-like model / table used to speed up the actions of branch diffing and branch merging. It stems from the observation that in the vast majority of cases, most graphemes are the same for any pair of revisions in a document. The correction log helps to bring the number of comparisons within the PostgreSQL queries down, making those queries orders of magnitude (literally) faster.

| Model | Relation | Model |
|:--|:--|:--|
| CorrectionLog | belongs to | Grapheme |
| CorrectionLog | belongs to | Revision |
| CorrectionLog | belongs to | Editor |

### The actions on data

The app's codebase follows the Service Objects pattern. The API end-points use those service objects for both data persistance as well as querying.

Service Objects in CorpusBuilder are built around the abstract class `Action::Base` ([here](https://github.com/berkmancenter/corpusbuilder/blob/master/lib/action/base.rb)). They provide an easy process-encapsulation within the "class represents a process" paradigm.

Different action aspects are organized under the `app/actions` directory and follow the naming convention going after model's names. As an example: `Branches::Merge` defined in [app/actions/branches/merge.rb](https://github.com/berkmancenter/corpusbuilder/blob/master/app/actions/branches/merge.rb) implements the most complex process in the whole CorpusBuilder's codebase — of merging one branch into another.

Those actions are easily testable — the `spec/` directory contains the testing suite for the whole application.

## The correction UI

The UI is built with React and the Rails assets pipeline compiles it into a JavaScript bundle. This bundle, when loaded exposes helper functions for initializing there UI in a given DOM node.