# Build with Codex lifecycle
| Stage | Work and evidence |
| --- | --- |
| Understand | Schedule 24 fictional technology sessions across 4 rooms and 6 slots; 12 speakers; capacity, speaker availability, prerequisites, preferences. |
| Plan | Deterministic seeded dataset; independent constraint search and matching with conflict branching; validator separate from solvers. |
| Build | Self-contained index.html, synthetic dataset, timetable CSV and command-line runner. |
| Test | 19 targeted tests plus 100 seeded cases for each solver; see test-evidence.md; repeat with node test.cjs. |
| Review | Static inspection, edge-case probes, identified limitations and independent regression assertions; see review.md. |
| Document | README, AGENTS.md, lifecycle, test and review evidence; public setup instructions. |
| Ship | Published from main/root to GitHub Pages; original workflow 51810615697 succeeded and live app was tested. |
| Automate | GitHub Actions ci.yml runs on pushes, PRs and manual dispatch and retains test results as an artifact. Actual runs must be checked in Actions. |

The challenge asks for new work within the participant's workshop window. Eligibility and attendance date are for the participant to confirm. No employer or customer data; only synthetic dataset. Model and usage metadata not available beyond declared GPT-6.2 identity; no invented token counts.
# Code review (agent-assisted, 2026-12-25)
Reviewed existing index.html at source SHA-256 7e399593bfd840b1fd9ccf02911cad252603b2e05c9b415d4dc0b67204f5af3a and Node runner.

## Findings
- High confidence: separate validator checks count, duplicates, room and speaker conflicts, capacity, availability and prerequisites. UI selects only independently valid assignments. Seeded generator plants a feasible instance without supplying assignments to solvers.
- Limitation: first-feasible MRV and nondecreasing matching swaps are not global optimality certificates. Bounded search may return no result on other datasets.
- Edge case: MRV does not reject a missing prerequisite ID before search; it may claim feasible for malformed external data, but validate rejects the assignment and UI does not expose such input. Matching rejects missing prerequisite IDs. Documented as a limitation of the internal engine, not a supported user-facing input. Regression runner checks that validator rejects the malformed input.
- UI limitation: invalid seed warns but retains prior valid timetable; its existing selected-result status identifies the previous seed. CSV remains tied to the displayed timetable. No direct external dataset upload.
- Security: no network calls, package installs, credentials or employer code in application; titles are escaped before insertion. Static data is fictional. CI permissions read-only.
- Added standalone regression assertions for stored dataset parity, default valid schedules, budget exhaustion and malformed prerequisite validation. Retained original app source to avoid changing known deployed behavior.
- Remaining improvement: validate full dataset schema before solver calls; clearer stale-state indicator and support larger conference datasets. Browser CSV download not yet exercised.

This is an actual agent code review, not a fabricated @codex pull-request review. No human approval is asserted.
# Local execution evidence

Started UTC: 2026-12-25T16:04:19.877Z
Finished UTC: 2026-12-25T16:04:20.390Z
Node: v24.24.0 / linux
Command: node test.cjs; exit 0

| Check | Observed result |
| --- | --- |
| Original targeted tests | 19/19 pass |
| Standalone assertions | 4/4 pass |
| Seeds 1001–1100 | 100/100 valid for each solver |
| Constraint search (MRV) | Valid True; score 44/72; operations 3102; runtime 7.393ms |
| Matching + local optimization | Valid True; score 46/72; operations 6535; runtime 10.730ms |

## Earlier failures (retained in prior release)
Initial stochastic search: 12/100 valid, failed targeted feasibility test. Replaced with matching; first revision 99/100 valid (seed 1091 exhausted budget). Increased matching edge-check budget and reran, achieving 100/100 per solver.

These are measured local results, not GitHub CI logs. CI status is reported separately in Actions.
