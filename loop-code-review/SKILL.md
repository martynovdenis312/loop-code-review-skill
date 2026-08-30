---
name: loop-code-review
description: Iterative blocking-only code review with numeric progress scoring for task-scoped active git changes using fresh independent reviewer agents without the orchestrator's conversation history. Find and fix critical P0/P1 and evidence-backed Blocking P2 defects while excluding cosmetic, preference-level, and nice-to-have work. Use when the user invokes /loop-code-review, asks for a looped sub-agent review, or asks to keep reviewing and fixing current-task changes until validation passes and no blocking findings remain.
---

# Loop Code Review

## Overview

Run an iterative review-and-fix loop over the current task's active git changes without reviewing unrelated worktree changes. Use fresh independent read-only reviewers that start without the orchestrator's conversation history.

This is a blocking-defect review, not a general code-improvement exercise. The only actionable findings are P0, P1, and evidence-backed Blocking P2 defects as defined below. Require each reviewer to return its complete substantiated finding set in one response, fix accepted findings as one coherent batch, validate, and repeat only when the blocking acceptance criteria require it. Keep the overall numeric review score as a visible progress signal, never as a source of findings or a control for acceptance.

## Review Purpose

Treat review as a release-safety handoff. Require the reviewer to reconstruct the changed responsibility, important control or data flow, invariants, trust boundaries, and failure and recovery behavior well enough to find material defects.

Understanding the change is a review method, not a separate source of style or maintainability work. Confusing structure, architecture, reuse, naming, comments, or tests become actionable only when repository evidence ties them to a concrete P0, P1, or Blocking P2 failure. Do not expand the task into general cleanup.

## Reviewer Independence

Independent review means the reviewer may share the same filesystem, repository state, and applicable project instructions, but must not inherit the parent thread's conversation history, reasoning, assumptions, tool results, or prior review discussion.

- Start every independent review pass as a fresh agent in an isolated conversation context.
- Launch every reviewer with the explicit model `gpt-5.6-sol` and reasoning effort `xhigh`; set both through the agent runtime rather than relying on inherited defaults or prompt wording. If that exact configuration is unavailable, do not substitute another model or count the attempted pass: stop incomplete and report the unavailable requirement.
- Pass a self-contained prompt containing only the repository location, exact task-owned scope, validation expectations, and evidence needed to rediscover the facts independently.
- Require the reviewer to inspect the applicable scope basis itself: git status and scoped diffs when available, otherwise the explicit before/after artifacts or full current contents defined under Review Scope. It must also inspect relevant files, callers, consumers, and validation output itself.
- Require the reviewer to perform the entire pass itself. It must not invoke this skill recursively, start another review workflow, delegate the review, or edit files.
- Follow-up clarification from the same reviewer does not become a new independent pass.

## Review Scope

Review only changes that belong to the current user task, even when the worktree contains unrelated active changes.

- Establish a fixed task contract before launching a reviewer: the direct user request or selected task card, its product outcome, three to five observable acceptance criteria, exact task-owned files or behaviors, explicit exclusions, and stopping condition. If that contract is missing for non-trivial work, stop and establish it instead of asking a reviewer to invent it.
- Before review, identify task-owned files and, when necessary, task-owned hunks inside mixed files. Do not infer ownership from git status alone.
- Put that exact scope and any exclusions in the reviewer prompt. Use path-limited diffs where practical.
- When task-owned files are outside the available git repository or no usable scoped diff exists, use explicit before/after artifacts when available; otherwise inspect the full current contents of only the named task-owned files. A missing git diff is not a reason to inspect unrelated repository changes or widen the scope.
- The reviewer may read neighboring code to understand execution paths and contracts, but findings must concern defects introduced or materially worsened by the scoped changes.
- Do not report unrelated pre-existing problems. Do not expand the fix surface beyond task-owned changes and directly coupled code required to resolve an accepted blocker.
- Require every finding to name the violated task criterion or the directly coupled contract necessary for that criterion. A finding that instead adds a requirement, supported surface, generalized guard, technology, platform, language, provider, or neighboring backlog item is out of scope even when the proposed improvement is reasonable.
- If ownership is genuinely ambiguous, ask the user rather than guessing.
- If scoped changes move while review is running, discard the stale result and review the new state with a fresh reviewer.

## Blocking Severity Contract

Classify a finding by impact, reachability, likelihood, and recoverability. Ease of fixing does not determine severity.

