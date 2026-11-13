# 50篇文化语料的综合翻译规则

版本：1.1.0；依据50篇首轮991条逐句记录和第二轮991条复验记录。规则是有条件的写作/评估选择，不是所有AI行为的统计结论。

质量约束高于表面风格相似。参考中的健康结构、搭配与信息布局可学习；源文不等价、截断、OCR问题和病句不作为强制译法。

[逐句报告与证据](https://chatgpt.com/library?file_id=libfile_5475587efaf881919a8625edfcc74cc9&account_id=personal)

## 索引

准确性：[A01](#a01) · [A02](#a02) · [A03](#a03) · [A04](#a04) · [A05](#a05) · [A06](#a06) · [A07](#a07) · [A08](#a08) · [A09](#a09) · [A10](#a10)

文体：[S01](#s01) · [S02](#s02) · [S03](#s03) · [S04](#s04) · [S05](#s05) · [S06](#s06) · [S07](#s07) · [S08](#s08) · [S09](#s09) · [S10](#s10) · [S11](#s11) · [S12](#s12) · [S13](#s13) · [S14](#s14) · [S15](#s15) · [S16](#s16) · [S17](#s17)

评估：[E01](#e01) · [E02](#e02) · [E03](#e03) · [E04](#e04) · [E05](#e05) · [E06](#e06)

## A01

**先列施事、动作、对象和受益者；制作、委托、监督、收藏、继承与传授等角色不可因近义或背景常识互换。**

类型：准确性硬约束 / normative

适用：人物、文物、机构及传承关系。

边界：中文明确委托才可直接判commission对应；省略主语或后置身份可由相邻句恢复。历史权力者“制作”的执行关系若未明，应记录安排/亲制歧义，不依参考被动或常识强行定案。

示例（第1篇）：

- 中文：铭文在陕西宝鸡出土，讴歌了七位周朝国王的功绩，还简要记录了制作墙盘的家族的故事。
- 参考：Unearthed in Baoji, Shaanxi province, the inscription eulogized the merits of seven Zhou kings, and it also briefly recorded stories of the family who made the basin.
- 原始AI：Unearthed in Baoji, Shaanxi province, the inscription praises the achievements of seven Zhou kings and briefly recounts the story of the family that commissioned the Qiang Pan.
- 启示：made与commissioned改变家族角色；两版共有的“铭文出土”指称简略另作源文问题。

证据ID：A01-P02-S01, A46-P02-S02, A49-P09-S01

全量第二轮复验：制作家族关系在R2写made；财政代理等角色保持稳定。帝王had made的安排关系原文不明，仍是待核显化，不能同制作家族例混为已证角色错误。

复验边界：[{'observation_zh': '角色须按命题与上下文判断；角色背景可后置，不能只因当前句没完整身份就判漏译。', 'evidence_sentence_ids': ['A28-P03-S01']}]

复验证据：A01-P02-S01, A01-P03-S02, A18-P05-S01, A23-P02-S02, A28-P03-S01, A46-P02-S02, A49-P12-S01

## A02

**逐项保留否定、范围、程度、评价及承诺强度：部分/全部、之一/唯一、少用/禁用、不易/绝不、应对/解决、接受/喜爱、过程/结果分别按语境核查。**

类型：准确性硬约束 / normative

适用：事实、建议、材料性能及研究结论。

边界：自然近义或上下文可恢复的泛称可以成立；不把词典多义自动判为数量或范围风险。接受译为喜爱须核是否实增积极评价，饮食语境不一律禁用enjoyed；强度可商榷时说明影响，不夸为确定事实错误。

示例（第43篇）：

- 中文：作为人类历史上最大的建筑工程之一，长城代表了古代中国人的智慧和勤劳。
- 参考：One of the largest construction projects in the history of mankind, the Great Wall is the epitome of ancient Chinese wisdom and perseverance.
- 原始AI：As one of the largest construction projects in human history, the Great Wall embodies the wisdom and diligence of the people of ancient China.
- 启示：one of保持“之一”；diligence忠于勤劳，不须为命中参考改为perseverance。

证据ID：A43-P01-S01, A45-P03-S01, A47-P04-S01, A48-P08-S02

全量第二轮复验：接受到喜爱、必要口吻到帮助仍有轻度候选；多项否定、部分、约数与义务在R2保持。应保留强度检查，但不将自然化空间或可恢复泛称判成全称错误。

复验边界：[{'observation_zh': '美食语境enjoyed可为自然化，不能一律禁用；once在回忆中自然意为曾经，不排除多次。近义词多义与泛称本身不是错误证据。', 'evidence_sentence_ids': ['A05-P09-S04', 'A39-P08-S01', 'A47-P06-S02']}]

复验证据：A05-P09-S04, A07-P08-S01, A13-P06-S02, A22-P06-S06, A39-P06-S02, A40-P10-S01, A44-P06-S04, A47-P04-S01, A47-P06-S02, A48-P08-S02

## A03

**数字先回到基本数值再换million/billion；金额、量纲、总量to/增量by、同比区间、近似词和统计对象一并复核。**

类型：准确性硬约束 / normative

适用：年代之外的数量、商业、规模和清单统计。

边界：语义明确的增量倍数可以等值换成百分比，保留原上下限与比较期；只有源文自身把增量和达到总量混淆或缺关键口径时才标待澄清。无基数不妨碍等值转换阈值。文学夸张须先判是否实测，不任意换成测量值。

示例（第40篇）：

- 中文：今年（2021 年）的头鱼在拍卖会上的成交价格为299.9999 万元（45.5337 万美元）。
- 参考：This year’s fish sold for 2,999,999 yuan ($455,337) at the auction.
- 原始AI：This year's (2021) first fish fetched 2,999,999 yuan (US$455,337) at auction.
- 启示：299.9999万元与45.5337万美元分别为2,999,999元和US$455,337；精度不能为了简洁丢失。

证据ID：A40-P03-S04, A40-P05-S02, A42-P03-S01, A42-P12-S03, A46-P12-S01, A48-P06-S01, A49-P11-S02

全量第二轮复验：所有关键金额、统计对象、面积和工序数字大多稳定。明确“增长超过16倍”改写为“增长超过1600%”是同增量口径的数学等值；不能仅以新闻可能混用倍数否定本例。

复验边界：[{'observation_zh': '先区分“增长了”与“达到”；语义明确的倍数可换算为百分比并保留超过/约等边界。仅当源文自身增量/总量不明时才标待澄清；清单统计不强求用更细单位制造错误。', 'evidence_sentence_ids': ['A42-P03-S01', 'A10-P07-S02']}]

复验证据：A03-P08-S02, A10-P11-S03, A18-P07-S01, A26-P02-S01, A40-P03-S04, A42-P03-S01, A48-P06-S01, A49-P11-S02

## A04

**维护时间层：朝代与BC/AD、农历、事件发生/持续/累计/计划、先后与同时、相对日期的报道时点不得错位。**

类型：准确性硬约束 / normative

适用：历史、新闻、人物回忆及工艺。

边界：时态须结合整段叙事参照，过去时不自动意味着今天功能终止，过去完成时也不因单句未给参照而判错。曾经可由once和过去时表达；当时可由建造语境恢复。诗性would或源文将的语法含混仅列候选。历史稿今年以原报道年份为锚。

示例（第41篇）：

- 中文：根据郑板桥的题词，临行前，他“写取一枝清瘦竹，秋风江上作渔竿”。
- 参考：Before departing, he painted a few stems of "skinny" bamboo "for use as fishing poles over wind-ruffled water", according to his own inscription.
- 原始AI：According to an inscription he wrote before his departure, he would ‘paint a slender stalk of bamboo, and make it a fishing rod on the river in the autumn wind.’
- 启示：将临行前的实际画竹改写为he would，可能把已发生动作转成意向；时间短语应就近附着实际动作。

证据ID：A41-P04-S03, A42-P12-S03, A46-P10-S01, A47-P06-S01, A49-P03-S01

全量第二轮复验：数字年代、报道相对时间稳定；画竹would、冬日将至等仍有低度时间视角候选。过去时与过去完成时应在全文叙事参照下评估，R1部分评价过强须修正。

复验边界：[{'observation_zh': 'reflected/served不自动蕴含现今功能终止；had expanded在过去历史叙事可成立；becoming可回顾已作职业选择；once可意为曾经。诗中would的行为/意愿两读须保留，不宣布已证错事。', 'evidence_sentence_ids': ['A10-P03-S01', 'A25-P02-S03', 'A39-P08-S01', 'A40-P08-S02', 'A41-P04-S03']}]

复验证据：A07-P04-S02, A10-P03-S01, A21-P09-S01, A25-P02-S03, A40-P08-S02, A41-P04-S03, A45-P04-S01

## A05

**空间信息按地点—方位—路线—范围核对；“当地”、起讫点与总长度均找清参照，不把分布范围写成单条连续路径。**

类型：准确性硬约束 / normative

适用：旅行、传播史、建筑与出口报道。

边界：原文未给行政归属或目标国家不凭印象补入；相对地点以全文可恢复参照为准，不要求每句重述。源定位可疑另列核实，不把忠实保留判错。

示例（第42篇）：

- 中文：柳州商务局副局长贾建功表示，螺蛳粉企业为更好地让螺蛳粉贴近当地口味并提高产品质量，不断地对食谱进行调整与改良，这有助于出口的增长。
- 参考：Jia Jiangong, deputy director of the Liuzhou commerce bureau, said exports have been helped by companies tweaking recipes to better localize the dish and enhance quality.
- 原始AI：Jia Jiangong, deputy director of the Liuzhou Bureau of Commerce, said luosifen companies had continually adjusted and refined their recipes to better suit local tastes and improve product quality, helping drive export growth.
- 启示：local tastes在柳州官员与出口语境间可能含混，应让参照明确，但不可擅定某国。

证据ID：A42-P07-S01, A43-P08-S01, A46-P03-S01, A50-P07-S02

全量第二轮复验：地域、方向、历史传播路线和长城总体分布在R2保持；local tastes来源参照仍有含混，不能擅自限定某国。

复验边界：[{'observation_zh': '总分布不是一条连续路线；出口语境可帮助找参照，但未明市场时不无条件指定国家。南北等源定位疑点与译者责任分开。', 'evidence_sentence_ids': ['A42-P07-S01', 'A43-P04-S01']}]

复验证据：A17-P02-S01, A19-P06-S01, A29-P08-S01, A33-P03-S03, A42-P07-S01, A43-P04-S01

## A06

**事实、传说、引语、观点、预测与个人体验分别保留来源和确定性；别让作者、受访者、传统理论与译者相互代言。**

类型：准确性硬约束 / normative

适用：民俗起源、医学文化说法、商业预测及人物评价。

边界：归属可以由相邻句或整段框架传递，不必每句重复said/believed；无支持时也不能一律加信念框架。源说话范围不明只记待核。首创、绝对安全、健康主张等即使忠实译出，也仍为原说话者意见，非译者或本任务事实背书。

示例（第5篇）：

- 中文：当代中国最广为人知的端午节起源故事就是纪念屈原，相传战国时期，楚国（今湖北省）爱国士大夫屈原于农历五月初五投汨罗江自尽，以身殉国。
- 参考：The most widely known story of Duanwu in contemporary China is that it was started to remember Qu Yuan, a patriotic official from the state of Chu (today’s Hubei province) who committed suicide on the fifth day of the fifth lunar month.
- 原始AI：In China today, the best-known account of its origins is that it commemorates Qu Yuan. According to legend, Qu Yuan, a patriotic scholar-official of the state of Chu (in what is now Hubei Province) during the Warring States period, drowned himself in the Miluo River on the fifth day of the fifth lunar month, sacrificing his life for his country.
- 启示：According to legend明确起源故事的性质；中文已有汨罗江与殉国信息，保留不是无据扩写。

证据ID：A05-P05-S02, A31-P08-C03, A42-P11-S01, A44-P02-S01, A45-P04-S01, A46-P07-S02, A47-P02-S01, A48-P09-S01, A50-P06-S02, A50-P07-S01

全量第二轮复验：传说、专家预测、个人疗愈、食性观点与嵌套评价的归属多数稳定；少数范围含混仍须按局部上下文查。

复验边界：[{'observation_zh': '同段引介足以承接理论或传说时不逐句堆believed/said。耐存说法归同事还是叙者源句有歧义，不能仅据参考强定；忠实保留健康主张不等于验证疗效。', 'evidence_sentence_ids': ['A13-P11-S03', 'A19-P10-S02', 'A27-P05-S03']}]

复验证据：A05-P05-S02, A11-P07-S02, A12-P07-S01, A13-P11-S03, A27-P05-S03, A31-P08-S03, A46-P07-S02, A50-P06-S02, A50-P06-S03

## A07

**专名与制度身份保持可追溯：姓名、媒体、职衔级别、机构隶属、遗产对象/名录/年份分别对应；不以描述性泛称抹掉关键身份。**

类型：准确性硬约束 / normative

适用：正式名称、非遗及组织报道。

边界：无官方证据时允许合理译名或转写并注明未核，不以字面更像中文或参考不同就判错；委员会主任的chair/director须由机构事实判定。中文层级明确时保层级，但自然概述不得被误当无身份。姓名版本冲突按实际输入登记。

示例（第42篇）：

- 中文：柳州品牌好欢螺的市场总监颜晶晶告诉新闻周刊，自2014 年以来，好欢螺的员工数增长了50倍，达到了400 多人。
- 参考：Yan Jingjing, marketing manager for the Liuzhou brand Haohuanluo, told the magazine that since 2014 the number of workers at the company has risen 50-fold to some 400.
- 原始AI：Yan Jingjing, marketing director of Liuzhou brand Haohuanluo, told Newsweek that the company’s workforce had grown fiftyfold since 2014 to more than 400 employees.
- 启示：上文China Newsweek、此处中文简称新闻周刊，应回指the magazine或China Newsweek；Newsweek可能混淆媒体。

证据ID：A04-P04-S01, A42-P12-S01, A46-P12-S02, A47-P05-S01, A49-P05-S02

全量第二轮复验：国家级、两类遗产名录、特定基金和媒体回指在R2可清楚保留。委员会主任译chair未核正式称谓前不能据参考director否定。

复验边界：[{'observation_zh': '正式名不是逐字词表；chair/director须查机构语境或权威名录。人名、书名反向恢复未知原名也不能强求参考唯一。编辑音译注另与人物身份区分。', 'evidence_sentence_ids': ['A26-P06-S01', 'A28-P03-S02', 'A36-P02-S01']}]

复验证据：A04-P04-S01, A11-P01-S01, A19-P08-S01, A19-P10-S02, A22-P02-S02, A26-P06-S01, A35-P12-S01, A40-P04-S01, A42-P12-S01

## A08

**术语和描述按当前语境的类别、形制、功能及概念层次选词，既不无据缩窄，也不抹掉真正区分类别的限定。活泼表达仍须守住气质、外观、祭祀等语义层次；表达粒度以完整命题和读者功能决定。**

类型：准确性硬约束 / normative

适用：器类、植物、书体、哲学、美学、建筑及版本概念。

边界：不是越具体越正确：清单可合理概括，全文背景可支持自然角色称呼，语境已含信息不必逐词明写。形制、物种、历史分类或原文自身概念不稳时先列待核，不凭参考词宣布事实错译；名称字面不自动证明材料或典故所指。

示例（第1篇）：

- 中文：公元前221年，秦始皇统一中国时制作了一块刻有40个汉字的青铜碑，记载了秦始皇统一全国度量衡的诏令。
- 参考：An exhibited bronze tablet carved with 40 characters, which was made in 221 BC when he united China, documented Qinshihuang’s edict to standardize the nation’s weights and measures.
- 原始AI：In 221 BC, when he unified China, a bronze stele bearing 40 Chinese characters was made to record his edict standardizing weights and measures throughout the country.
- 启示：stele从中文青铜碑出发可解释，但较tablet带形制联想；未见实物时不能宣布已证误译或唯一名称。

证据ID：A01-P03-S02, A45-P02-S03, A46-P01-S01, A49-P11-S02, A50-P03-S01

全量第二轮复验：R2气质改look、祭祀泛化和两轮挂轴限定是有中文依据的收窄/泛化候选；术语更细不自动更好，iron production在遗产清单可合理概括冶铁。

复验边界：[{'observation_zh': 'stele、Old English、物种或来源术语不明不能写成已证错译；清单iron production、全文food writer及语境可恢复slice均可成立，不强迫最细词或逐字形态。', 'evidence_sentence_ids': ['A01-P03-S02', 'A06-P01-S02', 'A26-P04-S01', 'A33-P01-S01', 'A50-P02-S02']}]

复验证据：A01-P03-S02, A02-P02-S02, A05-P07-S02, A06-P01-S02, A16-P07-S02, A25-P04-S01, A26-P04-S01, A33-P01-S01, A38-P15-S01

## A09

**技术步骤按触发条件—操作—材料/工具—动力或结果逐项对应；保留顺序、同时动作、次数、方向及不可做的边界。**

类型：准确性硬约束 / normative

适用：制茶、雕版、捕鱼、修复与工艺说明。

边界：允许拆合、语态转换及明确条件的自然表达；条件与可选性须按原文，不因动名词形式硬判必做。原步骤疑点另列，不能用外部工艺知识偷偷补正。修复的禁止和最小干预边界不压成泛泛修好。

示例（第40篇）：

- 中文：鱼都上网之后，再由蒙古马牵动绞盘把网拉出水面。
- 参考：Once it fills up with fish, the net is hauled out of the water using a capstan turned by Mongolian horses.
- 原始AI：Once the fish are in the net, Mongolian horses turn a winch to haul it out of the water.
- 启示：马、绞盘与网须构成清楚动力链；capstan/winch的具体程度未核，不仅凭参考判错。

证据ID：A40-P03-S02, A46-P11-S01, A48-P05-S02, A50-P02-S02, A50-P08-S03

全量第二轮复验：加水同时击打、纸张朝向与两刷方向、可逆修复、36簿归档、手指与牌型等R2保持，适合作为实际流程核对。

复验边界：[{'observation_zh': '换语态、拆合或动名词条件句不自动改成必做步骤；操作含混时不以外部常识暗补。', 'evidence_sentence_ids': ['A22-P08-S01']}]

复验证据：A20-P03-S02, A20-P04-S03, A22-P07-S02, A22-P08-S01, A22-P09-S01, A25-P08-S01, A25-P09-S04, A46-P11-S01, A48-P05-S02, A48-P06-S01

## A10

**核对修饰、并列和代词的作用域；原作/复制品、比例用途、多个同姓或同性人物、画中/现实、戏中/现实不可串位。**

类型：准确性硬约束 / normative

适用：展览清单、多人叙事及图像/表演描述。

边界：以全文能否稳定恢复为准；必要才重复姓名或对象，不能将每个代词都视为风险。两人同句的he/其需查动作，但后文已明确时只记可读性。源范围未明不借参考强定。

示例（第35篇）：

- 中文：陈丹青在（2021年）5月11日展览开幕式当天并没有现身，但是此次展览的策展人邵武旗曾在几天前邀请陈丹青来看看，他还在墙上展出的作品下面写了一些简短的批注。
- 参考：Chen didn’t show up at the exhibition opening on May 11, but Tai Wuqi, the exhibition curator, invited him to drop by days earlier. Chen wrote brief comments on the wall, below some of the works on show.
- 原始AI：Chen Danqing did not attend the exhibition’s opening on May 11, 2021. A few days earlier, however, its curator, Shao Wuqi, had invited Chen to visit, and he wrote a few brief comments beneath the works displayed on the walls.
- 启示：and he在两名男性间稍含混，可重用Chen；Shao/Tai另属输入及版本问题。

证据ID：A35-P12-C01, A47-P06-S01, A49-P13-S01, A50-P08-S01

全量第二轮复验：R2明确姓名可减代词含混；新its aesthetics的所属歧义提醒并列范围仍需复查。原件/复制品、画面/现实、人物角色和感官部位大多稳定。

复验边界：[{'observation_zh': '有上下文承接的代词、后置身份和名词泛称可以成立；仅有潜在字典多义或单复数差别不足以证明实际换人或改范围。', 'evidence_sentence_ids': ['A28-P03-S01', 'A47-P06-S02']}]

复验证据：A08-P01-S02, A10-P11-S04, A14-P04-S03, A16-P03-S01, A23-P09-S01, A28-P01-S01, A32-P01-S01, A35-P12-S01, A50-P08-S01

## S01

**先定全文主导体裁，再按局部功能换挡：新闻交代事件，人物交代实践，解释文定义概念，旅行呈现地点细节，随笔保个人声音，评论保论证，引文保出处。**

类型：原文风格选择 / conditional_style

适用：新文化文本整体写作；一文可有多种局部功能。

边界：不为像样本把第三人称改成I，把文化介绍改成新事件，或把所有正文写成抒情。

示例（第2篇）：

- 中文：我养成了一个怪癖。
- 参考：I’ve developed an odd habit.
- 原始AI：I have developed a peculiar habit.
- 启示：个人怪癖导语适合随笔；不能作为所有文化新闻开头。

证据ID：A02-P01-S01, A45-P01-S04, A48-P01-S01, A50-P01-S01

全量第二轮复验：R2新闻、人物技艺、旅行感官、第一人称和评论均可按各自声音表达；同一套指令没有使全部文本变同一种腔调，也不保证所有具体句更好。

复验边界：[{'observation_zh': '体裁分流是写作选择，不是对所有文本强加相同开头、短句比例或修辞；个别搭配R2较弱并不否定准确性或证明全局改善。', 'evidence_sentence_ids': ['A50-P03-S02']}]

复验证据：A02-P01-S02, A16-P01-S01, A31-P01-S02, A41-P03-S01, A45-P01-S04, A47-P01-S01, A48-P04-S02, A50-P03-S02

## S02

**事件型导语先站稳主体—新闻动作—时间，把机构、名录与背景安置在从句或后句；受事是报道中心时可用被动。**

类型：原文风格选择 / conditional_style

适用：入选、展出、发布等原文确有的新事件。

边界：中文没有事件就不造事件；不添recently、prestigious、首次；历史消息不得因标题现在时冒充当前消息。

示例（第26篇）：

- 中文：周日（2021年5月16日），在福建福州举行的世界遗产委员会第44届会议上，“泉州：宋元中国的世界海洋商贸中心”成功列入联合国教科文组织《世界遗产名录》。
- 参考："Quanzhou: Emporium of the World in Song-Yuan China" was inscribed onto the UNESCO World Heritage List on Sunday during the 44th Session of the World Heritage Committee, which is hosted in Fuzhou, Fujian province.
- 原始AI：On Sunday (May 16, 2021), ‘Quanzhou: Emporium of the World in Song–Yuan China’ was inscribed on the UNESCO World Heritage List at the 44th session of the World Heritage Committee, held in Fuzhou, Fujian province.
- 启示：was inscribed将入选事件留在主句，会议与地点为附属信息；中文日期另须源文核实，风格不等于事实背书。

证据ID：A26-P01-C01, A49-P03-S01

全量第二轮复验：主体、事件、时间和正式名录在事件型文本中保持；可用主动态或被动态，主句布局与背景分层可多种实现。

复验边界：[{'observation_zh': '中文没有新闻事件或未给时效不能补造；忠实译出日期也不等于历史日期已经核实。', 'evidence_sentence_ids': ['A26-P01-S01']}]

复验证据：A11-P01-S01, A26-P01-S01, A49-P03-S01

## S03

**原文已有画面或操作时，可先给具体动作和可见对象，随后迅速点明人物、地点、作品或报道对象，使场景能准确回指。**

类型：原文风格选择 / conditional_style

适用：人物工艺、历史艺术、旅行及饮食专题。

边界：不补雾、气味、表情或心理，画内景象须落到作品载体。编辑性的音译/暂译标记可移独立评注，不让流程说明打断人物场景；原文实际讨论转写现象时不可一概删去。

示例（第16篇）：

- 中文：宏伟的古代皇宫四周云雾笼罩，香火弥漫于宫殿长廊，消散于城墙之外，这壮观精致的画面是唐代（618-907年）一处墓室壁画的组成部分，其主人为懿德太子，即唐高宗李治和皇太后武则天的孙子。
- 参考：Clouds and mist shroud the magnificent ancient buildings of an imperial palace, with incense permeating the corridors before wafting beyond the city walls. This magnificently detailed scene forms part of a mural discovered at the Tomb of Prince Yide, the grandson of Emperor Li Zhi and Empress Wu Zetian during the Tang Dynasty (618-907).
- 原始AI：Clouds and mist envelop a magnificent ancient imperial palace. Incense smoke fills its corridors and disperses beyond the city walls. This spectacular, exquisitely rendered scene forms part of a mural in a Tang Dynasty (618–907) tomb belonging to Crown Prince Yide, the grandson of Emperor Gaozong, Li Zhi, and Empress Dowager Wu Zetian.
- 启示：先写云雾香火，再用scene forms part of a mural定位；学布局，不借场景增添中文没有的感官事实。

证据ID：A16-P01-S01, A47-P01-S01, A48-P05-S03, A50-P02-S01

全量第二轮复验：具体墓画、花径、游客动作及上菜场景在R2均有中文载体；32音译过程从句重复混入旅游正文，说明正文与编辑注边界应一起检查。

复验边界：[{'observation_zh': '音译是原文已有编辑说明，不是译者编造人物事实；移入评注比当生平从句自然。若正文主题本来讨论音译，则应保留其内容功能。', 'evidence_sentence_ids': ['A19-P04-S01', 'A32-P04-S01']}]

复验证据：A16-P01-S01, A28-P01-S01, A32-P04-S01, A34-P01-S03, A47-P01-S01, A50-P02-S01

## S04

**人物线可用早年动作—年龄/年份转折—当前身份组织，具体实践和选择承担评价，身份说明服务人物主线。**

类型：原文风格选择 / conditional_style

适用：传承人、艺术家与人物特写。

边界：只有头衔时不造童年；“从事”不可一律升为献身，普通从业者不自动写master/guardian。

示例（第4篇）：

- 中文：方继凡第一次在春天跟着父亲爬山采摘茶叶时，他只有6岁。
- 参考：When Fang Jifan first followed his father to climb and pick the tea leaves in spring, he was only 6.
- 原始AI：Fang Jifan was just 6 when he first followed his father up the mountain to pick tea leaves in spring.
- 启示：When引童年采茶，后句Now, 67转至如今；年龄、代际均来自中文。

证据ID：A04-P02-S01, A04-P02-S02, A41-P03-S01, A46-P04-S01, A46-P05-S01

全量第二轮复验：年龄、代际、职业和求学历程在R2保持，人物选择与实践可承载评价；这是组织线索，不要求所有人物都写成长传记。

复验边界：[{'observation_zh': '履历背景与官方身份都从中文取得，不能根据传承人头衔虚构童年，也不能为了故事强化献身或大师地位。', 'evidence_sentence_ids': ['A04-P04-S01']}]

复验证据：A04-P02-S01, A04-P02-S02, A22-P12-S03, A33-P02-S03, A33-P03-S01, A41-P03-S01

## S05

**让主要动作或判断留在主句，姓名身份、地理定位、年代、类别等降为简短同位语或从句；分词结构必须附着正确主语。**

类型：原文风格选择 / conditional_style

适用：信息密集的报道和说明段。

边界：主次不明时不硬合；行政链和历史背景过长就移到邻句，不追求参考字数。

示例（第10篇）：

- 中文：这是一本百科全书，受明永乐大帝之命编纂，成书于1408年。
- 参考：Little remains of the original edition of Yongle Dadian, an encyclopedia completed in 1408 after being commissioned by Emperor Yongle during the Ming Dynasty (1368-1644).
- 原始AI：Commissioned by the Yongle Emperor of the Ming dynasty, the encyclopedia was completed in 1408.
- 启示：1408年成书的百科全书身份可作同位语；核心判断“所剩无几”仍醒目，参考额外朝代年限不必补给中文。

证据ID：A10-P01-S02, A45-P02-S01, A46-P02-S01, A49-P04-S01

全量第二轮复验：同位语、背景后置、拆句在R2能保主线；后蜀句较长前置链仍负载重，说明原则是可读性检查而非保证消除长链。

复验边界：[{'observation_zh': '背景可在后句恢复；不把每个身份都挤进主语，亦不因一句较长直接判翻译错误。', 'evidence_sentence_ids': ['A01-P08-S01', 'A28-P03-S01']}]

复验证据：A01-P08-S01, A16-P05-S02, A18-P08-S01, A28-P02-S01, A35-P12-S01

## S06

**按语义负载拆合句：背景、动作、解释、评价可分层；短句承担反应或转折，中长句承载关联，不设固定句长比例。**

类型：原文风格选择 / conditional_style

适用：新闻背景、旅行长句及有声音的随笔。

边界：拆合须保逻辑、时空、回指和范围，不设固定句数/长度。文学引文可使用有意片语，承接清楚的随笔片段也非一概语病；说明文举证等功能仍需完整主句。长引文的平行结构可优于强切短句。

示例（第43篇）：

- 中文：基于其各朝代的修建历史，内蒙古自治区的长城分为12 类，其中明长城最为著名，从河北省进入内蒙古兴和县，向西蜿蜒860 余公里，途径乌兰察布市、呼和浩特市、鄂尔多斯市、乌海市以及阿拉善盟。
- 参考：Based on the lengthy time frame, the Great Wall in the autonomous region is divided into 12 types. The most well-known section was built during the Ming Dynasty. It enters Inner Mongolia’s Xinghe county from Hebei province and winds its way westward for over 860 km, across cities of Ulaanqab, Hohhot, Ordos and Wuhai, and Alshaa League.
- 原始AI：Based on their construction history under different dynasties, the Great Wall sections in the Inner Mongolia Autonomous Region fall into 12 categories. The best known is the Ming Great Wall, which enters Inner Mongolia’s Xinghe County from Hebei Province and winds westward for more than 860 kilometers, passing through Ulanqab, Hohhot, Ordos and Wuhai, as well as Alxa League.
- 启示：分类、典型个案、路线三层可以两句或三句完成；完整方向与地名比句数接近更重要。

证据ID：A43-P08-S01, A45-P03-S03, A48-P02-S02, A50-P01-S02

全量第二轮复验：R2复杂动机拆为多句与四季长引文平行均成立；一句中文可多句英文，多句中文可一句英文，不能按句长相似评分。

复验边界：[{'observation_zh': '文学诗行可有意片语，随笔承接片段也可成立；说明文则要警惕非有意的主谓缺口。不能为缩短引文删除意象或设短句配额。', 'evidence_sentence_ids': ['A06-P02-S04', 'A37-P10-S01', 'A48-P09-S02']}]

复验证据：A03-P09-S02, A06-P02-S04, A18-P06-S01, A33-P06-S01, A33-P06-S02, A37-P10-S01, A41-P03-S01

## S07

**让符合事实的动词与宾语结对，用具体行为代替空泛价值堆叠；逐句检查搭配、可数性、介词与修饰归属。**

类型：原文风格选择 / conditional_style

适用：报道、艺术评述及感官随笔的英文起草。

边界：具体动词服从行为与语境，不建立高级词替换表。可懂但不惯用、无效叠加和语义错误分级说明，不为展示修改夸大严重度。名词化与动词化都可自然。

示例（第22篇）：

- 中文：陈义时来自江苏省扬州市，他几乎把一生都献给了雕版印刷，这门古老的艺术数百年来一直承载着汉字的魅力。
- 参考：Chen Yishi, of Yangzhou, Jiangsu province, has devoted most of his life to woodblock printing, an ancient art that has embodied the charm of Chinese characters for hundreds of years.
- 原始AI：Chen Yishi, from Yangzhou in Jiangsu Province, has devoted almost his entire life to woodblock printing, an ancient art that has conveyed the beauty of Chinese characters for centuries.
- 启示：devoted most of his life to woodblock printing对应中文几乎一生，具体职业动作支撑传承主题。

证据ID：A22-P01-C01, A45-P05-S01, A46-P08-S02, A46-P10-S03, A49-P04-S01

全量第二轮复验：R2存在更贴中文的搭配，也有flourished increasingly、important main artery及ingenuity with flavor等轻度自然度退步。准确性与自然度须分开核查，不能说新规则保证每处改善。

复验边界：[{'observation_zh': '可懂而稍生硬或轻度赘词是文体建议，不是语法硬错或新事实。不要把某个动词/介词设为唯一答案。', 'evidence_sentence_ids': ['A23-P05-S01', 'A29-P01-S02', 'A50-P03-S02']}]

复验证据：A04-P06-S01, A23-P05-S01, A29-P01-S02, A31-P03-S01, A37-P08-S02, A46-P10-S03, A50-P03-S02

## S08

**文化词首现先判断是否需要通行英文、拼音或汉字，再给理解当前句子的最短类别/功能解释，后文稳定简称；定义可接用途和实例。**

类型：原文风格选择 / conditional_style

适用：陌生食物、建筑、书体及礼俗概念。

边界：通行英文足够时不强保拼音或逐字释义，受众可懂时未加文化注不自动算漏译。助读解释与原句事实分清，严格任务可删非源扩充；不把类别词声称为无损文化等值。

示例（第19篇）：

- 中文：这些或方或圆的建筑叫做土楼（土做的建筑），大部分都错落在稻田、茶田和烟草田间，有些土楼最多能容纳800人。
- 参考：Known as tulou, or earthen buildings, those circular and rectangular buildings are mostly set among rice, tea and tobacco fields and some can house up to 800 people.
- 原始AI：These buildings, some square and others round, are called tulou, or earthen buildings. Most are scattered among rice paddies, tea plantations and tobacco fields, and some can house as many as 800 people.
- 启示：tulou, or earthen buildings提供类别；圆方、田地和容纳范围继续按中文保留。

证据ID：A19-P02-S01, A05-P01-S02, A44-P01-S02, A46-P02-S02, A48-P06-S01, A50-P08-S01

全量第二轮复验：R2最短类别解释与本地名称能帮助识别；有些文化词直接通行英文也足够，少一处注释不自动等于漏译。

复验边界：[{'observation_zh': 'banner等是否解释按读者和任务决定；首现不强制拼音或百科，原文已有解释与助读扩充分别登记。未核色名括译可能是字面助读而非词源断言。', 'evidence_sentence_ids': ['A08-P07-S02', 'A43-P06-S01']}]

复验证据：A03-P01-S01, A18-P08-S01, A24-P01-S01, A27-P02-S01, A34-P05-S01, A43-P06-S01

## S09

**中文有类比时先写共同点，再紧跟材料、用途或机制的关键差异；用读者熟悉对象搭桥，同时保持两者名称与类别。**

类型：原文风格选择 / conditional_style

适用：文化工艺、食物及建筑解释。

边界：不凭空发明“东方咖啡/中国披萨”；similar不改成identical，比较不能吞掉文化区别。

示例（第20篇）：

- 中文：“这类似于咖啡上的奶盖，只不过它是茶而不是牛奶做的。”
- 参考："It is similar to the foam on top of a cup of coffee, except that it is made of tea rather than milk."
- 原始AI：“It’s similar to the foam topping on coffee, except that it’s made from tea rather than milk.”
- 启示：咖啡泡沫帮助理解茶沫，except ... tea rather than milk保住关键材料差别。

证据ID：A20-P02-C03, A46-P08-S01, A47-P08-S01

全量第二轮复验：点茶材料差别、石窟与建筑比较和园林如画的类比在R2保持；共同关系与差异比命中参考名词更重要。

复验边界：[{'observation_zh': '类比须让读者知道比的是何种关系，不把体验相似误写为景观同一；无中文依据不新造类比。', 'evidence_sentence_ids': ['A17-P11-S02']}]

复验证据：A20-P02-S03, A29-P06-S02, A29-P06-S03, A47-P08-S01, A47-P08-S02

## S10

**名称的声音或字义参与论述时，把实体义、读音/字形关系与抽象义解释到足够理解；字面释义、文化所指和词源结论分开。**

类型：原文风格选择 / conditional_style

适用：同音双关、汉字形义、文化色名及顾名思义。

边界：名称字义影响句意时，纯拼音加顾名思义不够，须给足最短解释；问题数组不能替代读者理解。其余名字不必逐字注释。字面助读不等于词源声称，未核所指需保留待核而非确定错误。

示例（第41篇）：

- 中文：在汉语中，竹节的“节”音同另一个表示忠诚和正直的词。
- 参考：In Chinese, a bamboo node, or jie, has the same pronunciation as another Chinese word denoting loyalty and rectitude.
- 原始AI：In Chinese, the word jie, meaning a joint in a bamboo stem, sounds the same as another word denoting loyalty and integrity.
- 启示：node/joint—jie—loyalty/integrity双端加同音关系，读者才能理解竹与人格的联系。

证据ID：A41-P05-S01, A08-P07-S02, A06-P05-S04, A46-P04-S01, A48-P02-S02

全量第二轮复验：字形双义、声音双关和四字水印可简短解释；Hexi仅音译却说顾名思义在两轮仍不足以让普通英文读者理解，问题表不能代替正文所需的字义桥梁。

复验边界：[{'observation_zh': '只有字义本身参与论述才给最短桥梁；不要求所有名字解释。色名括译未声称词源，真实文化所指待核，不能将全部括译说成编造。', 'evidence_sentence_ids': ['A08-P07-S02', 'A29-P01-S02']}]

复验证据：A06-P05-S04, A08-P06-S02, A20-P04-S01, A29-P01-S02, A31-P09-S02, A46-P08-S03

## S11

**感官描写按对象和部位组合颜色、形态、质地、气味与味觉，保留具体细节和情绪联系，少靠赞美形容词堆叠。**

类型：原文风格选择 / conditional_style

适用：饮食、风景与绘画评述。

边界：“美味”不能推出crispy/buttery；内里柔软不能跟随参考挂到flavor；近似色名不是唯一固定色值。

示例（第27篇）：

- 中文：馕饼外皮酥脆、气孔丰富，内心柔软，似有黄油的醇香。
- 参考：When I first learned I would travel to Xinjiang for work, my thoughts turned to the region’s signature flatbread — nang — which had captivated me at first bite, with its crispy, perforated crust and soft, buttery flavor.
- 原始AI：The bread has a crisp, airy crust and a soft interior, with a rich, almost buttery aroma.
- 启示：外皮酥脆、气孔与内里柔软、黄油醇香分别对应；参考soft, buttery flavor的修饰归属不宜机械复制。

证据ID：A27-P02-C02, A47-P01-S01, A50-P01-S02, A50-P03-S02, A50-P08-S01

全量第二轮复验：R2馕的外内质感、园林感官、四季意象与烤鸭皮肉归属保持；可用细节表现吸引力，不仿参考修饰错挂。

复验边界：[{'observation_zh': '感官词随对象而变，无精确色值不设唯一色词；抽象匠心的搭配可懂但稍硬，不当作事实错误或必改词表。', 'evidence_sentence_ids': ['A37-P10-S01', 'A50-P03-S02']}]

复验证据：A27-P02-S02, A31-P06-S02, A37-P10-S01, A47-P01-S01, A50-P01-S02, A50-P08-S01

## S12

**先判断段落或分句间真实的补充、时间、让步、因果、手段及视角关系，再选连接方式；共同指称可用关键词回指。连接词不得把普通背景改成障碍、把并列愿望改成实现手段。**

类型：原文风格选择 / conditional_style

适用：古今、地域、市场变化、结果解释及段落过桥。

边界：仅补充不一律转折，既有时间也不自动添加让步。衔接具体化可能只是低度候选，按中文与上下文判断；原文/参考关系不同先登记源差，不自行造传统现代冲突或因果。

示例（第7篇）：

- 中文：因此，在2020年初搬到北京后，我便立刻抓住一切机会探索这座城市，同时作为一名摄影迷，过去两年我用镜头记录了我寻觅到的一切，包括我身边的人和我去过的地方。
- 参考：So, when I finally made the move here in early 2020, I jumped at the opportunity to explore as much as I could, and as a keen photographer, I have spent the last two years recording everything I discovered, the people and the places, through my lens.
- 原始AI：So when I moved to Beijing in early 2020, I immediately seized every opportunity to explore it. As a photography enthusiast, I have spent the past two years recording everything I have discovered through my lens, including the people around me and the places I have visited.
- 启示：So接作者移居后的行动因果，时间框架定位2020与过去两年，不能换成空泛转折。

证据ID：A07-P04-S02, A45-P01-S04, A46-P03-S03, A48-P09-S03, A49-P10-S02, A50-P06-S01

全量第二轮复验：R2新even though把年代变让步、through把口号愿望具体成手段，是衔接词改变命题关系的轻度候选；其余古今、需求与回应、收束转场可自然异构。

复验边界：[{'observation_zh': '连接词不是装饰性英文感。原文自己关系不等于参考时保中文；源句含混则候选限定，不能为学习参考强行修复。', 'evidence_sentence_ids': ['A08-P06-S02', 'A25-P01-S01', 'A41-P07-S01']}]

复验证据：A08-P06-S02, A25-P01-S01, A41-P07-S01, A48-P09-S03, A49-P10-S02, A50-P06-S01

## S13

**第一人称体验保留I/my的自我限定；已有感官触发时可由当下物件转入回忆，再顺经历或认知转变前进。**

类型：原文风格选择 / conditional_style

适用：个人茶饮、食物、城市及旅行随笔。

边界：不向第三人称中文添I或过去经历；个体偏好和健康自述不升级为全体判断，缩写和口语量随文体选择。

示例（第39篇）：

- 中文：其中最能唤醒感官的莫过于打开办公桌抽屉里的钴蓝色小罐，吸一口气，享受西湖龙井第一缕茶香的那个瞬间。
- 参考：Among the rituals I observe every morning when I arrive bleary-eyed to work, nothing perks up my senses more than the moment I open the little cobalt blue canister in my desk drawer and take that first whiff of West Lake Longjing, or "dragon well" tea leaves.
- 原始AI：Nothing awakens my senses quite like opening the little cobalt-blue tin in my desk drawer, breathing in, and savoring that first hint of West Lake Longjing tea.
- 启示：钴蓝罐与第一缕茶香是原有感官锚点；可组织记忆路径，但不得补造访问或情绪。

证据ID：A39-P01-S02, A48-P04-S02, A48-P08-S02

全量第二轮复验：第一人称记忆、个人好恶、疗愈自述与牌局范围在R2保持；once在个人回忆自然承载曾经，不因参考现在完成时而要求改变。

复验边界：[{'observation_zh': '个人健康或习俗观察不变群体事实；语言自然的多义需在上下文判断，不能词典式制造次数风险。', 'evidence_sentence_ids': ['A39-P08-S01', 'A48-P08-S02']}]

复验证据：A21-P06-S02, A31-P01-S02, A31-P08-S03, A32-P08-S04, A39-P08-S01, A48-P04-S02, A48-P08-S02

## S14

**已有幽默时保住铺垫—揭示的顺序、重复层级、自嘲或反问声音；可用短句、插语和延后落点实现，不强求复原同一英语梗。**

类型：原文风格选择 / conditional_style

适用：轻松随笔、生活专栏与有明确笑点的旅行叙事。

边界：不为梗改尺寸、份量、关系与事实；poser等检查褒贬，不让轻调侃加重贬损；严肃报道不硬加俚语。

示例（第2篇）：

- 中文：我常常在北京历史悠久的胡同里漫步闲逛，拍一些永远也不会打印出来的照片：奇怪的建筑、传统的中国门，石狮子雕像、隐秘的潮流咖啡馆，以及，人们给猫拍照的照片。
- 参考：Wandering, as I often do, along one of many of Beijing’s historical hutong, I snap photos that I’ll never print out. I take photos of strange architectural choices, traditional doors, statues of lions, hidden hipster cafes and, yes, photos of people taking photos of cats.
- 原始AI：I often wander through Beijing’s historic hutongs, taking photographs I will never print: unusual buildings, traditional Chinese doors, stone lion statues, tucked-away trendy cafés—and people taking photographs of cats.
- 启示：清单最后的“给拍猫的人拍照”形成递归包袱；不必复制and, yes，也不能为避重复抹掉层级。

证据ID：A02-P01-S02, A02-P05-S04, A31-P02-C03, A48-P05-S03, A48-P07-S01, A48-P09-S03

全量第二轮复验：拍猫递归、食物担忧到揭晓、牌局自嘲与结尾回转在R2可保持；短句、插语、重复、反问都只是实现方式。

复验边界：[{'observation_zh': '不要求复原未进入中文的原英语梗或罕见词；口语活泼仍不能把气质缩成外观，语气褒贬须核。', 'evidence_sentence_ids': ['A02-P02-S02', 'A17-P16-S01']}]

复验证据：A02-P01-S02, A02-P07-S03, A27-P07-S01, A27-P09-S01, A48-P05-S03, A48-P09-S03

## S15

**文学引文先保意象、情绪、逻辑和出处，再考虑节奏；引文与现代报道说明换挡，不能用押韵牺牲中文事实。**

类型：原文风格选择 / conditional_style

适用：古诗、经典回译、题词及传说引述。

边界：不同韵脚不是错误；诗行可有意省略句法，长引文可保平行节奏。所给中文若是译述，先忠实其意象，是否援引已知原作需任务与来源支持；既有译名/诗题另作核名。

示例（第6篇）：

- 中文：对比一下《诗经》中的“月出皎兮，佼人僚兮。
- 参考：Compare the line "The moon shines bright; my love’s snow-white.
- 原始AI：Compare these lines from the Book of Songs—‘The moon rises bright; the lovely one is radiant.
- 启示：参考snow-white为韵脚具体化，中文未明说肤色；AI rises bright/radiant保意象，不能因未命中韵脚判错。

证据ID：A06-P02-S03, A09-P01-S01, A41-P04-S03, A47-P05-S02

全量第二轮复验：诗行、诗性解释、四季长引文和文学回译在R2有多种合理实现；中文改述意象不能因熟悉原诗就被替换。

复验边界：[{'observation_zh': '有意诗行片语可成立；不把现代说明主谓要求机械套给诗。既有译本/题名需核，未知时明示本次回译，不能称权威原句。', 'evidence_sentence_ids': ['A06-P02-S04', 'A30-P05-S02']}]

复验证据：A06-P02-S03, A06-P02-S04, A09-P01-S02, A30-P05-S01, A30-P05-S02, A37-P10-S01

## S16

**评论与解释文先保论点及限定，再安排例证、对照和让步；看似矛盾的视角可并置，用具体理由展开，而非削成单一赞颂。原文确有提问时，可先提出来源或用途演变问题，再由后文具体对象与证据回答，结尾回收。**

类型：原文风格选择 / conditional_style

适用：文化评论、生态反讽、伦理抉择及社会礼俗。

边界：中文未含争议不自造争议；反问和宏大评价须有依据。参考立场较强或较弱均不自动覆盖中文。

示例（第41篇）：

- 中文：这一决定既是自愿的，又是不自愿的：自愿是因为郑板桥公开违抗上级，无异于自断官路；不自愿是因为郑板桥人生中的前43 年一直致力于参加科举考试，得以入朝为官，但当时他别无选择：要是同意上级的意见，他就得在大饥荒时关上县里的粮仓，不让挨饿的村民进入。
- 参考：The decision was voluntarily and involuntarily taken: voluntarily because Zheng had helped to seal his own fate as a court official by openly disobeying his superior; involuntarily because Zheng, who had spent the first 43 years of his life trying to pass the examinations needed to enter imperial officialdom, was left with no choice — to concur with his superior would mean to close the county granary to starving villagers at a time of great famine.
- 原始AI：The decision was both voluntary and involuntary. Voluntary, because by openly defying his superiors, Zheng effectively cut short his own official career; involuntary, because he had spent the first forty-three years of his life working toward the imperial examinations that would allow him to enter government service. Yet he had no choice at the time: agreeing with his superiors would have meant closing the county granaries during a devastating famine and turning away starving villagers.
- 启示：自愿又不自愿由两组because与不忍饥民代价解释；不以“矛盾”删去任一动机。

证据ID：A41-P03-S01, A45-P01-S04, A45-P03-S01, A45-P05-S01, A49-P01-S03, A49-P02-S01, A49-P13-S02

全量第二轮复验：复杂人物动机、矛盾态度、学术材料限度及问题—展览—结尾回答的逻辑在R2保持；不需削成单一赞颂。

复验边界：[{'observation_zh': '复杂度要来自原文，不能为评论腔调新造争论或证据；提问也须由后文实际内容回答。', 'evidence_sentence_ids': ['A45-P03-S01']}]

复验证据：A29-P07-S01, A30-P03-S01, A33-P05-S03, A34-P05-S03, A41-P03-S01, A45-P01-S04, A45-P03-S01, A49-P01-S03, A49-P13-S02

## S17

**标题最后回扣正文和真实中文篇名，按用途选主体＋事件、主题短语、核心动作意象或有语义双端的双关；个人判断保my，问句保问题。**

类型：原文风格选择 / conditional_style

适用：已有独立标题任务、新闻标题及随笔标题。

边界：课程问句不是英文标题；旧盲译没收到的新篇名不记漏译。双关无条件则清楚表达，不预测原编辑选词，不增人物关系或时效。

示例（第2篇）：

- 中文：我常常在北京历史悠久的胡同里漫步闲逛，拍一些永远也不会打印出来的照片：奇怪的建筑、传统的中国门，石狮子雕像、隐秘的潮流咖啡馆，以及，人们给猫拍照的照片。
- 参考：Wandering, as I often do, along one of many of Beijing’s historical hutong, I snap photos that I’ll never print out. I take photos of strange architectural choices, traditional doors, statues of lions, hidden hipster cafes and, yes, photos of people taking photos of cats.
- 原始AI：I often wander through Beijing’s historic hutongs, taking photographs I will never print: unusual buildings, traditional Chinese doors, stone lion statues, tucked-away trendy cafés—and people taking photographs of cats.
- 启示：猫主题与轻松递归笑点支持猫题材双关；这是生成条件而非要求命中Purrfect。

证据ID：A02-P01-S02, A48-P01-S01, A49-P01-S03, A50-P01-S01

全量第二轮复验：正文复验支持标题必须回扣对象、事件、个人范围和语气的条件；正式标题补充尚未全量收齐，本阶段不声称完成标题规则复验。

复验边界：[{'observation_zh': '首轮未收到的新标题不能记作R1/R2正文遗漏；未传入中文的标题双关无法仅靠通用风格恢复。待补充全量完成后再核标题实证，不在此阶段作改善结论。', 'evidence_sentence_ids': ['A17-P16-S01']}]

复验证据：A17-P16-S01, A48-P01-S01, A49-P01-S03, A50-P01-S01

## E01

**比较必须先锁定实际中文输入，再按意思对齐AI与参考；OCR/校对、中文与参考本来不等值、版本新增及译者差异分账。**

类型：评估与来源边界 / methodological

适用：双语教材、OCR与多版本PDF的逐句评估。

边界：中文有而参考没有仍应译；参考有而中文无不记AI漏译；源文是否真实与翻译忠实分开核验。35邵/邰/新PDF字形按版本登记。 同一PDF也可能中英本来不等值，文件哈希一致不替代语义对齐。

示例（第35篇）：

- 中文：陈丹青在（2021年）5月11日展览开幕式当天并没有现身，但是此次展览的策展人邵武旗曾在几天前邀请陈丹青来看看，他还在墙上展出的作品下面写了一些简短的批注。
- 参考：Chen didn’t show up at the exhibition opening on May 11, but Tai Wuqi, the exhibition curator, invited him to drop by days earlier. Chen wrote brief comments on the wall, below some of the works on show.
- 原始AI：Chen Danqing did not attend the exhibition’s opening on May 11, 2021. A few days earlier, however, its curator, Shao Wuqi, had invited Chen to visit, and he wrote a few brief comments beneath the works displayed on the walls.
- 启示：冻结中文为邵，AI Shao因此有输入依据；扫描邰、参考Tai及新PDF可能另有字形，不能单责AI。

证据ID：A35-P12-C01, A45-P02-S03, A46-P01-S02, A46-P09-S02, A49-P05-S02, A50-P06-S03

全量第二轮复验：两轮都需按冻结中文判断；源姓名/年代/标题新增、角色与统计范围的不等值不可倒灌。05和15首轮句级引用过宽另列真实单句勘误，冻结文本不改。

复验边界：[{'observation_zh': '源文忠实与源事实正确分离；引用范围勘误属于评估修正，不可算译者错误。新旧版本逐项登记，不能为匹配参考反改原输入。', 'evidence_sentence_ids': ['A05-P05-S01', 'A15-P07-S01', 'A35-P12-S01']}]

复验证据：A05-P05-S01, A15-P07-S01, A26-P04-S01, A35-P12-S01, A38-P05-S01, A44-P09-S03, A45-P02-S03, A46-P02-S02, A50-P06-S03

## E02

**将差异分成合理变体、可商榷、明确问题和待核；以中文完整命题、语境及实际影响判定，不以参考词序、句数、词形或更具体译法设唯一答案。先检验上下文能否恢复，再判断真实增删或偏移。**

类型：评估与来源边界 / methodological

适用：所有对照与风格建议。

边界：词典多义、时态视角、语境支持的泛称或单复数差异本身不是错误证据。合理数学等值转换、职衔通行译法和清单概括须允许；明确角色、否定、范围改变仍须纠正，但候选风险不能声称已证。 相似度须分词面、语义与文体；词面未达目标不自动是错误，完整命题未变的合理异译不要求消除。

示例（第1篇）：

- 中文：展览中，西周时期（约公元前11世纪至公元前771年）的墙盘上刻有284个字的铭文，不仅展现了高超的工艺水平，也是重要的文献资料。
- 参考：In the exhibition, Qiang Basin from the Western Zhou Dynasty (c. 11th century to 771 BC) with a 284-character inscription not only demonstrates high-level craftsmanship, but also remains crucial documentation.
- 原始AI：On display is the Qiang Pan, a bronze basin from the Western Zhou period (circa the 11th century–771 BC), bearing an inscription of 284 characters. It is both a testament to superb craftsmanship and an important historical document.
- 启示：两句AI与一句参考都保留展品、284字和双重价值，拆句不是错误；选择可以基于阅读节奏。

证据ID：A01-P01-S02, A45-P02-S02, A46-P12-S01, A47-P06-S02, A49-P07-S01, A50-P03-S01

全量第二轮复验：Root复核纠正once、过去时/过去完成时、倍数换算、chair及iron production等过度风险判断。完整命题未变的同义异构或语境支持的概括无须消除。

复验边界：[{'observation_zh': '语义可能性不是已发生错误；更细或更字面不是唯一正确。候选、待核、低度自然度与已证语义变化分级，不把所有标签算问题数量。', 'evidence_sentence_ids': ['A26-P04-S01', 'A26-P06-S01', 'A39-P08-S01', 'A42-P03-S01']}]

复验证据：A10-P03-S01, A25-P02-S03, A26-P04-S01, A26-P06-S01, A33-P01-S01, A39-P08-S01, A40-P08-S02, A42-P03-S01, A47-P06-S02

## E03

**参考可借鉴信息组织与修辞功能，但英语语法、搭配、修饰和事实对应须独立检验，参考出现过不能豁免病句或无据强化。**

类型：评估与来源边界 / methodological

适用：学习参考风格及生成优化稿。

边界：参考可借结构和功能，病句不照抄。说明文主谓不完整、可数性和修饰错挂须独立查；文学有意片语和承接明确的随笔片段另看。轻度不惯用只记风格建议，不夸成确定事实错。

示例（第1篇）：

- 中文：在秦朝（公元前221-206年）之前，青铜器是文献的主要载体。
- 参考：Before the Qin Dynasty (221-206 BC), bronze wares used to compose a main media for documentation.
- 原始AI：Before the Qin Dynasty (221–206 BC), bronze objects were the principal medium for written records.
- 启示：学习历史时段前置与记录功能；compose a main media不作为英文模板，AI principal medium for written records更自然。

证据ID：A01-P01-S01, A45-P01-S02, A46-P10-S03, A47-P06-S01, A48-P09-S02, A50-P08-S01

全量第二轮复验：R2有修复参考主谓缺口或不可数问题的表达，也有可懂但不惯用搭配。英语质量不能由参考出现过背书，更不能把所有可改处算硬错。

复验边界：[{'observation_zh': '文学片语和随笔承接片段可有意使用，不能与说明文残缺主句等同。可懂的赘词或生硬搭配按低影响建议呈现。', 'evidence_sentence_ids': ['A06-P02-S04', 'A48-P09-S02', 'A50-P03-S02']}]

复验证据：A01-P01-S01, A23-P05-S01, A29-P01-S02, A34-P03-S02, A45-P01-S02, A46-P10-S03, A50-P03-S02

## E04

**先独立翻译并冻结，再对照；只把中文、编号、不确定标记与中性要求交给隔离译者。保存输入/输出哈希与版本，优化稿和新规则另存。**

类型：评估与来源边界 / methodological

适用：盲译实验、可恢复多篇评估及Skill前瞻验证。

边界：隔离上下文不等权限沙箱，预训练记忆无法排除；基线完成前不回灌。两轮提示不同、译者输出含随机性，未复现和新增均不证明规则单因果效果。同语料复验非新样本泛化，需另做前瞻新中文验证。 不得为追逐相似度向盲译者泄露参考或特定答案；非盲修订另标，前瞻验证仍保持隔离。

示例（第35篇）：

- 中文：陈丹青在（2021年）5月11日展览开幕式当天并没有现身，但是此次展览的策展人邵武旗曾在几天前邀请陈丹青来看看，他还在墙上展出的作品下面写了一些简短的批注。
- 参考：Chen didn’t show up at the exhibition opening on May 11, but Tai Wuqi, the exhibition curator, invited him to drop by days earlier. Chen wrote brief comments on the wall, below some of the works on show.
- 原始AI：Chen Danqing did not attend the exhibition’s opening on May 11, 2021. A few days earlier, however, its curator, Shao Wuqi, had invited Chen to visit, and he wrote a few brief comments beneath the works displayed on the walls.
- 启示：保留邵/Shao基线后另记字形勘误，才能正确归因；不能事后覆盖原输入使译者看似误译。

证据ID：A35-P12-C01, A45-P02-S03, A46-P01-S02

全量第二轮复验：50篇统一抽象指令完成R2且冻结完整；候选未复现、新增与重复均有观察，不能按质量筛选或把改善单归因规则。

复验边界：[{'observation_zh': '两轮提示不同且输出有随机性；同50篇再译不是独立泛化样本。新中文前瞻验证仍待Root执行，不声称已消除偶然。', 'evidence_sentence_ids': ['A19-P04-S01', 'A32-P04-S01', 'A50-P03-S02']}]

复验证据：A01-P02-S01, A04-P04-S01, A19-P04-S01, A32-P04-S01, A35-P12-S01, A50-P03-S02

## E05

**一句一句须有稳定句ID、真实对应文本与全部覆盖；多对一按语义标明，规则支持篇目由证据去重推算，自动diff数量不作错误率。**

类型：评估与来源边界 / methodological

适用：全量覆盖核验、规则统计及结论写作。

边界：段数相同不等句级审阅，自动diff和非互斥标签频数都不是错误率。全量覆盖不保证所有评判无误，需保Root纠偏。支持篇数是选列证据含适用边界的去重数，不是错误发生篇数或穷尽频率。 90%目标须预定义指标、对齐单元和分母并实际计算；未测不承诺达标，自动词面相似不当错误率，来源不等值单列不暗删。

示例（第43篇）：

- 中文：基于其各朝代的修建历史，内蒙古自治区的长城分为12 类，其中明长城最为著名，从河北省进入内蒙古兴和县，向西蜿蜒860 余公里，途径乌兰察布市、呼和浩特市、鄂尔多斯市、乌海市以及阿拉善盟。
- 参考：Based on the lengthy time frame, the Great Wall in the autonomous region is divided into 12 types. The most well-known section was built during the Ming Dynasty. It enters Inner Mongolia’s Xinghe county from Hebei province and winds its way westward for over 860 km, across cities of Ulaanqab, Hohhot, Ordos and Wuhai, and Alshaa League.
- 原始AI：Based on their construction history under different dynasties, the Great Wall sections in the Inner Mongolia Autonomous Region fall into 12 categories. The best known is the Ming Great Wall, which enters Inner Mongolia’s Xinghe County from Hebei Province and winds westward for more than 860 kilometers, passing through Ulanqab, Hohhot, Ordos and Wuhai, as well as Alxa League.
- 启示：中文一长句、AI两句、参考三句都可完整；自动编辑量不能反映准确性或风格质量。

证据ID：A43-P08-S01, A45-P02-S02, A48-P02-S02, A49-P01-S03, A49-P01-S04, A50-P02-S02

全量第二轮复验：R2全部50篇991句有映射且无完整性问题；多对一和跨句归属自然存在。稳定性标签非互斥，不能相加或换成错误率。

复验边界：[{'observation_zh': '完整性检查确认来源/覆盖/保真，不自动证明所有质量判断正确。每条规则支持数来自所列证据含边界，非错误篇数；自动diff不测准确性。', 'evidence_sentence_ids': ['A05-P05-S01', 'A26-P04-S01', 'A42-P03-S01']}]

复验证据：A05-P05-S01, A15-P07-S01, A19-P04-S01, A19-P04-S02, A33-P06-S01, A33-P06-S02, A37-P10-S01

## E06

**不确定性与编辑过程在评注或问题表中可追踪保留；不清字形、音译、形制、术语、历史与官方名称分别标待核。正文保其实际内容功能，过程性标记不无意转成新人物事实。**

类型：评估与来源边界 / methodological

适用：不清字形、音译人名、技术词、年代冲突与机构官方名称。

边界：原文音译/暂译注不是AI凭空增译，可移独立评注而非人物生平从句；若正文主题讨论音译应保留。已在问题表登记不需处处重复，但不能用问题表替代正文必要释义。裁图只能判字形，不能认证官方名、实物形制或史实。

示例（第19篇）：

- 中文：张民台（音译）在本地土楼中长大，并亲眼目睹了位于中国东南部福建省漳州市南靖县的云水谣镇越来越受欢迎。
- 参考："We’ve seen an increasing number of visitors, most of whom have had their curiosity piqued by tulou," says Zhang Mintai, who grew up in a local tulou neighborhood and has witnessed the rising popularity of the town in Nanjing county, Zhangzhou city of Southeast China’s Fujian province.
- 原始AI：Zhang grew up in a local tulou and has witnessed the growing popularity of Yunshuiyao, a town in Nanjing County, Zhangzhou, in southeastern China’s Fujian Province.
- 启示：张民台（音译）是姓名来源注，应在评注保留；它不属于who grew up等人物生平从句。

证据ID：A19-P04-S02, A08-P07-S02, A45-P02-S03, A46-P01-S02, A50-P03-S01, A50-P06-S03

全量第二轮复验：19音译注在R2移出正文，32却仍重复入正文；说明问题数组与正文都需查。形制、语言分类、专业名与源史实待核均不能写成已证AI错译。

复验边界：[{'observation_zh': '音译是原文已有的编辑标记，不是AI凭空添加；可移注保留，正文确实讨论音译时不能一概删。问题表记录本身也不代表术语已核实或已提供必要字义解释。', 'evidence_sentence_ids': ['A29-P01-S02', 'A32-P04-S01']}]

复验证据：A01-P03-S02, A06-P01-S02, A08-P07-S02, A16-P07-S02, A18-P05-S01, A19-P04-S01, A24-P05-S02, A26-P06-S01, A32-P04-S01, A36-P02-S01

## 使用方式

常规翻译遵循SKILL主流程并按需选读英文写法库。逐句对照用本表校准语义与文体分类；不要把合理异译升级为硬错。新语料出现反例时修改适用范围并保存新版本，不把一次偏好永久固化。

