---
title: "The past, present and future of de novo protein design"
aliases:
  - Yang & Baker 2026 Nature 十年综述
  - 从头蛋白设计的过去、现在与未来
tags:
  - Literature/ProteinDesign
  - DeNovoDesign/AI
  - RFdiffusion
  - ProteinMPNN
  - EnzymeDesign
  - Nature2026
authors:
  - "Wei Yang"
  - "Shunzhi Wang"
  - "Gyu Rie Lee"
  - "Jason Z Zhang"
  - "Alexis Courbet"
  - "David Juergens"
  - "Xinru Wang"
  - "Thomas Schlichthaerle"
  - "Mohamad Abedi"
  - "Robert Ragotte"
  - "Linna An"
  - "Indrek Kalvet"
  - "Sam Pellock"
  - "Ljubica Mihaljevic"
  - "Cameron Glasscock"
  - "Arvind Pillai"
  - "Adam Broerman"
  - "Nathan Ennist"
  - "Ella Haefner"
  - "Nora McNamara-Bordewick"
  - "Ian Haydon"
  - "Lance Stewart"
  - "Gaurav Bhardwaj"
  - "David Baker"
journal: "Nature"
year: 2026
published: "2026-04-29"
doi: "10.1038/s41586-026-10328-7"
status: 精读完成
related:
  - "[[@huang2016Coming]]"
  - "[[@kortemme2024Novo]]"
  - "[[@huettemann2026Programming]]"
  - "[[@listov2024Opportunities]]"
  - "[[@gao2026Novo]]"
collections:
  - "从头蛋白设计/1. 必读综述与全景展望"
citekey: yang2026Present
zotero-key: 48MT2JXL
zotero_uri: zotero://select/library/items/48MT2JXL
---

