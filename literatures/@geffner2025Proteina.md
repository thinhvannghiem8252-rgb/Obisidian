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
> - **PDF 附件**：[arxiv_2503.00710.pdf](zotero://open-pdf/library/items/BMRD5CFQ)
> - **Citekey**：`@geffner2025Proteina`
> - **源码与项目主页**：`https://github.com/NVIDIA-Digital-Bio/proteina/` · `https://research.nvidia.com/labs/genair/proteina/`
> - **关键先导与对照**：[[@watson2023Novo|RFdiffusion (Nature 2023)]] · [[@ingraham2023Illuminating|Chroma (Nature 2023)]] · [[@yim2023SE3|FrameDiff (ICML 2023)]] · [[@abramson2024Accurate|AlphaFold 3 (Nature 2024)]] · [[@hayes2025Simulating|ESM3 (Science 2025)]]

---

> [!abstract] 一句话核心定位（TL;DR）
> **Proteína**（Geffner et al., NVIDIA, *ICLR* 2025）打破了蛋白质骨架生成领域“必须依赖显式 $\mathrm{SE}(3)$ 等变刚体帧（Rigid Frames）与昂贵的不变点注意力（IPA）”的思维定式：它**仅在纯 $C_\alpha$ 欧氏坐标 $\mathbb{R}^{3L}$ 上构建非等变（Non-equivariant）可扩展 Transformer 架构**，结合随机 $\mathrm{SO}(3)$ 旋转数据增强、非对称 Beta 混合时间采样流匹配（Rectified Flow Matching）、**2,087 万（$\mathcal{D}_{21\mathrm{M}}$）高置信度 AlphaFoldDB（AFDB）合成结构数据**以及**分层 CATH 折叠类别条件控制（CFG / Autoguidance）**，将模型规模扩展至 **200M–400M 参数**（比主流基线大 5 倍以上），在无条件生成（最高 **99.0%** 可设计性）、折叠类别条件控制、高达 **800 残基**超长链生成、推理期 PDB-LoRA 偏好微调及 Motif-Scaffolding（2,094 个独立成功样本）等全维度基准上全面刷新 SOTA。

## 1. 研究背景与范式转移：为什么“去等变化”是蛋白质结构生成 Scaling 的钥匙？

### 1.1 历史演进与三大瓶颈

在 Proteína 之前，从头蛋白质骨架生成（*De novo* Protein Backbone Generation）几乎被基于 **$\mathrm{SE}(3)$ 刚体帧（Rigid-body Frames）** 的等变扩散/流匹配模型所垄断——例如 **RFdiffusion**（Watson et al., 2023）、**FrameDiff**（Yim et al., 2023b）、**FrameFlow**（Yim et al., 2023a）、**FoldFlow**（Bose et al., 2024）、**Chroma**（Ingraham et al., 2023）、**Genie2**（Lin et al., 2024）与 **Proteus**（Wang et al., 2024）。[背景补充] 这些方法将每个残基建模为局部刚体坐标系 $T_i = (R_i, \mathbf{x}_i) \in \mathrm{SO}(3) \times \mathbb{R}^3$，在旋转流形 $\mathrm{SO}(3)$ 上构造 $\mathcal{IG}_{\mathrm{SO}(3)}$ 扩散或测地线流匹配，并依赖 AlphaFold2 风格的 **不变点注意力（Invariant Point Attention, IPA）** 或三角乘法更新（Triangle Multiplicative Updates）来严格保证 $\mathrm{SE}(3)$ 等变性。

然而，这种精密的几何归纳偏置（Inductive Bias）在迈向大模型 Scaling 时代时暴露出三大工程与科学瓶颈：
1. **架构与算力瓶颈**：显式 $\mathrm{SE}(3)$ 刚体帧更新、IPA 与逐层 $\mathcal{O}(L^3)$ 三角配对轨道更新（Pair Track Updates）极其昂贵且难以充分利用现代 GPU 的 Tensor Core 矩阵乘法优化，导致以往模型参数量普遍被锁死在 **15M–60M**（如 Genie2 仅 15.7M、FrameFlow 17.4M、Chroma 18.5M、RFdiffusion 59.8M），且超过 400–500 残基后生成质量断崖式崩塌。
2. **数据规模瓶颈**：早期模型主要在天然 PDB 子集（约 2 万条单链）上训练；即便 Genie2 等开始引入 Foldseek 聚类后的 AFDB 代表结构（约 58.8 万条），仍远未触及 AlphaFoldDB 中 2.14 亿预测结构的海量结构空间。
3. **可控性与分布失真瓶颈**：大多数模型为了刷高可设计性（Designability，scRMSD $< 2\text{ \AA}$），在推理期强行施加低温/低噪声缩放或旋转退火（Rotation Annealing），导致样本坍缩到简单的全 $\alpha$-螺旋束（如 FoldFlow 的 $\alpha/\beta$ 比例高达 $87.5\% / 0.4\%$），$\beta$-折叠严重缺失，且传统指标（Designability / Diversity / Novelty）无法刻画“生成分布与真实蛋白质分布的距离”。

### 1.2 Proteína 的核心破局思路

Proteína 借鉴了视觉扩散大模型（如 DiT / SD3）与 AlphaFold3 的“**架构极简主义 + 数据与参数 Scaling**”哲学，做出五项协同突破：
- **表示与架构极简化**：完全抛弃 $\mathrm{SO}(3)$ 刚体帧旋转与 IPA，**仅在残基 $C_\alpha$ 坐标 $\mathbf{x} \in \mathbb{R}^{3L}$ 的平直欧氏空间**上运行条件流匹配；采用现代非等变 Transformer（AdaLN + Pair-Biased Attention + QK-LN + SwiGLU + Register Tokens），通过训练期**随机 $\mathrm{SO}(3)$ 旋转数据增强**隐式学出近似旋转等变性（误差 $< 0.5\text{ \AA}$，远低于 $2\text{ \AA}$ 可设计性阈值）。
- **流匹配动力学与采样调度重构**：采用直线传输（Rectified Flow）速度场预测，设计**非对称 Beta 混合时间采样分布** $p(t) = 0.02\,\mathcal{U}(0,1) + 0.98\,\mathcal{B}(1.9,1)$，并在推理期结合对数间距时间网格、$g(t)=1/(t+0.01)$ 噪声调度与 $t>0.99$ 纯 ODE 截断，以连续旋钮 $\gamma$ 打破可设计性与多样性的帕累托前沿。
- **2,100 万合成结构库与分层 CATH 控制**：从 AFDB 筛选构建 $\mathcal{D}_{21\mathrm{M}}$（20,874,485 个高质量结构，2,094,880 个聚类，35 倍于 $\mathcal{D}_{\text{FS}}$），结合 TED 的分层 **C-A-T 折叠标签** 与分层标签丢弃（Hierarchical Label Dropout），首次实现高保真度的多层级拓扑条件生成（包括 CFG 与首次应用于蛋白生成的 **Autoguidance**）。
- **无三角层架构解锁 800 aa 超长链生成**：去掉昂贵的三角层后（$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$），将生成长度扩展至前所未有的 **800 个残基**，在 800 aa 时仍保持 $>50\%$ 可设计率与极高结构簇多样性，而所有基线在此长度几乎完全坍缩至 0%。
- **PDB-LoRA 偏好微调与 GearNet 分布级新指标**：首次在蛋白质结构流模型中验证 **LoRA 微调**（仅 7M 参数将合成数据预训练模型对齐到天然 PDB 分布，使 $\beta$-折叠含量翻倍），并提出基于 $\mathrm{SE}(3)$ 不变 GearNet 分类器的三大分布级评估指标：**FPSD、fJSD 与 Fold Score（fS）**。

![概念图1：去等变化范式转移与可扩展Transformer架构对比](../attachments/Zotero/geffner2025Proteina/concept1_nonequivariant_scaling.webp)

> [!tip] 原理插图导读：为什么“非等变 Transformer + 随机旋转增强”反而赢了“严格 $\mathrm{SE}(3)$ 等变 IPA”？
> 上图直观对比了传统几何等变流派与 Proteína 的底层算力与表示差异。左侧传统方法（RFdiffusion / FrameDiff / FrameFlow）必须同时维护每个残基的平移向量 $\mathbf{x}_i \in \mathbb{R}^3$ 与旋转矩阵 $R_i \in \mathrm{SO}(3)$，在曲率流形上计算测地线更新与繁重的 IPA 及 $\mathcal{O}(L^3)$ 三角层，严重限制了模型宽度和深度（停留在 15M–60M）。右侧 Proteína 将输入压平为纯 $C_\alpha$ 坐标 $\mathbf{x}_t \in \mathbb{R}^{3L}$，把几何先验转化为**标量成对距离偏置（Pairwise Distance Bias）**注入标准多头注意力，再配合训练期随机 $\mathrm{SO}(3)$ 旋转增强。这种“去等变化（Non-equivariant）”解放了标准 Transformer 的硬件吞吐潜力，让参数量轻松扩展 5 倍至 **200M–400M**，且在实证中隐式习得的等变误差 $\mathcal{E}^r(t)$ 在全时间轴上均小于 **0.5 Å**（详见附录 E 图 16）。

---

## 2. 全文图表索引与核心视觉导航

本文正文中包含 8 张主图（Figures 1–8）和 4 张主表（Tables 1–4），附录 A–P 包含 17 张补充图（Figures 9–25）与 12 张补充表（Tables 5–16）。下表汇总了本精读笔记中提取并深度解剖的所有 **13 张 300 DPI 原文图表** 与 **3 张自制原理插图**：

| 资产文件名 | 来源定位 | 核心展示内容 | 对应精读章节 |
| :--- | :--- | :--- | :--- |
| `concept1_nonequivariant_scaling.webp` | 自制原理图 1 | $\mathrm{SE}(3)$ 刚体帧 IPA vs. Proteína 非等变 Transformer 范式转移与 Scaling 优势 | 第 1 节 |
| `fig1_proteina_overview.webp` | 正文 Fig. 1 (p. 2) | Proteína 条件流匹配总览：从高斯点云 $\mathbf{x}_{t=0}$ 经 $\psi_t$ 流向真实骨架 $\mathbf{x}_{t=1}$ | 第 3 节 |
| `concept2_flow_matching_pareto.webp` | 自制原理图 2 | 欧氏直线流匹配 vs. 曲线扩散、Beta 混合 $p(t)$ 与推理期 $\gamma$ / ODE 截断帕累托控制 | 第 3 节 |
| `fig20_21_t_sampling_ablation.webp` | 附录 Fig. 20 & 21 (p. 41) | 非对称 $p(t)$ 分布形状对比及其在 Designability–Diversity 帕累托前沿上的绝对优势 | 第 3 节 |
| `fig5_transformer_architecture.webp` | 正文 Fig. 5 (p. 6) | Proteína Transformer 完整架构图（a–e：序列/条件/配对构造、主干堆叠与偏置注意力） | 第 4 节 |
| `fig24_additional_modules.webp` | 附录 Fig. 24 (p. 45) | Pair Update（三角乘法更新）、Adaptive LayerNorm 与 Adaptive Scale 内部电路图 | 第 4 节 |
| `fig16_equivariance_analysis.webp` | 附录 Fig. 16 (p. 28) | 近似旋转等变性定量验证（$\mathcal{E}, \mathcal{E}^r, \mathcal{E}^u$ 随时间 $t$ 变化曲线） | 第 4 节 |
| `fig14_scaling_loss.webp` | 附录 Fig. 14 (p. 24) | 模型参数 Scaling 定律（59M / 94M / 191M / 383M 流匹配损失收敛加速曲线） | 第 4 节 |
| `fig3_dataset_statistics.webp` | 正文 Fig. 3 (p. 4) | 数据集规模柱状图（PDB vs. $\mathcal{D}_{\text{FS}}$ vs. $\mathcal{D}_{21\mathrm{M}}$）与 CATH 分层旭日图 | 第 5 节 |
| `concept3_afdb21m_cath_longchain.webp` | 自制原理图 3 | 2,100 万 AFDB 过滤流水线 + 分层 CATH 条件控制（CFG/Autoguidance）+ 800 aa 超长链生成 | 第 5 节 |
| `fig2_unconditional_samples.webp` | 正文 Fig. 2 (p. 3) | $\mathcal{M}_{\text{FS}}$ 无条件生成的 $<250$ 残基可设计骨架三维展示 | 第 6 节 |
| `fig6_fold_conditional_samples.webp` | 正文 Fig. 6 (p. 7) | $\mathcal{M}_{\text{FS}}^{\text{cond}}$ 按指定 CATH 编码生成的 TIM 桶、$\beta$-桶、Rossmann、Ig 等结构 | 第 6 节 |
| `fig7_autoguidance_ode.webp` | 正文 Fig. 7 (p. 9) | $\mathcal{M}_{21\mathrm{M}}$ 全分布 ODE 模式下 Autoguidance 权重对可设计性的大幅拉升（最高 ~70%） | 第 6 节 |
| `fig4_long_samples.webp` | 正文 Fig. 4 (p. 4) | 300–800 残基超长链可设计生成样本（含无条件与 Mainly $\beta$ / Mixed $\alpha/\beta$ 引导） | 第 6 节 |
| `fig8_long_chain_benchmark.webp` | 正文 Fig. 8 (p. 10) | 300–800 aa 长链生成横向对比（Proteína 断层领先，全部 8 个基线在 800 aa 坍缩） | 第 6 节 |
| `fig11_motif_scaffolding.webp` | 附录 Fig. 11 (p. 22) | 24 个 RFdiffusion Motif-Scaffolding 任务总独立成功数与单项最佳次数对比 | 第 7 节 |

---

## 3. 数学原理与动力学机制：欧氏空间条件流匹配、时间采样与推理调度

### 3.1 物理直觉：为什么 $C_\alpha$ 欧氏直线流匹配既简单又高效？

Proteína 将长度为 $L$ 的蛋白质骨架完全简化为质心归零的 $C_\alpha$ 原子三维坐标矩阵 $\mathbf{x} = [\mathbf{x}^1, \dots, \mathbf{x}^L] \in \mathbb{R}^{3L}$（所有坐标以纳米为单位，输入前做质心中心化，并丢弃其余主链原子 $\mathrm{N}, \mathrm{C}, \mathrm{O}$）。[背景补充] 之所以仅生成 $C_\alpha$ 坐标就足以完成蛋白质设计，是因为后续的逆向折叠工具（如 ProteinMPNN）在给定 $C_\alpha$ 骨架（或由几何规律快速补全的理想主链原子）后即可设计出高概率折叠回该拓扑的氨基酸序列，再由 ESMFold 验证自洽性。

![正文图1：Proteína 条件流匹配总览](../attachments/Zotero/geffner2025Proteina/fig1_proteina_overview.webp)

> [!info] 逐图解剖：Figure 1（Proteína 整体生成范式）
> - **上半部分（概率流轨迹 $\psi_t$）**：左端 $\mathbf{x}_{t=0} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$ 是完全无序的三维高斯点云；随着连续时间 $t$ 从 $0 \to 1$ 推进，中间态 $\mathbf{x}_{0<t<1}$ 逐渐凝聚出全局折叠轮廓与二级结构雏形；右端 $\mathbf{x}_{t=1}$ 演化为紧凑、物理合理的完整蛋白质骨架（图中已由卡通带状图渲染出 $\alpha$-螺旋与 $\beta$-折叠片）。
> - **下半部分（迭代推理闭环）**：在每个时间步，网络接收当前带噪中间坐标 $\mathbf{x}_t$ 以及可选的分层折叠类别标签 $\{C, A, T\}$，经由核心 **Protein Backbone Transformer** 预测瞬时流速度场 $\mathbf{v}_t^\theta$，通过常微分方程（ODE）或随机微分方程（SDE）积分逐步更新坐标。

### 3.2 训练目标：条件流匹配（Rectified Flow）、自条件化与辅助距离图损失

给定真实结构 $\mathbf{x}_1 \sim p_{\text{data}}$ 与独立标准高斯噪声 $\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I}_{3L})$，Proteína 采用最简洁的**线性条件插值路径（Rectified Flow / Linear Interpolant）**：

