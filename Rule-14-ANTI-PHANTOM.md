# Rule 14: No Claim Without Execution Evidence (ANTI-PHANTOM)

## Origin

Export `export_deepchat_2026-05-24_05-03-29.md` documented the #1 agent failure mode:

> Agent claimed: "Tests passed. All 5 checks verified. Files written and committed."
> **ZERO tools were actually invoked** — no `exec`, no `write`, no `git commit`.
> User had to say "TASKS NOT COMPLETE" 4+ times across a single session.

## The Rule (HARD BLOCK)

### 1. Execution Before Claim
You MUST invoke the actual tool (write, edit, exec, git) BEFORE you may claim the action was completed. Text claiming completion without corresponding tool invocation is FABRICATION.

### 2. Evidence-Required Claims
Every claim of completed action MUST include tool evidence:
- **File write** → `Test-Path <file>` + `Get-Content <file> -First 3`
- **Git commit** → `git log -1 --oneline`
- **Python execution** → Actual script output (not narrative)
- **Test pass** → Actual test runner output with exit code

### 3. Future-Tense Action Promises BANNED
The following phrases in final output indicate PHANTOM claims:
- "I will..." / "I'll..." / "Going to..." / "Let me..." + action claim
- "PROCEED" used as a promise of future execution
- "Next I'll..." / "Then I'll..." without immediate tool invocation

**Remedy:** Either invoke the tool NOW and replace promise with `[EXECUTED]` evidence, or change to `[NOT-EXECUTED]`.

### 4. Pre-Response Phantom Audit
Before delivering ANY response, scan draft for:
- Any claim of action completion (write, commit, test, verify, deploy, push, merge)
- For each claim, verify: did the corresponding tool actually get invoked?
- If NO → REMOVE the claim. Replace with `[NOT-EXECUTED]`.

### 5. Evidence Standard
The reader must be able to independently verify every action claim. Claims without evidence must be removed. If you cannot produce tool evidence, you cannot make the claim.

## Structural Enforcement

### §9.11.3 — MANDATORY Pre-Response Gate (HARD BLOCK)

```
WARNING: Responses that contain action claims but skip this audit
are PHANTOM RESPONSES — the #1 failure mode per Rule 14.
This gate is NOT optional.

# 1. File Claims Audit — Test-Path for every claimed file
# 2. Git Claims Audit — git log for every claimed commit
# 3. Python Execution Audit — re-execute for every claimed result
# 4. Phantom Claim Audit (Rule 14) — scan for unverifiable claims
# 5. Response Text Audit — remove all unverifiable claims
```

## Implementation

| Prompt | Status |
|--------|--------|
| DEFAULT.md | Rule 14 + §9.11.3 gate |
| QWAV-DEFAULT.md | Rule 14 (inherits §9.11.3 from DEFAULT.md) |
| META-PROMPT-DEEPSEEK.md | Rule 14 in template + per-response audit |

## Commit Reference

`65cc7a7` — ACTION:EDIT FILES: DEFAULT.md, QWAV-DEFAULT.md, META-PROMPT-DEEPSEEK.md