# The past, present and future of de novo protein design

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/48MT2JXL)
> - **PDF 附件**：[Yang et al. - 2026 - The past, present and future of de novo protein design.pdf](zotero://open-pdf/library/items/LTEIFQYI)
> - **Citekey**：`@yang2026Present`
> - **十年正统前篇**：十年前同一课题组、同一期刊的物理时代总结见 [[@huang2016Coming|Huang, Boyken & Baker (Nature 2016)]]
> - **生态横评对照**：[[@huettemann2026Programming|Huettemann & Kortemme (Molecular Cell 2026)]] · [[@gao2026Novo|Gao et al. (J Transl Med 2026)]]

---

> [!abstract] 文献一句话核心定位与里程碑价值
> **Yang et al. (David Baker 团队, *Nature* Vol. 652, pp. 1139–1152, 2026)** 是蛋白质设计领域在深度生成式 AI 全面爆发后的**“分水岭级”全景综述**。文章以极其清醒的工程与科学视角，首次明确划分了从头蛋白质设计（*de novo* protein design）中**“已接近解决的问题”**（单体折叠、多蛋白自组装体、蛋白质结合剂：核心瓶颈已从“如何设计”转向“设计什么”）与**“尚未攻克的前沿高地”**（高能垒化学反应催化酶、整合结合-构象变化-催化的多态开关与分子纳米机器），并系统勾勒了未来 5–10 年蛋白质工程在医学、合成生物学、可持续材料与人工光合作用中的颠覆性蓝图。

> [!info] 文献元数据与写作分工背景
> - **期刊与出版时间**：*Nature*, Vol. 652, 30 April 2026, pp. 1139–1152（2024-09-16 投稿，2026-02-20 接收，2026-04-29 在线发表），DOI: `10.1038/s41586-026-10328-7`。
> - **核心单位**：华盛顿大学蛋白质设计研究所（IPD, University of Washington）领衔，联合深圳医学科学院生物建筑与生物相互作用研究所（SMART IBABI）、HHMI、NYU、KAIST、UCLA、TUM、Rice 等多家机构。
> - **审稿人信息**：*Nature* 公开致谢 Martin Pacesa（BindCraft 一作）及匿名审稿人。
> - **写作目标（作者自述三重受众）**：① 为大众与跨学科读者提供领域全景；② 鼓励领域外科学家将开源工具（RFdiffusion、ProteinMPNN、结构预测工具）直接应用于自身课题；③ **引导方法开发者聚焦“尚未解决的硬骨头”，而非在“已基本解决的问题”上内卷**。
> - **参考文献规模**：全文共引用 **253 篇** 核心文献（含 10 余篇带编辑点评的里程碑文献），并配套在线补充材料（Supplementary Fig. 1 与 Supplementary Table 1，记录了超过 200 个实验验证结合剂的靶点清单；原文 PDF 正文未直接附带补充表格全文）。

## 1. 全文图表与核心模块索引

为方便快速检索与复习，下表汇总了本文的全部 **4 张主图（Main Figures）**、**1 个专题框注（Box 1）** 以及本笔记配套制作的 **4 张关键技术难点原理插图**：

| 编号与类型 | 原始标题 / 插图主题 | 页码 / 文件路径 | 核心覆盖内容与技术亮点 |
| :--- | :--- | :--- | :--- |
| **Fig. 1**（原图） | Overview of protein design challenges and design of protein folds and assemblies | PDF p. 3 (`assets/fig1_folds_and_assemblies.webp`) | a–k 共 11 个子图：设计闭环流程、RFdiffusion 单体生成轨迹、可溶蛋白（Top7/TIM桶/异源多聚体）、跨膜蛋白、大环肽与非天然氨基酸、对称/准对称/伪对称纳米颗粒、1D纤维/2D晶格/3D晶体 |
| **Fig. 2**（原图） | Design of binding to protein targets | PDF p. 4 (`assets/fig2_protein_binders.webp`) | a–c 共 3 个大类：结合剂扩散轨迹、抗病毒与抗毒素（新冠/流感/艰难梭菌/蛇毒）、抗癌/免疫调控/再生医学/慢性病/无序肽与大环肽结合剂 |
| **Fig. 3**（原图） | Design of small-molecule binders and enzymes | PDF p. 5 (`assets/fig3_small_molecule_binders_and_enzymes.webp`) | a–d 共 4 个大类：RFdiffusion2 酶扩散轨迹（锌金属水解酶）、6 种小分子结合剂、CID 与纳米孔传感器、5 类从头设计酶的活性位点与 $k_{\text{cat}}/K_M$ 数值 |
| **Fig. 4**（原图） | Design of proteins with new functions | PDF p. 6 (`assets/fig4_new_functions_and_future.webp`) | a–c 共 3 个大类：DNA 结合蛋白与 RNA 三级结构扩散、多态开关/分子马达/促进解离定时信号/细胞表面布尔逻辑（LOCKR 与条件细胞因子）、生物矿化与人工光合作用 |
| **Box 1**（框注） | History of designed protein assemblies | PDF p. 7（正文专题解析） | 1980s–2020 物理组装三大路线（参数化方程、刚性融合、对称对接+界面设计）vs. 2020 后深度学习路线（幻觉、强化学习、RFdiffusion + ProteinMPNN + AF2/RF） |
| **Diagram 1**（自制） | 物理能量最小化 vs. 深度生成概率最大化范式跃迁 | `assets/diagram_01_physics_vs_generative_paradigm.webp` | 剖析 $E(x\|s)$ 局部最优盲区 vs. $P(x\|s)$ 隐式负向设计（配分函数 $Z$）及三阶段计算管线的对应演进 |
| **Diagram 2**（自制） | RFdiffusion 结合剂生成、部分扩散优化与 IDR 共扩散诱导契合 | `assets/diagram_02_rfdiffusion_binder_and_idr_induced_fit.webp` | 拆解刚性靶点条件扩散、部分加噪-去噪实现皮摩尔（pM）亲和力精修、无序区域（IDR）序列固定-结构共扩散的诱导契合机制 |
| **Diagram 3**（自制） | RFdiffusion2 序列无关原子基序支架构建与 PLACER 预组织筛选 | `assets/diagram_03_rfdiffusion2_atomic_motif_and_placer.webp` | 拆解从过渡态+催化侧链原子基序（Theozyme）出发构建定制骨架，并用 PLACER 系综预测筛选高度预组织活性位点的完整管线 |
| **Diagram 4**（自制） | 未来十年：多态开关、促进解离、细胞表面逻辑与分子纳米机器 | `assets/diagram_04_multistate_logic_and_nanomachines.webp` | 全景图解双态铰链别构寡聚、别构肽触发促进解离动力学、LOCKR 细胞表面 AND 门与 PD-L1 解笼 IL-21、轴-转子分子机器与可持续材料 |

## 2. 宏大背景与问题阶梯：为什么要“从头”设计蛋白质？

### 2.1 演化时间的错配：自然蛋白的局限与人类的新挑战

自然界经过数亿年自然选择演化出的蛋白质，完成了 DNA/RNA 模板合成、光合作用能量转化、多细胞信号级联等令人惊叹的功能。但作者在开篇（PDF p. 1）指出了一个根本矛盾：**自然选择解决的是远古生物的生存问题，而现代人类面临的是全新挑战**——寿命大幅延长带来的癌症与阿尔茨海默病等退行性疾病，以及全球变暖与环境污染（如塑料降解、碳固定）。我们等不起数百万年的自然演化，因此必须发展**从头蛋白质设计（*de novo* protein design）**：不依赖改造天然蛋白质，而是从第一性原理或生成分布出发，**凭空构建序列与结构均与天然蛋白无关的新蛋白质**。

### 2.2 从头设计的“四级难度阶梯”与成熟度全景

综述按历史攻克顺序与复杂度递进，将从头蛋白质设计划分为四大核心挑战领域（对应 Fig. 1–Fig. 4）。通过通读全文，我们可以绘制如下成熟度全景表：

| 难度阶梯 | 对应图表 | 核心任务 | 当前技术状态（2026 判断） | 关键瓶颈与未解难题 |
| :--- | :--- | :--- | :--- | :--- |
| **L1：单体折叠与多蛋白组装体** | Fig. 1, Box 1 | 从零设计可溶单体、跨膜蛋白、大环肽、纳米笼、1D/2D/3D 周期材料 | **已基本解决（Largely solved）** | 向非天然氨基酸/类药小分子拓展、更大尺度对称破缺与可重构动态材料 |
| **L2：蛋白质靶点结合剂** | Fig. 2 | 针对折叠蛋白、抗体（VHH/scFv）、无序区（IDR）、生物活性肽设计高亲和力结合剂 | **接近解决（Approaching solved）**；超 200 个靶点获实验验证 | 高极性表面靶点的成功率与亲和力仍有提升空间；临床转化、免疫原性评估、确定“该把哪些受体拉在一起”的生物学问题 |
| **L3：小分子结合剂、传感器与催化酶** | Fig. 3 | 结合药物/代谢物、构建 CID/纳米孔传感器、催化化学反应（水解、发光、氧化等） | **取得重大突破（Considerable progress）**；水解酶 $k_{\text{cat}}/K_M$ 已达 $10^4$–$2.2\times 10^5\ \text{M}^{-1}\text{s}^{-1}$ | **高能垒反应与低活性底物**的高效催化；多步骤反应中间体切换；非天然辅因子精准组装 |
| **L4：多态动态系统与分子纳米机器** | Fig. 4 | 蛋白-核酸（DNA/RNA）设计、别构开关、逻辑门控细胞治疗、化学燃料驱动纳米机器、人工光合与生物矿化 | **早期前沿（Next 5–10 years frontier）** | **整合“结合 + 构象变化 + 催化”多模态耦合**；化学燃料驱动的定向循环做功；新型高通量功能筛选方法 |

```mermaid
flowchart LR
    A["L1: 单体折叠与自组装体<br/>(Top7, TIM桶, 纳米笼, 2D/3D晶格)<br/>状态: 基本解决"] --> B["L2: 蛋白质结合剂<br/>(抗病毒, 抗毒素, 受体调控, IDR)<br/>状态: 接近解决 (>200靶点)"]
    B --> C["L3: 小分子结合剂与催化酶<br/>(RFdiffusion2 + PLACER预组织)<br/>状态: 低能垒反应取得突破"]
    C --> D["L4: 多态开关与分子纳米机器<br/>(LOCKR逻辑, 轴-转子, 人工光合)<br/>状态: 未来5-10年核心前沿"]
    D -.-> E["终极范式: 多模态耦合<br/>(结合 + 构象变化 + 催化 + 燃料驱动)"]
```

## 3. 方法论的范式大迁移：从物理能量最小化到深度生成概率模型

这是本综述最富洞见、也是计算生物学初学者最容易一知半解的核心章节（PDF pp. 2–3, 5, 7）。

### 3.1 物理直觉 vs. 硬核数学：为什么“高概率”比“低能量”更本质？

> [!tip] 物理直觉：为什么 Rosetta 的低能量设计有时会“翻车”？
> 想象你在茫茫山脉中找一个能稳定停住小球的山谷（目标折叠结构 $x^*$）。
> - **物理力场派（如 Rosetta）**就像一个只盯着你选定山谷测海拔高度的工程师：它拼命把山谷 $x^*$ 挖得很深（降低能量 $E(x^*|s)$），但它**看不见十公里外有没有一个更深的“错误折叠深渊” $x_{\text{decoy}}$**。一旦存在更低的替代构象，蛋白在试管里就会错误折叠或聚集——这就是经典蛋白质设计中最棘手的**负向设计（Negative Design）盲区**。
> - **深度学习概率派（如 AlphaFold2 / RFdiffusion）**则像一张通过学习整个 PDB 宇宙画出的**全局地形概率图**：它最大化的是条件概率 $P(x^*|s)$。因为所有可能构象的概率之和必须等于 1，**目标结构 $x^*$ 要想获得极高概率，其他所有竞争构象 $x' \neq x^*$ 的概率就必须同时被压低**！换言之，概率建模**天然隐式地完成了全局负向设计**。

**硬核数学表述**（依据原文第 2 页核心论述并结合统计力学配分函数给出形式化表达 `[背景补充]`）：

1. **物理力场时代（1990s–2020, Rosetta）**：基于 Anfinsen 热力学假说（天然折叠态位于序列的全局自由能极小值），计算给定全原子坐标 $x$ 与序列 $s$ 时的复合能量函数：
   $$E_{\text{Rosetta}}(x, s) = w_{\text{vdW}} E_{\text{vdW}} + w_{\text{hb}} E_{\text{H-bond}}(\vec{r}, \theta, \phi) + w_{\text{elec}} E_{\text{elec}} + w_{\text{tor}} E_{\text{torsion}} + w_{\text{solv}} E_{\text{solvation}}$$
   原文特别指出：Rosetta 力场类似于分子动力学（MD）中的分子力学力场，但**显式刻画了氢键的几何方向依赖性**（$E_{\text{H-bond}}$），这在蛋白质-蛋白质结合界面设计中被证明尤为关键。然而，单纯最小化 $E(x^*|s)$ 无法直接计算包含所有竞争态的配分函数 $Z(s) = \sum_{x'} \exp(-E(x'|s)/k_B T)$。

