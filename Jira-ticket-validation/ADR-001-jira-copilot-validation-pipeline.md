# ADR-001: Automated JIRA Story Validation via Headless Copilot CLI

**Status:** Proposed
**Date:** 2026-08-13
**Deciders:** Nirav Mehta (approve architecture); JIRA site admin (approve Automation rule + bot account); GitHub org admin (approve PAT + Actions secrets)

## Context

Today, validating whether a JIRA Story is implementable (INVEST checks, acceptance criteria present, business value stated) is a manual step: paste the story into GitHub Copilot Chat, ask if it's implementable, read the verdict. This sits at the front of the Agentic SDLC factory — every story a Product Owner writes should pass through this gate before the rest of the pipeline touches it.

Constraints:
- No new applications to host or patch.
- Only native JIRA Cloud + GitHub services (both already in use).
- Must trigger automatically on every new Story, not on demand.
- Verdict must land as a visible comment on the Story itself.

## Decision

Use JIRA Cloud Automation's native "Issue Created" trigger to fire an outbound webhook into GitHub's `repository_dispatch` API. A GitHub Actions workflow runs GitHub Copilot CLI in headless mode (`copilot -p ... -s --no-ask-user`) against a version-controlled prompt file, then writes the verdict back to the Story via JIRA REST API v3 (`POST /issue/{key}/comment`, body in Atlassian Document Format).

## Options Considered

### Option A: JIRA Automation → GitHub Actions → JIRA REST API (chosen)
| Dimension | Assessment |
|---|---|
| Complexity | Low — three native services, no new compute to provision |
| Cost | Included in existing JIRA Cloud + Copilot + GitHub licensing |
| Scalability | Fine for story-creation volume (event-driven, not polling) |
| Team familiarity | High — team already runs GitHub Actions, JIRA agile workflows |

**Pros:** zero new infrastructure; validation prompt lives in version control (auditable, PR-reviewable); execution log and audit trail both native (Actions run history + JIRA Automation audit log).
**Cons:** Copilot CLI headless mode is young (GA Feb 2026) — flags/behavior may shift; cross-system webhook auth (GitHub PAT sitting in a JIRA Automation action) is a credential to manage carefully.

### Option B: JIRA Automation webhook → GCP Cloud Function (fits existing GKE stack)
**Pros:** keeps orchestration inside GCP alongside the rest of the stack.
**Cons:** requires provisioning and maintaining a new function, IAM bindings, and Secret Manager entries — violates the "no new apps to maintain" constraint more than Option A does, since GitHub Actions runners are already zero-maintenance from our side.

### Option C: Reuse existing n8n instance (Jarvis)
**Pros:** infrastructure already running, generic HTTP + shell nodes could call Copilot CLI.
**Cons:** couples a personal automation instance to an org SDLC gate; uptime/ownership of Jarvis isn't scoped for production team workflows; mixes personal and team concerns in one system.

### Option D: JIRA Automation only, no external compute
**Cons:** JIRA Automation's "send web request" action cannot execute the Copilot CLI itself — no compute environment. Not viable without adding a runner somewhere, which reduces to Option A, B, or C.

## Trade-off Analysis

Option A wins on the stated constraint (no new apps) because GitHub Actions is not new infrastructure — it's already the team's CI surface. Option B is architecturally cleaner (single cloud) but adds infra the team would own end-to-end. Option C is fastest to stand up but blurs personal/production ownership lines and isn't recommended for a team-facing SDLC gate.

## Consequences

- **Easier:** every Story gets a validation verdict with no manual Copilot Chat step; the validation checklist becomes version-controlled and change-managed via PR instead of living in ad hoc chat prompts.
- **Harder:** debugging now spans two systems (JIRA Automation audit log + GitHub Actions run log) instead of one; a GitHub PAT now lives inside JIRA Automation's action config as a credential to rotate.
- **To revisit:** re-test after Copilot CLI headless mode updates (young feature, GA Feb 2026); if Atlassian ships a native GitHub Copilot integration for JIRA, re-evaluate whether the webhook hop is still needed.

## Action Items
1. [ ] Provision JIRA bot/service account + API token
2. [ ] Provision scoped GitHub fine-grained PAT (dispatch-only, this repo)
3. [ ] Commit `.github/prompts/story-validation.md` (migrated from current Copilot Chat checklist)
4. [ ] Commit `.github/workflows/validate-story.yml`
5. [ ] Configure JIRA Automation rule (Issue Created → Story → webhook)
6. [ ] End-to-end test on throwaway Story, including a deliberately incomplete one
7. [ ] Add failure-path comment (CLI failure ≠ silent pass)
8. [ ] Rollout to target project(s)
