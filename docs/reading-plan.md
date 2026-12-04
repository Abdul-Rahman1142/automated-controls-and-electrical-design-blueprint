# Reading plan

This repo collects requirements, rules, schema, and seed data for an automated controls and electrical design workflow. It is documentation and data, not running software. This file gives a suggested reading order so a new reader does not have to guess.

## If you want the full picture

Read in this order:

1. README.md
2. docs/00-overview.md
3. docs/01-architecture.md
4. docs/02-requirements-intake.md
5. docs/03-libraries.md
6. docs/04-calculation-engine.md
7. docs/05-rules-checker.md
8. docs/06-vendor-layer.md
9. docs/07-code-and-hmi-generation.md
10. docs/08-documents-and-verification.md
11. docs/09-roadmap.md
12. docs/10-limits-and-open-decisions.md

This path covers every stage of the intended system, including stages that are planned but not built yet.

## If you only care about version one

Version one is the first working slice. Read in this order:

1. README.md
2. docs/01-architecture.md
3. docs/02-requirements-intake.md
4. docs/03-libraries.md
5. docs/04-calculation-engine.md
6. docs/05-rules-checker.md
7. docs/08-documents-and-verification.md
8. docs/10-limits-and-open-decisions.md

On this path, skip docs/06-vendor-layer.md and docs/07-code-and-hmi-generation.md on a first pass. Both describe later, unbuilt versions of the system (vendor-specific code and HMI generation), not version one.

## After the docs

Once the narrative docs make sense, look at schema/ and library/classes/ to see the actual data shapes behind the narrative: the schema defines the structure, and the library holds the component classes that fill it in.
