# System requirements (r2)

What treporting has to do, seen as one box - viewer, reporter and storage together. A requirement
names as uplinks the user needs (r1), the regulatory requirements and the decisions of the
architecture (`ARCD_n`) it comes from. Where none stands above it - a requirement derived from the
view of the system - it gives its rationale instead (ISO/IEC/IEEE 29148, 5.2.8). Every need and
every regulatory requirement that treporting realizes has at least one requirement. How the
system does it is left to the architecture (r3). The document is written for whoever derives the
architecture (r3) and the tests from the requirements.

The requirements themselves - ids `SYS_n` - are in [system-requirements.yaml](system-requirements.yaml),
in the format of [formats.md](https://github.com/treporting/specs-and-deploy-process/blob/main/formats.md); this file holds what explains them.

Each feature is named by a short keyword - the field `feature` of a requirement. A
requirement carries the functions of the needs it comes from - the classes of `user-needs.md`.

## Features

**Table features** - each feature, and when a requirement belongs to it

| Feature | A requirement belongs here when it is about |
|---|---|
| Trace | the links between the levels, their gaps and states per release |
| Filter | narrowing a view, and carrying what it narrows by down the trace |
| Hazards and threats | the trace of a hazard or a threat over its measures to test results |
| Standards | the clauses of a standard, or the vocabulary of a process reference model |
| Baselines | baselines, releases and libraries, and what changed between them |
| Structure | how a project is split into its parts - subsystems, components and units |
| Provenance | which data set, revision and build an answer comes from; keeping data sets apart |
| Integrity | whether an import read everything, and read it right - see the section below |
| Errors | an unknown value, a refused request or a figure, so that it is not misread |
| Export | taking tables, charts and records out |
| Usability | finding one's way, and seeing that data is still loading |
| Operation | installing, updating and running it |
| Access | who may see and do what: identity, roles, the data granted |
| Audit | who did what and when: the records and how long they are kept |
| Maturity | how maturity is computed - see the section below |
| Performance | size, time, memory and the number of users - see the section below |
| Constraints | a duty set from outside, not asked for by a role |
| Licensing | licensed features - see the section below |
| Configuration | mapping the data of a customer by configuration |
| Content | what a source system holds, before it is imported |
| Delivery | what comes with a release: SBOM, secure default, security fixes |
| Derived values | values derived from those read |
| Plausibility | rules of plausibility and their findings |
| Verification | the verification - see the section below:<br>- the verification method of a requirement<br>- the design technique of a test case<br>- the status and reviews of a work product<br>- the findings of the customer and their evaluation |

## Integrity

treporting controls nothing, but it can fail to show a gap (tool impact TI2 in ISO 26262-8,
clause 11). Whether it has to be qualified depends on how surely its own errors are detected: with
high confidence (TD1) the tool confidence level is TCL1 and no qualification is needed. IEC 61508
(class T2) and DO-330 argue alike. The requirements of this feature are what makes errors of an
import detectable.

The check has to be independent of the reading: a converter that counts what it reads shares every
error of the reading with its count. So the source system is counted by a way of its own, and the storage
is counted after the import, not by the converter. Four levels together give the evidence:

| Level | What | Finds |
|---|---|---|
| A. reconciliation at every import | count at four points - in the source system by a query of its own (the object count of a DOORS module, the total of a codebeamer query, a `git grep` for `@implements`), read, refused with a reason, stored; source system = read + refused, read = stored; per kind of object, per type of link, per state | missing objects, missing links, states counted wrong |
| B. content check | a fingerprint of the fields that matter, per object, on the side of the source system and on the side of the storage | attributes swapped, links to the wrong object, an unknown value turned into zero or empty |
| C. known-answer test per release | data sets of known content, with faults built in - missing objects, missing links, unknown values, spellings that differ; every fault has to be reported | that the checks find what they are for - the evidence for TD1 |
| D. reference edgedb | treporting reads its own repos; the expected counts come independently from git | real data instead of generated |

Equal counts do not prove the content right - that is level B. That the checks find anything at all
is shown by level C only.

## Maturity

The maturity of a requirement is how far it has got along the head, from its own level down: the
share of the steps of the chain it has reached. The number of steps is not fixed: each process
reference model has its own chain. Source code and object code have one step each, sc1 and oc1. A
level stands for a kind of code. Function and statement coverage are kinds of coverage measured on
that level, not levels of their own. The table shows, as an example, the chain of ASPICE; it has 27
steps of the V, so each step is about 3.7 %, and 29 with the two of risk, HARA and safety
goal. A step whose level is empty is skipped and the others count more, so that 100 % can always be
reached.

| Order | Object | ASPICE | Group |
|---|---|---|---|
| 1 | stakeholder requirement | SYS.1 | RG-SYS-R |
| 2 | system requirement | SYS.2 | RG-SYS-R |
| 3 | system architecture | SYS.3 | RG-SYS-R |
| 4 | the level system architecture and software requirement share | SYS.3=SWE.1 | RG-SYS-R, RG-SW-R |
| 5 | software requirement | SWE.1 | RG-SW-R |
| 6 | software architecture | SWE.2 | RG-SW-R |
| 7 | detailed design | SWE.3 | RG-SW-R |
| 8 | source code (sc1) | SWE.3 | RG-SC |
| 9 | object code (oc1) | build | RG-OC |
| 10 | test procedure, test case, test result of the unit test | SWE.4 | RG-SW-TC, RG-SW-TR |
| 11 | test procedure, test case, test result of the software integration test | SWE.5 | RG-SW-TC, RG-SW-TR |
| 12 | test procedure, test case, test result of the software qualification test | SWE.6 | RG-SW-TC, RG-SW-TR |
| 13 | test procedure, test case, test result of the system integration test | SYS.4 | RG-SYS-TC, RG-SYS-TR |
| 14 | test procedure, test case, test result of the system qualification test | SYS.5 | RG-SYS-TC, RG-SYS-TR |
| 15 | test procedure, test case, test result of the validation | VAL.1 | RG-SYS-TC, RG-SYS-TR |

## Modes of operation

treporting runs in one of four modes of operation - database, database with the reporter, file,
memory. They differ in where the data lies, and are set by the architecture: ARC_23 to ARC_28 in
[system-architecture.yaml](../architecture/system-architecture.yaml), described with the interface
ARC_12 in [system-architecture.md](../architecture/system-architecture.md).

## Performance

The non-functional requirements. Their figures are measured first on the prototype with generated
data, then set as targets; until then they read *open*. A requirement of another feature that
depends on a figure refers to the requirement here.

The sizes of a data set - small and medium as the generator's presets of the same name give them, large
as the target, about twice medium:

| Size | Requirements | Links | Test results | Baselines |
|---|---|---|---|---|
| small | 23,212 | 312,203 | 85,051 | 25 |
| medium | 195,841 | 2,829,594 | 756,835 | 130 |
| large | 400,000 | 5,700,000 | 1,500,000 | 260 |

## Licensing

Priority **later**: treporting has no licensed feature yet - everything is under Apache-2.0.
These requirements keep the way open for features developed for customers. A feature
meant to be licensed must not be published under Apache-2.0 before, or it stays free for good.

## Verification

Every requirement has a status - `draft`, `review`, `approved`, `obsolete` - and a verification
method after ISO/IEC/IEEE 29148. The review of a requirement checks the requirement itself
against criteria; the verification method says how its realization is shown to meet it.

## Open

- `treporting = 2_selfhosted` - **Figures**: the measured and the target figures in the tables of
  [Performance](#performance) are not known yet.
- `treporting = 4_selfhosted` - **Licensed features**: not known which there will be. None
  exists yet; everything is under Apache-2.0.

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-10-30 | - | #326 | Claude Opus 5.5 and Mathias Fischer, authors; Mathias Fischer, reviewer |
| 2.1.1 | 2026-11-11 | Feature Hazards and threats; classes instead of roles | #613 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-11-12 | Features Structure and Verification | #615 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-11-12 | Links to specs-and-deploy, from the repo of its own | specs-and-deploy#640 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-11-13 | specs-and-deploy is named specs-and-deploy-process | specs-and-deploy-process#641 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-11-13 | Feature Access; Audit keeps the records | specs-and-deploy-process#620 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-11-13 | Modes of operation | specs-and-deploy-process#621 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-11-17 | Keys without a leading zero | specs-and-deploy-process#679 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-11-21 | Integrity: source system, not source | #33 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-11-21 | Modes of operation: set by the architecture | #34 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-12-03 | Maturity: along the head, from the level of the requirement down; ASPICE as an example | #108 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-12-05 | Features: Content, what a source system holds | #135 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-12-07 | Features: Verification, the design technique of a test case | #158 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-12-13 | Maturity: the chain of ASPICE has 27 steps of the V, 29 with risk | #194 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 15.1.1 | 2026-12-22 | Maturity: one step for source code and one for object code, not one per kind of coverage | #288 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 16.1.1 | 2026-12-24 | Performance: the figures of the sizes small, medium and large | #300 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
