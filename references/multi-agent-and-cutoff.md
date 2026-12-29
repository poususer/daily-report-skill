# Cross-Midnight Cutoffs & Multi-Agent Deduplication

Developers rarely stop cleanly at 18:00 or 00:00, and modern workflows often involve multiple parallel branches, worktrees, or sub-agents working on the same feature. Handle both cleanly without making the user manually curate checklists.

## 1. Cross-Midnight & Flexible Cutoffs

Never slice work rigidly at `00:00` local time.

### Mode A: Archive Enabled (`reports/` exists)
When the user archives finalized external reports in `reports/`, each saved file starts with a lightweight YAML watermark:

```yaml
---
track: external
report_type: daily
reported_through: 2026-12-28T21:30:00+08:00
repo_heads:
  daily-report-skill: "a1b2c3d"
---
```

When drafting the next daily report:
1. Inspect the most recent archived daily report in `reports/` and read its `reported_through` timestamp and `repo_heads`.
2. Pass `--since "<reported_through>"` and `--after-commits "<repo=sha,...>"` to `helper.mjs collect`.
3. This seamlessly captures late-night work done after yesterday's submission (e.g., 22:00–02:00) while excluding everything already reported yesterday—zero double-counting, zero missed late-night commits.

### Mode B: Stateless (No Archive Folder)
When the user does not archive reports:
1. Default to `--since "36h"` for a daily report (or `--since "8d"` for a weekly report) so late-night work after yesterday's cutoff is still visible.
2. Use commit timestamps, branch merges, and conversation context to separate "clearly today / post-yesterday-evening" from "possibly already reported yesterday".
3. Do **not** interrupt drafting with a long questionnaire. Include the most likely items in the draft, and if 1–2 items sit right on yesterday evening's boundary, add a single light footnote at the very bottom:
   > *注：昨晚 20:30 左右提交的「XX 修复」如已在昨日日报发过，发送前删掉该条即可。*

## 2. Multi-Agent & Worktree Deduplication

In multi-agent environments (e.g., a coordinator spawning worker agents in separate git worktrees or branches), raw activity often contains duplicates:
- A worker commits on a child worktree/branch (`feat/export-worker`).
- The coordinator merges or cherry-picks it into `main` (`Merge pull request #12` or `Merge branch ...`).
- Earlier failed attempts, lint fixes, or sub-agent exploration commits also appear in the window.

### How to Deduplicate Semantically
`helper.mjs collect` reads the current `HEAD` of each path passed to `--repos` (if a sub-agent's work sits in a separate unmerged worktree, include that worktree path in `--repos` as well) and preserves objective structure (`branch`, `worktrees[]`, `commits[].parents`, `commits[].is_merge`, `files_stat`). Use these cues to deduplicate by **final business outcome**:

1. **Collapse merge + child commits**: When a merge commit integrates a feature branch/worktree, treat the merged commits and the merge itself as **one** deliverable—do not list both "子任务完成了导出" and "合并了导出分支".
2. **Collapse cross-repo or parallel sub-tasks serving one goal**: If a frontend worktree and backend worktree both delivered pieces of the same user-facing feature, summarize the unified feature progress (noting clearly if one side is still pending integration).
3. **Drop process noise**: Suppress intermediate retries, temporary debug commits, formatting-only commits, and sub-agent orchestration chatter unless a real blocker or rollback remains open.
4. **Keep real caveats**: If a sub-agent's work is still sitting on an unmerged branch or failed verification, report its honest status ("开发完成待合入/待验证") rather than treating it as merged.
