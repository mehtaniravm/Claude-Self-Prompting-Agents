# Implementation Plan — JIRA Story → Copilot Auto-Validation Pipeline

Source docs: `ADR-001-jira-copilot-validation-pipeline.md` (decision + why), `JIRA-Copilot-Auto-Validation-Guide.docx` (full how-to reference).

**Gate:** Do not start Phase 2 until Nirav has reviewed and approved the ADR and this plan.

## Phase 0 — Review (human gate, no code)
- Walk Nirav through ADR-001 and this plan.
- Confirm: target JIRA project(s), GitHub repo to host the workflow, who owns the JIRA bot account and PAT rotation.
- Output: explicit go/no-go before touching credentials or code.

## Phase 1 — Credentials & scaffolding
- Create JIRA bot/service account + API token.
- Create fine-grained GitHub PAT (this repo only, dispatch-only permission).
- Add repo secrets: `COPILOT_AUTH_TOKEN`, `JIRA_BOT_EMAIL`, `JIRA_API_TOKEN`.
- Do not commit any secret values — repo secrets only.

## Phase 2 — Prompt migration
- Create `.github/prompts/story-validation.md`.
- Migrate Nirav's current Copilot Chat validation checklist (INVEST, acceptance criteria, business value) verbatim into this file.
- Nirav reviews the migrated checklist for accuracy before merge — this is the actual validation logic, gets highest scrutiny.

## Phase 3 — Workflow
- Create `.github/workflows/validate-story.yml` per the guide (repository_dispatch trigger, headless Copilot CLI step, ADF-formatted comment write-back).
- Add timeout-minutes and a failure-path fallback comment step (per ADR consequences).

## Phase 4 — JIRA Automation rule
- Configure in JIRA: Issue Created → condition Issue Type = Story → Send web request to `dispatches` endpoint.
- This step is UI config in JIRA, not code — document the exact rule config in a short README alongside the workflow for reproducibility.

## Phase 5 — End-to-end test
- Test Story with complete acceptance criteria → expect IMPLEMENTABLE verdict comment.
- Test Story missing acceptance criteria → expect NOT IMPLEMENTABLE with specifics.
- Deliberately break the CLI step once → confirm fallback failure comment fires, not silence.

## Phase 6 — Rollout
- Scope JIRA Automation rule to production project(s).
- Notify POs what the bot comment looks like.
- Confirm audit trail is visible in both JIRA Automation audit log and GitHub Actions run history.

## Explicit non-goals for this pass
- Not building retry/backoff beyond the single fallback comment (revisit if failure rate warrants it).
- Not migrating off the webhook hop even if native JIRA↔Copilot integration ships mid-project — that's a future ADR revisit, not in scope now.
