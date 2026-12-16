---
title: Protein and genomic language models uncover the unexplored diversity of bacterial
  immunity
tags:
- Literature/GeneEditing
- 文献精读/AI分子设计
- 计算生物学/语言模型
- 微生物免疫/抗噬菌体防御
- 基因组挖掘/暗物质发掘
authors:
- Ernest Mordret*†
- Alexandre Hervé†
- Florian Tesson
- Hugo Vaysset
- Tyler Clabby
- Arthur Loubat
- Helena Shomar
- Remi Planel
- Rachel Lavenir
- Jean Cury
- Aude Bernheim*
journal: Science
year: 2026
published: '2026-04-02'
doi: 10.1126/science.adv8275
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: mordretProteinGenomicLanguage2026
zotero-key: TL7KWA73
zotero_uri: zotero://select/library/items/TL7KWA73
---

# Protein and genomic language models uncover the unexplored diversity of bacterial immunity

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/TL7KWA73)
> - **PDF 附件**：[Mordret 等 - 2026 - Protein and genomic language models uncover the unexplored diversity of bacterial immunity.pdf](file:///C:/Users/yang/Zotero/storage/TASA68RD/Mordret%20%E7%AD%89%20-%202026%20-%20Protein%20and%20genomic%20language%20models%20uncover%20the%20unexplored%20diversity%20of%20bacterial%20immunity.pdf)
> - **Citekey**：`@mordretProteinGenomicLanguage2026`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 一句话核心定位与顶刊价值
> 法国巴斯德研究所 Aude Bernheim 与 Ernest Mordret 团队在 *Science* 发表重磅研究（与同期 MIT Michael Laub 团队的 *DefensePredictor* 背靠背发表），系统构建了三套互补的深度学习框架——纯基因组语境语言模型 **ALBERT_DF**（44M）、纯蛋白质序列语言模型 **ESM_DF**（35M / 650M + LoRA）以及序列-语境跨模态对比融合模型 **GeneCLR_DF**（35M）。其中，GeneCLR_DF 在严格零同源泄漏测试集上以 **99% 精度实现 92.4% 召回率**（远超纯序列模型 ESM-650M_DF 的 58% 与传统“连坐法”防御评分），在革兰氏阳性放线菌（*Streptomyces albus*）与革兰氏阴性大肠杆菌（*Escherichia coli*）中湿实验证实 **12 个全新抗噬菌体防御系统**（最高实现 $10^3$ 倍 PFU 降低），并首次在 **32,798 个完整细菌基因组（1.23 亿蛋白）** 上绘制泛基因组细菌免疫暗物质图谱：揭示细菌基因组防御基因占比中位数跃升三倍（**0.46% → 1.53%**），预测 **239 万** 防御蛋白与 **23,370** 个操纵子簇，其中 **>85% 蛋白家族** 与 **52.7% 操纵子簇** 此前从未与免疫功能关联。

![c5p04_mordret2026_fig0_ga](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_fig0_ga.webp)

> [!info] 论文精确元数据与开源资源核对
> - **英文标题**：Protein and genomic language models uncover the unexplored diversity of bacterial immunity
> - **作者**：Ernest Mordret\*†, Alexandre Hervé†, Florian Tesson, Hugo Vaysset, Tyler Clabby, Arthur Loubat, Helena Shomar, Remi Planel, Rachel Lavenir, Jean Cury, Aude Bernheim\*（\*通讯作者；†共同第一作者）
> - **机构**：Institut Pasteur, Université Paris-Cité, CNRS UMR3525 (Molecular Diversity of Microbes); INSERM U1284 (ELIS); AgroParisTech; Institut Pasteur Bioinformatics and Biostatistics Hub
> - **期刊与卷期**：*Science*, Vol. 392, Issue 6793, eadv8275（2026 年 4 月 2 日出版；2025-01-09 投稿，2025-10-11 重投，2025-12-31 接收）
> - **DOI**：`10.1126/science.adv8275`
> - **代码与补充数据（Zenodo v2）**：`https://doi.org/10.5281/zenodo.17980978`（包含复现主结果代码与 Supplementary Tables S1–S17）
> - **交互式泛基因组防御图谱**：`https://defensefinder.mdmlab.fr/wiki/refseq_predicted`（且已将 ESM-650M_DF 选项集成至新版 DefenseFinder 软件与网页服务）
> - **同期背靠背工作**：DeWeirdt, Mahoney & Laub, *DefensePredictor: A Machine Learning Model to Discover Prokaryotic Immune Systems*, *Science* 392, eadv7924 (2026)

## 1. 研究背景与核心科学瓶颈：超越同源比对与“连坐法”的免疫暗物质

在原核生物与噬菌体长达数十亿年的军备竞赛中，细菌演化出了高度模块化的抗噬菌体免疫军火库。迄今已有超过 **200–250 个** 抗噬菌体防御系统经湿实验验证，涵盖核酸切割、流产感染、小分子第二信使信号传导、翻译阻断乃至从头基因合成等高度多样的分子机制。对基因编辑与合成生物学领域而言，细菌免疫系统正是 CRISPR-Cas、原核 Argonaute（pAgo）及各类核酸内切酶/逆转录酶工具的天然源泉 `[背景补充]`。

然而，既往大规模发掘防御系统主要依赖两大传统范式，均面临难以突破的理论与工程天花板：

1. **基于隐马尔可夫模型（HMM）的同源检索工具（如 DefenseFinder v1.3 与 PADLOC）**：在 RefSeq 全部 **32,798 个完整细菌基因组（1.23 亿条蛋白）** 中，仅收录实验验证系统的 DefenseFinder v1.3 仅检出 **521,360 条（0.40%）** 防御蛋白，而纳入部分语境预测系统的 PADLOC 也仅检出 **805,357 条（0.65%）**。这类方法只能识别已知系统的序列同源物，无法突破序列同源极限发现全新机制。
2. **基于 [[防御岛|Defense Island]] 共定位的“连坐法”防御评分（Defense Score）**：依据“关联定罪（guilt by association）”原则，统计某一蛋白家族在跨基因组邻域中与已知防御基因共现的频率（阈值 $\ge 0.18$ 在 RefSeq 检出 37,959 个家族，剔除 7,799 个核心或整合酶等非防御家族后余 **30,160 个家族，占 3.7%**）。但该方法存在两大结构性盲区：
   - **稀有蛋白盲区**：为保证统计稳定性，该方法仅适用于拥有 **>5 个同源物** 的蛋白家族，直接将泛基因组中 **约 23%** 的稀疏/低拷贝蛋白排除在发现范围之外。
   - **防御岛外与 [[可移动遗传元件|Mobile Genetic Element, MGE]] 噪音**：大量防御系统嵌套在前噬菌体、[[噬菌体卫星|Phage Satellite]] 或 [[整合子|Integron]] 内部而非经典防御岛中，导致真阳性防御得分偏低；同时，防御岛和前噬菌体内部的整合酶、转座酶等载体骨架基因极易被“连坐”误判为假阳性。

针对上述痛点，作者提出核心科学假设：防御系统在**蛋白质序列层面**（残基共进化与远缘结构域特征）与**基因组组织层面**（操纵子共线性、防御岛与 MGE 语境语法）均存在超越单一机制的通用规律；将 [[蛋白质语言模型|Protein Language Model, pLM]] 与 [[基因组语言模型|Genomic Language Model, gLM]] 相结合，可突破传统同源性壁垒，在泛基因组尺度定量勾勒细菌免疫系统的真实边界。

![c5p04_mordret2026_mech1](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_mech1.webp)

> [!tip] 原理插图导读（图 1/5）
> 本图梳理了本研究从传统统计基线（Defense Score）出发，依次构建纯基因组语境模型（ALBERT_DF）、纯蛋白质序列模型（ESM-650M_DF）直至跨模态对比融合模型（GeneCLR_DF）的完整技术演进路线。重点关注各范式在“词表可扩展性”“序列同源偏置”与“99% 精度下召回率”三个维度的互补权衡。

## 2. 核心模型与工程参数全量速查表

> [!info] 参数提取严谨性说明
> 本篇 *Science* 正文主 PDF（11 页）未内嵌独立在线补充材料（Materials and Methods、Figs. S1–S10 与 Tables S1–S17 托管于 Science 官网与 Zenodo）。下表所有数值均 100% 核对自正文文本与 Fig. 1–4 原始图表；正文未披露的底层超参数（如 LoRA 秩 $r$、具体学习率、Transformer 层数/注意力头数等）均严格标注为“原文正文未报告（详见在线 Supplementary Materials）”。

| 参数类别 / 评测维度 | Defense Score（基线） | ALBERT_DF（纯语境 gLM） | ESM-35M_DF / ESM-650M_DF（纯序列 pLM） | GeneCLR_DF（序列+语境跨模态） |
| :--- | :--- | :--- | :--- | :--- |
| **底层基础架构** | 邻域已知防御基因共现频率统计 | 压缩版 ALBERT（自定义双向注意力） | ESM2 编码器 + [[低秩自适应|Low-Rank Adaptation, LoRA]] 适配器 | 双轨对比预训练（gLM + SimCLR 启发）→ 冻结语境轨 + LoRA |
| **参数规模** | 无参数统计量 | **44M** 参数 | **35M** / **650M** 参数（LoRA 秩 $r$ 正文未报告） | **35M** 参数（语境轨微调；依赖预计算 ESM2-35M 嵌入） |
| **输入模态与表征** | 50% aa id 蛋白家族邻域共现 | 蛋白家族离散词元 + 位置 + 链向 | 原始氨基酸序列（无词表限制） | 邻域预计算 ESM2-35M 均值池化嵌入 + **核苷酸级相对位置** |
| **上下文窗口与词表** | 邻域窗口（正文未报告具体基因数） | **64 基因片段**；词表 **$2^{19}=524,288$** 家族（覆盖 89% 蛋白） | 单条蛋白序列（最大序列截断长度正文未报告） | **64 连续基因片段**；连续嵌入空间（**零离散词表上限**） |
| **预训练 / 挖掘语料规模** | RefSeq 32,798 完整基因组（1.23 亿蛋白） | 放线菌门 **10,796** 基因组（420 万家族）；**670 万片段 / 4.32 亿 tokens** | ESM2 预训练底座 + **GembaseDF**（32,798 基因组 / 1.23 亿蛋白） | Batch = **1,024 片段 × 64 基因**，掩码 25%（**16,384 掩码位/批**），InfoNCE 损失 |
| **防泄漏切分与验证目标** | 无锚点泄漏版（测试集防御基因不作锚点） | 11% 片段含防御系统（详见在线 Methods） | 同系统归同折 + MMseqs2 去跨折同源；跨亚型平均 [[受试者工作特征曲线下面积|AUROC]] 与 [[平均精度|Average Precision, AP]] | 同 GembaseDF 严格切分；跨亚型平均 AUROC 与 AP |
| **候选判定阈值（1% 测试集 FDR）** | 无法达 1% FDR，取 **≥ 0.18** | 家族均值 Logit **> 2.67** | ESM-650M_DF Logit **> 2.562** | Logit **≥ −0.742**（基因组 1.5% 先验下有效 FDR ≈ 7.5%；1% 有效 FDR 需 **> 8.17**） |
| **99% 精度下测试集召回率** | **无法达到 99% 精度**（峰值 ~88%） | 未纳入全库对比（受词表限制） | ESM-35M_DF **~15%**；ESM-650M_DF **58%** | **92.4%**（99% 精度，显著最优） |
| **DF v2.0.2 已知家族回收率** | **5%**（4,234 / 88,018） | 不适用 | **35%**（30,822 / 88,018） | **94%**（83,027 / 88,018；独占检出 56%） |
| **110 个新表征系统回溯召回** | 原文正文未报告 | 不适用 | 原文正文未报告 | **75%**（基于 DF v1.3 训练集前瞻外推） |
| **湿实验验证宿主与阳性率** | 不适用 | 白色链霉菌 *S. albus*：**6 / 8 非毒性候选（75%）**（10 测中 2 毒） | 大肠杆菌 *E. coli*：**6 / 10 候选（60%）** | 未单独做新湿实验；在整合子/防御岛复现独立新验证系统（如 DS-4） |
| **湿实验抗噬菌体保护幅度** | 不适用 | **>10²–10³ 倍** PFU 降低（12 株放线菌噬菌体） | **10²–10³ 倍** PFU 降低（12 株跨三科噬菌体） | 不适用 |

## 3. 逐层技术深剖：从基因组语法到跨模态对比融合

### 3.1 基因组语境语言模型 ALBERT_DF：无序列偏置的放线菌免疫发掘

> [!tip] 机制直觉类比：基因组的“完形填空”与城市功能区推断
> 如果将一条细菌染色体视作一条长街道，每个基因家族是一栋建筑，传统的 Defense Score 就像“只数你家隔壁有没有警察局”——若某个安保设施隐藏在商业综合体（MGE/前噬菌体）里，或者本身是全球罕见的孤本建筑（同源数 $\le 5$），简单计数便彻底失效。而 **ALBERT_DF** 则相当于用海量街景地图训练一位城市规划专家：把 64 栋连续建筑中随机遮住若干栋，要求模型根据周边建筑类型、排列顺序与门牌朝向（基因链向）做完形填空。借此，模型学到的不是简单的“是否相邻”，而是整条街区高阶的**基因组句法（Genomic Grammar）**，因此即便目标蛋白的氨基酸序列与已知防御系统毫无关系，只要它“住在典型的防御生态位语法结构中”，模型就能精准识别。

在具体工程实现上，细菌泛基因组的蛋白家族总数超过 **800 万**，远高于自然语言处理的 ~30,000 词表规模，直接构建全泛基因组离散词表会导致嵌入层参数爆炸。作者巧妙选择免疫研究高度匮乏的**放线菌门（Actinomycetota）**作为概念验证沙盒：
- 收集 **10,796 个** 放线菌基因组，经 MMseqs2 聚类为 **420 万** 个蛋白家族，截取频次最高的 **$2^{19} = 524,288$** 个家族作为词表（覆盖 89% 的放线菌蛋白，舍弃信息稀疏的 11% 罕见孤立蛋白）。
- 采用参数共享的压缩架构 **ALBERT（44M 参数，配合自定义注意力机制）**，输入长度为 **64 个蛋白家族词元**（附带位置与链方向注释），在 **670 万个基因组片段（4.32 亿 tokens）** 上进行掩码语言模型预训练。
- 在下游微调阶段，使用含防御系统（占 11% 片段）与未知片段的标注集微调二分类头，推理时对同一基因在不同滑动窗口中的正类 Logit 取均值得到基因级评分，再按蛋白家族聚合得到家族级 `ALBERT_DF` 评分。

![c5p04_mordret2026_fig1](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_fig1.webp)

> [!info] Figure 1 逐 Panel 深度拆解
> - **Panel A–B（传统 Defense Score 机制与分布）**：Panel A 直观展示某目标蛋白家族（黄色）在 4 个基因组邻域中有 3 次邻近已知防御基因（紫红），故其 Defense Score $= 3/4 = 0.75$。Panel B 显示 RefSeq 全库中非防御家族（蓝）高度集中于 0 附近，但仍有大量已知防御家族（紫红）得分接近 0，表明防御岛外系统的严重漏检。
> - **Panel C–D（ALBERT_DF 架构与得分分离度）**：基于 12k（正文精确值 10,796）放线菌基因组 64-基因片段训练后，Panel D 中防御家族与非防御家族的 `ALBERT_DF` Logit 分布呈现显著分离（右移峰值位于 2–4 区间）。在阈值 **> 2.67** 下，模型预测出 **1,930 个** 放线菌候选防御家族，其中**仅 33%** 与传统 Defense Score 预测重叠，证明模型捕获了大量高阶语境信号。
> - **Panel E（*S. albus* 湿实验验证与结构域解析）**：作者特意挑选**无 Defense Score 支持且无已知防御同源性**的 10 个候选系统（每系统合成 2 个同源物，强组成型启动子整合入白色链霉菌 *Streptomyces albus* 基因组），以 12 株跨 4 属（*Camvirus*、*Arquatrovirus*、*Janusvirus*、*Likavirus*）的 *Arquatrovirinae* 亚科噬菌体攻毒（3 次生物学重复）。剔除 2 个宿主毒性系统后，余下 8 个中有 **6 个（75%）** 将噬菌体空斑形成单位（PFU）降低 **>100 倍乃至 $10^3$ 倍**，以大地神明命名为 **Ceres、Geb、Veles、Prithvi、Ukko、Oshun**。值得注意的是，除 Oshun 含经典 DNase 域外，Prithvi（FAD 结合域）与 Ukko（色氨酸双加氧酶等四基因代谢簇）均属于代谢酶家族，而 **Geb** 更是完全无 Pfam 注释的未知功能小蛋白，直接证实纯语境模型能发现全新非典型防御机制。

### 3.2 蛋白质语言模型 ESM_DF：突破词表瓶颈与 GembaseDF 严格无泄漏基准

> [!tip] 机制直觉类比：从“查门牌号”转向“读分子结构指纹”
> ALBERT_DF 的固定词表决定了它无法扩展到拥有 800 万+蛋白家族的全细菌泛基因组。**ESM_DF** 则切换至完全正交的物理维度——蛋白质语言模型（ESM2）在大规模进化序列上自监督学习了氨基酸残基间的共进化约束与折叠动力学语法 `[背景补充]`。如果说传统 HMM/BLAST 像“精确比对身份证号（局部序列一致性）”，那么经 LoRA 微调的 ESM2 则像“根据步态、骨骼比例与微表情识别特种兵（高维嵌入流形上的生化与远缘结构特征）”，因此可以吞吐任意全新氨基酸序列，彻底消除词表上限。

为避免深度学习在蛋白质分类中最致命的**同源信息泄漏（Homology Leakage）**陷阱，作者构建了极具方法论标杆意义的 **GembaseDF** 数据集：
- **三类标签体系**（基于 32,798 个 RefSeq 基因组、1.23 亿蛋白）：
  - **阳性（Class 1）**：DefenseFinder v1.3 注释的 **521,360 条（0.41%）** 已知防御蛋白。
  - **阴性（Class 0）**：包含两部分——在 >99% 基因组中高度保守的**核心基因（1,160 万，9.4%）**，以及经筛选的**非防御 MGE 基因（140 万，1.1%）**。引入非防御 MGE 基因作为强对抗负样本至关重要，它防止模型走捷径沦为“MGE 识别器”。
  - **未标注池（Class 2）**：其余 **1.095 亿条** 蛋白作为下游发现库。
- **双重防泄漏隔离墙**：首先将**同一防御系统类型**的全部蛋白强制锁定在同一折（Train / Eval / Test）中；其次利用 **MMseqs2** 清除跨折之间的残余序列同源性，逼迫模型在测试集上面对完全未见过的防御系统类型。
- **防类别偏斜的宏平均优化**：在 **ESM2-35M** 与 **ESM2-650M** 上注入 LoRA 适配器微调（得到 `ESM-35M_DF` 与 `ESM-650M_DF`），验证集选模时并非优化全局样本加权指标，而是计算**每个防御亚型独立的 ROC 与 PR 曲线后取平均 AUROC / AP**，确保稀有防御亚型不被高频系统（如 RM、CRISPR）淹没。

![c5p04_mordret2026_fig2](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_fig2.webp)

> [!info] Figure 2 逐 Panel 深度拆解
> - **Panel A–B（GembaseDF 构建与 ESM2+LoRA 流程）**：直观呈现三类标注规模与“无跨折同源性”切割逻辑，以及单条蛋白序列经 ESM2+LoRA 输出防御性 Logit 的端到端管线。
> - **Panel C（全局测试集 Logit 分布）**：`ESM-650M_DF` 在严格零同源测试集上将非防御蛋白（蓝，峰位于 −2.5）与防御蛋白（紫红，峰位于 +3.0）清晰拉开，重叠区极窄。
> - **Panel D（按未见防御亚型展开的小提琴分布）**：横轴按平均 Logit 从高到低排列测试集所有未见亚型，虚线代表全局 99% 精度阈值（Logit = 2.562）。绝大多数亚型（如 AbiK、PARIS_I/II、pAgo 各分支、DRT_3/4/5/6、Gabija、Septu）均高居阈值之上，但 **Retron 系列（Retron_VI/XI/XII/XIII 等）与部分 PD/MqsRAC 亚型得分偏低**——这暴露了纯序列模型在缺乏操纵子上下文时的盲区。
> - **Panel E（*E. coli* 湿实验验证，6/10 阳性 = 60%）**：作者从高分未标注蛋白出发，若其处于保守基因组邻域则连同完整操纵子克隆，在 *E. coli* 中针对 12 株跨长尾科（*Siphovirus*）、肌尾科（*Myovirus*）与短尾科（*Podovirus*）噬菌体测试 10 个独立系统，**6 个系统（ESM-DF_1 至 6）呈现显著抗噬菌体活性**（最高达 $10^3$ 倍 PFU 降低）。其中既有与已知系统共享部分结构域的新组合（如 ESM-DF_6 含 ABC ATPase + OLD-like_TOPRIM，ESM-DF_5 含 Peptidase_M78 + PIN，ESM-DF_3 呈复合 `[calcineurin-CE]-[ORC/Cdc6]-[double-Carf]` 架构），也有**完全无结构同源性的全新域**（如 ESM-DF_1 携带的 **DUF7946**，却能跨三科噬菌体广谱保护）。消融分析（Fig. S4）进一步表明，即便在 ESM 嵌入空间中与训练集防御蛋白余弦距离极远（无近邻同源物）的蛋白，`ESM-650M_DF` 仍能有效区分，提示模型捕获了超越直接同源性的广义生化/进化特征。

### 3.3 跨模态对比融合模型 GeneCLR_DF：对齐“蛋白长相”与“基因组住址”

> [!tip] 机制直觉类比：多模态 CLIP/SimCLR 在基因组上的降维打击
> 纯语境模型（ALBERT_DF）受困于离散词表爆炸，纯序列模型（ESM_DF）在缺乏邻域线索时易漏检 Retron 或难辨真假同源。**GeneCLR** 的核心洞见与视觉-语言对比模型 CLIP 如出一辙 `[背景补充]`：如果用连续的预计算 ESM2-35M 向量替代离散词表，就可以把任意细菌的任意基因送入语境 Transformer；进一步地，在自监督预训练中，让**序列轨（S）**只看被遮挡基因“自己长什么样”，让**语境轨（C）**只看它“住在哪些邻居中间以及精确到碱基对的间距”，再通过 **InfoNCE 对比损失** 强制要求同一基因的“长相向量”与“住址向量”在潜空间里重合。于是，语境轨在预训练结束时就已经学会了将基因组的物理共线性翻译成蛋白质的功能语义——只需极小的 35M 参数量，即可同时坐拥无词表上限与单基因座高分辨能力！

```mermaid
flowchart LR
    A["1,024 基因组片段 × 64 连续基因"] --> B["随机掩码 25% 位置（16,384 位/批）"]
    B --> C["序列轨 S：孤立 ESM2-35M 均值池化嵌入"]
    B --> D["语境轨 C：邻域 ESM2-35M 嵌入 + 核苷酸级相对坐标"]
    C --> E["序列投影表征 s_i（64D）"]
    D --> F["Context Transformer 表征 c_i（35M 参数）"]
    E --> G["InfoNCE 对称对比损失（未见属匹配伪准确率 >44%）"]
    F --> G
    F --> H["微调阶段：孤立并冻结语境轨 C + 注入 LoRA 适配器"]
    H --> I["输入完整 64-基因窗口（GembaseDF 监督标签）"]
    I --> J["GeneCLR_DF 逐基因座防御性 Logit 输出（99% 精度 / 92.4% 召回）"]
```

![c5p04_mordret2026_mech2](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_mech2.webp)

> [!tip] 原理插图导读（图 2/5）
> 本图精确拆解了 GeneCLR 两阶段训练机制：左侧为大批量（1,024 × 64 基因、16,384 掩码位）的跨模态 InfoNCE 对比预训练，重点在于语境轨引入了**核苷酸级相对位置编码**（而非粗糙的基因序号），从而能分辨紧密偶联的共转录操纵子与松散邻域；右侧展示微调阶段如何冻结语境轨并注入 LoRA，以完整 64-基因窗口实现单基因座精准打分，并附带了测试集 1% FDR（−0.742）与真实基因组 1.5% 先验有效 FDR（~7.5%，1% 需 >8.17）的贝叶斯折算关系。

#### 关键预训练与基准定量验证结果

1. **跨属自监督泛化能力**：预训练完成后，在从未见过的细菌属中，GeneCLR 将基因序列准确匹配回其对应基因组语境的伪准确率超过 **44%**，而 16,384 选 1 的随机基线期望准确率不足 **0.01%**，证明模型深度内化了跨门类通用的细菌基因组语法。
2. **PR 曲线与消融对比（Fig. 3G）**：
   - 在 **99% 精度（Precision = 0.99）** 的极严苛工作点下，仅 **35M 参数** 的 `GeneCLR_DF`（阈值 −0.742）实现 **92.4% 召回率**；
   - 同等 99% 精度下，参数量为其 18.6 倍的 `ESM-650M_DF`（阈值 2.562）仅召回 **58%**，`ESM-35M_DF` 仅召回 **~15%**，且二者均显著优于“冻结 ESM + 线性分类器”消融基线（Fig. S9）；
   - 无锚点泄漏版 Defense Score 甚至完全无法触及 99% 精度线。
3. **系统发育树级与单基因座级高分辨解析（Fig. 3C–F）**：
   - 在 **RVT1（逆转录酶）、SMODS（第二信使合成酶）与 TIR** 三大经典蛋白域系统发育树上，所有方法均能正确排除非防御分支（如 II 型内含子 Group II Introns）；但在真实防御分支（Retron、CBASS、Thoeris）中，`ESM-650M_DF` 仅能部分回收，而 `GeneCLR_DF` 实现了近乎全分支的高敏精准覆盖。
   - 在三类典型复杂基因组语境中——未注释防御岛（*Dechloronomas* sp. A34，精准检出训练集外的新近验证系统 **DS-4**）、霍乱弧菌 El Tor **整合子**（*Vibrio cholerae* El Tor，逐一精确分辨 Ogmios、Nantosuelta、Sirona、Epona 等数十个防御基因盒）以及大肠埃希氏菌属 **前噬菌体**（*Escherichia albertii* 121_EW_A，避免像 Defense Score 那样将整段前噬菌体标红，而是精准锁定内部仅 2 个基因组成的防御热点）——`GeneCLR_DF` 展现出远超传统方法的单基因座空间分辨率。
4. **已知库回收与时间外推回溯（Fig. 3H）**：
   - 面对新版 **DefenseFinder v2.0.2** 的 **88,018 个** 已知防御蛋白家族（50% aa id），`GeneCLR_DF` 回收了 **94%（83,027 个，其中 56% 即 49,713 个为 GeneCLR_DF 独占检出）**，远超 `ESM-650M_DF` 的 **35%（30,822）** 与 Defense Score 的 **5%（4,234）**。
   - 更具说服力的**时间外推验证**：模型仅用 DefenseFinder v1.3.0 训练，此后社区新表征了 **110 个** 全新抗噬菌体系统，其中 **75%** 直接落入 `GeneCLR_DF` 的候选预测列表中。
   - 在未知蛋白池中，三类方法共检出 **615,672 个** 候选防御蛋白家族，其中 `GeneCLR_DF` 独占 **478,206 个**（加上与其他方法交集共检出 575,558 个，占全部未知候选的 **93.5%**）。

![c5p04_mordret2026_fig3](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_fig3.webp)

> [!info] Figure 3 逐 Panel 深度拆解
> - **Panel A–B**：展示 GeneCLR 双轨对比预训练与 LoRA 微调流程，以及 `GeneCLR_DF` 在 GembaseDF 测试集上的得分分布——非防御蛋白（蓝）主峰位于 −20 附近，防御蛋白（紫红）主峰位于 +10 附近，两类分布几乎完全分离。
> - **Panel C**：RVT_1、SMODS、TIR 三棵系统发育树外圈热图（由内向外：深粉=邻近已知防御系统；深红=ESM-650M_DF > 2.562；深橙=GeneCLR_DF > −0.742）。深橙圈几乎严丝合缝地包裹棕色已知防御演化支，同时在灰色非防御演化支（如 Group II Introns）保持完全静默。
> - **Panel D–F**：三类基因组区域（防御岛、整合子、前噬菌体）的四轨基因组浏览器视图（从上至下：黄=Defense Score > 0.18，橙=GeneCLR_DF > −0.742，红=ESM-650M_DF > 2.562，底层=基因组注释）。清晰印证 Defense Score 的大面积“连坐”假阳性与 GeneCLR_DF 的手术刀级基因座定位能力。
> - **Panel G–H**：Panel G 给出精确 PR 曲线及 99% 精度交点；Panel H 以面积比例韦恩图量化了 88,018 个已知蛋白家族与 615,672 个未知预测蛋白家族在三种方法间的交并集合。

![c5p04_mordret2026_mech3](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_mech3.webp)

> [!tip] 原理插图导读（图 3/5）
> 本图将 GembaseDF 的“双重防泄漏切分逻辑”（左）与四类方法的定量基准表现（右）并置呈现，尤其强调了引入 **140 万非防御 MGE 基因** 作为对抗负样本的方法学意义，以及 `GeneCLR_DF` 在 99% 精度召回率（92.4%）、DF v2.0.2 家族回收率（94%）和 110 个新系统时间外推回溯（75%）中的全面统治力。

![c5p04_mordret2026_mech4](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_mech4.webp)

> [!tip] 原理插图导读（图 4/5）
> 本图将分散在 Fig. 1E 与 Fig. 2E 中的两大跨门类湿实验验证结果整合对照：左侧为放线菌 *S. albus* 中 `ALBERT_DF` 发现的 6 个“大地神明”新系统（75% 非毒性阳性率），右侧为 *E. coli* 中 `ESM-650M_DF` 发现的 6 个新系统（60% 阳性率），完整标注了每个系统的 HHpred/Pfam 结构域组合、评分特征及跨噬菌体谱 PFU 降低倍数。

## 4. 泛基因组细菌免疫暗物质图谱：从单基因到 PAPO/PAPP 操纵子簇

由于大量抗噬菌体系统以多基因协同 [[操纵子|Operon]] 形式运作，作者设计了一套五级层次化聚簇管线（Fig. 4A），将单基因预测升维至操纵子与功能簇尺度：
1. **蛋白家族聚类**：将 32,798 个基因组的 **1.23 亿基因** 在 **50% 氨基酸一致性（aa id）** 阈值下聚为 **740 万个基因家族**；
2. **共线性配对组装**：识别泛基因组中高频共现的 **89.9 万对** 基因家族，将连续编码这些家族的区域组装为 **1,480 万个操纵子实例**；
3. **操纵子家族去冗余**：按“相同基因家族集合 + 相同基因组排列顺序”去冗余为 **130 万个操纵子家族**；
4. **嵌入空间二次聚簇**：为逼近 DefenseFinder 亚型分辨率，在 **ESM-35M 嵌入空间** 进行比对聚类，归并为 **67.2 万个操纵子簇**；
5. **1% 测试集 FDR 筛选与社区命名**：按阈值筛选防御单元并建立公开编目——预测防御操纵子簇命名为 **PAPO（Predicted AntiPhage Operons，PAPO1 至 PAPO12319）**，未归入操纵子的潜在单基因防御家族命名为 **PAPP（Predicted AntiPhage Proteins，PAPP1 至 PAPP576641）**，另有含至少 1 个已知防御基因的 VAPO 与 VAPP。

![c5p04_mordret2026_fig4](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_fig4.webp)

> [!info] Figure 4 逐 Panel 深度拆解
> - **Panel A–B（五级聚合管线与多尺度多样性扩容）**：在 5 个粒度层级上，预测防御元件规模分别为：**2,394,553 条蛋白**、**256,846 个操纵子**、**678,133 个蛋白家族（其中 85% 仅由 ESM_DF / GeneCLR_DF 新预测）**、**44,991 个操纵子家族（45% 即 19,716 个未表征）**、**23,370 个操纵子簇（52.7% 即 12,319 个完全未表征）**。需注意，作者将“只要含任意 1 个已知防御基因的操纵子”均保守归类为已表征，因此 52.7% 实际上是未知多基因组合的下界估计。
> - **Panel C（PAPO 交互式 UMAP 免疫景观）**：使用 GeneCLR 的**序列轨（S）**将每个代表性操纵子中的基因映射至 **64 维向量空间** 并沿操纵子均值池化，再经 UMAP 投影为 2D 图谱（放大区示出紧邻 CBASS 的无 Pfam 簇 PAPO 3236 与含 DUF2381-Kinase-Kinase 架构的 PAPO 3456）。
> - **Panel D–E（基因组防御占比与属级演化规律）**：每个细菌基因组用于防御的基因比例中位数从既往 DefenseFinder 的 **0.46%** 翻三倍跃升至 **1.53%**。在基因组数 $\ge 100$ 的属中，新预测防御占比与已知占比呈显著正相关（$y = 1.36x + 0.6,\ r = 0.58$）：幽门螺杆菌（*Helicobacter pylori*）高达 **6.5%**，而专性胞内寄生菌沙眼衣原体（*Chlamydia trachomatis*）接近 **0%**；链霉菌属（*Streptomyces*）与黄杆菌属（*Flavobacterium*）等低研究度属获益尤为显著。
> - **Panel F（MGE 载体富集规律）**：全库仅 **7.6%** 细菌基因位于已检测 MGE 内，而 DefenseFinder 已知防御基因达 **17.7%**，ESM-650M_DF 为 **19.7%**，GeneCLR_DF 进一步升至 **23.5%**（超过基因组背景 3 倍）。在特定载体中，预测编码防御系统的**噬菌体卫星比例从 23.5% 翻倍至 47.1%**，**整合子基因中约 25% 承担防御功能**。
> - **Panel G–J（三层未表征分子暗物质）**：
>   - *第一层（已知防御域的未知变体，Panel G–H）*：研究透彻的 RVT1 已有 86.1% 归属已知系统，但 **SIRim（74%）、TIR（83%）、HEPN（94%）与 CHAT（97%）** 的绝大多数预测家族仍属未知机制（Panel H 示出 PAPO_5805、PAPO_6790、PAPO_5243 等新型多域组合）。
>   - *第二层（全新防御相关 Pfam 域扩展，Panel I [[稀有度曲线|Rarefaction Curve]]）*：在出现频次 $\ge 5$ 个预测家族的 Pfam 中，DefenseFinder 仅涵盖 **934 个**，ESM_DF 扩至 **1,351 个**，GeneCLR_DF 跃升至 **3,154 个**（约占全部 20,795 个 Pfam 域的 **15%**）；而在蛋白家族尺度上稀有度曲线远未饱和（Fig. S10）。
>   - *第三层（完全无 Pfam 注释暗物质，Panel J）*：超过 **400,000 个** 预测防御蛋白家族缺乏任何 Pfam 结构域注释（不足 5% 见于 DefenseFinder），更有超过 **3,500 个** 操纵子家族全体成员均无已知 Pfam。

![c5p04_mordret2026_mech5](../attachments/Zotero/mordretProteinGenomicLanguage2026/c5p04_mordret2026_mech5.webp)

> [!tip] 原理插图导读（图 5/5）
> 本图全景汇总了第 4 节的泛基因组图谱工程与四大生态学发现：顶部为从 1.23 亿基因到 PAPO/PAPP 目录的五级聚类漏斗，底部三栏分别量化了基因组防御占比 3.3 倍扩容、MGE（卫星病毒/整合子）富集倍增以及“已知域变体—新防御 Pfam—无 Pfam 暗物质”三层分子多样性结构。

## 5. 批判性讨论、局限性与计算生物学启示

> [!warning] 方法学边界与审慎解读（作者自述 + 批判性评述）
> 1. **类别先验偏移与有效 [[假发现率|False Discovery Rate, FDR]] 校正**：GembaseDF 测试集的正样本比例为 **13%**，因此在该测试集上标定的 1% FDR 阈值（GeneCLR_DF Logit = −0.742）外推到真实细菌基因组（防御基因真实先验约 **1.5%**）时，依据贝叶斯定理，**有效 FDR 会放大至 ~7.5%**；若实验筛选需要严格 1% 有效 FDR，必须将阈值大幅收紧至 **Logit > 8.17**。作者坦承此类模型本质上是**高召回率发现排序引擎**，而非概率校准的二分类器。
> 2. **潜在混杂特征与假阳性膨胀风险**：深度语言模型仍可能部分依赖“核心基因 vs 移动/可塑基因”的广义统计特征（如序列进化速率、邻域基因流动态性），从而在测试集上略微高估泛化性能，并在蛋白家族稀有度曲线（Fig. S10）中因序列高度分化或稀有假阳性而造成“永不饱和”的表观膨胀。
> 3. **异源表达与噬菌体谱局限**：在 *S. albus* 验证中，使用强组成型启动子表达外源系统导致 2/10 系统产生宿主毒性，且部分阳性系统的抗噬菌体谱高度相似，可能受限于目前 *S. albus* 可用噬菌体全部归属 *Arquatrovirinae* 亚科或非生理过表达效应。此外，论文核心模型 `GeneCLR_DF` 本身未开展独立一轮新克隆湿实验，其实验公信力主要通过复现独立新验证系统（如 DS-4 与整合子防御盒）及 110 个新系统 75% 回溯率间接确证。
> 4. **宏基因组暗物质尚未纳入**：本研究仅覆盖 RefSeq 32,798 个完整测序细菌基因组，尚未触及占微生物界绝大多数的未培养门类与宏基因组拼接片段（MAGs/contigs）——随着宏基因组纳入，细菌免疫暗物质规模必将进一步扩大。

### 对基因编辑工具挖掘与 AI 分子计算的工程启示 `[背景补充]`

- **连续 pLM 嵌入 + 核苷酸级语境注意力 = 基因挖掘的最优范式**：在寻找新型基因编辑工具（如 CRISPR、pAgo、IS110/IS1111 RNA 引导转座子、逆转录酶/引导编辑元件）时，单纯用 pLM 容易陷入已知同源家族的局部最优，而单纯用离散家族 gLM 无法跨越宏基因组词表爆炸。GeneCLR 的“预计算轻量 pLM 嵌入 + 核苷酸级精确间距 + 对比学习预训练 + LoRA 微调”范式以极低参数量（35M）打通了序列与操纵子语法，可直接迁移至任意原核功能元件挖掘任务。
- **对抗负样本设计的决定性作用**：将 140 万非防御 MGE 基因显式纳入负样本，是避免模型将转座酶/整合酶误判为功能效应蛋白的关键工程技巧，对所有依赖“基因组岛/MGE 共定位”的生信分类器具有普适借鉴意义。

## 6. 高阶精读自测题（含折叠解析）

### 题目 1：为什么仅 35M 参数的 GeneCLR_DF 能在 99% 精度下以 92.4% 召回率碾压参数量达 650M 的 ESM-650M_DF（58%）？

> [!success]- 点击展开深度解析
> 核心原因在于**信号模态的正交互补与表示空间的有效对齐**：
> 1. **纯序列模型的固有盲区**：ESM-650M_DF 只能孤立读取单条蛋白序列，尽管其 650M 参数能捕获丰富的远缘同源与残基共进化信息，但对于序列高度分化、缺乏经典催化域（如许多 Retron 亚型、无 Pfam 小蛋白）或在非防御与防御分支间序列高度相似的蛋白家族，单凭序列无法在 99% 极高精度下实现高召回。
> 2. **跨模态对比学习的信息增益**：GeneCLR 借助预计算的 ESM2-35M 嵌入彻底消除了 ALBERT_DF 的离散词表瓶颈，并在预训练阶段用 InfoNCE 损失强制将“核苷酸级基因组邻域表征（语境轨 C）”与“孤立蛋白序列嵌入（序列轨 S）”对齐。微调时，GeneCLR_DF 同时看到目标基因自身的 ESM2-35M 嵌入以及上下游 63 个邻域基因的嵌入与精确碱基间距，从而把“蛋白长相”与“操纵子/防御岛/整合子住址”联合编码。由于细菌防御系统的序列特征与基因组语境特征近似正交，跨模态融合带来了远超单纯堆砌序列模型参数量（35M → 650M）的性能跃迁。

### 题目 2：为何 GeneCLR_DF 在测试集上标定为 1% FDR 的阈值（Logit = −0.742），在全细菌基因组扫描时有效 FDR 会上升至约 7.5%？请从贝叶斯视角给出定量推导。

> [!success]- 点击展开深度解析
> 设阳性（真实防御基因）的先验概率为 $\pi = P(Y=1)$，模型灵敏度（召回率）为 $TPR = P(\hat{Y}=1 \mid Y=1)$，假阳性率为 $FPR = P(\hat{Y}=1 \mid Y=0)$。根据贝叶斯定理，假发现率 $FDR$ 与先验比（Odds）满足：
> $$\frac{FDR}{1 - FDR} = \frac{1 - \pi}{\pi} \cdot \frac{FPR}{TPR}$$
> 1. **在 GembaseDF 测试集上**：正样本先验 $\pi_{\text{test}} = 0.13$，则阴阳性先验比 $\frac{1 - \pi_{\text{test}}}{\pi_{\text{test}}} = \frac{0.87}{0.13} \approx 6.692$。当 $FDR_{\text{test}} = 0.01$ 时，似然比 $\frac{FPR}{TPR} = \frac{0.01/0.99}{6.692} \approx 1.509 \times 10^{-3}$。
> 2. **外推至真实细菌基因组**：若真实防御基因占比 $\pi_{\text{genome}} = 0.015$，则阴阳性先验比剧增至 $\frac{0.985}{0.015} \approx 65.67$（约放大 9.8 倍）。代入同一似然比得：
> $$\frac{FDR_{\text{eff}}}{1 - FDR_{\text{eff}}} \approx 65.67 \times 1.509 \times 10^{-3} \approx 0.0991 \implies FDR_{\text{eff}} \approx 9.0\% \text{（原文在实测分布下估算为 }\sim 7.5\%\text{）}$$
> 这提醒我们在基因组尺度应用深度学习分类器时，绝不能直接照搬平衡或半平衡测试集的 Precision/FDR 数值，必须依据真实先验重新校准决策阈值（如原文指出真正 1% 有效 FDR 需将阈值提升至 Logit > 8.17）。

### 题目 3：如果将本论文框架迁移至“发掘新型 RNA 引导转座酶/核酸酶（如 IS110/IS1111 或未知 CRISPR 变体）”，在数据集构建与负样本设计上应如何借鉴 GembaseDF 的核心策略？

> [!success]- 点击展开深度解析
> 可直接复用三大防泄漏与抗混杂工程设计：
> 1. **系统/家族级分组防泄漏切分**：不能按随机序列切分（Random Split），而应将同一亚家族或同一转座子家族的全部成员强制归入同一折，再用 MMseqs2（如 30%–50% 序列一致性）清除跨折残余同源性，才能真实检验模型跨同源极限的“发现力”而非“记忆力”。
> 2. **构建强对抗负样本（Hard Negatives）**：正如 GembaseDF 在核心基因外专门加入 140 万非防御 MGE 基因以防模型退化为“MGE 识别器”，挖掘 RNA 引导转座酶时，必须将**经典非 RNA 引导的转座酶（如 DDE 转座酶、普通丝氨酸/酪氨酸重组酶、IS 元件骨架蛋白）**显式作为硬负样本，迫使模型学习真正区分“RNA 引导催化机制与非编码 RNA 邻域语法”的特异性信号。
> 3. **核苷酸级邻域与操纵子级二次聚簇**：采用 GeneCLR 式的核苷酸级相对位置编码（可精准捕捉转座酶旁侧紧邻的非编码引导 RNA 间隔区长度特征），并在单基因预测后引入类似 PAPO 的共线性操纵子组装与嵌入空间聚类，避免高冗余同源拷贝淹没真正的新型架构。

---

## PDF 高亮批注同步区

```zotquery
views:
  - type: annotations
    name: Annotations
    from: annotations
    filters: item == this.item
    sort:
      - property: attachment.dateAdded
        direction: ASC
      - property: sortIndex
        direction: ASC
```
