# xuexi 产品需求文档

> 本文件是 task 001-prd 的交付物。任务管理在同目录的 plan.md，调研笔记在 findings.md，这里是 PRD 正文。
> 基于 2026-04-17 用户 Telegram 讨论整理。

## 1. 产品定位

**xuexi** 是一个**个人知识聚合器**：Claude Code CLI 定时从多个来源抓取内容 → Claude API 整理（摘要+学习要点+发散思考） → 存进数据库 → Next.js 前台阅览。

一句话：让用户不用在生财有术 / 微信公众号 / GitHub / YouTube 之间切换，所有内容先被 AI 归整到一个页面里，大幅提升学习效率。

## 2. 目标用户

**初期（Phase 1-2）**：产品 Owner 个人使用。
- 场景：每天抽不出连续时间刷完所有订阅内容，依赖聚合 + AI 摘要选择性深读
- 使用频率：每天 2-3 次浏览新抓内容

**后期（Phase 4+，订阅制）**：面向对同样信息源有兴趣的学习者（尤其生财有术等付费社群成员）。

## 3. 核心功能

### 必要（Phase 1-2）

- **多来源抓取**：
  - 生财有术文章（深海家 / 航海家会员内容）
  - GitHub（Trending / Stars / 指定 repo 的 README/docs）
  - YouTube（订阅频道字幕、指定视频）
  - 独立网站 RSS
  - **主题 on-demand 查询**：用户给一个主题（例如"2026 Q1 AI Agent 框架对比"），CC 用 WebSearch + WebFetch 聚合多站内容整理
- **内容处理**（每篇过一遍 Claude API）：
  - 摘要（3-5 句抓住核心）
  - 学习要点（列表式，重要知识点）
  - 发散思考（延伸可挖掘的方向）
- **原文保留**：每篇同时存原文和 LLM 整理后的内容，方便对照
- **按来源归组**：前台可以按来源 tab 筛选（生财 / GitHub / YouTube / 主题查询等）
- **时间线浏览**：按抓取时间倒序列出
- **详情页**：摘要 + 学习要点 + 发散思考 + 原文 + 跳回原始链接

### 可选（Phase 3+）

- 微信公众号抓取（难度高，用 wechat2rss 第三方服务或延后）
- 全文搜索
- 个人笔记 / 高亮
- 跨文章主题聚合（"最近这周 AI Agent 相关的所有内容"）
- 订阅制 + 多用户系统

### 明确不做（至少 MVP 不做）

- 评论 / 社交功能
- 爬别人付费内容对外公开（法律和 ToS 风险，只给购买原服务的用户看自己的内容）
- 自动发布 / 转载到其他平台

## 4. 用户流程

**内容抓取（后台，CC 自动）**：
```
CC 定时 (每天 2-3 次) → 访问来源 → 拉最新内容 → Claude API 整理
→ 存 Supabase (articles 表) → 触发 Vercel ISR 再生成
```

**用户阅读（前台，Next.js）**：
```
访问 https://xuexi.vercel.app/ → 登录
→ 看到按来源分 tab / 按时间线的卡片列表
→ 点进详情 → 读 AI 摘要 + 要点 + 思考 → 需要深度时打开原文
```

**主题查询（前台触发，CC 后台跑）**：
```
前台输入主题 → 写入 task queue → CC 下次调度醒来执行 → 结果展示
```

## 5. 技术方案

**复用 onoai SaaS 基础版本**（Telegram 2026-04-17 确认）：
- Next.js 15 + React 19 + TypeScript
- Supabase (PostgreSQL, **独立项目**, 用户自建)
- Drizzle ORM
- Tailwind CSS + shadcn/ui
- Cloudflare R2（原文超长时存副本）
- better-auth（订阅制时启用）
- Vercel 部署（初期 vercel.app 子域，无自定义域名）

**抓取层**：
- Claude Code CLI（主要执行者），通过 IMOSS `.claude/scheduled_tasks` 机制定时唤醒
- 各来源独立 scraper script（在 `projects/xuexi/scripts/` 下）：
  - `scrape-github.mjs` — GitHub API + token
  - `scrape-youtube.mjs` — yt-dlp 字幕
  - `scrape-rss.mjs` — 通用 RSS 解析
  - `scrape-shengcai.mjs` — 生财有术（浏览器 cookie 导出 + session）
  - `research-topic.mjs` — 主题 on-demand 查询（CC WebSearch + WebFetch）

