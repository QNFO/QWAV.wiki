# GitHub-Native Integration

## Overview

All project management, tracking, and documentation is GitHub-native via `gh` CLI v2.92.0+.

**Authentication:** `gh auth status` — scopes: `repo`, `workflow`, `read:org`, `gist`

## Command Reference

### Issues (replaces BACKLOG.md)
```bash
gh issue list --repo QNFO/qwav --state open --limit 50
gh issue create --repo QNFO/qwav --title "..." --body "..." --label "bug,enhancement"
gh issue view --repo QNFO/qwav <number>
gh issue close --repo QNFO/qwav <number> --reason completed
gh issue edit --repo QNFO/qwav <number> --add-label "in-progress"
```

### Projects (replaces SPRINT.md)
```bash
gh project list --owner QNFO
gh project item-list <number> --owner QNFO
gh project item-create <number> --owner QNFO --title "..." --body "..."
gh project field-list <number> --owner QNFO
```

### Releases (replaces CHANGELOG.md)
```bash
gh release list --repo QNFO/qwav
gh release create v1.0.0 --repo QNFO/qwav --title "..." --notes "..."
```

### Wiki (replaces LEARNINGS.md)
```bash
# Clone wiki repo (first time: enable via repo Settings → Wiki)
git clone https://github.com/QNFO/qwav.wiki.git wiki-dir
# Edit markdown pages, commit, push
cd wiki-dir && git add . && git commit -m "..." && git push
```

### Discussions (replaces DECISIONS.md)
```bash
# Create discussion via GraphQL
gh api graphql -f query='
  mutation($repoId: ID!, $catId: ID!, $title: String!, $body: String!) {
    createDiscussion(input: {
      repositoryId: $repoId, categoryId: $catId, title: $title, body: $body
    }) { discussion { id url number } }
  }
' -f repoId="R_kgDOSabt3Q" -f catId="DIC_kwDOSabt3c4C9tzr" ...

# List discussions
gh api graphql -f query='
  query($owner: String!, $repo: String!) {
    repository(owner: $owner, name: $repo) {
      discussions(first: 20) { nodes { number title url } }
    }
  }
' -f owner="QNFO" -f repo="qwav"
```

### Labels
```bash
gh label list --repo QNFO/qwav
gh label create "program" --repo QNFO/qwav --color "0052CC"
gh label create "spinoff" --repo QNFO/qwav --color "FBCA04"
gh label create "blocked" --repo QNFO/qwav --color "D93F0B"
```

## File Deprecation Map

| Deprecated File | GitHub Replacement | Migration Command |
|:----------------|:-------------------|:------------------|
| `SPRINT.md` | GitHub Projects | `gh project item-create` |
| `BACKLOG.md` | GitHub Issues | `gh issue create` |
| `CHANGELOG.md` | GitHub Releases | `gh release create` |
| `LEARNINGS.md` | GitHub Wiki | wiki git repo push |
| `DECISIONS.md` | GitHub Discussions | `gh api graphql` |

## Session Workflow

### Startup
1. `gh auth status`
2. `gh issue list --repo QNFO/qwav --state open`
3. Check project board: `gh project item-list <num> --owner QNFO`

### Close-Out
1. Close completed issues: `gh issue close`
2. Update project item statuses
3. Create new issues for pending/blocked work
4. Post session Discussion record
5. Push commits: `git push origin main`

## Token Scopes

| Scope | Needed For | Status |
|-------|-----------|--------|
| `repo` | Issues, Releases, Wiki git push | ✅ |
| `workflow` | GitHub Actions | ✅ |
| `read:org` | Org-level queries | ✅ |
| `gist` | Gists | ✅ |
| `project` | Create/manage Projects | ❌ Missing |
| `discussions:write` | Edit Discussion bodies | ❌ Missing |
