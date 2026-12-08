# IncidentRoom

**Multi-agent log investigation workspace.** IncidentRoom detects anomalies in system logs and uses specialised agents to propose, and challenge, possible causes. It produces incident reports in which every claim links to the exact log lines behind it.

> Status: **pre-v0.1**. The project proposal is in [`docs/proposal.md`](docs/proposal.md) and weekly progress is in [`PROGRESS.md`](PROGRESS.md).

Course project for *Deep Learning and Generative AI* (PW26 – SE02), group GenAI_SE_09: Marcelo Freitas, Gaurav Singh, Hari Hara Sri Manikanta.

## What it does

1. **Import** a fixed log collection (LogHub HDFS_v1 subset) with a time filter. Raw logs are kept immutable.
2. **Detect** anomalous block sequences with a trained classifier, compared against a keyword baseline.
3. **Investigate** with separate agents for triage, evidence retrieval, hypotheses and critical review.
4. **Review**: a human accepts, rejects or revises each hypothesis. A rejected hypothesis triggers a new evidence search.
5. **Report** the anomaly, cited evidence, competing explanations, confidence limits and *simulated* next checks.

IncidentRoom never executes commands on real infrastructure. Root causes are always presented as hypotheses, never as verified facts.

## Architecture

See the diagram and agent contracts in [`docs/proposal.md`](docs/proposal.md#6-architecture).

## Getting started

_Coming in v0.1._

```bash
cp .env.example .env              # add your own API key; never commit .env
python scripts/download_data.py   # fetches HDFS_v1 from Zenodo (not committed)
docker compose up
```

## Tests

_Coming in v0.1._ `pytest`

## Evaluation

The metrics we will report are anomaly F1, evidence precision, the number of unsupported root-cause claims, analyst review accuracy, triage time and API cost. We compare a single-agent baseline with the multi-agent workflow. Results will be added here at v1.0.

## Releases

| Tag | Meaning |
|---|---|
| v0.1 | Feasibility & baseline |
| v0.2 | Integrated end-to-end workflow |
| v1.0 | Tested product & final evidence |

## Data & license

Logs come from [LogHub](https://github.com/logpai/loghub) (HDFS_v1), which is free for research and academic use. Please cite:

- Zhu et al., *Loghub*, ISSRE 2023
- Jiang et al., *Loghub-2.0*, ISSTA 2024

Dataset files are **not** stored in this repository.
