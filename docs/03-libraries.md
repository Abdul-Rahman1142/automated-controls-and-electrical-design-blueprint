# Vendor-Neutral Libraries

## Purpose

The library layer defines component classes, not products. Every entry describes a kind of component by its function, its connection points, and its limits. It does not describe a specific manufacturer's part number, a specific catalog item, or a specific firmware version. This is the design choice that keeps the whole system vendor-neutral through version one: a design can be built and checked entirely in terms of classes, and only mapped onto a specific vendor's product line later, as a separate step. If the library instead held one entry per product, the design would be locked to that vendor from the start, which is the opposite of what this project is for.

## Power classes

The power side of the library covers these classes:

- Generation
- Transformation
- Distribution (this covers switchgear, breakers, and buses)
- Conductors
- Protection
- Motors and drives
- Storage and UPS

## Controls classes

The controls side of the library covers these classes:

- Sensors
- Final elements (valves and actuators)
- Controllers (PLC or DCS)
- HMI
- Networks

## Safety instrumented systems are deferred

Safety instrumented systems are not part of the version one library. They are deferred because they carry their own certification and lifecycle requirements (safety integrity level ratings, proof testing, management of change) that are a separate discipline from the rest of this library. Folding them in now would mean either treating them with less rigor than they need, or holding up the rest of the library on a certification question that is out of scope for version one. They are left for a later version, once the certification and lifecycle requirements can be addressed properly.

## Required fields

Every class entry carries the same fields, matching the shape defined in `schema/component-class.schema.json`:

- **Function.** What the component does, in plain terms.
- **Ports.** Each connection point the component exposes, as electrical, signal, or mechanical, with a direction (input or output) on each.
- **Ratings and limits.** The numeric or categorical limits that bound how the component can be used.
- **Selection criteria.** What an engineer checks before choosing a component in this class for an application.
- **Governing standard.** The standard that applies to the class, cited by name and edition.
- **Failure modes.** The ways a component in this class is known to fail.
- **Test method.** How a component in this class is verified, in general terms.

The exact field shape lives in `schema/component-class.schema.json`. The seed data for each class lives under `library/classes/`.

## Classification alignment

Class names and property definitions are meant to align with existing classification standards: IEC 81346 for reference designations, ISA-5.1 for instrument identification, IEC 61360 for property definitions, and eCl@ss or ETIM for product classification. The goal is for the library to speak the same language as these standards rather than invent its own.

What is not yet settled is which of these standards is the primary backbone that the library's structure is built around, and which are only mapped onto it as secondary cross-references. This is an open decision, tracked in `docs/10-limits-and-open-decisions.md`, not a settled design.

## Licensing

Several of these classification standards are themselves licensed or paywalled, including portions of eCl@ss and ETIM content. The licensing status of each standard, as it applies to each class, is tracked as an open item and flagged in `docs/10-limits-and-open-decisions.md` rather than assumed.
