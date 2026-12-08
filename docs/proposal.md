# IncidentRoom: Project Proposal

**Course:** Deep Learning and Generative AI (PW26 – SE02)
**Group:** GenAI_SE_09
**Members:** Marcelo Freitas (lead), Gaurav Singh, Hari Hara Sri Manikanta
**Allocated topic:** #7 IncidentRoom, Multi-Agent Log Investigation
**Proposal date:** 2026-12-08 (topic allocated 2026-11-23)

> Technology decisions were settled on 2026-12-08 (see Section 7).

---

## 1. Problem statement

When a distributed system fails, the on-call engineer gets thousands to millions of log lines. Most of them are routine. The relevant evidence is spread across services, timestamps and repeated patterns. Two separate questions have to be answered:

1. **Is something abnormal?** This is *anomaly detection*, which can be measured against benchmark labels.
2. **Why did it happen?** This is *root-cause reasoning*. It usually has no ground truth, and LLMs tend to answer it with confident but unsupported stories.

Current LLM "summarise my logs" tools blur these two questions. They produce fluent explanations that do not cite the lines they rely on, they mix observation with speculation, and they can be manipulated by text inside the logs themselves.

**IncidentRoom** is an incident-investigation workspace. Specialised agents triage anomalies, retrieve evidence, propose competing hypotheses and challenge weak claims. A human reviewer accepts, rejects or revises each hypothesis. Every statement in the final incident report links to the exact log lines that support it. Root causes are always presented as hypotheses with stated uncertainty, never as verified facts.

## 2. Intended users

| User | Need | How IncidentRoom helps |
|---|---|---|
| **On-call / SRE engineer** (primary) | Understand an incident quickly under time pressure | Anomaly timeline, grouped events, ranked hypotheses with cited evidence |
| **Incident reviewer / team lead** | Check that conclusions are justified before a post-mortem | Accept / reject / revise workflow, audit trail, competing explanations |
| **Post-mortem author** | Produce a traceable written report | Exportable structured report with evidence links and confidence limits |

The product is a simulated operations environment. It never connects to or executes commands on real infrastructure. All remediation steps are proposals only.

## 3. Functional requirements

### 3.1 Required by the brief
| ID | Requirement |
|---|---|
| FR-01 | Import a fixed system-log collection (LogHub HDFS subset) |
| FR-02 | Identify abnormal sequences and related events |
| FR-03 | Assign log-analysis and hypothesis-review roles to separate agents |
| FR-04 | Retrieve evidence for suspected incidents |
| FR-05 | Generate a source-linked incident report |
| FR-06 | Track unresolved hypotheses and simulated remediation proposals |
| FR-07 | Integrated, usable application with input validation, recoverable failures and retained state |
| FR-08 | Incident workspace: time-filtered import, anomaly timeline, linked events, investigation notes, case statuses |
| FR-09 | Separate agents/modules for anomaly triage, evidence retrieval and hypothesis review, each with a defined I/O contract |
| FR-10 | Correlate events by timestamp, service/block identifiers and repeat patterns; separate observed evidence from speculative causes |
| FR-11 | Reviewer can accept, reject or revise a hypothesis and attach exact supporting log lines to the incident record |
| FR-12 | Structured report: detected anomaly, evidence, competing explanations, confidence limits, suggested simulated next checks |
| FR-13 | Feedback loop: a rejected hypothesis triggers a *new* evidence search, not a paraphrased summary |
| FR-14 | Dashboard: case volume, false alerts, investigation history; all corrective actions simulated |

### 3.2 Product extensions (planned beyond the brief)
| ID | Extension | Priority |
|---|---|---|
| EX-01 | "Why this line?" panel: shows which agent cited a line and for which claim | Should |
| EX-02 | Side-by-side view of the single-agent report and the multi-agent report for the same case | Should |
| EX-03 | Per-case cost and latency meter (tokens, API spend, time per agent step) | Should |
| EX-04 | Markdown + JSON export of the incident report | Must |

