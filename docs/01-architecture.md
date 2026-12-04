# Architecture Overview

This document describes the six-layer architecture for the automated controls and electrical design toolset, in build order. The overall approach is vendor-neutral first: the requirements model, component libraries, calculation engine, and rules checker are built and validated using abstract, vendor-neutral data before any vendor-specific work begins. Only after that engineering logic is proven does the design add a vendor layer that maps abstract components to real catalog products, followed by a code and HMI generation layer that turns the validated design into PLC and HMI artifacts. This order keeps the hard engineering logic separate from vendor concerns for as long as possible, so correctness problems are found and fixed while the system is still simple.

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

## 1. Requirements intake

Requirements intake captures the project as structured fields rather than free text: loads, process description, site conditions, constraints, and the deliverables the project needs to produce. Every requirement gets a unique ID so it can be traced through calculations, rule checks, and final documents. This traceability is what lets later layers, and later reviewers, confirm that a given design decision ties back to a specific stated requirement. The intake layer does not calculate or validate anything itself; it only structures and stores what was asked for.

## 2. Vendor-neutral libraries

The vendor-neutral libraries hold one entry per component class, independent of any manufacturer or catalog. On the power side this covers generation, transformation, distribution, conductors, protection, motors and drives, and storage and UPS. On the controls side this covers sensors, final elements, controllers, HMI, and networks. Safety instrumented systems are explicitly deferred out of this layer for now. Each entry describes the class in terms of the attributes the calculation engine and the rules checker need, not in terms of any specific product.

## 3. Calculation engine

The calculation engine performs the core electrical calculations against the vendor-neutral library data and the intake requirements: load calculation, short circuit, voltage drop, cable and breaker sizing, protection coordination, and generator and transformer sizing. Version one of the engine covers the first four of these (load calculation, short circuit, voltage drop, and cable and breaker sizing), with protection coordination and generator and transformer sizing planned for a later version. The engine consumes structured inputs and produces structured results that the rules checker can evaluate. It is designed to be run again when the rules checker reports a violation that calls for a different sizing or configuration.

## 4. Rules and standards checker

The rules and standards checker evaluates calculation results and library data against a set of discrete rule records. Each rule is one record made up of a condition, a severity, and a plain-language description of the fix. When a rule fails, the checker reports the violation back to the calculation engine so the design can be adjusted and recalculated, which is why the diagram shows this as a loop rather than a one-way pass. Only once a design clears the rules checker does it proceed to document output. Rule conditions reference requirements such as NEC 2023 and IEEE 446-1995 (edition to be confirmed where not stated) by name and edition only; no clause numbers or numeric limits are hard-coded in this document, and any clause or limit still open is marked as clause to be verified or value to be verified in the rule record itself.

## 5. Vendor layer (version two)

The vendor layer is the first point in the build order where real manufacturers enter the picture. It maps the abstract component classes from the vendor-neutral libraries to actual catalog products, carrying part numbers, price, and lead time for each mapped item. The initial scope targets Beckhoff, Siemens, and Rockwell as the first automation vendors to support, with other vendors added later using the same mapping pattern. Because this layer sits behind the calculation engine and rules checker, a design can be fully validated in the abstract before any vendor-specific product data is pulled in.

## 6. Code and HMI generation (version three)

The code and HMI generation layer turns a validated, vendor-mapped design into PLC and HMI artifacts. Controller logic is authored in a vendor-neutral form following IEC 61131-3 (edition to be confirmed) and exported through PLCopen XML, with per-vendor adapters converting that export into a form each target vendor's tooling can consume; whether a given vendor's tooling imports or exports PLCopen XML cleanly is to be tested for each vendor rather than assumed. HMI screens are generated from the same I/O map used to build the controller logic, so the two stay consistent with each other. Safety PLC programs are out of scope for this layer, consistent with safety instrumented systems being deferred out of the vendor-neutral libraries in layer two.

## Why this build order

This build order was chosen so that the hard engineering logic, the calculations and the rule checks, gets validated against vendor-neutral data before any vendor-specific complexity is introduced. If the calculation engine or the rules checker had to be built and debugged against real catalog data and real vendor code export formats at the same time, errors in the engineering logic would be harder to isolate from errors caused by a specific vendor's data quirks or tooling behavior. Building and proving layers one through four first means the vendor layer and the code generation layer can be added later as thinner, more mechanical translation steps on top of a design that is already known to be correct.