2. **深度学习概率时代（2020–至今）**：利用 PDB 近 60 年、耗资数十亿美元积累的实验结构数据库，神经网络直接学习序列与结构之间的联合/条件概率分布：
   $$P(x^* \mid s) = \frac{\exp(-E_{\text{eff}}(x^*, s)/k_B T)}{\sum_{x' \in \Omega} \exp(-E_{\text{eff}}(x', s)/k_B T)} \quad \text{[背景补充：统计力学对应形式]}$$
   正如原文（引用 Norn et al., *PNAS* 2021）强调的：**低能量与高概率并不等价**——能量评估只看单一构象，而概率评估必须隐式权衡整个构象空间 $\Omega$ 中所有其他可能结构。

![物理能量最小化与深度生成概率范式对比原理图](../attachments/Zotero/yang2026Present/diagram_01_physics_vs_generative_paradigm.webp)

> [!tip] 原理插图导读（Diagram 1）
> - **左侧（物理力场时代）**：展示了传统 1D 能量景观 $E(x|s)$ 的核心隐患——即使设计者将目标折叠态挖成局部极小值，模型仍对未采样到的更深错误折叠陷阱（Unmodeled deeper misfolded decoy）视而不见；下方对应 Rosetta 的三阶段工作流（主链采样 → 序列设计 → 原子力场打分）。
> - **右侧（深度生成时代）**：展示了归一化概率分布 $P(x|s)$ 如何通过 $\sum P(x|s)=1$ 隐式压制竞争构象，实现全局负向设计；下方展示了现代 AI 三阶段无缝接棒的管线：**主链生成（RFdiffusion / Chroma）→ 固定主链逆折叠（ProteinMPNN / LigandMPNN）→ 结构预测过滤（AF2 / AF3 / RFAA）**。

### 3.2 为什么最成功的 AI 设计工具诞生于“蛋白质设计实验室”而非纯 ML 组？

原文第 2 页给出了一个非常精辟的观察：过去物理模型时代确立的**“三段式问题拆解结构”**被完整继承到了深度学习时代，并且与湿实验（基因合成 → 大肠杆菌表达纯化 → 功能测定）形成了紧密的闭环迭代：
1. **主链采样（Backbone sampling）**：由 Rosetta 片段组装/参数化方程 → 演进为**去噪扩散/流匹配生成模型**（RFdiffusion, Chroma, Proteina, Genie 2, FrameDiff/FrameFlow）。
2. **固定主链序列设计（Inverse folding）**：由 Rosetta 旋转异构体组合优化 → 演进为 **ProteinMPNN**（及全原子感知的 **LigandMPNN**、ESM-IF1、ABACUS-R）。
3. **打分与排序（Ranking / Filtering）**：由 Rosetta 物理能量函数 → 演进为 **AlphaFold2 / RoseTTAFold / AlphaFold3 / RFAA** 的结构预测自洽性与置信度过滤。

> [!note] 湿实验驱动方法论迭代的经典案例（原文 p. 2）
> 在早期使用 AlphaFold2 进行**幻觉（Hallucination / Activation Maximization）**设计时，研究者发现直接优化序列置信度产生的序列虽然在计算机里“预测得分极高”，但实际合成表达后**往往无法正确折叠**（物理上不合理，类似图像对抗样本）。直到将幻觉生成的主链交给 **ProteinMPNN** 重新设计序列后，才大规模获得了能够正确折叠的真实蛋白质！这一发现直接确立了“生成主链 + MPNN 逆折叠”的黄金组合。

### 3.3 深度生成方法家族全景拆解

原文系统梳理了 2020 年以来涌现的四大类深度学习设计架构：

| 方法家族 | 代表模型（原文引用） | 核心工作原理（直觉 + 机制） | 优势 | 局限与现状 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 幻觉 / 激活最大化（Hallucination）** | trRosetta 幻觉、AF2 幻觉、AlphaDesign、**BindCraft**、松弛序列空间优化（Relaxed sequence space） | 在序列空间采样/梯度优化，每步调用结构预测网络，保留提升预测置信度（如 pLDDT/pTM）的突变；允许每个位点使用“氨基酸混合分布（softmax松弛）”可大幅加速 | 无需额外训练生成模型，可直接复用高精度预测器（如 AF2/Boltz-1）的隐式知识，BindCraft 结合剂成功率极高 | 每步需前向/反向传播结构预测网络，计算耗时；原始离散幻觉易产生“对抗性”不可折叠序列，常需配合 ProteinMPNN |
| **2. 连续结构扩散与流匹配（Diffusion & Flow Matching）** | **RFdiffusion**、**Chroma**、RFdiffusion-All-Atom、**RFdiffusion2**、Proteina、Genie 2、FrameDiff、AlphaProteo、PXDesign | 类比 DALL·E 图像去噪：在 PDB 真实结构（$SE(3)$ 刚体帧 `[背景补充]`）上逐步加噪，训练网络学习逆向去噪；推理时从随机残基云出发，按条件（靶点、对称性、小分子、原子基序）逐步去噪生成新骨架 | **通用性最强、可控性最高**；天然支持条件引导（Hotspot、对称群、配体、原子基序）与部分扩散精修 | 需外接逆折叠模型（ProteinMPNN/LigandMPNN）分配序列；部分纯主链扩散在极高精度多侧链定位上需升级至全原子版 |
| **3. 蛋白质语言模型（pLMs）** | **掩码型（MLM）**：ESM-2、ProteinBERT<br>**自回归型（AR）**：ProGen、ProGen2、ProtGPT2<br>**离散扩散型**：EvoDiff、DPLM | 借鉴 BERT/GPT：MLM 预测被遮盖氨基酸以学习进化统计规律；AR 逐个预测下一氨基酸支持家族条件生成；离散扩散从全掩码/噪声并行去掩码提升全局连贯性 | 直接在序列空间运行，极快，可模拟长达 5 亿年的自然进化轨迹（如 ESM3） | 缺乏显式 3D 原子几何约束，在需要亚埃级精度的结合界面或酶活性位点设计上仍有挑战 |
| **4. 多模态与序列-结构协同设计（Codesign）** | **ESM3**、**La-Proteina**、CarbonNovo、Multiflow、P(all-atom)、PocketXMol、UniMoMo | 联合建模序列、3D 结构与功能标签，同步生成序列与全原子结构，试图捕捉“折叠与功能的内在耦合” | 避免“先主链后序列”的割裂，理论上更适合全原子功能位点 | **原文清醒评价**：此类协同设计模型在“同时精准定位多个催化侧链原子（如酶活性中心）”等硬核挑战上的实际表现**仍有待检验** |

## 4. 挑战一：单体折叠、跨膜通道与多尺度自组装体（Fig. 1 & Box 1）

### 4.1 逐图深度解剖：Fig. 1（a–k 全景图解）

![Fig. 1 蛋白质设计挑战全景、单体折叠与多尺度组装体](../attachments/Zotero/yang2026Present/fig1_folds_and_assemblies.webp)