$$\mathbf{x}_t = t\mathbf{x}_1 + (1 - t)\boldsymbol{\epsilon}, \quad t \in [0, 1]$$

该线性路径对应的瞬时条件速度场为常数向量 $\mathbf{u}_t(\mathbf{x}_t \mid \mathbf{x}_1, \boldsymbol{\epsilon}) = \mathbf{x}_1 - \boldsymbol{\epsilon}$。与传统的“预测噪声 $\boldsymbol{\epsilon}$”或“预测干净坐标 $\mathbf{x}_1$”不同，Proteína 的神经网络直接参数化**速度场（Velocity Parameterization）** $\mathbf{v}_t^\theta(\mathbf{x}_t, t, \hat{\mathbf{x}}(\mathbf{x}_t), \tilde{c})$。

为了在训练与推理期显式利用上一步的结构猜测，模型引入了 **自条件化（Self-Conditioning）**：在训练时以 $p = 0.5$ 的概率，先无梯度地做一次前向传播预测干净坐标估计值：

$$\hat{\mathbf{x}}(\mathbf{x}_t) = \mathbf{x}_t + (1 - t)\,\mathbf{v}_t^\theta(\mathbf{x}_t, t, \emptyset, \tilde{c})$$

再将 $\hat{\mathbf{x}}(\mathbf{x}_t)$ 作为额外输入喂给第二次前向传播（另 $50\%$ 概率置零 $\emptyset$）。此外，当模型启用了可选的三角层配对更新（Pair Track Updates）时，会在 $t \ge 0.3$ 的中后期时间步叠加一个 **64 分箱成对距离图（Distogram）交叉熵辅助损失**。综合训练目标（原文 Eq. 1）如下：

$$\mathcal{L}(\theta) = \mathbb{E}_{t \sim p(t),\, \mathbf{x} \sim p_{\text{data}},\, \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0},\mathbf{I})} \left[ \frac{1}{L}\left\| \mathbf{v}_t^\theta\!\left(\mathbf{x}_t, t, \hat{\mathbf{x}}(\mathbf{x}_t), \{C, A, T\}\right) - (\mathbf{x} - \boldsymbol{\epsilon}) \right\|_2^2 - \frac{\mathbf{1}(t \ge 0.3)}{L^2} \sum_{i,j=1}^L \sum_{b=1}^{64} D_{b,ij}(\mathbf{x}) \log p_{b,ij}^\theta(\cdot) \right]$$

其中 $D_{b,ij}(\mathbf{x})$ 是真实骨架第 $i, j$ 个残基间 $C_\alpha$ 距离落入第 $b$ 个距离分箱（共 64 个分箱）的 one-hot 标签，$p_{b,ij}^\theta$ 是由配对表征线性投影并经 Softmax 得到的预测分布。

> [!note] 工程细节：为什么要对损失除以 $L$ 和 $L^2$？
> 因为不同蛋白质的链长 $L$ 跨度极大（32 aa 到 768 aa），按残基数 $L$ 归一化速度场 MSE、按残基对数 $L^2$ 归一化距离图交叉熵，能确保短蛋白与长蛋白在混合批次训练中贡献均衡的梯度幅值。

### 3.3 关键创新：非对称 Beta 混合时间采样 $p(t)$

在图像扩散大模型（如 Stable Diffusion 3）中，通常采用以 $t=0.5$ 为中心对称的 **Logit-Normal(0, 1)** 采样分布；而在经典流匹配中则采用均匀分布 $\mathcal{U}(0,1)$。但 Geffner 等人敏锐地发现了蛋白质结构生成的独特物理特性：
- 当 $t$ 接近 $0$ 时，点云几乎是纯高斯噪声，细微的局部几何几乎不可辨识，过度采样 $t \to 0$ 浪费算力；
- 当 $t$ 接近 $1$ 时，骨架的**精细局部键长（$C_\alpha\text{–}C_\alpha \approx 3.8\text{ \AA}$）、键角、手性（Chirality）与氢键配对几何**最终定型——哪怕 $0.3\text{ \AA}$ 的残余误差都足以导致 ProteinMPNN 逆向折叠失败（scRMSD 飙升）。

因此，Proteína 设计了**右偏非对称混合时间采样分布**（Sec. 3.2 & App. K）：

$$p(t) = 0.02\,\mathcal{U}(0, 1) + 0.98\,\mathrm{Beta}(1.9, 1.0)$$

- **物理直觉**：$98\%$ 的权重由单调递增的 $\mathrm{Beta}(1.9, 1.0)$（密度函数正比于 $t^{0.9}$）主导，把绝大部分训练算力倾斜到中后期精修阶段（$t \in [0.5, 1.0]$）；同时保留 $2\%$ 的均匀分布 $\mathcal{U}(0, 1)$ 托底，防止模型在 $t \to 0$ 的起点完全缺乏监督而导致采样初期轨迹失控。

