---
title: "Atomically accurate de novo design of antibodies with RFdiffusion"
aliases:
  - RFantibody / RFdiffusion De Novo Antibodies 2026 Nature 原文精读
  - Bennett 2026 RFdiffusion Antibodies
tags:
  - Literature/ProteinDesign
  - DeNovoAntibody
  - VHH
  - scFv
  - RFdiffusion
  - RoseTTAFold2
  - OrthoRep
  - CryoEM
  - Nature2026
authors:
  - "Nathaniel R. Bennett"
  - "Joseph L. Watson"
  - "Robert J. Ragotte"
  - "Andrew J. Borst"
  - "DéJenaé L. See"
  - "Connor Weidle"
  - "Riti Biswas"
  - "Yutong Yu"
  - "Ellen L. Shrock"
  - "Russell Ault"
  - "Philip J. Y. Leung"
  - "Buwei Huang"
  - "Inna Goreshnik"
  - "John Tam"
  - "Kenneth D. Carr"
  - "Benedikt Singer"
  - "Cameron Criswell"
  - "Basile I. M. Wicky"
  - "Dionne Vafeados"
  - "Mariana Garcia Sanchez"
  - "Ho Min Kim"
  - "Susana Vázquez Torres"
  - "Sidney Chan"
  - "Shirley M. Sun"
  - "Timothy T. Spear"
  - "Yi Sun"
  - "Keelan O'Reilly"
  - "John M. Maris"
  - "Nikolaos G. Sgourakis"
  - "Roman A. Melnyk"
  - "Chang C. Liu"
  - "David Baker"
journal: "Nature"
year: 2026
published: "2026-01-01"
doi: "10.1038/s41586-025-09721-5"
status: 精读完成
related:
  - "[[@watson2023Novo]]"
  - "[[@bennett2023Improving]]"
  - "[[@ahern2026Atomlevel]]"
  - "[[@pacesa2025Oneshot]]"
  - "[[@abramson2024Accurate]]"
  - "[[@gao2026Novo]]"
  - "[[@huettemann2026Programming]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.2 从头抗体与纳米抗体（De Novo Antibodies & VHH）"
citekey: bennett2026Atomically
zotero-key: H5VVZS3F
zotero_uri: zotero://select/library/items/H5VVZS3F
---

