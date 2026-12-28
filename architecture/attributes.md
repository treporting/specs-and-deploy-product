# Attributes of the model

This is the contract of the information model, ARC_21: the common language of converter, storage
and reporter over the interfaces ARC_12, ARC_13 and ARC_18, and of what goes in and out over the
REST API of the reporter, ARC_11.

Every attribute of the model, type by type: what it means, where it comes from, whether it has an
intermediate (`I`) or a mapped (`M`) value, how it is carried down the trace, which system
requirements use it, and whether it is stored and goes in and out over ARC_11. The names are those of the gel schema of the model and of the YAML
([formats.md](https://github.com/treporting/specs-and-deploy-process/blob/main/formats.md)). The terms are those of
[definitions.md](https://github.com/treporting/specs-and-deploy-process/blob/main/definitions.md).
It is written for whoever builds the converter, the storage or the reporter, and for whoever maps
the data of a customer to the model.

Where it comes from:

- **author** - written in the source system, in our YAML by the author
- **context** - where the object lies, given by the extractor
- **derived** - made by the import, never written in the source system

The prefixes:

- no prefix - the **original**, as the source system writes it; never changed
- `M` - the **mapped** value. The configuration of the customer maps the original to the model:
  unified, translated or adapted. An empty original takes the mapped value of its parent. Priority,
  safety, platform and launch are often set on a parent only
- `I` - an **intermediate** form, only where the original cannot be processed as it is and has to
  be transformed first
- `C` - a **computed** value, made by the reporter from other objects, where one is needed: the
  compliance state of a clause, `cstatus`

## Stored, in and out

A table says per attribute where it goes - one for each of Requirement, Test, Testresult, Code,
Hazard and Normative, one for the types of the structure; Head and ReviewCriteria, ReviewResult
say it in their sections:

- **stored** - `yes` where the storage keeps the attribute; `derived, never stored` where it is
  made from others when it is needed
- **in** - the parameter of the REST API ARC_11 ([rest-api-trace.json](rest-api-trace.json)) that
  narrows an answer to a value of the attribute; `-` where none does
- **out** - how the attribute goes out over ARC_11: `yes` under its own name, the name it goes
  out as where that differs, `-` where it does not go out. Not every attribute goes out

**Table parameters** - every input parameter of ARC_11 that names data, and what it names

| Parameter | Names |
|---|---|
| organization | `organization` |
| rproject, lproject | `project`: a Project of category `rproject` or `lproject` |
| release, library, libraries | `release`, `library`: a Baseline of category `release` or `library` |
| level, testcase_level | `level`; `testcase_level` the level of a test |
| platform, launch | `mplatform_launch`: a platform, and a launch of it |
| stream | `stream` |
| function, feature, priority, safety | `mfunction`, `mfeature`, `mpriority`, `msafety` |
| component, unit | on the code only: `component` of the code, `unit` of the requirements it implements |
| status | `mstatus` |
| coverage | `coverage` |
| header | the Head |

`*` in place of a value names every one. Three input parameters name no data: they set the form of
the answer, not the objects it holds.

| Parameter | Values | Sets |
|---|---|---|
| format | `json` | the form of the answer (ARC_36) |
| above | `true`, `false` | whether the levels above each row come along, up to the roots: the same rows, more columns (ARC_34) |
| keys | `true`, `false` | whether a cell holds the keys of its objects with their states, or their count per state: the same objects (ARC_35) |

Two input parameters name data the model has no attribute for, `kind` and `process` (see Open).

What the reporter computes goes out with no attribute of its own: the trace table - per row its
`id`, the `object_key`, `object_title` and `lproject` of its object and, for object code, its `module_id` as `output`, or in a row of a feature `feature`, the
`mfeature` it stands for, and in the summary `row`, the number of rows; per column of the head a
cell, the keys of its objects with their `mstatus` or their count per state -, the states per
library, the maturity per feature and per component, the compliance of a clause, the counts of
objects (`total`, `artifacts`, `baselines`, `levels`); and the state of the reporter itself, GET
/version: `service`, `revision`, `built`, `data`, `counts`.

## All types

Every type but Head has the six attributes of creation, modification and approval. The objects in a
document - Requirement, Test, Testresult, Code, Hazard, Normative - have `module_prefix` as well.

### module_prefix

| | |
|---|---|
| Meaning | an abbreviation for the path and name of the document an object stands in, unique within its RProject or LProject; together with `object_id` it forms the id, and links use it |
| Where | on the objects in a document; on the document itself (Artifact) as well |
| Comes from | context (the module) |
| See | object_id and module_prefix under Requirement |

### category

| | |
|---|---|
| Meaning | the kind of an object or a document; which values it takes depends on the type |
| Comes from | author or context |

Overview per type; the terms are those of definitions.md - Document, Tests, Hazard and measure, Normative, Project, Baseline:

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
| Comes from | the source system, as it records it - which record that is depends on the customer, e.g. DOORS keeps *Created On*, *Created By*, *Last Modified On*, *Last Modified By*, for a file in GITHUB the commit gives them |
| Note | not the time of the import: that is in the import record. The names are personal data, kept only for the purposes set (UN_QUALITIES_14, SYS_44) |
| Used by | REG_FDADI_1, data attributable to whom it comes from; SYS_16, what changed between two baselines |

### approved_at, approved_by

| | |
|---|---|
| Meaning | when and by whom an object was approved; empty while it is not approved |
| Value | a time with its zone; the name of a person as the source system gives it |
| Comes from | the source system, where it records the approval - which record that is depends on the customer, e.g. for a file in GITHUB the commit that set `status` to approved, its committer and its time |
| Note | apart from `modified_at` and `modified_by`: a later change of a remark moves those, not the approval. A review came first where a completed result with verdict `passed` of the work product stands before `approved_at` |
| Used by | SYS_74; UN_ANSWERS_22, who approved what, and whether a review came first |

### object_title

| | |
|---|---|
| Meaning | the title of an object: its own, or the beginning of its text where its source system holds none, e.g. for code the comment above the function |
| Where | Requirement, Test, Testresult, Code, Hazard, Normative, ReviewCriteria, ReviewResult |
| Comes from | context - the extractor writes it |
| Out | the title of a row of the trace table |

### Mapping: a value the mapping has no entry for

| | |
|---|---|
| Meaning | an `m` attribute holds its original mapped to the values of treporting, by the configuration of the customer |
| Rule | an original the mapping has no entry for leaves the `m` attribute `""`, the original kept beside it - never a default, never the value of a parent; a parent's value only where the original is empty (`mplatform_launch`, `mpriority`) |
| Reading | original set and `m` empty: it could not be mapped; both empty: the value is empty |
| Where | `mstatus` of Requirement, Testresult, Hazard and measure, Normative; `mplatform_launch` of a Requirement; `mpriority` of a test case; `msafety`, `mfunction` of a Hazard |
| Not | derived values, with no original to map: `mstatus` of Code, `mfeature`, `mfunction`, `msafety` of a test, `cstatus` |
| Example | a test result `status = "blocked"` gives `mstatus = ""`, never `passed`, the only value that counts as reached (SYS_47) |

## Requirement

A requirement goes out whole over GET /requirements/features, and in the trace table as its key
with its `mstatus` in a cell.

**Table Requirement** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | yes |
| project | yes | rproject, lproject | yes |
| release, library | yes | release, library | yes |
| system, revision, module_prefix, version | yes | - | yes |
| module_id | yes | - | yes |
| object_id | yes | - | yes |
| object_key | yes | - | yes; in a cell and as the key of a row of the trace |
| object_text, object_hid, object_heading | yes | - | yes |
| object_title | yes | - | the title of a row of the trace |
| level | yes | level | yes |
| category | yes | - | yes |
| function, feature, priority, safety | yes | - | yes |
| mfunction, mfeature, mpriority, msafety | yes | function, feature, priority, safety | yes |
| ipriority | yes | - | yes |
| platform_launch | yes | - | yes |
| mplatform_launch | yes | platform, launch | yes |
| status, istatus | yes | - | yes |
| mstatus | yes | status | yes; in a cell of the trace |
| verification_method | yes | - | yes |
| component | yes | - | yes |
| unit | yes | unit, on the code that implements it | yes |
| coverage | yes | coverage | yes |
| changes | yes | - | yes |
| source_ids, target_ids, test_ids, signal_ids, parameter_ids, issue_ids | yes | - | yes |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| is_root | yes | - | - |
| parentOf, childOf, testedBy, implementedBy, assignedTo | yes | - | yes |

### platform_launch

| | |
|---|---|
| Meaning | the platforms a requirement holds for, and per platform the launches it is planned for |
| Value | one line per platform, its launches after `=` separated by commas, each launch its number and its type: `platform-1 = 1_type1, 2_type1, 2_type2`, next line `platform-2 = 1_type1, 2_type1, 2_type2`; spaces around `=` and after a comma are allowed |
| Comes from | author |
| Variants | `mplatform_launch` - mapped, or where the original is empty the union of the `mplatform_launch` of the parents |
| Carried down | yes. A requirement with several parents carries the **union** of their platforms and launches - it holds wherever any of them holds (unlike the safety class, where the highest is carried) |
| Used by | SYS_9 filter over the whole trace; SYS_11 carrying down. The selection of a release offers the launches that release has |

### status

| | |
|---|---|
| Meaning | the state of an object in its source system - in review, released, open |
| Example | `status = "status_platform-1 = in Review_Vendor` / `status_platform-2 = open"` |
| Variants | `istatus` - the intermediate form: `platform-1 = in Review` / `platform-2 = open`; `mstatus` - mapped: `review` when the filter selects platform-1. Where `mstatus` is not stored, it is made for the filter set |

### priority

| | |
|---|---|
| Meaning | the priority of a requirement, as the source system writes it |
| Comes from | author |
| Variants | `ipriority` - the intermediate form, where the original has to be transformed before it is mapped; `mpriority` - mapped, or where the original is empty the `mpriority` of the parent |

### object_id and module_prefix

| | |
|---|---|
| Meaning | `object_id` is the number of an object within its module - a document, kept as folder and name; it is unique only within that module. `module_prefix` is an abbreviation that makes the module unique within its RProject or LProject |
| Example | the LProjects converter-trace, reporter-trace and viewer-trace each hold a document *SoftwareRequirements* with the prefix `SR`; its requirements are numbered within it. A link to one of them is written with the prefix: `target_ids = SR_12` |
| Comes from | context (the module), the author (the number) |

### object_hid, object_heading

| | |
|---|---|
| Meaning | the object as its source system numbers and names it in its document: `object_hid` the hierarchical id from the numbers of its headings, `object_heading` its heading |
| Example | DOORS: `object_hid = 3.2.1`, `object_heading = Startup` |
| Comes from | context - the extractor reads them from the document |

### changes

| | |
|---|---|
| Meaning | the names of the attributes that changed against the previous version of the object |
| Use | to show the difference between two versions efficiently - SYS_16 |
| Comes from | derived, by comparing with the previous version |

### verification_method

| | |
|---|---|
| Meaning | how a requirement is verified, after ISO/IEC/IEEE 29148 |
| Value | a list of one or more of `inspection`, `analysis`, `demonstration`, `test` - after ISO/IEC/IEEE 29148 - and `review`, our own: verified by the review against the criteria of its level |
| Where | on every requirement, on every level |
| Used by | SYS_73, SYS_76 |
| Comes from | author |

### coverage

| | |
|---|---|
| Meaning | how far the code that implements it is covered by tests: the kinds of coverage it reaches, such as `function` or `statement` coverage |
| Comes from | derived, from the coverage of the code that implements it - never written by an author |
| Used by | the chain of maturity: the step of source code and the step of object code |

### is_root

| | |
|---|---|
| Meaning | whether no requirement has it in its `parentOf`: a root of the tree of the requirements |
| Comes from | derived, from `parentOf` when the requirements are written - never written by an author |
| Note | stored though derived: the trace starts from the roots, and a read can filter on a stored attribute through an index, not on a link |

### test_ids, signal_ids, parameter_ids, issue_ids

| | |
|---|---|
| Meaning | the original ends of links to tests, signals, parameters and issues, as the source system writes them |
| Note | for treporting itself, `issue_ids` would hold the link to the tickets - where it cannot be derived the other way round |

## Test: test case and test procedure

`Test` holds every attribute and link a test case and a test procedure share; `Testcase` and
`Testprocedure` are the two types of it. The kind in the key of the level and the type say the
same: `tc` a `Testcase`, `tp` a `Testprocedure`. A test case is the unit a verdict belongs to; a
test procedure carries test cases out, a script being an automated one. A result reaches its test
case directly where a person carries the case out, through its test procedure where it runs
automated (traceability.md of specs-and-deploy-process, section Tests).

A test goes out over ARC_11 only in the trace table: as its key with its `mstatus` in a cell of the
column of its level.

**Table Test** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | - |
| project | yes | rproject, lproject | the lproject of a row of the trace |
| release, library | yes | release, library | - |
| system, module_id, revision, module_prefix, object_id, version, object_text, category, digest, design_technique | yes | - | - |
| object_key | yes | - | in a cell and as the key of a row of the trace |
| object_title | yes | - | the title of a row of the trace |
| level | yes | level, testcase_level | the column of the trace |
| stream | yes | stream | - |
| component, unit | yes | - | - |
| function, feature, priority, safety | yes | - | - |
| mfunction, mfeature, mpriority, msafety | yes | function, feature, priority, safety | - |
| status | yes | - | - |
| mstatus | yes | status | in a cell of the trace |
| source_ids, target_ids | yes | - | - |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| testFor, testedBy, implements, implementedBy, resultOf, assignedTo | yes | - | the trace: a test in the row of what it verifies |

### level

| | |
|---|---|
| Meaning | the key of the level, of two parts: the requirement level it verifies and the kind - `tc` a test case, `tp` a test procedure: `r5tc`, `r5tp` |
| Our test levels | MT `r7tc`, SwIT `r6tc`, SwVal `r5tc` and `r5tp`, SysIT `r3tc`, SysQT `r2tc`, Val `r1tc` |
| Comes from | context - for a test in code, the place of its file |

### object_key

| | |
|---|---|
| Meaning | the id of the test case in its source system |
| For a test in code | the package and the name of the test function - a test file is the test procedure, a test function with `@verifies` the test case |

### stream

| | |
|---|---|
| Meaning | the variant the test is run in - a hardware, a mode of operation (see definitions.md) |
| Comes from | author |
| Used by | SYS_9, filter |

### mfeature, mfunction, msafety

| | |
|---|---|
| Meaning | the feature, function and safety class of the requirement the test case verifies |
| Comes from | derived - always from the requirement; a test case has none of its own, so there is no original, and neither has a test result |

### priority

| | |
|---|---|
| Meaning | the priority of a test case - a test manager may prioritize test cases of their own |
| Comes from | author, often empty |
| Variants | `mpriority` - the mapped own priority, or where it is empty the priority of the requirement it verifies |

### component

| | |
|---|---|
| Meaning | the component a test case belongs to - for the tests per component: the unit tests and the integration tests of a component |
| Comes from | derived - from the requirement the test case verifies; it also places the file of the test beside its unit or under its component. Empty for the tests of a subsystem and of the system |
| Note | the name stays `component`, though derived |

### category, unit

| | |
|---|---|
| Original | empty - a test case carries neither |

### status, source_ids, target_ids

| | |
|---|---|
| Meaning | as for a requirement; the status of a test procedure is its change, as that of code (status under Code) |

### digest

| | |
|---|---|
| Meaning | a hash of the text of a test procedure, for its change against the last revision; a test procedure is code |
| Comes from | derived, by the import |
| Note | empty for a test case, and where nothing compares |

### design_technique

| | |
|---|---|
| Meaning | how a test case was designed, e.g. equivalence partitioning, boundary values |
| Comes from | author, as the source system names it; empty for a test procedure and where it names none |

### Links

| | |
|---|---|
| Meaning | `testFor` from a test to the requirements it verifies, `testedBy` back; `implements` from a test procedure to the test cases it carries out, `implementedBy` back - only this link keeps which result belongs to which case, where one procedure carries several; `resultOf` to the results of a test; `assignedTo` to a component |

## Testresult

A test result is one run of a test - of a test case carried out by hand, or of a test procedure
that carries test cases out: its verdict, in a stream. It goes out over ARC_11 only in the trace
table, as a test does.

**Table Testresult** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | - |
| project | yes | rproject, lproject | the lproject of a row of the trace |
| release, library | yes | release, library | - |
| system, module_id, revision, module_prefix, object_id, version, object_text, category | yes | - | - |
| object_key | yes | - | in a cell and as the key of a row of the trace |
| object_title | yes | - | the title of a row of the trace |
| level | yes | level | the column of the trace |
| stream | yes | stream | - |
| component | yes | - | - |
| function, feature, priority, safety | yes | - | - |
| mfunction, mfeature, mpriority, msafety | yes | function, feature, priority, safety | - |
| status | yes | - | - |
| mstatus | yes | status | in a cell of the trace |
| source_ids, target_ids | yes | - | - |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| resultFor | yes | - | the trace: a result in the row of its test |

### level, stream, category

| | |
|---|---|
| Meaning | `level` the key `r<n>tr` - a result of a test case of level r<n>; `stream` the variant the run took place in; `category` empty |

### status

| | |
|---|---|
| Meaning | the verdict of the run |
| Comes from | the source system as it writes it - for a test in Go, `pass`, `fail` or `skip` of `go test -json` |
| Variants | `mstatus` - mapped: `passed`, `failed`, `skipped`; only `passed` counts as reached in the maturity (SYS_47) |

### mfeature, mfunction, msafety, mpriority

| | |
|---|---|
| Meaning | the feature, function, safety class and priority of the test case the result came out of |
| Comes from | derived - always from the test case; a result has none of its own, so there is no original |

### component

| | |
|---|---|
| Meaning | the component of the test case the result came out of, for the tests per component |
| Comes from | derived, from the test case |

### Links

| | |
|---|---|
| Meaning | `resultFor` to the test the result came out of |

## Code

Source code and object code, one type told apart by the level. One function of a source file is
one object, the file is its module. Code is not a requirement: source code implements one, and
object code is built from source code. It goes out over ARC_11 only in the trace table,
as a test does.

**Table Code** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | - |
| project | yes | rproject, lproject | the lproject of a row of the trace |
| release, library | yes | release, library | - |
| system, revision, module_prefix, object_id, version, object_text, category, digest | yes | - | - |
| module_id | yes | - | for object code: the output of a row of the trace, its build output |
| object_key | yes | - | in a cell and as the key of a row of the trace |
| object_title | yes | - | the title of a row of the trace |
| level | yes | level | the column of the trace |
| component | yes | component | - |
| coverage | yes | - | in the row of the trace from the code |
| coverage_called, coverage_statements, coverage_statements_run | yes | - | counted per library in the states of the code: coverage_functions the functions measured, coverage_functions_called those called, coverage_statements their statements, coverage_statements_run those run |
| function, feature, priority, safety, platform_launch | yes | - | - |
| mfunction, mfeature, mpriority, msafety | yes | function, feature, priority, safety | - |
| mplatform_launch | yes | platform, launch | - |
| status | yes | - | - |
| mstatus | yes | status | in a cell of the trace |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| implements, implementedBy | yes | - | the trace: source code in the row of what it implements |
| builtFrom, builtInto | yes | - | the trace: object code in the row of what its source code implements |

### level

| | |
|---|---|
| Meaning | the key of the level: `sc1` for source code, `oc1` for object code. A level stands for a kind of code; the kinds of coverage measured on it are no levels of their own (see coverage) |
| Comes from | context |

### object_key, object_text

| | |
|---|---|
| Meaning | `object_key` the function in its module, with the module prefix; `object_text` its name |
| Comes from | context - the extractor reads them from the file |

### status

| | |
|---|---|
| Original | empty - code has no status of its own |
| Meaning | the change of a function, always against its last revision: `new` the first time it is in its file, or back in its file after it was deleted, as a new revision; `changed` where it differs from its last revision; `unchanged` where it equals it. Deleted is a function removed from its file |
| Variants | `mstatus` - derived: `new`, `changed` or `unchanged` |

### digest

| | |
|---|---|
| Meaning | a hash of the text of the code, for its change against the last revision |
| Comes from | derived, by the import |

### coverage

| | |
|---|---|
| Meaning | how far the tests cover this piece of code: whether they call it, and the statements they run of all, in one text, e.g. `called; 12/15`. What a requirement reaches, its `coverage`, is read off the code that implements it |
| Comes from | the coverage report the customer delivers for a test run. How it was measured depends on the customer's tools, e.g. counters written into the source code. The level it was measured at holds it: source code coverage in `sc1`, object code coverage in `oc1` |

### coverage_called, coverage_statements, coverage_statements_run

| | |
|---|---|
| Meaning | the coverage as numbers, so that it can be counted per library: `coverage_called` whether the tests call the function, `coverage_statements` how many statements it has, `coverage_statements_run` how many of them the tests run. Empty where none is measured; `coverage` says the same as text, the way it is shown |
| Comes from | the same coverage report as `coverage`, beside it |

### mfeature, mfunction, msafety, mpriority, mplatform_launch

| | |
|---|---|
| Meaning | what the requirements it implements carry, all of them together: feature and function added, priority and safety the higher one, launched wherever any of them is |
| Comes from | derived - always from the requirements; code has none of its own, so the originals stay empty |

### component

| | |
|---|---|
| Meaning | the component of the requirements it implements |
| Comes from | derived |

### Links

| | |
|---|---|
| Meaning | `implements` from source code to the requirements it implements, `implementedBy` back. `builtFrom` from object code to the source code it is built from, `builtInto` back: one piece of source code to one piece of object code per binary it is in. There is no object code without its source code; which requirement object code belongs to follows through its source code |

## Hazard

A hazard (h1) and the measure that controls it (h2) are objects of the same type, `Hazard`, told
apart by their level. A threat and its control follow the same shape. It goes out over ARC_11 only
in the trace table, as a test does.

**Table Hazard** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | - |
| project | yes | rproject, lproject | the lproject of a row of the trace |
| release, library | yes | release, library | - |
| system, module_id, revision, module_prefix, object_id, version, object_text, category | yes | - | - |
| object_key | yes | - | in a cell and as the key of a row of the trace |
| object_title | yes | - | the title of a row of the trace |
| level | yes | level | the column of the trace |
| function, feature, priority, safety, platform_launch | yes | - | - |
| mfunction, mfeature, mpriority, msafety | yes | function, feature, priority, safety | - |
| mplatform_launch | yes | platform, launch | - |
| status | yes | - | - |
| mstatus | yes | status | in a cell of the trace |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| parentOf, controls | yes | - | the trace: a measure in the row of its hazard, a requirement in the row of its measure |

### level

| | |
|---|---|
| Meaning | `h1` a hazard, `h2` a measure that controls one |

### safety

| | |
|---|---|
| Meaning | the safety class |
| h1 | the original - the result of the hazard analysis, set by its author; `msafety` mapped from it |
| h2 | `msafety` only - always the class of its hazard; no original |
| Note | the safety class starts here and is carried down to the requirements and tests |

### mfeature, mpriority, mplatform_launch

| | |
|---|---|
| Meaning | the feature, priority, platforms and launches a hazard or a measure answers for |
| Comes from | derived, upwards: a measure from the requirements it controls, a hazard from its measures; no original |

### status

| | |
|---|---|
| Meaning | the state of the hazard or measure in its log - open, controlled, closed |
| Comes from | author - its own state, not derived from below |
| Variants | `mstatus` - mapped from the original |

### function

| | |
|---|---|
| Meaning | the function a hazard belongs to |
| Comes from | author |
| Variants | `mfunction` - mapped from it |

### Links

| | |
|---|---|
| Meaning | `parentOf` from a hazard to its measures; `controls` from a measure to the system requirements (r2) it asks for |

## Normative

A clause of a standard or a law (n1). The module is the standard, the object the clause. It goes
out over ARC_11 in the trace table, as a test does, and with its `cstatus` over GET
/maturity/compliance.

**Table Normative** - stored, in and out

| Attribute | stored | in | out |
|---|---|---|---|
| organization | yes | organization | - |
| project | yes | rproject, lproject | - |
| release, library | yes | release, library | - |
| system, revision, module_prefix, object_id, version, category | yes | - | - |
| module_id | yes | - | `standard` of the compliance |
| object_key | yes | - | in a cell of the trace; `clause` of the compliance |
| object_text | yes | - | `text` of the compliance |
| object_title | yes | - | - |
| level | yes | level | the column of the trace |
| status | yes | - | - |
| mstatus | yes | status | in a cell of the trace |
| cstatus | derived, never stored | - | `status` of the compliance |
| applies_to, not_realized | yes | - | - |
| created_at, created_by, modified_at, modified_by, approved_at, approved_by | yes | - | - |
| addressedBy | yes | - | the trace; `requirements` of the compliance |

### level, category

| | |
|---|---|
| Meaning | `level` is `n1`; `category` is `Normative` |

### module_id, object_key, object_text

| | |
|---|---|
| Meaning | the standard the clause belongs to - shown as *standard*; the key of the clause; its text |
| For our own data | one YAML file per standard, so that the module is the standard |

### status

| | |
|---|---|
| Meaning | the state of the clause in its source system - applicable, tailored |
| Comes from | author - its own, not derived from the requirements that address it |
| Variants | `mstatus` - mapped from the original; `cstatus` - computed by the reporter where needed: open, addressed or verified, from the requirements that address the clause and their results |

### applies_to, not_realized

| | |
|---|---|
| Meaning | `applies_to` the domain a clause applies to; `not_realized` why treporting does not realize it, where it does not |

### Links

| | |
|---|---|
| Meaning | `addressedBy` from a clause to the requirements of any level that address it |

## ReviewCriteria, ReviewResult

The review of a work product - a requirement, a test, a document or a piece of code - against the
criteria of its level, kept like a test case and its result.

| | |
|---|---|
| ReviewCriteria (RC) | the criteria of a level: `object_id`, `object_key`, `object_text`, `object_title`, `level` - after ISO/IEC/IEEE 29148 for a requirement: necessary, unambiguous, complete, consistent, verifiable, feasible, traceable; those of its level for a test, e.g. r3tc; those of the level `document` for a document |
| ReviewResult (RR) | one review of one work product: `object_id`, `object_key`, `object_text`, `object_title`, `level`, `revision` the revision reviewed, per criterion `passed` or `failed`, `verdict`, `status` open or completed, `created_by` the reviewer, `created_at`, `completed_at` the decision, `criteria_revision` |
| Links | `reviewOf` from a result to the work product it reviewed - a Requirement or a Test by its key and version, an Artifact by its path and revision, a Code by its key and revision; `resultOf` from the criteria to the results |
| Change since the review before | computed by the reporter where needed: the change between the `revision` of a result and that of the result before it of the same work product |
| Note | apart from the types of the tests, though of the same shape: easier to understand, and tests and reviews keep tables and indexes of their own |
| Comes from | the reviews as they are kept - in one format or another, e.g. a YAML review result or a spreadsheet - read by an extractor |
| Used by | SYS_74, SYS_75 |
| Stored, in and out | every attribute and link stored; no parameter of ARC_11 names them, and none goes out over it |

## Project, System, Baseline, Artifact, Component, DataSet

The types of the structure: projects, the systems they keep their work in, baselines, documents,
the architecture and the data sets. They are no objects in a document, and have `name` and `text` instead of
`object_key` and `object_text`.

| Type | Attributes | category | Links |
|---|---|---|---|
| Project | name, text, status, mstatus, priorities, safeties | `rproject`, `lproject` | `parentOf`, `childOf` - the project tree; `storedAt` a system; `consistOf` baselines |
| System | name, text, status, mstatus | `DOORS`, `GITHUB`, `SVN`, `DMS`, `JFROG`, ... | `assignedTo` a project; `consistOf` documents |
| Baseline | name, level, text, start_at, end_at, status, mstatus, platforms, safeties, streams | `release`, `library` | `parentOf`, `childOf`; `assignedTo` a project; `consistOf` documents |
| Artifact - a document | system, module_id, revision, name, text, level, stream, platform, module_path, module_prefix, status, mstatus | the kind of document | - |
| Component | name, level, stream, text, status, mstatus | `rproject`, `lproject`, `component`, `unit` | `assignedFrom` the requirements allocated to it; `parentOf`, `childOf` - the design tree |
| DataSet - the data of one system for one baseline | revision, build, state, count_source, count_read, count_refused, count_stored, count_missing, count_unplaced, count_dropped | - | `assignedTo` a system and a baseline, a library or a release |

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

**Table structure** - stored, in and out; every attribute and link is stored

| Type | in | out | not out |
|---|---|---|---|
| Project | `name` as rproject, lproject | GET /configuration/projects: name, category, childOf, storedAt; the names as `rprojects`, `lprojects` of PUT /configuration | text, status, mstatus, priorities, safeties, parentOf, consistOf |
| System | - | GET /configuration/systems: name, text, category | status, mstatus, assignedTo, consistOf |
| Baseline | `name` as release, library, libraries | GET /configuration/baselines: name, category, childOf, assignedTo; start_at, end_at; platforms, safeties, streams; the names as `releases`, `libraries` of PUT /configuration | level, text, status, mstatus, parentOf, consistOf |
| Artifact | - | GET /configuration/artefacts: system, revision, name, level, stream, platform, module_path, status, mstatus, module_id, module_prefix; the baseline whose `consistOf` holds it as `baseline` | text |
| Component | `name` as component, unit | GET /maturity/components: name, text, category, level, stream, status, mstatus; childOf as `parent` | parentOf, assignedFrom |
| DataSet | - | `state` as `data` of GET /version | revision, build, the counts, assignedTo |

`priorities` and `safeties` of a Project are its priorities and safety classes, from the lowest to
the highest, as the configuration gives them; `platforms`, `safeties` and `streams` of a Baseline
what its objects hold, for the filter to offer.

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
of the six attributes of creation, modification and approval.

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

The head goes in as `header` of the filter of PUT /configuration, and out whole as `headerColumns`
of its answer; the keys of its columns are the `header` of the trace table.

## Open

- `treporting = 1_demo` - **The value `all` of platform_launch**: not set yet. The converter
  would resolve it into the platforms, by the configuration of the customer.
- **`kind` of GET /maturity/components**: what is counted, `R`, `SC`, `TP`, `TC` or `TR` - no
  values of the model; `kind` of the Head holds `requirement`, `implementation`, `testcase`, ...
- **`process`**: the process reference model generated data is read as (ARC_30) - no attribute of
  the model.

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
| 23.1.1 | 2026-12-21 | The references to the prototype removed: the introduction, the rows and the column Prototype, the section Deviations from the prototype | #276 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 24.1.1 | 2026-12-21 | Stored, in and out: per type what is stored and what goes in and out over ARC_11; the parameters of ARC_11; object_title, object_hid, object_heading, test_ids, design_technique; priorities, safeties of a Project, platforms, safeties, streams of a Baseline; ipriority beside priority; the intermediate form not of the status only; GITHUB and DOORS as examples of where the source system records them; approved_at, approved_by on every type but Head; Open: kind, process | #47 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 25.1.1 | 2026-12-22 | Code: one level for source code and one for object code; coverage holds both kinds in one text, at the level it was measured at; object code linked to its source code by builtFrom | #288 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 26.1.1 | 2026-12-24 | Code: coverage goes out in the row of the trace from the code | trace#416 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 27.1.1 | 2026-12-24 | Code: coverage counted per library in the states of the code | trace#424 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 28.1.1 | 2026-12-24 | Code: called, statements and run, the coverage as numbers, counted per library in the states of the code; coverage stays the text in the row | trace#424 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 29.1.1 | 2026-12-25 | The row of the trace: `object_key`, `feature` and `row` in place of `mode`; object_key goes out as the key of a row | trace#387 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 30.1.1 | 2026-12-25 | The parameter format: `json` only, `csv` gone | trace#480 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 31.1.1 | 2026-12-26 | The row of the trace carries the lproject of its object | trace#472 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 32.1.1 | 2026-12-26 | The row of the trace from the object code carries its build output | trace#506 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 33.1.1 | 2026-12-27 | Code: coverage_called, coverage_statements and coverage_statements_run in place of called, statements and run; in the states of the code coverage_functions and coverage_functions_called in place of measured and called | trace#466 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 34.1.1 | 2026-12-27 | object_title on Code, Hazard, Normative, ReviewCriteria and ReviewResult; object_id on ReviewCriteria and ReviewResult; object_text on ReviewResult; text on Artifact | #289 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 35.1.1 | 2026-12-27 | Out under the names of the model: module_id, object_id, start_at, end_at and module_prefix in place of module, object, startAt, endAt and prefix | trace#377 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 36.1.1 | 2026-12-28 | Requirement: mverification_method gone - the model names no values for it | trace#377 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 37.1.1 | 2026-12-28 | Requirement: is_root, stored and derived from parentOf | #327 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