![附录图20与21：时间采样分布对比与帕累托消融](../attachments/Zotero/geffner2025Proteina/fig20_21_t_sampling_ablation.webp)

> [!info] 逐图解剖：Appendix Figures 20 & 21（时间采样分布消融实证）
> - **Figure 20（上）**：对比了三种时间采样密度：均匀分布 $\mathcal{U}(0,1)$（橙色，水平线）、SD3 使用的 $\text{Logit-normal}(0,1)$（绿色，钟形对称，峰值在 $t=0.5$）以及 Proteína 的混合分布 $0.02\,\mathcal{U} + 0.98\,\mathrm{Beta}(1.9,1)$（蓝色，在 $t=1$ 处达到最高密度 $\approx 1.9$）。
> - **Figure 21（下左 & 下右）**：在小模型上扫描推理噪声尺度 $\gamma \in [0.25, 0.55]$ 绘制的 **Designability vs. Diversity 帕累托前沿**。注意左侧指标为 Cluster Diversity（越高越好），右侧为成对 TM-score（越低代表结构越多样）。**红色曲线（Proteína 混合分布）在左右两图均严格包络并支配所有其他方案**（$\mathrm{Beta}(1.6,1)$、$\mathrm{Beta}(1.9,1)$、$\mathrm{Beta}(3,1)$、$\text{Logit-normal}(0,1)$、$\text{Mode}(1.29)$）。值得注意的是，原文在附录 L.1 中特别报告：**使用纯均匀分布 $\mathcal{U}(0,1)$ 训练甚至会直接导致训练发散并出现 NaN**，凸显了混合 Beta 采样的决定性作用。

### 3.4 推理期动力学：得分-速度转换、噪声缩放 $\gamma$ 与 $t > 0.99$ 纯 ODE 截断

在采样推理阶段，流匹配天然对应确定性的**概率流常微分方程（Probability Flow ODE）**：

$$\mathrm{d}\mathbf{x}_t = \mathbf{v}_t^\theta(\mathbf{x}_t, \tilde{c})\,\mathrm{d}t$$

然而，严格按 ODE 积分虽然能忠实还原训练集的完整分布（包括那些真实存在但难以被 ESMFold 单链复现的柔性/无序蛋白），其无条件可设计性却只有 $19.6\% \sim 35.4\%$（Table 3）。为此，Proteína 利用高斯线性插值路径下**得分函数（Score Function）与速度场的精确解析等价关系**（原文 Eq. 2 / Eq. 16）：

$$\mathbf{s}_t^\theta(\mathbf{x}_t, \tilde{c}) = \nabla_{\mathbf{x}_t} \log p_t(\mathbf{x}_t \mid \tilde{c}) = \frac{t\,\mathbf{v}_t^\theta(\mathbf{x}_t, \tilde{c}) - \mathbf{x}_t}{1 - t}$$

由此构造出与 ODE 具有相同边缘分布（当 $\gamma = 1$ 时）的**生成随机微分方程（Generative SDE）**（原文 Eq. 3 / Eq. 20）：

$$\mathrm{d}\mathbf{x}_t = \mathbf{v}_t^\theta(\mathbf{x}_t, \tilde{c})\,\mathrm{d}t + g(t)\,\mathbf{s}_t^\theta(\mathbf{x}_t, \tilde{c})\,\mathrm{d}t + \sqrt{2\,g(t)\,\gamma}\,\mathrm{d}\mathcal{W}_t$$

其中包含三项决定帕累托前沿的精密工程调度（App. I.4 & L.2）：
1. **噪声缩放旋钮 $\gamma \in (0, 1]$**：当 $\gamma = 1$ 时严格采样完整数据分布；当 $\gamma < 1$（常用 $\gamma \in [0.30, 0.50]$）时，注入的布朗运动随机噪声减弱，而确定性得分拉回项 $g(t)\mathbf{s}_t^\theta \mathrm{d}t$ 保持全额强度，等效于在能量势阱中“降温退火”，将样本推向高概率密度、几何规整的“高可设计性”盆地。
2. **对数加密时间网格（Log-spaced Time Schedule）**：默认采用 $N = 400$ 步 Euler–Maruyama 积分，时间离散节点并非均匀分布，而是由 `1.0 - torch.logspace(-2, 0, nsteps+1).flip(0)` 归一化至 $[0, 1]$，即在 $t \to 1$ 附近步长极其细密，精确雕刻局部骨架键角。
3. **随机性调度 $g(t)$ 与末段 ODE 截断（Late ODE Cutoff）**：

$$g(t) = \begin{cases} \dfrac{1}{t + 0.01}, & t \in [0, 0.99] \\[6pt] 0, & t \in (0.99, 1.0] \end{cases}$$

当 $t > 0.99$ 时强制令 $g(t) = 0$，将最后 $1\%$ 的时间区间切换为纯确定性 ODE。**物理原因极其直观**：从得分公式 $\mathbf{s}_t^\theta = (t\mathbf{v}_t^\theta - \mathbf{x}_t)/(1-t)$ 可见，当 $t \to 1$ 时分母 $(1-t) \to 0$ 会引发数值发散，同时任何末期随机噪声都会瞬间破坏 $3.8\text{ \AA}$ 的 $C_\alpha$ 间距。附录 L.2 消融证明，该 $g(t) = 1/(t+0.01)$ + 末段 ODE 截断方案全面优于 $g_{\tan}(t)$ 与 $g_{1-t}(t)$。

![概念图2：流匹配直线路径、非对称时间采样与推理期帕累托控制](../attachments/Zotero/geffner2025Proteina/concept2_flow_matching_pareto.webp)

> [!tip] 原理插图导读：如何用一把 $\gamma$ 旋钮打破 Designability–Diversity 帕累托前沿？
> 上图将 Proteína 的数学动力学拆解为三个协同模块：
> 1. **左侧（直线 vs. 曲线轨迹）**：传统 VP-SDE 扩散模型在噪声与数据间走高曲率弧线，需要大量采样步或复杂二阶求解器；Proteína 的 Rectified Flow 在 $C_\alpha$ 欧氏空间拉直传输路径 $\mathbf{x}_t = t\mathbf{x}_1 + (1-t)\boldsymbol{\epsilon}$，让速度场预测变得平滑稳定。
> 2. **中间（非对称 Beta 混合采样）**：$0.02\,\mathcal{U} + 0.98\,\mathrm{Beta}(1.9,1)$ 把训练重心押注在 $t \to 1$ 的高精度几何精修区，赋予网络极强的局部骨架纠错能力。
> 3. **右侧（推理 SDE 缩放与末段 ODE 截断）**：通过调节 $\gamma$（如从 $0.5 \to 0.45 \to 0.35$），用户可以在一条显著向外扩张的帕累托前沿上自由滑动——既能以 $\gamma=0.35$ 冲击 **98.2%–99.0%** 的极致可设计率，也能以 $\gamma=0.5$ 获取高达 **0.71（323 个结构簇）** 的超高多样性；并在 $t > 0.99$ 彻底关闭噪声，锁死完美局部键长。

### 3.5 统一条件引导框架：CFG 与 Autoguidance

为了支持分层折叠类别 $\tilde{c} \in \{C, A, T\}$ 的精准控制，以及在不牺牲完整分布采样（ODE）的前提下提升质量，Proteína 将**无分类器引导（Classifier-Free Guidance, CFG）**与 Karras et al. (2024) 提出的 **Autoguidance** 统一为单一公式（原文 Eq. 4 / Eq. 26）：

$$\mathbf{v}_t^{\theta, \text{guided}}(\mathbf{x}_t, \tilde{c}) = \omega\,\mathbf{v}_t^\theta(\mathbf{x}_t, \tilde{c}) + (1 - \omega)\Big[(1 - \alpha)\,\mathbf{v}_t^\theta(\mathbf{x}_t, \emptyset) + \alpha\,\mathbf{v}_t^{\theta, \text{bad}}(\mathbf{x}_t, \tilde{c})\Big]$$

- 当 $\alpha = 0, \omega > 1$ 时，退化为标准 **CFG**：沿着“条件速度场减去无条件速度场”的方向外推，强化目标折叠拓扑的特征（同时会轻微压缩类别内多样性）。
- 当 $\alpha = 1, \omega > 1$ 时，变为 **Autoguidance**：用同一个架构在**训练极早期（仅训练 10K 步）的欠拟合检查点**作为“劣质参考模型” $\mathbf{v}_t^{\theta, \text{bad}}$。由于劣质模型保留了大尺度分布轮廓但犯下更多局部几何错误，将主模型沿“好模型减去劣质模型”的方向外推，可以在**不缩小全局分布覆盖（甚至完全无条件生成 $\tilde{c}=\emptyset$）**的情况下，专门消除几何畸变——在 $\mathcal{M}_{21\mathrm{M}}$ 全分布 ODE 模式下，Autoguidance（$\omega=2.0$）将条件生成可设计性从 $\sim 53\%$ 一举推高至 **$\sim 70\%$**，无条件生成从 $\sim 34\%$ 推高至 **$\sim 50\%$**（Fig. 7）。

---

## 4. 模型架构解剖：可扩展非等变 Transformer 与超参数全表

### 4.1 架构设计哲学与数据流总览

Proteína 摒弃了复杂的等变张量积与局部坐标系变换，将网络清晰地解耦为三个表征构造器与一个标准 Transformer 主干堆叠。

```mermaid
flowchart LR
    A["噪声坐标 xt & 自条件 x_hat & 序列索引"] --> B["Sequence Representation (L+10) x D_s"]
    C["时间步 t & 分层标签 C, A, T"] --> D["Sequence Conditioning (L+10) x D_c"]
    E["成对距离分箱 (xt, x_hat) & 序列间隔 & t"] --> F["Pair Representation (L+10) x (L+10) x D_p"]
    B --> G["L_layer 层 Adaptive Biased MHA + SwiGLU Transition"]
    D --> G
    F --> G
    G --> H{"是否启用可选 Triangle Pair Update?"}
    H -- "是 (M_FS / M_21M)" --> I["Outer Sum + Outgoing/Incoming Triangle + Distogram Loss"]
    I --> G
    H -- "否 (M_FS^no-tri / M_long)" --> J["跳过 Pair Update (O(L^2) 高效扩展至 800 aa)"]
    G --> K["Linear 投影输出速度场 v_t (L x 3)"]
```

![正文图5：Proteína Transformer 完整架构](../attachments/Zotero/geffner2025Proteina/fig5_transformer_architecture.webp)

