# Conference Scheduler

GeeksforGeeks Build with Codex Challenge | Praneeth

A dependency-free static web application that generates a reproducible 24-session, 12-speaker, 4-room, 6-slot timetable. Open `index.html` in any modern browser. No installation or server is required.

## Run and verify
- Select a seed (default 42); choose best, constraint search, or matching + optimization.
- Generate the timetable and check the validation badge and algorithm comparison.
- Inspect the generated dataset; export the timetable as CSV.
- Click Run test suite to execute 19 targeted tests and 100 randomized cases.
- Alternatively run `node test.cjs` from this directory (Node 18+). It writes `test-results.json`. A historical test summary is committed in PROJECT_EVIDENCE.md. The runner regenerates test-results.json.

## Algorithms
- MRV constraint search: order unassigned sessions by number of legal placements, prefer higher scores, backtrack within a candidate-check budget.
- Matching + local optimization: maximum bipartite matching via augmenting paths, branch on conflicting edges for prerequisite/speaker constraints; then improve feasible swaps.
- Independent validation enforces exactly one assignment per session, legal room/slot, room uniqueness, speaker exclusivity, capacity, availability and strict prerequisite order.
- Score: preferred slot 3, adjacent 1, other 0, maximum 72. Neither solver proves optimality. Both have finite search budgets, and a cutoff is not proof of infeasibility.

The dataset uses fictional speakers, realistic titles, room capacities and seeded session-level availability; a feasible placement is planted by construction but not supplied to either solver. Availability is session-specific, so two sessions from the same speaker may have distinct availability windows.

## Results
Seed 42: MRV 44/72; matching + optimization 46/72; both valid. Final Node run: 19/19 targeted tests, 100/100 random cases valid for each solver, seeds 1001–1100. See test-results.json and test-output.log. Earlier failed runs and fixes appear in PROJECT_EVIDENCE.md; full original logs are available in the private release ZIP.

## Repository and deployment
https://github.com/praneeth010/codex-conference-scheduler
GitHub Pages is configured to publish root of main. Live URL: https://praneeth010.github.io/codex-conference-scheduler/

## Review and automation
Read [lifecycle, code review and test evidence](PROJECT_EVIDENCE.md). CI runs node test.cjs on pushes and pull requests; an intentional nonzero exit fails the job. Check Actions for actual run status. The project uses synthetic, non-confidential data.
