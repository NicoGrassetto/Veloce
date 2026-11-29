---
name: use-bend
description: Use Bend when the user types /use-bend, says "use Bend", or asks to develop or verify a Bend project. Guide setup, reviewed laws, proofs, and suitable parallelism.
---

# Use Bend

Use Bend's law-and-proof workflow for an existing Bend project or a project
where the user chooses Bend. Bend is optional in Veloce; do not migrate an
existing stack or add Bend to unrelated projects without a user decision.

## Discover and prepare

Read the project instructions, relevant code, existing laws, proof targets,
verification commands, and deployment constraints. Preserve unrelated changes
and established project conventions. If the requested behavior or important
rules are unclear, ask the user before inventing them. If invoked without a
task, ask what the user wants to build or verify.

Run `bend version` and read `bend guide` before writing Bend code. Check that
the installed version supports the project's Bend syntax and proof workflow;
Bend 1 and Bend 2 are not interchangeable. If Bend is missing or incompatible,
report the blocker and obtain approval before changing the installation. Use
the [official installation guidance](https://bend-lang.com/) and review any
installer before running it; do not silently modify the user's environment.

Bend is young. Its authors recommend it especially for backend work on Linux
and macOS. Check the actual target and tooling instead of assuming platform,
GPU, or library support.

## State and review laws

Translate confirmed requirements and important invariants into draft laws in
`LAWS.bend` or the project's existing law file. When a law needs
specification-only helpers, put them in `SPEC.bend` or the project's existing
specification location. Check for weak or vacuous laws: identify a concrete
incorrect behavior each law should reject where practical.

Show the proposed law and specification changes to the user and obtain
approval before implementing or proving newly introduced laws. Once accepted,
laws and specification helpers are user-owned: never delete, weaken, or
change them to make a proof pass. For a requested requirements change, propose
the exact change and obtain approval before modifying accepted specifications.
Do not treat an empty or missing law set as meaningful proof coverage.

## Implement and verify

Implement the approved behavior and prove each accepted law in `PROOF.bend`
or the project's existing proof file. Ensure the proof target imports the
accepted laws and the real implementation. Keep proof-relevant logic separate
from effects where useful, and do not conceal unsafe or foreign dependencies to
obtain a passing result.

After relevant changes and before committing, run `bend PROOF.bend` from the
appropriate directory. Require exit status zero and `ALL PROOFS CHECK`. If an
existing project documents a different proof target, use that target and verify
that it covers all accepted laws. Missing tools, laws, proofs, open claims, or
failed checks must be reported, not treated as passing.

Consider `bend PROOF.bend --verdict`, or the equivalent for the project's proof
target, for an additional kernel check. Run it when the project or user
requires it, and treat failure as a blocker in that case. The check may require
a compatible Lean toolchain or a built `BENDTT` kernel. Report whether it ran
and passed; the ordinary check is not independent kernel validation. Even the
kernel check does not verify the entire toolchain, runtime, foreign code, or
that the laws capture every requirement.

Run the project's applicable static checks, unit and integration tests, and
system-level verification. Proofs complement these checks; they do not replace
them. If CI configuration is in scope, make the proof command a failing check
and verify its coverage rather than assuming it is required by branch protection.

## Parallelize and troubleshoot

Read `bend guide shaders` before parallel or graphical work. Parallelize
independent, balanced work where it is useful; do not assume parallel code is
automatically faster. Compare results and measure performance on the intended
CPU or GPU target when available.

If evidence points to a Bend defect, ask whether the user wants to open an
[upstream issue](https://github.com/bendlang/bend/issues). Prepare the Bend
version, platform, expected and actual behavior, and a minimal reproduction.
Do not submit an issue or disclose private code without permission.

## Reference

Use the installed `bend guide` for the active version and consult the
[Bend guide](https://github.com/bendlang/bend/blob/main/guide/GUIDE.md) for
upstream documentation.
