# 历时与平行语料

[首页](../README.md) · [按研究需要进入](../docs/research-needs.md) · [OSF索引](osf.md) · [字段说明](../docs/data-dictionary.md)

共10个入口。资料状态与文件验收范围分别记录。

<a id="r056"></a>

## Google Books Ngrams

**R056** · 数据集 · 有数据发布说明

词与短语逐年频数、书籍计数及年度总量，可用于频率轨迹与部分历时变化分析。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 多语种，按发布版本 |
| 数据性质 | 按年份汇总的n-gram频次；混合来源或待细分 |
| 获取方式 | 公开数据入口：官方分片公开下载 |
| 许可 | 按来源网站和具体数据版本的许可使用；本目录不对上游数据重新授权。 |
| 使用边界 | 不是完整书籍全文，也没有完整篇章语境；OCR、图书构成和版本差异会影响趋势。 |
| 标签 | 历时、词频、文化变化、语义变化、多语种 |
| 平台 | project_website |
| 核对依据 | 沿用首版文档核对；2026-10-17 |
| 实际文件核验 | **仅核对说明；未读数据文件** |
| 核对范围 | 沿用首版已核对的项目说明及访问文档；未批量验收原始文件。 |
| 下一步 | 定位并读取代表性数据文件，记录格式、行列或样本单位、变量和读取范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://books.google.com/ngrams/datasets)