> [!info] Fig. 1 逐 Panel 精细解剖（对应原文 PDF p. 3 & pp. 7–8）
> - **Panel a（设计闭环工作流）**：展示了现代从头蛋白质设计的标准范式：**明确目标功能**（折叠/组装体、蛋白结合剂、小分子结合剂、定制催化酶、多态组装体）→ **计算生成新结构与序列** → **DNA 基因合成** → **湿实验验证**（主要在大肠杆菌 *E. coli* 中表达纯化并进行生物物理/功能表征）。
> - **Panel b（RFdiffusion 单体生成轨迹）**：直观演示了扩散模型从左侧一团杂乱无章的随机氨基酸残基云出发，经过逐步去噪，最终在右侧“结晶”出一个结构规整、具有明确 $\alpha/\beta$ 二级结构的从头设计单体蛋白（卡通模型按 $C_\alpha$ 序号从紫色到蓝色彩虹渐变着色）。
> - **Panel c（高稳定性可溶球状蛋白）**：
>   - **Top7**（PDB: `1QYS`，Kuhlman et al., *Science* 2003）：人类历史上第一个原子精度从头设计的全新折叠（非自然拓扑），证明了计算设计能够精准编码 3D 架构。
>   - **TIM barrel**（PDB: `5BVL`，Huang et al., *Nat. Chem. Biol.* 2016）：四重对称的经典天然超折叠从头设计。
>   - **破缺对称性（Broken symmetry）异源多聚体**：包括异源二聚体（Heterodimer，PDB: `6WMK`，通过隐式负向设计实现可重构非对称组装）与异源三聚体（Heterotrimer，PDB: `8E0O`，伪对称异源寡聚体），为模块化蛋白逻辑电路与多组分笼奠定砖块基础。
> - **Panel d（从头设计跨膜蛋白）**：通过在蛋白外表面引入疏水残基驱动脂质双分子层插入，已实现高精度的 **$\beta$-桶跨膜孔道**（左，PDB: `6X1K`）与 **$\alpha$-螺旋跨膜四聚体**（右，PDB: `6B85`）。衍生进展包括选择性 $\text{Ca}^{2+}$ 通道、抑制神经元放电的电压门控阴离子通道、构象切换 $\text{Zn}^{2+}$ 转运体，以及可定制孔径与内壁化学环境的**从头纳米孔**（有望突破天然孔道限制，实现单分子蛋白质测序与通用传感）。
> - **Panel e（大环肽与非天然化学骨架）**：超越 20 种天然氨基酸！由于天然核糖体翻译机器难以高效掺入多种非天然氨基酸，化学合成短肽成为突破口：
>   - 左：**7–14 残基主链环化肽（Macrocyclic peptides）**，混合使用 L-型和 D-型氨基酸，在溶液中具有确定构象，不仅能结合蛋白靶点，还可**跨膜并实现口服生物利用度**（Bhardwaj et al., *Cell* 2022）。
>   - 右：**4–5 残基寡聚酰胺（Oligoamides）迷你环**，引入非经典氨基酸（NCAAs），配合全原子模型（如 RFdiffusion-all-atom、PocketXMol），使蛋白质设计方法直接跨界进入**类药小分子（small drug-like molecules）**设计领域。
> - **Panel f（点群对称纳米颗粒）**：展示二十面体（Icosahedral，如临床获批新冠疫苗 **SKYCovione** 的纳米颗粒骨架）、可扩展的四面体（Tetrahedral, Expandable assembly，如乐高积木般模块化扩展）以及整合了抗体 Fc 结构域的八面体抗体笼（Octahedral, Integrated Fc domain，用于触发特定治疗信号）。
> - **Panel g（准对称纳米颗粒，Quasisymmetric nanoparticle）**：$T=3$ 二十面体（PDB: `9OP9`，两套组分）。通过**引入局部几何阻挫（local geometric frustration）诱导全局对称性破缺**，使相同亚基处于不同的局部微环境中，突破完美点群对称的尺寸天花板。
> - **Panel h（伪对称纳米颗粒，Pseudosymmetric nanoparticle）**：$T=4$ 二十面体（四套组分，基于异源三聚体砖块分层构建），最大直径可达 **100 nm**，极大拓展了蛋白纳米材料的功能多样性。
> - **Panel i（一维蛋白纤维，1D fibres）**：上方为可扩展纳米纤维（PDB: `8EOV`），下方为 **pH 响应性**自组装螺旋纤维（PDB: `8UBG`）；此外还包括别构调控与极化生长的纤维系统。
> - **Panel j（二维蛋白晶格，2D lattices）**：由 RFdiffusion 设计的**可重构 2D 阵列**（Wang et al., *Nat. Mater.* 2025），在互补结合伴侣存在时可迅速重组转化为 3D 纳米笼；双组分 2D 阵列还可在活细胞表面诱导受体聚类与细胞极化。
> - **Panel k（三维蛋白晶体，3D assemblies）**：采用分层设计策略在生理条件下自组装形成的 3D 结晶蛋白框架（Li et al., *Nat. Mater.* 2023），架起生物学与材料科学的桥梁。

### 4.2 专题精读：Box 1 —— 蛋白质自组装体设计演进史

原文第 7 页的 **Box 1** 浓缩了近 40 年蛋白组装设计的两代方法论：
1. **前深度学习时代（1980s–2020）三大经典策略**：
   - **参数化方程（Parametric equations）**：用数学公式（如 Crick 卷曲螺旋参数方程 `[背景补充]`）直接生成具有循环对称性的螺旋束主链。
   - **刚性融合（Rigid fusion）**：将已有循环寡聚体的内部对称轴与目标多面体架构的对称轴精确对齐，再通过刚性接头融合（如 Yeates 的 Nanohedra 策略）。
   - **对称刚体对接 + 界面组合优化（Symmetric docking + interface design）**：先忽略序列将循环寡聚体作为刚体进行对称空间对接（如 RPXDock），再在新建界面上用 Rosetta 优化序列以稳定组装。
2. **深度学习时代（2020–至今）**：
   - **幻觉（Hallucination）**、**强化学习（RL，自顶向下设计架构）**与 **RFdiffusion** 彻底革新了对称主链生成，能在目标对称性约束下更广阔地采样新折叠，再与 **ProteinMPNN** 和 **AlphaFold2 / RoseTTAFold** 串联验证。
   - **与 DNA 纳米技术的对比优势**：计算蛋白质纳米材料正迅速追赶 DNA 折纸术的精确度，且具有 DNA 纳米技术无法比拟的杀手锏——**可基因编码（genetically encoded）**，能通过 mRNA 递送或在活细胞内直接表达（如 mRNA 编码的蛋白纳米颗粒疫苗、通用流感疫苗与细胞内信号/控制单元）。

## 5. 挑战二：蛋白质靶点结合剂 —— 从“如何设计”到“设计什么”（Fig. 2）

### 5.1 核心机制拆解：刚性扩散、部分扩散精修与 IDR 诱导契合共扩散

原文第 8 页明确宣布：**结合 Rosetta、RFdiffusion、ProteinMPNN 以及基于幻觉的 BindCraft 等工具，团队已对超过 200 个蛋白质靶点设计出经实验验证的高亲和力结合剂（Supplementary Table 1），蛋白质结合剂设计已接近“已解决的问题”**。但初学者必须厘清其中三种截然不同的扩散操控技巧：