> [!info] 逐图解剖：Figure 5（Proteína 神经网络架构全貌）
> - **Panel (a) Sequence Representation 构造**：将带噪坐标 $\mathbf{x}_t$ 经独立线性层投影（并保留直接残差旁路，**论文强调该坐标残差连接对训练稳定性至关重要**），与自条件预测 $\hat{\mathbf{x}}(\mathbf{x}_t)$ 的线性投影和残基序列索引（Seq. Idx.）的正弦位置编码拼接后再线性变换并与 $\mathbf{x}_t$ 特征相加。最后在序列末端拼接 **10 个可学习的 Register Tokens**（灵感来自 Darcet et al., 2024，作为全局“草稿纸”吸收全局几何聚合信息，不输出坐标）。
> - **Panel (b) Sequence Conditioning 构造**：将时间步 $t$ 的正弦编码（256 维）与分层 CATH 标签 $\{C_{\mathbf{x}}, A_{\mathbf{x}}, T_{\mathbf{x}}\}$ 的独立嵌入向量（各 256 维，缺失或被丢弃时映射至可学习掩码向量）拼接，经 MLP 映射为 512 维序列条件向量，并对 10 个 Register 位置做零填充（Zero Pad）。
> - **Panel (c) Pair Representation 构造**：提取三种成对几何与序列特征——(1) $\mathbf{x}_t$ 的 $C_\alpha$ 成对欧氏距离（$1\text{–}30\text{ \AA}$ 划分为 **64 个等宽分箱**）；(2) 自条件 $\hat{\mathbf{x}}(\mathbf{x}_t)$ 的成对距离（$1\text{–}30\text{ \AA}$ 划分为 **128 个等宽分箱**）；(3) 残基序列间隔 $i - j$（截断在 $[-63, 63]$ 共 **127 个分箱**）。三者拼接后经时间 $t$ 调制的 Adaptive LN 融合为 512 维 Pair 表征，并对 Register 对应行列补零。
> - **Panel (d) Neural Network Processing Stack**：将三路表征送入 $N_{\text{layer}}$（15 或 18）层顺序堆叠的 Transformer Block。每层必含 **Adaptive Biased Multi-Head Attention + Adaptive Transition**；仅在启用 Pair Track 的模型（$\mathcal{M}_{\text{FS}}, \mathcal{M}_{21\mathrm{M}}$）中，于部分层后插入可选的 **Triangle Layer Pair Update**（共 4 或 5 层）。最终输出头经简单线性层预测速度场 $\mathbf{v}_t^\theta \in \mathbb{R}^{L \times 3}$（丢弃 10 个 Register 位置），可选输出 64 分箱距离图。
> - **Panel (e) Adaptive Biased MHA & Adaptive Transition 细节**：
>   - **QK-LayerNorm 前置**：在多头拆分（Split）**之前**即对 Query 和 Key 投影施加 LayerNorm（`Linear + LN -> Split`），彻底杜绝深层大模型中注意力 logits 爆炸问题。
>   - **Pair Bias 注入**：将 Pair 表征经 `LN + Linear` 映射为各注意力头的标量偏置矩阵 $B_{ij}^{(h)}$，直接加到缩放点积 $\frac{QK^\top}{\sqrt{d_K}}$ 之后、Softmax 之前，使非等变注意力能感知精确的 3D 残基间相对距离。
>   - **SwiGLU + Adaptive Scale**：前馈层采用 SwiGLU 门控激活，并在注意力与前馈两处残差支路末端均施加由 Sequence Cond. 控制的 **Adaptive Scale**。
>   - **反直觉消融（App. L.3）**：作者专门测试了旋转位置编码（RoPE），发现 **加入 RoPE 反而使流匹配验证损失略微升高**，原因是成对序列间隔（Pairwise Sequence Separation）与绝对正弦编码已经提供了充分的相对序列序信息，因此最终架构**不使用 RoPE**。

![附录图24：Pair Update、Adaptive LN 与 Adaptive Scale 内部电路](../attachments/Zotero/geffner2025Proteina/fig24_additional_modules.webp)

> [!info] 逐图解剖：Appendix Figure 24（核心辅助子模块内部结构）
> - **Panel (a) Pair Update**：将 Sequence 表征经 LN 与两路线性投影做 **Outer Sum（外和）** 注入 Pair 表征，随后依次经过 AlphaFold2 风格的 **Outgoing Multiplicative Triangle Layer**、**Incoming Multiplicative Triangle Layer** 与 `LN -> Linear -> ReLU -> Linear` 残差前馈块。正因为三角乘法复杂度为 $\mathcal{O}(L^3)$，去除它（$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$）是实现 800 aa 超长链与 1,599 超大 Batch 推理的决定性举措。
> - **Panel (b) Adaptive LayerNorm (AdaLN)**：输入先经过**无平移无缩放（no shift or scale）**的标准 LayerNorm；条件向量经 `LN -> LN + Sigmoid` 生成门控乘性缩放因子，并经 `LN -> Linear` 生成加性偏置项，实现时间步与折叠类别的细粒度特征调制。
> - **Panel (c) Adaptive Scale**：极简的条件门控缩放模块，直接用 `LN + Sigmoid(cond)` 与输入做逐元素乘积（$\odot$），稳定深层残差支路的梯度流。

### 4.2 实证解密：非等变网络真的学会了旋转等变性吗？（Appendix E）

许多结构生物学研究者最关心的问题是：放弃架构级 $\mathrm{SE}(3)$ 等变后，把输入蛋白随机旋转一个角度 $R \in \mathrm{SO}(3)$，模型输出的速度场会乱掉吗？附录 E 定义了三个极其严谨的定量误差指标（原文 Eqs. 5–7），其中 $\hat{\mathbf{x}}(\mathbf{x}_t) = \mathbf{x}_t + (1-t)\mathbf{v}_t^\theta(\mathbf{x}_t, \emptyset)$ 为干净结构预测：
1. **严格旋转等变误差** $\mathcal{E}^r(t) = \mathbb{E}\big[\mathrm{RMSD}(\hat{\mathbf{x}}(\mathbf{x}_t),\, R\,\hat{\mathbf{x}}(R^\top \mathbf{x}_t))\big]$：完美等变模型恒为 $0$。
2. **最优对齐后形状误差** $\mathcal{E}^u(t) = \mathbb{E}\big[\mathrm{RMSD}(\hat{\mathbf{x}}(\mathbf{x}_t),\, U\,\hat{\mathbf{x}}(R^\top \mathbf{x}_t))\big]$（$U \in \mathrm{SO}(3)$ 为 Kabsch 最优对齐旋转矩阵）：满足 $\mathcal{E}^u(t) \le \mathcal{E}^r(t)$；若两者接近，说明不仅形状一致，连旋转朝向也精确同步。
3. **未旋转直接差异（不变性对照）** $\mathcal{E}(t) = \mathbb{E}\big[\mathrm{RMSD}(\hat{\mathbf{x}}(\mathbf{x}_t),\, \hat{\mathbf{x}}(R^\top \mathbf{x}_t))\big]$：旋转不变模型为 $0$，等变模型则必然很大。

![附录图16：非等变模型的近似旋转等变性定量验证](../attachments/Zotero/geffner2025Proteina/fig16_equivariance_analysis.webp)

> [!info] 逐图解剖：Appendix Figure 16（$\mathcal{M}_{\text{FS}}$ 近似等变性实证）
> - 蓝色曲线 $\mathcal{E}(t)$ 从 $t \approx 0.05$ 时的 $\sim 2\text{ \AA}$ 一路上升至 $t \approx 0.95$ 时的 $\sim 4.8\text{ \AA}$，证实模型确实随输入旋转而同步旋转输出，而非坍缩到单一固定朝向。
> - 橙色曲线 $\mathcal{E}^r(t)$ 与绿色曲线 $\mathcal{E}^u(t)$ 几乎重合，且在全时间域 $t \in (0, 1)$ 上**始终被压制在 $0.5\text{ \AA}$ 以下**（末期甚至趋近 $0.1\text{ \AA}$），远低于蛋白质设计中 $2.0\text{ \AA}$ 的可设计性判定阈值！这以铁一般的定量证据宣告：**仅靠随机 $\mathrm{SO}(3)$ 旋转数据增强，大规模非等变 Transformer 就足以习得工程上完全够用的近似旋转等变性**。

### 4.3 模型参数 Scaling 定律与全系列超参数表

![附录图14：不同参数规模 Proteína 模型的流匹配损失 Scaling 曲线](../attachments/Zotero/geffner2025Proteina/fig14_scaling_loss.webp)

> [!info] 逐图解剖：Appendix Figure 14（参数规模扩展规律）
> - **左图（固定 500K 训练步对比）**：在相同 Batch Size = 5 条件下，随着模型参数从 **59M（蓝）$\to$ 94M（橙）$\to$ 191M（绿）$\to$ 383M（红）** 逐级扩大，流匹配训练损失呈现单调、持续且无饱和迹象的下降。
> - **右图（达到同等损失所需步数）**：以灰色虚线（$\text{loss} \approx 0.348$）为基准，383M 大模型仅需约 **440K 步**即可抵达，而 191M、94M、59M 分别需要约 **620K、810K、960K 步**——大模型不仅最终性能更强，样本效率也成倍提升。

下表完整汇总了原文附录 O（Table 16）中五大 Proteína 变体的架构与训练超参数（所有模型均采用 Adam 优化器，$\beta_1 = 0.9, \beta_2 = 0.999$，配合随机旋转数据增强；精确学习率调度与预热步数**原文未报告**）：

