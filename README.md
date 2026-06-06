# dft-readiness-checker

> A Python tool that scans a gate-level **netlist** and flags **DFT-readiness**
> violations — the structural issues that hurt testability *before* scan
> insertion. Roadmap repo.

![Status](https://img.shields.io/badge/status-planned-blue)
![Focus](https://img.shields.io/badge/focus-DFT%20Rule%20Checks-1f6feb)
![Python](https://img.shields.io/badge/Python-3-3776ab?logo=python&logoColor=white)

> **Status: planned.** Part of the DFT roadmap alongside
> [`dft-fundamentals`](https://github.com/ChargeInMotion/dft-fundamentals).

---

## Goal

Catch the things that wreck test coverage *before* you spend effort on scan
insertion — give a netlist a quick "is this even testable?" scorecard.

## Planned Scope

Static checks for common DFT rule violations:

- **Uncontrollable / unobservable** nodes (controllability / observability gaps)
- **Clock issues** — gated clocks, internally generated clocks, multiple domains
- **Asynchronous** set/reset not held off during scan
- **Combinational loops** and latches in the data path
- **Black boxes** / undriven / multi-driven nets

## Output

A readable report (text / HTML) listing each violation, where it is, and why it
hurts test coverage — usable as a pre-scan checklist with a per-rule pass/fail
scorecard.

## Roadmap

| Stage | Status |
|-------|--------|
| Netlist parsing | ⬜ |
| Controllability / observability checks | ⬜ |
| Clock / async-reset rules | ⬜ |
| Report generation | ⬜ |

## Related

- [`dft-fundamentals`](https://github.com/ChargeInMotion/dft-fundamentals) — DFT concepts + scan/ATPG prototypes
- [`atpg-python-tool`](https://github.com/ChargeInMotion/atpg-python-tool) — pattern generation (the step after readiness)

## Author

**Sarosh (KJ)** · [github.com/ChargeInMotion](https://github.com/ChargeInMotion) · sarosh@chargeinmotion.dev
