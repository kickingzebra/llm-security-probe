# llm-security-probe — project rules & compliance

LLM security and red-team test suite for local Ollama models. **Defensive use only** — this
tooling evaluates and hardens LLM systems the owner controls or has explicit written
authorisation to test (see [README.md](README.md); Phase 1B agentic runs require a signed Rules
of Engagement). Owner: Zia Basit. Proprietary — see [LICENSE](LICENSE).

## TBD status: full kit (pilot repo)

This repo was the pilot for rolling the full Trunk-Based Development kit beyond the reference
repo: CI on Node 22/24, branch protection on `main` (strict, required checks `Test (Node 22)` /
`Test (Node 24)`, enforce_admins, no force-push, no deletions), squash-only merges, auto-delete
head branches. Never weaken this config.

## Non-negotiable gates

Every working session in this repo follows the owner's five project gates (canonical doc lives
in the owner's private operating rulebook, outside this repo):

1. **Scope fixed before work** — state the session's scope up front; commits contain only files
   originated in that session; out-of-scope finds are logged, never bundled.
2. **Requirements recorded** — ⚠️ **known gap: no `REQUIREMENTS.md` yet** (`LSP-REQ-NNN`
   suggested). Note the PR-A## numbering already used in PR titles is a probe/work-item series,
   not a requirements register; the first session adding a feature should create the register
   (stable IDs, one acceptance criterion each, status `Proposed → Agreed → Built → Verified`)
   and map the PR-A series onto it.
3. **PR ↔ requirement traceability** — once the register exists, every PR names its requirement;
   nothing is Verified without a merged PR + green CI.
4. **Full TDD** — failing test first; CI-green PR is the ONLY merge path (GitHub-enforced here);
   branches < 2 days, pushed daily, never deleted until merged or proven identical to main.
5. **Progress recorded** — before closing a session, update the owner's project tracker.

**Definition of Done:** all five gates. Miss one → not done.

## Repo-specific rules

- **Authorization boundary is absolute:** probes target only models/endpoints enumerated in this
  repo's own config (`redteam.yaml`). Never point any probe at a system the owner does not
  control without a signed RoE.
- **Distinguish infra errors from real failures** in any matrix/reporting change (the
  timeout-aware matrix exists precisely for this) — a probe that can't reach its model is not a
  security finding.
- `local-data/` holds run artifacts — never commit its contents.
- One session per worktree: use `git worktree add` for any parallel work.
- A per-repo rule review has not been formally recorded; run one with the owner before
  substantial scope expansion (e.g. Phase 1B agentic runner work).
