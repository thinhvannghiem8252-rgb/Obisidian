---
title: "Transfer learning to leverage larger datasets for improved prediction of protein stability changes"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 热稳定性预测
  - ThermoMPNN
  - 迁移学习
  - 突变体优化
authors:
  - "Henry Dieckhaus"
  - "Michael Brocidiacono"
  - "Nicholas Z Randolph"
  - "Brian Kuhlman"
journal: "Proceedings of the National Academy of Sciences of the United States of America"
year: 2024
published: "2024-01-29"
doi: "10.1073/pnas.2314853121"
status: "精读完成"
related:
  - "[[@dauparas2022Robust]]"
  - "[[@notin2023ProteinGym]]"
collections:
  - "从头蛋白设计/4. 逆向折叠、序列设计与理化性质优化"
citekey: dieckhaus2024Transfer
zotero-key: IWFWTI9M
zotero_uri: zotero://select/library/items/IWFWTI9M
---

# Transfer learning to leverage larger datasets for improved prediction of protein stability changes — 基于 `ProteinMPNN` 迁移学习与兆级突变数据库的蛋白点突变热稳定性预测 (`ThermoMPNN`)

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/IWFWTI9M)
> - **PDF 附件**：[pnas.202314853.pdf](file:///C:/Users/yang/Zotero/storage/FQYN7S7G/pnas.202314853.pdf)
> - **核心元数据**：*PNAS* 121(6), e2314853121 (2024-01-29) · DOI: `10.1073/pnas.2314853121` · 官方开源：[Kuhlman-Lab/ThermoMPNN](https://github.com/Kuhlman-Lab/ThermoMPNN)
> - **主题坐标**：`4. 逆向折叠、序列设计与理化性质优化`（逆向折叠冻结表征迁移学习 × `27.2 万` 兆级蛋白酶切稳态扫描库清洗利用 × 隐式反对称 $\Delta\Delta G^\circ$ 差分输出头 × 单卡数秒级全饱和突变优化）

---

> [!abstract] 一句话核心定位（TL;DR）
> **ThermoMPNN**（Dieckhaus et al., *PNAS* 2024，北卡罗来纳大学教堂山分校 Brian Kuhlman 团队）提出了一种**轻量级、仅需野生型骨架结构、无需 MSA 且无需构建突变体三维结构**的点突变热力学稳定性变化（$\Delta\Delta G^\circ$）预测模型。其核心突破在于**双重数据杠杆（Double Data Leverage）**：一方面冻结在 PDB 19,700 个蛋白簇上预训练的逆向折叠图神经网络 **ProteinMPNN**（`v_48_020.pt`），提取解码器多层隐表征与序列嵌入；另一方面在 Tsuboyama et al. 发布的 **Megascale cDNA 蛋白酶解热稳定性数据集**（精选后 272,712 个单点突变、298 个蛋白）上，通过 **Light Attention（轻注意力）模块 + 两层 MLP + 隐式相减输出层（$\Delta\Delta G^\circ = \Delta G^\circ_{\text{mut}} - \Delta G^\circ_{\text{wt}}$）** 进行迁移学习。该模型在 Megascale 测试集（PCC = 0.754）、无同源泄漏 Fireprot-HF（PCC = 0.650）和对称基准 Ssym（正向 PCC = 0.72，反向 PCC = 0.60）上全面刷新当时轻量级结构模型上限，且单卡 V100 跑完整个蛋白的饱和点突变扫描仅需 **2–8 秒**。

## 1. 文献元数据与全文图表总索引

### 1.1 文献档案与代码/数据资源

| 字段 | 详细信息 |
| :--- | :--- |
| **论文题目** | *Transfer learning to leverage larger datasets for improved prediction of protein stability changes* |
| **作者与单位** | Henry Dieckhaus, Michael Brocidiacono, Nicholas Z. Randolph, **Brian Kuhlman**（通讯作者，UNC Chapel Hill） |
| **期刊与时间** | *PNAS* 2024, Vol. 121, No. 6, e2314853121（收稿 2023-08-27；接收 2023-12-26；发表 2024-01-29；编辑 William DeGrado） |
| **核心任务** | 给定野生型蛋白三维结构（实验解析或高置信度 AlphaFold 预测结构），预测任意单点突变的热力学折叠自由能变化 $\Delta\Delta G^\circ$（kcal/mol） |
| **符号约定** | $\Delta\Delta G^\circ = \Delta G^\circ_{\text{mut}} - \Delta G^\circ_{\text{wt}}$，**负值（$\Delta\Delta G^\circ < 0$）代表稳定化突变**，正值代表去稳定化突变（例如本文以 $\Delta\Delta G^\circ < -0.5\text{ kcal/mol}$ 界定稳定化突变） |
| **开源代码与 Colab** | GitHub: `https://github.com/Kuhlman-Lab/ThermoMPNN`（含独立 Python 包与 Colab Notebook） |
| **开源数据集** | Fireprot 精选结构集 Zenodo: `10.5281/zenodo.8169289`；Megascale 原始集 Zenodo: `7992926`；ProtDDG-Bench 基准库 |

### 1.2 全文图表与补充材料索引

| 编号 | 所在页 | 核心内容与关键科学结论 | 笔记嵌入文件 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | Page 3 | ThermoMPNN 整体架构（Panel A）与 Megascale / Fireprot 数据集清洗、聚类、划分及分布统计（Panels B–E） | `assets/fig1_architecture_and_datasets.webp` |
| **Table 1** | Page 4 | 消融实验（3 次独立随机种子均值 ± SD）：冻结迁移学习 vs 从头训练 vs 全参数微调 vs 去除 Light Attention | 正文第 5.1 节完整复现 |
| **Fig. 2** | Page 5 | 训练集依赖（Panel A）、预测-实验散点密度与动态范围天花板（Panel B）、按蛋白长度与天然/从头设计分类的 RMSE（Panel C）、实验结构 vs AlphaFold 结构依赖（Panel D） | `assets/fig2_performance_analysis.webp` |
| **Fig. 3** | Page 6 | 四大经典外部案例蛋白（p53、葡萄球菌核酸酶、肌红蛋白、T4 溶菌酶）的散点回归与 12 种文献方法无泄漏/有泄漏横向柱状图 | `assets/fig3_case_studies_comparison.webp` |
| **Table 2** | Page 7 | 12 种方法在 Megascale（test, $N=28{,}312$）与 Fireprot（HF, $N=2{,}578$）上的 RMSE / PCC / SCC 全面横评 | 正文第 6.1 节完整复现 |
| **Table 3** | Page 7 | 13 种方法在 Ssym（direct / inverse）与 S669 公共基准集上的 RMSE / PCC 全面横评 | 正文第 6.2 节完整复现 |
| **Fig. 4** | Page 8 | ThermoMPNN 与 ProteinMPNN 在核心（core）、边界（boundary）、表面（surface）的 19 种氨基酸（剔除 Cys）突变偏好差异 | `assets/fig4_amino_acid_preferences.webp` |
| **SI Appendix** | 在线附表 | Fig. S1（DSSP 二级结构分布）、Fig. S2（微调过拟合曲线）、Fig. S3（pLDDT/分辨率相关性）、Fig. S4（ThermoMPNN vs PROSTATA 邻居数/氨基酸类型对比）、Fig. S5（含 Cys 偏好伪影）、Fig. S6（Colab 界面）；Table S1（不同阈值 PPV）、Table S2（单目标/数据增强/Siamese 反向突变对比）、Table S3（RaSP/PROSTATA 重训练对比）、Table S4（V100 推理耗时）、Table S5（Fireprot 质控剔除名单） | 原文主文引用但未附原始 SI PDF，主文披露数值均已完整摘录 |

## 2. 科学问题与物理直觉：为什么 $\Delta\Delta G^\circ$ 预测长期困在“小数据泥潭”？

### 2.1 传统方法与第一代深度学习的三大痛点

天然蛋白质在生理条件下通常仅处于**边际稳定（marginally stable）**状态——进化只追求“够用不折叠崩溃”，而不会无止境提高热稳定性。在生物制药、工业酶催化和基础研究中，精准预测单点突变引发的折叠自由能变化 $\Delta\Delta G^\circ$ 至关重要，但此前三大类路线各有致命短板：

1. **物理/经验力场（Rosetta、FoldX、Eris）**：通过显式建模共价与非共价原子相互作用计算能量差，但计算开销大（尤其是需要局部/全局弛豫的 Rosetta 协议），且在无人工专家过滤的情况下，实验验证的稳定化突变成功率有限（如 FoldX 的 13 项诱变研究荟萃分析总成功率仅 **29.4%**）。
2. **第一代结构深度学习（3D-CNN 与需突变体结构的 GNN）**：
   - **3D-CNN（ThermoNet、RaSP）**：需要将三维原子微环境体素化（voxelization），三维卷积计算昂贵，且对旋转/平移等变性处理笨重。
   - **双结构 GNN（ProS-GNN、BayeStab）**：推理前必须先用物理力场或同源建模生成**突变体三维结构**，这不仅大幅拖慢推理速度，更会引入建模误差与力场偏置。
3. **训练数据的双重瓶颈**：在 2023 年之前，主流生物物理热稳定性数据库（如 ProTherm 衍生的 S2648、Q3421、Q3488、FireProtDB）总规模均**不足 10,000 条突变**，且存在严重的数据稀疏、少数明星蛋白垄断（如蛋白 G 和葡萄球菌核酸酶占比高达 1/3）、以及严重的**丙氨酸扫描偏置**（Fireprot 中突变为 Ala 的比例高达 **24.4%**，而 SwissProt 天然丰度仅 **7.8%**）。在如此小而偏斜的数据集上直接训练深度神经网络，必然严重过拟合。

### 2.2 为什么不能直接拿 ProteinMPNN 的概率比值当 $\Delta\Delta G^\circ$？

一个非常自然的想法是：既然 **ProteinMPNN**（Dauparas et al., *Science* 2022）已经在整个 PDB 的 **19,700 个去冗余蛋白簇**上训练出了极强的“给定骨架预测天然序列”能力，那直接用它的对数概率比值 $-\log(p_{\text{mut}} / p_{\text{wt}})$ 来给稳定性排序不就行了吗？

Dieckhaus 等人从物理机制和实验数据两方面揭示了为什么**“朴素逆向折叠得分”存在系统性偏差**：

1. **进化适应度 $\neq$ 纯粹的热力学稳定性**：自然进化是多目标权衡（multi-objective trade-off）。除了折叠稳定性，蛋白质还必须兼顾**溶解度（solubility）**、**酶催化活性（catalytic activity）**、**相互作用界面**和**翻译/降解动力学**。一旦稳定性越过生理存活门槛，继续提高稳定性在进化上呈现**边际收益递减（diminishing returns）**。
2. **氨基酸丰度的系统性错配**：Tsuboyama et al. (2023) 的超大规模实验证实，在热力学贡献完全相同的位置，自然进化对某些氨基酸的偏好可以相差数个数量级——**表面赖氨酸（Lys, K）和谷氨酸（Glu, E）**为了维持溶解度和净电荷在天然序列中被严重高估，而**异亮氨酸（Ile, I）和色氨酸（Trp, W）**尽管在热力学上极具稳定作用，却因聚集风险或合成代价在天然蛋白中被严重低估。事实上，仅用 $\Delta\Delta G^\circ$ 做线性回归去预测天然序列，序列恢复率还不到 **40%**。
3. **无量纲概率无法直接映射到 kcal/mol 物理尺度**：本文实测表明，将 ProteinMPNN 的归一化对数概率乘以 $-1$ 并通过线性回归拟合到 Megascale 训练集后，其在 Megascale 测试集和 Fireprot-HF 上的 Pearson 相关系数（PCC）分别只有 **0.43 ± 0.01** 和 **0.41 ± 0.02**，RMSE 高达 **1.295** 和 **2.13 kcal/mol**（见 Table 1）。

因此，最优雅的破局思路就是**迁移学习（Transfer Learning）**：把 ProteinMPNN 在 19,700 个蛋白簇上学到的“通用三维微环境物理几何语言”冻结下来作为特征提取器，再利用 **Megascale 272,712 条真实热力学 $\Delta\Delta G^\circ$ 数据**训练一个轻量级稳定化解码头，把“进化偏好”精准校准到“纯热力学绝对尺度（kcal/mol）”。

![](../attachments/Zotero/dieckhaus2024Transfer/concept2_prob_ratio_vs_megascale.webp)

> [!tip] 原理插图导读：为什么逆向折叠对数概率比存在系统偏差，以及 Megascale 如何校准绝对尺度
> - **左栏（进化 $\neq$ 纯稳定性）**：天然蛋白的进化天平同时称量热力学稳定性与溶解度、催化活性及边际收益递减，导致朴素 ProteinMPNN 对数概率比 $-\log(p_{\text{mut}}/p_{\text{wt}})$ 与实验 $\Delta\Delta G^\circ$ 仅呈弱相关（PCC = 0.43），典型表现为高估表面 Lys/Glu、低估 Ile/Trp。
> - **中栏（高通量热力学锚定）**：Tsuboyama et al. 通过 cDNA 展示蛋白酶解（cDNA display proteolysis）高通量测定并筛选出 272,712 条单点突变 $\Delta\Delta G^\circ$（覆盖 298 个蛋白），为迁移学习提供了比传统低通量数据库大两个数量级的物理校准锚点。
> - **右栏（物理尺度校准与动态范围边界）**：迁移学习后的 ThermoMPNN 将相关性跃升至 PCC = 0.75（Megascale）和 0.65（Fireprot-HF），并将输出精确校准至 kcal/mol。同时必须清醒看到动态范围边界：Megascale 蛋白酶解测定上限约为 **$-3$ 至 $+5\text{ kcal/mol}$**（覆盖了 Fireprot 中 **96.7%** 的突变），而传统生物物理数据集 Fireprot 可达 **$-9$ 至 $+12\text{ kcal/mol}$**，因此模型对极端离群突变（如 $>+5\text{ kcal/mol}$）存在必然的压缩效应。

## 3. 核心架构深度解剖：Frozen ProteinMPNN + Light Attention + 隐式相减头

### 3.1 端到端数据流与张量维度全景

```mermaid
flowchart LR
    A["野生型三维骨架<br/>(N, Cα, C, O, Cβ 坐标)"] --> B["48-最近邻图构建<br/>(高斯径向基函数 RBF 边特征)"]
    W["野生型氨基酸序列<br/>(WT Sequence)"] --> SE["序列嵌入层<br/>(128维 WT Sequence Embedding)"]
    B --> E["ProteinMPNN 编码器<br/>(3层 MPNN, 权重冻结)"]
    E --> D1["Decoder 第1层<br/>(128维隐表征)"]
    SE --> D1
    D1 --> D2["Decoder 第2层<br/>(128维隐表征)"]
    D2 --> D3["Decoder 第3层<br/>(序列恢复头已截断)"]
    D1 -. "提取目标突变位点" .-> CAT["特征拼接 Concat<br/>(128 + 128×N = 384维, N=2)"]
    D2 -. "提取目标突变位点" .-> CAT
    SE -. "拼接 WT 序列嵌入" .-> CAT
    CAT --> FCONV["1D 特征卷积<br/>(kernel=9, stride=1, Dropout=0.25)"]
    CAT --> ACONV["1D 注意力卷积<br/>(kernel=9, stride=1, Softmax)"]
    FCONV --> MUL["逐元素相乘<br/>(Light Attention 重加权, 384维)"]
    ACONV --> MUL
    MUL --> MLP["两层 MLP<br/>(Hidden: 64 -> 32 -> 20种氨基酸 ΔG°)"]
    MLP --> SUB["隐式相减输出层<br/>(ΔΔG° = ΔG°_mut - ΔG°_wt)"]
```

### 3.2 逐模块数学机制与工程设计细节

#### 模块一：冻结的预训练 ProteinMPNN 特征提取器（1.7M 参数，全部冻结）

- **底层权重选择**：采用官方发布的 `v_48_020.pt` 权重——即每个残基连接三维空间中最近的 **48 个邻居残基（48-NN）**，且在预训练时对骨架坐标施加了 **$0.2\text{ \AA}$ 的高斯噪声**（`[背景补充]` 该噪声增强可提升模型对 AlphaFold 预测骨架或晶体微小扰动的鲁棒性）。
- **图特征构造**：计算目标残基与 48 个空间最近邻残基之间所有主链原子（$\text{N}, \text{C}_\alpha, \text{C}, \text{O}$ 以及虚拟/真实 $\text{C}_\beta$）的两两欧氏距离，并用**高斯径向基函数（Gaussian RBFs）**编码为边特征。
- **编码器与解码器信息流**：
  - **3 层编码器（Encoder）**：在节点（每个残基）和边（空间邻近残基对）之间执行消息传递，使每个残基节点编码其纯几何微环境。
  - **3 层解码器（Decoder）**：将编码器的几何特征与**野生型氨基酸序列嵌入（WT Sequence Embedding，128 维）**融合，逐层解码环境上下文。
- **关键截断与特征拼接**：ThermoMPNN **不经过** ProteinMPNN 末端的序列恢复 Softmax 输出层，而是仅提取**待突变位点 $i$** 在前 $N$ 个解码器层中的 128 维中间表征 $\mathbf{h}_i^{(1)}, \dots, \mathbf{h}_i^{(N)}$，并与该位点野生型残基的 128 维序列嵌入 $\mathbf{e}_i^{\text{wt}}$ 拼接：
  $$\mathbf{z}_i = \operatorname{Concat}\!\left(\mathbf{e}_i^{\text{wt}},\; \mathbf{h}_i^{(1)},\; \dots,\; \mathbf{h}_i^{(N)}\right) \in \mathbb{R}^{128 + 128N}$$
  在本文所有核心实验中，作者采用 **$N = 2$**（即融合第 1、2 层解码器特征与 WT 序列嵌入），得到一个 **384 维**的残基微环境综合表征向量 $\mathbf{z}_i$。尽管只提取单一位点 $i$ 的向量，但由于 ProteinMPNN 的多层消息传递机制，该 384 维向量已隐式聚合了周围 48 个空间邻居的几何与化学环境信息。

> [!note] 为什么只取 $N=2$ 而不是全部 3 层解码器？
> 原文 Methods（p. 9）明确披露所有报告实验均使用 $N = 2$，形成 $128 + 128 \times 2 = 384$ 维向量（但未在正文给出 $N=1,2,3$ 的具体消融数值，属于“原文未报告”）。从表征学习直觉看，`[背景补充]` 越靠近末端输出层的解码器隐状态越偏向原始预训练任务（即包含进化偏置的序列恢复 logits），而中间层保留了更纯粹、可迁移的局部结构-化学交互表征。

#### 模块二：Light Attention（轻注意力）模块（将总参数量从 1.7M 扩展至 2.7M）

Light Attention 最早由 Stärk et al. (2021) 提出用于从蛋白质语言模型序列嵌入预测亚细胞定位，随后在 ABYSSAL (Pak et al., 2023) 中用于序列 $\Delta\Delta G^\circ$ 预测。**ThermoMPNN 首次将 Light Attention 引入基于三维结构的图神经网络嵌入精炼中**。

其前向计算极为紧凑高效：对输入的一维特征向量 $\mathbf{z}_i$ 并行施加两个独立的一维填充卷积（1D padded convolution，卷积核大小 `kernel_size = 9`，步长 `stride = 1`）：
1. **特征分支（Feature Convolution）**：提取局部通道组合特征后，经过概率 $p = 0.25$ 的 Dropout 正则化：
   $$\mathbf{f}_i = \operatorname{Dropout}_{0.25}\!\left(\operatorname{Conv1D}_{\text{feat}}(\mathbf{z}_i)\right)$$
2. **注意力分支（Attention Convolution）**：学习各特征通道的上下文权重，经 Softmax 归一化：
   $$\mathbf{a}_i = \operatorname{Softmax}\!\left(\operatorname{Conv1D}_{\text{attn}}(\mathbf{z}_i)\right)$$
3. **逐元素门控重加权**：将特征分支与注意力权重逐元素相乘（Hadamard 积），输出同维度的重加权特征向量：
   $$\tilde{\mathbf{z}}_i = \mathbf{f}_i \odot \mathbf{a}_i$$

尽管引入 Light Attention 使模型参数量增加了约 100 万（从 ProteinMPNN 的 1.7M 增至 2.7M；其中 1.7M 冻结，实际可训练参数约 1.0M），但消融实验证明该模块在 Megascale 和 Fireprot 两个数据集上均带来稳定增益且**未引起过拟合**。

#### 模块三：两层 MLP 与隐式相减输出层（Implicit Subtraction Head）

重加权后的向量 $\tilde{\mathbf{z}}_i$ 送入一个极简的**两层隐藏层多层感知机（MLP，隐藏层维度依次为 $64 \to 32$）**，同时预测该位点替换为全部 20 种氨基酸时的标量折叠自由能 $\widehat{\Delta G}^\circ(a)$（$a \in \{1, \dots, 20\}$）。最终单点突变 $\text{wt} \to \text{mut}$ 的稳定性变化通过**显式相减**得到：
$$\widehat{\Delta\Delta G}^\circ(\text{wt} \to \text{mut}) = \widehat{\Delta G}^\circ(\text{mut}) - \widehat{\Delta G}^\circ(\text{wt})$$

这个看似简单的减法设计，实际上同时解决了两大核心问题：
1. **零开销饱和点突变扫描**：对于长度为 $L$ 的蛋白，只需对野生型结构做 **1 次** ProteinMPNN 前向编码，就能一次性并行输出全部 $L \times 20$ 个单点突变的 $\Delta\Delta G^\circ$ 矩阵，这正是 ThermoMPNN 能在单张 V100 GPU 上以 **2 秒（105 aa）至 8 秒（693 aa）** 完成全蛋白饱和扫描的根本原因。
2. **隐式热力学反对称性（Implicit Antisymmetry）**：当把野生型和突变型角色互换时，天然满足自突变 $\widehat{\Delta\Delta G}^\circ(A \to A) \equiv 0$，并在无需构建突变体三维结构的前提下，大幅提升了反向突变预测的物理一致性（详见第 5.3 节）。

![](../attachments/Zotero/dieckhaus2024Transfer/concept1_transfer_learning_arch.webp)

> [!tip] 原理插图导读：ThermoMPNN 迁移学习与 Light Attention 架构拆解
> - **左侧（蓝色，冻结骨架编码）**：ProteinMPNN（`v_48_020`）锁定全部预训练权重，利用 48-最近邻主链原子距离的 Gaussian RBF 特征经过 3 层编码器与解码器，截取前两层解码器隐状态（各 128 维）并与野生型序列嵌入（128 维）拼接为 384 维残基微环境向量。
> - **中间（紫色，Light Attention 特征精炼）**：两条并行 `kernel=9, stride=1` 的 1D 卷积分别生成经 Dropout(0.25) 调控的特征流和经 Softmax 归一化的注意力门控，逐元素相乘后实现对结构-序列混合通道的自适应重加权。
> - **右侧（珊瑚红，稳定性解码与隐式相减）**：64 → 32 → 20 的紧凑 MLP 一次性预测 20 种氨基酸的绝对能量项 $\Delta G^\circ$，再通过 $\Delta\Delta G^\circ = \Delta G^\circ_{\text{mut}} - \Delta G^\circ_{\text{wt}}$ 输出单点饱和突变热力图。

### 3.3 训练超参数与工程实现配方（Methods 完整复现）

| 训练要素 | 具体配置（原文 Methods p. 9） |
| :--- | :--- |
| **优化器** | AdamW（学习率 $\text{lr} = 0.001$，权重衰减 $\text{weight\_decay} = 0.01$） |
| **损失函数** | 均方误差损失（MSE Loss） |
| **训练轮数与选优** | 训练 100 epochs，选取验证集 **Pearson 相关系数（PCC）最高**的检查点 |
| **批处理策略** | 每个 batch 包含**单个蛋白的所有突变**，每个 epoch 遍历所有蛋白批次 |
| **预训练底座** | ProteinMPNN `v_48_020.pt`（48 近邻，$0.2\text{ \AA}$ 训练噪声），默认全部冻结 |
| **全参数微调对照** | 解冻 ProteinMPNN 权重，在 $10^{-2}$ 至 $10^{-6}$ 扫参后选定最佳微调学习率 $\text{lr} = 1\times 10^{-4}$ |
| **训练算力与耗时** | 单卡 NVIDIA V100 GPU + 16 核 CPU，在 Megascale 上训练约 **18 小时** |
| **推理耗时（单卡 V100, 16GB）** | 5 次重复均值：105 残基小蛋白约 **2 秒**，693 残基大蛋白约 **8 秒**（详见 SI Table S4） |
| **统计严谨性** | 所有消融与训练集对比实验均使用 **3 个独立随机种子（triplicate）** 训练评估，报告均值 ± 标准差 |

## 4. 数据工程深度剖析：Megascale 清洗、Fireprot 构筑与 25% 严苛防泄漏划分

### 4.1 两大核心数据集的清洗漏斗与结构化特征对比

ThermoMPNN 的成功有一半归功于极其克制、严谨的数据清洗与防泄漏划分策略。作者同时构建了两大互补数据集：

1. **Megascale 数据集（高通量 cDNA 蛋白酶解，来自 Tsuboyama et al. 2023 年 4 月更新版）**：
   - 原始记录：**776,298** 条突变。
   - 第一步（可靠性过滤）：剔除 `ddG_ML = "-"` 标记为不可靠的数据（如表达不良、超出酶解动态范围、两种蛋白酶结果相关性差），剩余 **607,839** 条。
   - 第二步（单点替换过滤）：剔除插入、缺失与双突变，剩余 **391,090** 条单点替换突变。
   - 第三步（剔除改造野生型背景）：原始数据中约 12% 的蛋白因野生型过于稳定无法测定，实验者人为引入了 1 个或多个去稳定突变作为背景。由于 Megascale 提供的全部是**计算预测结构（AlphaFold/设计模型）而非实验晶体结构**，而结构预测模型往往无法准确反映点突变引起的局部/非局部构象变化，作者果断剔除了这批改造背景蛋白。
   - 最终规模：**272,712 条单点突变，覆盖 298 个蛋白**（包括 181 个天然蛋白结构域，AlphaFold 平均 $\text{pLDDT} > 0.75$；以及从头设计蛋白——注：原文 Results p. 4 记载为 109 个从头设计蛋白，含 19 个无约束 trRosetta 幻觉蛋白与 90 个 RosettaRemodel 拓扑蛋白，而 Methods p. 9 笔误将二者数量互换为 90 个 trRosetta 与 19 个 RosettaDesign，且 $181+109=290$ 与总数 298 存在 8 个蛋白的统计归类差，原文未进一步说明）。

2. **Fireprot 数据集（传统低通量生物物理实验 + PDB 实验结构）**：
   - 原始来源：全量下载 FireProtDB（**11,345** 条突变）。
   - 清洗规则：剔除重复项、缺失关键字段（$\Delta\Delta G^\circ$、PDB ID、UniProt ID、位点、野生型/突变型残基）的条目；将序列比对至 PDB 实验结构，手工消歧多 PDB 映射，剔除寡聚体及质控异常蛋白；对同一突变的多条记录，选取**最接近生理 pH 7.4** 的测定值（或取均值）。
   - 最终规模：**3,438 条单点突变，覆盖 100 个唯一蛋白**。

| 维度 | Megascale（清洗后） | Fireprot（清洗后） | 工程意义与局限 |
| :--- | :--- | :--- | :--- |
| **总突变数 / 蛋白数** | 272,712 / 298 | 3,438 / 100 | Megascale 突变规模大 **~79 倍** |
| **每蛋白突变密度** | **400 – 1,400**（近饱和扫描） | **85/100 蛋白 < 50 条**；3 个明星蛋白占 1/3 | Megascale 极度稠密，Fireprot 高度稀疏不均衡 |
| **蛋白长度分布** | 全部 **< 75 残基**（受寡核苷酸库合成长度限制） | 仅 12 个 < 75 残基，整体更长、分布更广（可达 >300 aa） | Fireprot 用于检验模型向大蛋白的泛化能力 |
| **结构来源** | 100% 计算预测结构（AF2 / 设计模型） | 100% PDB 实验解析结构（X-ray / NMR） | 检验“预测结构训练 $\to$ 实验结构推理”的跨域迁移 |
| **丙氨酸突变比例** | **5.0%**（接近 SwissProt 天然丰度 7.8%） | **24.4%**（严重偏向丙氨酸扫描实验） | Megascale 化学覆盖更均衡，避免模型学成“Ala 扫描器” |
| **$\Delta\Delta G^\circ$ 动态范围** | **$-3$ 至 $+5\text{ kcal/mol}$**（~5 kcal/mol 窗口） | **$-9$ 至 $+12\text{ kcal/mol}$**（96.7% 落入前者范围） | Megascale 存在极端高/低能离群值的量程天花板 |
| **蛋白来源** | 天然蛋白 + 从头设计蛋白（trRosetta / RosettaRemodel） | 100% 天然蛋白 | 证明 ThermoMPNN 无需进化 MSA 即可处理 *de novo* 蛋白 |

### 4.2 严苛的 25% 序列一致性聚类与跨库防泄漏协议

蛋白质稳定性基准评测历史上最大的“作弊重灾区”就是**训练集与测试集存在同源蛋白（homologue leakage）**。Dieckhaus 等人建立了堪称行业标杆的防泄漏流水线：

1. **库内严格聚类**：使用 `MMseqs2 easy-cluster`，设置极严苛的 **25% 序列一致性阈值**。Megascale 聚出 **162 个簇**（Fig. 1B 与 Discussion p. 8 标注 `c=162`；Methods p. 9 记为 163 簇，每簇 1–27 个成员），Fireprot 聚出 **83 个簇**（每簇 1–3 个成员）。
2. **跨库同源侦测与强制归训**：使用 `MMseqs2 easy-search`（同样 25% 阈值）交叉检索 Megascale 与 Fireprot，共检出 **41 对跨库同源匹配**（涉及 32 个 Megascale 蛋白与 11 个 Fireprot 蛋白）。**所有命中跨库同源的蛋白簇被强制划入各自的训练集**，从根源上保证两个测试集与两个训练集之间 **0% 同源泄漏（>25% identity）**。
3. **防止大蛋白垄断评估指标**：Fireprot 中突变数超过 250 条的 3 个明星蛋白——链球菌蛋白 G（`1PGA`）、葡萄球菌核酸酶（`1EY0`）、T4 溶菌酶（`2LZM`）——被强制划入 Fireprot 训练集，避免它们主导 Fireprot 验证/测试集指标。
4. **构建四大干净划分**：
   - **Megascale 80/10/10 划分**：训练集 216,919（239 蛋白）/ 验证集 27,481（31 蛋白）/ 测试集 28,312（28 蛋白）。
   - **Fireprot 80/10/10 划分**：训练集 2,610（57 蛋白）/ 验证集 468（15 蛋白）/ 测试集 360（28 蛋白）。
   - **Fireprot Homologue-Free（HF）测试集**：保留 Fireprot 中与 Megascale **完全无同源关系**的全部 89 个蛋白、**2,578 条突变**，专门用于零泄漏评测纯 Megascale 训练的模型。
   - **外部基准 Ssym 与 S669**：在评测前同样剔除 Megascale 训练集中与 Ssym 或 S669 存在 >25% 同源性的蛋白后重新训练 ThermoMPNN，确保绝对公平。

### 4.3 原图精读：Fig. 1 逐 Panel 解剖

![](../attachments/Zotero/dieckhaus2024Transfer/fig1_architecture_and_datasets.webp)

- **Panel A（模型架构图）**：清晰展示了两阶段拼接架构。左侧深蓝框为冻结的 ProteinMPNN 3 层编码器，金色框为 3 层解码器（顶端指向 Sequence Recovery 的箭头被打叉截断），紫色竖条代表仅抽取目标突变位点的中间表征并与绿色框的野生型序列嵌入拼接；右侧紫色 LA Block 展示了双分支 1D 卷积与空心圆（逐元素相乘）门控机制，红色 MLP Block 最终输出 20 种氨基酸能量并相减，右侧热图展示输出的单点突变 $\Delta\Delta G^\circ$（蓝=稳定化负值，红=去稳定化正值）。
- **Panel B（清洗、聚类与防泄漏划分漏斗）**：直观对比了 Megascale（776,298 $\to$ 272,712，c=162）与 Fireprot（11,345 $\to$ 3,438，c=83）的样本衰减；黄色圆点标识跨库同源簇，全部被路由至 `training` 区块中，留出 28,312 条 Megascale test 和 2,578 条 Fireprot HF 纯净测试集。
- **Panel C（数据集稀疏度直方图）**：Fireprot（红色）几乎全部堆积在左侧 $0\text{–}50$ 突变区间（超过 80 个蛋白），而 Megascale（蓝色）集中在 $600\text{–}1{,}300$ 突变的高密度饱和扫描区，反差极为震撼。
- **Panel D（蛋白长度分布直方图）**：Megascale 全部压缩在 $<75$ 残基的短蛋白区（单柱高达 150+ 蛋白，纵轴采用断轴处理），而 Fireprot 跨越 $50\text{–}300+$ 残基。
- **Panel E（氨基酸突变类型环形图）**：对比 SwissProt 天然丰度（极性 50.7%、非极性 41.4%、Ala 7.8%）、Megascale（极性 54.3%、非极性 40.7%、Ala 5.0%）与 Fireprot（极性 36.1%、非极性 39.5%、**Ala 24.4%**），直观暴露了传统数据库的丙氨酸实验偏置。

## 5. 消融实验、泛化边界与热力学反对称性深度拆解

### 5.1 消融实验（Table 1）：每一步设计到底贡献了多少？

| 测试集 | 模型变体 | RMSE (kcal/mol) ↓ | PCC ↑ | SCC ↑ | 核心归因分析 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Megascale (test)** | ProteinMPNN（朴素基线） | 1.295 ± 0.008 | 0.43 ± 0.01 | 0.487 ± 0.006 | 进化概率与纯热力学错配 |
| | **ThermoMPNN（默认冻结迁移）** | **0.708 ± 0.007** | **0.754 ± 0.004** | **0.725 ± 0.003** | **最佳泛化与稳定性平衡** |
| | 去除 Light Attention | 0.716 ± 0.001 | 0.742 ± 0.002 | 0.711 ± 0.004 | PCC 下降 0.012，证明 LA 有效 |
| | 无预训练（从头训练） | 0.789 ± 0.005 | 0.689 ± 0.005 | 0.642 ± 0.005 | PCC 暴跌 0.065，凸显 PDB 预训练价值 |
| | 加入全参数微调（Fine-tuning） | **0.69 ± 0.01** | **0.780 ± 0.002** | **0.747 ± 0.001** | 域内提升，但存在过拟合风险（SI Fig. S2） |
| **Fireprot (HF)** | ProteinMPNN（朴素基线） | 2.13 ± 0.02 | 0.41 ± 0.02 | 0.49 ± 0.01 | 域外同样偏低 |
| | **ThermoMPNN（默认冻结迁移）** | **1.51 ± 0.01** | **0.650 ± 0.005** | **0.657 ± 0.003** | **跨域泛化最优 RMSE** |
| | 去除 Light Attention | 1.562 ± 0.006 | 0.630 ± 0.001 | 0.634 ± 0.001 | PCC 降 0.020、RMSE 升 0.052 |
| | 无预训练（从头训练） | 1.66 ± 0.04 | 0.54 ± 0.02 | 0.50 ± 0.02 | 跨域 PCC 断崖下跌 0.110！ |
| | 加入全参数微调（Fine-tuning） | 1.53 ± 0.01 | 0.657 ± 0.006 | 0.666 ± 0.004 | 域外 RMSE 反而变差（1.53 vs 1.51）且严重过拟合 |

> [!warning] 关键工程洞见：为什么“冻结迁移”胜过“全参数微调”？
> 这是结构生物学深度学习中极易踩坑的一课：ProteinMPNN 的预训练库涵盖 **19,700 个蛋白簇**，比 Megascale（**162 个簇**）大整整 **100 倍**！一旦解冻 ProteinMPNN 全部权重在 162 个短蛋白簇上微调，模型会迅速记住 Megascale 的短蛋白特征与酶解系统噪声（SI Fig. S2 显示明显过拟合），虽然在 Megascale 同分布测试集上 PCC 涨到 0.780，但在 Fireprot-HF 真实实验大蛋白上 RMSE 不降反升（1.51 $\to$ 1.53）。**保持骨干冻结、仅训练 1M 级轻量稳定性头，是防止小簇过拟合、守住跨域泛化的黄金法则。**

### 5.2 训练集探索、蛋白长度泛化与结构质量依赖（Fig. 2 逐 Panel 解剖）

![](../attachments/Zotero/dieckhaus2024Transfer/fig2_performance_analysis.webp)

- **Panel A（训练集组成与联合训练对比）**：
  - 仅用 **Fireprot** 训练，模型在 Megascale 和 Fireprot 测试集上的 PCC 分别暴跌至 **0.49 ± 0.04** 和 **0.35 ± 0.02**（远逊于纯 Megascale 训练的 0.754 和 0.650）。
  - 尝试两种混合训练——**并发联合训练（Both conc）**（每 epoch 同时喂入两库批次）和**顺序联合训练（Both seq）**（先训 50 epoch Megascale，再冻结 LA、将 lr 降至 0.0001 训 50 epoch Fireprot）——结果均**未超越纯 Megascale 训练**，并发训练甚至拉低了 Fireprot 测试表现。
  - **最精彩的控制变量实验（Megascale SP vs Megascale SM）**：作者随机下采样 Megascale，构造了**与 Fireprot 蛋白数相等的 `Megascale SP`** 和**与 Fireprot 突变总数相等的 `Megascale SM`**。结果显示 `Megascale SP`（蛋白数少但每个蛋白突变极稠密）性能依然显著高于 Fireprot 且接近完整 Megascale，而 `Megascale SM`（突变总数压低到 3 千级）性能大幅滑落。这直接证明：**Megascale 的决定性优势更多来自高密度、无偏置的总突变样本量（低稀疏度），而非仅仅是唯一蛋白的数量。**
- **Panel B（预测 vs 实验密度散点图与动态范围边界）**：
  - 左图（Megascale test, $N=28{,}312$）：高密度核紧密围绕 $y=x$ 对角线分布。
  - 右图（Fireprot HF, $N=2{,}578$）：实验值横跨 $-10$ 到 $+12\text{ kcal/mol}$，而预测值几乎被压制在 $-2$ 到 $+4\text{ kcal/mol}$ 之间！这是因为 Megascale 训练集本身受蛋白酶解动态范围限制（$-3$ 至 $+5\text{ kcal/mol}$），模型缺乏外推至极端能量的能力。好在 Fireprot 中 **96.7%** 的突变落在 Megascale 有效量程内。
- **Panel C（逐蛋白 RMSE 随长度与天然/从头设计分布）**：
  - 覆盖 320 个至少含 25 个突变的蛋白（211 天然 + 109 *de novo*）。长度 $<100$ 残基的蛋白绝大多数 RMSE $< 1.0\text{ kcal/mol}$；大蛋白（$>100$ 残基）误差略升，但仍有 **13/17** 保持 RMSE $< 1.5\text{ kcal/mol}$。
  - 在可比长度区间（$\le 63$ 残基，即 *de novo* 蛋白最大长度），*de novo* 蛋白平均 RMSE（**0.60**）甚至略优于天然小蛋白（**0.66**），证明 ThermoMPNN 完全不依赖进化 MSA，对全新设计蛋白同样精准。
- **Panel D（实验结构 vs AlphaFold 预测结构依赖）**：
  - 在 X-ray 晶体结构蛋白（$N=113$）上，实验结构（PCC = **0.74**）与 AlphaFold 预测结构（PCC = **0.76**）表现几乎无差；在 NMR 结构蛋白（$N=152$）上，实验 NMR 结构（PCC = **0.67**）略逊于对应的 AlphaFold 结构（PCC = **0.76**）——`[背景补充]` 这通常源于 NMR 溶液构象系综主链微扰与静态骨架训练分布的轻微差异。
  - 需注意边界条件：测试集中所有结构均具备较高置信度（$\text{pLDDT} > 0.75$）和较高分辨率（$< 3\text{ \AA}$），在低质量/低分辨率结构上的退化规律原文明确标注为**尚未测定（undetermined）**。

### 5.3 稳定化突变阳性预测值（PPV）与热力学反对称性深度剖析

#### （1）稳定化突变筛选能力（PPV）

在蛋白质工程实战中，实验人员最关心的是：“模型挑出来的稳定化突变，真正能稳定蛋白的比例（Positive Predictive Value, PPV）有多高？”
以 $\Delta\Delta G^\circ < -0.5\text{ kcal/mol}$ 作为稳定化判定阈值：
- **Fireprot (HF)**：ThermoMPNN 预测出 61 个稳定化突变，其中 34 个实验确证稳定，**PPV = 56%**；
- **Megascale (test)**：预测出 2,852 个，确证 1,312 个，**PPV = 46%**。
横向对比文献：Stability Oracle 在 T2837 上同阈值 PPV 为 53%；早期 6 种经典工具在 ProTherm 衍生集上为 32–53%；FoldX 湿实验荟萃分析仅 29.4%；Rosetta 在经专家人工筛选后的 50 个突变上为 50%。ThermoMPNN 在无需专家筛选、仅凭单次秒级前向推理下达到 56% 的 PPV，实用价值极高。

#### （2）热力学反对称性：隐式相减 vs 单目标 vs 数据增强 vs 孪生网络（Siamese）

根据热力学第一定律（自由能是状态函数），正向突变 $A \to B$ 与反向突变 $B \to A$ 必须满足严格的**热力学反对称性（Antisymmetry）**：
$$\Delta\Delta G^\circ_{\text{direct}}(A \to B) = -\,\Delta\Delta G^\circ_{\text{inverse}}(B \to A)$$

绝大多数单结构预测器（因为只见过野生型骨架，且数据集中去稳定化突变占绝对多数）会在反向突变上彻底崩盘（例如 mCSM 在 Ssym-inverse 上 PCC 暴跌至 0.14，MUPRO 跌至 0.07）。Dieckhaus 等人系统对比了四种设计：

| 方案 | 架构与输入机制 | Ssym-inverse PCC | 关键优劣与取舍 |
| :--- | :--- | :---: | :--- |
| **单目标变体（Single-target）** | 输入 WT+Mut 序列嵌入，直接输出单个标量 $\Delta\Delta G^\circ$ | 剧烈退化（原文指 SI Table S2，具体数值未在正文列出） | 丧失隐式相减约束，严重过拟合正向去稳定偏置 |
| **默认 ThermoMPNN（隐式相减）** | 仅输入 WT 结构，输出 $\Delta G^\circ_{\text{mut}} - \Delta G^\circ_{\text{wt}}$ | **0.60**（正向 **0.72**；p53 与肌红蛋白正反向均 $>0.60$） | **速度最快（2–8s），无需突变体结构，Fireprot-HF PCC=0.65、PPV=56%** |
| **逆向数据增强（Rosetta 建模 / 惰性穿线）** | 用 Rosetta 建模突变体结构（或直接把突变序列穿线到 WT 骨架），加入反向突变与热力学置换（thermodynamic permutations），每 epoch 抽样 25% | **0.63**（仅微弱提升 +0.03） | 并未提升稳定化突变 PPV，性价比低 |
| **孪生网络变体（Siamese ThermoMPNN）** | 同时输入 WT 结构与突变体结构，共享稳定化模块并施加反对称惩罚损失（参考 Benevenuta et al.） | 双结构输入：**0.68**（完美反对称）；仅 WT 输入：**0.62** | **致命代价**：若仅给 WT 结构推理，Fireprot-HF PCC 从 0.65 跌至 **0.56**，PPV 从 56% 暴跌至 **33%**；且双结构推理需要昂贵的突变体建模 |

因此，**默认的“单结构 + 隐式相减头”是精度、对称性与计算速度的帕累托最优解**。

![](../attachments/Zotero/dieckhaus2024Transfer/concept3_antisymmetry_and_homology_split.webp)

> [!tip] 原理插图导读：热力学反对称性机制与 25% 同源性防泄漏划分原则
> - **左半图（热力学反对称性）**：折叠自由能是状态函数，$\Delta\Delta G^\circ(A\to B) = -\Delta\Delta G^\circ(B\to A)$。单目标预测头直接回归标量，在反向突变上严重崩溃；而 ThermoMPNN 通过同一特征空间下的显式相减 $\widehat{\Delta G}^\circ(\text{mut}) - \widehat{\Delta G}^\circ(\text{wt})$，在**同一结构骨架上严格满足代数反对称**，并在切换至真实突变体晶体结构（Ssym-inverse）时仍保持 PCC = 0.60 的稳健隐式对称，同时免去了昂贵的突变体建模。
> - **右半图（MMseqs2 ≤25% 严苛防泄漏协议）**：先对 Megascale（272,712 突变，162 簇）与 Fireprot（3,438 突变，83 簇）分别按 25% 序列一致性聚类，再执行跨库同源侦测，将所有存在 >25% 序列同源性的簇全部强制路由至训练集，确保 Megascale Test、Fireprot-HF、Ssym 与 S669 实现 **0% 同源泄漏**。

## 6. 全面基准横评：ThermoMPNN vs 力场、3D-CNN、序列模型与图 Transformer

> [!warning] 科研诚信与基准核查声明（关于 ESM-1v）
> **ESM-1v 未被本文直接纳入基准对比实验（原文未报告 ESM-1v 的评测数据）**。本文纳入对比的蛋白质语言模型/纯序列模型代表是 **PROSTATA**（`[背景补充]` 基于预训练 ESM-2 序列 Transformer 微调的 $\Delta\Delta G^\circ$ 预测器，Umerenkov et al. 2022）、**ACDC-NN-Seq** 和 **MUPRO**。为严谨还原文献，下表严格忠实于原文 Table 2 与 Table 3 的全部实测数据。

### 6.1 Megascale (test) 与 Fireprot (HF) 横评（完整复现 Table 2）

| 模型 | 范式分类 | Megascale RMSE ↓ | Megascale PCC ↑ | Megascale SCC ↑ | Fireprot-HF RMSE ↓ | Fireprot-HF PCC ↑ | Fireprot-HF SCC ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ThermoMPNN** | 结构 GNN 迁移学习 | **0.71** | **0.75** | **0.73** | 1.55 | **0.65** | **0.66** |
| **ProteinMPNN** | 零样本逆向折叠 | 1.30 | 0.43 | 0.49 | 2.14 | 0.41 | 0.49 |
| **RaSP†** | 3D-CNN（Megascale 重训） | 1.08 | 0.71 | 0.67 | 1.86 | 0.47 | 0.44 |
| **PROSTATA†** | 序列 PLM（Megascale 重训） | 0.83 | 0.64 | 0.59 | 1.68 | 0.59 | 0.55 |
| **Rosetta** | 物理/经验力场 | 5.18 | 0.53 | 0.56 | 4.19 | 0.45 | 0.52 |
| **FoldX** | 经验力场 | 3.87 | 0.40 | 0.57 | 2.77 | 0.43 | 0.57 |
| **ACDC-NN** | 结构反对称神经网络 | 1.05 | 0.52 | 0.45 | 1.69\* | 0.57\* | 0.51\* |
| **ACDC-NN-Seq** | 序列反对称神经网络 | 1.08 | 0.48 | 0.44 | 1.71\* | 0.54\* | 0.48\* |
| **ThermoNet** | 3D-CNN（需 Rosetta 突变体） | 1.20 | 0.33 | 0.27 | 1.99\* | 0.37\* | 0.36\* |
| **MAESTRO** | 多代理机器学习 | 1.04 | 0.55 | 0.47 | **1.49\*** | 0.62\* | 0.60\* |
| **mCSM** | 图特征回归 | 0.97 | 0.49 | 0.41 | 1.53\* | 0.59\* | 0.57\* |
| **MUPRO** | 序列 SVM | 1.08 | 0.31 | 0.29 | 1.54\* | 0.58\* | 0.57\* |

*注：`†` 表示已使用本文 Megascale 训练集重新训练（RaSP 重训第二阶段 Downstream 模型；PROSTATA 使用对称化 Megascale 重训最佳集成）；`*` 表示该方法原始训练集包含 Fireprot 蛋白的近同源体（>25% 一致性），Fireprot-HF 分数可能存在数据泄漏虚高。*

**深度解读（结构 GNN vs 序列 PLM vs 3D-CNN）**：
- 在 Megascale 和 Fireprot-HF 上，ThermoMPNN 的 PCC 均领先所有竞争对手 **0.04–0.06**，甚至在 Fireprot-HF 上超越了那些存在同源泄漏优势（带 `*` 号）的经典方法（MAESTRO 0.62*、mCSM 0.59*）。
- **公平对决（全部用 Megascale 重训）**：重训显著提升了 RaSP 和 PROSTATA 在 Megascale 测试集上的表现，但**未能提升它们在 Fireprot-HF 上的泛化**（SI Table S3）。三者同台竞技时：**ThermoMPNN > 序列模型 PROSTATA > 3D-CNN 模型 RaSP**。深入分析（SI Fig. S4）发现，ThermoMPNN 相对 PROSTATA 的优势在**高邻居数（即蛋白疏水核心区）**和**向疏水残基突变/远离亲水残基突变**时最为显著——这正是三维空间精确几何建模相对于纯序列语言模型不可替代的物理优势。
- 物理力场 **Rosetta** 和 **FoldX** 的排序相关性尚可（SCC 0.52–0.57），但绝对能量标度严重失真（RMSE 高达 2.77–5.18 kcal/mol），主要源于未校准的能量单元与极端空间位阻惩罚爆炸。

### 6.2 外部公共基准 Ssym 与 S669 横评（完整复现 Table 3）

| 模型 | Ssym (direct) RMSE ↓ | Ssym (direct) PCC ↑ | Ssym (inverse) RMSE ↓ | Ssym (inverse) PCC ↑ | S669 RMSE ↓ | S669 PCC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ThermoMPNN** | 1.12 | **0.72** | 1.53 | 0.60 | 1.52\* | 0.43\* |
| **Stability Oracle** | 1.22 | **0.72** | **1.19** | **0.72** | **1.43** | **0.52** |
| **ProteinMPNN** | 3.38 | 0.26 | 3.20 | 0.56 | 3.32 | 0.26 |
| **Rosetta** | 2.31 | 0.69 | 2.61 | 0.43 | 2.70 | 0.39 |
| **RaSP** | 1.27 | 0.57 | 1.97 | 0.23 | 1.63 | 0.39 |
| **ThermoNet** | 1.56 | 0.47 | 1.55 | 0.47 | 1.62 | 0.39 |
| **ACDC-NN** | 1.42 | 0.58 | 1.47 | 0.55 | 1.60 | 0.46 |
| **PROSTATA** | 1.42 | 0.51 | 1.42 | 0.50 | 1.44 | 0.48 |
| **ABYSSAL** | 原文未报告 | 0.46 | 原文未报告 | 0.44 | 原文未报告 | 0.37† |
| **MAESTRO** | 1.36 | 0.52 | 2.09 | 0.32 | 1.44 | 0.50 |
| **FoldX** | 1.56 | 0.63 | 2.13 | 0.39 | 2.30 | 0.22 |
| **mCSM** | 1.23 | 0.61 | 2.43 | 0.14 | 1.54 | 0.36 |
| **MUPRO** | **0.94** | **0.79** | 2.51 | 0.07 | 1.61 | 0.25 |

*注：ThermoMPNN 在 S669 上的 `*` 标注其已从 Megascale 训练集中剔除了与 S669 同源的蛋白后重训；ABYSSAL 的 `†` 标注其仅在 420/669 过滤子集上评估。*

**关键洞察**：
- **Ssym（342 对双向晶体结构突变）**：ThermoMPNN 正向 PCC 达 **0.72**（与同为 Megascale 迁移学习的图 Transformer **Stability Oracle** 并列第一；MUPRO 正向虽达 0.79，但反向暴跌至 0.07，属于典型的正向过拟合），反向 PCC 达 **0.60**（仅次于 Stability Oracle 的 0.72；作者指出当时 Stability Oracle 的代码与划分尚未开源，无法做更深层的公平复现对比）。
- **S669（95 个与传统训练集低同源的困难蛋白）**：S669 对所有纯结构方法都极具挑战，ThermoMPNN（PCC = **0.43**）超越了 Rosetta（0.39）、RaSP（0.39）、ThermoNet（0.39）、FoldX（0.22），但略低于部分融入进化/序列信息的方法（如 PROSTATA 0.48、MAESTRO 0.50、ACDC-NN 0.46）以及 Stability Oracle（0.52）。

### 6.3 四大经典案例蛋白精读（Fig. 3 逐 Panel 解剖）

![](../attachments/Zotero/dieckhaus2024Transfer/fig3_case_studies_comparison.webp)

Fig. 3 展示了四个生物学与蛋白质工程界最经典的外部测试体系（中间柱状图用**深色柱**代表无同源泄漏的“无偏训练”，**浅色柱**代表存在数据泄漏隐患的方法）：
1. **肿瘤抑制因子 p53（`2OCJ`, $N=42$）**：ThermoMPNN 取得 **PCC = 0.76**，与 Rosetta、ProteinMPNN 同处无偏方法第一梯队，直观印证了模型在癌症致病去稳定突变判别上的潜力。
2. **葡萄球菌核酸酶 S. Nuclease（`1EY0`, $N=559$）**：Fireprot-HF 中突变最丰富的蛋白之一，ThermoMPNN 在无偏方法中高居榜首（PCC 位于 0.70–0.77 区间），仅略低于存在同源泄漏的浅色柱 MAESTRO。
3. **肌红蛋白 Myoglobin（`1BZ6`, $N=134$）**：四个案例中最难预测的体系，ThermoMPNN 录得最低的 **PCC = 0.60**（与 Rosetta、FoldX 并列无偏第一梯队）。`[背景补充]` 肌红蛋白含有辅基血红素（heme），而 ProteinMPNN/ThermoMPNN 仅编码蛋白主链原子、忽略小分子配体/辅基，这可能是血红素结合口袋附近突变误差偏高的重要物理原因。
4. **T4 溶菌酶 T4 Lysozyme（`2LZM`, $N=309$）**：ThermoMPNN 与 PROSTATA、Rosetta 并列无偏方法前三（PCC 在 0.70–0.77 区间），唯独浅色柱 MUPRO 因严重同源泄漏虚高至 ~0.8。

**跨案例总评**：在全部 4 个案例中，ThermoMPNN 在**无数据泄漏方法里稳居前 1–3 名**，且散点回归线置信区间极窄，再次印证了其出色的跨家族鲁棒性。

## 7. 模型偏好诊断与实战避坑指南（Fig. 4 逐 Panel 解剖）

为了看清迁移学习究竟“改写了” ProteinMPNN 哪些化学直觉，作者对全部 387 个 Megascale 与 Fireprot-HF 蛋白进行了 5 折交叉验证聚合，比较每个位点上 ThermoMPNN 与 ProteinMPNN 各自挑出的“最优突变”的氨基酸丰度变化（依据 $10\text{ \AA}$ $\text{C}_\alpha\text{–}\text{C}_\alpha$ 邻居数划分区域：**Core $\ge 20$、Surface $\le 15$、Boundary $16\text{–}19$**）。

![](../attachments/Zotero/dieckhaus2024Transfer/fig4_amino_acid_preferences.webp)

### 7.1 四大核心化学偏好迁移与物理机制

1. **全面向疏水残基倾斜（底部 `hphob` vs `hphil` 汇总条）**：无论在核心（core）、边界（boundary）还是表面（surface），ThermoMPNN 都大幅提升了疏水氨基酸的推荐比例（尤其在表面，疏水增幅超 +20%，亲水降幅超 -20%）。
   - **物理成因**：表面引入疏水残基可埋藏可观的非极性表面积，降低单分子折叠自由能 $\Delta G^\circ$（Kim, Jacobs & Kuhlman 2016 已在 $\beta$-片层表面设计中实验证实）。但 ProteinMPNN 学的是天然进化，必须防范蛋白聚集，因此压制表面疏水残基；ThermoMPNN 学的是纯热力学稳定，自然“释放”了这种偏好。
2. **三大最受青睐的稳定化明星残基**：**异亮氨酸（I）**（核心/边界/表面全线暴涨 ~7–11%）、**色氨酸（W）**（全线增长 ~4–7%）和**表面精氨酸（R）**（表面增幅 ~7%）。这与 Tsuboyama et al. 发现的“Ile/Trp 在自然界相对其热力学贡献被严重低估”完全吻合。
3. **两大被大幅削减的表面亲水残基**：**赖氨酸（K）**（表面暴跌约 **-18%**！）和**谷氨酸（E）**（表面下降约 **-6%**）。它们在自然进化中因维持溶解度和高熵表面水化层而被过度使用，但从纯 $\Delta\Delta G^\circ$ 角度看并非能量最优。
4. **必须警惕的半胱氨酸（Cys）实验伪影（SI Fig. S5）**：在 Fig. 4 中作者特意**剔除了半胱氨酸（C）**！原因在于：Megascale 蛋白酶解实验存在一个已知的系统伪影——**表面突变为半胱氨酸容易形成分子间二硫键**，从而干扰蛋白酶对主链切割事件的检测，导致实验表观上将其误判为“极强稳定化突变”。如果不禁用半胱氨酸，ThermoMPNN 会在蛋白表面疯狂推荐 Cys 突变！

### 7.2 蛋白质工程实战应用边界与避坑清单

> [!warning] 一线湿实验设计使用 ThermoMPNN 的四条铁律
> 1. **必须禁用表面半胱氨酸（Exclude Surface Cys）**：在筛选稳定化点突变时，务必在候选列表中剔除半胱氨酸（或人工复核），防止被 Megascale 二硫键测定伪影误导。
> 2. **用于“少量精准点突变稳定化”，切忌用于“全序列从头重设计”**：由于 ThermoMPNN 强烈偏好表面疏水残基（I/W/F/L），如果一次性叠加过多表面疏水突变，极易引发**蛋白聚集、沉淀或包涵体**。最佳实践是先用 ProteinMPNN / 进化序列保证溶解度与功能，再用 ThermoMPNN 精选 **1–5 个关键稳态点突变**进行定点补强。
> 3. **认清量程天花板与辅基盲区**：对极端去稳定突变（$>+5\text{ kcal/mol}$）预测值会被系统性压缩；且模型不感知小分子配体、金属离子或血红素等辅基（如肌红蛋白案例），活性口袋或辅基结合位点附近必须叠加功能保守性过滤。
> 4. **输入结构门槛**：仅需野生型单结构即可秒级推理，且 X-ray 与高置信度 AlphaFold 模型（$\text{pLDDT} > 0.75$）表现同样优异；但对 $\text{pLDDT} < 0.75$ 的无序区/低质量模型或构象柔性极高的 NMR 结构，需谨慎解读预测分值。

## 8. 历史坐标与演进展望 `[背景补充]`

ThermoMPNN 与同期发布的 Stability Oracle (Diaz et al., 2023) 共同确立了新一代结构热力学稳定性预测的标准范式：**“大规模无监督/自监督逆向折叠预训练底座 + Megascale 级高通量物理测量微调 + 物理对称性归纳偏置”**。由于其极致的轻量化设计（冻结底座 + 2–8 秒全饱和扫描）与完全开源的 Colab 生态，ThermoMPNN 迅速成为蛋白设计流水线（如 RFdiffusion $\to$ ProteinMPNN $\to$ ThermoMPNN 稳定化精修 $\to$ AlphaFold2 过滤）中的标准“热力学打分插件”。未来突破方向包括：引入多点上位效应（epistasis / 双突变与多突变组合）预测（如后续的 ThermoMPNN-D）、显式纳入配体/核酸/多聚体界面环境（结合 LigandMPNN 底座），以及在损失函数中联合约束表面溶解度以平衡“稳定化 vs 抗聚集”的工程权衡。

## 9. 深度精读自测题（5 题，点击折叠查看解析）

> [!success]- 自测题 1：为什么 Dieckhaus 等人选择“冻结 ProteinMPNN 权重做迁移学习”，而不是解冻全部权重进行“端到端微调（Fine-tuning）”？
> **参考解析**：
> ProteinMPNN 预训练使用的 PDB 数据集包含 **19,700 个蛋白簇**，而 Megascale 清洗聚类后仅有 **162 个蛋白簇**（规模小 100 倍且全为 $<75$ 残基的短蛋白）。Table 1 与 SI Fig. S2 表明，解冻全部权重微调虽然能将同分布的 Megascale 测试集 PCC 从 0.754 提高到 0.780，但在跨分布的 Fireprot-HF 真实大蛋白测试集上出现了明显过拟合，RMSE 反而从 1.51 恶化至 1.53 kcal/mol。保持 1.7M 预训练骨干冻结、仅训练 ~1M 的轻量稳定性头（LA + MLP），才能在保留通用三维微环境知识的同时实现最佳跨域泛化。

> [!success]- 自测题 2：ThermoMPNN 没有显式输入突变体三维结构，也没有使用孪生网络损失函数，它为什么依然能在反向突变基准（Ssym-inverse）上达到 PCC = 0.60，远超 RaSP（0.23）和 mCSM（0.14）？
> **参考解析**：
> 秘诀在于其末端的**隐式相减输出层**：MLP 同时输出该位点 20 种氨基酸的绝对能量项 $\widehat{\Delta G}^\circ(a)$，最终通过 $\widehat{\Delta\Delta G}^\circ = \widehat{\Delta G}^\circ(\text{mut}) - \widehat{\Delta G}^\circ(\text{wt})$ 计算差值。这种结构化归纳偏置强制模型学习“相对能量差”而非记忆单向的去稳定化标签分布，从而实现了隐式反对称性；一旦将其改为直接回归单个标量的“single-target”变体，反向突变性能就会剧烈退化。

> [!success]- 自测题 3：在训练数据对比实验（Fig. 2A）中，`Megascale SP`（蛋白数与 Fireprot 相同）和 `Megascale SM`（总突变数与 Fireprot 相同）两个对照实验揭示了什么核心结论？
> **参考解析**：
> `Megascale SP` 依然显著优于 Fireprot 且接近完整 Megascale，而 `Megascale SM` 性能显著下滑。这证明 Megascale 带来的巨大训练收益，**主要归功于极高的每蛋白突变密度与总突变样本量（低稀疏度、覆盖均衡、无丙氨酸偏置）**，而不仅仅是唯一蛋白的数量。同时也解释了为什么将稀疏的 Fireprot 与 Megascale 并发或顺序联合训练无法带来额外增益。

> [!success]- 自测题 4：为什么用 ThermoMPNN 做湿实验蛋白稳定化改造时，不能直接把它的 Top-1 推荐突变应用到蛋白表面的所有位点，并且必须屏蔽半胱氨酸（Cys）？
> **参考解析**：
> 有两大独立原因：（1）**物理偏好冲突**：Fig. 4 显示，相比兼顾溶解度的 ProteinMPNN，纯热力学驱动的 ThermoMPNN 在蛋白表面强烈偏好疏水氨基酸（如 I、W）并大幅削减表面 K、E；大面积替换表面残基会导致严重的疏水聚集与沉淀，因此应仅用于挑选少量关键稳定化点突变。（2）**实验测定伪影**：Megascale 蛋白酶解实验中，表面引入 Cys 易形成分子间二硫键从而干扰蛋白酶切检测，产生虚假的“强稳定化”信号（SI Fig. S5），必须从候选池中剔除。

> [!success]- 自测题 5：ThermoMPNN 在 Megascale（PCC = 0.754）上的表现为何显著高于 Fireprot-HF（PCC = 0.650）和 S669（PCC = 0.43）？至少列举三个论文中明确证实的客观原因。
> **参考解析**：
> 1. **动态范围天花板**：Megascale 酶解实验量程仅约 $-3$ 至 $+5\text{ kcal/mol}$，而 Fireprot 等生物物理数据集可达 $-9$ 至 $+12\text{ kcal/mol}$，模型无法准确外推极端高/低能离群突变（Fig. 2B）。
> 2. **蛋白长度与复杂度分布偏移**：Megascale 全部为 $<75$ 残基的小蛋白/单结构域，而 Fireprot 与 S669 包含大量 $>100\text{–}300+$ 残基的多域复杂天然蛋白，大蛋白的 RMSE 整体略高于小蛋白（Fig. 2C）。
> 3. **实验测定体系差异与结构来源差异**：Megascale 源于统一标准化的高通量 cDNA 蛋白酶解动力学拟合（且与经典生物物理实验的相关性本身在 0.75–0.96 之间波动），而 Fireprot 与 S669 汇总了不同实验室、不同缓冲液/pH/变性条件下的异质低通量热力学测量，且包含如血红素等模型不可见的辅基体系（如肌红蛋白 PCC = 0.60）。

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
