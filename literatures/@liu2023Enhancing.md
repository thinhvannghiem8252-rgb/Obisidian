---
title: "Enhancing alphafold-multimer-based protein complex structure prediction with MULTICOM in CASP15"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 结构预测
  - AlphaFold-Multimer
  - MULTICOM
  - Foldseek
  - CASP15
authors:
  - "Jian Liu"
  - "Zhiye Guo"
  - "Tianqi Wu"
  - "Raj S. Roy"
  - "Farhan Quadir"
  - "Chen Chen"
  - "Jianlin Cheng"
journal: "Communications Biology"
year: 2023
published: "2023"
doi: "10.1038/s42003-023-05525-3"
status: "精读完成"
related:
  - "[[@jumper2021Highly]]"
  - "[[@baek2021Accurate]]"
  - "[[@mirdita2022ColabFold]]"
  - "[[@abramson2024Accurate]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: liu2023Enhancing
zotero-key: 77FVMIRE
zotero_uri: zotero://select/library/items/77FVMIRE
---

# Enhancing alphafold-multimer-based protein complex structure prediction with MULTICOM in CASP15 — 利用多源对齐、Foldseek 结构检索与混合 QA 增强 AlphaFold-Multimer 复合物结构预测 (`MULTICOM`)

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/77FVMIRE)
> - **PDF 附件**：[s42003-023-05525-3.pdf](file:///C:/Users/yang/Zotero/storage/2TSWARSJ/s42003-023-05525-3.pdf)
> - **核心元数据**：*Communications Biology* 6, 1140 (2023; Accepted 2023-10-30) · DOI: `10.1038/s42003-023-05525-3` · 开源系统：[MULTICOM3](https://github.com/BioinfoMachineLearning/MULTICOM3)
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（AlphaFold-Multimer 工程增强 × 13 类配对 MSA 采样采样采样 × `Foldseek` 跨链结构同源检索 `FSAMG`/`FSAMR` × 纳米抗体去配对机制洞察）

---

> [!abstract] 一句话核心定位（TL;DR）
> 在不重新训练 AlphaFold-Multimer 神经网络权重的前提下，Jianlin Cheng 团队通过**“输入端多源 MSA 跨链配对 + Foldseek 结构比对增强（FSAMG）+ 构象池多样性采样 + 置信度与两两结构一致性融合重排序（CoPSS）+ 置信度门控迭代精修（FSAMR）”**七步外围工程体系（MULTICOM），在 CASP15 盲测的 41 个蛋白复合物靶点上将 Top-1 平均 TM-score 从标准 AlphaFold-Multimer（`NBIS-AF2-multimer`）的 **0.7186** 提升至 **0.7565（+5.27%）**，Best-of-5 平均 TM-score 从 **0.7375** 提升至 **0.7963（+8.0%，Wilcoxon $p = 0.026$）**，斩获服务器组第 3 名（`MULTICOM_qa`）与全组别第 7 名（`MULTICOM_human`）。这篇论文堪称**“把 AlphaFold-Multimer 当作黑箱推理引擎做系统工程极致压榨”**的教科书级范本。

## 1. 研究背景与核心科学问题

### 1.1 物理与工程直觉：为什么复合物预测比单体难一个数量级？

单链蛋白质（monomer）的三级结构预测在 AlphaFold2 问世后几乎被“解决”，但在细胞内真正执行基因调控、信号转导与免疫识别的往往是**多亚基蛋白质复合物（multimers / assemblies）**。与单体预测相比，四级结构（quaternary structure）预测面临三重陡峭峭壁：

1. **链内 + 链间双重耦合**：模型不仅要折叠对每一条亚基自身的 3D 骨架，还要同时解出亚基之间精确的结合界面（interface）与相对取向。传统方法依赖同源复合物模板建模（template-based modeling）或从头刚性/柔性对接（如 FFT 对接 ClusPro/ZDOCK/HexServer、粒子群优化 SwarmDock、局部形状互补 PatchDock/SymmDock、整合对接 HDOCK），但由于好模板稀缺、构象空间维度爆炸、打分函数不准以及难以处理结合诱导构象变化（flexibility），传统方法在 CASP13/CASP14-CAPRI 中的整体精度长期偏低。
2. **跨链共进化信号（$\text{MSA}_{\text{paired}}$）的脆弱性**：AlphaFold-Multimer 的精度高度依赖输入的多序列比对（MSA）质量。然而，单体 MSA 只需找同源序列，复合物 MSA 还必须解决**“哪两条不同基因编码的序列在同一个物种里真正形成复合物”**的跨链配对难题。一旦配对引入假阳性同源物（paralog 错配）或遇到完全没有跨链共进化的体系（例如纳米抗体/抗体-抗原复合物），AlphaFold-Multimer 就会被误导并锁死在错误的局部极小值（local minimum）。
3. **采样与排序的双重瓶颈**：即使通过多样化输入采样出了包含正确构象的大规模构象池，如果模型质量评估（QA / ranking）选不出来，依然功亏一篑；而面对数千残基的超大复合物（如 `H1114` 达 7,988 残基、`T1115o` 达 4,608 残基），单张 80GB A100 GPU 根本无法直接前向推理全长结构。

### 1.2 本文的核心研究问题与解决思路

本文围绕一个极其务实的工程科学问题展开：**如何在不改动 AlphaFold-Multimer v2.2.0 核心网络权重的情况下，通过系统性改造“前端输入构造（MSA + 模板）— 中端构象采样 — 后端质量评估与迭代精修”全链路，最大化突破标准 AlphaFold-Multimer 的精度天花板？**

> [!info] 论文元信息速查表
> | 字段 | 详细信息 |
> | :--- | :--- |
> | **标题** | Enhancing alphafold-multimer-based protein complex structure prediction with MULTICOM in CASP15 |
> | **作者团队** | Jian Liu, Zhiye Guo, Tianqi Wu, Raj S. Roy, Farhan Quadir, Chen Chen, **Jianlin Cheng***（University of Missouri） |
> | **发表期刊** | *Communications Biology* (2023) 6:1140（收稿 2023-06-14，接收 2023-10-30） |
> | **核心基准** | CASP15 盲测（2022 年 5–8 月）：**41 个复合物靶点**（20 异聚体 + 21 同聚体；14 TBM + 27 FM/FM-TBM） |
> | **事后消融集** | 自建 PDB 2022-04-01 至 2022-12-09 非冗余 **100 个异聚体基准集**（Zenodo: `10.5281/zenodo.10079412`） |
> | **基础引擎** | 定制版 `AlphaFold-Multimer v2.2.0`（`num_ensemble_eval`: $1\to 3$，`num_recycle`: $3\to 5$） |
> | **开源代码** | GitHub: `BioinfoMachineLearning/MULTICOM3`（Zenodo v2.1.1: `10032053`） |


## 2. MULTICOM 七步系统架构全解（Methods 深度拆解）

MULTICOM 是一套由七个紧密衔接模块组成的端到端（工程级）复合物预测流水线。在深入每个步骤的算法细节前，我们先通过 Mermaid 逻辑架构图与论文原图 Fig. 7 建立全局鸟瞰。

```mermaid
flowchart TD
    A["Multimer Target (多亚基复合物序列)"] --> B["提取各亚基单体序列 (Monomer/Subunit Sequences)"]
    B --> C["Step 1: 单链三级结构预测 (AF v2.2.0 + 多源序列搜索)"]
    C --> D["Step 2: 单体 MSA 跨链拼接 (4 类互作证据 -> 13 种异聚体 MSA_paired)"]
    C --> E["Step 3: 单体结构模板拼接 (5 类模板库同 PDB 码拼接)"]
    C --> F["Step 5: FSAMG 结构比对生成 (Foldseek 搜 pdb_complex + AlphaFoldDB v1)"]
    D --> G["Step 4: 定制版 AF-Multimer 构象采样 (19 同聚 / 29 异聚组合)"]
    E --> G
    G --> H["Step 6: 构象池融合重排序 (Confidence / PSS / CoPSS)"]
    F --> H
    H --> I["Step 7: FSAMR 迭代精修 (最多 5 轮, Confidence 门控接收)"]
    I --> J["最终提交 Top-5 复合物结构预测"]
```

### 2.1 Step 1：单链（单体）结构预测与多源序列搜索

MULTICOM 的起点并不是直接把多条链丢给 AlphaFold-Multimer，而是先调用课题组自研的基于 AlphaFold v2.2.0 的单体三级结构预测系统（Liu et al., *Commun. Chem.* 2023），为复合物中的每一条独立亚基同时生成三样资产：**多样化单体 MSA、单体结构模板、以及预测的单体 3D 三级结构**。

- **序列比对工具链（4 种）**：`HHblits`、`JackHMMER`、`MMseqs2`，以及课题组自研实现的 `DeepMSA`。
- **搜索的蛋白质序列数据库（8 个）**：
  - 常规非冗余/聚类蛋白库：`UniClust30`（`uniclust30_2018_08`）、`UniRef30`（`UniRef30_2021_02`）、`UniRef90`（`04/24/2022`）、`UniProt`（`04/24/2022`）。
  - 宏基因组序列库：`IMG`（Integrated Microbial Genomes）、`BFD`、`Metaclust`、`MGnify clusters`。

> [!note] 工程细节：时间截点控制
> 所有序列库与模板库均更新至 CASP15 开赛前（2022 年 3–4 月）。值得注意的是，作为基线对照的标准 AlphaFold-Multimer 服务器 `NBIS-AF2-multimer`（Elofsson 课题组运行）同样将序列库更新至 2022 年 4 月、模板库更新至 2022 年 5 月，因此后文的性能提升并非单纯靠“数据库更新红利”。

### 2.2 Step 2：单体 MSA 跨链拼接（多策略配对核心）

AlphaFold-Multimer 接收两类 MSA 输入：记录各亚基自身进化保守性的**非配对 MSA（$\text{MSA}_{\text{unpaired}}$）**，以及编码亚基之间跨链共进化信号的**配对 MSA（$\text{MSA}_{\text{paired}}$）**。MULTICOM 对异聚体与同聚体采取了截然不同的拼接策略：

#### 异聚体（Hetero-multimers）：4 大互作证据 $\to$ 13 种 $\text{MSA}_{\text{paired}}$

异聚体始终保留标准 AlphaFold-Multimer 默认流程生成的 $\text{MSA}_{\text{unpaired}}$（搜索 UniRef30、BFD、MGnify），同时利用 **4 类潜在蛋白-蛋白互作证据**，从不同序列数据库中构造出 **13 种不同的 $\text{MSA}_{\text{paired}}$**（原文具体枚举见 Supplementary Table S4，正文披露了其中 7 种命名如 `spec_iter_uniprot_sto`、`str_iter_uniref_sto`、`str_iter_uniprot_sto`、`unidist_uniprot_sto`、`pdb_iter_uniref_sto`、`pdb_iter_uniref_a3m`、`unidist_uniref_a3m`、`str_iter_uniref_a3m`，完整 13 种列表原文正文未全部列出）：

1. **物种注释配对（Species Annotation）**：从 `UniClust30`、`UniRef30`、`UniRef90`、`UniProt` 的比对头信息（header）中提取物种标签——包括 Organism identifier（`OX`）、Organism name（`OS`）与 Taxonomy identifier（`Tax`）。将来自同一物种的不同亚基同源序列按**自顶向下顺序（top-down manner）**依次横向拼接。
2. **UniProt 登录号基因组邻近配对（UniProt Accession Number）**：借鉴 RoseTTAFold 的启发式规则——在原核生物操纵子中，相互作用的蛋白往往在基因组上相邻，从而拥有相近的 UniProt 登录号。若两条亚基同源序列的 UniProt 登录号差值 **$< 10$**（工程简化实现为：除最后一位字符外，UniProt 登录号前缀完全相同），则将它们配对拼接。
3. **STRING 互作网络配对（STRING Database v11.0）**：通过 STRING ID 与 UniProt ID 的映射表，检索 STRING v11.0 中的已知及假设蛋白-蛋白互作打分；若两条序列的互作得分 **$> 0.5$**，则配对拼接。
4. **PDB 复合物共现配对（PDB Complex Mapping）**：通过 PDB 代码与 UniProt ID 的映射，若两条亚基同源序列被映射到**同一个 PDB 代码**（表明它们在实验结构中就是同一复合物的两个亚基），则配对拼接。

#### 同聚体（Homo-multimers）：忽略 $\text{MSA}_{\text{unpaired}}$，7 种默认 + 定制过滤

对于由相同亚基组成的同聚体，AlphaFold-Multimer **仅使用 $\text{MSA}_{\text{paired}}$，忽略 $\text{MSA}_{\text{unpaired}}$**。MULTICOM 分为两类做法：
- **默认水平拼接（7 种）**：`default_multimer`、`default_pdb`、`default_pdb70`、`default_comp`、`default_struct`、`default_af`、`default_img`，直接将同一份单体 MSA 横向复制拼接为 $\text{MSA}_{\text{paired}}$。
- **定制约束配对**：仅对具有相同物种注释或相同 PDB 复合物代码的序列进行跨链配对；缺失物种注释或无法映射到 PDB 代码的序列则以缺口（gaps）补齐配对。

![多源多样化MSA构造与多策略跨链配对原理图](../attachments/Zotero/liu2023Enhancing/custom_01_msa_pairing_landscape.webp)

> [!tip] 原理插图导读：为什么多源 MSA 配对 + Foldseek 能帮 AF-Multimer 跳出局部极小值？
> 观察上图从左到右的三联逻辑：
> - **左侧（Panel a）**：单一序列搜索工具（如默认 JackHMMER）在面对远缘同源蛋白时往往采样不足；MULTICOM 融合 4 种检索引擎与 8 个蛋白/宏基因组数据库，先夯实每条链的单体进化信号。
> - **中间（Panel b）**：不同的跨链配对启发式规则各有盲区——物种注释容易在多拷贝基因家族中发生 paralog 错配，基因组邻近（UniProt 差值 $<10$）仅在原核操纵子中高效，STRING 覆盖功能关联但含噪声，PDB 映射精准但覆盖面窄，而 **Foldseek（Strategy 5）** 则完全绕开序列相似性，直接用 3D 结构寻找远程进化同源复合物。将这 5 类渠道并行输入，构成互补的 $\text{MSA}_{\text{paired}}$ 集合。
> - **右侧（Panel c）**：在复合物构象能量面上，单一默认 MSA 对应的 Evoformer 注意力景观可能引导推理轨迹陷入一个浅层错误结合界面的局部极小值（红色轨迹，低 TM-score）；而多样化 $\text{MSA}_{\text{paired}}$ 相当于从多个不同方向微扰能量面与初始势能，让多条采样轨迹跨越能垒（Energy Barrier），成功坠入真正的天然复合物深势阱（高 TM-score）。

### 2.3 Step 3：单体结构模板拼接（5 类模板体系）

MULTICOM 利用 `HHSearch` 检索以下 **4 个结构模板数据库**，加上预测单体结构本身，共形成 **5 类模板**：

| 模板类别 | 来源数据库 / 构建方式 | 版本 / 范围 | 工程特点与注意事项 |
| :--- | :--- | :--- | :--- |
| **1. `pdb_seqres`** | 公开 PDB 序列模板库 | `04/24/2022` | 标准 AlphaFold-Multimer 默认覆盖 |
| **2. `pdb70`** | 公开 PDB70 聚类单体模板库 | `03/13/2022` | 经 HMM 聚类，提高远缘同源检出率 |
| **3. `pdb_sort90`** | 课题组自建全 PDB 单体模板库 | 收录 PDB 全部蛋白 | 覆盖面广，但含大量非生物组装单体 |
| **4. `pdb_complex`** | 课题组自建生物组装模板库 | **仅收录 PDB 生物组装体（biological assemblies）** | 过滤晶体堆积假象，专为复合物界面优化 |
| **5. 预测单体结构** | Step 1 中 AF2 预测的各亚基 3D 结构 | 自产 | **重要警示**：原文明确指出，使用预测单体作模板会导致 AF-Multimer 置信度严重虚高（highly inflated confidence scores），实用价值低于前 4 类！ |

**拼接规则**：若不同亚基搜到的模板共享**同一个 PDB 代码**，则将它们拼接为一个复合物多链模板；为防止冗余，**每个 PDB 代码仅保留 1 个拼接后的复合物模板**。

### 2.4 Step 4：定制版 AlphaFold-Multimer 大规模构象采样

MULTICOM 对 `AlphaFold-Multimer v2.2.0` 进行了接口定制，使其可以直接接收外部预构造的 $\text{MSA}_{\text{unpaired}}$、$\text{MSA}_{\text{paired}}$ 与拼接模板，并调整了三个关键采样超参数：

- `num_ensemble_eval`：由默认 **`1` 提高至 `3`**（增大推理时多轮集成平均以稳定坐标预测）。
- `num_recycle`：由默认 **`3` 提高至 `5`**（增加 Evoformer 与 Structure Module 之间的信息循环迭代次数）。
- `num_multimer_predictions_per_model`：设为 **`2`**（AF-Multimer 共 5 套神经网络权重模型，每套跑 2 次 = 每组 MSA-模板组合生成 **10 个结构模型**，按置信度保留 **Top 5** 进入总构象池）。

**采样组合规模**：
- **同聚体**：最多 **19 种** MSA-模板组合（Supplementary Table S2）$\to$ 最多 $19 \times 5 = \mathbf{95}$ 个模型入池。
- **异聚体**：最多 **29 种** MSA-模板组合（Supplementary Table S3）$\to$ 最多 $29 \times 5 = \mathbf{145}$ 个模型入池。
- 实际 CASP15 运行中，视靶点大小与算力余量，服务器端每个靶点总计生成约 **15–195 个**模型，人工组（延长了服务器截止到人工截止期间的补采样与精修）每个靶点总计生成约 **40–315 个**模型。

### 2.5 Step 5：Foldseek 结构比对驱动的复合物生成（FSAMG）

这是本文最具创新性的亮点模块之一。当目标复合物缺乏序列同源物（如远缘进化蛋白、孤儿蛋白或无共进化的纳米抗体）时，传统的序列比对彻底失灵，但蛋白质的三维折叠（fold）在进化中远比氨基酸序列更保守。

**FSAMG（Foldseek Structure Alignment-based Multimer structure Generation）工作机制**：
1. **3D 结构检索**：将 Step 1 预测出的各亚基单体 3D 结构作为查询（query），用高速结构比对工具 `Foldseek` 搜索两个结构库：**`pdb_complex`** 与 **`AlphaFoldDB v1`**（2022 年 3 月前发布版）。
2. **命中过滤与转序列比对**：保留**局部结构命中 $e\text{-value} \le 0.001$** 或**全局结构命中 $\text{TM-score} \ge 0.3$** 的目标，将 3D 结构比对直接转化为目标序列与命中结构之间的序列比对。
3. **异聚体 MSA 构造**：
   - $\text{MSA}_{\text{unpaired}}$：以 Step 1 单体 MSA 初始化，并追加 Foldseek 转换得到的单链比对。
   - $\text{MSA}_{\text{paired}}$：**初始化为空**！仅当两个亚基的结构命中来自**同一个 PDB 复合物的不同链**（每个 PDB 代码限保留 1 条配对以去冗余），或来自**同一个 AlphaFoldDB 单链预测结构的两个非重叠结构域（non-overlapping domains）**时，才将它们配对加入 $\text{MSA}_{\text{paired}}$。
4. **同聚体 MSA 构造（双路并举）**：
   - **路径一**：先水平拼接单体 MSA 初始化 $\text{MSA}_{\text{paired}}$，再追加按 $e$-value 与 TM-score 排序的 **Top 50** 条 Foldseek 跨链/非重叠域配对比对。
   - **路径二**：反过来，先用 Foldseek 结构配对初始化 $\text{MSA}_{\text{paired}}$，再把水平拼接的单体 MSA 追加在后方（改变 MSA 行序，从而影响 AF-Multimer 截断与聚类注意力）。
5. **模板与生成**：将 `pdb_complex` 与 `AlphaFoldDB` 的高排名结构命中作为单体模板，与上述结构增强 MSA 一起送入定制版 AF-Multimer 生成 10 个模型（取 Top 5 入池）。对每个靶点使用 **2–5 个**不同的预测单体三级结构重复运行 FSAMG，共产生 **10–25 个**复合物预测模型。

### 2.6 Step 6：构象池融合重排序（Confidence、PSS 与 CoPSS）

面对 15–315 个良莠不齐的候选复合物构象，MULTICOM 采用三种质量评估（QA）指标进行排序：

1. **AlphaFold-Multimer 自报告置信度（`Confidence`）**：模型内部输出的综合置信度打分。`[背景补充]` 在 AlphaFold-Multimer 中，该指标定义为 $\text{Confidence} = 0.8 \times \text{ipTM} + 0.2 \times \text{pTM}$，其中 $\text{ipTM}$ 专注评估跨链结合界面的预测精度，$\text{pTM}$ 评估全局折叠精度（原文正文直接称其为 AlphaFold-Multimer confidence score，未显式写出 0.8/0.2 系数）。
2. **平均两两结构相似度（`PSS`, Pairwise Structural Similarity）**：使用多链结构比对工具 `MM-align` 计算构象池中某个候选模型 $M_i$ 与池内所有其他候选模型 $M_j$ 的平均结构相似度：
   $$\text{PSS}(M_i) = \frac{1}{N - 1} \sum_{j \ne i}^{N} \text{MM-align}(M_i, M_j)$$
   其物理直觉是**“群体共识（consensus）”**：如果多种完全不同的 MSA 和模板策略都不约而同地折叠出了同一个 3D 构象簇，那么该簇大概率对应全局能量最低的天然态。
3. **融合打分（`CoPSS`）**：将上述两个互补信号做等权算术平均：
   $$\text{CoPSS}(M_i) = \frac{\text{Confidence}(M_i) + \text{PSS}(M_i)}{2}$$

![构象池多样性采样与CoPSS融合重排序机制图](../attachments/Zotero/liu2023Enhancing/custom_02_sampling_pss_copss_reranking.webp)

> [!tip] 原理插图导读：如何理解 Confidence 与 PSS 的互补性与“少数派悖论”？
> - **左侧（Panel a）**：通过多达 19（同聚）或 29（异聚）种 MSA-模板组合加上 FSAMG，MULTICOM 在构象空间中撒下一张大网，形成多个离散的构象盆地（Conformational Basins）。
> - **中间（Panel b）**：`Confidence` 是单模型内部对局部几何与跨链界面的物理/统计自信（**界面敏感**）；`PSS` 是所有候选模型两两 `MM-align` 矩阵的行均值（**共识敏感**）。两者取均值得到 `CoPSS`。
> - **右侧（Panel c）**：CASP15 的实战揭示了两者截然不同的失效边界：
>   - **Case A（如 `T1179o`）**：Confidence 出现严重误判（TM-score 排序损失高达 `0.428`），但正确构象在多样性池中占据了主流共识，PSS 以极低的排序损失（`0.03`）成功将其捞出。
>   - **Case B（如 `H1144`、`H1137`）**：这是一个极具警示意义的**“错误多数派陷阱”**——当绝大多数 MSA 组合都稳定地折叠出同一个错误构象（例如 `H1137` 的弯曲尾部，或 `H1144` 的错误结合模式）时，错误构象簇反而拥有极高的 PSS 共识分，把罕见的正确构象（如 `H1137` 直尾或 `H1144` 少数 0.89 高分模型）淹没掉；此时反而是不看群体投票的 `Confidence` 更能敏锐识别出稀缺的正确界面！

**四个 CASP15 参赛预测器的分工差异**：

| 预测器名称 | 组别 | 候选构象池规模 | 主要排序策略 | 是否含 FSAMR 精修 / 人工干预 |
| :--- | :--- | :--- | :--- | :--- |
| **`MULTICOM_qa`** | Server | ~15–195 | 主要用 `Confidence` | 否 / 否 |
| **`MULTICOM_deep`** | Server | ~15–195 | 主要用 `CoPSS`（Confidence + PSS 均值） | 否 / 否 |
| **`MULTICOM_human`** | Human | ~40–315 | 主要用 `CoPSS` + 人工目检微调 | **是**（对多数靶点 Top 模型精修入池）/ **是** |
| **`MULTICOM`** | Human | ~40–315 | 主要用 `PSS` + 人工目检微调 | **是** / **是** |

> [!warning] 容易混淆的命名细节！
> 虽然 `MULTICOM_qa` 名字里带 `qa`，但原文 Methods（Page 12）明确说明：`MULTICOM_qa` 和 `MULTICOM_deep` 服务器分别主要使用 **AlphaFold-Multimer confidence score** 和 **Confidence 与 PSS 的均值（CoPSS）** 进行排序（原文原话：*"The two CASP15 multimer server predictors (MULTICOM_qa and MULTICOM_deep) mainly used the AlphaFold-Multimer confidence score and the average of the confidence score and the PSS score to rank multimer predictions, respectively."*）。而在具体靶点分析中（如 `H1137`），`MULTICOM_qa` 也在部分复杂靶点上受两两相似度选择逻辑影响。具体完整配置差异见原文 Supplementary Table S5（正文未详列）。

### 2.7 Step 7：Foldseek 结构比对迭代精修（FSAMR）

FSAMR（Foldseek Structure Alignment-based Multimer structure Refinement）是把 FSAMG 的思想闭环化，用于对 Top-ranked 初始复合物模型进行迭代打磨：
1. 取一个初始复合物预测结构及其对应的 $\text{MSA}_{\text{unpaired}}$ 与 $\text{MSA}_{\text{paired}}$。
2. 将初始复合物中各亚基的三级结构输入 `Foldseek`，搜索 `pdb_complex` 与 `AlphaFoldDB v1`（过滤阈值同样为 $e\text{-value} \le 0.001$ 或 $\text{TM-score} \ge 0.3$）。
3. 将来自同一 PDB 复合物或同一 AlphaFoldDB 非重叠区域的比对拼接，按 $e$-value 和 TM-score 排序后，取 **Top 50** 条拼接比对**追加到原始 $\text{MSA}_{\text{paired}}$ 中**形成更深的配对 MSA，同时以高排名结构命中作为单体模板。
4. 将增强后的 $\text{MSA}_{\text{paired}}$、原始 $\text{MSA}_{\text{unpaired}}$（异聚体）和模板重新送入定制版 AF-Multimer 生成精修模型。
5. **迭代停止条件**：只要新一轮精修模型的最高置信度高于输入模型，就以新模型与新 MSA 继续下一轮迭代，**最多迭代 5 轮**；最终输出整个精修过程中置信度最高的模型。


## 3. 核心评价指标体系的几何本质与 CASP15 标准

在研读后文的全部基准表格与散点图前，必须彻底厘清蛋白质复合物结构预测中最核心的三大评价指标——**TM-score、DockQ 与 QS-score**——以及 CASP15 官方综合排名公式的几何物理含义。

> [!warning] 科研诚信声明（原文指标边界）
> 1. 本文正文报告了 **CASP15 官方 Z-score**（由 ICS、IPS、TM-score 与 $\text{lDDT}_{\text{oligo}}$ 四项均值构成）、**US-align TM-score**（`-TMscore 6 -ter 1`）以及 **DockQ**（Table 2 中的排序损失与相关性）。
> 2. **原文正文未报告 QS-score 的具体数值**。下方关于 QS-score 以及 DockQ 内部几何拆解的详细数学定义属于 `[背景补充]`，旨在帮助读者建立完整的复合物结构评估知识框架。

![复合物预测评价三大核心指标TM-score、DockQ与QS-score几何含义对比](../attachments/Zotero/liu2023Enhancing/custom_03_complex_metrics_tm_dockq_qs.webp)

> [!tip] 原理插图导读：为什么“高 TM-score”不等于“好结合界面”？
> 对比上图的三个评估视角，可以瞬间看透复合物评估的核心陷阱：
> - **Column 1 — TM-score（US-align，全局拓扑，0–1）**：对整个复合物的所有链进行全局 $C_\alpha$ 骨架叠加，采用长度归一化尺度 $d_0(L) = 1.24 \sqrt[3]{L - 15} - 1.8$。它非常擅长判断整体折叠和亚基大框架是否摆对（通常 $>0.5$ 表示拓扑相似，$>0.85$ 为高质量）；**但盲区在于**：对于一大一小两个亚基（例如大抗原 + 小纳米抗体），只要大亚基自身叠合得很好，即便小亚基结合界面完全歪掉，全局 TM-score 仍可能高达 `0.6–0.7`！
> - **Column 2 — DockQ（结合界面质量，0–1）`[背景补充]`**：专为蛋白-蛋白对接界面设计，将 CAPRI 标准的三个界面指标——天然接触保留率 $F_{\text{nat}}$（跨链重原子 $<5\,\text{\AA}$）、界面骨架均方根偏差 $\text{iRMS}$、以及受体叠合后的配体均方根偏差 $\text{LRMS}$——融合为连续的 $[0,1]$ 分数：
>   $$\text{DockQ} = \frac{F_{\text{nat}} + \frac{1}{1 + (\text{iRMS}/1.5)^2} + \frac{1}{1 + (\text{LRMS}/8.5)^2}}{3}$$
>   对应四大经典质量阈值：$<0.23$（Incorrect）、$[0.23, 0.49)$（Acceptable）、$[0.49, 0.80)$（Medium）、$\ge 0.80$（High）。正因如此，本文 Table 2 才发现：**AF-Multimer 的 `Confidence` 在 DockQ 排序损失上显著优于 `PSS`，因为 `Confidence` 的 80% 权重（ipTM）直击跨链界面！**
> - **Column 3 — QS-score（四级结构打分，0–1）`[背景补充]`**：面向多亚基高阶组装体，统计预测结构与天然结构之间所有跨链 $C_\beta$ 接触对（$<12\,\text{\AA}$，加权计数）的交集与并集之比：
>   $$\text{QS-score} = \frac{|C_{\text{nat}} \cap C_{\text{pred}}|}{|C_{\text{nat}} \cup C_{\text{pred}}|}$$
>   它对化学计量比（stoichiometry）、对称性和多界面拓扑极其敏感，哪怕错装了一个界面都会立刻掉分。
> - **底部横条 — CASP15 官方 Z-score**：为了避免单一指标偏科，CASP15 官方采用四维等权 Z-score 均值，并对所有正 Z-score 靶点求和作为最终排行榜依据：
>   $$Z_{\text{target}} = \frac{Z_{\text{ICS}} + Z_{\text{IPS}} + Z_{\text{TM-score}} + Z_{\text{lDDT}_{\text{oligo}}}}{4}$$
>   其中 ICS（Interface Contact Score）衡量界面接触 F1，IPS（Interface Patch Score）衡量界面残基斑块 Jaccard 相似度，TM-score 衡量全局拓扑，$\text{lDDT}_{\text{oligo}}$ 衡量局部原子距离守恒度。


## 4. 全文图表索引与逐图逐 Panel 深度解剖

### 4.1 全文主图与主表全景索引

| 图表编号 | 原文页码 | 核心内容与验证目标 | 关键定量结论 |
| :--- | :---: | :--- | :--- |
| **Table 1** | Page 3 | CASP15 Top-15 服务器组综合排行（41 靶点） | `MULTICOM_qa` 排名 #3（Z=18.3529, TM=0.7565），超 `NBIS-AF2-multimer`（0.7186）+5.27%；`MULTICOM_deep` 在 14 个 TBM 上以 0.8459 夺冠 |
| **Fig. 1** | Page 4 | `MULTICOM_qa` 明显落后于 `Manifold-E`/`Yang-Multimer` 的 9 个靶点 | 暴露三大软肋：QA 排序失误（T1174o/T1179o/T1181o）、超大复合物拆拼/弯曲误选（H1114/H1137/T1176o）、纳米抗体/抗体-抗原采样与配对困境（H1141/H1144/H1129） |
| **Fig. 2** | Page 4 | `MULTICOM_qa` vs `NBIS-AF2-multimer`（41 靶点 Best-of-5） | 75.61% 靶点 $\ge 0.7$，58.54% $>0.85$；Best-of-5 均分 0.7963 vs 0.7375（+8.0%, $p=0.026$）；9 胜 1 负（差值 $>0.05$） |
| **Fig. 3** | Page 5 | `MULTICOM_qa` 显著击败 `NBIS-AF2-multimer` 的 9 个代表案例 | H1111（0.9400 vs 0.08）、T1187o（0.977 vs 0.495）、T1173o（0.97 vs 0.49）等实现质变飞跃 |
| **Fig. 4** | Page 6 | 仅用序列比对的多样化 MSA+模板采样 vs `NBIS-AF2-multimer`（31 靶点） | 31 靶点 Best-of-5 均分 0.813 vs 0.789；单靠更新库+调参为 0.8013，证明多样化 MSA-模板输入带来额外净增益 |
| **Fig. 5** | Page 7 | FSAMG（Foldseek 结构比对生成）vs `NBIS-AF2-multimer`（26 靶点） | 26 靶点 Best-of-5 均分 0.81 vs 0.79；4 个靶点大幅领先（H1140/H1144/T1173o/T1123o），仅 1 个（H1167）因置信度选错构象落后 |
| **Fig. 6** | Page 7 | FSAMG 的 4 个高光案例 3D 结构对比（Panels a, b, c） | 展示从单体 AF2 结构到复合物叠合的全链路：H1140（0.81754）、H1144（0.88978）、T1123o（0.893）、T1173o（0.97304） |
| **Table 2** | Page 8 | 三种 QA 排序方法（Confidence / PSS / CoPSS）在 TM-score 与 DockQ 上的对比 | CoPSS 在 Server TM-score 损失（0.0842）与全部 4 项相关性中均夺冠；Confidence 在两套数据集的 DockQ 损失上最低（0.1003 / 0.0979） |
| **Fig. 7** | Page 11 | MULTICOM 复合物预测系统七步全景工作流 | 清晰呈现“单体预测 $\to$ 序列拼接 + Foldseek 并行生成 $\to$ 融合重排序 $\to$ Foldseek 迭代精修”的工程闭环 |


### 4.2 Table 1 深度剖析：CASP15 服务器组 Top-15 盲测成绩单

| 排名 | 服务器名称 | 正 Z-score 总和（>0.0） | 提交靶点数 | 41 靶点 Top-1 均 TM-score | 14 TBM 均 TM-score | 27 FM & FM/TBM 均 TM-score |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | `Yang-Multimer` | **24.6946** | 38 | 0.7138 | 0.8235 | 0.6569 |
| 2 | `Manifold-E` | <u>18.8589</u> | 41 | **0.7665** | 0.8211 | **0.7382** |
| **3** | **`MULTICOM_qa`** | **18.3529** | **41** | <u>**0.7565**</u> | **0.8111** | <u>**0.7281**</u> |
| 4 | `DFolding-server` | 17.0135 | 33 | 0.5978 | 0.6634 | 0.5637 |
| **5** | **`MULTICOM_deep`** | **16.2869** | **41** | **0.7416** | **0.8459** | **0.6875** |
| 6 | `UltraFold_Server` | 15.7081 | 41 | 0.6961 | 0.7884 | 0.6483 |
| 7 | `MultiFOLD` | 15.2358 | 41 | 0.6643 | 0.7366 | 0.6268 |
| 8 | `MUFold` | 14.0905 | 41 | 0.7195 | <u>0.8401</u> | 0.6569 |
| 9 | `Kiharalab_Server` | 13.5184 | 40 | 0.6703 | 0.7597 | 0.6240 |
| 10 | `ColabFold` | 12.7694 | 39 | 0.6339 | 0.7148 | 0.5920 |
| **11** | **`NBIS-AF2-multimer`（标准基线）** | **12.2710** | **41** | **0.7186** | **0.8163** | **0.6680** |
| 12 | `RaptorX-Multimer` | 11.9178 | 40 | 0.6744 | 0.7800 | 0.6196 |
| 13 | `Yang-Server` | 10.4950 | 19 | 0.3578 | 0.6174 | 0.2232 |
| 14 | `DFolding-refine` | 9.3295 | 36 | 0.6584 | 0.8144 | 0.5775 |
| 15 | `GuijunLab-Assembly` | 8.6000 | 41 | 0.6701 | 0.7690 | 0.6188 |

> [!info] 表格核心洞见
> 1. **Z-score 与平均 TM-score 排名的“偏科效应”**：`Yang-Multimer` 漏交了 3 个靶点（按规则缺失靶点 TM-score 记 0，拉低其均分至 `0.7138`），但仍以 `24.6946` 登顶 Z-score 榜首——因为 Z-score 极大奖励“在绝大多数对手全军覆没的极难靶点上做出高分预测”的选手，而平均 TM-score 则对 41 个靶点等权计分。
> 2. **TBM vs FM 的分化**：`MULTICOM_deep`（主要采用 CoPSS 排序）在 14 个有模板的 TBM 靶点上拿到全场最高的 **`0.8459`**，而 `MULTICOM_qa`（主要采用 Confidence 排序）在 27 个无完整模板的困难 FM / FM-TBM 靶点上飙至 **`0.7281`**（全场第二，仅次于 `Manifold-E` 的 `0.7382`），比标准 `NBIS-AF2-multimer`（`0.6680`）暴涨 **+0.0601（+9.0%）**！这说明越是困难的自由建模靶点，MULTICOM 的多样化采样与置信度筛选越有压倒性优势。
> 3. **Best-of-5 排名（Supplementary Table S1）**：按五选一最佳成绩计 Z-score，`MULTICOM_deep` 与 `MULTICOM_qa` 更是分别高居 26 个服务器中的**第 2 名与第 3 名**；人工组 `MULTICOM_human` 与 `MULTICOM` 在 Top-1 榜位列全 87 组第 7、第 10，在 Best-of-5 榜位列全 84 组第 10、第 14。


### 4.3 Fig. 1 深度剖析：`MULTICOM_qa` 表现落后于顶尖对手的 9 个靶点（失败归因教科书）

![Fig. 1 MULTICOM_qa表现落后的9个靶点](../attachments/Zotero/liu2023Enhancing/fig1_underperformed_targets.webp)

Fig. 1 非常坦诚地展示了 `MULTICOM_qa` 的 Top-1 提交模型比 `Manifold-E` 或 `Yang-Multimer` 落后超过 `0.08` TM-score 的全部 9 个靶点。按物理与工程失效机理，这 9 个案例可精准归类为 **4 大瓶颈**：

1. **瓶颈一：构象池里有好模型，但 QA 排序没选到 Top-1（`T1174o`、`T1179o`、`T1181o`）**
   - `T1174o`（A3 同源三聚体）：`MULTICOM_qa` Top-1 仅 `0.448` vs `Manifold-E` `0.737`。
   - `T1179o`（A2 同源二聚体）：`MULTICOM_qa` Top-1 `0.75` vs `Yang-Multimer` `0.843`（实际上 `MULTICOM_qa` 池中 Best-of-5 达 `0.876`，见 Fig. 3）。
   - `T1181o`（A3 同源三聚体）：`MULTICOM_qa` Top-1 `0.669` vs `Manifold-E` `0.882`（实际 Best-of-5 达 `0.854`，见 Fig. 3）。
   - **启示**：在后续人工组阶段，`MULTICOM_human` 成功把 `T1174o` 和 `T1181o` 的正确构象提到了 Top-1。

2. **瓶颈二：80GB GPU 显存爆仓 $\to$ 拆拼失误或错误共识主导（`H1114`、`H1137`）**
   - `H1114`（$\text{A}_4\text{B}_8\text{C}_8$，共 **7,988 残基**）：显存不足，MULTICOM 尝试拆分预测了 `ABC`、`AB2C2`、`A3B3C3`、`AB4C2`、`B8`，却**漏掉了最关键的中心骨架亚复合物 `A4`**，无法拼接全长，最终只能提交 `AB2C2`（TM-score 仅 `0.244` vs `Manifold-E` `0.882`）。
   - `H1137`（$\text{A}_1\text{B}_1\text{C}_1\text{D}_1\text{E}_1\text{F}_1\text{G}_2\text{H}_1\text{I}_1$，共 **3,939 残基**）：6 链跨膜螺旋通道（A–F）同时预测出了“直尾”与“弯尾”两种构象；虽然直尾更准确（且 AF-Multimer 置信度更高），但弯尾在构象池中出现频次更高，导致基于两两相似度的排序误选了弯尾（Top-1 仅 `0.685` vs `Manifold-E` `0.770`）。

3. **瓶颈三：纳米抗体与抗体-抗原复合物的“无共进化 + 采样不足”难题（`H1141`、`H1144`、`H1129`）**
   - `H1141`（$\text{A}_1\text{B}_1$，纳米抗体-抗原）：MULTICOM 整个构象池最高 TM-score 仅 `0.6838`（Top-1 `0.669`），远逊于 `Manifold-E` 的 `0.96`。
   - `H1144`（$\text{A}_1\text{B}_1$，纳米抗体-抗原）：池中其实生成了高达 **`~0.89`** 的好结构，但因数量稀少，被排序算法淹没在低质量常见构象中（Top-1 仅 `0.681` vs `Yang-Multimer` `0.987`）。
   - `H1129`（$\text{A}_1\text{B}_1$，抗体-抗原）：单链配对方法一条有效跨链配对都找不到，只能靠 6 种默认组合生成区区 30 个模型，最高 TM-score 仅 `0.8149`（Top-1 `0.724` vs `Yang-Multimer` `0.964`）。
   - **作者给出的核心处方**：对纳米抗体/抗体-抗原靶点，① 必须大幅增加采样规模（如 Wallner 组生成 $>1000$ 个模型），使稀缺的高分构象涌现出明显高于错误构象的置信度尖峰；② **不要强制进行跨链 MSA 配对（不配对反而更好）**，因为抗体 CDR 环与抗原之间天然不存在跨物种共进化！

4. **瓶颈四：多界面高阶对称同聚体的组合爆炸（`T1176o`）**
   - `T1176o`（$\text{A}_8$ 同源八聚体）：AF-Multimer 虽能直接跑全长，但两两亚基之间存在 **$>4$ 种**可能的相互作用界面，拆成 A2/A3 预测又产生多种难以拼合的界面构象。`MULTICOM_qa` 仅 `0.196`、`Manifold-E` 仅 `0.379`，**全 CASP15 没有任何一组达到 TM-score $>0.5$**。


### 4.4 Fig. 2 与 Fig. 3 深度剖析：`MULTICOM_qa` 全面压制标准 AlphaFold-Multimer

![Fig. 2 MULTICOM_qa与NBIS-AF2-multimer在41个靶点上的对比](../attachments/Zotero/liu2023Enhancing/fig2_multicom_vs_nbis_41targets.webp)

- **Fig. 2a（41 靶点 Best-of-5 TM-score 升序分布）**：
  - 橙色点为 14 个 TBM 靶点，蓝色点为 27 个 TBM/FM 与 FM 靶点。
  - **31/41（75.61%）** 靶点达到 $\text{TM-score} \ge 0.7$；**24/41（58.54%）** 达到高精度 $\text{TM-score} > 0.85$；全部 41 靶点平均 Best-of-5 TM-score 达 **`0.7963`**。
  - 仅 5 个靶点 $<0.5$：三个超大/多界面复合物（`H1114`、`T1176o`、`T1115o`），以及两个极其特殊的短链同源二聚体 **`T1160o` 与 `T1161o`**（每链仅 48 个残基，彼此仅相差 5 个氨基酸，却因结晶条件不同折叠成两种截然不同的构象；AF-Multimer 给错误构象打出了 $>0.8$ 的极高置信度，属于全赛场公认的异常离群靶点）。
- **Fig. 2b（`MULTICOM_qa` vs `NBIS-AF2-multimer` 对角线散点图）**：
  - 绝大多数散点落在红色 $y=x$ 对角线之上或紧贴对角线。
  - 整体 Best-of-5 均值：**`0.7963` vs `0.7375`（相对提升 +8.0%，单侧 Wilcoxon 符号秩检验 $p = 0.026$）**。
  - 显著胜出（差值 $>0.05$）：**9 个靶点**（图中高亮标注）；显著落后（差值 $>0.05$）：仅 **1 个靶点（`H1157`）**。

![Fig. 3 MULTICOM_qa显著超越NBIS-AF2-multimer的9个经典案例](../attachments/Zotero/liu2023Enhancing/fig3_nine_notable_improvements.webp)

- **Fig. 3（9 个显著超越基线的 3D 结构铁证）**：
  - `H1111`（$\text{A}_9\text{B}_9\text{C}_9$ 27 聚体大环）：`MULTICOM_qa` 通过亚复合物拆分（关键骨架 C9）+ Modeller 组装拿到惊人的 **`0.9400`**，而 `NBIS-AF2-multimer` 因显存不足只能交一个 `ABC` 三聚体碎片（`0.08`）。
  - `T1187o`（$\text{A}_2$）与 `T1173o`（$\text{A}_3$）：基线完全折错界面（`0.495` 与 `0.49`），MULTICOM 几乎达到原子级完美复现（**`0.977`** 与 **`0.97`**）。
  - `H1135`（$\text{A}_9\text{B}_3$）、`H1137`（9 链 3,939 残基）、`T1123o`（$\text{A}_2$）、`T1179o`（$\text{A}_2$）、`T1181o`（$\text{A}_3$）、`T1115o`（$\text{A}_{16}$）：全线大幅领先（详见图内各面板具体数值）。


### 4.5 Fig. 4 与 100 异聚体消融实验：多样化 MSA 的威力 vs 暴力增采

![Fig. 4 多样化MSA与模板采样在31个靶点上的对比](../attachments/Zotero/liu2023Enhancing/fig4_diverse_msa_template_31targets.webp)

- **Fig. 4（31 个 CASP15 靶点纯净消融）**：
  - 剔除了 10 个不可直接比较的靶点（`T1115o`/`T1192o`/`H1185` 缺乏天然结构；`H1171`/`H1172` 存在多构象；`H1111`/`H1114`/`H1135`/`H1137`/`T1176o` 因显存不足全长生成 $<5$ 个）。
  - 在剩余 31 个靶点上，仅靠序列比对组件产生的多样化 MSA-模板组合（全部按 AF-Multimer 置信度选 Top-5），Best-of-5 均分达到 **`0.813`**，明显高于 `NBIS-AF2-multimer` 的 **`0.789`**；而仅做“更新数据库 + 调大 `num_ensemble_eval=3`/`num_recycle=5`”的单一默认变体得分为 **`0.8013`**。这精准剥离出了**“参数/库升级（+0.0123）”**与**“多样化 MSA-模板采样（再 +0.0117）”**各自的双重贡献。

- **事后 100 个非冗余 PDB 异聚体严格对照实验（2022-04-01 至 2022-12-09，无模板）**：
  - 严格过滤标准：长度 $\le 1536$ 残基、分辨率 $\le 4\,\text{\AA}$、链数 $\le 8$、链间序列一致性 $<0.9$、至少 10 对跨链重原子接触（$<5\,\text{\AA}$）、与 2022-04-01 前 PDB 单体序列一致性 $<0.4$、HHSearch（$e<1$）无模板命中、MMseqs2 0.3 聚类去冗余。
  - **反直觉但极其深刻的发现**：
    1. 单独看某一种配对 MSA（各跑 25 个模型，无模板）：`default_multimer` Top-1 为 `0.799`、Top-5 为 `0.8206`，反而略高于 13 种自研 $\text{MSA}_{\text{paired}}$ 中的**任意单一一种**（Top-1 范围 `0.7697–0.788`，Top-5 范围 `0.7954–0.8153`，其中 7 种 Top-1 与 5 种 Top-5 与默认无显著差异）。
    2. **组合（`combine`）vs 暴力采样（`default_multimer` × 325）**：将 13 种 MSA 各 25 个模型合并为 325 个模型池（`combine`），与 `default_multimer` 单一 MSA 暴力生成 325 个模型对比：
       - `combine`（325 模型）：Top-1 **`0.8045`** / Best-of-5 **`0.8317`**。
       - `default_multimer`（325 模型）：Top-1 **`0.7997`** / Best-of-5 **`0.8212`**。
       - 而 `default_multimer` 从 25 个暴力扩增到 325 个（算力翻 13 倍！），Top-1 仅微增 **`+0.0004`**（原文给出差值 0.0004/0.0006），几乎原地踏步！
    - **铁律结论**：**“三个臭皮匠顶个诸葛亮”**——即便单种备选 MSA 不如默认 MSA，多源 MSA 集合提供的**输入分布多样性与互补性**，其提升幅度远远碾压在同一份默认 MSA 上盲目增加随机种子采样次数！


### 4.6 Fig. 5 与 Fig. 6 深度剖析：Foldseek 结构比对生成（FSAMG）的破局之道

![Fig. 5 FSAMG与NBIS-AF2-multimer在26个靶点上的对比](../attachments/Zotero/liu2023Enhancing/fig5_fsamg_vs_nbis_26targets.webp)

![Fig. 6 FSAMG的4个代表性高分案例结构对比](../attachments/Zotero/liu2023Enhancing/fig6_fsamg_four_good_cases.webp)

- **Fig. 5（26 个公共 CASP15 靶点对比）**：FSAMG 仅需生成 10–25 个模型，Best-of-5 均分就达到 **`0.81`**，超越标准 `NBIS-AF2-multimer` 的 **`0.79`**。图中 4 个橘色点远远高出对角线（`T1173o`、`H1144`、`H1140`、`T1123o`），仅 1 个点（`H1167`，抗体-抗原）明显低于对角线（`0.529` vs `0.802`）——而且 `H1167` 并非没生成出来，池子里其实有 TM-score $\simeq 0.8$ 的好构象，只是置信度把前 5 名全选到了 $\simeq 0.5$ 的坏构象簇里。
- **Fig. 6（Panels a: AF2 单体输入；b: FSAMG 复合物预测；c: 青色预测 vs 金色天然结构叠合）四大高光机理解剖**：
  1. **`H1140`（$\text{A}_1\text{B}_1$，纳米抗体，TM-score = `0.81754` vs 基线 `0.622`）**：Foldseek 没有找到覆盖双链的配对比对（$\text{MSA}_{\text{paired}}$ 为空），仅用 Foldseek 扩充了单链 $\text{MSA}_{\text{unpaired}}$ 与相似结构模板，就大幅超越了有 ~1000 条配对比对的序列法变体（`0.626`）！
  2. **`H1144`（$\text{A}_1\text{B}_1$，纳米抗体，TM-score = `0.88978` vs 基线 `0.683`）**：FSAMG 仅向 $\text{MSA}_{\text{paired}}$ 放入了 **2 条**配对比对，却远胜塞入 ~1000 条配对比对的其他变体。**这直接坐实了“纳米抗体跨链配对有害论”**：没有共进化硬配对，只会给 Evoformer 注入虚假的跨链相关噪声！
  3. **`T1123o`（$\text{A}_2$，同源二聚体，TM-score = `0.893` vs 基线 `0.825`）**：原始 $\text{MSA}_{\text{paired}}$ 极其浅薄（仅 26 条序列），FSAMG 通过结构比对额外补入 10 条配对比对，并搜出 4 个高质量单体模板（`5W1NA`、`5KOUA`、`5W1ND`、`5KOVA`），Top-5 模型全部稳定在 `0.873–0.893`。
  4. **`T1173o`（$\text{A}_3$，同源三聚体，TM-score = `0.97304` vs 基线 `0.490`）**：原始 $\text{MSA}_{\text{paired}}$ 已经超过了 AF-Multimer 的 2048 条上限，因此 MSA 增量几乎无效；真正一锤定音的是 Foldseek 挖出了 **4 个关键同源三聚体结构模板**（来自 `4UW7` 的 `4UW7A`/`4UW4B`/`4UW7C` 及来自 `5AQ5` 的 `5AQ5B`），直接让 FSAMG 生成的模型中有 **60%** 达到 $\text{TM-score} > 0.95$，而其他方法一个都没达到！


### 4.7 Table 2 深度剖析：QA 排序方法（Confidence / PSS / CoPSS）与 FSAMR 精修实测

| QA 排序方法 | Server TM-score Loss ($\downarrow$) | Server TM-score Corr ($\uparrow$) | Server DockQ Loss ($\downarrow$) | Server DockQ Corr ($\uparrow$) | Human TM-score Loss ($\downarrow$) | Human TM-score Corr ($\uparrow$) | Human DockQ Loss ($\downarrow$) | Human DockQ Corr ($\uparrow$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Confidence`** | 0.0866 | 0.3447 | **0.1003** | <u>0.3776</u> | **0.0505** | 0.3845 | **0.0979** | <u>0.4328</u> |
| **`PSS`** | <u>0.0853</u> | <u>0.3767</u> | 0.1373 | 0.3455 | 0.0892 | <u>0.3853</u> | 0.1224 | 0.4257 |
| **`CoPSS`** | **0.0842** | **0.3898** | <u>0.1053</u> | **0.4073** | <u>0.0625</u> | **0.4078** | <u>0.1171</u> | **0.4590** |

> [!info] Table 2 核心发现（31 个靶点）
> - **相关性全满贯**：`CoPSS` 在 Server 与 Human 两套数据集的 TM-score 和 DockQ 全部 4 项 Pearson 相关性上均位列**第一**（`0.3898` / `0.4073` / `0.4078` / `0.4590`），证明融合两者能最稳健地排序整个构象池。
> - **界面排序损失谁最强？** 在直接反映结合界面精度的 **DockQ Ranking Loss** 上，`Confidence` 在两套数据集均最低（`0.1003` / `0.0979`），明显优于只看全局骨架一致性的 `PSS`（`0.1373` / `0.1224`）。
> - **为什么 `CoPSS` 不是所有场景的银弹？** 作者诚实指出：简单 50/50 平均在某些靶点（如 Human 集 TM-score Loss：`0.0625` vs Confidence `0.0505`）仍不及单用 `Confidence`，如何根据构象池分布自适应加权组合 Confidence 与 PSS 仍是开放课题。

**FSAMR 迭代精修实测（19 个 CASP15 靶点）**：
- **无门控直接精修**：平均最高 TM-score 为 `0.750`，几乎等同于原始的 `0.752`——原因在于“双刃剑”效应：
  - 正向暴涨案例 `T1187o`：TM-score 从 `0.689` 飙升至 **`0.899`**（受益于新补入的 Foldseek 配对比对）。
  - 负向崩盘案例 `T1153o`：TM-score 从 `0.928` 暴跌至 **`0.484`**，但**好消息是 AF-Multimer 置信度同步从 `~0.9` 断崖式跌至 `~0.48`**，完全可被监测！
- **置信度门控规则（$\Delta\text{Confidence} \ge 0.2$）**：仅当精修后置信度比初始模型高出至少 `0.2` 时才采纳精修结果，平均最高 TM-score 稳步提升至 **`0.752` vs 原始 `0.740`**。


### 4.8 Fig. 7 深度剖析：MULTICOM 七步系统架构原图对照

![Fig. 7 MULTICOM复合物结构预测系统七步工作流](../attachments/Zotero/liu2023Enhancing/fig7_multicom_workflow.webp)

Fig. 7 完整凝练了 MULTICOM 的工程模块化思想：
- **上游分叉（Box 1 $\to$ Box 2/3 & Box 5）**：单体结构预测（虚线蓝框 Box 1）同时输出两路资产——面向传统序列/模板拼接的“单体 MSA + 单体模板”（Box 2 & 3 $\to$ Box 4），以及面向 3D 远缘结构检索的“单体预测 3D 结构 + MSA”（Box 5 FSAMG）。
- **中游汇流（Box 4 + Box 5 $\to$ Box 6）**：序列路与结构路产生的全部构象汇入同一个候选池，统一接受 Confidence / PSS / CoPSS 三套 QA 标尺的筛选。
- **下游闭环（Box 6 $\to$ Box 7）**：Top-ranked 复合物再经过基于 `pdb_complex` 和 `AlphaFoldDB` 的 FSAMR 迭代精修，实现“以结构搜结构、以结构补 MSA”的正反馈闭环。


## 5. 深层机理洞察：MSA 有效序列数（$\text{Neff}$）与超大复合物极限

### 5.1 为什么单体 $\text{Neff}$ 相关性高达 0.777，复合物却暴跌至 0.240？

作者在 31 个复合物靶点上用 `default_multimer` 计算了加权复合物有效序列数：

$$\text{Neff}_{\text{multimer}} = \sum_{i=1}^{n} \frac{L_i}{L} \, \text{Neff}(\text{MSA}_i)$$

其中 $n$ 为亚基数，$L_i$ 为第 $i$ 个亚基的长度，$L$ 为复合物总长，$\text{MSA}_i$ 为第 $i$ 个亚基的非配对 MSA 与配对 MSA 对应切片的合并。结果令人警醒：
- 在 CASP15 单体预测中，$\text{Neff}$ 与 GDT-TS 的相关系数高达 **`0.777`**；
- 但在复合物预测中，$\text{Neff}_{\text{multimer}}$ 与平均 TM-score 的相关系数暴跌至仅 **`0.240`**！
- **物理根源**：$\text{Neff}_{\text{multimer}}$ 只能衡量各条链自身有多“深”，却**完全无法表征跨链配对 MSA 中真正编码界面共进化信号的纯度与信噪比**。

### 5.2 超大复合物（>3,900 残基）的“拆分—拼装”工程范式与死穴

在三台配备 192 核 AMD EPYC 7552 CPU 与单张 NVIDIA A100（80GB / 40GB）的服务器上，面对 `H1111`（27 链）、`H1114`（7,988 残基）、`T1115o`（4,608 残基）、`H1137`（3,939 残基）等巨型复合物，A100 80GB 显存直接 OOM。MULTICOM 采用**“亚复合物拆分预测 + 重叠链 Modeller 模板拼装”**策略：
- **成功范例 `H1137`（$\text{A}_1\text{B}_1\text{C}_1\text{D}_1\text{E}_1\text{F}_1\text{G}_2\text{H}_1\text{I}_1$）**：依据模板先预测前 6 链（A–F）形成“环 + 尾”结构 $\to$ 切掉长尾，仅用 6 链的环结构与 G/H/I 链联合预测 9 链无尾结构 $\to$ 用 `Modeller` 以共享的 6 链环为锚点拼接出全长（`MULTICOM_qa` 达 `0.755` vs 基线 `0.592`）。
- **核心死穴**：大复合物可能的亚复合物组合太多，**如何在有限时间内精准锁定“串联全局的枢纽亚复合物”**（如 `H1111` 的 `C9` 环、`H1114` 被漏掉的 `A4` 枢纽）仍是极具挑战的组合优化难题。


## 6. 批判性评估与蛋白质设计（干实验过滤）实战迁移指南

> [!tip] 对当下蛋白质设计（含 VHH 纳米抗体 / De Novo Binder 干实验过滤）的 5 条黄金启示
> 1. **抗体/纳米抗体设计千万别盲目开跨链 MSA 配对！** 本文 `H1140`、`H1144`、`H1129` 的血泪教训证明：对于人工设计或免疫系统体细胞高频突变产生的 VHH/抗体-抗原复合物，跨链配对不仅无效，塞入上千条假配对反而会摧毁结合界面预测。实战中应**关闭跨链配对（单链 unpaired MSA 或仅保留靶标抗原 MSA，VHH 走单序列/浅层 MSA）**，并把算力省下来做大规模构象采样。
> 2. **多样性采样远胜单输入暴力增采**：100 异聚体消融实验用冷冰冰的数字证明，单一默认 MSA 算力翻 13 倍（25 $\to$ 325）只涨 `+0.0004` TM-score；在干实验结构验证（in silico refolding / filtering）中，与其在同一配置下死磕几十个 seed，不如通过**多套 MSA 深度/模板开关/Dropout 扰动**构造多样化输入。
> 3. **切忌用预测单体当复合物模板去比置信度**：Step 3 明确踩坑警示——将 AF2 预测的单体作为模板喂给 AF-Multimer，会严重虚高输出的 Confidence（ipTM/pTM），在干实验打分排序中极易制造假阳性！
> 4. **重排序必须警惕“错误多数派共识”**：如果只用集群共识（PSS）选模型，一旦模型系统性偏向某种错误对接模式（如 `H1137` 弯尾或 `H1144` 常见假结合），共识分反而会把罕见真解淘汰掉；对于结合界面筛选，应以界面敏感的 **ipTM / Confidence** 为锚，结合 **DockQ / PAE-interaction** 与 **PSS** 交叉诊断。
> 5. **远缘/孤儿靶点善用 Foldseek 3D 结构检索补血**：当序列同源物极少（如 `T1123o` 仅 26 条序列）或常规模板库一无所获（如 `T1173o`）时，用 Foldseek 搜 `pdb_complex` 与 `AlphaFoldDB` 往往能挖出决定性的同源多聚体骨架模板。

### 本文局限性客观审视

1. **未涉及模型权重微调与扩散架构**：MULTICOM 完全基于 `AlphaFold-Multimer v2.2.0` 的外围工程封装，未引入后续 v2.3 权重、Dropout 采样（如 Wallner 组 AFsample）或全原子扩散架构（`[背景补充]` 如 AlphaFold3 / Boltz / Protenix）。
2. **CoPSS 静态等权融合过于粗糙**：Table 2 显示 50/50 简单平均在 Human 集 TM-score 与 DockQ 排序损失上反而略输单用 Confidence，缺乏基于构象簇熵或界面 PAE 的自适应权重机制。
3. **FSAMR 精修增益有限且计算昂贵**：无门控精修几乎无平均增益（`0.750` vs `0.752`），加 `0.2` 置信度门控后也仅微增 `+0.012`，投入产出比需按靶点难度权衡。


## 7. 精读自测题（5 题，点击展开核对答案）

> [!question] Q1：在 100 个非冗余 PDB 异聚体的事后消融实验中，为什么“13 种单打独斗都不如 `default_multimer` 的配对 MSA 组合池（325 模型）”却能击败“单一 `default_multimer` 暴力生成 325 个模型”？这揭示了什么本质规律？
>
> > [!success]- 点击查看参考答案
> > 在 100 个异聚体（无模板）基准上，单一 `default_multimer`（25 模型）Top-1 为 `0.799`、Best-of-5 为 `0.8206`，均略高于 13 种自研 MSA 的任意单独一种（Top-1 `0.7697–0.788`）。但将 `default_multimer` 暴力扩增至 325 模型时，Top-1 仅微增 `+0.0004`（至 `0.7997`）、Top-5 仅微增 `+0.0006`（至 `0.8212`）；而 13 种 MSA 合并的 325 模型池（`combine`）Top-1 达 **`0.8045`**、Top-5 达 **`0.8317`**。这证明不同跨链配对来源（物种注释、UniProt 邻近、STRING、PDB）在不同靶点上具有强烈的**输入互补性**——改变输入分布以打破能量面局部极小值，远比在固定输入下堆砌随机种子采样更有效。

> [!question] Q2：在 `H1140` 与 `H1144` 两个纳米抗体-抗原靶点上，FSAMG 为什么能在几乎不提供跨链配对（0 条或 2 条 $\text{MSA}_{\text{paired}}$）的情况下，大幅击败拥有 ~1000 条跨链配对的序列法变体？
>
> > [!success]- 点击查看参考答案
> > 纳米抗体（及抗体）与抗原之间是免疫选择而非物种共同进化的产物，其序列 MSA 中天然**不存在跨链共进化信息**。强行按物种或数据库规则配对出 ~1000 条 $\text{MSA}_{\text{paired}}$，实际上向 AlphaFold-Multimer 注入了大量虚假的跨链残基相关性噪声，反而破坏了界面预测。FSAMG 保留了几乎为空的 $\text{MSA}_{\text{paired}}$（避免噪声），同时通过 Foldseek 增强了单链 $\text{MSA}_{\text{unpaired}}$ 与结构模板，从而分别拿下了 `0.818`（vs 基线 `0.622`）和 `0.890`（vs 基线 `0.683`）的高分。

> [!question] Q3：结合 Table 2 与 `T1179o` / `H1137` / `H1144` 案例，解释 AlphaFold-Multimer `Confidence` 与两两结构相似度 `PSS` 各自的优势与致命盲区。
>
> > [!success]- 点击查看参考答案
> > - **`Confidence` 优势**：对结合界面精度高度敏感，在 Server 与 Human 两套数据集上的 **DockQ Ranking Loss 均最低**（`0.1003` 与 `0.0979`），且在正确构象稀缺时不被多数派淹没（如 `H1137` 直尾、`H1144` 少数高分模型）。**盲区**：在个别靶点上会出现严重过自信误判（如 `T1179o` 的 TM-score 损失高达 `0.428`，以及 `T1160o`/`T1161o` 错构象仍获 $>0.8$ 高分）。
> > - **`PSS` 优势**：基于 `MM-align` 群体共识，能有效纠偏单模型过自信（在 `T1179o` 上将排序损失从 `0.428` 压低至 `0.03`）。**盲区**：只看出现频次，当构象池被错误的常见构象主导时（如 `H1137` 弯尾、`H1144` 错对接），PSS 会系统性淘汰罕见的正确构象，导致 DockQ 损失偏高（`0.1373` / `0.1224`）。

> [!question] Q4：FSAMR 迭代精修在 `T1153o` 上为何出现灾难性退化（TM-score 从 `0.928` 跌至 `0.484`），MULTICOM 提出了什么工程安全阀来化解这一风险？
>
> > [!success]- 点击查看参考答案
> > FSAMR 向 $\text{MSA}_{\text{paired}}$ 追加 Foldseek 搜出的 Top 50 拼接比对并引入新模板，对某些原本已有高质量预测的靶点（如 `T1153o`）反而可能引入偏置干扰，导致结构大幅退化。但原文发现，退化时 AF-Multimer 自身置信度会同步剧烈下跌（`T1153o` 从 `~0.9` 暴跌至 `~0.48`）。因此，MULTICOM 设立了**置信度门控安全阀**：仅当精修模型的置信度比初始模型**提高至少 `0.2`** 时才采纳精修结果，从而在 19 个靶点上将平均最高 TM-score 从 `0.740` 稳定提升至 `0.752`。

> [!question] Q5：为什么在 MULTICOM 的 Step 3 中，作者明确警告“将预测的单体三级结构直接作为复合物模板（第 5 类模板）不如前 4 类 PDB 模板实用”？同时，为什么复合物的 $\text{Neff}_{\text{multimer}}$ 与预测精度的相关性（`0.240`）远低于单体（`0.777`）？
>
> > [!success]- 点击查看参考答案
> > 1. **预测单体作模板的隐患**：由于预测单体本身已与目标序列 100% 匹配，喂入后会导致 AlphaFold-Multimer 对输出模型产生**严重虚高的置信度（highly inflated confidence scores）**，既干扰构象池内的跨模型排序，又缺乏真实复合物界面的几何约束。
> > 2. **$\text{Neff}_{\text{multimer}}$ 低相关性原因**：公式 $\text{Neff}_{\text{multimer}} = \sum_{i=1}^{n} \frac{L_i}{L} \text{Neff}(\text{MSA}_i)$ 只是各亚基自身 MSA 深度的加权平均，它反映的是单链折叠的进化信息量，而**无法度量跨链配对序列中真正有效编码蛋白-蛋白相互作用界面的共进化信号质量**，因此难以预测复合物四级结构的组装精度。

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
