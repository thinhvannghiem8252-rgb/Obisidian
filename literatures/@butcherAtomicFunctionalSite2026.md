---
title: Atomic functional site scaffolding in biopolymers with RFdiffusion3
aliases:
- RFdiffusion3 2026 Science 原文精读
- Butcher 2026 RFdiffusion3
tags:
- Literature/ProteinDesign
- AllAtomDiffusion
- BiopolymerDesign
- EnzymeDesign
- RNADesign
- Metalloprotease
- Phosphotriesterase
- Science2026
- Literature/GeneEditing
authors:
- Jasper Butcher
- Rohith Krishna
- Raktim Mitra
- Seth M. Woodbury
- Donghyo Kim
- Rafael I. Brent
- Yanjing Li
- Nathaniel Corley
- Andrew Favor
- Anqi Chen
- Paul T. Kim
- Jonathan Funk
- Gabriela Bastidas Reinoso
- Kejia Wu
- Aiko Muraishi
- Helen E. Eisenach
- Saman Salike
- Simon Mathis
- Tuscan Rock Thompson
- Antonia Ruder
- Enisha Sehgal
- Andrew Kubaney
- Jie Chen
- Yuliya Politanska
- Brian Coventry
- Odin Zhang
- Florence J. Hardy
- Bo Qiang
- Kieran Didi
- Maxwell Kazman
- Lars L. Schaaf
- Frank DiMaio
- David Baker
journal: Science
year: 2026
published: '2026-11-26'
doi: 10.1126/science.aeh2982
status: 精读完成
related:
- '[[@watson2023Novo]]'
- '[[@krishna2024Generalized]]'
- '[[@ahern2026Atomlevel]]'
- '[[@dauparas2025Atomic]]'
- '[[@abramson2024Accurate]]'
- '[[@geffner2025Proteina]]'
- '[[@lauko2025Computational]]'
collections:
- 从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: butcherAtomicFunctionalSite2026
zotero-key: 32TPQ9LQ
zotero_uri: zotero://select/library/items/32TPQ9LQ
---