研究入口：[历时机制](../docs/research-needs.md#diachronic-mechanisms)。

待核实关联：[R057 HistWords](../catalog/diachronic-parallel-syntax.md#r057)、[R060 Project Gutenberg](../catalog/diachronic-parallel-syntax.md#r060)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r057"></a>

## HistWords

**R057** · 派生资料 · 有数据发布说明

按年代训练的词向量及分析工具，可探索词义邻域及语义变化候选。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 英语、法语、德语、中文等发布部分 |
| 数据性质 | 预计算历时词向量；混合来源或待细分 |
| 获取方式 | 公开数据入口：作者项目页公开向量和代码 |
| 许可 | 按来源网站和具体数据版本的许可使用；本目录不对上游数据重新授权。 |
| 使用边界 | 属于派生表示，未自动开放所有原始训练语料；向量漂移不必然就是词义变化。 |
| 标签 | 语义变化、历时、词向量、多语种 |
| 平台 | project_website |
| 核对依据 | 沿用首版文档核对；2026-10-17 |
| 实际文件核验 | **仅核对说明；未读数据文件** |
| 核对范围 | 沿用首版已核对的项目说明及访问文档；未批量验收原始文件。 |
| 下一步 | 定位并读取代表性数据文件，记录格式、行列或样本单位、变量和读取范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://nlp.stanford.edu/projects/histwords/)

研究入口：[历时机制](../docs/research-needs.md#diachronic-mechanisms)。

待核实关联：[R056 Google Books Ngrams](../catalog/diachronic-parallel-syntax.md#r056)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r058"></a>

## OPUS

**R058** · 资源集合 · 有数据发布说明

字幕、议会、新闻和其他来源的双语对齐文本，可按语言对和子库选择。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 多语种，含中英 |
| 数据性质 | 平行与对齐语料集合；混合来源或待细分 |
| 获取方式 | 公开数据入口：大量子库提供公开下载；许可逐库核对 |
| 许可 | 集合不提供覆盖全部子库的统一使用许可，逐子库核对。 |
| 使用边界 | OPUS是集合入口，不具有覆盖全部子库的单一使用许可；机器对齐与翻译方向质量不同。 |
| 标签 | 翻译、双语、平行语料、跨语言、字幕 |
| 平台 | project_website |
| 核对依据 | 沿用首版文档核对；2026-10-17 |
| 实际文件核验 | **仅核对说明；未读数据文件** |
| 核对范围 | 沿用首版已核对的项目说明及访问文档；未批量验收原始文件。 |
| 下一步 | 定位并读取代表性数据文件，记录格式、行列或样本单位、变量和读取范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://opus.nlpl.eu/)

待核实关联：[R039 GECO](../catalog/chinese-l2-bilingual.md#r039)、[R040 MECO](../catalog/chinese-l2-bilingual.md#r040)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r060"></a>

## Project Gutenberg

**R060** · 资源集合 · 有数据发布说明

文学和历史书籍的TXT、EPUB等全文，可构建作者、体裁或时期相关的研究语料。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 多语种，以英语文学材料较多 |
| 数据性质 | 可下载电子书全文；混合来源或待细分 |
| 获取方式 | 公开数据入口：免费逐书下载；版权状态与使用地区需核对 |
| 许可 | 多数作品在美国属于公版；逐书及使用地区的版权状态分别核对。 |
| 使用边界 | 多数作品是在美国的公版资料；作者年代不等于该电子文本所依版本年代，不能默认是平衡历时语料。 |
| 标签 | 文学、历时、作者、翻译、体裁 |
| 平台 | project_website |
| 核对依据 | 沿用首版文档核对；2026-10-17 |
| 实际文件核验 | **仅核对说明；未读数据文件** |
| 核对范围 | 沿用首版已核对的项目说明及访问文档；未批量验收原始文件。 |
| 下一步 | 定位并读取代表性数据文件，记录格式、行列或样本单位、变量和读取范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://www.gutenberg.org/ebooks/)

补充及核对来源：

- [来源 1](https://www.gutenberg.org/policy/permission.html)

研究入口：[历时机制](../docs/research-needs.md#diachronic-mechanisms)。

待核实关联：[R056 Google Books Ngrams](../catalog/diachronic-parallel-syntax.md#r056)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r194"></a>

## Indiana Parsed Corpus of Historical High German（IPCHG，高地德语历时句法树库）

**R194** · 数据集 · 有数据发布说明

项目在ReM、ReF和DTA文本上新增Penn式句法标注，可从主从句节点提取显性主语和限定动词的实际词序。固定提交去重后145份文本文件，本次按树终端计数1,270,153个表层词项。官网约165篇、140万词为建设目标。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 中古高地德语、早期新高地德语和新高地德语散文，设计覆盖1050–1950年。固定提交中去重后的文件年份标签为1050–1946年，三个时期分别有43、57、45份文本文件 |
| 数据性质 | 实际散文的Penn式成分句法树，附词类、形态、部分词元及记录ID。UTF-8纯文本；语料与标注 |
| 获取方式 | 公开数据入口：固定GitHub提交的归档可直接下载，无需注册。三期目录另有旧版和跨目录重复。同一时期也有不同标注版本，引用时保留提交、文件名和版本。 |
| 许可 | CC BY-SA 4.0。官网链接指向该许可，并要求署名、链接项目及在同一许可下再分发。官网和仓库许可文字把简称写作CC BY-AT 4.0。研究引用Sapp等（2024）及所用提交。 |
| 使用边界 | 比较主从句词序时统一0.9前后的并列主句计数规则，并按文本、体裁、地区和从句类型检查。部分文件的ID元数据有变体。ReM、ReF及DTA与本库有原文重合，逐篇及段落对齐需另核。依存距离须先验证成分树转依存的规则。 |
| 标签 | 历时、德语、句法、成分树库、Penn、词序、主从句、形态标注 |
| 平台 | project_website, github |
| 核对依据 | 作者仓库说明；2026-11-15 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 下载固定提交并读取200份文本文件。排除54份历史目录版本，1650年Probstein保留ENHG中的较新标注。统计145份文件的表层词项，并在三个时期抽取显性主语和限定动词。一份文件的前缀在解析时跳过，另一份的一条括号记录排除。逐条标注准确性及逐篇原始出处待按研究范围核查。详见data/ipchg-file-check-2026-11-15.json。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://ipchg.iu.edu/corpus/index.html)

补充及核对来源：

- [来源 1](https://github.com/cdsapp/IPCHG-Corpus/tree/41db43ac4217fd7370dec5f495b6a7eb5783774e)
- [来源 2](https://codeload.github.com/cdsapp/IPCHG-Corpus/zip/41db43ac4217fd7370dec5f495b6a7eb5783774e)
- [来源 3](https://ipchg.iu.edu/corpus/corpus_structure.html)
- [来源 4](https://ipchg.iu.edu/corpus/licenses.html)
- [来源 5](https://ipchg.iu.edu/annotation/clauses_ip.html)
- [来源 6](https://ipchg.iu.edu/tagset/pos_labels.html)
- [来源 7](https://aclanthology.org/2024.lrec-main.807/)
- [来源 8](https://github.com/leo11wu/open-language-resources/blob/main/data/ipchg-file-check-2026-11-15.json)
- [来源 9](https://creativecommons.org/licenses/by-sa/4.0/deed.en)
- [来源 10](https://ipchg.iu.edu/corpus/versions.html)
- [来源 11](https://ipchg.iu.edu/annotation/clauses_cp.html)
- [来源 12](https://ipchg.iu.edu/tagset/splitting_lemmatization.html)
- [来源 13](https://github.com/cdsapp/IPCHG-Corpus/blob/41db43ac4217fd7370dec5f495b6a7eb5783774e/texts-NHG/1791_prediger_bavaria.ver0_9.txt)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution) · [历时机制](../docs/research-needs.md#diachronic-mechanisms)。

待核实关联：[R059 Universal Dependencies（UD）](../catalog/syntax.md#r059)、[R191 DiACL Mouton Atlas（语法编码附录）](../catalog/crossling-cultural.md#r191)、[R196 Tycho Brahe Parsed Corpus of Historical Portuguese（历史葡萄牙语树库）](../catalog/diachronic-parallel-syntax.md#r196)、[R197 HeliPaD（古撒克逊语《救世主》句法语料库）](../catalog/diachronic-parallel-syntax.md#r197)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r196"></a>

## Tycho Brahe Parsed Corpus of Historical Portuguese（历史葡萄牙语树库）

**R196** · 数据集 · 有数据发布说明

官网登记95篇、3,789,646词，其中32篇标为有句法、目录对应1,359,094词。实际可读句法为ZIP内30份，加单独下载的va_017。可分别统计限定主句中的主语显现和显性主语相对动词的位置。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 历史葡萄牙语。可读句法材料涵盖葡萄牙和巴西的书信、叙事、报刊和戏剧等。单一作者篇目的出生年为1510–1836年 |
| 数据性质 | Penn-Helsinki式成分句法树，含词类、形态和空成分标注。PSD纯文本。官方篇目元数据含体裁、出生年、原文日期与出版地；语料与标注 |
| 获取方式 | 公开数据入口：官网ZIP与va_017无需登录即可下载。va_016列在官方目录，句法链接本次返回404，其含词类的XML已读取。ZIP有三个_part文件，另有项目目录注明节选的篇目。 |
| 许可 | 项目条款允许免费教学与科研，要求署名。商业使用须事先许可，仅允许按学术引用惯例转载有限片段。引用Galves、Andrade与Faria（2017）并注明所用文件。 |
| 使用边界 | 按作者出生年代、原文日期、体裁、作者和节选范围核对可比性。首层主语标签覆盖随篇目变化，例如m_003中865/1,859条初筛主句无直接主语标签，需另行判断其结构和标注口径。区分指称性零主语、虚主语、任指主语及痕迹。依存距离须先验证成分树转换规则。 |
| 标签 | 历时、葡萄牙语、句法、成分树库、Penn、词序、零主语、主语显现、体裁 |
| 平台 | project_website |
| 核对依据 | 项目说明；2026-11-17 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 解析ZIP内30份及单篇va_017，合计1,239,274个表层词项。排除4条括号失配记录并记录末尾控制字符。核对主句、词类、显性主语及指称性零主语。另核实va_016句法入口404及其XML的词类层。逐条标注准确性仍待查。详见data/tycho-brahe-file-check-2026-11-17.json。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://www.tycho.iel.unicamp.br/corpus/)

补充及核对来源：

- [来源 1](https://www.tycho.iel.unicamp.br/corpus/texts/psd.zip)
- [来源 2](https://www.tycho.iel.unicamp.br/corpus/texts/psd/va_017_psd.txt)
- [来源 3](https://www.tycho.iel.unicamp.br/corpus/catalogo.html)
- [来源 4](https://www.tycho.iel.unicamp.br/corpus/catalog.json)
- [来源 5](https://www.tycho.iel.unicamp.br/manual/2-noun-phrases/2-1-subject-np-np-sbj/2-1-1-subject-in-tensed-sentences.html)
- [来源 6](https://www.tycho.iel.unicamp.br/corpus/manual/pos2016.html)
- [来源 7](https://www.tycho.iel.unicamp.br/corpus/en/termos.html)
- [来源 8](https://doi.org/10.1075/lv.00004.gal)
- [来源 9](https://github.com/leo11wu/open-language-resources/blob/main/data/tycho-brahe-file-check-2026-11-17.json)
- [来源 10](https://www.tycho.iel.unicamp.br/corpus/texts/xml/va_016.xml)
- [来源 11](https://www.tycho.iel.unicamp.br/manual/12-empty-categories/12-1-null-subjects.html)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution) · [历时机制](../docs/research-needs.md#diachronic-mechanisms)。

待核实关联：[R194 Indiana Parsed Corpus of Historical High German（IPCHG，高地德语历时句法树库）](../catalog/diachronic-parallel-syntax.md#r194)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r197"></a>

## HeliPaD（古撒克逊语《救世主》句法语料库）

**R197** · 数据集 · 有数据发布说明

固定版0.9含3,549条带唯一ID的树记录。诗行编号到5,968，实际读取5,965个行号标记及5,955处两侧均有词的半行分界。可按诗行和半行位置提取主从句、宾语及限定动词的关系。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 古撒克逊语。单一头韵叙事诗《救世主》，以Sievers（1878）C抄本（Cotton Caligula A VII）刊本为底本 |
| 数据性质 | Penn式成分句法树。UTF-8 PSD同时给出词形、词元、词类、形态、宾语功能和韵律信息。CODE标有诗行、半行分界、篇章和页码；语料与标注 |
| 获取方式 | 公开数据入口：Zenodo记录提供可直接下载的完整PSD和注释手册。两文件均匹配归档公开的MD5。可用CorpusSearch或支持成分树的程序读取。 |
| 许可 | CC BY 4.0。署名George Walkden，注明v0.9和版本DOI 10.5281/zenodo.4395040。标注背景参见Walkden（2016）。 |
| 使用边界 | 使用单一抄本的单一诗体。按CODE恢复行与半行，对照ID范围、缺行与空行。发布报46,067词，本次计46,180个表层词项，重并115组明确的拆词后为46,065。依存距离须说明并核对转换规则。与DDD及ConOS比较时需核对底本、分词和转换范围。 |
| 标签 | 历时、古撒克逊语、句法、成分树库、诗体、韵律、半行、宾语、词序 |
| 平台 | zenodo |
| 核对依据 | 作者仓库说明；2026-11-18 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 依Zenodo的MD5核对PSD与手册。读取完整PSD并逐棵解析3,549条，核对主从句、宾语、诗行和半行标记。记录了跳号、仅含缺文标记的行、ID跨度差异及词数口径。逐词逐句标注及底本对勘待查。证据见data/helipad-file-check-2026-11-18.json。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://zenodo.org/records/4395040)

补充及核对来源：

- [来源 1](https://zenodo.org/records/4395040/files/heliand.psd?download=1)
- [来源 2](https://zenodo.org/records/4395040/files/HeliPaD-manual.pdf?download=1)
- [来源 3](https://doi.org/10.1075/ijcl.21.4.05wal)
- [来源 4](https://www.chlg.ugent.be/)
- [来源 5](https://aclanthology.org/2026.udw-1.25/)
- [来源 6](https://ipchg.iu.edu/annotation/index.html)
- [来源 7](https://github.com/leo11wu/open-language-resources/blob/main/data/helipad-file-check-2026-11-18.json)
- [来源 8](https://zenodo.org/api/records/4395040)
- [来源 9](https://walkden.space/Walkden_2016_HeliPaD.pdf)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution)。

待核实关联：[R194 Indiana Parsed Corpus of Historical High German（IPCHG，高地德语历时句法树库）](../catalog/diachronic-parallel-syntax.md#r194)。仅保留原目录线索，未确认五类关系或具体文件可连接。

<a id="r201"></a>

## IcePaHC（冰岛语历时句法树库）

**R201** · 数据集 · 有数据发布说明

CLARIN 2024.03固定版覆盖12至21世纪，约100万词。61组文件包含73,051条括号记录，其中73,034条有ID。UD 2.19的61篇文本编号全部重合，共44,029个转换句段。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 冰岛语历时书面文本。61篇，文本编号标示1150至2008年，主要为叙事和宗教材料。 |
| 数据性质 | 人工校订的Penn式成分树，包含词形、词性与形态标签、词元及版本、日期等文本元数据。UD转换版另提供CoNLL-U依存标注；语料与标注 |
| 获取方式 | 公开数据入口：CLARIN ZIP可直接下载，含psd、tagged、info与txt。UD固定版提供三个CoNLL-U分集，也可按sent_id前缀筛年代和体裁。 |
| 许可 | CLARIN 2024.03原版为CC BY 4.0。UD 2.19转换文件按固定发布许可证为CC BY-SA 4.0。 |
| 使用边界 | 原版与UD使用同一批文本。UD说明仍引用0.9版归档。用X_ID和X_IDs对照2024.03时需考虑原树合并，84个UD句段的源树参照空缺或未能完全对应。历时比较按文本和体裁分组，书写形式研究需核对底本和拼写规范。 |
| 标签 | 冰岛语、历时、句法、成分树库、依存树库、词序、体裁、同源转换、UD |
| 平台 | institutional_repository, github, project_website |
| 核对依据 | 作者仓库说明；2026-11-22 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 原包MD5与CLARIN一致。完整读取61份成分树及配套文件，解析UD三个分集并按源树ID对照。43,945个UD句段的全部引用在2024.03可定位，29个部分定位，55个未定位。具体匹配、17条无ID记录及一份无单独Genre字段的元数据见data/icepahc-file-check-2026-11-22.json。逐句标注准确性待查。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/325)

补充及核对来源：

- [来源 1](https://repository.clarin.is/repository/xmlui/bitstream/handle/20.500.12537/325/icepahc-v2024.03.zip?isAllowed=y&sequence=5)
- [来源 2](https://creativecommons.org/licenses/by/4.0/)
- [来源 3](https://opinvisindi.is/items/b506522b-368c-415d-b61f-71b3624a5858)
- [来源 4](https://universaldependencies.org/treebanks/is_icepahc/index.html)
- [来源 5](https://github.com/UniversalDependencies/UD_Icelandic-IcePaHC/tree/3b1f220d49ae92ad5fbf6fc938e0d2be4651aed6)
- [来源 6](https://raw.githubusercontent.com/UniversalDependencies/UD_Icelandic-IcePaHC/3b1f220d49ae92ad5fbf6fc938e0d2be4651aed6/LICENSE.txt)
- [来源 7](https://aclanthology.org/2020.udw-1.3/)
- [来源 8](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/62)
- [来源 9](https://github.com/leo11wu/open-language-resources/blob/main/data/icepahc-file-check-2026-11-22.json)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution)。

资源关系（有依据）：

| 关系 | 另一资源 | 方向 | 适用范围 | 依据 |
| --- | --- | --- | --- | --- |
| 子集属于 | [R059 Universal Dependencies（UD）](../catalog/syntax.md#r059) | R201 → R059 | 限UD Icelandic-IcePaHC转换版作为UD发行集合成员。原始Penn树库的下载与许可见CLARIN。 | 说明核对，2026-11-22；UD官方列出IcePaHC的自动转换来源及发行信息。本次核对的是UD 2.19。 [来源1](https://universaldependencies.org/treebanks/is_icepahc/index.html) [来源2](https://github.com/UniversalDependencies/UD_Icelandic-IcePaHC/tree/3b1f220d49ae92ad5fbf6fc938e0d2be4651aed6) |

<a id="r202"></a>

## MCVF + PPCHF（历史法语树库）

**R202** · 数据集 · 有数据发布说明

发布方列MCVF 2.0为843,427词，PPCHF 1.0为762,814词，合计1,606,241词。MCVF 2.0修订1.0，合计中只计一个MCVF版本。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 古法语与中古法语书面文本。文件名日期从0842至158x，含韵文与散文。 |
| 数据性质 | 形态句法标注语料。MCVF 2.0与PPCHF 1.0共享词性及Penn式成分树指南，提供UTF-8括号格式PSD；语料与标注 |
| 获取方式 | 公开数据入口：可直接下载GitHub固定提交的语料包。28份MCVF 2.0及38份PPCHF 1.0的PSD已完整解析。 |
| 许可 | 发布库LICENSE.rst标注CC BY-NC-SA 4.0，适用署名、非商业及相同方式共享条款。引用依版本README。 |
| 使用边界 | 固定提交两套树文件均收录Cassidorus，词序相同且只相差一个句法标签，合并统计时计一次。Pseudo-Turpin两份来自同一底本的相邻选段，按作品分组。PPCHF总说明与逐篇来源表的词数相差7,241。年代比较需核对文本日期、底本和韵文及散文的分布。 |
| 标签 | 法语、古法语、中古法语、历时、句法、词序、成分树库、Penn、体裁 |
| 平台 | github, project_website |
| 核对依据 | 作者仓库说明；2026-11-23 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 按固定提交核对文件指纹，完整解析两个新版目录的66份PSD。按来源清单将Cassidorus计一次，排除标点、空成分和元数据后有1,613,262个词位。PPCHF发布说明列762,814词，逐篇表合计770,055词。逐篇计数、重复文件和标注差异见data/mcvf-ppchf-file-check-2026-11-23.json。逐树标注准确性待查。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://github.com/beatrice57/mcvf-plus-ppchf)

补充及核对来源：

- [来源 1](https://github.com/beatrice57/mcvf-plus-ppchf/tree/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3)
- [来源 2](https://codeload.github.com/beatrice57/mcvf-plus-ppchf/tar.gz/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3)
- [来源 3](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/LICENSE.rst)
- [来源 4](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/data/MCVF_2.0_2021/README_MCVF_2.0_2021.rst)
- [来源 5](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/data/PPCHF_1.0_2021/README_PPCHF_1.0_2021.rst)
- [来源 6](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/doc/sources/mcvf_sources_contents.html)
- [来源 7](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/doc/sources/penn_sources_contents.html)
- [来源 8](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/doc/sources/bfm_sources_contents.html)
- [来源 9](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/doc/annotation-french/index.html)
- [来源 10](https://github.com/leo11wu/open-language-resources/blob/main/data/mcvf-ppchf-file-check-2026-11-23.json)
- [来源 11](https://github.com/beatrice57/mcvf-plus-ppchf/blob/9ee148c0d2c326e1d0f7d07e5246de84c10f08c3/README.rst)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution)。

<a id="r219"></a>

## PCEEC2（早期英语书信句法语料库）

**R219** · 数据集 · 有数据发布说明

CoRD公布2,159,132词、4,970封信。2022年第二版修订2006年版的成分标注和元数据。固定提交含84份PSD和84份对应的LEM。PSD含105,382个成分树片段，涉及4,969个书信编号。2026-11-03版AIF有4,970条书信记录，其中4,968条可按原编号与树精确匹配。

| 字段 | 内容 |
| --- | --- |
| 语言与人群 | 约1410–1681年的英语书信，涵盖晚期中古英语及早期现代英语。 |
| 数据性质 | Penn式成分树（PSD）及同源的词形还原版（LEM）。树中LETTER字段含原编码日期。AIF提供写信人、收信人、关系及人物背景等CSV元数据。；语料与标注 |
| 获取方式 | 开放说明或许可需进一步核对：作者GitHub可匿名下载固定版压缩包，含成分树、词形还原文件、AIF与使用文档。 |
| 许可 | 作者仓库声明沿用2006年版许可，CLARIN登记为Oxford Text Archive licence。本次未读到原许可全文，商用和再分发权限待确认。 |
| 使用边界 | 2006年版、第二版和LEM共享书信材料。项目列出与PPCEME约8万词的重叠篇目，合并时需去重。元数据编号MORE_03疑对应树中的MORE_033，KNYVETT_045只在AIF中发现。部分人名跨表写法不同，日期含年代区间和疑年。历时比较应核对写信人、书信集和通信关系的构成。 |
| 标签 | PCEEC2、历史英语、历时语料、书信、成分树库、词序、历史社会语言学 |
| 平台 | github, institutional_repository, project_website |
| 核对依据 | 作者仓库说明；2026-12-05 |
| 实际文件核验 | **已完整检查选定文件；全库未验收** |
| 核对范围 | 核对归档全部187个文件的Git blob，完整读取两种树文件及AIF。两版的片段编号、书信头标识、片段元数据和根标签序列一致。各版有9个树片段缺片段级METADATA，所在位置均有书信头。标注、词形还原及历史资料的准确性待逐条核查。详见data/pceec2-file-check-2026-12-05.json。 |
| 下一步 | 已读取和解析的范围限于记录中的选定文件；继续核对其余分析所需文件及完整发布范围；核对数据版本、访问条件、署名和原始许可；若需申请，保留该限制。 |

[项目或数据入口](https://github.com/beatrice57/pceec2)

补充及核对来源：

- [来源 1](https://github.com/beatrice57/pceec2/tree/680522a0964c68b326d53fb0b96ac59a52f4e42b)
- [来源 2](https://varieng.helsinki.fi/CoRD/corpora/corpusfinder/)
- [来源 3](https://varieng.helsinki.fi/CoRD/corpora/CEEC/pceec.html)
- [来源 4](https://github.com/beatrice57/pceec2/blob/680522a0964c68b326d53fb0b96ac59a52f4e42b/docs/file_format.html)
- [来源 5](https://github.com/beatrice57/pceec2/blob/680522a0964c68b326d53fb0b96ac59a52f4e42b/docs/aif_2026_11_03.html)
- [来源 6](https://github.com/beatrice57/pceec2/blob/680522a0964c68b326d53fb0b96ac59a52f4e42b/docs/overlap-with-ppceme.html)
- [来源 7](https://github.com/beatrice57/pceec2/blob/680522a0964c68b326d53fb0b96ac59a52f4e42b/LICENSE.rst)
- [来源 8](https://www.clarin.eu/resource-families/parsed-corpus-early-english-correspondence-pceec)
- [来源 9](https://github.com/leo11wu/open-language-resources/blob/main/data/pceec2-file-check-2026-12-05.json)

研究入口：[结构分布](../docs/research-needs.md#structural-distribution) · [历时机制](../docs/research-needs.md#diachronic-mechanisms)。

