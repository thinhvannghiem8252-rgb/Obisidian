---
title: Optimization of IS621 recombinase/bridge RNA-directed recombination for precise insertion of large DNA fragments in human cells
tags:
- Literature/GeneEditing
- gene-editing/bridge-rna
- gene-editing/large-dna-insertion
- protein-engineering/recombinase
- rna-engineering/non-coding-rna
- literature/nature-communications
authors:
- Junfan Guo
- Ziguo Song
- Wuke Wang
- Shisheng Huang
- Yu Zhang
- Guanglei Li
- Xingxu Huang
- Xiaolong Wang
- Jianghuai Liu
- Lina Wu
journal: Nature Communications
year: 2026
published: '2026-06-06'
doi: 10.1038/s41467-026-74164-z
status: 精读完成
related: []
collections:
- 基因编辑/1. Bridge RNA 与大片段基因组重组
citekey: guoOptimizationIS621Recombinase2026
zotero-key: MJKTDF29
zotero_uri: zotero://select/library/items/MJKTDF29
---

# Optimization of IS621 recombinase/bridge RNA-directed recombination for precise insertion of large DNA fragments in human cells

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/MJKTDF29)
> - **PDF 附件**：[Guo 等 - 2026 - Optimization of IS621 recombinasebridge RNA-directed recombination for precise insertion of large D.pdf](file:///C:/Users/yang/Zotero/storage/N7NV74WU/Guo%20%E7%AD%89%20-%202026%20-%20Optimization%20of%20IS621%20recombinasebridge%20RNA-directed%20recombination%20for%20precise%20insertion%20of%20large%20D.pdf)
> - **Citekey**：`@guoOptimizationIS621Recombinase2026`

---

> [!abstract] 文献核心摘要
> 本研究针对人类细胞中千碱基级（>1 kb）DNA 片段精准、无痕整合的技术瓶颈，对源自原核 [[IS110家族|IS110 family]] 的 [[IS621重组酶|IS621 recombinase]]（326 aa，含 N 端 DEDD 型 RuvC 样结构域与 C 端保守丝氨酸催化 Tnp 结构域）及其 177 nt [[桥连RNA|bridge RNA (bRNA)]] 进行了系统性理性工程改造。通过计算辅助饱和突变筛选与跨结构域组合，获得三突变增效变体 **enIS621（A119R/H138R/V293Q）**，在荧光报告系统中活性较野生型提升 **51.89 倍**；通过引入 [[Csy4核糖核酸内切酶|Csy4]] 切割位点、[[寨卡病毒抗外切酶RNA|Zika xrRNA]] 5′ 保护假结、TBL 茎区 2 bp 截短及靶向/供体结合环（DBL/TBL）角色互换，构建出四代优化构型 **tebRNA**。组合平台 **enIS621-tebRNA** 在 HEK293T、HCT116、RPE-1、Jurkat 及 Huh-7 等多个人类细胞系中实现非细胞周期依赖、无双链断裂（DSB-free）、无靶位点重复（TSD-free）的精准大片段整合，千碱基级货物整合效率最高达 **27.75%**，10 kb 供体仍保持 **2.53%** 效率，并成功完成 5232 bp **CD19-CAR** 与 5157 bp 人源凝血因子 IX（**F9**）的功能性定点敲入。

> [!info] 文献元数据与工程参数速查表
> - **英文标题**：Optimization of IS621 recombinase/bridge RNA-directed recombination for precise insertion of large DNA fragments in human cells
> - **核心作者**：Junfan Guo、Ziguo Song、Wuke Wang（共同第一作者）；Xiaolong Wang（西北农林科技大学）、Jianghuai Liu（南京大学）、Lina Wu（南京师范大学，共同通讯作者）；合作资深作者 Xingxu Huang（上海科技大学 / 浙江大学医学院附属第一医院）
> - **期刊与状态**：*Nature Communications* (2026), Article in Press（收稿 `2025-09-24`，接收 `2026-05-27`，DOI: `10.1038/s41467-026-74164-z`）
> - **数据与结构索引**：NCBI SRA `PRJNA1307969`；冷冻电镜参考结构 PDB `8WT6`；bRNA 设计工具 `bridge.hsulab.arcinstitute.org`

| 工程参数模块 | 关键规格与实验条件 |
| :--- | :--- |
| **蛋白编辑器（enIS621）** | 326 aa 人源密码子优化 IS621 三突变体：**A119R**（RuvC，1–123 aa）/ **H138R**（CC，123–189 aa）/ **V293Q**（Tnp，189–326 aa）；报告系统活性较 WT 提升 **51.89 倍** |
| **最优引导 RNA（tebRNA）** | 14 bp 识别长度 + 中央 **CT** 核心；Csy4 切割位点（TBL 3′ 端抗降解发夹）+ Zika xrRNA（DBL 5′ 端抗外切酶假结）+ TBL 茎区 G37-U38/A94-C95 截短 2 bp + **DBL 靶向基因组 / TBL 结合供体** |
| **标准转染配比（24 孔板）** | 1200 ng 编辑器-bRNA 一体化质粒 + 500 ng 环状供体质粒（使用 tbRNA/tebRNA 时额外共转 **300 ng** Csy4 表达质粒）；HEK293T/HCT116 用 EZtrans，Huh-7/RPE-1 用 Lipofectamine 3000，Jurkat 用 ProteanFect；第 4 天 FACS 分选前 20% mCherry⁺ 细胞 |
| **定量与完整性校验体系** | 19 bp 供体特异条形码 + 50 bp 靶位点下游同源序列等长扩增子深测（Illumina NextSeq 500，2 × PE150，~20 M reads/sample，CRISPResso2）；ddPCR（DQ24，FAM/VIC，**RPPH1** 内参）与绝对 qPCR 正交验证；PacBio CCS（minimap2，MAPQ ≥ 20，CIGAR 分析） |
| **安全性评估基准** | 改良 UDiTaS（100 ng gDNA，Tn5 片段化，两轮 12 循环巢式 PCR，GRCh38 BWA-MEM，±5 bp 聚类，双重复 ≥0.015% 阈值，无 UMI）；GUIDE-seq（Lonza 4D-Nucleofector SE + dsODN，UMI 去重，ANNOVAR 注释 + OT1–OT6 深度测序） |

## 1. 研究背景与核心科学问题

在人类基因组中实现大于 1 kb 外源 DNA 的精准定点整合，是细胞治疗与遗传病基因治疗的核心需求，但现有技术均存在显著机制局限：

1. **双链断裂（DSB）依赖途径**：经典 [[同源定向修复|homology-directed repair (HDR)]] 高度依赖 S/G2 细胞周期且效率随插入片段长度急剧衰减；基于 [[非同源末端连接|non-homologous end joining (NHEJ)]] 的 [[同源非依赖靶向整合|HITI]] 虽可作用于非分裂细胞，但伴随染色体易位、大片段缺失及 p53 介导的 DNA 损伤应答风险。
2. **多组分或留痕途径**：基于 [[引导编辑|prime editing]] 预埋重组酶识别位点的策略（如 PASTE、twinPE、AE）需多步操作或残留 *attB*/*attP* 序列；[[CRISPR相关转座酶|CRISPR-associated transposases (CASTs)]]（如 evoCAST）虽不依赖 DSB，但组分繁复且必然残留转座子左右末端序列（LE/RE）及 [[靶位点重复|target site duplications (TSDs)]]。
3. **经典转座子途径**：*Sleeping Beauty* 与 *piggyBac* 虽具备大片段承载能力，但缺乏位点与拷贝数精准控制，且引入外源末端识别序列。

[[IS621重组酶|IS621]] 属于原核 IS110 家族插入序列编码的 RNA 引导重组酶（326 aa），其核心催化架构为 **N 端 DEDD 型 RuvC 样结构域 + C 端含高度保守丝氨酸残基的 Tnp 催化结构域**（属丝氨酸重组酶催化范式，而非酪氨酸重组酶）[背景补充：IS110 家族在环化切除中间体中转录出 177 nt 非编码 bRNA，利用两个独立可编程内环——[[靶向结合环|target-binding loop (TBL)]] 与 [[供体结合环|donor-binding loop (DBL)]]——分别与靶 DNA（tDNA）和供体 DNA（dDNA）中央 **CT 二核苷酸核心** 两侧约 14 bp 序列互补配对，招募两个蛋白二聚体组装 [[突触复合物|synaptic complex]]，经 [[霍利迪交叉|Holliday junction]] 中间体完成无痕重组]。然而，天然 IS621-bRNA 在人类细胞中的基础活性极低（荧光报告系统仅约 0.55%），如何通过蛋白质与非编码 RNA 的双轨理性工程突破真核细胞活性瓶颈，同时厘清其全基因组脱靶整合与切割风险，是本研究的核心科学问题。

```mermaid
flowchart LR
    A["天然 IS621-bRNA (人细胞活性 ~0.55%)"] --> B["蛋白理性改造: Discovery Studio ΔΔG + 同源非保守位点"]
    B --> C["102 位点 / 204 KNM-MNB 小文库 → 15 单突变 → 30 三突变组合"]
    C --> D["enIS621 (A119R/H138R/V293Q, 活性提升 51.89×)"]
    A --> E["bRNA 工程改造: Csy4 切割 + Zika xrRNA + 茎区截短 + 环互换"]
    E --> F["四代演进: WT-bRNA → ebRNA / tbRNA (2.64×) → tebRNA"]
    D --> G["enIS621-tebRNA 组合平台"]
    F --> G
    G --> H["8 内源位点 / 0.082–10 kb / 5 细胞系 / S 期阻滞验证"]
    G --> I["安全性双轨评估: 改良 UDiTaS + GUIDE-seq"]
    G --> J["治疗性敲入: 5232 bp CD19-CAR & 5157 bp F9"]
```

## 2. 蛋白质理性工程：enIS621 的筛选逻辑与结构机理

### 2.1 三质粒 Split-GFP 报告系统与计算引导文库构建

为高灵敏度捕获哺乳动物细胞中的低频重组事件，作者构建了三质粒 [[分裂GFP报告系统|split-GFP reporter]]（Fig. 1a）：
- **编辑器质粒（1200 ng）**：共表达 bRNA（U6 启动子，14 bp 识别序列由 Arc Institute 在线工具设计）与人源密码子优化的 IS621-P2A-mCherry。
- **靶序列质粒与供体序列质粒（共 500 ng）**：前者含 `GFP-N–5′ 内含子–Target (CT)`，后者含 `Donor (CT)–3′ 内含子–GFP-C`。两者在 HEK293T 中发生定点重组后经剪接恢复全长 GFP 表达，48 h 后通过流式细胞术定量 mCherry⁺ 群体中的 GFP⁺ 比例。

鉴于野生型 IS621-bRNA 在 HEK293T 中仅呈现微弱本底信号，作者采用**结构计算与进化保守性交叉筛选**策略：
1. 利用 Discovery Studio 对 IS621 全部残基进行系统性虚拟饱和突变，计算单氨基酸替换对 DNA 或 bRNA 结合自由能的变化（$\Delta\Delta G$）。
2. 将计算预测的潜在增效位点与 IS621 同源蛋白多序列比对结果交叉过滤，保留进化非保守位点以避免破坏催化核心。
3. 最终选定 **102 个候选残基**，针对每个位点分别采用 **KNM** 与 **MNB** 两种简并密码子方案构建小文库，共计 **204 个小文库** 在 HEK293T 中进行流式初筛（Fig. 1b）。

### 2.2 从单点解卷积到三结构域协同突变体 enIS621

初筛从 204 个小文库中锁定 **16 个阳性小文库**（活性高于 WT 基线），经复筛验证后（Fig. 1c）进行单克隆拆分，最终鉴定出 **15 个明确增效的单氨基酸突变**，分布于 IS621 的三个结构域：
- **DEDD-RuvC 结构域（aa 1–123）**：E15L、**A119R**
- **卷曲螺旋 CC 结构域（aa 123–189）**：P124H、V136R、**H138R**、D143K、H145R、E153Y、A165P、L174K、E178R
- **Tnp 催化结构域（aa 189–326）**：E206P、S258R（单小文库初筛最高约 8 倍，复筛 GFP⁺ 约 10.5%）、**V293Q**、Q304A

作者从三个结构域中各挑选表现最优的候选单突变进行跨结构域组合，构建了 **30 个三突变变体（`Mu_3.1`–`Mu_3.30`）**（Fig. 1d, e）。其中 **`Mu_3.21`（A119R/H138R/V293Q）** 表现出最强的协同增益，相对 WT IS621 活性提升达 **51.89 倍**（GFP⁺ 比例约 28.4%，显著高于 WT 的 0.55% 与仅供体对照的 0.18%）。进一步叠加其他阳性单突变未产生额外增益，因此将 `Mu_3.21` 正式命名为 **enIS621**。

### 2.3 基于 PDB: 8WT6 与核酸 Pull-down 的分子作用机理

将文库筛选结果映射至 IS621 突触复合物冷冻电镜结构（PDB: `8WT6`）（Fig. 1f, g），并结合生物素化 44 bp 双链 tDNA/dDNA（3′ 端 biotin-dUTP 标记）及体外转录 177 nt 生物素化 bRNA（3 μg）的链霉亲和素磁珠 Pull-down 实验（50 μg HEK293T 细胞裂解液，抗 MYC 标签与 GAPDH 内参 Western blot），定量阐明了三个突变的差异化分子机制：

| 突变位点 | 所属结构域 | 结构空间位置（PDB: 8WT6） | 生化验证（Pull-down + WB） | 分子增益机制 |
| :--- | :--- | :--- | :--- | :--- |
| **A119R** | DEDD-RuvC (1–123) | 紧邻 bRNA 引导序列旁侧骨架 | 177 nt bRNA 捕获量显著高于 WT（A119R 与 enIS621 均增强） | 引入带正电精氨酸侧链，强化蛋白与 bRNA 磷酸骨架的静电结合亲和力 |
| **H138R** | CC (123–189) | 位于双链 DNA 磷酸骨架近端 | 44 bp tDNA 与 dDNA 捕获量均显著高于 WT（H138R 与 enIS621 均增强） | 增强局部正电表面电位，稳定突触复合物中双链底物 DNA 的结合构象 |
| **V293Q** | Tnp (189–326) | 远离核酸直接结合界面 | 原文未单独报告 V293Q 核酸 pull-down | 与正电突变 V293K 行为迥异，提示其通过非直接核酸结合的变构效应稳定复合物构象或催化态 |

![p01_guo2026_mech1](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_mech1.webp)

> [!tip] 原理插图导读（图 M1：enIS621 三结构域与三突变协同机制）
> 该机制图对应 Fig. 1b–g 与 Supplementary Fig. 5 的核心生化结论：enIS621 的 51.89 倍活性提升并非单一界面优化的结果，而是三个结构域分工协作的产物——RuvC 域 **A119R** 负责锚定 bRNA 引导链，CC 域 **H138R** 负责静电稳定双链 DNA 骨架，Tnp 域 **V293Q** 则在远离核酸的位点发挥非静电变构稳定作用。需特别明确，IS621 的催化核心为 Tnp 域保守丝氨酸残基与 N 端 DEDD-RuvC 域协同，属于 IS110 丝氨酸重组酶范式。

> [!tip] 机制直觉类比
> 可将 enIS621 的三突变协同类比为精密光学对准平台的三轴锁紧机构：A119R 增强导轨（bRNA）与主体的刚性耦合，H138R 增大夹具对工件（双链 tDNA/dDNA）的静电夹持力，而 V293Q 则类似内部阻尼微调件，不直接接触工件，却消除了执行机构（Tnp 催化域）在变构过程中的机械松弛。

![p01_guo2026_fig1](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_fig1.webp)

> [!example]- Fig. 1 逐 Panel（a–i）深度解析
> - **Panel a**：三质粒 Split-GFP 报告系统示意图及流式门控示例（FITC-A/SSC-A 子集 28.6%），利用内含子剪接将重组事件转化为高信噪比荧光读出。
> - **Panel b**：102 个非保守位点、204 个 KNM/MNB 小文库跨越 RuvC（1–123）、CC（123–189）与 Tnp（189–326）的相对活性分布，16 个阳性文库（蓝点）中 `258M` 初筛折数最高（~8×），`119M`、`138M`、`293M` 均高于 WT 基线。
> - **Panel c**：阳性小文库在 HEK293T 中的复筛验证（mCherry⁺ 细胞中 GFP⁺ 百分比，WT 基线标注为 2%），最终进入 enIS621 的三个残基位点（`119M`、`138M`、`293M`）以蓝色柱标注。
> - **Panel d–e**：30 个跨结构域三突变组合（`Mu_3.1`–`Mu_3.30`）相对 WT 的倍数变化（d）及优选变体的绝对 GFP⁺ 比例（e）。`Mu_3.21`（enIS621，蓝柱）达到 **51.89×**（绝对值约 28.4% vs WT 0.55%，Donor-only 0.18%）。
> - **Panel f**：阳性（浅红 1–2×、深红 >2×）与负向（浅绿 0.5–1×、深绿 <0.5×）突变文库在 PDB: `8WT6` 冷冻电镜结构上的三维空间映射，显示增效位点多聚集于核酸相互作用沟槽及界面区。
> - **Panel g**：H138→R138 与 A119→R119 的局部缎带图与静电表面电位对比（蓝色为正电、红色为负电），直观呈现精氨酸替换所带来的正电荷增强，并标示出远离核酸链的 V293/Q293。
> - **Panel h**：177 nt 天然 bRNA 二级结构全貌，清晰标示 5′ 茎环、TBL（nt 37–95，紫色）、单链连接区（linker，nt 96–109，灰色）及 DBL（nt 110–177，青色）。
> - **Panel i**：bRNA 四阶段工程改造柱状图（n=3，mean ± SD）：（1）直接去除 linker 拆分导致活性骤降至 ~0.15×；（2）引入 Csy4 位点 + Zika xrRNA（Retain-0bp/2bp/6bp）使活性升至 ~2×（Retain-4bp 回落）；（3）TBL 邻近茎区 2 bp 截短（Delete-2bp，即 G37-U38/A94-C95）跃升至 **2.64×**（定义为 **tbRNA**，蓝柱），而 Delete-4bp/6bp 活性衰减；（4）DBL 侧 R1 截短（2 bp/4 bp）显著破坏活性，R2 截短（2 bp）仅达 ~1.5×。

## 3. bridge RNA 四代结构演进与效率—特异性权衡

### 3.1 从单分子 bRNA 到双组分稳定化 tbRNA

由于 IS621 突触复合物由两个蛋白二聚体组成且每个二聚体结合一分子 bRNA，作者推测将单分子 177 nt bRNA 拆分为独立的 TBL 与 DBL 组分可缓解连接区（linker）造成的空间构象约束。然而，直接去除 linker 并共表达两个独立 RNA 片段导致重组活性大幅下降（Fig. 1i 第一栏），原因在于游离短 RNA 缺乏二级结构保护而易被胞内 [[核糖核酸外切酶|exoribonucleases]] 快速降解。

为此，作者设计了一套**转录后分子内加工与双端抗降解保护架构**：
1. **3′ 端保护与切割（Csy4 位点）**：在 TBL 下游引入细菌核糖核酸内切酶 **Csy4** 的识别发夹（需共转 300 ng Csy4 表达质粒），转录后 Csy4 催化分子内精准切割，同时保留在 TBL 3′ 端的发夹结构提供抗 3′→5′ 降解保护。
2. **5′ 端保护（Zika xrRNA）**：在切割位点下游、DBL 5′ 端植入寨卡病毒来源的 **xrRNA** 假结元件，其特有的环穿机械拓扑结构可阻滞宿主 5′→3′ 外切酶（如 XRN1）的推进 [背景补充：Zika xrRNA 形成抵抗外切酶解旋力的三链假结]。
3. **茎区截短优化**：在 Csy4/xrRNA 基础上系统扫描环邻近茎区长度，发现 TBL 侧 **G37-U38 与 A94-C95 配对区截短 2 bp** 可将活性进一步推高至 WT-bRNA 的 **2.64 倍**，命名为 **tbRNA**（two-part bRNA）；而截短 4 bp/6 bp 或 DBL 侧 R1（A110~G114）截短均显著损害活性，表明 DBL 茎区构象对复合物组装更为敏感。

### 3.2 DBL/TBL 角色互换机制与四代构型谱系

在 DNA pull-down 实验中（Supplementary Fig. 5b, c），作者敏锐地观察到 IS621-bRNA 复合物对 **dDNA（由 DBL 识别）的结合亲和力高于 tDNA（由 TBL 识别）**。基于此生化特征，作者提出反向编程策略——将 DBL 编程为识别内源基因组靶位点，而将 TBL 编程为结合高拷贝环状供体 DNA——从而构建出单分子互换版 **ebRNA**（exchange bRNA）与双组分互换版 **tebRNA**（two-part & exchange bRNA）（Fig. 2b）。

| bRNA 构型 | 分子形态 | 基因组识别环 | 供体识别环 | HEK293T 2.3 kb 平均效率（8 位点） | UDiTaS 脱靶位点数（*OXA1L* site1） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WT-bRNA** | 177 nt 单分子 | TBL | DBL | 0.69% ± 0.42%（配 enIS621） | 42 |
| **ebRNA** | 单分子 + 环互换 | **DBL** | **TBL** | 1.13% ± 1.16% | **23（最高特异）** |
| **tbRNA** | Csy4/xrRNA 双组分 + 2 bp 截短 | TBL | DBL | 2.98% ± 1.86% | 139（拆分降特异） |
| **tebRNA** | 双组分 + 2 bp 截短 + 环互换 | **DBL** | **TBL** | **5.12% ± 6.34%（最优）** | **48（最优平衡）** |

全基因组 UDiTaS 数据深刻揭示了 bRNA 工程中的**效率—特异性权衡规律**：
- **双组分拆分效应**：将单分子 bRNA 拆分为两段（tbRNA vs bRNA；tebRNA vs ebRNA）虽释放了构象自由度并大幅提高大片段整合效率，但同时使脱靶整合位点数增加约 2–3 倍（42→139；23→48），与同期发表的 ISCro4 研究结论一致。
- **DBL 靶向特异增益**：利用 DBL 识别内源基因组（ebRNA 与 tebRNA）相比 TBL 识别基因组（bRNA 与 tbRNA），脱靶整合位点数分别锐减 **45.2%**（42→23）和 **65.5%**（139→48），提示 DBL 在基因组搜寻中具有更严格的碱基错配判别能力。因此，**tebRNA** 凭借“拆分提效 + 环互换保特异”的双重补偿，成为综合性能最优的工程构型。

![p01_guo2026_mech2](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_mech2.webp)

> [!tip] 原理插图导读（图 M2：四代 bRNA 演进与效率—特异性权衡）
> 左半部分（Panel A）完整勾勒了 WT-bRNA 经由环角色互换（ebRNA）、Csy4 3′ 端保护发夹 + Zika xrRNA 5′ 抗外切酶假结 + G37-U38/A94-C95 2 bp 截短（tbRNA）最终融合为 tebRNA 的模块化演进路径；右半部分（Panel B）将 8 位点 2.3 kb 整合效率与 *OXA1L* site1 全基因组 UDiTaS 脱靶数置于二维相空间中，直观展示 tebRNA 如何在显著提升效率的同时，将拆分带来的脱靶扩张（139 位点）重新压缩回接近野生型 bRNA 的水平（48 位点）。

## 4. 内源位点定量性能、方法学严谨性与横向对比

### 4.1 消除长度偏倚的定量体系与多维验证

对千碱基级大片段插入进行精准定量极易受 PCR 扩增长度偏倚影响。本研究在方法学上构建了三重正交定量与完整性校验闭环：

1. **等长扩增子深度测序设计（Fig. 2a, c）**：在环状供体 CT 核心下游依次植入 **19 bp 特异条形码序列** 与 **50 bp 与内源靶位点下游完全相同的同源序列**。整合发生后，使用同一对跨接头引物即可扩增出长度高度一致的野生型等位基因与整合等位基因，彻底消除长短片段 PCR 扩增效率差异（Illumina NextSeq 500，2 × PE150，每样本约 20 M reads，CRISPResso2 批量定量；转染后第 4 天 FACS 分选前 20% mCherry⁺ 细胞）。
2. **ddPCR 与绝对 qPCR 正交验证（Fig. 2h–j，Supplementary Fig. 6c–f）**：在 `AAVS1 site1` 与 `OXA1L site1` 两个代表性位点，设计跨基因组—供体 19 bp 特异区的 TaqMan 探针（FAM/VIC，DQ24 数字 PCR 系统）及标准曲线绝对 qPCR（QuantStudio 1 Plus），均以单拷贝内参基因 **RPPH1** 归一化，验证结果与深度测序高度吻合。
3. **PacBio CCS 长读长完整性分析（Supplementary Fig. 6h, i）**：设计两段高度重叠的跨接头扩增子（Amplicon 1 & 2）覆盖整个整合货物及侧翼基因组，经 PacBio CCS 测序、`minimap2` 比对（保留主比对且 `MAPQ ≥ 20`）及 CIGAR 字符串逐碱基提取 indel，证实所有四种 bRNA 介导的整合产物内部及 5′/3′ 接头均无结构异常或高频突变，深度测序接头精准度普遍 **>91%**。

### 4.2 跨位点、跨长度、跨细胞系与细胞周期非依赖性表现

在 HEK293T 细胞中测试 **8 个内源基因组位点**（`AAVS1 site1/2/4`、`OXA1L site1/2/3`、`B2M site2/3`）：
- **82 bp 环状供体（Fig. 2d, e）**：WT IS621-bRNA 仅 **0.41% ± 0.23%**，WT IS621-ebRNA 为 **0.49% ± 0.52%**；而 enIS621 配合四种 bRNA 均显著提升，分别为 bRNA **3.33% ± 3.42%**（$P = 0.0002$）、ebRNA **5.35% ± 6.01%**（$P = 0.0003$，*OXA1L* site1 峰值约 18%–23%）、tbRNA **4.66% ± 2.42%**（$P < 0.0001$）及 tebRNA **6.12% ± 4.57%**（$P < 0.0001$）。
- **2.3 kb 环状供体（Fig. 2f, g）**：WT IS621-bRNA 与 ebRNA 均停留在 **0.31%**（0.31% ± 0.44% 与 0.31% ± 0.32%）；enIS621-bRNA 达 **0.69% ± 0.42%**（$P = 0.0034$）、ebRNA 达 **1.13% ± 1.16%**（$P = 0.002$）、tbRNA 达 **2.98% ± 1.86%**（$P < 0.0001$）、tebRNA 达 **5.12% ± 6.34%**（$P = 0.0006$，其中 *OXA1L* site1 峰值约 24%）。作者同时测试了融合转录激活域 **VPR** 以增加染色质开放度，但未观察到效率提升（Supplementary Fig. 6a, b）。
- **货物长度衰减曲线（0.082–10 kb，Fig. 2k）**：整合效率随供体长度增加呈递减趋势，但在测试上限 **10 kb** 供体条件下，enIS621-tebRNA 仍保持 **2.53%** 的定点插入效率（enIS621-ebRNA 为 **1.64%**），展现出卓越的大片段承载能力。
- **跨细胞系泛化性与 S 期阻滞验证**：
  - **HCT116 细胞（5 位点，Supplementary Fig. 7）**：enIS621-tebRNA 对 82 bp 与 2.3 kb 供体的平均插入效率分别为 **7.85% ± 8.98%** 与 **4.09% ± 5.23%**。
  - **二倍体 RPE-1 细胞 S 期阻滞实验（4 位点，Supplementary Fig. 8）**：以 **2 μg/mL aphidicolin** 预处理 8 h 实现 S 期阻滞（EdU 掺入实验证实 DNA 合成受抑），转染 3 天后撤药以规避细胞毒性，第 4 天检测效率。结果显示，阻滞组平均插入效率达 **8.00% ± 3.55%**，高于未处理对照组的 **4.34% ± 2.84%**，明确证实 enIS621 介导的整合**不依赖活跃的细胞周期进程**。

![p01_guo2026_fig2](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_fig2.webp)

> [!example]- Fig. 2 逐 Panel（a–k）深度解析
> - **Panel a**：内源位点重组示意图及供体 19 bp 特异序列 + 50 bp 靶位点下游同源序列工程设计。
> - **Panel b**：四种 bRNA 构型（bRNA、ebRNA、tbRNA、tebRNA）模块化对比示意图，明确标示 TBL 茎区 Delete-2bp、Csy4 位点、Zika xrRNA 及环互换关系。
> - **Panel c**：等长扩增子深度测序引物设计原理，成功与未成功整合产物共用同一对引物。
> - **Panel d–e**：HEK293T 8 个内源位点插入 82 bp 供体的逐位点柱状图（d）与汇总散点图（e，标注双尾非配对 Student's *t* 检验 $P$ 值）。
> - **Panel f–g**：相同 8 位点插入 2.3 kb 供体的逐位点柱状图（f，*OXA1L* site1 处 tebRNA 突破 20%）与汇总散点图（g）。
> - **Panel h–j**：ddPCR 跨接头引物与 TaqMan 探针设计（h，WT 等位基因不产生扩增信号）及 `AAVS1 site1`、`OXA1L site1` 处 82 bp（i）与 2.3 kb（j）插入效率的独立定量验证（n=2）。
> - **Panel k**：0.082、2.3、4、6、8、10 kb 梯度供体长度的插入效率对比，enIS621-tebRNA 在全长度区间均优于 enIS621-ebRNA，10 kb 时分别为 2.53% 与 1.64%。

### 4.3 与主流大片段插入平台的头对头对比

作者在高度一致的转染条件下，将 enIS621-tebRNA 与同期两类代表性大片段插入工具进行了直接头对头基准测试：

| 对比维度 | enIS621-tebRNA（本研究） | enISCro4（split-bRNA, DBL 靶向） | evoCAST（进化型 CAST） |
| :--- | :--- | :--- | :--- |
| **分子机制** | IS110 丝氨酸重组酶 + bRNA | IS110 丝氨酸重组酶 + bRNA | I-F 型 CRISPR-相关转座酶 |
| **转染质粒复杂度** | 3 质粒（1200 ng 编辑器-bRNA + 300 ng Csy4 + 500 ng 供体） | 3 质粒（2×600 ng 编辑器-split bRNA + 500 ng 供体） | **8 质粒**（Cas6/7/8 各 100 ng、TnsAB 200 ng、TnsC 50 ng、TniQ 100 ng、crRNA-donor 600 ng + GFP 50 ng） |
| **82 bp 效率（5 位点）** | **14.71% ± 12.44%** | 12.49% ± 11.29%（相近） | 原文未报告 |
| **2.3 kb 效率** | **6.57% ± 4.81%**（5 位点） | 3.03% ± 1.53%（5 位点） | **<1%**（全部 4 测试位点） |
| **插入疤痕 / TSD** | **无痕**（仅需 2 bp CT 核心） | 无痕（仅需核心二核苷酸） | 必然残留 **LE/RE 序列与 TSD**（碱基替换 <1.2%） |
| **跨位点相关性** | 与 enISCro4 呈正相关（共享 IS110 机制） | 与 enIS621 呈正相关 | 与 enIS621 无相关性（机制迥异） |

## 5. 全基因组安全性双轨评估：改良 UDiTaS 与 GUIDE-seq

由于 bRNA 对靶 DNA 的碱基配对识别长度仅约 14 bp，全基因组脱靶整合与脱靶 DNA 断裂是决定其临床转化潜力的核心指标。本研究采用两套无偏倚全基因组测序技术进行系统评估（均以 HEK293T 中 `OXA1L site1` `chr14:22766901` 为靶点）：

### 5.1 改良 UDiTaS 检测脱靶整合及其方法学审视

实验共转染 enIS621 搭配四种 bRNA 与 2.3 kb 环状供体（每组两个独立生物学重复），第 4 天流式分选阳性细胞提取 100 ng gDNA，经 Tn5 转座酶片段化加接头，随后进行**两轮各 12 循环的巢式 PCR**（外侧与内侧供体特异引物分别配对接头引物），胶回收 250–750 bp 片段行双端测序（Fig. 3a）。生信分析流程采用 `edlib`（允许 ≤4 个编辑距离）识别供体序列并剔除远端质粒污染读数，保留 ≥30 bp 下游基因组侧翼序列，经 `BWA-MEM` 比对至 GRCh38，以 ±5 bp 窗口聚类，并严格限定**双重复均检出且读数频率 ≥0.015%**（排除在靶位点 `chr14:22766901`）。

结果显示：
- **脱靶整合数量**：bRNA **42 个**、ebRNA **23 个**、tbRNA **139 个**、tebRNA **48 个**（Fig. 3b）。
- **Motif 验证**：按读数丰度排序的前 10 个脱靶位点显著富集 **CT 二核苷酸核心**，且 tebRNA 的脱靶 motif 与靶序列 `GCGCGTCCTCACAT` 高度相似（Fig. 3c），证实捕获信号包含真实重组酶介导的脱靶整合。
- **关键局限与 ddPCR 复核**：作者明确指出供体质粒**未引入唯一分子标识符（UMI）**，两轮巢式 PCR 可能引入扩增偏倚，故该改良 UDiTaS 不具备严格绝对定量能力。进一步针对各组共有的高排名 UDiTaS 候选脱靶位点（`integration-OT`）开展 **ddPCR 绝对定量**（Fig. 3d），结果在靶整合清晰检出（bRNA ~3.7%、ebRNA ~17.2%、tbRNA ~5.9%、tebRNA ~10.8%），而该候选脱靶位点在全部四组中均**未检出（0%）**，表明瞬转体系下 UDiTaS 捕获的部分位点可能为极低频事件或假阳性。

### 5.2 GUIDE-seq 评估脱靶双链断裂（DSB）风险

为检验 enIS621 是否在基因组诱发非预期双链断裂，作者使用 Lonza 4D-Nucleofector（SE 试剂盒）将 enIS621（±tbRNA 或 tebRNA）与线性双链寡核苷酸标签（dsODN）共电转入细胞，经 UMI 去重、`bwa` 比对与 `ANNOVAR` 注释开展 GUIDE-seq（Fig. 3e–h）：
- tbRNA 与 tebRNA 组仅捕获极少量 DSB 信号，且总读数规模与**无 bRNA 对照组**处于同一量级（无 bRNA 最高位点 664 reads vs tbRNA 424 reads、tebRNA 498 reads，均含 5–6 个碱基错配）。
- Top-10 捕获位点的序列 motif 虽与靶序列存在微弱相似性，但**缺乏 CT 核心选择性**（Fig. 3h）。
- 从 tbRNA 与 tebRNA 组各选取排名前 3 的共 6 个候选位点（**OT1–OT6**）进行靶向深度测序（Illumina NextSeq 500，2 × PE150，CRISPResso2 分析），结果所有四种 bRNA 组的 indel 频率仅 **0.02%–0.72%**，完全处于无 bRNA 对照背景水平（**0.02%–0.82%**）（Fig. 3i）。

该结果与 IS621 的结构催化机制高度一致：**靶 DNA 第二链的切割严格依赖于第一链交换及 Holliday 交叉中间体的完成**，从而在机制层面避免了自由双链断裂的暴露。

![p01_guo2026_fig3](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_fig3.webp)

> [!example]- Fig. 3 逐 Panel（a–i）深度解析
> - **Panel a**：改良 UDiTaS 建库流程示意图（Tn5 片段化 → Round 1 外侧 PCR → Round 2 巢式 PCR → Illumina P5/i5/i7/P7 文库）。
> - **Panel b**：Circos 圈图展示四种 bRNA 在人类全基因组染色体上的脱靶整合分布（从外至内依次为 bRNA 42、ebRNA 23、tbRNA 139、tebRNA 48）。
> - **Panel c**：各组 Top-10 UDiTaS 脱靶位点序列标识图（WebLogo）与在靶序列 `GCGCGTCCTCACAT` 的比对，ebRNA 与 tebRNA 清晰呈现中央 CT 核心富集。
> - **Panel d**：高排名 UDiTaS 脱靶位点（`integration-OT`）与在靶位点（`on-target`）的 ddPCR 正交定量对比（n=2），所有四组脱靶信号均处于检测限以下。
> - **Panel e–g**：GUIDE-seq 在无 bRNA（e）、+tbRNA（f）及 +tebRNA（g）条件下捕获的 Top-10 序列比对、读数及错配数（5–6 mismatches）。
> - **Panel h**：tbRNA 与 tebRNA 组 Top-10 GUIDE-seq 位点的序列 motif，未见明显 CT 核心富集。
> - **Panel i**：OT1–OT6 六个候选位点在 5 组条件下的深度测序 indel 频率热图（中位数，n=3），bRNA 各组（0.02%–0.72%）与无 bRNA 对照（0.02%–0.82%）无统计学差异。

![p01_guo2026_mech3](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_mech3.webp)

> [!tip] 原理插图导读（图 M3：IS621 无双链断裂无痕整合机制与大片段工具横向对比）
> Panel A 将 IS621 突触重组分解为四步连续分子事件：双二聚体 + tebRNA 识别 CT 核心及两侧 14 bp 序列 → Tnp 域保守丝氨酸亲核攻击形成瞬时 5′-磷酸丝氨酸共价中间体并完成顶链交换（底链维持完整，无自由 DSB）→ 形成四叉 Holliday 交叉中间体 → 第一链交换完成后方才触发底链解离，输出仅保留 CT 核心、无 TSD 疤痕的精准大片段整合产物。Panel B 系统汇总了 enIS621-tebRNA 与 CRISPR-HDR、HITI、PASTE/twinPE 及 evoCAST 在 DSB 风险、疤痕/TSD、组分复杂度与细胞周期依赖性四大核心维度上的工程权衡。

## 6. 治疗性大片段基因敲入验证：CAR-T 与血友病 B 模型

为验证 enIS621-tebRNA 在细胞治疗与基因治疗中的转化潜力，作者在人源 T 细胞系与肝源细胞系中分别开展了 >5 kb 治疗性表达盒的定点敲入实验（Fig. 4）：

| 治疗模型 | 整合表达盒与长度 | 目标内源位点 | 细胞系与转染方式 | ddPCR 整合效率（瞬转） | 功能性验证与接头精准度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CD19 CAR-T** | `EF-1α–CD19 CAR–P2A–Puro–SV40 poly(A)` (**5232 bp**) | `AAVS1 site3`、`B2M intron1` | HEK293T (EZtrans) / Jurkat (ProteanFect) | HEK293T：ebRNA **5.60%**，tebRNA **6.82%**（均值）；Jurkat：ebRNA **13.87%**，tebRNA **14.76%**（`AAVS1 site3` 单点达 ~25.5%） | 3 周嘌呤霉素筛选后，生物素化 CD19-FITC 流式证实表面表达；与 CD19⁺ JeKo-1 1:1 共培养后 IL-2 分泌提升 **~2.6–4.3 倍**；5′/3′ 接头精准度 **>98%** |
| **血友病 B (F9)** | `EF-1α–Factor IX–P2A–Puro–SV40 poly(A)` (**5157 bp**) | `AAVS1 site3`、`AAVS1 site1`、`ALB intron1` | HEK293T (EZtrans) / Huh-7 (Lipo 3000) | HEK293T：ebRNA **3.75%**，tebRNA **5.71%**（2 位点均值）；bRNA **1.0%**，tbRNA **1.99%**（*AAVS1* site1）。Huh-7：ebRNA **11.86%**，tebRNA **14.8%**（`AAVS1 site3` 单点最高达 **27.75%**）；bRNA **14.69%**，tbRNA **14.31%** | 3 周嘌呤霉素筛选后，ELISA 定量上清人源 Factor IX 分泌量较 WT 提升 **~220–385 倍**（临床恢复 1% 正常活性即具显著凝血改善）；5′/3′ 接头精准度 **>94%** |

> [!warning] 论文细节审校（Article in Press 文本一致性注记）
> 细读 Methods 与 Figure Legends 可发现两处轻微时间标注差异（属未最终校样稿常见现象，记录以备实验复现参考）：（1）Jurkat 与 JeKo-1 共培养测 IL-2 时间，Methods（第 24 页）记为 **16 h**，Fig. 4e 图注（第 34 页）记为 **24 h**；（2）Huh-7 接种 96 孔板后收集上清测 Factor IX 时间，Methods（第 24 页）记为 **48 h**，Fig. 4i 图注（第 34 页）记为 **72 h**。此外，Fig. 4d 流式图注中 "Jurkat" 拼写存在手误（"Jukat"）。

![p01_guo2026_fig4](../attachments/Zotero/guoOptimizationIS621Recombinase2026/p01_guo2026_fig4.webp)

> [!example]- Fig. 4 逐 Panel（a–i）深度解析
> - **Panel a**：5232 bp CD19-CAR 表达盒靶向整合至 `AAVS1 site3` 与 `B2M intron1` 示意图。
> - **Panel b–c**：ddPCR 定量 CD19-CAR 在 HEK293T（b，均值 5.60% vs 6.82%）与 Jurkat（c，均值 13.87% vs 14.76%，`AAVS1 site3` 明显高于 `B2M intron1`）中的瞬转整合效率（n=2）。
> - **Panel d**：3 周嘌呤霉素筛选后，间接流式细胞术（生物素化重组人 CD19 + YSFluor 488-链霉亲和素）证实两个位点的 ebRNA 与 tebRNA 组均出现明确 CAR-FITC 阳移峰。
> - **Panel e**：CAR-Jurkat 与 CD19⁺ JeKo-1 靶细胞共培养后，ELISA 检测 IL-2 分泌相对倍数（n=3，提升约 2.6–4.3 倍，对照组 JeKo-1、Jurkat 及 WT Jurkat+JeKo-1 均维持基线 1.0）。
> - **Panel f**：5157 bp 人源 F9 表达盒靶向整合至 `AAVS1 site3`、`AAVS1 site1` 与 `ALB intron1` 示意图。
> - **Panel g–h**：ddPCR 定量 F9 在 HEK293T（g）与肝源 Huh-7（h）中的瞬转整合效率（n=2）。Huh-7 中 `AAVS1 site3`（tebRNA 最高达 **27.75%**）与 `AAVS1 site1`（~14.3%–14.7%）效率显著高于 `ALB intron1`（<2%），体现出明显的位点依赖性。
> - **Panel i**：3 周嘌呤霉素筛选后，Huh-7 上清液 Factor IX 分泌相对倍数（n=3），全部 6 个编辑组均达到 WT 细胞的 **220–385 倍**。

## 7. 局限性评估、原文未报告项与领域展望

### 7.1 当前系统的核心技术局限
1. **CT 核心序列约束**：当前 IS621 平台仍强依赖靶位点与供体中央的经典 **CT 二核苷酸核心**，限制了部分致病突变位点的精确无缝靶向，亟需通过 AI 辅助蛋白/RNA 联合设计或深度挖掘 IS110 及其他原核/真核转座子家族以放宽核心序列限制。
2. **明显的基因组位点异质性**：例如 2.3 kb 供体在 HEK293T 的 8 个位点中效率跨度巨大（均值 5.12%，但标准差高达 ±6.34%）；Huh-7 中 `AAVS1 site3` 可达 27.75%，而 `ALB intron1` 不足 2%。且融合转录激活域 VPR 未能改善低效位点，提示染色质拓扑或局部 DNA 序列微环境对突触组装的深层影响尚待阐明。
3. **效率—特异性固有权衡与 UDiTaS 定量局限**：tebRNA 虽较 tbRNA 大幅压低脱靶位点数（139→48），但仍高于单分子 ebRNA（23）；且改良 UDiTaS 缺乏 UMI 导致无法直接给出全部候选脱靶位点的绝对频率，高通量精准量化稀少脱靶整合仍需方法学突破。
4. **Csy4 共递送负担**：tbRNA 与 tebRNA 依赖额外共转 Csy4 核糖核酸内切酶质粒以完成分子内加工，在体内递送场景中增加了载荷体积与外源蛋白免疫原性考量。

### 7.2 严格边界声明：原文未报告项清单
为避免外推与幻觉，以下临床转化关键维度**原文均未报告**：
- **单 AAV 或双 AAV 体内递送实测**：原文未报告 AAV 包装滴度、组织转导效率或体内整合数据。
- **非质粒递送形态（RNP / mRNA-LNP / eVLP）**：全文所有实验均采用质粒瞬时转染或电转，原文未报告蛋白-RNA 核糖核蛋白（RNP）、mRNA-LNP 或工程化类病毒颗粒（eVLP）递送结果。
- **原代人类细胞与动物体内模型**：所有细胞实验均在永生化细胞系（HEK293T、HCT116、RPE-1、Jurkat、Huh-7）中完成，原文未报告原代人 T 细胞、造血干细胞、原代肝细胞或小鼠/非人灵长类体内验证数据。
- **全基因组测序（WGS）与转录组测序（RNA-seq）**：安全性评估聚焦于改良 UDiTaS、GUIDE-seq、靶向深度测序与 PacBio 扩增子长读长测序，原文未报告全基因组重排（WGS）或转录组扰动（RNA-seq）分析。
- **大片段基因组倒位（inversion）与切除（excision）实测**：Discussion 指出 enIS621 理论上可拓展至其他重组类型，但正文中未报告人类细胞内倒位或切除的实验数据。

## 8. 高阶科研自测题

> [!question] 问题 1：为什么在 enIS621 的三个突变中，作者推测 V293Q 的增益机制独立于直接的核酸结合？这一判断依赖了怎样的实验证据？
> [!success]- 参考答案
> 在单点饱和突变复筛（Supplementary Fig. 3）中，作者发现 293 位突变为中性极性残基 **V293Q** 可显著提升重组活性，而突变为带正电的赖氨酸 **V293K** 则表现出截然不同的行为。如果该位点是通过直接增强与带负电 DNA/RNA 磷酸骨架的静电吸引发挥作用，引入正电荷（K/R）通常应优于中性极性残基（Q）（如 A119R 与 H138R 所示）。结合 PDB: `8WT6` 结构中 V293 位于 Tnp 结构域且远离核酸直接接触界面，作者合理推断 V293Q 是通过非直接核酸结合的变构效应（例如稳定突触复合物构象或优化催化过渡态）来提升活性。

> [!question] 问题 2：对比 WT-bRNA、ebRNA、tbRNA 与 tebRNA 的全基因组 UDiTaS 结果，拆分 bRNA 与互换 TBL/DBL 角色分别对“整合效率”和“靶向特异性”产生了怎样的相反或协同效应？背后的生化依据是什么？
> [!success]- 参考答案
> 1. **拆分效应（单分子 → Csy4/xrRNA 双组分 + 2 bp 截短）**：释放了单分子连接区对两个 IS621 二聚体构象的空间约束，使 2.3 kb 整合效率大幅提升（bRNA 0.69% → tbRNA 2.98%；ebRNA 1.13% → tebRNA 5.12%），但代价是降低了靶向特异性，导致 UDiTaS 脱靶整合位点数翻倍以上（42 → 139；23 → 48）。
> 2. **环角色互换效应（TBL→基因组 转为 DBL→基因组）**：基于 DNA pull-down 发现 IS621-bRNA 对 dDNA（由 DBL 识别）天然具有更高结合亲和力，将 DBL 编程为识别内源基因组、TBL 结合高拷贝供体后，不仅提升了效率，更显著改善了全基因组特异性（脱靶位点由 bRNA 的 42 降至 ebRNA 的 23，由 tbRNA 的 139 骤降至 tebRNA 的 48）。
> 3. **协同最优**：**tebRNA** 同时叠加了两种工程策略，在实现最高平均大片段整合效率的同时，将拆分带来的脱靶上升有效回拉至接近 WT-bRNA 的水平（48 vs 42）。

> [!question] 问题 3：为何作者在定量大片段整合效率时专门在供体 CT 核心下游设计了“19 bp 特异序列 + 50 bp 靶位点下游同源序列”？而在评估 UDiTaS 脱靶风险时又必须引入 ddPCR 进行二次验证？
> [!success]- 参考答案
> 1. **等长扩增子设计消除 PCR 偏倚**：常规跨接头 PCR 定量大片段（如 2.3 kb–10 kb）整合时，野生型等位基因（短扩增子）与整合等位基因（长扩增子）存在严重的长度差异，导致短片段被优先指数扩增而严重低估真实整合效率。在供体 CT 下游嵌入“19 bp 独有条形码 + 50 bp 基因组下游同源序列”后，同一对引物可从 WT 和整合等位基因扩增出长度基本一致的短产物，仅凭 19 bp 序列差异即可在深度测序中无偏倚计算整合百分比。
> 2. **ddPCR 校正无 UMI 的 UDiTaS 定量局限**：本研究的改良 UDiTaS 方案经两轮各 12 循环的巢式 PCR 富集，且供体质粒中未包含 UMI，因此无法消除 PCR 扩增偏倚，测序读数不能直接等同于真实细胞比例。通过针对高排名 UDiTaS 候选脱靶位点进行独立 ddPCR 绝对定量（以 `RPPH1` 为内参），发现其在全部四组样本中均为 0%（未检出），从而客观界定了瞬转体系中 UDiTaS 信号的假阳性/极低频边界。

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