**处理层**：
- Claude API 直接调（@anthropic-ai/sdk）
- Prompt 模板：统一的 `"请对以下内容生成 1) 摘要（3-5 句）2) 学习要点（列表）3) 发散思考（3-5 条）"`
- 原文超长时先分段，最后合并摘要

**数据层**（Supabase schema 草图）：
```sql
sources        -- 来源列表（GitHub / YouTube / 生财 / 自定义站）
articles       -- 单篇文章（source_id, url, title, published_at, raw_text, processed_at）
processed      -- LLM 整理结果（article_id, summary, key_points[], thoughts[])
topics         -- 主题查询记录
tags           -- 可选：自动打标签
```

**前台**：
- `/` 首页：时间线卡片
- `/source/[slug]` 按来源筛选
- `/article/[id]` 详情页
- `/research`（Phase 2+）主题查询页

## 6. 非功能需求

- **成本**：Claude API 每日 2-3 次 × 每次 ~10-50 篇 → 预算月约 $20-50 范围
- **安全**：
  - 生财有术登录 session 加密存本地 `.env`，不 commit
  - GitHub token 同样
  - 前台登录用 better-auth（Phase 1 可先用简单 basic auth）
- **性能**：前台页面 Lighthouse > 90；抓取不阻塞前端
- **合规**：只抓用户自己有权访问的付费内容（用自己账号 session）；不公开分享付费内容原文

## 7. 实施路线

### Phase 1（MVP，约 4-5 天）
- 项目骨架 + Supabase schema + 基本 Next.js 前台
- GitHub scraper + YouTube scraper（简单来源先跑通）
- 主题 on-demand 查询（CC WebSearch）
- Claude API 整理 pipeline
- 前台时间线 + 详情页
- CC 定时调度（每天 2 次）

### Phase 2（生财有术，约 2-3 天）
- 生财 session 登录流程（手动 cookie 导出）
- 文章列表 + 详情页抓取
- 防爬处理（频控 + UA rotation）

### Phase 3（公众号，按需）
- 接入 wechat2rss 或类似服务
- 或：用户手动粘公众号链接触发单篇整理

### Phase 4（订阅制，未来）
- better-auth + 多用户
- Stripe 集成
- 付费壁（免费 X 篇 / 付费无限）

## 8. 风险与假设

**技术风险**：
- 生财有术防爬若严格需要 Playwright + 验证码处理（Phase 2 再评估）
- 微信公众号官方无 API，第三方服务稳定性不保证
- Claude API 长文本（>200K token）处理策略需 Phase 1 验证成本

**假设**：
- 用户 CC CLI 调度稳定（IMOSS 已验证 scheduled_tasks.lock 机制）
- Supabase 免费额度足够 Phase 1-2（500MB DB、50k rows）
- onoai 基础版可以直接抄代码结构（next-forge / 自定义 boilerplate？需初期验证）

**法律 / ToS**：
- 生财有术内容仅供个人学习，不对外公开展示原文
- 其它源的 robots.txt + ToS 抓取前每个源检查

## 9. 成功指标

**Phase 1 完成标准**：
- [ ] 至少 3 种来源（GitHub + YouTube + 主题查询）能稳定抓取
- [ ] 前台部署在 xuexi.vercel.app，可登录访问
- [ ] Claude API 整理三段式（摘要/要点/思考）内容正常
- [ ] CC 定时调度每天跑 2 次，抓取 + 整理 + 推送端到端 ≥95% 成功率
- [ ] 用户体感："每天打开这个页面比分别去 GitHub / YouTube 看效率明显高"

**长期指标（Phase 4 订阅制时）**：
- 日活 / 付费转化率 / 内容覆盖率（来源数量 × 更新频率）

---

## 关联文档

- `plan.md` — 本任务执行计划
- `findings.md` — 调研笔记
- Telegram 对话摘要（2026-04-17 01:06-07:01）：用户需求澄清 → 5 个关键问题 + 架构建议 → 三阶段里程碑
