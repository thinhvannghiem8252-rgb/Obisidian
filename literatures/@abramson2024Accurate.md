---
title: "Accurate structure prediction of biomolecular interactions with AlphaFold 3"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - AlphaFold3
  - 全原子共折叠
  - Pairformer
  - 扩散模型
  - 生物分子互作
authors:
  - "Josh Abramson"
  - "Jonas Adler"
  - "Jack Dunger"
  - "Richard Evans"
  - "Tim Green"
  - "Alexander Pritzel"
  - "Olaf Ronneberger"
  - "Lindsay Willmore"
  - "Andrew J Ballard"
  - "Joshua Bambrick"
  - "Sebastian W Bodenstein"
  - "David A Evans"
  - "Chia-Chun Hung"
  - "Michael O'Neill"
  - "David Reiman"
  - "Kathryn Tunyasuvunakool"
  - "Zachary Wu"
  - "Akvilė Žemgulytė"
  - "Eirini Arvaniti"
  - "Charles Beattie"
  - "Ottavia Bertolli"
  - "Alex Bridgland"
  - "Alexey Cherepanov"
  - "Miles Congreve"
  - "Alexander I Cowen-Rivers"
  - "Andrew Cowie"
  - "Michael Figurnov"
  - "Fabian B Fuchs"
  - "Hannah Gladman"
  - "Rishub Jain"
  - "Yousuf A Khan"
  - "Caroline M R Low"
  - "Kuba Perlin"
  - "Anna Potapenko"
  - "Pascal Savy"
  - "Sukhdeep Singh"
  - "Adrian Stecula"
  - "Ashok Thillaisundaram"
  - "Catherine Tong"
  - "Sergei Yakneen"
  - "Ellen D Zhong"
  - "Michal Zielinski"
  - "Augustin Žídek"
  - "Victor Bapst"
  - "Pushmeet Kohli"
  - "Max Jaderberg"
  - "Demis Hassabis"
  - "John M Jumper"
journal: "Nature"
year: 2024
published: "2024-05-08"
doi: "10.1038/s41586-024-07487-w"
status: "精读完成"
related:
  - "[[@jumper2021Highly]]"
  - "[[@liu2023Enhancing]]"
  - "[[@krishna2024Generalized]]"
  - "[[@bennett2023Improving]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: abramson2024Accurate
zotero-key: XUF58Q99
zotero_uri: zotero://select/library/items/XUF58Q99
---

