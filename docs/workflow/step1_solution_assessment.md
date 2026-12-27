# Step 1: Solution Assessment (Optional)

_Read this file only if the feature is complex enough to require Step 1. Pause again after finishing until the user replies with “Approved Step 1.”_

## Debug state
On entry or resumption, restore and record state using [Railspike Debug Mode](../../RAILSPIKE.md#railspike-debug-mode).

## Effort estimation

For a selected effort-study cycle, restore its study state and preserve intake before detailed inspection; capture the Step 1 projected-total snapshot for the recommended scope before handoff. Unselected cycles have no scoring requirement. Follow [Experimental Effort Estimation](../../RAILSPIKE.md#experimental-effort-estimation).

When [extended estimates](../effort-estimation.md#extended-estimates) are enabled, inherit/record that mode and include a complete scoped-cycle estimate for **every option**, with its main complexity driver and material uncertainty. Use a point or range against the frozen references, common starting assumptions and explicit outcome differences. If references are unavailable, give the reason instead of a number; preserve the recommended-cycle snapshot separately. Re-estimate combined/revised options with stable identities and append scope/score changes; do not sum alternatives. No additional option fields are required when the extension is off.

## Objective
Resolve uncertainty when there are multiple viable approaches, complex trade-offs, or an unclear direction before investing in further planning.

## Deliverable
- Ultra-concise comparison document located in `docs/plans/`: about a three-minute read (about 600 words), with about 100 words per option; see [plan length](../../RAILSPIKE.md#plan-length)
- Filename: `{feature_name}_step1_solution_assessment.md`

## Structure
- Include **Concepts touched**, with candidates by option where needed; follow [concept guidance](../concepts.md#planning).
- Standard Plan navigation bar (template in `RAILSPIKE.md`)
- `## Original Query` first: preserve the request except grammar, spelling, capitalization, punctuation, and formatting fixes; do not summarize or omit anything
- When the query alone would leave the requested outcome unclear, follow it with `## Understood Intent`: a brief, clearly labeled statement of the inferred goal and relevant context. Do not invent scope or replace the original query; omit this section when it adds no useful clarification.
- Problem statement (1 sentence)
- ≥2 solution options tagged sequentially (Option A/B/C/etc.). After its estimate line when enabled, start each option with one concise standalone paragraph explaining the approach and how it addresses the problem, then list pros/cons as bullets. Give each option a `Storage changes:` line, `none` or the stored data it adds, changes or removes in plain words; see [Storage changes](../../RAILSPIKE.md#storage-changes).
- Recommendation, including vertical-slice viability. If the recommended estimate is above 1.0, discuss a split and suggest an [epic checklist](epic_checklist.md); create one only on request
- In extended mode, put a standalone bold `Estimate: <value>` line directly beneath each option heading, before its approach paragraph; keep driver/uncertainty and shared metadata separate. Use a dedicated estimate column for a comparison table. Follow [estimate presentation](../effort-estimation.md#estimate-presentation), including the separate cycle estimate and plain numbers without approximation signs.
- Sign beneath each authored/revised contribution using [agent attribution](../../RAILSPIKE.md#agent-attribution); include model/settings only when verified and preserve prior signatures.

## Guardrails
- Keep content at a high level; no implementation details or code
- Follow the [writing style](../../RAILSPIKE.md#writing-style) for every paragraph and bullet

Record incidental requests and their disposition under [Enhancement Requests](../../RAILSPIKE.md#enhancement-requests) in this artifact; revisions do not approve advancement.

## Review and revision
Treat the options as material for discussion. The user may choose one, combine compatible parts, reject assumptions, or ask for another approach. Revise the current assessment and recommendation, rechecking compatibility, tradeoffs, risks, and scope. Preserve the Original Query; record the revised direction separately. A request for changes does not approve the step or authorize Step 2.

## Next
Before the completed-step handoff, restore mode state and, if enabled, save the full diagnostic report under [Railspike Debug Mode](../../RAILSPIKE.md#railspike-debug-mode) and include only one short debug line linking to the saved log in the handoff, before approval.

After writing Step 1, only if the conversation already contained discussion before the current Step 1 task began, share the Step 1 link and include this exact reminder once per cycle, before requesting approval. Otherwise omit both the link and reminder. Discussion needed to draft the current Step 1 does not itself trigger them:

> Reminder: Now is a good opportunity to /new or /clear.

The reminder is advisory; to carry the cycle into a new chat, the user can ask for a [handoff prompt](../../RAILSPIKE.md#handoff-prompts). Do not require a reset or repeat it on revisions or resumption. Before requesting approval, commit and push Step 1 under [commit on write](../../RAILSPIKE.md#commit-on-write), in `docs/plans/{feature_name}/` with its index entry; do the same for each revision. Request “Approved Step 1” and stop. Do not create Step 2 until the user explicitly responds with “Approved Step 1.” When approval arrives, follow the [approval commit gate](../../RAILSPIKE.md#approval-commit-gate): record the approval in Step 1's `Status:` line, then commit, push and verify it (or record an explicit no-commit override). Only then continue with `docs/workflow/step2_feature_description.md`.
