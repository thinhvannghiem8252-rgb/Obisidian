---
title: "Computational design of soluble and functional membrane protein analogues"
tags:
  - Literature/ProteinDesign
authors:
  - "Casper A Goverde"
  - "Martin Pacesa"
  - "Nicolas Goldbach"
  - "Lars J Dornfeld"
  - "Petra E M Balbi"
  - "Sandrine Georgeon"
  - "Stéphane Rosset"
  - "Srajan Kapoor"
  - "Jagrity Choudhury"
  - "Justas Dauparas"
  - "Christian Schellhaas"
  - "Simon Kozlov"
  - "David Baker"
  - "Sergey Ovchinnikov"
  - "Alex J Vecchio"
  - "Bruno E Correia"
journal: "Nature"
year: 2024
published: "2024-06-19"
doi: "10.1038/s41586-024-07601-y"
status: "精读完成"
related: []
collections:
  - "从头蛋白设计/4. 逆向折叠、序列设计与理化性质优化"
citekey: goverde2024Computational
zotero-key: YK7PF6VE
zotero_uri: zotero://select/library/items/YK7PF6VE
---

# Computational design of soluble and functional membrane protein analogues

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YK7PF6VE)
> - **PDF 附件**：[YK7PF6VE.pdf](zotero://open-pdf/library/items/X6HV3HWD)
> - **Citekey**：`@goverde2024Computational`
> - **发表信息**：*Nature* 631, 449–457（Received: 2023-05-03; Accepted: 2024-05-23; Published online: 2024-06-19; DOI: `10.1038/s41586-024-07601-y`）
> - **所属专题**：`从头蛋白设计 / 4. 逆向折叠、序列设计与理化性质优化`
> - **核心代码与权重点**：`AF2seq` 序列设计流水线（[github.com/bene837/af2seq](https://github.com/bene837/af2seq)）、可溶性重训练版逆向折叠权重 **`MPNNsol`**（[github.com/dauparas/ProteinMPNN/tree/main/soluble_model_weights](https://github.com/dauparas/ProteinMPNN/tree/main/soluble_model_weights)）

---

> [!abstract] 一句话核心贡献（TL;DR）
> 本文由 EPFL 的 Bruno E. Correia 团队联合华盛顿大学 David Baker / Justas Dauparas 与 MIT Sergey Ovchinnikov 团队合作发表于 *Nature*（2024）。研究团队提出了 **$\text{AF2}_{\text{seq}}\text{-MPNN}_{\text{sol}}$（俗称 SolubleMPNN 流水线）**：先通过反向传播反转 AlphaFold2 生成高可设计性、低天然序列恢复率的多样化骨架（$\text{AF2}_{\text{seq}}$），再用**严格剔除所有跨膜蛋白后重新训练的 ProteinMPNN（$\text{MPNN}_{\text{sol}}$）**对骨架表面进行“纯水溶性先验”序列重设计。该方法首次在无需任何参数化/对称性约束的条件下，不仅高成功率地从头设计了 Ig-like、$\beta$-barrel、TIM-barrel 等复杂可溶拓扑，更实现了**天然仅存在于细胞膜中的三类整合膜蛋白拓扑（Claudin、菱形蛋白酶 Rhomboid protease、七次跨膜 GPCR）的水溶性类似物从头设计**（单体、无去垢剂可溶、$T_m > 90\,^\circ\text{C}$、5 个高分辨率 X-ray 晶体结构 $\text{RMSD}_{C\alpha} = 0.73\text{–}1.05\text{ Å}$），并进一步通过固定天然功能表位/构象锁定，实现了**保留肠毒素 CpE 结合活性的水溶性 Claudin-1/4**、**嫁接 Ghrelin 受体 ICL3 表位的水溶性 GPCR 嵌合体**，以及**构象特异性结合 $\text{mini-G}_s$ 的激活态/非激活态水溶性腺苷 $\text{A}_{2\text{A}}$ 受体类似物**，实质性拓宽了可溶性蛋白质组的功能折叠空间（functional soluble fold space）。


## 1. 研究背景与核心科学问题

### 1.1 物理直觉：为什么膜蛋白是结构生物学与药物研发的“硬骨头”？

在细胞生命活动中，整合膜蛋白（integral membrane proteins，如 GPCR、离子通道、转运蛋白、紧密连接蛋白 Claudin 等）承担了跨膜信号转导、物质运输与细胞间黏附的核心任务。仅 GPCR 一个超家族，就占据了 **FDA 已批准药物靶点的约 34%**。

然而，膜蛋白在体外研究和药物筛选中面临着根本性的**生物物理困境**：
- **磷脂双分子层的疏水腰带依赖**：与水溶性球蛋白“外亲水、内疏水”的折叠原则相反，整合膜蛋白嵌入磷脂双分子层的跨膜区（transmembrane domain）表面覆盖着一层致密的疏水氨基酸（如 Leu、Ile、Val、Phe、Trp、Ala 等）。例如，本文测得天然 GPCR 模板的表面非极性残基比例高达 **61%**（Fig. 3d）。
- **脱离脂膜即聚集沉淀**：一旦在常规水相缓冲液中表达或纯化，这圈暴露在外的疏水腰带会因强烈的疏水效应迅速发生非特异性聚集与沉淀（inclusion bodies）。
- **高昂的体外稳定化代价**：传统研究必须依赖去垢剂胶束（detergent micelles）、脂质纳米盘（lipid nanodiscs）或脂立方相（LCP）来模拟膜环境 `[背景补充]`，这不仅大幅提高了蛋白表达纯化成本、降低了热稳定性，还严重干扰表面等离子共振（SPR）、生物膜层干涉（BLI）等无标记动力学检测、抗体库筛选以及高分辨率晶体生长。

### 1.2 折叠空间的“天然隔离”与历史瓶颈

作者首先对 **SCOP（Structural Classification of Proteins）数据库**进行了全域拓扑统计（Fig. 1a），揭示了一个震撼的结构生物学事实：
- 水溶性结构域（soluble domains）包含 **31,502** 个代表性条目；
- 跨膜结构域（membrane domains）包含 **1,075** 个**仅存在于膜环境中的独特拓扑**；
- 同时出现在水溶与膜环境中的重叠折叠仅有 **189** 种（例如 $\beta$-barrel 折叠同时存在于水溶性荧光激活蛋白与外膜孔蛋白中）。

> [!question] 本文直击的核心科学问题
> 1. **基础物理问题**：那些仅在细胞膜中出现的复杂拓扑（如 4 次跨膜的 Claudin、6 次跨膜的菱形蛋白酶、7 次跨膜的 GPCR），究竟是因为存在某种“内在结构禁忌”而无法在水中稳定存在，还是仅仅因为自然进化没有探索过它们的水溶性序列空间？
> 2. **工程与方法学瓶颈**：早期物理/经验方法（如 Rosetta 能量函数驱动的 KcsA 钾通道水溶化、DeGrado 团队对磷脂受纳蛋白的改造、以及张曙光团队基于经验替换的 QTY code 等）只能在近天然序列上做局部表面突变，往往需要繁琐的参数化约束或大量湿实验筛选，且**简单把表面疏水残基换成极性/带电残基常常导致折叠崩塌**（因为表面残基之间的局部氢键、静电网络与螺旋堆积密不可分）。深度生成模型能否建立一种**通用、无需手工规则、同时保留天然功能表位与特定构象状态**的膜蛋白水溶化从头设计范式？

![膜蛋白疏水腰带依赖与 SolubleMPNN 表面重塑机制](../attachments/Zotero/goverde2024Computational/concept1_hydrophobic_belt_mpnnsol.webp)

> [!tip] 原理插图导读（自制插图 1：为什么膜蛋白难溶，以及 SolubleMPNN 如何“改写表面先验”）
> - **左栏（Native Membrane Protein）**：天然七次跨膜 GPCR 依赖磷脂双分子层屏蔽其外周约 61% 的非极性疏水腰带；一旦脱离去垢剂进入水相，疏水表面立即引发聚集沉淀。
> - **中栏（SolubleMPNN Training）**：常规 ProteinMPNN 见过大量跨膜蛋白晶体/电镜结构，因此在看到 7-TM 骨架时会“条件反射”地还原出疏水跨膜表面；而 $\text{MPNN}_{\text{sol}}$ 仅通过**在训练数据集中彻底剔除带跨膜注释的 PDB 编码**，强迫图神经网络学习“纯水溶性蛋白表面先验（pure soluble surface prior）”。
> - **右栏（Soluble Membrane Analogue）**：面对同一套 7-TM 骨架，$\text{MPNN}_{\text{sol}}$ 在保留内部疏水堆积核心的同时，将原本朝向脂双层的外表面重塑为高度亲水的极性/带电表面，使蛋白在水相中以无去垢剂单体的形式稳定存在，热变性温度 $T_m > 90\,^\circ\text{C}$。


## 2. 全文图表与核心资产索引

为便于系统查阅与交叉印证，下表汇总了本文全部 **6 张主图（Main Figures）**、**10 张扩展数据图（Extended Data Figures）** 与 **2 张扩展数据表（Extended Data Tables）** 的核心内容与关键定量结论。

| 图表编号 | 标题 / 主题 | 核心内容与关键定量结论 | 对应原图文件 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | 折叠空间概览与计算设计流水线 | SCOP 数据库统计（31,502 可溶 / 1,075 膜特有 / 189 重叠）；$\text{AF2}_{\text{seq}}\text{-MPNN}$ 流水线示意图；与 X-ray/Backrub/MD 相比，$\text{AF2}_{\text{seq}}$ 显著降低核心与表面序列恢复率、大幅提升序列新颖性（$e\text{-value}$）。 | `assets/fig1_fold_space_pipeline.webp` |
| **Fig. 2** | 复杂可溶拓扑的实验表征 | IGF（3SD2）、BBF（6D0T）、TBF（5BVL）三类高复杂度拓扑的序列新颖性、SEC-MALS、变温 CD 谱与熔解曲线；TBF_24 晶体结构（1.34 Å，$\text{RMSD}_{C\alpha}=0.80\text{ Å}$，$\text{RMSD}_{\text{fa}}=2.12\text{ Å}$）。 | `assets/fig2_complex_folds_char.webp` |
| **Fig. 3** | 膜蛋白水溶性类似物的实验表征 | 6 类目标折叠在 SCOP 中的 TM-score 分布；Claudin（4P79）、Rhomboid protease（3ZEB）、GPCR（6FFI）结构；$\text{AF2}_{\text{seq}}$ / MPNN / $\text{MPNN}_{\text{bias}}$ / $\text{MPNN}_{\text{sol}}$ 在表面疏水率与可溶表达率上的决定性对比；CLF_4、RPF_9、GLF_18 的 SEC-MALS 与 CD 表征（均 $T_m > 90\,^\circ\text{C}$）。 | `assets/fig3_membrane_analogues_char.webp` |
| **Fig. 4** | 膜蛋白水溶性类似物的 X-ray 晶体结构 | CLF_4（2.80 Å，$\text{RMSD}_{C\alpha}=0.73\text{ Å}$）、RPF_9（1.50 Å，$\text{RMSD}_{C\alpha}=0.97\text{ Å}$）、GLF_32（1.85 Å，$\text{RMSD}_{C\alpha}=0.88\text{ Å}$）与设计模型/天然模板叠合，以及分子亲脂势（MLP）表面由疏水（黄）向亲水（蓝）的显著翻转。 | `assets/fig4_xray_structures_mlp.webp` |
| **Fig. 5** | 水溶性 Claudin 类似物的功能化 | 固定胞外功能表位设计人源 Claudin-1/4 流水线；BLI 测得对肠毒素 CpE 的亲和力（CLN1_14: $8.1\,\mu\text{M}$，CLN1_18: $3.2\,\mu\text{M}$，CLN4_20: $0.3\,\mu\text{M}$）；SEC-MALS 证实 cCpE 解聚 CLN4_20 寡聚体；CLN4_20-cCpE-COP2 Fab-Nb 四元复合物 4.16 Å 冷冻电镜结构（PDB 9BEI）。 | `assets/fig5_functional_claudins.webp` |
| **Fig. 6** | 水溶性 GPCR 类似物的功能化 | ① 序列嫁接 Ghrelin 受体 ICL3 表位至 GLF 骨架（GGC 系列），SPR 测得抗体结合 $K_d = 145\text{–}789\text{ nM}$，点突变完全消除结合；② 腺苷 $\text{A}_{2\text{A}}$ 受体激活态（aGLF，5G53）与非激活态（iGLF，3VGA）构象特异性设计，固定相同 G 蛋白结合位点与 DRY 基序，仅 aGLF 特异性结合 $\text{mini-G}_s\text{-414}$，R102A 突变消除结合。 | `assets/fig6_functional_gpcrs.webp` |
| **ED Fig. 1** | TIM-barrel 骨架扰动与高斯噪声对比 | 对比 X-ray/Backrub/MD/$\text{AF2}_{\text{seq}}$ 的输入与预测 $\text{RMSD}_{C\alpha}$；向骨架加高斯噪声（0.0–1.0 Å）虽可降低序列恢复率，但以 pLDDT 暴跌和结构偏离（RMSD 飙升）为代价。 | 扩展数据图（见正文精析） |
| **ED Fig. 2** | GPCR 骨架（6FFI）扰动方法计算分析 | 仅对天然/微扰骨架运行 ProteinMPNN 时，AF2 单序列模式无法预测出目标 GPCR 折叠（高 RMSD、低 pLDDT）；唯独 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 组合可实现低 RMSD、高 pLDDT 重折叠。 | 扩展数据图（见正文精析） |
| **ED Fig. 3** | 相对接触序（RCO）与序列长度复杂度评估 | 本文设计的 6 类目标折叠（尤其 GLF、CLF、TBF、BBF）在 RCO 与长度维度上显著高于既往从头设计蛋白，逼近天然复杂蛋白区域。 | 扩展数据图（见正文精析） |
| **ED Fig. 4** | BBF 序列保守性与 TBF_24 逐残基 RMSD | BBF 在甘氨酸扭结（glycine kink）处高保守，其余位点高度多样；TBF_24 晶体 vs 设计模型全长 $\text{RMSD}_{C\alpha}=0.80\text{ Å}$，vs 天然 5BVL 为 $2.06\text{ Å}$。 | 扩展数据图（见正文精析） |
| **ED Fig. 5** | GLF_18 X-ray 晶体结构与 MLP 表面 | GLF_18（PDB 8OYX，2.11 Å）vs 设计模型 $\text{RMSD}_{C\alpha}=1.05\text{ Å}$、$\text{RMSD}_{\text{fa}}=1.54\text{ Å}$；vs 天然 GPCR $\text{RMSD}_{C\alpha}=3.08\text{ Å}$；表面由疏水转为亲水。 | 扩展数据图（见正文精析） |
| **ED Fig. 6** | CLF_4 与 RPF_9 逐残基骨架 RMSD 分布 | CLF_4 vs 天然模板偏差主要在胞外 $\beta$-sheet；RPF_9 vs 天然模板偏差主要在残基 35–42 的第一个胞外环（天然位于水-膜界面），但晶体与设计模型高度吻合。 | 扩展数据图（见正文精析） |
| **ED Fig. 7** | GLF 序列保守性分析与晶体逐残基 RMSD | 设计的 GLF 缺失天然 GPCR 高度保守的 DRY（残基 26–28）、(N/D)PxxY（残基 225–227）及跨膜脯氨酸富集基序，证明算法摆脱了进化偏置。 | 扩展数据图（见正文精析） |
| **ED Fig. 8** | 功能化人源 Claudin-1/4 表征与 Cryo-EM 质控 | CLN1_14（序列相似度 62%，$T_m = 44\,^\circ\text{C}$）与 CLN1_18（相似度 54%，$T_m = 77\,^\circ\text{C}$）的热稳定性权衡；CLN4_20 寡聚分子量 4.86 MDa；Cryo-EM 局部分辨率、GSFSC 曲线（4.16 Å @ FSC=0.143）及取向分布热图。 | 扩展数据图（见正文精析） |
| **ED Fig. 9** | 非激活态 iGLF 生物物理与 SPR 表征 | iGLF_2、iGLF_12、iGLF_13（序列相似度 25–26%，单体 MW 32.2–34.9 kDa，典型 $\alpha$-螺旋 CD 谱）对 0–25 $\mu\text{M}$ $\text{mini-G}_s$ 均无结合。 | 扩展数据图（见正文精析） |
| **ED Fig. 10** | 激活态 aGLF 及其点突变体表征 | aGLF_3、aGLF_6、aGLF_9（单体 MW 31.9–34.4 kDa）均结合 $\text{mini-G}_s$；点突变体 aGLF_3_R102A（DRY 基序）、aGLF_6_Q181R、aGLF_9_A205E 均维持单体与螺旋折叠，但结合活性消失或显著受损。 | 扩展数据图（见正文精析） |
| **ED Table 1** | 5 个 X-ray 晶体结构的衍射数据收集与精修统计 | TBF_24 (8OYS, 1.34 Å)、CLF_4 (8OYV, 2.80 Å)、RPF_9 (8OYW, 1.50 Å)、GLF_18 (8OYX, 2.11 Å)、GLF_32 (8OYY, 1.85 Å) 完整晶胞参数、$R_{\text{work}}/R_{\text{free}}$、$B$-factor 与键长/键角偏差。 | 详见第 5.3 节完整数据表 |
| **ED Table 2** | CLN4_20/cCpE/COP-2/Nb Cryo-EM 统计表 | PDB 9BEI / EMDB 44479；200 kV Glacios 2，1,848,208 初始颗粒 $\to$ 21,296 最终颗粒，Map 分辨率 4.16 Å（FSC 0.143），MolProbity 2.35，Ramachandran favored 90.73%。 | 详见第 6.1 节完整数据表 |


## 3. 核心方法学深挖：$\text{AF2}_{\text{seq}}\text{-MPNN}_{\text{sol}}$ 流水线与数学原理

### 3.1 工程直觉：为什么不能只用 ProteinMPNN，也不能只用 $\text{AF2}_{\text{seq}}$？

在深入公式之前，先理解这个两阶段耦合流水线（Fig. 1b）为何缺一不可：
1. **单用 $\text{AF2}_{\text{seq}}$（反转 AlphaFold2）的缺陷**：虽然梯度下降反转 AF2 可以生成全新的、高度可设计且表面偏亲水的骨架，但直接用 AF2 梯度优化得到的序列往往过拟合于 AF2 的内部能量景观（所谓“对抗性序列”），导致**湿实验表达率与可溶性极低**（Fig. 3e 中，仅用 $\text{AF2}_{\text{seq}}$ 设计的 CLF 和 GLF 可溶表达数几乎为 **0**，RPF 仅 1 个）。
2. **单用 ProteinMPNN（固定天然晶体骨架）的缺陷**：ProteinMPNN 在天然晶体骨架上会产生高达 ~50%（疏水核心区甚至 **70–90%**，见 Fig. 1d）的天然序列恢复率，难以跳出天然进化局部极小值；且在复杂的膜蛋白（如 GPCR）天然或微扰骨架上直接运行 ProteinMPNN，得到的序列在 **AF2 单序列模式（single-sequence mode）下甚至无法预测回目标结构**（Extended Data Fig. 2c,d）。如果靠给骨架粗暴加高斯噪声来强行降序列恢复率，虽然恢复率下降了，但 pLDDT 断崖式下跌、预测 RMSD 飙升（Extended Data Fig. 1c–f）。
3. **单用标准 ProteinMPNN 做膜蛋白水溶化的致命缺陷**：标准 ProteinMPNN 的训练集包含大量跨膜蛋白。当你把一个 7-TM GPCR 骨架喂给标准 ProteinMPNN 时，它根据局部几何上下文“认出”了这是一个跨膜螺旋束，于是顺理成章地把外表面设计成疏水氨基酸（表面非极性残基比例分布均值仍在 ~0.6 附近，甚至高达 0.9+，Fig. 3d）。即便通过脚本强行给极性氨基酸加采样偏置、给丙氨酸加负偏置（$\text{MPNN}_{\text{bias}}$），效果依然十分有限（Fig. 3d,e）。
4. **破局之招——$\text{AF2}_{\text{seq}}$ 造新骨架 + $\text{MPNN}_{\text{sol}}$ 重塑水溶表面**：
   - $\text{AF2}_{\text{seq}}$ 充当**高可设计性骨架生成器**：它对目标拓扑做温和而物理自洽的骨架重构，彻底打破天然核心堆积密码，使后续序列恢复率降至极低（核心与表面均显著低于 30–40%，Fig. 1d），同时保证骨架处于 AF2 单序列可预测的“高可设计性流形”上。
   - $\text{MPNN}_{\text{sol}}$（SolubleMPNN）充当**纯水溶性序列解码器**：通过在训练阶段**干净利落地剔除所有跨膜蛋白 PDB**，模型从未见过“暴露在外的疏水腰带”，因此无论输入多么复杂的跨膜骨架，它都只能用“球状水溶性蛋白的物理规则”（表面极性/带电残基 + 局部氢键/盐桥网络 + 紧密疏水核心）去解码序列！

```mermaid
flowchart LR
    A["目标结构模板<br/>(PDB X-ray / AF2 补全缺失区)"] --> B["Stage 1: AF2seq 梯度下降<br/>(500 轮 / 0 recycle / 单序列模式)<br/>Soft Starts 提高收敛率"]
    B --> C["AF2 重预测 (3 recycles)<br/>+ AMBER 力场弛豫"]
    C --> D["高可设计性全新骨架<br/>(打破天然核心序列记忆)"]
    D --> E["Stage 2: MPNNsol 序列重设计<br/>(剔除跨膜 PDB 训练, 噪声 0.1/0.2 Å)<br/>每骨架生成 2 条序列, 屏蔽 Cys"]
    E --> F["Stage 3: AF2 单序列重折叠<br/>(3 recycles + AMBER 弛豫)"]
    F --> G{"硬核多维过滤<br/>TM-score > 0.80 (RPF > 0.75)<br/>pLDDT > 80 (RPF > 75)<br/>BLAST e-value > 0.1"}
    G -->|通过| H["最终水溶性候选设计<br/>(大肠杆菌表达 / SEC-MALS / CD / X-ray)"]
    G -->|淘汰| I["丢弃"]
```

![固定功能表位+SolubleMPNN重设计+AF2单序列过滤流水线](../attachments/Zotero/goverde2024Computational/concept2_af2seq_mpnnsol_pipeline.webp)

> [!tip] 原理插图导读（自制插图 2：功能化水溶性膜蛋白类似物的四步闭环设计流水线）
> - **Step 1（Fix Functional Motif）**：以人源 Claudin-4 或腺苷 $\text{A}_{2\text{A}}$ 受体为例，先锁定负责生物活性的天然结构模体（品红色加锁区域，如 Claudin 的胞外 $\beta$-sheet 肠毒素结合域，或 GPCR 的胞内 G 蛋白结合口袋与 DRY 基序）。
> - **Step 2（AF2seq Backbone Generation）**：在锁定功能区（或引入结合伴侣如 $\text{mini-G}_s$）的上下文中，通过 $\text{AF2}_{\text{seq}}$ 的复合损失函数（FAPE + distogram + pLDDT + pTM）迭代更新 PSSM，生成多样化的从头骨架。
> - **Step 3（MPNNsol Sequence Redesign）**：利用仅在可溶蛋白上训练的消息传递图神经网络 $\text{MPNN}_{\text{sol}}$，在保持功能位点氨基酸身份不变的前提下，将非固定的跨膜螺旋表面重设计为高度亲水的极性表面。
> - **Step 4（AF2 Single-Sequence Filtering）**：所有候选序列经 AF2 单序列模式重折叠与 AMBER 弛豫，通过结构保真度（$\text{TM-score} > 0.8$）、局部置信度（$\text{pLDDT} > 80$）与序列新颖性（$\text{BLAST } e\text{-value} > 0.1$）三道漏斗筛选，输出可在水相中直接结合肠毒素 CpE 或 $\text{mini-G}_s$ 的功能化类似物。

### 3.2 Methods 硬核算法细节逐项拆解

#### 1. 目标结构模板准备（Design target preparation）
所有 6 个基础拓扑模板均取自 PDB，并对缺失/无序区进行了精细预处理：
- **复杂可溶折叠**：Ig-like fold（IGF，PDB `3SD2`）、$\beta$-barrel（BBF，PDB `6D0T`）、TIM-barrel（TBF，PDB `5BVL`）。
- **膜蛋白折叠**：Claudin（CLF，PDB `4P79`）、Rhomboid protease（RPF，PDB `3ZEB`）、GPCR（GLF，PDB `6FFI`，代谢型谷氨酸受体 5 mGlu5 晶体结构）。
- **缺失区与融合蛋白处理**：由于 TBF、Claudin、GPCR 晶体结构存在缺失残基，作者以晶体结构为模板用 AF2 补全；Claudin 的无序区（残基 34–40）替换为 **3 个甘氨酸（GGG）linker**，GPCR 的无序区（残基 875–896）替换为 **5 个甘氨酸（GGGGG）linker**，并移除了原晶体中用于辅助结晶的**内溶素结构域（endolysin domain，残基 679–838）**。

#### 2. $\text{AF2}_{\text{seq}}$ 复合损失函数与梯度下降机制
$\text{AF2}_{\text{seq}}$ 优化的核心是一个四项加权复合损失函数：
$$\mathcal{L} = W_{\text{FAPE}} L_{\text{FAPE}} + W_{\text{dist}} L_{\text{dist}} + W_{\text{pLDDT}} L_{\text{pLDDT}} + W_{\text{pTM}} L_{\text{pTM}}$$
其中各分量定义与本文采用的超参数权重如下：
- **$L_{\text{FAPE}}$（Frame Aligned Point Error，$W_{\text{FAPE}} = 1.0$）**：量化预测结构与目标模板之间 $C_\alpha$ 原子的局部参考系对齐 $L_2$ 距离误差，主导全局与局部几何保真。
- **$L_{\text{dist}}$（Distogram loss，$W_{\text{dist}} = 0.5$ 或 $0$）**：对非甘氨酸残基计算 $C_\beta$ 距离图（甘氨酸计算 $C_\alpha$ 距离图）的交叉熵损失；**初始轨迹设为 $0.5$，在“Soft Starts”重播轨迹时关闭（设为 $0$）**以释放骨架多样性。
- **$L_{\text{pLDDT}}$（局部置信度损失，$W_{\text{pLDDT}} = 0.2$）**：定义为 $1 - \text{pLDDT}(C_\alpha)$，惩罚低置信度区域。
- **$L_{\text{pTM}}$（全局置信度损失，$W_{\text{pTM}} = 0.2$）**：基于 predicted TM-score 的全局折叠置信度惩罚项。

**序列初始化与梯度更新细节**：
- **二级结构偏置初始化**：为加速收敛，初始序列根据目标模板的二级结构赋值——$\alpha$-螺旋填 **Ala (A)**、$\beta$-折叠填 **Val (V)**、环区（loop）填 **Gly (G)**；每条轨迹再随机突变 **10%** 的位点以引入多样性。
- **五模型集成反向传播**：采用 AF2 `model_5_ptm` 网络配置运行全部 5 个 AF2 模型（禁用 MSA 和模板，**0 recycles**，单序列模式）。将损失反向传播至 one-hot 编码输入，得到 $5 \times 20 \times N$ 误差梯度张量（$N$ 为序列长度），对 5 个模型取平均得到 $20 \times N$ 均值梯度。
- **PSSM 更新与离散解码**：使用 **ADAM 优化器**以归一化均值梯度更新 $20 \times N$ 的位置特异性打分矩阵（PSSM），经 `softmax` 转为氨基酸概率分布，再通过 `argmax` 取出每个位点概率最高的氨基酸作为下一轮输入。**全程屏蔽半胱氨酸（Cysteine masked）**，避免二硫键错配导致体外折叠困难。每条轨迹执行 **500 轮**梯度下降（全部运行在单张 **NVIDIA Tesla V100 32 GB GPU** 上）。
- **Soft Starts（软启动）策略**：由于 Claudin、Rhomboid protease 和 GPCR 并非所有初始轨迹都能收敛，作者从已收敛的成功轨迹中抽样序列、引入随机突变，同时关闭 $L_{\text{dist}}$，作为新轨迹的起点（soft starts），显著提高了复杂膜蛋白骨架的收敛率。

#### 3. $\text{MPNN}_{\text{sol}}$（SolubleMPNN）的训练与推理配置
- **训练数据集过滤**：基于 2021 年 8 月 2 日的 PDB 蛋白组装体（X-ray 或 Cryo-EM，分辨率 $< 3.5\text{ Å}$，残基数 $< 10,000$），训练流程与原版 ProteinMPNN 完全一致，**唯一修改是彻底剔除所有带跨膜蛋白注释的 PDB 代码**（具体剔除的 PDB 总数原文未在正文中报告，完整列表与权重公开于 GitHub）。
- **噪声水平与解码设置**：$\text{MPNN}_{\text{sol}}$ 训练了两个不同骨架高斯噪声版本的权重（**$0.1\text{ Å}$** 与 **$0.2\text{ Å}$**）。推理时，对每个 $\text{AF2}_{\text{seq}}$ 生成并经 AF2（3 recycles）+ AMBER 弛豫后的骨架，**不添加输入噪声、屏蔽半胱氨酸**，生成 **2 条**序列。
- **对照基线**：
  - `MPNN`（vanilla）：原版 ProteinMPNN（$0.1\text{ Å}$ 噪声权重）。
  - `MPNN_bias`：基于官方 `submit_example_8.sh` 修改，对极性氨基酸施加正采样偏置、对丙氨酸施加负采样偏置。

#### 4. 严格的 *in silico* 过滤与量化指标定义
所有重设计序列经 **AF2 单序列模式（3 recycles）+ AMBER 力场弛豫**重新预测结构后，按以下三重硬阈值筛选：
1. **结构保真度**：TM-score（TM-align 计算）$> 0.80$（Rhomboid protease 因轨迹 TM-score 略低，放宽至 $> 0.75$）。
2. **结构置信度**：$\text{pLDDT} > 80$（Rhomboid protease 放宽至 $> 75$）。
3. **序列新颖性**：对 NCBI RefSeq 非冗余数据库（2022-10-01，最大命中 1,000）执行 Protein BLAST，要求最近邻 **$e\text{-value} > 0.1$**（Fig. 2b/3c 图中以红色虚线标出 $0.05$ 显著性阈值）。
- **表面疏水残基比例（Fraction of surface hydrophobics）**：用 Rosetta `layer selector` 定义表面残基为 $\text{SASA} > 40\text{ Å}^2$，统计其中非极性氨基酸集合 `{G, P, A, V, I, L, M, F, Y, W}` 占全部表面残基的比例。
- **相对接触序（RCO）**：在二级结构层面（DSSP 注释），计算序列间隔 $> 4$ 且空间距离 $< 8\text{ Å}$ 的二级结构残基对的平均序列间距（Extended Data Fig. 3）。


## 4. 逐图解剖（一）：折叠空间与复杂可溶拓扑验证（Fig. 1 & Fig. 2）

### 4.1 Fig. 1 解剖：SCOP 折叠鸿沟与 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 序列探索能力

![Fig. 1 | 折叠空间分布与计算设计流水线](../attachments/Zotero/goverde2024Computational/fig1_fold_space_pipeline.webp)

- **Panel a（SCOP 折叠空间韦恩图）**：直观展示了水溶性结构域（蓝色，31,502）与膜结构域（红色，1,075）之间的巨大结构壁垒，二者交集仅 189 个。左侧列出水溶代表（Ig-like、TIM-barrel），交集区为 $\beta$-barrel，右侧为典型的膜特有拓扑 GPCR。
- **Panel b（$\text{AF2}_{\text{seq}}\text{-MPNN}$ 集成流水线）**：上行展示了从序列 $\to$ AF2 结构预测 $\to$ ProteinMPNN 序列采样 $\to$ 多维筛选（r.m.s.d.、Confidence、Sequence diversity） $\to$ 最终设计的端到端流程；下行放大了三个核心计算引擎：梯度下降更新 PSSM、基于 $N/C_\alpha/C$ 主链原子的消息传递图神经网络自回归解码、以及结构/置信度/多样性评估面板。
- **Panel c（序列新颖性 $e$-value 对比）**：以 TIM-barrel（PDB `5BVL`）为测试基准，对比直接对天然 X-ray 骨架、Rosetta Backrub 扰动骨架、分子动力学（MD）轨迹骨架运行 ProteinMPNN，与 $\text{AF2}_{\text{seq}}$ 及 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 的 BLAST $e$-value。前三者的 $e$-value 集中在 $10^{-60}$ 至 $10^{-20}$（高度同源于天然序列），而 $\text{AF2}_{\text{seq}}$ 与 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 跃升至 $10^{-4}$ 至 $10^{3}$ 区间，彻底摆脱天然同源性。
- **Panel d（核心 vs 表面序列恢复率）**：揭示了新颖性的真正来源——X-ray/Backrub/MD + MPNN 在疏水核心（Core，蓝色）的序列恢复率高达 **60–92%**（表面约 30%）；而 $\text{AF2}_{\text{seq}}$ 与 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 将核心恢复率压低至 **~10–40%**、表面压低至 **~10–25%**。结合 Extended Data Fig. 1 可知，这种新颖性源于 $\text{AF2}_{\text{seq}}$ 生成的**全新但高可设计性的骨架模板**，而非破坏物理合理性的随机噪声。

### 4.2 Fig. 2 解剖：无约束从头设计三大高复杂度可溶折叠（IGF / BBF / TBF）

![Fig. 2 | 复杂蛋白质拓扑的实验表征](../attachments/Zotero/goverde2024Computational/fig2_complex_folds_char.webp)

在挑战膜蛋白之前，作者先在三类长期令传统从头设计头疼的高接触序复杂拓扑（Extended Data Fig. 3）上验证了“零参数/零对称约束”流水线的威力：
- **Panel a & b（三类目标拓扑与序列新颖性）**：Ig-like 折叠（IGF，`3SD2`，双层 $\beta$-sheet 易因边缘链聚集）、$\beta$-barrel（BBF，`6D0T`，8 条反平行 $\beta$-strand 构成精确氢键闭环，传统需手工设计甘氨酸扭结/$\beta$-鼓包/色氨酸角）、TIM-barrel（TBF，`5BVL`，$(\beta\alpha)_8$ 长程平行 $\beta$-桶，传统需四重对称约束）。Panel b 显示绝大多数设计（尤其 $\text{AF2}_{\text{seq}}\text{-MPNN}$）的 $e$-value 远高于 0.05 红线，无天然序列同源性。
- **Panel c（IGF_10 表征）**：测试 19 个设计，**7 个可溶、4 个呈单分散峰**。IGF_10 预测与目标叠合 $\text{TM-score} = 0.90$、$\text{RMSD}_{C\alpha} = 1.23\text{ Å}$；SEC-MALS 实测单体分子量 **8.8 kDa**；CD 谱在 216 nm 呈现典型 $\beta$-sheet 负峰，从 20 °C 升温至 90 °C 几乎完全不变性（$T_m > 90\,^\circ\text{C}$）。
- **Panel d（BBF_16 表征）**：测试 25 个设计，**6 个折叠良好、呈单体且高热稳定**。BBF_16 的 $\text{TM-score} = 0.77$、$\text{RMSD}_{C\alpha} = 2.88\text{ Å}$，SEC-MALS 实测单体分子量 **12.0 kDa**，CD 212 nm 熔解曲线直至 90 °C 依然平坦。Extended Data Fig. 4a–c 显示设计在甘氨酸扭结（glycine kink）位点自然涌现出高 Gly 保守性，而其余经验规则并非必需。
- **Panel e & f（TBF_24 表征与 1.34 Å 高分辨率晶体结构）**：测试 25 个设计，**5 个呈单体、折叠良好且高热稳定**。值得注意的是，本文设计的是**非对称 TIM-barrel**（利于未来容纳复杂不对称酶活性中心），TBF_24 实测分子量 **19.2 kDa**，CD 222 nm 直至 90 °C 保持稳定。作者解析了 TBF_24 的 **1.34 Å** X-ray 晶体结构（PDB `8OYS`）：尽管相对原始对称模板 `5BVL` 偏离了 $\text{RMSD}_{C\alpha} = 2.06\text{ Å}$，但**晶体结构与计算设计模型的 $\text{RMSD}_{C\alpha}$ 仅 $0.80\text{ Å}$，全原子 $\text{RMSD}_{\text{fa}}$ 仅 $2.12\text{ Å}$**（Panel f 放大图可见核心与外周侧链构象几乎逐原子重合）。


## 5. 逐图解剖（二）：膜蛋白水溶性类似物的设计、表征与晶体验证（Fig. 3 & Fig. 4）

### 5.1 Fig. 3 解剖：$\text{MPNN}_{\text{sol}}$ 的决定性突破与三类膜拓扑水溶化

![Fig. 3 | 膜蛋白水溶性类似物的实验表征](../attachments/Zotero/goverde2024Computational/fig3_membrane_analogues_char.webp)

- **Panel a（SCOP 结构相似性基准）**：用 FoldSeek 将 6 个目标折叠在 SCOP 数据库中做穷举 TM-score 检索（虚线 0.5 为同拓扑阈值）。可见 IGF 和 TBF 仅在水溶库中有高于 0.5 的同源折叠，BBF 跨越水溶与膜库，而 **GLF（GPCR）、CLF（Claudin）、RPF（Rhomboid protease）在水溶 SCOP 库中没有任何 TM-score > 0.5 的结构**（纯膜特有拓扑）。
- **Panel b（三类膜蛋白目标架构）**：清晰标示细胞外（Extracellular）与细胞内（Intracellular）朝向：
  - **Claudin（`4P79`）**：4 次跨膜 $\alpha$-螺旋束 + 胞外 $\beta$-sheet，负责上皮/内皮细胞紧密连接（tight junctions）的选择性通透，是极具潜力的肿瘤治疗靶点。
  - **Rhomboid protease（`3ZEB`）**：6 次跨膜 $\alpha$-螺旋 + 复杂结构化环区与长程接触，天然含膜内埋藏的 Ser-His 催化二联体。
  - **GPCR（`6FFI`）**：经典的 7 次跨膜 $\alpha$-螺旋束，包含大量非局部相互作用。
- **Panel c（序列新颖性）**：CLF、RPF、GLF 在四种方法下生成的序列绝大多数 $e$-value $> 0.05$；其中 CLF 设计相对天然序列的一致性（sequence identity）**低于 13%**（最近邻 $e$-value $< 0.063$）。
- **Panel d（表面疏水残基比例——全篇最核心的机制证据）**：以 GLF（GPCR）为例，天然 GPCR 的表面非极性残基比例为 **0.61**（红色虚线）：
  - `AF2seq`：表面疏水率极低（集中于 ~0.15–0.20），但湿实验表达率几乎为零（见 Panel e）；
  - `MPNN`（原版）：表面疏水率飙升回 **0.50–0.90**，直接“复原”了膜蛋白疏水腰带；
  - `MPNN_bias`（人工偏置）：分布极宽（~0.20–0.75），仅略有改善；
  - **`MPNN_sol`（SolubleMPNN）**：一举将表面疏水率稳定压低至 **~0.15–0.35**，完美兼具极低表面疏水性与 ProteinMPNN 卓越的本地堆积与可表达性！
- **Panel e（湿实验可溶性表达柱状图）**：对比三种方法在 CLF、RPF、GLF 上的可溶表达数（实心柱）与不可溶数（空心柱）：
  - **$\text{AF2}_{\text{seq}}$**：CLF 0/10、RPF 1/7、GLF 0/12（几乎全军覆没）；
  - **$\text{MPNN}_{\text{bias}}$**：CLF 1/10、RPF 7/10、GLF 6/8（在 CLF 上依然惨败）；
  - **$\text{MPNN}_{\text{sol}}$**：总体统计（正文报告）**CLF 10/13 可溶（76.9%）**，进一步表征 5 个中 **3 个为折叠单体（2 个 $T_m > 90\,^\circ\text{C}$）**；**RPF 13/15 可溶（86.7%）**，进一步表征 5 个中 **3 个为折叠单体（全部 3 个 $T_m > 90\,^\circ\text{C}$）**；**GLF 36/56 可溶（64.3%）**，挑选表达量最高的 10 个进一步表征，**9 个为单分散单体，全部 10 个呈典型 $\alpha$-螺旋 CD 谱且 $T_m > 90\,^\circ\text{C}$**！
- **Panel f–h（代表性设计的生物物理表征）**：
  - **CLF_4**（Panel f）：$\text{TM-score} = 0.82$，$\text{RMSD}_{C\alpha} = 3.83\text{ Å}$（AF2 预测 vs 天然模板），SEC-MALS 单体分子量 **22.8 kDa**，CD 208 nm 熔解曲线显示 $T_m > 90\,^\circ\text{C}$。
  - **RPF_9**（Panel g）：$\text{TM-score} = 0.78$，$\text{RMSD}_{C\alpha} = 5.40\text{ Å}$，SEC-MALS 单体分子量 **21.3 kDa**，CD 222 nm 显示 $T_m > 90\,^\circ\text{C}$。
  - **GLF_18**（Panel h）：$\text{TM-score} = 0.86$，$\text{RMSD}_{C\alpha} = 2.75\text{ Å}$，SEC-MALS 单体分子量 **26.9 kDa**，CD 222 nm 显示极强的 $\alpha$-螺旋信号且 $T_m > 90\,^\circ\text{C}$。

### 5.2 Fig. 4 解剖：原子级精度的 X-ray 晶体结构与表面亲脂势翻转

![Fig. 4 | 膜蛋白水溶性类似物的 X-ray 晶体结构](../attachments/Zotero/goverde2024Computational/fig4_xray_structures_mlp.webp)

光有 CD 和 SEC-MALS 还不足以证明“真的折成了跨膜拓扑”，作者直接砸出了 **4 个膜蛋白水溶性类似物的高分辨率 X-ray 晶体结构**（加上 TBF_24 共 5 个晶体结构）：
- **CLF_4（Panel a–c，PDB `8OYV`，2.80 Å）**：
  - 晶体 vs 设计模型：$\text{RMSD}_{C\alpha} = \mathbf{0.73\text{ Å}}$，全原子 $\text{RMSD}_{\text{fa}} = \mathbf{1.28\text{ Å}}$（Panel a 放大图可见胞外 $\beta$-sheet 与跨膜四螺旋核心侧链精准吻合）；
  - 晶体 vs 天然 Claudin 模板：$\text{RMSD}_{C\alpha} = 3.63\text{ Å}$，偏差主要集中在胞外 $\beta$-sheet 区域（Extended Data Fig. 6a,b）；
  - 分子亲脂势（MLP，Panel c）：天然 CLF 表面大片呈金黄色（疏水），而 CLF_4 的四根螺旋表面彻底翻转为蓝绿色（亲水）。
- **RPF_9（Panel d–f，PDB `8OYW`，1.50 Å）**：
  - 晶体 vs 设计模型：$\text{RMSD}_{C\alpha} = \mathbf{0.97\text{ Å}}$，全原子 $\text{RMSD}_{\text{fa}} = \mathbf{1.83\text{ Å}}$；
  - 晶体 vs 天然 Rhomboid 模板：$\text{RMSD}_{C\alpha} = 5.67\text{ Å}$，主要偏差来自第一个胞外环（残基 35–42，Extended Data Fig. 6c,d），因为该环在天然蛋白中嵌于水-膜界面；
  - 分子亲脂势（Panel f）：跨膜表面由疏水（黄）显著转变为亲水（蓝）。
- **GLF_32（Panel g–i，PDB `8OYY`，1.85 Å）与 GLF_18（Extended Data Fig. 5，PDB `8OYX`，2.11 Å）**：
  - 经典七次跨膜螺旋束被完美复现！GLF_32 晶体 vs 设计模型 $\text{RMSD}_{C\alpha} = \mathbf{0.88\text{ Å}}$、$\text{RMSD}_{\text{fa}} = \mathbf{1.39\text{ Å}}$（正文四舍五入写作 1.40 Å）；GLF_18 晶体 vs 设计模型 $\text{RMSD}_{C\alpha} = \mathbf{1.05\text{ Å}}$、$\text{RMSD}_{\text{fa}} = \mathbf{1.54\text{ Å}}$；
  - 对比天然 GPCR 模板，GLF_18 与 GLF_32 的整体 $\text{RMSD}_{C\alpha}$ 分别为 $3.08\text{ Å}$ 与 $3.51\text{ Å}$；
  - **突破进化保守基序（Extended Data Fig. 7a–c）**：令人惊叹的是，水溶性 GLF 序列中**完全不含天然 A 类 GPCR 高度保守的序列特征**——包括胞内第一环的 **DRY 基序**（残基 26–28）、TM7 的 **(N/D)PxxY 基序**（残基 225–227）以及跨膜脯氨酸富集区！这直接证明：许多进化上高度保守的残基是为“构象开关与信号转导功能”服务的，而非维持 7-TM 折叠本身的物理必需条件。

> [!warning] 精读勘误提示（原文细微印刷笔误）
> 细读原文可发现三处轻微的编辑笔误，阅读时切勿被误导：
> 1. **正文第 6 页（p.454）**在描述 RPF_9 表面性质时误写为 *"showed significantly increased **hydrophobicity** on the transmembrane surface"*，实际应为 **hydrophilicity（亲水性）**（Fig. 4f 图像及 Fig. 4 图注均明确证实疏水性显著降低、极性显著升高）。
> 2. **Fig. 4b, e, h 图注**文字误重复为 *"superimposed on the design model (grey)"*，实际图像图例明确标注灰色为 **Target fold (X-ray)**（天然模板），a/d/g 才是与设计模型叠合。
> 3. **Methods 第 12 页**在定义核心/表面残基时误将两者都写成 *"less than 20 Å² SASA"*，表面残基应为 $> 20\text{ Å}^2$ SASA。

### 5.3 五大 X-ray 晶体结构完整统计汇总（整合 Extended Data Table 1）

| 设计名称 | 对应拓扑 | PDB ID | 空间群 | 分辨率 (Å) | $R_{\text{work}} / R_{\text{free}}$ | vs 设计模型 $\text{RMSD}_{C\alpha}$ (Å) | vs 设计模型 $\text{RMSD}_{\text{fa}}$ (Å) | vs 天然模板 $\text{RMSD}_{C\alpha}$ (Å) | 平均蛋白 $B$-factor ($\text{Å}^2$) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **TBF_24** | TIM-barrel (可溶) | `8OYS` | $P\,2_1\,2_1\,2_1$ | 1.34 (1.39–1.34) | 0.1673 / 0.1885 | **0.80** | 2.12 | 2.06 | 28.5 |
| **CLF_4** | Claudin (4-TM) | `8OYV` | $P\,1$ | 2.80 (2.90–2.80) | 0.2725 / 0.3168 | **0.73** | 1.28 | 3.63 | 97.7 |
| **RPF_9** | Rhomboid protease (6-TM) | `8OYW` | $P\,2_1\,2_1\,2_1$ | 1.50 (1.55–1.50) | 0.1967 / 0.2159 | **0.97** | 1.83 | 5.67 | 38.6 |
| **GLF_18** | GPCR (7-TM) | `8OYX` | $P\,1$ | 2.11 (2.19–2.11) | 0.2021 / 0.2500 | **1.05** | 1.54 | 3.08 | 53.5 |
| **GLF_32** | GPCR (7-TM) | `8OYY` | $P\,2_1\,2_1\,2_1$ | 1.85 (1.92–1.85) | 0.1936 / 0.2379 | **0.88** | 1.39 | 3.51 | 41.1 |


## 6. 逐图解剖（三）：从“结构类似物”迈向“功能化类似物”（Fig. 5 & Fig. 6）

仅仅做出“长得像膜蛋白的空壳”还不够，药物筛选与抗体发现要求这些水溶性类似物**能以天然构象精确执行分子识别与构象特异性结合**。作者用三个递进式工程案例展示了三条功能化路径。

### 6.1 Fig. 5 解剖：人源 Claudin-1 / Claudin-4 水溶化、肠毒素 CpE 结合与 Cryo-EM 结构

![Fig. 5 | 水溶性 Claudin 类似物的功能化](../attachments/Zotero/goverde2024Computational/fig5_functional_claudins.webp)

- **设计策略与关键技巧（Panel a & Methods）**：
  - 由于人源 Claudin-1 和 Claudin-4 缺乏高分辨率实验结构，作者先用 AF2（开启 MSA + 模板）预测其结构；随后在 $\text{AF2}_{\text{seq}}$ 与重预测阶段启用 `model_1_ptm`（模型 1 和 2）并传入**去除序列与侧链信息的纯骨架模板**（因为野生型胞外区无法在单序列模式下被 AF2 准确预测）。
  - 两种成功策略：① 仅重设计跨膜表面（约占全长 **40%** 序列，如 CLN1_14 保留 62% 天然序列相似度）；② 重设计整个跨膜区包括疏水核心（约占全长 **60%** 序列，如 CLN1_18 与 CLN4_20 保留 54% 相似度）。
- **BLI 结合动力学与差异化亲和力（Panel b–e）**：
  - 将 His 标签水溶性 Claudin 固定于 NiNTA 传感器，检测其与无标签产气荚膜梭菌肠毒素（*Clostridium perfringens* enterotoxin, **CpE**，0.05–5.00 $\mu\text{M}$）的结合。
  - 实测亲和力精准复现了天然膜蛋白的受体选择性（天然 Claudin-4 是 CpE 高亲和力受体，Claudin-1 为低亲和力受体）：
    - **CLN1_14**：$K_d = \mathbf{8.1\,\mu\text{M}}$（快结合/快解离，120 s）；
    - **CLN1_18**：$K_d = \mathbf{3.2\,\mu\text{M}}$（120 s）；
    - **CLN4_20**：$K_d = \mathbf{0.3\,\mu\text{M}}$（慢解离，延长至 300 s）。
  - **稳定性与天然序列保留比例的权衡（Extended Data Fig. 8a–d）**：保留更多天然序列的 CLN1_14（62% 相似度）熔解温度降至 **$T_m = 44\,^\circ\text{C}$**，而重设计更多跨膜核心的 CLN1_18（54% 相似度）则维持了高热稳定性 **$T_m = 77\,^\circ\text{C}$**！这为未来功能化设计指明了关键工程规律：**在保留最小必要功能表位的前提下，尽可能让 $\text{MPNN}_{\text{sol}}$ 优化跨膜核心，能换取巨大的热稳定性红利**。
- **模拟肠道紧密连接解聚机制（Panel f–i）**：
  - SEC-MALS 显示，单独的 **CLN4_20** 在溶液中自组装成高阶可溶性寡聚体（约 **4.86 MDa**，Extended Data Fig. 8b）；
  - 当加入 $1\times$ 或 $4\times$ 摩尔过量的 CpE 羧基端结合域（**cCpE**，MW 14.7 kDa）后，大分子寡聚峰显著解体，转化为均一的 **1:1 CLN4_20–cCpE 异源二聚体（MW = 48.4–48.9 kDa）**！这完美重现了 CpE 在哺乳动物肠道中破坏紧密连接 Claudin 高阶寡聚体的致病机制。
- **4.16 Å 冷冻电镜结构验证（Panel j–k & Extended Data Table 2）**：
  - 为增大分子量以利于单颗粒 Cryo-EM，作者将 CLN4_20 与 cCpE、COP-2 Fab 及抗 Fab 纳米抗体（Nb）组装成四元复合物（1:1.2:1，再加 1.3 倍 Nb，200 kV Glacios 2 采集 1,159 段电影，1,848,208 初始颗粒精修至 21,296 最终颗粒），解析出 **4.16 Å（GSFSC 0.143）** 电镜密度图（PDB `9BEI`，EMDB `44479`，模型分辨率 4.6 Å，MolProbity 2.35，Ramachandran favored 90.73%）。
  - 密度拟合证实：CLN4_20 的整体折叠与结合 cCpE 的分子界面与天然膜结合型 Claudin-4–cCpE 复合物高度一致（设计模型 $\text{RMSD}_{C\alpha} = 2.14\text{ Å}$）。

### 6.2 Fig. 6 解剖：GPCR 表位嫁接与构象特异性（激活态 vs 非激活态）设计

![Fig. 6 | 水溶性 GPCR 类似物的功能化](../attachments/Zotero/goverde2024Computational/fig6_functional_gpcrs.webp)

作者用两种截然不同但高度互补的策略，攻克了 GPCR 的功能化难题：

#### 策略一：天然表位序列嫁接（Ghrelin 受体 ICL3 $\to$ GLF 骨架，Panel a–d）
- **设计流程（Panel a）**：用 FoldSeek 在 PDB 中搜索与已设计好的水溶性 GLF 骨架高度匹配的天然 GPCR（TM-score 阈值筛选），将 **Ghrelin（胃饥饿素）受体连接 TM5 与 TM6 的胞内第三环（ICL3）** 序列直接嫁接到 GLF 骨架对应区域，再用 AF2 单序列模式筛选 $\text{pLDDT} > 90$ 且高 TM-score 的嵌合体（GLF–ghrelin chimera, **GGC**）。
- **Pull-down 与 SPR 定量验证（Panel b–d）**：
  - 初筛 16 个嵌合体中，**9 个**在 pull-down 实验中结合 ICL3 特异性抗体 Fab（PDB `6KO5`）；
  - SPR（Biacore 8K，CM5 芯片固定抗体，注入 0.1 nM–18 $\mu\text{M}$ 嵌合体）测得 4 个代表性设计的精确亲和力：**GGC_4 ($K_d = 145\text{ nM}$)**、**GGC_13 ($406\text{ nM}$)**、**GGC_5 ($415\text{ nM}$)**、**GGC_6 ($789\text{ nM}$)**；
  - **严格阴性对照**：未嫁接表位的空骨架（GLF_18、GLF_32）以及关键表位点突变体（`GGC_4_R174A`、`GGC_4_D176A`、`GGC_13_D176A`）的 $K_d$ 均为 **N.D.（无结合）**，证实识别高度特异。

#### 策略二：构象特异性“状态锁定”设计（腺苷 $\text{A}_{2\text{A}}$ 受体激活态 vs 非激活态，Panel e–h）
这是全篇最具想象力的实验之一：GPCR 的核心功能在于受配体调控发生跨膜螺旋 **TM6 向外旋转位移**（激活态 vs 非激活态 $\text{RMSD}_{C\alpha} = 3.7\text{ Å}$），从而暴露胞内 G 蛋白结合口袋。
- **精妙的对照设计（Panel e & Methods）**：
  - 分别以腺苷 $\text{A}_{2\text{A}}$ 受体的**激活态（PDB `5G53`，结合 $\text{mini-G}_s$）**与**非激活态（PDB `3VGA`）**为模板，**在两种状态中固定完全相同的序列长度、完全相同的 G 蛋白接触残基以及高度保守的 DRY 基序**！
  - **关键工程技巧（Methods）**：作者发现，如果不放结合伴侣，单独设计激活态无法得到高置信度构象（因为激活态本身是高能亚稳态）；因此**在激活态的 $\text{AF2}_{\text{seq}}$ 梯度下降与预测过程中显式引入了 $\text{mini-G}_s$ 蛋白作为模板/伴侣**，成功诱导骨架锁定在激活构象！
- **SPR 构象开关验证（Panel f–h & Extended Data Figs. 9–10）**：
  - 表征了 3 个组成型非激活态（`iGLF_2`, `iGLF_12`, `iGLF_13`，序列相似度 25–26%，单体 MW 32.2–34.9 kDa）与 3 个组成型激活态（`aGLF_3`, `aGLF_6`, `aGLF_9`，序列相似度 24–25%，单体 MW 31.9–34.4 kDa），所有设计均为单分散折叠 $\alpha$-螺旋单体。
  - 将纯化的 **$\text{mini-G}_s\text{-414}$** 固定于 SPR 芯片，注入 0、5、15、25 $\mu\text{M}$ 水溶性 GPCR 类似物：
    - **所有非激活态 iGLF（如 `iGLF_12`，Panel f）**：完全无结合信号；
    - **所有激活态 aGLF（如 `aGLF_3`，Panel g）**：呈现清晰的浓度依赖性结合（注：由于结合/解离动力学极快呈方波形，**精确 $K_d$ 原文未报告**）；
    - **DRY 基序及结合面点突变验证（Panel h & ED Fig. 10d）**：将保守 DRY 基序中的精氨酸突变为丙氨酸（`aGLF_3_R102A`）后，蛋白依然保持完整单体与螺旋结构，但对 $\text{mini-G}_s$ 的结合**彻底消失**；结合口袋外围突变（`aGLF_6_Q181R`、`aGLF_9_A205E`）同样显著削弱或破坏了结合！


## 7. 转化价值全景与批判性审视（Red-Team Review）

### 7.1 水溶性膜蛋白类似物的生物医药转化价值

![水溶性膜蛋白类似物在药物筛选、抗体发现与结构生物学中的转化价值](../attachments/Zotero/goverde2024Computational/concept3_translational_value.webp)

> [!tip] 原理插图导读（自制插图 3：从“不可成药/难筛选”到“即插即用”水溶性靶点平台）
> - **核心枢纽**：大肠杆菌可溶表达、无去垢剂稳定存在、且能锁定在特定激活/非激活构象的水溶性功能化膜蛋白类似物。
> - **转化支柱 1（小分子与药物筛选）**：可直接固定于 BLI/SPR 生物传感器芯片进行高通量无标记动力学筛选（$K_d, k_{\text{on}}, k_{\text{off}}$），并借助激活态/非激活态构象锁定实现**偏向性激动剂或变构抑制剂**的精准筛选。
> - **转化支柱 2（抗体与生物药发现）**：作为高产量、构象保真的可溶性抗原，直接用于动物免疫、B 细胞分选及噬菌体/酵母/mRNA 展示库淘选，彻底绕过全细胞或脂质体淘选的高背景噪音痛点（尤其针对 Claudin 等肿瘤靶点与 GPCR 胞外环）。
> - **转化支柱 3（结构生物学与机理研究）**：无需去垢剂胶束或纳米盘即可实现 1.3–2.8 Å 高分辨率 X-ray 结晶与低背景噪音单颗粒 Cryo-EM 解析，加速构效关系（SAR）与分子机制研究。

### 7.2 深度批判性审视：局限性、边界条件与未解之谜

站在计算结构生物学与蛋白质工程的“红队（Red-Team）”视角，本文虽具里程碑意义，但仍有若干关键局限需要在实际应用（尤其是工业界药物研发）中保持清醒：

1. **静态“构象锁定” vs 动态“跨膜变构信号”**：
   - 本文成功设计了组成型激活态（aGLF）和组成型非激活态（iGLF），但二者是**两个不同序列的静态构象锁死体**，尚不能像天然 GPCR 那样由同一条序列响应胞外小分子激动剂结合、动态驱动跨膜螺旋构象翻转并偶联胞内 G 蛋白。实现“水溶性动态变构开关（allosteric switch）”仍是下一代设计的核心挑战。
2. **功能保留比例与热稳定性的固有张力**：
   - Claudin-1 的对比实验（CLN1_14 保留 62% 天然序列 $\to T_m = 44\,^\circ\text{C}$ vs CLN1_18 保留 54% $\to T_m = 77\,^\circ\text{C}$）清晰暴露了一个工程天花板：若目标需要同时保留大面积天然胞外配体结合口袋与复杂动态环区（如某些正构小分子深埋在跨膜核心的 GPCR），可重设计的残基比例受限，可能导致水溶化后热稳定性急剧下降或无法折叠。
3. **复杂胞外环与水-膜界面区的保真度挑战**：
   - RPF_9 与天然 Rhomboid 蛋白酶的 $\text{RMSD}_{C\alpha}$ 达到 $5.67\text{ Å}$，偏差集中在天然嵌于水-膜界面的第一个胞外环；且本文**并未对 Rhomboid protease 保留 Ser-His 催化二联体进行水溶性酶活验证**（膜内蛋白酶底物本身为疏水跨膜螺旋，水溶化后底物识别与催化微环境是更深层的难题）。
4. **$\text{AF2}_{\text{seq}}$ 的计算瓶颈与对模板的依赖**：
   - 梯度下降反转 AF2 属于迭代优化方法（每条轨迹 500 轮，需 V100 GPU 耗时运行，且复杂膜蛋白需 Soft Starts 辅助收敛）；对于缺乏 AF2 单序列可预测性的天然胞外区（如 Claudin-1/4），仍需传入去序列的骨架模板。随着 RFdiffusion、ESM3、BoltzDesign 等新一代扩散/生成模型的发展，未来有望以更低算力成本与 $\text{MPNN}_{\text{sol}}$ 结合 `[背景补充]`。
5. **原文未报告的关键工艺信息**：
   - 正文及 Methods 未报告各水溶性类似物在大肠杆菌中的**具体纯化收率（mg/L 培养液）**、长期储存稳定性（如冻融/加速聚集测试），也未给出 aGLF 与 $\text{mini-G}_s$ 的精确解离常数 $K_d$（因快速动力学无法拟合）以及 $\text{MPNN}_{\text{sol}}$ 训练集中被剔除的跨膜 PDB 精确条目数（仅提供 GitHub 列表）。


## 8. 实验室实战速查：如何在你的项目中复用 SolubleMPNN？

> [!important] 工程落地 Checklist
> 如果你计划在自己的靶点（例如难表达膜蛋白、跨膜肿瘤抗原或易聚集疏水界面）上应用本文策略：
> 1. **仅需表面水溶化（骨架已有，不追求极低序列一致性）**：可直接下载官方 `soluble_model_weights`（$0.1\text{ Å}$ 或 $0.2\text{ Å}$ 噪声权重），锁定关键表位/活性位点（`fixed_positions`），屏蔽半胱氨酸（`omit_AA="C"`），对跨膜表面及非功能核心进行 $\text{MPNN}_{\text{sol}}$ 采样，再用 AF2/ESMFold 单序列复核。
> 2. **需彻底跳出天然序列或提升复杂拓扑单序列可折叠性**：务必先用 $\text{AF2}_{\text{seq}}$（或现代扩散骨架微调 `[背景补充]`）生成低核心恢复率的新骨架，再接 $\text{MPNN}_{\text{sol}}$。
> 3. **锁定亚稳态（如激活态受体）**：在骨架生成与序列设计阶段，**显式将稳定该构象的结合伴侣（如 $\text{mini-G}_s$、纳米抗体或小分子配体上下文）纳入复合物条件中**，避免骨架自发弛豫回低能非激活态。
> 4. **平衡功能与稳定性**：优先采用“**固定最小必要表位 + 重设计整个跨膜核心与表面（~60% 序列）**”策略，而非仅替换暴露表面（~40%），以兼顾高亲和力与高 $T_m$。


## 9. 深度自测与思考题（点击展开解析）

> [!success]- 自测题 1：为什么在标准 ProteinMPNN 中简单施加“极性氨基酸正偏置（$\text{MPNN}_{\text{bias}}$）”无法达到 $\text{MPNN}_{\text{sol}}$ 的水溶化效果？
> **参考解析**：
> 标准 ProteinMPNN 在训练时见过大量跨膜蛋白，其学到的条件概率分布 $P(\text{seq} \mid \text{backbone})$ 在面对 4-TM/7-TM 螺旋束几何特征时，会强烈倾向于输出疏水表面，且内部与表面残基的耦合权重是按“膜环境”协同优化的。推理阶段生硬地给极性残基加对数偏置（logit bias）会破坏残基间的局部协同堆积与氢键网络，导致表面疏水率下降有限（Fig. 3d 分布极宽）且可溶表达率低（例如 CLF 仅 1/10 可溶，Fig. 3e）。相反，$\text{MPNN}_{\text{sol}}$ 通过**在训练源头剔除所有跨膜 PDB**，让模型重新学习一整套自洽的“水溶性表面极性网络 + 疏水核心堆积”联合分布，从而将表面非极性比例稳定压低至 ~0.15–0.35，大幅提升可溶表达率（CLF 10/13、RPF 13/15、GLF 36/56）。

> [!success]- 自测题 2：在 $\text{AF2}_{\text{seq}}\text{-MPNN}$ 流水线中，为什么直接对天然晶体骨架（或加高斯噪声/Backrub/MD 扰动后的骨架）跑 ProteinMPNN 不够，必须前置 $\text{AF2}_{\text{seq}}$？
> **参考解析**：
> Fig. 1c,d 与 Extended Data Figs. 1–2 提供了三重证据：① 在天然/Backrub/MD 骨架上直接用 ProteinMPNN，核心序列恢复率高达 60–92%，生成的序列与天然蛋白高度同源（$e$-value $10^{-60}$ 至 $10^{-20}$），难以探索新序列空间；② 如果靠向骨架加高斯噪声（0.1–1.0 Å）强行降恢复率，会导致骨架物理几何失真，AF2 重预测的 pLDDT 暴跌、RMSD 急剧升高；③ 对于 GPCR（6FFI）等复杂折叠，仅用 ProteinMPNN 重设计天然/微扰骨架得到的序列在 AF2 单序列模式下**无法预测回目标结构**。而 $\text{AF2}_{\text{seq}}$ 生成的是处于 AF2 高可设计性流形上的全新骨架，既把核心与表面序列恢复率同时压低，又保证了后续 MPNN 序列的高单序列可折叠性与高湿实验成功率。

> [!success]- 自测题 3：水溶性 GPCR 类似物（GLF_18 / GLF_32）缺失了天然 A 类 GPCR 极度保守的 DRY 与 (N/D)PxxY 基序，却依然以 $< 1.05\text{ Å}$ 的精度折叠成 7-TM 螺旋束，这说明了什么生物物理原理？
> **参考解析**：
> Extended Data Fig. 7 表明，自然界中高度保守的 DRY（ICL1）与 (N/D)PxxY（TM7）基序以及跨膜脯氨酸富集区，**并非维持七次跨膜螺旋束折叠热力学稳定性的必要结构约束，而是自然进化为满足“跨膜构象变化与 G 蛋白信号激活功能”所施加的功能约束**。当移除功能需求仅优化折叠稳定性时，深度生成模型能够找到完全不同的、热稳定性极高（$T_m > 90\,^\circ\text{C}$）的非天然序列解。这也反向印证了在 Fig. 6e–h 中，一旦需要恢复 G 蛋白结合功能，就必须显式固定 DRY 基序（将其中的 R102 突变为 A 会彻底消除 $\text{mini-G}_s$ 结合）。

> [!success]- 自测题 4：比较 CLN1_14（$T_m = 44\,^\circ\text{C}$）与 CLN1_18（$T_m = 77\,^\circ\text{C}$）的实验结果，这对功能化膜蛋白水溶化设计有何直接指导意义？
> **参考解析**：
> CLN1_14 采用了“仅重设计跨膜表面（约 40% 序列）”的策略，保留了 62% 的天然序列相似度，其对 CpE 的亲和力为 $8.1\,\mu\text{M}$，但热稳定性大幅下降至 $T_m = 44\,^\circ\text{C}$；而 CLN1_18 采用了“重设计整个跨膜区包括疏水核心（约 60% 序列）”的策略，保留 54% 天然序列相似度，不仅亲和力更优（$3.2\,\mu\text{M}$），热稳定性更是跃升 $33\,^\circ\text{C}$ 至 $T_m = 77\,^\circ\text{C}$。这说明**天然膜蛋白的跨膜核心堆积是与疏水膜环境及表面残基协同演化的**，只换表面不重排核心会留下大量亚稳堆积与能量挫折；在固定必要功能表位的前提下，放开整个跨膜核心由 $\text{MPNN}_{\text{sol}}$ 协同重设计，才能同时实现高亲和力与高热稳定性。

> [!success]- 自测题 5：在设计构象特异性水溶性腺苷 $\text{A}_{2\text{A}}$ 受体（激活态 aGLF vs 非激活态 iGLF）时，作者遇到的最大计算障碍是什么？他们是如何解决的？
> **参考解析**：
> 最大的计算障碍在于：**GPCR 的激活态（TM6 外旋暴露胞内口袋）在没有结合伴侣时属于热力学高能亚稳态**，单独以激活态模板进行 $\text{AF2}_{\text{seq}}$ 设计时，无法生成高置信度的激活构象设计。作者的解决方案非常巧妙：在激活态的 $\text{AF2}_{\text{seq}}$ 梯度下降与结构预测过程中，**显式将 $\text{mini-G}_s$ 蛋白作为结合伴侣纳入计算体系**，利用伴侣界面对 TM6 外旋构象的稳定化作用，成功引导序列优化将水溶性骨架“锁死”在激活态（aGLF），从而实现了与非激活态（iGLF）完全相同的固定结合位点序列、却截然相反的 $\text{mini-G}_s$ 结合活性开关。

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
