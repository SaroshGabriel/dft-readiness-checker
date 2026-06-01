# dft-readiness-checker

> **Status: planned / in progress.** Placeholder on the DFT roadmap.

A Python tool that scans a gate-level **netlist** and flags **DFT-readiness**
violations — the structural issues that hurt testability before scan insertion.

## Planned scope

Static checks for common DFT rule violations:

- **Uncontrollable / unobservable** nodes (controllability/observability gaps)
- **Clock issues** — gated clocks, internally generated clocks, multiple domains
- **Asynchronous** set/reset not held off during scan
- **Combinational loops** and latches in the data path
- **Black boxes** / undriven / multi-driven nets
- Summary **scorecard** with per-rule pass/fail and locations

## Output

A readable report (text/HTML) listing each violation, where it is, and why it
hurts test coverage — usable as a pre-scan checklist.

## Roadmap

| Stage | Status |
|-------|--------|
| Netlist parsing | ⬜ |
| Controllability/observability checks | ⬜ |
| Clock / async-reset rules | ⬜ |
| Report generation | ⬜ |
