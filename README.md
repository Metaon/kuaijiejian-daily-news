# AI快捷键今日内参

> 把「AI 行业过去 24 小时」压成一份 15 条以内的可读情报：白名单信源、双源交叉、影响力评分，直接输出 Markdown。

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

一个符合 `SKILL.md` 规范的 Agent Skill，适用于 Claude Code、豆包办公（Doubao Work）等支持本地技能目录的 Agent 环境。不依赖任何私密 API，检索、打分、排版全部由宿主的搜索与写作能力完成。

当前版本：**v1.0.1**

## 它产出什么

每天一份 `AI快捷键今日内参-YYYY-MM-DD.md`：

- 顶部「今日重点动态」6 条，按影响力从高到低，一句话说完主体、动作、关键数字
- 七个板块：
  1. 全球头部大模型动态（含国内）
  2. 算力、芯片与 AI 基础设施
  3. AI 机器人、具身智能
  4. 行业应用与产业落地
  5. 政策、展会与国际 AI 治理
  6. 一级二级市场投融资资讯
  7. KOL 观点
- 一至六板块合计 **≤15 条**，跨板块统一计数，不为凑数塞低质内容
- 每条 0—10 分影响力评分，四维打分：影响半径、不可逆性、量级硬度、传导速度
- 每条三段式：**加粗标题行（含分数）** → 一段带硬数字的正文 → 信源行 `[媒体名](链接)·[媒体名](链接)`

信源行只显示媒体名，点击跳原文，不贴裸 URL、不出现「来源：×××（3 源）」这类噪声。

## 规则为什么这么定

| 规则 | 解决的问题 |
|---|---|
| 24 小时滚动窗口，以报道发布时间为准 | 避免「今天」跨自然日导致漏稿或重复 |
| 只用白名单信源（见 `references/sources-whitelist.md`） | 屏蔽自媒体、营销号、匿名爆料、内容农场 |
| 每条 ≥2 个独立信源 | 单一来源的传闻不进正文 |
| 单源例外只给学术源和官方一手公告 | 论文与官网公告本身即一手 |
| 同一事件多源合并为 1 条，主链接取最早最权威 | 防止同一新闻刷屏 |
| 口径分歧并列说明，不择一、不平均 | IDC、洛图之类的测算差异要说清 |
| 厂商自测数据标注「厂商口径，未见第三方复现」并扣分 | 不把厂商口径写成第三方结论 |
| 禁营销词、禁感叹号、禁投资建议 | 内参是情报，不是软文 |

## 目录结构

```
kuaijiejian-daily-news/
├── SKILL.md                        # 技能主文件：触发条件、七步流程、自检清单、硬性禁止
├── references/
│   ├── sources-whitelist.md        # 信源白名单全表、检索式模板、各源抓取要点
│   ├── scoring.md                  # 影响力评分细则：四维、6 档锚点、±1.0 调整项、同分排序
│   └── output-template.md          # 成稿骨架、单条正例与反例、版面细节
├── README.md                       # 本文件
└── LICENSE                         # CC BY-NC 4.0 许可协议全文
```

## 安装

把整个仓库放进宿主环境的 user skills 目录即可，目录名保持 `kuaijiejian-daily-news`。

**豆包办公（Doubao Work）**

```bash
git clone https://github.com/Metaon/kuaijiejian-daily-news.git \
  ~/Library/Application\ Support/Doubao/Default/.doubao/agent_mode/workspace/.user_skills/kuaijiejian-daily-news
```

**Claude Code**

```bash
git clone https://github.com/Metaon/kuaijiejian-daily-news.git ~/.claude/skills/kuaijiejian-daily-news
```

安装后在对话里说「生成今天的 AI 快捷键内参」「出一份带影响力评分的 AI 行业日报」即可触发。

## 使用

单次生成：

```
生成今天的内参
```

定时生成（宿主支持定时任务时）：

```
每天上午 9:00 用 kuaijiejian-daily-news 生成当天内参，并在飞书知识库新建一篇文档
```

成稿后技能会落盘 `.md` 并交付文件，对话里只给摘要（条数分布、重点动态标题），不贴全文。

## 自定义

- **换信源**：编辑 `references/sources-whitelist.md`，增删站点后同步改 `SKILL.md` 第 3 步的筛选口径
- **改评分权重**：编辑 `references/scoring.md` 的四维分值或锚点，注意同步「±1.0 调整项」
- **改版面**：编辑 `references/output-template.md` 的骨架与正反例；`SKILL.md` 第 6 步只写要点，细节以模板为准
- **改中英文与命名**：`SKILL.md` 的 `description`、文档标题、文件名规则三处要一起改，否则容易出「技能叫 A、文件叫 B」

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| v1.0.1 | 2026-12-25 | 补充 CC BY-NC 4.0 许可协议（LICENSE + README 许可说明） |
| v1.0.0 | 2026-12-25 | 首个公开版本：七板块结构、白名单双源、四维影响力评分、媒体名链接信源行 |

## 许可

本仓库采用 **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)**（署名—非商业性使用 4.0 国际），协议全文见 [LICENSE](LICENSE)。

版权所有 © 2026 Metaon。署名时请注明「AI快捷键今日内参 · Metaon」并附仓库链接 https://github.com/Metaon/kuaijiejian-daily-news ，同时说明是否作过修改。

**可以**：自由复制、分发、修改、二次创作；用于个人学习、团队内部提效、教学与研究。

**必须**：
- 署名——注明来源「AI快捷键今日内参 · Metaon」并附仓库链接，同时说明是否做过修改
- 非商业性使用——不得用于主要目的为商业利益或金钱报酬的场景

**不可以**：转售、内置进付费产品/付费课程、SaaS 或白标代客户交付、把本技能作为商业培训的收费交付物。

CC BY-NC 4.0 不含「相同方式共享」条款，衍生作品可自选许可，但署名与非商业两条义务仍然成立。商业授权请在本仓库提 Issue。

## 关于

由 [Metaon](https://github.com/Metaon) 维护。Metaon 是 AI 快捷键知识社区背后的组织，做个人 AI 技能训练与企业 Agent 落地。