# Atomically accurate de novo design of antibodies with RFdiffusion

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/H5VVZS3F)
> - **PDF 附件**：[s41586-025-09721-5.pdf](file:///C:/Users/yang/Zotero/storage/TDLCPZEU/s41586-025-09721-5.pdf)
> - **Citekey**：`@bennett2026Atomically`
> - **开源代码与数据**：`https://github.com/RosettaCommons/RFantibody` · 训练集 `https://doi.org/10.5281/zenodo.15741710` · PDB `9NFU`/`9NH7` · EMDB `EMD-49373`/`EMD-49405`
> - **同赛道强对比**：[[@pacesa2025Oneshot|BindCraft 通用结合蛋白 (Nature 2025)]] · [[@watson2023Novo|RFdiffusion (Nature 2023)]] · [[@abramson2024Accurate|AlphaFold 3 (Nature 2024)]]

---

> [!abstract] 一句话核心突破（Executive Summary）
> 2026 年开年发表于 *Nature*（Vol. 649, pp. 183–193）的这篇里程碑工作，由 David Baker 团队（华盛顿大学蛋白质设计研究所 IPD）联合 Chang C. Liu 团队（UC Irvine，OrthoRep 发明者）完成，首次在**冷冻电镜（Cryo-EM）原子级结构层面**证实了**完全从头（*de novo*）计算设计表位特异性单域纳米抗体（VHH）、双链单链可变区（scFv）乃至全长 IgG1 抗体**的可行性。其开源工具链 **RFantibody** 通过“**全局刚体不变的 2D 框架模板条件化 + 靶点热点（Hotspot）引导的 CDR 局部 $SE(3)$ 扩散 + ProteinMPNN 仅设计 CDR 序列 + 微调 RoseTTAFold2 复合物过滤**”，在包括 PDB 中**零已知抗体的艰难梭菌毒素 TcdB Frizzled 结合位点**在内的多个疾病靶点上取得了原子级精确设计——其中流感血凝素（HA）VHH 的 CDR3 主链 RMSD 仅 **0.84 Å**（整体 1.45 Å），TcdB scFv6 的整体 RMSD 仅 **0.9 Å**、**全部 6 条 CDR 环主链 RMSD 均落在 0.2–1.1 Å**。

## 1. 文献定位与科学背景：为什么从头设计抗体比螺旋束结合蛋白难一个数量级？

### 1.1 抗体药物开发的“第一阶段”长期处于计算盲区

抗体药物是现代生物医药的绝对支柱：全球已有超过 **160 款**获批上市的抗体疗法，市场规模预计在未来 5 年内达到 **4450 亿美元**。传统抗体研发严格分为两个阶段：

1. **阶段一（表位特异性发现）**：寻找能结合目标抗原特定功能表位（epitope）的先导抗体；
2. **阶段二（亲和力成熟与成药性优化）**：对已有先导抗体进行突变优化、人源化与理化性质改良。

过去的计算抗体设计工作（如 Rosetta 界面序列重设计、CDR 环移植、或基于已有结合体的序列生成网络）几乎全部局限在**阶段二**，必须依赖一个现成的结合抗体作为起点。而**阶段一**至今仍高度依赖动物免疫、随机展示库筛选或患者 B 细胞分选，再耗时费力地进行表位定位（epitope mapping）——不仅周期漫长，而且面对免疫原性低、构象隐蔽或受糖链遮蔽的功能表位时常常束手无策。

### 1.2 物理直觉：为什么“原版（Vanilla）RFdiffusion”搞不定抗体？

尽管原版 RFdiffusion、BindCraft 和基于表面指纹的方法在设计**非抗体迷你蛋白结合体（miniprotein binders）**方面已经取得了惊人进展，但这些设计几乎无一例外依赖**规则二级结构（$\alpha$-螺旋束或 $\beta$-折叠片）**与靶点形成界面。当把原版 RFdiffusion 直接用于抗体设计时，会遭遇三大根本性物理与信息论壁垒：

![从头设计普通迷你蛋白结合体与从头设计抗体的物理与算法难点对比](../attachments/Zotero/bennett2026Atomically/concept1_antibody_design_challenge.webp)

> [!tip] 原理插图导读：为什么从头设计抗体难一个数量级？
> 如上图左侧所示，传统从头迷你蛋白（如三螺旋束）骨架刚性强、局域氢键网络高度规则，主链几何与氨基酸序列之间存在极强的局域耦合（strong local backbone-sequence coupling），结合时的构象熵损失（$-T\Delta S_{\text{conf}}$）极小，且 AlphaFold2 能够凭单序列轻松预测其折叠与对接，从而提供高效的自洽性（self-consistency）过滤。
> 反观右侧的抗体/纳米抗体：其免疫球蛋白 $\beta$-三明治框架（Framework）本身并不直接决定表位识别，真正的结合界面由高度可变的无规卷曲 **CDR 环**（尤其是超长且高度柔性的 **CDR-H3**）构成。这些环在游离态下具有巨大的构象熵，且抗体-抗原界面**完全不存在跨物种共进化 MSA（多序列比对）信号**——免疫系统的体细胞高频突变是针对特定抗原的“单次进化事件”，导致标准 AlphaFold2 无法准确预测抗体-抗原复合物结构，进而使“干实验过滤器”彻底失效。

| 对比维度 | 普通从头迷你蛋白结合体（如三螺旋束） | 从头抗体 / 纳米抗体（VHH / scFv） | 对计算设计管线的直接冲击 |
| :--- | :--- | :--- | :--- |
| **界面二级结构** | 规则 $\alpha$-螺旋或 $\beta$-链 | 非规则、高度柔性的 **CDR 环**（3 条或 6 条） | 原版 RFdiffusion 偏向生成螺旋界面，无法生成天然抗体 CDR 接触 |
| **构象熵惩罚** | 低（游离态与结合态构象几乎一致） | 极高（尤其长 **CDR-H3** 环的预组织极难） | 轻微的主链偏差或侧链排布错误即可导致结合自由能崩溃 |
| **骨架约束需求** | 骨架可完全自由生成 | 必须锁死临床验证的**人源化框架（Framework）**，仅重塑 CDR 环与对接位姿 | 需要解耦“框架内几何固定”与“抗体-抗原刚体自由度” |
| **共进化 MSA 信号** | 虽无跨链 MSA，但规则界面易被 AF2 能量景观捕获 | **完全无抗体-抗原共进化 MSA** | 标准 AlphaFold2 复合物预测失效，失去最重要的干实验过滤筛选器 |
| **成药性与免疫原性** `[背景补充]` | 非天然折叠，体内免疫原性与半衰期存疑 | 天然免疫球蛋白框架，可直接转成全长 **IgG1** 复用成熟 CMC 平台 | 临床转化价值极高，但需兼顾 CDR 人源化（如 OASis 评分） |

基于上述洞察，作者提出理想从头抗体设计方法的**三大硬指标**：
1. **任意靶点表位精准制导**：可将抗体定向引导至用户指定的任意抗原表面位点；
2. **框架锁定、聚焦 CDR 采样**：保持抗体框架序列与结构紧贴用户指定的高优化治疗性框架，将采样算力集中于 CDR 环；
3. **联合采样刚体对接位姿（Dock）**：不能把抗体死死钉在预设位置，而必须允许模型同步探索抗体相对于表位的多种刚体接近角度与朝向。

## 2. 核心方法深挖：RFantibody 端到端计算架构与过滤逻辑

作者将整套计算管线打包发布为开源仓库 **RFantibody**（`github.com/RosettaCommons/RFantibody`），由三大核心神经网络串联而成：**微调版 RFdiffusion（骨架与对接生成） $\rightarrow$ ProteinMPNN（CDR 序列设计） $\rightarrow$ 微调版 RoseTTAFold2（复合物结构验证与过滤）**，并在论文后半段引入了回顾性 **AlphaFold3 `ipTM` 过滤评估**。

![RFantibody 端到端从头抗体计算设计流程](../attachments/Zotero/bennett2026Atomically/concept2_rfantibody_pipeline.webp)

> [!tip] 原理插图导读：RFantibody 如何同时做到“框架不变”与“对接自由”？
> 上图完整拆解了 RFantibody 的四阶段流水线。最精妙的工程创新位于 **Stage 1 $\rightarrow$ Stage 2**：如何告诉扩散模型“抗体框架长什么样”，却又不提前限定“抗体停在抗原哪个位置”？作者巧妙借用了 RF2/RFdiffusion 的 **Template Track（模板轨道）**，将抗体框架编码为一个**全局坐标系无关的 2D 成对距离与二面角矩阵**（仅描述框架内部残基间的相对几何，完全抹去框架与靶点之间的 3D 相对坐标）。这样一来，当扩散过程从高斯平移噪声与 $SO(3)$ 均匀旋转噪声出发反向去噪（$X_T \to X_0$）时，网络既能把框架严丝合缝地还原回指定骨架，又能围绕橙色 **Hotspot（热点残基）** 自由旋转平移探索多样化对接位姿，并“雕刻”出全新的珊瑚色 CDR 环。

### 2.1 模块一：面向抗体微调的 RFdiffusion（Backbone & Dock 设计）

#### 物理与数学框架
RFdiffusion 采用 AlphaFold2 / RoseTTAFold2 的残基刚体帧（frame）表示法：每个氨基酸残基由其 $C_\alpha$ 三维坐标 $\mathbf{x}_i \in \mathbb{R}^3$ 和由 $N\text{-}C_\alpha\text{-}C$ 原子定义的局域刚体旋转矩阵 $\mathbf{R}_i \in SO(3)$ 唯一确定。在前向加噪过程中，经过 $T$ 个时间步：
- $C_\alpha$ 平移坐标逐步加入三维高斯噪声，最终趋向标准正态先验 $\mathcal{N}(\mathbf{0}, \mathbf{I})$；
- 残基刚体朝向在 $SO(3)$ 李群流形上做布朗运动（Brownian motion on $SO(3)$），最终趋向均匀分布。

训练时，从 PDB/SAbDab 抗体复合物数据集中抽取真实结构 $X_0$ 与随机时间步 $t$，施加 $t$ 步噪声得到 $X_t$；网络预测去噪后的结构 $pX_0$，并最小化真实结构 $X_0$ 与预测结构 $pX_0$ 之间的均方误差（MSE）损失：

$$\mathcal{L}_{\text{diff}} = \mathbb{E}_{X_0, t, X_t} \left[ \left\| X_0 - pX_0(X_t, t, \mathcal{C}_{\text{target}}, \mathcal{C}_{\text{fw}}, \mathcal{C}_{\text{hotspot}}) \right\|^2 \right]$$

其中条件输入包含靶点结构与序列 $\mathcal{C}_{\text{target}}$、全局不变框架模板 $\mathcal{C}_{\text{fw}}$、以及表位热点特征 $\mathcal{C}_{\text{hotspot}}$。

> [!info] 关键实现细节与原文核查
> - **微调数据集**：主要在抗体复合物结构数据集上对 RFdiffusion 进行微调（训练数据集公开于 Zenodo `10.5281/zenodo.15741710`）；具体的训练 epoch 数、学习率、加噪步数 $T$ 及 SAbDab 与通用 PDB 样本的混合比例在**原文正文及扩展数据未报告（位于在线 Supplementary Information 的 Methods 中）**。
> - **全局刚体不变模板（Global-frame-invariant template）**：框架结构以残基对之间的**成对距离（pairwise distances）和二面角（dihedral angles）的 2D 矩阵**形式送入 template track（灵感源自 trRosetta 可从 2D 几何图精确重构 3D 结构的特性）。因为框架模板与靶点模板之间**不编码跨链相对空间位置**，所以模型在去噪时可以自主探索多样的刚体对接（dock）模式。
> - **Hotspot 热点特征**：在靶点抗原残基上附加一个 one-hot 编码的 `hotspot` 特征；训练期间向网络提供一部分真实与抗体 CDR 发生接触的抗原残基，从而使模型学会在推理阶段将设计的 CDR 环精准“吸”向用户指定的任意表位。
> - **泛化性而非记忆（Extended Data Fig. 1）**：通过 BLASTp 将全部实验测试的 VHH 的 CDR 环与 SAbDab 训练集比对，发现设计的 CDR 序列与训练集存在显著差异；且 **28 个经 SPR 证实结合的 VHH** 与训练集相似度之间**无任何正相关**（Extended Data Fig. 1A 红色竖线）。

### 2.2 模块二：ProteinMPNN 局部序列设计

在 RFdiffusion 生成抗体-抗原复合物主链后，作者使用**未修改的原版 ProteinMPNN** 进行逆向折叠（inverse folding）：
- **输入**：靶点结构、靶点序列、RFdiffusion 生成的抗体主链结构、以及抗体框架序列；
- **设计范围**：**严格锁定框架（Framework）序列不变，仅设计 CDR 环上的氨基酸序列**。
- **已知短板（Discussion 坦诚披露）**：由于未对 ProteinMPNN 进行抗体专属微调，当前设计出的 CDR 序列在 **OASis（BioPhi）人源化评分**上仍略低于临床治疗性抗体（Supplementary Fig. 1d），未来结合抗体专属逆向折叠模型（如 AbMPNN 等）有望进一步降低免疫原性风险。

### 2.3 模块三：微调 RoseTTAFold2（RF2）干实验过滤与回顾性 AlphaFold3 评估

为什么需要专门微调一个结构预测器作为过滤器？因为设计管线每次会产生海量候选构象，必须依靠“**自洽性（self-consistency）**”——即用独立结构预测网络从头重预测所设计序列的复合物结构，检验预测结果与设计模型是否高度一致且置信度极高——来富集真正能结合的分子。

#### 微调 RoseTTAFold2 的“特权信息”策略与精确阈值
作者针对抗体结构对 RoseTTAFold2 进行了微调，并利用了**从头设计场景独有的“特权信息（privileged information）”**：在常规抗体结构预测中我们不知道抗原结合位点，但在从头设计中，**靶点的结合态（holo）结构以及目标表位（hotspots）是已知的**！因此训练和推理时，微调 RF2 接收靶点 holo 结构、靶点序列、一定比例的 hotspot 残基以及设计的抗体序列，仅需预测抗体 CDR 构象与正确的对接朝向。

- **单体预测能力（Extended Data Fig. 2E–F）**：在 2023 年 1 月 13 日（训练集截止日期）之后发布、且与训练集靶点相似度 $<30\%$ 的 **86 个独立抗体**单体基准测试中，微调 RF2 整体预测精度显著优于 IgFold（配对 $t$ 检验 $p = 0.026$），在最难的 **CDR-H3** 上优势尤为显著（$p = 0.0003$）。
- **复合物过滤基准与核心阈值（Extended Data Fig. 2C–D & Extended Data Fig. 3）**：
  - **置信度与精度校准**：当提供 **100% hotspots + 靶点 holo 结构**时，满足 **平均 `pAE < 10`** 的预测中，有 **80.3%** 的复合物与真实晶体结构偏差在 **2 Å RMSD** 以内；若仅提供 **10% hotspots**，该比例降至 **52.6%**；若**完全不提供 hotspots**，微调 RF2 几乎丧失区分真假复合物的能力。
  - **RF2 干实验通过标准（RF2-approved）**：复合物预测与设计模型的 **$\text{RMSD} < 2\text{ Å}$** 且 **$\text{pAE} < 10$**（同时参考结合概率评分 `pBind`）。
  - **正交物理能量与成药性评估（Rosetta）**：通过上述 RF2 过滤的 VHH 与 scFv 设计，经 Rosetta 评估的结合自由能 **`ddG`** 仅略逊于天然 VHH/Fab；而在空间聚集倾向（**SAP**，Spatial Aggregation Propensity）指标上，设计 VHH 略高于天然 VHH，设计 scFv 反而**低于**天然 Fab（聚集风险更低）。
  - **特异性交叉验证（Extended Data Fig. 3B, E）**：将设计好的 VHH/scFv 序列与非目标的诱饵蛋白（decoy targets）配对输入微调 RF2，极少产生高置信度预测，表明模型学到了表位特异性界面识别。

> [!warning] 关键反思：为什么微调 RF2 的过滤能力仍然有限，而 AlphaFold3 带来了转折？
> 作者在文中非常诚实地指出，本研究实际实验筛选时采用了提供 **100% 界面热点（hotspots）** 的微调 RF2 过滤设置——这相当于给了预测器过强的“提示”，降低了过滤器的严格度，直接导致了**较低的实验命中率（0%–2%）**以及 **SARS-CoV-2 RBD VHH 的错位结合失败**。
> 在设计工作完成后 **AlphaFold3（AF3）** 正式发布，作者对其进行了**回顾性评估（Extended Data Fig. 10）**：
> - **AF3 输入配置**：为靶点提供 MSA + 模板，为 VHH/scFv 仅提供模板（**不提供 MSA**，因从头设计的 CDR 无有意义的自然同源序列）；scFv 评估取 10 个随机种子中的最大 `ipTM`。
> - **VHH 回顾性表现**：AF3 界面置信度指标 **`ipTM`** 对实验结合成功与否的区分能力达到 **$\text{AUC} = 0.86$**（注：主要由流感 HA 结合体主导）；所有下单测试的 VHH 设计中仅有 **9%** 满足 `ipTM > 0.6`。更关键的是，**AF3 精准预测出了失败的 SARS-CoV-2 VHH 实际发生的框架介导错位结合模式**——若当初用 AF3 过滤，该失败设计根本不会被送去湿实验！
> - **scFv 回顾性表现**：初始亲本 scFv 文库中仅有 **4%** 满足 `ipTM > 0.85`，但最终经实验证实结合 TcdB 的 **6 个组合组装 scFv 中有 5 个**突破了 `ipTM > 0.85` 阈值，且组合后的成功设计的 `ipTM` 显著高于衍生它们的 12 个亲本设计（双侧 $t$ 检验，$p = 0.0025$）。

```mermaid
flowchart LR
    A["输入条件: 靶点结构/序列 + 表位Hotspots + 固定框架2D模板"] --> B["微调版 RFdiffusion: SE(3)扩散同步生成CDR主链与对接位姿"]
    B --> C["ProteinMPNN: 锁定框架序列, 仅设计CDR序列"]
    C --> D["干实验过滤: 微调RF2 (pAE < 10, RMSD < 2 Å) + Rosetta ddG/SAP"]
    D --> E{"抗体形式分流"}
    E -- "单域 VHH (3条CDR)" --> F["400-bp 寡核苷酸合成: 9,000设计YSD 或 95设计E.coli/SPR"]
    E -- "双链 scFv (6条CDR)" --> G["结构聚类 (高TM-score) + VH/VL组合PCR建库 (~10^7)"]
    F --> H["SPR亲和力 + 表位竞争验证"]
    G --> H
    H --> I["OrthoRep 体内连续进化 (~100倍亲和力成熟)"]
    I --> J["高分辨 Cryo-EM 原子级结构核验"]
    J -. "反馈升级过滤器: AlphaFold3 ipTM (AUC = 0.86)" .-> D
```

## 3. VHH 与 scFv 架构博弈：为什么固定配对 scFv 全军覆没，而“结构感知组合建库”破局？

在完成单域纳米抗体（VHH）的验证后，作者向更接近临床主流全长抗体的**双链单链可变区（scFv）**发起冲击。然而，从 3 条 CDR（VHH）跃升至 6 条 CDR（scFv），并不是简单的“工作量翻倍”，而是触发了**组合误差放大效应**与**基因合成物理瓶颈**的双重危机。

![VHH 与 scFv 结构特点及结构感知组合建库策略对比](../attachments/Zotero/bennett2026Atomically/concept3_vhh_vs_scfv_design.webp)

> [!tip] 原理插图导读：单链 VHH 与双链 scFv 的设计范式差异
> 如上图左侧所示，VHH（基于广泛使用的人源化骆驼科框架 `h-NbBcII10F-GLA`）仅含一条多肽链（约 15 kDa）和 3 条 CDR 环，其突出的长 CDR3 擅长插入抗原凹陷口袋（如流感 HA 茎部槽隙或 TcdB 界面），且全长基因可直接通过 Twist 400-bp 寡核苷酸芯片合成，轻松完成 9,000 个设计的酵母展示或 95 个设计的大肠杆菌小通量筛选。
> 右侧的 scFv（基于曲妥珠单抗/赫赛汀框架 `hu4D5-8`，由 `(G4S)3` 柔性接头连接 VH 与 VL）需同时从头构建 **6 条 CDR 环**协同结合更平坦、更宽广的表位。一方面，scFv 基因过长无法直接由单对寡核苷酸芯片准确配对合成；另一方面，**只要 6 条 CDR 中有任意 1 条设计不理想，就会破坏整个复合物的结合**——正因如此，作者构建的**固定配对（fixed-pairing）scFv 文库在实验中未能筛出任何结合体（Supplementary Fig. 13）**！

### 破局绝招：结构感知的 VH/VL 组合组装（Structure-Aware Combinatorial Assembly）

面对“固定配对失败”的困境，作者充分发挥了**基于结构的设计（structure-based design）**独有的降维打击优势：由于每个计算设计都自带精确的 3D 复合物坐标，作者不再把每个设计当作孤立个体，而是：

1. **按对接位姿进行结构聚类**：计算所有 scFv 设计之间的两两 **TM-score**，将结合在同一表位且**对接朝向高度重叠（nearly superimposable）**的设计归入同一个结构簇（cluster）；
2. **筛选大规模子池（Subpools）**：仅保留包含 **$\ge 100$ 个设计**的大型结构簇作为独立 PCR 子池（每个子池需 3 轮独立 PCR 反应）；
3. **簇内 VH $\times$ VL 自由组合扩增**：在同一个结构簇内部，将不同设计的重链（VH）与轻链（VL）进行组合混配！由于簇内所有设计共享几乎一致的 3D 对接几何，来自设计 A 的优质 VH 与来自设计 B 的优质 VL 拼接后仍能在空间上无缝契合，从而一举抵消单个设计中某一条 CDR 存在瑕疵的概率。
4. **理论库容匹配酵母转化极限**：每个目标的理论库容为 $\text{簇数量} \times (\text{簇大小})^2$。作者通过调节 TM-score 聚类阈值，将 TcdB 与 PHOX2B 的组合文库理论规模精准控制在约 **$10^7$（一千万）**，恰好匹配酿酒酵母的转化效率上限（Extended Data Fig. 7B–C）。
5. **计算验证（Extended Data Fig. 7A）**：无论是微调 RF2（`pBind`）还是 AlphaFold3（`ipTM`），都证实**高 TM-score 结构簇内的 VH/VL 组合配对**能以与原设计相近的高频率维持高置信度结合预测；相反，**结构无关的随机配对（structure-agnostic random pairing）**几乎无法产生有效结合体。

## 4. 湿实验全景复盘：靶点通量、亲和力 $K_D$、OrthoRep 进化与 Cryo-EM 原子级核验

### 4.1 全靶点湿实验筛选通量、命中率与亲和力总表

> [!important] 严守数据核查声明
> 本研究共测试了 **6 个疾病相关靶点（7 个表位）**：VHH 覆盖 **流感 H1 HA（茎部）、*C. difficile* TcdB（Frizzled 表位）、RSV F 蛋白（Site I 与 Site III）、SARS-CoV-2 Spike RBD、IL-7R$\alpha$**；scFv 覆盖 **TcdB（Frizzled 表位）** 与神经母细胞瘤靶点 **PHOX2B (`QYNPIRTTF`)–HLA-C*07:02**（注：是人类癌症免疫肽-MHC 复合物 **PHOX2B**，而非细菌双组分系统 PhoPQ）。各靶点独立命中率明细位于在线 *Supplementary Methods Table 6*（本 29 页主文 PDF 未附该表），正文明确报告总体命中率范围为 **0%–2%**，且 Extended Data Fig. 1A 指出全研究共经 SPR 证实了 **28 个结合 VHH**。

| 靶点抗原（表位） | 抗体形式与框架 | 湿实验筛选通量与方法 | 代表性原始从头命中及 $K_D$ | 表位竞争 / 功能 / 特异性验证 | 亲和力成熟（OrthoRep）或全长转化 | 结构解析分辨率与原子级 RMSD 核验 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **流感 H1 HA**（A/USA:Iowa/1943 H1N1 茎部保守表位） | VHH (`h-NbBcII10F-GLA`) | YSD **9,000** 设计 **+** *E. coli*/SPR **95** 设计 | **`VHH_flu_01`：$78\text{ nM}$**；另有 546 nM、698 nM、790 nM（对昆虫细胞 HA 单体） | 4 个测试设计中仅 `VHH_flu_01` 能结合天然糖基化 HA 三聚体（N296 糖链重定位） | 进行 OrthoRep 成熟（~100 倍提升；精确成熟后 $K_D$ 见在线 Supp. Fig. 3，正文未报告） | **Cryo-EM 3.0 Å**（2 VHH/三聚体，~66% 颗粒结合）；整体主链 **RMSD = 1.45 Å**，**CDR3 RMSD = 0.84 Å**（正文约 0.8 Å），关键残基 V100/V101/S103/F108 侧链吻合 |
| ***C. difficile* TcdB**（DRBD 区 **Frizzled 表位**，PDB 中**零已知抗体**） | VHH (`h-NbBcII10F-GLA`) | *E. coli* + 单浓度 SPR **95** 设计 | **`VHH_TcdB_H2`：$262\text{ nM}$**（正文约 260 nM） | 与迷你蛋白 **FZD48 (PDB 9CM5)** 完全竞争；对 70% 同源毒素 **TcsL 无结合**；CSPG4-KO Vero 细胞中和 **$\text{EC}_{50} = 460\text{ nM}$** | **`VHH_TcdB_H2_ortho`**（OrthoRep 提升约 2 个数量级至个位数/亚 nM；精确数值正文未报告） | 亲本 **Cryo-EM 4.6 Å**、成熟体 **Cryo-EM 5.7 Å**；刚体对接与设计高度吻合，证实 **OrthoRep 完美保留原始表位与对接角度** |
| **RSV F 蛋白**（Site III / Site I） | VHH (`h-NbBcII10F-GLA`) | YSD **9,000** 设计 / 表位 | Site III **`VHH_RSV_01`：$1.4\ \mu\text{M}$**；Site I 原文正文未报告命中 | 原文正文未报告竞争实验 | 原文未报告 | 原文未报告 |
| **SARS-CoV-2 Spike RBD** | VHH (`h-NbBcII10F-GLA`) | YSD **9,000** 设计 | **`VHH_RBD_D4`：$5.5\ \mu\text{M}$** | 与迷你蛋白 **AHB2 (PDB 7UHB)** 完全竞争；仅结合 RBD “up” 构象 | **`VHH_RBD_D4_ortho19`**（OrthoRep 提升约 2 个数量级；精确数值正文未报告） | **Cryo-EM 全局 3.9 Å** + 局域精修：**设计失败案例！** 虽结合正确表位，但实际呈**框架介导的错位结合**（回顾性 AF3 准确预测了该错位） |
| **IL-7R$\alpha$** | VHH (`h-NbBcII10F-GLA`) | *E. coli* + SPR **95** 设计 | 原文主图未列出阳性命中（总体命中率 0%–2%） | 原文未报告 | 原文未报告 | 原文未报告 |
| ***C. difficile* TcdB**（DRBD 区 **Frizzled 表位**） | scFv (`hu4D5-8`) & 全长 IgG1 | 固定配对库：**0 命中**；结构感知组合库：**$\sim 10^7$ 理论库容**（YSD） | 获 6 个独特 scFv（分属 2 个结构簇）：**`scFv5`：$460\text{ nM}$**；**`scFv6`：$72\text{ nM}$** | `scFv5` 与 **Frizzled-7** 竞争，不与 **CSPG4** 竞争 | 转化为全长 **IgG1**：`scFv5-IgG1` **$380\text{ nM}$**；`scFv6-IgG1` **$68\text{ nM}$** | **`scFv6` Cryo-EM 3.6 Å**：整体 **RMSD = 0.9 Å**，6 条 CDR 主链 RMSD 分别为 **H1=0.4, H2=0.3, H3=0.7, L1=0.2, L2=1.1, L3=0.2 Å**；**`scFv5` Cryo-EM 6.1 Å**（不同接近角度，刚体吻合） |
| **PHOX2B (`QYNPIRTTF`)–HLA-C*07:02**（二硫键稳定 pHLA） | scFv (`hu4D5-8` 及 `10LH` 框架，HL/LH 朝向) | 结构感知组合库：**$\sim 10^7$ 理论库容**（YSD） | **`B1.2.1`：$400\text{ nM}$ (SPR) / $1\ \mu\text{M}$ (ITC)** | 精准靶向多肽 **R6** 残基，对 **R6A 点突变体完全无结合**；但制成 4-1BB CAR-T 对神经母细胞瘤细胞**无杀伤活性** | 原文未报告 | 未做 Cryo-EM；AF3 预测 R6 与 CDRH3 (E105, T103)、CDRL1 (D162)、CDRL2 (S178) 形成极性接触 |

### 4.2 从头命中 $\rightarrow$ OrthoRep 体内亲和力成熟 $\rightarrow$ Cryo-EM 原子级验证闭环

![从头原始命中到 OrthoRep 亲和力成熟与高分辨 Cryo-EM 验证闭环](../attachments/Zotero/bennett2026Atomically/concept4_affinity_maturation_cryoem_loop.webp)

> [!tip] 原理插图导读：如何把“几十至几百纳摩尔的从头起点”锻造成临床级高亲和力抗体？
> 正如作者在 Fig. 1f 中强调的，RFantibody 的核心贡献是攻克最难的“**阶段一：从零生成表位精准的初始结合体**”（通常耗时：*E. coli*/SPR 约 2 周、YSD 约 6 周）。由于初始设计亲和力多处于数十至数百 nM 乃至低 $\mu\text{M}$ 区间，作者将其无缝接入 **OrthoRep** 酵母体内连续超突变系统（通过正交易错 DNA 聚合酶 TP-DNAP1 在线性胞质质粒上以基因组百万倍速率持续突变目标 VHH 基因，配合流式 FACS 筛选）。
> 实验证明，OrthoRep 可将初始 VHH 的亲和力**提升约两个数量级（~100 倍）**至个位数纳摩尔或亚纳摩尔水平，且 **5.7 Å Cryo-EM 证实亲和力成熟后的 `VHH_TcdB_H2_ortho` 完好保留了最初设计的表位与对接角度**，没有发生“表位漂移（epitope drift）”。而底部的回顾性 **AF3 `ipTM` 反馈闭环**则能提前踢出像 SARS-CoV-2 VHH 这样的框架错位假阳性，大幅提升未来迭代的湿实验效率。

## 5. 全文图表索引与逐图逐 Panel 深度解剖

### 5.1 全文主图与扩展数据图总索引

| 图号 | 英文标题摘要 | 核心科学结论 | 对应嵌入原图 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | Overview of RFdiffusion for antibody design | 展示 $SE(3)$ 去噪、全局不变 2D 框架模板、多对接位姿采样、Hotspot 表位制导及端到端管线 | `assets/fig1_rfdiffusion_antibody_overview.webp` |
| **Fig. 2** | Biochemical characterization of designed VHHs | 展示 RSV Site III、流感 HA、SARS-CoV-2 RBD 和 TcdB 四个靶点最优 VHH 的 SPR 动力学与表位竞争 | `assets/fig2_vhh_biochemical_spr.webp` |
| **Fig. 3** | Cryo-EM structural characterization of VHHs (HA & TcdB) | 3.0 Å 流感 HA 复合物证实 CDR3 亚埃级精度（0.84 Å）及 N296 糖链重排；4.6 Å/5.7 Å TcdB 复合物证实 OrthoRep 保持结合位姿 | `assets/fig3_vhh_cryoem_ha_tcdb.webp` |
| **Fig. 4** | Biochemical characterization of combinatorially assembled scFvs | 展示 6 个 TcdB scFv 的序列、AF3 结构、SPR（`scFv6` 72 nM $\to$ IgG1 68 nM）、Frizzled-7 竞争，以及 PHOX2B scFv `B1.2.1` 对 R6A 的单点特异性 | `assets/fig4_scfv_combinatorial_spr.webp` |
| **Fig. 5** | Cryo-EM structural characterization of two TcdB scFvs | 3.6 Å `scFv6` 复合物证实全部 6 条 CDR 环原子级精度（0.2–1.1 Å）；6.1 Å `scFv5` 证实同表位不同接近角度 | `assets/fig5_scfv_cryoem_tcdb.webp` |
| **Ext. Data Fig. 1** | Designed VHH are dissimilar to the training dataset | BLASTp 证明 28 个 SPR 阳性 VHH 与 SAbDab 训练集无相似度富集，结构迥异于 PDB 最近邻抗体 | 详见原文扩展图（第 13–14 页） |
| **Ext. Data Fig. 2** | Fine-tuned RF2 distinguishes true vs decoy complexes | 100% hotspots 下 `pAE < 10` 有 80.3% 落在 2 Å 内；单体预测 CDR-H3 显著优于 IgFold ($p=0.0003$) | 详见原文扩展图（第 15–16 页） |
| **Ext. Data Fig. 3** | Fine-tuned RF2 recapitulates designs & Rosetta metrics | 验证 VHH/scFv 的 RF2 自洽性、跨靶点特异性以及 Rosetta `ddG` 与 `SAP` 分布 | 详见原文扩展图（第 17–18 页） |
| **Ext. Data Fig. 4** | Analysis of SPR competition assays & TcdB neutralization | 量化 TcdB/RBD 竞争实验，展示 `VHH_TcdB_H2` 对 TcsL 无交叉及 CSPG4-KO 细胞中和 $\text{EC}_{50}=460\text{ nM}$ | 详见原文扩展图（第 19 页） |
| **Ext. Data Fig. 5–6** | Cryo-EM statistics for HA VHH & OrthoRep TcdB VHH | 展示 HA 局域分辨率（核心 2.3 Å 至 VHH 外缘 3.7 Å）、FSC=0.143 曲线及颗粒朝向分布 | 详见原文扩展图（第 20–21 页） |
| **Ext. Data Fig. 7** | Computational validation of combinatorial assembly | 证明高 TM-score 簇内配对保持高 RF2 `pBind` 与 AF3 `ipTM`，并展示簇数与理论库容 $\sim 10^7$ 曲线 | 详见原文扩展图（第 22 页） |
| **Ext. Data Fig. 8** | Characterization of TcdB- and PHOX2B-binding scFvs | YSD 流式滴定、竞争分析及 `B1.2.1` 在 HL/LH 与双框架下的 SPR/ITC（$1\ \mu\text{M}$）数据 | 详见原文扩展图（第 23–24 页） |
| **Ext. Data Fig. 9** | Cryo-EM statistics for TcdB–scFv6 | 10,897 张 Glacios/K3 电影，41,837 结合颗粒 vs. 14,384 apo 颗粒，FSC 曲线与局域分辨率图 | 详见原文扩展图（第 25 页） |
| **Ext. Data Fig. 10** | AlphaFold3 retrospectively predicts binders | VHH 的 AF3 `ipTM` ROC 曲线 $\text{AUC}=0.86$；TcdB 组合 scFv `ipTM` 显著高于亲本（$p=0.0025$） | 详见原文扩展图（第 26 页） |

### 5.2 主图 1（Fig. 1）逐 Panel 深度解剖：RFantibody 算法原理全景

![Fig. 1｜RFdiffusion 抗体设计框架总览](../attachments/Zotero/bennett2026Atomically/fig1_rfdiffusion_antibody_overview.webp)

- **Panel a（$SE(3)$ 反向扩散去噪过程）**：从时间步 $T$ 的三维高斯平移噪声 $\mathcal{N}(0, 1)$ 与均匀 $SO(3)$ 旋转噪声出发，在靶点抗原（青绿色表面）与热点残基（橙色）的条件约束下，经 $X_T \to X_t \to X_{t-1} \to X_0$ 逐步去噪，最终生成结合在目标表位的从头 scFv（粉红与深蓝双链）。
- **Panel b（通过 2D 模板自由切换抗体形式）**：框架结构和序列作为 2D 成对距离/二面角矩阵输入模板轨道——输入单域矩阵即生成 **VHH**（上），输入双域矩阵即生成 **scFv**（下），架构高度统一。
- **Panel c（全局不变模板带来的对接多样性）**：因为 2D 模板不编码框架与靶点之间的相对 3D 坐标，同样的模板输入可采样出迥异的刚体对接角度（Diverse antibody docks），避免人为预设停靠位姿带来的局部最优陷阱。
- **Panel d（Hotspot 热点精确表位制导）**：同一个靶点抗原上，指定左侧橙色热点时抗体结合于左侧表位，切换为右侧洋红色热点时抗体精准转移至右侧表位，直观展示了表位可编程性。
- **Panel e（三步计算管线与精确输入清单）**：
  1. **RFdiffusion backbone design**：输入 Target structure + Target sequence + Hotspots + Internal framework structure & sequence；
  2. **ProteinMPNN CDR sequence design**：输入 Target structure + Target sequence + Designed antibody structure + Framework sequence（仅设计 CDR）；
  3. **Fine-tuned RoseTTAFold2 in silico filtering**：输入 Target structure + Target sequence + Antibody sequence（注：图注明确提醒，本文工作时尚未发布的 AlphaFold3 实际上是比微调 RF2 更强的成功预测器）。
- **Panel f（在完整抗体开发链中的定位）**：本管线攻克“表位特异性发现”，下游可灵活对接 **YSD（下单寡核苷酸后约 6 周）** 或 ***E. coli* 表达 + SPR（约 2 周）** 进行实验验证，再通过 **OrthoRep** 完成亲和力成熟与先导优化。

### 5.3 主图 2（Fig. 2）逐 Panel 深度解剖：四靶点 VHH 的 SPR 动力学与表位竞争

![Fig. 2｜从头设计 VHH 的生物化学与 SPR 表征](../attachments/Zotero/bennett2026Atomically/fig2_vhh_biochemical_spr.webp)

- **Panel a（RSV Site III：`VHH_RSV_01`）**：从 9,000 个设计的 YSD 筛选后转 *E. coli* 可溶表达，SPR 单循环动力学（蓝实线为实测，黑虚线为 1:1 全局拟合）测得 $K_D = 1.4\ \mu\text{M}$；左侧结构模型展示粉红 VHH 停靠于青绿色 RSV 靶点的橙色表位。
- **Panel b（流感 H1 HA 茎部：`VHH_flu_01`）**：同样经 9,000 设计 YSD 筛选 + *E. coli* 表达，SPR 测得原始从头结合体亲和力高达 **$K_D = 78\text{ nM}$**，展现出清晰的结合与解离相。
- **Panel c（SARS-CoV-2 RBD：`VHH_RBD_D4`）**：9,000 设计 YSD 筛出，SPR 测得 $K_D = 5.5\ \mu\text{M}$（中图）。**右图竞争实验**是关键质控：当先流过已知结合同一表位的结构解析迷你蛋白 **AHB2 (PDB 7UHB)** 后再注入 VHH（青绿曲线），响应与单独注入 AHB2（黑虚线）完全重合，不再出现单独注入 VHH（蓝线）时的跃升信号，证实竞争发生在预定表位。
- **Panel d（*C. difficile* TcdB Frizzled 表位：`VHH_TcdB_H2`）**：仅通过 **95 个设计的 *E. coli* 低通量 SPR 筛选**即命中 **$K_D = 262\text{ nM}$** 结合体（中图）；右图证实其与已知结合 Frizzled 位点的迷你蛋白 **FZD48 (PDB 9CM5)** 完全竞争。需要强调的是，**PDB 中此前不存在任何结合 TcdB Frizzled 位点的抗体或 VHH**，彻底排除了模型记忆训练集的可能。

### 5.4 主图 3（Fig. 3）逐 Panel 深度解剖：流感 HA 与 TcdB VHH 的 Cryo-EM 原子级验证

![Fig. 3｜流感血凝素与 TcdB 纳米抗体的冷冻电镜结构验证](../attachments/Zotero/bennett2026Atomically/fig3_vhh_cryoem_ha_tcdb.webp)

#### 上半部（Panels a–h）：3.0 Å 流感 H1 HA 三聚体–`VHH_flu_01` 复合物（原子级精度巅峰）
- **Panels a–c**：2D 分类平均（a）与 **3.0 Å** 3D 重构密度图（b）及原子模型（c，浅黄为 HA，深蓝为实验 VHH，青色球状为 N-连接糖链）显示，约 **66%** 的天然糖基化 HA 三聚体（A/USA:Iowa/1943 H1N1）在茎部结合了最多 **2 分子 `VHH_flu_01`**。
- **Panel d & e（亚埃级 CDR3 主链与侧链旋转异构体吻合）**：实验解析的 CDR3（深蓝）与计算设计模型（灰色）叠合，**CDR3 主链 RMSD 仅 0.84 Å**（d）；放大的界面细节（e）显示，从头设计的 CDR3 关键接触残基 **V100、V101、S103、F108** 的侧链朝向（rotamers）与 3.0 Å 电镜模型高度一致！
- **Panel f & g（整体对接角度与骨架精度）**：将复合物按 HA 叠合（f），VHH 的接近角度与设计模型严丝合缝；单独叠合 VHH 主链（g），整体 **RMSD = 1.45 Å**。
- **Panel h（糖链重定位机制）**：对比未结合（Apo protomer，左）与结合态（Bound protomer，右）HA 亚基发现，在未结合亚基中 **N296 糖链**部分遮挡了茎部目标表位，而在结合态中该糖链发生明显**重定位（repositioned）**让出空间——这合理地解释了为何三聚体呈部分占据（最多结合 2 个 VHH），也提示了未来整合全原子糖链建模（如 RFdiffusion All-Atom）的重要性。

#### 下半部（Panels i–n）：TcdB 全长毒素与亲本/成熟体 VHH 复合物（证实亲和力成熟不漂移）
- **Panels i–k（亲本 `VHH_TcdB_H2`，4.6 Å）**：2D 分类（i）可见全长 TcdB（含 GTD、DRBD、CROPs 结构域）上伸出的 VHH 密度，但呈结合与未结合混合态；经局部精修获得 **4.6 Å** 密度图（j），先将 TcdB 片段刚体拟合进密度图再对齐完整设计模型（k），VHH（深蓝）与预测模型（灰色）在 DRBD Frizzled 表位高度吻合。
- **Panels l–n（OrthoRep 成熟体 `VHH_TcdB_H2_ortho`，5.7 Å）**：经 OrthoRep 提升约 100 倍亲和力后，2D 分类（l）中结合态颗粒比例显著上升；**5.7 Å** 重构（m）与刚体对齐（n，粉红为成熟体 VHH）证明，**亲和力成熟未引发任何可检测的表位偏移或对接角度变化**。

### 5.5 主图 4（Fig. 4）逐 Panel 深度解剖：组合组装 scFv（TcdB & PHOX2B）的生化表征

![Fig. 4｜六条 CDR 从头设计并组合组装的 scFv 生化表征](../attachments/Zotero/bennett2026Atomically/fig4_scfv_combinatorial_spr.webp)

- **Panel a（6 个 TcdB scFv 的多序列比对）**：展示 `scFv1`–`scFv6` 全部 6 条 CDR（CDRH1/2/3、CDRL1/2/3）的序列；`scFv1`–`scFv5` 来自同一结构簇（序列高度相似，尤其 CDRH3），而 `scFv6` 来自截然不同的第二结构簇，具有完全不同的 CDRH3 长度与序列特征。
- **Panels b & c（AF3 复合物结构预测）**：`scFv5`（粉红，b）与 `scFv6`（深蓝，c）结合在 TcdB 相似但不完全相同的 Frizzled 表位上，且 `scFv6` 相对于 `scFv5` 发生明显旋转。
- **Panels d–f（`scFv5` 及其全长 IgG1）**：`scFv5` 的 SPR 亲和力为 **$460\text{ nM}$**（d）；计算界面（e）显示 VH（H32, E99, N100, R101, F102）与 VL（W165, A186, L230 等）协同形成氢键与疏水接触；转化为**全长 IgG1** 后亲和力保持甚至略提升至 **$380\text{ nM}$**（f）。
- **Panels g–i（最强命中 `scFv6` 及其全长 IgG1）**：`scFv6` 的 SPR 亲和力达 **$72\text{ nM}$**（g）；界面图（h）展示 VH（N31, K57, D101, P102, Y103, Y106）与 VL（S168, R187, R203, N230, D231）密集的极性相互作用网络；转化为**全长 IgG1** 后亲和力稳定保持在 **$68\text{ nM}$**（i），证明从头设计 scFv 可无缝转成标准单抗药物格式。
- **Panel j（受体竞争验证）**：固定 `scFv5`，流过 50 nM TcdB RBD 时，加入 1 $\mu\text{M}$ **Frizzled-7**（橙线）或自身 `scFv5`（红线）几乎彻底阻断结合，而加入结合另一表位的 **CSPG4**（绿线）与对照（蓝线）完全重合，铁证 on-target 特异性。
- **Panels k–n（神经母细胞瘤靶点 PHOX2B–HLA-C*07:02 的 scFv `B1.2.1`）**：
  - 稳态 SPR 拟合（k）测得 **$K_D = 400\text{ nM}$**（ITC 为 $1\ \mu\text{M}$）；
  - 原始 SPR 滴定曲线（l）对比野生型 `PHOX2B`（黑实线）与单点突变体 `PHOX2B(R6A)`（橙虚线），突变体**完全无结合信号**，实现单氨基酸分辨率的多肽中心识别；
  - AF3 结构预测（m, n）解释了机制：PHOX2B 多肽的 **R6** 残基暴露于溶剂表面，`B1.2.1` 利用 **CDRH3（E105, T103）、CDRL1（D162）和 CDRL2（S178）** 共同围成带负电/极性口袋精准螯合 R6。

### 5.6 主图 5（Fig. 5）逐 Panel 深度解剖：TcdB scFv 的 Cryo-EM 原子级里程碑

![Fig. 5｜两个 TcdB 结合 scFv 的冷冻电镜结构验证](../attachments/Zotero/bennett2026Atomically/fig5_scfv_cryoem_tcdb.webp)

- **Panels a–d（`scFv6`–全长 TcdB 的 3.6 Å Cryo-EM 结构）**：2D 分类（a）与 **3.6 Å** 3D 重构（b，来自 41,837 个结合颗粒）清晰解析出全长 TcdB（GTD、CPD、DRBD、CROPs）及停靠在 DRBD Frizzled 表位的 `scFv6`。图 c 将实验解析的 `scFv6`（VH 深蓝、VL 粉红）与设计组合模型（灰色）叠合于 TcdB 表面，双链相对取向与表位停靠位置几乎严丝合缝。
- **Panel e & f（人类历史上首次 6 条从头设计 CDR 全部原子级验证）**：
  - 整个 scFv 折叠主链与设计模型的 **$\text{RMSD} = 0.9\text{ Å}$**（e）；
  - 逐条拆解全部 6 条 CDR 环（f），其主链 RMSD 全部处于亚埃级或 1 Å 级惊人精度：
    - **CDRH1 = 0.4 Å**，**CDRH2 = 0.3 Å**，**CDRH3 = 0.7 Å**
    - **CDRL1 = 0.2 Å**，**CDRL2 = 1.1 Å**，**CDRL3 = 0.2 Å**
- **Panel g（CDRH3 侧链旋转异构体核验）**：3.6 Å 高分辨密度图进一步证实，CDRH3 关键界面残基的侧链构象（rotamers）同样与计算设计预测高度一致。
- **Panels h–j（第二结构簇 `scFv5` 的 6.1 Å Cryo-EM 验证）**：2D 分类（h）与 **6.1 Å** 3D 重构（i）以及刚体拟合（j）证实，`scFv5` 如设计预期以**不同于 `scFv6` 的旋转接近角度**精准结合在同一 Frizzled 表位上，证明 RFantibody 不仅能命中表位，还能在原子层面精确控制抗体的空间接近姿态。

## 6. 批判性审视、现存瓶颈与未来演进方向

> [!warning] 科研诚信与局限性红队复盘（本文未回避的硬伤）
> 这篇 *Nature* 论文最值得尊敬之处，在于作者没有粉饰太平，而是直接摊开了当前从头抗体设计的**五大真实瓶颈**：
> 1. **湿实验命中率依然很低（0%–2%）**：VHH 往往需要筛 9,000 个设计的 YSD 文库（个别靶点如 IL-7R$\alpha$ 甚至零命中），固定配对的 scFv 文库更是完全失败，必须依赖百万–千万级组合建库。
> 2. **原始亲和力普遍偏弱**：从头命中多在 $72\text{ nM}$ 至 $5.5\ \mu\text{M}$ 之间，面对 PHOX2B–HLA 这类低抗原密度肿瘤靶点时，400 nM 亲和力不足以驱动 4-1BB CAR-T 产生细胞杀伤，仍需接力 OrthoRep 等湿实验亲和力成熟。
> 3. **过滤器的“盲区”风险**：以 100% hotspots 条件化的微调 RF2 未能拦截 SARS-CoV-2 VHH 的框架介导错位结合（design failure）；尽管回顾性 **AlphaFold3 `ipTM`** 展现出极强的救场能力（AUC = 0.86），但将其真正前置为高通量设计过滤器仍需算力优化与前瞻性实验验证。
> 4. **忽略非蛋白修饰（如糖链）**：当前 RFantibody 仅建模蛋白质原子，导致 4 个结合 HA 单体的设计中，有 3 个因无法避开天然糖基化而无法结合 HA 三聚体，唯一成功的 `VHH_flu_01` 也是靠迫使 N296 糖链重排才得以结合。未来亟需融合 **RoseTTAFold All-Atom / RFdiffusion All-Atom** 对糖链、小分子和金属离子联合建模。
> 5. **CDR 人源化与成药性（Developability）**：原版 ProteinMPNN 生成的 CDR 序列在 OASis 评分上人源度偏低，后续需结合抗体专属序列模型（如 AbMPNN、AntiFold 等 `[背景补充]`）并在设计阶段显式优化聚集倾向、溶解度与表达量。

### 对计算蛋白设计实践者的实操启示 `[背景补充]`

对于正在开展 VHH/scFv 从头设计（例如针对特定结构域口袋或平坦界面进行干实验筛选）的研究者，本文给出了一份极其清晰的“避坑指南”：
- **过滤器升级优先级最高**：不要只依赖带 100% hotspot 提示的微调 RF2；务必引入 **AlphaFold3 / Protenix 等全原子扩散预测器**（靶点给 MSA+模板，从头 CDR 不给 MSA 仅给模板，多 seed 取 `ipTM`），将 VHH 的 `ipTM > 0.6` 与 scFv 的 `ipTM > 0.85` 作为硬过滤线，可大幅剔除框架错位假阳性。
- **scFv 设计切忌单挑固定配对**：若受限于基因合成与 6-CDR 误差放大，优先采用本文的 **TM-score 同位姿结构聚类 + VH/VL 组合建库**策略。
- **务必在设计前检查靶点糖基化与构象动态**：如 HA 的 N296 糖链、SARS-CoV-2 RBD 的 up/down 转换，必须以真实生理糖基化与暴露构象筛选热点。

## 7. 自我检测与思考题（点击折叠块查看解析）

> [!success]- 自测题 1：RFantibody 如何在“严格固定抗体框架结构”的同时，还能让扩散模型自由探索多种“抗体-抗原刚体对接位姿（dock）”？
> **参考解析**：作者利用了 RoseTTAFold2 / RFdiffusion 的 **Template Track（模板轨道）**，将抗体框架结构编码为**全局坐标系无关（global-frame-invariant）的 2D 矩阵**（记录框架内部残基两两之间的距离与二面角）。由于框架模板与靶点模板之间**不提供任何跨链相对 3D 坐标信息**，模型在从高斯噪声和 $SO(3)$ 均匀旋转先验反向去噪时，既能精确重建框架内部折叠，又能围绕靶点 Hotspot 自由旋转平移，联合生成多样化的对接位姿与 CDR 环构象。

> [!success]- 自测题 2：在微调 RoseTTAFold2（RF2）过滤器的基准测试中，为什么“100% hotspots”设置既是它的优势，又成了本研究中出现 SARS-CoV-2 VHH 错位失败的诱因？回顾性 AlphaFold3 是如何解决这一问题的？
> **参考解析**：微调 RF2 在无热点提示时几乎无法预测抗体复合物；提供 100% hotspots + 靶点 holo 结构后，满足 `pAE < 10` 的预测中有 **80.3%** 落在真实结构 2 Å RMSD 内（若仅给 10% hotspots 则降至 52.6%）。但给予 100% 热点也相当于泄露了过强线索，降低了过滤器剔除“假阳性/错位结合”的严格度，导致 `VHH_RBD_D4` 虽然命中表位却实际以框架介导方式错位结合。回顾性 **AlphaFold3** 无需过度依赖热点提示（仅用靶点 MSA+模板与 VHH 模板），不仅以 **AUC = 0.86** 区分真假 VHH 结合体，还准确预测出了 SARS-CoV-2 VHH 的框架错位模式，可在湿实验前将其直接淘汰。

> [!success]- 自测题 3：为什么作者针对 TcdB 构建的“固定配对（fixed-pairing）scFv 文库”颗粒无收，而“结构感知组合组装（structure-aware combinatorial assembly）”却成功获得了 72 nM 且 6 条 CDR 全部达到原子级精度的 `scFv6`？
> **参考解析**：一方面，scFv 基因过长难以用常规寡核苷酸芯片直接精准配对合成；另一方面，scFv 需要同时从头设计 **6 条 CDR 环**（VHH 仅 3 条），存在组合误差放大——只要其中任意 1 条 CDR 存在构象或序列缺陷，就足以破坏结合。作者利用每个设计都有 3D 坐标的优势，按 **TM-score** 将共享相同对接位姿的设计聚类（每簇 $\ge 100$ 个设计），在簇内将不同设计的 VH 与 VL 进行组合 PCR 混配，将库容放大至约 **$10^7$**（匹配酵母转化效率），从而用优质重链与优质轻链的自由组合绕过了单条 CDR 瑕疵；且 RF2 和 AF3 均证实高 TM-score 簇内组合远优于结构无关的随机配对。

> [!success]- 自测题 4：请准确列举本研究中经高分辨 Cryo-EM 验证的两个原子级精度代表案例（`VHH_flu_01` 与 `scFv6`）的分辨率、亲和力及关键 RMSD 数据，并说明 `VHH_TcdB_H2_ortho` 的 Cryo-EM 回答了什么核心问题。
> **参考解析**：
> - **`VHH_flu_01`（靶向流感 H1 HA 茎部）**：初始 SPR $K_D = 78\text{ nM}$，**3.0 Å** Cryo-EM 显示整体 VHH 主链 **RMSD = 1.45 Å**，**CDR3 RMSD = 0.84 Å**（正文约 0.8 Å），且 V100/V101/S103/F108 侧链旋转异构体与设计一致；同时揭示了 N296 糖链重排机制。
> - **`scFv6`（靶向 TcdB Frizzled 表位）**：初始 SPR $K_D = 72\text{ nM}$（转全长 IgG1 为 **$68\text{ nM}$**），**3.6 Å** Cryo-EM 显示整体 scFv **RMSD = 0.9 Å**，全部 6 条 CDR 主链 RMSD 分别为 **CDRH1 = 0.4 Å、CDRH2 = 0.3 Å、CDRH3 = 0.7 Å、CDRL1 = 0.2 Å、CDRL2 = 1.1 Å、CDRL3 = 0.2 Å**。
> - **`VHH_TcdB_H2_ortho`（5.7 Å Cryo-EM）**：对比亲本 `VHH_TcdB_H2`（4.6 Å），证实经过 **OrthoRep** 体内连续进化将亲和力提升约 **100 倍**后，纳米抗体**完全保留了最初设计的表位靶向与刚体对接角度**，没有发生表位漂移。

> [!success]- 自测题 5：在神经母细胞瘤靶点 PHOX2B–HLA-C*07:02 的 scFv 设计中，作者采取了哪些针对性的结构设计策略？为什么该 scFv 在生化层面高度特异，却在 4-1BB CAR-T 细胞杀伤实验中未能检测到杀伤活性？
> **参考解析**：由于 PHOX2B–HLA-C*07:02 天然热稳定性极低（$T_m = 44.2\ ^\circ\text{C}$），作者采用了**二硫键稳定的 pHLA** 作为筛选靶点，并在 RFdiffusion 中显式将热点聚焦于溶剂暴露的多肽 **R6** 残基，以防止抗体只结合泛 MHC 骨架。最终筛出的 `B1.2.1`（SPR $K_D = 400\text{ nM}$，ITC $1\ \mu\text{M}$）对 **R6A 点突变体完全无结合**，证实了单氨基酸分辨率的多肽中心特异性。但将其构建为 4-1BB CAR-T 后未观察到对神经母细胞瘤细胞系的杀伤，作者分析主要原因在于**原始结合亲和力仍偏温和（400 nM）**和/或**肿瘤细胞表面的 pMHC 抗原呈递密度过低**，提示仍需进一步亲和力成熟。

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
