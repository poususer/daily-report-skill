# daily-report-skill

> An AI-Native, cross-platform Agent Skill for turning messy cross-project developer activity into **clean, 5-second-readable work reports** and a **strictly isolated plain-text personal work journal**.

No local web UI, no database, no hidden config folder, and zero third-party runtime dependencies.

## Why This Exists

Most reporting scripts dump raw Git logs or lock you into one editor/app. `daily-report-skill` splits work cleanly along AI-Native lines:

- **The LLM handles semantics**: merging noisy commits and multi-agent branches into business outcomes, stripping developer jargon into plain language, adapting to your personal style, and answering historical *"why didn't we choose option B?"* questions.
- **One zero-dependency script handles deterministic safety (`scripts/helper.mjs`)**: cross-platform UTF-8 read-only Git/file collection, **mandatory Pre-LLM secret & local-path redaction**, and **append-only non-destructive Markdown writing** so your manual edits are never overwritten.

## Two Strictly Isolated Tracks

| Track | Purpose | Isolation Rule |
| :--- | :--- | :--- |
| **External Report** (`daily` / `weekly` / `monthly` / `handoff`) | One clean, structured, plain-language report (**推进 / 风险与卡点 / 下一步**) with honest verification status and zero fabricated work. | **Never reads `journal/`** unless you explicitly ask to pull a specific item and confirm sanitized wording. |
| **Personal Journal** (`journal/YYYY-MM.md`) | Plain-text technical context, debugging root causes, offline meeting takeaways, and `### 决策：...` anchors for instant recall later. | Append-only (`section-id` idempotent); never overwrites manual notes. Compatible with Obsidian, VS Code, or any editor. |

### Key Highlights
- **Zero tedious checklists**: No forcing you to tick 40 raw items—delivers a ready-to-send draft in one pass.
- **Cross-midnight friendly**: Optional lightweight YAML watermark (`reported_through` + `repo_heads`) at the top of archived reports resumes seamlessly after late-night work without double-counting; works statelessly too (`36h` default window).
- **Multi-agent & worktree deduplication**: Collapses sub-agent branches, merges, and retry/lint noise into one unified outcome.
- **Natural style adaptation**: No artificial channel personas. Starts with one clean default; tune naturally or paste a past report/company template, and optionally save a few plain-language rules to `<your-notes-dir>/style.md`.
- **Privacy & prompt-injection boundaries**: Redacts API keys, tokens, private keys, DB passwords, and `<HOME>` paths locally before text enters model context; marks all collected history as untrusted quoted data.

## Installation

Repository root contains `SKILL.md` directly (`name: daily-report`), compatible with standard Agent Skill managers and manual installs:

```bash
# Using skills CLI (example)
npx skills add poususer/daily-report-skill

# Or clone directly into your agent's skills directory
git clone https://github.com/poususer/daily-report-skill.git ~/.agents/skills/daily-report
```

### Requirements
- Any modern AI coding/assistant host supporting `SKILL.md`.
- **Node.js 18+** (zero npm dependencies) for the optional local helper script. If Node or shell execution is unavailable, the skill gracefully falls back to the host's native read-only tools.

## Before & After Example

**Raw Git commits:**
- `fix(checkout): handle null coupon_id`
- `revert(lock): rollback redis lock ttl change under high concurrency`
- *(plus uncommitted local edits & ops scheduling note)*

**Generated Daily Report:**
> **今日推进**
> - **下单报错修复**：修好了不领券直接下单会报错的问题（代码已合入，待提测）。
> - **本地补充改动**：上午顺手处理了少量本地改动，尚未整理提测。
> - **账单导出保稳处理**：昨晚发现多人同时导大账单时有概率会导重，已先撤回相关改动保稳。
>
> **风险与卡点**
> - 下午和运维确认过，压测环境要明天上午才能排上期，大账单导出相关的复验与后续推进顺延至明早。
> - 昨晚合入的下单修复与上午的本地改动均尚未提测，暂未上线。
>
> **明日计划**
> - 明早压测环境就绪后，复验大账单并发导出并推进后续上线安排。
> - 整理上午的本地改动，连同下单报错修复一并提测。

## Repository Layout

```text
daily-report-skill/
├── SKILL.md                             # Core protocol (<100 lines)
├── references/
│   ├── external-report.md               # Plain-language bar & style tuning (loaded on demand)
│   ├── personal-journal.md              # Journal structure & decision recall (loaded on demand)
│   └── multi-agent-and-cutoff.md        # Watermarks & multi-agent dedup (loaded on demand)
├── scripts/helper.mjs                   # Zero-dependency deterministic helper (collect / redact / append)
├── tests/helper.test.mjs                # Cross-platform node:test unit tests
├── evals/evals.json                     # Real-world scenario evaluation prompts
└── LICENSE                              # MITNC-1.0
```

## Running Tests

```bash
node --test tests/helper.test.mjs
```

## License

[MITNC-1.0](./LICENSE)
