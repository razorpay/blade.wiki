# Agent Readiness Score — razorpay/blade

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0% | Not Ready |
| Testing | 1 | /27 | 3.7% | Not Ready |
| CI/CD | 0 | /12 | 0% | Not Ready |
| **Aggregate** | **1** | **/53** | **1.9%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no argo E2E workflows; blade uses GitHub Actions interaction tests, not argo-based E2E)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | Root AGENTS.md missing; .agents/ dir missing; 19 failed checks |
| C2 | Codebase navigability | 0 | 4 | 0/20 dirs covered (0%); ~18 component dirs are genuine gaps for agent navigation |
| C3 | Context freshness | 0 | 4 | Freshness Score: 0/4; no repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project configured |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | Frontend library — no REST/gRPC API; no swagger/openapi/buf.yaml |
| T3 | Devstack v2 readiness | 1 | 5 | v1 helmfile.yaml present; dev/blade/ not in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (no devstack v2 deployment) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo E2E runs detected in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | Custom blade skills present (.agents/skills/) but none of the 5 standard platform skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-observability) |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — blade is a frontend library, not a deployed backend service |
| D3 | CI speed & build hygiene | 0 | 3 | p50: ~2350s (~39 min); dominated by pr-bundle-size job (full webpack build + Danger CI) |
| D4 | Take-it-live config | 0 | 1 | absent — frontend library, no take-it-live.yaml |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (D5 script false positive from package-lock.json; blade is a frontend library with no backend instrumentation), dashboard: no, alert: no |

## Summary

Blade is a frontend design system library (React/TypeScript) — it scores very low because most agentic SDLC criteria are designed for backend services: no MCC coverage tracking, no SonarQube UT project, no Spinnaker deployment pipeline, no devstack v2, and no baseline metrics. The single point of credit comes from T3 (v1 helmfile.yaml present). The weakest pillar is Context (0/14), with no root AGENTS.md, no `.agents/` directory structure, and zero navigability coverage across 20 component directories that contain meaningful domain logic an agent would need explained. The highest-leverage fix is bootstrapping the agent-ready plugin to install AGENTS.md at the repo root and generate `.agents/skills/repo-skill/` with extracted knowledge about the component library's architecture, token system, and contribution patterns.

---

*Cloned to `/tmp/agent-readiness-score-blade` — re-run after changes are pushed.*