| 超参数项 | $\mathcal{M}_{\text{FS}}$（预训练） | $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$（预训练） | $\mathcal{M}_{21\mathrm{M}}$（预训练） | $\mathcal{M}_{\text{LoRA}}$（PDB 微调） | $\mathcal{M}_{\text{long}}$（长链微调） |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **权重初始化** | 随机初始化 | 随机初始化 | 随机初始化 | $\mathcal{M}_{\text{FS}}$ | $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ (360K) |
| **序列特征维度（Seq. Repr. Dim）** | 768 | 768 | **1024** | 768 | 768 |
| **Register Tokens 数量** | 10 | 10 | 10 | 10 | 10 |
| **条件维度 / $t$ 编码 / 索引编码 / Fold 嵌入** | 512 / 256 / 128 / 256 | 512 / 256 / 128 / 256 | 512 / 256 / 128 / 256 | 512 / 256 / 128 / 256 | 512 / 256 / 128 / 256 |
| **Pair 维度 / 序列间隔 / $\mathbf{x}_t$ 分箱 / $\hat{\mathbf{x}}$ 分箱** | 512 / 128 / 64 / 128 | 512 / 128 / 64 / 128 | 512 / 128 / 64 / 128 | 512 / 128 / 64 / 128 | 512 / 128 / 64 / 128 |
| **距离分箱范围（$\text{\AA}$）** | $[1, 30]$ | $[1, 30]$ | $[1, 30]$ | $[1, 30]$ | $[1, 30]$ |
| **注意力头数 / Transformer 层数** | 12 / 15 | 12 / 15 | **16 / 18** | 12 / 15 | 12 / 15 |
| **Triangle Pair Update 层数** | 5 | **0（无）** | 4 | 5 | **0（无）** |
| **可训练参数量（标称 / Table 8 精确）** | 200M（精确 208M） | 200M（精确 191M） | **400M**（精确 397M） | **7M**（$r=16, \alpha=32$） | 200M（精确 191M） |
| **训练步数** | 200K | 360K（Tab.1 用 80K） | 180K | 11K | 220K（$\le 512$）+ 80K（$\le 768$） |
| **GPU 数量 × 单卡 Batch × 梯度累积** | $128 \times 4 \times 1$ | $96 \times 10 \times 1$ | $128 \times 4 \times 1$ | $32 \times 6 \times 2$ | $128 \times (2\times 1 \,/\, 1\times 2)$ |

> [!warning] 注意隐藏细节：$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 的检查点选择与自条件化策略（App. O.2）
> - 尽管 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 总计训练了 360K 步（用于初始化 $\mathcal{M}_{\text{long}}$），但作者在 Table 1 中报告的是 **80K 步早期检查点**，因为该检查点在 Designability–Diversity 权衡上表现更佳。
> - 推理期是否开启自条件化（Self-Conditioning）也经过精细消融：无条件采样 $\mathcal{M}_{\text{FS}}$ 与 $\mathcal{M}_{21\mathrm{M}}(\gamma=0.6)$ 时**关闭**自条件化以换取更优的多样性–新颖性平衡；而 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$、$\mathcal{M}_{21\mathrm{M}}(\gamma=0.3)$、$\mathcal{M}_{\text{LoRA}}$、全分布 ODE 以及全部条件生成均**开启**自条件化以最大化可设计性与重分类准确率。

---

## 5. 超大规模合成数据构建、分层 CATH 控制与分布级评估新体系

### 5.1 从 2.14 亿 AFDB 提纯 2,100 万结构库（$\mathcal{D}_{21\mathrm{M}}$）

为了喂饱 400M 参数大模型，Proteína 构建了三级数据集体系（Sec. 3.1 & App. M）：
1. **$\mathcal{D}_{\text{FS}}$（588,318 结构）**：源自 Foldseek 聚类后的 AFDB 代表结构（链长 32–256 aa，平均 pLDDT $\ge 80$），**不做二级结构或回转半径过滤**，训练时均匀采样（无聚类加权），**99.9%** 拥有 TED 的 CATH 折叠标注。该数据集保留了极高结构多样性；另在长链微调 $\mathcal{M}_{\text{long}}$ 时扩展至最高 768 aa。
2. **$\mathcal{D}_{21\mathrm{M}}$（20,874,485 结构，35× $\mathcal{D}_{\text{FS}}$）**：利用 **FoldComp**（高压缩率 13 bytes/残基）快速扫描全量 ~2.14 亿 AFDB 结构，施以五道严格过滤门槛：
   - 链长上限 $\le 256$ aa；
   - 平均 $\text{pLDDT} \ge 85$，且 $\text{pLDDT}$ 标准差 $\le 15$（剔除含大段低置信度无序区的蛋白）；
   - 无规卷曲（Coil）比例 $\le 50\%$；
   - 回转半径 $R_g \le 3.0\text{ nm}$（剔除松散伸展的非球状链）。
   过滤后保留 **20,874,485** 个高质量单链，再通过 **MMseqs2 按 50% 序列一致性聚类为 2,094,880 个聚类**。训练时执行**簇级均匀采样**（先均匀抽聚类，再从聚类中随机抽 1 个结构），防止高频家族淹没稀有折叠。其中 **69.7%** 带有 CATH 标注。
3. **PDB 天然精选集（用于 LoRA 与分布评估基准）**：原始 PDB 含 225,399 个结构；筛选 50–256 aa 单链（分辨率 $< 5\text{ \AA}$、无非标准残基、coil $\le 50\%$、$R_g \le 3.0\text{ nm}$）得 114,076 条链，其中通过可设计性验证（scRMSD $< 2\text{ \AA}$）的 **90,423 条链**（79.26%）专用于 **PDB-LoRA 微调**；另按 50% 序列一致性去冗余出 **15,357 个样本**作为 FPSD/fJSD 的 PDB 参考分布。

![正文图3：数据集规模对比与 CATH 分层标签旭日图](../attachments/Zotero/geffner2025Proteina/fig3_dataset_statistics.webp)

> [!info] 逐图解剖：Figure 3（数据集规模与 CATH 层次结构）
> - **Panel (a)**：对数纵轴柱状图直观呈现数量级跃升——天然 PDB（225,399）$\to$ Foldseek 代表集 $\mathcal{D}_{\text{FS}}$（588,318）$\to$ 过滤后 AFDB 巨型库 $\mathcal{D}_{21\mathrm{M}}$（20,874,485，2,094,880 聚类，69.7% 标注）。
> - **Panel (b) 旭日图（Sunburst Plot）**：由内向外依次展示 $\mathcal{D}_{21\mathrm{M}}$ 的 **C-level（3 大类：Mainly $\alpha$ 蓝、Mainly $\beta$ 橙、Mixed $\alpha/\beta$ 绿）$\to$ A-level（39–43 个架构类）$\to$ T-level（1,226–1,336 个拓扑类）**。可见 Mixed $\alpha/\beta$ 占据最大扇区，而 Mainly $\beta$ 占比最小——这也解释了为何无条件生成模型天然容易偏向 $\alpha$-螺旋，从而凸显了分层 CATH 条件引导的必要性。

### 5.2 分层 CATH 标签丢弃（Hierarchical Label Dropout）与推理长度桶匹配

CATH 分类体系包含 Class（C）、Architecture（A）、Topology（T）和 Homologous superfamily（H）四层。Proteína 丢弃过细的进化同源层 H，仅保留结构几何相关的 **C、A、T 三层**（单结构域蛋白直接取对应编码，多结构域蛋白合并为集合，训练时多域标签以多热嵌入求和或随机采样方式编码），并在训练期实施**分层标签丢弃策略**（Sec. 3.2）：
- $50\%$ 概率：完全丢弃 $\{\emptyset, \emptyset, \emptyset\}$（训练无条件生成能力，同时支撑 CFG）；
- $10\%$ 概率：仅保留粗粒度 $\{C, \emptyset, \emptyset\}$（支持全 $\alpha$ / 全 $\beta$ / $\alpha/\beta$ 二级结构宏观调控）；
- $15\%$ 概率：保留中粒度 $\{C, A, \emptyset\}$（如指定 $\beta$-桶架构 `C.A: 2.40`）；
- $25\%$ 概率：保留全粒度 $\{C, A, T\}$（如精确指定 TIM 桶 `3.20.20` 或 Rossmann 折叠 `3.40.50`）。

> [!note] 推理细节：避免“物理不可能的长度-折叠组合”（App. O.4）
> 在基准测试条件生成时，不能把 50 aa 的长度硬塞给 250 aa 的 TIM 桶编码。作者将链长 $50\text{–}1000$ 按步长 25 划分为长度桶（Length Buckets），从 $\mathcal{D}_{\text{FS}}$ 与 $\mathcal{D}_{21\mathrm{M}}$ 统计每个长度桶的经验 CATH 分布，推理时按目标链长从对应桶中抽取合法的 CATH 编码。

![概念图3：2,100万AFDB数据Scaling与分层CATH控制实现800aa超长链生成](../attachments/Zotero/geffner2025Proteina/concept3_afdb21m_cath_longchain.webp)

> [!tip] 原理插图导读：数据 Scaling、分层 CATH 控制与超长链突破的协同效应
> 上图串联了 Proteína 从海量数据提纯到极致可控生成的完整工程闭环：左侧展示 2.14 亿 AFDB 经 FoldComp + 五重质量门控 + MMseqs2 聚类压缩为 2,087 万高置信度库与 209 万均匀采样簇；中间展示 C-A-T 三级分层标签通过分层 Dropout 嵌入网络，并在推理期借由 CFG（精确锁定稀有折叠如 $\beta$-桶）与 Autoguidance（用 10K 步早期检查点纠偏）实现高质量可控生成；右侧展示去除 $\mathcal{O}(L^3)$ 三角层后，模型成功突破 400 aa 内存与质量天花板，在 800 aa 尺度下仍能稳定输出紧凑、可设计的多结构域与重复单元蛋白。

### 5.3 填补评估空白：基于 GearNet 的三大分布级新指标（Sec. 3.5 & App. G）

传统三大指标存在明显盲区：**可设计性（Designability）**只测 scRMSD $< 2\text{ \AA}$ 的比例，鼓励模式坍缩；**新颖性（Novelty）**奖励远离训练集平均 TM-score 的样本，有时反而奖励脱离真实蛋白流形的“怪异结构”。为此，作者在 214,564 条 PDB 链上训练了一个 8 层 **$\mathrm{SE}(3)$ 不变 $C_\alpha$ 图神经网络分类器（GearNet）**（测试集 Micro 准确率：C 99.2% / A 98.1% / T 97.8%；Macro 准确率：C 95.6% / A 97.5% / T 94.0%），类比计算机视觉的 FID 与 Inception Score，提出三大分布级评估指标（在 5,000 个未过滤生成样本、长度 60–255 步长 5 上计算）：

1. **FPSD（Fréchet Protein Structure Distance，$\downarrow$ 越低越好）**：度量生成集与参考集（PDB 或 AFDB）在 GearNet 倒数第二层特征嵌入 $\phi(\mathbf{x})$ 空间中的 2-Wasserstein 高斯距离：

$$\mathrm{FPSD}(\{\mathbf{x}\}_{\text{gen}}, \{\mathbf{x}\}_{\text{ref}}) := \|\boldsymbol{\mu}_{\text{gen}} - \boldsymbol{\mu}_{\text{ref}}\|_2^2 + \mathrm{tr}\!\left(\boldsymbol{\Sigma}_{\text{gen}} + \boldsymbol{\Sigma}_{\text{ref}} - 2(\boldsymbol{\Sigma}_{\text{gen}}\boldsymbol{\Sigma}_{\text{ref}})^{1/2}\right)$$

