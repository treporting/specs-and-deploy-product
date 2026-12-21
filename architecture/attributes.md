# Attributes of the model

This is the contract of the information model, ARC_21: the common language of converter, storage
and reporter over the interfaces ARC_12, ARC_13 and ARC_18.

Every attribute of the model, type by type: what it means, where it comes from, whether it has an
intermediate (`I`) or a mapped (`M`) value, how it is carried down the trace, and which system
requirements use it. The names are those of the gel schema of the model and of the YAML
([formats.md](https://github.com/treporting/specs-and-deploy-process/blob/main/formats.md)). The terms are those of
[definitions.md](https://github.com/treporting/specs-and-deploy-process/blob/main/definitions.md).
It is written for whoever builds the converter, the storage or the reporter, and for whoever maps
the data of a customer to the model.

The prototype is the reference: what is not changed on purpose is taken over as it is. Every
entry says how it stands to the prototype - `same`, `renamed`, `changed` or `new` - and why where
it differs; the deviations are listed at the end.

Where it comes from:

- **author** - written in the source system, in our YAML by the author
- **context** - where the object lies, given by the extractor
- **derived** - made by the import, never written in the source system

The prefixes:

- no prefix - the **original**, as the source system writes it; never changed
- `M` - the **mapped** value: unified, translated or adapted to the model by the configuration of
  the customer. Where the original is empty, it is the mapped value of the parent - priority,
  safety, platform and launch are often set on a parent only
- `I` - an **intermediate** form, only where the original cannot be processed as it is and has to
  be transformed first. Only the status has one
- `C` - a **computed** value, made by the reporter from other objects, where one is needed: the
  compliance state of a clause, `cstatus`

## All types

Every type but Head has the four attributes of creation and modification. The objects in a
document - Requirement, Test, Testresult, Code, Hazard, Normative - have `module_prefix` as well.

### module_prefix

| | |
|---|---|
| Meaning | an abbreviation for the path and name of the document an object stands in, unique within its RProject or LProject; together with `object_id` it forms the id, and links use it |
| Where | on the objects in a document; on the document itself (Artifact) as well |
| Comes from | context (the module) |
| See | object_id and module_prefix under Requirement |
| Prototype | changed - on every object in a document; in the prototype not on every one |

### category

| | |
|---|---|
| Meaning | the kind of an object or a document; which values it takes depends on the type |
| Comes from | author or context, as the prototype sets it |
| Prototype | same - though it looks inconsistent, it is kept as it is |

Overview per type, as the prototype sets it; the terms are those of definitions.md - Document, Tests, Hazard and measure, Normative, Project, Baseline:

| Type | category |
|---|---|
| Requirement, Test, Testresult, Code | empty on the object - the document it stands in has the category |
| Artifact - a document | `Requirement`, `Testspecification`, `Testprocedure`, `Testreport` - from the level of its objects |
| Hazard | `Hazard` |
| Normative | `Normative` |
| Component | `rproject`, `lproject`, `component`, `unit` |
| Baseline | `release`, `library` |

### created_at, created_by, modified_at, modified_by

| | |
|---|---|
| Meaning | when and by whom an object was created in its source system, and when and by whom it was last modified there |
| Value | a time with its zone; the name of a person as the source system gives it |
| Comes from | the source system, as it records it - DOORS, for instance, keeps *Created On*, *Created By*, *Last Modified On*, *Last Modified By*; for a file in GITHUB the commit gives them |
| Note | not the time of the import: that is in the import record. The names are personal data, kept only for the purposes set (UN_QUALITIES_14, SYS_44) |
| Used by | REG_FDADI_1, data attributable to whom it comes from; SYS_16, what changed between two baselines |
| Prototype | new - REG_FDADI_1: data attributable to whom it comes from |

### approved_at, approved_by

| | |
|---|---|
| Meaning | when and by whom a work product was approved - a requirement, a test, a document, a piece of code; empty while it is not approved |
| Value | a time with its zone; the name of a person as the source system gives it |
| Comes from | the source system, where it records the approval; for a file in GITHUB the commit that set `status` to approved - its committer and its time |
| Note | apart from `modified_at` and `modified_by`: a later change of a remark moves those, not the approval. A review came first where a completed result with verdict `passed` of the work product stands before `approved_at` |
| Used by | SYS_74; UN_ANSWERS_22, who approved what, and whether a review came first |
| Prototype | new |

### Mapping: a value the mapping has no entry for

| | |
|---|---|
| Meaning | an `m` attribute holds its original mapped to the values of treporting, by the configuration of the customer |
| Rule | an original the mapping has no entry for leaves the `m` attribute `""`, the original kept beside it - never a default, never the value of a parent; a parent's value only where the original is empty (`mplatform_launch`, `mpriority`) |
| Reading | original set and `m` empty: it could not be mapped; both empty: the value is empty |
| Where | `mstatus` of Requirement, Testresult, Hazard and measure, Normative; `mverification_method`, `mplatform_launch` of a Requirement; `mpriority` of a test case; `msafety`, `mfunction` of a Hazard |
| Not | derived values, with no original to map: `mstatus` of Code, `mfeature`, `mfunction`, `msafety` of a test, `cstatus` |
| Example | a test result `status = "blocked"` gives `mstatus = ""`, never `passed`, the only value that counts as reached (SYS_47) |
| Prototype | changed - the prototype maps a state it has no entry for to a default, `open` |

## Requirement

### platform_launch

| | |
|---|---|
| Meaning | the platforms a requirement holds for, and per platform the launches it is planned for |
| Value | one line per platform, its launches after `=` separated by commas, each launch its number and its type: `platform-1 = 1_type1, 2_type1, 2_type2`, next line `platform-2 = 1_type1, 2_type1, 2_type2`; spaces around `=` and after a comma are allowed |
| Comes from | author |
| Variants | `mplatform_launch` - mapped, or where the original is empty the union of the `mplatform_launch` of the parents |
| Carried down | yes. A requirement with several parents carries the **union** of their platforms and launches - it holds wherever any of them holds (unlike the safety class, where the highest is carried) |
| Used by | SYS_9 filter over the whole trace; SYS_11 carrying down. The selection of a release offers the launches that release has |
| Prototype | same - the prototype writes the value taken from the parents into `mplatform_launch` |

### status

| | |
|---|---|
| Meaning | the state of an object in its source system - in review, released, open |
| Example | `status = "status_platform-1 = in Review_Vendor` / `status_platform-2 = open"` |
| Variants | `istatus` - the intermediate form: `platform-1 = in Review` / `platform-2 = open`; `mstatus` - mapped: `review` when the filter selects platform-1. Where `mstatus` is not stored, it is made for the filter set |
| Note | the only attribute with an intermediate form |
| Prototype | same |

### object_id and module_prefix

| | |
|---|---|
| Meaning | `object_id` is the number of an object within its module - a document, kept as folder and name; it is unique only within that module. `module_prefix` is an abbreviation that makes the module unique within its RProject or LProject |
| Example | the LProjects converter-trace, reporter-trace and viewer-trace each hold a document *SoftwareRequirements* with the prefix `SR`; its requirements are numbered within it. A link to one of them is written with the prefix: `target_ids = SR_12` |
| Comes from | context (the module), the author (the number) |
| Prototype | same |

### changes

| | |
|---|---|
| Meaning | the names of the attributes that changed against the previous version of the object |
| Use | to show the difference between two versions efficiently - SYS_16 |
| Comes from | derived, by comparing with the previous version |
| Prototype | same |

### verification_method

| | |
|---|---|
| Meaning | how a requirement is verified, after ISO/IEC/IEEE 29148 |
| Value | a list of one or more of `inspection`, `analysis`, `demonstration`, `test` - after ISO/IEC/IEEE 29148 - and `review`, our own: verified by the review against the criteria of its level |
| Where | on every requirement, on every level |
| Used by | SYS_73, SYS_76 |
| Comes from | author |
| Variants | `mverification_method` mapped - the converter maps the values of a customer to those of 29148: *review* to `inspection`, *design* to `analysis`. A customer may keep it in an attribute called coverage, which is a different thing here: the converter has to take care |
| Prototype | renamed - from `coverage`, which had two meanings; values after ISO/IEC/IEEE 29148 |

### coverage

| | |
|---|---|
| Meaning | how far the code is covered by tests: the code coverage level, such as `function` or `statement` coverage |
| Comes from | derived, from the coverage reports of the test runs - never written by an author |
| Used by | the chain of maturity: one step per code coverage level of source and object code |
| Prototype | changed - the code coverage level now; the prototype kept the verification method in it |

### signal_ids, parameter_ids, issue_ids

| | |
|---|---|
| Meaning | the original ends of links to signals, parameters and issues, as the source system writes them |
| Note | for treporting itself, `issue_ids` would hold the link to the tickets - where it cannot be derived the other way round |
| Prototype | same |

## Test: test case and test procedure

`Test` holds every attribute and link a test case and a test procedure share; `Testcase` and
`Testprocedure` are the two types of it. The kind in the key of the level and the type say the
same: `tc` a `Testcase`, `tp` a `Testprocedure`. A test case is the unit a verdict belongs to; a
test procedure carries test cases out, a script being an automated one. A result reaches its test
case directly where a person carries the case out, through its test procedure where it runs
automated (traceability.md of specs-and-deploy-process, section Tests).

### level

| | |
|---|---|
| Meaning | the key of the level, of two parts: the requirement level it verifies and the kind - `tc` a test case, `tp` a test procedure: `r5tc`, `r5tp` |
| Our test levels | MT `r7tc`, SwIT `r6tc`, SwVal `r5tc` and `r5tp`, SysIT `r3tc`, SysQT `r2tc`, Val `r1tc` |
| Comes from | context - for a test in code, the place of its file |
| Prototype | same |

### object_key

| | |
|---|---|
| Meaning | the id of the test case in its source system |
| For a test in code | the package and the name of the test function - a test file is the test procedure, a test function with `@verifies` the test case |
| Prototype | same |

### stream

| | |
|---|---|
| Meaning | the variant the test is run in - a hardware, a mode of operation (see definitions.md) |
| Comes from | author |
| Used by | SYS_9, filter |
| Prototype | same |

### mfeature, mfunction, msafety

| | |
|---|---|
| Meaning | the feature, function and safety class of the requirement the test case verifies |
| Comes from | derived - always from the requirement; a test case has none of its own, so there is no original, and neither has a test result |
| Prototype | same |

### priority

| | |
|---|---|
| Meaning | the priority of a test case - a test manager may prioritize test cases of their own |
| Comes from | author, often empty |
| Variants | `mpriority` - the mapped own priority, or where it is empty the priority of the requirement it verifies |
| Prototype | same |

### component

| | |
|---|---|
| Meaning | the component a test case belongs to - for the tests per component: the unit tests and the integration tests of a component |
| Comes from | derived - from the requirement the test case verifies; it also places the file of the test beside its unit or under its component. Empty for the tests of a subsystem and of the system |
| Note | the name stays `component`, though derived |
| Prototype | same |

### category, unit

| | |
|---|---|
| Original | empty - a test case carries neither |
| Prototype | same |

### status, source_ids, target_ids

| | |
|---|---|
| Meaning | as for a requirement; the status of a test procedure is its change, as that of code (status under Code) |
| Prototype | same; for the change of a test procedure as under Code |

### digest

| | |
|---|---|
| Meaning | a hash of the text of a test procedure, for its change against the last revision; a test procedure is code |
| Comes from | derived, by the import |
| Note | empty for a test case, and where nothing compares |
| Prototype | same |

### Links

| | |
|---|---|
| Meaning | `testFor` from a test to the requirements it verifies, `testedBy` back; `implements` from a test procedure to the test cases it carries out, `implementedBy` back - only this link keeps which result belongs to which case, where one procedure carries several; `resultOf` to the results of a test; `assignedTo` to a component |
| Prototype | same |

## Testresult

A test result is one run of a test - of a test case carried out by hand, or of a test procedure
that carries test cases out: its verdict, in a stream.

### level, stream, category

| | |
|---|---|
| Meaning | `level` the key `r<n>tr` - a result of a test case of level r<n>; `stream` the variant the run took place in; `category` empty |
| Prototype | same |

### status

| | |
|---|---|
| Meaning | the verdict of the run |
| Comes from | the source system as it writes it - for a test in Go, `pass`, `fail` or `skip` of `go test -json` |
| Variants | `mstatus` - mapped: `passed`, `failed`, `skipped`; only `passed` counts as reached in the maturity (SYS_47) |
| Prototype | same |

### mfeature, mfunction, msafety, mpriority

| | |
|---|---|
| Meaning | the feature, function, safety class and priority of the test case the result came out of |
| Comes from | derived - always from the test case; a result has none of its own, so there is no original |
| Prototype | same |

### component

| | |
|---|---|
| Meaning | the component of the test case the result came out of, for the tests per component |
| Comes from | derived, from the test case |
| Prototype | new - a test result has no component in the prototype |

### Links

| | |
|---|---|
| Meaning | `resultFor` to the test the result came out of |
| Prototype | same |

## Code

Source code and object code, one type told apart by the level. One function of a source file is
one object, the file is its module. Code is not a requirement: it implements one, and it is not
reviewed and approved the way a requirement is.

### level

| | |
|---|---|
| Meaning | the key of the level: `sc1`, `sc2`, ... for source code, `oc1`, `oc2`, ... for object code, one per code coverage level (see coverage under Requirement) |
| Comes from | context |
| Prototype | same |

### object_key, object_text

| | |
|---|---|
| Meaning | `object_key` the function in its module, with the module prefix; `object_text` its name |
| Comes from | context - the extractor reads them from the file |
| Prototype | same |

### status

| | |
|---|---|
| Original | empty - code has no status of its own |
| Meaning | the change of a function, always against its last revision: `new` the first time it is in its file, or back in its file after it was deleted, as a new revision; `changed` where it differs from its last revision; `unchanged` where it equals it. Deleted is a function removed from its file |
| Variants | `mstatus` - derived: `new`, `changed` or `unchanged` |
| Prototype | same |

### digest

| | |
|---|---|
| Meaning | a hash of the text of the code, for its change against the last revision |
| Comes from | derived, by the import |
| Prototype | same |

### coverage

| | |
|---|---|
| Meaning | how far the tests cover this piece of code at its level: at a level of function coverage (`sc1`, `oc1`) `called` or `not called`, at a level of statement coverage (`oc2`) the statements the tests run of all, such as `7/15`. What a requirement reaches, its `coverage`, is read off the code that implements it |
| Comes from | derived, from the coverage reports of the test runs, such as the object code report of a baseline |
| Prototype | new - the prototype keeps no coverage of code |

### mfeature, mfunction, msafety, mpriority, mplatform_launch

| | |
|---|---|
| Meaning | what the requirements it implements carry, all of them together: feature and function added, priority and safety the higher one, launched wherever any of them is |
| Comes from | derived - always from the requirements; code has none of its own, so the originals stay empty |
| Prototype | same |

### component

| | |
|---|---|
| Meaning | the component of the requirements it implements |
| Comes from | derived |
| Prototype | same |

### Links

| | |
|---|---|
| Meaning | `implements` from code to the requirements it implements, `implementedBy` back |
| Prototype | same |

## Hazard

A hazard (h1) and the measure that controls it (h2) are objects of the same type, `Hazard`, told
apart by their level. A threat and its control follow the same shape.

### level

| | |
|---|---|
| Meaning | `h1` a hazard, `h2` a measure that controls one |
| Prototype | same |

### safety

| | |
|---|---|
| Meaning | the safety class |
| h1 | the original - the result of the hazard analysis, set by its author; `msafety` mapped from it |
| h2 | `msafety` only - always the class of its hazard; no original |
| Note | the safety class starts here and is carried down to the requirements and tests |
| Prototype | same |

### mfeature, mpriority, mplatform_launch

| | |
|---|---|
| Meaning | the feature, priority, platforms and launches a hazard or a measure answers for |
| Comes from | derived, upwards: a measure from the requirements it controls, a hazard from its measures; no original |
| Prototype | same |

### status

| | |
|---|---|
| Meaning | the state of the hazard or measure in its log - open, controlled, closed |
| Comes from | author - its own state, not derived from below |
| Variants | `mstatus` - mapped from the original |
| Prototype | same |

### function

| | |
|---|---|
| Meaning | the function a hazard belongs to |
| Comes from | author |
| Variants | `mfunction` - mapped from it |
| Prototype | same |

### Links

| | |
|---|---|
| Meaning | `parentOf` from a hazard to its measures; `controls` from a measure to the system requirements (r2) it asks for |
| Prototype | same |

## Normative

A clause of a standard or a law (n1). The module is the standard, the object the clause.

### level, category

| | |
|---|---|
| Meaning | `level` is `n1`; `category` is `Normative` |
| Prototype | same |

### module_id, object_key, object_text

| | |
|---|---|
| Meaning | the standard the clause belongs to - shown as *standard*; the key of the clause; its text |
| For our own data | one YAML file per standard, so that the module is the standard |
| Prototype | same |

### status

| | |
|---|---|
| Meaning | the state of the clause in its source system - applicable, tailored |
| Comes from | author - its own, not derived from the requirements that address it |
| Variants | `mstatus` - mapped from the original; `cstatus` - computed by the reporter where needed: open, addressed or verified, from the requirements that address the clause and their results |
| Prototype | same for the original and `mstatus`; `cstatus` new - the prototype does not compute it |

### applies_to, not_realized

| | |
|---|---|
| Meaning | `applies_to` the domain a clause applies to; `not_realized` why treporting does not realize it, where it does not |
| Prototype | new - for the regulatory requirements of treporting itself |

### Links

| | |
|---|---|
| Meaning | `addressedBy` from a clause to the requirements of any level that address it |
| Prototype | same |

## ReviewCriteria, ReviewResult

The review of a work product - a requirement, a test, a document or a piece of code - against the
criteria of its level, kept like a test case and its result.

| | |
|---|---|
| ReviewCriteria (RC) | the criteria of a level: `object_key`, `object_text`, `level` - after ISO/IEC/IEEE 29148 for a requirement: necessary, unambiguous, complete, consistent, verifiable, feasible, traceable; those of its level for a test, e.g. r3tc; those of the level `document` for a document |
| ReviewResult (RR) | one review of one work product: `object_key`, `level`, `revision` the revision reviewed, per criterion `passed` or `failed`, `verdict`, `status` open or completed, `created_by` the reviewer, `created_at`, `completed_at` the decision, `criteria_revision` |
| Links | `reviewOf` from a result to the work product it reviewed - a Requirement or a Test by its key and version, an Artifact by its path and revision, a Code by its key and revision; `resultOf` from the criteria to the results |
| Change since the review before | computed by the reporter where needed: the change between the `revision` of a result and that of the result before it of the same work product |
| Note | apart from the types of the tests, though of the same shape: easier to understand, and tests and reviews keep tables and indexes of their own |
| Comes from | the reviews as they are kept - in one format or another, e.g. a YAML review result or a spreadsheet - read by an extractor |
| Used by | SYS_74, SYS_75 |

## Project, System, Baseline, Artifact, Component, DataSet

The types of the structure: projects, the systems they keep their work in, baselines, documents,
the architecture and the data sets. They are no objects in a document, and have `name` and `text` instead of
`object_key` and `object_text`.

| Type | Attributes | category | Links | Prototype |
|---|---|---|---|---|
| Project | name, text, status, mstatus | `rproject`, `lproject` | `parentOf`, `childOf` - the project tree; `storedAt` a system; `consistOf` baselines | same |
| System | name, text, status, mstatus | `DOORS`, `GITHUB`, `SVN`, `DMS`, `JFROG`, ... | `assignedTo` a project; `consistOf` documents | same |
| Baseline | name, level, text, start_at, end_at, status, mstatus | `release`, `library` | `parentOf`, `childOf`; `assignedTo` a project; `consistOf` documents | same |
| Artifact - a document | system, module_id, revision, name, level, stream, platform, module_path, module_prefix, status, mstatus | the kind of document | - | renamed - `prefix` to `module_prefix`, the same thing |
| Component | name, level, stream, text, status, mstatus | `rproject`, `lproject`, `component`, `unit` | `assignedFrom` the requirements allocated to it; `parentOf`, `childOf` - the design tree | same |
| DataSet - the data of one system for one baseline | revision, build, state, count_source, count_read, count_refused, count_stored, count_missing, count_unplaced, count_dropped | - | `assignedTo` a system and a baseline, a library or a release | new |

A data set is the data of one system for one baseline - a library or a release, whichever the system
is delivered by: GITHUB treporting/trace at the library P0511.0, GITHUB
treporting/specs-and-deploy-product at the release P0511. One import builds it (ARC_74) and keeps
its import record in it (ARCD_341): `revision` the state of the system the baseline names, e.g. the
commit of its tag; `build` the build of the storage that imported it; the four counts - in the
source system, read, refused, stored -, `count_source` empty where the source system has no count of
its own, `count_stored` one per kind: requirements, hazards and measures, links, test cases, test
procedures, test results, code; what was read and not stored - `count_missing` the ids that name
nothing read, a link whose other end is missing, `count_unplaced` the test procedures and verdicts
with nothing to hang on, `count_dropped` per prefix the objects of a level the head does not name;
and `state`, complete, incomplete where the counts differ, or unverified where there is no count of
the source system. A view over a release answers from several data sets, one per system and
baseline, and names each.

A system is file-based or attribute-based (see the system architecture); that follows from its
category, by the configuration, and needs no attribute of its own.

The LProject of a subsystem carries, in the data, the name the requirements of the architecture
give it in `component`, e.g. `trace/reporter`, so that its software requirements are found under
the subsystem whose requirements they realize.

## Head

The columns of the trace of one rproject, in their order: the head of
[user-needs.md](../requirements/user-needs.md), section Terms. The head is the same for every release of the rproject, so two
releases can be compared. It is set with the configuration ([configuration.schema.json](schemas/configuration.schema.json)), not read from the repositories, and
the reporter hands it with the configuration. It is no object of a source system, so it has none
of the four attributes of creation and modification.

| Attribute | Meaning | Comes from |
|---|---|---|
| organization, project | the rproject the head is valid for | configuration |
| at | the place of the column in the head, counted from 0 | configuration |
| key | the key of the level, such as `r5`, `r5tc`, `sc1`: the place of the column in the V | configuration |
| name | what the project calls the column, such as `SWE.4 TC` | configuration |
| prefix | the abbreviation of the work product at this level, such as `LH`, or several where the level holds objects of several, such as `ARC`, `ARCR` and `ARCD` of r3; empty where there is none | configuration |
| views | the views the column stands in: `sys`, `swe`, `risk` or `norm`, or several, such as `sys,swe` | configuration; left out, the view of its key |
| verification_method | `false` where the requirements of the column are not verified, and then none of them misses a test; `true` otherwise | configuration |
| kind | what the column holds: `requirement`, `implementation`, `testcase`, `testprocedure`, `testresult`, `hazard` or `normative` | derived from the key, never stored |
| verifies | the requirement column a test column verifies: `r3tc` verifies `r3` | derived from the key, never stored |

Prototype: same - the type `Header`.

## Deviations from the prototype

| What | How | Why |
|---|---|---|
| `verification_method` | renamed from `coverage` | `coverage` had two meanings; ISO/IEC/IEEE 29148 |
| `coverage` | changed: the code coverage level | as above |
| `module_prefix` | changed: on every object in a document | an id is unique only within its document, and links name it |
| `created_at`, `created_by`, `modified_at`, `modified_by` | new, on every type | REG_FDADI_1 |
| `prefix` of a document | renamed to `module_prefix` | the same thing as on its objects |
| ReviewCriteria, ReviewResult, the link `reviewOf` | new | the review of every work product before it is approved |
| `approved_at`, `approved_by` | new, on every work product | who approved what, apart from the last change (SYS_74) |
| `component` of a test result | new, derived from the test case | the tests per component |
| `coverage` of code | new, derived from the coverage reports | the code coverage levels measure each piece of code |
| `cstatus` of a clause | new: computed where needed | the compliance state is computed, not kept |
| `applies_to`, `not_realized` of a clause | new | the regulatory requirements of treporting itself |
| an `m` attribute whose original the mapping has no entry for | changed: `""`, the original beside it, never a default | a default takes an unknown value as known (HAZ_2) |
| DataSet | new | the data set, its revision, the build that imported it and its state on every view (SYS_18, SYS_26) |

## Open

- `treporting = 1_demo` - **The value `all` of platform_launch**: not set yet. The converter
  would resolve it into the platforms, by the configuration of the customer.

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-10-30 | - | #328 | Claude Opus 5.5 and Mathias Fischer, authors; Mathias Fischer, reviewer |
| 2.1.1 | 2026-10-30 | Hazard | #338 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-10-30 | Requirement | #334 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-10-30 | Requirement | #320 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-11-12 | Links to specs-and-deploy, from the repo of its own | specs-and-deploy#640 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-11-13 | specs-and-deploy is named specs-and-deploy-process | specs-and-deploy-process#641 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-11-16 | status of a test result: `skip` is mapped to `skipped` | #15 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-11-17 | Keys without a leading zero | specs-and-deploy-process#679 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-11-18 | created_at, created_by, modified_at, modified_by: the reason UN_SECURITY_6, for the deleted UN_ALL_4 | #21 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-11-21 | Source system, not source | #33 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-11-30 | The key of the user need: UN_QUALITIES_14 | #102 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-12-03 | Test with test case and test procedure; Code; Head; the deviations of the m-attributes and of the generator gone, as the prototype keeps them now | #107 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-12-03 | views of a column set in the configuration, `risk` and `norm` among them | #107 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-12-03 | The LProject of a subsystem named as in `component` | #118 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 15.1.1 | 2026-12-05 | The system GIT becomes GITHUB | #130 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 16.1.1 | 2026-12-06 | The status of code and of a test procedure: its change against the last revision, what new, changed and unchanged mean | #140 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 17.1.1 | 2026-12-06 | Code, status: Prototype `same`; Deviations from the prototype: the row of `mstatus` of code and of a test procedure removed | #142 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 18.1.1 | 2026-12-18 | Head: prefix one abbreviation or several | connector#56 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 19.1.1 | 2026-12-18 | Code: coverage, how far the tests cover a piece of code at its level | #241 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 20.1.1 | 2026-12-20 | Mapping: a value the mapping has no entry for leaves its mapped value empty, the original beside it | #125 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 21.1.1 | 2026-12-21 | DataSet: the data of one system for one baseline, with its import record | #272 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 22.1.1 | 2026-12-21 | ReviewCriteria, ReviewResult for every work product, one result per object, the link `reviewOf`; `approved_at`, `approved_by` | #273 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