# Accurate structure prediction of biomolecular interactions with AlphaFold 3 — 面向全生物分子宇宙的扩散式统一结构预测引擎 (`AlphaFold 3`)

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/XUF58Q99)
> - **PDF 附件**：[XUF58Q99.pdf](zotero://open-pdf/library/items/AYYZX88U)
> - **核心元数据**：*Nature* (Accepted 2024-04-29; Online 2024-05-08) · DOI: `10.1038/s41586-024-07487-w` · 在线服务端：[alphafoldserver.com](https://www.alphafoldserver.com)（注：本文随刊未开放源代码权重，受限于非商用服务器接口）
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（`Evoformer` $\rightarrow$ `Pairformer` 大瘦身 × `Structure Module` 全面替换为 **无等变要求全原子扩散解码器** × 交叉蒸馏防无序区幻觉 × 跨所有 PDB 分子类别高精度共折叠与抗体/小分子历史突破）

---

> [!abstract] 一句话核心定位（TL;DR）
> **AlphaFold 3（AF3）** 由 Google DeepMind 与 Isomorphic Labs 联合提出，首次在一个**单一、统一、端到端的深度学习框架**内，实现了对 PDB 中几乎所有生物分子复合物（**蛋白质、DNA、RNA、小分子配体、离子及共价修饰/糖基化**）的高精度联合三维结构预测。其核心代际跃迁在于两大架构革命：**① 用 48 层 Pairformer 取代 Evoformer**，将 MSA 处理大幅压缩至 4 层轻量模块；**② 用全原子原始坐标空间 Diffusion Module 取代基于刚体帧、侧链扭转角与 IPA 的 Structure Module**，抛弃显式 $SE(3)$ 等变性与立体化学违反损失，直接通过多尺度去噪学习任意化学结构的几何分布。同时，AF3 引入 **AF-Multimer v2.3 交叉蒸馏（Cross-distillation）** 抑制扩散模型在固有无序区（IDR）的“幻觉螺旋”，并在 PoseBusters 盲对接（76.4% / 80.5%）、蛋白-核酸相互作用及低同源性抗体-抗原复合物（多随机种子采样下 62.9% vs. AF-M 2.3 的 29.6%）上全面超越专用工具与前代模型。

---

## 一、研究背景、核心痛点与范式跃迁

### 1.1 为什么 AlphaFold 2 无法直接推广到“全生物分子空间”？

AlphaFold 2（AF2）及其多聚体版本 AlphaFold-Multimer（AF-M 2.3）彻底改写了蛋白质结构预测与设计的格局，但细胞内真实的分子调控远不止“纯蛋白质”——转录调控依赖蛋白-DNA/RNA 复合物，酶催化与药物作用依赖蛋白-小分子配体/辅因子/金属离子结合，信号转导依赖磷酸化、糖基化等翻译后共价修饰（PTMs）。

在 AF3 之前，领域内存在两类局限：
1. **专用模型碎片化与精度瓶颈**：针对蛋白-配体对接（如 AutoDock Vina、Gold、DiffDock、EquiBind、TankBind、Uni-Mol）或蛋白-核酸预测（如 RoseTTAFold2NA）的专用方法彼此割裂，且深度学习盲对接方法在物理合理性（PoseBusters 检验）上往往逊于传统物理打分函数。
2. **AF2 架构的“蛋白质硬编码归纳偏置”阻碍了化学泛化**：
   - **MSA 依赖过重**：AF2 的 48 层 Evoformer 全程维护庞大的 MSA 表征并执行昂贵的行列注意力；但小分子配体、离子、共价修饰及跨实体界面（如抗体-抗原、蛋白-药物）根本**不存在跨实体共进化 MSA 信号**。
   - **刚体帧与扭转角参数化难以扩展到任意分子图**：AF2 的 Structure Module 将每个氨基酸编码为一个局部 $SE(3)$ 刚体帧（backbone frame）加上最多 4 个侧链扭转角（$\chi_1$–$\chi_4$），并依赖精心调参的**立体化学违反损失（stereochemical violation loss）**强制键长、键角和原子防碰撞。一旦面对任意拓扑的小分子配体、大环、糖链或金属配位中心，这种“氨基酸专属帧 + 扭转角”参数化就会变得极其繁琐且难以通用。

> [!info] 同期工作对比定位
> 正文明确提及，与 AF3 同期发表的通用全原子建模方法为 Baker 实验室的 **RoseTTAFold All-Atom**（Krishna et al., *Science* 2024）。AF3 在 PoseBusters V1 盲对接基准上以 **76.4%**（95% CI: 72.1–80.3）大幅超越 RoseTTAFold All-Atom 的 **42.0%**（95% CI: 37.2–46.8，Fisher 精确检验 $p = 4.45 \times 10^{-25}$），证明了“Pairformer + 原始坐标扩散”路线在数据效率与泛化精度上的显著优势。

### 1.2 AF2 与 AF3 的架构级代际跃迁总览

![AF2 vs AF3 架构代际跃迁原理图](../attachments/Zotero/abramson2024Accurate/concept_1_af2_vs_af3_architecture.webp)

> [!tip] 原理插图导读：AlphaFold 2 到 AlphaFold 3 的范式重构
> 本图直观对比了 AF2（上行）与 AF3（下行）的数据流与核心模块演进。可以看到三条决定性的“减法与加法”：
> 1. **主干减法（MSA 退居二线）**：AF2 在 48 层 Evoformer 中全程保留 MSA 轨与 Pair 轨的双向耦合；AF3 将 MSA 处理压缩为仅 **4 层**的轻量 `MSA Module`（采用低开销的 pair-weighted averaging），之后**彻底丢弃 MSA 表征**，将全部进化信息沉淀进 Pair 表征，交由 48 层 `Pairformer` 专注演化成对关系与单 token 表征。
> 2. **结构模块重构（确定性回归 → 生成式坐标扩散）**：AF2 的 `Structure Module` 依赖 $SE(3)$ 等变的不变点注意力（IPA）、氨基酸局部刚体帧和侧链扭转角；AF3 的 `Diffusion Module`（`3 + 24 + 3` 层）**直接对全原子三维原始坐标加噪/去噪**，无需刚体帧、无需扭转角、甚至**移除了网络架构内部的全局旋转/平移等变性（equivariance）约束**。
> 3. **化学统一性（蛋白质专用 → 全 PDB 通用）**：通过统一的 Token + Atom 双粒度表征，蛋白、DNA、RNA、小分子、离子和共价修饰在同一张 Pair/Single 计算图中联合推理，彻底打破了“先折叠蛋白、再对接配体”的人为割裂。

| 对比维度 | AlphaFold 2 / AF-Multimer v2.3 | AlphaFold 3（*Nature* 2024） | 架构演进的工程/物理动机 |
| :--- | :--- | :--- | :--- |
| **支持分子类型** | 仅标准天然蛋白质（单链/多聚体） | 蛋白质、DNA、RNA、小分子配体、离子、共价修饰/糖基化 | 覆盖 PDB 几乎全部生物分子空间，消除蛋白折叠与配体对接的人为割裂 |
| **输入粒度（Tokenization）** | 仅氨基酸残基级 | **双粒度统一**：蛋白残基/核酸核苷酸（1 token/残基）+ 配体/离子/修饰（1 token/重原子），辅以全原子细粒度表征 | 兼顾长聚合物计算复杂度与任意小分子/修饰的原子级拓扑精确性 |
| **MSA 处理模块** | 48 层 Evoformer 全程耦合 MSA 轨与 Pair 轨 | 仅 **4 层轻量 MSA Module**（pair-weighted averaging），输出后**丢弃 MSA 表征** | 降低计算开销；小分子/抗体等界面缺乏共进化信号，信息应集中于 Pair 表征 |
| **主干核心模块（Trunk）** | 48 层 Evoformer（MSA + Pair） | **48 层 Pairformer**（仅 Pair `(n, n, 128)` + Single `(n, 384)`，无 MSA 轨） | Pair 轨保留三角更新与三角自注意力，直接建模跨实体几何与物理相互作用 |
| **结构生成范式** | **确定性回归**（Structure Module + IPA） | **生成式扩散模型**（Diffusion Module，`3 + 24 + 3` 层） | 生成分布确保不确定区域仍保持清晰局部键几何，无需均值模糊 |
| **坐标参数化与等变性** | 氨基酸刚体帧 + 侧链扭转角 + $SE(3)$ 等变 IPA | **直接预测全原子 3D 原始坐标**；**无刚体帧、无扭转角、无架构等变性**（仅在输入端做随机旋转平移增强） | 摆脱氨基酸硬编码几何，无缝扩展至任意化学图；大幅简化神经网络架构 |
| **立体化学约束** | 需精心调参的立体化学违反损失（violation loss） | **消除立体化学违反损失**（依赖扩散低噪声尺度的多尺度去噪自然习得） | 低噪声去噪任务天然聚焦键长、键角与侧链立体化学，但带来 4.4% 手性错误与偶发重叠风险 |
| **置信度头训练方式** | 直接对 Structure Module 输出回归误差 | 训练期引入 **20 步 Diffusion mini-rollout** 生成完整结构，置换对称链后监督 pLDDT / PAE / PDE | 单步扩散训练无法提供完整终态坐标，mini-rollout 桥接了扩散训练与置信度回归 |
| **无序区（IDR）行为** | 确定性回归自然输出低置信度伸展丝带（ribbon-like） | 原始扩散易产生**幻觉螺旋**；通过 **AF-M v2.3 交叉蒸馏 + SASA 排序项** 恢复伸展丝带形态 | 解决生成式模型在无序区“脑补”看似合理二级结构的固有缺陷 |

---

## 二、核心架构与算法细节深度解剖

### 2.1 端到端推理数据流（Pipeline）

基于论文 Fig. 1d 与 Methods，AF3 的完整推理数据流可精确拆解为以下 Mermaid 架构图：

```mermaid
flowchart LR
    IN["输入: 聚合物序列 / 配体SMILES / 共价键"] --> TS["Template Search<br/>结构模板检索"]
    IN --> GS["Genetic Search<br/>蛋白与核酸MSA检索"]
    IN --> CG["Conformer Generation<br/>RDKit参考构象生成"]

    IN --> IE["Input Embedder (3 blocks)<br/>双粒度 Token + Atom 嵌入"]
    CG --> IE
    IE -->|"inputs / pair / single"| ADD1(("+"))

    TS --> TM["Template Module (2 blocks)"]
    ADD1 --> TM
    TM --> MM["MSA Module (4 blocks)<br/>轻量 pair-weighted avg<br/>输出后丢弃MSA轨"]
    GS --> MM
    IE -.->|"inputs"| MM

    MM --> PF["Pairformer (48 blocks)<br/>Pair (n,n,128) + Single (n,384)"]
    PF -->|"Recycling 循环回输"| ADD1

    PF -->|"pair & single"| DM["Diffusion Module (3+24+3 blocks)<br/>直接全原子3D坐标迭代去噪"]
    IE -.->|"inputs"| DM
    NOISE["3D 高斯随机噪声点云"] --> ADD2(("+"))
    ADD2 --> DM
    DM -->|"Diffusion iterations 多步去噪"| ADD2

    DM -->|"预测全原子3D结构"| OUT["最终全原子复合物结构<br/>(多Seed × 5 Samples 排序选优)"]
    DM --> CM["Confidence Module (4 blocks)<br/>预测 pLDDT / PAE / PDE / ipTM"]
    PF --> CM
    IE -.->|"inputs"| CM
    CM --> OUT
```

### 2.2 统一全分子 Tokenization 与 Input Embedder

**直觉先行**：蛋白质一条链动辄上千个氨基酸（上万个重原子），如果把所有蛋白质原子全部放进 $O(N^2)$ 的 Pair 矩阵，显存和算力会瞬间爆炸；但如果把小分子配体压缩成一个“残基 token”，又会彻底丢失其化学键拓扑与原子级对接细节。AF3 的解法非常优雅——**对结构规整的生物大分子用“残基/核苷酸级 token”，对千变万化的小分子、离子和共价修饰用“重原子级 token”，并在扩散阶段通过双尺度注意力无缝衔接全原子坐标**。

- **输入特征**：聚合物序列（蛋白质、DNA、RNA）、残基修饰、配体 SMILES 字符串及共价连接信息；对于小分子与化学组分，基于 **Chemical Components Dictionary（CCD，2023-10-19 版本）** 生成参考构象（`ref_pos` 等特征，由 RDKit 辅助处理）。
- **Token 划分规则**（结合正文、Fig. 2a/b 与 Methods）：
  - **标准氨基酸残基**：1 个残基 = 1 个 token；
  - **标准核苷酸（DNA/RNA）**：1 个核苷酸 = 1 个 token；
  - **小分子配体、离子、共价修饰/非标准残基的重原子**：每个重原子对应独立 token（`n: number of tokens (polymer residues and atoms)`）。
- **表征维度（Fig. 2a 明确给出）**：
  - **Pair representation**：张量形状为 $(n, n, c_z)$，其中通道数 $c_z = 128$；
  - **Single representation**：张量形状为 $(n, c_s)$，其中通道数 $c_s = 384$；
  - **Atom representation**：细粒度逐原子表征，由 `Input Embedder`（3 blocks）生成并直接馈入 `Diffusion Module` 的原子局部注意力层。
- **表征循环（Recycling）**：与 AF2 类似，Pairformer 输出的 Pair 和 Single 表征会被循环回输至 Template/MSA 模块前端（Fig. 1d 蓝色虚线），不断精炼全局相互作用图谱。*（注：具体 Recycling 次数正文未报告，详见 Supplementary Methods 3）*。

### 2.3 轻量 MSA Module（4 blocks）与 48 层 Pairformer

**物理/工程直觉**：在 AF2 中，Evoformer 之所以庞大，是因为它在 48 层里反复对成百上千条同源序列做行/列自注意力。但 DeepMind 团队在消融实验中发现，Evoformer 真正不可替代的核心并非“深层 MSA 演化”，而是**Pair 表征中的三角几何推理（满足三角不等式的空间一致性约束）**。在全分子复合物场景下，配体和抗体没有跨链 MSA，继续在 48 层里拖着巨大的 MSA 张量不仅浪费算力，还会引入不必要的架构复杂度。

因此，AF3 做了大刀阔斧的精简：
1. **Template Module（2 blocks）**：融合结构模板信息至 Pair 表征（推理期模板严格遵守截断日期，默认 2021-09-30，PoseBusters 评估为 2019-09-30）。
2. **MSA Module（4 blocks）**：相比 AF2 的 48 层大幅缩减至仅 4 层；MSA 表征的更新采用计算开销极低的 **pair-weighted averaging**（成对加权平均），并在 4 层结束后**彻底丢弃 MSA 表征**，只保留吸收了共进化信息的 Pair 表征向下传递。
3. **Pairformer（48 blocks，每层参数独立，Fig. 2a）**：AF3 的绝对算力核心，仅维护 Pair 轨 $(n, n, 128)$ 与 Single 轨 $(n, 384)$。每一个 Pairformer Block 依次执行：
   - **Pair 轨更新**（基本沿袭 AF2 的三角推理核心）：
     1. Triangle multiplicative update using "outgoing" edges（出边三角乘法更新）+ 残差连接；
     2. Triangle multiplicative update using "incoming" edges（入边三角乘法更新）+ 残差连接；
     3. Triangle self-attention around starting node（围绕起始节点的三角自注意力）+ 残差连接；
     4. Triangle self-attention around ending node（围绕终止节点的三角自注意力）+ 残差连接；
     5. Transition（前馈网络）+ 残差连接。
   - **Single 轨更新**：
     6. Single attention with pair bias（带 Pair 偏置的单表征自注意力，将最新 Pair 轨信息注入 Single 轨）+ 残差连接；
     7. Transition（前馈网络）+ 残差连接。

### 2.4 核心引擎：全原子原始坐标空间 Diffusion Module（`3 + 24 + 3` blocks）

![统一全分子 Tokenization 与全原子直接去噪扩散原理图](../attachments/Zotero/abramson2024Accurate/concept_2_unified_tokenization_diffusion.webp)

> [!tip] 原理插图导读：双粒度 Tokenization 与 U 形全原子坐标去噪
> 本图左侧展示了蛋白残基、核酸核苷酸、小分子/离子/修饰如何映射到统一的 Token 空间与细粒度 Atom 空间；右侧揭示了 AF3 扩散模块最精妙的**多尺度物理去噪机制**：
> - **高噪声阶段（$t \approx T$）**：输入是弥散的三维高斯噪声点云，网络被迫学习**全局折叠拓扑、亚基排布与大尺度复合物构象**；
> - **低噪声阶段（$t \to 0$）**：原子已大致就位，微小的噪声扰动迫使网络专注雕琢**极局域的化学键长、键角、芳香环平面性与侧链立体化学**。
> - **U 形计算瓶颈（`3 + 24 + 3`）**：先用 3 层 `sequence-local attention (atoms)` 在局部原子窗口内提取细粒度几何特征并汇聚到 Token 级；再用 24 层 `global attention (tokens)` 在全局 Token 尺度推理长程相互作用；最后广播回原子级，经 3 层 `sequence-local attention (atoms)` 输出精确的去噪后全原子坐标。

#### 硬核技术细节与去噪数学直觉
- **条件注入（Conditioning，Fig. 2b）**：
  - `per-token cond.`：融合来自 Trunk 的 `inputs`、`pair`、`single` 表征，为 24 层全局 Token 注意力提供条件；
  - `per-atom cond.`：融合 `per-token cond.` 与原子级输入特征，为首尾各 3 层局部 Atom 注意力提供条件。
- **放弃显式 $SE(3)$ 等变性（No Rotational Frames, No Equivariance）**：
  - 在 AF2、RFdiffusion 和早期几何深度学习中，网络内部必须精心构造旋转/平移等变层（如 IPA、SE(3)-Transformer）。
  - AF3 团队受近期分子构象场研究（Wang et al., 2023，文献 35）启发，发现**网络架构本身无需满足全局旋转/平移不变性或等变性**！取而代之的是在 Diffusion Module 入口处对输入的带噪坐标施加**随机全局旋转与平移（`rand. rot. trans.`，Fig. 2b）**作为数据增强，让标准 Transformer 架构直接学会对任意朝向的坐标去噪，极大简化了工程实现并释放了 Transformer 的表达容量。
- **扩散框架与损失函数**：
  - 正文指出 AF3 采用标准的 **EDM（Elucidating the Design Space of Diffusion-Based Generative Models，Karras et al., 2022，文献 34）** 风格扩散框架：训练时向真实全原子坐标 $\mathbf{x}_0$ 注入不同噪声尺度 $\sigma$ 的高斯噪声得到 $\mathbf{x}_{\text{noisy}}$，训练去噪网络 $D_\theta(\mathbf{x}_{\text{noisy}}; \sigma, \mathbf{c})$ 直接预测干净坐标 $\hat{\mathbf{x}}_0$。
  - `[背景补充]` *（注：本 AAP 正文未列出扩散损失函数与去噪 ODE/SDE 采样的完整显式公式，原文注明详见 Supplementary Methods 3.7 与 Supplementary Algorithms 1–31。按 Karras et al. EDM 标准范式及 AF3 补充材料公开伪代码，其核心目标是在刚体对齐后的坐标空间上最小化加权均方误差（Weighted Aligned MSE），辅以平滑 LDDT 损失和键长加权项：*
  $$\mathcal{L}_{\text{diff}}(\sigma) = \lambda(\sigma) \cdot \frac{1}{N_{\text{atom}}} \sum_{i=1}^{N_{\text{atom}}} w_i \left\| \hat{\mathbf{x}}_i - \mathbf{x}_i^{\text{aligned}} \right\|_2^2$$
  *其中 $\mathbf{x}^{\text{aligned}}$ 为将真实坐标刚体对齐到预测坐标后的参考位置，$w_i$ 对 DNA/RNA/配体原子赋予更高权重，噪声权重 $\lambda(\sigma) = \frac{\sigma^2 + \sigma_{\text{data}}^2}{(\sigma \cdot \sigma_{\text{data}})^2}$ 确保高、低噪声尺度梯度均衡。）*
- **为什么生成式训练可以取消“扭转角”和“立体化学违反损失”？**
  - 确定性回归模型在不确定构象位置时，数学最优解是输出多个可能构象的**条件期望（均值）**——而两个合理侧链旋转异构体的几何平均往往是一个键长扭曲、原子塌缩的非物理畸形结构，因此 AF2 必须用刚体帧 + 扭转角 + violation loss 强行“锁死”化学合理性。
  - 生成式扩散模型学习的是**条件概率分布 $p(\mathbf{x} \mid \mathbf{c})$**，每次采样都会落在一个具体的样本模态上，因此在低噪声去噪的约束下，即使模型对某个侧链或配体的绝对朝向不确定，**单次采样输出的局部键长、键角依然锐利且符合立体化学**！

### 2.5 置信度头（Confidence Module）与训练期 “Mini-Rollout” 创新

**工程难题**：AF2 的置信度头（pLDDT / PAE）在训练时直接比较 Structure Module 输出的预测结构与真实结构的误差即可。但 AF3 的扩散模块在常规训练步中**只做单步去噪（single-step denoising）**，输入中混有已知噪声级别的真实结构，并不会从纯噪声生成完整的预测结构——因此无法直接计算端到端预测误差来训练置信度头！

**AF3 的破局方案（Fig. 2c）**：
1. **Mini-Rollout（训练期快速完整采样）**：在每个训练步中，从网络 Trunk 末端分出一条支路，调用**共享权重的 Diffusion Module（inference 模式）**，使用比标准推理更大的步长执行 **20 步迭代（`20 iterations mini rollout`）**，从纯噪声快速生成一个完整的预测结构。
2. **对称链置换与梯度截断（`STOP` gradient）**：
   - 将 mini-rollout 生成的预测结构经过 **Stop Gradient**，用于对多聚体中相同实体链和对称配体的 Ground Truth 进行最优置换对齐（`Permute ground truth`），使得对称链的分配最大化 LDDT（配体局部对称群由 RDKit 穷举前 1,000 种对称性求解）；
   - 该置换后的 Ground Truth 同时供给两路：一路用于常规的 **48 个扩散加噪样本（`48 samples`）** 的单步去噪训练损失；另一路用于计算真实指标（`Metrics`），监督 **Confidence Module（4 blocks）**。
   - 注意进入 Confidence Module 的 Trunk 表征和预测结构均经过 **Stop Gradient**，避免置信度损失反向干扰主干与扩散模块的几何生成权重。
3. **三大置信度输出指标**：
   - **pLDDT**：逐原子局部距离差异预测值（对应评估指标 `LDDT_to_polymer`，即每个原子到其包含半径内任意蛋白 $\text{C}\alpha$ 或核酸 $\text{C1}'$ 原子的距离误差）；
   - **PAE（Predicted Aligned Error）**：成对对齐误差矩阵；
   - **PDE（Predicted Distance Error）**：AF3 新增的距离误差矩阵，预测“预测结构距离矩阵”与“真实结构距离矩阵”之间的误差。

### 2.6 扩散模型的“阿喀琉斯之踵”：无序区幻觉螺旋与交叉蒸馏（Cross-Distillation）

![无序区幻觉螺旋成因与 AF-M 2.3 交叉蒸馏缓解机制](../attachments/Zotero/abramson2024Accurate/concept_3_idr_hallucination_cross_distillation.webp)

> [!tip] 原理插图导读：为什么扩散模型爱“编造”螺旋，以及交叉蒸馏如何纠偏？
> 这张原理图揭示了从确定性模型（AF2）切换到生成式扩散模型（AF3）时最隐蔽、也最具启发性的副作用：
> - **成因（上图）**：PDB 实验结构绝大多数是能结晶或冷冻电镜解析的有序折叠区域，无序区（IDR）在实验电子密度中往往缺失（unresolved）。因此，仅在 PDB 上训练的生成式扩散模型习得了一个强烈的先验——“任何多肽链看起来都应该像 PDB 里的二级结构”。当面对真正的无序区时，模型会“脑补”出紧致但虚假的 $\alpha$-螺旋团块（**hallucination**）。虽然这些区域的 pLDDT 很低，但其几何形态不再是伸展丝带，导致基于相对溶剂可及表面积（**RASA**）的无序预测 AUC 从 **0.95 暴跌至 0.67**（Extended Data Fig. 1b）！
> - **解法（下图）**：DeepMind 提出 **Cross-distillation（交叉蒸馏）**——用非生成式的 **AlphaFold-Multimer v2.3** 预测大量含无序区的结构并混入 AF3 训练集。由于 AF-M 2.3 的确定性架构天然把无序区预测为长而伸展的丝带环（ribbon-like loops），以此作为“教师数据”训练 AF3，成功教会了 AF3 在无序区复现伸展丝带形态；此外，在推理排序公式中额外加入**鼓励更大溶剂可及表面积（SASA）的排序项**，将 CAID 2 基准上的 RASA 无序预测 AUC 拉回 **0.95**（甚至略超 AF-M 2.3 的 0.94）。

### 2.7 三阶段训练策略与动力学规律（Methods & Fig. 2d / Extended Data Fig. 2）

- **数据时间截断（Strict Temporal Cutoffs）**：
  - 标准 AF3 模型：所有训练结构、推理模板与配体参考位置严格截断于 **2021-09-30**；
  - PoseBusters 专用评估模型（AF3 2019 cutoff）：严格截断于 **2019-09-30**（确保与 2021 年及以后释放的 PoseBusters 复合物零重叠）。
- **三阶段渐进 Crop Size 训练**：
  1. **Initial training（初始训练）**：Crop size = **384 tokens**；每步优化器（optimizer step）使用 **256 个 Trunk 样本**，每个样本配 **48 个扩散采样**（总计 $256 \times 48 = 12,288$ 个扩散样本/步）；
  2. **Fine tuning 1（微调阶段 1）**：Crop size 扩大至 **640 tokens**，扩散采样降至 $256 \times 32 = 8,192$ 个/步；
  3. **Fine tuning 2（微调阶段 2）**：Crop size 进一步扩大至 **768 tokens**，扩散采样维持 $8,192$ 个/步。
- **快局部、慢全局的学习动力学（Fig. 2d）**：
  - **链内局部结构极快收敛**：所有链内指标（intra-ligand、intra-protein、intra-DNA、intra-RNA）在最初 **20k 步内**即达到初始训练峰值的 **97%**；
  - **跨链全局构象收敛缓慢**：界面指标爬升缓慢得多，蛋白-蛋白界面 LDDT 直到 **60k 步之后**才跨过 97% 门槛；
  - **任务过拟合与动态采样平衡**：团队观察到部分小样本任务能力较早达峰后开始下滑（过拟合），而其他任务仍欠拟合；为此动态调整了各数据集采样概率，并采用多指标加权平均进行早停选模（checkpoint selection）。大 Crop 微调阶段对所有指标均有提升，尤其对**蛋白-蛋白界面**拉升最为显著。

---

## 三、全文核心图表与 Extended Data 逐图逐 Panel 解剖

### 3.1 全文图表索引总览

| 图表编号 | 主题内容 | 核心定量结论 / 关键证据 | 本笔记嵌入状态 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | 总体能力展示、四大类基准精度对比与推理架构全景 | PDB 7PZB (LDDT 82.8)、7PNM 4665 aa 刺突糖蛋白+抗体 (LDDT 83.0)；全面超越 Vina、RFAA、RF2NA、AF-M 2.3 | 已精裁嵌入（`fig1_overview_architecture.webp`） |
| **Fig. 2** | Pairformer、Diffusion Module、Mini-rollout 训练流与训练曲线 | Pair `(n,n,128)` / Single `(n,384)` 48 层；Diffusion `3+24+3` 层；20 步 mini-rollout；链内 20k 步 vs. 界面 60k 步 | 已精裁嵌入（`fig2_pairformer_diffusion_training.webp`） |
| **Fig. 3** | 六大高难度/治疗相关复合物预测案例 | 7TQL 7663 aa 核糖体 (LDDT 87.7)、7AU2 糖基化 (1.10 Å)、7U8C 抗体 (DockQ 0.85)、7URD/7WUX/7QIE 小分子 (0.37–1.92 Å) | 已精裁嵌入（`fig3_predicted_complexes.webp`） |
| **Fig. 4** | 置信度（ipTM / pLDDT / PAE）与真实精度的高度校准 | 蛋白-蛋白/核酸-蛋白/配体-蛋白 ipTM 单调追踪精度；7T82 PAE 矩阵精准区分 DockQ > 0.7 与 DockQ ≈ 0 界面 | 已精裁嵌入（`fig4_confidence_calibration.webp`） |
| **Fig. 5** | 五大核心局限性深度剖析 | 抗体 1→1,000 seeds 持续提升 ($p = 2.0 \times 10^{-5}$)；7CTM 手性反转（4.4%）；8CVP/8D7U 静态闭态偏置；7F60 无序幻觉；7PEU 链重叠 | 已精裁嵌入（`fig5_model_limitations.webp`） |
| **Extended Data Fig. 1** | CAID 2 固有无序区预测与交叉蒸馏消融实验 | DP02376 结构对比；无交叉蒸馏 RASA AUC 暴跌至 0.67，加入后恢复至 **0.95**（AF-M 2.3 为 0.94） | 已精裁嵌入（`edf1_disorder_cross_distillation.webp`） |
| **Extended Data Fig. 2** | 链内与界面 LDDT 分项训练/微调曲线 | 清晰展示 384 → 640 → 768 crop 微调对各分子类型（尤其蛋白-蛋白与蛋白-RNA 界面）的增益 | 已精裁嵌入（`edf2_training_curves_detail.webp`） |
| **Extended Data Fig. 3** | Vina 与 Gold 失败但 AF3 精准预测的 PoseBusters 案例 | 8BTI (0.65 Å)、7KZ9 (1.3 Å)、7XFA 人 Galectin-3 CRD + 化合物 22 (0.44 Å) | 正文精读覆盖 |
| **Extended Data Fig. 4** | PoseBusters V1/V2 全方位评估、同源性分层与 PB-valid 检验 | V2 盲对接 80.5%（PB-valid 73.1%），指定口袋 93.2%（PB-valid 84.4%）；低同源区 (0, 30] 仍保持高成功率 | 已精裁嵌入（`edf4_posebusters_analysis.webp`） |
| **Extended Data Fig. 5** | CASP15 RNA 逐靶点对比、纯 RNA/DNA 及 7R6R PAE 分析 | 纯 RNA ($N=29, p=1.6\times 10^{-7}$) 与纯 DNA ($N=63, p=5.2\times 10^{-12}$) 均显著优于 RF2NA | 正文精读覆盖 |
| **Extended Data Fig. 6** | 磷酸化建模消融及修饰核酸预测案例 | 建模磷酸化显著提升骨架精度 ($N=76, p=1.6\times 10^{-4}$)；7Z1K (2.104 vs 10.261 Å)、7US1 (0.424 vs 9.706 Å) | 正文精读覆盖 |
| **Extended Data Fig. 7** | MSA 深度（$N_{\text{eff}}$）依赖性与多 Seed 扩展按分子类型拆解 | AF3 与 AF-M 2.3 同样依赖 MSA 深度；多 Seed 收益几乎**专属于抗体-抗原界面** | 已精裁嵌入（`edf7_msa_depth_and_seeds.webp`） |
| **Extended Data Fig. 8** | 离子、共价配体、共价糖链的 ipTM 置信度校准 | 证明 chain pair ipTM 在离子与共价修饰界面上同样具备单调校准能力 | 正文精读覆盖 |
| **Extended Data Fig. 9** | DockQ 与 iLDDT 的线性相关性（4,182 簇） | Huber 回归确立对应关系：DockQ > 0.23 $\leftrightarrow$ iLDDT = 23.6；DockQ > 0.8 $\leftrightarrow$ iLDDT = 77.6 | 正文精读覆盖 |
| **Extended Data Table 1** | 全基准测试集精确均值与 95% 置信区间汇总表 | 覆盖 PoseBusters V1/V2、核酸、共价修饰、蛋白质全部定量指标 | 第四节完整转写 |

---

### 3.2 Fig. 1：全分子复合物预测精度与推理架构全景

![Fig. 1 全文原图](../attachments/Zotero/abramson2024Accurate/fig1_overview_architecture.webp)

- **Panel a（细菌转录调控因子 + DNA + cGMP，PDB 7PZB）**：展示蛋白（蓝）同时结合双链 DNA（粉紫）和小分子信号分子 cGMP（橙）的三元复合物预测，与实验真值（灰）高度重合，**全复合物 LDDT = 82.8，GDT = 90.1**。
- **Panel b（人冠状病毒 OC43 刺突蛋白 + 重度糖基化 + 中和抗体，PDB 7PNM）**：高达 **4,665 个残基**的超大复合物，同时包含糖链修饰与中和抗体结合界面，**全复合物 LDDT = 83.0，GDT = 83.1**，直观证明 AF3 能够跨尺度处理超大型生物装配体。
- **Panel c（四大类核心基准柱状图）**：
  1. **Ligands PoseBusters V1**：盲预测 AF3 (2019 cutoff, $N=428$) 达 **76.4%**，远超使用真实 holo 蛋白和口袋信息的经典对接工具 AutoDock Vina（**52.3%**，$p = 2.27 \times 10^{-13}$）和同类盲预测深度学习方法 RoseTTAFold All-Atom（**42.0%**，$N=427$，$p = 4.45 \times 10^{-25}$）。
  2. **Nucleic Acids**：在 Recent PDB（<1,000 残基以匹配 RF2NA 上限）上，AF3 在 Protein-RNA（iLDDT **39.4** vs. 19.0，$N=25, p = 2.57 \times 10^{-3}$）与 Protein-dsDNA（iLDDT **64.8** vs. 28.3，$N=38, p = 7.28 \times 10^{-12}$）上大幅领先 RoseTTAFold2NA；在 CASP15 RNA（$N=8$ 个共同靶点）上，AF3（RNA LDDT **47.3**）超过纯 AI 方法 RF2NA（**35.5**）与 AIchemy_RNA，但尚未达到引入人类专家干预的冠军方案 AIchemy_RNA2（**54.5**）——这是全文**唯一**未击败对照组的类别。
  3. **Covalent Modifications**：共价配体（**78.5%**，$N=66$）、高质量单残基糖基化（**72.1%**，$N=28$）、低同源修饰残基（蛋白 **51.0%**、DNA **68.6%**、RNA **40.9%**）均实现高精度 pocket-aligned RMSD < 2 Å 预测。
  4. **Proteins**：全面超越 AF-M 2.3——全蛋白-蛋白界面（DockQ > 0.23：**76.6%** vs. 67.5%，$N=1,064, p = 1.81 \times 10^{-18}$）、蛋白-抗体界面（1,000 seeds 排序：**62.9%** vs. 29.6%，$N=65, p = 6.54 \times 10^{-5}$）、蛋白单体（LDDT：**86.9** vs. 85.5，$N=338, p = 1.74 \times 10^{-34}$）。
- **Panel d（AF3 完整推理架构）**：黄线代表输入数据（模板、MSA、RDKit 构象），蓝线代表抽象网络激活（`inputs`、`pair`、`single`），绿线代表输出结构与置信度；明确标出各模块层数：Input embedder (3)、Template module (2)、MSA module (4)、Pairformer (48)、Diffusion module (3+24+3)、Confidence module (4)，以及底部的 `Recycling` 与 `Diffusion iterations` 双循环回路。

---

### 3.3 Fig. 2 & Extended Data Fig. 2：Pairformer、扩散模块、训练流与收敛动力学

![Fig. 2 全文原图](../attachments/Zotero/abramson2024Accurate/fig2_pairformer_diffusion_training.webp)

- **Fig. 2a（Pairformer 48 blocks 内部流）**：Pair 轨 $(n, n, 128)$ 依次通过出边三角更新 → 入边三角更新 → 起始节点三角自注意力 → 终止节点三角自注意力 → Transition；随后将 Pair 轨作为偏置（pair bias）注入 Single 轨 $(n, 384)$ 的自注意力层，再经 Transition 输出。48 层彼此独立不共享权重。
- **Fig. 2b（Diffusion Module 内部流）**：细粒度带噪原子点云先经 `rand. rot. trans.` 随机刚体变换，进入 3 层 `seq. local attention (atoms)`（接收 `per-atom cond.`），汇聚至 Token 级后进入 24 层 `global attention (tokens)`（接收 `per-token cond.`），再回到 3 层 `seq. local attention (atoms)` 输出去噪后的原子三维坐标。
- **Fig. 2c（训练期双路径 + Mini-Rollout 拓扑）**：直观展示了为什么 AF3 需要两个共享权重的 Diffusion Module 视图——左侧执行 20 步 `mini rollout` 推理以获得完整结构来置换对称真值并训练 `Confidence Module`（配有 3 处 `STOP` 梯度阻断）；右侧执行标准的 48 样本并行单步扩散去噪训练。
- **Fig. 2d & Extended Data Fig. 2（训练收敛动力学）**：

![Extended Data Fig. 2 训练曲线细化图](../attachments/Zotero/abramson2024Accurate/edf2_training_curves_detail.webp)

  - **核心规律**：对比上排（Intra-chain LDDT）与下排（Interface to protein LDDT）可见，链内几何（特别是小分子配体，不到 10k 步即达 97% 峰值）几乎瞬间学会，而跨链界面（蛋白-蛋白、蛋白-RNA）需要 40k–60k 步才能稳定收敛；进入 `fine tuning 1 (crop: 640)`（约 120k 步）与 `fine tuning 2 (crop: 768)`（约 135k 步）后，蛋白-蛋白与蛋白-RNA 界面 LDDT 出现明显台阶式跃升，说明**增大训练窗口（crop size）对大复合物长程界面至关重要**。

---

### 3.4 Fig. 3：治疗相关与高难度生物分子复合物精选案例

![Fig. 3 全文原图](../attachments/Zotero/abramson2024Accurate/fig3_predicted_complexes.webp)

六组案例均按训练集低相似度筛选，覆盖结构生物学与药物研发最具挑战性的六大场景（预测蛋白=蓝、抗体=绿、配体/糖链=橙、RNA=紫、实验真值=灰）：
- **Panel a（人 40S 核糖体小亚基 + 18S rRNA + Met-tRNA$_i^{\text{Met}}$ + 翻译起始因子 eIF1A/eIF5B，PDB 7TQL）**：高达 **7,663 个残基**的超大核糖核蛋白机器，**全复合物 LDDT = 87.7，GDT = 86.9**，展示了 AF3 对超长程 RNA-蛋白装配体的惊人驾驭力。
- **Panel b（EXTL3 同源二聚体糖基化球状区，PDB 7AU2）**：多糖链共价修饰预测，**平均 pocket-aligned RMSD = 1.10 Å**。
- **Panel c（间皮素 Mesothelin C 端肽段 + 单克隆抗体 15B6，PDB 7U8C）**：高难度抗体-肽段复合物，**DockQ = 0.85**（远超 0.80 的“极高精度”门槛）。
- **Panel d（临床阶段抑制剂 LGK974 + PORCN + WNT3A 肽段，PDB 7URD）**：三元药物-膜蛋白酶-底物肽复合物，**配体 RMSD = 1.00 Å**。
- **Panel e（(5S,6S)-O7-sulfo DADH + 新折叠 AziU3/U2 复合物，PDB 7WUX）**：在**全新蛋白折叠（novel fold）**上实现盲对接，**配体 RMSD = 1.92 Å**。
- **Panel f（NIH-12848 类似物结合 PI5P4K$\gamma$ 变构位点，PDB 7QIE）**：精准捕获非 ATP 竞争性**变构抑制口袋（allosteric site）**，**配体 RMSD = 0.37 Å**，几乎与晶体结构无法区分。

---

### 3.5 Fig. 4：置信度指标（ipTM / pLDDT / PAE）与真实精度校准

![Fig. 4 全文原图](../attachments/Zotero/abramson2024Accurate/fig4_confidence_calibration.webp)

- **Panel a 上排（Chain Pair ipTM vs. 界面真实精度）**：在未做同源性过滤的 Recent PDB 评估集上（含肽段，配体仅保留高质量非共价配体），`chain pair ipTM` 在 5 个区间（0–0.4, 0.4–0.6, 0.6–0.8, 0.8–0.95, 0.95+）与蛋白-蛋白 DockQ、核酸-蛋白 iLDDT、配体-蛋白 pocket RMSD 成功率均呈高度单调正相关。例如当 `ipTM > 0.8` 时，蛋白-蛋白界面 DockQ 中位数稳定超过 0.85；当 `ipTM > 0.95` 时，绝大多数配体-蛋白界面满足极高精度。
- **Panel a 下排（Chain pLDDT vs. `LDDT_to_polymer`）**：蛋白质、核酸、小分子配体三大类实体的链平均 pLDDT 均紧密追踪 `LDDT_to_polymer`，证明逐原子 pLDDT 在非蛋白实体上同样具备可信赖的“自知之明”。
- **Panel b–e（四链复合物 PDB 7T82 诊断案例）**：
  - `b`（pLDDT 着色）与 `c`（链着色：A 粉、C 橙、D 蓝、F 灰）结合 `d`（真实界面 DockQ）与 `e`（PAE 矩阵）完美演示了干实验过滤的实战逻辑：A-F（DockQ = 0.721）和 C-D（DockQ = 0.740）两个真实高亲和界面在 PAE 矩阵中呈现深绿色（极低对齐误差），而错误拼接的 A-C 与 A-D 界面（DockQ = 0.003）在 PAE 矩阵中呈现大片浅白绿色（高不确定性），**说明 PAE + ipTM 可直接用于精准识别哪些亚基界面可信、哪些不可信**。

---

### 3.6 Fig. 5 & Extended Data Fig. 1 / 4 / 7：模型局限性与深度消融证据

![Fig. 5 全文原图](../attachments/Zotero/abramson2024Accurate/fig5_model_limitations.webp)

- **Fig. 5a（抗体-抗原精度随随机种子数单调攀升）**：在 65 个低同源抗体-抗原界面簇上，利用 `protein-protein ipTM` 从 1 到 1,000 个独立模型种子（AF3 每种子 5 个扩散样本）中选 Top-1，正确率（DockQ > 0.23）与极高精度率（DockQ > 0.8）持续显著上升（5 vs. 1,000 seeds：$p = 2.0 \times 10^{-5}$ 与 $p = 0.009$）。关键发现：**仅增加单个种子内的扩散采样数（5 vs. 1）几乎无显著改善，必须增加独立 Model Seeds（即改变主干 Trunk 的随机初始化/MSA 采样轨迹）才能解锁抗体精度的提升！**
- **Fig. 5b（手性错误，PDB 7CTM）**：嗜热海栖热袍菌 $\alpha$-葡萄糖醛酸酶结合 $\beta$-D-葡萄糖醛酸（灰），即便输入提供了正确手性的参考构象并在排序公式中对手性错误施加了 $\div 100$ 的严厉惩罚，AF3 仍预测出异头碳手性翻转的 $\alpha$-D-葡萄糖醛酸（橙，星号标出）。在 PoseBusters 基准上，最终仍残留 **4.4%** 的手性违反率。
- **Fig. 5c（静态构象偏置，E3 泛素连接酶 Cereblon）**：实验结构中 Cereblon 在无配体 apo 态（PDB 8CVP，左灰）呈**开放构象**，结合分子胶 mezigdomide 后（PDB 8D7U，右灰）才闭合为**闭合构象**；但 AF3 无论是预测 apo 态（叠加 10 个采样）还是 holo 态，**全部坍缩到闭合构象**，说明扩散多采样并不等价于溶液中的热力学动态构象系综。
- **Fig. 5d（无序区残留幻觉，核孔复合物 PDB 7F60）**：面对含有 1,854 个未解析残基的核孔复合物，AF-M 2.3（中）生成伸展的橙色细丝，而 AF3（右）即便经过交叉蒸馏，仍在部分极长未解析区生成了虚假的橙色低置信度短螺旋簇。
- **Fig. 5e（超大蛋白-核酸复合物原子重叠/链穿插，三核小体 PDB 7PEU）**：偶发严重空间碰撞（clash），表现为同源蛋白链 B 与 J 重叠、DNA 链 AA 自我重叠。正文指出，在排序公式加入 clash 惩罚后，**几乎所有残余碰撞仅发生在同时满足“>100 个核苷酸且总残基数 >2,000”的超大蛋白-核酸复合物中**。

![Extended Data Fig. 1 交叉蒸馏与无序预测](../attachments/Zotero/abramson2024Accurate/edf1_disorder_cross_distillation.webp)

- **Extended Data Fig. 1（CAID 2 无序区基准，151 个低同源蛋白 / 46,093 残基）**：
  - Panel a（DP02376）：对比 AF-M 2.3（左）、完整 AF3（中）与 `AF3 no cross-distillation`（右）——去掉交叉蒸馏后，AF3 将右侧大片无序尾折叠成一个紧密缠绕的橙色螺旋球！
  - Panel b（ROC 曲线）：`AF3 RASA: AUC = 0.95`（最佳）> `AF-M 2.3 RASA: 0.94` > `AF-M 2.3 pLDDT: 0.93` > `AF3 pLDDT: 0.91` > `AF3 no cross-distill pLDDT: 0.89` $\gg$ **`AF3 no cross-distill RASA: 0.67`**。这一组数据铁证如山：没有交叉蒸馏，扩散模型仍知道自己“不确定”（pLDDT 0.89），但几何上会严重幻觉成紧致结构（RASA AUC 暴跌 0.28）。

![Extended Data Fig. 4 PoseBusters 深度拆解](../attachments/Zotero/abramson2024Accurate/edf4_posebusters_analysis.webp)

- **Extended Data Fig. 4（PoseBusters V1 & V2 全维度检验）**：
  - Panel c（按蛋白序列同源性分层，PoseBusters V2）：在极低同源区 `(0, 30]`（$N=38$）、中等同源区 `(30, 95]`（$N=83$）与高同源区 `(95, 100]`（$N=187$），AF3 2019 均保持约 80%–90% 的高成功率，证明其并非死记硬背训练集口袋。
  - Panel d（常见天然配体 vs. 非天然/其他配体）：常见天然配体（PDB 中出现 >100 次，$N=50$）达 **92.0%**（PB-valid **82.0%**）；其余 258 个配体（含大量合成药物分子）仍达 **78.3%**（PB-valid **71.3%**）。
  - Panel e & f（PoseBusters 物理合理性检查 PB-valid）：在 PoseBusters V2（移除晶体接触后 $N=308$）中，DiffDock 虽然有 38.0% 达到 RMSD < 2 Å，但通过物理检查（PB-valid）的比例暴跌至 **12.7%**（主要死于蛋白-配体最小距离过近与体积重叠）；而 AF3 2019 盲预测达 **80.5% RMSD < 2 Å / 73.1% PB-valid**，指定 6 Å 口袋后更是高达 **93.2% RMSD < 2 Å / 84.4% PB-valid**！在 18 项 PoseBusters 化学/分子内/分子间检验中（Panel f），AF3 几乎全线接近 100%，唯一略低于 100% 的短板正是 **Tetrahedral chirality（四面体手性）**。

![Extended Data Fig. 7 MSA深度依赖与多Seed拆解](../attachments/Zotero/abramson2024Accurate/edf7_msa_depth_and_seeds.webp)

- **Extended Data Fig. 7（MSA 深度与多 Seed 效应边界）**：
  - Panel a：单链蛋白 LDDT 随每残基中位有效序列数 $\log_{10}(N_{\text{eff}})$ 变化曲线显示，AF3 与 AF-M 2.3 对 MSA 深度的依赖趋势高度一致（当 $N_{\text{eff}} < 10$ 时精度均明显下降），但 AF3 在全谱段（尤其是极浅 MSA 区 $N_{\text{eff}} \approx 1$）稳定高于 AF-M 2.3。
  - Panel b（1 至 30 seeds 扫描，Recent PDB 低同源 <1,536 tokens）：`protein-intra`、`dna-intra`、`rna-intra`、`protein-dna`、`protein-rna`、`protein-ligand` 以及非抗体 `protein-protein (antibody=False)` 在 1–30 seeds 范围内几乎是一条水平线，**唯有 `protein-protein (antibody=True)` 呈现显著陡峭爬升**！

---

## 四、核心基准定量总表（完整转写自 Extended Data Table 1）

> [!info] 评估协议与数据严密性说明
> - **Recent PDB 评估集**：共 **8,856 个** 2022-05-01 至 2023-01-12 发布的复合物（<5,120 tokens），低同源过滤标准为与训练集最大序列一致性 $\le 40\%$（双链界面则要求两链不能同时与同一训练复合物的两链一致性 >40%），排除结晶助剂与短肽（<16 aa）。
> - **统计口径**：除蛋白-抗体界面采用 **1,000 个模型种子**（AF3 每种子 5 个扩散样本）选优外，其余默认采用 **5 个模型种子 × 5 个扩散样本 = 25 个候选结构** 按置信度排序取 Top-1。核酸 LDDT 包含半径为 **30 Å**（蛋白为 **15 Å**）。

| 任务类别 | 数据集 | 评估指标 | 备注 / 条件 | 方法 | 样本数 $N$ | 均值（Mean） | 95% 置信区间 |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Ligands** | PoseBusters V1 | % RMSD < 2 Å | 纯盲预测（无真值结构） | RoseTTAFold All-Atom | 427 | 42.0 | 37.2 – 46.8 |
| | | | 纯盲预测（无真值结构） | **AF3 (2019 cutoff)** | 428 | **76.4** | 72.1 – 80.3 |
| | | | 给定真值 Holo 蛋白结构 | EquiBind | 428 | 2.6 | 1.3 – 4.6 |
| | | | 给定真值 Holo 蛋白结构 | TankBind | 428 | 15.0 | 11.7 – 18.7 |
| | | | 给定真值 Holo 蛋白结构 | DiffDock | 428 | 37.9 | 33.2 – 42.6 |
| | | | 指定口袋残基（6 Å） | Vina on AF-M 2.3 | 428 | 13.1 | 10.0 – 16.7 |
| | | | 指定口袋残基 + Holo | DeepDock | 428 | 17.8 | 14.3 – 21.7 |
| | | | 指定口袋残基 + Holo | Uni-Mol | 428 | 22.9 | 19.0 – 27.2 |
| | | | 指定口袋残基（无 Holo） | UMol | 428 | 45.0 | 40.3 – 49.9 |
| | | | 指定口袋残基 + Holo | Gold | 428 | 51.2 | 46.3 – 56.0 |
| | | | 指定口袋残基 + Holo | Vina | 428 | 52.3 | 47.5 – 57.2 |
| | | | 指定口袋残基 + Holo | Uni-Mol Docking V2 | 428 | 77.6 | 73.3 – 81.4 |
| | | | 指定口袋残基（无 Holo） | **AF3 (2019) pocket specified** | 428 | **90.2** | 87.0 – 92.8 |
| **Ligands** | PoseBusters V2 | % RMSD < 2 Å | 纯盲预测（移除晶体接触） | **AF3 (2019 cutoff)** | 308 | **80.5** | 75.6 – 84.8 |
| | | | 给定真值 Holo 蛋白结构 | EquiBind / TankBind / DiffDock | 308 | 1.9 / 15.9 / 38.0 | — |
| | | | 指定口袋残基 + Holo | Gold / Vina | 308 | 58.1 / 59.7 | 52.4–63.7 / 54.0–65.3 |
| | | | 指定口袋残基（无 Holo） | **AF3 (2019) pocket specified** | 308 | **93.2** | 89.8 – 95.7 |
| **Nucleic Acids** | Recent PDB | iLDDT | Protein-RNA (<1,000 aa/nt) | RoseTTAFold2NA / **AF3** | 25 | 19.0 / **39.4** | 15.6–23.2 / 28.5–51.9 |
| | Recent PDB | iLDDT | Protein-dsDNA (<1,000 aa/nt) | RoseTTAFold2NA / **AF3** | 38 | 28.3 / **64.8** | 20.7–37.5 / 56.4–71.7 |
| | CASP15 RNA | RNA LDDT | 纯 AI vs. 含人工专家干预 | RF2NA / **AF3** / AIchemy_RNA2 (human) | 8 | 35.5 / **47.3** / 54.5 | 28.3–43.8 / 41.7–55.2 / 45.3–62.4 |
| **Covalent Mod.** | Recent PDB | % RMSD < 2 Å | Bonded ligands（高质量） | **AF3** | 66 | **78.5** | 68.3 – 86.2 |
| | Recent PDB | % RMSD < 2 Å | 糖基化：高质量单残基 / 全质量单残基 / 全质量多残基 | **AF3** | 28 / 167 / 131 | **72.1** / 46.0 / 42.4 | 53.1–85.7 / 40.0–52.1 / 35.4–49.3 |
| | Recent PDB | % RMSD < 2 Å | 修饰残基总计 / 蛋白 / DNA / RNA | **AF3** | 154 / 40 / 91 / 23 | **59.9** / 51.0 / 68.6 / 40.9 | 52.4–67.0（总计） |
| **Proteins** | Recent PDB | % DockQ > 0.23 | All Protein-Protein（低同源） | AF-M 2.3 / **AF3** | 1,064 | 67.5 / **76.6** | 64.7–70.1 / 74.0–78.9 |
| | Recent PDB | % DockQ > 0.23 | **Protein-Antibody（1,000 seeds）** | AF-M 2.3 / **AF3** | 65 | 29.6 / **62.9** | 19.6–40.4 / 51.4–73.5 |
| | Recent PDB | LDDT | Protein Monomers（低同源） | AF-M 2.3 / **AF3** | 338 | 85.5 / **86.9** | 84.7–86.1 / 86.2–87.6 |

---

## 五、抗体-抗原多随机种子采样机制与干实验过滤实战启示

![抗体-抗原多随机种子扩散采样与 ipTM 排序原理图](../attachments/Zotero/abramson2024Accurate/concept_4_antibody_multiseed_ranking.webp)

> [!tip] 原理插图导读：为什么“多 Seed + ipTM 排序”能让抗体-抗原预测脱胎换骨？
> 在所有蛋白质相互作用中，**抗体-抗原（以及纳米抗体 VHH-抗原）**是最臭名昭著的硬骨头。本图从物理能量面与算法采样机制两层剖析了 AF3 的突破逻辑：
> 1. **无跨链共进化信号（左）**：抗体 CDR 环由体细胞高频突变产生，与抗原之间不存在跨物种协同进化，因此 MSA 无法配对（unpaired），导致能量地貌极其崎岖，遍布大量虚假局部极小值（false local minima）。
> 2. **多随机种子独立采样（中）**：单次推理极易陷入错误表位的局部陷阱；通过并行运行 10 至 1,000 个独立 **Model Seeds**（每个种子驱动 Pairformer/Diffusion 探索不同的构象盆地），再结合校准极佳的 **protein-protein ipTM**（以及界面 PAE）进行打分排序，可以将真正落在天然 CDR-表位深谷里的构象精准捞出。
> 3. **陡峭的精度扩展曲线（右）**：AF3 凭借更强的物理/化学界面建模能力，随种子数增加准确率一路飙升至 **62.9%**（AF-M 2.3 仅停留在 29.6%），这表明 **AF3 正在学会脱离 MSA、直接依赖物理化学互补性识别抗体-抗原界面**。

### 对蛋白质设计与干实验过滤（In Silico Filtering）的直接指导价值

结合 AF3 的能力边界与局限性，在构建现代化“设计 → 干实验筛选”流水线时，应遵循以下工程铁律：
1. **分场景配置采样预算**：对于常规蛋白单体、蛋白-配体或普通蛋白-蛋白二聚体，默认 **5 seeds × 5 diffusion samples = 25** 已接近精度天花板（Extended Data Fig. 7b）；但对于 **抗体/纳米抗体-抗原** 或无共进化的从头设计（*de novo* binder）复合物，**务必增大独立 Model Seeds 数量**（而非仅增加单种子的 diffusion samples），并以 `chain pair ipTM` 与界面 `PAE` 作为核心排序与过滤指标。
2. **明确纳入共价修饰与关键辅因子**：Extended Data Fig. 6 证明，忽略磷酸化可导致结合界面 RMSD 从 0.42 Å 恶化至 9.71 Å（PDB 7US1）或从 2.10 Å 恶化至 10.26 Å（PDB 7Z1K）；在预测受糖基化、磷酸化、金属离子或小分子辅因子调控的靶点时，必须将它们一并输入 AF3 联合建模。
3. **警惕四大结构审计红线**：
   - **手性核查**：对含手性中心的小分子配体，必须运行 RDKit / PoseBusters 手性校验（防范 4.4% 残留手性反转）；
   - **空间碰撞检查**：对超过 2,000 残基且含 >100 nt 核酸的超大复合物，必须核查跨链原子重叠（clash）；
   - **动态构象慎用**：切勿将 AF3 多采样直接等同于 apo/holo 变构系综（如 Cereblon 案例），变构/动态验证仍需结合分子动力学模拟（MD）或 MSA 子采样（MSA subsampling）策略；
   - **无序区判读**：遇到低 pLDDT（<50）的短孤立螺旋，需警惕其为扩散残余幻觉，应结合 RASA 与序列无序预测交叉验证。

> [!warning] 代码与可用性局限（原论文发表时披露）
> 本论文发表时（2024 年 5 月）声明 **Code is not provided**，仅提供非商业在线服务 `https://www.alphafoldserver.com`（且对可用配体和共价修饰设有限制），同时在 Supplementary Information 中公开了全部伪代码（Supplementary Algorithms 1–31）。
> `[背景补充]` *注：在学术界强烈呼吁后，Google DeepMind 于 2024 年 11 月正式开源了 AlphaFold 3 的推理代码与学术权重（非商业许可），同时社区也涌现了 Protenix、Boltz-1、Chai-1 等完全开源的 AF3 架构复现与衍生生态，极大推动了全原子生物分子设计的普及。*

---

## 六、精读自测题（点击折叠块核对答案）

> [!question] Q1：为什么 AlphaFold 3 能够同时取消“氨基酸刚体帧 + 侧链扭转角参数化”和“立体化学违反损失（violation loss）”？
> > [!success]- 点击查看参考答案
> > **核心原因有二**：
> > 1. **生成式分布 vs. 确定性均值**：AF2 是确定性回归模型，面对不确定构象时会输出多个构象的几何平均（导致键长畸变），因此必须靠刚体帧、扭转角和 violation loss 强制物理合法性；AF3 的扩散模型学习的是条件概率分布，单次采样会落入具体模态，局部键几何天然锐利。
> > 2. **多尺度去噪机制**：扩散过程在低噪声尺度（small noise）下迫使网络专注学习极局域的立体化学（键长、键角、平面性），在高噪声尺度下学习全局折叠，从而在无需氨基酸专属几何硬编码的前提下，自然泛化至任意小分子、核酸和共价修饰。

> [!question] Q2：在 AlphaFold 3 中，为什么无法直接照搬 AF2 的方式来训练 Confidence Module（pLDDT / PAE / PDE）？作者是如何解决的？
> > [!success]- 点击查看参考答案
> > 因为常规扩散训练每次只做**单步去噪**（输入为加噪的真实坐标），并不从纯噪声生成完整的端到端预测结构，因此无法直接测量模型推理时的真实全结构误差。
> > **解法**：在训练期引入 **Mini-Rollout**（Fig. 2c）——调用共享权重的 Diffusion Module，用较大步长执行 **20 步完整推理去噪**生成一个完整预测结构；随后通过 **Stop Gradient** 阻断梯度，利用该预测结构完成对称链/配体的真值置换（Permute ground truth），再计算真实误差指标来监督 4 层 Confidence Module。

> [!question] Q3：扩散模型在固有无序区（IDR）为什么容易产生“幻觉螺旋”？Cross-distillation 带来了多大的定量改善？
> > [!success]- 点击查看参考答案
> > **成因**：PDB 训练集中绝大多数解析结构都是有序二级/三级结构，生成式扩散模型因此带有强烈的“结构化先验”，会在缺乏稳定折叠信号的无序区编造看似合理的紧致螺旋团块。
> > **解法与定量改善**：用非生成式的 **AlphaFold-Multimer v2.3** 预测大量含无序区结构（呈现伸展丝带环）作为交叉蒸馏数据加入训练集，并在排序公式中加入鼓励更高溶剂可及表面积（SASA）的项。在 CAID 2 低同源无序基准（151 个蛋白）上，基于 RASA 的无序预测 ROC AUC 从无交叉蒸馏时的 **0.67** 飙升至 **0.95**（超过 AF-M 2.3 的 0.94）。

> [!question] Q4：在 PoseBusters V1/V2 蛋白-配体基准测试中，AF3 相比经典对接工具（Vina）与深度学习对接工具（DiffDock、RFAA）的核心优势是什么？它还残留哪项明显的物理缺陷？
> > [!success]- 点击查看参考答案
> > **核心优势**：
> > 1. **无需泄露真实蛋白结构与口袋即可完胜**：在 PoseBusters V1 上，纯盲预测的 AF3 (2019 cutoff) 达到 **76.4%**（RMSD < 2 Å），大幅超越依赖真实 holo 蛋白与口袋信息的 Vina（52.3%，$p = 2.27 \times 10^{-13}$）和同类盲预测模型 RoseTTAFold All-Atom（42.0%，$p = 4.45 \times 10^{-25}$）。
> > 2. **极高的物理合理性（PB-valid）**：在 PoseBusters V2 中，AF3 盲预测 **80.5%** 达标且 **73.1%** 同时通过全部 PoseBusters 物理检验（指定 6 Å 口袋后高达 **93.2% / 84.4%**），而 DiffDock 虽有 38.0% 达到 RMSD < 2 Å，通过 PB-valid 的仅 **12.7%**。
> > **残留缺陷**：尽管输入提供了手性参考构象并在排序公式中施加了 $\div 100$ 惩罚，AF3 在 PoseBusters 上仍残留 **4.4%** 的**四面体手性违反率**（如 PDB 7CTM 中将 $\beta$-D-葡萄糖醛酸误预测为 $\alpha$-D-葡萄糖醛酸）。

> [!question] Q5：为了提升抗体-抗原复合物的预测准确率，应该增加“每个种子的扩散采样数（diffusion samples）”还是增加“独立模型种子数（model seeds）”？为什么？
> > [!success]- 点击查看参考答案
> > 必须增加**独立模型种子数（Model Seeds）**，而非仅仅增加单种子内的扩散采样数。
> > 论文（Page 9 与 Fig. 5a）明确对比了每种子 1 个扩散样本 vs. 5 个扩散样本，发现结果无显著差异；而将独立 Model Seeds 从 5 个增至 1,000 个（结合 `protein-protein ipTM` 排序）后，低同源抗体-抗原预测正确率（DockQ > 0.23）显著跃升至 **62.9%**（$p = 2.0 \times 10^{-5}$），极高精度率（DockQ > 0.8）亦显著提升（$p = 0.009$）。这说明关键瓶颈在于主干 Trunk 对无共进化界面的多模态构象探索，不同 Model Seeds 才能让网络跳出局部极小值。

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
