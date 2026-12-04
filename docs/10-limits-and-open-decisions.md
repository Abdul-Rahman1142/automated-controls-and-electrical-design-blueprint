# Limits and Open Decisions

This document exists to set expectations correctly. It is the most important document in this repository for anyone deciding how much to trust the tool's output. Read it before relying on anything else here.

## Limits

In the United States, most commercial and public electrical design work legally needs a licensed professional engineer (PE) to review and stamp it before it can be used. This tool is built to help draft a design and check it against rules and standards, not to replace that licensed review. A human professional engineer stays accountable for the final design, and that accountability cannot be delegated to this tool or to any automated process built on top of it.

Brand-neutral code generation is only partly automatable. Core control logic, the sequencing, interlocks, and state machines that describe how a process should behave, tends to port reasonably well across vendors, because the underlying logic is independent of any one platform. Hardware configuration, I/O addressing, and vendor-specific data types do not port as cleanly. Each of these needs its own per-vendor adapter, written and maintained separately for each target platform (for example Beckhoff TwinCAT, Siemens, or Rockwell), and none of this can be fully generalized into a single brand-neutral layer. Expect ongoing per-vendor work, not a one-time abstraction that solves the problem for every platform at once.

Engineering standards referenced throughout this repository, including NEC, IEEE, IEC, ISA, eCl@ss, ETIM, and others, are paywalled and tied to specific editions. This repository never reproduces their text. It cites by standard name and edition only, and specific clause numbers and table numbers are marked "clause to be verified" wherever they have not been independently confirmed against the actual purchased standard. Treat any clause or table number that is not marked this way as provisional until it has been checked against the real document.

## Open decisions

**Classification backbone.** The component library needs a primary classification scheme that assigns each class entry its ID and structure. The candidates are IEC 81346, ISA-5.1, IEC 61360, and eCl@ss or ETIM. This has not been decided. Whichever scheme is chosen as the primary backbone, the others would likely still be mapped onto it rather than used as an equal, parallel system. This matters because it affects every class entry's ID scheme, and changing the backbone later means re-keying the library rather than making a local edit.

**Data store and file format.** The version one seed data uses YAML files validated against JSON Schema. Whether that remains the long-term store, or whether the library and rules eventually move to a database or another storage format, is undecided. This matters because the choice affects how rules are authored, how the library is queried, how changes are reviewed, and how much rework is needed if the format changes after content has already been written against it.

**Scope for version one.** It is undecided whether version one should target a single facility type first, for example a data center power plant or a small industrial process skid, to narrow scope, or whether it should stay general purpose from the start. This matters because narrowing scope lets the library and rules go deeper and get tested against real cases sooner, while staying general purpose avoids an early structure that has to be reworked later if it turns out to be too specific to one kind of facility.

## Running list of items to verify

Every "clause to be verified" or "value to be verified" marker used anywhere in this repository, across docs, library seed data, and rule examples, should eventually be collected and resolved here, in one place, so there is a single list to work through against the actual purchased standards. As of this writing, that collection has not yet been done. This section is a placeholder for that future work, not a completed list.
