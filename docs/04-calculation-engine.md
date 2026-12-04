# Calculation Engine

## Purpose

The calculation engine is the layer that turns project requirements and library data into the numeric results an electrical design needs. It does not store data on its own. It reads requirement records and library records, runs a defined calculation, and writes the result back in a form the rest of the system can check, report, or build drawings from.

## The six calculation types

The engine is organized around six calculation types:

1. Load calculation
2. Short circuit calculation (IEC 60909 or ANSI methods)
3. Voltage drop
4. Cable and breaker sizing (using NEC ampacity tables)
5. Protection coordination
6. Generator and transformer sizing

Version one of the engine implements only the first four: load calculation, short circuit calculation, voltage drop, and cable and breaker sizing. Protection coordination and generator and transformer sizing are later work. They are listed here so the structure of the engine can account for them later, but no implementation detail for either one is given in this document.

## Version one calculations

### Load calculation

Load calculation takes in the connected equipment and loads associated with a given bus or panel, as recorded in the project requirements, along with any demand or diversity information carried in the library data for that load type. It produces the connected load and the demand load for that bus or panel, expressed in the normal electrical units (current, kVA, or kW depending on how the requirement is framed). The exact demand factors and diversity rules applied depend on project settings and are value to be verified against the governing code edition before they are treated as fixed.

### Short circuit calculation

Short circuit calculation takes the system topology (sources, transformers, cables, and buses) along with the impedance data for each of those items from the library, plus the chosen method (IEC 60909 or ANSI). It produces the fault current at each bus of interest, which downstream calculations and protection studies rely on. The specific algebraic method, and any correction factors it applies, are clause to be verified against the standard edition in use before being described in detail anywhere else in the documentation.

### Voltage drop

Voltage drop takes a feeder or branch circuit's length, conductor data from the library, and the load current from the load calculation. It produces the percent or absolute voltage drop along that run, which is then compared against the project's acceptance criteria. Any specific percentage limit used as a pass or fail threshold is value to be verified, since it depends on the applicable code edition and the project's own design basis.

### Cable and breaker sizing

Cable and breaker sizing takes the load current (or the required ampacity) for a circuit, the conductor and insulation data from the library, and the installation conditions (such as ambient temperature and grouping) from the requirements. It produces a recommended conductor size and a recommended breaker or overcurrent device rating, using NEC ampacity tables (edition to be confirmed) as the reference source for allowable ampacity. No specific ampacity value or table number is reproduced here. The engine looks them up from library data that is itself sourced from the governing code.

## Verification approach

Every one of these calculations is checked against worked examples taken from standard power systems engineering textbooks. The reference texts are:

- Glover, Sarma, and Overbye, Power System Analysis and Design
- Fehr, Industrial Power Distribution
- Wildi, Electrical Machines, Drives, and Power Systems

Each worked example from these textbooks is turned into an automated test. The test feeds the same inputs the textbook problem uses into the calculation engine and compares the engine's output against the textbook's own known answer, within a defined tolerance. This is the primary way the engine's correctness is checked before it is trusted on a real project. No specific numeric answer from any of these textbooks is reproduced in this document. They are referenced here only as the source of the verification tests, not as content to copy.

## Short circuit method as a configuration choice

The choice between IEC 60909 and ANSI methods for short circuit calculation is not fixed by the engine. It is a configuration choice made per project, set according to which standard governs that project's jurisdiction or client requirements. The engine is expected to support both, and a project's calculation settings should record which one was used so that the result can be reproduced and audited later.