# Atomic functional site scaffolding in biopolymers with RFdiffusion3

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/32TPQ9LQ)
> - **PDF 附件**：[science.aeh2982.pdf](zotero://open-pdf/library/items/S5CGRCNR) · [Butcher 等 - 2026 - Atomic functional site scaffolding in biopolymers with RFdiffusion3.pdf](zotero://open-pdf/library/items/S5CGRCNR)
> - **Citekey**：`@butcherAtomicFunctionalSite2026`
> - **统一开源生态**：Rosetta Commons Foundry（`https://github.com/RosettaCommons/foundry` · 数据构建引擎 AtomWorks · 本作实验流水线 `https://github.com/baker-laboratory/Metallohydrolase_Enzyme_Design`）
> - **核心关联**：[[@ahern2026Atomlevel|RFdiffusion2 (Nat Methods 2026)]] · [[@abramson2024Accurate|AlphaFold 3 (Nature 2024)]] · [[@dauparas2025Atomic|LigandMPNN (Nat Methods 2025)]]
> - **基因编辑专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|第 5 类：AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 文献核心档案与一句话定位
> - **标题**：*Atomic functional site scaffolding in biopolymers with RFdiffusion3*
> - **作者与单位**：Jasper Butcher, Rohith Krishna*, Raktim Mitra, Seth M. Woodbury, Donghyo Kim, Rafael I. Brent, Yanjing Li, Nathaniel Corley 等（共 32 位作者，David Baker* 领衔），华盛顿大学蛋白质设计研究所（IPD, University of Washington）
> - **发表信息**：*Science*，First Release: 2026 年 10 月 15 日（投稿 2026-03-19，接收 2026-10-07），DOI: `10.1126/science.aeh2982`
> - **开源代码与数据**：训练/推理代码与权重托管于 [Rosetta Commons Foundry](https://github.com/RosettaCommons/foundry)（基于 AtomWorks 框架）；金属水解酶设计与湿实验数据托管于 [Metallohydrolase_Enzyme_Design](https://github.com/baker-laboratory/Metallohydrolase_Enzyme_Design) 与 Dryad (`10.5061/dryad.r7sqv9sv6`)
> - **一句话核心突破**：RFdiffusion3（RFD3）彻底抛弃了前两代依赖沉重预训练结构预测主干（RoseTTAFold / RFAA 3D Track）的历史包袱，构建了**首个从零训练的 168M 参数轻量级非等变全原子稀疏 U-Net 扩散架构**，在实现**约 10 倍推理加速**的同时，以统一的**原子级条件化原语**原生横跨蛋白质、RNA、DNA、小分子与金属离子五大模态；计算基准全面超越 RFD1/RFD2/RFDpoly/BoltzGen，并在湿实验中零优化（zero-shot）设计出含**翻译后氨甲酰化赖氨酸双锌活性中心**的全新磷酸三酯酶（ZAPP-1/2）与高效特异切割人类转甲状腺素蛋白（TTR）淀粉样纤维表位的从头锌金属蛋白酶（TTRg11，$k_{\text{cat}}/K_M = 1100\ \text{M}^{-1}\text{s}^{-1}$）。

> [!warning] 文献范围与科研诚信声明
> 本精读笔记严格依据目标 PDF 全文（共 18 页，含正文、参考文献及 4 幅主图与完整图注）撰写。该 *Science* First Release 版本将详细的 **Materials and Methods、补充图 Figs. S1–S21、补充表 Tables S1–S13 与 Data S1** 托管于期刊在线 Supplementary Materials 中，未附于 18 页主文 PDF 内。凡主文未披露的具体超参数、损失函数权重或未包含的实验表征，本文均严格标注为**“原文未报告”**；所有为辅助理解而引入的结构生物学或深度学习通用背景知识均明确标注 **`[背景补充]`**。

## 1. 研究背景与核心科学问题：为什么必须走向“原生全原子扩散”？

### 1.1 物理与工程直觉：从“只搭毛坯房骨架”到“原子级精装同步施工”

在生物大分子的世界里，真正执行催化、结合与分子识别的从来不是粗粒度的骨架线条，而是精确到**亚埃级（$< 1\text{ Å}$）的单个原子坐标**——例如酶活性中心里金属离子的配位几何、亲核试剂与过渡态之间的氢键供体/受体方向、RNA 假结中的非经典碱基配对边缘，以及配体疏水基团与极性离去基团的溶剂暴露差异。

然而，过去的深度生成式蛋白质设计模型面临着三重根深蒂固的“历史包袱”：

1. **骨架与侧链割裂（Backbone-Only Bottleneck）**：第一代 RFdiffusion（RFD1，Watson et al., *Nature* 2023）仅在蛋白质主链刚体帧 $SE(3)$ 空间内扩散，完全看不见侧链原子、核酸或小分子。设计酶或小分子结合蛋白时，模型只能盲目猜测骨架，再指望下游逆向折叠（ProteinMPNN）恰好塞进正确的催化侧链——在多岛（multi-island）活性位点任务中成功率断崖式下跌。
2. **沉重预训练主干与流匹配妥协（Heavy Backbone & Hybrid Patchwork）**：第二代 RFdiffusion2（RFD2，Ahern et al., *Science* 2026）与 RFdiffusion-AllAtom（RFAA）通过微调庞大的预训练结构预测网络（RoseTTAFold-AllAtom 的 3D 等变轨道）引入了小分子与末端功能原子（tip atoms）流匹配。但 RFD2 仍只对骨架刚体帧和催化残基侧链进行混合表示（其余非催化残基的侧链在扩散中不可见），导致生成结构频繁出现**侧链空间碰撞或非天然扭转角（rotamer strain）**，且受限于庞大的等变 3D 轨道与全对注意力，推理极其缓慢（400 残基需超过 200 秒/设计）。
3. **跨模态割裂**：以往蛋白结合体、小分子结合体、核酸设计与酶活性位点支架化需要完全不同的专用模型与脚本，无法在同一个生成框架内协同设计蛋白-RNA 复合酶（如 RNase P）或同时施加氢键、埋藏度与对称性约束。

### 1.2 RFdiffusion 家族三代演进全景对比

![RFdiffusion 家族三代演进全景对比](../attachments/Zotero/butcherAtomicFunctionalSite2026/concept1_rfd_evolution.webp)

> [!tip] 原理插图导读：RFdiffusion 家族的三次范式跃迁
> 上图对比了 Baker 实验室三代扩散模型的底层表征、网络骨架与能力边界：
> - **RFD1（2023）**：基于预训练 RoseTTAFold 的 $SE(3)$ 残基骨架刚体帧扩散，仅覆盖蛋白质主链，无法感知催化侧链原子与配体细节。
> - **RFD2（2026）**：基于沉重的 RoseTTAFold-AllAtom（RFAA），引入流匹配与催化残基末端原子（tip atoms）索引无关支架化，但非活性位点残基仍缺失原子表征，推理速度最慢且仅限蛋白质体系。
> - **RFD3（2026）**：**彻底告别预训练预测网络包袱**，采用从零训练的 AF3 启发式非等变全原子稀疏 U-Net（168M 参数），在统一坐标系中同步扩散蛋白质（14 原子/残基）、核酸（最高 23 原子/核苷酸）及小分子的所有重原子，实现 **~10 倍推理加速**与跨模态原子级功能原语控制。

| 对比维度 | RFdiffusion1 (2023) | RFdiffusion2 (2026) | RFdiffusion3 (2026, 本文) |
| :--- | :--- | :--- | :--- |
| **底层表示空间** | 残基骨架刚体帧 $SE(3)$ | 骨架帧 + 催化残基侧链/末端原子（非催化侧链缺失） | **全原子三维欧氏坐标（Free-atom $\mathbb{R}^{3N}$）** |
| **模型主干与初始化** | 微调预训练 RoseTTAFold（等变 3D Track） | 微调预训练 RoseTTAFold-AllAtom（沉重等变主干） | **从零训练的轻量级非等变稀疏 U-Net（168M 参数）** |
| **原子级表征粒度** | 仅主链（N, Cα, C） | 主链 + 固定原子/催化侧链 | 蛋白 14 原子/残基；核酸+蛋白统一模型最高 23 原子/残基 |
| **支持生物大分子模态** | 仅蛋白质 | 蛋白质 + 小分子/催化原子 | **蛋白质、RNA、DNA、小分子、共价修饰、金属离子** |
| **推理耗时（400 残基，A6000）** | ~140 s/设计（见 Fig. 1D） | ~230 s/设计（见 Fig. 1D） | **~11.5 s/设计（比前代快约 10 倍，比 BoltzGen 快 >2 倍）** |
| **序列协同生成能力** | 仅生成骨架，依赖 ProteinMPNN | 仅生成骨架+局部催化侧链，依赖 LigandMPNN | **同步生成结构与序列**（RNA 可直接折叠；蛋白可进一步用 MPNN 优化） |
| **核心原子级条件原语** | 连续残基骨架 motif | 非索引末端原子（unindexed tip atoms） | 非索引任意原子固定、氢键供/受体、原子级 RASA、质心/原点、碱基配对、对称性、CFG |

## 2. 核心架构解析：168M 参数轻量级全原子稀疏 U-Net

### 2.1 全原子张量表征与“虚拟原子”编码技巧

**物理直觉**：如果在扩散初始阶段（$t=100$，纯高斯噪声）模型还不知道第 $i$ 个位置最终会变成甘氨酸（仅 4 个主链原子）还是色氨酸（14 个重原子），那么神经网络的输入张量维度该如何固定？

RFdiffusion3 给出了极其优雅的工程方案——**固定最大原子槽位 + 虚拟原子填充（Virtual Atom Padding）**：

1. **蛋白质模型（14 原子/残基）**：每个氨基酸固定分配 **4 个主链原子 + 10 个侧链原子 = 14 个原子槽位**（对应 20 种天然氨基酸中重原子最多的色氨酸 Trp）。对于侧链少于 10 个重原子的氨基酸，多余的虚拟原子被直接放置在 $C_\beta$ 坐标上（甘氨酸则与主链对齐，`[背景补充]` 该思路源自 AlphaFold2 的 `atom14` 紧凑表征，但 RFD3 将其直接用于坐标空间的自由原子扩散）。
2. **统一核酸-蛋白模型（最高 23 原子/残基）**：RNA 核苷酸包含 **12 个磷酸-核糖骨架原子**，DNA 包含 **11 个磷酸-脱氧核糖骨架原子**，加上最多 **11 个碱基重原子**，因此在统一全模态模型中将每个 token 的最大原子槽位扩展至 **23 个原子**。
3. **等构残基/碱基的去歧义设计（Isosteric Disambiguation）**：半胱氨酸（Cys）与丝氨酸（Ser）的重原子拓扑完全同构（仅硫原子 S 与氧原子 O 之别），胞嘧啶（C）与尿嘧啶（U）的碱基骨架同样高度同构。如果仅凭原子坐标几何位置，全原子扩散模型可能难以区分它们。RFD3 为同构残基与碱基分配了**互不相同的虚拟原子索引（distinct virtual atom indices）**作为填充槽位，使模型在纯坐标扩散过程中即可明确识别化学身份并实现序列-结构共设计（co-design）。

### 2.2 为什么能比前代快 10 倍？架构瘦身与稀疏局部注意力

**工程直觉**：AlphaFold3（AF3，约 350M 参数）之所以计算沉重，主要因为其 48 层 Pairformer 包含复杂度为 $O(L^3)$ 的**三角乘法更新（Triangle Multiplicative Update）**和**三角自注意力（Triangle Attention）**；而如果直接在全原子层面做全局自注意力，复杂度将达到灾难性的 $O(N_{\text{atom}}^2)$（一个 400 残基蛋白含 5600 个原子，注意力矩阵高达 $3.1 \times 10^7$ 项）。

RFdiffusion3 通过四项关键架构革新彻底打破了显存与算力瓶颈：

1. **极度轻量化的特征初始化器（Feature Initializer）**：将 AF3 的 48 层 Pairformer 剧烈压缩至仅 **2 层**，并且**完全移除三角乘法更新与三角注意力模块**。作者发现，在生成式扩散任务中，昂贵的全局几何一致性推理可以交给迭代去噪过程自身完成，无需在单步特征初始化中消耗 $O(L^3)$ 算力。
2. **三段式全原子稀疏 U-Net 扩散模块（168M 总参数）**：
   - **下采样层（Downsampling）**：**3 层 Atom Transformer**，采用**基于空间距离的稀疏局部注意力（Distance-based Sparse Local Attention）**——在加噪后的三维坐标中，每个原子只与空间上邻近的局部原子和残基进行注意力交互。这不仅将全原子注意力复杂度从 $O(N_{\text{atom}}^2)$ 压降至线性级 $O(N_{\text{atom}} \cdot k)$（`[背景补充]` $k$ 为局部近邻窗口大小；原文未报告具体 $k$ 值），还带来两大意外红利：迫使模型聚焦于真实的局部化学相互作用（氢键、范德华堆积），并显著抑制了过拟合与训练裁剪伪影（cropping artifacts）。随后通过受 Byte Latent Transformer（Ref. 24）启发的**交叉注意力下池化（Cross-Attention Down-Pooling）**，将局部原子特征加权汇聚为残基/核苷酸级别的 Token 特征。
   - **瓶颈层（Bottleneck）**：**18 层 Sparse Token Transformer**，在 Token 粒度上高效建模全局折叠拓扑、远程二级结构配对与多链组装关系。
   - **上采样层（Upsampling）**：通过 **Token 分裂交叉注意力上池化（Cross-Attention Up-Pooling by Token Splitting）** 将全局 Token 表征还原到原子轨道，再经由 **3 层 Atom Transformer** 预测全原子坐标更新 $\hat{\mathbf{x}}_0$。
3. **非等变自由原子扩散（Non-Equivariant Free-Atom Diffusion）**：彻底摒弃昂贵的 $SE(3)$ 球谐函数与等变消息传递（`[背景补充]` 如 SE(3)-Transformer / IPA），借鉴 AF3 范式采用标准非等变 Transformer 配合随机旋转平移数据增强，极大提升了 GPU Tensor Core 的硬件利用率。
4. **扩散步内循环（Diffusion-Step Recycling）**：受 AlphaFold Pairformer 循环机制启发，RFD3 在**每一个扩散去噪步内部引入 Recycling**（将当前步预测输出反馈回上采样/瓶颈前端再精修，见 Fig. 1C 蓝色虚线），在不增加任何可训练参数的前提下，为推理阶段提供了可灵活扩展的计算深度。

![RFdiffusion3 全原子稀疏 U-Net 混合注意力架构原理图](../attachments/Zotero/butcherAtomicFunctionalSite2026/concept2_rfd3_architecture.webp)

> [!tip] 原理插图导读：如何用 168M 参数规避 $O(N_{\text{atom}}^2)$ 显存爆炸？
> 上图直观拆解了 RFdiffusion3 的核心信息流：
> - 左侧展示 **2 层轻量级 Feature Initializer**（零三角更新）与 **3 层局部窗口 Atom Transformer** 如何把全原子交互限制在空间局部窗口内，彻底规避全连接原子注意力的平方爆炸。
> - 中部展示 **Cross-Attention Down-Pooling** 将原子信息压缩至 **18 层 Sparse Token Transformer** 瓶颈层，以极低显存完成长程拓扑推理。
> - 右侧展示 **Token-Splitting Up-Pooling** 与 **3 层输出 Atom Transformer** 重建精细三维原子坐标，并通过 **Diffusion-Step Recycling** 在推理时迭代打磨原子几何精度。

```mermaid
flowchart LR
    A["输入: 加噪全原子坐标 x_t 与原子/残基特征"] --> B["Feature Initializer (2层轻量模块, 无三角更新)"]
    A --> C["下采样: Atom Transformer (3层, 距离稀疏局部注意力)"]
    B --> C
    C --> D["Cross-Attention Down-Pooling (原子特征 -> Token特征)"]
    D --> E["瓶颈层: Sparse Token Transformer (18层, 全局拓扑建模)"]
    E --> F["Cross-Attention Up-Pooling (Token分裂 -> 原子轨道)"]
    C -->|"U-Net 跳跃连接"| F
    F --> G["上采样: Atom Transformer (3层, 坐标更新预测)"]
    G --> H["输出: 预测全原子结构 x_hat_0 与同步序列"]
    G -.->|"Diffusion-Step Recycling (推理步内循环精修)"| F
```

### 2.3 训练数据与分层课程训练策略

- **多模态训练语料**：利用 AtomWorks 管道整合截至 **2024 年 12 月**沉积于 PDB 的全部复合物结构（蛋白质-蛋白质、蛋白质-小分子、核酸、蛋白质-核酸、RNA-小分子），并融合高质量 **AlphaFold2（AF2）蒸馏结构**以及 **RoseTTAFold3（RF3）预测的 RNA 结构**以扩充核酸构象空间。
- **分层训练（Hierarchical Training）**：
  1. **第一阶段（通用预训练）**：在 AF2 蒸馏集 + PDB 全量数据上跨所有蛋白质任务预训练基础权重；
  2. **第二阶段（多模态微调）**：提高 DNA 结合、RNA 设计与蛋白-蛋白相互作用（PPI）样本比例进行联合微调；
  3. **专用 RNA 检查点**：针对核酸任务进一步训练了专用的 RNA 微调权重（RNA-tuned checkpoint）。
- **序列设计的模态差异**：RFD3 原生同时输出全原子坐标与序列。对于**蛋白质任务**，作者发现使用 **ProteinMPNN / LigandMPNN** 对生成的骨架和配体口袋进行序列重设计可进一步提升序列-结构一致性与成功率；而对于**RNA 任务**，RFD3 直接生成的 RNA 序列本身就具有极高的可折叠性，**无需任何外部逆向折叠模型即可直接使用**。
- **训练超参数透明度**：具体学习率、Batch Size、噪声调度方程 $\sigma(t)$ 参数与损失函数权重分布详见在线 Supplementary Materials，**原文主文未报告**。

## 3. 统一的原子级条件化原语（Atomic-Level Conditioning Primitives）

### 3.1 物理直觉：给生成模型一套“分子建筑师的精密施工指令”

在传统生成模型中，设计师往往只能下达粗放指令（例如“把第 45 号和第 112 号残基固定在这里”）。但真实的酶催化和核酸识别需要的是**物理化学语义级指令**——比如：“我不管这三个催化组氨酸分别位于序列的第几号位置，只要它们的咪唑环氮原子精确配位在这个 $\text{Zn}^{2+}$ 周围；同时，把底物的乙基严密埋在疏水口袋深处，但把硝基苯酚离去基团暴露在溶剂中，并在底物骨架上方补一条形成氢键的引导 $\beta$-链！”

RFdiffusion3 将这些复杂需求抽象为一套**统一的原子级条件化原语**，在同一模型内部无缝组合：

1. **非索引任意原子固定（Unindexed Atomic Motif Scaffolding）**：
   - **实现机制**：对于每一个需要支架化的催化残基（无论只固定 3 个末端原子还是整个侧链），模型在原子级 Transformer 输入中**额外追加一个仅包含这些固定原子的虚拟 Token**（见 Fig. 3B）。在训练时，模型学会将正在自由扩散的蛋白质或 RNA 链上的对应残基原子**精确重叠（overlap）**到这些额外固定原子 Token 的三维坐标上，而无需用户预先指定它们在序列中的索引编号或先后顺序！
2. **原子级相对溶剂可及表面积（Atom-Level RASA / Burial Conditioning）**：
   - 设计师可以对目标小分子或催化位点的**每一个单独原子**指定“埋藏（buried）”或“暴露（exposed）”状态。例如，在磷酸三酯酶设计中，要求底物对氧磷（Paraoxon）的两个乙基处于低 RASA（深埋口袋内提供结合能），而硝基苯酚离去基团处于高 RASA（朝向溶剂便于水解后快速释放）。
3. **氢键供体/受体几何约束（H-Bond Donor/Acceptor Status）**：
   - 在原子特征中显式标注特定原子作为氢键供体或受体的需求。在 RNA 适配体（AMP/FMN）设计中，仅需施加“埋藏 RASA + 50% 氢键条件化”，模型即可自动构筑高精度的配体氢键识别口袋。
4. **质心/原点坐标 Token 化（Origin / Center-of-Mass Tokenization）**：
   - 精确控制目标配体或结合界面在生成蛋白中的空间质心位置与取向。
5. **对称性（Symmetry）与核酸二级结构条件化**：
   - 原生支持点群对称性（如 $C_2$、$C_3$ 对称寡聚体与对称多聚酶）；
   - 对 RNA 支持 Token 级碱基配对矩阵条件化（三态编码：`Paired` 配对、`Unpaired` 非配对、`Mask` 掩码自由生成）以及抗无规卷曲标志（anti-loop conditioning flag）。
6. **无分类器引导（Classifier-Free Guidance, CFG）与步长缩放（Step Scale）**：
   - 通过调节引导强度 $\gamma_{\text{CFG}}$（Fig. 2D 测试了 $\gamma_{\text{CFG}} \in \{1, 1.5, 2, 2.5, 3\}$）与采样温度（step scale），可在“严格服从条件约束”与“结构多样性/天然度”之间实现连续平滑权衡。

![RFdiffusion3 原子级功能原语条件化控制原理图](../attachments/Zotero/butcherAtomicFunctionalSite2026/concept3_atomic_conditioning.webp)

> [!tip] 原理插图导读：原子级条件化原语如何同时攻克酶口袋与核酸识别？
> 上图展示了 RFD3 如何将四种原子级原语统一编码进同一个全原子扩散去噪过程：
> - **左上（非索引原子固定）**：无需预设残基序号，仅给定催化官能团的局部原子坐标，模型自动生长骨架并精确接驳；
> - **右上（氢键极性约束）**：在原子层面标注供体/受体向量，驱动蛋白质或 RNA 碱基边缘自动形成定向氢键网络；
> - **左下（原子级 RASA 埋藏度）**：对同一小分子的不同官能团实施差异化埋藏/暴露控制，兼顾高亲和力结合与产物释放；
> - **右下（对称性与多模态协同）**：同步兼容 $C_2/C_3$ 对称组装与蛋白-核酸-金属离子杂合体系。

## 4. 全文图表索引与逐图逐 Panel 深度解剖

### 4.1 全文主图与补充材料总索引

| 图号 | 页码 | 核心主题 | 关键定量发现与里程碑 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | p. 12 | 全原子自由扩散、多模态能力全景、轻量 U-Net 架构与推理速度基准 | 168M 参数，2 层 Feature Initializer + 3/18/3 稀疏 U-Net；A6000 上比 RFD1/RFD2 快 **~10×**，比 BoltzGen 快 **>2×** |
| **Fig. 2** | p. 13 | RNA 序列-结构共设计（Eterna OpenKnot、CFG 调控、非经典碱基配对与小分子适配体） | OpenKnot LDDT>0.9 达 **21/57**（RFDpoly 仅 10）；SW 碱基配对 AF3 复现率 **~50% vs 0%**；AMP/FMN 适配体 $\le 8\text{ Å}$ 通过率 **~25%** |
| **Fig. 3** | p. 14–15 | 全原子酶活性位点支架化基准（AME、6 残基理论酶、$C_2$ 对称酶与 RNase P 蛋白-RNA 杂合酶） | AME 41 项任务中 **37/41 (90%)** 击败 RFD2；4 类 6 残基理论酶 **4/4** 全面领先；**15/15** $C_2$ 对称酶求解；RNase P 插入 RMSD **0.36 Å** |
| **Fig. 4** | p. 16–17 | 湿实验验证：从头双锌氨甲酰化磷酸三酯酶（ZAPP-1–5）与抗 TTR 淀粉样纤维锌金属蛋白酶（TTRg11） | ZAPP-2 达 $k_{\text{cat}}/k_{\text{uncat}} = (5\pm 2)\times 10^5$；TTRg11 *in cis* 命中率 **56/96 (58.3%)**，*in trans* 零优化 $k_{\text{cat}}/K_M = 1100\pm 300\ \text{M}^{-1}\text{s}^{-1}$ |
| **Figs. S1–S21 / Tables S1–S13** | 在线补充材料 | 完整 Methods、蛋白/小分子结合体详细基准、质谱与动力学原始数据 | 本 18 页主文 PDF 未附，相关细节仅采信主文明确引述的定量结果 |

### 4.2 Figure 1 深度解剖：全原子自由扩散架构与 10 倍推理加速

![Figure 1: RFdiffusion3 全原子扩散轨迹、多模态设计全景、架构框图与推理耗时对比](../attachments/Zotero/butcherAtomicFunctionalSite2026/fig1_all_atom_architecture_speed.webp)

- **Panel A（全原子去噪轨迹）**：上方 $\mathbf{x}_t$ 展示从 $t=100$（完全无序的三维原子高斯点云）逐步收敛至 $t=0$（紧凑全原子复合物）的加噪输入；下方 $\hat{\mathbf{x}}_0$ 展示网络在每一步的实时去噪预测。可以看到早在 $t=50$ 时，蛋白质的 $\alpha$-螺旋与 $\beta$-折叠全局拓扑已初具雏形；到 $t=25$ 时，侧链原子云迅速坍缩至精细构象；至 $t=0$ 完成全原子结构定型。
- **Panel B（统一多模态设计能力全景）**：展示 RFD3 接收五类异构输入条件——结合靶标（Binder targets）、聚合物类型（Polymer type，蛋白/RNA/DNA 任意组合）、对称群（Symmetry Group，如 $C_3$）、活性位点原子集合（Active site）与配体 SMILES 字符串（Ligand SMILES）——并在同一框架下输出五大类功能分子：**蛋白质结合体、蛋白质-核酸复合物、对称寡聚体、从头酶与小分子结合蛋白**。
- **Panel C（168M 轻量稀疏 U-Net 架构）**：清晰呈现 2 层 Feature Initializer $\to$ 3 层 Atom Transformer（下采样）$\to$ 18 层 Token Transformer（瓶颈）$\to$ 3 层 Atom Transformer（上采样）的 U-Net 结构，右侧青色虚线标注了**步内 Recycling 循环**，末端同步输出三维全原子结构与氨基酸/核苷酸序列（`DIMQHVQNIDA...`）。
- **Panel D（推理耗时对数基准，NVIDIA A6000 GPU）**：横轴为残基长度（50、100、200、400，对数刻度），纵轴为单设计推理耗时（s/design，对数刻度）：
  - **RFD3（青色）**：50 残基约 **0.95 s**，100 残基约 **1.6 s**，200 残基约 **4.0 s**，400 残基约 **11.5 s**；
  - **BoltzGen（浅粉）**：50 残基约 **4.0 s**，100 残基约 **5.0 s**，200 残基约 **7.5 s**，400 残基约 **16 s**；
  - **RFD1（紫粉）**：50 残基约 **25 s**，400 残基约 **140 s**；
  - **RFD2（深蓝）**：50 残基约 **42 s**，400 残基约 **230 s**。
  - 结论：RFD3 在全长度尺度上比 RFD1/RFD2 快**约一个数量级（~10×，相对 RFD2 在 400 残基处加速达 ~20×）**，比同期全原子扩散模型 BoltzGen 快 **>2×**（典型长度下）。

### 4.3 Figure 2 深度解剖：无需外部逆向折叠的 RNA 序列-结构共设计

![Figure 2: RFdiffusion3 在 Eterna OpenKnot 假结、CFG 控制、非经典碱基配对与 RNA 适配体设计上的表现](../attachments/Zotero/butcherAtomicFunctionalSite2026/fig2_nucleic_acid_codesign.webp)

- **Panel A（OpenKnot 条件化范式）**：将 RNA 二级结构点括号表示 `((..))` 转化为 Token 级二维条件矩阵，每个碱基对位置编码为 `Paired`（青色）、`Unpaired`（浅黄）或 `Mask`（灰色），直接引导三维全原子 RNA 生成。
- **Panel B（Eterna OpenKnot 57 题基准：RFD3 vs RFDpoly）**：每个点代表一道谜题（5 次采样取最优，颜色映射长度 50–250 nt），横纵轴为 AF3 重折叠 LDDT。绝大多数点位于对角线上方，表明 RFD3 系统性碾压基于 RFAA 的 RFDpoly：
  - **高置信折叠（LDDT > 0.9）**：RFD3 攻克 **21 道谜题**，RFDpoly 仅 **10 道**（翻倍以上）；
  - **高精度结构匹配（RMSD < 4 Å）**：RFD3 攻克 **9 道**，RFDpoly 仅 **5 道**。
- **Panel C（非 PDB 高阶假结展示）**：展示两道不存在于 PDB 训练集中的复杂假结（pseudoknot）设计结构（蓝色）与 AF3 预测结构（灰色）高度重合——**二阶假结 W05（RMSD = 1.94 Å）**与极高难度的**三阶假结 P08（RMSD = 3.98 Å）**。
- **Panel D（CFG 引导强度 $\gamma_{\text{CFG}}$ 权衡曲线）**：当 $\gamma_{\text{CFG}}$ 从 1 增至 3 时，二级结构加权 F1 服从度（Condition adherence，上图）单调稳步上升并突破 RFDpoly 中位数（虚线），而同时三维折叠质量 LDDT（下图）保持平稳、**未出现质量退化**。
- **Panel E & F（非经典 Leontis-Westhof 碱基配对的物理保真度）**：RNA 复杂三维折叠高度依赖 Watson-Crick（W）、Hoogsteen（H）与糖环边缘（S）之间的非经典氢键配对。Panel E 展示 RFD3 设计的 SW、HS、HW 非经典碱基对与 AF3 预测在原子与氢键层面严丝合缝；Panel F 定量对比显示（经 DSSR v1.7.8 鉴定），RFD3 生成的五类非经典碱基对在 AF3 中的复现率全面吊打 RFDpoly——尤其是 **SW 配对约 50% vs 0%**、**HW 配对约 33% vs 0%**，HS（~47% vs ~16%）、SH（~47% vs ~15%）和 WH（~42% vs ~26%）均大幅领先。
- **Panel G & H（小分子 RNA 适配体从头设计：AMP 与 FMN）**：针对 40–50 nt RNA 适配体（每种配体 $n = 1200$ 个设计，施加配体埋藏 RASA + 50% 氢键条件化），Panel G 展示三茎拓扑的 **AMP 适配体（配体 RMSD = 2.99 Å）**与 **FMN 适配体（2.52 Å）**及其精细氢键口袋；Panel H 统计显示两类配体在 **$\le 4\text{ Å}$ 严格阈值下通过率约 1%**，在 **$\le 8\text{ Å}$ 阈值下通过率达 ~25%（AMP ~24%，FMN ~30.5%）**（原文指出 AF3 自身在天然 RNA-配体复合物上的多样本预测中位配体 RMSD 方差就高达 ~3.42 Å，说明该计算通过率已接近预测器分辨率上限）。

### 4.4 Figure 3 深度解剖：全原子酶活性位点支架化与跨模态催化

![Figure 3: RFdiffusion3 全原子酶活性位点支架化轨迹、AME 基准、6 残基理论酶、C2 对称酶与 RNase P 杂合重构](../attachments/Zotero/butcherAtomicFunctionalSite2026/fig3_enzyme_design_benchmarks.webp)

- **Panel A（半胱氨酸水解酶催化四联体去噪过程）**：展示包含 Asp-His-Cys-Gln 催化基团与底物的活性位点如何从 $t=100$ 的初始原子云，经由 $t=30, 20, 10$ 逐步长出完美包围并固定催化原子的三维蛋白质骨架（$t=0$），整个过程所有侧链原子均实时参与空间排斥与堆积。
- **Panel B（RFD2 vs RFD3 架构机制核心差异）**：直观解释为什么 RFD3 能在酶设计上大幅超越 RFD2：
  - **RFD2（上）**：仅扩散残基骨架 $\mathbf{x}_t$（长度 $l$）与局部 motif 侧链 $\mathbf{s}_t$，末端原子 $\mathbf{c}$ 与主体蛋白非催化侧链之间缺乏全原子排斥感知，导致生成的催化侧链容易与周边骨架发生冲突或处于高能扭转角；
  - **RFD3（下）**：对全部 $l \times 14$ 个原子同步进行全原子扩散，将固定末端原子 $\mathbf{c}$ 作为独立条件 token 纳入原子级注意力，使催化残基与整个口袋微环境的侧链堆积从头到尾严格自洽。
- **Panel C（RFD2 vs RFD3 口袋氢键网络对比）**：在同一理论酶（theozyme）任务上，RFD3（青色）生成的口袋不仅完美维持设计氢键，且侧链构象舒展天然；RFD2（粉色）则更容易出现局部张力或偏离。
- **Panel D（AME 41 项酶基准：按残基岛数量分层）**：在源自 M-CSA 的 41 项酶支架化任务（每设计经 8 条 LigandMPNN 序列 + Chai-1 重折叠 $< 1.5\text{ Å}$ 判定）中，RFD3 在 **37/41（90%）** 任务上超越 RFD2。更重要的是，随着活性位点在序列上被拆分的**残基岛（Residue Islands）数量从 1 增至 6**，RFD1 在 2 岛即暴跌至 10%、3 岛归零；而 RFD3 的相对优势随难度飙升持续拉大（3 岛：~47% vs RFD2 ~27%；4 岛：~34% vs ~16%；5 岛：~17% vs ~8%；6 岛：~14% vs ~2%）。
- **Panel E（4 类高难度 6 催化残基理论酶设计规模对比）**：针对醛缩酶（Aldolase）、鸟氨酸脱羧酶（Decarboxylase）、糖苷酶（Glycosidase）与磷酸三酯酶（Phosphotriesterase）四大 6 残基活性中心：
  - **上图（AF3 重折叠 Motif RMSD < 1.25 Å 通过率）**：RFD3 在 **4/4 任务上全面碾压 RFD2**（磷酸三酯酶 ~3.9% vs ~0.3%，醛缩酶 ~2.4% vs ~0.3%，糖苷酶 ~1.5% vs ~0%，脱羧酶 ~0.18% vs ~0%）；
  - **下图（Dunbrack 骨架依赖型旋转异构体概率损失 Mean Rot. Prob. Loss）**：RFD3 的催化残基构象张力中位数在全部 4 类酶中均**低于天然蛋白参考线（虚线 = 1.0）**且显著低于 RFD2，证明全原子扩散彻底缓解了 RFD2 遗留的侧链 rotamer strain 顽疾。
- **Panel F（$C_2$ 对称酶支架化）**：在 15 项源自 AME 的 $C_2$ 对称酶任务（单亚基最多含 7 个催化残基）中，RFD3 成功求解 **15/15 全部任务**，图中展示代表作 M0643 的跨界面对称活性中心（设计结构与 AF3 预测叠加 RMSD 仅 **0.73 Å**）。
- **Panel G（蛋白-RNA 杂合催化体系：核糖核酸酶 P / RNase P 重构）**：源自天然 RNase P 全酶（PDB: 3Q1Q），同时施加非索引跨模态原子约束——4 个催化 RNA 核苷酸（A 链 49–52）、1 个支撑核苷酸（A 321）、3 个支撑蛋白残基（B 链 56–58）以及 12 个固定 RNA 底物核苷酸（C 链 1–4, 79–86）。在 100 个采样设计中（生成 50–80 nt 催化 RNA + 100–120 aa 蛋白辅因子），RFD3 成功同步生长出全新的催化 RNA 与辅因子蛋白，将天然杂合活性中心以 **0.36 Å 插入 RMSD** 精准嵌入全新复合物骨架。

### 4.5 Figure 4 深度解剖：两套颠覆性湿实验从头酶突破

![Figure 4: 湿实验验证——含翻译后氨甲酰化赖氨酸的双锌磷酸三酯酶（ZAPP-1–5）与特异性切割 TTR 淀粉样表位的从头锌金属蛋白酶（TTRg11）](../attachments/Zotero/butcherAtomicFunctionalSite2026/fig4_wetlab_pte_ttr_protease.webp)

Figure 4 分为两大独立湿实验战役：上半部分（Panels A–I）为**双锌氨甲酰化磷酸三酯酶（ZAPP 系列）**，下半部分（Panels J–P）为**靶向人类转甲状腺素蛋白（TTR）淀粉样纤维表位的从头锌金属蛋白酶（TTRg 系列）**。

- **Panels A–C（ZAPP 体系设计原理与 ZAPP-1 结构模型）**：
  - 反应（Panel A）：有毒有机磷农药对氧磷（Paraoxon）水解生成 4-硝基苯酚（PNP，在 405 nm 处有特征吸收峰）。
  - 理论酶与原子条件化（Panel B）：6 个催化残基（4 个 His + 1 个 Asp/Glu 广义碱 + 1 个**翻译后自发氨甲酰化赖氨酸 $\text{Lys-CO}_2$**）精确桥连 **2 个 $\text{Zn}^{2+}$ 离子**与亲核氢氧根；利用原子级 RASA 条件化将对氧磷乙基埋藏、硝基苯酚离去基团暴露。
  - ZAPP-1 折叠（Panel C）：带盖环（lid loop）的全新螺旋束折叠，AF3 预测结构与设计骨架 $C_\alpha$ RMSD 仅 **0.53 Å**，活性中心 E92、H89、H93、K16、H133、H170 原子位置严丝合缝。
- **Panels D–F（ZAPP-1 机制验证：碳酸氢根依赖性与 6 点丙氨酸扫描）**：
  - 氨甲酰化机制（Panel D）：溶液中 $\text{HCO}_3^- \rightleftharpoons \text{CO}_2$ 快速可逆修饰赖氨酸 $\varepsilon$-氨基形成配位双锌的 $\text{Lys-CO}_2$。
  - 米氏动力学对比（Panel E）：加入 $\text{NaHCO}_3$ 时，$k_{\text{cat}} = 0.015 \pm 0.002\text{ s}^{-1}$（正文汇总均值 $0.015 \pm 0.003\text{ s}^{-1}$），$K_M = 7.8 \pm 1.8\text{ mM}$，$k_{\text{cat}}/K_M = 2.0 \pm 0.5\text{ M}^{-1}\text{s}^{-1}$（正文 $2.0 \pm 0.6$），相对非催化反应加速比 $k_{\text{cat}}/k_{\text{uncat}} = (3.1 \pm 0.9) \times 10^5$；**撤去碳酸氢根后，$k_{\text{cat}}$ 暴跌 11 倍**（降至 $0.0013 \pm 0.0001\text{ s}^{-1}$），$k_{\text{cat}}/K_M$ 下降 4 倍（降至 $0.52 \pm 0.14\text{ M}^{-1}\text{s}^{-1}$），且经三乙基氧鎓四氟硼酸盐乙基化 + ESI-MS 质谱直接确证了 K16 的氨甲酰化修饰！
  - 丙氨酸敲除实验（Panel F）：6 个设计催化残基的单个丙氨酸突变体（**H93A, H89A, K16A, H170A, H133A, E92A**）全部导致活性完全丧失或剧烈下降，铁证催化机制完全符合设计预期。
- **Panels G–I（第二轮 MACE 过渡态精修与 4 种全新骨架重排）**：
  - 利用机器学习力场 MACE 对 ZAPP-1 进行过渡态搜索精修理论酶后，第二轮筛选 192 个设计，深度表征的 Top 7 跨越 **4 种完全不同的全新蛋白质拓扑骨架（ZAPP-2 至 ZAPP-5）**。
  - Panel H 底部序列条带极其震撼：同一个 6 残基三维催化构型（`H1, H2, H3, H4, K, E`）在四个骨架中被安排在了截然不同的序列位置与线性排列顺序（例如 ZAPP-2 为 `H1-K-H3-H2-E-H4`，而 ZAPP-3 为 `H2-E-H4-H3-H1-K`），充分释放了**非索引原子支架化**的威力！
  - 最优变体 **ZAPP-2**（Panel I）催化常数进一步提升至 $k_{\text{cat}} = 0.023 \pm 0.006\text{ s}^{-1}$，$k_{\text{cat}}/K_M = 4 \pm 3\text{ M}^{-1}\text{s}^{-1}$，$k_{\text{cat}}/k_{\text{uncat}} = (5 \pm 2) \times 10^5$。
- **Panels J–L（靶向 TTR 淀粉样纤维表位的从头锌金属蛋白酶设计）**：
  - 医学靶点（Panel J）：人类转甲状腺素蛋白（TTR, UniProt P02766）淀粉样纤维核心（PDB: 8GBR）中最长的 $\beta$-链表位 `PAINVAVHVF`，目标切割位点为 `PAINVA/VHVF`。
  - 杂合理论酶构建（Panel K）：融合氨肽酶 N（PDB: 4QHP）的锌配位催化三联体/酪氨酸与 AF3 预测的虾红素蛋白酶（astacin）-底物复合物中的 P1/P1' 底物主链及**氢键引导 $\beta$-链（Guide strand）主链原子**。
  - 最优命中 **TTRg11**（Panel L）：AF3 预测结构与设计骨架 $C_\alpha$ RMSD 为 **0.95 Å**，清晰展示活性中心 E48、H47、H51、E129、Y165 与结合在引导链旁的底物肽段。
- **Panels M–P（TTRg11 湿实验切割、特异性、锌依赖性与零优化动力学）**：
  - SDS-PAGE 凝胶（Panel M）：TTRg11 在 **1 小时内**将绝大多数 sfGFP-肽段-mScarlet 融合底物（S）高效切割为预期分子量产物（P），而阴性对照（无蛋白酶）与非活性设计 TTRg9 几乎无切割（MS 质谱确认切割精确发生于设计的 `A/V` 键）。
  - 极高序列特异性（Panel N）：FRET 荧光动力学曲线显示 TTRg11 强烈切割同源 TTR 表位，而对其他 **6 种人类 $\beta$-淀粉样肽段**（Tau1、Tau2、SAA、$\alpha$Syn1、$\alpha$Syn2、TDP43）几乎无脱靶活性。
  - 金属离子依赖性（Panel O）：加入金属螯合剂 **EDTA** 完全消除催化活性，证实其为严格 $\text{Zn}^{2+}$ 依赖型金属蛋白酶。
  - 零优化（Zero-Shot）米氏动力学（Panel P）：无需任何定向进化或实验优化，TTRg11 即达到 $k_{\text{cat}} = 0.072 \pm 0.008\text{ s}^{-1}$、$K_M = 70 \pm 10\ \mu\text{M}$、**$k_{\text{cat}}/K_M = 1100 \pm 300\ \text{M}^{-1}\text{s}^{-1}$**，已步入天然蛋白酶催化效率的下限区间！

## 5. 全面计算基准与湿实验数据汇总

### 5.1 跨模态计算基准全景表

| 评估任务类别 | 评测集与判定标准 | RFD3 核心表现 | 对比基线与胜率 |
| :--- | :--- | :--- | :--- |
| **蛋白质结合体（PPI）** | 5 个靶标 × 200 设计；ProteinMPNN + RF3 重折叠 | 成功率与结构多样性双领跑 | 成功率超越 RFD1 (**5/5**)、超越 BoltzGen (**3/5**)；多样性超越 RFD1 与 BoltzGen (**5/5**) |
| **小分子结合蛋白** | 4 种源自 RFAA 基准的小分子；AF3 复现评估 | 原子级 RASA + 原点坐标精准控向 | 在 **3/4** 案例上超越 RFdiffusion-AllAtom 与 BoltzGen |
| **蛋白-DNA 结合体** | 序列特异性 DNA 结合蛋白设计 | 架构原生支持蛋白-DNA 共扩散 | 主文明确指出其湿实验表征发表于同期姊妹篇 **Sehgal et al., 2026 (Ref. 39)**，本文主文未报告具体 DNA 结合实验数据 |
| **RNA 折叠与假结（OpenKnot）** | 57 道 Eterna 谜题（5 采样取优，直接用 RFD3 序列，AF3 重折叠） | LDDT > 0.9: **21 题**；RMSD < 4 Å: **9 题**；W05 (1.94 Å), P08 (3.98 Å) | 对比 RFDpoly（LDDT > 0.9 仅 10 题；RMSD < 4 Å 仅 5 题）全面倍增 |
| **RNA 非经典碱基配对** | DSSR v1.7.8 鉴定，AF3 复现率 | SW **~50%**, HS **~47%**, SH **~47%**, WH **~42%**, HW **~33%** | RFDpoly 在 SW 与 HW 上均为 **0%** |
| **RNA 小分子适配体** | AMP & FMN（40–50 nt, $n=1200$/配体，RASA + 50% H-bond） | $\le 4\text{ Å}$: **~1%**；$\le 8\text{ Å}$: **~25%**（AMP 2.99 Å, FMN 2.52 Å） | 接近 AF3 预测器自身方差（中位 ~3.42 Å）；无外部基线对比（原文未报告） |
| **AME 全原子酶基准** | 41 项 M-CSA 任务；8 条 LigandMPNN 序列 + Chai-1 $< 1.5\text{ Å}$ | 跨多残基岛全面领先 | 在 **37/41 (90%)** 任务上击败 RFD2 |
| **6 残基设计规模理论酶** | 4 类酶（Aldolase, Decarboxylase, Glycosidase, PTE）；AF3 $< 1.25\text{ Å}$ | 全部 4 类通过率最高且 Dunbrack rotamer loss $< 1.0$ | **4/4** 击败 RFD2（PTE ~3.9% vs ~0.3%） |
| **$C_2$ 对称酶支架化** | 15 项对称 AME 任务（最多 7 催化残基/亚基） | **15/15** 求解（如 M0643 达 **0.73 Å**） | 原文未报告其他模型在此基准的对比 |
| **蛋白-RNA 杂合酶（RNase P）** | PDB 3Q1Q；100 采样（50–80 nt RNA + 100–120 aa 蛋白） | 代表设计活性中心插入 RMSD **0.36 Å** | 首次在单一模型内实现蛋白-RNA 催化中心同步从头重构 |

### 5.2 湿实验从头酶定量表征总表

| 湿实验体系 | 表达与纯化体系 | 筛选命中率 | 代表变体 | $k_{\text{cat}}$ ($\text{s}^{-1}$) | $K_M$ | $k_{\text{cat}}/K_M$ ($\text{M}^{-1}\text{s}^{-1}$) | 催化加速比 $k_{\text{cat}}/k_{\text{uncat}}$ | 结构验证（预测/实验） | 机制与特异性对照 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **磷酸三酯酶（Round 1）** | *E. coli* 表达，C 端 Strep-tag II，Strep-Tactin 纯化（补 $\text{ZnSO}_4 + \text{NaHCO}_3$） | **4/96**（4.2%，同属 1 个骨架） | **ZAPP-1** (well D1) | $0.015 \pm 0.003$（Fig. 4E 示 $0.015 \pm 0.002$） | $7.8 \pm 1.8\text{ mM}$ | $2.0 \pm 0.6$（Fig. 4E 示 $2.0 \pm 0.5$） | $(3.1 \pm 0.9) \times 10^5$ | AF3 $C_\alpha$ RMSD = **0.53 Å**；实验解析晶体/电镜结构：**原文未报告** | 无 $\text{NaHCO}_3$ 时 $k_{\text{cat}}$ 降 **11×**；ESI-MS 确证 K16 氨甲酰化；6 个单丙氨酸突变体均失活 |
| **磷酸三酯酶（Round 2, MACE 精修）** | 同上（*E. coli*，具体单克隆表达量 mg/L **原文未报告**） | 筛选 **192** 个设计；Top 7 覆盖 **4 种不同骨架**（ZAPP-2–5） | **ZAPP-2** | $0.023 \pm 0.006$ | 原文未报告单独 $K_M$ 数值 | $4 \pm 3$ | $(5 \pm 2) \times 10^5$ | 实验解析晶体/电镜结构：**原文未报告** | 同套 6 残基位点在 4 种骨架中呈现完全不同的序列顺位 |
| **TTR 锌金属蛋白酶（Zero-Shot）** | *E. coli* 表达融合底物（*in cis*）与游离酶+sfGFP-肽-mScarlet FRET（*in trans*）；表达量 mg/L **原文未报告** | *in cis* 切割 >10%：**56/96 (58.3%)**；*in trans* 筛选出 TTRg4, TTRg10, TTRg11 | **TTRg11** | $0.072 \pm 0.008$ | $70 \pm 10\ \mu\text{M}$ | **$1100 \pm 300$** | 原文未报告 | AF3 $C_\alpha$ RMSD = **0.95 Å**；实验解析晶体/电镜结构：**原文未报告** | 1 小时内大部切割；MS 确证精确切割 `PAINVA/VHVF`；对 6 种非同源淀粉样肽高度特异；EDTA 完全抑制 |

## 6. 批判性思考、局限性与科研展望

> [!note] 领域专家视角的深度审视
> 1. **实验结构解析的缺席**：尽管 ZAPP-1（0.53 Å）与 TTRg11（0.95 Å）在 AF3 预测和生物化学机理验证（碳酸氢根滴定、ESI-MS 氨甲酰化、6 点丙氨酸扫描、EDTA 螯合、多肽特异性）上已形成严密证据链，但本篇 *Science* 主文尚未给出任一设计酶的 **X 射线晶体学或 Cryo-EM 实验解析结构**。对于双锌氨甲酰化中心这类亚埃级配位几何体系，未来高分辨率晶体结构（尤其是底物类似物共晶）仍将是最终金标准。
> 2. **RNA 与蛋白-RNA 杂合酶的湿实验待验证**：本文在 RNA 假结（OpenKnot）、小分子 RNA 适配体（AMP/FMN）和 RNase P 蛋白-RNA 杂合重构上展示了惊人的 *in silico* 突破，但目前这部分均停留在 AF3 计算重折叠评估阶段，尚未进行体外转录（IVT）折叠、SHAPE 化学探测或催化活性湿实验验证。
> 3. **催化效率与天然酶的差距**：ZAPP-2 的催化效率（$k_{\text{cat}}/K_M \approx 4\ \text{M}^{-1}\text{s}^{-1}$）虽然展示了极高的从头设计复杂度（含 PTM 双金属中心），但距天然细菌磷酸三酯酶（接近扩散控制极限 $10^7\text{–}10^8\ \text{M}^{-1}\text{s}^{-1}$ `[背景补充]`）仍有数个数量级差距；相比之下，TTRg11 零优化达到 $1100\ \text{M}^{-1}\text{s}^{-1}$ 且 *in cis* 命中率高达 58.3%，释放了一个极具启发性的信号——**将 RFD3 的全原子条件化与氢键引导链结合，针对线性多肽底物的从头蛋白酶设计已经跨过了“可用性门槛”**，未来在靶向降解致病淀粉样纤维（TTR、Tau、$\alpha$-Synuclein）及精准蛋白组学工具酶领域具备直接转化潜力。
> 4. **开源生态的深远影响**：RFdiffusion3 依托模块化的 **AtomWorks / Rosetta Commons Foundry** 开源发布，且仅需 168M 参数、单张消费级/工作站 GPU 几秒钟即可完成一次全原子扩散设计，这将彻底终结“只有拥有超算集群才能做全原子酶与核酸设计”的时代。

## 7. 自测与知识内化（5 道深度思考题）

> [!success]- 问题 1：RFdiffusion3 为什么能比 RFD1/RFD2 快约 10 倍，同时反而把表示粒度从“残基骨架”升级到了“全原子”？
> **参考解析**：核心在于三大架构减负与稀疏化协同：① **抛弃预训练等变主干**（告别沉重的 RoseTTAFold / RFAA 3D 等变轨道，改为从零训练的非等变 Transformer，大幅提升 GPU 矩阵计算效率）；② **极限压缩 Feature Initializer**（将 AF3 的 48 层 Pairformer 砍至仅 2 层，并完全移除 $O(L^3)$ 的三角乘法更新与三角注意力）；③ **全原子稀疏 U-Net 设计**（在原子级 3 层 Atom Transformer 中采用**基于空间距离的稀疏局部注意力**，将 $O(N_{\text{atom}}^2)$ 降为线性级局部窗口交互，再通过交叉注意力下池化将全局拓扑建模交给 18 层 Token 级 Transformer）。总参数量仅 168M，在 NVIDIA A6000 上 400 残基仅需 ~11.5 秒/设计。

> [!success]- 问题 2：在全原子自由扩散中，蛋白质不同氨基酸的原子数不同（Gly 4 个 vs Trp 14 个），且 Cys 与 Ser 拓扑完全同构，RFD3 是如何同时解决张量对齐和化学身份区分问题的？
> **参考解析**：RFD3 为每个蛋白质残基分配固定 **14 个原子槽位**（4 主链 + 10 侧链，核酸-蛋白统一模型扩展至 **23 个原子槽位**），小侧链多余的空槽以**虚拟原子（virtual atoms）**填充并置于 $C_\beta$ 坐标上。对于几何拓扑完全同构的残基（Cys vs Ser）和碱基（C vs U），RFD3 为它们分配**互不相同的虚拟原子槽位索引**，从而使纯坐标扩散网络能够直接辨别其化学身份并实现序列-结构共设计。

> [!success]- 问题 3：为什么在 AME 多残基岛酶基准和 6 残基理论酶任务上，RFD3 不仅通过率远超 RFD2，而且侧链 Dunbrack 旋转异构体损失显著低于 RFD2？
> **参考解析**：RFD2 虽然引入了非索引末端原子支架化，但其在扩散过程中只对骨架刚体帧和催化 motif 侧链建模，**非催化背景残基的侧链在扩散期是不可见的**，导致模型生成的骨架虽然能勉强接上末端原子，却常迫使催化侧链陷入非天然的高张力扭转角或与周围填充侧链冲突。RFD3 对全部 $l \times 14$ 个原子进行同步全原子扩散，使催化侧链与整个口袋微环境的立体排斥和堆积在去噪每一步都严格自洽，因此 Dunbrack 旋转异构体损失甚至低于天然蛋白参考线（$< 1.0$）。

> [!success]- 问题 4：在 ZAPP-1 磷酸三酯酶的湿实验中，作者采用了哪三项关键对照实验来严格证明其催化活性确实来自所设计的“双锌 + 翻译后氨甲酰化赖氨酸”活性中心，而非非特异性金属水解？
> **参考解析**：① **碳酸氢根撤除实验**：撤去提供 $\text{CO}_2$ 的 $\text{NaHCO}_3$ 后，$k_{\text{cat}}$ 剧烈下降 **11 倍**（$0.015 \to 0.0013\text{ s}^{-1}$），$k_{\text{cat}}/K_M$ 下降 4 倍，证明 $\text{Lys-CO}_2$ 的可逆形成对催化至关重要；② **化学衍生化质谱直接检测**：用三乙基氧鎓四氟硼酸盐对氨甲酰基进行乙基化捕获并经 ESI-MS 质谱直接确证了 K16 的翻译后氨甲酰化修饰；③ **全活性位点丙氨酸扫描**：6 个设计催化残基的单个丙氨酸敲除突变体（H93A, H89A, K16A, H170A, H133A, E92A）全部导致活性完全丧失或大幅下降。

> [!success]- 问题 5：TTRg11 从头锌金属蛋白酶为何能在零实验优化（zero-shot）的情况下实现 58.3% 的 *in cis* 命中率与 $k_{\text{cat}}/K_M = 1100\ \text{M}^{-1}\text{s}^{-1}$ 的高特异性切割？RFD3 的哪项条件化能力起到了关键作用？
> **参考解析**：核心在于 RFD3 支持**跨蛋白-肽段复合物的原子级混合理论酶条件化**：作者将天然氨肽酶 N（PDB: 4QHP）的锌配位催化原子，与源自 AF3 预测的虾红素蛋白酶-底物复合物中的 **P1/P1' 底物主链原子**及**与其形成氢键配对的蛋白酶引导 $\beta$-链（Guide strand）主链原子**整合为统一的原子级约束。RFD3 在全原子扩散中同时稳定了锌亲核催化几何与底物 $\beta$-链的延伸氢键识别槽，既精准定位了切割键 `PAINVA/VHVF`，又通过侧链口袋互补排除了 Tau、SAA、$\alpha$-Synuclein 和 TDP43 等 6 种非同源淀粉样肽段。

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
