---
title: "Proteina: Scaling Flow-based Protein Structure Generative Models"
aliases:
  - Proteína 2025 ICLR 原文精读
  - Geffner 2025 Proteina
tags:
  - Literature/ProteinDesign
  - FlowMatching
  - Transformer
  - NonEquivariant
  - BackboneGeneration
  - CATHConditioning
  - Autoguidance
  - ICLR2025
authors:
  - "Tomas Geffner"
  - "Kieran Didi"
  - "Zuobai Zhang"
  - "Danny Reidenbach"
  - "Zhonglin Cao"
  - "Jason Yim"
  - "Mario Geiger"
  - "Christian Dallago"
  - "Emine Kucukbenli"
  - "Arash Vahdat"
  - "Karsten Kreis"
journal: "ICLR 2025 (arXiv:2503.00710)"
year: 2025
published: "2025-03-02"
doi: "10.48550/arXiv.2503.00710"
status: 精读完成
related:
  - "[[@watson2023Novo]]"
  - "[[@ingraham2023Illuminating]]"
  - "[[@yim2023SE3]]"
  - "[[@abramson2024Accurate]]"
  - "[[@hayes2025Simulating]]"
  - "[[@ahern2026Atomlevel]]"
  - "[[@huettemann2026Programming]]"
  - "[[@yang2026Present]]"
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: geffner2025Proteina
zotero-key: YZM96462
zotero_uri: zotero://select/library/items/YZM96462
---