## 4. Non-functional requirements

| ID | Requirement | How we meet it |
|---|---|---|
| NFR-01 | Raw logs immutable | Raw files stored read-only with a content hash; derived data in separate tables |
| NFR-02 | No execution of real infrastructure commands | No shell/network tool is exposed to agents; remediation is a data record only |
| NFR-03 | Preserve event IDs, timestamps and time zones | Every parsed line keeps `line_id`, original raw text, original timestamp string and normalised UTC timestamp |
| NFR-04 | Separate labelled anomaly detection from root-cause claims | Different data models: `AnomalyFinding` (measurable) vs `Hypothesis` (status, evidence, confidence, never "verified") |
| NFR-05 | Sanitise log content against prompt injection | Log text is passed to LLMs only as delimited, escaped data; an injection detector flags suspicious lines; system instructions are never built from log text |
| NFR-06 | Each conclusion stored with evidence and uncertainty | A hypothesis cannot be saved without ≥1 cited `line_id` and a confidence field; the citation validator rejects line IDs that do not exist |
| NFR-07 | Ingestion limits, case permissions, per-incident budgets | Max file size / line count on import; case owner + reviewer roles; hard token/cost cap per case |
| NFR-08 | Auditable agent messages and reviewer changes | Append-only event log for agent outputs and reviewer actions, stored apart from the original evidence |
| NFR-09 | Reproducible, affordable, no GPU | `docker compose up` local start, `.env.example` without secrets, CPU-only models, documented API-cost budget |
| NFR-10 | Automated tests of core components | Unit tests for parser, detector, citation validator, sanitiser and agent contracts; CI on every PR |

## 5. Dataset and license review

- **Dataset:** LogHub **HDFS_v1**: Hadoop Distributed File System logs. Labelled per block (`BlockId` → Normal/Anomaly). 38.7 hours, ~11.2 million lines, 1.47 GiB.
- **Source:** github.com/logpai/loghub, download from Zenodo record 8196385.
- **Terms:** freely available for research and academic work. The repository's custom "LICENSE OF LOGHUB" (no SPDX license) permits research/academic use on condition that we reference the loghub repository and cite the Loghub (ISSRE 2023) and Loghub-2.0 (ISSTA 2024) papers. Our use (course project, no redistribution of data) complies.
- **What the labels support:** block-level anomaly detection (normal vs anomalous). **What they don't support:** root cause. There are no root-cause labels. Root-cause hypotheses are therefore evaluated through hand-reviewed scenarios (Section 9), not against the dataset.
- **Handling:** the dataset is **not committed** to the repository. `scripts/download_data.py` fetches it and verifies checksums. We work with a reproducible, seeded subset (for example 50k–200k lines) for development.

## 6. Architecture

```mermaid
flowchart LR
    subgraph Ingestion
        A[Raw HDFS logs<br/>read-only + hash] --> B[Parser<br/>Drain3 templates]
        B --> C[(Event store<br/>line_id, ts, block_id,<br/>template_id, raw)]
    end
    subgraph Detection
        C --> D[Feature builder<br/>event-count vectors per block]
        D --> E[Anomaly classifier<br/>baseline + improved]
        E --> F[(Anomaly findings)]
    end
    subgraph Agents["Investigation agents (orchestrated)"]
        F --> G[Triage agent<br/>groups & prioritises]
        G --> H[Evidence retrieval agent<br/>search by block, time, template]
        H --> I[Hypothesis agent<br/>competing explanations]
        I --> J[Critical reviewer agent<br/>challenges weak claims]
        J -- rejected --> H
    end
    K[Sanitiser /<br/>injection guard] -.-> H
    L[Citation validator] -.-> J
    J --> M[(Case store<br/>hypotheses, evidence,<br/>audit log)]
    M --> N[Web UI<br/>workspace, review,<br/>dashboard, export]
    N -- accept / reject / revise --> M
    N -- rejected hypothesis --> H
```

