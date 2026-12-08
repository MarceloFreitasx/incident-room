# Contributing

## Workflow
1. Pick an issue assigned to you. Comment on it when you start.
2. Create a branch: `<name>/<issue-number>-<short-description>`, for example `gaurav/2-drain3-parser`.
3. Commit small and often, with clear messages (`Add block-level subset sampling`). Don't save everything for one big commit.
4. Open a pull request into `main` and write `Closes #<issue>` in the description.
5. At least **one other member** reviews it. CI must pass before merging.
6. Nothing is pushed directly to `main`.

## Weekly progress
Every week, add your part to `PROGRESS.md` under the current week:
- what you completed (with PR links);
- experiments and results (numbers, not just "it works");
- problems you hit and how you solved them.

The professor grades continuous progress. Don't leave this for the end.

## Never commit
- API keys or `.env` (use `.env.example` for variable names);
- dataset files (`data/` is git-ignored);
- large model files.

## Contracts
Shared interfaces live in `docs/contracts/`. If your change affects one, open the PR early and tag the other members.

## Guides
- Data & detection: `docs/guides/gaurav-data-and-detection.md`
- Agents & orchestration: `docs/guides/hari-agents.md`
- Product, backend & frontend: `docs/guides/marcelo-product-and-backend.md`
