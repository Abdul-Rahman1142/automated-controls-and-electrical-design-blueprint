# Roadmap

This roadmap assumes a part time pace of roughly 10 hours a week. Durations below are rough estimates based on that pace, not firm commitments. Actual pace will vary with available time and with what is learned while building earlier phases.

The roadmap is split into six phases. The first four phases cover the core of the project: the vendor neutral class library, the schemas, the requirements intake structure, the calculation engine, and the rules checker. The last two phases extend the project into vendor specific code and HMI generation, and their durations are not yet estimated.

## Phases

| Phase | Duration (estimate) | Delivers |
|---|---|---|
| 1. Libraries and schema | 4 to 6 weeks | Vendor neutral class library and the core JSON Schemas. |
| 2. Requirements intake | 2 to 3 weeks | Structured intake fields and a traceability scheme linking requirements to downstream artifacts. |
| 3. Calculation engine | 6 to 8 weeks | First four calculation types: load calculations, short circuit calculations, voltage drop calculations, and cable and breaker sizing. Verified against textbook examples. |
| 4. Rules checker | 4 to 6 weeks | Rule record format and the first batch of encoded standards checks. |
| 5. Version two, vendor layer | not yet estimated | Product records and vendor selection logic for Beckhoff, Siemens, and Rockwell. |
| 6. Version three, code and HMI generation | not yet estimated | Vendor neutral IEC 61131-3 code generation and HMI generation. |

## Notes on the estimates

Phases 1 through 4 form version one of the project. Together they are expected to take somewhere in the range of 16 to 23 weeks at the stated pace, though this range will shift as work proceeds.

Phases 5 and 6 do not have firm duration estimates. Their scope depends heavily on how phases 1 through 4 turn out, including which parts of the class library and schema need rework once real calculations and rule checks are running against them. Estimating phases 5 and 6 now would be guessing, so no numbers are given. They will be estimated once version one is far enough along to show what the vendor layer and the code generation layer actually need from it.

## Status of this document

This roadmap is a planning aid, not a project plan with committed dates. It exists to set rough expectations for pace and sequencing, and to make the dependency between the early phases and the later ones explicit. Expect the phase boundaries, the order of work within a phase, and the duration estimates to change as the project moves forward. When a phase slips or its scope changes, this document should be updated rather than treated as binding.