# Proteina: Scaling Flow-based Protein Structure Generative Models

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YZM96462)
> - **PDF 附件**：[arxiv_2503.00710.pdf](file:///C:/Users/yang/Zotero/storage/BMRD5CFQ/arxiv_2503.00710.pdf)
> - **Citekey**：`@geffner2025Proteina`
> - **源码与项目主页**：`https://github.com/NVIDIA-Digital-Bio/proteina/` · `https://research.nvidia.com/labs/genair/proteina/`
> - **关键先导与对照**：[[@watson2023Novo|RFdiffusion (Nature 2023)]] · [[@ingraham2023Illuminating|Chroma (Nature 2023)]] · [[@yim2023SE3|FrameDiff (ICML 2023)]] · [[@abramson2024Accurate|AlphaFold 3 (Nature 2024)]] · [[@hayes2025Simulating|ESM3 (Science 2025)]]

---

# 1. 文献元数据与全景知识地图

## 1.1 文献身份档案与时代坐标

> [!note] 文献身份档案
> - **标题**：*Proteína: Scaling Flow-based Protein Structure Generative Models*（Proteína：规模化流匹配蛋白结构生成基础模型）
> - **作者**：Tomas Geffner*、Kieran Didi*、Zuobai Zhang*（Mila / NVIDIA 实习）、Danny Reidenbach、Zhonglin Cao、Jason Yim（MIT）、Mario Geiger、Christian Dallago、Emine Kucukbenli、Arash Vahdat、Karsten Kreis*（NVIDIA 团队，ICLR 2025 录用，2025-03-02 发布 `arXiv:2503.00710v1`）
> - **历史地位**：**结构生成模型的“DiT + SD3 时刻”**。2023–2024 年的蛋白质骨架扩散/流模型（`RFdiffusion`、`FrameDiff`、`FrameFlow`、`FoldFlow`、`Genie2`）几乎清一色采用 **SE(3) 等变刚体框架网络 + ≤0.6M 训练结构 + <80M 参数**，在长链（>400 aa）与 $\beta$-折叠生成上捉襟见肘。NVIDIA 团队在本作中验证了一条截然不同的工程路线：**彻底放弃显式 SE(3) 等变网络与繁琐的刚体旋转流形，仅对 $C_\alpha \in \mathbb{R}^{3L}$ 使用 Rectified Flow（条件流匹配）与 DiT/AF3 式非等变 Transformer**，并将训练数据从 0.6M（$\mathcal{D}_{\text{FS}}$）扩展 **35 倍** 至 **2,087 万** 高质量 AFDB 结构（$\mathcal{D}_{21\text{M}}$）、参数量扩展 **5 倍** 至 **400M+**。结果不仅实现了无条件、折叠分类条件与 Motif-scaffolding 的全面 SOTA，更将**可设计多样化单链骨架长度纪录推至史无前例的 800 个残基**。

## 1.2 核心主旨与系统框架导图（TL;DR）

> [!abstract] 核心主旨（TL;DR）
> `Proteína` 系统回答了“计算机视觉/NLP 的规模化法则（Scaling Laws）能否复制到纯三维蛋白骨架生成”这一根本问题：
> 1. **架构去繁就简**：只建模残基 $C_\alpha \in \mathbb{R}^{3L}$ 三维坐标，采用自适应偏置多头注意力 + 寄存器 Token（Registers）+ QK LayerNorm 的非等变 Transformer，通过随机旋转数据增强即可学出误差 $<0.5\text{ Å}$ 的**近似 SO(3) 等变向量场**；无三角更新层变体 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$（200M）推理支持高达 **700–1,599 并发批处理**，从而突破性训练与生成 **800 aa 超长蛋白**（可设计性 >50%，所有基线此时几乎全部崩溃为 0%）。
> 2. **数据与参数双重规模化**：从 2.14 亿 AFDB 中过滤构建 **20,874,485 个结构（$\mathcal{D}_{21\text{M}}$）**，搭配 400M 参数 $\mathcal{M}_{21\text{M}}$ 模型达成 **99.0% 无条件可设计性**；同时首次实现蛋白结构流模型的 **LoRA 微调**（仅训 **7M** 参数将 $\mathcal{M}_{\text{FS}}$ 迁移到 90,423 个 PDB 天然可设计链上，$\beta$-折叠比例翻倍至 **13.0%**）。
> 3. **层级折叠分类可控与两大推理引导创新**：引入 TED/SIFTS 标注的 **CATH C/A/T 三级层次折叠标签**与分层 Dropout，成为**首个在蛋白结构生成上实现 Classifier-Free Guidance（CFG）与 Autoguidance 的模型**——ODE 全分布采样可设计性借助 Autoguidance 从 34% / 53% 拉升至 **~50% / ~70%**；$C=2$（`Mainly β`）条件引导可在维持 **90.0%** 可设计性的同时将 $\beta$-折叠比例提高至 **33.3%**（无条件仅 6.9%）；Motif-scaffolding 基准累计拿下 **2,094** 个独特成功设计，8 个任务居冠。
> 4. **分布式评测新标尺**：指出 `Designability / Diversity / Novelty` 仅评个体或依赖外部折叠器偏差，且 Novelty 与“拟合分布”存在内在张力，遂基于自研 GearNet $C_\alpha$ 折叠分类器（Test Micro Acc 97.8%–99.2%）提出 **FPSD（Fréchet Protein Structure Distance）**、**fS（Fold Score）** 与 **fJSD（Fold JSD）** 三项分布级概率指标。

```mermaid
flowchart LR
    A["痛点出发<br/>等变SE(3)架构算力昂贵<br/>训练集≤0.6M · >400aa崩溃 · β缺失"] --> B["核心引擎 Proteína<br/>Cα Rectified Flow + 非等变Transformer"]
    B --> B1["1. 数据与规模 (Fig. 3, 14)<br/>DFS 58.8万 → D21M 2,087万(35×)<br/>参数量 60M → 400M+ (5× RFDiff)"]
    B --> B2["2. 架构创新 (Fig. 5, 24)<br/>QK-LN + 10 Registers + AdaLN/Scale<br/>无三角层 Mno-tri 可扩至 800 aa"]
    B --> B3["3. 分层可控与引导 (Fig. 6, 7)<br/>CATH C/A/T 层次 Dropout → CFG<br/>首个 Autoguidance & PDB LoRA(7M)"]
    B1 & B2 & B3 --> C["分布级评测体系 (Sec. 3.5)<br/>GearNet 折叠分类器提取 φ(x)<br/>FPSD (FID类比) · fS · fJSD"]
    C --> D["全方位 SOTA 表现"]
    D --> D1["无条件/长链 (Tab. 1, Fig. 8)<br/>M21M 99.0% 设计性 · 800aa >50%"]
    D --> D2["条件/基序/速度 (Tab. 2, 4, 5, 8)<br/>β折叠翻至33.3% · 2094 Motif成功"]
```

---

# 2. 研究背景、痛点拆解与数据集工程

## 2.1 旧范式的三重瓶颈与核心研究问题

> [!question] 为什么当时主流蛋白骨架扩散/流模型迟迟无法复制视觉/语言模型的“Scaling Laws”？
> 1. **SE(3) 等变主干的计算壁垒与旋转流形包袱**：FrameDiff、FrameFlow、FoldFlow 等依赖残基刚体标架（Frames $\in SE(3)$）及 $\mathrm{SO}(3)$ 黎曼流形扩散/流匹配；RFdiffusion 与 Genie2/Proteus 则重度堆叠**三角乘法更新/三角注意力（Triangle updates/attention，复杂度 $O(L^3)$ 显存 $O(L^2)$）**。这双重开销把模型卡在 15M–80M 参数量级与 $\le 256\text{–}400$ 残基尺度，无法扩展到大规模数据集与长蛋白。
> 2. **训练数据瓶颈与缺乏全局结构提示（Prompt）**：此前最大的骨架训练集仅是 Genie2 使用的 ~58.8 万条 Foldseek AFDB 聚类代表（$\mathcal{D}_{\text{FS}}$）；2.14 亿规模的 AFDB 因文件高达 >20 TB、充斥大量低 pLDDT 杂乱无序环区和单调螺旋束，一直难以直接大规模喂给结构生成器。同时，现有模型要么完全无条件（Unconditional），要么只能做局部基序支架（Motif-scaffolding），缺乏像文本/图像类别标签那样描述全局拓扑的**语义控制句柄**（仅 Chroma 尝试过事后分类器梯度引导 Classifier Guidance，效果有限）。
> 3. **评价体系缺失分布级（Distributional）检验**：单一的 `scRMSD < 2 Å`（Designability）高度依赖 ProteinMPNN 与 ESMFold 的归纳偏置——甚至天然 PDB 链里也仅有 **79.26%**（90,423 / 114,076）能通过该可设计性管线（App. M.1）！过度追求降噪采样虽可将 Designability 堆到 97%，却会把分布坍缩到单一好折叠的 $\alpha$-螺旋束（如 FoldFlow $\beta$-片层仅 **0.4%–2.0%**），完全掩盖了模型对真实蛋白构象宇宙的覆盖保真度。

## 2.2 规模化数据集管线与分层 CATH 标注（Fig. 3 & App. M）

作者借助 **FoldComp**（NeRF 编码每残基仅需 13 字节，压缩存储 214M 全量 AFDB）+ **MMseqs2** 数据库格式实现磁盘随机高速读取，构建了四大高纯度数据集并统计于 **Fig. 3**：

| 数据集名称 | 来源与过滤门槛 | 聚类方式与采样策略 | 规模（链数） | CAT 折叠标签覆盖与用途 |
| :--- | :--- | :--- | :---: | :--- |
| **$\text{PDB}$（天然对比）** | 长度 50–256 aa，分辨率 $<5\text{ Å}$，无非标准残基，Coil $\le 0.5$，$R_g \le 3.0\text{ nm}$ | 含寡聚体拆出的单链 | **225,399**（App. M.1 纯化单链 114,076；通过可设计性筛选子集 **90,423**） | 通过 SIFTS 映射 UniProt–PDB–CATH，用于 **PDB-LoRA（$\mathcal{M}_{\text{LoRA}}$）** 微调；PDB 参考评价集 50% seq-id 聚类得 **15,357** 代表 |
| **$\mathcal{D}_{\text{FS}}$（基线公平对照）** | AFDB v4，复刻 Genie2 标准：$32 \le L \le 256$，$\text{pLDDT} \ge 80$ | MMseqs2 + Foldseek 聚类**仅保留每个簇 1 个代表结构** | **588,318**（注：Genie2 原论文因 v3/v4 pLDDT 差异为 588,571） | **99.9%** 含 TED 标签，无进一步 $R_g$/二级结构过滤，用于主模型 $\mathcal{M}_{\text{FS}}$、$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$、$\mathcal{M}_{\text{FS}}^{\text{cond}}$；长链版 $\mathcal{M}_{\text{long}}$ 将长度上界逐步放宽至 512 / **768 aa** |
| **$\mathcal{D}_{21\text{M}}$（超大规模新基准）** | 全量 $\approx 2.14\times 10^8$ AFDB：长度 $\le 256$，平均 $\text{pLDDT} \ge 85$，pLDDT 标准差 $\le 15$，Coil $\le 50\%$，$R_g \le 3\text{ nm}$ | MMseqs2 50% 序列一致性聚类为 **2,094,880 个簇**；训练时先**均匀抽簇**再簇内随机抽样以防家族失衡 | **20,874,485**（比 $\mathcal{D}_{\text{FS}}$ 大 **35 倍**！） | **69.7%** 含 TED 标签，用于训练 400M 大模型 $\mathcal{M}_{21\text{M}}$，验证超大规模纯合成预测结构下的 99.0% 设计率极限 |

> [!tip] 为什么舍弃 CATH 中的 $H$（Homologous Superfamily）层级？
> CATH 四级分类为：**C（Class，二级结构类）→ A（Architecture，空间堆积架构）→ T（Topology/Fold，连接拓扑）→ H（Homologous superfamily，同源超家族）**。其中 $H$ 层高度依赖演化序列同源性，而 Proteína 只从纯三维几何出发建模结构分布（无序列输入），因此主动截断并舍弃 $H$ 级，仅用 **C、A、T** 三级结构标签（聚焦三大主流 C 类：`Mainly α`、`Mainly β`、`Mixed α/β`）。PDB 通过 SIFTS `pdb_chain_cath_uniprot.tsv.gz` 获取，AFDB 则通过 **TED（The Encyclopedia of Domains）** 标注。针对多结构域蛋白（Multi-domain），单条链对应多个 CAT 标签：训练时随机采样一个结构域标签输入模型，测试评估时预测命中任意结构域均视为正确。

![Figure 3：训练数据集规模对比与 D21M 的 CAT 分层标签旭日图](../attachments/Zotero/geffner2025Proteina/Fig3_Dataset_Statistics.png)

**Fig. 3 逐面板精读**：
- **Panel (a) 数据集量级柱状图（对数纵轴）**：直观对比传统 PDB（225,399 链）、此前最大 AFDB 聚类代表集 $\mathcal{D}_{\text{FS}}$（588,318 链，无聚类、99.9% 有标签）与作者新构建的 $\mathcal{D}_{21\text{M}}$（20,874,485 链，2,094,880 个 50% 序列簇、69.7% 有标签）——**数据量整整抬升 1.5 个数量级（35×）**。
- **Panel (b) $\mathcal{D}_{21\text{M}}$ CAT 分层旭日图（Sunburst Plot）**：由内向外依次为 **C-level → A-level → T-level**。最内环清晰揭示了结构世界的天然不平衡性：绿色 `Mixed α/β`（$C=3$）与蓝色 `Mainly α`（$C=1$）占据绝对江山，而橙色 `Mainly β`（$C=2$）占比最小；再向外看 A-level（共 43 类中 9 类常见 $>500\text{K}$、13 类中等、17 类罕见 $<10\text{K}$）与 T-level（共 1,336 类呈现极度长尾，958 类少于 5,000 样本）。这张图从根源上解释了为何无条件生成模型普遍“厌 β 嗜 α”，以及为何需要在训练中按层级加权保留细粒度标签（Sec. 3.2）。

---

# 3. 核心算法理论、网络架构与推理策略

## 3.1 高斯耦合 Rectified Flow 与蛋白质定制训练目标（Fig. 1 & Eqs. 1–2）

![Figure 1：Proteína 基于流匹配的骨架生成工作流概览](../attachments/Zotero/geffner2025Proteina/Fig1_Proteina_Overview.png)

**Fig. 1 逐要素精读**：展示 Proteína 的核心连续时间生成范式：从标准三维高斯白噪声采样的初始 $C_\alpha$ 点云 $x_{t=0} \sim \mathcal{N}(0, I)$ 出发，在 $t \in [0, 1]$ 上沿学到的神经向量场 $v_t^\theta$（驱动确定性概率流 ODE $\psi_t$ 或随机 SDE）平滑演变为中间嘈杂状态 $x_{0<t<1}$，最终在 $t=1$ 形成具有清晰 $\alpha$-螺旋与 $\beta$-折叠片拓扑的逼真蛋白骨架 $x_{t=1}$；底部循环面板表明：每一步推理将当前噪声骨架 $x_t$ 与可选的层级折叠类标签送入非等变 **Protein Backbone Transformer**（彩色 token 端表示注入的条件嵌入），输出三维速度场向量 $v_t^\theta$ 迭代积分。

设蛋白骨架的纯 $C_\alpha$ 坐标向量为 $x \in \mathbb{R}^{3L}$（质心归零，随机 $SO(3)$ 旋转数据增强），高斯噪声为 $\epsilon \sim \mathcal{N}(0, I)$。Proteína 采用 **Rectified Flow（线性插值条件最优传输路径）**：
$$
x_t = t x + (1 - t)\epsilon, \qquad t \in [0, 1]
$$
对应的解析条件速度场目标为线性常数向量 $u_t(x_t \mid x) = x - \epsilon$。网络输出速度预测 $v_t^\theta(x_t, t, \hat{x}(x_t), \{C_x, A_x, T_x\}_{\text{CAT}})$，据此可直接一步还原干净骨架预测 $\hat{x}(x_t) = x_t + (1 - t)v_t^\theta$。总训练目标如下（Eq. 1）：
$$
\min_\theta \; \mathbb{E}_{x\sim p_\mathcal{D},\, \epsilon\sim\mathcal{N}(0,I),\, t\sim p(t)} \left[ \frac{1}{L}\left\| v_t^\theta(x_t, t, \hat{x}(x_t), \{C_x, A_x, T_x\}_{\text{CAT}}) - (x - \epsilon) \right\|_2^2 - \frac{\mathbf{1}(t \ge 0.3)}{L^2} \sum_{i,j} \sum_{b=1}^{64} D_{b,ij}(x)\log p_{b,ij}^\theta(\cdot) \right]
$$

**四大蛋白定制化训练工程细节（缺一不可）**：
1. **可选 64-bin 辅助 Distogram 交叉熵损失**：受 AlphaFold 3 与 Pallatom 启发，仅在保留 Pair Track 更新的模型中启用，离散化 $i, j$ 残基对距离成 64 个 bin（1–30 Å 等宽划分加两端溢出），**且仅当 $t \ge 0.3$ 时激活**——因为在噪声极大的 $t < 0.3$ 阶段强行预测精确距离分布只会导致无效梯度抖动。
2. **50% 概率自条件（Self-conditioning）**：一半训练迭代先无自条件前向一次算出干净坐标估计 $\hat{x}(x_t)$（不传梯度），再作为额外结构先验输入网络以稳定长程几何一致性。
3. **非对称尾部加权时间采样 $p(t)$（App. K–L，Fig. 20–21）**：
$$
p(t) = 0.02\,\mathcal{U}(0, 1) + 0.98\,\text{Beta}(1.9, 1.0)
$$
作者发现，图像生成（如 SD3）偏爱的居中 `Logit-normal` 或 `Mode(1.29)` 并不适合蛋白——蛋白在 $t \to 1$ 的最后微调阶段哪怕仅发生 0.2–0.5 Å 的局部位移都会毁掉肽键键长与 Ramachandran 几何，而 $\text{Beta}(1.9, 1.0)$（概率密度随 $t$ 单调递增）把算力重心倾注于精细构象雕刻，混入 2% $\mathcal{U}(0,1)$ 则确保 $t \to 0$ 密度不为零。消融实验（App. L.1）证实，`Uniform(0,1)` 会出现训练 `NaN` 崩溃，而该混合分布获得了最佳的可设计性-多样性 Pareto 前沿。
4. **分层折叠标签 Dropout（Hierarchical Label Dropout）**：训练中按照非均匀概率掩码 $\{C_x, A_x, T_x\}_{\text{CAT}}$ 组合：**$p=0.5$ 全扔掉** $\{\emptyset, \emptyset, \emptyset\}$（保留极强的无条件骨干）、**$p=0.1$ 仅给 $C$** $\{C_x, \emptyset, \emptyset\}$、**$p=0.15$ 仅丢 $T$** $\{C_x, A_x, \emptyset\}$、**$p=0.25$ 给全三层** $\{C_x, A_x, T_x\}$。越精细的 $A/T$ 类别组合数目越多、越稀疏，因此赋予更高的保留权重（$0.15+0.25=40\%$），让单个统一模型天然支持在 C / A / T 任意粒度上进行 CFG！

## 3.2 可扩展非等变 Protein Backbone Transformer 架构（Fig. 5 & AppFig 24 & App. N/L.3）

![Figure 5：Proteína 非等变 Transformer 网络主干与条件注意力机制详细框图](../attachments/Zotero/geffner2025Proteina/Fig5_Proteina_Transformer_Architecture.png)

![Appendix Figure 24：Proteína 附加模块 Pair Update（可选三角更新）、Adaptive LayerNorm 与 Adaptive Scale](../attachments/Zotero/geffner2025Proteina/AppFig24_Architecture_PairUpdate_AdaLN.png)

结合 **Fig. 5 (a)–(e)** 与 **AppFig 24 (a)–(c)** 及 **App. N / Table 16**，作者设计了一套高度仿照 DiT 与 AlphaFold 3 的现代工程架构：
- **Fig. 5(a) Create Sequence Representation（1D 序列主表征，维度 $d_s = 768$ 或 $1024$）**：坐标 $x_t$ 经线性投影作为主支；同时将自条件 $\hat{x}(x_t)$ 的线性嵌入与 **128 维**正弦残基序号编码拼接投影后加和进来；再于序列末尾拼接 **10 个可学习的全局 Register Tokens**（灵感来自 ViT Registers / Attention Sinks，负责汇聚全链全局折叠态势并避免注意力头畸形崩塌；注意这里并未采用 RoPE——App. L.3 消融表明加 RoPE 会轻微恶化训练损失）。
- **Fig. 5(b) Create Sequence Conditioning（全局条件向量，维度 512）**：时间步 $t$ 的 **256 维**正弦编码与 C、A、T 各自 **256 维**（总和或线性投影）嵌入拼接后，送入 `Linear-SwiGLU-Linear-SwiGLU-Linear` MLP 生成条件向量，并在 Register 对应位置做 Zero Padding 对齐。
- **Fig. 5(c) Create Pair Representation（2D 成对表征，维度 512）**：由四部分拼接后经自适应 LN 调制成对特征：来自 $x_t$ 的 64-bin 成对距离编码（1–30 Å）、来自 $\hat{x}(x_t)$ 的 128-bin 精细距离编码（1–30 Å）、**127-bin** 序列相对间隔编码（$[-63, \dots, 63]$ 及截断两端，投影至 128 维）及时间 $t$ 调制信号，同样在 Register 位置 Zero Padding。
- **Fig. 5(d) Neural Network Processing Stack（15 层主干堆叠）**：每一层核心先执行 `Adaptive Biased Multi-Head Attention + Adaptive Transition` 更新序列主表征；紧接着**可选**进入 Pair Update 块。最后一层输出通过线性头解码出三维速度场 $v_t^\theta$（及可选的 64-bin 成对距离分布）。
- **Fig. 5(e) Adaptive Biased Multi-Head Attention & Transition（核心注意力块）**：
  1. 经 Adaptive LN 调制后的序列输入三路线性层，**特别地对 Query 和 Key 在拆分多头之前施加 `QK LayerNorm`**（抑制小 batch、高学习率下的 Attention Logit 爆炸，App. L.3 验证有效）；
  2. 多头数 12（200M 模型）或 16（400M 模型）；Pair 表征经 `LN + Linear` 变为注意力对数偏置（Pair Bias）直接加到 $QK^T / \sqrt{d_K}$ 上注入几何约束；
  3. 输出依次通过 Concat+Linear、Adaptive Scale、**残差连接（作者在 Sec. 3.3 强调：AF3 论文对残差表述含糊，但本模型若去掉注意力残差连接根本无法稳定收敛）**，随后再接 Adaptive LN → SwiGLU FFN → Adaptive Scale → 残差连接。
- **AppFig 24(a)–(c) 三大可插拔子模块**：
  - **(a) Pair Update**：序列主表征做外和（Outer Sum）加到 Pair 表征后，串联 `Outgoing Multiplicative Triangle Layer` + `Incoming Multiplicative Triangle Layer` + `LN-Linear-ReLU-Linear` 残差块。注意作者**有意完全弃用了算力更炸裂的 Triangular Attention**，仅保留 **5 个**（$\mathcal{M}_{\text{FS}}$）或 **4 个**（$\mathcal{M}_{21\text{M}}$）三角乘法层（~15M 参数）；而 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 与 $\mathcal{M}_{\text{long}}$ 则将其设为 **0 层（完全无 Pair 更新）**，从而砍掉 $O(L^3)$ 瓶颈。
  - **(b) Adaptive LayerNorm**：对主干输入执行无仿射参数（no shift or scale）的归一化，随后用经 LN 的条件向量产生门控缩放因子 $\text{Sigmoid}(\cdot)$ 进行逐元素乘（$\odot$），再加上条件的线性偏置（$+$）。
  - **(c) Adaptive Scale**：在注意力/FFN 残差汇合前执行零初始化趋势的自适应条件缩放门控。

> [!important] 关键物理理论洞察：非等变模型真的学会了 $SO(3)$ 等变吗？（App. E & Fig. 16）
> 既然真实边际速度场 $u_t(x_t)$ 对中心化样本天然满足旋转等变性，仅靠训练集随机旋转增强（Data Augmentation）的非等变 Transformer 到底逼近到什么程度？作者定义了三项误差指标：
> - 固定同一旋转误差 $E_r(t) = \mathbb{E}[\text{RMSD}(\hat{x}(x_t), R\hat{x}(R^\top x_t))]$；
> - Kabsch 最优对齐下界 $E_u(t) = \mathbb{E}[\min_{A\in SO(3)} \|\hat{x}(x_t) - A\hat{x}(R^\top x_t)\|_2]$；
> - 旋转不变性检验 $E(t) = \mathbb{E}[\text{RMSD}(\hat{x}(x_t), \hat{x}(R^\top x_t))]$。
>
> App. E Fig. 16 实验表明：**对所有 $t \in [0,1]$，$\mathcal{M}_{\text{FS}}$ 均满足 $E_u(t) \approx E_r(t) < 0.5\text{ Å}$，且远远小于 $E(t)$**！也就是说，在可设计性 `scRMSD < 2.0 Å` 的标准尺度下，经过大参数量与旋转增强训练的 Transformer 已实质学会了高精度近似 $SO(3)$ 等变向量场，彻底打破了“蛋白结构扩散必须硬编码 SE(3) 等变网络”的教条。

## 3.3 推理采样：SDE 降噪调度、CFG 与 Autoguidance 统一公式（Eqs. 2–4 & App. I/L.2）

由于 Proteína 采用高斯概率路径，学到的速度场 $v_t^\theta(x_t, \tilde{c})$ 与时间边际分数函数 $s_t^\theta(x_t, \tilde{c}) := \nabla_{x_t}\log p_t(x_t \mid \tilde{c})$ 存在严格代数恒等关系（Eq. 2）：
$$
s_t^\theta(x_t, \tilde{c}) = \frac{t\, v_t^\theta(x_t, \tilde{c}) - x_t}{1 - t}
$$
由此，作者既可以跑确定性概率流 **ODE（全分布采样）**，也可以将其转化为等价边际的 **Euler–Maruyama 随机 SDE 采样器（Eq. 3 & Algorithm 1）**：
$$
dx_t = v_t^\theta(x_t, \tilde{c})\,dt + g(t)\,s_t^\theta(x_t, \tilde{c})\,dt + \sqrt{2 g(t)\gamma}\,dW_t
$$
- **对数离散化与随机调度 $g(t)$（App. I.4 & L.2）**：固定 $N = 400$ 步对数非均匀时间网格 `1 - torch.logspace(-2, 0, nsteps + 1).flip(0)`；随机性系数经消融（比较 $g_{\text{tan}}$ 与 $g_{1-t}$）最终定为 $g(t) = \frac{1}{t+0.01}$（$t \le 0.99$），最后几步（$t > 0.99$）切换回 $g(t)=0$ 的 ODE 以杜绝数值爆震；**噪声尺度 $\gamma < 1$** 起到“非正规低温退火（Low-temperature sampling）”作用，$\gamma$ 越小可设计性越逼近 100%，$\gamma=1$ 或纯 ODE 则反映真实学到的全分布。
- **首创 CFG 与 Autoguidance 统一表达式（Eq. 4 & App. I.2–I.3）**：通过单一插值超参 $\alpha \in [0, 1]$ 将 Classifier-Free Guidance（$\alpha=0$）与 Karras 等人（2024）的 Autoguidance（$\alpha=1$）统一起来：
$$
v_t^{\theta,\text{guided}}(x_t, \tilde{c}) = \omega\, v_t^\theta(x_t, \tilde{c}) + (1 - \omega)\Big[ (1 - \alpha)\, v_t^\theta(x_t, \emptyset) + \alpha\, v_t^{\theta,\text{bad}}(x_t, \tilde{c}) \Big]
$$
当用 CFG（$\alpha=0, \omega>1$）引导折叠类 $\{C_x, A_x, T_x\}$ 时，若引导 $T$ 类必须同时输入其父节点 $C_x, A_x$；当用于 Autoguidance（$\alpha=1$）时，作者直接拿主模型 $\mathcal{M}_{21\text{M}}$ 在 **10K 早期欠拟合 checkpoint** 当作“坏模型” $v_t^{\theta,\text{bad}}$（无需额外重训小模型），从而在**完全不牺牲多峰覆盖（保持 ODE 全分布）的同时显著提升生成样本处于高密度真实构象流形上的比例**——甚至在无条件 $\tilde{c}=\emptyset$ 时照样适用！

## 3.4 分布级评价新指标体系：FPSD、fS 与 fJSD（Sec. 3.5 & App. G）

作者单独使用 **214,564 条含 CATH 标签、长度 50–1000 aa 的 PDB 链（5 C / 43 A / 1,336 T）**，以 8:1:1 切分训练了一个**纯 $C_\alpha$ 输入的 SE(3) 不变图神经网络 GearNet 折叠分类器 $p_\phi(\cdot \mid x)$**（5 种序列距边 $[-2, 2]$ + 10 Å 空间边，8 层关系图卷积 + 顺时针角特征打破手性对称 + 三个分类头）。该分类器在测试集取得惊人的准确率（**Micro Acc：C 99.2% / A 98.1% / T 97.8%；Macro Acc：C 95.6% / A 97.5% / T 94.0%**）。以其倒数第二层倒出蛋白表示 $\phi(x)$ 后，在 **5,000 个无任何 `scRMSD` 过滤的全分布样本（长度 60–255 步长 5 各 125 条）** 上定义三项类比视觉生成 FID/IS 的分布指标：
1. **FPSD（Fréchet Protein Structure Distance，类似 FID，越低越好 $\downarrow$）**：假设生成与参考集（15,357 PDB 代表 或 $\mathcal{D}_{\text{FS}}$）在特征空间 $\phi(x)$ 上服从多元高斯，测量 2-Wasserstein 距离：
$$
\text{FPSD}(\{x\}_{\text{gen}}, \{x\}_{\text{ref}}) := \|\mu_{\text{gen}} - \mu_{\text{ref}}\|_2^2 + \mathrm{tr}\!\left(\Sigma_{\text{gen}} + \Sigma_{\text{ref}} - 2(\Sigma_{\text{gen}}\Sigma_{\text{ref}})^{1/2}\right)
$$
2. **Fold Score（fS，类似 Inception Score，越高越好 $\uparrow$）**：在 C / A / T 三个层级分别计算单样本预测熵锐度与整体类别覆面边际熵的指数散度（高分代表单条清晰且全体涵盖广）：
$$
\text{fS}(\{x\}_{\text{gen}}) := \exp\!\left( \mathbb{E}_{x\sim\{x\}_{\text{gen}}}\big[ D_{\text{KL}}(p_\phi(\cdot \mid x) \,\|\, \mathbb{E}_{x'\sim\{x\}_{\text{gen}}} p_\phi(\cdot \mid x')) \big] \right)
$$
3. **fJSD（Fold Jensen–Shannon Divergence，越低越好 $\downarrow$）**：在分类概率离散空间对比生成分布与参考分布的折叠类别直方图（取 C/A/T 三层均值并乘 10 方便读数，Eqs. 8–9）：
$$
\text{fJSD}(\{x\}_{\text{gen}}, \{x\}_{\text{ref}}) := 10 \times D_{\text{JS}}\!\left( \mathbb{E}_{x\sim\{x\}_{\text{gen}}} p_\phi(\cdot \mid x) \,\|\, \mathbb{E}_{x\sim\{x\}_{\text{ref}}} p_\phi(\cdot \mid x) \right)
$$

---

# 4. 实验验证与定量基准全解析

## 4.1 主模型矩阵与超参数配置（App. O.1 Table 16）

| 模型代号 | 训练数据 | Transformer 层/头/主维 | 三角乘法层数 | 参数量（标称 / 实测） | 硬件与训练步数（Batch/GPU × GPUs） | 核心设计定位 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **$\mathcal{M}_{\text{FS}}^{\text{small}}$** | $\mathcal{D}_{\text{FS}}$ | 缩放版无 Pair 更新 | 0 | **59M** | 同 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 配方 | 对标 `RFDiffusion` 参数体量（59.8M）检验轻量化极速上限 |
| **$\mathcal{M}_{\text{FS}}$** | $\mathcal{D}_{\text{FS}}$ | 15 层 / 12 头 / 768 维 | **5** | **200M + 15M**（实测 **208M**） | 4 × 128 GPUs = 512，**200K 步** | 短中链最高精度核心基线（带可选 Distogram 头与 Pair 更新） |
| **$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$** | $\mathcal{D}_{\text{FS}}$ | 15 层 / 12 头 / 768 维 | **0** | **200M**（实测 **191M**） | 10 × 96 GPUs = 960，**360K 步**（表 1 取 **80K** 最佳权衡点） | 去掉 $O(L^3)$ 三角层后推理暴快且高并发，做长链底座 |
| **$\mathcal{M}_{21\text{M}}$** | $\mathcal{D}_{21\text{M}}$ | 15 层 / 16 头 / **1024 维** | **4** | **400M + 15M**（实测 **397M**） | 4 × 128 GPUs = 512，**180K 步** | 迄今最大规模连续流匹配蛋白结构模型，验证海量数据规律 |
| **$\mathcal{M}_{\text{LoRA}}$** | PDB 可设计子集（90,423） | 冻结 $\mathcal{M}_{\text{FS}}$ + 全线性/嵌入层 LoRA（rank=16, $\alpha$=32） | 5（含 LoRA） | 仅 **7M 可训参数** | 6 × 32 GPUs（grad acc 2）= 384，**11K 步** | **首次证实蛋白流模型可通过 3.5% 参数量 LoRA 向真实 PDB 分布对齐** |
| **$\mathcal{M}_{\text{long}}$** | $\mathcal{D}_{\text{FS}}$ 长链扩增 | 继承 360K 步 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 权重 | **0** | **200M**（191M） | 128 GPUs：220K 步($\le 512$aa) + 80K 步($\le 768$aa) | 两阶段课程微调，将有效可生成链长推至 **800 aa** |

## 4.2 无条件骨架生成、全分布采样与 PDB-LoRA 对齐（Tables 1 & 3）

评测遵循严格统一协议（500 条无条件样本：长度 50/100/150/200/250 各 100 条；每人生成 8 条 ProteinMPNN $T=0.1$ 序列并经 ESMFold 折叠计算最小 `scRMSD < 2 Å`；Foldseek `TM-score 0.5` 簇多样性；FPSD/fJSD/fS 另用 5,000 无过滤样本评估）：

**Table 1（低温/低噪声 $\gamma<1$ 偏置可设计性模式）精确核心数值**：

| 模型与设置 | Designability (%) $\uparrow$ | Diversity Cluster $\uparrow$ | Diversity TM-Sc. $\downarrow$ | Novelty vs. PDB $\downarrow$ | Novelty vs. AFDB $\downarrow$ | FPSD (PDB / AFDB) $\downarrow$ | fS (C / A / T) $\uparrow$ | fJSD (PDB / AFDB) $\downarrow$ | 二级结构 $\alpha$ / $\beta$ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| FrameDiff | 65.4 | 0.39 (126) | 0.40 | 0.73 | 0.75 | 194.2 / 258.1 | 2.46 / 5.78 / 23.35 | 1.04 / 1.42 | 64.9 / 11.2 |
| FoldFlow (OT) | 97.2 | 0.37 (178) | 0.41 | 0.71 | 0.75 | 431.4 / 414.1 | 1.35 / 3.10 / 13.62 | 2.90 / 2.32 | 82.7 / 2.0 |
| FrameFlow | 88.6 | 0.53 (236) | 0.36 | 0.69 | 0.73 | **129.9 / 159.9** | 2.52 / 5.88 / 27.00 | **0.68 / 0.91** | 55.7 / 18.4 |
| ESM3 (结构Token) | 22.0 | 0.58 (64) | 0.42 | 0.85 | 0.87 | 933.9 / 855.4 | **3.19 / 6.71** / 17.73 | 1.53 / 0.98 | 64.5 / 8.5 |
| Chroma | 74.8 | 0.51 (190) | 0.38 | 0.69 | 0.74 | 189.0 / 184.1 | 2.34 / 4.95 / 18.15 | 1.00 / 1.08 | 69.0 / 12.5 |
| **RFDiffusion** | 94.4 | 0.46 (217) | 0.42 | 0.71 | 0.77 | 253.7 / 252.4 | 2.25 / 5.06 / 19.83 | 1.21 / 1.13 | 64.3 / 17.2 |
| Proteus | 94.2 | 0.22 (103) | 0.45 | 0.74 | 0.76 | 225.7 / 226.2 | 2.26 / 5.46 / 16.22 | 1.41 / 1.37 | 73.1 / 9.1 |
| **Genie2** | 95.2 | 0.59 (281) | 0.38 | **0.63** | **0.69** | 350.0 / 313.8 | 1.55 / 3.66 / 11.65 | 2.21 / 1.70 | 72.7 / 4.8 |
| **Proteína $\mathcal{M}_{\text{FS}}$ ($\gamma=0.35$)** | **98.2** | 0.49 (239) | 0.37 | 0.71 | 0.77 | 411.2 / 392.1 | 1.93 / 5.16 / 16.79 | 1.96 / 1.53 | 71.6 / 5.8 |
| **Proteína $\mathcal{M}_{\text{FS}}$ ($\gamma=0.45$)** | 96.4 | **0.63 (305)** | **0.36** | 0.69 | 0.75 | 388.0 / 368.2 | 2.06 / 5.32 / 19.05 | 1.65 / 1.23 | 68.1 / 6.9 |
| **Proteína $\mathcal{M}_{\text{FS}}$ ($\gamma=0.5$)** | 91.4 | **0.71 (323)** | **0.35** | 0.69 | 0.75 | 380.1 / 359.8 | 2.10 / 5.18 / 19.07 | 1.55 / 1.13 | 67.0 / 7.2 |
| **Proteína $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ ($\gamma=0.45$)** | 93.8 | 0.62 (292) | 0.36 | 0.69 | 0.76 | 322.2 / 306.2 | 1.80 / 4.72 / 18.59 | 1.84 / 1.36 | 71.3 / 5.5 |
| **Proteína $\mathcal{M}_{\text{FS}}^{\text{small}}$ (59M, $\gamma=0.45$, Tab. 7)** | 94.8 | 0.55 (273) | **0.35** | 0.72 | 0.78 | 322.3 / 323.3 | 2.21 / 5.91 / 22.83 | 1.53 / 1.24 | 64.7 / 8.0 |
| **Proteína $\mathcal{M}_{21\text{M}}$ ($\gamma=0.3$)** | **99.0** | 0.30 (150) | 0.39 | 0.81 | 0.84 | 280.7 / 319.9 | 2.05 / 5.90 / 19.65 | 1.66 / 1.81 | 62.2 / 9.9 |
| **Proteína $\mathcal{M}_{21\text{M}}$ ($\gamma=0.6$)** | 84.6 | 0.59 (294) | **0.35** | 0.72 | 0.77 | 280.7 / 301.8 | 2.31 / 5.76 / **30.11** | 0.89 / 0.95 | 58.7 / 12.0 |
| **Proteína $\mathcal{M}_{\text{LoRA}}$ ($\gamma=0.5$)** | 96.6 | 0.43 (208) | 0.38 | 0.75 | 0.78 | **274.1** / 336.0 | 2.40 / 6.26 / 26.93 | **0.79 / 0.93** | 54.3 / **13.0** |

**Table 3（无退火纯 ODE 全分布采样模式）关键对比**：
在关闭所有低温作弊采样（ODE 模式）下：`Genie2` 仅有 **19.0%** 可设计性、FPSD vs. AFDB = 29.94、fJSD vs. AFDB = 0.16；而 Proteína $\mathcal{M}_{\text{FS}}$ 在保持相似 **19.6%** 可设计性的同时，将分布保真度大幅优化至 **Cluster 0.93 (91)**、**FPSD vs. AFDB = 21.41**、**fJSD vs. AFDB = 0.09**；进一步扩展数据集的 $\mathcal{M}_{21\text{M}}$ 将全分布可设计性拉至 **35.4%**（PDB FPSD 降至 **50.14**，T-level fS 飙升至 **39.65**）；经天然 PDB 微调后的 **$\mathcal{M}_{\text{LoRA}}$ 更是达到 44.2% ODE 无条件可设计性与最低 PDB fJSD 0.31**（而偏离 AFDB，AFDB fJSD 升至 0.82，正好证明 LoRA 真正把生成流形拉向了自然界 PDB！）。

## 4.3 折叠分类可控生成、Autoguidance、800 aa 超长链与 Motif-Scaffolding（Tables 2, 4, 5, 6）

1. **全景 CAT 折叠条件生成 vs. Chroma（Table 2 & Table 11）**：以 $\mathcal{M}_{\text{FS}}^{\text{cond}}$ 按训练长度分布采样 CAT 标签做 CFG（$\gamma=0.4$）：在 $\omega=1.0$ 时，**可设计性高达 91.4%（Chroma 仅 57.0%）、可设计簇数 262（Chroma 186）、$\text{TM-Sc.}=0.34$**，且 $\omega=2.0$ 将 `FPSD vs. PDB` 从 157.8 降至 **103.0**、`fJSD` 从 0.84 降至 **0.45**。更致命的是 **App. D.1 Table 11 的分类重检（Re-classification）审计**——当要求生成指定 C / A / T 类别时：Proteína（$\mathcal{M}_{21\text{M}}^{\text{cond}}, \omega=2.5$）对 C 类三主类的重检正确率达 **99.3% / 97.9% / 99.7%**，常见/普通/罕见 A 类达 **84.2% / 36.6% / 29.8%**，常见 T 类达 **63.6%**；而 **Chroma 在 $\beta$ 类准确率跌至 48.6%，在罕见 A 类只有 0.0%，几乎彻底丢失条件响应性！**
2. **解决“重 $\alpha$ 轻 $\beta$”顽疾（Table 4）**：仅通过指定 $C$-level 高层标签即可精准切换二级结构构成，无需像 FoldFlow2 那样微调权重：
   - **Unconditional**（$\gamma=0.45$）：Designability **96.4%** | $\alpha=68.1\%$ | $\beta=6.9\%$ | $\text{coil}=25.0\%$
   - **Mainly $\alpha$（$C=1$）**：Designability **96.6%** | **$\alpha=82.5\%$** | $\beta=0.6\%$ | $\text{coil}=16.9\%$
   - **Mainly $\beta$（$C=2$）**：Designability **90.0%** | $\alpha=14.9\%$ | **$\beta=33.3\%$（暴增近 5 倍！）** | $\text{coil}=51.8\%$ | 215 簇
   - **Mixed $\alpha/\beta$（$C=3$）**：Designability **97.8%** | $\alpha=44.1\%$ | **$\beta=20.5\%$** | $\text{coil}=35.4\%$ | 207 簇
3. **Motif-Scaffolding 24 任务标准基准（App. B Tables 5–6）**：在原 $\mathcal{M}_{\text{FS}}$ 训练框架上仅加 2 个轻量输入特征（非 motif 置零的 motif 坐标与 0/1 mask，质心改按 motif 坐标计算，训 60M+12M 模型配以权重为 5 的 motif 辅助损失），对 RFdiffusion 的 24 个经典基序支架任务各采 1,000 条（8 MPNN + ESMFold，`scRMSD <= 2 Å`, `motifRMSD <= 1 Å`, `pLDDT >= 70`, `pAE <= 5`，`TM 0.6` 去重聚类）：
   - **总计独特成功设计数（Table 6）**：**Proteína 2,094** $>$ Genie2 **1,445** $>$ FrameFlow **1,099** $>$ RFDiffusion **889**。
   - **单项最佳任务数**：**Proteína 夺得 8 项第一**（`6E6R_long` 713 vs 415/381、`6E6R_medium` 417 vs 272/151、`1YCR` 249 vs 134/7、`5TRV_long` 179 vs 97/23、`6E6R_short` 56、`7MRX_85` 31、`5YUI` 5、`4ZYP` 11）$>$ Genie2（5 项）$>$ FrameFlow（4 项）$>$ RFDiffusion（1 项）。不过超难任务（如 `4JHW` 全员为 0）仍未攻克。
4. **推理吞吐与显存极限（App. C.2 Tables 8–10）**：A6000-48GB（`batch_size=1`）下，`torch.compile` 加速后的无三角层 **$\mathcal{M}_{\text{FS}}^{\text{small}}$（59M, 400 步）仅需 3 s（100 aa）到 32 s（800 aa）**，全程比 FrameFlow（4–35 s）更快、比 Genie2（48–961 s）快 **16–30 倍**！而 A100-80GB 上，由于 RFDiffusion 和 FrameFlow 根本不支持批处理，Proteína $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 在 100 aa 可塞进 **700 batch**（均摊仅 **0.59 s/链**），800 aa 仍可塞 **12 batch**（24.33 s/链），而 Genie2 在 800 aa 只能跑 batch 3（690.67 s/链）。

---

# 5. 正文与附录全套图表逐面板精读（共 16 张图）

## 5.1 正文主图逐面板解析（Fig. 2、4、6、7、8；Fig. 1/3/5 见第 2–3 节）

![Figure 2：Proteína (M_FS) 无条件生成的 <250 残基高可设计性蛋白骨架样本](../attachments/Zotero/geffner2025Proteina/Fig2_Unconditional_Samples.png)

**Fig. 2 精读（无条件生成的结构多样性预览）**：展示了 $\mathcal{M}_{\text{FS}}$ 在无任何标签输入下生成的 6 条 $<250$ 残基高可设计性结构，涵盖（左至右）紧密的 $\alpha/\beta$ 三明治、全 $\alpha$ 螺旋束、交叉 $\alpha/\beta$ 域、$\alpha/\beta$ 开放片层、精美的 **TIM Barrel 类环形 $\alpha/\beta$ 桶状结构**（核心一圈平行 $\beta$-折叠筒被外圈 $\alpha$-螺旋环绕）以及富含连续 $\beta$-发夹与侧边螺旋的非对称折叠，展现模型无需特定条件即具备丰富拓扑多样性。

![Figure 4：Proteína 长链模型（M_long）生成的 300 至 800 残基高精度复杂蛋白骨架](../attachments/Zotero/geffner2025Proteina/Fig4_Long_Samples_800aa.png)

**Fig. 4 精读（超长链生成 $L \in [300, 800]$ 实拍展示）**：(a)–(g) 长度依次为 **300, 400, 500, 600, 700, 800, 800 aa**，且全部满足 `scRMSD < 2 Å` 可设计性：(a) 300 aa 为 `Mixed α/β` 引导折叠；**(b) 400 aa 展示极为罕见的 `Mainly β` 长链超结构**（多片反平行 $\beta$-折叠层叠出稳固疏水核心）；(c) 500 aa（无条件）自然呈现紧密的螺旋堆积环/超螺旋束；(d) 600 aa（无条件）自发呈现马蹄形 LRR 亮氨酸富集重复类似物（内弧平行 $\beta$-折叠 + 外弧周期性 $\alpha$-螺旋）并连着末端螺旋域；(e) 700 aa（`Mixed α/β` 引导）形成多结构域联合折叠；(f) 800 aa（无条件）叠出超高规则阵列的大规模 $\alpha$-螺旋壁/超螺旋；(g) 800 aa（无条件）多域混杂拓扑，清晰分离出右下角独立的 $\beta$-折叠域与主 $\alpha/\beta$ 球状域。

![Figure 6：M_FS^cond 按特定 CATH C/A/T 层级折叠编码生成的精确可控结构](../attachments/Zotero/geffner2025Proteina/Fig6_Fold_Class_Conditional.png)

**Fig. 6 精读（C/A/T 三级“语义绘图”精确控制）**：从左至右展示从极细拓扑编码 $T$ 到极粗二次结构类 $C$ 的自由调控：
1. `TIM Barrel`（`C.A.T: 3.20.20`）：完美合成经典 $(\beta/\alpha)_8$ 封闭桶；
2. `Beta Barrel`（`C.A: 2.40`）：仅指定架构层 A，精准塑出封闭全 $\beta$ 圆柱桶，而内部局部细节自由采样；
3. `Rossmann Fold`（`C.A.T: 3.40.50`）：天然最常见的核苷酸结合 3-层 $\alpha\beta\alpha$ 三明治折叠，精确呈现中心平行 $\beta$-片层与两侧螺旋夹心；
4. `Immunoglobulin Domain`（`C.A.T: 2.60.40`）：双层 $\beta$-三明治（Ig 免疫球蛋白折叠核心），无一根多余 $\alpha$-螺旋；
5. **罕见折叠泛化力检验（`C.A.T: 3.90.870`）**：该拓扑在天然实验 **PDB 中极其稀少，但在 AFDB 中常见**，Proteína 凭借规模化 AFDB 预训练成功掌握该罕见折叠的立体连接律；
6. `Mainly Beta`（`C: 2`）：仅给最高层 C=2 提示，即稳定产出紧凑全 $\beta$ 折叠体。

![Figure 7：Autoguidance 在 ODE 全分布采样下对 M_21M 可设计性的显著抬升](../attachments/Zotero/geffner2025Proteina/Fig7_Autoguidance_Designability.png)

**Fig. 7 精读（首个用于蛋白骨架流的 Autoguidance 验证曲线）**：横轴为引导权重 $\omega \in [1.0, 2.5]$（$\omega=1.0$ 等价于未引导原始 ODE 采样），使用 $\mathcal{M}_{21\text{M}}$ 在 **10,000 步早期欠拟合 checkpoint 作为“坏指导”模型**进行纯粹 Autoguidance（Eq. 4，$\alpha=1$）：
- **绿线（无条件 ODE）**：从 $\omega=1.0$ 时的约 **34%** 可设计性单调攀升至 $\omega=2.0$ 峰值的 **~50%**，随后在 $\omega=2.5$ 略微过冲回落至 ~45%；
- **蓝线（条件 ODE）**：从基准 **~53%** 跃升至 $\omega=2.0$ 峰值的 **~70.5%**（净提高近 18 个百分点！），彻底打破了以往“想提高 Designability 就必须靠降噪 $\gamma < 1$ 破坏生成概率分布覆盖面”的两难困境。

![Figure 8：300 至 800 残基超长蛋白骨架生成可设计性与簇多样性基线对比曲线](../attachments/Zotero/geffner2025Proteina/Fig8_Long_Backbone_Performance.png)

**Fig. 8 精读（300–800 aa 长链生成的代差碾压）**：左图为 Designability (%)，右图为结构簇多样性（100 样本中的独特可设计 Foldseek 簇数）：
- **基线全线雪崩**：所有基于 $SE(3)$ 标架或昂贵三角注意力层且仅在短于 256–512 aa 上训练的基线（RFDiffusion、FrameFlow、FoldFlow OT、Genie2、Chroma、FrameDiff、ESM3），在 300 aa 后可设计性急剧暴跌，至 **500–600 aa 跌破 35%→15%**，到 **700–800 aa 全部接近 0% 并彻底丧失多样性**；即便是主打轻量三角层的 Proteus 在 700→800 aa 也陡降到约 **17% / 5 簇**。
- **Proteína $\mathcal{M}_{\text{long}}$ 一骑绝尘**：在 300 aa 居首（~94%），在 400–600 aa 仍牢牢咬住 **80% 以上**可设计性，甚至在 **800 aa 依然维持 >50% 可设计性（约 54%）与约 47 个独特可设计簇**（AppFig 25 进一步证实其他基线在 700–800 aa 的 `scRMSD` 飙升至 10–30 Å，而 Proteína 中位 `scRMSD` 依然紧贴 2 Å 以下）！

## 5.2 附录全套重点图析（AppFig 9–15 & 24）

![Appendix Figure 9：100 至 800 残基全长度谱系的无条件设计样本陈列](../attachments/Zotero/geffner2025Proteina/AppFig9_Unconditional_Samples_Grid.png)

**AppFig 9 精读（100–800 aa 全尺度无条件设计全景矩阵）**：覆盖 100 / 150 / 200 / 250 / 300 / 400 / 500 / 600 / 700 / 800 共 10 个代表长度，全员 `scRMSD < 2 Å`。亮点包括：**400 aa 的 7-叶全 $\beta$ 螺旋桨（Propeller）**、600 aa 的长马蹄形螺线管、以及底部三个不同风格的 **800 aa 巨无霸**（既有“全 $\beta$ 螺旋桨+$\alpha/\beta$ 域”复合体，也有由连续超长反平行 $\beta$-片层排成梯状与上层 $\alpha$-域嵌套的罕见超大型两域融合骨架），说明非等变长链注意力并未发生模式坍塌（全部变成重复单调螺旋管），而是学出了多域组装层次。

![Appendix Figure 10：50 至 800 残基全尺度 CATH 分层条件（C / C.A / C.A.T）生成陈列](../attachments/Zotero/geffner2025Proteina/AppFig10_FoldClass_Samples_Grid.png)

**AppFig 10 精读（50–800 aa 跨尺度多级拓扑受控陈列）**：所有样本不仅 `scRMSD < 2 Å`，还全部 100% 通过 GearNet 折叠重分类检验：从微型的 `50 aa Sandwich (C.A: 2.60)`、`75 aa Helix Hairpins (1.10.287)`、`125 aa Nuclear Transport Factor 2 (3.10.450)`、`225 aa Jelly Rolls (2.60.120)`，一直放大到 **`300 aa 5-Propeller (C.A: 2.115)`、`400 aa 超长线性全 $\beta$ 螺线管（Mainly Beta, C: 2）`、`500 aa 超大 TIM Barrel (3.20.20)`、`600 aa 多域全 $\beta$ 球体（C: 2）` 与 `800 aa 超大型全 $\alpha$ 折叠（C: 1）`**，验证条件控制在超长链领域依然严丝合缝。

![Appendix Figure 11：RFdiffusion Motif-Scaffolding 24 项基准总体性能汇总柱状图](../attachments/Zotero/geffner2025Proteina/AppFig11_Motif_Scaffolding_Overall.png)

![Appendix Figure 12：Motif-Scaffolding 成功代表结构可视化（黄色为固定基序，其余为生成支架）](../attachments/Zotero/geffner2025Proteina/AppFig12_Motif_Scaffolding_Examples.png)

![Appendix Figure 13：24 个独立 Motif-Scaffolding 任务的逐项独特成功数对数散点对比](../attachments/Zotero/geffner2025Proteina/AppFig13_Motif_Scaffolding_Tasks.png)

**AppFig 11 / 12 / 13 联合精读（Motif-Scaffolding 能力剖析）**：
- **AppFig 11 总体柱状图（对应 Table 6）**：仅将轻量基序坐标与 mask 嵌入 60M+12M 变体微调，Proteína 总计产出 **2,094** 个去重独特成功设计，显著甩开第二名 Genie2（**1,445**，+45%）、FrameFlow（**1,099**）和 RFDiffusion（**889**，+135%）；在 24 个任务中独揽 **8 项冠军**（vs. 5 / 4 / 1）。
- **AppFig 12 成功结构展示**：黄色高亮为严格固定主链与序列的天然功能 Motif，外周红/蓝/绿为新生成的支架骨架，覆盖全螺旋束支架（`1BCF`, `3IXT`）、含弯曲环区的混合支架（`4ZYP`, `5TRV-long`）、高难度纯 $\beta$-转角外露支架（`5WN9`）以及双分离片段包裹型支架（`5YUI`, `6EXZ-med`, `7MRX-128`），直观呈现流模型对多片段几何刚性保持（`motifRMSD <= 1 Å`）的掌控力。
- **AppFig 13 逐任务对数剖面（对应 Table 5）**：纵轴为每 1,000 条中成功簇数（对数尺度）。可见在 `6E6R_long`（713）、`6E6R_medium`（417）、`1YCR`（249，RFDiffusion 仅 7）、`5TRV_long`（179）和 `4ZYP`（11）等中/易到中偏难任务上，Proteína 红色三角形高高领跑；而在极难任务（`1PRW`, `5IUS`, `1BCF`, `2KL8`, `4JHW`）上四大家族同样举步维艰（0–1 例），说明基序支架领域的极端窄解空间问题仍待后继范式突破（如 [[@ahern2026Atomlevel|RFdiffusion2]] / [[@butcherAtomicFunctionalSite2026|RFdiffusion3]] 的原子级表征）。

![Appendix Figure 14：去除三角层的不同参数规模 Proteína 模型流匹配训练损失 Scaling 曲线](../attachments/Zotero/geffner2025Proteina/AppFig14_Scaling_Loss_Curves.png)

**AppFig 14 精读（蛋白骨架生成首次清晰呈现“参数 Scaling Laws”）**：固定 batch size 5 对比去除三角层的 59M、94M、191M、383M 四档纯 Transformer 模型的流匹配训练损失：
- **左图（500K 步前放大）**：四条损失曲线呈严格单调分层分离，参数越大同一训练步下的收敛水平越低（383M 最低、59M 最高），直接呼应 Stable Diffusion 3（Esser et al., 2024）的流匹配规模化曲线；
- **右图（延展至 1M 步）**：**达标同水平虚线损失所需迭代数**——383M 仅需 **~44 万步** 即可抵达 59M 跑满 **~96 万步**才触及的损失底线，证明“放大非等变 Transformer 容量”能大幅提升样本与迭代效率。

![Appendix Figure 15：单样本批大小 1（batch size=1）在 A6000-48GB GPU 上 100–800 残基的推理耗时对比](../attachments/Zotero/geffner2025Proteina/AppFig15_Sampling_Runtime_Comparison.png)

**AppFig 15 精读（推理计算代价的直观分水岭，对应 Table 8）**：
- 左图为线性耗时坐标、右图为对数坐标（横轴 100–800 aa，A6000-48GB `bs=1`）：曲线明显分成两阵营——**高层 $O(L^2\sim L^3)$ 陡峭组**包含 Genie2（红线，800 aa 高达 961 s）、RFDiffusion（蓝线，531 s）及带三角层的 $\mathcal{M}_{\text{FS}}$ / $\mathcal{M}_{21\text{M}}$（深绿线，408–529 s，尽管参数多 5–7× 仍快于 RFDiffusion）；**底层平缓极速组**包含无三角层的 **$\mathcal{M}_{\text{FS}}^{\text{small}}$（浅绿，3–32 s，全场最快）** 与 **$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$（中绿，191M 参数 3–54 s）**，紧贴甚至反超 17.4M 的 FrameFlow（橙线，4–35 s），证明“省去三角层”是实现高通量长链设计的核心硬件密码。

---

# 6. 学术价值批判、横向对比与术语表

## 6.1 学术贡献（优点）与核心局限（缺点）辩证评价

| 评估维度 | 突出优势（Pros） | 核心局限与风险（Cons） |
| :--- | :--- | :--- |
| **理论与建模路线** | 1. **破除等变与标架迷思**：用实证 proves 纯 $C_\alpha$ 坐标 Rectified Flow + 标准 DiT/AF3 式非等变 Transformer 配旋转增强即可获 $<0.5\text{ Å}$ 近似等变性并夺得 SOTA。<br>2. **统一指导新机制**：首次将 CFG、Autoguidance 与 LoRA 无缝移植到蛋白结构流模型，给出清晰的连续评分-速度转化方程与统一权重式（Eq. 4）。 | 1. **仅生成 $C_\alpha$ 骨架**：缺少主链 N/C/O 取向、全部侧链重原子与小分子/核酸非蛋白语境（需要后接 ProteinMPNN/[[@dauparas2025Atomic|LigandMPNN]] 与 ESMFold，无法做全原子酶活性中心直出——该缺口由 [[@butcherAtomicFunctionalSite2026|RFdiffusion3]] 补齐）。<br>2. **依赖后向结构预测检验**：“可设计性”全凭 ESMFold 计算评估，**本作没有任何湿实验表达或晶体/Cryo-EM 结构验证**。 |
| **数据与训练工程** | 1. **$\mathcal{D}_{21\text{M}}$（35× 数据规模化）+ FoldComp 工程**：解决 214M AFDB 硬盘随机读取瓶颈并证明按簇均衡采样的海量合成数据仍可达成 99.0% 设计率。<br>2. **$\text{Beta}(1.9, 1.0)$ 尾部加权与分层 Dropout**：极为契合蛋白几何敏感期，大幅改善 $\beta$-折叠生成短板。 | 1. **罕见 T-level 折叠仍然失灵**：Table 11 揭示对于样本数 $<5,000$ 的 958 个长尾 T 类，重检正确率仅 **0.012**，且 $\beta$-引导中 `Mainly β` 仍有 51.8% 处于 coil（高环区比例）。<br>2. **算力门槛极高**：主模型训练动用 **96–128 块 GPU**（180K–360K 步，配大张量并行集群），中小实验室极难从零复现重训。 |
| **功能与评估生态** | 1. **800 aa 长度历史性突破** + 惊人的多并发吞吐（`Mno-tri` A100 均摊 $<1\text{–}25\text{ s}$）。<br>2. **FPSD / fS / fJSD**：有效揪出部分基线（如 FoldFlow）靠生成极端单调 $\alpha$-螺旋刷高“伪设计率”的作弊行为。 | 1. **评估器自有分布偏差**：FPSD/fJSD 严重依附 GearNet 分类器所用的 PDB（50–1000 aa）特征空间，未经过广泛跨模型人工验证的一致性校准；且表 1–3 中仅凭 $\gamma$ 调参便呈现截然不同的排名偏好（Designability vs FPSD）。<br>2. **极难 Motif 任务仍无突破**：面对需要精细暴露极小局部几何的高难任务（`4JHW` 等），性能改善微乎其微。 |

## 6.2 跨文献横向对比表（结构生成大模型四强对照）

| 维度 | `Proteína`（2025, ICLR） | `RFdiffusion`（[[@watson2023Novo|Nature 2023]]） | `Chroma`（[[@ingraham2023Illuminating|Nature 2023]]） | `ESM3`（[[@hayes2025Simulating|Science 2025]]） |
| :--- | :--- | :--- | :--- | :--- |
| **生成范式与表示** | 纯 $C_\alpha$ 连续流匹配（Rectified Flow ODE/SDE） | 离散时间 $SE(3)$ 刚体标架扩散（RoseTTAFold 微调） | 关联高斯噪声聚合物扩散（Riemannian + GNN） | 多模态离散掩码语言模型（序列+VQ-VAE结构Token+功能） |
| **网络核心属性** | **非等变 Transformer** + Registers + QK-LN + 可选三角层 | **SE(3)-等变** RoseTTAFold（含 3D 等变 SE(3)-Transformer） | 图神经网络 GNN（随机图长程采样，不依赖全局 $O(L^2)$） | 标准双向 Transformer（无显式 $SE(3)$ 等变偏置） |
| **参数规模 / 训练集** | **200M–400M+** / $\mathcal{D}_{\text{FS}}$ (0.6M) & **$\mathcal{D}_{21\text{M}}$ (21M)** | ~59.8M / ~20k PDB 链 | ~18.5M / PDB 多链体 | **1.4B–98B** / ~2.78B 序列 + 宏基因组 + AFDB/ESMatlas |
| **无条件可设计性 / 800aa** | **96.4%–99.0%** / **800 aa 仍 >50%** | 94.4% / 800 aa 坍缩为 0% | 74.8% / 800 aa 跌至 ~2% | 22.0%（纯结构无条件偏低）/ 800 aa 0% |
| **全局可控性方案** | **CATH C/A/T 分层标签 + CFG / Autoguidance**（C 级接近 100%） | 仅支持对称性 / 局部 Motif / 目标靶点蛋白结合 | 分类器梯度引导（表 11 实测 A/T 几乎失灵） | 支持自然语言/功能/结构多模态自由混合 Prompt |
| **湿实验/全原子** | 本作无湿实验；仅纯 $C_\alpha$ | 极强湿实验成功体系（靶点结合/对称组装） | 有大量湿实验表达验证 | 有独立合成 `esmGFP` 等湿实验突破 |

## 6.3 核心术语表（Glossary）

| 术语英文全称 / 缩写 | 中文译名与核心机制注解 |
| :--- | :--- |
| **Rectified Flow / CFM** | 矫正流 / 条件流匹配：用线性插值 $x_t = t x_1 + (1-t)x_0$ 连接噪声与数据，直接回归恒定速度向量 $x_1 - x_0$，相比弯曲随机微分路径更稳定易收敛。 |
| **CATH Hierarchy (C / A / T / H)** | 经典蛋白结构域四级分类体系：Class（二级结构占比）→ Architecture（二级结构空间排列构架）→ Topology（拓扑连接方式）→ Homologous superfamily（同源超家族，Proteína 为专注纯几何而舍弃 H 层）。 |
| **Registers（寄存器 Token）** | 最早由 Darcet 等（2024）在 Vision Transformer 中引入的额外无监督空位 Token，在 Proteína 序列末尾拼接 **10 个**，用于汇聚全局结构统计、吸收多余注意力峰值（Attention Sink）。 |
| **QK LayerNorm** | 对 Multi-Head Attention 中的 Query 和 Key 向量在算内积前进行层归一化（LayerNorm），防止大步长高学习率下 Attention Logit 无限膨胀引发梯度发散。 |
| **Classifier-Free Guidance (CFG)** | 无分类器引导：训练时随机丢弃条件标签 $\emptyset$ 让同一模型同时学出条件与无条件分布，推理时按 $\omega > 1$ 外推强化条件特征表达，Proteína 首创基于 CAT 树概率的层级丢弃法。 |
| **Autoguidance（自引导）** | Karras 等（2024）提出，将 CFG 中“无条件模型”替换为“欠拟合/更弱的同一模型早期版本 $v^{\text{bad}}$”，从而大幅提升样本保真度却无需条件标签、也不伤害无条件分布覆盖度。 |
| **FPSD / fS / fJSD** | 作者基于 GearNet $C_\alpha$ 折叠分类器提出的三大分布评价指标，分别对应图像领域 FID（高斯特征空间 Wasserstein 距离）、Inception Score（单样本锐度×整体多样性）及离散类别 JSD。 |

---

# 7. 自测练习与深度思考题（点击展开答案）

> [!question] 思考题 1：为什么 Proteína 放弃 SE(3) 等变网络与标架表示，反而实现了比 RFdiffusion/FrameFlow 更大的参数规模、更高可设计性与 800 aa 长链跨越？
> > [!success]- 点击查看参考解析
> > 1. **去除两大算力枷锁**：传统 SE(3) 扩散必须处理残基局部刚体 $\mathrm{SO}(3)$ 旋转矩阵群与双曲流形测地线插值（需要人为设计难以调校的旋转噪声退火），且高度依赖 $O(L^3)$ 的三角层及昂贵的 SE(3)-Transformer；Proteína 将状态空间降维回纯平直欧氏坐标 $C_\alpha \in \mathbb{R}^{3L}$，直接套用硬件极其友好的 DiT/FlashAttention/Transformer，参数规模得以拉到 400M+；
> > 2. **随机旋转增强等效取代硬编码等变**：App. E Fig. 16 证实仅凭对中+随机旋转增强，大数据量非等变网络自发学出的旋转偏差 $E_r(t) < 0.5\text{ Å}$，远小于 `scRMSD < 2 Å` 的判定门槛，同时腾出海量自由度与表征带宽；
> > 3. **无三角层架构彻底解锁长链显存**：$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$（200M）删除全部三角更新后复杂度骤降，单张 GPU 在 800 aa 仍能保持批处理训练与采样，经 512→768 aa 两阶段微调自然攻克了长链坍缩壁垒。

> [!question] 思考题 2：在蛋白流匹配训练中，为什么 Proteína 特意采用 $p(t) = 0.02\,\mathcal{U}(0,1) + 0.98\,\text{Beta}(1.9, 1.0)$，而不是 Stable Diffusion 3 常用的居中 logit-normal 分布？
> > [!success]- 点击查看参考解析
> > 图像像素允许存在一定高频小扰动而不破坏语义，因此视觉扩散更重视居中噪声水平 $t\approx 0.5$ 的全局构图阶段；但蛋白质骨架具有极度严苛的局部物理化学几何约束——$C_\alpha\text{–}C_\alpha$ 虚拟键长（$\approx 3.8\text{ Å}$）、氢键网络排列与二级结构局部二面角都在噪声消散殆尽的 $t \to 1$ 终点附近定型，哪怕 0.3 Å 误差都会令逆向折叠与折叠器判定失败。$\text{Beta}(1.9, 1.0)$ 的概率密度向 $t=1$ 单调倾斜，促使模型把绝大部分优化步用于微调精确局域骨架细节；而 2% 的均匀分布混入确保模型不会对 $t \approx 0$ 完全失去密度支撑（App. K & L.1 证明该分布显著优于 `Mode(1.29)` 与 `Logit-normal`，且避免 `Uniform` 的 `NaN` 发散）。

> [!question] 思考题 3：为什么仅仅用 `Designability` + `Diversity` + `Novelty` 不足以评判一个蛋白质结构生成模型？FPSD 与 fJSD 如何揭露“虚假 SOTA”？
> > [!success]- 点击查看参考解析
> > 1. `Designability` 本质是下游外部模型（ProteinMPNN + ESMFold）的打分偏置——甚至天然 PDB 链里也仅有 79.26% 能过此关；通过强行降低采样噪声 $\gamma$ 可以轻易把折叠偏好强烈的 $\alpha$-螺旋束刷上 >95% 可设计性（如 FoldFlow-base 达到 96.6%，但 $\beta$-折叠惨跌至 **0.4%**，分布严重坍缩）；
> > 2. `Diversity` 和 `Novelty` 仅在可设计样本子集上算且本身不惩罚非天然畸变，甚至会盲目奖励生成“远离自然真实蛋白宇宙的怪异拓扑”；
> > 3. **FPSD 与 fJSD/fS 在无筛选的全分布（5,000 样本 ODE）上直接比对生成集合与真实 PDB/AFDB 在 GearNet 折叠潜空间和 C/A/T 概率分布上的差距**——Table 1 中 FoldFlow 虽有 97% 设计率，其 `FPSD vs PDB` 却高达 **431.4–601.5**，而贴近真实拓扑分布的 $\mathcal{M}_{\text{LoRA}}$ 和 FrameFlow 则只有 274 / 130，一目了然拆穿“只刷螺旋凑设计率”的假象。

> [!question] 思考题 4：Proteína 是如何在**不额外训练独立小模型**、且**不牺牲全分布多样性的情况下**让无退火 ODE 采样可设计性暴涨近 20% 的？
> > [!success]- 点击查看参考解析
> > 依靠 **Autoguidance（Karras et al., 2024）**：传统改善样本质量的唯一手段是在 SDE 采样里调低噪声尺度（$\gamma < 1$），或加高 CFG $\omega$——前者把样本强行收缩至少数高概率模式（损伤多样性和 FPSD/fJSD 真实性），后者只能用于有标签条件生成。Autoguidance 则在统一引导公式（Eq. 4，$\alpha=1$）中，以主模型 $\mathcal{M}_{21\text{M}}$ 在 **10K 步早期欠拟合 checkpoint** 充当“坏模型” $v^{\text{bad}}$，沿“主模型优于欠拟合版本”的误差修正方向外推。这样在无条件与条件 ODE 模式下（Fig. 7，$\omega=2.0$）均将可设计性推升约 +16%～+18%（分别达 ~50% 和 ~70.5%），无需训练额外小网络，也比暴力降噪更保真分布。

> [!question] 思考题 5：如果明天你想用 Proteína 做“指定小分子底物结合口袋的全新高活性酶从头设计”，最直接的可行方案与不可逾越的物理缺口分别是什么？
> > [!success]- 点击查看参考解析
> > - **可行曲线**：可采用作者在 App. B 中验证过的 Motif-scaffolding 范式（把催化三联体的几个关键 $C_\alpha$ 坐标固定并掩码输入，质心以催化基序为准居中，在外部生成 800 aa 以内的稳固支架，随后用 [[@dauparas2025Atomic|LigandMPNN]] 基于配体原子语境重新赋序与侧链预测）。
> > - **根本缺口（也是 [[@ahern2026Atomlevel|RFdiffusion2]] 和 [[@butcherAtomicFunctionalSite2026|RFdiffusion3]] 解决的核心问题）**：Proteína 本质只感知并生成**裸 $C_\alpha$ 坐标点云**——它完全**看不见小分子配体原子、催化侧链氧/氮功能基团的精确几何取向（如氢键角、$N\text{–}C_\alpha\text{–}C$ 主链旋转朝向），也无法处理未定序离散残基位置的“原子级基序约束（unindexed atom-level motif）”**；因此对于极苛刻的三维功能位点（如 Table 5 中 `4JHW` 为 0 成功），必须升级至全原子或原位原子条件生成的下一代扩散基础模型。

---

## 8. PDF 高亮批注同步区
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
