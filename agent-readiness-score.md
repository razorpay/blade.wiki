# Agent Readiness Score — razorpay/blade

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0.0% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 0 | /14 | 0.0% | Not Ready |
| **Aggregate** | **0** | **/58** | **0.0%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures — AGENTS.md missing at root, .agents/skills/repo-skill absent, no extracted knowledge docs, no CLAUDE.md; only 1 nested AGENTS.md in packages/blade-svelte/ |
| C2 | Codebase navigability | 0 | 4 | 0/20 large subdirs covered (0%) — all component dirs (Table 22 files, Dropdown 20 files, BottomSheet 23 files, utils 29 files, etc.) lack AGENTS.md; all are genuine domain gaps |
| C3 | Context freshness | 0 | 4 | No repo-skill docs present; no sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found for blade; library uses internal test tooling |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC; library not deployed as a service |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC; uses internal interaction tests (Chromatic/Playwright) |
| T2 | API & gRPC contract docs | 0 | 5 | UI component library — no swagger/openapi spec, no gRPC; TypeScript types serve as the contract |
| T3 | Devstack v2 readiness | 0 | 5 | Library — not deployed to devstack; no helmfile.yaml, no dev/blade/ in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (library, not deployed to devstack) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: no data (no argo_workflows_e2e_status_total for blade) |
| D1 | Agent skill coverage in CI | 0 | 4 | 9 custom repo skills present (create-draft-pr, review-component, write-unit-tests, etc.) but none match the 5 platform skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-monitoring) |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — blade is a UI component library published to npm, not deployed via Spinnaker |
| D3 | CI speed & build hygiene | 0 | 3 | p50: ~2393–2498s (40 min, last 5 PRs) driven by Generate PR Report (Chromatic visual diff); >30 min threshold |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml; library not deployed as a service |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface detected only in package-lock.json, not production code — pure UI library with no backend), dashboard: no, alert: no |

## Summary

blade is a UI component library/design system that scores 0 across all pillars because the scorecard's signals are designed for deployed backend/full-stack services, not npm-published frontend libraries. The most actionable improvements are in the Context pillar: adding a root `AGENTS.md` and `CLAUDE.md`, bootstrapping a `repo-skill` with extracted knowledge docs, and adding component-level AGENTS.md files for the 20 large component directories would immediately lift the Context score to ~8/14. For Testing, onboarding the internal Playwright/interaction tests into the MCC framework (even in a limited form) and publishing test coverage to SonarQube would unlock T1 points. The library should also consider filing exceptions for D2, T3, T4-Uptime, and T4-E2E since those signals are structurally inapplicable to a shared npm package.
