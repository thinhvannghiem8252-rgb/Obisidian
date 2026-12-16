---
title: "De novo protein design by deep network hallucination"
tags:
  - Literature/ProteinDesign
authors:
  - "Ivan Anishchenko"
  - "Samuel J Pellock"
  - "Tamuka M Chidyausiku"
  - "Theresa A Ramelot"
  - "Sergey Ovchinnikov"
  - "Jingzhou Hao"
  - "Khushboo Bafna"
  - "Christoffer Norn"
  - "Alex Kang"
  - "Asim K Bera"
  - "Frank DiMaio"
  - "Lauren Carter"
  - "Cameron M Chow"
  - "Gaetano T Montelione"
  - "David Baker"
journal: "Nature"
year: 2021
published: "2021-12-01"
doi: "10.1038/s41586-021-04184-w"
status: "精读完成"
related: []
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: anishchenko2021Novo
zotero-key: MBGFBXXD
zotero_uri: zotero://select/library/items/MBGFBXXD
---

# De novo protein design by deep network hallucination

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/MBGFBXXD)
> - **PDF 附件**：[s41586-021-04184-w.pdf](file:///C:/Users/yang/Zotero/storage/TMYP4M9L/s41586-021-04184-w.pdf)
> - **Citekey**：`@anishchenko2021Novo`
> - **发表信息**：*Nature* 600, 547–552（Received: 2020-09-18; Accepted: 2021-10-21; Published online: 2021-12-01; DOI: `10.1038/s41586-021-04184-w`）
> - **所属专题**：`从头蛋白设计 / 5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型`
> - **开源代码与数据**：`trDesign` GitHub（[github.com/gjoni/trDesign](https://github.com/gjoni/trDesign)）；2,000 个幻觉模型数据集（`hallucinations2K.tar.gz`）；实验解析 PDB 登录号 `7K3H`（0217 晶体）、`7M0Q`（0738\_mod 晶体）、`7M5T` / BMRB `30890`（0515 NMR）。

---

> [!info] 文献核心档案与历史定位
> - **第一作者（共同一作）**：Ivan Anishchenko\*、Samuel J. Pellock\*（David Baker 课题组，华盛顿大学蛋白质设计研究所 IPD）
> - **通讯作者**：David Baker（`dabaker@uw.edu`）
> - **发表期刊**：*Nature*, Vol. 600, pp. 547–552（2020-09-18 收稿，2021-10-21 接收，2021-12-01 在线发表，2021-12-16 见刊）
> - **核心突破**：首次证明**无需显式物理能量函数、无需预先指定目标骨架拓扑**，仅通过“反转”在天然蛋白质上训练的深度学习结构预测网络（trRosetta），在序列空间执行马尔可夫链蒙特卡洛（MCMC）模拟退火优化，即可“幻觉（hallucinate）”出自然界完全不存在的新序列与高度理想化的新折叠结构，并通过湿实验（SEC-MALS、CD、NMR 与 X 射线晶体学）解析出 3 个高分辨实验结构（PDB：`7M5T`、`7K3H`、`7M0Q`）。
> - **历史地位** `[背景补充]`：本文是“AI 驱动蛋白质从头设计（AI-driven *de novo* protein design）”时代的奠基之作之一，直接开启了从**基于物理力场的传统设计（如 Rosetta）**向**基于深度学习先验的生成式设计**的范式跃迁，也是后续 RFdiffusion、AfDesign、Hallucination-guided 功能位点支架化（motifs scaffolding）等方法的理论源头。

## 1. 一句话直觉与范式跃迁：把 Google DeepDream 搬进蛋白质宇宙

### 1.1 物理与工程直觉：从“看图识猫”到“凭空造猫”

在深度学习应用于计算机视觉的早期，研究者提出了一种被称为 **DeepDream（深度梦境 / 网络幻觉）** 的技术 `[背景补充]`：给定一个已经学会“识别猫脸”的卷积神经网络，如果输入一张纯随机噪声图片，然后**固定网络权重、反向修改输入像素**，不断放大网络对“猫”特征的响应强度，噪声图就会逐渐浮现出一张栩栩如生的“理想猫脸”——这张猫脸并不对应训练集里任何一只真实存在的猫，而是神经网络在无数训练样本中蒸馏出来的“理想猫先验”。

Anishchenko 与 Baker 团队提出了一个极其优雅的问题：**蛋白质结构预测网络（trRosetta）本质上是一个“看序列识结构”的神经网络，那么如果我们给它喂入一条完全随机的 100 aa 氨基酸序列，固定网络权重，不断微调序列，让网络对“这是一个折叠良好的蛋白质”的置信度越来越高，网络会不会凭空“幻想”出全新的蛋白质？**

![深度网络幻觉核心原理图：正向结构预测与反转trRosetta MCMC序列优化对比](../attachments/Zotero/anishchenko2021Novo/concept1_deepdream_hallucination.webp)

> [!tip] 原理插图导读（图 C1：DeepDream 类比与反转 trRosetta 机制）
> 本图将传统结构预测与本文提出的“网络幻觉”范式进行了镜像对比：
> 1. **左侧（正向预测）**：真实天然蛋白序列输入 trRosetta（2D 残差卷积网络），直接输出高置信度、轮廓分明的 2D 残基间距离与取向分布图（Sharp Distance Map），再经受限几何最小化折叠为唯一 3D 结构。
> 2. **右侧（反转幻觉）**：从一条毫无物理意义的 100 aa 随机序列起步，trRosetta 输出的是一团模糊、无特征的“均匀雾霾”（Blurry Distance Map），代表网络认为该序列无法折叠成确定结构。
> 3. **核心闭环（MCMC 模拟退火）**：在**冻结 trRosetta 权重**的前提下，通过 40,000 步单点随机突变 + Metropolis 接受准则，最大化预测分布 $P_{\text{trRosetta}}$ 与背景熔球态分布 $Q_{\text{background}}$ 之间的 KL 散度。随着步数推进，原本混沌的距离图逐渐“凝结”出清晰的 $\alpha$-螺旋对角带与 $\beta$-折叠平行/反平行接触条纹，最终无需任何人工指定拓扑，自发涌现出全新且高度理想化的 3D 蛋白质折叠。

### 1.2 为什么这篇论文改变了游戏规则？

| 对比维度 | 传统物理从头设计（如 Rosetta 范式） | 深度网络幻觉（Anishchenko et al., *Nature* 2021） |
| :--- | :--- | :--- |
| **设计出发点** | 必须先由专家手工指定目标 3D 骨架拓扑与二级结构长度规则 | **完全无条件自由生成**：从纯随机序列出发，不指定任何目标结构 |
| **核心知识来源** | 显式物理与统计学能量函数（范德华、氢键、溶剂化、旋转异构体库） | 隐式编码在 trRosetta 数百万网络参数中的天然蛋白质统计规律 |
| **优化空间与手段** | 骨架采样（片段组装）+ 固定骨架序列设计（Packer / FastDesign） | 纯序列空间 MCMC 模拟退火（40,000 步单点突变），最后一步再重构 3D 骨架 |
| **物理先验介入** | 全程依赖 Rosetta 力场 | **零物理力场介入**（Rosetta *ab initio* 仅作为事后完全正交的独立验证工具） |
| **生成结构特征** | 高度理想化（长螺旋/折叠、极短 loop） | **同样自发涌现出“理想化蛋白”特征**（甚至与 Rosetta 经典作品 Top7 高度相似） |
| **核心短板** | 骨架-序列耦合设计耗时、易陷入局部势阱 | 缺少显式侧链原子建模（易致核过密与慢构象交换）+ 表面疏水斑块（易致寡聚聚集） |

## 2. 核心数学模型与算法解剖（精读 Methods 全公式）

为了把“让网络觉得这像一个折叠蛋白”转化为可计算的数学目标，作者在 Methods 中构建了一套极其简洁且物理意义清晰的概率与信息论框架。

### 2.1 贝叶斯联合概率框架

从头蛋白质设计的本质是寻找**相互兼容的序列–结构对**，使联合概率 $P(\text{sequence}, \text{structure})$ 最大化。由概率链式法则（原文 **Eq. 1**）：

$$P(\text{sequence}, \text{structure}) = P(\text{structure} \mid \text{sequence}) \times P(\text{sequence})$$

- **第一项 $P(\text{structure} \mid \text{sequence})$**：对应正向结构预测问题——给定序列，其折叠为单一确定 3D 结构的置信度有多高？
- **第二项 $P(\text{sequence})$**：对应序列本身的通用约束先验——这条序列的氨基酸组成是否像一个正常的蛋白质，而不是极端偏倚的重复序列（例如全亮氨酸或全色氨酸）？

作者设计了一个**仅是氨基酸序列的函数**的启发式目标函数 $F$，使其同时捕捉上述两项，从而可以在离散的序列空间中直接优化。

### 2.2 trRosetta 6D 几何预测与“熔球态”背景网络 $Q_{\text{background}}$

1. **trRosetta 预测分布 $P_{\text{trRosetta}}$**：trRosetta 是一个 2D 残差卷积神经网络（2D residual-convolutional neural network），原本接收多序列比对（MSA）或单序列的一维/二维特征，输出所有残基对 $(i, j)$ 之间的 **6D 刚体相对几何分布** $x \in \{d, \omega, \theta, \varphi\}$：
   - $d$：$C_\beta\text{--}C_\beta$ 距离（离散化为 $N_d = 37$ 个 bin）；
   - $\omega$：二面角 $C_{\alpha i}\text{--}C_{\beta i}\text{--}C_{\beta j}\text{--}C_{\alpha j}$（$N_\omega = 25$ 个 bin）；
   - $\theta$：两个不对称二面角 $N_i\text{--}C_{\alpha i}\text{--}C_{\beta i}\text{--}C_{\beta j}$ 及其对称项（$N_\theta = 25$ 个 bin）；
   - $\varphi$：两个不对称平面角 $C_{\alpha i}\text{--}C_{\beta i}\text{--}C_{\beta j}$ 及其对称项（$N_\varphi = 13$ 个 bin）。
   - 以上 1 个距离 + 5 个角度完整定义了两个残基间的全部 6 个刚体自由度，且满足归一化条件 $\sum_{k=1}^{N_x} p_{x,ijk} = 1$。在本文的幻觉任务中，trRosetta 仅以**单序列（single sequence）**作为输入。
2. **背景分布网络 $Q_{\text{background}}$**：为什么要引入一个单独的背景网络，而不是直接最小化 $P$ 的香农熵？
   - **物理直觉**：即使对于一条完全随机的多肽链，相邻残基（$|i-j|$ 很小）由于共价键和空间位阻，其距离分布天然就是尖锐的；而且不同链长 $L$ 的蛋白，其整体平均半径和接触概率也不同。如果直接最小化熵，优化器可能会通过畸变的局部几何来“钻空子”。
   - **架构构造**：作者使用与 trRosetta **完全相同的网络架构和训练集**，训练了一个**不提供任何氨基酸序列身份信息（without amino acid sequence identity information）**的背景网络（Supplementary Fig. 7）。它只知道链长 $L$ 和残基间的序列间隔 $|i-j|$，因此输出的是“任意长度为 $L$ 的多肽在不知道具体序列时应该长什么样”的通用无特征分布 $q_{x,ijk}$——作者形象地将其比作蛋白质物理中的**通用熔球态（generic 'molten globule' state）**先验。

### 2.3 目标函数与 KL 散度的物理意义

![核心损失函数KL散度物理直觉示意图](../attachments/Zotero/anishchenko2021Novo/concept2_kl_divergence_intuition.webp)

> [!tip] 原理插图导读（图 C2：$D_{\text{KL}}(P \| Q)$ 对比损失与序列组成正则化）
> 本图拆解了目标函数 $F$ 的双项制衡机制：
> 1. **主驱动项（左侧与中央）**：对所有残基对 $(i,j)$ 和 4 类 6D 几何坐标 $x \in \{d,\omega,\theta,\varphi\}$，计算预测分布 $P_{ij}$ 相对于背景熔球态分布 $Q_{ij}$ 的平均 Kullback–Leibler 散度 $D_{\text{KL}}(P_{\text{trRosetta}} \| Q_{\text{background}})$。最大化该项就像把一张平摊的“熔球态概率毯子”不断揉捏、推高，迫使 $P_{ij}$ 在某个特定距离和取向上形成**极其尖锐的单峰（sharp unimodal peak）**，意味着序列唯一且高置信度地编码了某个折叠态。
> 2. **正则化刹车项（右侧）**：如果不加约束，网络为了刷高 $D_{\text{KL}}$ 可能会生成极端怪异的氨基酸比例（如塞满疏水大残基）。因此减去序列氨基酸频率 $f_a$ 相对于 PDB 全局天然频率 $f_a^{\text{PDB}}$ 的 KL 散度 $-D_{\text{KL}}(f_a \| f_a^{\text{PDB}})$，将序列拉回天然蛋白质的化学合理区间。

精确数学公式如下：

- **结构对比度项（原文 Eq. 2）**：

$$D_{\text{KL}}\!\left(P_{\text{trRosetta}} \,\|\, Q_{\text{background}}\right) = \sum_{x \in \{d,\omega,\theta,\varphi\}} \left[ \frac{1}{L^2} \sum_{i,j=1}^{L} \sum_{k=1}^{N_x} p_{x,ijk} \log\!\left(\frac{p_{x,ijk}}{q_{x,ijk}}\right) \right]$$

- **氨基酸组成正则化项（原文 Eq. 3）**：

$$-D_{\text{KL}}\!\left(f_a \,\|\, f_a^{\text{PDB}}\right) = -\sum_{a=1}^{20} f_a \log\!\left(\frac{f_a}{f_a^{\text{PDB}}}\right)$$

其中 $f_a$ 为当前设计序列中 20 种标准氨基酸的频率（加入伪计数 pseudocounts 以避免分子为零），$f_a^{\text{PDB}}$ 为整个 PDB 数据库中的天然氨基酸频率。

- **最终联合目标函数（原文 Eq. 4）**：

$$F = D_{\text{KL}}\!\left(P_{\text{trRosetta}} \,\|\, Q_{\text{background}}\right) - D_{\text{KL}}\!\left(f_a \,\|\, f_a^{\text{PDB}}\right)$$

### 2.4 序列空间 MCMC 模拟退火与 3D 重构

由于氨基酸序列是离散变量，本文并未采用基于连续松弛的梯度反向传播，而是采用稳健的**马尔可夫链蒙特卡洛（MCMC）模拟退火（Simulated Annealing）**：

- **初始状态**：随机生成一条长度固定为 $L = 100$ 的氨基酸序列（本研究所有幻觉设计均固定 $L = 100$）。
- **单步提议**：在每一步 $i$，随机选取一个序列位点，随机突变为另一种氨基酸。
- **排斥半胱氨酸（Cys exclusion）**：明确**排除半胱氨酸（C）**，因为本研究计划在还原性的大肠杆菌（*E. coli*）胞质中表达，排除 Cys 可避免非预期二硫键氧化交联带来的折叠与纯化干扰。
- **Metropolis 接受准则（原文 Eq. 5）与符号说明**：
  原文 Methods Eq. (5) 印刷为 $A_i = \min\left[1, \exp\!\left(-(F_i - F_{i-1}) / T\right)\right]$（并注明“if $A_i$ is smaller than a uniform random number $u \in [0,1]$”）。
  > [!warning] 严谨校勘：原文 Eq. (5) 的符号约定细节
  > 仔细核对原文 Fig. 1d（$D_{\text{KL}}$ 随步数单调上升）与文字描述（“maximize the joint probability”、“highest Kullback–Leibler divergence”），实际优化目标是**最大化 $F$**（等价于最小化能量 $E = -F$）。标准最大化 $F$ 的 Metropolis 接受概率应为 $\min\left[1, \exp\!\left((F_i - F_{i-1}) / T\right)\right]$（当 $F_i > F_{i-1}$ 时概率为 1，直接接受；当 $F_i < F_{i-1}$ 时以指数衰减概率接受，且接受条件为 $u < A_i$）。原文 Eq. (5) 与括号内文字存在经典的“能量最小化 vs. 目标最大化”符号笔误，读者在复现代码（见 `trDesign` 仓库）时应以**最大化 $F$（最小化 $-F$）**为准。
- **退火调度（Annealing Schedule）**：每条轨迹运行 **$N = 40,000$ 步**尝试突变；初始温度 $T_0 = 0.1$，**每 5,000 步温度减半**（即 40,000 步内共经历 8 个温度台阶，末期温度降至 $0.1 / 2^7 \approx 7.8 \times 10^{-4}$，实现前期全局探索拓扑、后期局部精细抛光）。
- **3D 骨架重构**：退火结束后，将最终尖锐化的 6D 距离-取向分布图直接输入 trRosetta 的受限能量最小化脚本（direct constrained minimization），生成全原子 3D 结构模型。
- **算力与单条轨迹耗时**：`原文未报告`（Acknowledgements 提及使用了华盛顿大学 Hyak 超算及 Rosetta@Home 志愿者算力用于 *ab initio* 验证，但未披露单条 40,000 步 MCMC 轨迹的具体 GPU 型号与壁钟耗时）。

```mermaid
flowchart TD
    A["初始输入: 100 aa 随机序列 (排除 Cys)"] --> B["前向推理: trRosetta 预测 6D 分布 P"]
    L["链长 L=100 与序列间隔"] --> C["背景网络: 预测熔球态先验 Q"]
    B --> D["计算联合目标函数 F = D_KL(P || Q) - D_KL(f_a || f_a^PDB)"]
    C --> D
    D --> E["随机单点突变 (排除 Cys)"]
    E --> F{"Metropolis 模拟退火准则<br/>(T_0 = 0.1, 每 5,000 步减半)"}
    F -- "未满 40,000 步" --> B
    F -- "完成 40,000 步" --> G["输出尖锐 6D 距离-取向分布与优化序列"]
    G --> H["trRosetta 直接受限最小化重构 3D 结构"]
    H --> I["生成 2,000 个幻觉蛋白模型"]
    I --> J["平均链接层次聚类 (TM=0.75) -> 95 簇"]
    J --> K["Top 30 大簇 (>=7 成员) 用 Eq.6 综合打分"]
    K --> L2["筛选 297 个模型 -> 人工去除空腔/大疏水斑/畸变二级结构"]
    L2 --> M["最终 129 条序列 (27 簇, 每簇 <=10 条) 进入湿实验"]
```

## 3. 全文图表总索引（Main Figures + Extended Data）

在逐图解剖之前，先建立完整的全文献图表导航，涵盖正文的 5 张主图、8 张 Extended Data Figures 与 2 张 Extended Data Tables：

| 图表编号 | 所在页码 | 核心内容与科学结论 |
| :--- | :--- | :--- |
| **Fig. 1 (a–g)** | p. 2 (548) | 深度网络幻觉总体原理、MCMC 退火收敛曲线、5 条轨迹距离图演化、序列与结构新颖性分布 |
| **Fig. 2 (a–c)** | p. 3 (549) | 2,000 个幻觉蛋白的序列空间与结构空间 MDS 投影（全 $\alpha$、全 $\beta$、混合 $\alpha\text{--}\beta$）、8 个代表簇的 3D 模型/疏水核/距离图/Rosetta 折叠漏斗 |
| **Fig. 3 (a–e)** | p. 4 (550) | 42 个全 $\alpha$ 幻觉蛋白的 TM-score 聚类树及 5 个代表性热稳定设计（0217、0705、0515、0664、0427）的 Rosetta 漏斗、SEC-MALS 与 CD 光谱 |
| **Fig. 4 (a–e)** | p. 4 (550) | 混合 $\alpha\text{--}\beta$ 幻觉蛋白聚类树及 6 个代表性超稳设计（0685、0704、0579、0203、0417、0580，95 °C 不变性）的 Rosetta 漏斗、SEC-MALS 与 CD 光谱 |
| **Fig. 5 (a–h)** | p. 5 (551) | 3 个高分辨实验结构与幻觉模型的逐残基叠加对比：0515（NMR `7M5T`, 1.82 Å）、0217（X-ray `7K3H`, 2.53 Å）、0738_mod（X-ray `7M0Q`, 全长 3.68 Å / N 端 1.32 Å / C 端 2.17 Å） |
| **Extended Data Fig. 1 (a–g)** | p. 10 | 2,000 幻觉蛋白 vs. 1,110 个 $100 \pm 10$ aa 训练集天然蛋白：MDS 空间分离（a–b）、成对相似度（c–d）、15–60 aa 无空位片段穿线证明未抄袭训练集（e）、二级结构理想化比例对比（f–g） |
| **Extended Data Fig. 2 (a–h)** | p. 11 | Fig. 3/4 代表性全 $\alpha$ 与混合 $\alpha\text{--}\beta$ 设计的补充数据：聚类树、3D 模型、终态距离图、25–95 °C 220 nm CD 热变性熔解曲线 |
| **Extended Data Fig. 3 (a–l)** | p. 12 | 其余 16 个热稳定且 CD 符合的幻觉设计（0141、0134、0274、0208、0633、0584、0885、0738、1383、0959、1443、1391、1527、1517、1957、1897）的完整计算与实验表征 |
| **Extended Data Fig. 4 (a–b)** | p. 13 | 0515 幻觉模型与 NMR 中位数结构（medoid）叠加及逐残基 $C_\alpha\text{--}C_\alpha$ 距离偏差图 |
| **Extended Data Fig. 5 (a–f)** | p. 14 | 0217 晶体结构（`7K3H`）$2F_o\text{--}F_c$（$1\sigma$）电子密度、B 因子分布、A/B 链对比（2.8 Å / 91 aa）、晶格堆积解释 B 链局部无序及逐残基偏差 |
| **Extended Data Fig. 6 (a–c)** | p. 15 | 0417 表面疏水残基展示、缓冲液优化前后（298 K Tris vs. 323 K 20% 甘油磷酸盐）$^{1}\text{H}\text{--}^{15}\text{N}$ SOFAST-HMQC 谱及 SEC 次级寡聚峰 |
| **Extended Data Fig. 7 (a–d)** | p. 16 | 0738_mod 晶体结构（`7M0Q`）$2F_o\text{--}F_c$（$1\sigma$）电子密度、B 因子及 A/B 链与幻觉模型 0738 的逐残基 $C_\alpha$ 偏差 |
| **Extended Data Fig. 8 (a–d)** | p. 17 | 0515、0738_mod、0217 三者在溶液中的动态学表征：$^{1}\text{H}\text{--}^{15}\text{N}$ hetNOE 分布直方图、800 MHz HSQC 谱（揭示 0738_mod 峰数翻倍的慢构象交换）、SEC 单分散峰与结构图 |
| **Extended Data Table 1** | p. 18 | 0515（`7M5T`）NMR 结构精修统计与质量评分（20 个最低能结构系综、NOE/氢键/二面角/RDC 约束数、RPF 与 PSVS/MolProbity 指标） |
| **Extended Data Table 2** | p. 19 | 0217（`7K3H`）与 0738_mod（`7M0Q`）X 射线晶体学数据收集与精修统计表 |

## 4. 逐图逐 Panel 深度解剖与核心实验发现

### 4.1 Figure 1：深度网络幻觉算法流程、退火收敛与新颖性检验

![Figure 1 文献原图：深度网络幻觉原理、MCMC收敛、距离图演化与序列结构新颖性](../attachments/Zotero/anishchenko2021Novo/fig1_hallucination_overview.webp)

- **Panel a & b（范式对比）**：对比标准结构预测（输入天然序列 $\to$ 尖锐距离图 $\to$ 3D 结构）与网络幻觉（输入 100 aa 随机序列 $\to$ 模糊距离图 $\to$ MCMC 序列优化 $\to$ 尖锐距离图 $\to$ 3D 结构）。
- **Panel c（MCMC 序列优化闭环）**：清晰展示了双网络架构——上方红色为只吃序列长度 $L$ 的背景网络（输出 $Q$），下方蓝色为吃完整序列的 trRosetta（输出 $P$）；右侧概率密度曲线直白地标出了优化目标：推开 $P_{ij}$ 与 $Q_{ij}$ 之间的差异（Maximize difference）。
- **Panel d（2,000 条轨迹的平均退火动力学）**：
  - 灰色阶梯线表示温度 $T$ 从 `0.10` 每 5,000 步减半的退火过程；蓝色实线与阴影分别为 2,000 条轨迹 $D_{\text{KL}}(P \| Q)$ 的均值与 0.01–0.99 分位区间。
  - **关键量化里程碑**：在退火至约 **20,000 步**后，幻觉序列的 $D_{\text{KL}}$ 不仅超过了天然蛋白质均值（红色虚线），甚至**达到或超过了 Rosetta 从头设计蛋白（绿色虚线）的对比度水平**，最终稳定在 $D_{\text{KL}} > 1.0$ 的高置信区间。
- **Panel e（5 条代表性轨迹的距离图演化）**：展示从 Step 0 $\to$ 1,000 $\to$ 5,000 $\to$ 10,000 $\to$ 40,000，预测 $C_\beta\text{--}C_\beta < 10\text{ \AA}$ 接触概率图如何从一片黄紫混杂的模糊噪声，逐步“结晶”出清晰的几何条纹，并分别收敛到截然不同的 5 种拓扑（混合 $\alpha\text{--}\beta$、4 螺旋束、$\beta$-片层夹螺旋、全 $\beta$ 桶/三明治、3 螺旋束）。
- **Panel f & g（序列与结构新颖性）**：
  - **Panel f（UniRef90 序列比对）**：2,000 条幻觉序列与 UniRef90（v2017_12）天然蛋白库进行 BLAST 比对，最佳命中的中位 **e-value = `0.17`**（正文约述为 `~0.1`），几乎无显著同源性，证明不是序列记忆。
  - **Panel g（PDB 结构比对）**：与 PDB（2020-03-11）最接近天然结构的 **TM-score 均值为 `0.78`**（分布范围 `0.6–0.9`），呈现双峰分布——既具备真实蛋白质的物理可折叠拓扑（TM > 0.5 属于同一大折叠家族），又在局部几何与连接方式上明显区别于已知天然结构。
- **关联 Extended Data Fig. 1（彻底排除“背诵训练集”嫌疑）**：
  - 作者将 2,000 个幻觉蛋白与 trRosetta 训练集里 1,110 个同尺寸天然蛋白（$100 \pm 10$ aa）放在同一序列/结构 MDS 空间（Extended Data Fig. 1a–b），两者占据明显分离的子空间；幻觉蛋白彼此之间的相似度高于它们与天然蛋白的相似度（Extended Data Fig. 1c–d）。
  - **最关键的反抄袭检验（Extended Data Fig. 1e）**：对长度 15、20、…、60 aa 的滑动窗口进行**无空位片段穿线比对（gapless threading）**，幻觉序列与训练集天然蛋白之间没有任何“复制粘贴片段”的倾向。
  - **自发“理想化”现象（Extended Data Fig. 1f–g）**：尽管 trRosetta 100% 在充满不规则长 loop 的天然蛋白上训练，但幻觉生成的蛋白二级结构比例高达 **49% $\alpha$-螺旋、30% $\beta$-链、仅 21% loop**，而同长度天然 PDB 蛋白仅为 **33% $\alpha$-螺旋、27% $\beta$-链、高达 40% loop**！深度学习网络竟自发蒸馏出了与人类物理学家耗时十年总结出的“Rosetta 理想蛋白规则（长规整二级结构 + 极短紧致 loop）”高度一致的几何先验。

### 4.2 Figure 2：2,000 个幻觉蛋白的全局空间图谱、聚类筛选与 Rosetta 正交验证

![Figure 2 文献原图：2000个幻觉蛋白的序列与结构空间MDS投影及代表性折叠漏斗](../attachments/Zotero/anishchenko2021Novo/fig2_computational_overview.webp)

- **Panel a & b（序列空间与结构空间 MDS 投影）**：
  - 分别以 BLAST bit score（序列距离）和 $1 - \text{TM-score}$（结构距离）构建多维尺度分析（MDS）2D 图谱。灰点深浅代表网络评分高低，彩色数字标记进入湿实验的 27 个主要结构簇。
  - 2,000 个模型无缝覆盖了蛋白质宇宙的三大基础折叠类别：**全 $\alpha$（All-$\alpha$）**、**混合 $\alpha\text{--}\beta$（Mixed $\alpha$ and $\beta$）** 与 **全 $\beta$（All-$\beta$）**。
- **设计筛选漏斗（Methods 精确量化）**：
  1. 对 2,000 个模型以 TM-score 进行平均链接层次聚类（average-linkage hierarchical clustering），在簇间平均 $\text{TM-score} = 0.75$ 阈值下得到 **95 个结构簇**。
  2. 选取成员数 $\ge 7$ 的前 **30 个最大簇**，使用综合评分函数（原文 **Eq. 6–7**）打分：
     $$\text{score} = D_{\text{KL}}(P \| Q) + \left[\text{CE}(Q, Y) - \text{CE}(P, Y)\right]$$
     $$\text{CE}(P, Y) = \frac{1}{L^2} \sum_{x \in \{d,\omega,\theta,\varphi\}} \sum_{i,j=1}^{L} \sum_{k=1}^{N_x} y_{x,ijk} \log\!\left(p_{x,ijk}\right)$$
     其中 $Y$ 是最终 3D 模型的真实 6D 几何（观测 bin 处 $y_{x,ijk}=1$，其余为 0）。后一项 $\text{CE}(Q, Y) - \text{CE}(P, Y)$ 衡量最终 3D 骨架与 trRosetta 预测分布的**自洽贴合度**。
  3. 每簇取前 50% 或前 20 个（取较小者），共得到 **297 个候选设计**；经人工结构目检，剔除存在**内部空腔（cavities/voids）**、**大面积表面疏水斑块（extended surface hydrophobic patches）**及**畸形二级结构**的模型（整除 3 个低质量簇）。
  4. 最终从剩余 **27 个结构簇**中选出 **129 条序列**（每簇 $\le 10$ 条，全 $\alpha$、混合 $\alpha\text{--}\beta$ 与全 $\beta$ 拓扑大致均分）送交 Genscript 基因合成与湿实验表征。
- **Panel c（8 个代表簇的深度解剖与 Rosetta 正交折叠漏斗）**：
  - 从左至右 4 列分别为：N$\to$C 彩带图、紫色疏水核堆积图、Step 0 vs. Step 40,000 距离图、以及**大规模 Rosetta *ab initio* 从头折叠能量漏斗**（灰点：从伸展链起步采样；绿点：从幻觉模型起步松弛）。
  - **独立正交验证结果**：trRosetta 在训练、生成和筛选中**从未接触过 Rosetta 物理力场**。然而在 129 个入选设计的 Rosetta *ab initio* 模拟中：
    - **82 / 129（63.6%）** 的最低能 *ab initio* 构象与幻觉模型的 $C_\alpha$ RMSD **$< 3.0\text{ \AA}$**；
    - **129 / 129（100%）** 从幻觉模型出发采样到的最低能量，均低于任何从伸展链出发采样到的诱饵构象（decoys）。这从纯物理能量景观角度独立证实：幻觉序列确实在物理上编码了目标折叠态。

### 4.3 Figure 3 & Figure 4：129 个幻觉蛋白的湿实验大筛与超高热稳定性

![Figure 3 文献原图：全α螺旋幻觉蛋白的聚类、折叠漏斗、SEC-MALS与圆二色谱表征](../attachments/Zotero/anishchenko2021Novo/fig3_alpha_helical_char.webp)

![Figure 4 文献原图：混合α-β幻觉蛋白的聚类、折叠漏斗、SEC-MALS与圆二色谱表征](../attachments/Zotero/anishchenko2021Novo/fig4_alpha_beta_char.webp)

- **湿实验表达与纯化流程（Methods 关键细节）**：
  - 129 条基因克隆入 **pET28b(+)** 载体，N 端带 21 aa His-tag 及凝血酶切位点（`MGSSHHHHHHSSGLVPRGSHM`），在 *E. coli* BL21(DE3) 中采用 Studier 自诱导培养基（50 mL 筛选 / 500 mL 结晶）过夜表达。
  - 微射流破碎 + 镍柱亲和层析（IMAC）+ Superdex 75 10/300 GL 分子排阻层析（SEC，PBS pH 7.4，单体/小寡聚体洗脱体积约 14 mL，SDS-PAGE 纯度普遍 $>95\%$），随后进行 **SEC-MALS**（Wyatt Heleos + Optilab T-rEX，ASTRA 软件计算 $M_w/M_n$ 多分散系数 PDI）和 **远紫外圆二色谱（CD）**（JASCO 1500，0.35 mg/mL，195–260 nm，25–95 °C 每 10 °C 扫描，220 nm 以 2 °C/min 升温测熔解曲线）。
- **总湿实验成功率与热稳定性**：
  - **129 个测试设计 $\to$ 27 个（20.9%）** 获得单分散单体或小寡聚体 SEC 峰，且 CD 光谱与目标二级结构完全一致（全 $\alpha$ 呈经典 208/222 nm 双负峰；混合 $\alpha\text{--}\beta$ 呈典型 $\alpha\text{--}\beta$ 特征负峰）。
  - **21 / 27（77.8%）** 表现出极高的热稳定性，表观熔解温度 **$T_m > 70\,^\circ\text{C}$**（Extended Data Fig. 2d, 2h, 3f, 3l）。
  - **Fig. 3（全 $\alpha$ 蛋白）**：展示 42 个全 $\alpha$ 设计的 TM-score 树状图，重点剖析 **0217、0705、0515、0664、0427**（灰色编号如 1443、1383、1897、1957、0885、1527、1391 见 Extended Data Fig. 3）。其中 0664 等设计在 95 °C（红线）与 25 °C（蓝线）CD 谱几乎重合。
  - **Fig. 4（混合 $\alpha\text{--}\beta$ 蛋白）**：重点剖析 **0685、0704、0579、0203、0417、0580**。令人惊叹的是，**Fig. 4 中全部混合 $\alpha\text{--}\beta$ 代表设计的 25 °C（蓝）与 95 °C（红）CD 光谱几乎完全重叠，直至 $95\,^\circ\text{C}$ 均未发生去折叠转变！**
  - **关于全 $\beta$ 设计的隐情**：正文 Conclusion（p. 5）指出，全 $\beta$-三明治（$\beta$-sandwich）设计的湿实验成功率很低（具体成功个数 `原文未报告`），原因是其表面暴露了多个疏水残基——作者推测这反映了 PDB 训练集中抗体等免疫球蛋白折叠（Ig-fold）普遍存在的域间疏水相互作用接口（Supplementary Fig. 5）。

### 4.4 Figure 5：三大高分辨实验结构解析——核磁与晶体的终极检验

![Figure 5 文献原图：0515（NMR）、0217（X-ray）与0738_mod（X-ray）实验结构与幻觉模型对比](../attachments/Zotero/anishchenko2021Novo/fig5_structural_analysis.webp)

三个实验解析结构的序列与 PDB 已知蛋白均无显著同源性（BLAST e-value 均差于 `0.02`，Supplementary Table 1），却在原子级精度上与幻觉模型高度吻合：

| 关键指标 | Design 0515（天然幻觉态） | Design 0217（天然幻觉态） | Design 0738_mod（表面亲水改造版） |
| :--- | :--- | :--- | :--- |
| **解析方法与数据库编号** | 溶液 NMR（PDB: `7M5T`, BMRB: `30890`） | X 射线晶体学（PDB: `7K3H`） | X 射线晶体学（PDB: `7M0Q`） |
| **折叠拓扑与寡聚态** | 反平行 4-螺旋束（螺旋 3–23, 27–48, 52–70, 79–99）；**单体** | 3-螺旋束；晶体与溶液中均为**同源二聚体** | 混合 $\alpha\text{--}\beta$（最接近 PDB 为 Top7）；经表面极性突变由寡聚体转为**单体** |
| **实验分辨率 / 约束规模** | 20 个水精修结构系综；2,092 NOEs（398 长程）、140 氢键、175 二面角、70 RDCs | 正文 `2.9 Å`（Extended Data Table 2：`47.8–3.0 Å`，最高壳 `3.1–3.0 Å`） | **`2.4 Å`**（Extended Data Table 2：`50.0–2.4 Å`） |
| **空间群 / 精修质量** | MolProbity 拉氏图优选 99.6% / 异常 0%；RPF Recall/Precision/F/DP = 0.97 / 0.95 / 0.96 / 0.82 | 空间群 $I23$（晶胞 135.1 Å）；$R_{\text{work}}/R_{\text{free}} = 0.24 / 0.27$；拉氏图优选 99% / 异常 0% | 空间群 $P3_1$（晶胞 46.3, 46.3, 82.5 Å）；$R_{\text{work}}/R_{\text{free}} = 0.21 / 0.25$；拉氏图优选 96% / 异常 0% |
| **主链 RMSD（vs. 幻觉模型）** | **`1.82 Å`**（全长 100 aa，Theseus 最大似然叠加） | Chain A：**`2.53 Å`**（100 aa）；Chain B：3.4 Å（91 aa）；A vs B：2.8 Å（91 aa） | 全长 **`3.68 Å`**（96 aa，因滑移错位）；分半对齐：**N 端 `1.32 Å`**（正文写 57 aa / Fig. 5h 标 53 aa），**C 端 `2.17 Å`**（43 aa） |
| **溶液 NMR 动态学特征** | 1D $^{15}\text{N}$ $T_1 \approx 780\text{ ms}$, $T_2 \approx 77\text{ ms}$, $\tau_c \approx 9.6\text{ ns}$ (25 °C)；avg hetNOE = $0.85 \pm 0.11$（82 峰）——**刚性良序单体** | $^{15}\text{N}$ $T_1 \approx 2.0\text{ s}$, $T_2 \approx 32\text{ ms}$, $\tau_c \approx 25\text{ ns}$ (25 °C)；avg hetNOE = $0.76 \pm 0.13$（47 峰，交换展宽）——**二聚体** | avg hetNOE = $0.83 \pm 0.12$（**144 峰**，超预期 2 倍）；318 K 下 $^{15}\text{N}$ ZZ-exchange（600/750 ms）证实**至少两种折叠单体构象处于慢交换** |

- **Panel a & b（0515 NMR，`7M5T`）**：幻觉模型与 20 个 NMR 系综几乎严丝合缝（1.82 Å / 100 aa），不仅主链拓扑精准，右侧特写显示内部疏水核侧链旋转异构体（rotamers）也高度吻合。
- **Panel c, d & e（0217 X-ray，`7K3H`）**：
  - **分子置换（MR）的硬核插曲（Methods p. 8–9）**：0217 分子置换极具挑战，作者将 **2,000 个模型**（1,000 个 trRosetta + 1,000 个 Rosetta *ab initio* 模型，均截去 $C_\gamma$ 以外侧链）全部投入 Phaser 搜索，最终仅靠**1 个 Rosetta *ab initio* 模型**在 $I23$ 空间群中找到唯一解（不对称单元含 2 条链，TFZ = `13.3`，其余所有模型 TFZ 均 $< 8$），经 Rosetta-Phenix 精修得到清晰电子密度。
  - 尽管存在二聚化界面，单链主链与幻觉模型仍高度一致（2.53 Å / 100 aa），Panel e 显示核心侧链堆积高度复现。
- **Panel f, g & h（0738_mod X-ray，`7M0Q`）**：
  - 原始幻觉设计 0738 在溶液中呈寡聚态；作者将表面疏水斑块替换为极性残基（具体突变位点列表在主文与 Methods 中 `原文未报告`，详见在线 Supplementary Fig. 3）得到 `0738_mod`，成功转化为单体并长出 2.4 Å 晶体。
  - **最耐人寻味的细节**：整体叠加 RMSD 达 3.68 Å（96 aa），看似偏差较大；但拆分后发现，是 N 端半区与 C 端半区之间发生了轻微的**相对滑移（register shift）**——分别独立叠加时，N 端仅 **`1.32 Å`**、C 端仅 **`2.17 Å`**，且大量侧链构象被精准还原！而 N 端与 C 端在 PDB 中的最近 BLAST e-value 分别为 `0.29` 和 `0.63`，再次铁证并非局部结构背诵。
  - > [!warning] 原文内部两处细微数字不一致校勘
    > 1. **0217 分辨率**：正文第 3 页与 Fig. 5 讨论称为 `2.9 Å`，而 Extended Data Table 2（p. 19）精修统计表记录为 `47.8–3.0 Å`（最高分辨壳层 `3.1–3.0 Å`）。
    > 2. **0738_mod N 端比对残基数**：正文第 4 页（p. 550）写作 `1.32 Å over 57 residues`（57 + 43 = 100 aa），而 Fig. 5h 图标注为 `1.32 Å bb r.m.s.d. over 53 aa`（53 + 43 = 96 aa，与全长可解析的 96 aa 对应）。

## 5. 深层物理剖析：幻觉蛋白的“理想化奇迹”与两大物理局限

本文最宝贵的科学洞察不仅在于“成功了”，更在于作者通过 NMR 动态学（Extended Data Fig. 6 & 8）与晶体学（Extended Data Fig. 5 & 7），极其诚实地诊断出了第一代深度网络幻觉方法的**两大根本物理缺陷**。

![幻觉蛋白的理想化结构特征与两大物理局限示意图](../attachments/Zotero/anishchenko2021Novo/concept3_idealized_and_limitations.webp)

> [!tip] 原理插图导读（图 C3：理想化骨架特征 vs. 两大物理局限）
> 本图浓缩了本文 Conclusion 与 Extended Data Figs. 1, 5, 6, 8 的全部物理机理解读：
> 1. **左侧（自发理想化）**：与充满松散长 loop（40%）的天然蛋白相比，幻觉蛋白自动浓缩出规整的长螺旋（49%）与 $\beta$-折叠（30%）、仅 21% 紧致短 loop，这直接赋予了它们极高的热稳定性（多数 $T_m > 70\,^\circ\text{C}$，混合 $\alpha\text{--}\beta$ 在 $95\,^\circ\text{C}$ 仍不解链）。
> 2. **右上（局限 1：表面疏水斑块 $\to$ 寡聚与聚集）**：trRosetta 在包含大量天然同源/异源寡聚体（及抗体 Ig 域）的 PDB 上训练，没有学到“强迫蛋白表面必须全亲水”的负设计惩罚。因此幻觉蛋白（如 0217、0417、0738 及大量 $\beta$-三明治）表面常残留两亲性疏水斑块，在溶液中驱动二聚化、瞬时自缔合甚至可溶性聚集；好消息是，通过简单的表面亲水替换（如 0738 $\to$ 0738_mod）即可轻松化解。
> 3. **右下（局限 2：缺乏显式侧链建模 $\to$ 核过密与慢构象交换）**：trRosetta 仅在 $C_\beta$ 粗粒度/骨架 6D 坐标层运作，**不显式表征侧链原子与空间位阻堆积**。这导致疏水核常出现**过密堆积（core overpacking）**，削弱了天然态自由能漏斗的深度，使蛋白在溶液中同时布居多个替代构象（例如 0738_mod 在 800 MHz HSQC 中出现 144 个峰、超过预期两倍，且 $^{15}\text{N}$ ZZ-exchange 证实存在慢构象交换）。

### 5.1 为什么 0417 没能解出 NMR 结构？（Extended Data Fig. 6）

0417 是一个混合 $\alpha\text{--}\beta$ 幻觉蛋白，SEC 与 1D NMR 弛豫（$^{15}\text{N}$ $T_1 \approx 730\text{ ms}$, $T_2 \approx 77\text{ ms}$, $\tau_c \approx 10.4\text{ ns}$ at 25 °C）表明其主体为单体。但将其置于常规缓冲液（298 K, 20 mM Tris-HCl pH 7.2, 100 mM NaCl）时，HSQC 谱峰严重展宽；即便大幅优化至高温 + 抗聚集添加剂（323 K, 20 mM 磷酸钠 pH 6.5, 50 mM NaCl, **20% 甘油**），仍可见 Trp 侧链 $N_\varepsilon\text{H}$ 信号微弱、峰分裂加倍，且 SEC 出现次级大寡聚体小峰——这成为“表面疏水残基诱导瞬时自缔合（transient self-association）”的教科书级案例，直接阻止了其 NMR 结构解析。

### 5.2 从 2021 幻觉到现代扩散模型：本文如何孕育了后续技术路线？ `[背景补充]`

- **解决“表面疏水 + 核过密”**：直接催生了“骨架生成与固定骨架序列设计解耦”的新范式——先用网络幻觉或扩散模型生成骨架，再用显式全原子/图神经网络序列设计器 **ProteinMPNN**（Dauparas et al., *Science* 2022）重新设计高溶解度、严密堆积的序列，将湿实验成功率从 20.9% 跃升至 >50%–80%。
- **解决“MCMC 40,000 步太慢”**：后续迅速演进为基于连续松弛梯度下降的 **trDesign / AfDesign（梯度幻觉）**，再进化为直接在 $SE(3)$ 刚体空间去噪的 **RFdiffusion**（Watson et al., *Nature* 2023，从单条轨迹数万次前向传播压缩至几十步去噪）。
- **拓展至功能设计**：只需在本文 Eq. (4) 的目标函数中叠加一个“功能基序（motif）局部距离-取向匹配损失”，即可将无条件自由幻觉升级为**功能位点支架化（Scaffolding functional sites）**（Wang et al., *Science* 2022）。

## 6. 批判性评价与可复现性清单

### 6.1 方法优势与硬伤总结

- **三大不可替代的贡献**：
  1. **零物理力场独立验证**：证明纯数据驱动的深度结构预测网络内部已隐式学到足够准确的蛋白质折叠物理先验，可双向逆用。
  2. **无需预设拓扑的无条件创造力**：打破了传统从头设计必须先由人类画好“蓝图（blueprint）”的桎梏，全 $\alpha$、混合 $\alpha\text{--}\beta$、全 $\beta$ 拓扑一键涌现。
  3. **无可挑剔的实验闭环**：从 2,000 计算模型 $\to$ 129 湿实验 $\to$ 27 个单分散折叠 $\to$ 3 个原子级实验结构 + 完整溶液 NMR 动态学诊断，树立了 AI 蛋白质设计论文的黄金验证标准。
- **四大局限与盲区**：
  1. **仅限固定长度 $L=100$ 的小蛋白**：未在文中验证大蛋白（$>200$ aa）或多域蛋白上的 MCMC 收敛性。
  2. **无显式侧链建模**：低分辨率 6D 骨架表征引发核心过密、局部滑移（0738_mod）及构象异质性。
  3. **缺乏单体溶解度负设计**：全 $\beta$ 折叠成功率极低，大量设计停留在寡聚体/可溶性聚集体阶段（129 测 27 成，约 79% 未通过单分散+CD 筛选）。
  4. **筛选过程仍含人工目检**：从 297 到 129 的筛选依赖专家手动剔除空腔与疏水斑块，尚未完全自动化。

### 6.2 复现与延伸资源速查

- **幻觉优化代码（trDesign）**：`https://github.com/gjoni/trDesign`
- **trRosetta 3D 建模脚本**：`https://yanglab.nankai.edu.cn/trRosetta/download/`
- **全部 2,000 个幻觉蛋白序列与 3D 模型数据集**：`https://files.ipd.uw.edu/pub/trRosetta/hallucinations2K.tar.gz`
- **实验结构数据库**：PDB `7M5T`（0515 NMR）、`7K3H`（0217 X-ray）、`7M0Q`（0738_mod X-ray）；BMRB `30890`（0515 NMR 化学位移与 NOESY 峰表）

## 7. 自我检验：5 道深度思考自测题

> [!success]- 自测题 1：为什么本文目标函数要引入“无序列信息的背景网络 $Q_{\text{background}}$”计算 $D_{\text{KL}}(P \| Q)$，而不是直接最小化 trRosetta 预测分布 $P$ 的香农熵？
> **参考答案**：
> 1. 多肽链本身存在与序列无关的**局部几何约束**（如相邻残基 $|i-j|$ 很小时距离天然很窄）以及**链长 $L$ 依赖的全局尺寸分布**。如果直接最小化 $P$ 的绝对熵，优化器可能会利用局部短程残基对的尖锐分布或极端紧缩的局部构象“刷分”，而非构建真正特异的长程三级接触。
> 2. 用同架构、同训练集但**剥离氨基酸身份信息**训练出的 $Q_{\text{background}}$ 代表“长度为 $L$ 的通用熔球态先验”。最大化 $D_{\text{KL}}(P \| Q)$ 本质上是在最大化**序列特异性结构信息增益**——迫使序列把原本模糊的熔球态先验推向唯一、尖锐且包含丰富长程特征的折叠态。

> [!success]- 自测题 2：目标函数 $F = D_{\text{KL}}(P_{\text{trRosetta}} \| Q_{\text{background}}) - D_{\text{KL}}(f_a \| f_a^{\text{PDB}})$ 中的第二项起什么作用？如果在 MCMC 过程中排除了哪种氨基酸？为什么？
> **参考答案**：
> 1. 第二项 $-D_{\text{KL}}(f_a \| f_a^{\text{PDB}})$ 对应贝叶斯分解 $P(\text{seq}, \text{str}) = P(\text{str}|\text{seq}) P(\text{seq})$ 中的序列先验项 $P(\text{seq})$。它惩罚当前序列的 20 种氨基酸频率 $f_a$ 偏离 PDB 天然全局频率 $f_a^{\text{PDB}}$（加入伪计数防零），防止 MCMC 为了刷高结构对比度而生成极端偏倚、不可溶或非物理的序列组成。
> 2. MCMC 突变过程中明确**排除了半胱氨酸（Cysteine, Cys）**，因为所有设计均计划在**还原性的大肠杆菌胞质**中表达，排除 Cys 可避免非预期二硫键氧化错配导致的聚集与表征干扰。

> [!success]- 自测题 3：论文如何证明 trRosetta 是在“泛化创造”新蛋白，而不是在“死记硬背”PDB 训练集里的天然蛋白？请列举至少 3 条硬核证据。
> **参考答案**：
> 1. **全序列与局部片段无同源性**：2,000 条序列与 UniRef90 的 BLAST 中位 e-value 仅 `0.17`（3 个解析结构的 e-value 均差于 `0.02`，0738_mod N/C 端分别仅 `0.29` 和 `0.63`）；更关键的是，**Extended Data Fig. 1e 的 15–60 aa 无空位片段穿线比对（gapless threading）**证实没有任何从训练集局部“复制粘贴”序列片段的倾向。
> 2. **序列与结构子空间明显分离**：Extended Data Fig. 1a–b 的 MDS 投影显示，2,000 个幻觉蛋白与 1,110 个同长度（$100 \pm 10$ aa）训练集天然蛋白占据不同的子空间，且幻觉蛋白彼此更像，而非像天然蛋白（平均最近 PDB TM-score 为 `0.78`，范围 `0.6–0.9`）。
> 3. **自发涌现“理想化”统计分布**：幻觉蛋白的二级结构为 **49% $\alpha$ / 30% $\beta$ / 21% loop**，与训练集同长度天然蛋白的 **33% $\alpha$ / 27% $\beta$ / 40% loop** 截然不同，反倒更接近人类专家用 Rosetta 设计的理想蛋白（例如 0738_mod 在 PDB 中最接近的天然/已知结构是经典的从头设计蛋白 **Top7**）。

> [!success]- 自测题 4：为什么 0738_mod 的全长主链 RMSD 高达 3.68 Å，论文却依然将其视为“高精度设计成功”的力证？它的溶液 NMR 谱又暴露了什么深层问题？
> **参考答案**：
> 1. **全长 3.68 Å 源于局部滑移而非拓扑错误**：0738_mod 的晶体结构（2.4 Å, `7M0Q`）与幻觉模型 0738 具有完全一致的混合 $\alpha\text{--}\beta$ 拓扑，只是 N 端与 C 端两半之间发生了轻微的相对滑移（register shift）。将两半分别叠加时，N 端 RMSD 仅 **`1.32 Å`**（正文写 57 aa / Fig. 5h 标 53 aa），C 端仅 **`2.17 Å`**（43 aa），且大量内部侧链构象被精准还原。
> 2. **溶液 NMR 暴露核过密与慢构象交换**：尽管 0738_mod 经表面亲水改造后变成了单分散单体，且 hetNOE（$0.83 \pm 0.12$）显示其折叠良好，但其 800 MHz HSQC 谱竟出现了 **144 个峰**（超过预期残基数的两倍），且 318 K 下的 $^{15}\text{N}$ ZZ-exchange 实验证实溶液中存在**至少两种折叠构象处于慢构象交换**。作者将其归因于 trRosetta **缺乏显式侧链原子建模**导致的疏水核过密堆积（core overpacking），削弱了单一天然态的能量优势。

> [!success]- 自测题 5：如果让你基于这篇 2021 年论文的结论，给当年还只有 trRosetta 的实验室提出两项最立竿见影的工程改进方案以大幅提升湿实验单体成功率，你会怎么做？
> **参考答案**：
> 1. **针对“表面疏水斑块导致寡聚聚集（尤其全 $\beta$ 蛋白）”**：在幻觉优化完成后（或在目标函数中），加入显式的**表面亲水/溶解度重设计步骤**——固定疏水核与关键骨架几何，仅将溶剂可及表面（SASA 高）的暴露疏水残基替换为极性/带电残基（正如本文手工把 0738 改造成单体 `0738_mod` 所验证的，或在后续演进中直接用 ProteinMPNN / Rosetta 表面亲水重设计）。
> 2. **针对“缺乏显式侧链导致核过密与慢构象交换”**：将粗粒度的 6D 骨架幻觉与**全原子显式侧链堆积优化**耦合起来——在幻觉生成理想化骨架后，使用显式全原子模型（如 Rosetta FastDesign 或后续全原子神经网络序列设计器）重新精修疏水核侧链堆积与氢键网络，从而加深唯一天然态的自由能漏斗，消除多重慢交换构象。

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
