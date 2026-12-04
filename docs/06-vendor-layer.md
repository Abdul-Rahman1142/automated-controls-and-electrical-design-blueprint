# Vendor Layer

Status: not built yet. This document describes the intended design for version two. Nothing in this section exists in the repository today. Treat everything below as a plan to implement, not a description of working code.

## Purpose

Version one of this project works with abstract component classes only: ports, rating fields, and the logic that sizes a requirement. The vendor layer is the planned version two addition that connects an abstract component class to a real, purchasable product.

## Product to class mapping

The design intent is that each product record maps to exactly one abstract component class. The product inherits that class's ports and rating fields, so a product is never defined with its own separate port or rating structure. On top of the inherited fields, a product record adds catalog data that only makes sense at the product level: part number, price, and lead time. The shape of this record is meant to match schema/product.schema.json. That schema file defines the shape only. It does not contain any real vendor product data, and none exists in this repository yet.

## Selection process (intended)

The planned flow starts after the calculation engine has produced a sized requirement, meaning a set of rating values a component must meet or exceed. From there:

1. Filter candidate products by the abstract class's rating fields, keeping only products whose class matches and whose ratings satisfy the sized requirement.
2. Rank the filtered candidates using client constraints gathered during intake. Examples of these constraints include budget, preferred vendor, and lead time. Other constraints may be added later.

This is a design intent, not an implemented algorithm. The exact ranking logic (weighting, tie-breaking, how conflicting constraints are resolved) is value to be verified once this layer is built.

## Per-vendor hardware configuration adapters

A separate planned piece is a set of per-vendor adapters that handle hardware configuration details. These details are not vendor-neutral and will differ between vendors:

- I/O addressing
- module placement on a rack or panel
- communications setup

Because these details vary by vendor, the adapter layer is expected to hold vendor-specific logic rather than generic logic. Any claim about how a specific vendor's software imports or exports a configuration format (for example PLCopen XML, or Rockwell's L5X format) must be marked "to be tested" until it is actually verified against that vendor's tooling.

## Initial vendor targets

The first three vendors planned for this layer are Beckhoff, Siemens, and Rockwell. This is a starting point for development, not a limit on which vendors the design can eventually support. Additional vendor adapters can be added later using the same mapping and selection approach described above.

## Current state, restated

No specific vendor product data exists in this repository yet. schema/product.schema.json defines the shape a product record is expected to take, matched to an abstract component class, but it does not contain any populated vendor catalog entries. Clause numbers and specific numeric limits referenced by future vendor data should be written as clause to be verified or value to be verified until confirmed against the relevant standard edition.
