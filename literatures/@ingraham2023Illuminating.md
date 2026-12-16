---
title: "Illuminating protein space with a programmable generative model"
tags:
  - Literature/ProteinDesign
authors:
  - "John B Ingraham"
  - "Max Baranov"
  - "Zak Costello"
  - "Karl W Barber"
  - "Wujie Wang"
  - "Ahmed Ismail"
  - "Vincent Frappier"
  - "Dana M Lord"
  - "Christopher Ng-Thow-Hing"
  - "Erik R Van Vlack"
  - "Shan Tie"
  - "Vincent Xue"
  - "Sarah C Cowles"
  - "Alan Leung"
  - "João V Rodrigues"
  - "Claudio L Morales-Perez"
  - "Alex M Ayoub"
  - "Robin Green"
  - "Katherine Puentes"
  - "Frank Oplinger"
  - "Nishant V Panwar"
  - "Fritz Obermeyer"
  - "Adam R Root"
  - "Andrew L Beam"
  - "Frank J Poelwijk"
  - "Gevorg Grigoryan"
journal: "Nature"
year: 2023
published: "2023-11-15"
doi: "10.1038/s41586-023-06728-8"
status: "精读完成"
related: []
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: ingraham2023Illuminating
zotero-key: IZAN3IFR
zotero_uri: zotero://select/library/items/IZAN3IFR
---

