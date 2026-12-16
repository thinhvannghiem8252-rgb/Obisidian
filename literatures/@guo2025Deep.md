---
title: "Deep learning–guided design of dynamic proteins"
authors:
  - "Amy B. Guo"
  - "Deniz Akpinaroglu"
  - "Christina A. Stephens"
  - "Michael Grabe"
  - "Colin A. Smith"
  - "Mark J. S. Kelly"
  - "Tanja Kortemme"
year: 2025
published: "2025-05-22"
journal: "Science (New York, N.Y.)"
doi: "10.1126/science.adr7094"
citekey: guo2025Deep
zotero-key: IYMT9R2Z
zotero_uri: zotero://select/library/items/IYMT9R2Z
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.4 动态构象与可编程开关"
tags:
  - "Literature/ProteinDesign"
  - "文献笔记"
  - "从头蛋白设计"
  - "动态蛋白设计"
  - "构象开关"
  - "别构调控"
  - "NMR"
  - "分子动力学"
related: []
status: "精读完成"
---

# Deep learning–guided design of dynamic proteins — 深度学习引导的域内动态构象与别构开关从头设计

> [!info] 文献核心档案（Metadata & Quick Links）
> - **英文标题**：Deep learning–guided design of dynamic proteins
> - **作者团队**：Amy B. Guo, Deniz Akpinaroglu, Christina A. Stephens, Michael Grabe, Colin A. Smith, Mark J. S. Kelly, Tanja Kortemme（UCSF / UC Merced）
> - **期刊与日期**：*Science* 388 (6749), eadr7094 (2025-05-22) · DOI: `10.1126/science.adr7094`
> - **本地原文 PDF**：[science.adr7094.pdf](file:///C:/Users/yang/Zotero/storage/2YB3C3KL/science.adr7094.pdf) · **Zotero 跳转**：[打开条目](zotero://select/library/items/IYMT9R2Z)
> - **开源数据与结构沉积**：PDB `9CIC`, `9CID`, `9CIE`, `9CIF`, `9CIG` · BMRB `31182`–`31186` · Addgene `231958`–`231966` · GitHub [amyguo1997/dynamic_protein_design](https://github.com/amyguo1997/dynamic_protein_design) · Dryad（Ref. 59）
> - **核心主题分类**：`6.4 动态构象与可编程开关`（超越刚体铰链旋转，实现结构域内部**低微秒尺度**两态可逆切换与正位/别构双调控）

---

> [!abstract] 一句话核心定位（TL;DR）
> Tanja Kortemme 课题组（Guo et al., *Science* 2025）突破了过去从头蛋白设计只能造“静态刚体”或“宏观铰链（hinge）”的局限，提出一套**“物理骨架采样（LUCS）+ 深度学习收缩搜索空间（AF2 计算机回复突变扫描）+ 位点绑定逆向折叠（Position-Tied ProteinMPNN）+ 全原子 MD/互信息与 Frame2seq 机制解析”**的闭环框架，首次在**单一结构域内部（intradomain）**实现了原子精度、低微秒级（$3\text{–}42\ \mu\text{s}$）可逆构象切换的从头设计；同一蛋白家族既可被活性位点正构配体（$\text{Ca}^{2+}$）调控，也可被距离活性中心 $> 15\ \text{\AA}$ 的**单点远端变构突变（位点 89）**将构象布居从偏向 State 2 连续拨动至双态共存，并带来约 **10 倍**的 $\text{Ca}^{2+}$ 亲和力变构调控。

![Research Article Summary 示意图：正构配体与远端变构突变双重调控双态构象平衡](../attachments/Zotero/guo2025Deep/fig0_summary_abstract.webp)

---

## 1. 研究背景与核心科学难题：为什么“动态域内开关”如此难造？

### 1.1 物理与工程直觉：从“单底深漏斗”到“双势阱精密开关”

过去几年，以 AlphaFold2、RFdiffusion 和 ProteinMPNN 为代表的深度学习工具彻底革新了**静态蛋白质从头设计**——设计师可以像搭乐高一样造出热稳定性极高（$T_m > 95^\circ\text{C}$）的全新静态结构。但生命体中真正驱动信号转导、酶催化与分子机器运转的蛋白质（如激酶 Kinases 的 $\alpha\text{C}$ 螺旋旋转、G 蛋白偶联受体 GPCRs 的跨膜螺旋弯折），绝不是锁死的“岩石”，而是在多个离散构象之间受控切换的**动态分子开关**。

从统计热力学视角看，静态蛋白设计的目标是把折叠能量面挖成一个极深的**单底漏斗（Single-Well Folding Funnel）**，让天然态与其他构象之间的自由能差 $\Delta G$ 越大越好（容错空间极大）。然而，设计一个在溶液中自主发生**域内二级结构重排（intradomain reorientation）**的动态双态蛋白，本质上是在高维构象空间中雕刻出一个**双势阱能量面（Double-Well Energy Landscape）**：

1. **热力学能量窗口极窄**：State 1 与 State 2 两个折叠态的自由能差 $\Delta G_{12} = G_2 - G_1$ 必须被控制在极小的热能尺度（通常仅 $0\text{–}2\ \text{kcal/mol}$ 级别），才能使两态布居比 $p_1 / p_2 = \exp(\Delta G_{12} / RT)$ 在生理温度下达到可观测、可调控的平衡；同时两态又必须显著低于非目标折叠态和无序去折叠态（unfolded state），避免蛋白直接塌缩成熔球态（molten globule）或聚集。
2. **传统物理力场精度不足 vs. 深度学习“黑箱”困境**：传统物理能量函数（如 Rosetta `ref2015`）在预测跨构象的微小 $\Delta\Delta G$ 时误差往往超过 $1\text{–}2\ \text{kcal/mol}$，导致传统多态设计（MSD）极易失灵；而纯深度学习模型虽然速度快、对序列-结构耦合极其敏感，却像“黑箱”一样难以直接告诉研究者到底是哪几个原子相互作用在驱动变构。
3. **为什么以前的设计都是“铰链”而非“域内重排”？** 先前代表性工作（如 Praetorius et al., *Science* 2023 的双态铰链蛋白、Langan et al., *Nature* 2019 的 LOCKR 开关）主要依赖**刚体亚结构域的整体开合（hinge-like domain motion）**或让其中一态变为无序。在这类体系中，亚结构域内部的绝大多数原子堆积保持不变，大大降低了多态序列兼容难度。而天然调控蛋白（激酶、GPCR）的核心运动是**单个结构域内部螺旋的旋转、倾斜与滑动**——这意味着同一条氨基酸序列必须在两种截然不同的疏水核堆积、氢键网络与溶剂可及表面积（SASA）之间同时达成能量平衡。

![原理插图 1：静态单势阱漏斗 vs. 动态双势阱能量面及正构/变构双重调控机制](../attachments/Zotero/guo2025Deep/concept1_double_well_landscape.webp)

> [!tip] 原理插图导读（图 1：双势阱能量面与双重调控物理机制）
> - **左图（a，静态从头蛋白）**：常规从头设计追求单一极深自由能极小值，构象被“锁死”在唯一天然态。
> - **中图（b，动态双态开关）**：Guo et al. 在同一结构域内刻画出 **State 1（蓝色，$\text{Ca}^{2+}$ 结合能力态）** 与 **State 2（红/青色，从头设计的非结合态）** 两个势阱。两势阱底部高度差 $\Delta G_{12}$ 决定两态平衡布居比 $p_1/p_2$，中间活化能垒 $\Delta G^\ddagger$ 决定构象交换的时间常数 $\tau_{\text{ex}} \approx 3\text{–}42\ \mu\text{s}$（对应交换速率 $k_{\text{ex}} = 1/\tau_{\text{ex}} \approx 2.4\times 10^4\text{–}3.3\times 10^5\ \text{s}^{-1}$；图中标注 $k_{\text{ex}} \sim 3\text{–}42\ \mu\text{s}$ 意指该交换过程处于低微秒级时间尺度）。
> - **右图（c，双重平衡调控）**：**正构调控（上）**通过在重构区内置 $\text{Ca}^{2+}$ 结合位点 II，仅在 State 1 形成结合构象，因此加入 $\text{Ca}^{2+}$ 会特异性压低 State 1 势阱（构象选择/诱导契合）；**变构调控（下）**通过距离活性中心 $> 15\ \text{\AA}$ 的远端位点 89 实现——小极性残基 **S89** 与 Loop III 形成氢键拉深 State 2 势阱，而大体积疏水残基 **I89** 通过空间排斥将能量面重新倾回 State 1。

### 1.2 模式体系选择与残基编号铁律（精读必避坑点）

为证明框架的通用性并耦合明确的功能输出，作者选用了天然钙结合蛋白——**肌钙蛋白 C 的 N 端结构域（N-terminal domain of troponin C）的 E41A 工程变体（PDB ID: `1SMG`）**作为 **State 1（结合能力态）**：
- 野生型含两个 EF-hand 钙结合位点（Site I 和 Site II），均具低微摩尔级 $\text{Ca}^{2+}$ 亲和力。
- **为何选用 E41A（1SMG）？** E41A 点突变将 Site I 的亲和力削弱至毫摩尔级，同时保留 Site II 的中等微摩尔级亲和力；更重要的是，**1SMG 在结合 $\text{Ca}^{2+}$ 时本身不发生构象变化**（静态起点，fig. S3），从而保证后续观测到的任何构象切换都是由本文**从头设计（de novo）**赋予的新功能，而非天然蛋白固有运动。

> [!warning] 精读避坑：两套残基编号的 $+4$ 偏移（Thrombin Scar）
> 本文所有实验表征、NMR 沉积结构（`9CIC`–`9CIG`）、MD 轨迹及正文图表均包含 N 端 4 残基凝血酶酶切疤痕 **`GSHM`**（总长 94 残基，见 Fig. 2A 序列顶部灰色字符）。但在计算骨架生成（LUCS）与序列设计阶段使用的是无疤痕序列（对应 `1SMG` 原始编号）。两者精准对照如下：
> - **重构区（Reshaped region，Loop III + Helix C + Site II）**：`1SMG` 编号 **49–72** $\Longleftrightarrow$ 本文设计编号 **53–76**。
> - **重构螺旋（Reshaped helix，Helix C）**：本文设计编号 **59–69**。
> - **$\text{Ca}^{2+}$ 结合位点 II（Site II）**：`1SMG` 编号 **68–72 及 77**（保守固定位点：D66, D68, G69, S70, G71, T72, E77）$\Longleftrightarrow$ 本文设计编号 **70–76 及 81**（配位残基：D70, D72, S74, T76, E81）。
> - **远端变构核心位点**：本文设计编号 **89**（位于中央 Helix D，距最近 $\text{Ca}^{2+}$ 配位残基 $> 15\ \text{\AA}$）。

---

## 2. 全文三阶段核心方法与算法深度拆解（Methods 精挖）

作者的整体工作流分为三大阶段（Fig. 1B）：**① 从头生成可设计备选构象（Specify states）** $\rightarrow$ **② 深度学习引导的聚焦多态序列设计（DL-guided multi-state design）** $\rightarrow$ **③ 物理模拟与深度学习协同解析并重编程变构网络（Modulate equilibrium）**。

```mermaid
flowchart TD
    S0["起点 State 1: 静态 Ca2+ 结合蛋白 1SMG (E41A)"] --> S1A["Stage 1a: LUCS 物理骨架采样 (Loop III + Helix C + Site II, 重构区 49-72)"]
    S1A --> S1B["几何过滤: 3 Å ≤ Cα RMSD ≤ 10 Å (保留 n = 921 备选骨架)"]
    S1B --> S1C["Rosetta FastDesign 单态设计 (20 序列/骨架) + 有偏/无偏 Ab initio 与 AF2 过滤"]
    S1C --> S1D["酵母展示初筛 (10/11 高表达) → 选定 #6306 经 NMR 验证 (RMSD 0.98 Å, 1 mM Ca2+ 不结合)"]
    S1D --> S2A["Stage 2a: AF2 计算机回复突变扫描 (#6306 逐位突回 1SMG, RMSD < 1.5 Å 视为容忍)"]
    S2A --> S2B["收缩搜索空间: 可设计残基从 37 个精简至 25 个关键状态决定位点及其邻居"]
    S2B --> S2C["Stage 2b: Position-Tied ProteinMPNN 双态等权重联合设计 (位点 62 偏置 K/R/Q, 生成 10,000 序列)"]
    S2C --> S2D["无 MSA ColabFold/AF2 预测 → 发现单点变构开关家族 (仅位点 89 不同: S/N/R/I/K)"]
    S2D --> S3A["Stage 3a: 溶液 NMR 全套表征 (4 套结构 + HSQC 滴定 + R1ρ/CPMG 弛豫色散)"]
    S2D --> S3B["Stage 3b: 全原子 MD (累计 36 μs) + 5 态 MSM (τ_ex ≥ 3 μs) + MutInf 互信息分析"]
    S3B --> S3C["提取双态特异性原子网络: State 1 (I69 埋藏, Y64-Y88 π-π) vs State 2 (I69 暴露, Y43-Y64-K68-E81)"]
    S3C --> S3D["Frame2seq 零样本打分 + AF2 + HSQC 验证重编程突变 (Y64F, K68E 推向 State 1)"]
```

### 2.1 Stage 1：从头生成与验证“可设计且非结合”的备选构象（State 2）

要设计双态蛋白，首先要确保第二个构象不仅是几何上“画得出来”，而且在物理上是**可设计的（designable）**——即存在至少一条氨基酸序列能稳定折叠成该构象。

1. **LUCS 组合骨架采样（Loop-Helix-Loop Unit Combinatorial Sampling）**：
   - 先将 `1SMG` NMR 系综的 Conformer 1 在 Rosetta 中施加全重原子坐标约束弛豫（`relax.linuxgccrelease -ex1 -ex2 -use_input_sc -flip_HNQ`）。
   - 对连续片段“Loop III–Helix C–Site II”（`1SMG` 49–72）运行 LUCS，使用长度 2–5 残基的天然 loop 片段库，**强制保持总链长与 State 1 完全一致**，但允许区域内二级结构自由转换（例如部分 loop 转为螺旋或螺旋解旋，模拟天然开关）。
   - 为适配全螺旋骨架，碰撞检测残基由默认 Val 改为 **Ala**。
   - **几何窗口过滤**：剔除重构螺旋 Cα RMSD $< 3\ \text{\AA}$（构象变化太小，实验难区分）以及 $> 10\ \text{\AA}$（无法形成致密疏水核）的骨架，最终得到 **$n = 921$** 个候选骨架（重构区平均 Cα RMSD $= 7.1\ \text{\AA}$，与激酶/GPCR 域内运动尺度一致）。
2. **单态序列设计与严苛计算过滤**：
   - **可设计位点定义**：重构区全部残基 + 距离重构区 Cα–Cα $\le 10\ \text{\AA}$ 且侧链朝向重构区（$\cos\theta(\overrightarrow{C\alpha_i C\alpha_j}, \overrightarrow{C\alpha_i C\beta_i}) > 0.5$）的残基；距离可设计位点 $\le 8\ \text{\AA}$ 且朝向其的残基设为可重排（repackable）。
   - **关键约束**：EF-hand 保守位点（`1SMG` D66, D68, G69, S70, G71, T72, E77）保持固定，以保留序列未来切回 State 1 时结合 $\text{Ca}^{2+}$ 的化学能力；全程禁用 **Cys**（防二硫键）和 **His**（防 pH 敏感）；通过 Rosetta `LayerDesign` 限制埋藏度，用 `FastDesign` + `RotamerTrial`（`ex1`, `ex2`）为每个骨架生成 20 条序列。
   - **两级 Rosetta *ab initio* + AF2 过滤**：先对每个骨架 `ref2015` 最低能序列跑有偏预测（Top 3 片段、30 decoys，剔除最低能 decoy Cα RMSD $> 3\ \text{\AA}$ 者）；再跑完整无偏 `AbinitioRelax`（20,000 decoys、200 fragments）；最终挑选 **11 个**在重构区与最低能 decoy 或最高 pLDDT AF2 模型 Cα RMSD $< 2\ \text{\AA}$ 且与原 State 1 差异 $> 4.5\ \text{\AA}$ 的设计。
3. **高通量实验初筛与 #6306 结构确证**：
   - 利用酵母表面展示（`pETcon v3`，抗 c-Myc AF647 与抗 6x-His AF488 双标流式分选，以展示水平作为热稳定性代理指标），**10/11** 的设计展示水平优异（仅 `#615` 失败）。
   - 选定构象差异极大、$\text{Ca}^{2+}$ 结合环被重塑并部分螺旋化的 **`#6306`** 解析溶液 NMR 结构：与 AF2 模型高度吻合（不含 loop 的 Cα RMSD $= \mathbf{0.98\ \text{\AA}}$），且在高达 **1 mM $\text{Ca}^{2+}$** 浓度下 Site II 无结合信号，完美充当 State 2 模板。

### 2.2 Stage 2：深度学习引导的多态序列设计（DL-Guided MSD）

这是全篇最具算法洞见的环节。作者首先在 Methods 中坦诚复盘了**为何传统 Rosetta 多态设计失败**：
- **受限收敛算法（Restrained convergence, Sevy et al.）**：让两态独立搜索序列并对相同位点加分；但在 SASA 或二级结构剧烈变化的域内位点，能量奖励根本无法迫使两态收敛到同一氨基酸。
- **遗传算法（Rosetta:MSF）**：在离散 rotamer 空间跑 Monte Carlo 优化，计算代价极其高昂，in silico 成功率过低。

因此，作者转向无 rotamer 瓶颈的深度逆向折叠模型 **Position-Tied ProteinMPNN**，并提出了一记极其聪明的“**搜索空间收缩术**”：

![原理插图 2：深度学习引导的多态序列设计三步核心流程](../attachments/Zotero/guo2025Deep/concept2_multistate_design_pipeline.webp)

> [!tip] 原理插图导读（图 2：深度学习多态序列设计如何让单序列兼容双态）
> - **第 1 步（AF2 回复突变扫描）**：如果直接对重构区及邻居全部 37 个位点做多态设计，序列差异太大，既难找到双态平衡点，也无法解析单个残基的变构贡献。作者把单态 State 2（`#6306`）上的这 37 个位点**逐个回复突变为 State 1（`1SMG`）对应氨基酸**，用 AF2 检查是否破坏 State 2 构象（判据：Cα RMSD $< 1.5\ \text{\AA}$）。所有“容忍”突变被一次性合并回复，得到与 State 1 序列高度相似、但仍稳健折叠为 State 2（重构螺旋 RMSD $= 1.15\ \text{\AA}$，pLDDT $= 84.6$）的精简模板，将真正决定构象偏好的可设计位点从 **37 个精准压缩至 25 个**。
> - **第 2 步（Position-Tied ProteinMPNN 联合解码）**：将去 $\text{Ca}^{2+}$ 的 State 1 与精简 State 2 骨架放入同一 PDB（间距远大于蛋白直径，消除跨链空间干扰），把两链对应位点绑定（tied positions）并以**等权重（$0.5 / 0.5$）**融合两态的解码 logits，迫使模型在 25 个关键位点输出同时满足两种螺旋取向与堆叠环境的共享序列。
> - **第 3 步（无 MSA 的 AF2 评估与单点开关家族）**：生成 $10^4$ 条序列并用**无 MSA 的 ColabFold** 预测（避免天然同源序列进化信号将预测强行拉回野生型 `1SMG`）。最终筛出一个**仅在远端位点 89 不同**的单点突变开关家族（S89/N89 $\rightarrow$ R89 $\rightarrow$ I89/K89），实现了构象偏好的连续可调。

> [!info] 工程实操细节（Iterative Refinement）
> 首轮 Position-Tied ProteinMPNN 产生的部分序列在 AF2 预测中出现重构螺旋 C 端（残基 68–72）松散解旋（fraying）。作者对最接近 State 2 骨架的设计做序列统计，发现**位点 62** 强烈偏好带正电或氢键残基（**K, R, Q**），可通过与 D66 形成相互作用稳定螺旋末端；于是在后续轮次中对位点 62 施加 K/R/Q 氨基酸偏置，显著提升了设计质量。作者指出这种基于 AF2 反馈的迭代微调具有高度通用性。

### 2.3 Stage 3：全原子 MD、互信息（MutInf）、马尔可夫模型（MSM）与 Frame2seq 零样本打分

为打开深度学习的“黑箱”，作者将深度预测与经典统计物理工具深度耦合：

1. **全原子分子动力学（MD）**：使用 GROMACS 2022.5 与 **a99SB-disp 力场及配套水模型**（该力场专为兼顾折叠态与柔性/无序态平衡设计 `[背景补充]`），300 K、1 bar，步长与保存间隔 80 ps。对 apo I89 进行了多起点广度采样（3×2 μs 初始 + 7×1 μs + 10×1 μs 从 State 2 快照出发其中 3 条延至 2 μs + 10×1 μs 从中间态出发），**累计 36 $\mu\text{s}$**。
2. **马尔可夫状态模型（MSM）**：对齐非重构区的规则二级结构骨架（残基 7–17, 20–33, 40–53, 79–90），计算重构螺旋（59–69）相对 State 1 与 State 2 的双维 Cα RMSD，以 mini-batch k-means 聚为 5 态，在 lag time $= 200\ \text{ns}$（隐含时间尺度进入平台期）构建 MSM（MSMBuilder v3.8），并将平均首次通过时间（MFPT）除以 $2\pi$ 换算为隐含弧度单位以直接与 NMR 弛豫色散对比，给出交换时间尺度下界 **$\tau_{\text{ex}} \ge \sim 3\ \mu\text{s}$**。
3. **二面角互信息（MutInf）**：将发生 State 1 $\rightarrow$ State 2 跃迁的 apo I89 轨迹（前 100 ns 舍弃）切为 200 ns 块，用 `gmx chi` 提取主链与侧链扭转角，通过 MutInf 算法计算残基对之间的二面角互信息（单位 $kT$），绘制相关运动热图，精准定位远端变构通路。
4. **结构条件掩码语言模型 Frame2seq 零样本打分**：对给定骨架 $Y$，将突变位点 $i$ 掩码，利用伪对数似然（PLL）评估突变对 State 1 和 State 2 稳定性的差异化冲击。原文印刷公式（3）为：
   $$\text{score} = \log p(x_i = x_i^{\text{wt}} \mid x_{-i}^{\text{wt}}, Y) - \log p(x_i = x_i^{\text{mt}} \mid x_{-i}^{\text{mt}}, Y)$$
   > [!note] 精读勘误提示（公式 3 符号约定）
   > 正文 Methods 文字说明为“用野生型负 PLL 减去突变体负 PLL（$(-\log p_{\text{wt}}) - (-\log p_{\text{mt}}) = \log p_{\text{mt}} - \log p_{\text{wt}}$）”，这与 Fig. 4D 柱状图完全自洽——在 Fig. 4D 中，Y64F 与 K68E 在 State 1 得分为正（突变被偏好），在 State 2 得分为负（突变不被偏好，图注称 *negative change in score predicts that the mutations disfavor a given state*）。原文 Eq. (3) 排版时漏写了两项前的负号或调换了减数顺序，复现代码时应以 $\log p_{\text{mt}} - \log p_{\text{wt}}$ 为准。

---

## 3. 核磁共振（NMR）实验表征的底层物理逻辑与定量指标

为什么这篇 *Science* 论文没有去长单晶做 X-ray 衍射，而是不惜重金解析了 **4 套溶液 NMR 结构**（沉积 5 个 PDB 登录号：`9CIC`–`9CIG`）并执行全套 $R_{1\rho}$ / CPMG 弛豫色散？

![原理插图 3：单晶 X-ray 晶格锁死 vs. 溶液 NMR 三大动态表征手段](../attachments/Zotero/guo2025Deep/concept3_nmr_vs_xray_dynamics.webp)

> [!tip] 原理插图导读（图 3：为什么溶液 NMR 是动态蛋白的“金标准”？）
> - **左侧（Crystal vs. Solution）**：在单晶 X-ray 衍射中，分子间晶格堆积能（$\Delta G_{\text{packing}}$，常达数 $\text{kcal/mol}$ `[背景补充]`）往往远大于双态间的微小自由能差 $\Delta G_{12}$，极易把动态平衡强行冻结在某一个最易结晶的构象中，制造“静态假象”。而**溶液 NMR** 在接近生理水相环境中直接观测自由翻转的蛋白系综，完整保留低微秒级（$3\text{–}42\ \mu\text{s}$）双向交换。
> - **右侧（三大正交 NMR 证据链）**：
>   1. **2D $^1\text{H}$–$^{15}\text{N}$ HSQC 线性化学位移漂移**：当交换速率远快于两态共振频率差（$k_{\text{ex}} \gg |\Delta\omega|$，快交换极限）时，每个酰胺键只显示**一个**峰，其位置精确等于两态化学位移的**布居加权平均**：$\delta_{\text{obs}} = p_1\delta_1 + p_2\delta_2$。因此 I89、N89、S89 三者共线排列，且滴加 $\text{Ca}^{2+}$ 后所有峰沿该直线向 State 1 移动，是双态平衡最直接的指纹证据。
>   2. **$^{15}\text{N}$ $R_{1\rho}$ 旋转坐标系弛豫色散**：通过施加不同强度的自旋锁射频场（$\omega_{\text{SL}} = 1.0\text{–}3.0\text{ kHz}$）压制微秒级化学交换对横向弛豫的贡献，精准定位高动态残基恰好集中在重构区（53–76）并锁死时间尺度上界 $\tau_{\text{ex}} \le 42\ \mu\text{s}$。
>   3. **NOE 距离约束与 MutInf 网络**：对 apo I89，ARTINA 自动化解析发现同一套实验 NOE 数据中同时存在“I69 埋藏（State 1）”和“I69 溶剂暴露（State 2）”两套互斥的距离约束，直接从原子距离层面坐实了溶液中双态共存。

### 3.1 两大核心定量拟合方程（来自 Methods）

1. **双时间尺度快交换 $R_{1\rho}$ 弛豫色散全局拟合方程（Eq. 1）**：
   $$R_2 = \frac{\Phi_{\text{ex,fast}} \tau_{\text{ex,fast}}}{1 + (\tau_{\text{ex,fast}} \omega_{\text{eff}})^2} + \frac{\Phi_{\text{ex,slow}} \tau_{\text{ex,slow}}}{1 + (\tau_{\text{ex,slow}} \omega_{\text{eff}})^2} + R_{2,0}$$
   *(注：原文第 12 页排版公式 (1) 分母中省略了平方上标，标准 Davis-Perlman-London 快交换 $R_{1\rho}$ 形式为 $1 + \tau_{\text{ex}}^2\omega_{\text{eff}}^2$ `[背景补充]`)*。其中 $\Phi_{\text{ex},i} = p_{A,i} p_{B,i} \Delta\omega_i^2$，通过 2D 网格搜索（$42\text{–}199\ \mu\text{s}$）并结合两点 $^{15}\text{N}$ CPMG（25 Hz vs 2000 Hz），成功将 **Helix B/Site I 的较慢过程**与**重构区的快交换过程（$\tau_{\text{ex}} \le 42\ \mu\text{s}$）**解耦。

2. **$\text{Ca}^{2+}$ 滴定表观解离常数 $K_d$ 拟合方程（Eq. 2）**：
   $$\Delta\delta_{\text{obs}} = \frac{\Delta\delta_{\max}}{2n[P]} \left\{ (n[P] + [L] + K_d) - \left[ (n[P] + [L] + K_d)^2 - 4n[P][L] \right]^{1/2} \right\}$$
   其中 $[P]$、$[L]$ 分别为总蛋白与总 $\text{Ca}^{2+}$ 浓度（滴定范围 $0.025\text{–}51.2\ \text{mM}$）；由于 Site I（E41A）与重构后的 Site II 亲和力处于同一数量级，故设定结合位点数 $n = 2$。

### 3.2 核心定量指标总览表

| 设计变体 / 指标维度 | 相对 State 1/2 的结构验证 (NMR vs AF2 Cα RMSD, 不含 loops) | 溶液中构象偏好 | $\text{Ca}^{2+}$ 亲和力 $K_d$ (V71) | $\text{Ca}^{2+}$ 亲和力 $K_d$ (D78) | 构象交换时间尺度 $\tau_{\text{ex}}$ | 核心结构/动力学特征 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`1SMG` (野生型起点, E41A)** | 参考起点 (PDB: `1SMG`) | 静态 State 1 | 原文未报告具体数值（中等 $\mu\text{M}$ 级） | 原文未报告具体数值 | 无构象切换 | Site I 削弱至 mM 级，结合 $\text{Ca}^{2+}$ 不变构 |
| **`#6306` (单态 State 2)** | **0.98 Å** (State 2) | 纯 State 2 | **> 1 mM 不结合** | **> 1 mM 不结合** | 静态（仅 Helix B 处微弱展宽） | 酵母展示阳性 (10/11)，Site II 部分螺旋化破坏结合 |
| **开关变体 `S89` (apo)** | **1.31 Å** (State 2) | 强烈偏向 State 2 | **$22 \pm 2\ \text{mM}$** | **$14.6 \pm 0.4\ \text{mM}$** | 原文未报告具体值（MD 2 μs 内未跃迁） | S89 侧链与 Loop III 骨架形成氢键，拉近 Helix D |
| **开关变体 `N89` (apo)** | 原文未报告 NMR 结构 | 中间态（布居介于 I89 与 S89 之间） | **$20 \pm 2\ \text{mM}$** | **$11.6 \pm 0.4\ \text{mM}$** | 原文未报告具体值（快交换） | HSQC 峰精准落在 I89 与 S89 连线中间 |
| **开关变体 `I89` (apo)** | Proposal #1: **1.67 Å** (State 1)<br>Proposal #2: **1.31 Å** (State 2) | **双态相当比例共存** | **$1.6 \pm 0.2\ \text{mM}$** | **$3.9 \pm 0.2\ \text{mM}$** | **3–42 $\mu\text{s}$** (MSM 下界 $\sim 3\ \mu\text{s}$；$R_{1\rho}$ 上界 $42\ \mu\text{s}$) | I69 在双态间埋藏/暴露切换；与 S89 相比 67/92 酰胺峰位移显著；$K_d$ 提升 ~10 倍 |
| **开关变体 `I89` (+$\text{Ca}^{2+}$ holo)** | **1.34 Å** (State 1) | 强烈偏向 State 1（仍含残余 State 2 NOE） | — | — | MD 中 $\text{Ca}^{2+}$ 锁死 State 1，未发生跃迁 | Site II 呈标准 EF-hand 配位（D70, D72, S74, T76, E81） |
| **重编程变体 `I89 Y64F` / `I89 K68E`** | 原文未报告 NMR 结构 | 相比 I89 **进一步偏向 State 1** | 原文未报告 | 原文未报告 | 原文未报告 | 精准破坏 State 2 的 Y43–Y64–K68–E81 网络，AF2 pLDDT 升高 |

> [!note] 关于精确布居比例（Population ratio）与自由能差 $\Delta G$ 的诚信说明
> 正文在 Methods 中说明了布居估算假设（以 `I89 + Ca²⁺` 和 `S89 apo` 作为纯态端点并假设各自含 5% 次要态），具体数值汇总于补充材料 `table S6` 与 `table S12`；**本篇 15 页正文 PDF 中未包含 Supplementary Tables 的具体数字**，因此本文不编造各变体的精确百分比布居与具体 $\Delta G$ 数值，统一标注为“原文正文未报告（见 Supplementary Table S6/S12）”。

---

## 4. 全文图表索引与逐图逐 Panel 深度解剖

### 4.1 全文核心图表总索引

| 图号 | 原文页码 | 资产文件路径 | 核心科学主题 | 关键定量/结论亮点 |
| :--- | :--- | :--- | :--- | :--- |
| **Summary Fig.** | Page 1 | `assets/fig0_summary_abstract.webp` | 论文总览示意图 | 双态能量面受活性位点 $\text{Ca}^{2+}$ 与远端变构突变双重调控 |
| **Fig. 1** | Page 3 | `assets/fig1_design_approach.webp` | 通用动态蛋白设计框架与 State 2 单态验证 | 三阶段闭环流程；#6306 NMR vs AF2 RMSD = **0.98 Å** |
| **Fig. 2** | Page 5 | `assets/fig2_allosteric_switch.webp` | 远端位点 89 变构调控与低微秒级快交换 | 67/92 峰位移；S89 (1.31 Å) 单态 vs I89 双态 (1.67 / 1.31 Å)；$R_{1\rho}$ 定位重构区 |
| **Fig. 3** | Page 6 | `assets/fig3_ligand_modulation.webp` | $\text{Ca}^{2+}$ 正构结合调控与亲和力变构耦合 | ~10 倍 $K_d$ 差异（1.6 vs 22 mM @ V71）；holo I89 NMR RMSD = **1.34 Å** |
| **Fig. 4** | Page 8 | `assets/fig4_md_mechanisms.webp` | MD、MutInf 互信息网络与 Frame2seq 重编程 | 2 μs 可逆跃迁；Y64–Y88 vs Y43–Y64–K68–E81；Y64F/K68E 实验验证 |

---

### 4.2 Figure 1 深度解剖：通用三阶段设计框架与 State 2 单态验证

![Figure 1：深度学习引导的动态蛋白通用设计方法及 State 2 验证](../attachments/Zotero/guo2025Deep/fig1_design_approach.webp)

- **Panel A（设计目标概念图）**：以三维自由能面展示双态平衡（State 1 ⇌ State 2）的理想形态，强调通过**配体浓度（正构）**与**远端变构突变（变构）**两种正交输入倾斜能量面，改变两态相对深度。
- **Panel B（三阶段核心流水线）**：
  - **阶段 ①（Specify states）**：基于 LUCS 物理采样生成候选备选骨架 $\rightarrow$ AF2/Rosetta 计算筛选 $\rightarrow$ 酵母展示（稳定性）、NMR（结构）、$\text{Ca}^{2+}$ 滴定（功能）三重实验确证。
  - **阶段 ②（DL guided multi-state design）**：上方散点示意 AF2（Seq2Struct 模型）如何将广阔序列空间聚焦至“单态与动态的边界地带”；下方流程图详细拆解 **In silico mutational scanning**——逐位将 State 2 突回 State 1，若结构未受扰动（No）则保留该容忍突变并合并以提高序列一致性，最终标出带红星 `*` 的**关键状态决定位点**输入 MSD（ProteinMPNN）。
  - **阶段 ③（Modulate equilibrium）**：将多态开关设计送入全原子 MD $\rightarrow$ MutInf 提取关联运动 $\rightarrow$ 定位态特异性残基相互作用 $\rightarrow$ 通过深度似然模型（Frame2seq）计算两态似然变化（一升一降） $\rightarrow$ 实验验证能量面重塑。
- **Panel C（State 1 与 State 2 原子构象对比）**：
  - **上排（浅蓝，State 1 / `1SMG`）**：展示四螺旋束（A, B, C, D）及两个钙位点（Site I, Site II），右图虚线框特写 Site II 呈标准的结合能力态（Binding-competent），配位氧原子精准包络绿色 $\text{Ca}^{2+}$。
  - **下排（深青，State 2 / `#6306`）**：重构螺旋 C 发生剧烈旋转与平移，右图特写显示原 $\text{Ca}^{2+}$ 结合环完全重排并部分转为 $\alpha$-螺旋，配位基团散开指向外部，彻底丧失结合能力（Binding-incompetent）。
- **Panel D（State 2 单态 `#6306` 的 NMR 原子精度验证）**：20 个水相精修 NMR 构象系综（深青）与 AF2 预测模型（灰色）近乎完美重合（不含 loop 的 Cα RMSD $= \mathbf{0.98\ \text{\AA}}$），证明 LUCS + Rosetta 设计的全新非天然构象具有极高结构保真度。

---

### 4.3 Figure 2 深度解剖：单点变构突变（位点 89）驱动双态快交换

![Figure 2：远端变构突变调控的双态快交换平衡与 NMR 动力学验证](../attachments/Zotero/guo2025Deep/fig2_allosteric_switch.webp)

- **Panel A（单点突变开关家族与位点 89 原子机制）**：
  - 顶部给出完整 94 残基序列（含灰色 `1-4 GSHM` 疤痕与红色变构核心位点 **`89 X`**）。
  - 5 个 AF2 预测模型呈现清晰的氨基酸理化梯度：**小极性氢键供/受体（`S, D, E, N`）**全预测为 State 2（粉红）；**`R, Q, M, T`** 呈混合预测；**大体积/疏水残基（`I, A, F, K, L, V, W, Y`）**全预测为 State 1（浅蓝）。
  - 底部 90° 俯视放大图一针见血揭示了触发开关的机械支点：**S89** 侧链羟基与 **Loop III** 主链形成氢键，将 Loop III 拉向中央 Helix D（锁入 State 2）；而 **I89** 庞大的支链疏水基团直接顶撞并把 Loop III 向外推离 Helix D（推向 State 1）。
- **Panel B（2D $^1\text{H}$–$^{15}\text{N}$ HSQC 谱与化学位移差结构映射）**：
  - 叠加 `I89 apo`（深蓝）、`N89 apo`（中蓝）、`S89 apo`（浅蓝）三套谱图。浅蓝椭圆圈出的多个孤立峰呈现教科书级的**三点一线线性排布（I89 $\rightarrow$ N89 $\rightarrow$ S89）**，证实三者共享同一套快交换双态平衡，仅布居权重不同。
  - 右下角将 I89 与 S89 的 $^1\text{H}_N$ 化学位移差 $\Delta\delta_{\text{Hn}}$ 映射至结构：67/92 个酰胺峰发生显著漂移，扰动不仅出现在位点 89 周围，更远距离穿透整个重构区直达 $> 15\ \text{\AA}$ 外的 $\text{Ca}^{2+}$ Site II。
- **Panel C（`S89 apo` NMR 结构验证）**：实验解析的 S89（红）与 AF2 预测（灰）高度一致（Cα RMSD $= \mathbf{1.31\ \text{\AA}}$），底部放大图直接拍到了 S89 与 Loop III 之间的氢键，坐实计算预测。
- **Panel D（`I89 apo` 双态共存的直接结构证据）**：ARTINA 对 I89 的实验 NOE 数据无法收敛至单一构象，输出的前两个候选解分别高度吻合 State 1（Proposal #1，蓝，RMSD $= \mathbf{1.67\ \text{\AA}}$）和 State 2（Proposal #2，洋红，RMSD $= \mathbf{1.31\ \text{\AA}}$）。底部特写锁定了最剧烈翻转的标志性残基 **I69**——在 State 1 中深埋于疏水核（邻近 Y43），在 State 2 中完全翻转暴露于溶剂！
- **Panel E（$^{15}\text{N}$ 在共振 $R_{1\rho}$ 弛豫速率逐残基图谱）**：在 3 kHz 有效自旋锁场下，绝大多数非重构区残基 $R_{1\rho} \approx 9\text{–}11\ \text{s}^{-1}$，而**重构区（53–76）及与其接触的 Helix B/Loop 残基（约 40–45）出现显著跃升（最高达 $18\ \text{s}^{-1}$）**；底部色带对比显示，$R_{1\rho}$ 升高区域与预测的双态间 Cβ–Cβ 接触距离变化（红色热条，最高 $6.0\ \text{\AA}$）高度重合，直接锁定低微秒级（$\tau_{\text{ex}} \le 42\ \mu\text{s}$）化学交换精确发生在设计好的动态区域。

---

### 4.4 Figure 3 深度解剖：$\text{Ca}^{2+}$ 正构调控与 10 倍亲和力变构耦合

![Figure 3：正构配体 Ca2+ 结合对构象平衡的调控与全息结构验证](../attachments/Zotero/guo2025Deep/fig3_ligand_modulation.webp)

- **Panel A（加 10 当量 $\text{Ca}^{2+}$ 的化学位移扰动映射）**：在 I89 结构上着色 $\Delta\delta_{\text{Hn}}$，可见加入 $\text{Ca}^{2+}$ 不仅扰动 Site II，还引起整个重构区及相邻螺旋大范围重排（相比单态 `#6306` 多出约 30 个显著移动的峰）。
- **Panel B（L65 与 N56 的 HSQC 局部放大）**：对比 `apo`（蓝系）与 `+10 equiv. Ca²⁺`（绿系）峰位。无论是 S89、N89 还是 I89，加入 $\text{Ca}^{2+}$ 后峰位均沿黑色箭头**单调地向 State 1 方向滑动**——证明正构配体结合与远端变构突变操纵的是**同一条构象平衡轴**！
- **Panel C（$\text{Ca}^{2+}$ 滴定结合曲线与 $K_d$ 定量）**：追踪 Site II 中两个高分辨残基 **V71（圆点）**与 **D78（三角）**的综合化学位移扰动（CSP）。三条曲线清晰分层：State 1 布居最高的 **I89** 亲和力最强（$K_d = 1.6 \pm 0.2\ \text{mM}$ @ V71，$3.9 \pm 0.2\ \text{mM}$ @ D78），而偏向非结合态 State 2 的 **N89**（$20 \pm 2\ \text{mM}$ / $11.6 \pm 0.4\ \text{mM}$）和 **S89**（$22 \pm 2\ \text{mM}$ / $14.6 \pm 0.4\ \text{mM}$）亲和力显著下降，总体呈现约 **10 倍**的远端变构亲和力调控。
- **Panel D（`I89 + Ca²⁺` holo 态 NMR 结构验证）**：实验解析的 holo I89（紫）与 AF2 State 1 模型（灰）精准重合（不含 loops Cα RMSD $= \mathbf{1.34\ \text{\AA}}$）；右图特写显示 **D70、D72、S74、T76、E81** 精准形成经典 EF-hand 氧配位笼螯合 $\text{Ca}^{2+}$。

---

### 4.5 Figure 4 深度解剖：全原子 MD、MutInf 变构网络与 Frame2seq 理性重编程

![Figure 4：全原子 MD 模拟揭示原子级开关机制与 Frame2seq 重编程验证](../attachments/Zotero/guo2025Deep/fig4_md_mechanisms.webp)

- **Panel A（2 $\mu\text{s}$ 全原子 MD 轨迹对比）**：
  - **上图（$\text{Ca}^{2+}$-free apo I89）**：约在 $0.6\ \mu\text{s}$ 处，重构螺旋相对 State 1 的 Cα RMSD（黑线）由 $\sim 2\ \text{\AA}$ 骤升至 $\sim 4.5\ \text{\AA}$，同时相对 State 2 的 RMSD（蓝线）由 $\sim 5\ \text{\AA}$ 骤降至 $\sim 2\ \text{\AA}$，在无任何偏置势的情况下**自发完成完整构象跃迁**！
  - **下图（+$\text{Ca}^{2+}$ holo I89）**：整段 $2\ \mu\text{s}$ 轨迹中，黑线稳稳锁在 $< 2\ \text{\AA}$，蓝线停在 $\sim 5.5\ \text{\AA}$，$\text{Ca}^{2+}$ 始终稳固结合在 Site II，完美复现配体锁死 State 1 的实验观测。
- **Panel B（MutInf 互信息热图与变构传导走廊）**：
  - 底部热图定量显示重构区（53–76）与 Helix B（40–50）、Loop III（50–58）及 Helix D（80–94，含位点 89）之间存在强烈二面角相关运动（高互信息蓝块，最高 $\sim 1.0\ kT$）。
  - 顶部两视角结构图将高互信息残基（浅蓝球）可视化：它们在疏水核心中连成一条贯穿蛋白的连续链条，把**远端变构位点 89（深蓝）**与 **$\text{Ca}^{2+}$ Site II（绿色）**物理偶联起来。
  - 中间虚线框特写展示了核心的“门控开关（gating step）”：State 1 时 **I69** 占据疏水核而 **Y43** 在外；跃迁至 State 2 时 **I69** 甩向溶剂，**Y43** 顺势切入核心建立新接触。
- **Panel C（双态特异性原子相互作用网络）**：
  - **State 1（左，0 $\mu\text{s}$ 快照，蓝）**：由 **I69 疏水埋藏 + Y64–Y88 $\pi$-$\pi$ 芳香堆积 + I89 低位阻堆积**共同稳定。
  - **State 2（右，1 $\mu\text{s}$ 快照，红）**：I69 暴露后，由 **Y43–Y64–K68–E81 协同氢键与静电盐桥网络**稳定。
- **Panel D–F（三联闭环验证重编程突变 `Y64F` 与 `K68E`）**：
  - **逻辑设计**：`Y64F` 敲除酚羟基，破坏 State 2 中 Y64 与 Y43/E81 的氢键，但保留 State 1 中与 Y88 的 $\pi$-$\pi$ 堆积；`K68E` 将正电改为负电，把 State 2 中 K68–E81 静电吸引逆转为同电排斥，而在 State 1 中位点 68 暴露于溶剂基本呈中性。
  - **Panel D（Frame2seq 零样本打分）**：两突变在 State 1 均为正分（蓝色向上）、在 State 2 均为负分（红色向下，K68E 破坏力更强达 $-4.3$）。
  - **Panel E（AF2 pLDDT 置信度）**：与原 I89（上方重构区呈红紫色低 pLDDT $\sim 70$）相比，引入 `K68E` 或 `Y64F` 后重构区全面变为深蓝色高 pLDDT（$\sim 95$），构象被强烈推向 State 1。
  - **Panel F（2D HSQC 实验终审）**：在 G47、N56、A35、L10 四个探针残基上，化学位移严格遵循 `S89` $\rightarrow$ `I89` $\rightarrow$ `I89 Y64F` $\rightarrow$ `I89 K68E` 的单向推进顺序，其中 `I89 K68E` 推向 State 1 的幅度最大，与 Frame2seq 定量排序分毫不差！

---

## 5. 批判性评估、局限性与未来方向（专家视角）

### 5.1 本研究的三大范式级贡献
1. **攻克“域内重排”硬骨头**：首次证明无需依赖刚体铰链或展开无序，单一结构域内部 $\sim 7\ \text{\AA}$ 的局部螺旋旋转与二级结构转化也能被原子级精准设计。
2. **提出极简高效的“AF2 回复突变降维法”**：将多态设计的组合爆炸问题（37 位点 $\rightarrow$ 25 位点）大幅简化，不仅显著提高 ProteinMPNN 命中率，更天然产出了“高序列同源、单点可调”的变构开关家族，为理性机理研究扫清了多突变背景噪声。
3. **打通“深度学习设计 $\leftrightarrow$ 物理模拟解释 $\leftrightarrow$ 零样本重编程”闭环**：打破了“深度学习能造不能懂、物理力场能懂不能造”的割裂现状，证明三者（AF2/ProteinMPNN/Frame2seq + GROMACS MD/MutInf + 溶液 NMR）在原子相互作用层面高度收敛。

### 5.2 现存局限性与诚实边界
1. **尚未显式控制过渡态能垒（$\Delta G^\ddagger$）**：作者在 Discussion 中明确指出，当前方法只优化了两个端点态（State 1 与 State 2）的序列兼容性，**未对过渡态能垒进行显式建模**；因此低微秒级交换速率（$3\text{–}42\ \mu\text{s}$）是自然涌现的结果，尚不能像“旋钮”一样按需预设为毫秒级或秒级慢开关。
2. **仍依赖天然蛋白作为 State 1 起点**：本篇概念验证是在天然 $\text{Ca}^{2+}$ 结合蛋白 `1SMG` 中“植入”一个从头设计的 State 2，且重塑后 Site II 的 $\text{Ca}^{2+}$ 亲和力从野生型微摩尔级下降至毫摩尔级（$1.6\text{–}22\ \text{mM}$），说明在兼顾双态兼容时仍付出了显著的结合能代价（pre-organization penalty）。完全双态从头设计（结合配体设计工具如 RoseTTAFold All-Atom）将是下一步重点。
3. **多态共存带来的非预期副过程**：CPMG 揭示了 Helix B/Site I 存在独立于重构区的较慢微秒-毫秒交换过程，且 holo I89 在过量 $\text{Ca}^{2+}$ 下仍残留少量 State 2 NOE 约束，提示能量面仍不够“绝对干净”，存在局部残余动力学。

---

## 6. 深度自测题（点击折叠块核对解析）

> [!question] Q1：为什么作者在进行 Position-Tied ProteinMPNN 多态设计之前，要先用 AlphaFold2 对 `#6306` 执行“计算机回复突变扫描（In silico mutational scanning）”？如果不做这一步会有什么后果？
> > [!success]- 点击查看参考解析
> > **核心答案**：这一步是为了**收缩多态序列搜索空间**并**剥离无关背景突变**。
> > 1. 原始重构区及其 10 Å 邻居包含 37 个可设计位点，若全部放开设计，生成的双态序列会与 State 1/2 差异过大，搜索难度陡增。
> > 2. 通过逐位将 `#6306` 突回 `1SMG` 对应氨基酸并保留所有不破坏 State 2（Cα RMSD $< 1.5\ \text{\AA}$）的“容忍”突变，可设计位点被精准压缩至 **25 个**真正决定构象偏好的核心位点及其邻居。
> > 3. 由此生成的开关家族拥有极高的序列一致性（甚至仅在远端位点 89 差一个残基），既大幅提高了双态平衡序列的命中率，又使得后续通过 NMR 与 MD 归因单个残基的变构物理机制成为可能。

> [!question] Q2：在用 ColabFold（AlphaFold2）筛选 10,000 条多态设计序列时，为什么作者特意采用“无 MSA（without MSA generation）”模式？
> > [!success]- 点击查看参考解析
> > 因为本研究的 State 1 骨架源自天然肌钙蛋白 C（`1SMG`），其序列与自然界海量同源 EF-hand 蛋白高度相似。如果开启 MSA 检索，Evoformer 会强行读取天然同源家族的共进化约束，将几乎所有设计序列的预测结果“拉偏”回天然构象 State 1，从而掩盖点突变引发的构象偏好转移；关闭 MSA 后，AF2 仅依靠单序列与内化物理/几何先验进行折叠预测，反而能敏锐捕捉到单点突变（如 S89 vs. I89）导致的构象倾向变化。

> [!question] Q3：为什么 `I89 apo` 的 NMR 结构解析用 ARTINA 无法收敛到单一构象，而 2D $^1\text{H}$–$^{15}\text{N}$ HSQC 谱图却只看到一套单峰（而非两套分裂峰）？这两者矛盾吗？
> > [!success]- 点击查看参考解析
> > **完全不矛盾，恰好互为印证！**
> > - **HSQC 单峰原因**：I89 的构象交换处于**低微秒级快交换区间**（$\tau_{\text{ex}} \approx 3\text{–}42\ \mu\text{s}$），交换速率 $k_{\text{ex}}$ 远大于 State 1 与 State 2 之间的化学位移频率差 $|\Delta\omega|$，因此 NMR 在化学位移维度上只能观测到两态的**布居加权平均单峰**（这也是 I89–N89–S89 呈线性排列的原因）。
> > - **ARTINA 双解原因**：NOE 核奥氏效应与质子间距的 $-6$ 次方（$r^{-6}$）成正比，在快交换系综中，只要 State 1 和 State 2 均有相当布居，两态各自特有的近距离质子对（例如 State 1 中埋藏的 I69 与核心残基的接触，以及 State 2 中 Y43 形成的新接触）都会在 NOESY 谱中产生清晰的交叉峰。任何单一静态构象都无法同时满足这两套空间互斥的 NOE 距离约束，因此 ARTINA 自动分岔输出了分别对应 State 1（1.67 Å）和 State 2（1.31 Å）的两个候选解。

> [!question] Q4：作者如何通过实验和模拟联用，将 `I89` 重构区的构象交换时间尺度精准锁死在 **3–42 $\mu\text{s}$** 区间内？
> > [!success]- 点击查看参考解析
> > 采用了**“实验定上界 + 模拟定下界”**的双重夹逼策略：
> > 1. **上界（$\le 42\ \mu\text{s}$）**：先用 800 MHz $^{15}\text{N}$ 在共振 $R_{1\rho}$ 弛豫色散（自旋锁 1.0–3.0 kHz）结合两点 CPMG（25 Hz vs 2000 Hz），将 Helix B/Site I 的较慢交换过程与重构区的较快过程解耦；通过双时间尺度快交换方程（Eq. 1）在 42–199 $\mu\text{s}$ 网格上全局拟合，确定重构区交换时间常数上界为 $42\ \mu\text{s}$。
> > 2. **下界（$\ge \sim 3\ \mu\text{s}$）**：对累计 $36\ \mu\text{s}$ 的 apo I89 全原子 MD 轨迹构建 5 态马尔可夫状态模型（MSM，lag time $= 200\ \text{ns}$），计算两态间的平均首次通过时间（MFPT）并除以 $2\pi$ 换算为隐含弧度单位，得到交换时间常数下界 $\sim 3\ \mu\text{s}$。

> [!question] Q5：为了将 `I89` 的构象平衡进一步推向 State 1，作者没有去改 $\text{Ca}^{2+}$ 结合位点，而是设计了 `Y64F` 和 `K68E` 两个突变。请简述它们实现“去稳定 State 2 同时不伤 State 1”的原子级策略。
> > [!success]- 点击查看参考解析
> > 这是经典的**“负向设计（Negative Design）”**思维——破坏竞争态（State 2）的特异性稳定网络，同时对目标态（State 1）保持中性：
> > - **`Y64F`**：在 State 2 中，Y64 的酚羟基深度参与 Y43–Y64–K68–E81 氢键网络，突变为 Phe 后失去氢键能力，大幅去稳定 State 2；而在 State 1 中，Y64 主要依靠苯环与 Y88 形成 $\pi$-$\pi$ 堆积，Phe 完美保留该芳香堆积，对 State 1 无害。
> > - **`K68E`**：在 State 2 中，带正电的 K68 与带负电的 E81 形成稳定静电相互作用，突变为带负电的 Glu 后直接转为同电排斥，强烈破坏 State 2（Frame2seq 得分骤降约 $-4.3$）；而在 State 1 中，位点 68 暴露在溶剂表面，电荷反转几乎不影响 State 1 稳定性。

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
