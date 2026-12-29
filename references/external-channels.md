# External Report Channels & Quality Bar

External reports are read by busy managers, product leads, or teammates who do **not** share your terminal context. Your job is to turn low-level engineering activity into clear business progress that makes sense in 5 seconds.

## Core Principles

1. **Lead with the business subject, not the repo name**: Say "订单导出功能" or "用户登录态续期", not `order-svc` or `fix auth middleware`.
2. **State the true stage honestly**:
   - Local code written / PR opened → "已完成开发，待联调 / 待测试"
   - Verified in staging / QA passed → "已完成测试验证，待发布"
   - Deployed to production → "已上线"
   - Rolled back or blocked → state the rollback/blocker and what is needed next.
3. **Merge by outcome, drop noise**: Ten commits fixing lint, typos, and edge-case retries for one feature become **one** crisp bullet.
4. **Never leak private journal material**: Keep debugging frustration, internal complaints, and unconfirmed speculation out of external reports.

## Channel Presets

Pick the style that matches the user's requested destination. If the user provides their company's own form fields or length limits, follow their structure directly while keeping the same clarity and honesty rules.

### 1. WeChat / Instant Message (Short & Scannable)
Best for daily group chats where long walls of text get skipped.
- 3–5 concise bullets total, grouped naturally by project/topic.
- Each bullet: **业务对象 + 推进结果/当前状态**; put risks/blockers in a short final line if any.
- No heavy Markdown tables or deep nested headings.

### 2. Feishu / Lark / Structured Standup (Columnar)
Best for formal daily/weekly docs or team channels.
- Clear sections: **今日推进（按项目/业务归类）**、**风险与阻塞**、**明日计划**（周报则对应 **本周核心成果**、**待跟进风险**、**下周重点**）。
- Explicitly mark items that are still pending verification or waiting on external dependencies.

### 3. Engineering Handoff (Colleague-Facing)
Best when handing a task or branch to a teammate.
- Keep necessary technical precision (branch/PR, verified vs unverified parts, known caveats, exact next step to pick up), while still summarizing the goal first so the teammate gets oriented immediately.

### 4. Custom Company Template
When the user supplies fixed fields (e.g., "已完成 / 进行中 / 需协调 / 工时占比" or strict character budgets), map the synthesized outcomes into those exact fields without padding empty sections with filler.

---

## Before & After Examples

### Example 1: Daily Report (WeChat Short Version)

**Raw collected commits (Bad to send directly):**
- `fix(checkout): handle null coupon_id in calcTotal`
- `wip: retry timeout`
- `feat(checkout): add idempotency key for pay callback`
- `revert: rollback redis lock ttl change`
- `chore: fix lint`

**Bad output (Commit dump + vague + hides rollback):**
> 今天完成了 checkout 模块优化：修复了 coupon_id 空指针、加了支付回调幂等键、调整了 redis 锁配置并修复了 lint，全部已完成。

**Good output (5-second readable + honest status):**
> 今日进展：
> 1. **结算与支付稳定性**：修复了无优惠券场景下的下单报错（已合并，待测试验收）；补齐了支付回调的防重复入账保护，避免网络重试导致重复扣款记录（开发中，本地单测已通过）。
> 2. **风险与回退**：排查发现缓存锁过期时间调整在高并发下存在提前释放风险，已先回滚该改动，明日重新评估压测方案后再推进。

### Example 2: Weekly Report (Feishu Structured Version)

**Good output:**
> **本周核心推进**
> - **商家对账导出**：打通了大数据量异步导出链路，解决了 10 万行以上账单导出超时失败的问题（测试环境验证通过，计划下周一发布）。
> - **登录态续期改造**：完成无感刷新机制开发与接口联调，减少用户操作中途频繁掉线（已提测，待 QA 验收）。
>
> **风险与需协调**
> - 第三方物流回调接口偶发 5 秒以上超时，目前先增加了重试兜底；下周需与对方技术确认限流阈值。
>
> **下周计划**
> - 跟进商家对账导出上线并观察首日任务成功率；完成登录态续期验收收口。
