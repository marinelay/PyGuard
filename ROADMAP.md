# PyGuard Roadmap

This document outlines the planned development milestones for `PyGuard`.

## Milestone 1 — Core Boundary-Checking Engine (`v0.1`, Months 1–3)
- Define boundary crash conditions and build the core boundary-checking engine targeting `C`, `C++`, and `Cython` extensions.
- Extract native crash conditions via static analysis (including symbolic execution) and solve them with an SMT solver (`Z3`) to synthesize crashing Python programs.
- Complement paths where static condition extraction is incomplete using fuzzing (`Atheris`).

## Milestone 2 — Incremental Diff-Based IR Analysis & GitHub Action (`v0.2`, Months 4–6)
- Extend the core engine with an incremental, diff-based IR representation so only changed code and affected boundary paths are re-analyzed, making analysis fast enough for everyday open-source workflows.
- Package and publish a GitHub Action for automated boundary checking in CI pipelines.

## Milestone 3 — Automated Reproducer Generation (`v0.3`, Months 7–8)
- Automatically generate clean, developer-friendly standalone Python reproducers whenever a boundary crash is detected.
- Pair synthesized reproducers with clear issue explanations and root-cause summaries (with optional LLM-assisted explanations) to streamline maintainer triage.

## Milestone 4 — Support for Additional & New Python Features (`v0.4`, Months 9–10)
- Expand language and runtime coverage to handle Python features missed in the initial engine as well as newly introduced Python features, progressing toward full Python support.

## Milestone 5 — Upstream Contributions & Ecosystem Outreach (`v1.0`, Months 11–12)
- Run `PyGuard` on real-world open-source Python libraries and submit verified, well-documented bug reports upstream.
- Deliver developer-friendly integrations—including the GitHub Action and a VS Code extension—alongside documentation and examples to support broad adoption.
