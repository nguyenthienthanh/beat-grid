# QC rubric — beat-grid (post-change checklist)

Scorecard to fill in after a change is written and before it is pushed or a PR is opened. Self-contained: this repo is public. The reviewer should not be the author (another person, or a fresh session reading the real diff and running the commands).

Run everything from the repo root. Nothing here needs network access, keys or audio files.

## How to score
- Each row is PASS / FAIL / N/A. N/A needs a one-line reason, otherwise it counts as FAIL.
- **BLOCK** rows: one FAIL means do not push. No trade-offs.
- **SCORE** rows: 0 = clear fail, 1 = partial (say what is missing), 2 = pass. N/A rows drop out of the total.
- **Overall pass** = every BLOCK row passes AND score is at least 70 % of the maximum (6 SCORE rows, 12 points, so at least 9).
- Evidence is the output line of a command run during this review, not memory of an earlier run.
- A failing row is fixed in the change itself. Never edit this rubric, a test or a tolerance to get a pass. The rubric may only be tightened; loosening needs the maintainer's explicit approval.

## Rubric
| ID | Check (command or diff reading) | Pass when | Type |
|---|---|---|---|
| A1 | Read the diff against the request | every part of the request has a change; no behaviour changed beyond it | BLOCK |
| A2 | Read the diff for options and parameters "just in case" | nothing without a current caller | SCORE |
| A3 | `git grep -n "<new export>"` | every new export is documented in the README and exercised by a test | BLOCK |
| B1 | `npm run typecheck` | exit 0 (about 1 s on 09/12) | BLOCK |
| B2 | `npm test` | 0 red, and the tests include a case for the new behaviour plus an edge case (silence, very short buffer, tempo at the min/max bound) | BLOCK |
| B3 | `npm test` shows the count | 10 tests in 1 file on 09/12; the number does not go down and nothing is skipped | BLOCK |
| B4 | `npm run build` then `npm pack --dry-run` | build exits 0; the tarball holds only `dist/`, `LICENSE`, `README.md`, `package.json` (7 files, about 20 kB on 09/12) | BLOCK |
| C2 | Read the diff for numeric literals | thresholds and defaults are named constants in one place (`DEFAULT_HOP` is the pattern) | SCORE |
| C3 | `wc -l src/index.ts` | file stays readable; a new function is at most about 80 lines | SCORE |
| C4 | `git grep -n "<removed name>"` | no orphan references, no commented-out code | SCORE |
| C5 | Read the diff for empty `catch` and swallowed errors | none; bad input gives a defined result or a clear thrown error, documented in the README | BLOCK |
| D1 | run a secret scan (any scanner) and read the diff | 0 findings; no key, token or personal path in code, tests or README | BLOCK |
| E1 | `git diff origin/main -- src/index.ts` on exported names and signatures | no export removed or reshaped without a version bump (semver: breaking change means a new major, or minor while below 1.0, and a README note) | BLOCK |
| G1 | compare README "API" and "Notes and limits" with the exports | README signatures, defaults and limits match the code | BLOCK |
| G2 | `git log -1 --format=%B` | subject `type(scope): what and why` | SCORE |
| G3 | the filled scorecard is pasted in the PR description | every row has evidence | SCORE |

Rows not listed (D2 to D4, E2 to E5, F1) are N/A for a pure-function library with no I/O, no network, no storage.

### H — specific to this repo
| ID | Check | Pass when | Type |
|---|---|---|---|
| H1 | `grep -n '"dependencies"' package.json` | no output: the package stays zero-dependency (only `devDependencies`) | BLOCK |
| H2 | Read the diff of `src/index.ts` | pure functions only: no file, network, clock, `Math.random` or module-level mutable state; the same input gives the same output (`sideEffects: false` stays true) | BLOCK |
| H3 | Read the diff of tests and fixtures | synthetic signals (click tracks, known tempos) only; no real or copyrighted audio committed | BLOCK |
| H4 | exports of `src/index.ts` | `analyzeWaveform`, `onsetEnvelope`, `estimateTempo`, `beatTimes` and the `OnsetEnvelope` / `WaveformAnalysis` types are still exported with unchanged meaning (6 `export` lines on 09/12) | BLOCK |
| H5 | `git rev-parse --abbrev-ref HEAD` | change goes through a pull request from a branch, not straight to `main` | BLOCK |
| H6 | `git diff origin/main -- package.json package-lock.json` | no new runtime dependency; dev dependency changes come from Renovate or have a reason | BLOCK |

## Known baseline, measured 09/12/2026
- `npm run typecheck` exit 0; `npm test` 10 passed in 1 file (0.8 s); `npm run build` exit 0; `npm pack --dry-run` 7 files, 6.8 kB packed.
- Secret scan: 0 findings.
- There is no linter, no formatter and no CI workflow in the repo; C3 and C4 are checked by hand.

## Scorecard template
```
QC beat-grid @ <short sha> · reviewer: <name> (not the author) · <date>
| ID | Result (PASS/FAIL/N-A, points) | Evidence (command -> output line) |
| B2 | PASS | npm test -> Tests 10 passed (10) |
Total: BLOCK <passed>/<total> · SCORE <x>/12 (need 9) -> PASS / FAIL
```