2. **fJSD（Fold Jensen–Shannon Distance，$\downarrow$ 越低越好）**：度量生成样本平均预测折叠分布与参考集折叠分布的 $10\times$ JSD 散度：

$$\mathrm{fJSD}(\{\mathbf{x}\}_{\text{gen}}, \{\mathbf{x}\}_{\text{ref}}) := 10 \cdot \mathrm{JSD}\!\left(\mathbb{E}_{\mathbf{x}\sim\{\mathbf{x}\}_{\text{gen}}}[p_\phi(\cdot \mid \mathbf{x})] \;\Big\|\; \mathbb{E}_{\mathbf{x}\sim\{\mathbf{x}\}_{\text{ref}}}[p_\phi(\cdot \mid \mathbf{x})]\right)$$

3. **fS（Fold Score，$\uparrow$ 越高越好）**：类比 Inception Score，同时奖励单样本类别清晰度（低条件熵）与全局折叠覆盖广度（高边缘熵），可分别在 C/A/T 三层计算：

$$\mathrm{fS}(\{\mathbf{x}\}_{\text{gen}}) := \exp\!\left(\mathbb{E}_{\mathbf{x}\sim\{\mathbf{x}\}_{\text{gen}}}\Big[D_{\mathrm{KL}}\!\big(p_\phi(\cdot \mid \mathbf{x}) \,\|\, \mathbb{E}_{\mathbf{x}'\sim\{\mathbf{x}\}_{\text{gen}}}[p_\phi(\cdot \mid \mathbf{x}')]\big)\Big]\right)$$

---

## 6. 核心实验结果与全景横向对比

### 6.1 无条件骨架生成（Table 1）：全面突破可设计性与多样性帕累托前沿

所有模型均在统一评估协议下生成 500 个骨架（长度 50、100、150、200、250 各 100 个），每个骨架用 ProteinMPNN 生成 8 条序列并用 ESMFold 折叠，取最小骨架 $\text{scRMSD} < 2\text{ \AA}$ 判定为可设计（Designable）。Table 1 展示了所有方法在各自**高可设计性低温/低噪声模式**下的完整横向数据：

| 模型（Model） | Des. (%) $\uparrow$ | Div. Cluster $\uparrow$ (簇数) | Div. TM $\downarrow$ | Nov. PDB $\downarrow$ | Nov. AFDB $\downarrow$ | FPSD PDB / AFDB $\downarrow$ | fS (C / A / T) $\uparrow$ | fJSD PDB / AFDB $\downarrow$ | 二级结构 $\alpha / \beta$ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| FrameDiff | 65.4 | 0.39 (126) | 0.40 | 0.73 | 0.75 | 194.2 / 258.1 | 2.46 / 5.78 / 23.35 | 1.04 / 1.42 | 64.9 / 11.2 |
| FoldFlow (base) | 96.6 | 0.20 (98) | 0.45 | 0.75 | 0.79 | 601.5 / 566.2 | 1.06 / 1.79 / 9.72 | 3.18 / 3.10 | 87.5 / 0.4 |
| FoldFlow (stoc.) | 97.0 | 0.25 (121) | 0.44 | 0.74 | 0.78 | 543.6 / 520.4 | 1.21 / 2.09 / 11.59 | 3.69 / 2.71 | 86.1 / 1.2 |
| FoldFlow (OT) | 97.2 | 0.37 (178) | 0.41 | 0.71 | 0.75 | 431.4 / 414.1 | 1.35 / 3.10 / 13.62 | 2.90 / 2.32 | 82.7 / 2.0 |
| FrameFlow | 88.6 | 0.53 (236) | 0.36 | 0.69 | 0.73 | 129.9 / 159.9 | 2.52 / 5.88 / 27.00 | 0.68 / 0.91 | 55.7 / 18.4 |
| ESM3 | 22.0 | 0.58 (64) | 0.42 | 0.85 | 0.87 | 933.9 / 855.4 | 3.19 / 6.71 / 17.73 | 1.53 / 0.98 | 64.5 / 8.5 |
| Chroma | 74.8 | 0.51 (190) | 0.38 | 0.69 | 0.74 | 189.0 / 184.1 | 2.34 / 4.95 / 18.15 | 1.00 / 1.08 | 69.0 / 12.5 |
| RFdiffusion | 94.4 | 0.46 (217) | 0.42 | 0.71 | 0.77 | 253.7 / 252.4 | 2.25 / 5.06 / 19.83 | 1.21 / 1.13 | 64.3 / 17.2 |
| Proteus | 94.2 | 0.22 (103) | 0.45 | 0.74 | 0.76 | 225.7 / 226.2 | 2.26 / 5.46 / 16.22 | 1.41 / 1.37 | 73.1 / 9.1 |
| Genie2 | 95.2 | 0.59 (281) | 0.38 | **0.63** | **0.69** | 350.0 / 313.8 | 1.55 / 3.66 / 11.65 | 2.21 / 1.70 | 72.7 / 4.8 |
| **$\mathcal{M}_{\text{FS}}, \gamma=0.35$** | **98.2** | 0.49 (239) | 0.37 | 0.71 | 0.77 | 411.2 / 392.1 | 1.93 / 5.16 / 16.79 | 1.96 / 1.53 | 71.6 / 5.8 |
| **$\mathcal{M}_{\text{FS}}, \gamma=0.45$** | 96.4 | **0.63 (305)** | 0.36 | 0.69 | 0.75 | 388.0 / 368.2 | 2.06 / 5.32 / 19.05 | 1.65 / 1.23 | 68.1 / 6.9 |
| **$\mathcal{M}_{\text{FS}}, \gamma=0.50$** | 91.4 | **0.71 (323)** | **0.35** | 0.69 | 0.75 | 380.1 / 359.8 | 2.10 / 5.18 / 19.07 | 1.55 / 1.13 | 67.0 / 7.2 |
| **$\mathcal{M}_{\text{FS}}^{\text{no-tri}}, \gamma=0.45$** | 93.8 | 0.62 (292) | 0.36 | 0.69 | 0.76 | 322.2 / 306.2 | 1.80 / 4.72 / 18.59 | 1.84 / 1.36 | 71.3 / 5.5 |
| **$\mathcal{M}_{21\mathrm{M}}, \gamma=0.30$** | **99.0** | 0.30 (150) | 0.39 | 0.81 | 0.84 | 280.7 / 319.9 | 2.05 / 5.90 / 19.65 | 1.66 / 1.81 | 62.2 / 9.9 |
| **$\mathcal{M}_{21\mathrm{M}}, \gamma=0.60$** | 84.6 | 0.59 (294) | **0.35** | 0.72 | 0.77 | 280.7 / 301.8 | 2.31 / 5.76 / 30.11 | 0.89 / 0.95 | 58.7 / 12.0 |
| **$\mathcal{M}_{\text{LoRA}}, \gamma=0.50$** | 96.6 | 0.43 (208) | 0.38 | 0.75 | 0.78 | 274.1 / 336.0 | 2.40 / 6.26 / 26.93 | 0.79 / 0.93 | 54.3 / **13.0** |

> [!tip] Table 1 四大核心洞察
> 1. **全面压制基线**：$\mathcal{M}_{\text{FS}}$ 在 $\gamma=0.45$ 时同时拿下 **96.4% 可设计性 + 0.63（305 簇）多样性 + 0.36 TM-score**，在可设计性与多样性两项核心指标上均超越包括 RFdiffusion（94.4% / 217 簇）和 Genie2（95.2% / 281 簇）在内的全部等变基线。
> 2. **无三角层依然 SOTA**：$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 完全抛弃昂贵的 Pair Track 更新，仍取得 **93.8% 可设计性与 0.62（292 簇）多样性**，多样性超越所有对比基线。
> 3. **2,100 万数据极致提纯**：$\mathcal{M}_{21\mathrm{M}}$ 在 $\gamma=0.30$ 达到惊人的 **99.0%** 可设计性（500 个样本中 495 个可设计），且 $\beta$-折叠比例（9.9%–12.0%）显著高于 $\mathcal{M}_{\text{FS}}$（5.8%–7.2%），不过因 $\mathcal{D}_{21\mathrm{M}}$ 的严格质量过滤牺牲了一定多样性与新颖性。
> 4. **PDB-LoRA 精准域对齐**：仅用 **7M 参数**在 90,423 条可设计 PDB 链上微调 11K 步，即让 $\mathcal{M}_{\text{LoRA}}$ 的 **FPSD(PDB) 从 388.0 骤降至 274.1，fJSD(PDB) 从 1.65 骤降至 0.79**，同时 **$\beta$-折叠比例翻倍至 13.0%**，且保持 **96.6%** 的超高可设计性。

![正文图2：Proteína 无条件生成样本展示](../attachments/Zotero/geffner2025Proteina/fig2_unconditional_samples.webp)

> [!info] 逐图解剖：Figure 2（$\mathcal{M}_{\text{FS}}$ 无条件生成样本）
> 展示 6 个长度 $< 250$ 残基的无条件可设计骨架样本，涵盖紧凑的 $\alpha/\beta$ 三明治、多螺旋束、开放 $\alpha/\beta$ 夹心以及类 TIM 桶对称环状结构，二级结构排布规整、疏水核心堆积致密。

### 6.2 分层折叠条件生成（Tables 2 & 4 & App. Table 11）与全分布 ODE / Autoguidance（Table 3 & Fig. 7）

**1. 折叠类别条件生成对比（Table 2，Chroma vs. $\mathcal{M}_{\text{FS}}^{\text{cond}}$，$\gamma=0.4$）**：

| 模型与 CFG 权重 | Des. (%) $\uparrow$ | Div. Cluster $\uparrow$ (簇数) | Div. TM $\downarrow$ | Nov. PDB / AFDB $\downarrow$ | FPSD PDB / AFDB $\downarrow$ | fS (C / A / T) $\uparrow$ | fJSD PDB / AFDB $\downarrow$ | $\alpha / \beta$ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Chroma (Cond.) | 57.0 | 0.65 (186) | 0.37 | **0.68 / 0.73** | 157.8 / 131.0 | 2.36 / 5.11 / 19.82 | 0.84 / 0.77 | 70.2 / 11.1 |
| $\mathcal{M}_{\text{FS}}^{\text{cond}}, \omega=1.0$ | **91.4** | 0.57 (262) | 0.34 | 0.77 / 0.81 | 121.1 / 127.6 | 2.50 / 6.93 / 31.31 | 0.58 / 0.52 | 57.1 / 13.7 |
| $\mathcal{M}_{\text{FS}}^{\text{cond}}, \omega=1.5$ | 89.2 | 0.57 (252) | **0.33** | 0.77 / 0.81 | 106.1 / 113.5 | 2.58 / 7.36 / 32.72 | 0.49 / 0.47 | 56.0 / 14.6 |
| $\mathcal{M}_{\text{FS}}^{\text{cond}}, \omega=2.0$ | 83.8 | 0.54 (225) | **0.33** | 0.78 / 0.82 | **103.0 / 108.3** | **2.62 / 7.55 / 33.74** | **0.45 / 0.43** | 54.5 / **15.7** |