# Illuminating protein space with a programmable generative model

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/IZAN3IFR)
> - **PDF 附件**：[IZAN3IFR.pdf](zotero://open-pdf/library/items/3TGSFMT7)
> - **Citekey**：`@ingraham2023Illuminating`
> - **发表信息**：*Nature* 623, 1070–1078（Received: 2022-12-20; Accepted: 2023-10-06; Published online: 2023-11-15; DOI: `10.1038/s41586-023-06728-8`）
> - **所属专题**：`从头蛋白设计 / 5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型`
> - **开源代码与结构数据**：Apache 2.0 开源代码（[github.com/generatebio/chroma](https://github.com/generatebio/chroma)）；PDB 晶体结构 `8TNM`（`UNC_079`）、`8TNO`（`UNC_239`）；数据集划分 Zenodo `10.5281/zenodo.8285077`。

---

> [!abstract] 文献元数据与核心定位
> - **英文原题**：*Illuminating protein space with a programmable generative model*
> - **作者团队**：John B. Ingraham, Max Baranov, Zak Costello, Karl W. Barber, Wujie Wang, Ahmed Ismail, Vincent Frappier, Dana M. Lord, Christopher Ng-Thow-Hing, Erik R. Van Vlack, Shan Tie, Vincent Xue, Sarah C. Cowles, Alan Leung, João V. Rodrigues, Claudio L. Morales-Perez, Alex M. Ayoub, Robin Green, Katherine Puentes, Frank Oplinger, Nishant V. Panwar, Fritz Obermeyer, Adam R. Root, Andrew L. Beam, Frank J. Poelwijk & Gevorg Grigoryan\*（通讯作者：`ggrigoryan@generatebiomedicines.com`），全员隶属 **Generate Biomedicines**（美国马萨诸塞州萨默维尔）
> - **发表信息**：*Nature*，第 623 卷，第 1070–1078 页（2023 年 11 月 30 日见刊；2023 年 11 月 15 日在线发表；收稿 2022-12-20，接收 2023-10-06；CC BY 4.0 开放获取）
> - **开源与数据沉积**：代码仓库 [generatebio/chroma](https://github.com/generatebio/chroma)（Apache 2.0 协议）；训练/验证/测试集 PDB 划分存放在 [Zenodo 8285077](https://doi.org/10.5281/zenodo.8285077)；湿实验解析的两套高分辨率晶体结构已沉积至 PDB：**`8TNM`**（`UNC_079`，1.1 Å）与 **`8TNO`**（`UNC_239`，2.4 Å）
> - **一句话学术坐标**：Chroma 是首个同时实现**全原子复合物联合似然建模**、**亚二次 $O(N)/O(N\log N)$ 算力标度**（单张 V100 可生成 3,000+ 残基，对称模式下可达 60,000 残基 / 240,000+ 原子）与**免重训练贝叶斯可组合条件生成（Programmable Protein Design）**的蛋白质扩散生成模型，并在**完全不经过 AlphaFold2 重折叠过滤**的前提下，经由 310 个蛋白湿实验筛选与 2 个原子级 X-ray 晶体结构（主链 RMSD 1.0–1.1 Å）直接验证了模型本身分布的物理保真度。

## 1. 研究背景与核心科学问题

### 1.1 为什么“自然界之外的蛋白质空间”如此难以照亮？

自然界经过数十亿年进化所探索到的蛋白质序列与折叠拓扑，仅占理论蛋白质宇宙中极微小的孤岛。传统的理性蛋白质设计依赖物理力场（如 Rosetta）的显式能量最小化或人工拼接模板，不仅计算开销巨大、极难拓展到多链超大复合物，还高度依赖设计者的直觉。

在 2022–2023 年蛋白质生成模型爆发前夜，`[背景补充]` 早期基于 AlphaFold2/RoseTTAFold 的“幻觉（Hallucination）”方法需要针对每个目标反复通过结构预测网络进行反向传播优化，而早期的扩散模型（如 RFdiffusion 等依赖全连接注意力或三角更新的架构）则面临两大结构性瓶颈：
1. **计算复杂度爆炸**：基于全连接图、Pair Representation 或三角乘法（Triangle Attention / Multiplication）的架构具有 $O(N^2)$ 乃至 $O(N^3)$ 的时间与显存复杂度，导致模型在残基数 $N$ 超过数百至一千时迅速触及显存墙，难以直接生成大型多亚基分子机器或病毒衣壳级复合物。
2. **条件设计僵化（不可编程）**：大多数条件生成模型必须在训练阶段就把特定任务（例如某类对称性、某个功能基序）硬编码进条件输入通道；一旦遇到新需求或多种约束的任意组合（例如“既有 $C_6$ 对称性，又保留某个催化三联体，同时满足特定点云轮廓与二级结构语义”），就必须重新收集数据并重训模型。

### 1.2 Chroma 提出的“三元目标”与四大技术突破

Ingraham 等人提出，一个真正意义上**可编程（Programmable）**的蛋白质生成模型必须**同时**满足三项严格性质：
1. **联合全原子似然（Joint All-Atom Likelihood）**：能够对完整蛋白质复合物的氨基酸序列与三维全原子结构联合建模，而不仅限于单体主链骨架。
2. **亚二次复杂度标度（Sub-Quadratic Scaling）**：随系统残基数 $N$ 增长，计算复杂度保持在 $O(N)$ 或 $O(N\log N)$，从而在常规 GPU 上直接触达数千至数万残基的超大复合物空间。
3. **免重训练的可组合条件采样（Zero-Retraining Composable Conditioning）**：将训练好的扩散模型视作一个通用的、时间依赖的蛋白质结构先验 $p_t(x)$，在推理采样阶段通过贝叶斯后验自由叠加任意约束模块，无需任何权重微调。

围绕这三项目标，Chroma 构建了四大核心技术支柱：
- **突破一：符合聚合物统计物理的相关扩散过程（Correlated Polymer Diffusion）**——摒弃图像扩散中将原子炸成“无序散沙”的各向同性独立高斯噪声，改用保留肽链连接性与天然蛋白回转半径（Radius of Gyration, $R_g$）标度律的相关高斯噪声，将折叠蛋白平滑退化为“随机坍缩聚合物（Collapsed Polymer）”。
- **突破二：亚二次复杂度随机长程图神经网络 + 等变几何求解器**——借鉴天体物理 Fast $N$-body（如 Barnes–Hut 1986）思想，仅用 $O(N)$ 或 $O(N\log N)$ 条随机长程边传递消息，输出带置信度权重的残基间局部几何预测，再经快速等变几何求解器（Equivariant Geometry Solver）综合出全局一致的三维坐标。
- **突破三：通用低温采样算法（Low-Temperature Sampling）**——在扩散逆过程中引入可控“温度”调节，在构象熵（多样性）与模型似然（结构质量与可设计性）之间实现连续权衡。
- **突破四：免重训练的贝叶斯可组合条件器（Composable Conditioners）**——基于 $\log p_t(x|y) = \log p_t(x) + \log p_t(y|x)$，统一容纳**对称性（Symmetry）**、**子结构补全与外扩（Substructure Infilling/Outfilling）**、**最优传输点云形状（Volumetric Shape）**、**CATH 语义分类（ProClass）**与**自然语言文本提示（GPT-Neo Captioning）**，且支持多种条件器线性叠加。

```mermaid
flowchart LR
    A["随机坍缩聚合物先验 x_1<br/>(保留肽链连续性与 R_g 标度)"] --> B["逆向相关扩散去噪<br/>x_t -> x_0"]
    C["外部可组合条件器集合<br/>sum_k log p_t(y_k | x)"] -->|"贝叶斯后验引导<br/>log p_t(x|y) = log p_t(x) + sum log p_t(y_k|x)"| B
    B --> D["亚二次随机长程 GNN<br/>O(N) 或 O(N log N) 边"]
    D --> E["置信度加权残基间几何预测"]
    E --> F["等变几何求解器<br/>Equivariant Geometry Solver"]
    F -->|"低温采样迭代更新"| B
    F --> G["生成的复合物三维主链 x_0"]
    G --> H["图神经网络序列与侧链设计网络<br/>Design Network"]
    H --> I["全原子蛋白质复合物<br/>(序列 + 全原子坐标)"]
```

## 2. 全文图表索引与数据总览

在进入四大技术模块与逐图深度解剖前，先建立全文 **5 张主图（Main Figures）**、**2 张扩展数据表（Extended Data Tables）** 与 **3 张自制核心原理插图** 的全局导航索引。

| 编号 | 标题 / 主题 | 核心内容与关键量化结论 | 对应正文章节 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | Chroma 总体架构与可编程框架 | (a) 前向/逆向相关聚合物扩散与全原子设计网络；(b) 亚二次随机长程 GNN + 等变几何求解器；(c) 贝叶斯可组合条件器框架 | 第 3 节、第 4.1 节 |
| **Fig. 2** | 无条件采样的多样性、新颖性与可重折叠性 | 10 万单体 + 2 万复合物生成；最近邻 PDB TM 低至 0.43–0.53；CATH 域覆盖显示新颖度比天然蛋白高 2–5 倍；单序列 AF2 重折叠 TM 达 0.84–0.96（涵盖 >800 aa 超长链） | 第 4.2 节 |
| **Fig. 3** | 几何分子编程：对称性、子结构与三维形状 | (a) $C_n, D_n, T, O, I$ 对称群，最高达 60 亚基 / 60,000 残基；(b) DHFR 半蛋白补全、VHH CDR 重建与无序基序外扩（$\alpha\beta\beta$、胰凝乳蛋白酶三联体、EF-hand）；(c) 26 个拉丁字母 + 10 个阿拉伯数字点云形状生成 | 第 4.3 节 |
| **Fig. 4** | 语义与自然语言条件生成 | (a) ProClass 二级结构 CATH Class（$C_1, C_2, C_3$）；(b) CATH Topology（Rossmann `3.40.50`、Ig `2.60.40`、稀有 $\beta$-barrel `2.40.155`）；(c) 125M GPT-Neo 自然语言文本提示引导 | 第 4.4 节 |
| **Fig. 5** | 310 个设计蛋白的湿实验表征与 X-ray 晶体结构 | 无 AF2 过滤直接筛选 268 无条件 + 42 语义条件蛋白；split-GFP 溶解度筛选；10 个纯化蛋白 CD（$\alpha$ $R^2=0.84$, $\beta$ $R^2=0.51$）与 DSC；`UNC_079`（8TNM, 1.1 Å, RMSD 1.1 Å）与 `UNC_239`（8TNO, 2.4 Å, RMSD 1.0 Å）晶体结构 | 第 4.5 节、第 5 节 |
| **Ext. Data Table 1** | 10 个纯化蛋白的 DSC 热稳定性数据 | 涵盖 `UNC_018/079/096/159/163/194/239` 与 `SEM_011/018/038` 的 $T_{\text{onset}}$、$T_{m1}/T_{m2}$、量热焓 $\Delta H_{\text{cal}}$ 与范特霍夫焓 $\Delta H_{\text{vH}}$（$T_m$ 范围 55.26–77.77 °C） | 第 5.2 节 |
| **Ext. Data Table 2** | 2 个 X-ray 晶体结构数据收集与精修统计 | `UNC_079`（PDB `8TNM`，空间群 $P4_32_12$，1.10 Å，Ramachandran 100% favored）与 `UNC_239`（PDB `8TNO`，空间群 $P2_12_12_1$，2.36 Å，Ramachandran 97.58% favored）完整晶体学指标 | 第 5.3 节 |
| **原理图 1** | 各向同性高斯噪声 vs. 相关聚合物扩散 | 直观对比普通扩散的“原子散沙”与 Chroma 保留共价键链连接与球状回转半径的聚合物扩散路径 | 第 3.1 节 |
| **原理图 2** | $O(N^2)/O(N^3)$ 全连接 vs. $O(N\log N)$ 随机长程图 | 对比传统稠密交互矩阵的算力瓶颈与 Chroma 借鉴 Fast $N$-body 的稀疏长程图消息传递及等变几何求解 | 第 3.2 节 |
| **原理图 3** | 免重训练贝叶斯可组合条件器框架 | 展示固定时间先验 $\log p_t(x)$ 与多路条件器（对称性、子结构、点云形状、语义）的线性叠加与引导去噪机制 | 第 3.4 节 |

## 3. 四大核心技术突破深度剖析（直觉 $\rightarrow$ 数学与算法）

### 3.1 突破一：符合聚合物统计物理的相关扩散过程（Correlated Polymer Diffusion）

#### 物理直觉：为什么不能把蛋白质直接“炸成散沙”？
在计算机视觉的扩散模型（如 DDPM、Stable Diffusion）中，前向加噪过程是对每个像素独立施加各向同性高斯噪声（Isotropic Independent Gaussian Noise），最终图像彻底变成无结构的白噪声雪花。如果直接把这套方法搬到三维蛋白质原子坐标上，会发生什么物理灾难？

1. **共价键瞬间崩解**：相邻两个氨基酸的 $C_\alpha$ 原子在天然蛋白中严格相距约 $3.8\ \text{Å}$，但独立高斯噪声会把它们随机抛向三维空间的任意角落，相邻残基距离轻易飙升至数十埃，逆向去噪时神经网络不得不耗费大量容量去重新“拼回一条连续的肽链”。
2. **尺度的物理失配**：随着蛋白质链长 $N$ 增加，真实球状蛋白质的三维尺寸（以回转半径 $R_g$ 衡量）遵循经典高分子物理学中的**坍缩球状体标度律（Globular Polymer Scaling Law）**，即 $R_g \propto N^{1/3}$（`[背景补充]` 理想无规线团为 $N^{1/2}$，自回避良溶剂链为 $N^{3/5}$，而天然折叠蛋白受疏水坍缩驱动接近紧致球体 $N^{1/3}$）。如果所有原子都服从固定方差的独立高斯分布，无论 50 个残基还是 5,000 个残基，噪声点云的半径都会挤在同一个固定大小的球里，导致大蛋白在加噪终点发生严重的非物理原子拥挤与重叠！

Chroma 的核心物理洞见在于：**前向加噪的终点不应该是“一盘散沙”，而应该是一个“随机坍缩的高分子聚合物（Random Collapsed Polymer）”**。在这个终点分布里，肽链的顺序连接性（相邻残基距离合理）和随链长变化的全局回转半径统计规律都被天然保留，神经网络在逆向去噪时无需从零学习“什么是多肽链”，而可以把全部表达能力聚焦在**二级结构形成、疏水核心堆积与长程拓扑折叠**上。

![各向同性高斯噪声与Chroma相关聚合物扩散对比原理图](../attachments/Zotero/ingraham2023Illuminating/principle1_correlated_polymer_diffusion.webp)

> [!tip] 原理插图导读：相关聚合物扩散的物理本质
> - **上半行（传统各向同性独立高斯扩散）**：随着时间步 $t: 0 \to 1$，每个残基坐标彼此独立地加入同方差高斯噪声，肽链共价拓扑迅速断裂，最终退化为无连接、密度失配的“三维散沙点云”。逆向重建时模型被迫耗费大量算力重连主链并消除严重原子碰撞。
> - **下半行（Chroma 相关聚合物扩散）**：前向过程在协方差结构中编码了**链连接性（Chain Connectivity）**与**回转半径约束（$R_g$ Constraints）**。即便到达最大噪声态 $x_1$，系统依然保持为一条连续的、致密程度与天然球状蛋白一致的“随机坍缩聚合物”。逆向去噪只需沿物理流形微调局域与长程折叠，大幅提升样本保真度与长链泛化能力。

#### 数学表述与模型参数化
设 $x_0 \in \mathbb{R}^{N \times 4 \times 3}$（或主链重原子坐标）表示一条真实蛋白质复合物的三维主链坐标，$t \in [0, 1]$ 为连续扩散时间。
- **前向相关扩散（Forward Correlated Diffusion）**：通过一个具有非对角协方差结构（编码相邻残基键合相关性与全局回转半径约束）的高斯随机微分方程（SDE），将天然结构 $x_0$ 逐步映射为满足聚合物距离统计规律的随机坍缩链 $x_1$。`[注]` 协方差矩阵的精确解析分解与线性时间 $O(N)$ 采样/求逆算法细节位于论文外部补充材料（Supplementary Appendix），本 PDF 正文未列出显式矩阵元素，故精确闭式参数标记为**原文未报告**。
- **逆向最优去噪器参数化（Reverse Optimal Denoiser）**：与传统直接预测噪声 $\epsilon_\theta$ 不同，Chroma 将逆向漂移项直接参数化为一个时间依赖的最优去噪器：
  $$\hat{x}_\theta(x_t, t) \approx \mathbb{E}[x_0 \mid x_t]$$
  它接收任意噪声时刻 $t$ 的带噪三维结构 $x_t$，直接输出对干净主链结构 $x_0$ 的一次性预测 $\hat{x}_\theta(x_t, t)$（见 Fig. 1a–b）。这一参数化带来两大工程红利：
  1. 在去噪的每一步，任意基于干净结构训练的外部物理约束或神经分类器（如 ProClass、点云形状匹配）都可以直接作用在实时预测的干净结构 $\hat{x}_\theta(x_t, t)$ 上，为免重训练条件生成奠定数学基础；
  2. 易于施加精确的立体化学与全局几何一致性损失。

### 3.2 突破二：亚二次复杂度随机长程图神经网络与等变几何求解器

#### 工程直觉：天体物理 Fast $N$-body 算法如何拯救蛋白质大模型？
在包含 $N$ 个残基的蛋白质复合物中，如果让每个残基都与其他所有残基直接交互（如 AlphaFold2 Evoformer 中的 Pair Representation 与 Triangle Attention），边数和显存按 $O(N^2)$ 增长，三角更新计算量更按 $O(N^3)$ 爆炸。当 $N=3{,}000$ 甚至 $N=60{,}000$ 时，光是存储 $N \times N$ 的特征张量就需要数百 GB 乃至数十 TB 显存，彻底不可行。

天体物理学早在 1986 年就面临过完全相同的问题（Barnes–Hut 算法等 Fast $N$-body 方法）：模拟星系中数百万颗恒星的万有引力时，每颗恒星不需要与星系另一端的所有恒星逐一精确配对计算——**近处需要高分辨率密集交互，远处只需要稀疏、随机采样或粗粒化的长程信息传递即可精确捕捉全局场**。

Chroma 将这一思想直接移植到蛋白质图神经网络中：
1. **随机长程稀疏图（Random Long-Range Graph Neural Network）**：为每个残基构建混合邻域——包含局部空间 $k$-近邻（捕捉氢键、二级结构与紧密疏水堆积）以及按距离衰减概率随机采样的长程边（捕捉跨结构域与跨亚基的全局排布）。整个图的边数严格控制在 **$O(N)$ 或 $O(N\log N)$** 量级。
2. **置信度加权的相对几何预测 + 等变几何求解器（Equivariant Geometry Solver）**：直接让神经网络回归全局笛卡尔坐标容易破坏 $SE(3)$ 旋转平移等变性，且难以协调远距离残基的整体刚体漂移。Chroma 的随机图网络并不直接吐出绝对坐标，而是预测边上的**带置信度权重的残基间相对几何关系（Confidence-Weighted Predicted Inter-Residue Geometries）**；随后将其送入一个高速**等变几何求解器**，在全局范围内求解出一个与所有局部相对几何约束最一致的三维共识结构 $\hat{x}_\theta(x_t, t)$。

![传统O(N^2)/O(N^3)稠密网络与Chroma亚二次随机长程图网络对比原理图](../attachments/Zotero/ingraham2023Illuminating/principle2_subquadratic_random_graph.webp)

> [!tip] 原理插图导读：亚二次复杂度如何打破千残基显存墙
> - **左侧（传统全连接 / Evoformer 架构）**：必须维护完整的 $N \times N$ 残基对张量并执行三角注意力，时间与显存复杂度呈 $O(N^2) / O(N^3)$ 峭壁式攀升，常规单卡 GPU 在千残基量级即遭遇 OOM（显存溢出）。
> - **右侧（Chroma 稀疏长程图 + 等变求解器）**：借鉴天体物理 Fast $N$-body 策略，每个节点仅连接局部近邻与按距离随机采样的长程边，总边数仅为 $O(N)$ 或 $O(N\log N)$；网络预测带置信度权重的相对残基几何，再由等变几何求解器快速拼装出全局 3D 主链。正是这一架构让 Chroma 能够在单张普通 **NVIDIA V100 GPU** 上仅用数分钟生成 **>3,000 残基**的复合物，并在结合对称性条件器后一举触及 **60 亚基、60,000 残基、>240,000 原子**的病毒衣壳级巨型复合物。

#### 序列与侧链设计网络（Design Network）与消融实验
在主链扩散采样获得三维主链 $x_0$ 后，Chroma 通过一个独立的**图神经网络设计网络（Graph-Based Design Network，见 Fig. 1a 右上）**，以生成的主链为条件，联合预测氨基酸序列与全原子侧链构象，从而构成完整的“主链 + 序列 + 全原子侧链”联合生成模型。
- 论文在外部补充材料（Supplementary Fig. 22 / Appendix L）中对 **7 种模型配置**开展了系统消融实验，正文总结证实：相关聚合物扩散、随机长程图连接、等变几何求解器与低温采样等每一项核心组件都对**模型对数似然（Likelihood）**与 **in silico 重折叠率（Refolding）** 产生了可测量的正向增益（具体 7 组消融数值表位于外部 Appendix L，本 PDF **原文未报告**）。

### 3.3 突破三：通用低温采样算法（Low-Temperature Sampling）

#### 物理直觉：用“退火温度”换取高概率、高可设计性的精细结构
`[背景补充]` 在统计物理的玻尔兹曼分布 $p_T(x) \propto p(x)^{1/T}$ 中，当温度 $T = 1$ 时我们从原始分布采样；当降低温度 $T < 1$（即提高逆温 $\beta = 1/T > 1$）时，概率密度会向高似然的深势阱集中，低概率的畸变构象被指数级抑制，代价是构象熵（多样性）随之下降。

在扩散模型中，由于我们只有每一步的分数函数 $\nabla_x \log p_t(x)$ 而没有显式的归一化常数，不能直接对边缘分布做幂次缩放。Chroma 设计了一种**通用的低温扩散采样算法（Low-Temperature Sampling）**，通过修正逆向扩散过程，使其能够近似从低温sharpened 分布中采样，从而在不重新训练模型的前提下，让用户按需在**“高样本质量 / 高似然”**与**“高构象多样性 / 高熵”**之间自由滑动权衡。

> [!warning] 低温采样的已知副作用（原文坦诚披露）
> 论文在正文明确指出，在 **Chroma v.1** 中启用低温采样虽然大幅提升了结构规整度与重折叠率，但同时引入了一个系统性偏差：**生成结构中 $\alpha$-螺旋（$\alpha$-helix）的比例相对于天然 PDB 数据库出现过度表征（Overrepresentation），而 $\beta$-折叠（$\beta$-strand）比例偏低**。这与直觉完全一致——$\alpha$-螺旋是局域氢键驱动、能量面更平滑、模型似然更容易拉高的二级结构，低温浓缩时自然更容易被优先采样；而这一偏差可以通过下文介绍的语义条件器（如强制指定 CATH Class $C_2$ Mainly Beta）加以纠正。

### 3.4 突破四：免重训练的贝叶斯可组合条件器（Composable Conditioners）

#### 数学直觉：把“蛋白质设计”写成一行贝叶斯公式
Chroma 最具革命性的设计哲学是将“按需设计蛋白质”形式化为**时间依赖的贝叶斯后验推断**：
$$\log p_t(x \mid y) = \log p_t(x) + \log p_t(y \mid x) + \text{const}$$
对其求关于坐标 $x$ 的梯度（分数函数 Score Function），归一化常数自动消去：
$$\nabla_x \log p_t(x \mid y) = \nabla_x \log p_t(x) + \sum_{k=1}^{K} w_k \, \nabla_x \log p_t(y_k \mid x)$$

- **第一项 $\nabla_x \log p_t(x)$**：由主干扩散模型提供，代表**通用的、与任务无关的蛋白质物理先验**（保证生成的东西无论怎么被拉扯，始终像一个真实可折叠的蛋白质）。
- **第二项 $\sum_k w_k \nabla_x \log p_t(y_k \mid x)$**：由任意数量 $K$ 个相互独立的**条件器（Conditioners）**提供，既可以是**硬约束（Hard Constraints，如严格对称群投影）**，也可以是**软惩罚 / 神经分类器梯度（Soft Restraints，如点云最优传输距离、CATH 分类器、GPT-Neo 文本似然）**。

因为所有条件器都在**推理（采样）期**作为外挂能量项/梯度项注入，Chroma **完全不需要为任何新任务重新训练主干扩散模型**，且任意多个条件器可以像乐高积木一样自由拼装组合（例如：对称性 + 催化三联体子结构 + 特定点云形状 + 指定 CATH 折叠语义）。

![免重训练贝叶斯可组合条件器框架原理图](../attachments/Zotero/ingraham2023Illuminating/principle3_composable_bayesian_conditioners.webp)

> [!tip] 原理插图导读：贝叶斯后验如何实现“蛋白质编程”
> - **核心公式**：上方汇总了 Chroma 的条件生成总方程 $\log p_t(x|y) = \log p_t(x) + \sum_k \log p_t(y_k|x)$，其中固定先验流提供蛋白质折叠语法，外部条件器提供设计意图。
> - **四大可组合条件器模块**：图中自上而下展示了四类即插即用模块——**对称性（Symmetry，$C_n/D_n/T/O/I$ 群镶嵌）**、**子结构（Substructure，固定框架/基序的补全与外扩）**、**三维形状（Volumetric Shape，基于最优传输距离的点云贴合）**与**语义/自然语言（Semantics，ProClass CATH 分类器与 GPT-Neo 文本引导）**。
> - **严谨标注**：图中最左侧起点简写为高斯噪声态，需注意在 Chroma 实际实现中，该先验起点 $x_1$ 并非无结构的各向同性白噪声，而是第 3.1 节所述的**随机坍缩聚合物先验**。

#### 四大条件器的具体工程机制汇总

| 条件器类型 | 数学 / 算法机制 | 典型验证任务与规模 | 关键局限（原文披露） |
| :--- | :--- | :--- | :--- |
| **对称性（Symmetry）** | 在能量函数中通过对称群操作对不对称亚基（Asymmetric Subunit）进行空间镶嵌（Tessellation），强制多链构象严格满足群对称 | 环状 $C_3, C_4, C_6, C_8$；二面体 $D_3, D_4, D_6, D_8$；四面体 $T$；八面体 $O$；二十面体 $I$（高达 **60 亚基、60,000 残基、>240,000 原子**） | 高度依赖亚二次 GNN 架构方能扩展至病毒衣壳规模 |
| **子结构（Substructure）** | 固定目标局部三维坐标，支持**对齐注册模式（Registered）**与**无序非注册模式（Unregistered，无需预先指定基序在序列中的位置与先后顺序）** | **Infilling（补全）**：用平面将人源 DHFR（PDB `1DRF`）拦腰截断后跨多处断链重建另一半；切除并重建 VHH 纳米抗体 CDR 环。；**Outfilling（外扩）**：围绕 $\alpha\beta\beta$ 堆积基序、胰凝乳蛋白酶催化三联体、EF-hand $\text{Ca}^{2+}$ 结合基序生长完整支架 | 跨多链断口或极精细原子催化构象的湿实验功能活性本文尚未测试 |
| **三维形状（Volumetric Shape）** | 构造基于蛋白质原子与用户给定三维点云之间的**最优传输距离（Optimal Transport Distance）**的启发式分类器梯度 | 压力测试全部 **26 个拉丁字母（A–Z）** 与 **10 个阿拉伯数字（0–9）**（字体来源：Liberation Sans），均选自高 in silico 重折叠率协议 | 强几何形变会与天然折叠偏好竞争，需精细调节权重 |
| **语义与自然语言（Semantics & Text）** | ① **ProClass** 神经分类器：在带噪/预测结构上预测 CATH Class 与 Topology 概率并回传梯度；；② **Caption 模型**：微调多标签预测器去偏置预训练 125M 参数 **GPT-Neo**（`EleutherAI/gpt-neo-125m`）作为结构文本描述预测器 | CATH Class（$C_1$ 全 $\alpha$、$C_2$ 全 $\beta$、$C_3$ $\alpha+\beta$）；CATH Topology（高频 Rossmann `3.40.50`、Ig `2.60.40`、稀有 $\beta$-barrel `2.40.155`）；自然语言提示（如 *"crystal structure of a Rossmann fold"*、*"crystal structure of a Fab antibody fragment"*） | 对训练集中**极稀有拓扑**（如占比仅 0.07% 的 `2.40.155` $\beta$-桶）虽能拉高分类器概率（0.00 $\to$ 0.81），但可能出现 $\beta$-桶未完全闭合或 Ig 拓扑偏离经典折叠的现象；自然语言提示的语义对齐与时间零点困惑度（CP）并不总是严格单调对应 |

## 4. 全文主图（Fig. 1 – Fig. 5）逐图逐 Panel 深度解剖

### 4.1 Fig. 1：Chroma 总体架构与可编程生成框架

![Fig. 1 Chroma总体架构](../attachments/Zotero/ingraham2023Illuminating/fig1_chroma_overview.webp)

- **Panel a（前向/逆向聚合物扩散与全原子联合设计）**：
  - **右 $\rightarrow$ 左（训练期：Forward Polymer Diffusion）**：将一个真实的多链蛋白质复合物主链 $x_0$（图示为一个跨膜螺旋束与伴侣蛋白结合的复合物）逐步施加带链连接与回转半径约束的相关噪声，最终退化为左侧致密的随机坍缩聚合物 $x_1$。注意各条肽链用不同颜色标出，即使在 $x_1$ 状态，每条链依然各自成团连续，没有散开成无序气体。
  - **左 $\rightarrow$ 右（生成期：Reverse Polymer Diffusion）**：从随机坍缩态 $x_1$ 出发，反复调用时间依赖的最优去噪器 $\hat{x}_\theta(x_t, t)$，一步步从模糊聚合物中“结晶”出清晰的二级结构与多链界面 $x_0$。
  - **右上角（Design Network）**：主链 $x_0$ 确定后，图神经网络设计网络在其上同步生成氨基酸序列与全原子侧链构象，右侧放大框清晰展示了紧密嵌合的侧链原子堆积。
- **Panel b（亚二次随机长程图网络与等变几何求解器解剖）**：
  - 放大展示了单步去噪 $x_t \to \hat{x}_\theta(x_t, t)$ 的内部黑盒：带噪结构 $x_t$ 首先进入包含 $O(N)$ 或 $O(N\log N)$ 条稀疏长程边的**随机图神经网络**；中间示意图直观画出了残基局部坐标系（红绿蓝三轴）与残基间带箭头的相对几何预测边（**Confidence-weighted predicted inter-residue geometries**）；最后由**等变几何求解器（Equivariant Geometry Solver）**整合局部相对几何约束，解算出全局一致的预测去噪主链 $\hat{x}_\theta(x_t, t)$。
- **Panel c（免重训练的贝叶斯可组合条件器）**：
  - 直观展示了公式 $\log[p_t(x)] + \log[p_t(y|x)] \to \log[p_t(x|y)]$。四枚图标分别对应对称性（彩色多边形星）、子结构（蓝白螺旋局部高亮）、三维形状（立体剪影点云）与语义分类树（CATH 层次树）。

### 4.2 Fig. 2：无条件采样的结构多样性、新颖性与单序列可重折叠性

![Fig. 2 无条件采样分析](../attachments/Zotero/ingraham2023Illuminating/fig2_unconditional_samples.webp)

作者利用 Chroma v.0 与 v.1 无条件采样了 **100,000 个单链蛋白** 与 **20,000 个蛋白复合物**，并从三个正交维度对其分布质量进行了系统评估：

- **Panel a（代表性无条件样本画廊）**：
  - 展示了丰富且高二级结构含量的单体与多链复合物拓扑，包括左上角的经典 **TIM 桶（Triose-Phosphate Isomerase barrel）** 样折叠、中右侧极具视觉冲击力的**抗体–抗原样复合物（Antibody–Antigen-like Complex）**，以及大量全新排布的螺旋束与 $\beta$-折叠片组合。
  - 关键防记忆检验：对于中右侧的抗体–抗原样复合物，作者在全 PDB 中检索其两条“抗原”链的最相似天然结构，最近邻 TM-score 仅分别为 **0.46** 和 **0.43**（远低于同折叠阈值 0.5），强力证明 Chroma 并非机械背诵训练集复合物，而是真正学到了多链界面的物理互补语法。
- **Panel b & c（结构新颖性随链长急剧攀升）**：
  - Panel b 展示了 4 个典型无条件生成结构（彩色）与其全 PDB 最近邻（灰色）的叠合，最近邻 TM-score 仅在 **0.46、0.53、0.50、0.51** 徘徊。
  - Panel c 的柱状图定量揭示了一个重要规律：在短链区间 `[50–150]` aa，由于天然蛋白小结构域空间已相对饱和，绝大多数生成样本能找到 `TM > 0.5` 的近邻（蓝色柱接近 1.0），但仍有极少样本达到 `TM > 0.9`（绿色柱极低，无抄袭）；而一旦链长超过 **350–450 残基**，找到 `TM > 0.5` 近邻的概率断崖式跌破 15%，到 **550–1,000 残基**区间更是降至约 5% 以下——说明 Chroma 在中长链区域大规模涌现出自然界前所未见的高阶折叠架构。
  - 论文正文补充了 **CATH 结构域贪心覆盖新颖度评估**（计算以 TM > 0.5 覆盖 80% 残基所需的最少 CATH 结构域数并按链长归一化）：天然蛋白主链每单位长度所需的 CATH 结构域数量比 Chroma 生成主链**少约 2–5 倍**，进一步印证 Chroma 并非简单拼贴已知结构域。
- **Panel d & e（严苛的“单序列” in silico 重折叠验证）**：
  - 值得注意的是，与许多同行工作为每个主链设计 8–100 条序列再挑最好的一条送入 AlphaFold2 不同，这里作者对每个生成结构**仅用 Chroma 设计网络采样单条序列（Only a single sequence sample per structure）**，直接用 AlphaFold2（以及 ESMFold、OmegaFold）进行无模板重折叠评估。
  - Panel d 展示了 4 个高重合度重折叠案例（设计模型 vs. AF2 预测），重折叠 TM-score 高达 **0.84、0.93、0.96、0.91**。
  - Panel e 的散点图显示，虽然重折叠 TM-score 随长度增加总体呈下降趋势（长链折叠与 AF2 无 MSA 单序列预测难度双双陡增），但即便在 **>800 残基**的超长区间，依然能观察到大量成功重折叠的高 TM-score 样本。

### 4.3 Fig. 3：几何分子编程——对称性、子结构与三维点云形状

![Fig. 3 几何分子编程](../attachments/Zotero/ingraham2023Illuminating/fig3_geometric_conditioning.webp)

- **Panel a（全点群对称复合物生成，最高达 60,000 残基）**：
  - 顶部展示了循环群 $C_3, C_4, C_6, C_8$，中部展示了二面体群 $D_3, D_4, D_6, D_8$，右侧依次展示了柏拉图立体点群——四面体 $T$（12 亚基）、八面体 $O$（24 亚基）和二十面体 $I$（60 亚基）。
  - 最右侧的巨型二十面体复合物包含 **60 个亚基、总计 60,000 个氨基酸残基（超过 240,000 个重原子）**，达到了大型病毒衣壳的尺度。这完全归功于对称条件器与亚二次 $O(N)/O(N\log N)$ 架构的协同发力。
- **Panel b（子结构条件生成：Infilling 补全与 Outfilling 外扩）**：
  - **前两行（注册对齐型 Infilling）**：
    - 第 1 行 **Human DHFR（人二氢叶酸还原酶，PDB `1DRF`）**：用一个三维平面把天然酶直接“腰斩”成两半，保留灰色一半（跨越多处断链），让 Chroma 从头补全缺失的彩色另一半，生成出多个拓扑合理且平滑衔接断口的新变体。
    - 第 2 行 **VHH 纳米抗体（VHH Antibody）**：固定灰色抗体框架区（Framework），切除并重新生成彩色互补决定区（CDR）环，直接对应抗体亲和力成熟与从头设计场景。
  - **后三行（非注册型 Outfilling，不预设基序在序列中的位置与顺序）**：
    - 第 3 行 **$\alpha\beta\beta$ 堆积基序（abb motif）**；
    - 第 4 行 **胰凝乳蛋白酶催化三联体（Chymotrypsin triad）**——由序列上远隔但空间上精密对准的离散主链片段组成，Chroma 自动搜索合理的连接拓扑并外扩出完整支架；
    - 第 5 行 **EF-hand $\text{Ca}^{2+}$ 结合基序**——成功在多样的全 $\alpha$ 螺旋支架中精准承载该金属结合环。
- **Panel c（三维点云体积形状条件生成：字母表与数字）**：
  - 使用 Liberation Sans 字体生成三维点云，借助**最优传输距离（Optimal Transport Distance）**引导扩散，硬生生用折叠蛋白主链拼出了全部 **26 个拉丁字母（A–Z）** 和 **10 个阿拉伯数字（0–9）**，且图注特别强调所有展示结构均选自**高 in silico 重折叠率**的生成协议（Supplementary Appendix K），证明它们并非勉强拉扯出的无序乱麻，而是具备真实物理可折叠性的“纳米建筑”。

### 4.4 Fig. 4：语义与自然语言条件生成

![Fig. 4 语义与自然语言条件生成](../attachments/Zotero/ingraham2023Illuminating/fig4_semantic_conditioning.webp)

- **Panel a（CATH Class 二级结构条件控制）**：
  - 顶行展示无条件生成的随机样本（混合二级结构）；
  - 下方三行展示施加 **ProClass** 分类器梯度后，模型精准响应三个一级 CATH 分类代码：**$C_1$（Mainly Alpha，全 $\alpha$ 螺旋束）**、**$C_2$（Mainly Beta，全 $\beta$ 折叠片/三明治）**与 **$C_3$（Alpha Beta，$\alpha/\beta$ 混合折叠）**。这一能力直接弥补了低温采样偏爱 $\alpha$-螺旋的倾向。
- **Panel b（CATH Topology 细粒度拓扑条件控制与“稀有类瓶颈”）**：
  - 对比了无条件样本（顶行）、CATH 拓扑条件样本（中行）与天然经典范例（底行）的 ProClass 预测概率：
    - **左列：高频 Rossmann 折叠（CATH `3.40.50`，占训练集 14.0%）**——预测概率从无条件的 $P = 0.06$ 跃升至条件生成的 $P = 0.55$（天然经典范例 $P = 0.98$），生成结构呈现典型的 $\beta-\alpha-\beta$ 交替三层夹心拓扑；
    - **中列：高频免疫球蛋白折叠 Ig fold（CATH `2.60.40`，占训练集 9.8%）**——预测概率从 $P = 0.00$ 飙升至 $P = 0.86$（天然经典范例 $P = 0.59$），但原文坦诚指出部分生成样本的 Ig 拓扑细节仍可能偏离经典天然配对；
    - **右列：极稀有 $\beta$-桶折叠（CATH `2.40.155`，仅占训练集 0.07%）**——预测概率从 $P = 0.00$ 拉升至 $P = 0.81$（天然经典范例 $P = 0.996$），但细看生成结构可发现 $\beta$-桶边缘并未完全闭合。这生动揭示了**分类器引导扩散中的“对抗性过优化 / 稀有类先验支撑不足”现象**：当目标折叠在先验分布中过于稀疏时，梯度容易找到满足分类器却在全局拓扑上留有瑕疵的捷径。
- **Panel c（自然语言文本提示引导：Text-to-Protein 雏形）**：
  - 将微调后的多标签结构表征器接入 125M 参数的 **GPT-Neo** 语言模型，构造结构描述（Caption）似然引导，用**时间零点文本困惑度（Time-zero Caption Perplexity, CP，越低越好）**衡量图文匹配度：
    - **左列提示**：*"crystal structure of a Rossmann fold"* ——无条件样本 CP = 4.01（长螺旋束），条件生成样本 CP = 4.00（明显转变为 $\alpha/\beta$ 类 Rossmann 构型，天然经典范例 CP = 4.17）；
    - **右列提示**：*"crystal structure of a Fab antibody fragment"* ——无条件样本 CP = 2.21，条件生成样本 CP = 1.73（清晰呈现出双链、多免疫球蛋白结构域组成的 Fab 样复合物轮廓，逼近天然经典范例 CP = 1.44）。
  - 原文非常诚实地评价：在高频结构类别上已初见语义对齐曙光，但 CP 数值与视觉语义匹配度并不总是严格一致，距离成熟的自然语言精准编程仍有距离。

### 4.5 Fig. 5：无 AF2 过滤的 310 个蛋白湿实验验证与高分辨率 X-ray 晶体结构

![Fig. 5 湿实验验证与晶体结构](../attachments/Zotero/ingraham2023Illuminating/fig5_experimental_validation.webp)

- **Panel a（颠覆常规的湿实验筛选漏斗）**：
  - 完整流程为：Chroma v.0 低温采样主链 $\to$ Chroma 设计网络生成序列 $\to$ **仅按模型自身高似然筛选（Select high likelihood, no refolding filter）** $\to$ 大肠杆菌（*E. coli*）可溶性筛选 $\to$ 表达纯化 $\to$ 圆二色光谱（CD）、差示扫描量热（DSC）与 X-ray 晶体学解析。
  - **关键科学意义**：当时绝大多数从头设计论文都会用 AlphaFold2 / ESMFold 对成千上万个候选做重折叠筛选（相当于借用 AF2 这个强外部裁判把不合格样本滤掉）。Chroma 故意**彻底关闭所有重折叠过滤与物理能量打分过滤**，直接把模型自己认为“高似然”的 310 个蛋白（268 个无条件 + 42 个语义条件：12 $\alpha$、13 $\beta$、11 $\alpha/\beta$、6 $\beta$-barrel）送进湿实验——这是对生成模型自身概率分布真实性的最硬核“盲考”。
- **Panel b（split-GFP 高通量可溶性筛选曲线）**：
  - 展示无条件设计第 1 批 **172 个蛋白**（链长 100–450 aa，三次生物学重复）按 split-GFP 分箱得分排序的分布图（红点为均值，误差棒为标准差）。**全部 172/172 个蛋白的得分均高于阴性对照（人 $\beta_3$ 肾上腺素能受体）**，顶部蛋白逼近阳性对照。
  - 独立 Western blot 核验显示：得分最高的 Top 20 中有 **19/20（95%）** 呈现明确的可溶性表达，而得分最低的 Bottom 20 中为 **0/20**，证明 split-GFP 筛选具有极高的信噪比。
- **Panel c & d（两套原子级 X-ray 晶体结构叠合）**：
  - **Panel c（`UNC_079`，PDB `8TNM`）**：X-ray 晶体结构（彩虹色）与 Chroma 设计模型（灰色）高度重合，分辨率高达 **1.1 Å**，主链 RMSD 仅 **1.1 Å**！右下角插图显示其全 PDB 最近邻为 `4NH2`（chain E），查询方向 TM-score = 0.7（目标方向仅 0.3），说明是显著新颖的拓扑。
  - **Panel d（`UNC_239`，PDB `8TNO`）**：X-ray 晶体结构（彩虹色）与设计模型（灰色）叠合，分辨率 **2.4 Å**（精修表精确值 2.36 Å），主链 RMSD 仅 **1.0 Å**！全 PDB 最近邻为 `6AFV`（chain A），查询方向 TM-score = 0.5（目标方向仅 0.23），属于高度新颖的全新折叠结构。
- **Panel e & f（10 个纯化蛋白的 CD 光谱、BeStSel 二级结构占比与 DSC $T_m$）**：
  - Panel e 展示了 7 个纯化无条件设计蛋白（`UNC_018, 079, 096, 159, 163, 194, 239`），除 `UNC_018` 无明显 DSC 信号外，其余 6 个均展现出清晰的折叠热变性峰（$T_m$ 介于 **55.3–76.3 °C**）。
  - Panel f 展示了 3 个纯化语义条件蛋白：`SEM_018`（$\alpha$-条件）、`SEM_038`（$\beta$-桶拓扑条件）与 `SEM_011`（$\alpha/\beta$ 混合条件），CD 曲线（190–250 nm 特征峰谷）与 BeStSel 反卷积柱状图清晰对应各自设计的二级结构类型！
- **Panel g & h（设计模型 vs. 实测 CD 二级结构相关性）**：
  - 跨越无条件与三类语义条件样本，Chroma 预测二级结构含量与实验 CD 推断含量呈现显著正相关：**$\alpha$-螺旋 $R^2 = 0.84$**（Panel g），**$\beta$-折叠 $R^2 = 0.51$**（Panel h）。

## 5. 湿实验与晶体学完整定量数据（Extended Data Tables 1–2）

### 5.1 高通量溶解度筛选与统计发现

在 310 个未经过任何 AF2 重折叠过滤的 *E. coli* 测试蛋白中，实验分组与核心统计规律如下：
- **无条件设计 Set 1（172 个，100–450 aa）**：split-GFP 三次生物学重复，**172/172** 高于阴性对照；Western blot 验证 Top 20 中 **19/20** 可溶表达，Bottom 20 中 **0/20**。
- **无条件设计 Set 2（96 个，100–950 aa）**：split-GFP 两次重复；Western blot 验证 Top 10 中 **9/10** 可溶表达。
- **语义条件设计（42 个，ProClass 引导）**：含 12 个 $\alpha$-条件、13 个 $\beta$-条件、11 个 $\alpha/\beta$ 混合、6 个 $\beta$-barrel 拓扑（`2.40.155`）；**40/42（95%）** 在 split-GFP 中高于阴性对照。
- **反直觉的相关性分析**：
  1. 链长与 split-GFP 溶解度得分呈**负相关**（越长越难在大肠杆菌中可溶表达）；
  2. 在校正链长因素后，**split-GFP 溶解度得分与 AF2 重折叠得分无显著相关性，且与结构新颖度（距 PDB 远近）也无显著相关性**——说明高度新颖的设计并不比接近天然折叠的设计更难表达；
  3. 若采取最严苛的保守口径（仅统计最终单独放大纯化并完成生物物理表征的蛋白），整体成功率为 **3%**（原文明确说明这是极保守下界，因为并非所有高 split-GFP 蛋白都送去逐一纯化结晶）。

### 5.2 Extended Data Table 1：10 个纯化蛋白的 DSC 热力学完整数据

下表逐项核录自原文 Extended Data Table 1（所有热变性曲线均采用 Non-Two State 模型拟合；焓单位为 $\text{kJ/mol}$，温度单位为 $^\circ\text{C}$）：

| 蛋白编号 | 类别 | DSC 数据质量 | 峰面积 (kJ/mol) | 浓度 ($\mu\text{M}$) | $T_{\text{onset}}$ ($^\circ\text{C}$) | $T_{m1}$ ($^\circ\text{C}$) | $\Delta H_{\text{cal},1}$ | $\Delta H_{\text{vH},1}$ | $T_{m2}$ ($^\circ\text{C}$) | $\Delta H_{\text{cal},2}$ | $\Delta H_{\text{vH},2}$ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `UNC_018` | 无条件 | No Signal | — | — | — | — | — | — | — | — | — |
| **`UNC_079`** | 无条件（8TNM） | Good | 104 | 21.9 | 39.46 | **56.41** | $105 \pm 1.37$ | $231 \pm 3.72$ | — | — | — |
| `UNC_096` | 无条件 | Good | 104 | 24.2 | 37.30 | **55.42** | $103 \pm 3.27$ | $224 \pm 8.76$ | — | — | — |
| `UNC_159` | 无条件 | Good | 188 | 18.6 | 48.45 | **72.49** | $189 \pm 1.69$ | $165 \pm 1.7$ | **85.90** | $7.99 \pm 0.92$ | $596 \pm 71.3$ |
| `UNC_163` | 无条件 | Good | 282 | 20.0 | 62.66 | **76.31** | $289 \pm 0.69$ | $338 \pm 0.99$ | — | — | — |
| `UNC_194` | 无条件 | Good | 151 | 13.0 | 41.15 | **58.07** | $157 \pm 0.68$ | $199 \pm 1.06$ | — | — | — |
| **`UNC_239`** | 无条件（8TNO） | Good | 423 | 15.6 | 30.19 | **55.26** | $431 \pm 2.79$ | $113 \pm 0.74$ | **67.63** | $20.3 \pm 1.63$ | $358 \pm 29.7$ |
| `SEM_011` | 语义（$\alpha/\beta$） | Low Signal | 70.9 | 36.4 | 33.69 | **64.37** | $73.5 \pm 0.61$ | $133 \pm 1.37$ | — | — | — |
| `SEM_018` | 语义（$\alpha$） | Good | 273 | 29.3 | 64.88 | **77.77** | $279 \pm 0.70$ | $351 \pm 1.09$ | — | — | — |
| `SEM_038` | 语义（$\beta$-barrel） | Good | 281 | 13.4 | 54.33 | **64.94** | $131 \pm 1.39$ | $330 \pm 4.26$ | **73.92** | $159 \pm 0.96$ | $782 \pm 4.85$ |

> [!warning] 精读交叉核查发现：Fig. 5f 与 Extended Data Table 1 的 $T_m$ 标签错位
> 逐格比对原文 **Fig. 5f** 图像标注与 **Extended Data Table 1** 原始拟合表，可发现一处发表版排版中的数值错位：
> - **Extended Data Table 1** 记录：`SEM_011` $T_{m1} = 64.37\ ^\circ\text{C}$，`SEM_018` $T_{m1} = 77.77\ ^\circ\text{C}$，`SEM_038` $T_{m1} = 64.94\ ^\circ\text{C}$（$T_{m2} = 73.92\ ^\circ\text{C}$）；
> - **Fig. 5f** 图像下方依次印刷：`SEM_018` 标为 $T_m = 64.4\ ^\circ\text{C}$，`SEM_038` 标为 $T_m = 77.8\ ^\circ\text{C}$，`SEM_011` 标为 $T_m = 64.9\ ^\circ\text{C}$。
> 可见 Fig. 5f 制图时将三者的 $T_{m1}$ 标签循环错位了一格（`64.4` 实为 `SEM_011`，`77.8` 实为 `SEM_018`，`64.9` 实为 `SEM_038`）。严谨引用时应以 **Extended Data Table 1** 的完整拟合表为准。

### 5.3 Extended Data Table 2：X-ray 晶体结构数据收集与精修全指标

| 晶体学指标 | `UNC_079`（PDB `8TNM`） | `UNC_239`（PDB `8TNO`） |
| :--- | :--- | :--- |
| **与 Chroma 设计模型主链 RMSD** | **1.1 Å** | **1.0 Å** |
| **全 PDB 最近邻结构与 TM-score** | `4NH2` chain E（Query TM = 0.7 / Target TM = 0.3） | `6AFV` chain A（Query TM = 0.5 / Target TM = 0.23） |
| **空间群（Space Group）** | $P 4_3 2_1 2$ | $P 2_1 2_1 2_1$ |
| **晶胞参数（Cell Dimensions）** | $a=b=59.54\ \text{Å},\ c=89.18\ \text{Å};\ \alpha=\beta=\gamma=90^\circ$ | $a=41.81\ \text{Å},\ b=80.61\ \text{Å},\ c=164.30\ \text{Å};\ \alpha=\beta=\gamma=90^\circ$ |
| **数据收集分辨率（最高壳层）** | **35.69–1.10 Å**（1.13–1.10 Å） | **45.30–2.36 Å**（2.42–2.36 Å；正文四舍五入为 2.4 Å） |
| **总衍射点 / 独立衍射点** | 810,223 (19,457) / 65,204 (4,392) | 173,460 (13,300) / 23,239 (1,716) |
| **$I / \sigma I$** | 15.2 (0.4) | 12.2 (1.8) |
| **完整度（Completeness）** | 99.2% (91.7%) | 98.2% (99.9%) |
| **冗余度（Redundancy）** | 12.4 (4.4) | 7.5 (7.8) |
| **$R_{\text{merge}}$ / $R_{\text{meas}}$ / $R_{\text{pim}}$** | 0.053 (2.34) / 0.057 (2.90) / 0.021 (1.68) | 0.067 (0.931) / 0.072 (0.999) / 0.026 (0.348) |
| **精修分辨率与衍射点数（$R_{\text{free}}$ 数）** | 35.69–1.10 Å；64,846（3,248）；完整度 98.73% | 45.29–2.36 Å；23,139（2,310）；完整度 97.76% |
| **$R_{\text{work}} / R_{\text{free}}$** | 0.2079 / 0.2195（另列 $R_{\text{factor}}$ 0.1870 / $R_{\text{free}}$ 0.2073） | 0.2814 / 0.3364（最高壳层 0.4486 / 0.5371） |
| **原子数（蛋白 / 水分子）** | 1,065 / 124 | 4,078 / 10 |
| **平均 B 因子（蛋白 / 水分子）** | 27.6 Å² / 38.5 Å² | 87.2 Å² / 73.4 Å² |
| **键长 / 键角 RMSD** | 0.005 Å / 0.839° | 0.005 Å / 0.84° |
| **Clashscore / C$\beta$ 偏差** | 4.18 / 0 | 5.85 / 0 |
| **Ramachandran Favored / Outliers** | **100.00%** / 0.00% | **97.58%** / 0.00% |
| **Rotamer Outliers / MolProbity Score** | 0.85% / **1.20** | 3.47% / **1.82** |

> [!info] 晶体学质量点评
> `UNC_079`（`8TNM`）达到 **1.10 Å 超高原子分辨率**，Ramachandran 合理区高达 **100.00%**，MolProbity 综合评分 **1.20**，证明未经任何物理力场松弛或 AF2 筛选的 Chroma 直接输出在局部立体化学与全局折叠上均可达到原子级精度；`UNC_239`（`8TNO`）虽然平均 B 因子较高（87.2 Å²）且 $R_{\text{free}}$ 偏高（0.3364），但其 4,078 个蛋白原子的不对称单元依然以 **1.0 Å** 的极小主链偏差精确复现了设计构象，且在 PDB 中无高同源结构（Target TM 仅 0.23），是极具说服力的全新折叠从头设计实证。

## 6. 训练数据、软件技术栈与同类前沿模型横向定位

### 6.1 训练数据与开源软件生态（据 Methods 与 Reporting Summary）
- **核心训练数据库**：PDB（检索日期 2022-03-20）、UniProt `2022_01`、PFAM `35`；序列聚类与预处理使用 `USEARCH 11.0.667`、`mmseqs2 13.45111`、`pyRosetta 2022.49`。训练/验证/测试集 PDB 划分列表公开于 Zenodo (`10.5281/zenodo.8285077`)。
- **深度学习与验证软件栈**：主框架 `PyTorch 1.11.0`；in silico 结构验证使用 `AlphaFold v2.3.1`（`localcolabfold v1.5.1`）、`ESMFold 2.0.0`、`OmegaFold v1.1.0`；自然语言条件器基于 `EleutherAI/gpt-neo-125m`；二级结构与结构比对使用 `Stride`、`BeStSel`、`TM-align (2019/08/22)`、`CATH S40 4.3`、`PDB100 (2023/08/04)`、`Foldseek 5-53465f0`、`Phaistos 1.0`（Gauss integrals）与 `UMAP 0.5.3`；湿实验 Nanopore 测序分析使用 `Bonito 0.6.1`、`SeqKit v2.3.1`、`Minimap2 v2.23`、`samtools v1.16.1`、`pysam v0.20.0`。
- **具体网络超参数说明**：层数、隐藏维度、学习率曲线、扩散时间调度精确常数与优化器超参数均放在论文外部补充材料（Supplementary Appendices），本 PDF 正文及 Methods 节中**原文未报告**。

### 6.2 Chroma 与同期/后续代表性蛋白质生成模型对比

`[背景补充]` 为帮助把握 Chroma 在 2021–2026 年蛋白质生成范式演进中的历史坐标，下表将其与同期及后续代表工作做横向对照：

| 维度 | **Chroma** (Ingraham et al., *Nature* 2023) | **RFdiffusion** (Watson et al., *Nature* 2023) | **FrameDiff** (Yim et al., *ICML* 2023) | **Proteina** (Geffner et al., 2025) |
| :--- | :--- | :--- | :--- | :--- |
| **噪声/先验设计** | **相关聚合物扩散**（保留链连接与 $R_g$ 标度） | $SE(3)$ 刚体帧独立扩散（平移高斯 + 旋转 $IGSO(3)$） | $SE(3)$ 独立黎曼扩散 | 流匹配（Flow Matching） |
| **主干架构与复杂度** | **随机长程 GNN + 等变求解器**，$O(N)/O(N\log N)$ | RoseTTAFold 微调（含 Pair/三角更新），$O(N^2)/O(N^3)$ | IPA（Invariant Point Attention），$O(N^2)$ | 扩展非等变 Transformer 架构 |
| **最大演示规模** | **60,000 残基**（60 亚基二十面体）；单 V100 可生 >3,000 aa | 数百至 ~1,000+ 残基（受 $O(N^2)$ 限制） | 约 100–500 残基 | 大规模单体生成 |
| **条件控制范式** | **免重训练贝叶斯可组合条件器**（对称/子结构/点云/CATH/文本） | 任务专用微调 + 势能引导（极擅长蛋白结合体与对称体） | 以无条件主链生成为主 | 分层语义与流匹配引导 |
| **序列与侧链** | **内置全原子 Design Network 联合建模** | 需外接 ProteinMPNN 设计序列 | 需外接 ProteinMPNN | 需外接序列设计网络 |
| **湿实验验证策略** | **刻意禁用 AF2 过滤**，310 蛋白盲测 + 2 个晶体结构（1.1/2.4 Å） | 结合 ProteinMPNN + AF2 严格筛选，高湿实验结合体成功率 | 计算验证为主 | 计算验证为主 |

## 7. 局限性、客观批判与未来启示

1. **低温采样的二级结构偏置**：Chroma v.1 在低温采样时系统性偏爱 $\alpha$-螺旋而压低 $\beta$-折叠比例；尽管可通过 ProClass $C_2$ 条件器反向纠偏，但这提示纯似然放大与天然折叠分布均衡之间仍存在张力。
2. **稀有拓扑与自然语言条件生成的精度天花板**：当条件目标落在训练集极稀疏区域（如占比 0.07% 的 `2.40.155` $\beta$-barrel）或开放自然语言提示时，外挂分类器/LLM 梯度可能诱发局部拓扑不闭合或语义漂移——即“分类器引导”天然受限于先验分布在该区域的支撑密度。
3. **湿实验仅验证了折叠与热稳定性，未验证结合/催化功能**：310 个蛋白与 2 套晶体结构强力证明了 Chroma 生成“真实可折叠新蛋白”的能力，但最具应用价值的 VHH 抗体亲和力、酶催化三联体活性、以及 60,000 残基二十面体组装体在本文中均停留在 *in silico* 演示阶段，尚未经过湿实验功能验收。
4. **工程启示**：Chroma 展示的**“物理先验注入噪声结构（相关聚合物）+ 亚二次稀疏长程图 + 推理期可组合贝叶斯编程”**三位一体范式，对于今天构建超大复合物（如核糖体级、病毒衣壳级、CRISPR/IS110 核糖核蛋白复合体）的生成式分子设计依然具有极高的架构参考价值。

## 8. 深度自测题（点击展开解析）

> [!success]- 自测题 1：为什么 Chroma 在前向加噪中放弃了图像扩散常用的各向同性独立高斯噪声，改用“相关聚合物扩散”？
> **参考解析**：
> 1. **保留共价链连续性**：独立高斯噪声会将相邻 $C_\alpha$ 原子随机打散，破坏肽链一维拓扑，迫使去噪网络浪费大量容量去重新拼合肽链；相关噪声在协方差中编码链连接性，使噪声态始终维持为连续多肽链。
> 2. **匹配天然球状蛋白的回转半径标度律（$R_g \propto N^{1/3}$）**：独立同方差高斯噪声会把不同链长的蛋白全部压入相同固定尺度的球体，导致大蛋白在加噪终点出现严重的非物理原子堆积；相关聚合物扩散让加噪终点成为符合天然蛋白距离统计规律的“随机坍缩聚合物”，显著提升中长链与大复合物的生成保真度。

> [!success]- 自测题 2：Chroma 如何将主干网络的计算复杂度从 $O(N^2)/O(N^3)$ 降至 $O(N)/O(N\log N)$，从而在单张 V100 上生成 3,000+ 残基乃至 60,000 残基复合物？
> **参考解析**：
> Chroma 借鉴天体物理 **Fast $N$-body（如 Barnes–Hut 1986）** 思想，摒弃稠密 Pair Representation 与三角注意力，改用**随机长程图神经网络**：每个残基仅连接局部空间近邻和按距离随机采样的稀疏长程边，使全图边数严格保持在 $O(N)$ 或 $O(N\log N)$。网络在稀疏边上输出**带置信度权重的残基间相对几何预测**，再交由高速**等变几何求解器（Equivariant Geometry Solver）**求取全局一致的三维主链坐标。结合对称性条件器对不对称亚基的空间镶嵌，最终得以触达 60 亚基、60,000 残基（>240,000 原子）的二十面体复合物规模。

> [!success]- 自测题 3：Chroma 的“免重训练可组合条件器”在数学上如何运作？为什么对 `2.40.155`（0.07%）这类稀有拓扑会出现 $\beta$-桶未完全闭合的现象？
> **参考解析**：
> 1. **数学机制**：利用贝叶斯分解 $\log p_t(x|y) = \log p_t(x) + \sum_k \log p_t(y_k|x)$，将固定扩散先验的分数函数与多个外挂条件器（对称性、子结构、点云最优传输距离、ProClass/GPT-Neo）的梯度线性叠加，且借助最优去噪器 $\hat{x}_\theta(x_t, t)$ 使干净结构分类器可直接用于带噪中间态，从而完全无需重训主干网络。
> 2. **稀有拓扑瓶颈**：条件采样的本质是在先验 $p_t(x)$ 与似然 $p_t(y|x)$ 之间寻找平衡。当目标折叠在训练集中占比极低（0.07%）时，先验分布在该区域的概率支撑极弱，分类器梯度容易把采样轨迹推向“能让分类器打出高分（$P=0.81$），但全局几何仍有破口（如 $\beta$-桶未闭合）”的次优或类对抗区域。

> [!success]- 自测题 4：Chroma 的 310 个蛋白湿实验筛选协议与同期其他深度学习蛋白设计论文相比，最核心的方法学差异是什么？这一设计证明了什么？
> **参考解析**：
> 最核心的差异在于 Chroma **刻意禁用了所有 AlphaFold2 / 结构预测重折叠过滤器与物理能量打分过滤器**，直接按照 Chroma 模型自身的高似然排序选取 310 个设计蛋白（268 无条件 + 42 语义条件）送入 *E. coli* 表达筛选。结果不仅在 split-GFP 中取得极高可溶性检出率（Set 1 中 172/172 高于阴性对照，语义组 40/42），而且在 CD 实测中与设计二级结构高度相关（$\alpha$-螺旋 $R^2=0.84$），更直接解出了两个高分辨率、新折叠的 X-ray 晶体结构——`UNC_079`（PDB `8TNM`, 1.1 Å, 主链 RMSD 1.1 Å）和 `UNC_239`（PDB `8TNO`, 2.4 Å, 主链 RMSD 1.0 Å）。这直接证明了**Chroma 自身学到的生成分布就具备极高的物理真实性**，而非依赖外挂 AF2 充当“事后筛子”。

> [!success]- 自测题 5：在精读本文 Extended Data Table 1 与 Fig. 5f 时，我们发现了哪一处值得注意的细节？从热力学角度看，为什么这些蛋白的 DSC 曲线都采用 Non-Two State 模型拟合？
> **参考解析**：
> 1. **排版错位核查**：Extended Data Table 1 记录 `SEM_011` $T_{m1}=64.37\ ^\circ\text{C}$、`SEM_018` $T_{m1}=77.77\ ^\circ\text{C}$、`SEM_038` $T_{m1}=64.94\ ^\circ\text{C}$，而 Fig. 5f 图像下方却依次误标为 `SEM_018` (64.4 °C)、`SEM_038` (77.8 °C)、`SEM_011` (64.9 °C)，存在一格循环错位；严谨引用应以 Extended Data Table 1 为准。
> 2. **Non-Two State 热力学含义（`[背景补充]`）**：理想单域单体蛋白的协同二态去折叠满足量热焓与范特霍夫焓之比 $\Delta H_{\text{cal}} / \Delta H_{\text{vH}} \approx 1$。在 Extended Data Table 1 中，多数纯化蛋白呈现出 $\Delta H_{\text{cal}} \neq \Delta H_{\text{vH}}$（例如 `UNC_079` 为 105 vs. 231 kJ/mol，或 `UNC_159/239` 与 `SEM_038` 出现双熔解峰 $T_{m1}, T_{m2}$），提示体系中存在寡聚体协同解离、多域分步去折叠或中间态参与，因此采用非二态（Non-Two State）模型才能准确刻画其热变性曲线。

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
