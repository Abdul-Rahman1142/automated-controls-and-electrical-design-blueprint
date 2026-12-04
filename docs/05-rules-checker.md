# Rules and Standards Checker

## Purpose

The rules and standards checker is the layer that reads the values produced by the calculation engine and the library, and checks them against electrical and controls standards, manufacturer limits, and anything the client required during intake. It does not perform calculations itself. It evaluates conditions against numbers and selections that already exist, and it reports violations in plain language.

## Rule record shape

Each rule is a record matching schema/rule.schema.json. The fields are:

- **id**: a unique identifier for the rule, so a violation can be traced back to exactly one rule.
- **source_standard**: the name of the standard the rule comes from (for example "NEC", "IEEE 446"), paraphrased, never quoted.
- **clause**: the specific clause or section the rule is based on. Where the clause is not yet confirmed, this field reads "clause to be verified" rather than a guessed number.
- **edition**: the edition of the standard the rule applies to (for example "NEC 2023"). Where the edition is not yet confirmed, this field reads "edition to be confirmed".
- **condition**: the logical test the rule runs against calculated or selected values, for example a comparison between a required value and an available one.
- **severity**: one of error, warning, or note.
- **message**: a plain-language statement of what was violated and what should be done about it. The message should be specific enough that the person reading it knows which value failed and roughly how to fix it, without needing to look up the rule record itself.

## Severity levels

- **error**: blocks sign-off. A project with an open error cannot proceed to the next stage until the error is resolved or explicitly overridden by someone with the authority to do so.
- **warning**: should be reviewed by a person before sign-off. A warning does not block the workflow on its own, but it needs a human decision, not a silent pass.
- **note**: informational only. A note does not require action. It records something worth knowing, such as a value that is close to a limit without exceeding it.

## Standards sources to encode first

The first rules to encode, in rough priority order, are:

1. NEC ampacity and derating limits for conductors.
2. The IEEE color books, with IEEE 446 (covering emergency and standby power) named specifically as an early target, since it governs ride-through and autonomy requirements.
3. Manufacturer application limits, pulled from the ratings and limits fields already captured in the library layer's class records (for example rated voltage, rated current, service factor).
4. Any standard or limit the client specifically required during intake, even if it is not one of the standards above.

## How a rule fires

A rule reads values the calculation engine and the library have already produced. It evaluates its condition against those values. If the condition shows a violation, the rule surfaces its message at the severity level set in the record. A violation at any severity is what sends a project back to the calculation engine for revision, the loop shown going from the checker back to the calculation engine in the architecture diagram. The checker does not revise the design itself. It flags the problem and returns control to the earlier stage.

## What this document does not contain

This document does not give specific clause numbers or specific numeric limits. Those depend on which edition of each standard is in use for a given project, and they have to be confirmed against the actual standard text before they are encoded into a rule record. For the current list of open items awaiting that confirmation, see docs/10-limits-and-open-decisions.md. For worked rule examples already in the repository, see rules/examples/.
