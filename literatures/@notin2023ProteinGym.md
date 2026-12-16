---
title: "ProteinGym: Large-Scale Benchmarks for Protein Fitness Prediction and Design"
tags:
  - Literature/ProteinDesign
authors:
  - "Pascal Notin"
  - "Aaron Kollasch"
  - "Daniel Ritter"
  - "Lood Van Niekerk"
  - "Steffanie Paul"
  - "Han Spinner"
  - "Nathan Rollins"
  - "Ada Shaw"
  - "Rose Orenbuch"
  - "Ruben Weitzman"
  - "Jonathan Frazer"
  - "Mafalda Dias"
  - "Dinko Franceschi"
  - "Yarin Gal"
  - "Debora Marks"
journal: "Advances in Neural Information Processing Systems 36"
year: 2023
published: 2023
doi: "10.52202/075280-2810"
status: "精读完成"
related:
  - "[[@lin2023Evolutionaryscale]]"
  - "[[@madani2023Large]]"
  - "[[@dauparas2022Robust]]"
  - "[[@huang2016Coming]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.5 核心评测基准（Benchmarks）"
citekey: notin2023ProteinGym
zotero-key: GURCVCZI
zotero_uri: zotero://select/library/items/GURCVCZI
---

# ProteinGym: Large-Scale Benchmarks for Protein Fitness Prediction and Design

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/GURCVCZI)
> - **PDF 附件**：[GURCVCZI.pdf](zotero://open-pdf/library/items/GSU4DASG)
> - **Citekey**：`@notin2023ProteinGym`
> - **发表期刊与年份**：*Advances in Neural Information Processing Systems 36 (NeurIPS Datasets and Benchmarks Track)*，2023；DOI `10.52202/075280-2810`

---

> [!abstract] 文献核心速览（Executive Summary）
> **解决的核心痛点**：蛋白质机器学习模型（蛋白语言模型、MSA 共进化模型、逆向折叠结构模型等）呈井喷式发展，但过去各研究常在零散、小规模（1–42 个实验）且预处理不统一的实验数据集上各自评测。由于同一模型在不同蛋白家族、不同实验测定表型上的表现波动极大，缺乏大规模、统一、无泄漏的“金标准”基准使得跨子领域横向比较几乎不可能。
>
> **核心贡献**：牛津大学 Yarin Gal 课题组与哈佛医学院 Debora S. Marks 课题组联合推出 **ProteinGym v1.0**——迄今最具影响力的蛋白质适应度预测与设计统一评测套组：
> 1. **前所未有的数据规模与双真值体系**：整合 **217 个替换（Substitutions）DMS 实验（2.4M 突变体）** 与 **66 个插入/缺失（Indels）DMS 实验（289k / ~0.3M 突变体）**，辅以 **2,525 个人类基因（63k 替换变异）** 与 **1,555 个人类基因（3k 短 Indel 变异）** 的 ClinVar/gnomAD 临床专家注释，去重后共覆盖 **3,422 个唯一蛋白、270 万（2.7M）个突变体**。
> 2. **四大基准赛道与防泄漏划分**：同时覆盖 **Zero-shot（零样本）** 与 **Supervised（监督学习）** 两大训练范式，以及 **Substitutions** 与 **Indels** 两大突变类型；在监督学习赛道引入 **Random / Modulo / Contiguous** 三种 5 折交叉验证划分，彻底揭露并阻断“同位点信息泄漏”。
> 3. **兼顾“变异效应预测”与“蛋白质设计”的双目标指标体系**：零样本赛道采用 5 项指标——面向全局排序与二分类的 **Spearman $\rho$、AUC、MCC**，以及面向蛋白质工程顶部优中选优的 **NDCG@10%、Top 10% Recall**，并采用按五大功能类别等权的“校正均值（Corrected Average）”防止热稳定性等大类主导总榜。
> 4. **跨子领域 70+ 基准模型统一评测**：将对齐共进化模型（GEMME, EVE, DeepSequence）、纯序列蛋白语言模型（ESM-1b/1v/2, ProGen2, RITA, CARP, VESPA）、逆向折叠结构模型（ESM-IF1, MIF-ST, ProteinMPNN）、融合模型（TranceptEVE, Tranception, MSA Transformer）、监督模型（ProteinNPT 及嵌入/OHE 回归）与临床预测器（ClinPred, MetaRNN, REVEL 等）纳入同一代码库横向对比，揭示了各模型家族在 MSA 深度、功能表型、物种、突变深度上的深刻互补规律。

## 1. 研究背景与核心科学问题

### 1.1 为什么蛋白质适应度预测需要“ImageNet 级”基准？

**物理与工程直觉**：蛋白质的功能多样性由其氨基酸序列唯一编码——仅仅一条 64 个残基的短肽，其理论序列空间就高达 $20^{64} \approx 1.8 \times 10^{83}$，已经超过了可观测宇宙的原子总数（原文 §1）。在过去二十年高通量测序爆发的背景下，人类在自然界中观测到的序列依然只是这片浩瀚宇宙中极小且高度偏倚的一隅。蛋白质设计的核心任务，是在这片组合爆炸的序列空间里学习从**基因型（Genotype，氨基酸序列/结构）**到**表型（Phenotype，分子功能或生物体适应度）**的映射——即**适应度景观（Fitness Landscape）**。

然而，在 ProteinGym v1.0 诞生之前，计算生物学与 AI 蛋白质领域的评测面临三重结构性困境：
1. **基准碎片化与规模过小**：早期的多任务表征基准（如 **TAPE**、**ProteinGLUE**、**PEER**）主要评估下游表征迁移能力，但在适应度预测上仅包含 0–3 个实验（例如 TAPE 仅含 GFP 荧光与蛋白稳定性，ProteinGLUE 不含直接适应度任务，PEER 仅含 3 个适应度相关实验）。而专攻适应度的早期合集如 **EVmutation (Hopf et al., 2017)** 仅含 26–28 个替换实验，**DeepSequence (Riesselman et al., 2018)** 仅含 38–42 个替换实验，**FLIP (Dallago et al., 2021)** 虽设计了严谨的半监督划分但仅覆盖 3 个实验。
2. **跨蛋白家族的剧烈方差**：同一模型在某一个酶催化实验上排名第一，换到另一个病毒蛋白或热稳定性实验上可能垫底。小样本基准极易导致“过拟合排行榜”和以偏概全的结论。
3. **子领域壁垒与指标错位**：做临床致病性预测（ClinVar）、做进化共变（DCA/EVE）、做大语言模型（ESM/ProGen2）和做从头结构设计/逆向折叠（ProteinMPNN/ESM-IF1）的四个社区长期各用各的数据集、各看各的指标，缺乏统一接口的横向实证比较。

> [!info] 历史演进坐标：从 EVmutation 到 ProteinGym v1.0（Table A1）
> ProteinGym 并非凭空诞生，而是 Marks 实验室历时六年（2017–2023）持续策展的集大成之作。下表精确汇总原文 **Table A1** 中的四代基准演进数据：

| 类别与维度 | 突变类型 | 指标 / 设置 | EVmutation (2017) | DeepSequence (2018) | ProteinGym v0.1 (2022) | **ProteinGym v1.0 (2023)** |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **DMS 实验** | Substitutions | 实验数 (突变体数) | 26 (0.1M) | 38 (0.7M) | 87 (1.6M) | **217 (2.4M)** |
| **DMS 实验** | Indels | 实验数 (突变体数) | 0 (0k) | 0 (0k) | 7 (270k) | **66 (289k)** |
| **临床数据集** | Substitutions | 基因数 (变异数) | 0 | 0 | 0 | **2,525 (63k)** |
| **临床数据集** | Indels | 基因数 (变异数) | 0 | 0 | 0 | **1,555 (3k)** |
| **训练范式** | Substitutions | Zero-shot | ✓ | ✓ | ✓ | **✓** |
| **训练范式** | Indels | Zero-shot | - | - | ✓ | **✓** |
| **训练范式** | Substitutions | Supervised | - | - | - | **✓** |
| **训练范式** | Indels | Supervised | - | - | - | **✓** |
| **基准模型数** | Substitutions | Zero-shot | 5 | 3 | 9 | **42** *(Table A5 实测 50 个)* |
| **基准模型数** | Indels | Zero-shot | 0 | 0 | 3 | **20** *(Table A14 实测 23 个)* |
| **基准模型数** | Substitutions | Supervised | 0 | 0 | 0 | **9** *(Table A10 含无增强共 10 个)* |
| **基准模型数** | Indels | Supervised | 0 | 0 | 0 | **3** |
| **评测指标数** | - | Zero-shot | 2 | 3 | 3 | **5** |
| **评测指标数** | - | Supervised | 0 | 0 | 0 | **2** |

> [!warning] 原文数据精准核查提示（避免二手资料混淆）
> 社区中常流传“ProteinGym 有 74 个 Indel DMS 实验”或“包含 PoET、SaProt 等模型”，这些其实是论文发表后 **proteingym.org 官网持续在线迭代版本** 的数字。严格核对本篇 **NeurIPS 2023 原文（ProteinGym v1.0）**：
> - **DMS Substitutions** 精确为 **217 个实验（2.4M 突变体）**；
> - **DMS Indels** 精确为 **66 个实验（289k，正文约称 0.3M 突变体）**；
> - **PoET** 与 **SaProt** **原文未报告**（尚未纳入 2023 年论文的原始基准表）。本笔记所有量化数字均 100% 锚定原论文正文与附录表格。


## 2. ProteinGym v1.0 三层架构与数据集全景剖析

### 2.1 全文核心图表索引

为了便于系统化查阅，下表整理了本篇论文（含正文与附录）全部 5 张原图与本笔记配套制作的 3 张核心原理插图：

| 编号 | 文件名 | 类型 | 原文位置 | 核心内容与教学价值 |
| :---: | :--- | :---: | :---: | :--- |
| **图 1** | `assets/fig1_proteingym_overview.webp` | 文献原图 | Page 3, Fig. 1 | ProteinGym 三层架构（Data / Model / Analytics）总览 |
| **插图 1** | `assets/concept1_proteingym_matrix.webp` | 自制原理图 | 对应 §3 | ProteinGym v1.0 四大评测矩阵与五大生物物理功能全景 |
| **插图 2** | `assets/concept2_cv_splits_leakage.webp` | 自制原理图 | 对应 §4.2 | 监督学习三大防泄漏划分机制（Random / Modulo / Contiguous）对比 |
| **插图 3** | `assets/concept3_zeroshot_scoring_complementarity.webp` | 自制原理图 | 对应 §4.1 & §5 | 零样本对数似然比物理直觉与四大模型家族功能互补图解 |
| **图 2** | `assets/fig2_baselines_comparison.webp` | 文献原图 | Page 10, Fig. 2 | Panel A 临床 vs 人类 DMS 对比；Panel B 中位 NDCG@10% vs Spearman |
| **图 A1** | `assets/figA1_model_clustering_ndcg.webp` | 文献附录图 | Page 35, Fig. A1 | 50 个零样本替换模型按 NDCG@10% 性能向量的层次聚类热图 |
| **图 A2** | `assets/figA2_indel_library_vs_designed.webp` | 文献附录图 | Page 36, Fig. A2 | 零样本 Indel 模型在无偏文库（Library）vs 设计序列（Designed）的表现对比 |
| **图 A3** | `assets/figA3_indel_dms_vs_clinvar.webp` | 文献附录图 | Page 37, Fig. A3 | 零样本 Indel 模型在 ClinVar+gnomAD (AUC) vs DMS (Spearman) 的联合表现 |

### 2.2 Figure 1 深度解剖：ProteinGym 三层架构总览

![Figure 1: ProteinGym benchmarks 三层架构总览](../attachments/Zotero/notin2023ProteinGym/fig1_proteingym_overview.webp)

**逐层解剖（Figure 1）**：
1. **顶层——数据层（Data Layer）**：
   - **双真值来源（2 sources of ground truth）**：左侧展示高通量深度突变扫描（**DMS assays**, 250+ proteins，精确为 217 Sub + 66 Indel = 283 个实验）与人类专家注释临床变异库（**Clinical datasets**, 3k+ genes，精确为 2,525 Sub + 1,555 Indel 基因）。二者高度互补：DMS 单蛋白通量极高（数千至数万突变体）、定量连续、无临床标签循环性，但覆盖蛋白种类有限；临床数据集覆盖数千个人类致病基因，贴近医学诊断，但单蛋白变异稀疏（替换中位数 6 个/蛋白，Indel 中位数仅 1 个/蛋白）。
   - **双突变类型（2 types of mutations）**：右侧以实际氨基酸序列片段直观对比 **2.4M Substitutions**（单点/多位点氨基酸替换，序列长度不变）与 **300k Indels**（精确 289k，包含缺失 `---` 与插入 `H`/`AS`，序列长度改变，直接改变蛋白主链骨架几何）。
2. **中层——模型层（Model Layer）**：
   - **70+ 基准模型（70+ baselines）**：横跨四大技术路线——对齐共进化模型（Site-independent, DCA, EVE）、蛋白语言模型（ESM, ProGen2, Tranception）、逆向折叠模型（ProteinMPNN, ESM-IF1）以及临床变异预测器（ClinPred, PolyPhen-2）。
   - **双训练范式（2 training regimes）**：右侧直观区分 **Zero-shot**（训练时只看无标签自然序列，测试时直接输出适应度分数）与 **Supervised**（训练时输入带实验数值标签的突变体如 `0.9`, `1.1`, `0.8`，测试时预测未见突变体的定量适应度）。
3. **底层——分析层（Analytics Layer）**：
   - **5 大性能指标（5 performance metrics）**：明确解耦为“适应度预测”（Spearman, AUC, MCC）与“蛋白质设计”（Top-k recall, NDCG）两大应用场景。
   - **4 维深度切片（4 performance deep dives）**：沿 **MSA 深度**（High / Medium / Low）、**突变深度**（Singles / Triples / Five+）、**物种分类（Taxa）**（Viruses / Humans / Other Eukaryotes / Prokaryotes）与 **测定表型（Assayed Phenotype）**（Activity / Binding / Stability / Expression / Organismal Fitness）四大轴线进行细粒度诊断。

### 2.3 四大评测矩阵与五大生物物理功能分类

![原理插图1：ProteinGym v1.0 四大评测矩阵全景与五大功能维度](../attachments/Zotero/notin2023ProteinGym/concept1_proteingym_matrix.webp)

> [!tip] 原理插图导读（图解 ProteinGym v1.0 全景架构）
> 本图将 ProteinGym v1.0 的核心数据与赛道结构浓缩为“左-中-右”三段式全景：
> - **左侧（双真值来源）**：清晰呈现 DMS（217 Sub / 2.4M 突变体；66 Indel / 289k 突变体）与 Clinical（2,525 Sub 基因 / 63k 变异；1,555 Indel 基因 / 3k 变异）的精确体量。
> - **中间（2×2 核心评测矩阵）**：将突变类型（Substitutions vs. Indels）与训练范式（Zero-Shot vs. Supervised）正交组合，构成 ProteinGym 的四大核心赛道。注意 Indel 赛道由于长度可变，绝大多数基于固定坐标系的对齐模型与掩码语言模型（MLM）均无法直接打分。
> - **右侧（五大非重叠生物物理功能维度）**：每个 DMS 实验被严格归入唯一主类，其中 **Organismal Fitness（77 Sub）** 与 **Stability（66 Sub, 55 Indel）** 占比最高。正因为各类别实验数量极不均衡（如 Binding 仅 14 个，而 Stability 高达 66 个），ProteinGym 才在总分汇总时强制采用“先类内平均、再五类等权平均”的 **Corrected Average（校正均值）**。

#### 数据集精确统计与策展标准（Table 1, Table A2, Table A3, Table A4）

**1. 总体规模（Table 1）**：

| 数据集类型 | 描述 | 突变类型 | 蛋白 / 基因数 | 突变体数 |
| :--- | :--- | :--- | :---: | :---: |
| **DMS** | 高通量深度突变扫描实验，定量测定突变功能效应 | Substitutions | **217** | **2.4M** |
| **DMS** | 高通量深度突变扫描实验（含 Tsuboyama 折叠稳定库） | Indels | **66** | **0.3M** *(精确 289k)* |
| **Clinical** | 专家策展的人类基因临床致病性注释（ClinVar + gnomAD） | Substitutions | **2,525** | **63k** *(中位 6/蛋白)* |
| **Clinical** | 短 Indel（≤3 aa）致病变异与人群常见良性伪对照 | Indels | **1,555** | **3k** *(中位 1/蛋白)* |
| **去重总计** | 跨数据集按唯一蛋白去重（deduped across datasets） | 全部 | **3,422** | **2.7M** |

**2. DMS 实验的六大准入标准与 Tsuboyama 稳定性库特殊处理（Appendix A.3.1）**：
作者在筛选纳入 ProteinGym 的 DMS 实验时坚持 6 项硬标准：（1）数据公开可获取；（2）高实验通量；（3）实验重复间噪声水平可控；（4）实验动态范围充足；（5）实验类型（筛选/富集等）能否反映进化约束；（6）仅限编码区氨基酸替换或 Indel（排除 UTR、tRNA、启动子等非编码调控区变异）。
- **大型热稳定性数据集的防偏倚过滤**：Tsuboyama et al. (2023) 的 Mega-scale 热稳定性数据集包含 331 个天然短结构域（Dataset #5）。作者将其映射至 UniProt ID 后，剔除了“所有测试进化模型 Spearman 均低于 0.2”的数据集（认为这些实验中缺乏足够的进化适应度信号，无法有效区分模型优劣），最终保留了 **65 个短结构域（40–72 aa）**。这 65 个结构域在替换实验中几乎每个位点有 14–19 种突变（覆盖率 99%+，其中 52 个含多位点突变），在 Indel 实验中每个位点包含缺失、Gly 插入和 Ala 插入。

**3. 五大功能分类边界消歧规则（Table A2 & Appendix A.3.1）**：

| 功能分类 | 替换实验数 | Indel 实验数 | 生物物理定义与实验判定规则 |
| :--- | :---: | :---: | :--- |
| **Activity（活性）** | **43** | **3** | 直接或间接测定催化活性/生化活性（含检测酶产物或活性报告基因的 FACS，如 `OXDA_RHOTO`, `PPARG_HUMAN`；或人工偶联酶活的细胞生长实验如 `SRC_HUMAN`, `MET_HUMAN`）。 |
| **Binding（结合）** | **14** | **0** | 测定与配体、受体或结合伴侣的亲和力（如标记结合伴侣的 FACS：`ACE2_HUMAN`, `GCN4_YEAST`；或人工偶联结合的生长实验 `RASK_HUMAN`）。 |
| **Expression（表达）** | **17** | **2** | 测定细胞内或细胞表面蛋白表达量/丰度（直接荧光标记目标蛋白的 FACS，如 `NUD15_HUMAN`, `OPSD_HUMAN`；注：蛋白丰度高度依赖折叠稳定性，其他文献常将 `PRKN_HUMAN`, `PTEN_HUMAN` 归为稳定性，此处统一按直接读出归为表达）。 |
| **Organismal Fitness（生物体适应度）** | **77** | **6** | 测定突变对细胞/病毒/生物体生长速率或存活率的影响（典型为天然功能互补生长实验）。 |
| **Stability（稳定性）** | **66** | **55** | 直接测定蛋白质热稳定性/折叠自由能（主力来自 Tsuboyama et al., 2023 的 65 个短域等）。 |
| **合计** | **217** | **66** | **非重叠主类划分，总分计算时五大类各占 20% 权重**。 |

**4. Indel 数据集的“无偏文库 vs. 模型设计”二分法（Table A3）**：
作者敏锐地发现 Indel DMS 实验的突变来源截然不同，将其拆分为两类：
- **无偏突变文库（Library / Randomization）**：共 9 组代表来源，包括 AAV randomization (24,909)、$\beta$-Lac (4,751)、Kir2.1 (10,502)、MtrA (331，固定深度 8)、PTEN (314)、TP53 (341)、amyloid $\beta$ (2,354，深度达 1–39)、OCT1 (543)、Tsuboyama (14,280)。
- **自然插值与模型设计序列（Designed / Natural）**：包括模型设计的 AAV (225,998，平均深度 13.9，最大 37)、分支酸变位酶 CM (3,074，平均深度高达 68.9，最大 82) 以及天然序列间插值的 HIS3 (6,102，平均深度 8.4)。这类序列偏向天然序列分布，突变深度极大，导致模型在两类 Indel 数据上的表现出现戏剧性反转（详见 §4.3）。

**5. 临床数据集构建与伪对照机制（Appendix A.3.2）**：
- **Clinical Substitutions**：沿用 EVE (Frazer et al., 2021) 流程并修正 GRCh38 坐标映射错误，保留 ClinVar 中具有至少 1 星临床证据（提供判定标准）的 Pathogenic/Likely Pathogenic (P/LP) 与 Benign/Likely Benign (B/LB) 变异，规模从 EVE 论文的 42k 扩增至 **63k（2,525 个基因）**。
- **Clinical Indels**：2023 年 2 月 6 日从 ClinVar 检索框内 Indel（inframe deletion/insertion/indel）共 18,407 条，清洗无效氨基酸、重复序列、移码和终止密码子后剩 17,039 条（92.5%）；进一步剔除 80%+ 的意义未明变异（VUS）、限定基因至少含 1 条 P/LP 且长度 **$\le 3$ 个氨基酸**（占框内 Indel 的 80%+），最终仅余 2,090 条（330 良性、1,760 致病，致病占比高达 84%）。由于 ClinVar 良性 Indel 严重不足，作者于 2023 年 2 月 8 日引入 **gnomAD v2.1.1 (GRCh38 liftover)**（含 125,748 例外显子组与 15,708 例基因组）中的常见框内 Indel（$\le 3$ aa）共 **839 条** 作为良性伪对照（pseudocontrols），最终组成 1,760 致病 + 839 良性伪对照 $\approx$ 3k 临床 Indel 基准。

> [!warning] 原文内部细节核对（gnomAD 伪对照等位基因频率阈值）
> 精读核对发现一个细微的原文表述差异：正文 **§3.2（Page 5）** 描述 gnomAD 常见 Indel 伪对照的筛选阈值为 `allele frequency > 5%`，而附录 **A.3.2（Page 31）** 写为 `allele frequency > 0.5%`。由于最终保留的 gnomAD 常见短 Indel 明确报告为 839 条，读者复现时应以开源代码库中的预处理脚本为准。


## 3. 评测框架与核心方法论深潜

### 3.1 零样本打分的物理直觉与数学机制

**物理直觉**：为什么一个从未见过实验适应度标签的无监督模型，能够精准预测点突变是有害还是有益？核心假设在于**自然进化是一场历时数十亿年的超大规模“适应度筛选实验”**。在统计物理视角下（`[背景补充]` Potts 模型与玻尔兹曼分布等价性），自然界中一个蛋白家族的序列出现概率 $P(x)$ 与其进化适应度能量 $E(x)$ 满足玻尔兹曼关系：

$$P(x) = \frac{1}{Z} \exp\big(-E(x)\big)$$

因此，突变体序列 $x_{\text{mut}}$ 相对于野生型序列 $x_{\text{wt}}$ 的**对数似然比（Log-Likelihood Ratio, LLR）**自然消去了难以计算的配分函数 $Z$，直接等价于相对有效适应度变化（原文 Appendix A.4）：

$$\text{Score}(x_{\text{mut}}) = \log \frac{P(x_{\text{mut}} \mid \theta)}{P(x_{\text{wt}} \mid \theta)} = \log P(x_{\text{mut}} \mid \theta) - \log P(x_{\text{wt}} \mid \theta)$$

- 当 $\text{Score} < 0$ 时，突变破坏了进化保守性或三维堆积，序列落入低概率山谷（有害突变）；
- 当 $\text{Score} \approx 0$ 时，突变属于中性替换；
- 当 $\text{Score} > 0$ 时，模型认为该突变体比野生型更契合进化/结构最优分布（潜在有益突变）。

**四大零样本模型家族的数学打分实现差异（Appendix A.4.1）**：
1. **对齐共进化模型（Alignment-based）**：
   - **Site-independent**：单点最大熵模型，仅统计 MSA 单列氨基酸频率，忽略位点间上位性（epistasis）。
   - **EVmutation (Potts / MRF)**：显式建模全序列成对共进化耦合 $J_{ij}(x_i, x_j)$ 与单点场 $h_i(x_i)$。
   - **DeepSequence / EVE (VAE)**：利用变分自编码器捕捉高阶非线性上位性，由于精确边际似然 $\log P(x \mid \theta)$ 不可解，以**证据下界（ELBO）**作为对数似然代理来计算 $\text{ELBO}(x_{\text{mut}}) - \text{ELBO}(x_{\text{wt}})$；EVE 进一步在突变背景分布上拟合高斯混合模型（GMM）输出临床致病性概率。
   - **GEMME**：结合进化树推断全序列突变组合的保守性（全局上位性）与单点频率，计算速度极快且不依赖深度神经网络训练。
   - **Profile HMM / WaveNet**：少数能处理 Indel 的对齐模型。Profile HMM (HMMER) 显式建模插入/删除状态转移概率；WaveNet (dilCNN) 在包含插入序列的扩展 MSA 上训练家族特异性自回归卷积解码器，采用**长度归一化对数似然差**为变长 Indel 打分。
2. **纯序列蛋白语言模型（PLMs）**：
   - **掩码语言模型（MLM，如 ESM-1b / ESM-1v / ESM-2 / CARP）**：采用 Meier et al. (2021) 提出的 **Masked-Marginals 启发式打分**——将突变位点集合 $M$ 掩码后计算条件概率对数比 $\sum_{i \in M} \log \frac{P(x_i = x_i^{\text{mut}} \mid x_{\setminus M})}{P(x_i = x_i^{\text{wt}} \mid x_{\setminus M})}$。该策略在替换任务上最优，但**因掩码位置固定而完全不支持 Indel**！此外，ProteinGym 代码库特别扩展了 ESM 套件以支持超过 1,023 aa 上下文窗口的超长蛋白序列。
   - **自回归语言模型（AR，如 ProGen2 / RITA / ProtGPT2 / UniRep）**：通过链式法则 $\log P(x) = \sum_{t=1}^{L} \log P(x_t \mid x_{<t})$ 计算整条序列的精确联合对数似然，天然支持**任意长度的 Indel 与多重替换**（但不同长度序列的似然比较仍存在长度偏倚难题）。
   - **VESPA**：基于 ProtT5 嵌入结合逐残基保守性预测的 SAV 效应预测器。
3. **逆向折叠结构模型（Inverse Folding，如 ESM-IF1 / ProteinMPNN / MIF-ST）**：
   - 建模给定三维主链结构 $S$ 条件下的序列分布 $P(x \mid S)$。由于并非所有 217 个 DMS 蛋白都有实验晶体结构，ProteinGym 统一使用 **AlphaFold2 (AF2)** 为全部目标序列生成预测 3D 结构，构成“纯序列输入 $\rightarrow$ AF2 折叠 $\rightarrow$ 逆向折叠打分”的端到端管线。
   - **核心局限**：输入结构节点数固定为野生型长度 $L$，因此这批逆向折叠模型**均不支持 Indel**。
4. **融合模型（Hybrid Models，如 TranceptEVE / Tranception / MSA Transformer）**：
   - **MSA Transformer**：在 2,600 万条 MSA 上以轴向注意力（Axial Attention）+ MLM 预训练，但不支持 Indel。
   - **Tranception**：双向自回归 Transformer + **推理时 MSA 检索（Inference-time MSA retrieval）**，同时支持替换与 Indel。
   - **TranceptEVE（零样本全能王者）**：在 Tranception 的基础上，将每个位点的氨基酸对数概率表示为三项加权和：
     $$\log P_{\text{TranceptEVE}} = w_1 \log P_{\text{AR-Transformer}} + w_2 \log P_{\text{MSA-Retrieval}} + w_3 \log P_{\text{EVE-Prior}}$$
     既享有跨家族大模型的泛化力，又融合了家族特异性高阶上位性（EVE）与精确局部对齐信息，且同时兼容 Substitutions 与 Indels！

![原理插图3：零样本适应度打分物理直觉与模型家族功能互补图解](../attachments/Zotero/notin2023ProteinGym/concept3_zeroshot_scoring_complementarity.webp)

> [!tip] 原理插图导读（零样本打分直觉与模型互补性）
> - **左半部分**：直观刻画了 $\text{Score} = \log P(x_{\text{mut}})/P(x_{\text{wt}})$ 在适应度景观上的几何意义——野生型处于进化打磨出的高概率山峰，有害突变滚入低概率山谷（Score < 0），极少数有益突变爬向更高峰（Score > 0）。
> - **右半部分**：提炼了 ProteinGym 最具启发性的跨家族规律（数据源自 Table A7）：**逆向折叠（ESM-IF1）** 凭三维原子堆积物理规律在 **Stability（0.624）** 上一骑绝尘；**共进化对齐模型（GEMME/EVE）** 在 **Activity（0.482）** 与 **Binding（0.394）** 上稳健强大；**纯序列 PLM** 在 **Expression** 上表现突出（注：Expression 类别中 **ESM-1v 集成** 与 **TranceptEVE L** 并列最高 **0.456**，ESM-2 15B 为 0.425，VESPA 为 0.410）；**融合模型（TranceptEVE）** 博采众长，在 **Activity（0.487）**、**Organismal Fitness（0.460）** 与**总榜（0.456）** 夺魁。

### 3.2 五大评测指标与“校正均值”设计逻辑

为什么不能只用 Spearman 相关系数一个指标打天下？作者在 §4.1 给出了极具工程洞察力的解释：

| 指标 | 适用目标 | 数学定义与直觉 | 解决的核心评测缺陷 |
| :--- | :--- | :--- | :--- |
| **Spearman $\rho$** | 适应度预测（全局排序） | 预测值与实验值秩次的 Pearson 相关系数 | 适应度与分子活性之间通常是非线性单调关系（如 Michaelis-Menten 饱和曲线），Pearson 线性相关失真，Spearman 秩相关最稳健。 |
| **AUROC (AUC)** | 适应度预测（双峰二分类） | ROC 曲线下面积（针对二值化 DMS 标签或 ClinVar 致病/良性标签） | 许多 DMS 实验读数呈**双峰分布（bimodal）**（一堆完全失活死突变 + 一堆近野生型活突变），此时组内排序全是噪声，Spearman 会被严重拉低，需用二分类 AUC 补充。 |
| **MCC** | 适应度预测（不平衡二分类） | 马修斯相关系数，综合 TP/TN/FP/FN | 在正负样本（功能 vs 失活）极度不平衡时，比准确率或 AUC 更诚实反映分类边界质量。 |
| **NDCG@10%** | **蛋白质设计（顶部排序）** | 归一化折损累计增益，对排在最前面的高适应度突变体赋予指数级更高权重 | 蛋白质工程只关心**能不能挑出 Top 1%–10% 的超级变体**，而不关心 90% 的死突变之间谁排第 5000 谁排第 6000。 |
| **Top 10% Recall** | **蛋白质设计（顶部召回）** | 模型预测前 10% 中命中真实实验前 10% 优胜突变体的比例 | 直接量化在有限湿实验筛选预算（如只测 96 孔板）下的**命中率与富集效率**。 |

**校正均值（Corrected Average）的计算机制**：
为了防止实验数量最多的类别（如 77 个 Organismal Fitness 或 66 个 Stability）淹没实验稀缺但极其关键的类别（如仅 14 个的 Binding），ProteinGym 的所有总榜分数均采用两步分层聚合：
1. 先分别计算五大功能类别内部的平均指标 $\bar{M}_{\text{Activity}}, \bar{M}_{\text{Binding}}, \bar{M}_{\text{Expression}}, \bar{M}_{\text{Org.Fitness}}, \bar{M}_{\text{Stability}}$；
2. 再对这 5 个类均值取等权算术平均：$\bar{M}_{\text{corrected}} = \frac{1}{5}\sum_{c=1}^{5} \bar{M}_c$。
- **临床替换基准的按基因平均**：在 ClinVar 替换集中，50% 的变异集中在仅 10% 的明星基因上，且不同基因对应截然不同的致病机制与分数尺度，因此采用**逐基因平均 AUROC**；而在临床 Indel 集中，只有约一半基因含致病标签、仅 10% 同时含致病与良性标签，无法逐基因算 AUC，故报告**全局总 AUC 与 AUPRC**（作者同时指出：跨基因分数校准仍是开放难题）。

### 3.3 监督学习三大防泄漏划分机制（Random vs. Modulo vs. Contiguous）

**工程痛点直觉**：在常规机器学习中，把数据集随机分成 5 折交叉验证天经地义。但在蛋白质突变数据中，**Random 划分是一场灾难性的“开卷考试”**！假设在蛋白第 12 位点，突变 `A12V` 分到了训练集，而性质高度相似的 `A12I` 分到了测试集——哪怕是一个完全不懂生物物理规律的傻瓜模型（例如仅用位点独热编码 One-Hot Encoding 做岭回归），只要死记硬背“第 12 位点很脆弱、改了就死”，就能在测试集上考出高分！这严重高估了模型**向未见位点（unseen positions）外推**的真实能力。

为此，ProteinGym 沿用 Notin et al. (2023) 的协议，对单点替换监督基准强制执行三种 5 折交叉验证（注：`F7YBW8_MESOW` 与 `SPG1_STRSG` 因仅含 4 个突变位点而除外；多位点替换与 Indel 难以按单一位点切分，因此监督替换仅保留单点突变，监督 Indel 仅采用 Random 划分）：
1. **Random（随机划分）**：按突变体随机分配至 5 折 $\rightarrow$ 允许同一位点的不同替换跨越训练/测试集（存在严重位置泄漏，仅检验同位点内插）。
2. **Modulo（模运算间隔划分）**：仅统计被突变过的位点序号 $p$，按 $p \bmod 5$ 分配至 5 折（位点 1→Fold 1，位点 2→Fold 2，…，位点 6→Fold 1）$\rightarrow$ **彻底杜绝训练/测试集共享突变位点**，考验模型利用相邻序列上下文进行**局部位点间外推**的能力。
3. **Contiguous（连续区块划分）**：沿蛋白质序列长度将突变位点等分为 5 个连续区段 $\rightarrow$ 测试集是一整块从未见过的二级结构或独立结构域，考验最严苛的**长程跨结构域外推**能力。

![原理插图2：监督学习三大防泄漏数据划分机制对比](../attachments/Zotero/notin2023ProteinGym/concept2_cv_splits_leakage.webp)

> [!tip] 原理插图导读（为什么 Random 划分会制造虚假繁荣？）
> 仔细看图底部的实证柱状图（数据源自原文 Table 3）：
> - **纯独热编码基线（OHE-only，无零样本增强）** 在 **Random** 划分下竟然高达 **Spearman = 0.579**（甚至碾压所有零样本模型！），但一旦切换到 **Modulo** 与 **Contiguous** 划分，其性能瞬间雪崩至 **0.027** 与 **0.064**（近乎随机猜）！这以铁证证明 OHE-only 根本没有学到任何可泛化的物理化学规律，纯粹是在“背位点”。
> - 反观半监督轴向注意力模型 **ProteinNPT**，在 Random (0.730) 领先的同时，在无泄漏的 Modulo (**0.564**) 与 Contiguous (**0.547**) 下依然保持强悍的外推力，证明了结合预训练蛋白表征与批次联合建模的真正价值。


## 4. 全量实验结果与横向对比深度解析

### 4.1 零样本替换 DMS 基准总榜与四维深潜（Table 2, Table A5–A9）

#### 核心代表模型全指标对比（Table 2）

| 模型家族 | 模型名称 | Spearman ($\uparrow$) | AUC ($\uparrow$) | MCC ($\uparrow$) | NDCG@10% ($\uparrow$) | Top 10% Recall ($\uparrow$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Alignment-based** | Site-Independent | 0.359 | 0.696 | 0.286 | 0.747 | 0.201 |
| | WaveNet | 0.373 | 0.707 | 0.294 | 0.761 | 0.203 |
| | EVmutation | 0.395 | 0.716 | 0.305 | 0.777 | 0.222 |
| | DeepSequence (ensemble) | 0.419 | 0.729 | 0.328 | 0.776 | 0.226 |
| | EVE (ensemble) | 0.439 | 0.741 | 0.342 | 0.783 | **0.230** |
| | **GEMME** | **0.455** | 0.749 | 0.352 | 0.777 | 0.211 |
| **Protein Language** | UniRep | 0.190 | 0.605 | 0.147 | 0.647 | 0.139 |
| | CARP (640M) | 0.368 | 0.701 | 0.285 | 0.748 | 0.208 |
| | RITA XL | 0.372 | 0.707 | 0.293 | 0.751 | 0.193 |
| | ProGen2 XL | 0.391 | 0.717 | 0.306 | 0.767 | 0.199 |
| | ESM-1b | 0.394 | 0.719 | 0.311 | 0.747 | 0.203 |
| | ESM-2 (15B) | 0.401 | 0.720 | 0.314 | 0.759 | 0.208 |
| | ESM-1v (ensemble) | 0.407 | 0.723 | 0.320 | 0.749 | 0.211 |
| | **VESPA** | **0.436** | **0.742** | **0.346** | **0.775** | 0.201 |
| **Hybrid** | UniRep evotuned | 0.347 | 0.693 | 0.274 | 0.739 | 0.181 |
| | MSA Transformer (ensemble) | 0.434 | 0.738 | 0.340 | 0.779 | 0.224 |
| | Tranception L | 0.434 | 0.739 | 0.341 | 0.779 | 0.220 |
| | **TranceptEVE L** | **0.456** | **0.751** | **0.356** | **0.786** | **0.230** |
| **Inverse Folding** | ProteinMPNN | 0.258 | 0.639 | 0.196 | 0.713 | 0.186 |
| | MIF-ST | 0.401 | 0.718 | 0.311 | 0.766 | **0.226** |
| | **ESM-IF1** | **0.422** | **0.730** | **0.331** | 0.748 | 0.223 |

> [!note] 附录 Table A5 完整 50 模型榜单中的反直觉发现：Scaling Law 在 ESM-2 上并非单调！
> 核查附录 **Table A5**（50 个零样本替换模型及 10k bootstrap 标准误）：
> - **第一梯队并列领跑**：`TranceptEVE L` (0.456)、`TranceptEVE M` (0.455 ± 0.004)、`GEMME` (0.455 ± 0.007) 在统计上并列第一（标注 `1*`），紧随其后的是 `TranceptEVE S` (0.452) 与 `EVE ensemble` (0.439)。
> - **ESM-2 尺寸倒挂现象**：在 ESM-2 家族中，**650M 参数版本（0.414，排名第 15）竟然高于 3B（0.406，第 18）与 15B（0.401，第 19）**！而 8M (0.226) → 35M (0.321) → 150M (0.387) → 650M (0.414) 呈上升趋势后在 3B/15B 略微回落。`[背景补充]` 这在后续社区研究中被归因于超大 PLM 过度记忆特定物种/家族的频率偏倚，或对野生型局部序列过拟合，导致零样本对数似然比校准变差。
> - **MSA 检索的巨大增益**：对比 `Tranception L` 有无检索：带 MSA 检索时为 **0.434**（第 7），去掉检索（`no retrieval`）骤降至 **0.374**（第 30），足足差了 **+0.060 Spearman**！

#### 四维深度切片规律（整合 Table A6, A7, A8, A9）

为了给实际蛋白质工程选型提供精准罗盘，下表将附录四大维度切片的关键数据横向汇总：

| 关键切片维度 | 细分条件 | 冠军模型 (Spearman) | 亚军模型 (Spearman) | 逆向折叠 ESM-IF1 | 纯序列 ESM-2 (15B) | 核心生物物理洞见 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **1. 功能分类** *(Table A7)* | **Activity** | TranceptEVE L (**0.487**) | GEMME (0.482) | 0.368 | 0.405 | 酶催化活性高度依赖进化保守的活性位点与协同残基，共进化+融合模型统治。 |
| | **Binding** | EVE ens. (**0.394**) | **ESM-IF1 (0.392)** | **0.392** | 0.318 | 结合界面同时受进化与三维互补性约束；所有模型在 Binding 上均最难（均 <0.40）。 |
| | **Expression** | TranceptEVE L / ESM-1v (**0.456**) | Tranception L (0.455) | 0.403 | 0.425 | 细胞表达丰度与折叠稳定性及序列普适特征强相关，PLM 表现优异。 |
| | **Org. Fitness** | TranceptEVE L (**0.460**) | GEMME (0.452) | 0.324 | 0.388 | 生物体适应度是多种分子功能的卷积，进化信号最直接，纯结构模型大幅掉队。 |
| | **Stability** | **ESM-IF1 (0.624)** | **ProteinMPNN (0.566)** | **0.624** | 0.488 | **最震撼的互补性**：逆向折叠模型在热稳定性上全面碾压所有序列/MSA 模型（比 TranceptEVE 0.500 高出 **+0.124**）！ |
| **2. MSA 深度** *(Table A6)* | **Low** ($N_{\text{eff}}/L < 1$) | GEMME (**0.455**) | TranceptEVE L (0.451) | 0.300 | 0.357 | 浅 MSA 时，GEMME、TranceptEVE、Tranception L (0.432) 与 VESPA (0.427) 极具韧性；令人意外的是 ESM-IF1 与 ProteinMPNN (0.173) 在浅 MSA 骤降（因 AF2 浅 MSA 结构预测质量变差！）。 |
| | **Medium** ($1 < N_{\text{eff}}/L < 100$) | GEMME (**0.470**) | TranceptEVE L (0.467) | 0.431 | 0.414 | 进化与结构信号均较充分，GEMME 与 TranceptEVE 领跑。 |
| | **High** ($N_{\text{eff}}/L > 100$) | **ESM-IF1 (0.544)** | ESM-1v ens. (0.502) | **0.544** | 0.473 | 深 MSA 带来超高精度 AF2 结构，使 ESM-IF1 登顶；GEMME (0.497) 与 TranceptEVE (0.492) 紧随。 |
| **3. 物种分类** *(Table A8)* | **Human** | TranceptEVE L (**0.471**) | GEMME (0.468) | 0.415 | 0.431 | 人类蛋白中混合模型与对齐模型占优，ESM-1v (0.458) 是最强纯 PLM。 |
| | **Other Eukaryote** | GEMME (**0.510**) | MSA Transf. (0.505) | 0.497 | 0.449 | 非人真核蛋白上对齐与融合模型均突破 0.50。 |
| | **Prokaryote** | **ESM-IF1 (0.507)** | VESPA (0.490) | **0.507** | 0.459 | 原核蛋白通常 MSA 极深、AF2 折叠极准，逆向折叠称王。 |
| | **Virus** | GEMME (**0.469**) | TranceptEVE L (0.453) | 0.374 | 0.313 | **纯 PLM 的重灾区**：病毒蛋白进化极快且在 UniRef 分布偏倚，ESM-1b (0.241) / ESM-1v (0.289) / ESM-2 15B (0.313) 严重滑坡，而自回归 RITA XL (0.402) / ProGen2 XL (0.391) 与 MSA 模型显著抗跌。 |
| **4. 突变深度** *(Table A9)* | **1 (Singles)** | GEMME (**0.447**) | TranceptEVE L (0.446) | 0.439 | 0.407 | 单点突变各家差距相对收敛。 |
| | **2 (Doubles)** | **ESM-IF1 (0.345)** | TranceptEVE L (0.280) | **0.345** | 0.204 | 双点突变开始显现上位性，ESM-IF1 优势突出。 |
| | **3–4 (Triples/Quads)** | **MSA Transf.** (0.384 / 0.366) | Tranception L / TranceptEVE | 0.290 / 0.289 | 0.239 / 0.172 | 多点突变下纯 MLM（ESM-1v/2）因加性假设失效而暴跌至 0.15–0.24，能捕捉高阶上位性的 MSA Transformer / GEMME / TranceptEVE 遥遥领先。 |
| | **5+ (Multiples)** | GEMME (**0.414**) | MSA Transf. (0.408) | 0.358 | 0.234 | 深度多点突变（5+）中，全局上位性模型保持 >0.38–0.41 的高相关性。 |

> [!warning] ProteinMPNN 为何总榜仅 0.258，却在 Stability 高达 0.566？
> 这是一个经典的生物物理教学案例！从 Table A7 可以清楚看到：**ProteinMPNN** 在 Stability 上高达 **0.566**（全榜单第二，仅次于 ESM-IF1 的 0.624），但在 Activity (0.197)、Binding (0.165)、Expression (0.198)、Organismal Fitness (0.165) 上全部低于 0.20！原因在于 ProteinMPNN 是在 PDB 单体/复合物晶体骨架上训练以最大化序列恢复与物理折叠稳定性的，它**极度擅长判断一个突变会不会把骨架撑爆**，但它**对进化赋予的催化活性中心、别构调控或未包含在输入结构中的结合伴侣一无所知**（甚至有时会把原本牺牲一点稳定性来换取催化活性的关键残基“优化”成更稳定但失活的疏水残基！）。


### 4.2 Figure 2 与 Figure A1 深度解剖：临床偏倚、设计指标分化与模型聚类

![Figure 2: 跨数据集与跨指标基准对比](../attachments/Zotero/notin2023ProteinGym/fig2_baselines_comparison.webp)

**Figure 2 逐 Panel 深度解剖**：
- **Panel A（ClinVar 临床 AUC vs. 人类蛋白 DMS Spearman）**：
  - **横轴**为 ClinVar 临床替换基因平均 AUC（Table A17），**纵轴**为人类蛋白 DMS 实验平均 Spearman $\rho$；圆点（`●`）代表无监督模型，叉号（`×`）代表监督临床预测器。
  - **惊人的“过拟合现形记”**：在横轴（ClinVar AUC）上，监督临床预测器 `ClinPred` (0.981)、`MetaRNN` (0.977)、`BayesDel (addAF)` (0.972) 遥遥领先于无监督的 `TranceptEVE` (0.920)、`GEMME` (0.919)、`EVE` (0.917)。然而一旦放到**完全没有临床标签循环性（circularity）的人类 DMS 实验**（纵轴）上检验，`TranceptEVE` 与 `GEMME` 反而跃居最高处（~0.46+），全面超越了 `ClinPred` (~0.42)、`MetaRNN` (~0.44) 与 `BayesDel` (~0.40)！
  - **核心原因（Appendix A.2 & §4.2）**：监督临床预测器在训练时直接使用了 ClinVar 标签甚至人群等位基因频率（如 `BayesDel (addAF)` 相比不含频率的 `BayesDel (noAF)`，ClinVar AUC 从 0.925 暴涨到 0.972！），而 ClinVar 良性标签本身就高度依赖人群频率判定，导致严重的**标签泄漏与循环性偏倚**。相比之下，无监督进化模型在不触碰任何临床标签的前提下，不仅在无偏人类 DMS 上夺冠，在 ClinVar 上也达到了 0.920 的高水准。
- **Panel B（零样本替换中位 NDCG@10% vs. 中位 Spearman）**：
  - 展示所有零样本模型的中位数性能（用中位数而非均值，可以避免像 ESM-1v 这样因少数几个实验崩盘而拉低均值）。
  - **指标分化规律（蓝点 Better Spearman vs. 红点 Better NDCG）**：
    - 位于回归线上方的**蓝点**（如 `ESM-2 (650M)`、`ESM-1v (ensemble)`、`ESM-IF1`）在全局排序（Spearman）上相对更强，更适合需要精准刻画完整突变效应分布的**致病性/功能预测任务**；
    - 位于回归线下方的**红点**（如 `EVmutation`、`ProGen2 XL`、`Tranception L`、`ProteinMPNN`）在顶部富集（NDCG@10%）上相对突出，意味着它们在识别“最顶端高适应度变体”时更具优势，适合**蛋白质工程与定向进化筛选**。

![Figure A1: 零样本模型按 NDCG@10% 性能向量的层次聚类热图](../attachments/Zotero/notin2023ProteinGym/figA1_model_clustering_ndcg.webp)

**Figure A1 深度解剖（模型行为的“指纹图谱”）**：
- 该热图计算了每对零样本模型在全部 217 个 DMS 替换实验上的 `NDCG@10%` 性能向量之间的 **Pearson 相关系数**（颜色越浅/越亮代表两模型在不同蛋白上的“擅长与短板分布”越一致），并做层次聚类。
- **三大清晰聚类簇**：
  1. **MSA 共进化与混合模型亮块（中上部超大浅色方阵）**：`EVE`、`DeepSequence`、`EVmutation`、`TranceptEVE (S/M/L)`、`Tranception L`、`GEMME`、`MSA Transformer` 甚至 `VESPA` 高度聚在一起——说明**共享 MSA 进化信息会诱导高度一致的打分行为**。
  2. **自回归纯 PLM 簇（中下部）**：`RITA (S/M/L/XL)`、`ProGen2 (S/Base/M/L)`、`Tranception no retrieval` 形成紧密一簇。
  3. **MLM 纯 PLM 簇（最右下角）**：`ESM-1b`、`ESM-1v`、`ESM-2 (35M–15B)` 与卷积 MLM `CARP (38M–640M)` 抱团；而极小模型（`ESM-2 8M`, `CARP 600K`, `UniRep`, `ProtGPT2`）和 `WaveNet` 则被排挤在左上角边缘。
  4. **逆向折叠独立小簇**：`ESM-IF1`、`MIF`、`ProteinMPNN` 紧邻成簇，与序列/MSA 簇之间呈现显著的深色低相关区域——这在数学上直接证实了**结构模型与进化模型具有极高的正交互补性**，为后续“序列 + 结构”多模态集成（`[背景补充]` 如 SaProt、ESM3 等）奠定了理论基石！


### 4.3 监督学习替换与 Indel 基准深度剖析（Table 3, Table 4, Table A10–A18）

#### 监督学习替换基准：从 OHE 到嵌入再到 ProteinNPT（Table 3 & A10–A13）

| 模型类别 | 模型名称 | Contiguous ($\uparrow$) | Modulo ($\uparrow$) | Random ($\uparrow$) | **校正均值 Avg. ($\uparrow$)** | MSE Avg. ($\downarrow$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **OHE + 零样本增强** | OHE (无增强) | 0.064 | 0.027 | 0.579 | 0.224 | 1.061 |
| | OHE + ESM-1v | 0.367 | 0.368 | 0.514 | 0.417 | 0.897 |
| | OHE + DeepSequence | 0.400 | 0.400 | 0.521 | 0.440 | 0.891 |
| | OHE + MSA Transformer | 0.410 | 0.412 | 0.536 | 0.453 | 0.882 |
| | OHE + Tranception | 0.419 | 0.419 | 0.535 | 0.458 | 0.895 |
| | OHE + TranceptEVE | 0.441 | 0.440 | 0.550 | 0.477 | 0.870 |
| **PLM 均值池化嵌入 + 零样本** | ESM-1v Embeddings | 0.481 | 0.506 | 0.639 | 0.542 | 0.787 |
| | MSA Transformer Embeddings | 0.525 | 0.538 | 0.642 | 0.568 | 0.735 |
| | Tranception Embeddings | 0.490 | 0.526 | 0.696 | 0.571 | 0.769 |
| **半监督轴向注意力** | **ProteinNPT** | **0.547** | **0.564** | **0.730** | **0.613** | **0.683** |

**三大核心规律**：
1. **表征阶跃**：从“OHE + 零样本（0.417–0.477）”升级到“PLM 均值池化嵌入 + 零样本（0.542–0.571）”，在无泄漏的 Modulo/Contiguous 划分下直接跃升 **+0.08 至 +0.12 Spearman**，说明预训练高维表征携带了单标量零样本分数无法概括的丰富生化和结构信息。
2. **ProteinNPT 全面领跑**：通过交替在列（氨基酸 token + 实验标签）与行（同一批次内的不同蛋白序列）上执行轴向自注意力，**ProteinNPT** 在所有三种划分（0.547 / 0.564 / 0.730）、所有 MSA 深度（Low 0.701 / Med 0.587 / High 0.608，Table A11）、所有五大功能分类（Stability 甚至高达 **0.772**，Table A12）以及所有物种（Table A13）上均稳居第一！
3. **监督学习抹平浅 MSA 劣势**：有趣的是，在 Table A11 中，**Low MSA 深度下的监督 Spearman（ProteinNPT 0.701）反而高于 Medium (0.587) 和 High (0.608)**——说明只要有少量实验标签，监督微调就能极大弥补进化信息匮乏的短板。

#### 零样本与监督 Indel 基准：冰火两重天（Table 4, Table A14–A18, Fig. A2 & A3）

![Figure A2: 零样本 Indel 模型在 Library vs Designed 实验上的分化](../attachments/Zotero/notin2023ProteinGym/figA2_indel_library_vs_designed.webp)

![Figure A3: 零样本 Indel 模型在 ClinVar+gnomAD (AUC) vs DMS (Spearman) 的联合对比](../attachments/Zotero/notin2023ProteinGym/figA3_indel_dms_vs_clinvar.webp)

| 模型类别 | 模型名称 | Library ($\uparrow$) | Designed/Natural ($\uparrow$) | **DMS 总 Spearman ($\uparrow$)** | DMS AUC ($\uparrow$) | ClinVar+gnomAD AUROC ($\uparrow$) | ClinVar+gnomAD AUPRC ($\uparrow$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Alignment** | HMM | 0.373 | 0.518 | 0.389 | 0.744 | 0.679 | 0.775 |
| | WaveNet | 0.323 | **0.597** | 0.368 | 0.720 | – *(训练开销大未测)* | – |
| | **PROVEAN** | 0.306 | 0.585 | 0.347 | 0.725 | **0.926** | 0.947 |
| **PLM (AR)** | ProtGPT2 | 0.185 | 0.128 | 0.191 | 0.620 | 0.655 | 0.779 |
| | **RITA L / XL** | 0.443 *(L)* | 0.519 *(L)* | 0.457 *(L)* / 0.449 *(XL)* | 0.773 *(L)* | **0.923** *(XL)* | **0.954** *(XL)* |
| | **ProGen2 M** | **0.472** | 0.205 | **0.465** | **0.776** | 0.846 *(XL)* | 0.889 *(XL)* |
| **Hybrid** | Tranception M (no ret.) | *(Table A14: 0.453)* | *(见 Fig. A2 ~0.42)* | 0.453 | – | 0.858 | 0.929 |
| | Tranception L | 0.387 | 0.563 | 0.395 | 0.741 | 0.857 | 0.920 |
| | **TranceptEVE M** | 0.426 | 0.587 | 0.424 | 0.754 | 0.857 *(TranceptEVE)* | 0.916 |

**Figure A2 & A3 深度解剖与反直觉洞见**：
1. **无偏文库 vs. 模型设计序列的剧烈分裂（Fig. A2）**：
   - `ProGen2 M` 在无偏文库（Library）上高达 **0.472**（并在整体 Indel 榜夺魁 0.465），但在模型设计序列（Designed）上暴跌至 **0.205**（看 Table A15 细节：它在模型设计的 AAV 上甚至出现了 **-0.466 的负相关**！）。
   - `WaveNet` 与 `PROVEAN` 则恰恰相反：在 Designed 序列上分别高达 **0.597** 和 **0.585**，在 Library 上仅 0.323 / 0.306。
   - **帕累托最优折中**：`TranceptEVE M` (Library 0.426 / Designed 0.587) 与 `RITA L / XL` 位于图 A2 的右上角帕累托前沿，在两类截然不同的 Indel 场景下都保持稳健。
2. **DMS vs. 临床 Indel 联合表现（Fig. A3 & Table A18）**：
   - `RITA L / XL` 稳居图 A3 右上角（DMS ~0.45–0.46 + ClinVar AUROC 0.923 / AUPRC 0.954），表现极其惊艳；而经典序列比对工具 `PROVEAN` 在临床短 Indel 上以 **0.926 AUROC** 夺冠，但 DMS 仅 0.347。
   - **监督 Indel 基准（Table A16，Random 5 折）**：仅评估了 3 个嵌入基线，令人意外的是在零样本中无法打分 Indel 的 **ESM-1v Embeddings** 通过均值池化反而以 **0.752** 排名第一，超过 Tranception Embeddings (0.735) 和 MSA Transformer Embeddings (0.689)！


## 5. 实战选型决策树与工程落地指南

结合 ProteinGym v1.0 全部 20+ 张附录表揭示的规律，以下 Mermaid 决策树可直接指导日常蛋白质设计（如酶改造、抗体/纳米抗体亲和力成熟、热稳定性提升）与致病突变解读中的模型选型：

```mermaid
flowchart TD
    Start["蛋白质适应度预测 / 设计任务启动"] --> Q1{"是否拥有目标蛋白的<br>定量湿实验标签?"}
    Q1 -- "是 (Supervised)" --> Q2{"突变类型是什么?"}
    Q2 -- "单点替换 (Substitutions)" --> S1["首选 ProteinNPT (Avg 0.613)<br>次选 PLM 嵌入 + 零样本增强 (0.54-0.57)<br>务必用 Modulo / Contiguous 验证防泄漏!"]
    Q2 -- "插入/缺失 (Indels)" --> S2["首选 ESM-1v / Tranception<br>均值池化嵌入回归 (0.735-0.752)"]

    Q1 -- "否 (Zero-Shot)" --> Q3{"突变类型是什么?"}
    Q3 -- "插入/缺失 (Indels)" --> Z_Indel{"序列来源与目标?"}
    Z_Indel -- "无偏突变文库 / 临床短Indel" --> ZI1["首选 RITA L/XL 或 ProGen2 M<br>(临床短Indel可联用 PROVEAN)"]
    Z_Indel -- "高深度设计序列 / 通用稳健" --> ZI2["首选 TranceptEVE M<br>(Library 0.426 + Designed 0.587 双稳)"]

    Q3 -- "氨基酸替换 (Substitutions)" --> Q4{"核心优化目标表型?"}
    Q4 -- "热稳定性 (Stability)" --> Z1["首选逆向折叠 ESM-IF1 (0.624)<br>或 ProteinMPNN (0.566)<br>前提: AF2/晶体结构质量高"]
    Q4 -- "酶活性 / 生物体适应度 / 通用" --> Z2{"目标蛋白的 MSA 深度与物种?"}
    Z2 -- "浅 MSA 或病毒蛋白" --> Z2a["首选 GEMME (0.455-0.469)<br>或 TranceptEVE L (0.451-0.453)<br>慎用纯 MLM (ESM-1v/2 在病毒上暴跌)"]
    Z2 -- "中高 MSA 或多点突变 (3+)" --> Z2b["首选 TranceptEVE L / GEMME<br>或 MSA Transformer (捕捉高阶上位性)"]
    Q4 -- "蛋白结合 (Binding)" --> Z3["双模态交叉验证: EVE/GEMME (0.39)<br>+ 复合物结构 ESM-IF1 (0.39)"]
```


## 6. 局限性、双刃剑伦理反思与社区后续演进

### 6.1 作者坦诚剖析的八大局限（Appendix A.2）

一篇顶尖基准论文的含金量，往往体现在它对自身局限的诚实度上：
1. **DMS 实验测量噪声与动态范围截断**：高通量实验普遍存在天花板（ceiling）与地板（floor）截断效应，且不同实验的生物学重复相关性差异悬殊，因此**模型与实验之间理论上就不可能达到 1.0 相关**，直接跨蛋白求平均 Spearman 可能掩盖噪声差异。
2. **DMS 靶标选择偏倚**：天然无序蛋白（IDPs）难以开展 DMS，而病毒蛋白与癌症相关蛋白被过度研究。
3. **单一表型的代表性局限**：实验室测定的单一指标（如表达量、热稳定性）无法完全等同于自然界多变环境下的生物体进化适应度。
4. **原始数据预处理异质性**：不同实验室从原始测序 reads 推算 fitness score 的统计模型五花八门，尚未实现从 raw reads 级别的完全统一重处理（留待未来工作）。
5. **ClinVar 社区注释噪声**：社区众包注释本身存在噪声，虽可通过更严格过滤提升模型相关性，但会在数据量与质量间权衡。
6. **ClinVar 人群与基因偏倚**：严重偏向明星癌症基因与欧洲血统人群。
7. **临床数据的双重循环性（Grimm et al., 2015）**：监督模型存在显式训练-测试标签泄漏；即便是无监督模型，也存在隐式循环性——因为 ACMG/ClinVar 临床判定标准本身就将“进化保守性”作为致病证据之一！
8. **仅限编码区**：当前版本未涵盖 UTR、内含子、启动子等非编码调控区突变。

### 6.2 生物安全与社会影响（Appendix A.1）

- **双重用途风险（Dual-Use）**：能够最小化毒性以设计治疗性蛋白的生成模型，只需将奖励函数取反，就可能被恶意用于设计高毒性蛋白或生物武器（引 Urbina et al., 2022）。
- **湿实验不可替代**：AI 适应度模型是加速迭代循环的强大放大器，但无法完全取代湿实验验证。
- **推动临床指南采纳**：美国医学遗传学与基因组学学会（ACMG）长期因缺乏充分验证而限制计算预测器的临床权重，构建高质量无偏临床基准正是弥合 AI 与医学实践鸿沟的关键一步。

### 6.3 `[背景补充]` 2024–2026 年 ProteinGym 生态的后续演进

`[背景补充]` 自本篇 NeurIPS 2023 论文发表以来，ProteinGym 已迅速成为整个 AI4Science 蛋白质领域的事实标准（类似于 NLP 的 MMLU 与结构生物学的 CASP）：
- **结构感知语言模型崛起**：正如本文 Figure A1 预言的“序列与结构正交互补”，后续涌现的 **SaProt**（结构感知词表 PLM）、**ProSST**、**ESM3** 以及基于检索增强的 **PoET**（Protein Evolutionary Transformer，直接将同源序列集合作为上下文 prompt，天然解决 Indel 与浅 MSA 问题）相继在 ProteinGym 在线榜单上刷新了 TranceptEVE v1.0 的 0.456 纪录，将零样本替换平均 Spearman 推向 0.48–0.50+ 区间。
- **工程启示**：无论模型如何迭代，ProteinGym v1.0 确立的**三大方法论铁律**——（1）按功能类别等权的校正均值；（2）区分全局排序（Spearman）与设计顶部富集（NDCG/Top-10% Recall）；（3）监督学习必须采用 Modulo/Contiguous 阻断位置泄漏——至今仍是评估任何新蛋白质设计模型的黄金准绳。


## 7. 知识内化自测题（5 道深度思考题）

> [!success]- 第 1 题：在 ProteinGym 零样本替换总榜中，为什么不能直接对 217 个 DMS 实验的 Spearman 相关系数取简单算术平均？作者是如何解决的？
> **参考解析**：
> 因为 217 个 DMS 实验在五大生物物理功能类别上的分布极度不均匀——例如 Organismal Fitness 有 77 个、Stability 有 66 个（主力来自 Tsuboyama et al., 2023 的 65 个短结构域），而 Binding 仅有 14 个、Expression 仅有 17 个。如果取简单平均，热稳定性等大类会严重主导总榜，导致仅擅长稳定性的模型被高估。因此 ProteinGym 采用**校正均值（Corrected Average）**：先在五个非重叠功能类别内部各自计算平均指标，再对五个类别均值取等权平均（每类各占 20% 权重）。

> [!success]- 第 2 题：某团队训练了一个基于简单序列特征的监督适应度预测模型，在 5 折随机交叉验证（Random CV）上取得了 0.60 的高 Spearman，但在蛋白工程实测未突变位点时彻底失效。请结合 ProteinGym Table 3 的数据解释原因，并给出正确的验证方案。
> **参考解析**：
> 这是典型的**同位点信息泄漏（Positional Data Leakage）**。在同一氨基酸位点上，性质相似的替换（如 `A12V` 与 `A12I`）往往具有高度相似的适应度效应；Random 划分将同一位点的不同突变同时分入训练集和测试集，模型只需死记硬背“某位点的平均敏感度”即可拿高分。ProteinGym Table 3 给出了铁证：无任何预训练特征的纯独热编码基线（OHE-only）在 Random 划分下高达 **0.579**，但切换到按位点隔行划分的 **Modulo** 与按连续区块划分的 **Contiguous** 后，性能立刻暴跌至 **0.027** 与 **0.064**。正确方案是必须同时在 Modulo（检验跨未见位点局部外推）与 Contiguous（检验跨未见结构域长程外推）上报告泛化性能。

> [!success]- 第 3 题：为什么 ProteinMPNN 在 ProteinGym 零样本总榜上仅排第 46 名（Spearman 0.258），但在从头蛋白质设计中却备受推崇？这揭示了哪两个物理概念的差异？
> **参考解析**：
> 核查 Table A7 可知，ProteinMPNN 在 **Stability（热稳定性）** 类别高达 **0.566**（高居全榜第二，仅次于 ESM-IF1 的 0.624），但在 Activity (0.197)、Binding (0.165)、Expression (0.198)、Organismal Fitness (0.165) 上全面偏低。这揭示了**“热力学折叠稳定性”与“生物学功能/催化活性”的本质差异（Stability–Function Trade-off）**：ProteinMPNN 仅以静态单体三维骨架为条件训练，极度擅长优化疏水核心堆积与主链几何相容性，但它缺乏进化上下文，不知道哪些残基承担催化或结合功能（这些功能位点在纯物理稳定性上往往并非最优）。

> [!success]- 第 4 题：为什么 ESM-1v、ESM-2 和 MSA Transformer 等顶级模型无法直接参与 ProteinGym 的零样本 Indel 赛道？哪些模型架构能够胜任 Indel 打分？
> **参考解析**：
> 有两大根本架构障碍：（1）基于固定 MSA 矩阵坐标系的对齐模型（如 EVmutation、EVE、GEMME）和基于固定长度三维骨架节点的逆向折叠模型（ESM-IF1、ProteinMPNN）无法处理序列长度变化；（2）基于掩码语言模型（MLM）目标的 PLM（如 ESM-1b/1v/2、MSA Transformer）使用固定位点掩码边际打分（masked-marginals heuristic），同样不支持增删导致的坐标移位。能够胜任零样本 Indel 打分的是**显式建模插入/删除状态转移的概率模型（如 Profile HMM）**以及通过链式法则计算整条变长序列联合似然的**自回归模型与混合模型（如 ProGen2、RITA、WaveNet、Tranception、TranceptEVE）**。

> [!success]- 第 5 题：在 ClinVar 临床致病性评测（Figure 2A）中，为什么监督模型 ClinPred (AUC 0.981) 在 ClinVar 上大幅领先无监督的 TranceptEVE (AUC 0.920)，但在人类蛋白 DMS 实验上却反被 TranceptEVE 超越？
> **参考解析**：
> 这源于临床变异基准中的**标签泄漏与循环性偏倚（Circularity）**。一方面，许多监督临床预测器（如 ClinPred、MetaRNN、BayesDel）在训练时直接使用了与测试集高度重叠的 ClinVar 标注；另一方面，部分监督模型（如 `BayesDel (addAF)`）显式输入了人类群体等位基因频率（AF），而 ClinVar 中绝大多数良性（Benign）标签本身就是依据群体高频变异判定的，导致测试分数虚高（去掉 AF 后 `BayesDel (noAF)` 的 AUC 从 0.972 降至 0.925）。人类蛋白 DMS 实验完全独立于临床标注流程，无标签循环性，因此无监督进化模型（TranceptEVE、GEMME、EVE）在真实功能预测上展现出更强的无偏泛化力。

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
