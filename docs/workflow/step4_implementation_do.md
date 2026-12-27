# Step 4: Implementation (Do)

_Open only after completing Step 4 Before._

## Effort estimation

For selected cycles, preserve the entry projection and append total-cycle revisions when discoveries warrant them, before dependent work where possible. Keep changed-scope approval gates; include snapshot updates with the authorized stage summary commit. Follow [Experimental Effort Estimation](../../RAILSPIKE.md#experimental-effort-estimation).

When [extended estimates](../effort-estimation.md#extended-estimates) are enabled, restore each stage's stable identity, original scope/estimate and revision history before working on it. Append a material revision before dependent work where possible, with UTC date, scope, rater/exposure, point/range, driver/uncertainty and reason (new understanding versus changed scope). It is a revised estimate of the **entire scoped stage**, not its remaining work. Retain the original; changed scope still needs renewed normal approval. Reassess the independent whole-cycle projection when warranted rather than adding stage deltas to it.

At stage completion, record a separately labeled **retrospective stage-work assessment** and actual verification/omissions; it never replaces the original or revised estimates. Reliable measured work may be recorded separately; otherwise it stays unknown. Include these stage records with the corresponding stage-summary commit. No new estimate snapshot is needed merely for resumption, and no separate per-stage diagnostic report is required.

For blocked/skipped/unavailable stages retain status, reason and prior estimates; do not substitute zero or claim completion. When splitting/replacing stages, keep the original identity, scope, estimates and disposition, link new identities and estimate their new scopes without summing them into the old value. Collect missing older records only at the current date, labeled retrospective when applicable, not as fabricated originals. Omit these supplemental requirements when the extension is off.

## Objective
Execute the plan in atomic stages on a dedicated feature branch, documenting progress and verification as you go.

## Execution Rules
- Maintain and verify only touched concept entries with the corresponding authorized work, following [concept guidance](../concepts.md#implementation-and-verification).
- On resumption and before continuing a stage, restore state using [Railspike Debug Mode](../../RAILSPIKE.md#railspike-debug-mode). Record inherited state below the summary’s navigation bar. Phases and stage boundaries do not trigger reports; pending log additions accompany the next authorized stage commit.
- Work stages sequentially, keeping each stage <2 hours
- Apply the [shared implementation standards](implementation_standards.md) before dependent work and on resumption, using the Step 2 inventory and approved Step 3 Completion Contract; record evidence in this stage’s summary.
- Require one stage-scoped commit per completed stage; do not batch stages. Honor explicit no-commit overrides and record them in the summary
- Commit the stage artifact plus the Step 4 summary update for that stage in the same commit before beginning the next stage
- Storage the approved Step 3 did not name, including one extra column or index, is changed scope under [Storage changes](../../RAILSPIKE.md#storage-changes): stop dependent work and get renewed approval before building it. Each stage summary lists the storage it changed, or `none`.

Apply [Enhancement Requests](../../RAILSPIKE.md#enhancement-requests) before incorporating new requests. Keep dispositions and pending outcomes in the summary, restore them on resumption, and record implemented refinements with verification and stage-commit references.

## Stage Boundary Protocol (Required)
At every stage boundary (including Stage 1), complete this sequence before starting the next stage:
1. Finish the approved artifact scope for the current stage only.
2. Run applicable verification for that stage and capture commands/results in the Step 4 summary. For documentation-only scope, run `git diff --check`, confirm changed files are within the approved documentation scope, validate local plan-navigation links and referenced local paths, and confirm findings/recommendations are evidence-backed. Record runtime, UI, deployment, migration, and release checks as not applicable unless the approved document makes a claim requiring one.
3. Update the current stage section in `{feature_name}_step4_implementation_summary.md`.
4. Run `git status --short` and confirm only intended files are included.
5. Commit with a stage-scoped message (example: `feat(stage 3): add rerun-safe historical write path`).
6. Run `git log --oneline --max-count 5` and confirm the new stage commit is present.
7. Only then begin the next stage. An explicit no-commit override replaces the commit requirement with a recorded waiver; it does not waive verification or summary updates.

## Implementation Summary Artifact
- Location: `docs/plans/{feature_name}/`, beside the approved plans; create only after approved planning history (or an explicit no-commit override) passes the Step 4 planning gate.
- Filename: `{feature_name}_step4_implementation_summary.md`
- Begin with the standard Plan navigation bar (template in `RAILSPIKE.md`; omit skipped Step 1)
- Preferred format per stage:
  - One `## Stage N - {title}` header per completed stage
  - Flat bullets for `Changes`, `Verification`, and `Notes`
  - Nested bullets under those fields when listing multiple concrete items
- Contents per stage:
  - Stage number/name
  - Changes shipped
  - Verification performed (including checks recorded as not applicable and why)
  - Notes/risks
- With extended mode enabled: original stage-work value/scope, linked dated revisions (or explicit unchanged status), and a separate retrospective assessment at completion or unavailable reason. Shared reference/rater/date/exposure metadata can be recorded once where applicable; identities and history must remain unambiguous.

_Template_
```markdown
## Stage X - {title}

**Original estimate: <value>**

- Changes:
- Verification:
- Notes:
- Estimate details (extended mode only): original scope ...; uncertainty ...; revisions/history ...

*— Agent name · YYYY-MM-DD UTC*
```

Prefer this header-plus-bullets structure over prose paragraphs so the implementation summary stays easy to diff against the Step 3 plan and easy to review at stage boundaries. Follow the [writing style](../../RAILSPIKE.md#writing-style).

Omit the estimate line/details when extended mode is off. When enabled, show original and any revised/retrospective values on separate bold lines beneath the stage heading, following [estimate presentation](../effort-estimation.md#estimate-presentation); keep dates, scope and reasons in retained history. Do not add a retrospective number until completion evidence exists; its status stays pending meanwhile. Show the independent cycle estimate below the state fields and label cycle retrospectives separately. Keep the current view concise and link retained history instead of duplicating snapshots.

Sign beneath authored/revised contributions using [agent attribution](../../RAILSPIKE.md#agent-attribution), independently of estimate/debug mode. Add model/settings to the minimal template only when verified; preserve earlier signatures and identify revisions. Copying a prior estimate does not make the copying agent its original rater.

For selected study cycles, complete the retrospective assessment and authorized ledger closeout update in the final stage before its commit; record your own comfortable-fit judgment and acceptance as awaiting merge.

## Next
After all planned stages are implemented and committed, continue with `docs/workflow/step4_implementation_after.md`.