- **P0 — catastrophic:** A reachable defect can cause widespread or irreversible data loss or corruption, severe unauthorized access or secret exposure, arbitrary code or command execution, or broad loss of the primary production service.
- **P1 — critical:** A realistic path can break a primary user or production workflow, produce materially incorrect or substituted results, bypass an important security or permission boundary, expose sensitive data, or cause a major incident with no reliable recovery.
- **Blocking P2 — mandatory medium:** The defect is less severe than P1 but is still unsafe to merge. Every condition below must hold:
  1. The scoped change introduced or materially worsened it.
  2. The reviewer provides a concrete realistic execution path, reproduction, failing check, or strong code trace.
  3. The effect is material to correctness, an important user journey, security or privacy, data integrity, interoperability, production reliability, or recovery.
  4. Leaving it unresolved creates a credible product or operational failure, not merely future cleanup or subjective maintenance cost.

The following are out of scope and must not be reported, scored, fixed, or used to continue the loop:

- cosmetic UI details, formatting, wording polish, style, naming preferences, comment preferences, and minor duplication;
- speculative refactors, architecture preferences, optional reuse, general simplification, or maintainability concerns without a concrete blocking failure;
- defense-in-depth ideas without a demonstrated relevant threat path;
- low-impact or implausible edge cases, optional performance tuning, and nice-to-have behavior;
- missing or imperfect tests unless the gap leaves a specific P0, P1, or Blocking P2 risk unverified;
- non-blocking P2, P3, and lower-severity observations.

Do not include lower-severity observations even as optional notes unless the user explicitly asks for them. Out-of-scope observations must not lower the overall score or trigger another pass.

## Review Dimensions

Inspect all dimensions relevant to the scoped change, but emit a finding only when it meets the Blocking Severity Contract.

- **Correctness and primary behavior:** Trace important success, failure, boundary, state-transition, and contract paths for material wrong results or broken primary journeys.
- **Security, privacy, and data integrity:** Check validation, authorization, trust boundaries, sensitive-data handling, unsafe execution, persistence, serialization, and cross-contour data flow.
- **Reliability and recovery:** Check material operational failures, ordering, concurrency, retries, idempotency, partial success, rollback, and recovery when applicable.
- **Integration and compatibility:** Check directly coupled callers, consumers, schemas, migrations, external contracts, and supported runtime boundaries for merge-blocking incompatibility.
- **Test and validation evidence:** Judge whether checks exercise the high-risk changed behavior. Missing or weak coverage is actionable only when it leaves a named blocking risk unsupported.
- **Comprehension and architecture:** Reconstruct ownership and flow to expose defects. Do not turn readability, reuse, convention, or architectural preference into standalone findings.

## Workflow

1. Inspect and bound the task-owned work.
   - When the task-owned scope is tracked by an available git repository, run git status --short and inspect staged and unstaged scoped diffs, including task-owned untracked files.
   - Otherwise use the explicit non-git scope basis from Review Scope; do not substitute the current working directory's repository or broaden the task to obtain a diff.
   - Separate unrelated active work and record exact included paths or hunks.
   - Preserve user changes. Do not stage, commit, reset, stash, or push unless explicitly asked.

2. Validate before review.
   - Run the smallest meaningful tests, typecheck, lint, build, security check, or focused runtime validation for the changed surface.
   - Treat non-zero exits, failed assertions, runtime errors, timeouts, and red primary signals as failed validation.
   - Fix only failures owned by the task and meeting the requested product outcome before asking for acceptance.

3. Start one fresh independent reviewer.
   - Create it without parent conversation history, explicitly selecting `gpt-5.6-sol` with `xhigh` reasoning effort, then give it the self-contained template below and require read-only work.
   - Require a complete set of all substantiated P0, P1, and Blocking P2 findings in one response. The reviewer must not deliberately return one issue at a time.
   - For every finding require severity, exact file and line, evidence or execution path, material effect, and why it is unsafe to merge.
   - Require a credible understanding summary and an explicit PASS or BLOCKED result.
   - Require the reviewer to derive an overall numeric score from 1 to 10 only after completing the finding set, understanding summary, and validation assessment, using the Review Score anchors below. The score reports progress but does not control acceptance or trigger work by itself.
   - If the task added or changed tests, also require a separate test quality score from 1 to 10 with a short evidence-based explanation. A low test score becomes actionable only when it exposes a specific P0, P1, or Blocking P2 risk.

