# External Report Quality Bar & Style Tuning

A good work report has one universal standard: **clean, honest, plain human language that makes sense in 5 seconds**. Do not invent artificial channel personas (like splitting the same day into separate WeChat/Feishu/boss versions) unless the user explicitly asks for multiple formats.

## Core Principles

1. **Plain verb-object sentences, zero stacked jargon**:
   - Say "改成后台慢慢导，不再像以前一点导出就卡死超时", not "完成异步导出任务框架搭建与大数据量分批流式导出改造".
   - Say "多人同时导大账单时有概率会导重，先撤回保稳", not "回滚并发防重锁超时延长改动以防高并发下锁提前释放".
   - Include technical specifics only when the user asks for a colleague handoff or technical details.
2. **State the true stage honestly**:
   - Local code written / merged → "代码已合入，待测试" / "本地改动，还没提测"
   - Verified in staging / QA passed → "测试已通过，等上线"
   - Deployed to production → "已上线"
   - Rolled back or blocked → state the rollback/blocker and what is needed next plainly.
3. **Merge by outcome, drop noise**: Ten commits fixing lint, typos, and retries for one task become **one** crisp bullet.
4. **Follow user's own template when given**: If the user provides their company form fields or length limits, map directly into their fields without padding empty sections.
5. **Never leak private journal material**: Keep debugging frustration, internal complaints, and unconfirmed speculation out of external reports.

## Style Tuning Without Friction

- **No saved style yet**: Output **one** clean default draft first, with one light hint at the end:
  > *（如需调短、补细节或套用公司固定格式，直接说或贴一份旧汇报给我，定好后可以顺手记下来，以后都照着写。）*
- **If the user wants a different feel**: Adjust directly to what they asked. If they aren't sure how to describe it (or still dislike it after one tweak), show 2–3 short contrasting options along the axis they care about (for example, ultra-brief vs slightly more context) using today's real work—no artificial channel/role labels.
- **Save once satisfied**: Offer once to save 3–5 plain-language rules plus the approved draft into `<notes-root>/style.md` via `helper.mjs append`, so even someone with zero prior reports locks in their voice after one run.

---

## Before & After Examples

### Example 1: Daily Report

**Bad (Jargon-heavy, tiring to read):**
> 1. 对账导出并发防重保护（含回滚）：凌晨排查发现此前延长的锁超时配置在高并发压测下存在提前释放、导致重复导出的风险，已先回滚该改动保稳。
> 2. 下单结算稳定性：修复无优惠券场景下单空指针异常（已合入主干，待提测验证）。

**Good (One clean, plain-language draft):**
> 今日进展：
> 1. **下单报错修复**：修好了不领券直接下单会报错的问题（代码已合入，待测试）；上午还顺手补了点本地改动，还没提测。
> 2. **账单导出先撤回一项改动**：昨晚发现多人同时导大账单时有概率会导重，先撤回保稳。
> 3. **卡点**：运维那边压测环境要明天上午才排得上，导出这块明早测完再继续推。

### Example 2: Weekly Report

**Good:**
> **本周推进**
> - **大账单导出提速**：改成后台慢慢导，不再像以前一点导出就卡死超时（代码已完成，等明早压测完准备上线）。
> - **登录自动保持**：联调好了，减少用户用到一半突然被踢出去重登（待测试验收）。
> - **下单报错修复**：修好不领券下单报错的问题（待测试）；上午还有少量本地改动待整理提测。
>
> **风险与卡点**
> - 多人同时导大账单时发现有导重风险，已先撤回相关改动保稳，等明早压测环境排期复验。
>
> **下周重点**
> - 明早压测完推进大账单导出上线；整理上午的小改动并跟进登录保持、下单修复的测试验收。
