---
title: "De novo design of high-affinity protein binders with AlphaProteo"
tags:
  - Literature/ProteinDesign
authors:
  - "Vinicius Zambaldi"
  - "David La"
  - "Alexander E. Chu"
  - "Harshnira Patani"
  - "Amy E. Danson"
  - "Tristan O. C. Kwan"
  - "Thomas Frerix"
  - "Rosalia G. Schneider"
  - "David Saxton"
  - "Ashok Thillaisundaram"
  - "Zachary Wu"
  - "Isabel Moraes"
  - "Oskar Lange"
  - "Eliseo Papa"
  - "Gabriella Stanton"
  - "Victor Martin"
  - "Sukhdeep Singh"
  - "Lai H. Wong"
  - "Russ Bates"
  - "Simon A. Kohl"
  - "Josh Abramson"
  - "Andrew W. Senior"
  - "Yilmaz Alguel"
  - "Mary Y. Wu"
  - "Irene M. Aspalter"
  - "Katie Bentley"
  - "David L. V. Bauer"
  - "Peter Cherepanov"
  - "Demis Hassabis"
  - "Pushmeet Kohli"
  - "Rob Fergus"
  - "Jue Wang"
journal: ""
year: 2024
published: 2024-09-05
doi: ""
status: "精读完成"
related:
  - "[[@watson2023Novo]]"
  - "[[@abramson2024Accurate]]"
  - "[[@pacesa2025Oneshot]]"
  - "[[@bennett2023Improving]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.1 通用结合蛋白（One-shot Binders）"
citekey: zambaldi2024Novo
zotero-key: J582D2K9
zotero_uri: zotero://select/library/items/J582D2K9
---