4. Triage the complete finding batch.
   - Accept only findings that satisfy the Blocking Severity Contract.
   - Fix all accepted findings as one coherent batch without adding cleanup, polish, speculative hardening, or unrelated refactoring.
   - If a finding is wrong, stale, pre-existing, out of scope, or below the threshold, record the evidence-based rejection in the main process. Ask the same reviewer for clarification only when necessary.
   - Do not fix a rejected finding and do not launch a fresh reviewer merely because it was rejected. If clarification is necessary, ask the same reviewer to map it to the fixed task contract; inability to do so resolves it as out of scope.
   - A reviewer may not convert an out-of-scope observation into a blocker merely because it is easy to fix or would improve a score.
   - If the score conflicts with the concrete findings or validation, the evidence controls. A low score alone never triggers a fix, clarification, or another pass, and the reviewer must not create, retain, or upgrade a finding to justify a target score.

5. Validate after the batch.
   - Rerun the smallest checks proving the accepted findings are fixed, followed by broader checks only when their risk justifies them.
   - Do not accept the loop while relevant validation or the primary user-visible signal is red, regardless of the numeric score.

6. Repeat only when required.
   - After meaningful accepted fixes, a malformed review, or a changed scoped diff, use one new independent reviewer without prior discussion.
   - The next reviewer inspects the full original task-owned scope for P0, P1, Blocking P2, and regressions introduced by the fixes. It must not reopen unchanged code for lower-severity improvement.
   - Accept when validation is green, the latest review shows credible understanding, and no unresolved qualifying finding remains after evidence-based triage. A reviewer's label or score cannot override the concrete evidence.
   - Report the numeric score on every completed full-review pass, but never repeat a pass merely because the score is lower than expected.
   - A later reviewer may report a previously missed blocker, but every pass must still provide its complete current blocking set rather than drip-feeding.
   - Stop immediately when required validation is green and the latest completed review has no unresolved qualifying finding after evidence-based triage. Do not add a post-PASS pass, seek a different opinion, improve a score, or search outside the fixed task contract unless the user explicitly requested a separate gate before the loop began.
   - Unless the user changes the limit or explicitly requires persistence, use at most five independent passes. Rejected or out-of-scope observations with no accepted code change do not justify another pass. If a reviewer cannot produce a contract-compliant, credible review after clarification, stop incomplete and report the malformed-review blocker instead of spawning reviewers indefinitely.

## Review Score

Derive the overall score only after the reviewer has completed the full finding set, understanding summary, validation assessment, and any relevant test-evidence assessment. The score summarizes the reviewed state and makes progress visible; it never overrides findings, creates work, or participates in the acceptance decision. Do not manufacture or preserve a finding to justify a score.

- **10.0:** The reviewer can credibly explain the change, no P0, P1, or Blocking P2 findings remain, and relevant validation evidence is complete and green.
- **9.5:** The reviewer can credibly explain the change, no P0, P1, or Blocking P2 findings remain, and relevant validation evidence is sufficient and green, although it is not as complete as the 10.0 anchor.
- **Below 9.5:** At least one P0, P1, or Blocking P2 finding remains, required validation is missing or failing, or the reviewer has not completed a credible understanding and evidence assessment.

If the number conflicts with the concrete findings or validation evidence, treat the number as calibration noise and use the concrete evidence. Do not request another review or invent follow-up work solely to reconcile the score. If later evidence invalidates a finding that lowered the latest score, keep that score as the historical pre-resolution result rather than requesting a score-only review.

When the task added or changed tests, also return a separate test quality score from 1 to 10 with a short basis covering whether the tests exercise the changed behavior, would fail for a plausible regression, assert an observable contract, and avoid mocks that fake the result under test. This score is supporting evidence, not an acceptance gate by itself; only a concrete blocking risk can make it actionable.

## Acceptance Contract

- **PASS:** Relevant validation is green, the reviewer completed a credible understanding and evidence assessment, and no unresolved P0, P1, or Blocking P2 findings remain after evidence-based triage. A conflicting reviewer label or score does not override the concrete finding evidence.
- **BLOCKED:** At least one substantiated P0, P1, or Blocking P2 finding remains, required validation is failing or unavailable without an adequate substitute signal, or the reviewer has not completed a credible understanding and evidence assessment.

A complete PASS is sufficient regardless of whether the calibrated overall score is 9.5 or 10. Cosmetic, preference-level, non-blocking medium, and nice-to-have observations cannot prevent acceptance or lower the score.

