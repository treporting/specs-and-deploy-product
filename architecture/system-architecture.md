# System architecture (r3)

The subsystems of treporting, their interfaces, and which subsystems realize each system
requirement (r2).

**Figure overview** - the subsystems of treporting and their interfaces

```mermaid
flowchart LR
  files[(file-based<br>SHAREPOINT, CONFLUENCE,<br>SVN, GITHUB, BITBUCKET,<br>JFROG, FILE)]
  attrs[(attribute-based<br>DOORS, JIRA,<br>DMS, CODEBEAMER)]
  conf[/configuration<br>of the customer/]
  idp[proxy or identity provider]
  user((user))
  assistant((assistant))

  subgraph treporting
    exsys[connector-SYSTEM<br>one per system]
    excon[extractor-trace<br>a package per kind of content]
    conv[converter-trace]
    stor[storage-trace<br>import]
    rep[reporter-trace]
    view[viewer-trace]
    mcp[mcp-trace]
    gen[generator-trace]
    rcon[reporter-connector]
    vcon[viewer-connector]
    ccfg[connector-configuration]
    cproc[connector-process]
  end

  files -- ARC_14 --> exsys
  attrs -- ARC_14 --> exsys
  exsys -- ARC_15 files --> excon
  exsys -- ARC_19 items --> conv
  conv -- ARC_15 files --> excon
  conf -. ARC_20 .-> ccfg
  ccfg -. ARC_20 .-> excon
  excon --> cproc
  excon -- ARC_16 --> stor
  stor -- ARC_12 --> rep
  rep -- ARC_11 --> view
  view --> user
  rep -- ARC_11 --> mcp
  mcp -- ARC_52 --> assistant
  idp -- ARC_17 --> rep
  rep -- ARC_18 --> stor
  gen -- ARC_292 --> stor
  exsys -- ARC_297 --> rcon
  exsys -- ARC_297 --> excon
  rcon -- ARC_296 --> vcon
  excon -- ARC_323 --> rep
  vcon --> user
```

**Table subsystems** - the subsystems and their ids

| Subsystem | Id |
|---|---|
| viewer-trace | ARC_1 |
| reporter-trace | ARC_2 |
| storage-trace | ARC_3 |
| converter-trace | ARC_4 |
| extractor-trace | ARC_5 |
| connector-SYSTEM | ARC_6 |
| mcp-trace | ARC_51 |
| generator-trace | ARC_291 |
| viewer-connector | ARC_294 |
| reporter-connector | ARC_295 |
| connector-configuration | ARC_326 |
| connector-process | ARC_327 |

A subsystem in a folder of a repo is named in two forms with one meaning: `reporter-trace`, its
name followed by the repo, and for the repo connector the repo followed by the system,
`connector-github`, or by what it does, `connector-configuration`; and `trace/reporter`, the repo
and its folder, as the requirements of the architecture write it in `component`.

There are two kinds of system. The kind says how a system holds its data, not the way they take:
every system takes the same, its connector hands extractor-trace (Figure ways).

- **file-based** systems - SHAREPOINT, CONFLUENCE, SVN, GITHUB, BITBUCKET, JFROG, FILE - only manage
  files: the content lies in the folders and files themselves. extractor-trace reads it: it takes
  the files from the connector of the system and hands them to a package for each kind of content,
  each a plug-in, a program of its own that extractor-trace starts through connector-process
  (ARC_80). connector-configuration reads the configuration of the customer and connector-process
  speaks with the packages; both lie in the repo connector, so that a package in a repo of its own
  imports them without trace. FILE is a folder of a file system, a disk or a share, read as it
  lies; it keeps no revisions, so a library is a folder below it and the revision of a file the
  date of its last change. Its connector is connector-file, in `connector/file`. BITBUCKET holds
  git repositories, as GITHUB does; its connector is connector-bitbucket, in `connector/bitbucket`.
  CONFLUENCE holds pages, as SHAREPOINT holds documents: the content lies in the text of a page and
  in its attachments; its connector is connector-confluence, in `connector/confluence`.
- **attribute-based** systems - DOORS, JIRA, a DMS, CODEBEAMER - hold items whose attributes are
  customized by each customer. Where they are to be converted before they are read, converter-trace
  maps those attributes to the model, by a configuration file of the customer, between the
  connector and extractor-trace: it takes the items of the connector (ARC_19) and hands them on to
  extractor-trace as a connector does (ARC_15). The connector hands each item unmapped, with its
  identity in the system and its attributes as the system holds them (ARC_336), and with its links
  to other items (ARC_337). The connector of JIRA is connector-jira, in
  `connector/jira`.