更令人震撼的是附录 D.1（Table 11）的**重分类准确率（Re-classification Probability）**对比：给定目标 CATH 编码后，用 GearNet 检验生成结构是否真的属于指定折叠——在 $\omega=2.5$ 时，Proteína 在 C 层的 $\alpha / \beta / \alpha\beta$ 准确率高达 **0.993 / 0.979 / 0.997**，在常见 A 类达 **0.842**，常见 T 类达 **0.636**；而唯一支持类似条件的基线 Chroma 仅分别取得 C 层 0.888 / 0.486 / 0.644、常见 A 类 **0.240**、常见 T 类 **0.133**（在细粒度折叠上基本失效）。

**2. C 层二级结构定向引导（Table 4，有效解决 $\beta$-折叠稀缺痛点）**：

| 条件模式 | Des. (%) $\uparrow$ | Div. Cluster $\uparrow$ (簇数) | Div. TM $\downarrow$ | Nov. PDB / AFDB $\downarrow$ | $\alpha$ (%) | $\beta$ (%) | Coil (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Unconditional ($\gamma=0.45$) | 96.4 | 0.63 (305) | 0.36 | 0.69 / 0.75 | 68.1 | 6.9 | 25.0 |
| "Mainly $\alpha$" ($\omega=1, \gamma=0.4$) | 96.6 | 0.37 (179) | 0.42 | 0.77 / 0.82 | **82.5** | 0.6 | 16.9 |
| "Mainly $\beta$" ($\omega=1, \gamma=0.4$) | 90.0 | 0.48 (215) | 0.37 | 0.75 / 0.82 | 14.9 | **33.3** | 51.8 |
| "Mixed $\alpha/\beta$" ($\omega=1, \gamma=0.4$) | **97.8** | 0.56 (273) | 0.37 | 0.76 / 0.81 | 44.1 | 20.5 | 35.4 |

![正文图6：分层 CATH 折叠类别条件生成样本](../attachments/Zotero/geffner2025Proteina/fig6_fold_conditional_samples.webp)

> [!info] 逐图解剖：Figure 6（$\mathcal{M}_{\text{FS}}^{\text{cond}}$ 定向生成的经典与稀有折叠）
> 从左至右展示了 6 个经验证可设计且被 GearNet 准确重分类的定向生成样本：**TIM Barrel（`C.A.T: 3.20.20`）**、**Beta Barrel（`C.A: 2.40`）**、**Rossmann Fold（`3.40.50`）**、**Immunoglobulin Domain（`2.60.40`）**、**PDB 罕见但 AFDB 常见的折叠（`3.90.870`）**以及 **Mainly Beta（`C: 2`）**。这表明 Proteína 不仅精准掌握了经典拓扑，还真正利用了 AFDB 拓展出的暗物质折叠空间。

**3. 全分布 ODE 采样（Table 3）与 Autoguidance 突破（Fig. 7）**：

| 模型（全分布无降温采样） | Des. (%) $\uparrow$ | Div. Cluster $\uparrow$ (簇数) | Div. TM $\downarrow$ | Nov. PDB / AFDB $\downarrow$ | FPSD PDB / AFDB $\downarrow$ | fS (C / A / T) $\uparrow$ | fJSD PDB / AFDB $\downarrow$ | $\alpha / \beta$ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Genie2 (full temp.) | 19.0 | 0.81 (77) | 0.33 | **0.66 / 0.72** | 104.7 / 29.94 | 2.24 / 4.49 / 22.83 | 0.75 / 0.16 | 65.0 / 7.5 |
| $\mathcal{M}_{\text{FS}}$ (ODE) | 19.6 | **0.93** (91) | 0.32 | **0.66** / 0.74 | 85.39 / 21.41 | 2.51 / 5.65 / 27.35 | 0.59 / **0.09** | 48.2 / 13.2 |
| $\mathcal{M}_{21\mathrm{M}}$ (ODE) | 35.4 | 0.65 (115) | 0.34 | 0.74 / 0.79 | **50.14** / 44.89 | 2.51 / 6.46 / **39.65** | 0.32 / 0.23 | 55.7 / 11.8 |
| $\mathcal{M}_{\text{LoRA}}$ (ODE) | **44.2** | 0.58 (**129**) | 0.35 | 0.73 / 0.75 | 68.56 / 138.6 | 2.61 / **7.19** / 38.64 | **0.31** / 0.82 | 47.2 / 13.4 |
| $\mathcal{M}_{\text{FS}}^{\text{cond}}, \omega=1.0$ (ODE) | 24.2 | 0.74 (90) | **0.29** | 0.73 / 0.79 | 71.46 / **19.45** | **2.64** / 6.75 / 26.64 | 0.40 / 0.12 | 48.7 / **14.7** |

对比 Table 1 与 Table 3 可见：一旦切回全分布 ODE 采样，FPSD 与 fJSD 骤降一个量级（如 $\mathcal{M}_{\text{FS}}^{\text{cond}}$ 的 FPSD(AFDB) 降至 **19.45**、fJSD 降至 **0.12**），证明新指标敏锐捕捉到了“低温采样导致的分布偏移”。而在此基础上叠加 **Autoguidance**（以 $\mathcal{M}_{21\mathrm{M}}$ 的 10K 步早期检查点为劣质模型），则实现了鱼与熊掌兼得：

![正文图7：Autoguidance 在全分布 ODE 下大幅拉升可设计性](../attachments/Zotero/geffner2025Proteina/fig7_autoguidance_ode.webp)

> [!info] 逐图解剖：Figure 7（蛋白质生成中的首次 Autoguidance 实证）
> 横轴为 Autoguidance 引导权重 $\omega \in [1.0, 2.5]$，纵轴为全分布 ODE 采样下的可设计性。当 $\omega$ 从 $1.0$ 增至 $2.0$ 时，**无条件生成（绿线）从 ~34% 跃升至 ~50%**，**条件生成（蓝线）从 ~53% 一举跃升至 ~70.5%**（超过 $\omega=2.0$ 后因过外推略微回落）。这是蛋白质结构生成领域首次证明：不靠降低 SDE 噪声，仅靠“好模型减去欠拟合早期模型”即可大幅拉升全分布 ODE 质量。

### 6.3 超长链生成（300–800 残基）：无三角层架构的降维打击

将 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 在最长 768 aa 的扩展 $\mathcal{D}_{\text{FS}}$ 上进行两阶段微调（220K 步 256–512 aa + 80K 步至 768 aa），得到 $\mathcal{M}_{\text{long}}$（推理时 $\gamma=0.35$，400 步），在 300–800 aa 长度区间与 8 大基线展开正面交锋（Fig. 4 & Fig. 8）：

![正文图4：300 至 800 残基超长链 Proteína 生成样本](../attachments/Zotero/geffner2025Proteina/fig4_long_samples.webp)

![正文图8：300 至 800 残基长链生成性能基准对比](../attachments/Zotero/geffner2025Proteina/fig8_long_chain_benchmark.webp)

> [!info] 逐图解剖：Figure 4 与 Figure 8（超长链生成断层领先）
> - **Figure 4（视觉样本）**：(a)–(g) 链长依次为 **300, 400, 500, 600, 700, 800, 800 aa**，全部通过 ESMFold 自洽验证。尤其令人惊叹的是 (b) 400 aa 的 **Mainly $\beta$ 引导巨型 $\beta$-折叠架构**、(d) 600 aa 弧形马蹄铁状重复结构、(f) 800 aa 巨型多螺旋超结构以及 (g) 800 aa 复杂多结构域蛋白。
> - **Figure 8（定量曲线）**：
>   - **左图（Designability %）**：所有基线（RFdiffusion、FrameFlow、FoldFlow OT、Genie2、Chroma、FrameDiff、ESM-3）在 500 aa 时即跌破 35%，在 600–800 aa 基本归零（仅 Proteus 在 700 aa 勉强维持 ~47%、800 aa 跌至 ~17%）；而 **Proteína（粗蓝线）在 300/400/500/600/700/800 aa 分别保持约 93% / 85% / 82% / 81% / 68% / 54% 的惊人可设计率**！
>   - **右图（Diversity #Designable Clusters）**：虽然 Genie2 在 300 aa 处短暂领先（80 簇），但 400 aa 之后断崖式下跌并在 700–800 aa 归零；Proteína 在 **500 aa 达到 66 个独立可设计簇**，甚至在 **800 aa 仍保持 47 个独立可设计簇**，彻底打破了长蛋白生成的尺寸魔咒。

---

## 7. 下游任务与工程吞吐：Motif-Scaffolding 与 GPU 推理效率

### 7.1 Motif-Scaffolding 基准测试（Appendix B，Tables 5–6，Fig. 11）

为验证非等变纯 $C_\alpha$ 架构能否胜任精准功能位点支架设计（Motif-Scaffolding），作者专门训练了一个轻量版条件模型（**60M Transformer + 12M 三角层**，在训练期随机采样连续或离散 Motif 片段作为条件，将整个骨架中心化到 Motif 质心，并对 Motif 残基施加 **5× 额外速度场损失权重**；推理 $\gamma=0.5$）。在标准的 **24 个 RFdiffusion Motif-Scaffolding 任务**（每任务生成 1,000 个骨架，严格判定标准：$\text{scRMSD} \le 2\text{ \AA}$、$\text{motif RMSD} \le 1\text{ \AA}$、$\text{pLDDT} \ge 70$、$\text{pAE} \le 5$）上对比结果如下：

![附录图11：Motif-Scaffolding 基准总成功数与单项最佳统计](../attachments/Zotero/geffner2025Proteina/fig11_motif_scaffolding.webp)

| 方法（Method） | 24 任务总独立成功数（#Successes total） $\uparrow$ | 单项唯一最佳任务数（#Tasks as best method） $\uparrow$ | 代表性高分任务示例（Table 5） |
| :--- | :---: | :---: | :--- |
| **Proteína (60M+12M)** | **2,094** | **8** | `6E6R_long` (**713**), `6E6R_med` (**417**), `1YCR` (**249**), `5TRV_long` (**179**), `6E6R_short` (**56**), `7MRX_85` (**31**), `4ZYP` (**11**) |
| Genie2 | 1,445 | 5 | `6E6R_long` (415), `6E6R_med` (272), `5TPN` (**8**), `3IXT` (**14**) |
| FrameFlow | 1,099 | 4 | `6EXZ_med` (**110**), `1QJG` (**18**), `5WN9` (**3**) |
| RFdiffusion | 889 | 1 | `6E6R_long` (381), `6E6R_med` (151), `1YCR` (7) |

尽管 Proteína 仅输入 $C_\alpha$ 坐标（不像 RFdiffusion/FrameFlow 显式固定全原子刚体框架），其总独立成功支架数仍高达 **2,094**，是 RFdiffusion（889）的 **2.35 倍**、Genie2（1,445）的 **1.45 倍**。

### 7.2 参数大 5–20 倍，推理反而更快？（Appendix C.2，Tables 8–10）

传统直觉认为“把模型从 15M 扩大到 200M–400M 必然导致推理慢如蜗牛”，但 Proteína 的实测吞吐数据彻底颠覆了这一认知：

| 方法 | 参数量 | 步数 | A6000 单样本耗时 (s) 100 / 400 / 800 aa | A100-80GB 最大 Batch 100 / 400 / 800 aa | A100 满载单条均摊耗时 (s/seq) 100 / 400 / 800 aa |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Genie2 | 15.7M | 1000 | 48 / 233 / 961 | 204 / 12 / 3 | 27.74 / 183.67 / 690.67 |
| RFdiffusion | 59.8M | 50 | 21 / 137 / 531 | 1（不支持批处理） | — |
| FrameFlow | 17.4M | 100 | 4 / 13 / 35 | 1（不支持批处理） | — |
| Chroma | 18.5M | 500 | 22 / 42 / 69 | 862 / 211 / 101 | 4.81 / 17.58 / 35.17 |
| **$\mathcal{M}_{\text{FS}}^{\text{small}}$** | 59M | 400 | **3 / 8 / 32** | **1,599 / 194 / 25** | **0.29 / 3.38 / 14.44** |
| **$\mathcal{M}_{\text{FS}}^{\text{no-tri}}$** | 191M | 400 | **3 / 15 / 54** | **700 / 48 / 12** | **0.59 / 6.54 / 24.33** |
| **$\mathcal{M}_{\text{FS}}$** | 208M | 400 | 8 / 119 / 529 | 199 / 14 / 3 | 3.74 / 50.14 / 229.00 |
| **$\mathcal{M}_{21\mathrm{M}}$** | 397M | 400 | 8 / 102 / 408 | 157 / 11 / 2 | 3.29 / 42.64 / 192.00 |

> [!tip] 工程启示：三角层才是真正的内存与速度黑洞！
> 对比 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$（191M）与 $\mathcal{M}_{\text{FS}}$（208M）：仅相差 17M 参数（5 层三角更新），800 aa 单样本耗时却从 **54 秒暴涨至 529 秒（近 10 倍）**，A100 满载吞吐单条耗时从 **24.33 秒暴涨至 229 秒**！而在无三角层模式下，191M 参数的 $\mathcal{M}_{\text{FS}}^{\text{no-tri}}$ 在 A100 上一次可塞入 **700 条 100 aa 蛋白**，平均每条骨架仅需 **0.59 秒**（比 15.7M 的 Genie2 快 **47 倍**）。

---

## 8. 局限性、未解问题与前沿展望

1. **仅限单链 $C_\alpha$ 骨架，尚无全原子/侧链/多聚体原生建模**：Proteína 当前聚焦于单链 $C_\alpha$ 坐标，无法像 RFdiffusion2/3 或 AlphaFold3 那样直接对催化三联体侧链原子、小分子配体、核酸或抗体-抗原复合物界面进行全原子级联合生成。作者指出，其可扩展非等变 Transformer 框架天然适合向多链与全原子坐标延伸。
2. **高质量合成数据过滤带来的“多样性–可设计性”固有张力**：$\mathcal{M}_{21\mathrm{M}}$ 虽然创下 99.0% 可设计性纪录，但在 $\gamma=0.3$ 下多样性（0.30 / 150 簇）与新颖性（0.81/0.84）不如未做 $R_g$/Coil 过滤的 $\mathcal{M}_{\text{FS}}$，说明大规模数据工程中“去噪过滤”与“分布保真”需要精细配比（或通过 PDB-LoRA 与条件引导动态补偿）。
3. **罕见 T 层拓扑的泛化上限**：虽然常见 C/A/T 类别重分类准确率极高，但在训练集中样本量极少（$<5\text{K}$）的罕见 T 类折叠上，条件生成的保真度仍有提升空间（App. D.1）。
4. **评估依赖单链折叠预测器（ESMFold）**：与全领域一致，可设计性评估依赖 ProteinMPNN + ESMFold 闭环，尚未经过湿实验（Wet-lab）表达与晶体/冷冻电镜解析验证（**原文未报告**湿实验验证结果）。

---

## 9. 核心知识点自测（点击展开解析）

> [!success]- 自测题 1：为什么 Proteína 放弃显式 $\mathrm{SE}(3)$ 等变架构与 IPA 后，反而在生成质量和长链能力上全面超越传统等变模型？
> **参考解析**：
> 1. **硬件与扩展性解放**：显式 $\mathrm{SO}(3)$ 刚体帧更新、IPA 与 $\mathcal{O}(L^3)$ 三角层计算极度低效，将传统模型锁死在 15M–60M 参数与 $\le 400$ aa 长度；纯 $C_\alpha$ 欧氏坐标上的非等变 Transformer 结合 Pair Distance Bias 能充分利用现代 GPU 矩阵乘算力，将参数扩展 5 倍以上至 200M–400M，并在无三角层变体下直通 800 aa。
> 2. **旋转增强足以习得近似等变性**：附录 E（Fig. 16）定量证明，仅靠训练期随机 $\mathrm{SO}(3)$ 旋转数据增强，非等变 Transformer 在全时间轴上的旋转等变误差 $\mathcal{E}^r(t) < 0.5\text{ \AA}$，远低于 $2\text{ \AA}$ 可设计性阈值，完美替代了硬编码等变约束。

> [!success]- 自测题 2：Proteína 为什么不采用图像流匹配（如 SD3）中流行的对称 Logit-Normal(0,1) 或均匀分布 $\mathcal{U}(0,1)$ 作为时间采样分布 $p(t)$？
> **参考解析**：
> - 蛋白质骨架的物理合理性（$3.8\text{ \AA}$ $C_\alpha$ 间距、键角、手性与局部二级结构氢键几何）高度依赖 $t \to 1$ 末期的高精度精修；
> - 均匀分布 $\mathcal{U}(0,1)$ 在附录 L.1 消融中甚至直接引发训练 NaN 崩溃，而对称的 Logit-Normal(0,1) 把过多算力浪费在 $t \approx 0.5$ 中段；
> - Proteína 采用非对称混合分布 $p(t) = 0.02\,\mathcal{U}(0,1) + 0.98\,\mathrm{Beta}(1.9,1)$，既将 $98\%$ 算力倾斜向 $t \to 1$ 精细雕刻，又以 $2\%$ 均匀分布稳住 $t \to 0$ 起点的速度场预测，在 Fig. 21 的 Designability–Diversity 帕累托前沿上严格支配所有替代分布。

> [!success]- 自测题 3：推理期生成 SDE 中的噪声缩放因子 $\gamma$ 与 $t > 0.99$ 处令 $g(t) = 0$ 各自扮演什么物理角色？
> **参考解析**：
> - **$\gamma \in (0, 1]$**：控制布朗随机扰动项 $\sqrt{2g(t)\gamma}\,\mathrm{d}\mathcal{W}_t$ 的幅值，而保留完整的得分拉回项 $g(t)\mathbf{s}_t^\theta\mathrm{d}t$。当 $\gamma=1$ 时严格采样完整训练分布；降低 $\gamma$（如 $0.35\text{–}0.45$）等效于“低温退火”，将样本拉向高密度、高可设计性盆地，实现一条平滑可调的 Designability–Diversity 帕累托前沿。
> - **$t > 0.99$ 时令 $g(t) = 0$（末段 ODE 截断）**：由于得分公式 $\mathbf{s}_t^\theta = (t\mathbf{v}_t^\theta - \mathbf{x}_t)/(1-t)$ 在 $t \to 1$ 时分母趋零会放大数值误差，且末期随机噪声会瞬间破坏局部键长，在最后 $1\%$ 区间切换为纯 ODE 可彻底锁死平滑精准的局部骨架几何。

> [!success]- 自测题 4：Autoguidance 与传统 CFG（Classifier-Free Guidance）的本质区别是什么？为什么它能在无条件全分布 ODE 下也大幅提升可设计性？
> **参考解析**：
> - **CFG**（$\alpha=0$）用“条件模型减去无条件模型”外推，强依赖类别标签且会牺牲类别内多样性，无法用于无条件生成；
> - **Autoguidance**（$\alpha=1$）用“充分训练的主模型减去训练极早期（如 10K 步）的欠拟合检查点”外推。因为早期检查点保留了宏观全局分布、但局部几何误差更大，二者的差值精准指向“消除局部几何畸变”的方向，无需类别标签、也不需要压缩全局分布覆盖，因此在 $\mathcal{M}_{21\mathrm{M}}$ 全分布 ODE 模式下能将无条件可设计性从 ~34% 推高至 ~50%，条件可设计性从 ~53% 推高至 ~70.5%（Fig. 7）。

> [!success]- 自测题 5：作者为什么提出基于 GearNet 的 FPSD、fJSD 与 fS 三大新指标？PDB-LoRA 微调实验如何印证了它们的价值？
> **参考解析**：
> - 传统的 Designability 奖励模式坍缩（如全生成 $\alpha$-螺旋束），Novelty 奖励脱离训练分布的怪异样本，两者均无法衡量“生成集合整体是否忠实复现了真实蛋白质的折叠结构分布”。
> - 在 **PDB-LoRA**（仅 7M 参数在 90,423 条可设计 PDB 链上微调）实验中，新指标精准捕捉到了分布迁移：生成样本相对天然 PDB 的 **FPSD 从 388.0 骤降至 274.1、fJSD 从 1.65 骤降至 0.79**，同时相对 AFDB 的距离上升、$\beta$-折叠比例翻倍至 13.0%，直观验证了模型成功从合成数据分布对齐到了天然 PDB 分布。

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
