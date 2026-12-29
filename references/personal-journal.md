# Personal Work Journal & Decision Recall

The personal journal (`journal/`) is the user's private, plain-text engineering memory. It exists so the user can look back weeks or months later and immediately understand **what actually happened**, **what broke and why**, and **why they chose option A over option B**.

## Storage Layout & Ownership

- **No hidden defaults**: Never write to an assumed system directory. If the user hasn't named a folder yet, ask once (e.g., their existing Obsidian/notes folder or a project notes directory).
- **Default granularity**: One Markdown file per month (`journal/YYYY-MM.md`), with dated or weekly sections appended in chronological order. (If the user prefers one file per week, follow their preference.)
- **Never overwrite user edits**: Always write via `helper.mjs append --target <file> --section-id <id> --content-file <draft>`. Each section gets a stable HTML comment anchor (`<!-- section-id: ... -->`) so re-runs are idempotent and manual edits above are untouched.

## What to Capture (Only Include What Actually Happened)

Skip empty headings—never pad a section with "无" or boilerplate. Focus on high-value memory that Git history alone loses:

1. **工作脉络与技术细节**: Concrete modules, architecture choices, tricky constraints, and real behavior observed.
2. **踩坑与根因复盘**: Symptom → root cause → actual fix → what to watch out for next time.
3. **线下会议与口头共识**: Decisions made in meetings, Slack/IM, or whiteboard chats that never appear in commits.
4. **关键决策记录（回查锚点）**: Use a consistent heading format so plain-text search finds decisions instantly:
   ```markdown
   ### 决策：<简明主题>
   - **结论**：最终选了什么
   - **放弃的备选方案**：具体放弃了哪些方案（例如方案 B：……）
   - **当时原因与约束**：为什么当时没选（性能、工期、兼容性、团队成本等）
   - **后续重评条件**（可选）：什么情况下值得重新考虑被放弃的方案
   ```

## Example Personal Journal Entry

```markdown
## 2026-W52（12-22 ~ 12-28）工作沉淀

### 工作脉络
- 推进订单对账异步导出，将原本同步查库拼 CSV 改为后台任务分批拉取并生成临时下载链接，压测 20 万行内存稳定在 120MB 内。

### 踩坑与根因
- **导出任务偶发重复消费**：现象是同一任务 ID 偶尔生成两份文件。根因是旧版分布式锁 TTL 设为 30s，大账单查询超过 30s 导致锁提前过期。已先回滚 TTL 改动，改用数据库唯一任务状态机 + 心跳续租，避免单纯靠调大 TTL 掩盖问题。

### 线下会议结论
- 12-26 与产品对齐：首期仅支持导出近 90 天账单，跨年历史归档查询放到下季度单独做，避免拖慢本期上线。

### 决策：对账导出文件存储不用本地磁盘而改用对象存储临时链接
- **结论**：导出文件直接流式写入对象存储，返回 24 小时有效签名链接。
- **放弃的备选方案**：方案 B（直接写应用服务器本地临时目录再由 Nginx 代理下载）。
- **当时原因与约束**：生产环境是多副本部署且容器重启会清空本地盘，方案 B 需要额外挂载共享存储卷并自己写定时清理脚本，运维和故障排查成本更高。
- **后续重评条件**：若未来出现内网离线私有化部署且无对象存储组件，再补本地目录适配器。
```

## Historical Decision Recall

When the user asks a recall question (e.g., *"之前对账导出为什么没选方案 B？"* or *"上个月那个缓存锁回滚的原因是什么？"*):

1. Search the user's `journal/` directory using the host's text search / file reading tools (looking for keywords and `### 决策：` / `### Decision:` anchors).
2. Answer directly with:
   - **Original date / week** of the decision
   - **What was chosen vs rejected**
   - **The exact rationale and constraints at that time**
   - **Source file reference** so the user can inspect the original note
3. **Strict honesty**: If no matching record exists in the journal, say so plainly—never guess or invent historical rationale.
4. Keep recall answers scoped to the user's private conversation; never mix them into an external report unless explicitly requested.
