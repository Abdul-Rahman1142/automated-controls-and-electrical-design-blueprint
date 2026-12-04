# Requirements Intake

Requirements intake is the first layer of the design pipeline. It captures what a client needs before any calculation, standards check, or component selection happens. Nothing in this layer is vendor-specific or standards-specific. It only records the client's needs, not the engineering response to them.

## The five field categories

Every requirement captured during intake falls into one of five categories. Each category groups a different kind of fact about the project.

- **Loads.** What has to be powered or controlled. Example fields: load name, rated power, voltage, phase, duty cycle.
- **Process.** What the equipment is doing, independent of the electrical design. Example fields: process variable (for example tank level or line speed), setpoint or operating range, interlock condition.
- **Site.** Where the equipment will be installed, and the physical conditions it has to tolerate. Example fields: site elevation, ambient temperature range, available utility voltage.
- **Constraints.** Limits the design has to respect that are not technical requirements by themselves. Example fields: budget ceiling, preferred vendor, space envelope.
- **Deliverables.** What documents or outputs the client expects at the end of the project. Example fields: which documents are required (for example single-line diagram, panel layout), delivery format, revision or approval milestones.

These five categories are not a ranking. A constraint is as binding on the final design as a load value is. The categories exist so intake data stays organized and so later stages of the pipeline can ask for "all site requirements" or "all deliverables" without searching through an unstructured list.

## The requirement ID scheme

Every requirement captured during intake gets a unique, stable ID. The exact shape of a requirement record, including the ID pattern, is defined in schema/requirement.schema.json; that file is the source of truth, not this document.

The ID exists for one reason: traceability. Once a requirement has an ID, every later step in the pipeline, a calculation, a standards rule check, a component selection, can cite that ID instead of restating the requirement in its own words. If a voltage drop calculation assumes a certain supply voltage, it cites the requirement ID that supplied that voltage. If a rule check flags a conductor size, it cites the load requirement that drove the sizing. This citation chain is what lets someone, months later, ask "why was this breaker sized this way" and get back to the original client requirement, not just a calculation result with no origin.

Without stable IDs, that chain breaks. A requirement that gets rewritten or renumbered loses its downstream references, and anything that cited it becomes untraceable. The ID has to stay stable for the life of the requirement record, even if its status or value changes later.

## Requirement status

Each requirement carries a status: draft, confirmed, or superseded.

- **Draft** means the requirement has been captured but not yet signed off by the client or the responsible engineer.
- **Confirmed** means it has been signed off and can be used as the basis for calculations and selections.
- **Superseded** means a later requirement has replaced it. The superseded record is not deleted; it stays in place so the history of what changed, and when, is not lost.

Status matters because it drives re-checking. If a confirmed requirement is later superseded, for example the client changes an available utility voltage after a single-line diagram was already drawn, everything downstream that cited the old requirement's ID needs to be re-checked against the new value. Without a status field, there is no reliable way to know which downstream work is now stale.

## Scope of this layer

Requirements intake is deliberately vendor-neutral and standards-neutral. It does not reference a target automation vendor, a code edition, or a specific component. It records only what the client needs. How that need gets met, which standard governs it, which vendor's platform implements it, is decided in later stages of the pipeline, not during intake. For the exact field definitions, types, and constraints on a requirement record, see schema/requirement.schema.json.
