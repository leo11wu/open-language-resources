# 公开语言资源目录

用于按语言现象寻找可复用数据：儿童语言、社会互动、词汇常模、中文与双语、句法、形态、语音、眼动与神经语言。

主目录 **219个资源入口、14类**，其中 **77条关联OSF**；[句法专类](catalog/syntax.md)有 **44条**。更新：**2026-12-05**。

另附 [NoRaRe的182条具体来源记录](catalog/norare-source-index.md)和 [待核对的11条线索](catalog/discovery-candidates.md)。来源记录可能重命名、共享数据或与主目录重叠，**这些数字不相加为独立数据集总数**。

**文件核验进度：100条仅核对说明、2条读取头部样例、104条完整检查选定数据文件、5条仅辅助文件已读、0条完成资源文件验收；另有8个发现入口。** [查看全部逐项状态与后续清单](catalog/verification-status.md)。

## 快速入口

- [OSF语言资源索引](catalog/osf.md)：按主题浏览，并查看数据发布依据。
- [核验进度与待检查清单](catalog/verification-status.md)：全部219条逐项状态与未完成检查。
- [OSF续查60条资源与5个候选原项目](catalog/osf-file-audit-2026-10-20.md)：实际下载、解析、样例与失败记录。
- [不依赖OSF的资源组合与研究机会](research/nonosf-opportunities-2026-10-17.md)：结合既有研究的四条候选路线及实际对齐检查。
- [第一条想法的初次可行性试算](research/semantic-priming-feasibility-2026-10-17.md)：原覆盖530组；后续事件审计另排除1组，见下列pilot。
- [中英联想—启动pilot结果](research/semantic-priming-pilot-2026-10-18.md)：原试次复原、60组语义初筛、测量稳定性、受控模型与词汇排除预测；建议调整后再决定主实验。
- [pilot之后的方向比较](research/postpilot-directions-2026-10-18.md)：人类参照群体、受限交流与句法线索的先例、实际覆盖及下一步判别条件。
- [英美等样本参照群体pilot](research/reference-group-pilot-2026-10-19.md)：人类聚合差异可复现；三模型排序未随参照翻转，人机评分仍需校准。
- [句法专类](catalog/syntax.md) · [按句法问题选资料](docs/syntax-guide.md)。
- [NoRaRe具体来源](catalog/norare-source-index.md)：按语种和测量指标继续找常模。
- [检索范围、遗漏与核对边界](docs/search-method.md) · [本次扩充记录](docs/changelog.md)。

2026-10-20续查固定的60条主目录入口和5个候选原项目：48条主目录资源读到完整代表性数据，2条仅数据样例，3条仅辅助材料；7条本次未取得可读文件。候选新增晋升1条。[逐项证据与下载失败](catalog/osf-file-audit-2026-10-20.md)。全部为有界访问与选定文件核查，全资源验收仍为0。

## 按研究需要进入

先从问题选资料，再检查具体文件、版本和观测单位。[完整指南与使用边界](docs/research-needs.md)。

