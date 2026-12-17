# Ballast

**Open, offline memory-safety auditing for small C/C++ teams.**

> Status: early design. There is no working code yet. This repository describes the design; a first draft of the evidence format is in [docs/evidence-format.md](docs/evidence-format.md), with an [example](examples/null-deref-fixed.sarif.json).

## The problem

Small organizations, such as embedded and industrial device makers, small software vendors and open-source maintainers, ship C/C++ code that other people depend on. Security expectations keep rising (for example, CISA's call for memory-safety roadmaps and the EU Cyber Resilience Act). Large firms buy commercial compliance suites. Small teams usually have free analyzers, which leave them with:

- thousands of warnings and no clear sense of what to fix first;
- no record of how each warning was handled;
- nothing they can show a customer or auditor;
- often, no option to send their code to a cloud AI service.

## What Ballast will do

Ballast is a thin, open layer on top of analyzers people already use. It does not replace them.

1. **Collect.** Import findings from existing tools (planned first: cppcheck, clang-tidy, and AddressSanitizer/UBSan) into one place.
2. **Record.** Store every finding, and every decision about it, in an open, machine-readable evidence format that builds on [SARIF](https://www.oasis-open.org/committees/sarif/), the OASIS standard for static-analysis results.
3. **Prioritize, with a human in charge.** A small model that runs locally *suggests* priority and classification. It never closes or hides a finding; only a person can.
4. **Check fixes.** A suggested fix is shown to a reviewer only after it passes compilation, the project's existing tests and a sanitizer re-run. Passing these checks does not prove a fix correct, and Ballast will not claim that it does.
5. **Report.** Produce an audit trail that customers can review without the source code, and that an authorized auditor with the code and build environment can re-check independently.

## Design principles

- **Nothing is silently dropped.** All raw findings are kept.
- **Traceable.** Every decision records who made it, when, and what evidence supports it.
- **Reproducible.** Anyone with the code and build environment can re-run the checks and get the same result.
- **Portable.** Evidence uses an open format, not a vendor-specific report.
- **Offline by default.** Source code never has to leave the user's machine.
- **Honest evaluation.** We will publish results, including how often confirmed issues are given low priority and cases where the model does not help.

## Who it is for

C/C++ teams of roughly 1–20 people with no dedicated security team: embedded and industrial device makers, small vendors selling into the EU, and maintainers of widely used open-source C/C++ libraries.

## Roadmap (draft)

- [ ] Interview small teams and maintainers about how they handle analyzer warnings today
- [x] First draft of the evidence format as a SARIF extension ([draft 0.1](docs/evidence-format.md))
- [ ] Invite public comment on the evidence format
- [ ] Importers for two analyzers
- [ ] Local-model prioritization, evaluated on public C/C++ projects
- [ ] Fix suggestions that must pass build, test and sanitizer checks first
- [ ] Audit-report generation and a 1.0 release

## Get involved

Do you maintain C/C++ code with a small team? Please open an issue and tell us how you handle analyzer warnings today and what evidence your customers or users ask for. That input will shape the evidence format.

## License

Apache-2.0 (planned).

## Maintainer

Weixing Zhang ([homepage](https://wilson008.github.io/)): formerly a project manager and developer of safety-critical C/C++ software for railway train control and medical ultrasound systems; now a software engineering researcher.
