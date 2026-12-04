# Code and HMI Generation

Status: none of this exists yet. This document describes the intended design for a version three layer of Axiom. It is a plan, not a report on working software.

## Purpose

This layer is meant to take the I/O map and process data that earlier layers produce and turn them into two outputs: PLC code and HMI screens. The goal is to write control logic once, in a form that does not depend on any single vendor, and then adapt that single source into whatever target platform a project actually uses.

## Core approach

Control logic is authored once in a vendor-neutral form. The language is IEC 61131-3 (edition to be confirmed) structured text, with function blocks used to package reusable behavior (a motor starter, a valve sequence, an interlock group). The logic is structured around a state model appropriate to the process, such as PackML (edition to be confirmed) for packaging and discrete manufacturing style equipment, or ISA-88 (edition to be confirmed) for batch processes. Choosing the right state model depends on the process type, and that choice should be made per project rather than forced to one model everywhere.

Authoring once, in one neutral representation, is the whole point. It means the engineering effort of writing and reviewing the control logic happens a single time, and the per-vendor work is reduced to translation rather than re-engineering.

## Export strategy

PLCopen XML (edition to be confirmed) is the intended vendor-neutral export format for the structured text and function block logic. This is marked clearly: whether a given vendor's software can actually import PLCopen XML correctly, and how completely, is to be tested. Import support for PLCopen XML varies by vendor and by software version, so every target vendor and every version of that vendor's software has to be verified independently before anyone relies on it. A successful import in one version of one vendor's tool says nothing about another version or another vendor.

## Per-vendor adapters

Each vendor needs its own adapter layer that translates the vendor-neutral logic into that vendor's native programming environment. The amount of translation work is not the same across vendors. Rockwell is expected to need the most adaptation, because its platforms use tag-based programming rather than the more traditional addressed variable model, and because the on-disk and import/export format is L5X. Both the tag-based programming model and the specific behavior of the L5X format are to be tested, not assumed, before an adapter is considered reliable.

## HMI generation

HMI screens are generated from the same I/O map that drives the PLC code generation. Using one shared source for both outputs is intentional: it means a tag, a device, or a point added to the I/O map shows up consistently in both the control logic and the HMI screen, and the two cannot silently drift apart the way they might if they were built from two separate models maintained by hand.

## Scope limit: safety

Safety PLC programs are explicitly out of scope for this entire layer. This tool does not generate safety logic of any kind, under any state model or any vendor adapter. Safety-rated control, wherever a project needs it, has to be authored and verified through its own dedicated process, outside of what this layer produces.

## Open questions

- Which PackML or ISA-88 state model variant to standardize on, and whether one project can mix models for different subsystems.
- How much of the function block library needs to be rebuilt per vendor versus shared through the PLCopen XML export.
- What a practical verification checklist looks like for a new vendor and version pair, before that adapter is trusted on a real project.
