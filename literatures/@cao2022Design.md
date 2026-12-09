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
> - **PDF 附件**：[UQNKMT7G.pdf](file:///C:/Users/yang/Zotero/storage/MJMX3RP4/UQNKMT7G.pdf)
> - **核心元数据**：*Nature* 605, 551–560 (2022-05-19) · DOI: `10.1038/s41586-022-04654-9`
> - **晶体结构 PDB**：`7RDH` (`H3_mb–H3 HA`, `2.75 Å`), `7N3T` (`TrkA_mb–TrkA`, `1.85 Å`), `7N1K` (`apo FGFR2_mb`, `3.01 Å`), `7N1J` (`FGFR2_mb–FGFR4`, `2.99 Å`), `7S5B` (`apo IL-7Rα_mb`, `1.50 Å`), `7OPB` (`IL-7Rα_mb–IL-7Rα`, `2.14 Å`), `7SH3` (`VirB8_mb–VirB8`, `3.00 Å`)
> - **代码与数据仓库**：GitHub [rifdock/rifdock](https://github.com/rifdock/rifdock) · IPD 数据包（全 810,000 设计及 240,000 单点突变体 NGS 结果）
> - **主题坐标**：`2. 物理建模奠基时代（1997–2022）`（物理计算蛋白–蛋白界面设计的巅峰集大成之作，[[@bennett2023Improving]]、[[@watson2023Novo]]、[[@pacesa2025Oneshot]] 与 [[@zambaldi2024Novo]] 均以本篇 12 靶标及大数据为直系基线）

---

# 一、核心结论与时代历史地位（TL;DR）

## 一句话核心贡献

**本文彻底终结了“只能依靠天然伴侣蛋白共晶热点（motif grafting）才能设计蛋白质结合物”的历史，首次建立了仅需输入任意靶标三维结构即可从零（de novo）设计高亲和力微型结合蛋白（`< 65 aa`）的通用物理计算管线 `RifGen → PatchDock + RifDock → The Predictor → Focused Motif Resampling`：** 作者对跨越人类信号通路受体与病原体抗原的 **`12` 个天然蛋白、`13` 个全新靶点表面（含 `TrkA`、`FGFR2`、`EGFR` 双位点、`PDGFR`、`IR`、`IGF1R`、`TIE2`、`IL-7Rα`、`CD3δ`、`TGF-β`、`流感 H3 HA`、`立克次体 VirB8`，外加前瞻发表的新冠 `SARS-CoV-2 RBD` 合计 `14` 个位点）** 设计并利用酵母展示/NGS 实验测试了 **`~810,000` 个计算候选设计** 与 **`~240,000` 个饱和点突变体（SSM）**，成功对全部靶标斩获可溶性极高（多数 `T_m > 95 °C`）、彼此几乎零交叉反应、经组合突变优化后亲和力达 **`310 pM–860 nM`** 的微型结合蛋白，解析了 **`7` 套高分辨晶体结构**（5 复合物 + 2 单体）和 **`2` 套冷冻电镜结构（`LCB1/LCB3`）**，并在多条原生细胞信号通路（NGF/TrkA、bFGF/FGFR2、EGF/EGFR、IL-7/IL-7Rα）上实现强效纳摩尔级拮抗抑制。更重要的是，这份近百万量级的真实成败数据集直接催化了后来 [[@bennett2023Improving]]（用 AF2 筛选把命中率拉升近 10 倍）与 [[@pacesa2025Oneshot]] / [[@watson2023Novo]] 时代的诞生。

## 为什么过去“无天然复合物先验”时算不出结合蛋白？

1. **组合爆炸与“无天然坑穴”困境**：绝大多数人类细胞表面受体或病原体包膜蛋白目标表位既没有深度供单残基插栓的“热口袋（hotspot pocket）”，也缺乏可套用的天然伴侣螺旋；界面结合能是由上十亿种极其微弱的范德华、疏水埋藏与氢键接触组合而成的。给定一个刚性天然蛋白骨架，极难撞大运同时满足若干预先挑选好的孤立热点几何。
2. **算法复杂度跨越（`O(N)` / `O(N^2)` $\to$ `O(1)` 空间哈希）**：作者引入核心算法 **`RIF（Rotamer Interaction Field，旋转异构体相互作用场）`**，在全局先由 `RifGen` 枚举数十亿个游离氨基酸侧链对靶标表面形成的有利疏水/氢键姿势，把其主链坐标与靶标结合能预存进 **6 维空间哈希表**。一旦稳定微型支架底座在靶标上停靠，程序只需 `O(1)` 查表加和即可在毫秒级近似估算任意刚体姿势所能搭载的界面能量！

---

# 二、全局广搜与局部聚焦重采样两阶段管线（Fig. 1 & ExtFig 1–2）

![RIFdock 两阶段微型结合蛋白从头设计流程图与采样效率对比](../attachments/Zotero/cao2022Design/Fig1_Miniprotein_Binder_Pipeline.png)

![计算设计与实验高通量酵母筛选优化的完整 28 步详细工作流程图](../attachments/Zotero/cao2022Design/ExtFig1_Detailed_Flowchart.png)

## 图 1 与扩展图 1–2 深度解析（`Fig1` & `ExtFig1`–`ExtFig2`）

1. **五类超稳定微蛋白骨架库基石（`84,690` 设计 $\to$ `34,507` 蛋白酶切耐受稳定体）**：
   - 采用片段组装（`fragment assembly`）、分段拼接及螺旋延伸构造 `50–65 aa` 的三/四螺旋束为主体的 **5 种拓扑微蛋白支架**，刻意放大疏水核心以耐受外表面大面积改造成结合界面；经高通量蛋白酶解稳定性测试（Rocklin 2017 方法）淘汰了近六成潜在易折迭失败骨架，只留下 **`34,507`** 个经过实验证实折叠极稳的骨架入库。
2. **第一阶段——全局广搜（`Global Search`, Fig. 1a Step 1–3 & ExtFig 1）**：
   - **Step 1 (`RifGen`)**：先对靶标表面特定非极性位点生成约 **10 亿个**（nearly 1 billion）去主链游离氨基酸（疏水基团用分支定界搜寻，极性基团围绕供/受体枚举），反推回主链坐标系后存入 6D 哈希表 **`rifres`**；
   - **Step 2 (`PatchDock + RifDock`)**：先用 `PatchDock`（poly-Val 化微蛋白）做低分辨几何形状初匹配作为种子，再用 **`RifDock` 在细网格上做刚体精修**（`ExtFig 2a` 证明与纯层级搜寻相比，PatchDock 播种能让接触核心疏水残基的表面接触面积显著更优且在相同 CPU 时间内在 **`Fig. 1b`** 里压倒单用 PatchDock）；
   - **快速预筛选器 **`The Predictor`**（`ExtFig 2b`, Methods p. 11）**：`RifDock` 每 `1–3 s` 吐一个对接构型，而完整 `Rosetta FastDesign` 需耗时 `> 4 分钟`！为此作者裁剪出速度极快的简化能量函数（仅留 Lennard–Jones、隐式溶剂化与单体内能、仅允许疏水氨基酸、限制旋转异构体库），耗时压至 **`~20 秒`（提速超 10 倍）**，再用逻辑回归极大似然估计预测每个对接体最终通过 `ddG`、接触分子表面与核心疏水接触筛线的联合概率！
   - **Step 3 (`Interface Sequence Design` 物理细节升级, `ExtFig 2c–d`)**：使用结构启发式 **`Fragment-based PSSM`** + **`Upweighter`（`ProteinProteinInterfaceUpweighter`，跨界面能量权重最优调至约 `5` 倍，使 `Rosetta ddG` 与 `Contact MS` 最优兼顾但过度放大至 `10–20` 会损害单体折叠能，`ExtFig 2d`）** + 预先剔除并双体惩罚**埋藏未满足极性原子（buried unsatisfied polar atoms, BUNS）**。
3. **全新物理接触判据 `ContactMolecularSurface` 公式（Methods p. 11–12）**：
   - 传统 $\Delta\text{SASA}$ 沿表面滚动水球探针（`1.4 Å`），极易漏掉界面内那些直径小于水分子的微空腔导致虚高估计结合密实度。作者把两侧分子三角剖分表面之间的最近距离直接高斯衰减加权：
     $$A' = A \times \exp\left(-0.5 \times \text{distance}^2\right)$$
   - 对所有三角形加权面积求和得到 **`Contact Molecular Surface (Contact MS)`**，能敏锐惩罚疏水空洞！
4. **第二阶段——局部聚焦重采样（`Focused Search / Motif Resampling`, Fig. 1a Step 4–7）**：
   - **Step 4–5（`Privileged Motifs` 提取与基于能量的 TMalign 聚类）**：从广搜所得中提取与靶标密切接触的连续二级结构片断（$\alpha$-螺旋/$\beta$-片层/环），在靶标坐标系内免叠合直接用能量排序的 TM-align 聚类，按逐位平均结合能加权挑出约 **`2,000` 个最优特权基序（privileged motifs）**；
   - **Step 6–7（`MotifGraft` 二次嫁接与主链柔性优化）**：把整个微蛋白骨架库重投影嫁接进这 2,000 个特权基序，连同周边序列一并带主链扭转角柔性弛豫重设计。**`Fig. 1b` 橙色柱条展示惊人碾压**：在同等 CPU 算力下，全 `13` 个靶标 `top 1%` 最优 **`Rosetta ddG`**（平均 **`~57%`** 来自重采样，最高在 TGF-β 达 ~80%）与 **`Contact MS`**（平均 **`~66%`** 来自重采样）绝大部分源于 Focused Resampling 阶段！

![扩展图 2：对接播种对比、Predictor 快速预筛、PSSM/ConsensusLoop 优化与 Upweight factor 消融](../attachments/Zotero/cao2022Design/ExtFig2_Critical_Pipeline_Analysis.png)

---

# 三、跨越 12 靶标（14 位点）的大规模实验全景与定量总结（Fig. 2–3 & ExtTable 1–2）

![12 靶标全景结构视图、点突变 Shannon 熵着色界面指纹与圆二色性热稳定性谱](../attachments/Zotero/cao2022Design/Fig2_Binder_Characterization_12Targets.png)

![TrkA、FGFR2、EGFR（Domain I/III）与 IL-7Rα 结合蛋白体外 BLI 亲和力及活细胞原生信号通路拮抗抑制曲线](../attachments/Zotero/cao2022Design/Fig3_Signaling_Inhibition_CryoEM.png)

![扩展图 3：全部天然配体复合物结合模式 vs. 从头设计结合蛋白表面对比](../attachments/Zotero/cao2022Design/ExtFig3_Native_Partners_vs_Designs.png)

![扩展图 4：全部 12 靶标（13 个位点）优化结合蛋白的生物膜层干涉（BLI）定量结合动力学曲线](../attachments/Zotero/cao2022Design/ExtFig4_BLI_Optimized_Binders.png)

## 13 个目标位点全景基准总表（汇总 Table 1、ExtTable 1–2、Fig. 3 与 ExtFig 4）

| 靶标（设计蛋白） | 起始模板 PDB | 靶标类别 | 初始检测设计数 | 初始命中率 `SC50 < 4 μM`（`< 400 nM`） | 组合优化后 `BLI K_d` | 热稳定性 `T_m` | 功能抑制 / 竞争实验与解析结构 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **H3 HA (`H3_mb`)** | `4FNK` (`3ZTJ`) | 流感 Group 2 茎部 | `60,000` | **`50 (0.08%)`** / `21* (0.04%)` (`<800nM`) | **`320 ± 24.0 nM`** (`N38D`: `28 nM`, `H1`: `1.3 μM`) | **`> 95.0 °C`** | `FI6v3` 抗体竞争；共晶 **`7RDH` (`2.75 Å`, `Cα 1.91 Å`)** |
| **TrkA (`TrkA_mb`)** | `1WWW` (`2IFG`) | 人类 RTK | `15,000` | **`10 (0.07%)`** / `3 (0.02%)` | **`1.4 ± 0.02 nM`** | **`> 95.0 °C`** | NGF 竞争；抑增殖 $\text{IC}_{50}=16.3\ \text{nM}$；共晶 **`7N3T` (`1.85 Å`, `Cα 2.41 Å`)** |
| **FGFR2 (`FGFR2_mb`)** | `1EV2` (`1DJS`) | 人类 RTK | `60,000` | **`604 (1.00%)`** / `196 (0.33%)` | **`243 ± 59 pM`** *(ExtFig 4 实测)* | **`71.1 °C`** | 抑 bFGF pERK $\text{IC}_{50}=31.1\ \text{nM}$；单体 **`7N1K` (`3.01 Å`, `0.58 Å`)** + 复合物 **`7N1J` (`2.99 Å`, `1.33 Å`)** |
| **EGFR DI (`EGFRn_mb`)** | `1MOX` | 人类 RTK (N 侧) | `100,000` | **`15 (0.01%)`** / `12 (0.01%)` | **`1.2 ± 0.01 nM`** | **`> 95.0 °C`** | 抑 EGF pERK $\text{IC}_{50}=95.3\ \text{nM}$ / pAKT $\text{IC}_{50}=50.7\ \text{nM}$ |
| **EGFR DIII (`EGFRc_mb`)** | `4UV7` | 人类 RTK (C 侧) | — | （含在 EGFR 筛选体系中） | **`6.8 ± 0.3 nM`** *(Fig 3: `6.8±0.4`)* | **`71.2 °C`** | BLI 高亲和慢解离曲线 |
| **PDGFR (`PDGFR_mb`)** | `3MJG` | 人类 RTK | `100,000` | **`284 (0.28%)`** / `0 (0.00%)` | **`82 ± 25 nM`** | **`> 95.0 °C`** | 酵母展示 PDGF-BB 强烈竞争结合 |
| **InsulinR (`InsulinR_mb`)** | `4ZXB` (`4OGA`) | 人类代谢 RTK | `60,000` | **`259 (0.43%)`** / `2 (0.00%)` | **`210 ± 39 nM`** | **`65.0 °C`** | 酵母展示胰岛素竞争结合 |
| **IGF1R (`IGF1R_mb`)** | `5U8R` | 人类 RTK | `15,000` | **`45 (0.30%)`** / `1 (0.01%)` | **`860 ± 270 nM`** | **`> 95.0 °C`** | 酵母展示 IGF1 竞争结合 |
| **TIE2 (`TIE2_mb`)** | `2GY7` | 人类血管 RTK | `100,000` | **`5 (0.01%)`** / `0 (0.00%)` | **`584 ± 35 nM`** | **`> 95.0 °C`** | 酵母展示 Ang1 竞争结合 |
| **IL-7Rα (`IL-7Rα_mb`)** | `3DI3` | 人类细胞因子受体 | `15,000` | **`22 (0.14%)`** / `7 (0.05%)` | **`312 ± 4.9 pM`** (`0.31 nM`) | **`> 95.0 °C`** | 抑 IL-7 STAT5 $\text{IC}_{50}=13.3\ \text{nM}$；单体 **`7S5B` (`1.50 Å`, `0.63 Å`)** + 共晶 **`7OPB` (`2.14 Å`, `Cα 2.2 Å`)** |
| **CD3δ (`CD3δ_mb`)** | `1XIW` | T 细胞受体亚基 | `60,000` | **`1 (0.00%)`** / `0` *(无已知天然配体)* | **`612 ± 30 nM`** | **`> 95.0 °C`** | 新表位结合验证 + 正交特异性 |
| **TGF-β (`TGFβ_mb`)** | `3KFD` | 免疫/纤维化配体 | `15,000` | **`100 (0.67%)`** / `12 (0.08%)` | **`113 ± 4.4 nM`** | **`> 95.0 °C`** | 原位靶向表面、SSM 熵指纹一致 |
| **VirB8 (`VirB8_mb`)** | `4O3V` | 细菌分泌系统 | `15,000` | **`72 (0.48%)`** / `10 (0.07%)` | **`510 ± 5.6 pM`** (`0.51 nM`) | **`66.2 °C`** | 无天然配体表位；共晶 **`7SH3` (`3.00 Å`, `Cα 2.54 Å`)** |
| **SARS-CoV-2 RBD (`LCB1/3`)** | — | 新冠刺突受体域 | `100,000` | **`18 (0.02%)`** / `9 (0.01%)` | 极高飞摩尔–皮摩尔级 | 高热稳定 | 细胞中和 $\text{IC}_{50}=0.15\ \text{ng/mL}$；冷冻电镜 `1.27 Å`/`1.9 Å` |

*(精准勘误注解：`Table 1` 原文标头统写为 `Kd (nM)`，但对照正文 `p. 555` 所写 `300 pM to 900 nM` 与 `ExtFig 4` 各自原始图注确认，`FGFR2_mb` 实测值为 **`243 ± 59 pM`**、`IL-7Rα_mb` 为 **`312 ± 4.9 pM`**、`VirB8_mb` 为 **`510 ± 5.6 pM`**；而 `Table 1` 中将 `IL-7Rα` 与 `VirB8` 换算为 `0.31 nM` 与 `0.51 nM` 却误将 `FGFR2` 保留了未除以千的 `243 ± 59.0` 数值。精读笔记按 `ExtFig 4` 原谱值校正为 **`243 ± 59 pM`**。)*

---

# 四、高分辨结构验证、正交特异性与细胞功能（Fig. 4–5 & ExtFig 7–11）

![10×10 交叉反应性正交特异热图与各微蛋白界面静电势互补全景](../attachments/Zotero/cao2022Design/Fig4_Target_Specificity_Heatmaps.png)

![七套高分辨结构（5 套 X 射线复合物共晶：H3/TrkA/FGFR4/IL-7Ra/VirB8 及 2 套电镜结构 LCB1/LCB3）的原子级对齐验证](../attachments/Zotero/cao2022Design/Fig5_Crystal_Complex_Structures.png)

![扩展图 7：TrkA、InsulinR、IGF1R、PDGFR 与 Tie2 与各自天然配体的酵母展示流式竞争抑制实验](../attachments/Zotero/cao2022Design/ExtFig7_Competition_Assays.png)

![扩展图 8–9：TrkA_mb 在 pERK/pAKT/细胞增殖/无细胞毒性及 FGFR2_mb/EGFRn_mb Western Blot 特异性信号抑制验证](../attachments/Zotero/cao2022Design/ExtFig8_TrkA_Signaling_Inhibition.png)

![扩展图 9：HUVEC 细胞系内 FGFR2_mb 与 EGFRn_mb 交叉无关干扰的精准通路阻断与定量](../attachments/Zotero/cao2022Design/ExtFig9_In_Vivo_And_Stability.png)

![扩展图 10：甲型流感 H3 糖基化/亲水表位设计、N38D 脱糖基亲和力暴涨 11 倍与 FI6v3 竞争及 H1 广谱结合](../attachments/Zotero/cao2022Design/ExtFig10_Influenza_HA_Binder.png)

![扩展图 11：未结合状态下 FGFR2_mb（7N1K, 0.58 Å）与 IL-7Rα_mb（7S5B, 0.63 Å）单体的高分辨 X 射线晶体结构验证](../attachments/Zotero/cao2022Design/ExtFig11_Monomer_Binder_Structures.png)

## 图 4–5 与扩展图 7–11 深度解析

1. **三螺旋束的极致特异性（Fig. 4）**：尽管绝大多数结合蛋白都采用看似极其相似的简单三螺旋束架构，在 `100 nM` 交叉结合检测热图（**`Fig. 4a`**）中几乎**严丝合缝呈纯净对角线**（仅 EGFR 与 FGFR2_mb/TGFβ 与相邻位点存在极其轻微本底接触）。**`Fig. 4b`** 表面静电势（`-5.0` 至 `+5.0` APBS）与曲面凹凸直观证明：正是表面形状互补与完全不同的界面电荷镶嵌赋予了这些 `60 aa` 微蛋白可媲美抗体的精准分子识别力。
2. **挑战最硬骨骼：覆盖糖基化位点的广谱流感茎部结合体 `H3_mb`（Fig. 5a & ExtFig 10）**：
   - 以往只能结合疏水深沟的 Group 1 流感 HA（如 H1）；Group 2 `H3 HA` 不但茎部显著亲水、关键 `Trp21` 横躺令沟槽极浅，还在 **`Asn38` 上悬垂一条巨大糖链**遮住靶标沟槽！
   - 作者不仅成功拿下 `320 nM` 的野生型 H3 结合体（且能被广谱中和抗体 `FI6v3` 完全竞争、并兼顾结合 Group 1 `H1 HA` $K_d = 1.3\ \mu\text{M}$），晶体结构 **`7RDH`（2.75 Å, Fig. 5a）**更是清晰显示：`H3_mb` 直接像一把楔子把 `Asn38` 糖链推向一旁重新排布、核心界面重原子精确卡合（**`0.71 Å` 界面埋藏重原子 RMSD**）；一旦以 `N38D` 点突变摘掉这条糖链阻碍，亲和力立涨 11 倍达 **`28.0 ± 3.0 nM`**！
3. **原子级结构对齐汇总（Fig. 5 & ExtFig 11）**：
   - 两套未结合单体晶体结构（`ExtFig 11`）：`FGFR2_mb` (**`7N1K`**, $C_\alpha$ RMSD **`0.58 Å`**)、`IL-7Rα_mb` (**`7S5B`**, $C_\alpha$ RMSD **`0.63 Å`**)——单体验证折叠零失真；
   - 五套靶标共晶复合物（`Fig. 5a–e`）：`H3_mb` (**`7RDH`**, 全体 `1.91 Å` / 界面埋藏 `0.71 Å`)、`TrkA_mb` (**`7N3T`**, 全体 `2.41 Å` / 双界面螺旋 `1.20 Å` / 界面重原子 `1.10 Å`)、`FGFR2_mb–FGFR4` (**`7N1J`**, 全体 `1.33 Å` / 界面 `1.29 Å`)、`IL-7Rα_mb` (**`7OPB`**, 全体 `2.2 Å` / 界面 `1.63 Å`)、`VirB8_mb` (**`7SH3`**, 全体 `2.54 Å` / 界面 `1.52 Å`)——全部复合物界面核心侧链均高度准确（平均重原子 RMSD 在 `~0.9–1.6 Å` 之间）！
   - 两套冷冻电镜（`Fig. 5f`）：新冠 RBD 结合体 `LCB1` (`1.27 Å`) 与 `LCB3` (`1.9 Å`)。
4. **细胞功能拮抗零细胞毒性、零旁路串扰（Fig. 3c & ExtFig 8–9）**：
   - **`TrkA_mb`**：竞争阻断 NGF 驱动的 pERK、pAKT 及 TF-1 细胞增殖（$\text{IC}_{50}=16.3\ \text{nM}$），直至 `10,000 nM` (`10 μM`) 处理 24/48 小时也毫无细胞毒性（`ExtFig 8b`）；
   - **`FGFR2_mb` vs. `EGFRn_mb`（`ExtFig 9a–b`）**：在同种 HUVEC 原代内皮细胞中，高浓度 `1,000 nM` 的 `FGFR2_mb` 完全掐灭 bFGF 引发的 `pERK` 却对 `EGF` 通路秋毫无犯；反之 `EGFRn_mb` 强力阻断 EGF 诱导 `pERK`/`pAKT`（$\text{IC}_{50}=95.3 / 50.7\ \text{nM}$）而丝毫不扰动 `bFGF` 信号！

---

# 五、从 81 万设计与 24 万 SSM 中提炼的结合物理统计学（ExtFig 5–6 & 12–13）

![扩展图 5：SSM 位点饱和突变序列 Shannon 熵显示已验证结合体的单体核心与界面核心高度保守而表面高可变](../attachments/Zotero/cao2022Design/ExtFig5_SSM_Sequence_Entropy.png)

![扩展图 6：Rosetta 预测突变 ΔΔG 与实验 SSM 相关性及“突变为酪氨酸 Y”的高频增效规律](../attachments/Zotero/cao2022Design/ExtFig6_Computational_SSM_Analysis.png)

![扩展图 12：界面基序骨架吻合精度 RMSD（<0.5 Å）与靶标疏水性 Δsap_score 决定设计成功率](../attachments/Zotero/cao2022Design/ExtFig12_Success_Rate_Determinants.png)

![扩展图 13：全部 81 万设计实测数据集上八大计算指标的命中率 ROC-AUC 综合回溯评测](../attachments/Zotero/cao2022Design/ExtFig13_Computational_Metrics_Power.png)

## 扩展图 5–6 与 12–13 的深层生物物理洞见（影响深远的“指南针”）

1. **为什么大部分传统指标失灵、唯独“疏水接触”与“靶标 SAP”高居榜首？（`ExtFig 13`）**：
   - 作者用全 `810,000` 个设计的 `SC50 < 4 μM` 实验标签作为真值检验 8 项常规计算指标的 ROC-AUC：
     - 表现最佳的两强指标是：**`Hydrophobic Contact MS`（整体 `AUC = 0.76`，单靶中位 `0.58`）**与 **`Delta Target SAP`（整体 `AUC = 0.75`，单靶中位 `0.57`）**；其次是 **`(-) Rosetta ddG`（`0.69`）**、**`Contact MS`（`0.62`）**、**`Shape Complementarity`（`0.61`）**；
     - 而结构生物学传统最爱用的 **`Delta SASA`（`AUC = 0.57`）** 与 **`(-) SecStructure SC`（`AUC = 0.51`）** 几乎毫无区分力！**物理意义一目了然**：仅靠把一堆空洞面积掩埋起来（大 SASA）完全没用，结合是否成事的硬通货是**精准扑中靶标表面的空间聚集疏水斑块（$\Delta\text{sap\_score}$）并实现无空隙疏水密堆积（Hydrophobic Contact MS）**！
2. **两个决定初始设计成败的硬约束阈值（`ExtFig 12`）**：
   - **`Fig. 12a`（亚埃级骨架预组织刚需）**：在 IL-7Rα 双螺旋基序嫁接消融中，一旦移植基序与骨架的 $C_\alpha\ \text{RMSD}$ 超过 `0.5–0.8 Å`，结合命中率立刻暴跌至近 `0%`；而在 `< 0.2–0.3 Å` 时命中率冲上 **`30%–50%`**！这也精准预言了为何后来必须依靠 `AlphaFold2` 去检验生成骨架折叠保真度（[[@bennett2023Improving]]）！
   - **`Fig. 12b`（靶标疏水性下限门槛）**：全部靶标命中率跨越超过 2 个数量级（`0.00%` CD3δ / `0.01%` TIE2 & EGFR $\to$ `1.00%` FGFR2），强烈正相关于靶标覆盖区的 `Δsap_score`——**全篇设计成功的靶标位点无一例外均至少含有 `4` 个疏水残基**。
3. **24 万 SSM 突变透露的 Rosetta 力场盲区（`ExtFig 5 & ExtFig 6`）**：
   - `ExtFig 5` 证明正确结合体符合“单体核心+界面核心低熵保守，表面高熵容错”的公式 `(4)`（`Intermediate entropy score`）；
   - `ExtFig 6a` 中 Rosetta $\Delta\Delta G$ 与实测 SSM 在界面核心的相关系数仅 Pearson `r = 0.31`（界面边界更低 `0.22`，表明传统力场预测微小极性重排与溶剂熵精度仍有天花板）；
   - **`ExtFig 6b` 最经典发现**：在极少数“一改就飙升亲和力”的增效点突变矩阵里，**向酪氨酸（`Y`, Tyrosine）以及 `W/F` 芳香/极性两亲残基的突变频次鹤立鸡群**！这是因为天然蛋白界面极其偏爱同时能做疏水堆积又自带酚羟基氢键锚定的 `Tyr`——这一洞察后来在 `ProteinMPNN`/`BindCraft`/`RFdiffusion` 界面优化中屡屡得到呼应。

---

# 六、批判性学术评价：优点、局限与跨时代桥梁

## 本文的核心优势（Strengths）

1. **开创“无先验靶标结构直出全新结合体”的工业级通用范式**：首次在 12 个横跨人类癌基因 RTK、免疫细胞因子受体及糖基化病毒表面蛋白的真实硬骨头上系统性跑通，彻底摆脱对天然配体复合物界面的依赖。
2. **算法、指标与结构物理工具的系统性革新**：`RifGen/RifDock` 把 10 亿侧链组合压缩进 `O(1)` 6D 哈希搜索、`The Predictor` 加速 10 倍预筛、`ContactMolecularSurface` 攻克 $\Delta\text{SASA}$ 空腔假阳性，以及 `Focused Resampling` 聚焦搜索架构。
3. **留下蛋白设计界最宝贵的开源“金矿训练集”**：公开发布的全 **`810,000` 个绑定/失败设计** + **`240,000` 个 SSM 点突变体** 构成了后续深度学习界面打分器与生成模型不可或缺的基石基准测试集。

## 方法学局限性与时代痛点（Limitations）

1. **极低的“裸计算一次成功率”（`< 0.01%–1.0%`）与昂贵湿实验迭代依赖**：为了找到强结合体，绝大多数靶标仍须一次合成多达 **`15,000–100,000` 条寡核苷酸芯片库**做高通量酵母筛选（哪怕如此 `CD3δ` 也只筛出 `1` 条），随后还几乎全部需要开展 **SSM 饱和突变库 + 组合文库（`5–15` 个突变混配）二轮进化**才能把 $K_d$ 压进纳摩尔–皮摩尔级！且每个靶标计算成本高达约 **`100,000 CPU 小时`**。
2. **严重受限于“扁平极性表面”盲区**：受 `Rosetta` 力场高脱溶剂化罚分与 `RIF` 非极性聚焦策略制约，所有成功位点都要求靶标表面至少蕴含 **`≥ 4` 个疏水残基**（对缺乏疏水斑块的极性表位、无规卷曲肽段或平滑 $\beta$-折叠边缘极难奏效——直到后来 [[@bennett2023Improving]]、[[@watson2023Novo]] 与 [[@pacesa2025Oneshot]] 借助深度学习共折叠与反向传播才得以攻克）。
3. **高度同质化的三螺旋束支架偏向**：设计底座全部源于固定的 `50–65 aa` 刚性小螺旋束库，骨架不能随靶标表面凹凸自由形变适应（这也正是在次年 `RFdiffusion` 直接联合生成目标贴合骨架后命中率暴涨百倍的核心原因）。

## 从本篇出发的三代结合蛋白技术跃迁对比表

| 世代与代表文献 | 核心机制 | 需要合成测试的克隆规模 | 实验一次命中率 | 高疏水斑块依赖 | 是否需 SSM 二次进化 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **第一代物理高峰：本篇（`cao2022Design`）** | `RIFdock + FastDesign + Focused Motif Resampling` | **`15,000–100,000`** / 靶标（芯片酵母筛） | **`0.00%–1.00%`**（典型 `< 0.1%`） | **极强（需 `≥4` 疏水残基）** | **是（几乎全部需 SSM + 组合库）** |
| **过渡桥梁：[[@bennett2023Improving]]（2023）** | 在本文管线后接 **AlphaFold2 `pae_interaction < 10` 预测过滤** | 仅小批量 `~1,000–5,000` 或少量精筛 | **命中率平均拉高近 `10 倍`** | 仍较依赖 | 明显减少 |
| **第二代生成扩散：[[@watson2023Novo]]（`RFdiffusion`, 2023）** | `SE(3)` 等变扩散现造贴合靶标骨架 + `ProteinMPNN` + AF2 | **仅 `~95` 个克隆**（96 孔板规模！） | **`~10%–35%`（平均提升 ~2 个数量级）** | 可突破微弱极性沟槽 | **直接出 nM/pM，无需二次突变！** |
| **第三代反向传播 / 端到端：[[@zambaldi2024Novo]] / [[@pacesa2025Oneshot]]** | 隐式潜在扩散（AlphaProteo） / AF2 多聚体幻觉直出序列与复合物（BindCraft） | **低至 `~10–96` 个克隆（`One-shot`）** | **平均 `~10%–100%`（BindCraft 平均 `46.3%`）** | 可直接设计糖基化、高极性与核酸酶表面 | **否（`One-shot` 直接纳摩尔/皮摩尔）** |

---

# 七、核心专业术语表与自我检验题库

## 核心专业术语表（Glossary）

- **旋转异构体相互作用场（Rotamer Interaction Field, `RIF` / `RifGen` / `RifDock`）**：先围绕靶标表面枚举数十亿个去主链孤立氨基酸旋转异构体，将其能量与反推主链坐标存进 6 维空间哈希表；停靠骨架时凭借 $O(1)$ 查表直接累加得分，从而将组合搜索复杂度由 $O(N)/O(N^2)$ 降至极速实时。
- **接触分子表面（`ContactMolecularSurface`）**：以 $A' = A \times \exp(-0.5 \times \text{distance}^2)$ 对界面相对三角形面积按间隙距离做指数衰减加权的总面积度量，专门克服传统水球滚探针 $\Delta\text{SASA}$ 忽略微小空洞的虚高缺陷。
- **`SC50`（Sorting Concentration 50）**：高通量酵母表面展示分级流式分选联合深度测序推算出的“半数收集浓度”热力学替代指标，作为近似表观解离常数 $K_d$ 在百万库中批量排名（方法 Eq. `1–3`，需扣除双转化寄生酵母误差）。
- **位点饱和突变扫描（Site Saturation Mutagenesis, `SSM`）**：把设计出来的结合体每一位点逐一遍历突变为其余全部 19 种天然氨基酸，借后续高通量测序绘制 **位置香农熵（Shannon Entropy）**，反向在无晶体结构的情况下以纯序列数据实证蛋白质折叠核心与界面接触面是否符合计算模型（公式 Eq. `4–7`）。
- **蛋白表面空间聚集倾向（Spatial Aggregation Propensity, `Δsap_score`）**：定量衡量蛋白质目标表面非极性残基暴露并聚集成斑块程度的参数；本篇证实靶标侧 `Δsap_score` 越高，设计成功率越高。

## 自我检验与思考题（Active Recall Q&A）

> [!question] Q1：为什么作者把传统计算结合蛋白比作“先找好几个抓握点再尝试连成攀岩路线”，而 `RIF` 思路则是反其道而行之？从算法复杂度上看它省去了什么代价？
> [!success]- 点击查看解析
> 在没有天然热点复合物作为模板的全新表面上，先凭直觉孤立挑选 3–4 个最佳侧链接触位点（热点），哪怕各自单点再强，由于蛋白多肽链主链键长键角的刚性约束，大概率没有任何一条骨架恰好同时把这几个位置串联起来而不与靶标碰撞。`RifGen` 反其道而行之，先把靶标界面**全部可能形成的上十亿个哪怕极其微弱的孤立侧链姿势全部生成出来、反向长出它们对应主链位姿并放进 `6D 空间哈希表`**；当微蛋白支架落到靶标附近时，无需再逐个对侧链进行耗时的组合旋转抽样（原本 $O(N)$ 或 $O(N^2)$ 复杂度），仅靠 **$O(1)$ 哈希查找**就能瞬间统计出当前主链位置一共能顺路激活多少个现成有利相互作用！

> [!question] Q2：同样都在衡量界面“抱得多紧”，为什么本文专门发明 `ContactMolecularSurface` 去取代经典结构生物学指标 $\Delta\text{SASA}$，而且 `ExtFig 13` 实证前者和疏水版明显更准？
> [!success]- 点击查看解析
> 经典 $\Delta\text{SASA}$ 通过在界面两侧分别滚动半径 `1.4 Å` 的模拟水球计算包埋面积差，但人工初步对接出来的界面常常布满许多**直径略小于 `2.8 Å` 水球无法滚进去的缝隙小空腔**——水球进不去就会天真以为那里已经密实贴合了，导致 $\Delta\text{SASA}$ 严重虚高！`ContactMolecularSurface` 放弃滚水球假想，直接用 `A' = A × exp(-0.5 × distance²)` 惩罚哪怕只有几埃距离的微小虚空洞；最终在 81 万实测数据集上，`Hydrophobic Contact MS` 拿下 **AUC `0.76`** 成为全篇最高预测因子，而 `Delta SASA` 只有可怜的 `0.57`。

> [!question] Q3：回顾 `Table 1` 与 `ExtFig 10`，作者是怎样跨过甲型流感 Group 2 `H3 HA` 这座令天然小分子/微蛋白长期折戟的高峰的？从晶体结构 `7RDH` 上又揭示了什么关键细节？
> [!success]- 点击查看解析
> 此前所有计算设计的单域结合物只能命中相对疏水且深邃的 Group 1 HA 茎沟（如 H1）；到了 H3 亚型，不但茎部极性残基大幅增多、`Trp21` 横挡把沟填浅，还有一条位于 `Asn38` 的庞大糖链盖在表面。本文靠海量广搜与聚焦重采样拿到能够从缝隙挤入的 `H3_mb`（野生 H3 $K_d = 320\ \text{nM}$，且兼容 Group 1 H1 $1.3\ \mu\text{M}$、能与中和抗体 `FI6v3` 竞争）；共晶结构 `7RDH`（`2.75 Å`）高清显示，与广谱中和抗体原理类似，`H3_mb` 主动挤压并重排诱导了 `Asn38` 寡糖构象摆移（核心疏水侧链重原子偏差仅 **`0.71 Å`**），实验除去该糖基化位点（`N38D`）后结合力果然直接跃升 11 倍至 **`28 nM`**——定量证实了糖链构象重排带来的熵代价与空间位阻！

> [!question] Q4：在没有解出所有 13 个靶标的晶体结构之前，作者用什么“高通量序列测序物理学”证明哪怕像 `CD3δ` 或 `PDGFR` 这样还没拿到晶体的设计，依然严格按计算机模型姿势精确结合？
> [!success]- 点击查看解析
> 双管齐下：首先对富集后的结合体构建**全序列点突变饱和文库（`SSM`）**并以不同浓度的荧光靶标流式分选+高通量测序，按方法公式 `(4)` 计算位置平均香农熵——结果实证**蛋白单体核心与界面接触核心的突变熵极低（高度保守不允许乱改）而暴露在外的背侧表面熵极高（几乎随意可突）**（`ExtFig 5` 与 `Fig. 2b/e` 蓝红涂色完美契合模型界面位置）；其次对于有已知配体的体系（`TrkA`, `IR`, `IGF1R`, `PDGFR`, `Tie2`, `H1/H3`），通过酵母展示直接加入过量天然配体（NGF/Insulin/IGF1/PDGF/Ang1/FI6v3）做流式竞争闭环测试（`ExtFig 7 & 10c`），彻底锁定表位归属！

> [!question] Q5：站在 2026 年的回顾视角，为什么本文作者自己在文末就预判出了需要后来的 `AF2 过滤` 与 `RFdiffusion/BindCraft`？本文 81 万数据里的哪两条统计规律（`ExtFig 12 & 13`）其实早就剧透了下一步改革方向？
> [!success]- 点击查看解析
> 作者敏锐看出了物理纯算管线的两大核心痛点（分别对应后来两次重大升级）：**第一**，`ExtFig 12a` 揭露只要固定骨架呈现基序的真实折叠有一丁点走样（$C_\alpha\ \text{RMSD} > 0.5\text{ Å}$），命中率直接崩盘——而 Rosetta 单体自身能量无法可靠甄别这种轻微去折叠，于是次年团队自己便提出了 [[@bennett2023Improving]]，直接把 `AlphaFold2` (`pae_interaction` 与 `pLDDT`) 引入充当折叠与界面共验证器，让命中率暴涨近 10 倍；**第二**，`ExtFig 12b` 与 `6b` 揭示传统方法过度死磕平直刚性三螺旋束和纯非极性疏水堆积，难啃强极性界面且几乎全要二轮突变补酪氨酸。后来 **`RFdiffusion`（现造互补柔性骨架）**、**`ProteinMPNN/LigandMPNN`（神经网络自动填入天然极性与芳香网络）** 与 **`BindCraft`（直接经 AF2 梯度直出可溶折叠复合物）** 正是从根部彻底终结了本文里“10 万选几个 + 必做 SSM 进化”的旧世代！

---

## Zotero 原始标注与笔记同步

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
