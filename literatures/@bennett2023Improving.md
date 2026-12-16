---
title: "Improving de novo protein binder design with deep learning"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 结合蛋白设计
  - 干实验过滤
  - AF2-Initial-Guess
  - ProteinMPNN-FastRelax
authors:
  - "Nathaniel R Bennett"
  - "Brian Coventry"
  - "Inna Goreshnik"
  - "Buwei Huang"
  - "Aza Allen"
  - "Dionne Vafeados"
  - "Ying Po Peng"
  - "Justas Dauparas"
  - "Minkyung Baek"
  - "Lance Stewart"
  - "Frank DiMaio"
  - "Steven De Munck"
  - "Savvas N Savvides"
  - "David Baker"
journal: "Nature Communications"
year: 2023
published: "2023-05-06"
doi: "10.1038/s41467-023-38328-5"
status: "精读完成"
related:
  - "[[@cao2022Design]]"
  - "[[@jumper2021Highly]]"
  - "[[@baek2021Accurate]]"
  - "[[@dauparas2022Robust]]"
  - "[[@watson2023Novo]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: bennett2023Improving
zotero-key: IJ2VLPAP
zotero_uri: zotero://select/library/items/IJ2VLPAP
---

# Improving de novo protein binder design with deep learning — 利用深度学习结构预测过滤与图神经网络赋序将从头结合蛋白设计成功率暴拉近十倍 (`dl_binder_design`)

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/IJ2VLPAP)
> - **PDF 附件**：[IJ2VLPAP.pdf](zotero://open-pdf/library/items/25DZ4G2F)
> - **核心元数据**：*Nature Communications* 14, 2625 (2023; Accepted 2023-04-24) · DOI: `10.1038/s41467-023-38328-5` · 标配工具库：[nrbennet/dl_binder_design](https://github.com/nrbennet/dl_binder_design)
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（结合蛋白两大失败根因定位 × `AF2 Initial Guess` 与 **`pAE_interaction < 10`** 黄金滤网 × **`ProteinMPNN-FastRelax`** 协同循环 × 湿实验命中率暴增 `8–30×`）

---

> [!abstract] 一句话核心贡献与历史坐标
> **Bennett & Coventry et al. (*Nature Communications*, 2023)** 解决了从头蛋白质结合剂（*de novo* protein binder）设计领域长期面临的“湿实验命中率极低（$<0.1\%$）”痛点。作者将结合剂设计失败严格解构为 **Type I（单体未按设计折叠）** 与 **Type II（单体折对但未按设计结合）** 两类，首次提出 **AlphaFold2 `initial guess`（初始猜测坐标注入）+ 靶蛋白模板（Target Template）** 复合物评估协议，确立了跨链预测对齐误差 **`pAE_interaction < 10`** 作为干实验过滤的黄金标准，并结合 **ProteinMPNN-FastRelax** 循环序列设计。该框架在 10 个历史靶点回测与 4 个全新靶点前瞻性湿实验中，将**实验成功率提升近 10 倍**（LTK 8 倍、IL-2Rα Site 1 高达 30 倍，并从 0 攻克 ALK 与 IL-10Rα），同时将**算力产出效率提升约 8 倍**，奠定了现代 *in silico* 结合蛋白筛选（如后续 RFdiffusion + ProteinMPNN + AF2 管线）的工程基石。

## 1. 全文图表与自制原理图索引

为方便快速检索，下表汇总了本文档嵌入的全部文献原图（300 DPI 精裁）与原创科普原理图：

| 编号 | 文件路径（相对打包目录） | 类型 | 核心解析内容 |
| :--- | :--- | :--- | :--- |
| **原理图 1** | `assets/concept_01_af2_initial_guess.webp` | 自制原理图 | AF2 `Initial Guess` 坐标注入机制 vs. 传统盲预测（`prev_pos` 初始化与“一致性检验”原理） |
| **原图 Fig. 1** | `assets/fig1_monomer_complex_metrics.webp` | 文献原图 | Type I/II 失败能量景观示意图，以及 Cao 2022 全部 10 个靶点单体/复合物过滤指标 Top 1% 成功率对比 |
| **原理图 2** | `assets/concept_02_pae_quadrants.webp` | 自制原理图 | PAE 矩阵四象限解剖、`pAE_interaction` 计算定义与 Type II 失败诊断逻辑 |
| **原图 Fig. 2** | `assets/fig2_prospective_and_mpnn_efficiency.webp` | 文献原图 | 4 个前瞻性靶点湿实验 $SC_{50}$ 分布、物理 vs. DL 筛选成功率跃升，及 8 靶点 ProteinMPNN-FR 效率基准 |
| **原理图 3** | `assets/concept_03_rosetta_vs_dl_pipeline.webp` | 自制原理图 | 传统物理打分管线（Rosetta `ddG`）与深度学习增强管线（ProteinMPNN-FR + AF2）全流程与指标对比 |

## 2. 研究背景与物理本质：为什么传统物理能量函数（Rosetta）的成功率极低？

### 2.1 从头结合蛋白设计的“双关考验”

在 Cao et al. (*Nature*, 2022) 建立的经典纯物理从头结合蛋白设计流程（RifDock + Rosetta FastDesign）中，研究者仅凭靶蛋白的三维结构就能针对指定表位（epitope）设计出高亲和力微型结合蛋白（minibinder，约 50–65 aa）。然而，该方法的**整体实验成功率极低**：在 Cao et al. 针对 10 个靶点测试的约 100 万个设计（每靶点 15,000–100,000 个）中，每个靶点最终仅筛出 **1 至 584 个**真实结合剂，意味着研究者不得不合成并筛选数万至数十万条基因才能“大海捞针”。

Bennett 等人指出，一个设计的序列要成功结合靶蛋白，必须连续通过两道物理热力学关卡，对应**两类根本性失败模式**：

1. **Type I Failure（第一类失败：单体折叠失败）**：设计的氨基酸序列在孤立状态下，根本无法折叠成预设的单体骨架结构——它存在其他自由能更低的“替代构象”（Actual Monomer Structure），或者干脆呈无规卷曲/聚集态。
2. **Type II Failure（第二类失败：界面结合失败）**：序列虽然成功折叠成了正确的单体结构，但该单体与靶蛋白形成设计复合物（Designed Complex Structure）的自由能，高于两者分离状态或非特异性错位结合态（Actual Complex Structure）的能量，导致结合界面的驱动力不足。

### 2.2 物理直觉：局部能量阱（Energy Well）vs. 全局折叠能量景观（Folding Landscape）

> [!info] 核心物理洞见：为什么 Rosetta 算分再低也容易失败？
> 传统分子力学与 Rosetta 能量函数（约 1,000–2,000 个参数，按成对可分解项求和：Lennard-Jones 范德华、氢键、静电、溶剂化、键几何项）面临两大固有瓶颈：
> 1. **能量函数近似误差**：成对可分解（pairwise decomposable）假设难以精准刻画复杂水合效应、构象熵变以及界面微环境的协同极化。
> 2. **只看“井底深度”，不见“整片山谷”**：Rosetta 的能量评估（以及 3D 卷积局部精度评估器 DeepAccuracyNet, DAN）仅在**单个静态构象**（或其局部松弛邻域）上打分。即使你把设计构象的能量压得很低，你也不知道在浩瀚的构象空间里，是否存在另一个完全不同的折叠方式或未结合状态拥有**更低**的能量。
>
> 相反，AlphaFold2 (AF2) 与 RoseTTAFold2 (RF2) 拥有数亿参数，不依赖成对可分解假设，通过端到端的多轮表示迭代更新，**隐式地评估了该序列在整个全局构象能量景观（overall folding landscape）中，是否以设计结构作为唯一/最优全局极小值**。这正如 Norn et al. (2021) 提出的“构象景观优化”思想：结构预测网络本质上充当了高精度的“全局负向设计（negative design）裁判”。

## 3. 核心技术机制深度拆解

### 3.1 技术难点一：AlphaFold2 `Initial Guess`（初始猜测坐标注入）机制

在将 AF2 引入结合蛋白复合物验证时，作者首先在 Cao et al. (2022) 已解析实验结构的 5 个微型结合蛋白复合物（分别靶向 **TrkA、FGFR2、IL-7Rα**，以及靶向 **SARS-CoV-2 Spike** 的 **LCB1** 与 **LCB3**）上进行了基准测试，结果暴露了传统 AF2 复合物预测的致命缺陷：

- **纯盲预测（Target MSA + Binder 单序列）**：AF2 仅正确复现了 **3/5**（binder $C_\alpha$ RMSD 1.0–2.0 Å），RF2 复现了 **4/5**。失败案例集中在 **LCB1 与 LCB3**：AF2 未能正确折叠 Spike 蛋白上一段较长的柔性环（long loop），直接导致两个真实结合剂被误判为“未结合（unbound）”（RF2 也将 LCB1 误判为未结合）。
- **仅提供靶蛋白模板（Target Template Only）**：为修复靶蛋白长环建模错误，作者将靶蛋白晶体结构作为 Template 输入 AF2。结果 Spike 本体虽被准确还原，但除 FGFR2 外，**其余 4/5 的结合界面反而全部预测失败**！这是因为强模板约束叠加无先验的结合剂单序列，使得网络难以从零搜寻到微小的从头结合界面。
- **破局方案——AF2 `Initial Guess` + Target Template**：作者修改了 AlphaFold2 源码中的 `AlphaFold` 类（开源于 `github.com/nrbennet/dl_binder_design`）：
  1. **坐标编码与注入**：将设计好的复合物三维结构（Rosetta 模型）转换为 AlphaFold 原子坐标张量，在 **第 1 轮 Recycle（循环迭代）** 时，直接用于初始化原本全零（all zeros）的 **`prev_pos`** 变量（同时初始化/引导配对表示 pair representation）。
  2. **大幅削减 Extra MSA**：借鉴 ColabFold（Mirdita et al., 2022）的做法，将靶蛋白结构作为模板输入，并大幅缩减 `extra_msa` 序列数量，从而在无需耗费巨量 MSA 检索与推理时间的前提下，显著加速单次复合物推断（约 **~30 GPU-s / 设计**）。
  3. **一致性“投票”检验**：由于 `prev_pos` 已经把设计好的结合姿势“喂到嘴边”，AF2 的 Evoformer 与 Structure Module 不再需要盲目对接搜索，而是退化为一个极其严苛的**热力学一致性校验器**——“如果我把结合剂放在这个设计位点，AF2 在多轮 Recycling 后是**稳稳留住它**，还是**嫌弃并推开它**？”

结果显示，启用 **Target Template + Initial Guess** 后，AF2 成功复现了全部 **5/5** 实验解析的微型结合蛋白复合物（binder $C_\alpha$ RMSD 均落在 **1.0–2.0 Å**）；更令人惊叹的是，除 LCB1 和 LCB3 外，**AF2 预测的复合物结构甚至比原始 Rosetta 设计模型（即便经过充分 Rosetta Relax）更接近真实实验晶体/电镜结构**！

![AlphaFold2 Initial Guess 初始猜测注入机制 vs 传统盲预测原理对比](../attachments/Zotero/bennett2023Improving/concept_01_af2_initial_guess.webp)

> [!tip] 原理插图导读：为什么把“答案”先告诉 AF2 不会导致作弊（过拟合）？
> 观察上图左右两侧的对比：左侧传统盲预测中，`Recycle 1` 的 `prev_pos` 初始化为全零 `(0,0,0)`，网络必须在没有结合剂共进化 MSA 信号的情况下从零探索空间对接，极易因靶蛋白柔性环建模偏差而将真实结合剂判为“未结合”。右侧的 `AF2 Initial Guess` 并非强行锁定坐标（它不是刚性约束），而只是改变了迭代求解的**初始点**。在随后的 Recycling 过程中，如果设计的界面在物理化学与几何互补性上存在缺陷（Type II Failure），AF2 的梯度/注意力更新机制依然会毫不留情地将结合剂“推离”靶点，并输出极高的跨链不确定度（`pAE_interaction`）；只有真正符合 AF2 学到的物理规律的优质设计，才会被网络“同意”并稳定收敛在低 RMSD、低 `pAE_interaction` 状态。

### 3.2 技术难点二：PAE 矩阵四象限解析与 `pAE_interaction` 黄金标准

为什么在所有复合物评估指标中，**`pAE_interaction`** 能够击败 `AF2 Complex RMSD`、`pLDDT`、`DAN (interface LDDT)` 和 `Rosetta ddG`，成为从头结合蛋白干实验过滤的绝对王者？

#### 数学定义与四象限物理意义

`[背景补充]` AlphaFold2 的 PAE（Predicted Aligned Error）是一个 $(L_T + L_B) \times (L_T + L_B)$ 维的二维矩阵（其中 $L_T$ 为靶蛋白残基数，$L_B$ 为结合蛋白残基数）。矩阵元素 $\text{PAE}_{ij}$ 表示：当真实结构与预测结构在**残基 $i$ 的局部骨架坐标系**对齐时，预测模型对**残基 $j$ 位置误差的期望值（单位：Å）**，通常在 $0\text{ Å}$ 到 $\sim 31.75\text{ Å}$ 之间。

将靶蛋白（Chain A，索引集 $\mathcal{T}$）与结合蛋白（Chain B，索引集 $\mathcal{B}$）拼接后，PAE 矩阵自然划分为四个象限：

$$\mathbf{PAE} = \begin{pmatrix} \text{PAE}_{\mathcal{T}\mathcal{T}} & \text{PAE}_{\mathcal{T}\mathcal{B}} \\ \text{PAE}_{\mathcal{B}\mathcal{T}} & \text{PAE}_{\mathcal{B}\mathcal{B}} \end{pmatrix}$$

- **Q1 左上象限（Target–Target, $\text{PAE}_{\mathcal{T}\mathcal{T}}$）**：靶蛋白内部的相对位置误差。由于本协议已输入靶蛋白作为 Template，该区域通常呈深色（极低误差）。
- **Q4 右下象限（Binder–Binder, $\text{PAE}_{\mathcal{B}\mathcal{B}}$）**：结合蛋白单体内部的折叠置信度，与单体 `pLDDT`、`Monomer RMSD` 高度正相关，主要捕获 **Type I 失败**。
- **Q2 右上象限（Target $\to$ Binder, $\text{PAE}_{\mathcal{T}\mathcal{B}}$）与 Q3 左下象限（Binder $\to$ Target, $\text{PAE}_{\mathcal{B}\mathcal{T}}$）**：**跨链预测对齐误差（inter-chain PAE）**。它直接衡量“把靶蛋白对齐后，结合蛋白相对于靶蛋白的空间位置有多确定”（以及反向对齐的确定性）。

Bennett 等人将所有跨链残基对的 PAE 均值定义为 **`pAE_interaction`**（在代码与 Methods 中写作 `pae_interaction`）：

$$\text{pAE}_{\text{interaction}} = \frac{1}{2|\mathcal{T}||\mathcal{B}|} \left( \sum_{i \in \mathcal{T}} \sum_{j \in \mathcal{B}} \text{PAE}_{ij} + \sum_{i \in \mathcal{B}} \sum_{j \in \mathcal{T}} \text{PAE}_{ij} \right)$$

![PAE 矩阵四象限解剖与 pAE_interaction 阈值诊断原理图](../attachments/Zotero/bennett2023Improving/concept_02_pae_quadrants.webp)

> [!tip] 原理插图导读：如何一眼识别“假阳性折叠体（Type II Failure）”？
> 上图直观展示了 `pAE_interaction` 的诊断威力：在右下方的 **Type II Failure** 卡片中，Q1（靶蛋白）和 Q4（结合蛋白）两个对角象限都是深蓝色——这意味着单体 `pLDDT` 很高、结合蛋白自己能折得非常漂亮；但非对角象限 Q2 和 Q3 一片惨白（$>15\text{ Å}$），暴露了结合蛋白虽然折好了，却与靶蛋白之间缺乏可靠的相对取向锁定。而在右上方的 **True Binder** 卡片中，四个象限整体呈深蓝色，跨链均值 **`pAE_interaction < 10`**（结合 `af2_complex_rmsd < 5 Å`），这正是论文在 Cao et al. 10 靶点回测中发现的**成功率陡增拐点（sharp increase）**。

### 3.3 技术难点三：ProteinMPNN-FastRelax 循环与算力效率公式

尽管 AF2 Initial Guess 过滤精度极高，但它带来了严峻的**算力瓶颈**：
- 单次 AF2 复合物预测耗时约 **~30 GPU-s / 设计**；
- 传统 Rosetta FastDesign 产出的设计中，仅有 **~2.3%** 能通过 `pAE_interaction < 10` 的 AF2 门槛；
- 并且 Rosetta FastDesign 本身生成单个设计就要消耗 **~350 CPU-s**。如果目标是筛选出 5,000 个通过 AF2 过滤的候选基因上机合成，纯 Rosetta + AF2 的计算开销极其庞大。

为此，作者定义了兼顾“通过率”与“吞吐量”的**管线计算效率公式（正文 Eq. 1）**，并按 GPU 资源的相对稀缺度设定换算比例 **`1 GPU-s = 100 CPU-s`**：

$$\text{Efficiency} = \text{Success Rate} \times \text{Throughput} = \frac{\text{Number of Designs with } \text{pAE}_{\text{interaction}} < 10}{\text{Total Number of Generated Designs}} \times \frac{1}{\text{Compute Time to Generate One Design}}$$

其中分母“生成一个设计的计算时间”包含序列设计时间与 AF2 预测时间（均折算为 CPU-s 等效值）。

基于此，作者引入图神经网络固定骨架序列设计模型 **ProteinMPNN**（Dauparas et al., *Science*, 2022，单个微型结合蛋白仅需 **~2 CPU-s**，比 Rosetta FastDesign 快 ~175 倍），并针对 ProteinMPNN 骨架刚性、对输入骨架微小瑕疵敏感的特点，设计了 **`ProteinMPNN-FastRelax`（简称 ProteinMPNN-FR）交替循环协议**：

```mermaid
flowchart LR
    A["输入复合物结构 (Target + Binder)"] --> B["遮蔽 Binder 序列 (Mask Binder)"]
    B --> C["ProteinMPNN 生成新序列 (~2 CPU-s)"]
    C --> D["将新序列映射回复合物骨架 (Thread Sequence)"]
    D --> E["Rosetta FastRelax 柔性骨架松弛优化"]
    E -->|"迭代循环 (收敛至高质量骨架)"| B
    E -->|"输出精修复合物 (~120 CPU-s)"| F["AF2 Initial Guess + Target Template 过滤"]
    F -->|"pAE_interaction < 10 且 Complex RMSD < 5 Å (~6.6% 通过率)"| G["湿实验验证候选库 (YSD + BLI)"]
```

![物理打分 Rosetta ddG 筛选 vs ProteinMPNN-FR + AF2 深度学习过滤体系对比](../attachments/Zotero/bennett2023Improving/concept_03_rosetta_vs_dl_pipeline.webp)

> [!tip] 原理插图导读：从“暴力堆样本”到“深度协同闭环”的范式跃迁
> 上图对比了 Cao et al. (2022) 纯物理流程（上轨）与 Bennett et al. (2023) 深度学习增强流程（下轨）的本质差异。下轨并非简单“用 AI 替换物理”，而是**精妙的混合协同（Hybrid Protocol）**：ProteinMPNN 负责以毫秒/秒级速度探索高质量序列空间，Rosetta FastRelax 负责微调主链与侧链消除微小位阻、使骨架更适配新序列，二者交替循环把 AF2 通过率从 **~2.3%** 几乎翻三倍推高至 **~6.6%**，单设计耗时从 **~350 CPU-s** 降至 **120 CPU-s**，最终让算力产出效率从 $7.6 \times 10^{-7}$ 飙升至 **$2.2 \times 10^{-6}$ 个 AF2 合格设计 / CPU-s**（每靶点平均 **~8 倍**提升），且湿实验验证表明 ProteinMPNN 与 Rosetta 产出的设计在通过 AF2 门槛后的**真实结合成功率相当**（无精度损失）。

## 4. 全文原图逐 Panel 深度解剖与 14+ 靶点完整数据汇总

### 4.1 原图 Fig. 1 逐 Panel 解剖：回顾性回测（Cao et al., 2022 全部 10 个靶点）

![Fig. 1 单体与复合物结构预测指标区分既往结合剂与非结合剂](../attachments/Zotero/bennett2023Improving/fig1_monomer_complex_metrics.webp)

#### Panel-by-Panel 精细解读

- **Panel a（设计成功的两步路径）**：展示了从头结合蛋白设计从序列（如 `MRYGC...EDRRLI`）出发，先经 `Folding` 形成预设的 3 螺旋束单体结构（Designed Monomer Structure），再与靶蛋白（绿色表面）经 `Binding` 形成目标复合物（Designed Complex Structure）的级联过程。
- **Panel b（Type 1 Failure 能量景观）**：纵轴为自由能（Energy），横轴为结构坐标（Structure Coordinate）。设计的单体构象陷入了一个高能亚稳态，而序列真实折叠的错配结构（Actual Monomer Structure）位于更深的全局能量谷。
- **Panel c（Type 2 Failure 能量景观）**：单体虽然折叠正确，但结合复合物（Designed Complex Structure）的能谷浅于未结合态（Actual Complex Structure），导致热力学上无法形成稳定复合物。
- **Panel d（单体指标回顾性过滤能力，Top 1% 设计中 YSD $SC_{50} < 4\,\mu\text{M}$ 的真实成功率）**：
  - 数据集：Cao et al. (2022) 约 **100 万**个实验表征设计，覆盖 **10 个靶点**（`FGFR2`, `H3`, `IL7Ra`, `InsulinR`, `PDGFR`, `SARS_CoV2_RBD`, `EGFR`, `TrkA`, `Tie2`, `VirB8`；每靶点测试 15,000–100,000 个，真实结合剂数量 1–584 个）。
  - **关键发现 1**：`Rosetta (score_per_res)`（按链长归一化的单体能量）几乎完全失效，因为原始骨架库在设计阶段就已经用它严格预筛过。
  - **关键发现 2**：深度学习单体指标（`AF2 pLDDT`、`AF2 Monomer RMSD`、`RF2 monomer LDDT`、`DAN monomer LDDT`）均表现出显著的区分力（例如在 `FGFR2` 上达到 ~2.0–2.9%，`IL7Ra` 上 ~1.5–2.0%，`InsulinR` 上 ~0.9–2.5%）。文中指出 `AF2 Monomer RMSD` 与 `AF2 pLDDT` 高度相关（见在线 Supplementary Fig. 4–5），且 AF2 与 RF2 的单体置信度区分力基本相当；DAN 虽然极快（~0.5 GPU-s vs. AF2 单体 ~5 GPU-s），但整体略弱于结构预测模型。
  - **物理推论**：Type I 失败确实拉低了成功率，但即使剔除 Type I 失败，Top 1% 成功率最高也仅在 2–3% 左右。
- **Panel e（复合物指标回顾性过滤能力，Top 1% 设计中 YSD $SC_{50} < 4\,\mu\text{M}$ 的真实成功率）**：
  - 对比了 5 个复合物指标：`AF2 Confidence (pAE_interaction)`、`AF2 Complex RMSD`、`RF2 Confidence (pAE_interaction)`、`DAN (interface LDDT)`、`Rosetta (ddG)`。
  - **压倒性发现**：虽然 `Rosetta ddG`（结合态与允许侧链重排的解离单体之能量差）和 `DAN (interface LDDT)` 仍具一定区分力（两者表现大致相当），但 **`AF2 pAE_interaction`** 与 **`RF2 pAE_interaction`** 实现了数量级的碾压：
    - `InsulinR`：`AF2 pAE_interaction` 高达 **~7.0%**，`RF2 pAE_interaction` **~6.6%**，而 `Rosetta ddG` 仅 **~1.2%**（富集优势近 6 倍）；
    - `FGFR2`：`AF2 pAE_interaction` **~6.0%**，`RF2 pAE_interaction` **~5.5%**，`AF2 Complex RMSD` **~4.3%**，`Rosetta ddG` 仅 **~1.2%**；
    - `IL7Ra`：`AF2 pAE_interaction` **~4.7%**，`DAN` **~4.0%**，`RF2 pAE_interaction` **~2.7%**，`Rosetta ddG` 仅 **~0.6%**；
    - `TrkA`：`RF2 pAE_interaction` **~3.4%**，`AF2 pAE_interaction` **~2.7%**，`AF2 Complex RMSD` **~2.7%**，`Rosetta ddG` 与 `DAN` 几乎接近 0；
    - `VirB8`：`AF2 pAE_interaction` **~3.0%**，`AF2 Complex RMSD` **~2.0%**，`Rosetta ddG` 与 `DAN` 均为 **~1.0%**；
    - `PDGFR`：`AF2 pAE_interaction` **~1.3%**，`RF2 pAE_interaction` **~1.1%**，`Rosetta ddG` **~0.6%**；
    - `H3`、`SARS_CoV2_RBD`、`EGFR`、`Tie2`：由于原始文库中真实结合剂基数极低，各指标在 Top 1% 中的绝对百分比均极低（$<0.3\%$）。
  - **核心结论**：复合物指标（Panel e）带来的成功率跃升远大于单体指标（Panel d），这强有力地证明 **Type II 失败（界面未能按设计结合）才是导致 Cao et al. 成功率低下的首要罪魁祸首**。且 AF2 整体略优于 RF2，因此被选作后续前瞻性湿实验的唯一深度学习过滤器。

> [!warning] 科研诚信核查说明（关于 AUROC 与具体单靶点数值）
> 正文提及在 `IL7Ra`、`TrkA`、`FGFR2`、`InsulinR` 和 `PDGFR` 五个数据集上绘制了 ROC 曲线（见在线 `Supplementary Fig. 6`），并指出当 `pAE_interaction < 10` 时成功率出现陡增。由于本 PDF 仅包含正文 9 页、未附带在线 Supplementary Information，各靶点精确的 **AUROC 数值**及每个靶点的准确 `pAE_interaction` 分布曲线属于**原文正文未报告（见在线 Supplementary Information）**；上述 Panel d/e 的百分比均为直接从 300 DPI 高清原图 Fig. 1d–e 柱高读取的精确估计值。

### 4.2 原图 Fig. 2 逐 Panel 解剖：前瞻性湿实验验证与 ProteinMPNN-FR 效率基准

![Fig. 2 结构预测指标在新靶点前瞻性验证中的成功率跃升与 ProteinMPNN-FR 计算效率对比](../attachments/Zotero/bennett2023Improving/fig2_prospective_and_mpnn_efficiency.webp)

#### Panel-by-Panel 精细解读

- **Panel a（4 个全新靶点的前瞻性湿实验战役结果）**：
  - 靶点选择：选取 4 个具有重要生物学意义的全新靶点（无先验过滤偏好，完全盲测）：**IL-2Rα**（设计了 Site 1 和 Site 2 两个独立表位，PDB: `1Z92`, `2B5I`, `3NFP`, `2ERJ`）、**IL-10Rα**（PDB: `1LQS`）、**ALK**（细胞因子结合域，PDB: `7NWZ`）、**LTK**（细胞因子结合域，PDB: `7NX0`）。由于 `IL-2Rα Site 2` 上物理法与 DL 法均未获得任何结合剂（0 命中），故未展示在 Panel a 与 Panel c 中。
  - **上栏柱状图（Library size）**：展示了每个靶点实际合成并测试的酵母文库规模。`Old Method`（物理筛选）每靶点约 **~15,000**（Methods 中详述基准对照组约 18K，加上重设计池分配）；`New Method`（AF2 筛选）仅约 **~2,000–5,000**；`Off-target`（用其他靶点的设计文库作为非特异性对照）约 **30,000–70,000**。
  - **中栏散点图（YSD $SC_{50}$，对数坐标，单位 nM）**：绿色水平线标记了成功判定阈值 **`Binder cutoff` = $4\,\mu\text{M}$ ($4,000\,\text{nM}$)**（$SC_{50}$ 为收集到半数表达酵母细胞所需的靶蛋白浓度，类似 $K_d$，越低代表亲和力越强）。各靶点成功结合剂总数分布在 **1 至 17 个**之间：
    - **IL-2Rα (Site 1)**：`Old Method` 仅命中 1 个（约 ~1.5 nM），而 `New Method` 在文库规模小得多的情况下命中了十余个高亲和力结合剂（最优可达 ~1–2 nM，大量分布在 2–200 nM）；
    - **IL-10Rα**：`Old Method` **0 命中**，`New Method` 成功攻克并命中 1 个结合剂（$SC_{50} \approx 300\,\text{nM}$，且经 BLI 验证结合）；
    - **ALK**：`Old Method` **0 命中**，`New Method` 命中多个在靶结合剂（最优达 ~5 nM，其余多在 100–4,000 nM）；
    - **LTK**：`Old Method` 仅在 $1,000\text{–}4,000\,\text{nM}$ 边缘命中寥寥数个，`New Method` 命中显著增多且出现数百 nM 级高亲和力设计。
  - **下栏结构卡通图**：展示了每个靶点最优在靶设计的 AF2 预测复合物结构（品红色表面为靶蛋白，绿色卡通螺旋束为从头设计的微型结合蛋白）。
- **Panel b（物理筛选 vs. 深度学习筛选的实验成功率对比）**：
  - 定义：$\text{Experimental Success Rate} = \frac{\text{成功结合剂数 } (SC_{50} < 4\,\mu\text{M})}{\text{测试设计总数}}$。
  - **IL-2Rα (Site 1)**：物理筛选 ~0.03% vs. DL 筛选 ~0.85% —— 正文报告 **30 倍（30-fold）** 提升；
  - **LTK**：物理筛选 ~0.04% vs. DL 筛选 ~0.31% —— 正文报告 **8 倍（8-fold）** 提升；
  - **ALK**：物理筛选 **0%** vs. DL 筛选 ~0.18% —— **从 0 到 1 突破**；
  - **IL-10Rα**：物理筛选 **0%** vs. DL 筛选 ~0.03% —— **从 0 到 1 突破**。
  - **BLI 独立复核**：每个靶点选取多个 YSD 阳性设计在大肠杆菌中表达纯化，进行单浓度生物膜干涉（BLI）验证（IL-10Rα 仅 1 个命中，直接验证该设计），结果 **100% 的 YSD 阳性设计在 BLI 上均证实结合**（见在线 Supplementary Fig. 9）。
- **Panel c（计算效率基准：8 个靶点上的 `Rosetta Design` vs. `ProteinMPNN` vs. `ProteinMPNN-FR`）**：
  - 纵轴为每 CPU-s 等效算力产出的 `pAE_interaction < 10` 合格设计数（注意 8 个子图顶部的科学计数法倍率不同：`IL2Ra` 为 $10^{-5}$；`IL10Ra`、`LTK`、`cKIT`、`CD86` 为 $10^{-6}$；`ALK`、`ROR1`、`Tie2` 为 $10^{-7}$）。
  - 在全部 8 个靶点中，深度学习序列设计全面超越 `Rosetta Design`：
    - **Rosetta Design**：全局效率 $7.6 \times 10^{-7}$ 合格设计 / CPU-s（单设计 ~350 CPU-s，AF2 通过率 ~2.3%）；
    - **ProteinMPNN（单次）**：全局效率 $1.6 \times 10^{-6}$ 合格设计 / CPU-s（单设计 ~2 CPU-s），各靶点平均提升 **~5 倍**；
    - **ProteinMPNN-FR（交替松弛循环）**：全局效率 **$2.2 \times 10^{-6}$** 合格设计 / CPU-s（单设计 120 CPU-s，AF2 通过率 **~6.6%**），各靶点平均提升 **~8 倍**，在 8 个靶点中的 7 个取得绝对第一（仅在 `ALK` 上与纯 `ProteinMPNN` 基本持平）。

### 4.3 全文涉及靶点全景总表（14 个核心验证靶点 + 3 个扩展效率基准靶点）

| 队列类别 | 靶点名称 | PDB 起始结构 | 关键结果 / 指标表现 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **回顾性 10 靶点** (Cao 2022) | `FGFR2` | 原文未报告 | Top 1% 成功率：AF2 `pAE_interaction` ~6.0% vs. Rosetta `ddG` ~1.2% | 含已解实验结构；AF2 仅加模板时唯一正确的界面 |
| **回顾性 10 靶点** (Cao 2022) | `InsulinR` | 原文未报告 | Top 1% 成功率：AF2 `pAE_interaction` ~7.0% vs. Rosetta `ddG` ~1.2% | 复合物指标富集效果最显著的靶点之一 |
| **回顾性 10 靶点** (Cao 2022) | `IL7Ra` | 原文未报告 | Top 1% 成功率：AF2 `pAE_interaction` ~4.7% vs. Rosetta `ddG` ~0.6% | 含已解实验结构；AF2 Initial Guess 精度 1.0–2.0 Å |
| **回顾性 10 靶点** (Cao 2022) | `TrkA` | 原文未报告 | Top 1% 成功率：RF2 `pAE_interaction` ~3.4%，AF2 ~2.7% vs. Rosetta ~0% | 含已解实验结构；RF2 单体预测 1.8 Å |
| **回顾性 10 靶点** (Cao 2022) | `VirB8` | 原文未报告 | Top 1% 成功率：AF2 `pAE_interaction` ~3.0% vs. Rosetta `ddG` ~1.0% | 单体与复合物指标均有效 |
| **回顾性 10 靶点** (Cao 2022) | `PDGFR` | 原文未报告 | Top 1% 成功率：AF2 `pAE_interaction` ~1.3% vs. Rosetta `ddG` ~0.6% | 列入 ROC 分析五靶点之一 |
| **回顾性 10 靶点** (Cao 2022) | `SARS_CoV2_RBD` | 原文未报告 | LCB1/LCB3 盲预测均失败；AF2 Initial Guess + Template 全部成功 (1.0–2.0 Å) | 催生 `Initial Guess` 机制的关键案例 |
| **回顾性 10 靶点** (Cao 2022) | `H3` | 原文未报告 | 基线命中极少，Top 1% 各指标均 $<0.3\%$ | Cao 2022 历史数据集 |
| **回顾性 10 靶点** (Cao 2022) | `EGFR` | 原文未报告 | 基线命中极少，Top 1% 各指标均 $<0.3\%$ | Cao 2022 历史数据集 |
| **回顾性 10 靶点** (Cao 2022) | `Tie2` | 原文未报告 | 回顾性基线命中极少；在 Fig. 2c 效率基准中 ProteinMPNN-FR 遥遥领先 | 同时参与回顾性验证与效率基准 |
| **前瞻性新靶点 1** | `IL-2Rα` (Site 1 & 2) | `1Z92`, `2B5I`, `3NFP`, `2ERJ` | Site 1：AF2 筛选成功率 **30×** 提升（~0.85% vs. ~0.03%）；Site 2：双方均 **0 命中** | 最优 $SC_{50}$ 达 ~1–2 nM；BLI 100% 验证 |
| **前瞻性新靶点 2** | `IL-10Rα` | `1LQS` | 物理筛选 **0 命中** vs. AF2 筛选命中 1 个（$SC_{50} \approx 300\,\text{nM}$） | 实现从 0 到 1 突破；BLI (1000 nM) 验证通过 |
| **前瞻性新靶点 3** | `ALK` | `7NWZ` (原私有结构) | 物理筛选 **0 命中** vs. AF2 筛选成功率 ~0.18%（最优 $SC_{50} \approx 5\,\text{nM}$） | 细胞因子结合域 aa 648–1030；实现从 0 到 1 突破 |
| **前瞻性新靶点 4** | `LTK` | `7NX0` (原私有结构) | AF2 筛选成功率 **8×** 提升（~0.31% vs. ~0.04%） | 细胞因子结合域 aa 63–420；BLI 验证通过 |
| **扩展效率基准** | `ROR1`, `cKIT`, `CD86` | 原文未报告 | 仅用于 Fig. 2c 计算效率基准测试，ProteinMPNN-FR 均显著优于 Rosetta Design | 展示协议的跨靶点算力泛化性 |

## 5. Methods 超精细工程复现指南（干实验 + 湿实验全参数）

本节完整还原原文 Methods 中的所有可复现工程参数，供实际蛋白质设计项目直接参考。

### 5.1 干实验计算管线与筛选参数

1. **初始对接与骨架设计（遵循 Cao et al. 2022 标准流程）**：
   - 使用 `recommended_scaffolds.list` 骨架库，针对每个新靶点生成约 **$10\text{ M}$（1,000 万）** 个 RifDock 对接构象，取其中约 **500 K** 运行 Rosetta FastDesign；
   - 提取约 **~6 K** 个优势基序（motifs），重新嫁接（graft）出约 **$10\text{ M}$** 个对接构象，再对 **500 K** 运行第二轮 FastDesign；
   - 两轮汇总产生每个靶点约 **1 M（100 万）** 个候选设计，全部送入 AF2 Initial Guess 预测。
2. **三大重叠子集切分（每靶点 1 M 设计中抽取）**：
   - **子集 1（Rosetta 物理对照组，~18 K / 靶点）**：完全忽略 AF2 预测结果，采用 Cao et al. 的帕累托前沿（Pareto-front）排序，综合指标为 `target_delta_sap`（靶点疏水斑块暴露变化）、`ddG`（结合自由能）、`contact_patch`（接触面积）及 `contact_molec_sq5_apap_target`。
   - **子集 2（AF2 深度学习过滤组，~8 K / 靶点）**：硬阈值 **`pae_interaction < 10`** 且 **`af2_complex_rmsd < 5 Å`**（注：正文未报告单独拆分的 `binder_RMSD` 或 `target_RMSD` 硬阈值，仅明确报告了复合物整体 `af2_complex_rmsd < 5 Å`）。
   - **子集 3（重设计评估组，~12 K / 靶点）**：取所有满足 **`af2_complex_rmsd < 5 Å`** 的 AF2 预测复合物界面，分别用 **Rosetta** 或 **ProteinMPNN**（直接基于坐标生成序列，不加额外优化）进行序列重设计，再次用 AF2 预测并过滤，最终送测池规模为：**9 K (`Rosetta-Rosetta`)**、**2 K (`Rosetta-AF2`)**、**2 K (`ProteinMPNN-AF2`)**（因 ProteinMPNN 输出无 Rosetta 物理模型，故未做 `ProteinMPNN-Rosetta` 过滤组）。
3. **关键算力与性能指标汇总**：

| 协议 / 工具 | 单设计计算耗时 | AF2 通过率 (`pAE_interaction < 10`) | 综合算力效率（合格设计 / CPU-s） | 相对 Rosetta 效率倍数 |
| :--- | :--- | :--- | :--- | :--- |
| **DAN（单体精度评估）** | ~0.5 GPU-s | 不适用 | 不适用 | 极快但仅看局部结构 |
| **AF2（单体预测）** | ~5 GPU-s | 不适用 | 不适用 | 用于 Type I 筛查 |
| **AF2 Initial Guess（复合物）** | ~30 GPU-s | 过滤环节（1 GPU-s = 100 CPU-s） | 不适用 | 决定管线总算力上限 |
| **Rosetta FastDesign** | ~350 CPU-s | ~2.3% | $7.6 \times 10^{-7}$ | 1.0×（基线） |
| **ProteinMPNN（单次）** | ~2 CPU-s | 原文未单列总体百分比 | $1.6 \times 10^{-6}$ | **~5×**（各靶点均值） |
| **ProteinMPNN-FR（循环）** | 120 CPU-s | **~6.6%** | **$2.2 \times 10^{-6}$** | **~8×**（各靶点均值） |

### 5.2 湿实验验证全套工艺（DNA 合成 $\to$ YSD $\to$ 表达 $\to$ BLI）

- **DNA 寡核苷酸文库制备**：所有设计序列通过在 C 端添加 `(S)n` 柔性连接肽统一补齐至 **65 aa**；经 `DNAWorks 2.0` 针对酿酒酵母（*S. cerevisiae*）进行密码子优化；N 端加接头 `GGTGGATCAGGAGGTTCG`，C 端加接头 `GGAAGCGGTGGAAGTGG`；由 Agilent 合成寡核苷酸库（总计约 ~80,000 个设计）。经 Kapa HiFi qPCR 扩增、胶回收（Qiagen QIAquick）后，与线性化 `pETcon3` 载体共转化入 `EBY100` 酵母。测序采用 Zymoprep 提取 $5 \times 10^7\text{–}1 \times 10^8$ 个酵母质粒，二次 qPCR 添加 Illumina 接头与 6-bp 条形码，经 **Illumina NextSeq** 深度测序计算 $SC_{50}$。
- **酵母表面展示（YSD）分选策略**：`EBY100` 在 C-Trp-Ura (2% 葡萄糖) 培养后转入 SGCAA (0.2% 葡萄糖)，以 $1 \times 10^7\text{ cells/mL}$ 于 30 °C 诱导 16–24 h。先在 **$1\,\mu\text{M}$ 靶蛋白 + 亲合力（Avidity）** 条件下初筛捕获低亲和力结合剂（生物素化靶蛋白相对于四聚体 SAPE 保持 **4× 过量**，同时加入抗 c-Myc FITC 抗体监测表达量）；随后在**无亲合力**条件下进行靶蛋白浓度梯度滴定分选（Sony SH800S 分选仪）。
- **靶蛋白与结合蛋白纯化**：
  - 结合蛋白：IDT 合成基因（N 端 `8-His` + `TEV` 酶切位点），克隆入改良 `pET-29b(+)`，`E. coli BL21(DE3)` 自动诱导或 IPTG 过夜表达，超声裂解后经 IMAC（Qiagen）+ SEC（`Superdex 75 10/300 GL`）纯化。
  - 靶蛋白：`ALK`（aa 648–1030）与 `LTK`（aa 63–420）克隆入 `pHLsec`（带 C 端 Avi-tag + caspase-3 可切 Fc-His6），与 `pDisplay-BirA-ER` 按 **4:1** 共转染 `HEK293S` 悬浮细胞（补加 $100\,\mu\text{M}$ D-生物素实现体内位点特异性生物素化），经 Protein A 柱柱上 caspase-3 酶切洗脱及 `Superdex 200 increase 10/300 GL` 精纯。生物素化 `IL-10Rα` 购自 R&D Systems (`AVI9044`)，`IL-2Rα` 购自 Acro Biosystems (`ILA-H82E6`)。
- **BLI 生物膜干涉验证**：使用 Octet Red96 / Octet R8 及链霉亲和素（SA）传感器（Sartorius `18-5019`），缓冲液为 1× HBS-EP+ 含 1.0% (w/v) BSA。固定 **30–50 nM** 靶蛋白，基线 120 s，分析物浓度 **500 nM**（IL-10Rα 为 **1000 nM**），结合 **600 s**，解离 **1000 s**。

## 6. 批判性讨论：局限性与未来演进视角

> [!note] 原文坦承的三大局限（Discussion 深度反思）
> 1. **绝对成功率仍低于 1%**：尽管深度学习过滤带来了近 10 倍的数量级飞跃，但即便在表现最好的 `IL-2Rα Site 1` 上，湿实验成功率也仅为 **~0.85%**，其余靶点在 0.03%–0.31% 之间，且 **`IL-2Rα Site 2` 全军覆没**。这说明人类与当前神经网络对蛋白质界面能量学（interface energetics）的理解仍远未完备。
> 2. **初始亲和力仍停留在高 nM 区间**：与原始 Rosetta 管线类似，直接从头生成的初始结合剂大多处于高纳摩尔（high nM）亲和力区间，若要达到治疗级皮摩尔（pM）或低 nM 亲和力，仍需后续亲和力成熟（affinity maturation）。
> 3. **骨架生成仍受限于旧范式**：本文并未替换骨架生成端——它依然沿用了 Cao et al. 极度耗时的 RifDock + 固定小螺旋束骨架库。`[背景补充]` 正是这一痛点直接催生了同年 Baker 实验室的 **RFdiffusion**（Watson et al., *Nature*, 2023），将“骨架生成（RFdiffusion）+ 序列设计（ProteinMPNN）+ 复合物检验（AF2 Initial Guess, `pAE_interaction < 10`）”合体为如今统治蛋白质设计界的黄金铁三角，将单靶点命中率进一步推高至 10%–30%+！

## 7. 深度自测题（检验是否真正吃透本文）

> [!success]- 自测题 1：为什么在 Cao et al. 的 100 万历史设计中，`Rosetta (score_per_res)` 几乎无法区分真假结合剂，而 `AF2 pAE_interaction` 却能带来高达 6–30 倍的富集？
> **参考解析**：
> 1. **预筛选饱和效应**：Cao et al. 在构建输入骨架库时已经用 `score_per_res` 进行了严苛过滤，因此在最终候选池中该指标的方差与剩余信息量极小。
> 2. **局部能量阱 vs. 全局能量景观**：Rosetta 能量函数（及 DAN）仅评估当前静态构象或其极近邻域的“井底深度”，无法判断整个构象空间中是否存在能量更低的错折态（Type I）或解离态（Type II）。AF2 通过全局结构预测隐式评估了完整折叠景观。
> 3. **直击首要瓶颈（Type II 失败）**：Fig. 1d 与 1e 的对比证明，相比单体折叠失败，界面无法按设计结合（Type II）才是更主要的失败原因；`pAE_interaction` 专门量化跨链相对位置不确定度，精准捕获了这一核心瓶颈。

> [!success]- 自测题 2：在 SARS-CoV-2 Spike 结合剂 LCB1 和 LCB3 上，为什么“盲预测”失败，“仅加靶蛋白模板”竟然导致 4/5 靶点全败，而“靶蛋白模板 + Initial Guess”却能 5/5 全部成功？
> **参考解析**：
> - **盲预测失败**：AF2 未能正确建模 Spike 上的一段长柔性环（long loop），导致靶蛋白表位变形，进而将 LCB1 和 LCB3 误判为未结合。
> - **仅加模板失败**：虽然模板修正了 Spike 本体结构，但在结合剂完全没有共进化 MSA 信号且 `prev_pos` 从零初始化的情况下，网络难以凭空把微小从头结合蛋白精准停靠到特定表位，导致除 FGFR2 外其余 4 个界面全部失准。
> - **模板 + Initial Guess 成功**：在 Recycle 1 将设计复合物坐标直接写入 `prev_pos`，把结合剂先放在设计的“起跑线”上，AF2 只需检验该构象在多轮 Recycling 中是否热力学自洽，从而完美解决搜索难题并实现 5/5 复现（1.0–2.0 Å）。

> [!success]- 自测题 3：请解释 PAE 矩阵的四个象限分别对应什么物理含义？如果一个设计的单体 `pLDDT = 94`，但 `pAE_interaction = 18`，它属于哪类失败？
> **参考解析**：
> - **Q1（Target–Target）**：靶蛋白自身结构稳定性（模板约束下通常极低）。
> - **Q4（Binder–Binder）**：结合蛋白单体自身折叠置信度，对应 **Type I 失败**检测。
> - **Q2（Target→Binder）与 Q3（Binder→Target）**：跨链相对定位误差，二者均值即为 `pAE_interaction`，对应 **Type II 失败**检测。
> - 若 `pLDDT = 94` 且 `pAE_interaction = 18`，说明结合蛋白单体自身折叠极其稳定（未发生 Type I 失败），但 AF2 认为它无法与靶蛋白形成稳定的设计界面，属于典型的 **Type II 失败**，应坚决过滤剔除。

> [!success]- 自测题 4：ProteinMPNN 单次设计只需 2 CPU-s，为什么作者还要花 120 CPU-s 去跑 `ProteinMPNN-FastRelax`（慢了 60 倍）？它在最终算力效率上反而更划算的数学原因是什么？
> **参考解析**：
> 1. **物理原因**：ProteinMPNN 是固定骨架（fixed-backbone）序列设计器，对输入骨架的微小原子碰撞或几何瑕疵非常敏感。引入 Rosetta FastRelax 交替松弛微调主链和侧链，能迭代收敛出与序列更契合的高质量复合物骨架，从而将 AF2 `pAE_interaction < 10` 通过率大幅提升至 **~6.6%**（是 Rosetta ~2.3% 的近 3 倍）。
> 2. **算力账本（Eq. 1）**：由于下游 AF2 预测单次耗时高达 **~30 GPU-s = 3,000 CPU-s 等效算力**，才是真正的算力大头！上游花 120 CPU-s 换取更高的 AF2 通过率，摊薄了大量浪费在失败设计上的 3,000 CPU-s AF2 预测成本，因此总体效率从纯 ProteinMPNN 的 $1.6 \times 10^{-6}$ 进一步提升至 **$2.2 \times 10^{-6}$**（相对 Rosetta 提升 ~8 倍）。

> [!success]- 自测题 5：在本文的前瞻性湿实验中，作者采用了“高浓度亲合力（Avidity）初筛 $\to$ 无亲合力梯度滴定 $\to$ 大肠杆菌表达 + BLI”的三步验证。为什么初筛要特意设置“生物素化靶蛋白 4× 过量于 SAPE”？
> **参考解析**：
> 链霉亲和素-藻红蛋白（SAPE）是四聚体分子，每个 SAPE 可结合 4 个生物素化靶蛋白。提供 **4× 过量**的生物素化靶蛋白可确保每个 SAPE 分子都被 4 个靶蛋白充分饱和，从而在酵母细胞表面产生多价交联的**亲合力效应（avidity）**，显著降低表观解离速率，使原本处于高 nM 甚至低 $\mu\text{M}$ 的弱初始结合剂也能被流式细胞仪（FACS）敏锐捕获而不致漏筛；随后的无亲合力滴定和纯化蛋白 BLI 则用于剔除假阳性并准确量化单体真实结合能力。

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
