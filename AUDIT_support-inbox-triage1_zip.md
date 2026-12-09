# Audit of support-inbox-triage1.zip (Wed 9 Dec 2026)

**Verdict: this is a clean, honest rebuild. All five problems from the first zip are fixed.** The numbers it reports are real: I re-scored every prediction file with the bank's own scorer and got the same results. The project is sound. What still stands between it and our repository is who owns it and a few clean-up items, not its quality.

## What is in it

111 files, 65 MB unpacked. It includes:

- its own git history: 5 commits, **all authored by OmRohamare**, on 8 Dec between 23:34 and 23:48 IST
- `client/`, `src/` (baseline, calibration, data, error_analysis, evaluate, keyword_router, neural, predict, text_utils)
- 15 tests
- `configs/operating_point.json`
- models: baseline 12.8 MB, baseline_before 5.8 MB, neural 6.7 MB, BiLSTM 2.1 MB
- validation and Field A results
- filled `docs/`, the README, and an AI log

## The five problems from the first zip

| # | Problem in the first zip | Now | Evidence |
|---|---|---|---|
| 1 | Client files rewritten | **Fixed** | All 7 files in `client/` are byte-identical to the kit, and so are `.github/`, `tools/`, `prompts/`, `setup.sh`, `ERROR_TAGS.md` and `SCRUM_PLAN.md`. |
| 2 | Wrong frozen test | **Fixed** | SHA-256 is `6f0c377f…`, the client's copy, with ids T0001 to T3380. |
| 3 | Synthetic field sample B | **Fixed** | There is no `field_b.csv`, only the empty template. The README says field B is still to be collected from real people. |
| 4 | Early frozen-test runs | **Fixed** | There is no `test_runs.log` and no `results/final/`. `src/evaluate.py` refuses to run the test without `--confirm-freeze` and a clean tree. |
| 5 | Files that shouldn't be committed | **Partly** | `data/raw/`, `.pytest_cache/` and `__pycache__/` are still in the folder, but `.gitignore` keeps them out of git. `ai/build_session_log.md` is committed (2.8 KB), which you asked to exclude. The nested `.git` is still there. |

## Checks I ran

All checks used our own copy of the bank scorer (identical to the kit's). I didn't execute any code from the zip and didn't load its model files: `.joblib` files can run code when loaded.

**Leak check (`accept.py leaks`): PASS.** It found:

- 0 validation rows in training
- 0 Field A rows in training
- 21 training texts that also appear in the frozen test

They kept those 21 rows and recorded the choice in DEC-001. That's a defensible choice. We made the opposite one: we dropped our 26 overlapping rows.

**Re-scoring on their validation set** (2,001 Banking77 + 100 out-of-scope = 2,101; 162 fraud). Every number matches their README:

| System | Fraud missed | OOS auto | Misroutes | Auto-routed | Cost / 1,000 |
|---|---|---|---|---|---|
| Keyword router | 63 FAIL | 2 | 23.1% FAIL | 74.8% | Rs 69,910 FAIL |
| Baseline, word only (before) | 0 | 5 | 1.8% | 81.5% | Rs 2,806 |
| Baseline, word + char + OOF (after) | 0 | 3 | 1.4% | 83.9% | Rs 2,412 |
| Neural (EmbeddingBag) | 0 | 3 | 1.3% | 79.0% | Rs 2,919 |

**Re-scoring on Field A (360 messages, 90 fraud).** These match their README too:

| System | Fraud missed | Misroutes | Auto-routed | Cost / 1,000 |
|---|---|---|---|---|
| Baseline after | 1 PASS | 8.3% | 43.3% | Rs 13,800 |
| Neural | 8 FAIL | 10.8% | 38.6% | Rs 53,478 |

## Compared with our repository (AJ913/Buid_week_3)

The two validation sets differ (their 20% split vs our 15% grouped split), so their numbers and ours aren't strictly comparable.

| | Their zip | Ours |
|---|---|---|
| Validation cost, baseline | Rs 2,412 (after change) | Rs 2,729 |
| Validation cost, neural | Rs 2,919 | Rs 3,416 |
| Field A baseline | 1/90 fraud, Rs 13,800 | **0/90 fraud, Rs 8,711** |
| Field A neural | 8/90 fraud, Rs 53,478 | **4/90 fraud, Rs 30,867** |
| Stage 4 change done (before/after) | Yes: char n-grams + OOF noise weighting | Not yet (we tested OOS weighting and stopwords, both rejected) |
| Calibration | Temperature scaling, entropy gate, expected-cost check | Single threshold + fraud rule |
| Tests | 15 | 30 |
| Latency, visualisations, train-set metrics | No | Yes |

Their validation numbers are a little better. Ours hold up better on Field A, which is the closer test of real customers. Their decision logic has more parts tuned on validation: six thresholds plus a temperature, all chosen on the same validation set they report. That likely explains the bigger drop on Field A.

## Things to decide before using any of it

1. **Authorship.** Every commit is Om's. You told me only you should be the contributor in AJ913/Buid_week_3, so I wouldn't push this history there. If the team is meant to work together, the brief's own rule (`CONTRIBUTIONS.md` rule 1) wants each member committing under their own account. Then Om should open his work as his own PRs, not have it copied in under your name.
2. **AI log.** `ai/build_session_log.md` is committed. You asked to keep AI logs out.
3. **Two repositories, one project.** Only one can be the one that's marked. Carrying both to Thursday's freeze would double the work.

## Worth taking (as ideas, rebuilt in our code)

- The Stage 4 change and its before/after numbers: `char_wb (3,5)` features plus down-weighting suspected noisy training labels. Our README still needs a Stage 4 change, and theirs is already measured (Field A fraud 2/90 to 1/90).
- `src/evaluate.py`'s freeze guard, which refuses to run the frozen test on a dirty tree or without `--confirm-freeze`.
- `results/val/oof_noise_audit.json`: 134 suspected mislabelled training rows (1.7%).
