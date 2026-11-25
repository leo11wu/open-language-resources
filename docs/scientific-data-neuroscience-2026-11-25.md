# Scientific Data 神经科学专题的语言资源筛选

2026-11-25 读取专题当日列示的 41 篇数据论文，并逐项匹配 Europe PMC 记录。收录条件是数据含独立的语言任务，或含可定位的语言刺激、转写或复述及同一研究的行为或脑信号。对保留条目回查论文任务、发布库和数据许可，按可取得文件抽样检查。专题后来增减文章时以当时的页面为准。[Scientific Data 专题](https://www.nature.com/collections/jgeeeaceeh)

## 收录结果

| 条目 | 可用材料 | 核验范围 |
| --- | --- | --- |
| [R205 CIRE](../catalog/reading-neuro.md#r205) | 普通话韵律和字面／非字面意图判断。 | 两张 CSV 与 ScienceDB 的 MD5 一致。240 个刺激对应 120 个句子，判断表有 38 个听者列、9,020 个二值判断及 100 个空白单元。[数据](https://doi.org/10.57760/sciencedb.23372) |
| [R206 汉语口语产出](../catalog/reading-neuro.md#r206) | 图片命名、掩蔽启动、反应时、正确率和 EEG。 | 完整读到 26,478 条试次，四项实验分别为 27、23、19、18 个参与者编号。参与者编号跨实验重用。[数据](https://doi.org/10.17605/OSF.IO/NMKE5) |
| [R207 中英双语切换](../catalog/chinese-l2-bilingual.md#r207) | 77 名双语者的语言与规则切换任务、熟练度和 fMRI。 | 1.1.6 版同一人的两项任务各抽两轮，每轮 80 条试次。语言切换样本含条件和刺激，逐试次反应时字段只出现在抽读的规则任务表。[固定发布](https://openneuro.org/datasets/ds005455/versions/1.1.6) |
| [R208 外表话题对话](../catalog/social-interaction.md#r208) | 31 名参与者的中文对话转写和英译、问卷、行为序列及 fNIRS。 | 完整读到一个编号的前测原文、译文及外表话题对话。前测原文与译文的 26 个时间戳一致。另完整读到同号前测行为文件。[数据](https://doi.org/10.17605/OSF.IO/HMVSU) |
| [R209 单神经元语言任务](../catalog/reading-neuro.md#r209) | 英语听觉、视觉定位，TIMIT 句子及自然故事。 | 读取四张刺激表、一个听觉定位发放率样本及一个事件时间矩阵。发放率容器是 MATLAB v7.3 的 HDF5 格式。各任务的临床样本构成需分别核对。[数据](https://doi.org/10.17605/OSF.IO/26SGQ) |
| [R210 Spacetop 叙事](../catalog/reading-neuro.md#r210) | 英语听读叙事、情绪与预期评分及 fMRI。 | 1.1.0 版的 36 个音频与 36 个文本刺激按文件区分。抽查三轮的 54 条呈现引用全部定位到目录，并按 Windows-1252 复原一份对应文本。参与者表列 117 行，论文摘要报告 101 人。[固定发布](https://openneuro.org/datasets/ds005256/versions/1.1.0) |
| [R211 中文新闻判断](../catalog/reading-neuro.md#r211) | 社会生活新闻正文、真假和分享判断及 fMRI。 | 1.0.2 版的工作簿 SHA-256 与归档记录一致。RUN1 正文表有两个 83，抽读事件中的 93 无对应正文。RUN2 抽读的 40 个编号均有对应。[固定发布](https://openneuro.org/datasets/ds005875/versions/1.0.2) |
| [R212 一席演讲观看](../catalog/reading-neuro.md#r212) | 两段中文一席演讲、视频运行时标与 fMRI，另存独立评价。 | 1.0.6 版核对参与者表及两轮支持性事件表。时间项标视频与黑屏，逐句和逐词时标留待建立。[固定发布](https://openneuro.org/datasets/ds005920/versions/1.0.6) |
| [R213 101 Dalmatians](../catalog/reading-neuro.md#r213) | 意大利语电影字幕、口述影像、语义标注和 fMRI。 | 论文列出 SRT 和时标表。DataCite 登记 CC BY 4.0，作者分享页可打开并标为按链接私下共享。附件尚未实际读取，原视频和音频按论文说明需申请。[注册记录](https://api.datacite.org/dois/10.6084/m9.figshare.28264178) · [作者分享页](https://figshare.com/s/de0d52bf08280cf0c4bd) |
| [R214 REELMO](../catalog/reading-neuro.md#r214) | 60 部电影的英意字幕、意大利语复述转写及其机器英译、情绪报告。 | 核对论文文件说明及 CC BY 4.0 注册记录。Figshare 请求未取得可读附件。原电影另循项目列出的版本获取。[注册记录](https://api.datacite.org/dois/10.6084/m9.figshare.28255745) · [项目](https://github.com/giacomohandjaras/REELMO) |
| [R215 BBBD](../catalog/reading-neuro.md#r215) | 英语科普视频、理解题和记忆题及视频同步的生理和眼动记录。 | 匿名分段读取实验 1 的 ZIP 校验成员。抽读 27 个参与者、3,286 条作答与 155 条视频级评分。逐词对齐需配准源视频。[发布](https://zenodo.org/records/19241964) · [刺激入口](https://bbbd.pythonanywhere.com/stimuli-page) |

## 筛选边界

保留了为语言问题提供了明确数据入口的 11 篇。一般感知、注意、运动、导航、临床影像和以情感或视觉为中心的其他任务留在原专题。标题出现视频或社会互动时，继续检查发布的刺激和记录对象。例如合作竞争超扫描的数据针对策略任务，MOBA 数据针对游戏与 EEG，儿童 ADHD 多模态数据围绕游戏及认知任务。三者的研究主线和已确认的观测内容均在语言资源筛选范围之外。[合作竞争](https://www.nature.com/articles/s41597-025-05774-3) · [MOBA](https://www.nature.com/articles/s41597-025-05435-5) · [ADHD 多模态数据](https://www.nature.com/articles/s41597-026-06758-7)

实读的 9 项包括一项只读到支持性文件的资源。文件级链接、摘要和校验值记在各主目录条目的核验字段。两项电影档案保留在目录，当前核验级别为「仅核对说明」。[主目录机器可读记录](../data/resources.json)
