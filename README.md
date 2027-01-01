# PyGuard

**Automated Boundary-Condition Safety Checking for Python Native Extensions**

`PyGuard` is an open-source tool in development for detecting and reproducing safety issues at the Python-to-native extension boundary (`C`, `C++`, and `Cython`).

> **Status:** Early specification & roadmap (`v0.1` in development).

---

## Why PyGuard?

Modern Python libraries frequently rely on native extensions written in C, C++, or Cython for performance and code reuse. However, bridging into native code introduces memory-safety failures—such as segmentation faults and hard process crashes—that do not occur in pure Python. Prior security research (Staicu et al., USENIX Security 2023, *"Bilingual Problems: Studying the Security Risks Incurred by Native Extensions in Scripting Languages"*) has shown how native extensions in scripting languages like Python expose real-world security vulnerabilities.

Existing tools leave a clear gap at the Python-to-native boundary:

- **Coverage-guided fuzzers (e.g., Atheris, OSS-Fuzz)** typically require hand-written per-target harnesses and optimize for code coverage rather than native safety requirements.
- **C/C++ static analyzers (e.g., Clang Static Analyzer)** analyze native code directly without translating or refining findings into executable Python inputs.
- **Python test generators (e.g., Pynguin)** treat native extensions as black boxes and struggle to synthesize inputs that trigger native boundary crashes.

---

## What PyGuard Aims to Do

Rather than relying on random exploration alone, `PyGuard` targets the Python-to-native boundary systematically:

1. **Static boundary-condition extraction:** Define boundary crash conditions and use static analysis (including symbolic execution) across C, C++, and Cython extensions to extract native failure preconditions.
2. **Solver-driven Python program synthesis:** Solve extracted crash conditions with an SMT solver (`Z3`) and synthesize executable Python programs that realize those values and trigger the crash.
3. **Fuzzing fallback:** Complement static analysis with fuzzing (`Atheris`) on code paths where static condition extraction is incomplete.
4. **Fast incremental CI analysis:** Use diff-based incremental IR analysis to check changed code quickly via a GitHub Action and developer tooling (such as a VS Code extension).
5. **Developer-friendly reproducers:** Automatically produce standalone Python reproducers paired with clear issue explanations and root-cause summaries.

---

## Expected Workflow

```bash
# Analyze a Python package with C/C++/Cython native extensions
pyguard scan /path/to/package --out ./pyguard-report

# Expected results:
# - Native boundary safety issues detected across Python-to-native interfaces
# - Standalone Python reproducer scripts with clear root-cause explanations
# - Incremental diff-based checks integrated into GitHub Actions CI
```

---

## Ecosystem & Users

- **Core open-source dependencies:** CPython, Clang/LLVM, Z3, Atheris, and Cython.
- **Target users:**
  - Maintainers of open-source Python libraries with C/C++/Cython native extensions who need automated boundary safety checking.
  - Companies and engineering teams operating Python applications that rely on native extensions.

---

## Roadmap

Development is structured into five milestones (`v0.1` through `v1.0`):

1. **`v0.1` — Core Boundary-Checking Engine:** Static analysis (symbolic execution) for C/C++/Cython, solver-based Python crash program synthesis, and fuzzing complement.
2. **`v0.2` — Incremental Diff-Based IR & GitHub Action:** Diff-based incremental analysis and reusable GitHub Action CI integration.
3. **`v0.3` — Automated Reproducer Generation:** Standalone crash reproducers with clear developer-friendly explanations and root-cause summaries.
4. **`v0.4` — Additional & New Python Features:** Broader coverage of Python features missed in `v0.1` as well as newly introduced Python features.
5. **`v1.0` — Upstream Contributions & Developer Integrations:** Verified bug reports to open-source Python projects, plus easy-to-adopt integrations (GitHub Action, VS Code extension) and documentation.

See [ROADMAP.md](ROADMAP.md) for milestone details.

---

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
