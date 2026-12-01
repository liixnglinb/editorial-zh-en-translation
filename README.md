# ✍️ Editorial Zh-En Translation

**外刊风格中译英 Skill** · 保真初译 → 母语编辑去 AI 腔 → 事实回核

<p>
  <img src="https://img.shields.io/badge/version-3.0.0-blue" alt="version">
  <img src="https://img.shields.io/badge/skill-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-8A2BFF" alt="skill">
  <img src="https://img.shields.io/badge/lang-中文%20%7C%20English-ff69b4" alt="lang">
  <img src="https://img.shields.io/badge/style-China%20Daily%20features-2ea44f" alt="style">
  <img src="https://img.shields.io/badge/exemplars-15%20groups-yellow" alt="exemplars">
</p>

把中文译成读起来像英文母语编辑写的报道，而不是"语法正确但一眼是 AI"的英文。适用于文化专题、人物特写、非遗与工艺、美食旅行、文化新闻与第一人称随笔，也用于给既有英文初稿去翻译腔。

## ⚡ 一句话调用

把这句话和中文一起发给任意支持 Skill 的 Agent：

```text
用 editorial-zh-en-translation 技能，把下面这段中文译成《China Daily》风格英文，只给最终译文：<粘贴中文>
```

给英文初稿去翻译腔：

```text
用 editorial-zh-en-translation 技能，给下面这段英文去翻译腔并润色成外刊写法，附改动表：<粘贴英文>
```

## 📦 安装

```bash
git clone https://github.com/liixnglinb/editorial-zh-en-translation.git ~/.claude/skills/editorial-zh-en-translation
```

Claude Code、Codex、Cursor 等支持 `SKILL.md` 的 Agent 会自动识别；也可把目录整体放进你的 `skills/` 文件夹。没有 Skill 机制时，直接复制 [`SKILL.md`](SKILL.md) 作为系统提示词。

## ✨ 它解决三个问题

| 常见毛病 | 本 Skill 的处理 |
| --- | --- |
| **翻译腔**：`is a testament to`、`embodies`、`showcases`、`rich tapestry` 堆满全文 | 套语替换表 + 具体动作动词，删掉没有信息量的评价 |
| **体裁错位**：申遗新闻写成散文，第一人称随笔写成学术腔 | 五体裁分流，按段落功能换挡，不是整篇一个腔调 |
| **事实漂移**：润色时悄悄改掉范围、否定、数字、归属 | 先锁命题再改写，交付前对中文逐项回核 |

## 🔁 三阶段工作流

1. **保真初译（译者帽）**：锁定人物角色、范围否定、数字日期、归属与确定性，记录中文疑点。
2. **母语编辑改写（编辑帽）**：脱离中文句序，选导语与结尾、拆中式长修饰链、给流水句补主语、四字格按实义译、清套语、统一外刊体例。
3. **回核与交付（审校帽）**：对中文核事实，脱离中文读英文，只在有真歧义时加译者说明。

## 🧱 四张操作图谱

- **六种导语**：场景切入、倒金字塔、地理框架、动作进行时、自白钩子、对照命题
- **五种结尾**：引语抬升、代际延续、个人短句、警示与代价、视角提升
- **六类句法重构**：长修饰链、无主句与流水句、四字格、工序链、让步与双重动机、倍数与精确值
- **术语与体例**：UNESCO 名录、朝代写法、拼音首现解释 20 余条、数字与归属时态

## 🖼 改写示例

> **中文**：位于安徽省南部黄山市的猴坑村海拔约 800 米，紧邻风景如画的太平湖，此地似乎受到了大自然的眷顾，是制作典型中式芳香茶饮的理想之地。

**AI 直译**

> Houkeng Village, which is located in Huangshan City in southern Anhui Province, has an elevation of about 800 meters and is adjacent to the picturesque Taiping Lake. It seems to be blessed by nature and is an ideal place for making typical Chinese aromatic tea.

**外刊英文**

> About 800 meters above sea level and next to the picturesque Taiping Lake, Houkeng village in Huangshan, a region in the south of Anhui province, seems to be blessed by nature and an ideal place to create an aromatic brew in typical Chinese style.

另附 14 组同款三栏对照（场景开场、新闻导语、人物弧线、感官映射、问答钩子等），见 [`references/golden-exemplars.md`](references/golden-exemplars.md)。

## 🧭 五体裁

- **人物与工艺特写**：场景开场、经历弧线、现在时归属、动作承担敬意
- **事件型文化新闻**：倒金字塔、官方名称精确、过去时 `said`、数据口径不变
- **文化美食旅行解释**：地理锚点、拼音首现给最短解释、类比先同后异、感官按部位映射
- **第一人称随笔与幽默**：`I/my`、口语缩写、铺垫—揭晓顺序、短句落点
- **评论与文学**：双视角张力、问答钩子、引文意象优先于押韵

## 📂 目录结构

```text
editorial-zh-en-translation/
├── SKILL.md                        # 三阶段工作流、任务分流与输出规范
├── README.md
└── references/
    ├── editorial-playbook.md       # 五体裁、6 导语、5 结尾、段落衔接、去 AI 腔表、体例、双轮自查
    ├── syntax-and-idioms.md        # 中式句法重构：长修饰链、流水句、四字格、工序链、倍数
    ├── cultural-glossary.md        # UNESCO 名录、朝代写法、20+ 文化词首现解释
    ├── golden-exemplars.md         # 15 组「中文 → AI 直译 → 外刊英文」对照
    ├── editorial-style.md          # 50 篇文化语料归纳的句法与衔接写法
    ├── corpus-rules.md             # 50 篇语料的逐条综合规则
    ├── evaluation.md               # 逐句评估的字段与分类门槛
    ├── corpus-protocol.md          # 多篇双语材料的隔离与冻结协议
    ├── cases.md                    # 课堂练习与技巧适用边界
    └── iteration-evidence.md       # 版本迭代的证据与限制
```

## 🧪 评估与盲译

除翻译外，本 Skill 还带一套评估流程：独立上下文盲译、中英按意思对齐、逐句分类（合理异译 / 值得商榷 / 明确遗漏 / 含义改变）、词面相似度与语义准确率严格区分。50 篇语料回测只用于规则归纳，不代表未见文本的准确率，也不承诺达到任何百分比目标。

## ⚠️ 边界

- 不补中文没有的雾气、鸟鸣、香气、年份、引语或评价。
- 中文平实就保持平实，不把"从事"升格成 `devoted his entire life`。
- 技术说明、法律条款、商务邮件按本领域标准英语处理，不套杂志特写腔。
- 参考材料自身的错词与病句不照抄。

## 📄 说明

个人翻译工作流的沉淀，规则来自 50 篇双语文化报道的逐篇对照与审计。欢迎提 issue 交流译例。