# De novo design of high-affinity protein binders with AlphaProteo

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/J582D2K9)
> - **PDF 附件**：[arxiv_2409.08022.pdf](zotero://open-pdf/library/items/QISK7NYC)
> - **Citekey**：`@zambaldi2024Novo`
> - **发表状态**：Google DeepMind 技术报告（`arXiv:2409.08022v1`，2024-09-05；无正式期刊卷期与 DOI）

---

> [!abstract] 一句话核心结论（Executive Summary）
> **AlphaProteo**（Google DeepMind & The Francis Crick Institute, 2024）是一套由**生成模型（Generator v1/v2）**与**筛选器（Filter）**组成的两阶段从头蛋白结合分子（*de novo* protein binder）设计系统。在无需高通量文库筛选、也无需任何实验亲和力成熟（affinity maturation）的前提下，仅通过**单块 96 孔板规模（47–172 个候选体/靶点）**的酵母表面展示初筛，AlphaProteo 在 8 个结构高度多样化的靶点中攻克了 7 个（湿实验成功率 **9%–88%**），首次实现人类血管内皮生长因子 **VEGF-A** 的计算从头结合蛋白设计（成功率 33%，最优 $K_D = 480\text{ pM}$），在 4 个靶点上直出 **82–960 pM** 亚纳摩尔级亲和力（IL-7RA 82 pM、PD-L1 180 pM、VEGF-A 480 pM、TrkA 960 pM），较此前最佳未优化计算方法提升 **3–380 倍**；同时诚实报告了在极难靶点 **TNFα**（平坦、强极性同源三聚体亚基界面）上的 **0%（0/54）** 失败结果，并因生物安全与商业考量未公开具体神经网络架构细节。

## 1. 文献定位、核心痛点与科研诚实披露

### 1.1 为什么“One-shot 高亲和力结合蛋白”是蛋白设计的圣杯？

蛋白-蛋白相互作用（PPI）是生命信号传导、免疫识别与细胞调控的底层语言。传统获取结合蛋白（抗体、纳米抗体、DARPins）依赖动物免疫或定向进化（噬菌体/酵母展示文库），但存在三大结构性短板：
1. **表位不可控（No epitope control）**：免疫系统倾向于攻击免疫原性最强而非功能最关键的位点；
2. **周期冗长且劳动密集**：往往需要多轮突变与富集筛选；
3. **分子体量大、表达与稳定性受限**：全长 IgG 约 150 kDa，含二硫键与糖基化，依赖哺乳动物细胞表达。

近年的深度学习方法（如 Rosetta 物理对接 + RIFdock [Cao et al., 2022]、MaSIF-seed [Gainza et al., 2023]、RFdiffusion + ProteinMPNN + AF2 initial guess [Watson et al., 2023; Bennett et al., 2023]）已能从靶点三维结构从头设计结合蛋白，但在 2024 年 AlphaProteo 发布前仍面临三大瓶颈：
- **命中率低**：面对凸面（convex）或强极性（polar）表位时，湿实验成功率往往低于 1%（如早期方法在 IL-7RA、TrkA、IL-17A 上仅为 0.02%–0.15%，需筛选 $10^4$–$10^5$ 级文库）；
- **初筛亲和力差**：未经实验亲和力成熟的初始设计通常停留在微摩尔至百纳摩尔级，难以直接作为科研工具或药物先导物使用；
- **大量高价值靶点仍“不可成药”**：例如 VEGF-A、TNFα 在该报告之前尚无经实验证实的计算从头结合蛋白发表。

AlphaProteo 试图回答一个极其务实的工程问题：**能否只用一套统一的通用设计系统、无需人工复杂干预、只筛选几十到一百来个候选序列（单块 96 孔板），就直接获得“开箱即用（ready-to-use）”的亚纳摩尔/低纳摩尔级、高表达、高热稳定、表位精准且具生物学活性的微型结合蛋白（5–15 kDa，50–140 aa）？**

> [!warning] 科研诚实边界与“黑箱披露”（Critical Disclosure）
> 精读本报告必须首先明确三个原文主动披露的关键边界：
> 1. **机器学习架构与代码完全闭源**：正文 Additional notes（p. 14）明确声明：“*This report does not include machine learning methods due to biosecurity and commercial considerations.*”因此，关于 Generator（v1/v2）的具体网络拓扑（扩散模型 vs. 流匹配 vs. 自回归、参数量、损失函数、采样步数）以及内部 Filter 的精确打分函数，**原文均未报告**，仅披露了训练数据来源（PDB + AlphaFold 预测蒸馏数据集）与外部可复现的 AF3 基准筛选阈值。
> 2. **训练集/开发集靶点区分（防止高估泛化性）**：正文 Section 2.1.1（p. 7）与 Section S2（p. 25）明确指出，**SC2RBD、PD-L1、TrkA** 三个靶点被用于 AlphaProteo 的迭代开发（v1 → 改进 Filter → v2），因此 Table 1 中汇总的成功率在这三个靶点上可能高估对全新靶点的泛化能力；而 **BHRF1、IL-7RA、VEGF-A、IL-17A** 及后续的 **TNFα** 均为严格的**单轮前瞻性盲测（prospective single-round testing）**。
> 3. **输入依赖与失败坦白**：所有实验验证均以**靶点高分辨率晶体结构**作为输入（尚未验证无实验结构或高度柔性/无序靶点），且在按 *in silico* 难度专门挑选的第 8 个靶点 **TNFα** 上彻底失败（0/54 命中）。

## 2. 全文图表与附表全景索引

本报告全文共 45 页，包含 **5 张主图（Main Figures 1–5）**、**1 张主表（Table 1）**、**12 张附图（Supplementary Figures S1–S12）** 与 **7 张附表（Supplementary Tables S1–S7）**。下表提供一站式定位索引：

| 编号 | 页码 | 核心内容与关键数据 | 笔记对应章节 |
| :--- | :--- | :--- | :--- |
| **Figure 1** | p. 5 | AlphaProteo 两阶段系统示意图、8 大靶点结构与 Hotspots、湿实验成功率与最优 $K_D$ 柱状图对比 | 第 3、4 节（已嵌原图） |
| **Table 1** | p. 6 | 8 个靶点上 AlphaProteo vs. RFdiffusion vs. 其他未优化/已优化方法的成功率与最优 $K_D$ 汇总 | 第 4.2 节 |
| **Figure 2** | p. 8 | 7 个成功靶点代表性结合蛋白的设计模型、HTRF 结合曲线、界面突变/竞争抑制流式分布、CD 光谱与热变性复性 | 第 4.3、5.3 节（已嵌原图） |
| **Figure 3** | p. 10 | 21 个顶优结合蛋白对 7 个靶点的 $21 \times 7$ HTRF 交叉特异性热图；TM-score 0.6 聚类下的多样化折叠拓扑（全α、α/β、全β） | 第 4.4 节（已嵌原图） |
| **Figure 4** | p. 12 | SARS-CoV-2 四毒株活病毒中和 $\text{EC}_{50}$；VEGF-A 信号通路及 HUVEC 中 pVEGFR2/pERK/pAKT Western blot 定量与原图 | 第 6.1、6.2 节（已嵌原图） |
| **Figure 5** | p. 13 | 4 个 SC2RBD 复合物 Cryo-EM 结构（4.5–6.0 Å）；`GDM_VEGFA_71`/VEGF-A 晶体结构及界面疏水堆积与 His24–Tyr12 氢键特写 | 第 6.3 节（已嵌原图） |
| **Figure S1** | p. 28 | AF2 基准与 AF3 基准开发（基于 Cao 64 万数据）、单指标 Top 1% 富集度、多样性与新颖性校正后的 v1/v2 vs. RFdiffusion 对比 | 第 3.2 节 |
| **Figure S2** | p. 29 | 200 个 PDB 随机靶点（600 表位）*in silico* 成功率直方图与互补累积分布（IL-17A 难于 80% PDB 靶点；TNFα 接近 0） | 第 4.5 节 |
| **Figure S3** | p. 29 | 酵母展示双差值打分示意图（$\Delta\log\text{PE}_+ - \Delta\log\text{PE}_-$）、无结合/弱结合散点图、7 靶点打分分布与阈值线（0.2 vs 1.3） | 第 5.1 节 |
| **Figure S4** | p. 30 | 10 mL 大肠杆菌表达产量（mg/L）与 Superdex 75 SEC 尺寸排阻色谱单分散性图谱 | 第 4.3 节 |
| **Figure S5** | p. 31 | 7 个代表性结合蛋白的完整远紫外 CD 光谱（20 °C / 95 °C / 95→20 °C）及 222 nm 热熔曲线（2–95 °C） | 第 4.3 节 |
| **Figure S6** | p. 32 | 所有成功表达且具结合活性的设计体及对照品的完整 HTRF 平衡饱和结合曲线（对数横坐标） | 第 5.2 节 |
| **Figure S7** | p. 33 | BINDI/BHRF1、LCB1/SC2RBD、`GDM_BHRF1_70`、`GDM_SC2RBD_104` 的 BLI 动力学曲线（揭示表面重结合效应） | 第 5.2 节 |
| **Figure S8–S9** | p. 33–34 | 界面突变残基三维位置图（S8）与 15 个顶优结合蛋白的界面点突变/多突变及竞争抑制流式分布（S9） | 第 4.3 节 |
| **Figure S10** | p. 35 | AlphaProteo vs. RFdiffusion 命中体的成对 TM-score 分布与 DSSP 螺旋比例分布（AlphaProteo 显著更多全 β 折叠） | 第 4.4 节 |
| **Figure S11** | p. 36 | 4 个 SC2RBD 结合蛋白对抗 4 个 SARS-CoV-2 毒株的完整 160 点剂量反应中和曲线 | 第 6.1 节 |
| **Figure S12** | p. 37 | SARS-CoV-2 Spike S1 复合物 Cryo-EM 2D 分类、3D 分类、FSC 0.143 曲线、N-糖基化密度及界面密度拟合 | 第 6.3 节 |
| **Table S1–S7** | p. 38–43 | S1 靶点 PDB/Hotspots 规格；S2 分版本成功率与 $K_D$；S3 表达与 HTRF 统计；S4 活病毒 $\text{EC}_{50}$；S5 Cryo-EM 统计；S6 晶体学统计；S7 顶优序列与 $K_D$ | 第 3–6 节 |

## 3. AlphaProteo 系统架构与 *In Silico* 筛选方法学

### 3.1 两阶段“生成-筛选”框架与端到端流水线

从工程直觉上看，从头蛋白结合分子设计面临一个经典的**“搜索空间爆炸 vs. 物理打分不准”**矛盾：一条 100 氨基酸的蛋白链存在 $20^{100}$ 种序列可能，且微小的主链/侧链错位（甚至 1 Å）就会摧毁界面氢键与疏水互补。AlphaProteo 将该问题拆解为高度协同的两阶段流水线：

1. **生成器（Generator, v1 / v2）**：输入靶点蛋白的三维结构（晶体结构）以及可选的靶点表位“热点残基（Hotspots）”，以**零样本（zero-shot）**方式（不依赖任何已知结合蛋白模板）直接联合输出候选结合蛋白的**三维结构与氨基酸序列**（设计长度 50–140 aa，对应分子量约 5–15 kDa）。训练数据来自 **Protein Data Bank (PDB)** 的实验结构-序列数据，以及大规模 **AlphaFold 预测蒸馏数据集（distillation set）**。
2. **筛选器（Filter）**：对生成器产出的海量候选体进行自动化打分，预测其在湿实验中真正结合的概率，最终仅保留 **47–172 个** 顶优设计进入单块 96 孔板规模的酵母表面展示实验。

```mermaid
flowchart LR
    A["输入：靶点晶体结构 (PDB)<br/>+ 可选 Hotspots 残基"] --> B["AlphaProteo Generator (v1 / v2)<br/>PDB + AlphaFold 蒸馏集训练<br/>(具体 ML 架构原文未报告)"]
    B --> C["海量 Zero-shot 候选体<br/>50-140 aa (全α / α-β / 全β)"]
    C --> D["自动化 Filter 筛选<br/>AF3 基准参考阈值:<br/>min PAE_int < 1.5, pTM_binder > 0.8, RMSD < 2.5 Å"]
    D --> E["单轮中通量湿实验<br/>酵母表面展示 (47-172 个/靶点)"]
    E --> F["大肠杆菌表达 (93% 成功率)<br/>HTRF 溶液相定量 + CD 热稳定性"]
    F --> G["One-shot 亚纳摩尔结合蛋白<br/>82-960 pM (无需定向进化)"]
```

![AlphaProteo 端到端 One-shot 结合蛋白设计流水线原理图](../attachments/Zotero/zambaldi2024Novo/concept1_alphaproteo_pipeline.webp)

> [!tip] 原理插图导读：AlphaProteo 端到端 One-shot 设计流水线
> 该原理图浓缩了 AlphaProteo 将“大海捞针（$10^4$–$10^5$ 筛选 + 多轮定向进化）”压缩为“单板直出（One-shot）”的核心范式变革。**Stage 1** 仅需靶点晶体结构与少量热点残基（甚至在 SC2RBD 上验证了无 Hotspots 盲设计同样可行）；**Stage 2** 由闭源的 v1/v2 生成器一次性产出结构与序列高度多样化的微型蛋白；**Stage 3** 通过高精度结构预测筛选器（以 AF3 组合指标为基准标尺）剔除假阳性；**Stage 4–5** 仅用单块 96 孔板即可直接命中亚纳摩尔级（82–960 pM）、耐沸水（$T_m > 95^\circ\text{C}$）的高表达结合蛋白。

### 3.2 *In Silico* 基准评测与 AF3 筛选阈值的网格搜索推导（Section S2）

为什么不能直接沿用 RFdiffusion 时代流行的 AlphaFold2 筛选标准？研究团队在 **Section S2** 中完成了一项极具方法论价值的系统基准工作，直接指导了整个蛋白设计领域的筛选范式升级。

#### 1. 传统 AF2 Initial Guess（AF2ig）基准（Section S2.1）
沿用 Bennett et al. (2023) 与 Watson et al. (2023) 的标准，对 5 个经典靶点（IL-7RA、PD-L1、TrkA、Insulin receptor、Hemagglutinin H1）每个模型生成 200 个设计，用 `AF2 initial guess`（AF2ig）预测复合物，成功判据为：
- 链间预测对齐误差 $\text{interchain AF2 pAE} < 10$
- 结合蛋白自身对齐 $\text{binder-aligned RMSD} < 1\text{ Å}$
- $\text{pLDDT} > 80$

在此基准上（Figure S1A）：**AlphaProteo v2** 在 5 个靶点中的 4 个上超越 RFdiffusion；**AlphaProteo v1** 优于 `RFdiffusion (noise=1)`（4/5 靶点），但在部分靶点上低于 `RFdiffusion (noise=0)`。

#### 2. 基于 64 万历史数据的 AF3 筛选阈值网格搜索（Section S2.2）
为了避免“过拟合到自家筛选器”，DeepMind 团队选用了 Cao et al. (2022) 发表的 **640,000 个涵盖 11 个靶点的从头结合蛋白历史数据集**——该数据集在湿实验测试前**从未经过任何 AF2 或 AF3 指标过滤**，因此具有极佳的无偏泛化代表性。

团队用 **AlphaFold 3**（将靶点结构作为模板输入，结合蛋白仅用**单序列、无 MSA**，从 5 个 diffusion head 样本中按排名置信度 $0.8\ \text{ipTM} + 0.2\ \text{pTM}$ 取最优）重新预测了所有复合物，并在 Top 1% 富集度（以 4000 nM 靶点下观察到结合为真阳性，Figure S1B）基础上，对三维超参数网格执行组合扫描（combinatorial sweep，要求每个靶点至少 10 个设计通过筛选，以跨靶点平均排名而非易受方差支配的绝对通过率作为优化目标）：

| 预测器 | 网格搜索范围 `(start, stop, step)` | 优化后的最佳筛选阈值 | 物理与统计直觉 |
| :--- | :--- | :--- | :--- |
| **AlphaFold 3（最终基准）** | `min pae interaction`: `(0, 7, 0.5)`<br>`ptm binder`: `(0, 1, 0.05)`<br>`rmsd`: `(0, 3, 0.5)` | **`min pae interaction < 1.5`**<br>**`ptm binder > 0.8`**<br>**`complex rmsd < 2.5 Å`** | 用**最小**链间 PAE（捕捉界面锚定最牢的核心接触对，抗长无序末端干扰）取代平均 PAE；`ptm binder` 保证结合蛋白单体自折叠稳固；复合物 RMSD 保证对接姿态一致 |
| **AF2 initial guess（优化版）** | `af2 monomer rmsd`: `(0, 3, 0.5)`<br>`pae interaction`: `(0, 11, 0.5)`<br>`plddt`: `(60, 95, 5)` | `af2 monomer rmsd < 1.5 Å`<br>`pae interaction < 7.0`<br>`plddt > 90` | 相比原版 RFdiffusion 阈值（pAE < 10, pLDDT > 80）显著收紧，但跨全部 11 个靶点的回顾性富集度仍略逊于 AF3 基准（Figure S1C） |

在确立的 **AF3 基准**（涵盖 9 个靶点：BHRF1、TrkA、PD-L1、IL-7RA、H1、Insulin、SC2RBD、IL-17A、VEGF-A，Figure S1D）上：
- **AlphaProteo v2** 在 **全部 9 个靶点（9/9）** 上的 *in silico* 成功率均高于 RFdiffusion（noise=0 和 noise=1）；
- **AlphaProteo v1** 在 **6/9 靶点** 上超越两种噪声设置的 RFdiffusion；
- **多样性与新颖性鲁棒性验证**：即便用 TM-align 在 TM-score = `0.6 / 0.8 / 1.0` 阈值下做贪心聚类（去重同源折叠），或用 Jackhmmer 检索 Uniref50 剔除序列 `bit-score ≥ 50` 的非新颖序列，AlphaProteo v2 依然全面领先。

> [!info] 关键细节：为什么 `min pae interaction` 比传统平均 `pae interaction` 更有效？
> `[背景补充]` 在蛋白复合物预测中，传统 `pae interaction` 对所有跨链残基对取平均。如果结合蛋白有一小段柔性 N/C 端或远离界面的远端结构域，会拉高整体平均 PAE；而 `min pae interaction` 取跨链 PAE 矩阵中的**最小值**，精准度量“接口最核心锚点处两个蛋白的相对位置不确定度”，因此对高亲和力锚定界面具备极高的判别灵敏度（Figure S1B 中 `iptm` 与 `min pae interaction` 是 AF3 表现最突出的单项指标）。

## 4. 八大结构多样化靶点全景评测与失败深度解剖

### 4.1 Figure 1 逐 Panel 深度解剖

![Figure 1 | Overview and experimental performance of AlphaProteo](../attachments/Zotero/zambaldi2024Novo/fig1_overview_performance.webp)

- **Panel A（系统闭环）**：展示 AlphaProteo（蓝色虚线框内）由 **Generator**（生成结构+序列候选库）与 **Filter**（预测结合概率）构成，筛选后的 Predicted binders 进入 **Experiment**（酵母表面展示），产出 Confirmed binders。
- **Panel B（靶点条件化设计示意）**：输入靶点蛋白三维结构（浅黄色表面）并标记可选的 **Hotspots**（深黄色区域），Generator 直接在其上方从头生成互补的 **Binder**（蓝色表面）。
- **Panel C（八大靶点三维结构与热点分布）**：展示全部 8 个实验靶点的晶体结构（浅黄色飘带）与指定热点残基（深黄色球体）。其中 **VEGF-A** 与 **IL-17A** 为二硫键连接的**同源二聚体（homodimer）**，**TNFα** 为**同源三聚体（homotrimer）**。*(注：原图注误写为 "seven target proteins"，实际绘出了全部 8 个靶点。)*
- **Panel D（湿实验成功率对比，越高越好）**：蓝色柱为 AlphaProteo，灰色柱为此前最佳计算设计方法（IL-7RA/PD-L1/TrkA 为同条件复测的 RFdiffusion）。AlphaProteo 在前 7 个靶点上全面胜出，BHRF1 突破 88%（纵轴截断），VEGF-A 作为首次成功靶点达到 33%，而 TNFα 诚实标注为 `0.00%`。
- **Panel E（最优结合亲和力 $K_D$ 对比，对数坐标，越低越好）**：展示未经过实验优化的计算直出最优 $K_D$。AlphaProteo 在 IL-7RA（0.082 nM）、PD-L1（0.18 nM）、VEGF-A（0.48 nM）、TrkA（0.96 nM）四个靶点上跨入亚纳摩尔（$<1\text{ nM}$）门槛，在 6 个靶点上达到 $<10\text{ nM}$，全部 7 个成功靶点均 $<30\text{ nM}$。

### 4.2 八大靶点规格、分版本演进与跨方法精确对比（Table 1 + Table S1 + Table S2）

整合正文 Section 2.1、Table 1（p. 6）、Table S1（p. 38）与 Table S2（p. 39），下表给出全部 8 个靶点的无遗漏精确档案：

| 靶点 | 生物医学意义与表位物化特征 | PDB ID 与链/残基范围 | Hotspots 残基 | 天然配体 | 湿实验成功率（测试数） | 最优 $K_D$（HTRF, nM） | 相对此前最佳未优化方法 $K_D$ 提升倍数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BHRF1** | EBV 致癌抗凋亡蛋白；**深疏水凹槽**（天然适配 α-螺旋，最易） | `2wh6` (`A2-158`) | A65, A74, A77, A82, A85, A93 | BH3 helix | **88%** (94) *(vs 18% [35])* | **8.5** (`GDM_BHRF1_70`) | **~7×** (vs 58 nM; 优化后 BINDI 为 16 nM*) |
| **SC2RBD** | SARS-CoV-2 刺突蛋白 RBD；**强极性凸面**（ACE2 界面，难） | `6m0j` (`E333-526`) | E485, E489, E494, E500, E505 | ACE2 receptor | **12%** (172) *(vs 1.6% [11])* | **26** (`GDM_SC2RBD_104`, 无热点!) | **~4×** (vs 100 nM; 优化后 LCB1 为 16 nM*) |
| **IL-7RA** | 淋巴细胞发育受体（ALL/HIV）；**中等疏水界面** | `3di3` (`B17-209`) | B58, B80, B139 | IL-7 | **25%** (94) *(vs RFD 17%)* | **0.082 (82 pM)** (`GDM_IL7RA_70`) | **~37×** (vs Cao 3 nM; vs RFD 14 nM*) |
| **PD-L1** | 肿瘤免疫检查点；**极其平坦的 β-折叠表面**（难） | `5o45` (`A17-132`) | A56, A115, A123 | PD-1 | **15%** (159) *(vs RFD 13%)* | **0.18 (180 pM)** (`GDM_PDL1_135`) | **5×** (vs MaSIF 0.9 nM; vs RFD 1.6 nM*) |
| **TrkA** | 神经生长因子受体（慢性痛/自免）；**疏水口袋**（既往初筛极差） | `1www` (`X282-382`) | X294, X296, X333 | NGF | **9%** (131) *(vs RFD 0.0%)* | **0.96 (960 pM)** (`GDM_TrkA_9`) | **~385×** (vs RFD 370 nM*; vs Cao 3000 nM 达 3125×) |
| **IL-17A** | 自身免疫炎症因子；**同源二聚体跨链大极性口袋**（极难） | `4hsa` (`A17-131, B19-127`) | A94, A116, B67 | IL-17RA | **14%** (63) *(vs 0.02% [3])* | **8.4** (`GDM_IL17A_57`) | **~5.6×** (vs Berger 47 nM; 优化后 0.01 nM) |
| **VEGF-A** | 血管新生因子（肿瘤/糖尿病视网膜病变）；**二聚体小疏水斑块** | `1bj1` (`V14-107, W14-107`) | W81, W83, W91 | VEGFR1 / VEGFR2 | **33%** (94) *(首次计算成功!)* | **0.48 (480 pM)** (`GDM_VEGFA_54`) | **从 0 到 1 突破**（既往无已发表计算结合蛋白） |
| **TNFα** | 促炎细胞因子；**同源三聚体两亚基间平坦强极性界面**（最难） | `1tnf` (`A/B/C 12-157`) | A113, C73 | TNFR | **0%** (54: v1 30 + v2 24) | **—（失败）** | 既往亦无计算结合蛋白 |

> [!note] Table 1 背后的深度拆解（Table S2 迭代演进与隐藏彩蛋）
> 细读 **Table S2（p. 39）** 可以发现三个极具洞察力的实验事实，是只看正文 Table 1 绝对看不出来的：
> 1. **Filter 升级与模型升级的独立增益**：在 SC2RBD 上，从 `v1` 升级为 `v1 (improved filters)` 使湿实验成功率从 **8.5%（8/94）飙升至 29%（9/31）**（提升 3.4 倍）；在 PD-L1 上，`v1`（9.6%, $K_D = 3.4\text{ nM}$）→ `v1 (improved filters)`（16.1%）→ **`v2`（26.5%, $K_D = 0.18\text{ nM}$）**，成功率提升近 3 倍、亲和力跃升 19 倍！
> 2. **“无热点（No-hotspot）”盲设计反而拿到 SC2RBD 最优亲和力**：Table S2 脚注（†）披露，AlphaProteo v1 在 SC2RBD 上额外测试了 47 个**未指定任何 Hotspots** 的设计，成功率同样为 8.5%，却产出了该靶点最优亲和力 **26 nM**（优于带 Hotspots 的 30 nM）。这证明模型具备自主发现结合表位的能力。
> 3. **公平基准的科研典范（RFD_PDL1_76 发现）**：在 Section S4.2（p. 27）中，作者用酵母展示和 HTRF 重新筛查了 RFdiffusion 公开发布的全部 PD-L1 设计序列，意外发现 `RFD_PDL1_76` 的实测 $K_D$ 高达 **1.6 nM**——比 RFdiffusion 原论文报告的“最佳设计” `RFD_PDL1_77`（$1.4\ \mu\text{M}$）强了近 **1000 倍**！DeepMind 并未挑软柿子捏，而是在 Table 1 中主动采用更强的 `1.6 nM` 作为 RFdiffusion 基线与自家 `0.18 nM` 对比。
> 4. **与“经过多轮实验优化”的既往设计对比**：即便拿 AlphaProteo **未优化直出**的 $K_D$ 去和文献中经过多轮定点饱和突变/酵母展示亲和力成熟后的冠军（Table 1 末行）硬碰硬，AlphaProteo 仍在 **BHRF1（8.5 vs 16 nM）**、**IL-7RA（0.082 vs 0.31 nM）**、**PD-L1（0.18 vs 0.65 nM）**、**TrkA（0.96 vs 1.4 nM）** 四个靶点上直接胜出！全研究共获得 **9 个亚纳摩尔（$<1\text{ nM}$）** 结合蛋白：IL-7RA 4 个（`70`: 0.082 nM, `5`: 0.49 nM, `83`: 0.68 nM, `30`: 0.70 nM）、PD-L1 2 个（`135`: 0.18 nM, `142`: 0.92 nM）、TrkA 1 个（`9`: 0.96 nM）、VEGF-A 2 个（`54`: 0.48 nM, `79`: 0.76 nM）。

### 4.3 生化表征、表达率、热稳定性与表位验证（Figure 2 + Table S3）

![Figure 2 | Biochemical characterization of representative binders for each target](../attachments/Zotero/zambaldi2024Novo/fig2_biochemical_characterization.webp)

**Figure 2 逐 Panel 解剖**（注意：图中选出的 7 个代表性分子是为同时完整展示 4 类表征实验，因此不一定是各靶点亲和力绝对最高者）：
- **Panel A（设计模型）**：蓝色飘带为结合蛋白，浅黄色表面为靶点，深黄色高亮为指定 Hotspots。清晰可见 AlphaProteo 既能生成经典的 α-螺旋束（如 `GDM_BHRF1_70`、`GDM_IL7RA_83`、`GDM_PDL1_43`、`GDM_VEGFA_54`），也能针对凸面与深口袋自主生成 **全 β 折叠或混合 α/β 折叠**（如 `GDM_SC2RBD_104`、`GDM_TrkA_9`、`GDM_IL17A_44`）。
- **Panel B（HTRF 平衡饱和结合曲线）**：横轴为线性靶点浓度（nM），纵轴为归一化 HTRF 信号，实线为广义 1:1 结合方程拟合曲线。7 个代表分子覆盖 0.48 nM（`GDM_VEGFA_54`）至 26 nM（`GDM_SC2RBD_104`）。
- **Panel C（竞争抑制与界面点突变流式分布）**：纵轴列出野生型设计（蓝峰）、无靶点对照（`-Target`）、加入已知同表位竞争者（`+Comp`）以及界面单点/多点突变体（将界面疏水残基 A/V/L/I 突变为带电残基 D/E/R/K）。
  - 加入已知竞争者（BHRF1 用 BINDI、SC2RBD 用 LCB1、IL-7RA/PD-L1/TrkA 用对应 RFdiffusion 结合蛋白、VEGF-A 用 VEGFR1、IL-17A 用 IL-17R）后，PE/FITC 信号均显著左移（下降），且亲和力远强于竞争者的分子（如 `GDM_IL7RA_83` $K_D=0.68\text{ nM}$ vs 竞争者 `RFD_IL7RA_55` $14\text{ nM}$）下降幅度较小，完全符合热力学竞争平衡预期；
  - 界面引入电荷突变后几乎所有突变体结合丧失（峰移回 `-Target` 位置），双向验证了**靶点侧表位**与**结合蛋白侧结合面**均符合设计预期。*(注：极少数突变体信号略高于亲本，作者坦承因突变靠人工视觉直觉挑选，偶尔可能无意中优化了局部相互作用。)*
- **Panel D（圆二色光谱 CD 与热稳定性）**：蓝线为 20 °C，橙线为 95 °C，深蓝线为 95 °C 冷却回 20 °C。
  - 螺旋主导蛋白（`BHRF1_70`, `IL7RA_83`, `PDL1_43`, `VEGFA_54`）在 208 nm 与 222 nm 呈现典型双负峰；β-折叠主导蛋白（`SC2RBD_104`, `TrkA_9`, `IL17A_44`）在 ~215–218 nm 呈现单负峰；
  - 结合 Figure S5 的 222 nm 热熔曲线（2–95 °C），所有测试设计升温至 **95 °C** 仅发生部分去折叠或几乎不解折叠（**$T_m > 95^\circ\text{C}$**），且降温回 20 °C 后几乎完全可逆复性！

**大肠杆菌表达与溶液相确认统计（Table S3 & Figure S4）**：
从酵母展示命中体中挑选 **102 个** 高信号设计进行大肠杆菌（BL21 DE3, 10 mL 自诱导培养）重组表达，**95 个成功亚克隆并表达（总成功率 93.1%）**——其中 BHRF1 (2/2)、IL-7RA (11/11)、IL-17A (9/9)、VEGF-A (31/31) 均达 100%，SC2RBD (17/18) 与 PD-L1 (20/21) 超 94%，仅 TrkA 较低 (5/10, 50%)。表达产量普遍在数十至 **200 mg/L** 之间（Figure S4A），绝大多数在 Superdex 75 SEC 上呈单分散单体峰（Figure S4B）。最终 **91 个**进入 HTRF 溶液相测试，**71 个（78.0%）**确认具可测溶液相亲和力。

### 4.4 特异性与结构多样性：打破“全 α 螺旋束”刻板印象（Figure 3 + Figure S10）

![Figure 3 | Specificity and diversity of designed binders](../attachments/Zotero/zambaldi2024Novo/fig3_specificity_diversity.webp)

- **Panel A（正交特异性矩阵）**：选取每个靶点顶优的 3 个结合蛋白（共 21 个，固定浓度 **1 nM**）分别与全部 7 个靶点（高浓度 **100 nM**）进行 HTRF 交叉测定。热图呈现**极其干净的对角线信号**，非对角线位置无任何可观察的非特异性结合。*(作者亦严谨提醒：下游转化仍需开展全蛋白质组级别的脱靶筛查。)*
- **Panel B（结构拓扑多样性）**：按 TM-score = 0.6 聚类后展示每个靶点多达 6 种完全不同的实验验证结合蛋白折叠。与 **RFdiffusion** 严重偏好 α-螺旋束（Figure S10B 中 RFdiffusion 的螺旋比例高度集中在 0.8–0.95）不同，AlphaProteo 不仅**成对结构相似度（Pairwise TM-score）持续更低**（Figure S10A），而且在 SC2RBD、TrkA、PD-L1、IL-7RA 等靶点上生成了大量**全 β-折叠（all-beta，螺旋比例 ≈ 0）与混合 α/β 折叠**！这在工程上至关重要——多样的骨架储备意味着当某个骨架因免疫原性、溶解度或表达问题受阻时，研究者手头还有大量结构迥异的备选方案。

### 4.5 200 个 PDB 随机靶点泛化评估与 TNFα 失败机理（Figure S2 + 原理图）

为检验这 7 个靶点是否属于“挑软柿子（cherry-picking）”，研究团队从 PDB 40% 序列同源聚类（45k 簇）中过滤出 $\le 5$ 条链、长度 30–400 aa 且非单体的 6,000 个簇，**随机抽取 200 个蛋白**，每个蛋白随机选 1 条链和 **3 个表面区域（共 600 个表位）**，每个组合生成 5,000 个设计（总计 300 万次生成），用 AF3 基准评估 *in silico* 成功率（Section S3, Figure S2）：
- **80% 的随机 PDB 靶点**其 *in silico* 成功率高于 AlphaProteo 已成功攻克的 **IL-17A**，预示着极强的广谱泛化潜力；
- **TNFα 为何 0/54 彻底失败？** 在上述 200 靶点扫描中，TNFα 的 *in silico* 成功率几乎贴近 0（Figure S2 最左侧）。尽管如此，团队仍因其重大临床价值对其进行了实验验证（v1 测 30 个 + v2 测 24 个 = 54 个），结果**无一命中（0%）**。其深层物理原因在于目标表位同时叠满了从头蛋白设计的三重“地狱级 Buff”：
  1. **几何平坦（Flat）**：缺乏可锚定疏水侧链的几何凹槽；
  2. **高度极性（Highly polar）**：水分子与极性残基形成强氢键网络，结合蛋白去溶剂化代价（desolvation penalty）极高，稍有氢键未饱和就会导致结合自由能崩盘；
  3. **同源三聚体亚基交界处（Subunit interface of homotrimer）**：表位横跨两条不同亚基（A113 与 C73），构象柔性叠加了跨链几何约束。

![八大靶点难度光谱与结构挑战图谱原理图](../attachments/Zotero/zambaldi2024Novo/concept3_target_difficulty_spectrum.webp)

> [!tip] 原理插图导读：八大靶点难度光谱与几何-物化决定律
> 该图谱将 AlphaProteo 实验测试的全部 8 个靶点按“几何曲率 × 表面疏水性 × 寡聚复杂度”从左至右排布成一条清晰的物理难度光谱：最左侧 **BHRF1** 拥有深疏水凹槽（88% 命中）；中部 **IL-7RA / TrkA** 具有中等疏水口袋，**PD-L1 / VEGF-A** 则是平坦表面或二聚体上的小疏水斑块（AlphaProteo 在此实现了 180–480 pM 突破）；右侧 **SC2RBD / IL-17A** 进入强极性凸面或大极性二聚体口袋区（难度已超过 80% PDB 靶点，但仍获 12%–14% 命中）；最右端 **TNFα** 的平坦强极性三聚体界面则划定了当前一代 AlphaProteo 的能力边界（0%）。

## 5. 核心方法学与生物物理机制深挖（S1–S4）

### 5.1 酵母表面展示流式双差值打分公式（Section S1.2.1）

在酵母表面展示（*S. cerevisiae* EBY100, pCTcon2 载体）中，用 **FITC** 标记抗-Myc 抗体指示结合蛋白表达量，用 **PE（链霉亲和素-藻红蛋白, SAPE）** 指示生物素化靶点结合量。如果直接用 PE 荧光强度判读结合，极易被“高表达导致的非特异性黏附”或“靶点本身黏附酵母细胞壁”引发假阳性。

AlphaProteo 提出了一个优雅的**对数空间双差值（Difference-in-Differences）绑定信号公式**：

$$\text{signal} = \left(\log_{10} \text{PE}_{\text{FITC}+,\,+\text{target}} - \log_{10} \text{PE}_{\text{FITC}-,\,+\text{target}}\right) - \left(\log_{10} \text{PE}_{\text{FITC}+,\,-\text{target}} - \log_{10} \text{PE}_{\text{FITC}-,\,-\text{target}}\right)$$

- **物理直觉拆解**：
  - 首先通过 **k-means 聚类**将每个孔内的酵母细胞分为表达结合蛋白的 `FITC+` 亚群和不表达的 `FITC-` 内参亚群；
  - 第一项 $(\log_{10} \text{PE}_{\text{FITC}+,\,+\text{target}} - \log_{10} \text{PE}_{\text{FITC}-,\,+\text{target}})$ 扣除了**靶点非特异性黏附细胞壁**的背景（因为 `FITC-` 细胞也在同一孔中暴露于靶点）；
  - 第二项 $(\log_{10} \text{PE}_{\text{FITC}+,\,-\text{target}} - \log_{10} \text{PE}_{\text{FITC}-,\,-\text{target}})$ 扣除了**仅因蛋白表达引起的自发荧光或荧光串色/SAPE 黏附**；
  - 二者相减，精准提纯出“**同时依赖结合蛋白表达与靶点存在**”的真实特异结合增量（Figure S3A–B）。
- **阈值设定与亲合力增敏技巧**：前 6 个靶点经人工核查原始散点图后设定二元命中阈值为 **`signal > 0.2`**；对于 **IL-17A**，因其在酵母展示中出现异常高背景结合，阈值严格上调至 **`signal > 1.3`**（Figure S3C）。此外，针对 **VEGF-A** 和 **IL-17A**，初筛采用了**预孵育多价亲合力（avidity）增敏法**：先将生物素化靶点与四聚体 SAPE（30 µg/mL）和 FITC-Ab（25 µg/mL）预孵育 30 分钟形成多价复合物，再加入酵母细胞以放大弱结合信号。

### 5.2 HTRF 广义 1:1 紧结合二次方程 vs. BLI 表面重结合效应（Section S1.4 & S4.2）

这是整篇论文在生物物理定量层面**含金量最高**的方法学洞见。为什么 AlphaProteo 坚持采用 **HTRF（均相时间分辨荧光）** 作为全部 $K_D$ 的金标准，而拒绝用常规 BLI 数值作横向对比？

#### 1. 为什么紧结合区（$K_D \lesssim B$）必须抛弃双曲线方程，改用二次求根公式？
常规教科书中的 1:1 饱和结合双曲线方程 $R = R_{\max} \frac{A}{A + K_D}$ 隐含一个强假设：**自由靶点浓度 $[A]_{\text{free}}$ 近似等于总加入靶点浓度 $A$**（即假设被结合蛋白消耗掉的靶点 $[AB]$ 可忽略不计）。
然而，当结合蛋白亲和力进入亚纳摩尔级（如 $K_D = 82\text{ pM}$），而固定结合蛋白浓度 $B = 1\text{ nM}$（甚至降低到 $0.1\text{ nM}$）时，$K_D$ 接近或远低于 $B$！此时绝大多数加入的靶点都会被结合蛋白“吸干”（**配体耗竭区 / Tight-binding regime**），$[A]_{\text{free}} \ll A$。如果仍强行使用双曲线方程拟合，得到的表观半饱和浓度约等于 $K_D + \frac{B}{2}$，会**系统性高估真实 $K_D$**（Jarmoskaite et al., *eLife* 2020 [S15]）。

因此，必须严格联立质量作用定律 $K_D = \frac{(A - [AB])(B - [AB])}{[AB]}$ 求解一元二次方程 $[AB]^2 - (B + A + K_D)[AB] + AB = 0$，取物理解（负根），得到论文 Section S1.4.1（p. 21）采用的**广义 1:1 结合方程（Morrison 方程形式）**：

$$R = \frac{R_{\max}}{2B} \left( B + A + K_D - \sqrt{(B + A + K_D)^2 - 4AB} \right)$$

其中 $R$ 为扣除背景（0 nM 结合蛋白）后的平衡态 HTRF 信号（$10000 \times \text{Em}_{665\text{nm}} / \text{Em}_{620\text{nm}}$），$A$ 为梯度滴定的靶点浓度，$B$ 为固定结合蛋白浓度（常规 $1\text{ nM}$；一旦初测 $K_D < 0.5\text{ nM}$，作者严格用 **$B = 0.1\text{ nM}$ 重测**，确保始终满足 $B \le 2 K_D$ 以保证拟合置信度）。

#### 2. 为什么 BLI 会产生 ~10 倍的表观亲和力高估（假性偏低 $K_D$）？
在对照实验中（Section S4.2, p. 27），作者用 HTRF 测得经典对照分子 **BINDI（抗 BHRF1）** 为 $16\text{ nM}$、**LCB1（抗 SC2RBD）** 为 $17\text{ nM}$，比二者原文献基于 BLI 报告的 $K_D$ 高出约 **10 倍**；而当作者自己用 Octet R8 **BLI** 复测 BINDI、LCB1 以及自家 `GDM_BHRF1_70`、`GDM_SC2RBD_104` 时（Figure S7），发现前三者解离曲线几乎呈一条水平直线，拟合出 **$K_D < 0.01\text{ nM}$**，`GDM_SC2RBD_104` 也从 HTRF 的 $26\text{ nM}$ 变成了 BLI 的 **$0.37\text{ nM}$**！

- **物理机制（2D 表面重结合效应, Surface Rebinding Effect）**：
  - **HTRF** 是在三维均相溶液中进行的真平衡测定，解离的分子向三维空间自由扩散；
  - **BLI / SPR** 将结合蛋白高密度固定在二维光纤探头表面。当游离靶点分子从某个结合蛋白上解离后，在逃离界面未搅动边界层（unstirred boundary layer）前，极易**立即重新结合到相邻的另一个固定结合蛋白上**，导致表观解离速率常数 $k_{\text{off}}$ 被严重拉慢，从而制造出比真实溶液相亲和力强 ~10 倍（甚至百倍）的**假性偏低 $K_D$**。因此，在亚纳摩尔紧结合区，BLI 的绝对 $K_D$ 数值不再具备可靠定量意义。

![HTRF 溶液相广义 1:1 紧结合方程与 BLI 表面重结合效应对比原理图](../attachments/Zotero/zambaldi2024Novo/concept2_htrf_vs_bli.webp)

> [!tip] 原理插图导读：HTRF 紧结合二次方程 vs. BLI 表面重结合假象
> 左侧展示 **HTRF 均相溶液平衡**：Eu-Gold 供体（620 nm）与 Streptavidin-d2 受体（665 nm）在三维溶液中自由扩散，在 $K_D < [B]$ 的紧结合区必须采用蓝色实线对应的**广义 1:1 二次求根方程**（而非会高估 $K_D$ 的红色虚线双曲线）。右侧展示 **BLI 固相传感器陷阱**：二维高密度固定化导致解离分子在界面反复“弹跳重结合（Rebinding）”，使解离曲线变平、表观 $k_{\text{off}}$ 虚低，进而把真实纳摩尔级的结合错误放大成 $< 0.01\text{ nM}$ 的假性超强亲和力。

### 5.3 关键实验体系速查（S1.1–S1.9）

| 实验模块 | 核心设备/试剂与关键参数 |
| :--- | :--- |
| **靶点来源（S1.1）** | IL-7RA、TrkA、PD-L1（C端 Fc + 生物素化 Avi tag）、VEGF-A（C端生物素化 Avi tag，二聚体）、IL-17A（糖基生物素化，二聚体）购自 BioTechne；晶体学用 VEGF165 购自 Qkine；BHRF1 在 *E. coli* BL21(DE3) 自表达；SC2RBD 在 Expi293F 哺乳动物细胞分泌表达 |
| **结合蛋白表达（S1.3）** | 克隆入修饰 `pTriEx-4`（N端 8-His + 3C 酶切位点），BL21(DE3) TB 自诱导培养基 37 °C 24 h；Ni-NTA 96 孔板/柱纯化 + Superdex 75 Increase 10/300 GL SEC（20 mM 磷酸钠 pH 7.5） |
| **HTRF 测定（S1.4.1）** | 总体积 16 µL（384 浅孔板），PPI 铕缓冲液，Streptavidin-d2 受体 + 2 nM Anti-6HIS-Eu Gold 供体，PHERAstar FSX（337/665/620 nm，延迟 60 µs，积分 400 µs） |
| **圆二色光谱（S1.5）** | Jasco J-815，1 mm 石英皿，10 µM 蛋白（20 mM 磷酸钠 pH 7.5），190–260 nm 扫描；222 nm 监控 2–95 °C 热变性（升温速率 2 °C/min） |
| **HUVEC 信号抑制（S1.6）** | 原代 HUVEC（P6），饥饿 4 h（后 1 h 加入 **1 µM** 抑制剂：ki8751 / bevacizumab / `GDM_VEGFA_54` / `GDM_VEGFA_71`），随后 **30 ng/mL hVEGF-A** 刺激 2, 5, 10, 30, 60 min，Western blot 检测 pVEGFR2(Tyr1175)、pERK1/2、pAKT(Ser473) |
| **活病毒中和（S1.7）** | Francis Crick 研究所 COVID 监测单元，Vero 细胞，10 点倍比稀释（1.7–11,200 ng/mL），2 次生物重复 × 4 技术重复（每图 160 数据点），4 参数非线性回归拟合 $\text{EC}_{50}$ |

## 6. 细胞功能验证与高分辨率结构生物学解析

### 6.1 活病毒 SARS-CoV-2 四毒株广谱中和（Section 2.2.1, Figure 4A, Figure S11, Table S4）

![Figure 4 | Inhibition of SARS-CoV-2 viral infection and VEGF signaling by designed binders](../attachments/Zotero/zambaldi2024Novo/fig4_functional_validation.webp)

研究团队在 Francis Crick 研究所测试了 4 个 SC2RBD 结合蛋白（**`GDM_SC2RBD_11`、`GDM_SC2RBD_27`、`GDM_SC2RBD_104`、`GDM_SC2RBD_50`**）对抗 2020–2024 年全球流行的 4 个活病毒毒株（Ancestral `hCoV19/England/02/2020`、Omicron `BA.1`、`XBB.1.5`、`JN.1`）感染 Vero 细胞的能力：

| 结合蛋白 | 体外 HTRF $K_D$ (nM) | Ancestral $\text{EC}_{50}$ (nM) (Rep A / B) | BA.1 $\text{EC}_{50}$ (nM) (Rep A / B) | XBB.1.5 $\text{EC}_{50}$ (nM) (Rep A / B) | JN.1 $\text{EC}_{50}$ (nM) (Rep A / B) | 中和广度 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`GDM_SC2RBD_50`** | 30 | **89 / 90** *(最有效!)* | 无有效中和 | 无有效中和 | 无有效中和 | 1/4（仅原始株） |
| **`GDM_SC2RBD_27`** | 69 | **171 / 144** | **167 / 382** | 无有效中和 | 无有效中和 | 2/4 |
| **`GDM_SC2RBD_104`** | 26 | **308 / 317** | **203 / 405** | **1958 / 2544** | 无有效中和 | **3/4** |
| **`GDM_SC2RBD_11`** | 53 | **273 / 324** | **3053** (Rep A; 拟合 4863) | 无有效中和 | **1019** (Rep B; 拟合 1200) | **3/4** |

- **核心机制洞察**：
  1. 四个设计均成功中和原始株（$\text{EC}_{50}$ 为 **89–300 nM**），约为各自体外 $K_D$ 的 2–10 倍——该比例与同一测定体系中临床单抗 Sotrovimab（$K_D=0.21\text{ nM}, \text{EC}_{50}=0.67\text{ nM}$）的表现完全一致；
  2. **效力 vs. 广度的经典权衡**：原始株最强的 `GDM_SC2RBD_50`（90 nM）对后续 Omicron 突变株完全失效，而 `GDM_SC2RBD_104` 与 `GDM_SC2RBD_11` 各覆盖 3 个毒株，组合起来**全部 4 个毒株（包括免疫逃逸极强的 XBB.1.5 与 JN.1）均至少被 1 个从头设计分子中和**！

> [!warning] 精读勘误：正文 Section 2.2.1（p. 11）存在两处笔误
> 1. 原文首句将 `SC2RBD` 误拼为 `GDM_SC2BRD_11 / 27 / 50`；
> 2. 原文称 *"two of the binders (GDM_SC2RBD_11 and GDM_SC2RBD_129) were able to neutralize three of the tested variants"*，但核对 **Figure 4A**、**Figure S11** 与 **Table S4** 后可确证：实际测试并中和 3 个毒株的是 **`GDM_SC2RBD_11`**（Ancestral / BA.1 / JN.1）与 **`GDM_SC2RBD_104`**（Ancestral / BA.1 / XBB.1.5），而 `GDM_SC2RBD_129` 仅用于 Cryo-EM 结构解析，并未进入病毒中和实验！

### 6.2 人原代内皮细胞（HUVEC）VEGF 信号通路强效阻断（Section 2.2.2, Figure 4B–D）

VEGF-A 与细胞膜上的 VEGFR2 结合会诱导受体二聚化及 Tyr1175 自磷酸化，进而激活下游 **PI3K–AKT** 与 **RAS–RAF–MEK–ERK** 两条经典促血管新生通路（Figure 4B）。在原代人脐静脉内皮细胞（HUVEC）中以 **1 µM 等摩尔浓度**预处理 1 小时，再以 30 ng/mL hVEGF-A 刺激 2–60 分钟（Figure 4C–D）：
- **`GDM_VEGFA_54`（$K_D = 0.48\text{ nM}$）**：大幅压制 pVEGFR2、pERK 与 pAKT 的磷酸化峰值，抑制效力媲美强效小分子 VEGFR2 激酶抑制剂 **ki8751**；
- **等摩尔效力碾压临床重磅单抗 Bevacizumab（Avastin）**：在 1 µM 等摩尔浓度下（注：原文指出该浓度比体外 HUVEC 常规使用的 Bevacizumab 浓度低 1000 倍），Bevacizumab 几乎未能显著抑制 pERK/pAKT 信号，而 `GDM_VEGFA_54` 展现出压倒性抑制效果；
- **亲和力-功能构效关系严格自洽**：亲和力低 10 倍的 `GDM_VEGFA_71`（$K_D = 4.7\text{ nM}$）表现出可见但较弱的通路抑制，完美印证了体外 $K_D$ 排序。

### 6.3 原子级结构验证：Cryo-EM 与 X-ray 晶体学（Section 2.2.3, Figure 5, Tables S5–S6）

![Figure 5 | Experimental structures of binders to SARS-CoV-2 spike and VEGF-A](../attachments/Zotero/zambaldi2024Novo/fig5_experimental_structures.webp)

#### 1. 四个 SC2RBD 复合物的 Cryo-EM 结构（Figure 5A, Figure S12, Table S5）
利用 Titan Krios G2 + Falcon 4i 采集 SARS-CoV-2 Spike 胞外域与 4 个结合蛋白的复合物冷冻电镜数据（在 Relion-5.0beta 中结合 Blush 正则化重构；有趣的是，三聚体 Spike 在制样中解离为单体 S1 蛋白，正好清晰解析出 RBD + NTD + SD1 + SD2 及 Asn165/282/343 糖链密度）：

| 复合物（+ Spike S1） | 像素尺寸 (Å) | 最终颗粒数 | 全球分辨率 (FSC 0.143, Å) | 靶点对齐后 Binder Cα RMSD (Å) |
| :--- | :--- | :--- | :--- | :--- |
| **`GDM_SC2RBD_11`** | 0.95 | 118,794 | **4.7 Å** | **0.84 Å** *(亚埃级对接精度!)* |
| **`GDM_SC2RBD_50`** | 1.08 | 265,173 | **4.6 Å** *(Fig 5A 标 4.50 Å)* | **1.47 Å** |
| **`GDM_SC2RBD_104`** | 1.08 | 92,321 | **6.0 Å** | **3.14 Å** |
| **`GDM_SC2RBD_129`** | 0.95 | 206,337 | **4.5 Å** | **2.50 Å** |

四个结构涵盖全 α 螺旋（`50`）与全 β/混合折叠（`11`, `104`, `129`），靶点对齐后的结合蛋白 Cα RMSD 全部落在 **0.84–3.14 Å**，确凿证实了设计模型与真实结合姿态的高度一致。

#### 2. `GDM_VEGFA_71` / VEGF-A 复合物的高分辨率 X-ray 晶体结构（Figure 5B–E, Table S6）
在 Diamond Light Source I04 线站（波长 0.9537 Å）以单晶收集衍射数据（空间群 `P 41 21 2`，晶胞 $a=b=87.802\text{ Å}, c=185.73\text{ Å}$），以 AF3 预测模型为搜寻模板通过 Phaser 分子置换求解：
- **原子级折叠与对接精度**：`GDM_VEGFA_71` 折叠为预期的混合 α/β 拓扑，以一片 **5 股 β-折叠片（5-strand beta sheet）** 紧密贴合 VEGF-A 同源二聚体。结合蛋白单体自身对齐 **Cα RMSD = 0.78 Å**（Figure 5C），以 VEGF-A 靶点对齐的复合物结合蛋白 **Cα RMSD = 1.65 Å**（Figure 5B）！
- **侧链旋转异构体与埋藏氢键的精确复现（Figure 5D–E）**：
  - **Panel D（界面疏水核心堆积）**：Ile4、Ile28、Val26、Val83 等界面疏水侧链与设计模型近乎完美重合，仅 Val17、Ile19、Ile81 存在轻微偏转；
  - **Panel E（埋藏氢键精准命中）**：设计蛋白的 **His24** 与 VEGF-A 的 **Tyr12** 之间预先设计的**埋藏氢键（buried hydrogen bond）**在实验晶体结构中被几乎零误差地复现！这证明 AlphaProteo 不仅会靠疏水效应“硬粘”，已具备原子级的极性化学互补设计能力。

> [!warning] 精读勘误核查：正文 vs. 附表 S6 的两处细微差异
> 1. **晶体分辨率数字倒置**：正文 Section 2.2.3（p. 11）写为 **2.65 Å**，而 Supplementary Section S1.9（p. 24）与 **Table S6（p. 42）** 的正式数据收集与精修统计均为 **2.56 Å**（数据范围 `87.80–2.56 Å`，精修范围 `79.50–2.56 Å`，`Rwork / Rfree = 0.225 / 0.227`，`CC1/2 = 0.994 (0.205)`，`Mean I/σ(I) = 4.4 (0.3)`，Ramachandran favored `89.63%`，outliers `1%`，Waters `0`）。显然正文 `2.65 Å` 为 `2.56 Å` 的数字笔误。
> 2. **对齐参考模型表述差异**：正文 p. 11 称 `0.78 Å` 为 *AF3 model* 与实验结构的 RMSD，而 Figure 5B–E 图注（p. 13）均写为与 *AF2-multimer prediction* 对齐。精读引用时应以 Table S6（2.56 Å）及原始图注为准并注明此差异。

## 7. 批判性评价与领域横向坐标

1. **范式级贡献**：AlphaProteo 首次系统性证明了“单块 96 孔板 → 亚纳摩尔级（82–960 pM）直出 → 无需亲和力成熟 → 细胞与活病毒有效”的 One-shot 闭环在多个极难人类临床靶点（VEGF-A、PD-L1、IL-7RA、TrkA、IL-17A）上是可实现的；其提出并验证的 **AF3 组合筛选基准**（`min pae interaction < 1.5, ptm binder > 0.8, rmsd < 2.5 Å`）与 **HTRF 紧结合二次方程定量规范** 对整个计算蛋白设计社区具有立竿见影的指导价值。
2. **四大核心局限**：
   - **闭源黑箱（不可复现）**：出于生物安全与商业考量未公开模型权重、代码与架构，社区无法直接使用或做消融实验（这也直接催生了后续开源界如 BindCraft 等项目的蓬勃发展）；
   - **强极性平坦寡聚体界面尚未攻克**：TNFα（0/54）的失败表明，面对高去溶剂化代价的强极性平坦界面，现有数据驱动生成模型依然捉襟见肘；
   - **静态晶体结构输入前提**：所有设计均基于靶点高分辨率晶体结构，尚未验证对构象高度动态靶点、内在无序蛋白（IDP）或仅有预测结构靶点的表现；
   - **转化医学属性待补齐**：缺乏体内药代动力学（PK，5–15 kDa 小蛋白肾清除极快）、全蛋白质组脱靶特异性以及免疫原性评估。

## 8. 深度自测题（含折叠解析）

> [!success]- 问题 1：为什么在测定 `GDM_IL7RA_70`（$K_D = 82\text{ pM}$）这类超高亲和力结合蛋白时，常规 1:1 双曲线结合方程会失效？AlphaProteo 采取了哪两项措施解决？
> **解析**：常规双曲线方程 $R = R_{\max} \frac{A}{A + K_D}$ 假设自由靶点浓度等于总加入浓度（忽略配体耗竭）。当 $K_D$ 接近或小于固定结合蛋白浓度 $B$（紧结合区）时，大量靶点被结合蛋白消耗，双曲线拟合会将表观半饱和浓度高估为约 $K_D + B/2$。AlphaProteo 采取了两项措施：① 改用严格考虑质量守恒的**广义 1:1 二次求根结合方程** $R = \frac{R_{\max}}{2B}\left(B + A + K_D - \sqrt{(B+A+K_D)^2 - 4AB}\right)$；② 对初测 $K_D < 0.5\text{ nM}$ 的分子将固定结合蛋白浓度 $B$ 从 1 nM 降至 **0.1 nM** 重测，确保始终满足 $B \le 2 K_D$。

> [!success]- 问题 2：同一批对照分子（BINDI、LCB1）在 BLI 上测得 $K_D < 0.01\text{ nM}$，为何在 HTRF 溶液相测得 16–17 nM（相差 ~10 倍以上）？背后的物理机制是什么？
> **解析**：根源在于**二维表面重结合效应（Surface Rebinding Effect）**。BLI 将结合蛋白高密度固定在传感器表面，游离靶点从某结合位点解离后，尚未扩散进入体相溶液就极易重新结合到邻近的固定化分子上，造成表观解离速率 $k_{\text{off}}$ 严重偏慢、解离曲线近似水平，进而给出假性偏低 ~10 倍以上的表观 $K_D$。而 HTRF 是在三维均相溶液中进行的真实热力学平衡测定，不存在表面重结合假象。

> [!success]- 问题 3：在 AlphaProteo 的 AF3 *in silico* 基准中，最终确定的三个筛选阈值是什么？为什么采用 `min pae interaction` 而不是传统的平均 `pae interaction`？
> **解析**：三个经 64 万无偏历史数据网格搜索优化的 AF3 阈值为：**`min pae interaction < 1.5`**、**`ptm binder > 0.8`**、**`complex rmsd < 2.5 Å`**。采用 `min pae interaction`（跨链 PAE 矩阵的最小值）能够精准捕捉结合界面最核心锚定残基对之间的相对位置置信度，避免因结合蛋白远端结构域或柔性末端拉高整体平均 PAE 而错杀高亲和力设计。

> [!success]- 问题 4：AlphaProteo 在第 8 个靶点 TNFα 上为何遭遇 0%（0/54）的彻底失败？这一失败与 200 个 PDB 随机靶点扫描结果有何呼应？
> **解析**：在 200 个 PDB 随机靶点（600 表位）的 *in silico* 扫描中，TNFα 的计算成功率几乎为 0（位于 Figure S2 最左侧极难端），其湿实验 0/54 的失败与 *in silico* 预测高度一致。结构物理上，所选表位（A113, C73）位于 TNFα 同源三聚体两个亚基的交界处，兼具**几何平坦**、**高度极性（高去溶剂化代价）**与**跨亚基界面约束**三重难点，构成了当前一代模型的能力边界。

> [!success]- 问题 5：在精读核查正文与 Supplementary Information 时，我们发现了哪些需要研究者引以为戒的原文笔误或数字不一致？
> **解析**：共发现四处关键细微差异：① `GDM_VEGFA_71`/VEGF-A 晶体结构分辨率正文（p. 11）误写为 **2.65 Å**，而 S1.9 与 Table S6 统计均为 **2.56 Å**；② 活病毒中和实验正文（p. 11）误将中和 3 个毒株的分子写为 `GDM_SC2RBD_129`，实为 **`GDM_SC2RBD_104`**（与 `GDM_SC2RBD_11` 一起，见 Fig 4A / Fig S11 / Table S4）；③ `GDM_SC2RBD_50` Cryo-EM 分辨率在 Fig 5A 标为 **4.50 Å**，在 Fig S12C 与 Table S5 中为 **4.6 Å**；④ Figure 1C 图注误写为 "seven target proteins"，实际绘出了全部 8 个靶点（含 TNFα）。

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