| 研究需要 | 入口问题 | 精选资源数 |
| --- | --- | ---: |
| [结构分布](docs/research-needs.md#structural-distribution) | 哪些结构更常见？词序、依存关系和跨语言差异怎样比较？ | 30 |
| [加工证据](docs/research-needs.md#processing-evidence) | 结构或词汇属性与阅读时间、眼动、神经信号有什么关系？ | 12 |
| [交际调整](docs/research-needs.md#communicative-adjustment) | 说话者怎样随伙伴、共同知识和理解困难调整表达？ | 6 |
| [跨模态规律](docs/research-needs.md#cross-modal-patterns) | 口语与手语的频率、感知运动属性和形式时长怎样比较？ | 7 |
| [历时机制](docs/research-needs.md#diachronic-mechanisms) | 频率或语义怎样随时间变化？哪些变化可能来自语料构成？ | 6 |

这些入口可交叉选用；入选不表示文件已验收。资源间另区分[派生自、同一批被试、同一套材料、子集和已验证可连接](docs/data-dictionary.md#资源关系)，原关联线索继续标为待核实。

## 资源关系

有依据的关系与原 `related_ids` 发现线索分开展示。以下按关系记录计数；同一资源可有多条关系，数字不代表独立数据集数量。

| 关系类型 | 当前记录数 | 判断边界 |
| --- | ---: | --- |
| 派生自（`derived_from`） | 4 | 原数据经转换、标注或再分析；不能算作独立重复验证。 |
| 同一批被试（`same_participants`） | 0 | 需要明确的被试复用依据，并说明重叠范围。 |
| 同一套材料（`same_materials`） | 1 | 明确共享哪些刺激、提示词或文本；不表示同被试或同反应。 |
| 子集（`subset_of`） | 8 | 明确抽样范围或发行集合成员关系。 |
| 已验证可连接（`verified_join`） | 0 | 实际检查具体文件、版本、完整哈希、连接键与匹配诊断，并保留报告。 |

当前有依据的具体关系如下；链接进入条目可查看原始来源与核对日期。

| 资源 | 关系 | 另一资源 | 适用范围 |
| --- | --- | --- | --- |
| [R061](catalog/syntax.md#r061) | 派生自 | [R002](catalog/child-language.md#r002) | 仅UD-English-CHILDES所选的英语儿童—成人转写及其句法标注。 |
| [R061](catalog/syntax.md#r061) | 子集属于 | [R059](catalog/syntax.md#r059) | UD发行集合中的英语CHILDES树库；不表示CHILDES整体都是UD的子集。 |
| [R062](catalog/syntax.md#r062) | 派生自 | [R002](catalog/child-language.md#r002) | CHILDES美式英语部分语料中的儿童导向话语；部分只选择含wh词的话语。 |
| [R180](catalog/lexical-cognition.md#r180) | 同一套材料 | [R022](catalog/lexical-cognition.md#r022) | 仅指LWOW生成阶段复用SWOW-EN18（SWOW-EN.R100.csv）的英语提示词；不涵盖清洗后全量材料相等、被试、反应或SWOW其他语种。 |
| [R189](catalog/crossling-cultural.md#r189) | 派生自 | [R045](catalog/crossling-cultural.md#r045) | 限ATLAs词序模块WO中从WALS章节提取的部分编码，部分值按ATLAs定义重核。 |
| [R189](catalog/crossling-cultural.md#r189) | 派生自 | [R187](catalog/crossling-cultural.md#r187) | 限ATLAs指示词模块Dem中取自SAILS名词短语模块的部分编码。R187作为源项目入口，引用的具体SAILS快照有待核实。 |
| [R199](catalog/syntax.md#r199) | 子集属于 | [R059](catalog/syntax.md#r059) | 限UD French Rhapsodie转换版作为UD发行集合成员。原项目音频及原标注另按原版使用。 |
| [R200](catalog/syntax.md#r200) | 子集属于 | [R059](catalog/syntax.md#r059) | UD发行集合中的斯洛文尼亚语SST树库。 |
| [R201](catalog/diachronic-parallel-syntax.md#r201) | 子集属于 | [R059](catalog/syntax.md#r059) | 限UD Icelandic-IcePaHC转换版作为UD发行集合成员。原始Penn树库的下载与许可见CLARIN。 |
| [R203](catalog/syntax.md#r203) | 子集属于 | [R059](catalog/syntax.md#r059) | UD发行集合中的意大利语KIParla Forest树库。 |
| [R216](catalog/syntax.md#r216) | 子集属于 | [R059](catalog/syntax.md#r059) | Universal Dependencies发行集合中的尼日利亚皮钦语Naija NSC树库。 |
| [R217](catalog/syntax.md#r217) | 子集属于 | [R059](catalog/syntax.md#r059) | Universal Dependencies发行集合中的韩语KSL树库。 |
| [R218](catalog/syntax.md#r218) | 子集属于 | [R059](catalog/syntax.md#r059) | Universal Dependencies发行集合中的Pharasiot树库。 |

0表示尚未记录充分依据，不表示关系不存在。原关联继续标为“待核实关联”；共享词形、主题相近或统计相关都不会自动升级为同被试、同材料或已验证可连接。关系说明不改变219条资源原有的文件核验状态。[完整定义与证据要求](docs/data-dictionary.md#资源关系)。

[原22条候选的逐项复核](catalog/candidate-audit.md)：累计11条补入主目录，11条保留具体限制或待确认事项。本轮追查5条，新增晋升1条。

## 按主题浏览

| 分类 | 条目数 | 入口 |
| --- | ---: | --- |
| 儿童语言与发展 | 17 | [查看](catalog/child-language.md) |
| 自然口语与社会变异 | 9 | [查看](catalog/spoken-variation.md) |
| 社会互动与语用 | 19 | [查看](catalog/social-interaction.md) |
| 词汇认知与语义常模 | 21 | [查看](catalog/lexical-cognition.md) |
| 中文、二语与双语 | 20 | [查看](catalog/chinese-l2-bilingual.md) |
| 跨语言结构与社会文化 | 20 | [查看](catalog/crossling-cultural.md) |
| 手语、成语与抽象意义 | 10 | [查看](catalog/sign-figurative.md) |
| 历时与平行语料 | 10 | [查看](catalog/diachronic-parallel-syntax.md) |
| 句法、可接受度与句子加工 | 44 | [查看](catalog/syntax.md) |
| 形态、构词与形态加工 | 6 | [查看](catalog/morphology.md) |
| 语音、音系与声学 | 10 | [查看](catalog/speech-phonetics.md) |
| 阅读、眼动与神经语言 | 22 | [查看](catalog/reading-neuro.md) |
| 继续发现资源的平台与索引 | 8 | [查看](catalog/resource-portals.md) |
| 临床语言、沟通与语言障碍 | 3 | [查看](catalog/clinical-language.md) |

## 数据与证据

- [JSON主目录](data/resources.json) · [JSONL逐条资料](data/resources.jsonl)。
- [NoRaRe来源元数据](data/source-indexes/norare.json) · [待核对线索](data/discovery-candidates.json) · [平台访问记录](data/platform-observations.json)。
- [字段与核对类型](docs/data-dictionary.md) · [JSON Schema](schema/resources.schema.json) · [收录范围](docs/scope.md)。

“有数据发布说明”表示来源说明提供数据，不表示本目录已验证文件可解析、变量无误或分析可复现。公开、注册、申请和混合访问分别标明；各原始数据的许可保持独立。

## 全部资源速览

| 编号 | 资源 | 分类 | 资料状态 | 实际文件核验 |
| --- | --- | --- | --- | --- |
| R001 | [Wordbank](catalog/child-language.md#r001) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R002 | [CHILDES（附childes-db接口）](catalog/child-language.md#r002) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R003 | [Peekbank](catalog/child-language.md#r003) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R004 | [PhonBank](catalog/child-language.md#r004) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R005 | [ManyBabies 1（MB1）](catalog/child-language.md#r005) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R006 | [MetaLab](catalog/child-language.md#r006) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R007 | [HomeBank](catalog/child-language.md#r007) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R008 | [SAYCam](catalog/child-language.md#r008) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R009 | [CORAAL](catalog/spoken-variation.md#r009) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R010 | [Santa Barbara Corpus of Spoken American English](catalog/spoken-variation.md#r010) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R011 | [Spoken BNC2014](catalog/spoken-variation.md#r011) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R012 | [Buckeye Corpus](catalog/spoken-variation.md#r012) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R013 | [CANDOR](catalog/spoken-variation.md#r013) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R014 | [HCRC Map Task Corpus](catalog/spoken-variation.md#r014) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R015 | [CABank](catalog/spoken-variation.md#r015) | 自然口语与社会变异 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R016 | [Stanford Politeness Corpus（Wikipedia）](catalog/social-interaction.md#r016) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R017 | [Conversations Gone Awry（CGA-WIKI）](catalog/social-interaction.md#r017) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R018 | [Winning Arguments（ChangeMyView）](catalog/social-interaction.md#r018) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R019 | [Deception in Diplomacy](catalog/social-interaction.md#r019) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R020 | [Parliament Question Time Corpus](catalog/social-interaction.md#r020) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R021 | [ParlaMint](catalog/social-interaction.md#r021) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R022 | [Small World of Words（SWOW）](catalog/lexical-cognition.md#r022) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R023 | [English Lexicon Project（ELP）](catalog/lexical-cognition.md#r023) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R024 | [英语习得年龄常模（Kuperman等及相关扩展）](catalog/lexical-cognition.md#r024) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R025 | [英语具体性常模（Brysbaert等）](catalog/lexical-cognition.md#r025) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R026 | [Lancaster Sensorimotor Norms](catalog/lexical-cognition.md#r026) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R027 | [Glasgow Norms](catalog/lexical-cognition.md#r027) | 词汇认知与语义常模 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R028 | [Warriner情感常模](catalog/lexical-cognition.md#r028) | 词汇认知与语义常模 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R029 | [SimLex-999](catalog/lexical-cognition.md#r029) | 词汇认知与语义常模 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R030 | [THINGS资源体系](catalog/lexical-cognition.md#r030) | 词汇认知与语义常模 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R031 | [SUBTLEX-CH](catalog/chinese-l2-bilingual.md#r031) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R032 | [Chinese Lexical Database（CLD）](catalog/chinese-l2-bilingual.md#r032) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R033 | [MELD-SCH](catalog/chinese-l2-bilingual.md#r033) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R034 | [Chinese Lexicon Project（Tse等，双字词）](catalog/chinese-l2-bilingual.md#r034) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R035 | [ICNALE](catalog/chinese-l2-bilingual.md#r035) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R036 | [EFCAMDAT](catalog/chinese-l2-bilingual.md#r036) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R037 | [MERLIN](catalog/chinese-l2-bilingual.md#r037) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R038 | [CEDEL2](catalog/chinese-l2-bilingual.md#r038) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R039 | [GECO](catalog/chinese-l2-bilingual.md#r039) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R040 | [MECO](catalog/chinese-l2-bilingual.md#r040) | 中文、二语与双语 | 有数据发布说明 | 已读辅助文件；主体观测数据未验 |
| R041 | [Lexibank](catalog/crossling-cultural.md#r041) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R042 | [CLICS](catalog/crossling-cultural.md#r042) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R043 | [NoRaRe](catalog/crossling-cultural.md#r043) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R044 | [Concepticon](catalog/crossling-cultural.md#r044) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R045 | [WALS](catalog/crossling-cultural.md#r045) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R046 | [Grambank](catalog/crossling-cultural.md#r046) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R047 | [D-PLACE](catalog/crossling-cultural.md#r047) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R048 | [PHOIBLE](catalog/crossling-cultural.md#r048) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R049 | [Intercontinental Dictionary Series（IDS）](catalog/crossling-cultural.md#r049) | 跨语言结构与社会文化 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R050 | [ASL-LEX](catalog/sign-figurative.md#r050) | 手语、成语与抽象意义 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R051 | [Multilingual Sign Language Wordnet](catalog/sign-figurative.md#r051) | 手语、成语与抽象意义 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R052 | [Public DGS Corpus（MEINE DGS）](catalog/sign-figurative.md#r052) | 手语、成语与抽象意义 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R053 | [ChID](catalog/sign-figurative.md#r053) | 手语、成语与抽象意义 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R054 | [Chengyu-Bench](catalog/sign-figurative.md#r054) | 手语、成语与抽象意义 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R055 | [ePiC](catalog/sign-figurative.md#r055) | 手语、成语与抽象意义 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R056 | [Google Books Ngrams](catalog/diachronic-parallel-syntax.md#r056) | 历时与平行语料 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R057 | [HistWords](catalog/diachronic-parallel-syntax.md#r057) | 历时与平行语料 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R058 | [OPUS](catalog/diachronic-parallel-syntax.md#r058) | 历时与平行语料 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R059 | [Universal Dependencies（UD）](catalog/syntax.md#r059) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R060 | [Project Gutenberg](catalog/diachronic-parallel-syntax.md#r060) | 历时与平行语料 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R061 | [UD-English-CHILDES（儿童及成人互动依存树库）](catalog/syntax.md#r061) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R062 | [CHILDES Treebank / Pearl–Sprouse（成分句法）](catalog/syntax.md#r062) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R063 | [CoLA（英语可接受度语料）](catalog/syntax.md#r063) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R064 | [CoLAC（中文可接受度语料）](catalog/syntax.md#r064) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R065 | [BLiMP（英语句法最小对立）](catalog/syntax.md#r065) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R066 | [CLiMP（中文语言模型句法评测）](catalog/syntax.md#r066) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R067 | [SLING（中文句法语义评测）](catalog/syntax.md#r067) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R068 | [ZhoBLiMP（中文35k最小对立）](catalog/syntax.md#r068) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R069 | [JCoLA（日语可接受度语料）](catalog/syntax.md#r069) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R070 | [JBLiMP（日语人工验证最小对立）](catalog/syntax.md#r070) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R071 | [KBLiMP（韩语句法最小对立）](catalog/syntax.md#r071) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R072 | [RuCoLA（俄语可接受度）](catalog/syntax.md#r072) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R073 | [MELA（十语言可接受度集合）](catalog/syntax.md#r073) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R074 | [SyntaxGym（句法测试套件库）](catalog/syntax.md#r074) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R075 | [Marvin–Linzen Targeted Syntactic Evaluation](catalog/syntax.md#r075) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R076 | [Colorless Green RNNs（一致关系测试集）](catalog/syntax.md#r076) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R077 | [Natural Stories Corpus](catalog/syntax.md#r077) | 句法、可接受度与句子加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R078 | [Syntactic Ambiguity Processing Benchmark（SAP）](catalog/syntax.md#r078) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R079 | [冰岛语主语开头V3结构可接受度](catalog/syntax.md#r079) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R080 | [Agreement Attraction：语法句判断数据](catalog/syntax.md#r080) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R081 | [Hierarchical Structure and Memory in Agreement Attraction](catalog/syntax.md#r081) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R082 | [从主语抽取与话语功能：英法七个实验](catalog/syntax.md#r082) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R083 | [矩阵动词重复与PO/DO结构启动](catalog/syntax.md#r083) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R084 | [西班牙语理解中的岛效应](catalog/syntax.md#r084) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R085 | [Wordform Boost in Structural Priming](catalog/syntax.md#r085) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R086 | [中文嵌入wh问句作用域眼动实验](catalog/syntax.md#r086) | 句法、可接受度与句子加工 | 有数据发布说明 | 已读辅助文件；主体观测数据未验 |
| R087 | [18月龄婴儿非局部句法依存数据](catalog/syntax.md#r087) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R088 | [英荷双及物构式抽样数据](catalog/syntax.md#r088) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R089 | [不同一致依存的预测加工](catalog/syntax.md#r089) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R090 | [捷克语花园路径句：开放式理解问题](catalog/syntax.md#r090) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R091 | [大样本英语语法学习年龄数据（Hartshorne等）](catalog/syntax.md#r091) | 句法、可接受度与句子加工 | 有数据发布说明 | 已读文件头部样例 |
| R092 | [CONcreTEXT（语境具体性常模）](catalog/lexical-cognition.md#r092) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R093 | [GLEAN（德语外推情感常模）](catalog/lexical-cognition.md#r093) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R094 | [西班牙语1,252条习语心理语言与情感常模](catalog/sign-figurative.md#r094) | 手语、成语与抽象意义 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R095 | [Six Semantic Dimension Database（六维语义）](catalog/lexical-cognition.md#r095) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R096 | [Socialness Norms（8,388英语词社会性）](catalog/lexical-cognition.md#r096) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R097 | [English Semantic Feature Production Norms（4,436概念）](catalog/lexical-cognition.md#r097) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R098 | [Body–Object Interaction（9,000余英语词）](catalog/lexical-cognition.md#r098) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R099 | [Humor of English Words（英语变体比较）](catalog/lexical-cognition.md#r099) | 词汇认知与语义常模 | 已描述资源，文件范围待核对 | 已完整检查选定文件；全库未验收 |
| R100 | [Three Terms Task（3TT）](catalog/lexical-cognition.md#r100) | 词汇认知与语义常模 | 已描述资源，文件范围待核对 | 已完整检查选定文件；全库未验收 |
| R101 | [语言输入的内容与时间：3岁词汇预测](catalog/child-language.md#r101) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R102 | [六大洲1,001名儿童日常语言输入与产出](catalog/child-language.md#r102) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R103 | [成人对婴儿发声的自然回应](catalog/child-language.md#r103) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R104 | [斯瓦希里语早期词汇纵向CDI数据](catalog/child-language.md#r104) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R105 | [儿童词义习得：CHILDES义项聚类与人工评价](catalog/child-language.md#r105) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R106 | [2月龄婴儿类别匹配词汇学习眼动](catalog/child-language.md#r106) | 儿童语言与发展 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R107 | [儿童非相邻依存学习：刺激与分析材料](catalog/child-language.md#r107) | 儿童语言与发展 | 已确认材料/代码 | 仅核对说明；未读数据文件 |
| R108 | [UniMorph（跨语言屈折范式）](catalog/morphology.md#r108) | 形态、构词与形态加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R109 | [SIGMORPHON–UniMorph 2023屈折生成](catalog/morphology.md#r109) | 形态、构词与形态加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R110 | [SIGMORPHON 2022形态切分](catalog/morphology.md#r110) | 形态、构词与形态加工 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R111 | [L2英语在线掩蔽形态启动](catalog/morphology.md#r111) | 形态、构词与形态加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R112 | [L1意大利语–L2英语形态启动与熟练度](catalog/morphology.md#r112) | 形态、构词与形态加工 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R113 | [俄德双语屈折加工与习得年龄](catalog/morphology.md#r113) | 形态、构词与形态加工 | 已描述资源，文件范围待核对 | 已完整检查选定文件；全库未验收 |
| R114 | [自由句子产生中的提示与自愿语码转换](catalog/chinese-l2-bilingual.md#r114) | 中文、二语与双语 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R115 | [L1–L2相似性与词汇编码](catalog/chinese-l2-bilingual.md#r115) | 中文、二语与双语 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R116 | [L2到L1同源词与跨语言同形词启动](catalog/chinese-l2-bilingual.md#r116) | 中文、二语与双语 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R117 | [英意晚期双语者L1磨蚀与L2习得](catalog/chinese-l2-bilingual.md#r117) | 中文、二语与双语 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R118 | [Provo Corpus（预测度与眼动）](catalog/reading-neuro.md#r118) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R119 | [ZuCo（联合EEG与眼动，含版本入口）](catalog/reading-neuro.md#r119) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R120 | [CopCo（丹麦语自然阅读眼动）](catalog/reading-neuro.md#r120) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R121 | [TiNT（荷兰语同步EEG与自定步速阅读）](catalog/reading-neuro.md#r121) | 阅读、眼动与神经语言 | 有数据发布说明 | 已读辅助文件；主体观测数据未验 |
| R122 | [g-Rel-READER（阅读相关性判断）](catalog/reading-neuro.md#r122) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R123 | [OneStop All Regimes（英语阅读方式比较）](catalog/reading-neuro.md#r123) | 阅读、眼动与神经语言 | 有数据发布说明 | 已读文件头部样例 |
| R124 | [中文阅读词眼动指标数据库](catalog/reading-neuro.md#r124) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R125 | [Le Petit Prince多语自然听故事fMRI](catalog/reading-neuro.md#r125) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R126 | [LPPHK（老年粤语故事fMRI与EEG）](catalog/reading-neuro.md#r126) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R127 | [Narratives（自然故事理解fMRI）](catalog/reading-neuro.md#r127) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R128 | [Alice Datasets（故事理解与语言预测指标）](catalog/reading-neuro.md#r128) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R129 | [SMN4Lang（中文同被试fMRI与MEG）](catalog/reading-neuro.md#r129) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R130 | [VoxCommunis（多语言强制对齐语音）](catalog/speech-phonetics.md#r130) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R131 | [Audio-BNC / SPADE子集](catalog/speech-phonetics.md#r131) | 语音、音系与声学 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R132 | [英语与韩语母语者英语韵尾清浊声学数据](catalog/speech-phonetics.md#r132) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R133 | [高保真消声多方向语音实验语料](catalog/speech-phonetics.md#r133) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R134 | [德语词末清化不完全中和：数据与脚本](catalog/speech-phonetics.md#r134) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R135 | [线上、线下及口罩条件的VOT与元音共振峰](catalog/speech-phonetics.md#r135) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R136 | [语音趋同AXB知觉的贝叶斯元分析](catalog/speech-phonetics.md#r136) | 语音、音系与声学 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R137 | [多语言学习者VOT知觉：数据与代码](catalog/speech-phonetics.md#r137) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R138 | [间接请求的策略礼貌：207人实验](catalog/social-interaction.md#r138) | 社会互动与语用 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R139 | [手势、音效与表情符号的共语言推论](catalog/social-interaction.md#r139) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R140 | [自由选择推论与同质性实验](catalog/social-interaction.md#r140) | 社会互动与语用 | 有数据发布说明 | 已读辅助文件；主体观测数据未验 |
| R141 | [非典型习语语境：人类与LLM判断](catalog/sign-figurative.md#r141) | 手语、成语与抽象意义 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R142 | [叙事自由回忆数据集](catalog/social-interaction.md#r142) | 社会互动与语用 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R143 | [AMI Meeting Corpus](catalog/social-interaction.md#r143) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R144 | [CLAPI（法语自然互动音视频）](catalog/social-interaction.md#r144) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R145 | [MultiWOZ（任务型人际文字对话）](catalog/social-interaction.md#r145) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R146 | [SpokenWOZ（任务型真实语音对话）](catalog/social-interaction.md#r146) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R147 | [SPAML（多语言语义启动）](catalog/lexical-cognition.md#r147) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R148 | [TROLLing / DataverseNO（语言学数据仓库）](catalog/resource-portals.md#r148) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R149 | [CLARIN Virtual Language Observatory（VLO）](catalog/resource-portals.md#r149) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R150 | [CLARIN Resource Families](catalog/resource-portals.md#r150) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R151 | [TalkBank研究领域总入口](catalog/resource-portals.md#r151) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R152 | [OpenNeuro（语言相关神经数据检索）](catalog/resource-portals.md#r152) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R153 | [Databrary（儿童与互动视频）](catalog/resource-portals.md#r153) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R154 | [ORTOLANG（法语及多语言资源）](catalog/resource-portals.md#r154) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R155 | [OpenSLR（语音资源目录）](catalog/resource-portals.md#r155) | 继续发现资源的平台与索引 | 发现入口 | 发现入口；不作为数据文件验收 |
| R156 | [NHB形义规律性研究：分析复现包](catalog/crossling-cultural.md#r156) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R157 | [11,310简体中文词效价与唤醒常模](catalog/chinese-l2-bilingual.md#r157) | 中文、二语与双语 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R158 | [24,325简体中文词熟悉度常模](catalog/chinese-l2-bilingual.md#r158) | 中文、二语与双语 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R159 | [中文小学教材字词属性库](catalog/child-language.md#r159) | 儿童语言与发展 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R160 | [GECO-CN（中英双语小说阅读眼动）](catalog/reading-neuro.md#r160) | 阅读、眼动与神经语言 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R161 | [DoWLS-MAN（普通话词级统计）](catalog/speech-phonetics.md#r161) | 语音、音系与声学 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R162 | [Chinese Onomatopoeia Database（COD）](catalog/sign-figurative.md#r162) | 手语、成语与抽象意义 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R163 | [500条中文三字习语情感与心理语言常模](catalog/sign-figurative.md#r163) | 手语、成语与抽象意义 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R164 | [3,783简体双字词心理语言常模](catalog/chinese-l2-bilingual.md#r164) | 中文、二语与双语 | 已描述资源，文件范围待核对 | 仅核对说明；未读数据文件 |
| R165 | [BilingBank（多语言会话）](catalog/chinese-l2-bilingual.md#r165) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R166 | [SLABank（二语习得语料）](catalog/chinese-l2-bilingual.md#r166) | 中文、二语与双语 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R167 | [ASDBank（自闭症谱系沟通语料）](catalog/clinical-language.md#r167) | 临床语言、沟通与语言障碍 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R168 | [AphasiaBank（失语症沟通资料）](catalog/clinical-language.md#r168) | 临床语言、沟通与语言障碍 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R169 | [DementiaBank（认知障碍沟通资料）](catalog/clinical-language.md#r169) | 临床语言、沟通与语言障碍 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R170 | [挪威语wh抽取与关系化岛效应数据](catalog/syntax.md#r170) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R171 | [中文体动词补语强制转换：自定步速阅读](catalog/syntax.md#r171) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R172 | [西班牙语关系从句岛效应：实验数据与代码](catalog/syntax.md#r172) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R173 | [事件结构、习语与轻动词的结构启动](catalog/syntax.md#r173) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R174 | [SCARFS：熟人与陌生人的指称互动](catalog/social-interaction.md#r174) | 社会互动与语用 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R175 | [烹饪对话礼貌：公开标注、模拟样例与分析](catalog/social-interaction.md#r175) | 社会互动与语用 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R176 | [LLM方式含意：目标刺激集与分析脚本](catalog/social-interaction.md#r176) | 社会互动与语用 | 有数据发布说明 | 已读辅助文件；主体观测数据未验 |
| R177 | [波兰语语义相关度、启动与语义向量](catalog/lexical-cognition.md#r177) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R178 | [无意识语义加工：空间—时间隐喻启动](catalog/lexical-cognition.md#r178) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R179 | [Coretta元音时长与辅音清浊研究集合](catalog/speech-phonetics.md#r179) | 语音、音系与声学 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R180 | [LLM World of Words（LWOW，模型生成英语联想）](catalog/lexical-cognition.md#r180) | 词汇认知与语义常模 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R181 | [儿童—照护者语言协调与词汇学习（38组亲子）](catalog/child-language.md#r181) | 儿童语言与发展 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R182 | [Multi-CAST（多语言口语叙事与指称标注）](catalog/spoken-variation.md#r182) | 自然口语与社会变异 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R183 | [AUTOTYP（语法、形态与音系类型学数据库）](catalog/crossling-cultural.md#r183) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R184 | [APiCS Online（洋泾浜语与克里奥尔语结构图谱）](catalog/crossling-cultural.md#r184) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R185 | [eWAVE（世界英语变体电子图谱）](catalog/spoken-variation.md#r185) | 自然口语与社会变异 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R186 | [BivalTyp（双价谓词及其论元编码数据库）](catalog/crossling-cultural.md#r186) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R187 | [SAILS（南美原住民语言结构数据库）](catalog/crossling-cultural.md#r187) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R188 | [ValPaL（配价模式数据库）](catalog/crossling-cultural.md#r188) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R189 | [ATLAs（美洲语言区域类型学数据库）](catalog/crossling-cultural.md#r189) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R190 | [TerraLing–SSWL（世界语言句法与语义结构数据库）](catalog/crossling-cultural.md#r190) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R191 | [DiACL Mouton Atlas（语法编码附录）](catalog/crossling-cultural.md#r191) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R192 | [Ditransitive Constructions（双及物构式数据库）](catalog/crossling-cultural.md#r192) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R193 | [Cross-linguistic Differential and Optional Marking Database（跨语言差异性与可选论元标记数据库）](catalog/crossling-cultural.md#r193) | 跨语言结构与社会文化 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R194 | [Indiana Parsed Corpus of Historical High German（IPCHG，高地德语历时句法树库）](catalog/diachronic-parallel-syntax.md#r194) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R195 | [BHSA（希伯来圣经形态句法语料库）](catalog/syntax.md#r195) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R196 | [Tycho Brahe Parsed Corpus of Historical Portuguese（历史葡萄牙语树库）](catalog/diachronic-parallel-syntax.md#r196) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R197 | [HeliPaD（古撒克逊语《救世主》句法语料库）](catalog/diachronic-parallel-syntax.md#r197) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R198 | [SCOPIC 1.0（跨语言社会认知互动语料库）](catalog/social-interaction.md#r198) | 社会互动与语用 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R199 | [Rhapsodie（法语口语句法与韵律树库）](catalog/syntax.md#r199) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R200 | [SST（斯洛文尼亚语口语依存树库）](catalog/syntax.md#r200) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R201 | [IcePaHC（冰岛语历时句法树库）](catalog/diachronic-parallel-syntax.md#r201) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R202 | [MCVF + PPCHF（历史法语树库）](catalog/diachronic-parallel-syntax.md#r202) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R203 | [KIParla Forest（意大利语会话依存树库）](catalog/syntax.md#r203) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R204 | [PDTSC 2.0（捷克语自发对话依存树库）](catalog/syntax.md#r204) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R205 | [CIRE（普通话韵律与言语意图EEG）](catalog/reading-neuro.md#r205) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R206 | [汉语口语产出的音节与音段编码（行为与EEG）](catalog/reading-neuro.md#r206) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R207 | [中英双语语言切换与规则切换fMRI（ds005455）](catalog/chinese-l2-bilingual.md#r207) | 中文、二语与双语 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R208 | [外表话题自然对话与fNIRS（Hu等）](catalog/social-interaction.md#r208) | 社会互动与语用 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R209 | [杏仁核与海马的语言任务单神经元数据（Wang等）](catalog/reading-neuro.md#r209) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R210 | [Spacetop（听读叙事子任务，ds005256）](catalog/reading-neuro.md#r210) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R211 | [中文社会生活新闻正文、判断与fMRI（ds005875）](catalog/reading-neuro.md#r211) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R212 | [一席演讲观看与fMRI（ds005920）](catalog/reading-neuro.md#r212) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R213 | [101 Dalmatians（电影字幕、语义标注与fMRI）](catalog/reading-neuro.md#r213) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R214 | [REELMO（电影字幕、意大利语复述与情绪报告）](catalog/reading-neuro.md#r214) | 阅读、眼动与神经语言 | 有数据发布说明 | 仅核对说明；未读数据文件 |
| R215 | [BBBD（教育视频观看、理解测验与多模态记录）](catalog/reading-neuro.md#r215) | 阅读、眼动与神经语言 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R216 | [UD Naija NSC（尼日利亚皮钦语口语依存树库）](catalog/syntax.md#r216) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R217 | [UD Korean–KSL（韩语二语学习者依存树库）](catalog/syntax.md#r217) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R218 | [Pharasiot希腊语方言树库（UD Cappadocian-TueCL）](catalog/syntax.md#r218) | 句法、可接受度与句子加工 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |
| R219 | [PCEEC2（早期英语书信句法语料库）](catalog/diachronic-parallel-syntax.md#r219) | 历时与平行语料 | 有数据发布说明 | 已完整检查选定文件；全库未验收 |

## 本地筛选

无需第三方依赖，使用Python 3：

```sh
python3 scripts/query.py --category syntax
python3 scripts/query.py --platform osf
python3 scripts/query.py --platform osf --category syntax
python3 scripts/query.py --lang zh
python3 scripts/query.py --check-state documentation_only --platform osf
python3 scripts/query.py --need processing-evidence --lang en
python3 scripts/query.py --relation derived_from --related-to R002
python3 scripts/query.py --relation same_materials --related-to R022 --format json
python3 scripts/query.py --relation unverified --related-to R011
python3 scripts/query.py --tag 结构启动
python3 scripts/query.py --index norare 习得年龄
python3 scripts/query.py --index norare --lang zh
python3 scripts/query.py --index candidates --category syntax
python3 scripts/query.py --origin human_norms --format json
```

## 更新

主目录编辑 `data/resources.json`，来源索引和待核对清单分别编辑其JSON；不要直接修改生成的分类页。

```sh
python3 scripts/build.py
python3 scripts/validate.py
python3 -m unittest discover -s tests
python3 scripts/build.py --check
```

方法见 [CONTRIBUTING.md](CONTRIBUTING.md)。原有R001–R060编号保留；UD移入句法专类。
