# User needs (r1)

What is needed from treporting, without naming a solution. The needs are the reason for the tool
itself. The document is written for everyone, above all for whoever derives the system
requirements (r2) from them.

The needs themselves - ids `UN_<function>_n` - are in [user-needs/](user-needs/), one file per
function, `user-needs/<function>.yaml`, in the format of [formats.md](https://github.com/treporting/specs-and-deploy-process/blob/main/formats.md); the field `function` of a need names its kind, the field
`feature` its class.

## Classes

**Decision**: a user need is grouped by the question it answers, its class - not by the role that
has it.

**Why**: roles differ from organization to organization. A need written for a role fits an
organization that has that role, and is missed by one that splits it or names it otherwise. The
question a need answers is the same in every organization.

**Rejected**: grouping by role (version 2.1.1 of this document) - one need belonged to several
roles, and the roles were those of one kind of organization. Grouping by activity - activities
differ from organization to organization as well.

Two kinds of class: what treporting answers about the data of a customer, and what treporting
itself has to be - the qualities of the product, after ISO/IEC 25010. The kind is the field
`function` of a need, the class its field `feature`. The classes are examples; a need may name a class of
its own, e.g. Content (UN_ANSWERS_41).

**Table classes** - each kind and examples of its classes, and the question their needs answer

| Function | Feature | Question |
|---|---|---|
| ANSWERS - what treporting answers | Status | How far has it got, what is open? |
| | Trace | What is linked to what? |
| | Compliance | Was it done as the standard and the process demand? |
| | Config | What belongs to which baseline, what changed? |
| | Scope | How are the data narrowed? |
| | Share | How does a result reach others? |
| QUALITIES - what treporting has to be | Evidence | Where does a figure come from, and can it be repeated? |
| | Safety | Does what is shown never mislead? |
| | Security | Are the data and the access protected? |
| | Operate | Does treporting run, can it be maintained, and does it fit the systems of a customer? |
| | Use | Is it understood without being told? |

Operate holds the needs of the class SETUP of version 10.1.1 of this document.

Each user need is in one class. A need names no role: it says what is needed, not who needs it.

## Safety and Security

**Safety** - what is relied on when deciding on what treporting shows. treporting controls
nothing, but a gap it hides can lead to a wrong release. The hazards behind these needs are in
`safety/hazard-and-risk-analysis.md`. If treporting gets a tool qualification, its analysis of the
tool's failures traces to these needs.

**Security** - the protection of the data and of the access to them. If treporting gets a threat
analysis, its threats share level h1 with the hazards (`safety/hazard-and-risk-analysis.md`).

## Terms

- **record**: in the user needs, what treporting keeps as evidence - the data read in, their history, and who did
  what and when. A record can name a person; what it keeps of a person is what UN_QUALITIES_14
  limits. The log that treporting writes while it runs is not a record (UN_QUALITIES_20).
- **finding**: something found wrong in a work product, such as a requirement, a test or code. Someone
  evaluates it: they decide whether it is a defect and what is to be done. The evaluation is written
  down somewhere. There are three kinds:
  - **of the customer**: made in the customer's process, by a review, an assessment or a tool such as a
    static analysis. It is kept in the customer's tools. treporting shows it and its evaluation, but
    makes and evaluates none (UN_ANSWERS_19, UN_ANSWERS_20).
  - **of treporting**: treporting finds it in the data of the customer, for instance a rule of
    plausibility that does not hold (UN_QUALITIES_3).
  - **of our own process**: a review of treporting finds it. It is not meant in the user needs.
- **report**: a document made of views of the data, to be read without the system. There are three
  kinds:
  - **of treporting**: treporting makes it of the views chosen, from the data of the customer
    (UN_ANSWERS_35, UN_ANSWERS_38, UN_ANSWERS_40).
  - **of the customer**: made in the customer's own process or tools. It is not meant in the user
    needs.
  - **of our own process**: made by our tools about treporting, such as a test report. It is not
    meant in the user needs.

  A report is not a record. A report is made from the data at one moment; a record is what
  treporting keeps as evidence.
- **head**: the row of headers of the trace of one project, in their order: the levels of its
  repositories one after another, those of the rproject first. Each header is a level
  of `levels.yaml` of specs-and-deploy-process, with the name the project gives it, such as `SR` or
  `SWE.4 TC`. Which levels a project has is not read from its repositories; the operator sets it
  with the import. Data of a level the head does not name is not shown, and is reported. A level
  the head has no header for is walked through: the trace shows what hangs below it.
- **level below**: for a requirement on `rN`, every requirement level `rM` of the head with
  `M > N`, not only `rN+1`. Whether that level holds objects does not matter: a head with r6 and
  no SA has a level below every SR.
- **last requirement level**: the `rN` of the head with the greatest `N`. The code is written under
  it. A requirement there misses no link, as there is no level below; it misses code. r7 in the
  head of product, r5 in that of process & tools.
- **gap**: a place in the trace where something is missing that the trace expects:
  - a link to the level below, where the head has one
  - a test, where the requirement is verified by test
  - a result of a test

  For example, SR_11 is verified by test but has no test case: the trace has a gap at SR_11. The
  opposite of a gap is covered.
- **maturity**: how far a requirement has got along the chain of the process in use (UN_ANSWERS_1).
  The chain is the head, from the level of the requirement down, such as SYS.2, SWE.1, SWE.3,
  SWE.4 TC and SWE.4 TR.
  A requirement reaches a step where it has an object under that header; a test result only where
  it passed. How the steps are counted is decided below the two tables.

**Table counting** - which steps of a row count

| | Option | SYS.2 | SYS.3 | SWE.1 | SWE.2 | SWE.3 | SC | SWE.4 TC | SWE.4 TR | SWE.5 TC | SWE.5 TR | SWE.6 TC | SWE.6 TR | ... | SYS_6 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | share: every step reached counts, wherever it stands | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | | | ✔ | | | 9/16 = 56 % |
| B | up to the first gap: the steps from the left until the first one missing | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | | | ✔ | | | 8/16 = 50 % |

**Table branches** - the maturity of a requirement with several branches below it

| Row | SYS.2 | SWE.1 | SWE.3 | SC | SWE.4 TC | SWE.4 TR | Branch |
|---|---|---|---|---|---|---|---|
| SYS_6 / SR_12 | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | 6/6 = 100 % |
| SYS_6 / SR_13 | ✔ | ✔ | ✔ | ✔ | | | 4/6 = 67 % |

| | Option | SYS_6 | What is lost |
|---|---|---|---|
| C1 | the weakest branch: a step counts only where every branch reaches it (SYS_48) | 67 % | nothing is hidden; one late branch holds the requirement back |
| C2 | the strongest branch | 100 % | the gap at SR_13 is shown as covered (UN_QUALITIES_3) |
| C3 | the average of the branches | 83 % | the gap at SR_13 is hidden in the mean |

**Decision**: B and C1. A step counts only up to the first gap of the row, and only where every
branch below the requirement reaches it. The rule is fixed; no user can choose another.

**Why**:

- UN_ANSWERS_1 asks how far a requirement has got along the chain; only what stands without a gap
  has got that far
- under A, a passed test result counts where something below it is missing: the figure does not
  measure what its label says (UN_QUALITIES_7)
- C1 hides no branch; C2 shows a gap as covered (UN_QUALITIES_3), C3 hides it in the mean
- a rule each user could choose would give the same figure a different meaning per project, and
  figures of two projects or two releases could no longer be compared

**Rejected**: A, C2 and C3, for the reasons above; the rule as a setting of the user.

## Open

`<empty>`

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-10-30 | - | #325 | Claude Opus 5.5 and Mathias Fischer, authors; Mathias Fischer, reviewer |
| 2.1.1 | 2026-10-30 | Safety of the product - PSF | #338 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-11-11 | Classes instead of roles; SAFETY and SECURITY instead of PSF; Terms | #590, #602 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-11-12 | Terms: finding | #614 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-11-12 | Terms: report | #617, #611 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-11-12 | Terms: gap, maturity | #619, #611 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-11-12 | Links to specs-and-deploy, from the repo of its own | specs-and-deploy#640 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-11-13 | specs-and-deploy is named specs-and-deploy-process | specs-and-deploy-process#641 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-11-17 | The needs in one file per function | #18 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-11-17 | Keys without a leading zero | specs-and-deploy-process#679 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-11-30 | Two functions, ANSWERS and QUALITIES, and the classes as their features; SETUP in OPERATE; new keys | #102 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-12-03 | Terms: head, level below, last requirement level; gap and maturity by them | #108 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-12-05 | The classes are examples; a need may name a class of its own | #133 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-12-14 | Terms: the head names the rproject | #196 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 15.1.1 | 2026-12-31 | Classes: each feature with a capital and then small letters, Trace and not TRACE | #333 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
