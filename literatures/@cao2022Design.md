---
title: "Design of protein-binding proteins from the target structure alone"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 物理建模奠基时代
  - 结合蛋白设计
  - RIFdock
  - Rosetta
authors:
  - "Longxing Cao"
  - "Brian Coventry"
  - "Inna Goreshnik"
  - "Buwei Huang"
  - "William Sheffler"
  - "Joon Sung Park"
  - "Kevin M Jude"
  - "Iva Marković"
  - "Rameshwar U Kadam"
  - "Koen H G Verschueren"
  - "Kenneth Verstraete"
  - "Scott Thomas Russell Walsh"
  - "Nathaniel Bennett"
  - "Ashish Phal"
  - "Aerin Yang"
  - "Lisa Kozodoy"
  - "Michelle DeWitt"
  - "Lora Picton"
  - "Lauren Miller"
  - "Eva-Maria Strauch"
  - "Nicholas D DeBouver"
  - "Allison Pires"
  - "Asim K Bera"
  - "Samer Halabiya"
  - "Bradley Hammerson"
  - "Wei Yang"
  - "Steffen Bernard"
  - "Lance Stewart"
  - "Ian A Wilson"
  - "Hannele Ruohola-Baker"
  - "Joseph Schlessinger"
  - "Sangwon Lee"
  - "Savvas N Savvides"
  - "K Christopher Garcia"
  - "David Baker"
journal: "Nature"
year: 2022
published: "2022-05-19"
doi: "10.1038/s41586-022-04654-9"
status: "精读完成"
related: []
collections:
  - "从头蛋白设计/2. 物理建模奠基时代（1997–2022）"
citekey: cao2022Design
zotero-key: UQNKMT7G
zotero_uri: zotero://select/library/items/UQNKMT7G
---