1. **刚性靶点条件去噪（Target-conditioned diffusion）**：在靶蛋白表面指定结合表位（Hotspot，Fig. 2a 中的绿色表面），在其周围撒下一团随机氨基酸残基云，逆向去噪过程中残基云自发组织成与靶点形状高度互补的结合剂。
2. **部分扩散精修（Partial diffusion refinement）**：对初步筛出的结合剂（哪怕初始亲和力仅为微摩尔级 `[背景补充]`）**人为加入少量噪声扰动其骨架，再进行局部去噪**，可精细雕琢界面互补性，直接获得**皮摩尔（picomolar, pM）级超高亲和力**（例如针对蛇毒毒素与 TNF 受体 TNFR）。
3. **特殊构型与高难靶点突破**：
   - **从头抗体设计（VHH / scFv）**：将 RFdiffusion 条件限制在抗体框架折叠上，让 CDR 环构象与整体对接姿态在扩散过程中自由采样（Bennett et al., *Nature* 2025）。
   - **极性靶点破局（$\beta$-折叠片延伸）**：引导 RFdiffusion 生成与靶蛋白边缘形成延伸 $\beta$-片层氢键配对的结合剂，大幅提升了棘手的**高极性表面靶点**的设计成功率（Sappington et al., *Nat. Commun.* 2026）。
   - **大环肽结合剂**：利用 **HELM-GPT** 和 **RFpeptides** 在靶点存在下直接生成具有细胞穿透力的高亲和力类药大环肽。
   - **攻克“不可成药”的无序蛋白（IDRs）与多肽**：核心物理理念是**诱导契合（Induced fit）**！与刚性折叠靶点不同，针对 IDR 的 RFdiffusion 轨迹中，**靶蛋白的氨基酸序列固定，但其 3D 结构不被锁定，而是与正在生成的结合剂一起自由共扩散（co-diffuse）**，从而诱导出最利于结合的构象（例如将疏水残基排布在同一侧界面）。由此设计的结合剂已成功靶向致癌基因 $\beta$-catenin、SS18–SSX1（用于靶向降解），并强效抑制神经退行性疾病相关的 **$\beta$-淀粉样蛋白（$\beta$-amyloid）**与 **Tau 蛋白**淀粉样纤维聚集。

![RFdiffusion结合剂生成、部分扩散精修与IDR诱导契合共扩散原理图](../attachments/Zotero/yang2026Present/diagram_02_rfdiffusion_binder_and_idr_induced_fit.webp)

> [!tip] 原理插图导读（Diagram 2）
> - **A 行（刚性靶点条件扩散）**：固定灰色受体与绿色热点表位，从随机残基云（$t=T$）一步步逆向去噪至紧密贴合的螺旋迷你结合剂（$t=0$）。
> - **B 行（部分扩散亲和力精修）**：不必推倒重来！对初筛命中物施加局部轻度加噪（$t=t_{\text{partial}}$）后再去噪，微调主链与界面紧密贴合度，实现向皮摩尔（pM）亲和力的跃升。
> - **C 行（IDR 共扩散与诱导契合）**：打破“锁与钥匙”静态假设，允许无序靶肽主链在扩散中自由变形，与生成的结合剂“摇篮”同步折叠成有序复合物。

### 5.2 逐图深度解剖：Fig. 2（a–c）与五大生物医药转化矩阵

![Fig. 2 针对蛋白质靶点的从头结合剂设计](../attachments/Zotero/yang2026Present/fig2_protein_binders.webp)

> [!info] Fig. 2 逐 Panel 精细解剖（对应原文 PDF p. 4 & pp. 8–9）
> - **Panel a（结合剂扩散轨迹）**：从左至右 6 帧完整呈现 RFdiffusion 在灰色受体表面指定绿色结合位点（Hotspot）上，由稀疏噪声点云逐渐凝聚成型为紫-蓝渐变卡通结合剂的过程。
> - **Panel b（抗病毒与抗毒素应用）**：
>   - **抗病毒（Antivirals，粉红色受体）**：SARS-CoV-2 Spike 三聚体（PDB: `7JZM`）与流感病毒血凝素 HA（PDB: `7RDH`）；正文同时涵盖 MERS-CoV、尼帕病毒（Nipah）、亨德拉病毒（Hendra）与呼吸道合胞病毒（RSV）。通过**多聚化（oligomerization）匹配病毒糖蛋白三聚体对称性**，不仅中和效力媲美甚至超越单抗，还显著增强了**抗逃逸突变能力**。超高热稳定性使其无需冷链，有望制成居家鼻喷雾剂。
>   - **抗毒素（Antitoxins，橙色受体）**：艰难梭菌毒素 B（*C. difficile* toxin B）、蛇毒细胞毒素 Cytotoxin-L（PDB: `9BK5`）、Cytotoxin 1（PDB: `9BK6`）与 $\alpha$-眼镜蛇毒素（$\alpha$-Cobratoxin）；正文还包含肉毒神经毒素 B 与产气荚膜梭菌致死毒素 TcsL。体内实验证明对致死剂量蛇毒与中毒性休克具有强效保护，极适合冷链匮乏的发展中国家。
> - **Panel c（多元治疗靶点全景）**：
>   - **抗癌（Anticancer，黄色）**：FGFR4（PDB: `7TYD`）、HER2、EGFR。
>   - **免疫调控（Immune modulators，绿色）**：IL-2R（PDB: `6DG5`，从头 IL-2 类似物已进入人体临床试验；IL-21 类似物在动物模型中展现极强抗肿瘤活性）、Peptide–MHC（针对癌症新抗原表位）、PD-L1、TNFR2（PDB: `9UC8`）。
>   - **再生医学（Regenerative medicine，橄榄绿）**：整合素 Integrin $\alpha 5\beta 1$（PDB: `9CKV`，用于增强生物材料特性）；正文亦提及合成 FGF 激动剂比天然 FGF 更具选择性地促进血管发育。
>   - **慢性病（Chronic disease，浅蓝）**：胰岛素受体（Insulin receptor，PDB: `9DN6`）、TRKA（PDB: `7N3T`）；正文提及口服高稳定 IL-23 拮抗剂在结肠炎动物模型中有效缓解炎症性肠病。
>   - **无序肽与大环肽结合剂（右下）**：生物活性肽 Dynorphin A、Amylin 的结合剂，以及靶向 GABARAP 与 MCL-1 的大环肽（Cyclic peptide）结合剂。

**受体信号调控与跨膜递送的巧妙工程逻辑（原文 pp. 8–9）**：
- **受体酪氨酸激酶（RTK）的“单体拮抗 ↔ 多聚激动”切换**：单体结合剂阻断配体起**拮抗剂**作用；将其拼接成同源或异源寡聚体拉近多个受体亚基，即可诱导胞内激酶结构域交叉磷酸化，变为**激动剂**——甚至可以把**自然界从未配对过的受体组合**（如 HER2-FGFR）强行拉到一起，创造全新细胞信号命运！
- **GPCR 的构象态精准锁定**：分别输入 GPCR 的**非激活态**或**激活态**结构作为设计模板，即可分别生成拮抗剂或激动剂。
- **跨血脑屏障与靶向降解（EndoTags / E3 融合）**：靶向转铁蛋白受体（TfR）或 Sortilin 的结合剂可穿越离体血脑屏障模型；靶向内吞受体（IGF2R、Sortilin、ASGPR）的 **EndoTags** 与致病膜蛋白/胞外蛋白结合剂融合后，可驱动快速内吞与溶酶体降解，显著放大拮抗抗体体内疗效；PepPrCLIP 结合剂融合 E3 泛素连接酶则可实现胞内致癌蛋白的靶向降解。

## 6. 挑战三：小分子结合剂、传感器与从头催化酶的突破（Fig. 3）

### 6.1 小分子结合剂与分子传感器（Fig. 3b, c）

小分子与蛋白质大界面不同，接触面积小、化学基团多样（疏水、极性、柔性并存），对亚埃级互补性要求极高。通过构建稳健的从头骨架（尤其是**形状互补的伪循环骨架 pseudocycles** 以结合极性、柔性化合物）以及扩展全原子生成模型（RFdiffusion-All-Atom / RFdiffusion2、Boltzdesign1、UniMoMo）与原子上下文序列设计器（**LigandMPNN**），该领域已实现：
- **多样化小分子结合剂（Fig. 3b）**：覆盖抗凝药阿哌沙班（Apixaban，PDB: `8VFQ`）、抗癌/免疫抑制药甲氨蝶呤（Methotrexate）、胆酸（Cholic acid，PDB: `8VEI`）、强心苷地高辛配基（Digoxigenin）、胆色素（Bilin）、皮质醇（Cortisol，PDB: `8UQF`）以及阿片类药物芬太尼（Fentanyl，偶联稳定化效应改造为植物环境传感器）。
- **两类从头小分子传感器（Fig. 3c）**：
  1. **化学诱导二聚化（CID）传感器**：针对“小分子-结合剂”复合形成的**新表面（neosurface）**设计第二个互补蛋白，实现“无小分子 OFF → 有小分子二聚化 ON”的开关（已拓展至临床抗病毒药物或大环肽触发的正交细胞信号控制）。
  2. **门控纳米孔传感器（Gated designed nanopore）**：将小分子响应模块整合到从头设计的跨膜 $\beta$-桶纳米孔顶部，小分子结合触发盖帽构象闭合/门控电流变化，实现单分子级电学检测。

