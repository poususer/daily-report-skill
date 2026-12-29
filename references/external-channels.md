# External Report Channels, Plain-Language Bar & Style Adaptation

External reports are read by busy managers or teammates on phones who do **not** share your terminal context. Stacked engineering nouns ("异步导出任务框架搭建与大数据量分批流式导出改造", "分布式锁超时延长配置提前释放") make readers tired even when commit hashes are removed.

## Core Writing Principles

1. **Use plain verb-object sentences, not stacked jargon**:
   - Say "改成后台慢慢导，不再像以前一点导出就卡死超时", not "完成异步导出任务框架搭建与分批流式改造".
   - Say "多人同时导大账单时有概率会导重，先撤回保稳", not "回滚并发防重锁 TTL 延长改动以防高并发下锁提前释放".
   - Keep technical terms **only** when writing an engineering handoff or technical lead update.
2. **State the true stage honestly**:
   - Local code written / PR opened → "代码已合入，待测试" / "本地改动，还没提测"
   - Verified in staging / QA passed → "测试已通过，等上线"
   - Deployed to production → "已上线"
   - Rolled back or blocked → state the rollback/blocker and what is needed next plainly.
3. **Merge by outcome, drop noise**: Ten commits fixing lint, typos, and edge-case retries for one feature become **one** crisp bullet.
4. **Never leak private journal material**: Keep debugging frustration, internal complaints, and unconfirmed speculation out of external reports.

## Channel Presets

### 1. WeChat / Instant Message (Short & Scannable)
- 3–5 short plain-language bullets, readable in 3–5 seconds on a phone.
- Each bullet: **发生了什么事 / 改好了什么 + 现在到哪一步**; put blockers in one short last line.
- No heavy Markdown tables or deep nested headings.

### 2. Feishu / Lark / Structured Standup (Columnar)
- Clean sections: **今日推进** / **风险与卡点** / **明日计划** (weekly: **本周推进** / **风险与卡点** / **下周重点**).
- Keep sentences short and human; mark unverified changes and external dependencies honestly.

### 3. Engineering Handoff (Colleague-Facing)
- Keep necessary technical precision (branch/PR, verified vs unverified parts, caveats, exact next step), leading with a 1-line summary of the goal.

### 4. Custom Company Template
- Follow the user's supplied form fields and length limits directly without padding empty sections.

---

## Style Adaptation & Cold-Start Flow

### First-Time Gentle Onboarding (No Style Saved Yet)
Deliver a clean default plain-language draft first. Add **one** light footer line only when no personal `style.md` exists:
> *小提示：觉得这份口吻不顺手？直接回一句「换风格」，我拿今天的内容给你出 3 种风格挑；有公司模板或以前写得顺手的日报也可以直接贴给我，定好后我帮你记住，以后都照着写。*

### 3-Variant Style Picker (Stop Guessing!)
When the user says "换风格", "看不懂", "太官方/太随意", or is still unhappy after one edit, immediately generate **3 clearly contrasted versions using today's real work**:
- **版本 A · 微信大白话（短平快）**：极短口语、零研发黑话、手机 3 秒扫完。
- **版本 B · 老板业务视角（结果导向）**：分栏清晰、突出业务价值、状态与卡点。
- **版本 C · 技术主管/团队视角（扎实详尽）**：保留必要的技术方案、风险根因与具体进度。

Ask them to pick one or mix (e.g., "A 的语气 + B 的结构"). Once they confirm, offer once to save 3–5 plain-language rules plus the approved draft as their starter sample into `<notes-root>/style.md` via `helper.mjs append`—even if they had zero prior reports.

---

## Before & After Examples

### Example 1: Daily Report (WeChat Short Version)

**Bad (Jargon-heavy, tiring to read):**
> 1. 对账导出并发防重保护（含回滚）：凌晨排查发现此前延长的锁超时配置在高并发压测下存在提前释放、导致重复导出的风险，已先回滚该改动保稳。
> 2. 下单结算稳定性：修复无优惠券场景下单空指针异常（已合入主干，待提测验证）。

**Good (5-second plain language + honest status):**
> 今天进展：
> 1. **下单报错修复**：修好了不领券直接下单会报错的问题（代码已合入，待测试）；上午还顺手补了点小改动，还没提测。
> 2. **账单导出先撤回一项改动**：昨晚发现多人同时导大账单时，有概率会导重，先撤回保稳。
> 3. **卡点**：运维那边压测环境要明天上午才排得上，导出这块明早测完再往下推。

### Example 2: Weekly Report (Feishu Plain Version)

**Good:**
> **本周推进**
> - **大账单导出提速**：改成后台慢慢导，不再像以前一样点导出就卡死超时（代码已完成，等明早压测完准备上线）。
> - **登录自动保持**：联调好了，减少用户用到一半突然被踢出去重登（待测试验收）。
> - **下单报错修复**：修好不领券下单报错的问题（待测试）；上午还有少量本地改动待整理提测。
>
> **风险与卡点**
> - 多人同时导大账单时发现有导重风险，已先撤回相关改动保稳，等明早压测环境排期复验。
>
> **下周重点**
> - 明早压测完推进大账单导出上线；整理上午的小改动并跟进登录保持、下单修复的测试验收。