# Design of protein-binding proteins from the target structure alone — 纯靶标结构驱动的通用高亲和力微型结合蛋白从头设计（RIFdock 里程碑）

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/UQNKMT7G)
> - **PDF 附件**：[UQNKMT7G.pdf](zotero://open-pdf/library/items/MJMX3RP4)
> - **核心元数据**：*Nature* 605, 551–560 (2022-05-19) · DOI: `10.1038/s41586-022-04654-9`
> - **晶体结构 PDB**：`7RDH` (`H3_mb–H3 HA`, `2.75 Å`), `7N3T` (`TrkA_mb–TrkA`, `1.85 Å`), `7N1K` (`apo FGFR2_mb`, `3.01 Å`), `7N1J` (`FGFR2_mb–FGFR4`, `2.99 Å`), `7S5B` (`apo IL-7Rα_mb`, `1.50 Å`), `7OPB` (`IL-7Rα_mb–IL-7Rα`, `2.14 Å`), `7SH3` (`VirB8_mb–VirB8`, `3.00 Å`)
> - **代码与数据仓库**：GitHub [rifdock/rifdock](https://github.com/rifdock/rifdock) · IPD 数据包（全 810,000 设计及 240,000 单点突变体 NGS 结果）
> - **主题坐标**：`2. 物理建模奠基时代（1997–2022）`（物理计算蛋白–蛋白界面设计的巅峰集大成之作，[[@bennett2023Improving]]、[[@watson2023Novo]]、[[@pacesa2025Oneshot]] 与 [[@zambaldi2024Novo]] 均以本篇 12 靶标及大数据为直系基线）

---

> [!abstract] 一句话定位与历史坐标
> **Cao et al. (*Nature*, 2022)** 是**物理建模时代（Rosetta 范式）从头设计蛋白质结合剂（*de novo* protein binder design）的巅峰集大成之作**。在完全不依赖天然复合物结构、不借用已知热点残基（hotspot）的前提下，David Baker 团队仅凭靶点蛋白的三维结构，通过“**全局广搜（RifGen + PatchDock + RIFdock + Predictor）→ 聚焦重采样（Motif 聚类与 MotifGraft）→ 高通量湿实验筛选（YSD + FACS + SSM 亲和力成熟）**”的端到端流水线，成功针对 **12 个全新天然蛋白靶点（13 个位点）及 SARS-CoV-2 Spike RBD（合计 14 个靶向位点）** 设计出长度 $<65\text{ aa}$、超稳定（9/13 靶点 $T_m > 95^\circ\text{C}$）、亲和力达 $300\text{ pM} - 860\text{ nM}$ 的微型结合蛋白（miniprotein binders），并通过 **5 个新靶点 X-ray 共晶结构**与 **2 个 SARS-CoV-2 Cryo-EM 结构**实现了近原子精度验证。同时，文章毫无保留地公开了 **81 万条从头设计序列**与 **24 万条单点突变体**的真实数据，揭示了物理力场时代的真实底色——**极低的原始命中率（$0.002\% - 1.00\%$）**与**对靶点疏水性的强依赖**，直接催生了后续深度学习时代（RFdiffusion + ProteinMPNN + AF2-initial-guess）的范式革命。

---

## 1. 研究背景与核心科学问题

### 1.1 物理直觉：为什么“仅凭靶点结构”设计结合蛋白如此之难？

在 2022 年之前，计算蛋白质结合剂设计主要依赖两条“拐杖”：
1. **天然界面移植法（Native Interface / Hotspot Grafting）**：从已知的天然复合物晶体结构中，提取能介导强相互作用的少数“热点残基”（hotspots）或二级结构片段（如 $\alpha$-螺旋），再将其嫁接到人工骨架上（例如 Chevalier et al. 2017、Strauch et al. 2017、Silva et al. 2019）。局限在于：如果靶点没有已知结合伴侣，或者我们想攻击靶点上的全新表位，这种方法立刻失效。
2. **少数离散热点引导法（Discrete Hotspot-Guided Docking）**：先在靶点表面计算找出几个能量极佳的孤立侧链热点，再把天然蛋白骨架硬凑上去同时容纳这几个热点（例如 Fleishman et al. *Science* 2011 针对流感 H1 HA 茎部的设计）。

Cao 等人一针见血地指出了从头结合剂设计面临的**两大底层物理与组合爆炸难题**：
- **挑战一（缺乏显著“锚点”的弱相互作用海洋）**：绝大多数天然蛋白表面（尤其是非酶活性的受体胞外域或浅表沟槽）根本没有深邃的疏水口袋供少数特权侧链“一锤定音”；取而代之的是**海量的、单个能量极微弱的潜在相互作用**，必须靠十几个残基高度协同的范德华堆积与氢键网络才能凑出足够强的结合自由能 $\Delta G_{\text{bind}}$。
- **挑战二（组合爆炸与骨架几何刚性约束）**：从海量弱相互作用中挑选一个子集本身存在天文数字级别的组合方式；更致命的是，任意给定的刚性蛋白骨架，其主链几何拓扑几乎不可能同时以精确的键长和键角去匹配预先拍脑袋选定的几个孤立热点。

> [!tip] 原文经典物理类比：攀岩墙（Climbing Wall Analogy）
> 作者在正文第 2 页给出了一个极其精妙的直觉比喻：把靶点蛋白表面想象成一面**极其困难的攀岩墙**，上面几乎没有明显好抓的大岩点。
> - **传统 Hotspot 方法**：先挑出墙上仅有的两三个勉强能抓的岩点，然后强迫攀岩者必须同时抓到它们——结果往往发现两手两脚根本够不到，路线死胡同。
> - **本文的两阶段搜索策略**：
>   1. **第一步（RifGen）**：不管岩点有多差，先把整面墙上**所有可能的手点和脚点**（数十亿个游离氨基酸侧链相互作用）全部枚举并标记出来；
>   2. **第二步（PatchDock + RIFdock 全局搜索）**：派出数万名不同体型（骨架库）的攀岩者，各自自由挑选能抓到的子集去试爬整面墙；
>   3. **第三步（Motif 提取与聚类）**：复盘所有试爬记录，找出那些被反复证明最有希望的**局部发力姿势（Privileged Motifs）**；
>   4. **第四步（MotifGraft 聚焦重采样）**：派出第二批精锐攀岩者，专门锁定这些黄金局部姿势进行精细化调整与冲顶。

### 1.2 历史脉络与范式坐标 `[背景补充]`

- **前传（2011–2019）**：Fleishman 2011（仅 1 个靶点 H1 HA，依赖少数热点，亲和力成熟前极弱）→ Chevalier 2017（首次引入大规模酵母展示与高通量蛋白酶稳定性筛选，针对流感 HA 与肉毒毒素）→ Dou 2018（首次在 *de novo* $\beta$-桶小分子荧光蛋白设计中发明了 RIF 概念，用于对接小分子配体 DFHBI）。
- **本文突破（2022）**：首次将 RIF 思想从“小分子口袋”推广到“面积大一个数量级、以疏水堆积为主导的平坦/浅凹蛋白质表面”，并构建了完整的**全局探索 + 局部重采样 + Predictor 预筛 + 接触分子表面（CMS）物理过滤**体系，一次性在 **12 个全新蛋白靶点 + SARS-CoV-2 RBD** 上验证普适性。
- **后续演进（2023–2025）**：正是本文暴露出的“物理力场命中率低（$<1\%$）、需测试 $1.5\text{万}-10\text{万}$ 个设计、极度依赖靶点疏水性”三大瓶颈，直接推动了 Baker 实验室在 2023 年推出 **Bennett et al. (*Nat. Commun.* 2023, AF2-initial-guess)**（将命中率提升约 10 倍）与 **Watson et al. (*Nature* 2023, RFdiffusion)**（彻底抛弃固定骨架库与刚体 RIFdock，直接扩散生成骨架，将测试通量从数万级降至百级）。

---

## 2. 全文核心算法与计算流程深度解剖

### 2.1 端到端两阶段计算与湿实验总览

```mermaid
flowchart TB
    subgraph S1["阶段一：全局搜索 Global Search (广度探索)"]
        T["靶点三维结构<br/>(X-ray 经 Rosetta 约束松弛)"] --> RG["1. RifGen<br/>数十亿游离侧链对接 & 逆向生长主链<br/>存入 6D 空间哈希表 (rifres)"]
        SC["微型蛋白骨架库<br/>(84,690 原始设计 → 34,507 蛋白酶稳定骨架, 50-65 aa)"] --> PD["2a. PatchDock<br/>骨架突变 poly-Val 粗粒度形状匹配"]
        RG --> RD["2b. RIFdock<br/>以 PatchDock 为种子在最精细 RIF 网格中刚体微调<br/>(1-3 s/dock)"]
        PD --> RD
        RD --> PR1["3a. The Predictor 快速预筛<br/>纯疏水精简 beta_nov16 (~20 s/dock)<br/>MLE 逻辑回归打分排序"]
        PR1 --> FD1["3b. Rosetta FastDesign 全原子序列设计<br/>(~4 min/dock, 界面加权 + BuriedUnsat 惩罚 + 序列谱约束)"]
    end

    subgraph S2["阶段二：聚焦重采样 Focused Search (深度挖掘)"]
        FD1 --> ME["4. 界面二级结构 Motif 提取<br/>(螺旋/链/环连续片段)"]
        ME --> MC["5. 能量导向 TM-align 聚类<br/>(相似度阈值 0.7, 按位置加权 ddG 选出 ~2,000 特权 Motif)"]
        MC --> MG["6. MotifGraft 嫁接与二次对接<br/>骨架库叠合至特权 Motif + 移植关键接触残基"]
        SC --> MG
        MG --> PR2["7a. The Predictor 二次预筛"]
        PR2 --> FD2["7b. 柔性主链扭转角最小化 + Rosetta FastDesign"]
    end

    subgraph S3["阶段三：物理指标过滤与湿实验闭环"]
        FD2 --> MS["8. 物理指标综合筛选<br/>(Rosetta ddG, CMS, SC, Buried Unsat, 折叠稳定性)<br/>每靶点订购 15,000 - 100,000 条设计 (~100,000 CPU hrs)"]
        MS --> YSD["9. 寡核苷酸芯片合成 (230 bp) & 酵母表面展示 (YSD)<br/>With-Avidity 富集 → Without-Avidity 滴定分选 + NGS"]
        YSD --> SSM["10. 位点饱和突变 (SSM) 足迹验证<br/>Shannon 熵图谱验证结合模式 + 筛选有益突变 (富含 Tyr)"]
        SSM --> COMBO["11. 组合突变库亲和力成熟 (5-15 位点, 10^6-10^7)<br/>Top 0.1% FACS → E. coli 表达 → BLI / CD / 共晶验证"]
    end
```

---

### 2.2 核心技术难点一：RIF（Rotamer Interaction Field）构建与 RIFdock 刚体对接

![RIF交互场构建与RIFdock刚体对接原理](../attachments/Zotero/cao2022Design/concept1_rif_rifdock.webp)

> [!tip] 原理插图导读：`concept1_rif_rifdock.webp`
> 本图直观拆解了本文算法速度实现数量级飞跃的核心引擎：
> - **左侧（RifGen 逆向构场）**：针对靶点表面选定的疏水斑块与极性氢键位点，算法并不先放骨架，而是直接把**数十亿个无主链束缚的游离氨基酸侧链（disembodied amino acids / `rifres`）**怼到靶点表面。疏水侧链通过分支定界（branch-and-bound）搜索，极性侧链绕每个氢键供体/受体枚举采样；随后对每一个能量有利的侧链构象，**沿着 $\chi$ 扭转角逆向生长回推其主链 $N\text{-}C_\alpha\text{-}C$ 坐标桩（backbone stubs）**，并将这个 6 维刚体位姿（3D 空间坐标 $x,y,z$ + 3D 旋转欧拉角/四元数）与结合能存入 **6D 空间哈希表**。
> - **右侧（PatchDock + RIFdock 刚体微调）**：当 34,507 个微型蛋白骨架库进行对接时，先用 PatchDock（将骨架全突变为 poly-Val）做粗粒度几何形状匹配作为种子，再在最精细的 RIF 网格中做刚体位姿微调。只要骨架的某个残基主链坐标落入 6D 哈希表的某个体素格子中，算法就能以 **$O(1)$ 常数时间复杂度**直接查表读出该位置能放什么侧链以及对应的结合能，并将全界面命中的 `rifres` 能量求和，完全跳过耗时的实时侧链重排（packing）！

#### 硬核算法与数学逻辑剖析

1. **算法复杂度的降维打击**：
   - 传统离散热点对接（如 Fleishman 2011）需要遍历预先选定的 $N$ 个热点组合，复杂度为 $O(N)$ 或 $O(N^2)$，因此只能考虑数千个候选界面。
   - RIF 利用 **6D 空间哈希表（6D Spatial Hash Table）**，将“骨架主链坐标 → 最优侧链相互作用能”的查询降维至 **$O(1)$**，使得单个靶点可同时容纳**近 10 亿（$\sim 10^9$）个游离侧链相互作用**。整个探索空间规模高达：
     $$\text{搜索空间} \approx \underbrace{3.45 \times 10^4}_{\text{稳定骨架数}} \times \underbrace{\sim 10^9}_{\text{游离侧链 rifres}} \times \underbrace{10^{16}}_{\text{单骨架界面序列空间}}$$
2. **为什么采用 PatchDock + RIFdock 混合策略，而非纯 Hierarchical RIFdock？**
   - 作者在正文与 `Extended Data Fig. 2a` 中对比了两种策略：（1）纯层次化分支定界搜索（Hierarchical RIFdock，从粗网格到细网格直接搜）；（2）**PatchDock 种子 + 最精细 RIF 网格微调（PatchDock + RIFdock）**。
   - **关键发现**：在相同 CPU 计算时间下，先将骨架突变为 **poly-Valine（聚缬氨酸）** 跑 PatchDock 进行低分辨率几何形状互补匹配，再以 PatchDock 输出作为初始种子送入最精细分辨率的 RIF 网格做刚体优化，能在“整体形状互补度”与“特定侧链相互作用最大化”之间取得最佳平衡——其后续设计的 Rosetta $ddG$ 和关键疏水残基接触分子表面（Contact MS）显著优于纯 PatchDock（`Fig. 1b`）和纯层次化 RIFdock（`Extended Data Fig. 2a`）。
3. **微型蛋白骨架库（Miniprotein Scaffold Library）的构建工程**：
   - 结合片段组装（fragment assembly）、分段片段组装（piecewise fragment assembly）和螺旋延伸（helical extension），设计了长度 **50–65 个氨基酸**、涵盖 **5 种拓扑结构**（以三螺旋束为主，含更大疏水核心以耐受界面突变）的 **84,690 个初始骨架**。
   - 通过寡核苷酸芯片合成与 Rocklin et al. (*Science* 2017) 的高通量蛋白酶抗性稳定性实验（proteolysis-based stability assay）实测筛选，最终锁定 **34,507 个实验证实高度稳定的折叠骨架**作为对接输入库。

---

### 2.3 核心技术难点二：端到端物理建模漏斗（Predictor、FastDesign 改进、聚焦重采样与 CMS）

![端到端物理建模设计与过滤漏斗](../attachments/Zotero/cao2022Design/concept2_design_funnel.webp)

> [!tip] 原理插图导读：`concept2_design_funnel.webp`
> 本图浓缩了 Cao et al. 2022 最核心的工程创新——如何用有限算力（约 100,000 CPU 小时/靶点）在天文数字级的对接构象中淘出真金：
> - **Stage 1（全局搜索）**：针对“对接快（1–3 s/构象）而全原子序列设计慢（$\ge 4\text{ min}$/构象）”的 **100 倍速度错配**，作者发明了 **The Predictor**（约 20 s/构象，提速 $>10\times$），用纯疏水精简力场快速打分，再通过最大似然估计（MLE）预测该对接构象通过最终全原子过滤的概率，只把高概率构象送入完整 Rosetta FastDesign。
> - **Stage 2（聚焦重采样）**：把全局搜索跑出来的优质界面拆解成连续二级结构片段（螺旋/链/环），用能量导向的 TM-align 聚类（阈值 0.7）浓缩出 **~2,000 个特权 Motif**，再用 `MotifGraft` 将整个骨架库重新叠合到这些黄金 Motif 上，并放开主链扭转角最小化进行第二轮深挖。
> - **Stage 3（物理指标过滤漏斗）**：用 `Rosetta ddG`、本文新发明的 `Contact Molecular Surface (CMS)`、`Shape Complementarity (SC)` 以及 `Buried Unsatisfied Polar Atoms (SBUNS)` 四道关口层层过滤，从百万级计算设计中精选出 15,000–100,000 条（通常计算生成量至少是订购测试量的 10 倍）进入湿实验。

#### 硬核算法与物理公式逐项拆解

##### (1) The Predictor：打破“对接–设计”百倍算力瓶颈的统计学预筛
- **物理与计算痛点**：RIFdock 或 MotifGraft 每 1–3 秒就能产出一个刚体对接构象，而完整 Rosetta FastDesign 每个构象需要 4 分钟以上。直接全量设计会导致算力彻底枯竭。
- **精简力场设计（Methods）**：对 `Rosetta beta_nov16` 能量函数进行性能剖析（profiling）后，**关闭最耗时的能量项**：静电项 `fa_elec`、水桥隐式溶剂项 `lk_ball[iso, bridge, bridge_unclp]` 以及所有 `_intra_` 项；仅保留 **Lennard-Jones 范德华项**、**基础隐式溶剂项**和**主链依赖的单体能量项**（`fa_dun`, `p_aa_pp`, `rama_prepro`），并且**仅允许疏水氨基酸**参与设计、同时限制每个位点的 rotamer 采样数量。随后做两次能量最小化（低排斥力场一次 + 正常排斥力场一次），总耗时压缩至 **~20 秒**（提速 $>10\times$）。
- **最大似然估计（MLE）概率排序**：
  1. 先随机抽取一小批对接构象同时跑完“快速 Predictor”和“完整 FastDesign”，记录每个构象在完整设计后是否独立通过各项目标物理指标阈值（Pass/Fail）。
  2. 将完整设计结果按 Predictor 快速指标值分箱（binning），拟合平滑的 **Sigmoid 曲线**，得到给定快速预测值下通过第 $k$ 项最终过滤器的条件概率 $P_k(\text{pass}_k \mid x_{\text{pred}})$。
  3. 将各项过滤器的通过概率连乘，得到总通过概率：
     $$P_{\text{total}} = \prod_{k} P_k(\text{pass}_k \mid x_{\text{pred}})$$
  4. **极其关键的工程细节**：Predictor 产出的纯疏水快速设计结构**仅用于排序筛选，并不向下传递**；被选中的仍是对应的**原始未设计刚体对接构象（raw docks）**，随后再送入完整 FastDesign。

##### (2) 改进版 Rosetta FastDesign：兼顾“单体可折叠性”与“高亲和无瑕疵界面”
标准 Rosetta 界面设计容易产生两大顽疾：一是界面为了凑接触而破坏单体折叠能力，二是在疏水界面深处埋入无法形成氢键的极性原子（产生巨大的去溶剂化惩罚）。本文引入四项关键改进：
1. **改进的排斥能斜坡策略（Repulsive Energy Ramping）**（引用 Maguire et al. 2021），改善侧链紧密堆积。
2. **跨界面能量加权（`ProteinProteinInterfaceUpweighter`）**：在生成 rotamer 相互作用图（interaction graph）进行蒙特卡洛模拟退火时，将所有跨界面（binder–target）rotamer 对的能量乘以一个上调权重因子，强制算法优先寻找跨界面接触更丰富的序列（`Extended Data Fig. 2d`）。
3. **埋藏未满足极性原子消除与成对惩罚**：在 packing 之前直接剔除“在任何环境下都无法形成氢键”的孤立极性 rotamer；同时加入 Coventry & Baker (*PLoS Comput. Biol.* 2021) 开发的**可成对分解伪能量项（pairwise decomposable pseudo-energy term）**对埋藏未满足氢键（buried unsatisfied polar atoms）施加惩罚。
4. **基于天然片段的结构序列谱约束（Structure-based Sequence Profile / PSSM）**：参考 Brunette et al. 2020，在设计中引入基于局部主链结构的序列谱，显著降低 PSIPRED 预测二级结构出错概率并提升 9-mer 片段匹配质量（`Extended Data Fig. 2c`），保障单体折叠稳健性。

##### (3) 接触分子表面（Contact Molecular Surface, CMS）：修正 $\Delta\text{SASA}$ 的致命盲区
- **物理直觉**：天然蛋白复合物界面通常严丝合缝，因此传统上用半径 $1.4\text{ \AA}$ 的水分子球形探针滚动计算的 $\Delta\text{SASA}$ 能较好反映结合面积。但*从头设计*的界面往往存在大量**小于 $1.4\text{ \AA}$ 探针直径的微孔与空腔（cavities/holes）**——水探针滚不进去，于是 $\Delta\text{SASA}$ 会把这些空洞误算作“紧密接触”，严重高估真实堆积质量！
- **数学定义（Methods，`ContactMolecularSurface` 过滤器）**：
  1. 利用 Rosetta 形状互补度（SC）过滤器中的三角剖分算法，分别构建 binder 与 target 的分子表面网格。
  2. 对表面上的每一个面积为 $A_i$ 的三角形面元，计算它到对方分子表面最近三角形的距离 $d_i$，并按高斯指数函数衰减其有效面积：
     $$A'_i = A_i \times \exp\left(-0.5 \times d_i^2\right)$$
  3. 将所有衰减后的有效面积求和即得接触分子表面：
     $$\text{CMS} = \sum_{i} A_i \exp\left(-0.5 \cdot d_i^2\right)$$
- **物理意义**：当两个表面真正紧密接触（$d_i \to 0$）时，$\exp(-0.5 d_i^2) \to 1$，保留全部面积；一旦出现空腔（例如 $d_i = 2\text{ \AA}$），权重骤降至 $e^{-2} \approx 0.135$，从而在数学上精确惩罚了空腔与松散堆积。

##### (4) 聚焦重采样（Focused Search / Resampling）算法细节
1. **Motif 提取**：从全局搜索产出的设计中，提取所有与靶点形成良好接触的连续二级结构片段（$\alpha$-螺旋、$\beta$-链、Loop），以靶点结构为参考坐标系对齐。
2. **能量导向 TM-align 聚类（Energy-based TM-align-like Clustering）**：
   - 将所有提取的 Motif 按与靶点的相互作用能从低（优）到高排序；
   - 取出未聚类池中能量最低的 Motif 作为新簇中心；
   - **不重新叠合（保持在靶点坐标系下的绝对空间位姿）**，直接用 TM-align 相似度公式计算池中其余 Motif 与簇中心的相似度；将相似度高于默认阈值 **0.7** 的 Motif 全部归入该簇并移出池子；
   - 循环往复直至所有 Motif 聚类完毕。
3. **特权 Motif 筛选与 `MotifGraft` 二次设计**：
   - 对每个簇内的所有 Motif，先计算每个残基位置的平均结合能作为权重，再按“逐位加权 Rosetta 结合能（per-position weighted Rosetta binding energy）”选出该簇最优代表，最终每个靶点精选约 **2,000 个特权 Motif（Privileged Motifs）**。
   - 调用 `MotifGraft` 将整个稳定骨架库叠合到这些特权 Motif 上，直接移植高能界面残基，随后放开**主链扭转角最小化（backbone torsion-angle minimization）**以微调骨架提升形状互补度，再运行 Predictor 与完整 FastDesign。
   - 算力开销：为了给单个靶点订购 100,000 条实验候选序列，计算阶段通常需要生成至少 10 倍以上的模型，耗时约 **100,000 CPU 小时**。

> [!warning] 科研诚信注记：各靶点具体物理过滤硬阈值
> 正文与 Methods 明确列出了模型筛选依赖的核心物理指标（Rosetta `ddG`、Contact Molecular Surface `CMS`、Hydrophobic `CMS`、Shape Complementarity `SC`、Interface Buried `SASA`、Buried Unsatisfied Polar Atoms 及单体折叠指标），但**原文正文及 Methods 未给出针对每个靶点的固定硬阈值数值**（原文说明各靶点具体 RosettaScripts XML 与 flag 过滤阈值存于 IPD 服务器补充压缩包 `scripts_and_main_pdbs.tar.gz` 中）。各指标在 81 万条全数据集上的真实预测能力（ROC AUC）详见后文 `Extended Data Fig. 13` 解剖。

---

### 2.4 核心技术难点三：高通量湿实验闭环（YSD + FACS + NGS + SSM 亲和力成熟）

![酵母表面展示与SSM亲和力成熟湿实验闭环](../attachments/Zotero/cao2022Design/concept3_ysd_ssm_closedloop.webp)

> [!tip] 原理插图导读：`concept3_ysd_ssm_closedloop.webp`
> 在物理建模原始命中率普遍不足 $1\%$ 的时代，这套高通量湿实验闭环是把“微弱计算苗头”打磨成“皮摩尔级药物候选分子”的关键引擎：
> - **Panel 1（芯片合成与酵母展示）**：每条 50–65 aa 的设计蛋白在 C 端用 `(GGGS)n` 补齐至统一 65 aa（防止短片段在 PCR 中被偏倚扩增），经 *S. cerevisiae* 密码子优化合成为 230 bp 寡核苷酸池（Agilent，每靶点 15,000–100,000 条），电转入 EBY100 酵母（`pETcon3` 载体），以 `Aga1p–Aga2p–Binder–c-Myc` 形式展示在细胞表面。
> - **Panel 2（双色 FACS 与 NGS 量化 $SC_{50}$）**：用 `Anti-c-Myc-FITC` 监测表面展示量，用生物素化靶点 + `SAPE`（链霉亲和素-藻红蛋白，四聚体）监测结合。先做多轮 **With-Avidity 分选**（SAPE 浓度为靶点的 1/4，利用四价亲合力效应捞出微弱结合者），再做梯度浓度的 **Without-Avidity 单价滴定分选**，经 Illumina NextSeq 深度测序拟合表观 $SC_{50}$，并利用“双转化乘客细胞模型”剔除假阳性。
> - **Panel 3（SSM 足迹验证）**：对富集出的先导设计做全长位点饱和突变（每个位点逐一突变为其余 19 种氨基酸），计算每位点 Shannon 熵。若核心区与设计界面高度保守（深蓝低熵）而暴露表面高度耐受（红色高熵），即在实验上证伪“非特异性乱结合”，证实其按设计模型折叠与结合！同时挖掘提升亲和力的有益突变（高度富集向 **酪氨酸 Tyr** 的突变）。
> - **Panel 4（组合库亲和力成熟与结构验证）**：用简并密码子（IDT ultramers）组合 5–15 个有益突变构建 $10^6 - 10^7$ 组合库，逐步降低靶点浓度并只收取 Top 0.1% 群体至收敛，Sanger 测序挑单克隆 → *E. coli* Lemo21 表达纯化 → BLI、CD、细胞功能拮抗及 X-ray 共晶验证。

#### 湿实验与生信统计学的硬核数学模型（Methods 深度挖掘）

##### (1) 表观 $SC_{50}$ 拟合与表达量饱和修正
从 FACS + NGS 测序计数反推每个设计 $i$ 的单轮收集比例：
$$\text{Fraction\_collected}_i = \frac{\text{proportion\_child\_pool}_i}{\text{proportion\_parent\_pool}_i} \times \text{FACS\_collection\_fraction}$$
假设结合曲线遵循修正后的平衡解离方程：
$$\text{Fraction\_collected}_i = \frac{[\text{Target}]}{[\text{Target}] + SC_{50,i}}$$
- **工程修正**：由于不同设计在酵母表面的真实表达水平不一，实测饱和收集率仅在 $0.2 - 0.7$ 之间波动。因此作者在拟合时将 $\text{Fraction\_collected}_i > 0.2$ 视作饱和上限（该近似可能带来最高 5 倍的 $SC_{50}$ 估值误差，但无需为弱结合者引入难以估计的额外表达参数）。
- **多轮分选的贝叶斯置信区间**：将每一轮分选建模为二项分布 $\text{Binomial}(n = \text{cells\_sorted}_i,\; P = \text{Fraction\_collected}_i)$，通过扫描一系列假设值 $SC_{50,0}$ 的二项累积分布函数（CDF），跨多轮合并后验概率得到每个设计的 $SC_{50}$ 上下界。

##### (2) 破解酵母展示最大假阳性陷阱：双转化乘客细胞过滤（Doubly Transformed Yeast Filter）
- **物理机制**：酵母电转时，偶尔会出现**一个酵母细胞同时吞入两个质粒**（一个强结合者 + 一个非结合者）。这个非结合者就像“搭便车的乘客（passenger）”，会一路跟着强结合者被 FACS 富集并在 NGS 中留下假信号！
- **过滤公式（Methods Eq. 3）**：假设同一非结合质粒最多发生一次双转化事件，则其可能出现的最大细胞数上限为：
  $$\text{Max\_possible\_passenger\_cells} = \frac{\text{cells\_collected}_{i\_\max}}{\text{cells\_sorted\_R1}_{i\_\max}} \times \text{cell\_copies\_before\_first\_sort}$$
  其中 $i\_\max$ 为本轮收集细胞数最多的最强结合者，$\text{cell\_copies\_before\_first\_sort} = 2^{\text{首轮分选前细胞分裂次数}}$。任何收集细胞数低于该下限的设计直接剔除，极大压低了假阳性率（代价是会误杀少数转化效率极低的真阳性）。

##### (3) SSM 统计验证双指标：Shannon 熵分与 Rosetta 折叠-结合耦合模型
1. **区域 Shannon 熵差值评分（Methods Eq. 4）**：在接近亲本 $SC_{50}$ 十分之一浓度的分选池中，计算每个位点的氨基酸频率 Shannon 熵，并求界面核心区（`interface_core`）、单体核心区（`monomer_core`）与单体暴露表面（`monomer_surface`）的平均熵：
   $$\text{Intermediate\_entropy\_score} = S_{\text{monomer\_core}} + S_{\text{interface\_core}} - S_{\text{monomer\_surface}}$$
   随后通过 100 次随机打乱所有单点突变计数构建保噪随机诱饵集（decoy datasets），利用正态分布 CDF 计算统计显著性 $P$ 值（`Extended Data Fig. 5` 验证阈值 $P < 0.005$）。
2. **Rosetta 突变效应预测耦合方程（Methods Eq. 5–7）**：
   突变不仅直接改变界面结合能，还会改变单体的折叠自由能 $\Delta G_{\text{fold}}$，从而降低溶液中处于正确折叠态的蛋白比例 $P(\text{fold monomer})$（只有折叠好的蛋白才能结合）：
   $$P(\text{fold monomer}) = \frac{1}{1 + \exp\left(\frac{\Delta G_{\text{fold}} + \Delta\Delta G_{\text{mutant\_effect}}}{kT}\right)} \quad (\text{注：原文公式 5 排印略去了 } 1/(1+\exp(\cdot)) \text{ 分母结构，此处按热力学二态模型还原}[背景补充])$$
   $$\Delta ddG_{\text{monomer\_effect}} = kT \ln\left(\frac{P_{\text{native}}(\text{fold monomer})}{P_{\text{mutant}}(\text{fold monomer})}\right)$$
   $$\Delta ddG_{\text{Rosetta}} = \Delta ddG_{\text{monomer\_effect}} + \Delta ddG_{\text{interface\_effect}} + \Delta ddG_{\text{target\_effect}}$$
   其中 $T = 300\text{ K}$，亲本 $\Delta G_{\text{fold}}$ 通过所有非界面突变最小二乘拟合得到（允许 RMSE 容差 $0.25\text{ kcal/mol}$，置信区间宽约 $3\text{ kcal/mol}$）。

---

## 3. 全文图表索引与逐图逐 Panel 深度解剖

### 3.1 全文核心图表总索引

| 图表编号 | 英文原标题摘要 | 核心科学结论 / 关键数据 | 本笔记嵌入状态 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | Overview of the *de novo* protein binder design pipeline | 两阶段（全局搜索 + 聚焦重采样）8 步流程图；在 13 个位点等 CPU 时间对比中，Resampling 占据 Top 1% `ddG` 和 `CMS` 的绝大部分份额 | ✅ 已精裁嵌入 |
| **Fig. 2** | *De novo* design and characterization of miniprotein binders | 展示 H3、PDGFR、IR、IGF1R、TIE2、CD3δ、TGFβ、VirB8 共 8 个靶点的目标区域、SSM Shannon 熵足迹模型与 CD 热变性光谱 | ✅ 已精裁嵌入 |
| **Table 1** | Physicochemical properties of the optimized *de novo* miniprotein binders | 汇总 13 个靶向位点优化后结合剂的 BLI 亲和力 $K_D$（$0.31 - 860\text{ nM}$）与热熔解温度 $T_m$（9/13 $>95^\circ\text{C}$） | ✅ 已完整制表 |
| **Fig. 3** | *De novo* design and inhibition of native signalling pathways | TrkA、FGFR2、EGFRn/c、IL-7Rα 靶点设计、SSM 足迹、细胞信号通路抑制曲线（$IC_{50}: 13.3 - 95.3\text{ nM}$）与 CD 光谱 | ✅ 已精裁嵌入 |
| **Fig. 4** | Designed binders have high target specificity | 10 个微型结合蛋白 × 10 个靶点的 BLI 交叉反应热图（近乎零脱靶）与 APBS 表面静电势多样性图谱 | ✅ 已精裁嵌入 |
| **Fig. 5** | High-resolution structures closely match computational design models | 5 个新靶点 X-ray 共晶（H3、TrkA、FGFR4/2、IL-7Rα、VirB8，全长 $C_\alpha\text{ RMSD}: 1.33 - 2.54\text{ \AA}$）+ 2 个 SARS-CoV-2 Cryo-EM（LCB1/LCB3） | ✅ 已精裁嵌入 |
| **ED Fig. 1** | Detailed flow chart of the *de novo* miniprotein binder design pipeline | 24 步全链路细粒度流程图（浅绿=计算设计 12 步，浅蓝=湿实验验证与迭代优化 12 步） | ✅ 已精裁嵌入 |
| **ED Fig. 2** | Analysis of the critical steps of the *de novo* binder design pipeline | 消融实验：PatchDock+RIFdock vs Hierarchical、Predictor 加速收益、序列谱约束改善折叠、界面加权提升结合能 | 正文已详述 |
| **ED Fig. 3** | Comparison of native binding partners and computational design models | 展示设计结合剂与天然配体截然不同的侧链接触与结合朝向 | 正文已详述 |
| **ED Fig. 4** | Biolayer interferometry (BLI) characterization of optimized designs | 全部优化结合剂的原始 BLI 结合-解离拟合曲线（高浓度存在界面疏水残基自缔合） | 正文已详述 |
| **ED Fig. 5–6** | SSM sequence entropy & computational analysis of SSM results | 验证结合剂核心/界面熵显著低于表面；Rosetta 突变预测相关性；有益突变显著富集向 Tyr (Y) 的替换 | 正文已详述 |
| **ED Fig. 7–11** | Competition assays, cell assays, HA stem analysis & unbound structures | 天然配体竞争结合实验、TrkA/FGFR2/EGFR Western Blot 与细胞毒性验证、H1/H3 茎部差异及 N38D 突变体亲和力、FGFR2_mb/IL-7Rα_mb 单体晶体 | 正文已详述 |
| **ED Fig. 12** | Analysis of the determinants of the success rate | 骨架 Motif $C_\alpha\text{ RMSD}$ 需 $<0.5\text{ \AA}$ 才具显著结合率；靶点疏水性（$\Delta\text{sap\_score}$）与原始命中率呈强正相关 | ✅ 已精裁嵌入 |
| **ED Fig. 13** | Power of computational metrics to predict binders | 8 项物理指标预测 $SC_{50} < 4\,\mu\text{M}$ 的 ROC 曲线与 AUC（全局 `Hydrophobic CMS` 0.76 最高，单靶点中位 `Contact MS` 0.61 最高） | ✅ 已精裁嵌入 |
| **ED Table 1** | Number of binders against the 12 targets as estimated from FACS sorting | 全部 13 行靶点的测试总数（15k–100k）、$SC_{50} < 4\,\mu\text{M}$ 及 $<400\text{ nM}$ 命中数与真实原始命中率 | ✅ 已完整制表 |
| **ED Table 2** | Crystallographic data collection and refinement statistics | 7 套 X-ray 晶体学（5 复合物 + 2 单体）完整衍射空间群、分辨率（$1.50 - 3.01\text{ \AA}$）、$R_{\text{work}}/R_{\text{free}}$ 与 PDB ID | ✅ 已完整制表 |

---

### 3.2 Fig. 1 & Extended Data Fig. 1：两阶段算法架构与采样效率基准

![Fig. 1 两阶段从头结合剂设计流程与采样效率对比](../attachments/Zotero/cao2022Design/fig1_pipeline_and_efficiency.webp)

- **Panel a（两阶段 8 步计算框架）**：
  - **外环（Global search，步骤 1–3）**：选定靶点表面黄色目标区 → ① **RifGen** 生成数十亿游离侧链 `rifres` 构成交互场 → ② 将 5 种拓扑的微型蛋白骨架库送入 **RifDock** 进行刚体对接 → ③ **Interface sequence design**（含 Predictor 预筛与改进版 FastDesign）最大化界面相互作用。
  - **内环（Focused search，步骤 4–7）**：④ **Interface motif extraction** 提取全局设计中的高能界面二级结构片段 → ⑤ **Motif clustering and selection** 聚类选出粉/橙/青/绿示意的特权 Motif（Privileged motifs） → ⑥ **Motif grafting** 将骨架库重新叠合移植到特权 Motif 上 → ⑦ 放开主链柔性进行二次界面序列优化 → ⑧ **Model selection** 综合物理指标筛选送入湿实验。
- **Panel b（等 CPU 时间采样效率对比）**：
  - 在 13 个靶向位点上，将 **PatchDock（红）**、**RifDock（绿，以 PatchDock 为种子）** 和 **Resampling（橙，全局+聚焦重采样）** 三种流程消耗相同 CPU 时间的轨迹合并，统计 `Rosetta ddG`（左）和 `Contact molecular surface`（右）排名前 **1%** 的设计来源占比。
  - **硬核结论**：在全部 13 个靶点中，**Resampling（橙色）平均贡献了近 60% 的 Top 1% `ddG` 设计和超过 65% 的 Top 1% `CMS` 设计**；RifDock（绿色）次之（约 25%–35%）；纯 PatchDock（红色）占比垫底（不足 10%）。在 TrkA、IR、TGFβ、IL-7Rα 等靶点上，Resampling 在 `CMS` 指标上的统治力甚至超过 75%–85%。

![Extended Data Fig. 1 24步端到端计算与实验全流程图](../attachments/Zotero/cao2022Design/ed_fig1_detailed_flowchart.webp)

- **Extended Data Fig. 1（24 步完整工程蓝图）**：将整项研究划分为清晰的 **12 步绿色计算模块**（Target Selection → RifGen → PatchDock → RifDock → Predictor → Interface Design → Motif Extraction → Motif Clustering → Model Grafting → Predictor → Interface Design → Model Selection）与 **12 步蓝色湿实验闭环**（Oligo Array Synthesis → YSD Screening → NGS → 快速 *E. coli* 表达验证 → SSM Library → YSD+NGS → Combo Library → YSD+Sanger → 深度生物物理表征 → 结构解析 → 功能验证 → 反馈至 Protocol Optimization）。

---

### 3.3 Fig. 2 & Fig. 3：12 大全新靶点（13 位点）的结合剂设计、SSM 足迹、热稳定性与细胞信号拮抗

![Fig. 2 八大靶点设计模型、SSM Shannon熵足迹与CD热稳定性](../attachments/Zotero/cao2022Design/fig2_targets_ssm_cd.webp)

- **Fig. 2 逐 Panel 解剖（涵盖 8 个靶点：H3、PDGFR、IR、IGF1R、TIE2、CD3δ、TGFβ、VirB8）**：
  - **Panel a & d（靶点表面与天然配体对照）**：灰色表面为靶点蛋白，淡黄/淡绿色标出人工选定的靶向表位，绿色/粉色卡通为已知天然配体（如 H3 的中和抗体 FI6v3、PDGFR 的 PDGF、IR/IGF1R 的 $\alpha\text{CT}$ 与 Insulin、TIE2 的 Angiopoietin-2、CD3δ 的 CD3ε、TGFβ 的 TGFβR1/R2）。值得注意的是，**CD3δ 与 VirB8 的目标表位完全没有任何已知天然结合蛋白**，属于真正意义上的“无先验表位从头设计”。
  - **Panel b & e（SSM 位点 Shannon 熵足迹图）**：结合剂卡通按 SSM 实测 Shannon 熵着色——**深蓝 = 低熵（高度保守，不可突变）**，**深红 = 高熵（高度耐受，任意突变不影响结合）**。清晰可见，所有 8 个结合剂的**内部疏水核心与面向靶点黄色表位的界面残基均呈现大片深蓝色**，而背向溶剂的顶层螺旋表面则是一片红色，从序列-功能层面直接印证了结合剂以设计的拓扑与界面朝向结合靶点。在 H3 靶点中还能清晰看到位于界面边缘的 **N38 糖链（青色棒状）**。
  - **Panel c & f（圆二色谱 CD 与热变性曲线）**：绿线为 $25^\circ\text{C}$，红线为 $95^\circ\text{C}$，蓝线为 $95^\circ\text{C}$ 降温回 $25^\circ\text{C}$ 复性曲线；插图为 222 nm 椭圆度随温度的熔解曲线。所有设计均呈现典型的 $\alpha$-螺旋双负峰（208 nm 与 222 nm），且绝大部分在 $95^\circ\text{C}$ 高温下仍保持大部分二级结构（$T_m > 95^\circ\text{C}$），降温后几乎完全可逆复性。

![Fig. 3 受体酪氨酸激酶与细胞因子受体信号通路抑制](../attachments/Zotero/cao2022Design/fig3_signaling_inhibition.webp)

- **Fig. 3 逐 Panel 解剖（涵盖 4 个重要信号受体 / 5 个靶向位点：TrkA、FGFR2、EGFRn、EGFRc、IL-7Rα）**：
  - **Panel a & b（靶点表位与 SSM 熵足迹）**：针对 **EGFR** 同时设计了两个独立表位——Domain I（N端侧，`EGFRn_mb`，黄色）和 Domain III（C端侧，`EGFRc_mb`，绿色），分别对应天然配体 TGFα/EGF 的结合区；对 **TrkA**（NGF 结合区邻近）和 **FGFR2**（FGF 结合区邻近）以及 **IL-7Rα**（IL-7 结合区）均设计了单价微型拮抗剂。
  - **Panel c（细胞水平信号通路强效拮抗与 BLI 验证）**：由于单体微型结合蛋白无法诱导受体二聚化（RTK 激活需要二聚化，IL-7Rα 需要招募 $\gamma_c$ 亚基），它们天然充当**高选择性受体拮抗剂（antagonists）**：
    - **TrkA_mb**：在 TF-1 细胞中竞争 $8.0\text{ ng/mL}$ 人 $\beta$-NGF，强效抑制 48 h 细胞增殖，**$IC_{50} = 16.3\text{ nM}$**（且在 `Extended Data Fig. 8b` 中证实无细胞毒性）。
    - **FGFR2_mb**：在 HUVEC 细胞中抑制 $0.75\text{ nM}$ $\beta$-FGF 诱导的 pERK 磷酸化，**$IC_{50} = 31.1\text{ nM}$**（且不影响 EGF 诱导的 pERK，无跨受体串扰，`Extended Data Fig. 9a`）。
    - **EGFRn_mb**：在 HUVEC 细胞中抑制 $1\text{ nM}$ EGF 诱导的 pERK 信号，**$IC_{50} = 95.3\text{ nM}$**（同步抑制 pAKT 且不影响 $\beta$-FGF 信号，`Extended Data Fig. 9b,g`）。
    - **EGFRc_mb**：BLI 实测结合亲和力 **$K_D = 6.8 \pm 0.4\text{ nM}$**（注：Table 1 报告为 $6.8 \pm 0.3\text{ nM}$）。
    - **IL-7Rα_mb**：在 HEK293T 细胞中强效阻断 $50\text{ pM}$ IL-7 诱导的 STAT5 荧光素酶信号，**$IC_{50} = 13.3\text{ nM}$**。
  - **Panel d（CD 光谱与热稳定性）**：TrkA_mb、EGFRn_mb、IL-7Rα_mb 均实现 $T_m > 95^\circ\text{C}$；FGFR2_mb ($T_m = 71.1^\circ\text{C}$) 与 EGFRc_mb ($T_m = 71.2^\circ\text{C}$) 降温后同样完美复性。

---

### 3.4 Fig. 4：高靶点特异性与微型螺旋束的界面表面多样性

![Fig. 4 结合剂交叉反应热图与界面静电势多样性](../attachments/Zotero/cao2022Design/fig4_target_specificity.webp)

- **Panel a（$10 \times 10$ 正交 BLI 交叉反应热图）**：
  - 将 10 种生物素化靶点（H3、H1、TrkA、FGFR2、EGFR、PDGFR、IL-7Rα、TGFβ、VirB8、SARS-CoV-2 RBD）固定在链霉亲和素传感器上，分别置于 $100\text{ nM}$ 的 10 种微型结合蛋白溶液中监测 5 分钟结合与 10 分钟解离。
  - **关键发现**：对角线呈现极强特异性信号，非对角线几乎全白（零交叉反应）。仅有的两个合理交叉是设计预期内的：（1）`H3_mb` 同时结合 Group 2 的 H3 和 Group 1 的 H1（因两者茎部保守表位同源，实现了此前设计方法未能攻克的跨 Group 1/2 广谱识别！）；（2）`EGFRn_mb` 与 `EGFRc_mb` 均结合 EGFR 靶点。
- **Panel b（APBS 表面形状与静电势图谱）**：
  - 尽管这些结合剂大多是不足 65 aa 的简单三螺旋束，但它们的结合界面在**三维凹凸轮廓**和**表面静电势分布（红=-5.0 负电，蓝=+5.0 正电，注：原文 Fig. 4b 图注文字写“red positive, blue negative”，但图示色条显示红为 -5.0、蓝为 +5.0，即标准的红负蓝正）**上千差万别。这证明“定制化骨架 + 定制化侧链界面”足以在极小体积内编码极高的分子识别特异性。

---

### 3.5 Fig. 5：5 个全新 X-ray 共晶 + 2 个 Cryo-EM 高分辨率结构验证

![Fig. 5 五个X-ray共晶与两个Cryo-EM结构与设计模型叠合](../attachments/Zotero/cao2022Design/fig5_crystal_cryoem_structures.webp)

- **原子级精度验证（银色 = 计算设计模型，彩色 = 实验解析结构）**：
  - **Panel a（H3_mb – HK68/H3 HA，X-ray 2.75 Å，PDB: 7RDH）**：以 HA 为参考对齐，结合剂全长 $C_\alpha\text{ RMSD} = 1.91\text{ \AA}$，界面核心埋藏侧链重原子 $\text{RMSD} = 0.71\text{ \AA}$。最精彩的细节是图中品红色标出的 **Asn38 寡糖链（N38 glycan）**——为了容纳 H3_mb 结合，该糖链相对于未结合态 HK68/H3 发生了明显的构象重排（与中和抗体 FI6v3 结合时的现象一致），这也解释了为何去除该糖基化位点的 N38D 突变体亲和力提升了 11 倍（从 $320\text{ nM}$ 跃升至 $28\text{ nM}$）。
  - **Panel b（TrkA_mb – TrkA ECD，X-ray 1.85 Å，PDB: 7N3T）**：以 TrkA 对齐，全长 $C_\alpha\text{ RMSD} = 2.41\text{ \AA}$，但直接参与结合的**两条界面螺旋 $C_\alpha\text{ RMSD}$ 仅为 $1.20\text{ \AA}$**，界面埋藏侧链重原子 $\text{RMSD} = 1.10\text{ \AA}$。放大图清晰展示了界面中央的氢键网络与芳香族堆积几乎分毫不差。
  - **Panel c（FGFR2_mb – FGFR4 D3，X-ray 2.99 Å，PDB: 7N1J；单体 3.01 Å，PDB: 7N1K）**：注：共晶使用的是同源性极高的 FGFR4 第三免疫球蛋白样结构域（FGFR4D3）。单体 $C_\alpha\text{ RMSD}$ 仅 **$0.58\text{ \AA}$**，全复合物 $C_\alpha\text{ RMSD} = 1.33\text{ \AA}$，界面埋藏侧链重原子 $\text{RMSD} = 1.29\text{ \AA}$。
  - **Panel d（IL-7Rα_mb – IL-7Rα，X-ray 2.14 Å，PDB: 7OPB；单体 1.50 Å，PDB: 7S5B）**：单体 $C_\alpha\text{ RMSD}$ 仅 **$0.63\text{ \AA}$**（两界面螺旋单独叠合更低至 $0.43\text{ \AA}$），以 IL-7Rα 对齐的复合物全长 $C_\alpha\text{ RMSD} = 2.2\text{ \AA}$，界面埋藏侧链重原子 $\text{RMSD} = 1.63\text{ \AA}$。虽同用双螺旋结合，但其结合朝向与天然 IL-7 完全不同。
  - **Panel e（VirB8_mb – VirB8，X-ray 3.00 Å，PDB: 7SH3）**：首次在无任何天然结合伴侣的细菌 IV 型分泌系统靶点表面实现原子精度结构验证！以 VirB8 对齐，全长 $C_\alpha\text{ RMSD} = 2.54\text{ \AA}$，界面埋藏侧链重原子 $\text{RMSD} = 1.52\text{ \AA}$。
  - **Panel f（SARS-CoV-2 RBD – LCB1 / LCB3，Cryo-EM，引自前作 Cao et al. *Science* 2020）**：LCB1 全长 $C_\alpha\text{ RMSD} = 1.27\text{ \AA}$，LCB3 为 $1.9\text{ \AA}$，细胞中和 $IC_{50}$ 低至 $0.15\text{ ng/mL}$。
- **核心启示**：5 个新复合物的界面核心侧链重原子 RMSD 均在 $0.71 - 1.63\text{ \AA}$ 之间（接近蛋白内部核心侧链的平均 RMSD $0.90\text{ \AA}$）。这证明：**SSM 亲和力成熟引入的少量突变只是微调界面热力学，结合蛋白的单体折叠和宏观结合模式完全由最初的计算设计决定！**

---

### 3.6 Extended Data Fig. 12 & 13：81 万条大数据揭示“设计成败的物理铁律”

![Extended Data Fig. 12 设计成功率与主链精度及靶点疏水性的关系](../attachments/Zotero/cao2022Design/ed_fig12_success_determinants.webp)

- **Panel a（主链设计精度对结合率的悬崖式影响）**：
  - 作者从 11 个经 SSM 验证的 IL-7Rα 有效结合剂中提取“双螺旋 + 连接环”界面 Motif，将整个骨架库叠合上去并移植关键结合残基，统计结合成功率（$SC_{50} < 3\,\mu\text{M}$）随 Motif 叠合 $C_\alpha\text{ RMSD}$ 的变化。
  - **震撼结论**：当叠合 $C_\alpha\text{ RMSD} \approx 0.2\text{ \AA}$ 时，成功率高达 **50%**（3/6）；当偏差扩大到 **$0.5\text{ \AA}$** 时，成功率断崖式跌至 **~12%–15%**；当偏差超过 **$1.0\text{ \AA}$** 时，成功率几乎归零（$<2\%$）！这量化揭示了从头结合剂设计为何如此挑剔——**单体骨架的亚埃级（$<0.5\text{ \AA}$）主链准确度是侧链精准呈递的生死线**。
- **Panel b（靶点疏水性 $\Delta\text{sap\_score}$ 决定基准命中率）**：
  - 横轴为靶点被覆盖区域的疏水性（SAP, Spatial Aggregation Propensity 分数变化 $\Delta\text{sap\_score}$），纵轴（对数坐标）为实测原始命中率（$SC_{50} < 4\,\mu\text{M}$）。
  - **强正相关规律**：高疏水靶点如 **FGFR2**（$\Delta\text{sap} \approx 23.5$，命中率 $1.00\%$）、**TGFβ**（$\approx 26$，$0.67\%$）、**VirB8**（$\approx 23$，$0.48\%$）、**InsulinR**（$\approx 28$，$0.43\%$）、**PDGFR**（$\approx 29$，$0.28\%$）命中率普遍在 $0.3\% - 1.0\%$；而偏极性、低疏水靶点如 **Tie2**（$\approx 13$，$0.005\%$）和 **CD3δ**（$\approx 13.5$，$0.0017\%$）命中率暴跌两个数量级！作者坦诚：**本文成功的所有位点至少包含 4 个疏水残基，高度极性靶点表面仍是物理力场尚未攻克的堡垒**。

![Extended Data Fig. 13 各项物理计算指标预测结合成功率的ROC AUC](../attachments/Zotero/cao2022Design/ed_fig13_metrics_auc.webp)

- **Extended Data Fig. 13（8 项物理指标预测 $SC_{50} < 4\,\mu\text{M}$ 的 ROC AUC 大比拼）**：
  - 黑线为全部靶点汇总的 ROC 曲线，彩色线为各个靶点内部的独立 ROC 曲线（左上角上方数字为汇总 AUC，下方为各靶点中位 AUC）：
    1. **Hydrophobic Contact MS（疏水接触分子表面）**：汇总 AUC = **0.76**，单靶点中位 AUC = **0.58**（跨靶点区分度冠军，受靶点疏水性主导）。
    2. **Delta Target SAP（靶点疏水掩埋）**：汇总 AUC = **0.75**，单靶点中位 AUC = **0.57**。
    3. **(-) Rosetta ddG（结合自由能）**：汇总 AUC = **0.69**，单靶点中位 AUC = **0.58**。
    4. **Contact MS（全界面接触分子表面）**：汇总 AUC = **0.62**，单靶点中位 AUC = **0.61**（**单靶点内排序能力第一名**！）。
    5. **Shape Complementarity (SC)**：汇总 AUC = **0.61**，单靶点中位 AUC = **0.56**。
    6. **Delta Binder SAP**：汇总 AUC = **0.60**，单靶点中位 AUC = **0.55**。
    7. **Delta SASA**：汇总 AUC = **0.57**，单靶点中位 AUC = **0.54**（明显落后于 Contact MS，用大数据实锤了新指标 CMS 的优越性）。
    8. **(-) SecStructure SC**：汇总 AUC = **0.51**，单靶点中位 AUC = **0.42**（几乎无预测力）。

---

## 4. 全景数据汇总表（13 个靶点 / 14 个位点 + 7 套晶体学参数）

> [!info] 靶点清单严谨核对
> 本文共报道了 **12 个全新天然蛋白靶点**（涵盖 13 个位点，其中 EGFR 靶向 Domain I 与 Domain III 两个位点）以及团队此前已先行发表于 *Science* 2020 的 **SARS-CoV-2 Spike RBD**，合计 **13 种蛋白、14 个靶向位点**。**注意：本文不包含 PD-L1 靶点。**

### 4.1 全部 13 个靶点的高通量 YSD 筛选通量、真实原始命中率与优化后生物物理参数

（数据整合自正文 **Table 1** 与 **Extended Data Table 1**）

| 靶点名称 (Target) | 靶点类别与输入 PDB | YSD 测试总数 (Total Designs) | 原始命中数 ($SC_{50} < 4\,\mu\text{M}$) | 原始命中率 ($<4\,\mu\text{M}$) | 强原始命中数 ($SC_{50} < 400\text{ nM}$) | 优化后 BLI $K_D$ (nM) | 优化后热稳定性 $T_m$ ($^\circ\text{C}$) | 功能/竞争/结构验证亮点 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **FGFR2** | 人 RTK (`1EV2` / `1DJS`) | 60,000 | 604 | **1.00%** | 196 (0.33%) | $243 \pm 59.0$ | $71.1$ | HUVEC 抑 pERK ($IC_{50}=31.1\text{ nM}$)；单体+FGFR4D3 共晶 |
| **TGF-β** | 人免疫信号分子 (`3KFD`) | 15,000 | 100 | **0.67%** | 12 (0.08%) | $113 \pm 4.4$ | $>95.0$ | 靶向 TGFβR1/R2 结合区；SSM 足迹验证 |
| **VirB8** | 病原体 IV 型分泌系统 (`4O3V`) | 15,000 | 72 | **0.48%** | 10 (0.07%) | **$0.51 \pm 0.005$** | $66.2$ | 无已知天然结合伴侣；X-ray 共晶 (`7SH3`) |
| **InsulinR (IR)** | 人 RTK (`4ZXB` / `4OGA`) | 60,000 | 259 | **0.43%** | 2 (0.00%) | $210 \pm 39$ | $65.0$ | 胰岛素竞争结合验证（AR2G 传感器测 BLI） |
| **IGF1R** | 人 RTK (`5U8R`) | 15,000 | 45 | **0.30%** | 1 (0.01%) | $860 \pm 270$ | $>95.0$ | IGF1 竞争结合验证（MBP 标签增敏 BLI） |
| **PDGFR** | 人 RTK (`3MJG`) | 100,000 | 284 | **0.28%** | 0 (0.00%) | $82 \pm 25$ | $>95.0$ | PDGF-BB 竞争结合验证 |
| **IL-7Rα** | 人细胞因子受体 (`3DI3`) | 15,000 | 22 | **0.14%** | 7 (0.05%) | **$0.31 \pm 0.004$** | $>95.0$ | 抑 STAT5 ($IC_{50}=13.3\text{ nM}$)；单体+共晶 (`7S5B`/`7OPB`) |
| **H3 HA** | 流感 Group 2 茎部 (`4FNK` / `3ZTJ`) | 60,000 | 50 | **0.08%** | 21\* (0.04%) | $320 \pm 24.0$ (N38D: $28$) | $>95.0$ | 跨组结合 H1/H3；FI6v3 竞争；X-ray 共晶 (`7RDH`) |
| **TrkA** | 人 RTK (`1WWW` / `2IFG`) | 15,000 | 10 | **0.07%** | 3 (0.02%) | **$1.4 \pm 0.02$** | $>95.0$ | 抑 TF-1 增殖 ($IC_{50}=16.3\text{ nM}$)；X-ray 共晶 (`7N3T`) |
| **SARS-CoV-2 RBD** | 新冠刺突蛋白 RBD (前作) | 100,000 | 18 | **0.02%** | 9 (0.01%) | 皮摩尔级 (前作) | 原文未报告 | 细胞中和 $IC_{50}=0.15\text{ ng/mL}$；LCB1/3 Cryo-EM |
| **EGFR (n/c 两位点)** | 人 RTK (`1MOX` / `4UV7`) | 100,000 | 15 | **0.01%** | 12 (0.01%) | n: **$1.2 \pm 0.01$**<br/>c: **$6.8 \pm 0.3$** | n: $>95.0$<br/>c: $71.2$ | EGFRn_mb 抑 HUVEC pERK ($IC_{50}=95.3\text{ nM}$) |
| **Tie2** | 人 RTK (`2GY7`) | 100,000 | 5 | **0.01%** | 0 (0.00%) | $584 \pm 35$ | $>95.0$ | ANG1-Fc 竞争结合验证（MBP 标签增敏 BLI） |
| **CD3δ** | 人 TCR 亚基 (`1XIW`) | 60,000 | 1 | **0.00%** (0.0017%) | 0 (0.00%) | $612 \pm 30$ | $>95.0$ | 无已知天然结合伴侣；SSM 验证（仅 1 条原始命中！） |

> **表注**：\* H3 的 400 nM 列实际为 $SC_{50} < 800\text{ nM}$（由 200 nM 分选估算，避免收集率超过 20% 饱和上限）。CD3δ 原始命中数由 SSM 分选推算。总设计库（含方法开发迭代库）累计测试近 **810,000 条从头设计**与 **240,000 条单点突变体**。

### 4.2 全部 7 套 X-ray 晶体学与 2 套 Cryo-EM 结构验证参数表

（数据整合自正文第 7–8 页、Methods 与 **Extended Data Table 2**）

| 结构名称 | 解析方法 | PDB ID | 空间群 | 分辨率 (Å) | $R_{\text{work}} / R_{\text{free}}$ | 全长 $C_\alpha$ RMSD (Å) | 界面核心侧链重原子 RMSD (Å) | 关键结构生物学注释 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **HK68/H3 + H3_mb** | X-ray | `7RDH` | $P2$ | $2.75$ | $0.242 / 0.290$ | $1.91$ (对齐 HA) | $0.71$ (4 个核心残基) | 观测到 Asn38 糖链明显重排让位 |
| **TrkA ECD + TrkA_mb** | X-ray | `7N3T` | $P2_1$ | $1.85$ (Methods: $1.84$) | $0.214 / 0.243$ | $2.41$ (界面双螺旋 **$1.20$**) | $1.10$ | 高分辨率重现界面疏水与氢键网络 |
| **Unbound FGFR2_mb** | X-ray | `7N1K` | $P4_322$ | $3.01$ | $0.271 / 0.298$ | **$0.58$** | — | 单体骨架近乎零偏差折叠 |
| **FGFR4 D3 + FGFR2_mb** | X-ray | `7N1J` | $P6_3$ | $2.99$ | $0.209 / 0.233$ | **$1.33$** (全复合物) | $1.29$ (8 个核心残基) | 结合于 $\beta$-折叠弯曲面，与 FGF 接触模式迥异 |
| **Unbound IL-7Rα_mb** | X-ray | `7S5B` | $R3_2$ | $1.50$ | $0.177 / 0.198$ | **$0.63$** (界面双螺旋 $0.43$) | — | 超高分辨率验证单体骨架准确性 |
| **IL-7Rα + IL-7Rα_mb** | X-ray | `7OPB` | $P3_2$ | $2.14$ | $0.194 / 0.211$ | $2.20$ (对齐 IL-7Rα) | $1.63$ (6 个核心残基) | 双螺旋结合朝向与天然 IL-7 完全不同 |
| **VirB8 + VirB8_mb** | X-ray | `7SH3` | $I2_12_12_1$ | $3.00$ | $0.239 / 0.306$ | $2.54$ (对齐 VirB8) | $1.52$ (6 个核心残基) | 分子置换借用 AlphaFold2 预测模型辅助解析 |
| **SARS-CoV-2 RBD + LCB1** | Cryo-EM | 前作 (Cao 2020) | — | 前作报告 | — | **$1.27$** | 原文未报告 | 极强病毒中和活性 ($IC_{50}=0.15\text{ ng/mL}$) |
| **SARS-CoV-2 RBD + LCB3** | Cryo-EM | 前作 (Cao 2020) | — | 前作报告 | — | **$1.90$** | 原文未报告 | 体内动物实验证实强保护力 |

---

## 5. 批判性审视：局限性、失败教训与时代遗产

### 5.1 本文坦承的四大核心瓶颈（物理建模的天花板）
1. **极低的原始计算命中率与算力/成本门槛**：即便经过两阶段聚焦重采样与 Predictor 预筛，原始命中率仍仅在 **$0.0017\%$（CD3δ，6 万中 1）到 $1.00\%$（FGFR2）**之间徘徊。每个靶点需要耗费 **~100,000 CPU 小时**和数万至十万条寡核苷酸芯片合成成本，才能靠“大海捞针”捞出少数初始结合者。
2. **高度依赖湿实验亲和力成熟（SSM + 组合库）**：绝大多数原始计算命中者的亲和力仅在微摩尔级（$400\text{ nM} - 4\,\mu\text{M}$），几乎所有最终达标分子都需要额外进行 SSM 扫描与 5–15 位点的组合突变成熟，且有益突变频繁指向**酪氨酸（Tyr）**——这说明 Rosetta 能量函数对酪氨酸兼具芳香疏水堆积与酚羟基氢键的双重界面优势仍存在系统性低估（`Extended Data Fig. 6b`）。
3. **极性靶点表面的“疏水魔咒”**：如 `Extended Data Fig. 12b` 所示，本文所有成功靶点表面都至少包含 **4 个疏水残基**。对于高度极性、富含带电残基或被致密糖基化屏障覆盖的表面（如野生型 H3 的 Asn38 糖链使亲和力下降 11 倍），基于隐式溶剂与去溶剂化近似的物理力场极易遭遇去溶剂化惩罚误判与氢键网络错配。
4. **高浓度自缔合（Self-association）与表观表达瓶颈**：在 `Extended Data Fig. 4` 的 BLI 测定中，作者坦诚指出：由于结合剂界面富含暴露疏水残基，在高浓度下容易发生结合剂自身的非特异性自缔合，导致高浓度 BLI 曲线拟合变差（不得不仅保留低浓度曲线拟合）。这提示微型蛋白设计在“提高界面疏水性以增加命中率”与“保持良好溶解度/成药性（developability）”之间存在天然张力。

### 5.2 历史遗产：为什么这篇文章是 AI 蛋白质设计时代的“罗塞塔石碑”？`[背景补充]`
- **最大规模的公开阴性/阳性结合剂基准集**：本文公开的 81 万条从头设计序列与 24 万条单点突变体，不仅包含成功的结合剂，更包含海量的“**物理打分极高但湿实验不结合**”的珍贵负样本。
- **直接催生 AlphaFold2 过滤与 RFdiffusion 范式**：短短一年后，同一批作者（Brian Coventry、Nathaniel Bennett、Longxing Cao、David Baker）利用这套数据集证明：**用 AlphaFold2 预测复合物置信度指标 `pAE_interaction` 对物理设计的模型进行二次过滤，能将结合成功率一举提升近 10 倍**（Bennett et al., *Nat. Commun.* 2023）；随后 **RFdiffusion**（Watson et al., *Nature* 2023）更是彻底打破了固定骨架库与刚体 RIFdock 的束缚，实现了从靶点结构直接条件扩散生成高亲和力结合骨架。读懂 Cao et al. 2022，就读懂了现代 AI 蛋白质设计所要解决的全部核心物理命题。

---

## 6. 互动自测题（检验是否真正读透本文）

### 问题 1：RIF 算法的复杂度飞跃
为什么传统的离散热点对接（如 Fleishman 2011）只能探索数千个候选界面，而本文的 RIFdock 能同时考虑近 10 亿个游离侧链相互作用？其核心数据结构是什么，算法复杂度发生了怎样的变化？

> [!success]- 答案与解析
> **核心数据结构**：**6D 空间哈希表（6D Spatial Hash Table）**（编码主链 $N\text{-}C_\alpha\text{-}C$ 桩的 3D 平移坐标 + 3D 旋转朝向）。
> **算法机制**：`RifGen` 先将数十亿个游离侧链对接到靶点表面，再沿侧链逆向生长回推主链坐标并存入 6D 哈希表。在 `RIFdock` 刚体对接阶段，程序无需实时做耗时的侧链重排，只需查询骨架主链坐标落入哪些哈希体素即可直接读取并累加对应 `rifres` 的结合能。
> **复杂度变化**：相对于考虑的侧链-靶点相互作用数量 $N$，复杂度从传统的 $O(N)$ 或 $O(N^2)$ 降至 **$O(1)$ 常数时间**。

### 问题 2：为什么发明 Contact Molecular Surface (CMS) 替代传统 $\Delta\text{SASA}$？
请写出 CMS 的核心衰减公式，并解释为何 $\Delta\text{SASA}$ 在*从头设计*界面中会失效，以及 `Extended Data Fig. 13` 的大数据如何证实 CMS 的优势。

> [!success]- 答案与解析
> **失效原因**：$\Delta\text{SASA}$ 使用半径 $1.4\text{ \AA}$ 的球形水分子探针滚动计算。从头设计的界面往往不够致密，存在大量**直径小于 $1.4\text{ \AA}$ 的微孔与空腔**；水探针滚不进去，导致 $\Delta\text{SASA}$ 把空腔误计为有效埋藏接触，严重高估堆积质量。
> **CMS 衰减公式**：将双方分子表面三角剖分后，每个面元面积 $A_i$ 按到对方最近面元的距离 $d_i$ 做高斯指数衰减并求和：
> $$\text{CMS} = \sum_i A_i \exp(-0.5 \cdot d_i^2)$$
> 界面一旦出现空腔（$d_i$ 增大），有效面积呈指数级衰减。
> **大数据验证（`Extended Data Fig. 13`）**：在全数据集预测 $SC_{50} < 4\,\mu\text{M}$ 的 ROC AUC 中，单靶点内中位 AUC 方面 `Contact MS`（**0.61**）排名全部 8 项指标第一，显著高于 `Delta SASA`（**0.54**）；跨靶点汇总 AUC 方面 `Hydrophobic Contact MS` 高达 **0.76**，远超 `Delta SASA`（0.57）。

### 问题 3：The Predictor 的设计哲学与常见误区
The Predictor 是如何把单构象评估速度从 4 分钟压缩到 ~20 秒的？通过 Predictor 筛选出来的结构，下一步是直接把 Predictor 的序列送去湿实验，还是怎么处理？

> [!success]- 答案与解析
> **提速原理**：剥离 `Rosetta beta_nov16` 中最耗时的能量项（禁用 `fa_elec`、`lk_ball[iso,bridge,bridge_unclp]` 与 `_intra_` 项），仅保留范德华、基础隐式溶剂和主链单体项；同时**只用疏水氨基酸**设计并缩减 rotamer 数量，再结合小样本标定的 Sigmoid **最大似然估计（MLE）**连乘计算通过所有最终过滤器的总概率。
> **关键注意点（防误区）**：Predictor 生成的纯疏水模型**仅用于给构象排序打分，绝不向下传递**！真正送入下一步完整 `Rosetta FastDesign` 的，是排序靠前的**原始未设计刚体对接构象（raw docks）**。

### 问题 4：酵母表面展示（YSD）中的“乘客细胞”假阳性与 SSM 验证逻辑
在十万级酵母库 FACS 筛选中，为什么一个完全不结合靶点的设计有时也能被富集？本文如何从数学上过滤它？拿到富集克隆后，为什么不用等晶体结构就能通过 SSM 判断它是否按设计模型结合？

> [!success]- 答案与解析
> **假阳性根源**：**双转化酵母细胞（Doubly transformed yeast cells）**——极少数酵母同时转入了一个强结合质粒和一个非结合质粒，非结合质粒“搭便车”随强结合细胞一起被 FACS 收集。
> **数学过滤**：基于“同一非结合质粒最多发生一次双转化”的假设，利用本轮收集量最大的强结合者计算出最大可能乘客细胞数 $\text{Max\_possible\_passenger\_cells} = \frac{\text{cells\_collected}_{i\_\max}}{\text{cells\_sorted\_R1}_{i\_\max}} \times 2^{\text{分裂次数}}$，直接丢弃细胞数低于该下限的候选设计。
> **SSM 足迹验证逻辑**：对全长每个位点做 20 种氨基酸饱和突变并计算 Shannon 熵。如果一个设计确实按计算模型折叠并结合，其**单体疏水核心**与**设计界面核心**必然高度保守（低熵），而**非界面暴露表面**必然高度耐受突变（高熵），从而使 $\text{Score} = S_{\text{monomer\_core}} + S_{\text{interface\_core}} - S_{\text{monomer\_surface}}$ 显著小于随机打乱诱饵分布（$P < 0.005$）。

### 问题 5：为什么 H3 HA 茎部比 H1 HA 更难设计，以及实测数据揭示了什么规律？
根据本文正文与 `Extended Data Fig. 10`、`Fig. 5a`，Group 2 流感 H3 HA 茎部相较于 Group 1 H1 HA 有哪三大结构障碍？实验测得 `H3_mb` 对野生型 H3 和 N38D 突变体的 $K_D$ 差异说明了什么？

> [!success]- 答案与解析
> **三大结构障碍**：
> 1. **亲水性更强**：H3 茎部含有更多极性/大极性残基，疏水性远不如 H1；
> 2. **沟槽更浅**：H3 中的 `Trp21` 采取近乎垂直于沟槽表面的构象，使靶向沟槽变得更浅、更不疏水；
> 3. **糖基化空间位阻**：H3 在 `Asn38` 位点存在 N-连接糖基化，糖链直接覆盖在疏水沟槽上方形成物理屏障。
> **实验验证**：`H3_mb` 对野生型 HK68/H3 的 $K_D = 320\text{ nM}$，而对去除该糖基化位点的 **N38D 突变体**亲和力飙升 11 倍至 **$28\text{ nM}$**；X-ray 共晶结构（`7RDH`）直接拍到了 Asn38 糖链为结合剂让位而发生的构象重排，证实糖链的构象熵损失与空间位阻是削弱亲和力的直接物理原因。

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