### 6.2 攻克 20 年酶设计瓶颈：RFdiffusion2 原子基序 + PLACER 预组织筛选

> [!tip] 物理直觉：为什么早期从头设计酶的活性比天然酶低几千倍？
> 早期（2008 年代的逆羟醛酶 Retro-aldolase、Kemp 消除酶）采用**“削足适履”策略**：先用量子化学算出理想的过渡态与催化残基几何（Theozyme），再去 PDB 天然蛋白库里搜索能勉强塞进这些残基的现成骨架。结果不仅天然骨架极其复杂、突变牵一发而动全身，更致命的是**催化基团在热运动下晃来晃去（缺乏预组织 Preorganization）**，真正处于“精准攻击过渡态”构象的分子比例微乎其微，因此必须依赖大量定向进化才能逼近天然酶活性。

**2025–2026 年的革命性破局双引擎（原文 p. 9）**：
1. **RFdiffusion2 序列无关的原子基序支架构建（Sequence-agnostic atomic motif scaffolding）**：
   - 不再局限于天然骨架，也不需要人为提前指定“第 35 号残基是组氨酸、第 88 号是天冬氨酸”。
   - 只需在 3D 空间中给出直接与反应过渡态相互作用的**催化侧链官能团坐标（称为原子基序 Atomic motifs，如螯合 $\text{Zn}^{2+}$ 的三个组氨酸咪唑环，或丝氨酸水解酶的 Ser-His-Glu 催化三联体 + 两个氧阴离子洞氢键接触点）**，RFdiffusion2 直接围绕这些悬浮的“原子路标”从零生长出量身定制的蛋白骨架（Fig. 3a）！
2. **PLACER 活性位点系综预组织筛选（Active-site ensemble preorganization）**：
   - 静态单张结构预测（如普通 AF2）看不出活性位点在反应过程中会不会松散变形。
   - **PLACER**（Anishchenko et al., *PNAS* 2025）是一个能预测蛋白-小分子活性位点**构象系综（conformational ensemble）**的深度学习模型。通过筛选在反应机理的**每一步**中催化残基都能牢牢锁定在催化活性构象（高度预组织）的设计，设计成功率与催化效率飙升！原文特别强调：**实验测得活性最高的金属水解酶设计，恰恰对应 PLACER 预测预组织程度最高的那个设计**。

![RFdiffusion2序列无关原子基序支架构建与PLACER活性位点预组织筛选原理图](../attachments/Zotero/yang2026Present/diagram_03_rfdiffusion2_atomic_motif_and_placer.webp)

> [!tip] 原理插图导读（Diagram 3）
> - **Stage 1（原子基序路标）**：仅固定过渡态配体与催化侧链官能团（如 3 个 His 螯合 $\text{Zn}^{2+}$），无主链、无固定序列编号。
> - **Stage 2（RFdiffusion2 骨架凝聚）**：自由扩散的骨架帧围绕固定原子基序自发包裹成型。
> - **Stage 3（LigandMPNN 侧链填充）**：感知底物与金属离子全原子环境，优化口袋疏水/静电互补。
> - **Stage 4（PLACER 系综过滤）**：淘汰活性位点松散漂移的假阳性（红叉），精准锁定多步反应中构象高度重合的预组织设计（绿勾），将 $k_{\text{cat}}/K_M$ 推升至 $5.3\times 10^4$ 至 $2.2\times 10^5\ \text{M}^{-1}\text{s}^{-1}$。

### 6.3 逐图深度解剖：Fig. 3（a–d）与五类从头设计酶催化效率对比

![Fig. 3 小分子结合剂、传感器与从头催化酶设计](../attachments/Zotero/yang2026Present/fig3_small_molecule_binders_and_enzymes.webp)

> [!info] Fig. 3 逐 Panel 精细解剖（对应原文 PDF p. 5 & p. 9）
> - **Panel a（RFdiffusion2 酶扩散轨迹）**：最左侧仅有过渡态底物和三个组氨酸侧链螯合一个锌离子（金属水解酶理想活性位点）；向右 5 帧展示了骨架原子逐渐围绕该中心生长、折叠，最终形成完整包裹活性中心的紫-蓝螺旋束酶。
> - **Panel b（6 种小分子结合剂）**：并排展示了 Apixaban、Methotrexate、Cholic acid、Digoxigenin、Bilin、Cortisol 的化学结构式与对应的从头结合蛋白复合物 3D 模型。
> - **Panel c（小分子传感器）**：上方两行展示 CID 传感器（OFF 分离 → 加入红色小分子后二聚化 ON）；下方两行展示门控纳米孔传感器（小分子触发孔口结合模块闭合，调控离子流）。
> - **Panel d（5 类代表性从头设计酶及活性位点特写）**：上方虚线框内放大了底物/辅因子与关键催化残基的原子级几何，下方展示了整体蛋白骨架与实验测得的催化效率 $k_{\text{cat}}/K_M$。

下表严格汇总了 Fig. 3d 与正文第 9 页披露的五类从头设计酶的定量催化指标：

| 从头设计酶类型 | PDB ID | 催化基序 / 辅因子特征 | 图 3d 报告 $k_{\text{cat}}/K_M$ | 正文最高/补充说明 | 核心文献 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **逆羟醛酶（Retro-aldolase）** | 原文未报告 | 催化赖氨酸与底物共价亚胺/羟醛裂解微环境 | $180\ \text{M}^{-1}\text{s}^{-1}$ | 早期物理设计活性低需大量进化，RFdiffusion 新设计实现稳健催化 | Anishchenko et al. (2025) / Elaily et al. (2024) |
| **荧光素酶（Luciferase）** | 原文未报告 | 基于 ML 生成的稳健 NTF2 样骨架口袋 | $1,400\ \text{M}^{-1}\text{s}^{-1}$ | 选择性催化合成荧光素发光，无需定向进化即具高活性 | Yeh et al., *Nature* (2023) |
| **丝氨酸水解酶（Serine hydrolase）** | `9MRB` | 经典 **Ser-His-Glu 催化三联体 + 两个氧阴离子洞接触点** | $3,800\ \text{M}^{-1}\text{s}^{-1}$ | 正文披露引入完整三联体与双氧阴离子洞后，最高催化效率达 **$2.2 \times 10^5\ \text{M}^{-1}\text{s}^{-1}$** | Lauko et al., *Science* (2025) |
| **锌金属水解酶（Zinc hydrolase）** | `9PYL` | **三个组氨酸螯合 $\text{Zn}^{2+}$ 离子**（RFdiffusion2 原子基序 + PLACER） | $53,000\ \text{M}^{-1}\text{s}^{-1}$ | 正文指出超越以往绝大多数计算酶（$>10^4\ \text{M}^{-1}\text{s}^{-1}$），最强活性对应最高预测预组织度 | Kim et al., *Nature* (2026) |
| **血红素过氧化物酶（Haem peroxidase）** | `8C3W` | 血红素（Haem）辅因子口袋 + 开放金属配位位点 | $260\ \text{M}^{-1}\text{s}^{-1}$ | 正文指出向**非天然辅因子**（如 Mn-卟啉、人工烯烃复分解酶）拓展将极大丰富催化化学空间 | Kalvet et al., *JACS* (2023) |

