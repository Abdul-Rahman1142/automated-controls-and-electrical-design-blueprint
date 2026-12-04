# Automated Controls and Electrical Design Blueprint

This repository defines the schemas, vendor-neutral libraries, and rules that will let a tool turn a client's structured requirements into a checked, vendor-neutral electrical and controls design, and later turn that design into vendor-specific products and PLC code. It is the design blueprint subdivision of a larger personal project called Axiom: the piece of Axiom that defines what a design is, how it is checked, and how it is represented before any vendor-specific step happens.

## Problem and audience

Manual electrical and controls design is slow. An engineer builds a one-line diagram, a panel layout, and a control narrative by hand, then checks each one against multiple standards by memory or by paging through paywalled documents. The result is usually locked to whatever vendor's software was used to draw it, which makes it hard to reuse, hard to hand off, and hard to re-check later.

This repository is for the author's own future use first, and for anyone else doing early-stage electrical and controls system design who wants a vendor-neutral starting point that can be checked against standards before it is committed to one vendor's ecosystem.

## Status

This project is in the design and blueprint phase. Nothing is built yet beyond documentation, JSON schemas, and seed library data. There is no calculation engine, no rules checker, and no vendor integration of any kind yet. Everything in this repository today describes what will exist, not what runs today.

## Architecture

```mermaid
flowchart LR
    REQ[Requirements intake]
    LIB[(Vendor-neutral libraries)]
    CALC[Calculation engine]
    CHK[Rules and standards checker]
    DOC[Document outputs]
    VEN["Vendor layer (v2)"]
    CODE["Code and HMI generation (v3)"]

    REQ --> CALC
    LIB --> CALC
    LIB --> CHK
    CALC --> CHK
    CHK -- violations found --> CALC
    CHK --> DOC
    CALC -. feeds .-> VEN
    VEN -. feeds .-> CODE

    classDef future stroke-dasharray: 4 3
    class VEN,CODE future
```

The six layers, in the order they will be built:

1. Requirements intake: takes a client's structured requirements and turns them into a form the rest of the pipeline can use.
2. Vendor-neutral libraries: defines component classes (contactors, breakers, drives, and so on) without tying any of them to a specific manufacturer or part number.
3. Calculation engine: runs the actual electrical and controls math (loads, sizing, voltage drop, short circuit, and similar calculations) against the requirements and the libraries.
4. Rules and standards checker: checks the calculated design against engineering rules drawn from standards, and sends violations back to the calculation engine for correction.
5. Vendor layer (v2): maps the vendor-neutral design onto real, purchasable products from specific manufacturers. Not built yet.
6. Code and HMI generation (v3): generates PLC code and HMI screens from the vendor-mapped design. Not built yet.

Document outputs sit after the checker: once a design passes its checks, it can be rendered into drawings, schedules, and reports.

## Repository map

- `README.md`: this file.
- `docs/`: design documents, numbered `00` through `10`, plus `reading-plan.md`, which is a guided tour through them in a suggested reading order.
- `diagrams/architecture.mmd`: the source file for the architecture diagram shown above.
- `schema/`: four JSON Schema files that define the shape of a requirement, a component class, a rule, and a product.
- `library/classes/`: twelve vendor-neutral component class definitions, written as YAML, that seed the component library.
- `rules/examples/`: four example rule records that show how a rule is structured before the rules checker exists to run them.
- `.gitignore`: standard ignore rules for the repository's working files.

## Key design decisions and limits

**Vendor-neutral first.** The library holds one entry per component class (for example, "three-pole molded-case circuit breaker"), never one entry per manufacturer part number. This keeps the design and the rules checker independent of any single manufacturer, so a design built against this library is not locked to one vendor's catalog from the start. Vendor-specific products are only introduced later, in the vendor layer.

**The professional engineer sign-off boundary.** In the United States, most commercial and public electrical design work needs review and stamping by a licensed professional engineer before it can be built or permitted (clause to be verified for the exact scope of this requirement by jurisdiction). This tool is meant to draft a design and check it against known rules, so a human reviewer has less manual checking to do. It is not meant to replace that professional review, and it never will. A licensed professional stays accountable for any design that comes out of this pipeline.

**Vendor-neutral code generation is only partly automatable.** Core control logic, meaning the sequencing and interlocking that expresses what the process should do, tends to port reasonably well from one PLC vendor to another. Hardware configuration, I/O addressing, and vendor-specific data types do not port the same way, and will need a separate adapter per vendor (for example Beckhoff TwinCAT 3, Siemens, or Rockwell). Any claim in this repository about how a specific vendor's tool imports or exports code (PLCopen XML, Rockwell L5X, or similar) is marked "to be tested" unless it has actually been verified.

**Standards are paywalled and edition-specific.** Standards such as NEC, IEEE, IEC, and ISA documents are not freely redistributable, and their requirements change between editions. This repository paraphrases standards content and cites it by standard name and edition only (for example, "NEC 2023"), rather than reproducing their text. Where an edition is not confirmed, it is marked "edition to be confirmed." Where a specific clause number or numeric limit is not confirmed, it is marked "clause to be verified" or "value to be verified" rather than guessed.

## See also

For a guided tour of the design documents, start with `docs/00-overview.md` and `docs/reading-plan.md`.