**Agent contracts (summary)**

| Agent | Input | Output |
|---|---|---|
| Triage | Anomaly findings + case time window | Prioritised event groups with reasons |
| Evidence retrieval | Event group or hypothesis + search constraints | List of `line_id`s with relevance notes |
| Hypothesis | Event groups + evidence | 1–N hypotheses, each with cited `line_id`s, confidence and "observed vs inferred" split |
| Critical reviewer | Hypotheses + evidence | Per-claim verdict (supported / weak / unsupported), objections, request for more evidence |

All agent outputs are structured JSON validated against schemas. Invalid outputs are retried within the budget, then surfaced as a recoverable error.

## 7. Methodology and technologies

| Layer | Proposed choice | Status |
|---|---|---|
| Log parsing | Drain3 (template mining) | Decided |
| Anomaly detection | Event-count vectors per block → logistic regression / Isolation Forest (scikit-learn), with a keyword baseline | Proposed |
| Evidence retrieval | Structured filters (block, time, template) + embedding search over templates (CPU sentence-transformers) | Proposed |
| Agent orchestration | LangGraph (stateful graph, feedback loop, resumable runs) | Decided |
| LLM | Google Gemini API: a Flash-class model for triage/retrieval, a Pro-class model for hypothesis and review; the free tier is used for development | Decided |
| Backend | Python, FastAPI | Decided |
| Storage | SQLite for development, PostgreSQL optional | Proposed |
| Frontend | React + TypeScript (Vite) | Decided |
| Tooling | Docker Compose, GitHub Actions CI, pytest | Proposed |

Technical work beyond "calling an API": the parsing and detection pipeline, the evidence retrieval and citation validation, the injection guard, the orchestrated feedback loop, and the full evaluation harness.

## 8. Baselines

1. **Anomaly-detection baseline:** keyword/rule detector (block flagged if it contains WARN/ERROR/exception templates), compared with the trained classifier.
2. **Investigation baseline (required):** a **single LLM agent** that receives the anomalous lines and writes the incident report in one pass. It is compared with the specialised multi-agent workflow.

## 9. Evaluation plan

| What | Dataset / cases | Metrics |
|---|---|---|
| Anomaly detection | ≥ 40 labelled anomaly/normal block sequences (held-out, stratified; we aim for a larger held-out set) | Precision, recall, **F1**, false-alert rate |
| Evidence quality | 15 hand-reviewed incident scenarios with expected evidence lines | **Evidence precision** (and recall), citation validity |
| Reasoning honesty | Same 15 scenarios | **Unsupported root-cause claims** per report |
| Human review | Reviewer decisions vs team gold judgments | **Analyst review accuracy** |
| Efficiency | All scenarios | Triage time, latency, tokens, **API cost per incident** |
| Robustness | Dedicated test cases | Behaviour under **conflicting evidence, duplicate entries, missing timestamps, injection-like log messages** |

**Comparison:** single-agent vs multi-agent on evidence precision, unsupported hypotheses, triage time and API cost. **All failures are reported**, not only successful cases, along with the performance/cost trade-offs.

**Usability review:** at least 3 people outside the team complete the journeys below. We log their difficulties, reproduce critical defects, and ship at least one improvement (or document a justified decision not to change).

## 10. End-to-end user journeys and success criteria

| # | Journey | Measurable success criteria |
|---|---|---|
| J1 | **Import & triage:** user imports a log subset with a time filter; the system parses it and shows an anomaly timeline | Import of the reference file finishes with 0 lost lines (line count in = line count stored); anomalies appear on the timeline; invalid file type/size is rejected with a clear message |
| J2 | **Investigate & hypothesise:** user opens an anomaly group; agents return competing hypotheses with cited lines | 100% of cited `line_id`s exist in the event store; every hypothesis shows observed vs inferred parts and a confidence value |
| J3 | **Reviewer objection & revision:** reviewer rejects a hypothesis; the system runs a new evidence search and proposes a revised one | The revised hypothesis cites at least one line not cited before, or explicitly states that no new evidence was found; the rejection is recorded in the audit log |
| J4 | **Report & export:** reviewer accepts hypotheses and exports the incident report | The report contains anomaly, evidence, competing explanations, confidence limits and simulated next checks; every claim links to log lines; export reproduces identically from saved state |
| J5 | **Failure & recovery (malicious / broken input):** user imports logs with duplicates, missing timestamps and an injected instruction; or the LLM API fails mid-investigation | Injected text is flagged and not followed; duplicates/missing timestamps are reported, not silently dropped; after an API failure the case resumes from the last saved step without losing reviewer work |

