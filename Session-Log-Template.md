# Session Discussion Template

Every DeepChat session is documented as a GitHub Discussion in the QWAV repo.

## Posting Format

```markdown
# [Session] YYYY-MM-DD: Brief Descriptive Title

## Session Metadata
- **Date:** YYYY-MM-DD
- **Conversation ID:** [from export filename]
- **Model:** [deepseek-v4-pro, etc.]
- **Agent:** [which agent/prompt was used]

## Context
[2-3 sentences: what was the session about, what triggered it]

## Executed Changes
### `commithash` — Description
- **Files:** [list]
- **What changed:** [brief]

## Key Decisions
- [Decision 1] — Rationale: [why]
- [Decision 2] — Rationale: [why]

## System Audit Results
| Part | Result |
|------|--------|
| A: Git Contamination | PASS |
| B: Prompt Consistency | PASS |
| C: Documentation Drift | PASS |
| D: Archive Integrity | PASS |
| E: Version Consistency | PASS |
| F: Template Integration | PASS |
| G: Template File Content | PASS |
| H: System Consistency | PASS |

## Pending / SPINOFF
- [Items delegated to other agents]
- [Blockers and dependencies]

## Related
- **Commits:** `git log --oneline -N`
- **Issues:** [#N](link), [#M](link)
- **Discussions:** [#N](link)
- **Export file:** `G:\My Drive\Downloads\export_deepchat_YYYY-MM-DD_HH-MM-SS.md`
```

## Technical Notes

### Creating a Discussion
```bash
# Via GraphQL (json.dumps for body escaping)
gh api graphql -f query='
  mutation($repoId: ID!, $catId: ID!, $title: String!, $body: String!) {
    createDiscussion(input: {
      repositoryId: $repoId, categoryId: $catId, title: $title, body: $body
    }) { discussion { id url number } }
  }
' -f repoId="R_kgDOSabt3Q" -f catId="DIC_kwDOSabt3c4C9tzr" -f title="$title" -f body="$body"
```

### Body Escaping
Use Python's `json.dumps()` to properly escape the body string for GraphQL:
```python
import json
escaped_body = json.dumps(body_text)  # Handles all special chars
```

### Token Scopes
- `repo` — Create discussions ✅
- `discussions:write` — Update/edit discussions ❌ (needed for full pipeline)

## Existing Session Records

| # | Title | Date |
|---|-------|------|
| 12 | Sprint 19-20 Execution & GitHub Integration | 2026-05-24 |
| 13 | DeepChat → GitHub Discussions Integration Pipeline | 2026-05-24 |
| 15 | Anti-Phantom Rule 14 + Prompt Architecture Refactoring | 2026-05-24 |

## Category Convention

| Prefix | Category | Purpose |
|--------|----------|---------|
| `[Session]` | General | DeepChat conversation records |
| `[System]` | General | Pipeline/tooling documentation |
| `[Decision]` | Ideas/Q&A | Architectural decisions |
| `[Sprint]` | Announcements | Sprint reports |
