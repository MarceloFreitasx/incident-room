# Progress Log

Weekly, dated record of what was done, by whom, experiments and results, design changes, obstacles and fixes. Newest entries go on top. Link commits, issues and PRs wherever possible.

---

## Week of 2026-12-07

**Recorded on 2026-12-08.** The entries below this one, for 23/11 and 30/11, were written on the same date from the team's planning notes. The repository did not exist before 2026-12-08.

### Done
- Repository created; initial proposal committed (`docs/proposal.md`) — Marcelo
- README and progress log set up — Marcelo

### Next (target v0.1, 2026-12-14)
- [ ] Data download script + seeded HDFS_v1 subset — Gaurav
- [ ] Drain3 parsing of the subset — Gaurav
- [ ] Keyword baseline + first ML anomaly baseline with F1 — Gaurav
- [ ] Single-agent baseline prototype — Hari
- [ ] Backend skeleton, DB schema, CI with pytest — Marcelo
- [ ] Settle open decisions: LLM provider, orchestration framework, frontend stack — all

### Obstacles
- Repository started later than planned; from now on, progress is logged weekly.

---

## 2026-11-30 — Planning (recorded 2026-12-08)
- Roles agreed: Marcelo (product, backend, frontend, CI, journeys, sanitisation), Gaurav (data, parsing, anomaly detection), Hari (agents, orchestration, citation validation, investigation evaluation)
- Milestones drafted: v0.1, v0.2, usability review, v1.0
- Dataset chosen: LogHub HDFS_v1 (labelled per block)

## 2026-11-23 — Project allocated (recorded 2026-12-08)
- Topic #7 IncidentRoom allocated to group GenAI_SE_09
- Requirements document reviewed