> [!warning] 当前催化设计的诚实边界（原文 pp. 1, 10）
> 尽管水解酶等低/中等能垒反应已实现 $10^4$–$10^5\ \text{M}^{-1}\text{s}^{-1}$ 的重大跨越，但作者明确警示：**针对高能垒化学反应（high energy barriers）和低活化底物（less activated substrates）的高效催化**（例如工业级塑料降解与绿色生物制造），仍需要下一代方法学的持续突破。

## 7. 挑战四与未来十年展望：核酸、多态开关、细胞逻辑与纳米机器（Fig. 4）

### 7.1 逐图深度解剖：Fig. 4（a–c）

![Fig. 4 具有全新功能的蛋白质设计：核酸、动态系统与可持续应用](../attachments/Zotero/yang2026Present/fig4_new_functions_and_future.webp)

> [!info] Fig. 4 逐 Panel 精细解剖（对应原文 PDF p. 6 & p. 10）
> - **Panel a（蛋白质-核酸设计与 RNA 三级结构生成）**：
>   - 左：**序列特异性 DNA 结合蛋白**（Glasscock et al., *Nat. Struct. Mol. Biol.* 2025）：展示 RFdiffusion 围绕双链 DNA 沟槽去噪生成紧凑、模块化 DNA 结合蛋白的轨迹及碱基氢键识别特写。相比受限于天然固定骨架的锌指（ZF）、TALE 和 CRISPR-Cas，从头 DNA 结合蛋白更小巧、更易递送。
>   - 右：**RNA 三级结构生成**（RFdiffusion-poly）：展示扩散模型泛化至直接生成 RNA 3D 三级结构（及未来蛋白-RNA 复合体），打开合成生物学新维度。
> - **Panel b（动态多态系统、定时信号与细胞表面布尔逻辑）**：
>   - **左上（多态开关 Multistate switches）**：别构可切换循环组装体（Pillai et al., *Nature* 2024）。结合双态铰链（Hinge）与可逆相互作用模块，远端效应肽（Allosteric peptide）结合触发寡聚态从三聚体协同切换为四聚体。
>   - **右上（分子机器 Molecular machines）**：机械耦合的**轴-转子（Axle–rotor）**纳米蛋白组装体（Courbet et al., *Science* 2022），不锁死在单一构象，而是具有内部旋转自由度，为未来化学燃料或光能驱动的纳米马达铺路。
>   - **中排（可切换定时信号 Switchable signalling）**：**促进解离（Facilitated dissociation）**调控细胞因子信号持续时间（Broerman et al., *Nature* 2025）。左图显示设计蛋白激活 IL-2R，加入橙色别构肽后诱导构象冲突使其迅速从受体上脱离；右图动力学曲线清晰展示：无别构肽（绿色曲线）时二聚化与下游信号维持 1 小时以上，加入别构肽（橙色/红色曲线）后信号在数分钟内骤降！
>   - **左下（细胞表面 AND 逻辑门）**：基于 **LOCKR** 系统的肿瘤细胞精准识别（Lajoie et al., *Science* 2020）。将灰色“笼子（Cage）”靶向 HER2、绿色“钥匙（Key）”靶向 EGFR：只有当**同一个细胞表面同时表达 EGFR 和 HER2（$\text{EGFR}^+\text{HER2}^+$）**时，笼与钥匙共定位并打开笼子，释放出彩虹色招募肽以激活 CAR-T 等效应细胞；仅表达 HER2（$\text{HER2}^+$）时保持静默。
>   - **右下（条件激活细胞因子 Conditional cytokine）**：PD-L1 解笼的 **IL-21 模拟物**。将 PD-L1 结合剂与 IL-21 模拟物的功能界面互相停靠形成“自锁笼态（Inactive）”；无标志物时无活性，当遇到肿瘤微环境高表达的 **PD-L1** 时，因 PD-L1 结合亲和力更高，竞争性撬开自锁界面，瞬间释放 IL-21 活性（Active），极大降低系统性细胞因子毒副作用！
> - **Panel c（可持续发展应用 Sustainability）**：
>   - 左：**生物矿化（Biomineralization）**：设计蛋白模板精准匹配无机晶格表面，引导碳酸钙（$\text{CaCO}_3$）异相成核与特定晶型（方解石）生长，用于 **$\text{CO}_2$ 固定**（Davila-Hernandez et al., *Nat. Commun.* 2023）；正文还提到模板化氧化锌（ZnO）成核用于**自下而上的半导体生物合成**。
>   - 右：**人工光合作用（Artificial photosynthesis）**：从头设计同源二聚体蛋白容纳激子耦合的**叶绿素特殊对（Chlorophyll special pair）**（PDB: `7UNI`，Ennist et al., *Nat. Chem. Biol.* 2024）。未来目标是引入**近红外光吸收**、自组装多核金属簇催化水氧化与太阳能固氮，打造效率超越天然光合作用的光驱动化学体系。

![未来十年：多态开关、促进解离、细胞表面布尔逻辑与分子纳米机器全景原理图](../attachments/Zotero/yang2026Present/diagram_04_multistate_logic_and_nanomachines.webp)

> [!tip] 原理插图导读（Diagram 4）
> - **象限 1（别构铰链与可切换组装）**：将局部“闭合 ↔ 开放”的双态构象切换（受多肽或 $\text{Ca}^{2+}$ 触发）放大为宏观寡聚态（三聚体 ↔ 四聚体）协同转变。
> - **象限 2（促进解离与动力学定时）**：突破传统药物“只能结合、只能等自然代谢解离”的局限，用别构触发肽主动“按停”细胞因子受体信号，实现分钟级时间精度控制。
> - **象限 3（细胞表面布尔逻辑）**：对比两类精准肿瘤微环境门控——双抗原共定位的 LOCKR AND 门与单抗原竞争性解笼的条件细胞因子，展示从头设计比传统双特异性抗体更精密的域间耦合控制力。
> - **象限 4（机械纳米机器与可持续生物制造）**：从具有旋转自由度的轴-转子组件，到精准控晶的 $\text{CaCO}_3$ 矿化模板与人工叶绿素特殊对，体现蛋白质设计向物理机器与绿色能源的跨界爆发。

## 8. 现实落地的五大“冷思考”：转化、免疫原性、制造、安全与专利

综述最后（PDF p. 10）没有盲目乐观，而是以顶级科学家与转化先驱的视角，直面了从头蛋白质设计迈向全面变革必须跨越的 **5 道现实关卡**：

