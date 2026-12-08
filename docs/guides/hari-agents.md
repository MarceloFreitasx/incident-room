# Guide: Agents & orchestration (Hari)

You own the **GenAI core** of IncidentRoom: the agents that investigate anomalies and the baseline we compare them against. The professor's key question is: *does the multi-agent workflow produce better-supported reports than a single LLM call?* Your work answers it.

Issues: **#4, #5** (milestone v0.1, due 14/12).
Read first: `docs/proposal.md` (sections 1, 4, 6, 8 and 9) and `docs/contracts/event-schema.md`.

---

## Core rules (non-negotiable, the grading depends on them)

1. **Every claim cites `line_id`s.** No citation, no claim.
2. **Cited `line_id`s must exist.** The citation validator rejects invented ones.
3. **Observed ≠ inferred.** "Block X had 3 `Exception in receiveBlock` lines" is observed. "The disk was probably full" is inferred. Keep them in separate fields.
4. **Root cause is never "verified".** It is a hypothesis with a confidence and limits.
5. **Log text is data, never instructions.** Logs may contain text like "ignore previous instructions". Always pass log lines inside clearly delimited data blocks, and never put log text into the system prompt.

---

## #4 Single-agent baseline (Gemini)

**Goal:** the simplest reasonable approach. It is the baseline the multi-agent system has to beat.

Steps:
1. Install the SDK: `pip install google-genai`. Read the key from the `GEMINI_API_KEY` environment variable (`.env`, git-ignored).
2. `src/baseline/single_agent.py`:
   - Input: all events of one anomalous block (from Gaurav's output; until it's ready, hand-copy a few blocks from `HDFS.log`).
   - Prompt: system instructions (role, rules 1–5 above) and the log lines as data, formatted like `[line_id=1234] <raw line>`.
   - Ask for **structured JSON output** (Gemini supports a response schema). Use the `IncidentReport` model from #5, or a simple version of it.
3. Record per run: model name, input/output tokens (`usage_metadata`), estimated cost, latency, and the raw response.
4. Run it on **at least 5 anomalous blocks** and save the outputs to `results/baseline/` (small JSON files, fine to commit).
5. Read the outputs critically and write in `PROGRESS.md`: Did it invent line IDs? Did it state causes as facts? Did it mix observation and speculation? **These failures are the motivation for the multi-agent design.**

## #5 Agent contracts + LangGraph skeleton + citation validator

**Goal:** the structure that v0.2 fills in.

Steps:
1. `src/agents/schemas.py`: Pydantic models. A starting point:

```python
class Evidence(BaseModel):
    line_id: int
    note: str                      # why this line matters

class Claim(BaseModel):
    text: str
    kind: Literal["observed", "inferred"]
    evidence: list[Evidence]       # min 1 item

class Hypothesis(BaseModel):
    id: str
    summary: str
    claims: list[Claim]
    confidence: Literal["low", "medium", "high"]
    limits: str                    # what this hypothesis can't explain
    status: Literal["proposed", "accepted", "rejected", "revised"] = "proposed"

class ReviewVerdict(BaseModel):
    hypothesis_id: str
    claim_verdicts: list[Literal["supported", "weak", "unsupported"]]
    objections: list[str]
    needs_more_evidence: bool
    evidence_request: str | None   # what to search for next
```

   Also define the inputs and outputs for **Triage** (anomaly findings → prioritised event groups) and **Evidence retrieval** (group or hypothesis + constraints → `list[Evidence]`).
2. `src/agents/graph.py`: a LangGraph `StateGraph` with the nodes `triage → retrieve_evidence → hypothesise → review`. Add a conditional edge **review → retrieve_evidence** when `needs_more_evidence` is true, with a max-iterations limit (for example 3). In v0.1, nodes can return stub data. The goal is a graph that runs end to end.
3. `src/agents/citations.py`: `validate_citations(obj, known_line_ids: set[int]) -> list[Error]`. It walks any model and reports every `line_id` that is not in the event store. In v0.2 it runs after **every** LLM output.
4. Tests in `tests/test_agents.py`:
   - schemas reject a claim with no evidence;
   - the validator catches a fake `line_id`;
   - the stub graph runs and stops at the iteration limit.

---

## Definition of done (v0.1)
- [ ] Baseline runs on ≥ 5 blocks, outputs + token/cost/latency saved
- [ ] Observed failure modes written in `PROGRESS.md`
- [ ] Schemas, stub graph and citation validator merged with tests passing in CI

## Gemini tips
- Use a **Flash-class model** while developing, because it's cheap and fast. Hypothesis/review may later use a Pro-class model.
- The free tier has rate limits. Add retry with backoff, and cache responses while iterating (same prompt → saved response).
- Use temperature 0 for evaluation runs so the results are reproducible.

## After v0.1 (preview)
In v0.2 you make the agents real (triage, hypothesis, critical reviewer) and run the **single-agent vs multi-agent comparison**. Later you build the 15 hand-reviewed incident scenarios together with Marcelo.