## Reviewer Prompt Template

Use a concise prompt like this, adjusted for the repository and current task:

```text
Independently review only the task-scoped active changes listed below. The worktree may contain unrelated changes; ignore them unless the scoped change directly depends on them or materially worsens them.

You have no parent conversation history. Derive conclusions only from repository state and command output you inspect yourself. Stay read-only: do not edit, stage, commit, reset, stash, or push.

Perform this entire review pass yourself. Do not invoke $loop-code-review or another review workflow, and do not delegate the review to another agent.

Review scope:
- Fixed task source and product outcome: <direct request, approved plan, or selected task card>
- Observable acceptance criteria: <three to five criteria>
- Task-owned files/hunks: <exact paths, untracked files, and mixed-file hunks>
- Diff basis: <scoped git diff, explicit before/after artifacts, or full current contents when no diff exists>
- Explicit exclusions: <unrelated paths or hunks>
- Stopping condition: <observable condition that ends this review loop>
- Relevant validation commands or expected primary signal: <commands/signal>

This is a blocking-defect review, not a general code-quality or cleanup review. Understand the changed responsibility, important control/data flow, invariants, trust boundaries, failure behavior, recovery, and directly coupled contracts. Use that understanding to search for the complete set of material defects introduced or worsened by the scoped changes.

The task contract above is fixed. Do not redefine its goal, acceptance criteria, supported surfaces, or exclusions. Every finding must name the violated acceptance criterion or a directly coupled contract necessary to satisfy it. Do not turn a neighboring backlog item, new technology/language/provider/platform, generalized hardening opportunity, or hypothetical future bypass into a finding.

Report only:
- P0 catastrophic defects;
- P1 critical defects;
- Blocking P2 defects that are unsafe to merge.

A Blocking P2 is allowed only when all are true: the scoped change introduced or worsened it; there is a concrete realistic execution path, reproduction, failing check, or strong code trace; the effect is material to correctness, an important user journey, security/privacy, data integrity, interoperability, production reliability, or recovery; and leaving it unresolved creates a credible product or operational failure.

Do not report or score cosmetics, wording or style, naming, comments, minor duplication, subjective maintainability, optional refactoring or reuse, architecture preferences, speculative hardening, implausible low-impact edge cases, optional performance tuning, non-blocking P2/P3 issues, or nice-to-have tests. A test or maintainability concern is a finding only when it leaves or causes a specific P0, P1, or Blocking P2 risk.

Return the complete substantiated blocking finding set in one response; do not drip-feed one issue per pass. For each finding provide:
1. P0, P1, or Blocking P2.
2. Exact file and line.
3. Concrete evidence and execution path.
4. Material user or production consequence.
5. Why the change is unsafe to merge without the fix.

If there are no qualifying findings, write exactly: No blocking findings (P0/P1/Blocking P2).

After the findings, briefly summarize your understanding of the changed responsibility and important flow and list checks actually run. If the task added or changed tests, give a separate test quality score from 1 to 10 with a short evidence-based basis; a low test score is actionable only when tied to a specific blocking risk.

Then give exactly one acceptance result:
- PASS — no blocking findings, credible understanding, and relevant validation is green.
- BLOCKED — one or more blocking findings remain, required validation is red, or the review output is incomplete.

Finally derive and report the overall numeric score using these anchors: 10.0 for credible understanding, no blocking findings, and complete green validation evidence; 9.5 for credible understanding, no blocking findings, and sufficient green validation evidence; below 9.5 only when a blocker remains, required validation is missing or failing, or the understanding/evidence assessment is incomplete. End with `Overall review score: <1-10>/10`.

Do not create, retain, or upgrade a finding to justify a score. A low score alone cannot trigger work or another pass. Do not include optional observations.
```

## Final Response

When the loop finishes, report:

- whether the result is PASS, BLOCKED, incomplete, or interrupted;
- the complete accepted P0, P1, and Blocking P2 set and what changed;
- the latest completed full-review numeric score as a progress signal, not an acceptance gate, noting when later evidence made it a historical pre-resolution score;
- the number of independent passes;
- the primary signal status and exact validation commands with results;
- when tests were added or changed, the separate test quality score and its short basis;
- any rejected purported blockers with a concise evidence-based reason;
- docs status and any remaining blocking risk.

Do not list lower-severity or nice-to-have follow-ups unless the user explicitly requests them.