| 现实关卡 | 原文核心判断与现状 | 破局方向与待解问题 |
| :--- | :--- | :--- |
| **1. 免疫原性（Immunogenicity）** | 早期数据显示许多从头蛋白免疫原性相对较低，可能得益于其**极高的热稳定性与溶解度**（不易聚集或被蛋白酶切碎呈递 `[背景补充]`） | 仍需在计算设计阶段进一步最小化 T 细胞表位（T cell epitopes），并在临床前/临床中开展严格免疫原性评估 |
| **2. 大规模制造（Large-scale manufacturing）** | 非医疗领域（如材料、工业催化）需要吨级/大批量低成本生产；好消息是从头蛋白通常具有**高胞内表达量、高可溶性、高纯化收率与高热稳定性** | 仍需针对大宗工业应用场景优化低成本发酵、下游纯化工艺与规模化放大 |
| **3. 新型功能高通量筛选（High-throughput assays）** | 过去筛选主要围绕“结合”与“经典酶活”建立 | 当设计迈向多态开关、分子机器、跨膜转运等全新模态时，亟需发明匹配的新型实验表征与高通量筛选平台 |
| **4. 生物安全与滥用风险（Biosecurity）** | 同一套生成工具理论上可能被滥用来设计新型毒素（引用 Wittmann et al., *Science* 2025 关于核酸合成安全筛查的强化研究） | 作者认为自然界早已存在大量致命病毒与毒素，蛋白质设计用于**保护人类（快速开发抗病毒/抗毒素药物）的收益远大于假想风险**，但需同步加强基因合成生物安全防线 |
| **5. 知识产权与专利格局（IP & Patent landscape）** | 借助 ProteinMPNN 等工具可以极其容易地对同一功能骨架进行**全新序列重设计（sequence redesign）**（序列相似度极低但结构功能完全一致） | 传统以“序列同源性百分比”划定保护范围的生物药专利体系面临颠覆，法律与专利审查标准正在演进 |

## 9. 总结与给蛋白质设计研究者的战略启示

> [!quote] 综述终极判断（原文 p. 10 精要凝练）
> “既然折叠（folding）、组装（assembly）、结合（binding）与催化（catalysis）这四大基础模态均已向从头蛋白质设计敞开大门，**下一个十年的真正前沿在于将两种或以上模态深度融合**——例如由化学燃料驱动、循环穿越多个构象态的分子纳米机器，以及超越单纯拮抗抗体、不仅能结合靶点还能直接修饰或降解靶点的新一代智能疗法。”

结合本篇综述的清晰坐标，对正在从事计算蛋白质设计或生物医药研发的研究者有三点直接行动启示：
1. **善用成熟工具做“科学发现”而非重复造轮子**：对于常规折叠蛋白结合剂（如纳米抗体、细胞因子调控剂、抗毒素），RFdiffusion + ProteinMPNN + AF2/AF3 或 BindCraft 已经高度成熟，核心竞争力在于**选对生物学靶点、创新受体配对逻辑（如非天然异源二聚激活）以及推进临床/工程转化**。
2. **方法学创新应直指三大深水区**：① 高极性表面结合剂与全原子精准配体识别；② 高能垒/低活性底物酶催化（结合 RFdiffusion2 原子基序、PLACER 动态预组织与量子化学/全原子动力学）；③ 多态构象景观设计与化学燃料驱动的非平衡态分子机器。
3. **重视“可开发性 + 实验闭环”**：尽早将免疫原性（T 细胞表位）、表达溶解度、构象系综稳定性（PLACER/MD）纳入计算筛选漏斗，并与高通量湿实验验证紧密耦合。

## 10. 自我检验：5 道深度思考与自测题

> [!success]- 题目 1：为什么原文强调深度学习的“高概率”目标与物理力场的“低能量”目标并不等价？这如何解释负向设计问题？
> **参考解析**：
> 物理力场（如 Rosetta）计算的是序列 $s$ 在**单一指定结构** $x^*$ 下的能量 $E(x^*|s)$，它对构象空间中是否存在其他能量更低的错误折叠结构（decoys）完全“盲视”。而深度学习模型通过学习 PDB 大数据估计的是条件概率分布 $P(x^*|s)$；由于所有可能构象的概率之和必须归一化为 1，目标结构 $x^*$ 要想具有高概率，就**必须同时压低所有竞争构象的概率**，从而在数学上隐式实现了全局**负向设计（Negative Design）**。

> [!success]- 题目 2：RFdiffusion 在设计“刚性折叠靶点结合剂”与“无序蛋白（IDR）结合剂”时，扩散轨迹的关键设置差异是什么？背后的物理思想是什么？
> **参考解析**：
> - **刚性折叠靶点**：靶蛋白的结构与热点表位（Hotspot）完全固定，仅在周围对结合剂的随机残基云进行条件去噪（必要时用**部分扩散**轻微加噪再局部去噪以提升至 pM 级亲和力）。
> - **无序蛋白（IDR）靶点**：采用**诱导契合（Induced fit）**思想，仅固定靶蛋白的**氨基酸序列**，但**不固定其 3D 结构**，允许靶肽主链与结合剂一起在扩散轨迹中自由**共扩散（co-diffuse）**，从而诱导出疏水侧链朝向同一界面等最利于高亲和力结合的有序复合物构象。

> [!success]- 题目 3：早期从头酶设计（如 2008 年逆羟醛酶）为何活性偏低？RFdiffusion2 与 PLACER 分别解决了哪两个致命痛点？
> **参考解析**：
> 早期方法将理想活性位点硬塞进天然蛋白骨架中，导致天然骨架突变效应不可控、催化基团缺乏原子级定位精度与构象刚性。
> 1. **RFdiffusion2** 解决了“骨架与序列索引束缚”痛点：允许仅输入过渡态与催化侧链官能团的 3D 坐标（**原子基序 atomic motifs**），以**序列无关（sequence-agnostic）**的方式直接围绕活性中心从头生长定制骨架。
> 2. **PLACER** 解决了“动态预组织（preorganization）”痛点：通过预测活性位点在多步反应机理中的**构象系综**，筛除热运动下松散变形的设计，保留催化残基高度预组织的候选体，将金属水解酶与丝氨酸水解酶的 $k_{\text{cat}}/K_M$ 推升至 $5.3\times 10^4$–$2.2\times 10^5\ \text{M}^{-1}\text{s}^{-1}$。

> [!success]- 题目 4：对比 Fig. 4b 中的“LOCKR 细胞表面 AND 门”与“PD-L1 条件激活 IL-21 模拟物”，二者实现肿瘤特异性激活的机制有何异同？
> **参考解析**：
> - **共同点**：都采用**“笼蔽-解笼（Caging–Uncaging）”**构象开关逻辑，在正常组织中保持功能界面被遮蔽（静默状态），仅在肿瘤细胞表面释放生物活性，从而大幅降低脱靶毒性。
> - **机制差异**：
>   - **LOCKR AND 门**是**双抗原共定位双分子开关**：笼子（靶向 HER2）与钥匙（靶向 EGFR）分离，唯有同一细胞同时表达 EGFR 与 HER2 时两者共定位，钥匙打开笼子释放招募肽。
>   - **条件 IL-21 模拟物**是**单抗原竞争性解笼单分子开关**：将 PD-L1 结合剂与 IL-21 模拟物的功能界面互相停靠自锁；在 $\text{PD-L1}^+$ 肿瘤微环境中，由于 PD-L1 的结合亲和力高于内部自锁亲和力，竞争性撬开界面从而释放 IL-21 活性。

> [!success]- 题目 5：如果用 ProteinMPNN 对已获专利保护的某款从头设计蛋白结合剂重新生成序列，会出现什么现实挑战？综述还指出了哪几项产业转化瓶颈？
> **参考解析**：
> 1. **专利与 IP 挑战**：ProteinMPNN 可以在保持几乎完全相同的 3D 结构与结合功能的前提下，生成与原专利序列同源性极低的全新氨基酸序列，直接冲击传统基于“序列一致性百分比”的生物药专利保护体系。
> 2. **其他四大瓶颈**：① **免疫原性**（需系统最小化 T 细胞表位并严格验证）；② **大规模低成本制造**（尤其是非医疗大宗工业应用）；③ **新型高通量功能筛选方法**（适配多态开关、分子机器等超越传统结合/酶活的新功能）；④ **生物安全与滥用防控**（加强针对生成式设计工具的核酸合成筛查）。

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