Every system has a connector of its own that lists and fetches what it holds. Converter,
storage and reporter speak one language, the information model (ARC_21), whose contract is
[attributes.md](attributes.md). Our own data in YAML has the schemas of ARC_22 as its contract, in
[schemas/](https://github.com/treporting/specs-and-deploy-process/tree/main/schemas); each schema names it as `@refines ARC_22`, and is a draft of the gel schema. The way ends in
the import of the storage, which works the same for every system. A subsystem is either a folder
of a code repo, `treporting/<repo>/<subsystem>`, or a repo of its own, `treporting/<subsystem>`;
the field `repo` of its element says which. The folder of a subsystem in a code repo is its name
without the name of the repo: reporter-trace in `trace/reporter`. Each product has its own
subsystems, a storage too: later storage-tests in `tests/storage`.

**Decision**: what is delivered on its own and talks to others over an interface is a subsystem, an
element of this architecture. What only divides a task within a subsystem is a component. viewer,
reporter, storage and converter are subsystems, with interfaces between them, such as ARC_11 from
the viewer to the reporter; trace is the code repo that holds them, not an element. trace and
maturity in the viewer, objectcode and baseline in tools are components. The next part is classified
by this rule.

**Why**: an interface between parts delivered on their own is set here, in r3, so each side
can be built and tested against it. Within a subsystem nothing is delivered apart, so a
division there needs no interface of r3.

**Rejected**: trace as the subsystem, with viewer, reporter and converter as its components -
they are delivered on their own and talk over interfaces, which a component has not.
A system requirement is broken down into requirements of the architecture, one per subsystem that
contributes. Each names it as uplink, the subsystem in `component` and the interface it is met
over in `interface`, where there is one. The document is written for whoever derives the software
requirements of a subsystem (r5) from it.

The terms - system, item, content, work product, release, library, baseline - are those of
[definitions.md](https://github.com/treporting/specs-and-deploy-process/blob/main/definitions.md). The levels follow ISO/IEC/IEEE 12207 as set out in the section
Process of [harness.md](https://github.com/treporting/specs-and-deploy-process/blob/main/harness.md); this file is r3, the architecture definition of
ISO/IEC/IEEE 12207, 6.4.4.

The ids are `ARC_n` for the subsystems, the interfaces and the requirements of the architecture on
them, `ARCR_n` for the rationale and
`ARCD_n` for the decisions; a requirement that a decision made possible names it as its
uplink. The elements, the requirements and the ids of rationale and decisions are in
[system-architecture.yaml](system-architecture.yaml), in the format of [formats.md](https://github.com/treporting/specs-and-deploy-process/blob/main/formats.md).

## Interfaces

Each interface between two subsystems, with what passes over it. Its requirements are in
[system-architecture.yaml](system-architecture.yaml).

### ARC_11 REST API reporter-trace - viewer-trace, mcp-trace

The viewer and the MCP server ask the reporter over a REST API. The technical form is [rest-api-trace.json](rest-api-trace.json), in OpenAPI;
this section says what goes across it. Every request names its scope (ARC_29) and may name the
process reference model (ARC_30); PUT /configuration with release `*` answers with the newest
release, and library `*` names the newest library each lproject delivered in it (ARC_56). The routes on the trace and the states narrow the rows (ARC_31),
by level (ARC_32) and, on the code, by component and unit (ARC_33). Every answer comes as JSON
(ARC_36); a request that cannot be answered is refused with the reason (ARC_37).

**Table routes** - the routes of the reporter, what each answers, and what a request carries
beyond the scope

| Route | Answers | Parameters beyond the scope | Asked by the viewer |
|---|---|---|---|
| GET /version | the revision and the build of the reporter, the state of its data set and the number of its objects | - | yes |
| GET /health | that the reporter runs: 200, "ok" | - | no - for the operation |
| PUT /configuration | the lists the filters offer for a scope, from the filter sent; release `*` names the newest release (ARC_56) | filter (body) | yes |
| GET /configuration/projects | the projects of an organization and how they are split | - (organization only) | yes |
| GET /configuration/baselines | the releases of a project and the libraries of its lprojects, or of the one chosen | - (organization, project, lproject only) | yes |
| GET /configuration/artefacts | every work product of a subsystem, with its revision, kind, tool and baseline | process; no baseline | yes |
| GET /configuration/systems | the stores and what each holds | process (organization only) | yes |
| GET /configuration/functions | the functions of a scope | level, process | yes |
| GET /configuration/features | the features of a scope | level, process | yes |
| GET /configuration/priorities | the priorities of a scope, in the order of the project | level, process | yes |
| GET /configuration/safety | the safety classes of a scope | - | yes |
| GET /configuration/components | the components of the code and their units; release `*` names every release | - (no library) | yes |
| GET /maturity/requirements | the trace from a level, one row per object | level, narrowing, component, unit, process, above, below, keys | yes |
| GET /requirements/features | the trace from a feature | narrowing | yes |
| GET /maturity/features | the maturity per feature | level, narrowing, process, below | yes |
| GET /maturity/states | the counted states of a level over the libraries | level, narrowing, component, unit, process; no baseline | yes |
| GET /maturity/components | the components and the state of their requirements or tests | kind, process | yes |
| GET /maturity/compliance | per clause of a standard what addresses it and its state | process | yes |
| GET /maturity/compliance/states | per release how many clauses are open, addressed and verified | process; no release | yes |

The levels above each row come only on request (ARC_34), so that a view of a large data set stays
within its time (SYS_52). A cell comes as the keys of its objects or as the count per state
(ARC_35): one table serves the single object of the trace (SYS_1) and the count of the states
(SYS_5).

### ARC_12 StorageSource storage-trace - reporter-trace

The reporter reads the data sets of the storage through `StorageSource`. Behind it, the storage holds the data in one of four modes of operation: in a database
server of its own (ARC_23), in a database run together with the reporter (ARC_24), in a data file
(ARC_25), or as generated data in the memory of the reporter (ARC_26). The reporter answers the
same from each (ARC_27), and from one mode only while it runs (ARC_28).

The storage makes of the data of a scope the trace, the states, their counting and the maturity,
and hands them to the reporter, the same for every mode.

**Table source** - what goes from the storage to the reporter, and what it is needed for

| What goes across | Needed for | SYS |
|---|---|---|
| the names of every scope: organizations, rprojects and their subsystems, releases, libraries (ARC_38) | the lists to choose from; refusing a scope that does not exist | SYS_9, SYS_20 |
| each baseline with its project, start and end; for a library the release it went into (ARC_39) | the baselines over time, the libraries in their order | SYS_17 |
| every object with its scope, its key, its level by key and its state, as read and mapped (ARC_40) | the answer from one scope; the states and their counts | SYS_1, SYS_5, SYS_8, SYS_20 |
| the links downward, each object once however many link to it (ARC_41) | the trace down, the missing places | SYS_1, SYS_2, SYS_6, SYS_12, SYS_13 |
| test cases, test procedures and test results as kinds apart (ARC_42) | their states apart | SYS_8 |
| on every level function, feature, priority, safety class, platform, launch and stream; the mapped value of priority and of platform and launch (ARC_43) | narrowing | SYS_9, SYS_11 |
| per requirement its verification method, and per level whether it is verified (ARC_44) | a missing test case | SYS_2, SYS_73 |
| per test case its design technique (ARC_312) | the design technique on the tests tab | SYS_106 |
| per object its component and unit, and the components with their units (ARC_45) | narrowing the code | SYS_1 |
| per rproject its head: the levels in order, with key, name and views (ARC_46) | the levels of the trace | SYS_14, SYS_49 |
| per rproject its priorities and safety classes, in order from the lowest to the highest (ARC_318) | the lists in that order; the highest where the parents differ | SYS_11, SYS_83 |
| the work products with baseline, revision, level, kind and store, and the stores with their work products (ARC_47) | the work products of a baseline | SYS_15 |
| with every answer the data set, its revision and the build of the storage (ARC_125) | the data set on every view | SYS_18 |
| per baseline the version of code and test procedures, and what changed between two baselines (ARC_124) | the changes of a baseline | SYS_16 |
| the level sc1 of the source code, as a level | the chain of maturity | SYS_49 |
| the value as handed and its derived value beside it, of every attribute (ARC_147) | the mapped value, and the value as read beside it | SYS_68 |
| a value that is unknown, as unknown and apart from zero, empty or passed (ARC_130) | an unknown value shown as unknown | SYS_28 |
| the trace of a scope from any level chosen, up and down to the test results (ARC_285) | the trace, with the objects above each object | SYS_1 |
| every place of the trace where a link, a test case or a test result is missing, as a gap (ARC_286) | the missing places | SYS_2 |
| per requirement the other levels it is verified on and the tests that verify it (ARC_288) | the verification across levels | SYS_6 |
| each hazard and threat traced over its measures, one with no measure or no passed result marked (ARC_290) | the hazards and their measures | SYS_12 |
| per release the requirements that have no passed test result (ARC_121) | the requirements not verified | SYS_3 |
| per feature the state of every level below it, per release (ARC_122) | the states per feature | SYS_4 |
| per person responsible the requirements assigned to them with no implementation or no test (ARC_123) | the open work per person | SYS_7 |
| the states of the requirements of each level, counted per release and library (ARC_287) | the states and their counts | SYS_5 |
| the states of the tests of each level, test cases, test procedures and test results apart, counted (ARC_289) | the states of the tests | SYS_8 |
| the states of the code, source code and object code apart, counted per release and library (ARC_151) | the states of the code | SYS_77 |
| the maturity per requirement, per group, and as the mean of a level, a feature or a release (ARC_139, ARC_140, ARC_143) | the maturity | SYS_45, SYS_46, SYS_50 |
| the data grouped by feature, one group per feature (ARC_156) | the views per feature | SYS_84 |
| how a project is split into subsystems, components and units (ARC_154) | the parts of a project | SYS_82 |
| every finding of the customer in a baseline, with its evaluation (ARC_148) | the findings of the customer | SYS_72 |
| per work product its status, its approval and its reviews in their order (ARC_149) | the reviews and approvals | SYS_74 |
| whether the data set is complete, incomplete or unverified (ARC_128) | the completeness on every view | SYS_26 |
| with every answer how many objects of each kind it holds, and for a report how many it was made from (ARC_162, ARC_163) | the counts | SYS_96, SYS_97 |
| with every answer for a report the data set, its revision and the build of the storage (ARC_161) | the source of a report | SYS_95 |
| a failed read apart from a read with no data, with the error (ARC_48) | the refusal with the reason | SYS_29, SYS_37, SYS_38 |
| that the data set is still being filled (ARC_49) | refusing while the data are not there | SYS_34, SYS_54 |

How the storage computes and reads what it hands is said by ARC_126, ARC_141, ARC_142, ARC_144,
ARC_145, ARC_150, ARC_152, ARC_153, ARC_155, ARC_157, ARC_160 and ARC_328; what it records of
its errors and warnings by ARC_329.

Every item of data that goes across is a type, an attribute or a link of the information model
(ARC_21). The states of the read and of the storage (ARC_48, ARC_49) are not, nor what the storage
computes from the data: the trace, the gaps, the states and their counts, the maturity, and what
changed between two baselines.

### ARC_14 system access system - connector-SYSTEM

The connector of a system reaches the system per system: it logs in as the system asks (ARC_310),
lists the baselines the system holds (ARC_57), and lists and fetches what a baseline holds, with its
identity in the system (ARC_58). It counts what a baseline holds by a query of its own, apart from
the listing and fetching (ARC_59); a system with no count of its own, as GitHub over its REST API,
does not meet it, and its data set is then unverified (ARCD_341). It never writes into the system and
changes nothing it counts (ARC_60, ARCR_338), and says a system it cannot reach, or a fetch that
fails, with the cause (ARC_61). Where the system limits its requests, the connector keeps to the
limit: it waits as long as the system asks, and asks a refused request again (ARC_335).

### ARC_15 files connector-SYSTEM - extractor-trace

converter-trace, where data are converted, stands between a connector and extractor-trace and hands
over this interface as the connector does: extractor-trace reads the same either way.

The connector of a file-based system gives extractor-trace access to the files, nothing more: the
content of a file chosen at a revision and a location (ARC_299), and the attributes the system
keeps for it (ARC_311). The run of an extraction is extractor-trace's own: it names a baseline,
its name and its date, before its files (ARC_62), hands its packages each file with its path, its
content, its kind and its identity in the system (ARC_63), and says at the end that the files are
all handed over, so that what spans several files - a link - is made after the last (ARC_64). The
release a library is delivered into is not read from the system; it is in the configuration
(ARC_20).

### ARC_16 information storage-trace - extractor-trace

extractor-trace hands the storage, over ARC_13, what it read from the files: the objects (ARC_65),
the links, and each of them whose end is missing, with the id and the status of its source and of
its target (ARC_66), the files as work products (ARC_67), and per work product its reviews and the
findings of the customer (ARC_68), and the object code the object code report of a baseline
gives, each function at the level of object code, built from its function of the source code
(ARC_334). Every value goes across as the file
holds it, and beside it its mapped and intermediate value, which may be empty (ARC_69). What it
could not read is named with the reason (ARC_70); what it read and refused is counted per kind, per
type of link and per state (ARC_71); its errors and warnings go across with time and cause (ARC_72).

### ARC_13 import storage-trace - extractor-trace

The storage takes the information of every system the same way, into the model of ARC_21 (ARC_73),
and stores every value as it is handed, derives none (ARC_3). It builds from the same information
the same data set on every import (ARC_74). After the import it counts what it stored, apart from
the counts handed in (ARC_75); until the import is done the data set is marked as being filled
(ARC_76). A data set of each size is imported, with the checks of Integrity, within the time given for
its size (ARC_77). What extractor-trace hands over it stands in its requirements with `interface: information` and
`interface: import`; what converter-trace hands extractor-trace, in its requirements with
`interface: files`.

### ARC_20 configuration customer - extractor-trace

The configuration of the customer is read by connector-configuration, for extractor-trace and
every package it starts. The connector-SYSTEM is
given the access to its system (ARC_310), and the converter what it needs, when it is called, over
ARC_19 - neither of them reads the configuration. The way of the file-based systems maps
too: that our own YAML matches the model is chance. The configuration is taken from a file, from
the command line and from an environment variable (ARC_283, ARCD_345), it names per release the
libraries it delivers (ARC_79), and it is checked against the data of its system before it is used
(ARC_85). An lproject names the folder of its repository it is in and, where its runs read more,
the files of the repository outside that folder. Each level of its head names the paths of its files.
Each file is a work product on the level whose paths match it, and of the kind of that level, e.g.
the yaml of the software requirements. A file whose path no other level names is a work product on
d1, e.g. a README.md. A file on d1 has the category its own type names, e.g. a review result.
Any other file has the category its level names for its path. Else it has the kind of its level.
On d1 that is Document (ARC_353).

**Figure ways** - the ways of the data of every system, file-based or attribute-based: to
reporter-connector, and into the storage, with converter-trace where they are converted

```
  system ──ARC_14──▶ connector-SYSTEM ──ARC_297──▶ reporter-connector

  system ──ARC_14──▶ connector-SYSTEM ──────────────ARC_15──────────────▶ extractor-trace ──ARC_16──▶ storage (import)

  system ──ARC_14──▶ connector-SYSTEM ──ARC_19──▶ converter-trace ──ARC_15──▶ extractor-trace ──ARC_16──▶ storage (import)
                                                                                 ▲
                                    customer ─▶ config ─▶ connector-configuration ─ARC_20─┘
```

### ARC_52 Model Context Protocol mcp-trace - assistant

An assistant asks the MCP server over the Model Context Protocol. The server offers one tool per
view of the viewer (ARC_53); each tool asks the reporter over the REST API (ARC_11) and answers its figures
as the view shows them (SYS_99), with the view and the filters that show the same (SYS_100).
An answer carries at most as many rows as the assistant names, 100 where it names none, and says
how many rows it left out (ARC_54, ARCR_339).
The server answers from the one organization it is started with and never asks the assistant
for it (ARC_55).

### ARC_292 generated data generator-trace - storage-trace

The generator hands the storage one complete tree of the model of ARC_21, objects and links
(ARC_333), with every fault of known content built in (ARC_129). The tree carries the sizes it was
generated with, so a test asks the data it looks at how many of something to expect. The same size
gives the same data (ARC_332). The storage answers from the tree in memory (ARC_26), and writes it
whole into a data set of the mode database or file, so that these answer the same (ARC_293).

### ARC_296 REST API reporter-connector - viewer-connector

viewer-connector asks reporter-connector what a source system holds before it is imported: level
by level (ARC_302), the revisions (ARC_304) and the users (ARC_305). It also names the source
systems to ask, changes one, removes one, and asks whether each can be reached (ARC_331);
reporter-connector keeps them with their access and answers them without their passwords
(ARC_330). The technical form is [rest-api-connector.json](rest-api-connector.json), in OpenAPI.

### ARC_297 content connector-SYSTEM - reporter-connector, extractor-trace

reporter-connector and extractor-trace ask the connector-SYSTEM of the system chosen: the
connector lists what the system holds, level by level (ARC_298), the revisions (ARC_300) and the
users (ARC_301). So only the connector speaks to the system, over
ARC_14.

### ARC_323 REST API store reporter-trace - extractor-trace

Where extractor-trace reaches only the URL of the reporter and not the storage - in the CI of a
repository, for instance -, it hands the information to the reporter over a REST API of its own
(ARC_325), and the reporter keeps it in the storage it answers from, the same way as the import of
ARC_13 (ARC_324). The contract is the routes under /import in [rest-api-trace.json](rest-api-trace.json): per
kind of object it writes, finds and deletes, and it links the objects in pairs, as the extractor
does in the storage. At the end of a run it has the reporter work out the filter values of the
baselines of a release, out of what the release holds there, so the extractor reads nothing over
the API. It sets the unit of requirements written already, once their code is linked: the unit
is the files of that code. It sets the coverage of code written already, once the coverage
report is read. ARC_11 stays the API the viewer and the mcp read over.

## Rationale

The principles every decision below follows.

### ARCR_338 Read only

treporting only reads the data of its users. It never writes into a source system
and never holds data that a user enters into treporting itself. What it writes are records of
its own: the data set as read, the derived values beside it, the import records, the record of
every report and the audit trail.

A read leaves no trace in the system either. Otherwise every run of treporting would count as a
use of a file. A cleanup rule that deletes files nobody has downloaded for months would then keep
them.

**Example**: a finding of the plausibility analysis is evaluated where the customer works - an
attribute in DOORS, a ticket in JIRA linked to the requirement -, and treporting reads that
evaluation like any other data. The approval of a release is made where the organization makes
it, and names the report it relied on.

**Why**: we do not know how others work, so treporting fits into what is there instead of
prescribing a way of working. What a user decides stays in the system where it is evidence
without treporting. And treporting needs no input of its own - no rights to enter data, no
audit trail of entries, no second place where the truth could be.

**What it rules out**: evaluating findings or approving releases in treporting - it would leave
the maxim, and bring a way of working, an audit trail of entries and a second truth with it.

### ARCR_339 Answers an assistant can read

The artifacts of one project are thousands of rows and megabytes. That is no answer an assistant
can read. So an answer to an assistant carries a limited number of rows, and says how many it
left out (ARC_54).

**Why**: an assistant reads an answer as a whole. What does not fit, it cannot weigh, and it
cannot tell that something is missing unless the answer says so.

**What it rules out**: handing an assistant every row a view holds.

## Decisions

### ARCD_340 Independent count (SYS_23)

**Decision**: the source system is counted by a query of its own (ARC_14), in the connector of the system
but in code apart from the reader, and the stored count is taken from the storage after the import. A reader never
reports what it read as the count of the source system. Besides, a verifier of its own, apart from all
subsystems, checks the data of treporting itself (the reference edgedb) and is run on request,
for instance by an assessor; it is not delivered with the product.

**Example**: a CODEBEAMER tracker holds 1 200 requirements, read in pages of 500. A fault in the
paging drops the last page, so 1 000 are read. A reader that counts what it reads reports
1 000 in the source system, 1 000 read, 1 000 stored - all equal, and wrong. The query of its own asks
for the total and gets 1 200; the difference of 200 marks the data set incomplete. On the other
side, two requirements share an id in the source system: 1 200 are read, the second overwrites the first,
and only a count taken from the storage afterwards shows 1 199. In code, an `@implements` written
over two lines is missed by the reader and found by a plain `git grep -c '@implements'`.

**Why**: a count made by the reader shares every error of the reading, so it cannot find one. Only
a count on another way detects the errors of an import with high confidence - which is what tool
error detection TD1 asks for, and what keeps treporting at TCL1 without qualification (see
Integrity in the system requirements). The verifier goes one step further, independent of the
whole product; it costs a repo of its own, so it is kept for the own data and for the cases where
an assessor asks for it, rather than run on every import.

**Rejected**: the reader counting for itself - cheap, but it misses exactly the faults above.

### ARCD_341 Import record (SYS_26, SYS_41)

**Decision**: the import of the storage brings the four counts together - the count of the
source system from the connector of the system, read and refused from extractor-trace or
the converter, stored from the storage itself -, so it sets the state
of the data set - complete, incomplete, or unverified when the source system has no count of its own - and
keeps the import record. The storage keeps the record with the data set,
the reporter hands the state on with every answer, the viewer shows it on every view.

**Example**:

```
import 2026-10-23T14:02:11Z  by m.fischer
  source system codebeamer, tracker 4711, revision 3812
  converter     converter-trace v1.4.0, configuration acme-codebeamer v7
  data set      release-2.1
  counted       requirement: source system 1200, read 1000, refused 0, stored 1000
                link parentOf: source system 3400, read 2890, refused 0, stored 2890
  refused       -
  fingerprints  1000 compared, 0 differ
  state         incomplete  (requirement -200, link parentOf -510)
```

**Why**: the record carries the trace of a report past the data set to the source system and its
revision (REG_FDADI_1), it is the audit trail of a change of data (REG_CFR21-11_1), and it is the evidence that
errors of an import are detected (REG_ISO26262-8_1, REG_IEC61508-3_1, REG_DO178C_1, REG_DO330_1).

### ARCD_342 Original and derived values (SYS_11)

**Decision**: the storage always keeps the original as read from the source system. A derived value
is never the original and is kept beside it under a name of its own, with a
prefix: `M` for a value mapped - unified, translated or adapted to the model; where the original
is empty, the mapped value of the parent -, `I` for an intermediate form, only for the status, where
the original has to be transformed before it can be mapped. The converter or extractor-trace
hands the derived values to the storage beside the original, and either may be empty; the storage
stores them as they are handed. When a rule changes, the derived values can be made again on the
stored data set, back in time, so that the data need not be fetched from the source systems
again - a requirement that follows from this architecture, not from a need (ARC_50). No subsystem
realizes it yet: one that reads the stored data set, makes the derived values again and stores
them.

**Example**: the source system says `Status = 'im Review'`; extractor-trace hands it
and beside it `MStatus = 'review'`; the storage keeps both. A status kept per platform -
`Status = "status_platform-1 = in Review_Vendor` / `status_platform-2 = open"` - is first transformed
into `IStatus = "platform-1 = in Review` / `platform-2 = open"`; `MStatus` is then `review` when the
filter selects platform-1, made for the filter set where it is not stored. A software requirement
without a safety class under parents of ASIL B and QM keeps `Safety` empty and gets
`MSafety = 'ASIL B'`; its test case and test result get `MSafety = 'ASIL B'` as well.

**Why**: what is stored can be compared with the source system (SYS_25) and stays original (REG_FDADI_1).
Where the evidence is that every requirement was classified by a person, the report shows
`Safety`, not `MSafety`; where the evidence is that nothing falls out of a filter, it shows
`MSafety`. A change of a rule needs no new import. Only a derived value that is stored can be
checked for plausibility - the reporter finds an original `Safety = 'QM'` under a parent
with `MSafety = 'ASIL D'` in its analysis (SYS_70); the import reads the data as it is.

**Rejected**:

- the reporter derives the values when it answers, and nothing derived is stored. It keeps the
  rule in one place and the storage plain, but a derived value then exists only in an answer:
  it cannot be checked for plausibility, compared between two reports, or shown to an auditor
  as what the report was made from.
- the storage derives them in a view of the database. It binds the rule to the database, and the
  data file (SYS_21) would need the rule a second time.

### ARCD_343 Configuration instead of code for the customer (SYS_22)

**Decision**: what differs from customer to customer - the customized attributes of an
attribute-based system and the values to be mapped - is a configuration file, read by one
general mechanism: the converter for the attributes, the converter and extractor-trace for
the values. Only what a configuration cannot say goes into code of its own, in a private repo per
system and customer, such as converter-doors-acme.

**Example**: one customer keeps the safety class of a requirement in the DOORS attribute
`ASIL_Rating`, another in `Safety Level`, with the values `QM, A, B, C, D` or `none, ASIL A, ...`.
Two configuration files map both to `Safety` and their values to `MSafety`; the code is the same.

**Why**: the formats of a customer are proprietary and must not reach the public repos. A
configuration stays with the customer; the mechanism stays public and is tested once for all.

**Rejected**: a converter in code per system - the proprietary formats would be in code, and the
same mechanics would be written once per system.

### ARCD_344 Identity (SYS_39)

**Decision**: treporting keeps no users and no passwords of its own. It takes the identity from
what the organization already has: preferably from a proxy in front of it that authenticates the
user and hands the identity and the groups on - transparent, treporting needs no logic of its
own for it -, and where possible from the identity provider of the organization over a standard
protocol (OIDC). The organization maps its groups to the roles of treporting by configuration.

**Example**: a supplier runs treporting in its own network; its people log in everywhere with
their company account. When someone leaves, the one account is locked, and treporting is closed
to them at the same moment - there is nothing to lock in treporting.

**Why**: we do not know how others manage their users, so treporting fits into what is there
instead of bringing a second management. A proxy keeps that entirely outside treporting.

**Rejected**: a user management of its own in treporting - a second place to lock an account,
and the duty of keeping passwords.

### ARCD_345 Sources of the configuration

**Decision**: the configuration is taken from a file, from the command line and from an
environment variable, each part from any of them; operation-manual.md says which way is preferred
for which part.

**Example**: the organization, the projects with their repositories and the libraries of each
release stand in one file, the same for every run; the repository and the tag of one run are
given on the command line; the token of the system is given in an environment variable.

**Why**: in practice no single way serves every part: what holds for many runs belongs in a
file, what changes with each run on the command line, and a secret is best kept out of both,
where a file is kept in a repository and a command line is shown by `ps`.

**Rejected**: one way only - a file alone has to be written again for every run, a command line
alone repeats the same settings in every run and shows a secret.

## Allocation

Which subsystems a system requirement stands on follows from its requirements of the architecture
and their `component` in [system-architecture.yaml](system-architecture.yaml).

## Open

- `treporting = 4_selfhosted` - **Licensed features**: not decided where their source lives and how
  the licence of an installation is proved. None exists yet. They would be in the product, checked
  per route - role, rights, licence -, under the Elastic License 2.0, in a directory of their own
  per repo.
- `treporting = 1_demo` - **Repos**: the repo connector, with a connector per system, is not
  created yet. reporter-annotations becomes the package annotations of extractor-trace.

- `treporting = 1_demo` - **Interfaces**: the sections of ARC_17 to ARC_19 are not written yet;
  of ARC_13 only the part of extractor-trace.
  ARC_11 describes the routes there are; no route answers yet the findings of the plausibility
  check (SYS_71), the states of the code (SYS_77), a report of the views chosen (SYS_85), or the
  record of what users did (SYS_90).

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-10-30 | - | #327 | Claude Opus 5.5 and Mathias Fischer, authors; Mathias Fischer, reviewer |
| 2.1.1 | 2026-10-30 | System architecture; Decisions | #334 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-11-12 | Links to specs-and-deploy, from the repo of its own | specs-and-deploy#640 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-11-13 | specs-and-deploy is named specs-and-deploy-process | specs-and-deploy-process#641 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-11-13 | The allocation: r4 gone | treporting/specs-and-deploy-process#653 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-11-17 | Keys without a leading zero | specs-and-deploy-process#679 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-11-18 | A subsystem is a folder of a code repo or a repo of its own | #26 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-11-19 | Where a subsystem lives is the field repo of its element; Table subsystems: no short forms | #28 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-11-20 | The rule that tells a subsystem from a component; storage-trace; the folder of a subsystem | #30 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-11-21 | Source system, not source; the interface StorageSource | #33 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-11-21 | Requirements of the architecture; the modes of operation; Interfaces, with ARC_12 | #34 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-11-21 | The interface ARC_11 REST API: its routes and its requirements | #37 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-11-21 | The interface ARC_12 StorageSource: what goes across and its requirements | #37 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-11-21 | ARCD_3: the requirement it made possible is ARC_50 | #39 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 15.1.1 | 2026-11-21 | The MCP server: the subsystem ARC_51 and its interface ARC_52; ARC_11 serves it too | #45 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 16.1.1 | 2026-11-21 | ARC_52: its requirement ARC_53, one tool per view | #60 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 17.1.1 | 2026-11-22 | ARC_52: its requirement ARC_54, the limit on the rows of an answer | #62 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 18.1.1 | 2026-11-22 | ARC_52: its requirement ARC_55, the organization; ARC_11: its requirement ARC_56, the newest baseline | #64 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 19.1.1 | 2026-11-22 | ARC_5: extractor-content is a plug-in that an extractor-system starts | #66 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 20.1.1 | 2026-11-22 | The file-based way into the storage: the sections of ARC_14, ARC_15, ARC_16 and ARC_13, and their requirements ARC_57 to ARC_77 | #69 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 21.1.1 | 2026-11-22 | ARC_20: the configuration on both ways into the storage, its requirements ARC_78 and ARC_79, and the decision ARCD_6 | #68 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 22.1.1 | 2026-11-22 | ARC_5: extractor-content starts its packages as plug-ins | #72 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 23.1.1 | 2026-11-22 | ARC_5: its requirement ARC_80, the plug-ins | #74 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 24.1.1 | 2026-11-22 | the derived values are made by the converter or extractor-content and stored as handed: ARC_3, ARC_69, ARCD_3, ARCD_4; ARC_50 realized by no subsystem yet | #76 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 25.1.1 | 2026-11-23 | ARC_20: the storage takes nothing from the configuration any more | #89 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 26.1.1 | 2026-11-23 | ARC_12: the trace, the states, their counting and the maturity are the storage's | #92 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 27.1.1 | 2026-11-23 | The breakdown of a system requirement per subsystem with component and interface; ARC_12, ARC_13: logical; Allocation | #95 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 28.1.1 | 2026-12-02 | The generator as a subsystem of its own: generator-trace, ARC_291, with the interface ARC_292 to the storage | #106 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 29.1.1 | 2026-12-03 | ARC_11: the REST API in rest-api.json | #107 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 30.1.1 | 2026-12-03 | ARC_56: the newest release for PUT /configuration only | #107 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 31.1.1 | 2026-12-03 | Two forms of the name of a subsystem, one meaning: reporter-trace and trace/reporter | #118 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 32.1.1 | 2026-12-03 | ARC_12: the table with every requirement on StorageSource that hands an item; every item of data one of ARC_21 | #57 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 33.1.1 | 2026-12-05 | extractor-SYSTEM becomes connector-SYSTEM in the repo connector, extractor-content becomes extractor-trace; the two forms of a name for the repo connector | #128 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 34.1.1 | 2026-12-05 | connector-git becomes connector-github, the system GIT GITHUB | #130 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 35.1.1 | 2026-12-05 | each interface named by its kind, then who offers it and who uses it; the heading of its section the name alone | #137 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 36.1.1 | 2026-12-05 | viewer-connector and reporter-connector, their interfaces ARC_296 and ARC_297, to show what a source system holds | #132 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 37.1.1 | 2026-12-07 | extractor-trace also asks over ARC_297; the content of a file chosen goes to extractor-trace over ARC_15, not to reporter-connector and viewer-connector; revisions, not the commits of a branch | #148 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 38.1.1 | 2026-12-07 | the baselines and the content of a system with examples for GIT, GITHUB and SVN | #150 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 39.1.1 | 2026-12-07 | the connector logs in as the system asks (ARC_310) and hands a file with its attributes (ARC_311); ARC_14 without tags and branches | #152 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 40.1.1 | 2026-12-07 | folder, not directory, in ARC_57 and ARC_298; a property of a file or folder in ARC_311 | #154 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 41.1.1 | 2026-12-07 | a read leaves no trace in the system: ARC_60, ARCR_1 and ARC_14 | #156 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 42.1.1 | 2026-12-07 | Table source: the design technique of a test case (ARC_312) | #160 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 43.1.1 | 2026-12-10 | Table source: the priorities and the safety classes of a project in their order (ARC_318) | #164 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 44.1.1 | 2026-12-10 | ARC_323: the extractor hands the information to a running reporter, POST /import | #168 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 45.1.1 | 2026-12-11 | ARC_323: the import per kind of object, as the extractor writes the storage | #173 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 46.1.1 | 2026-12-11 | ARC_323: test procedures as a kind of their own, a library named empty | #175 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 47.1.1 | 2026-12-11 | The connector gives access only, extractor-trace runs the extraction: ARC_62 to ARC_64, ARC_79 and ARC_85 to extractor-trace, ARC_78 obsolete beside ARC_283; ARC_20 is read by extractor-trace alone, the converter takes its configuration over ARC_19; the sections of ARC_15, ARC_20 and ARCD_6 | #177 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 48.1.1 | 2026-12-11 | ARC_20: configuration.schema.json names for each repository its system and its address there | #179 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 49.1.1 | 2026-12-11 | ARC_82, ARC_132, ARC_183, ARC_250: started with the start options and in the modes of operation described for them; ARCD_6: operation-manual.md | #181 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 50.1.1 | 2026-12-11 | ARC_20: configuration.schema.json without required releases; a library where a run names it | #183 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 51.1.1 | 2026-12-11 | FILE a file-based system, its connector connector-file | #185 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 52.1.1 | 2026-12-12 | connector-configuration and connector-process, subsystems in the repo connector: ARC_326, ARC_327; ARC_80 to connector-process; ARC_20 read by connector-configuration | #187 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 53.1.1 | 2026-12-12 | ARC_11: GET /configuration/priorities in rest-api.json and in the table of routes | #190 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 54.1.1 | 2026-12-12 | ARC_12: ARC_328 read only and ARC_329 errors, requirements of the storage | #192 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 55.1.1 | 2026-12-14 | ARC_12: ARC_38, ARC_46 and the table of what goes across say rproject; rest-api.json: the bars per release of the rproject | #196 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 56.1.1 | 2026-12-14 | ARC_11: GET /configuration/baselines takes the lproject, in rest-api.json and in the table of routes | #198 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 57.1.1 | 2026-12-14 | ARC_16: ARC_66 says how many links read have an end that is missing | #200 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 58.1.1 | 2026-12-15 | ARC_296: the source systems named, ARC_330 and ARC_331 | #209 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 59.1.1 | 2026-12-17 | ARC_292: the requirements on generator-trace for sizes, ARC_332, and the complete tree, ARC_333 | #220 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 60.1.1 | 2026-12-17 | ARC_54 names ARCR_2, answers an assistant can read, in place of its rationale; ARC_56 without a rationale beside its uplink | #219 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 61.1.1 | 2026-12-17 | ARC_16: ARC_66 says each link read whose end is missing, with the id and the status of its source and of its target | #222 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 62.1.1 | 2026-12-18 | BITBUCKET and CONFLUENCE file-based systems; connector-jira, connector-confluence and connector-bitbucket in the repo connector | #229 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 63.1.1 | 2026-12-18 | ARC_323: PUT /import/baselines/filters, the reporter works out the filter values of the baselines of a release | #227 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 64.1.1 | 2026-12-18 | rest-api.json is rest-api-trace.json, the contract of ARC_11 and ARC_323; ARC_296: rest-api-connector.json | #234 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 65.1.1 | 2026-12-18 | ARC_20: a column of the head names one prefix or several, e.g. ARC, ARCR and ARCD of r3 | connector#56 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 66.1.1 | 2026-12-18 | ARC_16: ARC_334, extractor-trace hands the object code of the object code report | #237 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 67.1.1 | 2026-12-18 | One way for every system: its connector hands extractor-trace, converter-trace between the two where data are converted; ARC_13 from extractor-trace alone, ARC_15 from converter-trace too; ARC_20: JIRA a system of a repository | #238 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 68.1.1 | 2026-12-18 | ARC_20: an lproject names files of its repository outside its folder, in configuration.schema.json | #244 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 69.1.1 | 2026-12-19 | ARC_14: ARC_335, a connector keeps to the rate limit of its system | connector#77 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 70.1.1 | 2026-12-19 | ARC_20: the object code report lies below the folder of its subsystem, no longer named as a file outside it | #247 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 71.1.1 | 2026-12-19 | ARC_296: ARC_331, viewer-connector changes a source system too | connector#111 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 72.1.1 | 2026-12-19 | ARC_296: changing a source system in rest-api-connector.json - PATCH /systems, and the system being changed on POST /connect | #254 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 73.1.1 | 2026-12-20 | ARC_296: the routes of Bitbucket, Confluence and Jira in rest-api-connector.json, and 502 as the json the reporter sends | #255 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 74.1.1 | 2026-12-20 | ARC_19: ARC_336 and ARC_337, connector-SYSTEM hands each item with its attributes unmapped and with its links; the links in the contract of ARC_19 | #231 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 75.1.1 | 2026-12-20 | ARC_296: 400 of JFrog and SVN in rest-api-connector.json as the json the reporter sends | #260 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 76.1.1 | 2026-12-20 | ARCR_1, ARCR_2 renamed to ARCR_338, ARCR_339 and ARCD_1 to ARCD_6 to ARCD_340 to ARCD_345: a number appears once in its document | #268 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 77.1.1 | 2026-12-21 | Table routes: GET /maturity/components takes kind, not level, as rest-api-trace.json says | #47 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 78.1.1 | 2026-12-22 | sc1 a level of the source code, not a code coverage level | #288 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 79.1.1 | 2026-12-22 | ARC_16: object code at the level of object code, built from its function of the source code | trace#388 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 80.1.1 | 2026-12-24 | ARC_77: a data set of each size, within the time given for its size | #300 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 81.1.1 | 2026-12-25 | ARC_11: every answer comes as JSON, no longer as CSV (ARC_36) | trace#480 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 82.1.1 | 2026-12-29 | ARC_20: each level of the head names the paths of its files, in configuration.schema.json (ARC_353) | connector#169 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 83.1.1 | 2026-12-29 | ARC_323: PUT /import/requirements/unit, the unit of requirements written already, once their code is linked | #334 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 84.1.1 | 2026-12-30 | ARC_11: below on /maturity/requirements and /maturity/features, the filter on the objects below the rows as well | trace#582 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 85.1.1 | 2026-12-30 | ARC_323: PUT /import/code/coverage, the coverage of code written already, once the coverage report is read | #337 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 86.1.1 | 2026-12-30 | ARC_353: each file a work product on the level d1, what it holds on the level of its paths | #341 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 87.1.1 | 2027-01-01 | ARC_353: each file a work product on the level of its paths, of the kind of that level, on d1 where no other level names it | trace#632 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 88.1.1 | 2027-01-01 | ARC_353: a file on d1 of the category its own type names, else the one the configuration names for its path, else Document | trace#638 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 89.1.1 | 2027-01-01 | ARC_20: d1 names categories by the paths of its files, in configuration.schema.json (ARC_353) | trace#638 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 90.1.1 | 2027-01-02 | ARC_353, ARC_20: every level names categories by the paths of its files. | trace#638 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 91.1.1 | 2027-01-02 | ARC_353: a Markdown file is named by its first heading, any other file by its file name with its extension. | trace#634 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
