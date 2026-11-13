# 案例与技巧检验

这些案例来自“AI 翻译”项目的端午与福建土楼练习，用作执行检查；不构成所有 AI 行为的统计结论。

## 端午练习

| 输入/差异 | 执行规则 |
| --- | --- |
| zongzi 与 zongzi, or sticky rice dumplings | 按读者需求首次简短解释；只用拼音不必然构成错译 |
| the dragon 与 dragons | 中文“龙”可能未明确单复数，结合上下文，不能仅凭参考单数判错 |
| a shared custom 与 shared by all | all 可能扩大人群范围，检查指代群体 |
| widely accepted 与 widely enjoyed | “接受”与“喜爱”强度有别，不自动增强态度 |
| worship 与 pay tribute to | 祭拜与表达敬意的仪式色彩不同，按语境选词 |
| 中文识别稿含“汨罗江”“以身殉国”，盲译出现相关英文 | 不能说盲译 Agent 凭空增加；先核对识别稿是否准确 |
| 植物使用不同英文俗名 | 不把参考用词自动当成唯一物种标准 |

端午实验的中文识别有模糊处及补全风险。它只能支持“Agent 忠于收到的识别稿”的有限评估；未核对原图前不宣称所有中文逐字准确。

## 福建土楼练习

- guest people 不能表示“客家人”；改为 the Hakka people。
- soil buildings 机械直译，按语境用 tulou 并短释 earthen residential buildings。
- “夯土”对应 rammed earth；不要只用 earth 丢失建造方式。
- 原文没有独立的“公共空间”信息，不把 shared homes 改写为 public spaces。
- “聚族而居”解释为 members of the same clan living together，不只写普通 families。
- 看过初稿的主 Agent 改写不属于盲译。要求盲译时另建隔离 Agent。

## 四项课堂技巧

1. **文化负载词与增译**：如 tulou + 简短建筑类别解释、Hakka 使用通行名称；解释要短且有依据。遵循用户给定名称或术语表。
2. **it 作形式主语**：必须有后置真正主语，如 It is possible to trace their history… 的 to 不定式。该句语法可行但较绕；原意用 Their history dates back… 更简洁时，优先自然表达。作业明确要求展示 it 时可使用忠实例句。不用 It is believed… 凭空加“据认为”的不确定性。不要混淆强调句 It is…that… 与形式主语。
3. **动态与静态表达转换**：必须指出结构或词类变化，例如“与环境融合”可按语境由 blend with 改为 be in harmony with the surroundings。show → reflect 仍是动词选择，不构成动静转换。built → were built 是语态变化，不自动等于动静转换。
4. **主动与被动**：如 Most were built by the Hakka people；46 tulou were inscribed on the UNESCO World Heritage List。按段落主语和信息重点选择，不为了被动而隐去有意义的施事。

## 课堂纪要使用边界

将纪要视为教学参考，非绝对语言规范。保留“面向外国读者解释文化词、必要时简化非核心细节”的目的，但不要把“外国读者难懂”作为删除关键信息的充分理由。

不要照搬过度概括：如 wine 并非任何语境都只指葡萄酒；remember、honor、worship 需结合含义与场景，不按固定等级机械替换。没有原始录音核对时，不把 AI 纪要每个词断言为教师逐字原话。

