# 信源白名单与检索要点

## 白名单全表

只使用以下来源，白名单外一律不采。白名单只约束第一至第六板块；第七板块 KOL 不受限。

| 类别 | 来源 |
|---|---|
| 专业科技媒体·国内 | 量子位、机器之心、智东西、新智元、InfoQ 中文、钛媒体、36氪、投中网、创业邦、界面新闻、第一财经、IT之家、21 世纪经济报道、凤凰网科技 |
| 专业科技媒体·海外 | TechCrunch、MIT Technology Review、IEEE Spectrum、SemiAnalysis、The Verge、Wired、Ars Technica |
| 官方新闻中心 / Blog | openai.com/news、anthropic.com/news、blog.google、nvidia.com/news、microsoft.com/blog、meta.com/blog、amd.com、hunyuan.tencent.com、qwen.ai、developer.aliyun.com、huaweicloud.com、wenxin.baidu.com |
| 学术平台 | arXiv（cs.AI / cs.CL / cs.CV）、IEEE Spectrum、Nature / Science 科技板块、高校及研究机构官方 |
| 财经证券媒体 | Reuters、Bloomberg、Financial Times、Goldman Sachs Research、财联社、科创板日报、新华网财经、东方财富（仅机构研究频道）、同花顺（仅研报频道）、财新、新浪财经、金融界、华尔街见闻 |

## 明确排除

个人自媒体、营销号、论坛帖、匿名爆料、内容农场、站点聚合页。典型特征：账号名带"说/君/哥/姐"、正文无记者署名、通篇转述无原始出处、"XX 头条号""XX 微博"承载的非官方内容。

## 检索式模板

用 `general_search`，必要时叠加 `site:` 与 `recency:1`：

- 大模型：`Grok/混元/通义/文心/豆包 发布 参数 site:36kr.com recency:1`
- 算力芯片：`算力 芯片 昇腾 台积电 资本开支 site:cls.cn recency:1`
- 机器人：`人形机器人 具身智能 融资 site:36kr.com recency:1`
- 政策：`出口管制 法案 芯片 财联社`
- 投融资：`AI 融资 亿元 site:36kr.com recency:1`

一次 3—4 条 query 并发，避免串行等待。

## 各源抓取要点

- **财联社 / 科创板日报**：电报页与专题页更新密集，`searchPage?keyword=...&type=telegram` 可翻历史电报；科创板日报的早报（小 K 播早报）常一稿涵盖 5—8 条事实，适合做当日事实核对底稿。
- **36氪**：`newsflashes` 出快讯，`p/xxxxxxxx` 出长文；投融资走 `pitchhub.36kr.com/financing-flash`。
- **IT之家 / 量子位 / 机器之心**：产品与模型首发快，参数、定价、开源权重信息完整；注意区分"官方稿件"与"商业合作稿"。
- **财新 / 21 世纪经济报道 / 第一财经**：适合政策与产业逻辑，常带机构研报口径，引用时保留机构名。
- **官方 Blog（OpenAI / Anthropic / Google / NVIDIA / 腾讯混元 / 阿里云 / 华为云）**：一手公告，可单独成条（命中单源例外）。
- **arXiv / 机构报告（METR 等）**：实验数据可直接采，须标注"论文实验数据，未见第三方复现"。

## 链接使用规则

- 直接用检索结果返回的原始 URL，不改写、不缩短、不拼接。
- 同一条目并列 2—4 个链接，按"最早权威 → 补充信源"排序。
- 不写媒体名称，不在链接前加"来源："。