These journeys are scripted with reproducible inputs and expected outcomes in `tests/journeys/`.

## 11. Milestones

| Target date | Release | Content |
|---|---|---|
| 2026-12-14 | **v0.1** (feasibility & baseline) | Repo, proposal, data download script, Drain3 parsing, keyword + ML anomaly baseline with first F1 numbers, single-agent baseline prototype |
| 2026-12-21 | **v0.2** (integrated end-to-end workflow) | Multi-agent pipeline, case store, reviewer actions, basic UI, report export |
| 2027-01-05 → 01-09 | Usability review | 3 external testers, defect log, fixes |
| 2027-01-11 | **v1.0** (tested product & final evidence) | Full evaluation, robustness tests, dashboard, final README/metrics/limitations |
| Last 2 weeks of semester | Presentation | Live demo of the full incident lifecycle |

Each release gets a Git tag, a short changelog and a reproducible demo/test command. Progress is logged weekly in `PROGRESS.md`.

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Late repository start (created 2026-12-08) | Less visible history | Weekly PROGRESS entries from now on; small, frequent PRs |
| v0.2 week overlaps with thesis presentations and holidays | Integration delay | Agree integration owner per week; freeze interfaces (agent contracts, DB schema) by v0.1 |
| LLM cost / free-tier rate limits (Gemini) | Budget, slow evaluation runs | Per-case token cap, Flash-class model for triage, cached responses for evaluation runs, retry with backoff |
| Hallucinated citations | Core requirement fails | Citation validator rejects non-existent line IDs; reviewer agent checks claim/evidence match |
| No root-cause ground truth | Weak evaluation | Hand-reviewed scenarios with team gold judgments; inter-member agreement check |
| Prompt injection via log text | Security / wrong conclusions | Sanitiser, data/instruction separation, dedicated injection test set |
| Dataset size (1.47 GiB) | Slow iteration | Seeded subsets for development; full set only for final metrics if feasible |

## 13. Responsibilities

All three members must understand and be able to explain the whole system. Ownership below defines who leads each area, not who is allowed to touch it.

| Member | Lead areas | Evaluation ownership |
|---|---|---|
| **Marcelo Freitas** (lead) | Product & UX, backend API, case store & audit log, frontend (workspace, review, dashboard, export), CI, sanitiser / injection guard | User journeys J1–J5, robustness & injection tests, usability review |
| **Gaurav Singh** | Data download & subsets, Drain3 parsing, feature building, anomaly baselines and classifier | Anomaly F1 / false-alert evaluation, held-out split |
| **Hari Hara Sri Manikanta** | Agent design & orchestration, evidence retrieval, citation validator, single-agent baseline | Evidence precision, unsupported-claim rate, single vs multi-agent comparison, cost/latency |

Cross-review rule: every PR is reviewed by at least one member from a different area.

## 14. References

- Zhu, J. et al. *Loghub: A Large Collection of System Log Datasets for AI-driven Log Analytics.* ISSRE 2023. arXiv:2008.06448
- Jiang, Z. et al. *A Large-Scale Evaluation for Log Parsing Techniques: How Far Are We?* (Loghub-2.0). ISSTA 2024. arXiv:2308.10828
- He, P. et al. *Drain: An Online Log Parsing Approach with Fixed Depth Tree.* ICWS 2017.
