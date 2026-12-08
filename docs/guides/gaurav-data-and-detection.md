# Guide: Data & anomaly detection (Gaurav)

You own the **data foundation** of IncidentRoom. Everything else, including the agents, the database and the evaluation, is built on top of your output. Getting it clean and reproducible matters more than making it clever.

Issues: **#1, #2, #3** (milestone v0.1, due 14/12).
Read first: `docs/proposal.md` (sections 5, 7, 8 and 9) and `docs/contracts/event-schema.md`.

---

## The big picture

```
HDFS_v1 raw log ──► #1 subset ──► #2 Drain3 parsing ──► events (contract) ──► #3 block features ──► classifier ──► anomaly findings
                                                              │
                                                              └──► used by the DB (Marcelo) and the agents (Hari)
```

HDFS_v1 is labelled **per block**, not per line. A block (`blk_...`) is a group of lines that mention the same block ID. A block is either `Normal` or `Anomaly`. So the unit of detection is the **block**, not the line.

---

## #1 Data download + seeded subset

**Goal:** anyone can run two commands and get the same development data.

Steps:
1. `scripts/download_data.py`
   - Downloads `HDFS_v1.zip` from Zenodo record 8196385 into `data/raw/` (already git-ignored).
   - Verifies a SHA-256 checksum. Store the expected hash in the script.
   - Unzips `HDFS.log` and `preprocessed/anomaly_label.csv`. Check the exact file names after the first download and record them in the script.
2. `scripts/make_subset.py --seed 42 --n-blocks 5000`
   - Reads `anomaly_label.csv` and picks **whole blocks**: sample N blocks, stratified so the anomaly ratio matches the full data (about 3%).
   - Splits blocks into `dev` (~80%) and `heldout` (~20%), again stratified. Make sure the held-out set has **at least 40 blocks**, with both classes represented.
   - Writes `data/subset/HDFS_subset.log`. It contains every line that mentions a selected block, **in original order**, together with each line's original line number.
   - Writes `data/subset/labels.csv` with the columns `block_id,label,split`.
3. Add a "Data" section to the README with the two commands.

Pitfalls:
- **Don't sample random lines.** That breaks blocks apart and makes the labels meaningless.
- **Don't let the same block appear in both splits.**
- The full log is about 11M lines. Stream it line by line instead of loading it all into memory.

## #2 Drain3 parsing → event records

**Goal:** every line of the subset becomes one event record that follows `docs/contracts/event-schema.md` exactly.

Steps:
1. `pip install drain3`. Commit the Drain3 config (`drain3.ini`) so the templates are reproducible.
2. Split each line into `date time pid level component: content` with a regex. If the regex fails, set `parse_status="failed"`, keep `raw`, and still run Drain3 on the whole line.
3. Extract `block_ids` with `blk_-?\d+` (a line can mention more than one block).
4. Feed `content` to Drain3 to get `template_id` and `template`.
5. Flag exact duplicate lines with `is_duplicate_of`. Never delete them.
6. Write the output as `data/processed/events.parquet` (or JSONL). Agree on the format with Marcelo.
7. Tests in `tests/test_parser.py`:
   - a normal line parses correctly;
   - a line with no timestamp gives `timestamp_utc = null` and `parse_status = "partial"`;
   - a garbage line is kept with `parse_status = "failed"`;
   - line count in equals line count out.

**Share the first 20 output records with Hari and Marcelo before you merge.** Both of them depend on this format.

## #3 Anomaly baselines (keyword vs classifier)

**Goal:** the first real numbers for the project.

Steps:
1. **Feature building:** for each block, count how many times each `template_id` occurs. That gives one vector per block, the classic "event count matrix".
2. **Baseline A, keyword rule:** a block is anomalous if any of its lines has level `WARN` or `ERROR`, or a template containing `exception` / `fail` / `error`.
3. **Baseline B, ML:** train logistic regression on the `dev` blocks (try `class_weight="balanced"`, because the classes are imbalanced). Optionally also try Isolation Forest, which is unsupervised.
4. Evaluate **only on the `heldout` blocks**: precision, recall, F1 and false-alert rate, plus the confusion matrix.
5. Save the script as `src/detection/train.py`, fix every seed, and write the predictions to `data/processed/anomaly_findings.jsonl` as `{block_id, predicted, score, model, model_version}`.
6. Put a results table in `PROGRESS.md` (see below).

Pitfalls:
- Never tune anything (thresholds, hyperparameters) on the held-out set. Use cross-validation on `dev`.
- Report the keyword baseline even if it looks bad. The professor wants honest baselines.

---

## Definition of done (v0.1)
- [ ] `download_data.py` and `make_subset.py` run from a clean clone
- [ ] `events` output passes the four invariants in the contract
- [ ] Results table with both baselines on the held-out blocks
- [ ] Tests pass in CI
- [ ] Your work is in `PROGRESS.md` under the current week, with PR links

## How to report results in PROGRESS.md
```
### Anomaly baselines (held-out, N=… blocks, … anomalous)
| Model | Precision | Recall | F1 | False-alert rate |
|---|---|---|---|---|
| Keyword rule | … | … | … | … |
| Logistic regression | … | … | … | … |
Notes: what failed, what surprised you.
```

## After v0.1 (preview)
You will own the **evaluation set for anomaly detection** and help build the **robustness test logs**: duplicates, missing timestamps, and log lines with injected instructions.
