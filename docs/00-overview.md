# Axiom: Project Overview

## The problem

Designing an industrial electrical and controls system, and checking that design against the relevant standards, is slow, manual work today. An engineer builds load lists, sizes conductors and protective devices, lays out panels, and works through code and standard requirements (NEC, IEEE, NFPA, ISA, and others, edition to be confirmed in each case) largely by hand, often in spreadsheets and CAD files that do not talk to each other. Each of these steps has to be redone, in whole or in part, whenever a requirement changes, a load is added, or the project moves from one hardware vendor to another. Standards checking in particular is easy to get wrong under deadline pressure, because it depends on an engineer remembering and correctly applying many separate rules by hand, for every revision of the design.

## Who this is for

This tool is for electrical and controls engineers who design industrial power distribution and automation systems, and who currently carry out load calculations, equipment selection, and standards checking by hand or with general-purpose spreadsheet and CAD tools. It is meant to support the vendor-neutral part of that work first, before any vendor-specific detail (a particular PLC family, a particular drive line) enters the picture.

## What a user will eventually do

Once built, the tool is meant to work roughly as follows: an engineer enters the project's requirements (loads, process parameters, site conditions, and constraints) as structured records; the tool runs the applicable calculations and checks the resulting design against the relevant standards, flagging anything that fails or is borderline; once the vendor-neutral design is checked and accepted, the engineer selects target vendors, and the tool maps the vendor-neutral design onto that vendor's specific products and generates a first pass at the PLC code and HMI screens for that platform.

## Current status

This repository is in the design and schema phase only. No part of the tool described above has been built. What exists today is documentation and seed data meant to define the shapes that later code will work with:

- Design documents, including this overview, the code-and-HMI-generation design notes, and the documents-and-verification plan, plus one architecture diagram.
- One JSON Schema, defining the structure of a single requirement record.
- Five vendor-neutral library class seed files, covering generation, HMI, motors and drives, sensors, and transformation equipment.
- One example rule record, built from IEEE 446 (edition to be confirmed), showing the intended shape of a standards-check rule.

What does not exist yet: the calculation engine, the rules-checker logic that would evaluate a design against rule records like the one above, the vendor layer that would map a vendor-neutral design onto specific products, the PLC code and HMI generation layer, and any user interface. None of these have been started. Anything in the documents that describes how a piece of this system will behave, including how it will behave once built, is a plan, not a report on working software.

## Where to go next

See docs/01-architecture.md for the full six-layer design this project is working toward.
