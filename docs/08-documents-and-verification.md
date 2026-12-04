# Documents and Verification

Status: the document generators described below do not exist yet. This is a target list for future versions of Axiom, not a report on working software. The internal verification section describes checks planned for version one, which covers calculation logic only, not document generation.

## Document outputs (target, not built)

Axiom is meant to eventually produce the standard set of documents an automated controls and electrical design package needs. None of the generators below exist yet. This is a statement of intent, so the I/O map and process data model can be designed with these outputs in mind.

- **Single-line diagrams.** Power distribution in simplified, single-conductor form: sources, breakers, transformers, and the main loads they feed.
- **Schematics.** Control and power wiring diagrams at the circuit level, showing devices, terminals, and the conductors between them.
- **Panel layouts.** Physical arrangement of components inside an enclosure: breakers, terminal blocks, relays, drives, and the clearance around them.
- **Bills of material (BOM).** The parts list for a panel or project: part numbers, quantities, and descriptions, tied to the devices in the schematics and layouts.
- **I/O lists.** Point-by-point listing of every input and output, with tag names, descriptions, signal type, and field location.
- **Loop sheets.** Per-instrument documentation for one control loop: the field device, its wiring path, the controller point it lands on, and relevant setpoints or ranges.
- **Cause-and-effect matrices.** Tables mapping a triggering condition (a cause) to the actions it produces (the effects), used mainly for safety and shutdown logic review.

P&IDs (process and instrumentation diagrams) are also a target output, but they depend on process data that has to come from the intake stage of the project. Until intake captures that data in a usable form, P&ID generation cannot be built.

## Internal verification (version one)

Version one of Axiom covers calculation logic, not document generation. Three kinds of internal verification are planned for it.

1. **Calculation outputs checked against worked textbook examples.** Each calculation type (voltage drop, conduit fill, short circuit, and similar) needs a worked example from a textbook or a standard, with a known-correct answer, to compare the tool's output against. These comparisons are kept as automated tests, not one-time manual checks, so a later change to the calculation code cannot silently break a result that used to be correct. Where a comparison needs a specific clause number or limit that is not yet confirmed, it is marked "clause to be verified" or "value to be verified" rather than guessed.

2. **Static analysis of generated code.** Once code generation exists (it does not yet), generated control logic needs to run through static analysis before it reaches a PLC, to catch structural problems, such as unreachable logic or type mismatches, before they reach hardware.

3. **Automated state machine and interlock tests.** Where generated control logic is built around a state model, its state transitions and interlocks need their own automated tests, to check the logic behaves the way the state model says it should, not just that it compiles.

## What is deferred

Full plant-model simulation, sometimes called a virtual factory acceptance test (virtual FAT), is deferred and is not part of version one's verification plan. A virtual FAT would mean simulating the whole plant or process model against the generated control logic, a much larger undertaking than the three checks above, left for a later stage of the project once those checks are in place and proven out.
