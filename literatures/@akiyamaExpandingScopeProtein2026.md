---
title: Expanding the scope of protein language modeling to protein-protein interactions
  with MSA Pairformer
tags:
- Literature/GeneEditing
- AI蛋白质设计/蛋白质语言模型
- 分子计算/PPI建模
- 进化建模/共演化与MSA
- 蛋白质工程/突变效应预测
authors:
- Yo Akiyama
- Zhidian Zhang
- Olivia Tang
- Rachel Seongeun Kim
- Milot Mirdita
- Martin Steinegger
- Sergey Ovchinnikov
journal: Cell
year: 2026
published: 08/2026
doi: 10.1016/j.cell.2026.06.029
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: akiyamaExpandingScopeProtein2026
zotero-key: K5ERS5M2
zotero_uri: zotero://select/library/items/K5ERS5M2
---

# Expanding the scope of protein language modeling to protein-protein interactions with MSA Pairformer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/K5ERS5M2)
> - **PDF 附件**：[Akiyama 等 - 2026 - Expanding the scope of protein language modeling to protein-protein interactions with MSA Pairformer.pdf](file:///C:/Users/yang/Zotero/storage/D5PQT7IB/Akiyama%20%E7%AD%89%20-%202026%20-%20Expanding%20the%20scope%20of%20protein%20language%20modeling%20to%20protein-protein%20interactions%20with%20MSA%20Pairformer.pdf)
> - **Citekey**：`@akiyamaExpandingScopeProtein2026`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 一句话核心突破
> 麻省理工学院 Sergey Ovchinnikov 团队联合首尔大学 Martin Steinegger 团队在 *Cell*（2026 年 8 月 6 日刊，7 月 21 日在线发表）提出 **MSA Pairformer**——一种仅含 **1.11 亿（111M）参数**、基于单张 NVIDIA H100 训练 **10.5 天** 的[[多序列比对|Multiple Sequence Alignment (MSA)]] [[蛋白质语言模型|Protein Language Model (pLM)]]。尽管**完全仅在单链（单体）MSA 上训练**，该模型借助源自 AlphaFold2/3 的序列-残基对双向精修架构与原创的**[[查询偏置外积|Query-Biased Outer Product]]**机制，在异源[[蛋白质-蛋白质相互作用|Protein-Protein Interaction (PPI)]]界面接触预测上取得近 **3 倍**于 MSA Transformer 的精度跃升（中位 P@K = **0.52** vs 0.19），在毒素-抗毒素界面突变效应预测上大幅领先 AlphaFold3 ipSAE（**0.74** vs 0.53），通过冻结第 15 层 Pair 表征投影的[[波茨模型|Potts Model]]代理引擎将旁系同源物配对显存压降至 **<3 GB**（降低 >25 倍）、耗时压缩至 **~1 分钟**，并在单体远距接触预测（CASP15 中位 P@L = **0.66 → 0.71**）与突变效应预测（ProteinGym 217 项深度突变扫描平均 Spearman $\rho$ = **0.45**）上同步打破单序列大模型的规模定律权衡悖论。

![c5p01_ga](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_ga.png)

## 1. 核心工程参数与元数据速查表

| 维度 | 参数 / 指标 | 论文核实值 |
| :--- | :--- | :--- |
| **论文元信息** | 标题 / 期刊 / DOI | *Expanding the scope of protein language modeling to protein-protein interactions with MSA Pairformer*；*Cell* 189, 4964–4979 (Aug 6, 2026; Online Jul 21, 2026)；DOI: `10.1016/j.cell.2026.06.029` |
| **通讯与核心作者** | Lead Contact & 合作机构 | **Sergey Ovchinnikov** (`so3@mit.edu`, MIT)；一作 **Yo Akiyama** (MIT)；核心合作 **Martin Steinegger / Milot Mirdita** (SNU/SKKU)；共 7 位作者 |
| **模型规模与主干** | 参数量 / 层数 / 表征维度 | **111M** 参数（<1% 旗舰模型）；**22 层**双轨双向精修（仿 AlphaFold3 MSA Module）；Pair 维度 $d_p = 256$；MSA 维度 $d_m$、注意力头数与 $d_{qk}$ 为 `原文未报告` |
| **训练数据与过滤** | 数据集与规模 | OpenProteinSet 过滤后的 **269,455** 条 UniClust30 单链 MSA（纯参考蛋白质组单体，无多聚体与结构监督）；`hhfilter` + 贪心多样性最大化采样 |
| **两阶段训练超参** | 阶段 1（均匀预训练） | 50,000 步，有效 Batch=12，AdamW ($\beta_1=0.95, \beta_2=0.99, \varepsilon=10^{-8}, \lambda=0.1$)，LR $8\times10^{-4}\to 8\times10^{-5}$（1,000 步 warmup），最大长度 312、深度 8–256，全 MSA 15% 掩码（80% mask / 10% 按列频突变 / 10% 不变） |
| **两阶段训练超参** | 阶段 2（查询偏置微调） | 18,000 步（原定 30,000 步 1cycle 策略，损失稳定后早停），Batch=32，AdamW ($\beta_1=0.9, \beta_2=0.999, \lambda=0.01$)，注意力参数 LR $5\times10^{-4}$ / 其余 $5\times10^{-5}$（500 步 warmup），最大长度 320、深度 128–320，**仅掩码 Query 行**（覆盖率 ≥90% 随机指定），同源序列全可见 |
| **训练算力成本** | 硬件与时长 | **1 × NVIDIA H100 GPU 训练 10.5 天**（对比 ESM2-3B 需 512 × H100 × 3.5 天，算力降本超两个数量级） |
| **无监督接触头** | 特征层与训练集 | 基于**第 15 层** Pair 表征 $Z_{15}$（层扫描 12–21 层最优），LayerNorm + 逻辑回归（无需 [[平均乘积校正|Average Product Correction (APC)]]）；与 ESM2/MSA Transformer 共享同一 **20 个 trRosetta 蛋白**训练集；$C_\beta-C_\beta \le 8\text{ \AA}$，AdamW 5,000 步（$\eta=0.01, \lambda=0.13$）；另公开 ConFind ($CD \ge 0.01$) 接触头 |
| **异源 PPI 基准** | 27 细菌复合物中位 P@K | **0.52** vs MSA Transformer **0.19** / 逆协方差 **0.09** / gLM2 **0.03** / E1 **0.01** / ESMC **0.01**（Mann-Whitney U 校正 $p \le 0.05$）；高置信度 ($P>0.75, n=519$) 命中率 **83%** ($\le 8\text{ \AA}$) / **94%** ($\le 12\text{ \AA}$) |
| **界面突变基准** | ParD3-ParE3 (9,194 变体) | Top-465 精度 **0.74** (AUPRC **0.82**)，优于 MSA Transformer (0.68/0.76)、GREMLIN (0.68/0.75)、E1 (0.57/0.61)、AF3 ipSAE (**0.53**)、PoET (0.48/0.50)、ESMC (0.45/0.47)；分类雅可比界面 P@K = **0.60** |
| **旁系配对基准** | HK-RR & MALG-MALK | HK-RR 精度 **0.70** (MP-EM) / **0.68** (MP-PDP) vs DiffPALM 0.63；MALG-MALK 精度 **0.67 / 0.70** vs DiffPALM **0.31** ($p=0.0004$)；峰值显存 **<3 GB** vs **74–87 GB**；耗时 **~1 min / <4 min** vs **>18 min** |
| **单体基准成绩** | CASP15 & ProteinGym | CASP15 (45 蛋白, $L<1024$) 远距 P@L **0.66**（+Logan50 升至 **0.71**）vs ESM2-15B **0.50**；ProteinGym (217 DMS) 平均 Spearman $\rho$ = **0.45**（病毒类 **0.471**，+Logan 升至 **0.487** vs ESM2-15B **0.333**） |
| **开源与数据仓库** | 代码 / 权重 / Colab / 数据 | GitHub: `https://github.com/yoakiyama/MSA_Pairformer`；HF 权重: `https://huggingface.co/yoakiyama/MSA-Pairformer`；分析复现: `Cell_2026_analysis_notebooks/`；Colab: `MSA_Pairformer_with_MMseqs2.ipynb`；ESMC 接触头分支: `https://github.com/yoakiyama/esm_fork`；Zenodo 数据: `10.5281/zenodo.20603231` |

> [!info] 补充材料可用性说明
> 本精读 PDF 包含完整正文（Pages 1–17，含 Graphical Abstract 与 Figures 1–5）及全部 STAR★METHODS（Pages 18–25，e1–e8，含 Key Resources Table、Algorithm 1 与 Algorithm 2）。论文引用的 Supplemental Information（Figures S1–S6、Tables S1–S3 与 Methods S1）为 *Cell* 在线附件，未打包在本 PDF 中；正文明确提及的补充实验结论（如三角更新消融、列内置换扰动、列顺序打乱等）均已按正文原文严谨核实并标注出处，未出现于正文的具体补充数值均遵循零幻觉原则不做推测。

## 2. 研究背景与核心科学问题：为何百亿单序列 pLM 仍困在单体牢笼？

近年来，受大语言模型[[规模定律|Scaling Law]]驱动，蛋白质语言模型（ESM2-15B、xTrimoPGLM-100B 等）和[[基因组语言模型|Genomic Language Model (gLM)]]（如 gLM2、Evo / Evo 2）不断推高参数规模并引入包含共定位互作基因的宏基因组 Contig。然而，真实生物学场景揭示了两大尖锐矛盾：

1. **跨链互作（PPI）泛化失效**：单序列 pLM 的本质是将训练集中单条蛋白链的进化共变统计**静态压缩进模型权重**，因此天生缺乏跨链共演化信息；令人意外的是，即便在包含多基因 Contig 的宏基因组语料上训练的 gLM2，在 30 个保守细菌复合物界面接触预测中仍有 **24/30 低于最简单的逆协方差统计基线**。
2. **规模定律的“倒 U 型”权衡悖论**：扩大单序列模型参数虽能缓慢提升单体接触精度，但超过 **1B–4B 参数**后，零样本[[突变效应预测|Variant Effect Prediction (VEP)]]性能反而显著退化（如 ESM2 从 650M 扩至 15B 时 ProteinGym 相关性下降）。
3. **现有 MSA 模型的“平均主义”盲区**：尽管 MSA Transformer、AlphaFold2 Evoformer 与 AlphaFold3 MSA Module 能从输入比对中提取共演化约束，但它们在聚合序列信息时对所有同源序列采取**均匀平均**（Uniform Averaging），直接淹没了大家族内部不同亚家族特有的同源寡聚结合界面或构象切换（Fold-Switching）信号。

> [!tip] 机制直觉类比：静态只读存储器（ROM）vs 相控阵自适应解调器
> - **传统单序列 pLM 如同“静态 ROM 查表机”**：它在训练期把数十亿条孤立单体序列的进化相关性硬编码进百亿参数权重。推理时遇到训练分布外的新病毒、从头设计蛋白，或需要将两条独立蛋白链拼装成复合物时，ROM 中没有对应词条，性能随即断崖式下跌。
> - **传统均匀 MSA 模型如同“全向麦克风”**：它确实在推理时实时收音（读取 MSA 协方差），但由于对所有输入序列一视同仁地等权求平均，当目标蛋白属于仅占 12% 的少数亚家族时，其余 88% 远缘亚家族的共演化背景噪声会彻底掩盖目标的真实结合界面。
> - **MSA Pairformer 则是“带三体滤波的自适应相控阵雷达”**：它在推理期实时接收整个同源进化阵列（MSA），通过**查询偏置外积**动态调节每个阵元（同源序列）的增益权重——精准对准与 Query 进化同源的亚家族波束并压制旁瓣干扰；再借助**三角乘法更新**像通信信道均衡器一样剔除经由中间残基传递的间接回波（$i \leftrightarrow k \leftrightarrow j$），直接锁定物理上真实接触的残基对（$i \leftrightarrow j$）。

## 3. 核心架构与两阶段训练策略

![c5p01_mech1](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_mech1.webp)

> [!tip] 原理插图导读
> 上图直观对比了百亿参数单序列静态压缩范式（左）与 MSA Pairformer 111M 双轨双向迭代引擎（右）。核心在于 MSA Pairformer 仅用 22 层循环即完成了三大物理信号处理闭环：① 配对加权平均将 Pair 轨道的空间约束反馈回 MSA 序列轨道；② 查询偏置外积按与 Query 的进化相关性将 MSA 信息投影回 Pair 轨道；③ 三角更新在 Pair 轨道上显式分解三体传递关联，最终由第 15 层 Pair 表征 $Z_{15}$ 同时驱动高精度接触预测与 Potts 代理模型构建。

### 3.1 22 层双轨双向精修主干（仿 AlphaFold3 MSA Module）

MSA Pairformer 继承了 AlphaFold3 MSA Module 的核心设计思想，维护两条相互耦合的特征轨道：残基级 MSA 表征（维度 $N \times L \times d_m$）与残基对 Pair 表征（维度 $L \times L \times d_p$，其中 $d_p = 256$）。每一层依次执行三大操作（共堆叠 **22 层**）：

1. **[[配对加权平均|Pair-Weighted Averaging]]（Pair $\to$ MSA）**：序列中每个残基依据 Pair 表征编码的成对关系，对同序列内其他位置执行加权聚合，将推断出的空间邻近结构约束注入序列特征，并通过残差连接更新 MSA 表征。
2. **[[查询偏置外积|Query-Biased Outer Product]]（MSA $\to$ Pair）**：将更新后的 MSA 表征沿序列维度执行加权外积，聚合跨同源序列的残基对共变统计并残差更新 Pair 表征。与 AlphaFold2/3 均匀平均不同，该模块为每条序列分配可学习的标量注意力权重。
3. **[[三角更新|Triangle Updates]]（Pair $\to$ Pair）**：在 Pair 表征上显式建模三元组 $(i, j, k)$ 的几何与统计一致性。论文补充消融实验（Methods S1）证实，**三角乘法更新是模型剥离直接耦合（Direct Coupling）与间接传递相关（Indirect Correlation）的关键所在**——这是仅建模二体注意力的标准 Transformer 架构在表达能力上的本质短板。

![c5p01_fig1](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_fig1.png)

```mermaid
flowchart LR
    subgraph Input["输入表征"]
        A["掩码 MSA 序列 (N, L, d_m)"]
        B["相对位置编码 Pair (L, L, 256)"]
    end

    subgraph Block["MSA Pairformer 核心层 (×22 层双向迭代)"]
        C["配对加权平均 (Pair-Weighted Averaging)"]
        D["查询偏置外积 (Query-Biased Outer Product)"]
        E["三角更新 (Triangle Updates)"]
        C -->|"更新 MSA 轨道"| D
        D -->|"加权外积注入 Pair"| E
        E -->|"结构约束反馈"| C
    end

    subgraph Output["下游多任务输出"]
        F["MSA 掩码预测头 (伪似然 / VEP)"]
        G["第 15 层 Pair 表征 Z15 (接触图 / Potts 代理头)"]
    end

    A --> C
    B --> C
    B --> E
    C --> F
    E --> G
```

### 3.2 两阶段训练机制：先学全局共演化，再学亚家族聚焦

为避免在随机初始化阶段注意力权重坍缩至单一序列，作者设计了极为精巧的两阶段掩码语言建模（MLM）训练策略，全程仅使用 **OpenProteinSet 中 269,455 条 UniClust30 单链 MSA**：

- **阶段 1：均匀外积预训练（Base Model Pre-training）**
  - 外积层强制采用均匀序列权重（等价于 AlphaFold2/3 的 Outer Product Mean），迫使网络首先学会从比对矩阵中无偏地提取**全局共演化统计**。
  - 对全 MSA 随机选取 15% 的 Token（80% 替换为 `[MASK]`，10% 按列氨基酸频率随机突变，10% 保持不变）；每轮随机裁剪最大 312 残基，经 `hhfilter` 与贪心多样性最大化限制深度为 8–256 条序列；AdamW 优化 50,000 步（有效 Batch=12，LR $8\times10^{-4}$ 线性预热 1,000 步后衰减至 $8\times10^{-5}$，全局梯度范数裁剪至 1.0）。
- **阶段 2：查询偏置注意力微调（Query-Biased Attention Fine-tuning）**
  - 引入可学习的每序列标量权重模块，并将掩码策略改为**仅掩码第一行 Query 序列的 15% 残基**（其中 10% 突变改为均匀随机采样），而其余同源序列保持**完全可见**以充当进化上下文；每轮随机挑选覆盖率 $\ge 90\%$ 的序列作为 Query。
  - 筛选深度 $\ge 128$ 的 MSA（最大长度 320，最大深度 320），对新引入的查询偏置注意力参数施加 $10\times$ 更高学习率（$5\times10^{-4}$ vs 其余参数 $5\times10^{-5}$），原计划 30,000 步 1cycle 衰减，在 **18,000 步**损失收敛时早停。
  - **算力民主化里程碑**：两阶段全部训练仅消耗 **1 张 NVIDIA H100 GPU 10.5 天**，相比 ESM2-3B（512 × H100 × 3.5 天）算力成本下降超过 **100 倍**。

> [!example]- 无监督接触头标定细节（层扫描与无 APC 特性）
> 与 ESM2 和 MSA Transformer 将逻辑回归接触头拟合在注意力图上并依赖 APC 校正不同，MSA Pairformer 直接在 **Pair 表征**上加一层 LayerNorm 后接逻辑回归（采用完全相同的 **20 个 trRosetta 蛋白**训练，$C_\beta-C_\beta \le 8\text{ \AA}$，甘氨酸按主链 N-CA-C 向量放置虚拟 $C_\beta$）。在 500 个随机 trRosetta 蛋白（深度 $\ge 64$）上逐层扫描显示，接触精度在 **第 12–21 层**达到平台期，**第 15 层**中位远距 P@L 最高，因此全篇评估统一固定使用第 15 层 Pair 表征，且**移除 APC 校正后性能丝毫不降**（表明三角更新已在表征内部自动完成了背景噪声去偏）。

## 4. 零样本跨链泛化：异源复合物界面预测与邻近配对工程

![c5p01_mech2](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_mech2.webp)

> [!tip] 原理插图导读
> 上图揭示了 MSA Pairformer 实现单体到多聚体零样本跨越的双重支柱：上游工程上，针对原核基因组多拷贝旁系同源物错配痛点，作者在 MMseqs2 中引入了基于 UniProt/UniParc 编号整数距离（$\Delta\text{gene}\le 1$）的邻近配对协议与 Profile-to-Sequence 增敏搜索；下游模型上，仅需将跨链相对位置编码设为最大截断距离 $\Delta=32$，即可在 27 个细菌复合物上斩获 **0.52** 中位 P@K（近 3 倍于 MSA Transformer），且高置信度预测（$P>0.75$）中 **83%** 真实距离 $\le 8\text{ \AA}$、**94%** $\le 12\text{ \AA}$。

### 4.1 物理机制与跨链编码：为何单体训练能读懂多聚体界面？

跨链界面残基之间的协同演化遵循与单链内部折叠完全一致的统计物理规律——空间直接接触的残基在进化中必须成对补偿突变以维持自由能稳定。由于 MSA Pairformer 仅在单链上训练，词表中没有显式的链断点（Chain Break）标记；作者仅需在推理时将分属不同蛋白链的残基对相对位置编码统一设为最大截断距离（**32 残基间隔**）。耐人寻味的是，消融测试表明**即便不修改相对位置编码，界面接触精度也无显著变化**——这进一步印证模型的核心依据是 MSA 中的共演化耦合，而非序列近邻先验。

### 4.2 解决原核旁系错配：MMseqs2 基因组邻近配对协议

在 30 个具有 PDB 晶体结构的保守细菌复合物基准（Ovchinnikov et al., 2014）上，若直接使用默认 ColabFold MMseqs2 协议（按物种 TaxID 取比对最高分拼接），有 **9/30** 的复合物界面精度 P@K < 0.10。根源在于原核基因组常编码多个高度相似的[[旁系同源物|Paralog]]（如组氨酸激酶-响应调节蛋白 HK-RR、ABC 转运蛋白），仅按最高分拼接极易将非互作的旁系误配在一起。

为此，作者联合 Martin Steinegger 团队开发并向 ColabFold 服务器集成了**基因组邻近配对协议（Proximity-Based Pairing）**：
1. 利用 UniProt/UniParc 编号顺序反映原核基因组相邻基因的规律，将蛋白编号映射为结构化整数；
2. 以 UniRef100 中 MMseqs2 最高分命中为起点，在预设基因距离阈值内（默认 $\Delta \le 20$，本基准设严格操纵子相邻 $\Delta\text{gene} \le 1$）迭代贪心匹配最近邻未配对伙伴；
3. 引入 **Profile-to-Sequence** 比对显著提高灵敏度（例如二聚体 `1TYG` 的可配对序列数从约 100 对激增至 **>2,000 对**）；
4. 严格剔除两条链来自同一 UniProt/UniParc 编号的**融合基因（Fusion Genes）**，确保测试完全反映真实多链互作而非单链记忆。

启用该协议后，HK-RR 与 ABC 转运蛋白的界面 P@K 分别从 **0.00 跃升至 0.41 和 0.69**。

> [!warning] 基因组邻近过滤的适用边界
> 该邻近过滤机制依赖原核生物的操纵子（Operon）共定位特征，**不能直接推广至真核生物基因组**（真核互作蛋白编码基因通常相距甚远甚至位于不同染色体）。针对真核或无基因组位置信息的旁系配对，需要依靠第 5 节介绍的基于共演化伪似然的无监督配对算法（MP-PDP / MP-EM）。

### 4.3 27 细菌复合物横向评测与 MSA Transformer “失明”病理

剔除 3 个超过 MSA Transformer 最大长度限制的靶标后，在其余 **27 个细菌复合物**上（图 2A–F）：
- **全面碾压现有范式**：MSA Pairformer 中位 P@K 达 **0.52**，几乎是 MSA Transformer（**0.19**）的 3 倍，远超逆协方差统计基线（**0.09**）、gLM2（**0.03**）、未对齐检索模型 E1 600M（**0.01**）与 ESMC 600M（**0.01**）。
- **拒绝“压制”界面信号**：MSA Transformer 对界面接触存在系统性概率压制——正确预测接触的中位概率从单体的 0.46 暴跌超 3 倍至界面的 **0.16**；而 MSA Pairformer 仅从 0.78 温和降至 **0.56**。在 519 个预测概率 $>0.75$ 的界面接触中，**83%** 在晶体结构中 $\le 8\text{ \AA}$，**94%** $\le 12\text{ \AA}$。
- **ModBC 病理解剖（PDB: 2ONK）**：ABC 转运蛋白 ModBC 的逆协方差基线 P@K 已达 **0.42**，证明配对 MSA 中存在极强共演化信号；然而 MSA Transformer 却完全失明（P@K = **0.00**），而 MSA Pairformer 精准捕获界面（P@K = **0.60**）。此外，E1 仅在 4 个自然界高频以融合基因形式存在的复合物上有效，说明其依赖参数记忆融合基因，而非在推理时从同源序列集合中实时提取跨链共演化。

![c5p01_fig2](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_fig2.png)

## 5. 界面突变效应解码与无反向传播 Potts 配对引擎

![c5p01_mech4](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_mech4.webp)

> [!tip] 原理插图导读
> 上图将论文第 3 节的两大应用串联为完整逻辑链：左侧展示 MSA Pairformer 在 ParD3-ParE3 界面 9,194 变体库上凭借对跨链上位性（分类雅可比 P@K = 0.60）的深度建模，大幅超越 AlphaFold3 ipSAE（0.74 vs 0.53）；右侧揭示作者如何将这一结合判别力转化为超高性价比的旁系同源物配对引擎——通过将冻结的第 15 层 Pair 表征投影为显式 Potts 代理模型并掩蔽链内耦合，MP-EM 彻底绕开大模型反向传播，在消费级显卡（<3 GB 显存）上 ~1 分钟完成高精度配对。

### 5.1 毒素-抗毒素界面突变库：进化语言模型反超 AlphaFold3 ipSAE

在细菌毒素-抗毒素系统 **ParD3-ParE3**（Aakre et al., 2015）中，抗毒素 ParD3 只有与毒素 ParE3 正确结合才能拮抗毒性、维持细胞生长。该深度突变扫描库在 ParD3 界面 4 个关键位点（**LEU59、TRP60、ASP61、LYS64**）构建了 **9,194** 个组合变体，其中 **465** 个高适应度变体（平均适应度 $\ge 0.15$）被界定为有效结合体。

使用深度为 1,024 的相同配对 MSA 计算 4 位点条件伪似然（Masked-Marginal Pseudolikelihood）排序，Top-465 精度与 AUPRC 结果如下：
- **MSA Pairformer 夺冠**：精度 **0.74**（AUPRC **0.82**），领先 MSA Transformer（0.68 / 0.76）、GREMLIN Potts 基线（0.68 / 0.75）、E1（0.57 / 0.61）、PoET（0.48 / 0.50）与 ESMC（0.45 / 0.47）。
- **大胜结构预测过滤金标准 AF3 ipSAE**：目前广泛用于从头设计结合体筛选的 AlphaFold3 **ipSAE**（Interaction Prediction Score from Aligned Errors，PAE 与距离截断均为 10）在此任务上精度仅为 **0.53**，落后 MSA Pairformer 高达 **21 个百分点**。
- **跨链消融铁证**：若移除毒素 ParE3 序列、仅用抗毒素单链 MSA 打分，MSA Pairformer 精度骤降 24 个百分点至 **0.50**，直接证明其优势源自联合建模跨链界面共演化。
- **[[分类雅可比|Categorical Jacobian]]上位性解码**：通过逐位点扰动 20 种氨基酸并记录其余所有位点预测概率变化（生成 $L\times 20\times L\times 20$ 张量并取 $L_2$ 范数 + APC），直接提取模型隐含的成对[[上位性|Epistasis]]耦合。各模型的雅可比界面 P@K 排序（MSA Pairformer **0.60** > GREMLIN **0.44** $\approx$ MSA Transformer **0.43** $\gg$ ESMC 0.07 / E1 0.02 / PoET 0.02）与结合体筛选精度严格同序！

### 5.2 冻结 Potts 代理头与 MP-PDP / MP-EM 配对算法

此前基于 MSA Transformer 的可微配对算法 DiffPALM 虽然有效，但每轮迭代都需要**将梯度反向传播穿过整个大语言模型**来更新软置换矩阵，导致在 96 GB H100 上处理 256 条序列、总长 319 的复合物就会耗尽显存（峰值 74–87 GB，耗时 >18 分钟）。

> [!tip] 机制直觉类比：代理势能面（Surrogate Potential）与坐标交替最小化
> 若把直接对神经网络反向传播类比为“每移动一个原子都重新求解一次完整从头算量子化学（DFT）梯度”，那么 MSA Pairformer 的 Potts 代理头相当于**用一次前向传播拟合出解析形式的局域有效力场（单位点场 $V$ + 两体耦合张量 $W$）**。一旦拿到解析势能面，评估物种内所有 $N\times N$ 种配对组合的能量只需极快的矩阵乘法，再通过经典的匈牙利/Jonker-Volgenant 线性指派求解全局最优匹配，从而彻底消灭昂贵的神经网络反向传播。

作者在冻结的 MSA Pairformer **第 15 层 Pair 表征 $Z_{15}$** 之上训练了一个轻量级 **Potts 模型头**（Algorithm 1：对角线 $w_{ii}$ 经 Linear-GELU-RMSNorm-Linear 映射为单位点场 $V \in \mathbb{R}^{L\times 26}$，非对角线 $w_{ij}$ 映射并对称化为两体耦合张量 $W \in \mathbb{R}^{L\times 26\times L\times 26}$；词表 $K=26$ 含 20 标准氨基酸 + 5 非标准 + 1 gap；冻结主干训练 5,000 步且关闭查询偏置）。验证实验证实，随着配对 MSA 正确配对比例从 0% 升至 100%，Potts 代理计算的平均伪似然严格单调递增。由此衍生出两套极速配对算法：

1. **MP-PDP（MSA Pairformer Potts DiffPALM）**：每轮前向生成 Potts 模型后立即**截断计算图（Detach）**并**将链内耦合置零（$W_{\text{intra}}=0$）**，仅通过轻量级 Potts 代理与 Sinkhorn 近似回传梯度更新置换参数矩阵（20 次 20 步热启动 + 400 步主优化）。
2. **MP-EM（MSA Pairformer Expectation-Maximization，Algorithm 2）**：**彻底取消反向传播**。每轮对当前配对 MSA 掩码 30% 后前向生成跨链 Potts 模型；**E 步**计算每个物种内全部 $N\times N$ 候选配对的负对数伪似然代价矩阵 $C$，并叠加随迭代余弦退火衰减的高斯探索噪声（初始噪声系数 0.5）；**M 步**调用 `scipy.optimize.linear_sum_assignment`（Jonker-Volgenant 线性指派）直接求解最优硬置换；运行 500 步后对损失最低的 400 个置换矩阵取平均并再做一次线性指派得到最终共识配对。

```mermaid
flowchart TD
    S0["初始化：随机打乱左链 MSA 物种内行顺序"] --> S1["步骤 1：对当前配对 MSA 随机掩码 30% Token"]
    S1 --> S2["步骤 2：冻结 MSA Pairformer 前向提取 Z15 并投影 Potts 模型 (V, W)"]
    S2 --> S3["步骤 3：掩蔽链内耦合 W_intra = 0 (仅保留跨链界面耦合)"]
    S3 --> S4["E 步：计算物种内全部 N×N 组合的负对数伪似然代价矩阵 C"]
    S4 --> S5["加入余弦退火高斯探索噪声 C_tilde = C + E_t"]
    S5 --> S6["M 步：Jonker-Volgenant 线性指派求解物种内最优置换 P_t"]
    S6 -->|"迭代 t = 1..500 更新左链排列"| S1
    S6 -->|"循环结束后"| S7["取损失最低的 Top-400 置换矩阵求平均并二次指派输出共识 P*"]
```

在 **HK-RR**（深度 384）与 **MALG-MALK**（深度 256）两个基准（各 5 个随机种子）上（图 3E–G）：
- **精度飞跃**：HK-RR 上三者相当（DiffPALM 0.63 vs MP-PDP 0.68 vs MP-EM **0.70**）；但在 MSA Transformer 失灵的 ABC 转运蛋白 MALG-MALK 上，MP-PDP（**0.70**）与 MP-EM（**0.67**）将配对精度较 DiffPALM（**0.31**）翻倍以上（配对 $t$ 检验 $p=0.0004$），带动下游界面接触 P@K 从 **0.02 暴涨至 0.44–0.47**。
- **算力革命**：峰值显存从 DiffPALM 的 **87 GB / 74 GB** 骤降至 **<3 GB**（压缩 >25 倍）；运行时间从 **>18 分钟** 缩短至 MP-PDP **<4 分钟**、MP-EM **~1 分钟**，首次让大规模深度 MSA 旁系配对可在普通消费级硬件上运行。

![c5p01_fig3](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_fig3.png)

## 6. 查询偏置外积：解耦同源寡聚体的亚家族特异界面

![c5p01_mech3](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_mech3.webp)

> [!tip] 原理插图导读
> 上图剖析了 MSA Pairformer 最具生物学洞察力的架构创新——查询偏置外积。传统均匀外积（左上）将 4,096 条混合响应调节蛋白等权平均，导致仅占 12% 的 OmpR 亚家族界面几乎完全丢失（1/19）；查询偏置外积（左下）通过差分点积自注意力为每条同源序列计算归一化权重，在三个亚家族中均诱导出清晰的“双峰权重分布”（右下），仅需在同一混合 MSA 中切换 Query 序列即可将 OmpR 界面接触召回提升 8 倍（1 → 8/19），甚至能识别与 Query 序列一致性低至 9% 的远缘同族成员。

在同源寡聚体（Homo-oligomers）进化中，共享相同单体折叠的大家族常在不同亚家族间分化出截然不同的二聚化界面与化学计量比。作者选取经典的细菌**响应调节蛋白（Response Regulator, PF00072）**家族，从 117,116 条标注序列中经 `hhfilter` 采样构建了包含 **4,096 条序列**的混合 MSA，涵盖三大具有已知晶体二聚结构的亚家族：
- **GerE 亚家族**（PDB: `4E7P`）：2,506 条（占 **61%**，主导群体）；
- **LytTR 亚家族**（PDB: `4CBV`）：1,074 条（占 **26%**）；
- **OmpR 亚家族**（PDB: `1NXS`）：516 条（仅占 **12%**，少数群体）。

作者固定这 4,096 条序列完全不变，**仅将第一行 Query 替换为三个代表性晶体序列**，对比开启与关闭查询偏置的预测差异（图 4A–E）：
1. **差分自注意力实现软聚类**：查询偏置外积将 Query 投影为 $q \in \mathbb{R}^{L\times d_{qk}}$，全序列投影为 $K \in \mathbb{R}^{N\times L\times d_{qk}}$，通过计算**两个点积注意力矩阵之差**（抑制家族共性背景）再归一化得到每序列标量权重 $w_s$，对各序列外积执行加权平均。
2. **少数亚家族信号起死回生**：对于仅占 12% 的 OmpR，关闭查询偏置（均匀加权）仅召回 **1/19** 个界面接触；开启查询偏置后跃升至 **8/19**（提升 8 倍），且全部 **516/516（100%）** OmpR 成员的跨层中位权重均显著高于均匀基线 1.0（Mann-Whitney U, $p<0.05$）。
3. **主导亚家族同样降噪增益**：对于占 61% 的 GerE，查询偏置将界面召回从 **3/23 提升至 5/23**，同时主动压低了 OmpR 与 LytTR 特异界面的假阳性概率；而 MSA Transformer 因架构强制平均，完全无法解析亚家族特异界面。
4. **超越字面序列一致性**：在 GerE 预测中，**81%** 的同族序列获得权重上调，其中包含与 Query 序列一致性低至 **9%** 的极远缘成员——这表明注意力机制捕捉的是隐含在结构与功能位点中的深层进化同源性，而非简单的序列相似度打分。

> [!warning] 查询偏置的工程适用边界
> 论文在 Discussion 中坦诚指出：当预测目标为**整个蛋白质大家族高度保守的全局共性特征**，或 MSA 中所有序列都贡献有效信号时，开启查询偏置可能会因为下调部分序列权重而降低有效比对深度（$N_{\text{eff}}$），反而不一定优于均匀加权。实际工程中应结合注意力权重的双峰性诊断（Bimodality Detection）按需开关。

![c5p01_fig4](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_fig4.png)

## 7. 单体基准突破：111M 挑战规模定律与推理时动态适应

![c5p01_mech5](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_mech5.webp)

> [!tip] 原理插图导读
> 上图总结了 MSA Pairformer 对当前蛋白质大模型“盲目堆参”范式的终极反击。左图清晰呈现了单序列模型的“倒 U 型”权衡悖论（ESM2 从 650M 扩至 15B 时接触精度微升至 0.50，但突变效应预测反而下滑）；MSA Pairformer 以不足 1% 的参数量（111M）独自占据右上角帕累托最优区（P@L = 0.66 → 0.71, Spearman $\rho$ = 0.45）。右图进一步展示了该架构免重训吸收 30 亿 Logan50 序列库与 RFdiffusion+ProteinMPNN 合成 MSA 的独特外推力，以及列内置换扰动所揭示的“实时计算而非参数背题”机制。

### 7.1 打破“接触精度 vs 突变效应”的规模权衡

在 **CASP15**（45 个长度 $<1024$ 蛋白，UniRef30 Feb 2023 构建深度 $\le 512$ 的 MSA，远距接触间隔 $\ge 24$ 残基）与 **ProteinGym**（217 项深度突变扫描替换实验，最大深度 4,096）两大权威单体基准上（图 5A, 5C）：
- **远距接触预测 SOTA**：ESM2 家族随参数扩大缓慢攀升，15B 旗舰版中位 P@L 达到 **0.50**（与 MSA Transformer 持平）；而仅 111M 参数的 MSA Pairformer 一举达到 **0.66**（领先 ESM2-15B 与 MSA Transformer 高达 **16 个百分点**）。
- **零样本突变效应同步登顶**：MSA Pairformer 在 217 项 ProteinGym 基准上取得平均 Spearman $\rho$ = **0.45**，超越 MSA Transformer（5-MSA 集成，领先 4%）以及表现最好的单序列模型 ESM2-650M（领先 8%）。在单序列模型最吃力的**病毒蛋白突变预测**中，MSA Pairformer 达到 $\rho$ = **0.471**，大幅甩开最强单序列模型 ESM2-15B（**0.333**）。

### 7.2 推理时零重训外推：30 亿 Logan50 库与 De Novo 合成 MSA

由于 MSA Pairformer 训练的是“从比对中实时解码共演化规律的算法”而非“死记硬背训练集序列”，它在推理阶段展现出惊人的外推适应力：
1. **接入行星级 Logan50 序列库**：使用 MMseqs2 检索包含 **30 亿条**非人序列的 Logan50 组装库并与 UniRef 比对拼接后（模型权重零更新），CASP15 中位远距 P@L 从 **0.66 跃升至 0.71**，ProteinGym 病毒类突变预测 $\rho$ 从 **0.471 再升至 0.487**。最具戏剧性的案例是蚜虫虫瘿效应蛋白 *Hormaphis cornu* bicycle protein g3873（CASP15 靶标 `T1130`，图 5B）：引入 Logan 序列后，MSA Pairformer 接触精度从几乎为零的 **0.06 飙升至 0.70**（提升 64 个百分点）；相比之下，即便在海量宏基因组数据上预训练过的 ESMC 600M 依然束手无策（P@L = **0.11**）。
2. **完全分布外的 De Novo 合成蛋白**：针对 Minami 等（2023）从头设计的 **8 个自然界不存在的新折叠**，作者用 **RFdiffusion**（15 步局部加噪去噪生成 32 个构象系综）+ **ProteinMPNN**（采样温度 $T=0.4$）构建纯合成 MSA。MSA Pairformer 直接从合成序列共变中准确还原三维接触图，而单序列 ESMC 无法利用合成共演化信息。

### 7.3 机制可解释性：为何 MSA Pairformer 不是在“背题”？

论文在 Discussion 中总结了三项极具启发性的机制扰动实验（详述于在线 Methods S1）：
- **列内氨基酸随机置换（抹除列间协方差）**：打乱每一列内部氨基酸的行顺序后，所有序列的物理共演化耦合彻底消失、不再对应天然折叠。此时 **MSA Transformer 偶尔仍能预测出原蛋白的接触图**——说明它像单序列模型一样部分依赖“从参数中检索记忆”；而 **MSA Pairformer 彻底不再预测原接触图**，证实其预测真正源于对输入 MSA 实时共演化信号的物理计算。
- **三角乘法更新消融**：移除三角更新后，模型无法有效区分直接接触与间接传递相关。
- **列顺序整体打乱**：揭示 MSA Pairformer 在识别长程接触时高度依赖局部序列上下文的正确组织。

![c5p01_fig5](../attachments/Zotero/akiyamaExpandingScopeProtein2026/c5p01_fig5.png)

## 8. 局限性批判与计算蛋白质设计实战启示

> [!warning] 论文自述与红队视角下的四大核心局限
> 1. **对 MSA 质量的刚性依赖**：面对演化极新、几乎无同源序列的孤儿蛋白（Orphan Proteins）、固有无序区（IDRs）以及远缘低质量比对，MSA Pairformer 仍受限于输入比对本身；虽然可通过 RFdiffusion + ProteinMPNN 构造合成 MSA 绕过，但那已依赖先验三维结构。
> 2. **结构重排与非一对一比对盲区**：串联重复（Duplications）、倒位（Inversions）与环状置换（Circular Permutations）破坏了标准 MSA 的逐列一对一对应假设，模型难以直接建模此类复杂进化变异。
> 3. **MP-PDP / MP-EM 配对框架的简化假设**：当前算法假设两条链的 MSA 在同一物种内具有**相同序列数且呈严格一对一配对**，而在真实基因组注释中两条链检出的同源数常不相等；此外，算法尚未在高度保守结合域（界面共演化微弱）、真核远距互作与跨物种互作上得到系统验证。
> 4. **仅聚焦蛋白质序列模态**：模型未显式引入核酸（DNA/RNA）、小分子配体或翻译后修饰模态，尚不能直接替代全原子多模态结构预测器进行复合物三维坐标生成。

### 对基因组工程与计算蛋白质设计的实战迁移价值

- **从头结合体（De Novo Binder）与抗体/纳米抗体界面筛选的新标尺**：在 ParD3-ParE3 基准上，MSA Pairformer 伪似然以 **+21 个百分点**大胜 AlphaFold3 ipSAE。对于天然或半理性设计的蛋白-蛋白界面（例如改造毒素-抗毒素、双组分信号通路正交化、或优化天然效应蛋白结合界面），将 **MSA Pairformer 界面伪似然 + 分类雅可比上位性图** 与 AF3 结构置信度联用，有望大幅降低假阳性率。
- **同源多聚体与构象切换蛋白的 MSA 预处理利器**：在将混合大家族 MSA 送入 AlphaFold-Multimer / AlphaFold3 预测同源寡聚体化学计量比或构象切换（Fold-Switching）状态前，可先用 MSA Pairformer 跑一遍推理，利用**查询偏置注意力的双峰分布**自动筛选并提纯与目标 Query 进化同源的亚家族子集，精准消除“平均化失真”。
- **低算力课题组的范式红利**：111M 参数 + 单卡 10.5 天训练 + <3 GB 显存配对，配合 GPU 加速的毫秒级 MMseqs2 检索，证明了**生物学归纳偏置（双轨 + 三角更新 + 查询偏置）可以彻底击败蛮力参数扩张**。在构建针对特定基因编辑系统（如 CRISPR 效应蛋白、IS110/IS1111 转座酶、抗噬菌体防御系统）的专用进化模型时，MSA Pairformer 架构提供了极佳的开源基座（MIT/Apache 级科研友好生态，权重与 Colab 均已公开）。

## 9. 深度自测题（高阶思考与工程实践）

**问题 1（机制辨析）**：为什么在 MSA 列内随机置换（抹除列间协方差）扰动实验中，MSA Transformer 偶尔仍能输出原始蛋白的接触图，而 MSA Pairformer 会彻底归零？这一现象与 E1 模型在异源 PPI 基准上仅对 4 个高频融合基因复合物有效，共同揭示了哪一类更深层的建模陷阱？

> [!success]- 参考解析
> 两者共同揭示了蛋白质语言模型中的**“参数记忆捷径（Parametric Memorization Shortcut）”**陷阱：
> 1. 当输入 MSA 的列间协方差被列内置换彻底破坏后，任何真正执行“实时共演化计算”的模型都不应再输出原折叠接触图。MSA Transformer 仍能输出部分原接触，说明它在预训练期间把部分高频家族的结构模板与共变统计直接记忆在了前馈权重中，推理时仅凭单列氨基酸保守性（Profile）就能“背出”答案。
> 2. 同理，未对齐检索模型 E1 在 27 个异源复合物上中位 P@K 仅 0.01，唯独在 4 个自然界常以单链融合基因形式存在的复合物上有效，说明它依赖的是训练期记住的融合基因单链统计，而非从推理时提供的同源序列中动态提取跨链耦合。
> 3. MSA Pairformer 通过双轨双向精修（特别是外积 + 三角更新的归纳偏置），迫使网络学习一种**通用的、与具体蛋白身份无关的共演化解码算法**，从而实现向未见过的多聚体、Logan 新序列乃至从头设计合成 MSA 的强零样本泛化。

**问题 2（算法工程）**：在 MP-PDP 与 MP-EM 旁系同源物配对算法中，作者特意在 Potts 代理头输出后执行了两个看似不起眼却至关重要的操作：（a）从主干模型**第 15 层**（而非最后第 22 层）提取 Pair 表征；（b）将 Potts 两体耦合张量中的**链内耦合 $W_{\text{intra}}$ 全部置零**。请分别从表征学习与优化目标的数学角度解释这两步设计的必要性。

> [!success]- 参考解析
> - **（a）选用第 15 层而非第 22 层**：在掩码语言建模（MLM）目标下，神经网络的最后几层（如第 20–22 层）往往高度特化于将隐状态映射回具体位点的氨基酸词表 logits，而中高层（第 12–21 层，其中第 15 层在 500 个 trRosetta 验证集上中位远距 P@L 达到峰值）则保留了最纯净、最强的三维结构与跨残基物理耦合表征。因此，从 $Z_{15}$ 投影得到的 Potts 模型能最忠实地编码真实界面共演化，而非表层序列频次噪声。
> - **（b）掩蔽链内耦合 $W_{\text{intra}} = 0$**：对于拼接后的双链序列 $(x^{(A)}, x^{(B)})$，总负对数伪似然包含链 A 内部、链 B 内部以及跨链 A-B 界面三部分能量项。在物种内调整配对排列时，单条链内部的残基耦合远多于跨链界面耦合（通常多一个数量级）；若不将 $W_{\text{intra}}$ 置零，高幅值的链内能量波动会严重稀释甚至淹没跨链界面的微弱信号，导致优化器（Sinkhorn 梯度或线性指派）失去对跨链配对正确性的灵敏度。置零 $W_{\text{intra}}$ 后，代价矩阵 $C_{ij}$ 的每一分增益都严格对应跨链界面共演化一致性的提升。

**问题 3（前沿应用场景设计）**：假设你正在对一个庞大的细菌双组分系统或未知同源寡聚酶家族开展功能改造与结构预测，手头有 5,000 条混合同源序列，且怀疑目标蛋白属于其中某个仅占 10% 的罕见亚家族（拥有独特的二聚化界面）。请结合本文方法，设计一套完整的计算分析与突变筛选流水线，并说明在哪些环节需要警惕本文方法的潜在失效风险。

> [!success]- 参考解析
> **推荐流水线**：
> 1. **亚家族诊断与 MSA 提纯**：将目标蛋白设为第 1 行 Query，输入全部 5,000 条序列运行开启查询偏置的 MSA Pairformer（最大支持深度远超 MSA Transformer）。提取跨层中位序列注意力权重分布，检验是否呈现显著**双峰分布**；若呈双峰，则筛选权重 $w_s > 1.0$ 的同族子集（可保留远缘至 ~9% 一致性的真实同族成员），并用该提纯 MSA 驱动 AlphaFold3 / AlphaFold-Multimer 预测亚家族特异的同源寡聚体三维结构。
> 2. **界面热点定位与上位性验证**：利用第 15 层接触头识别高置信度（$P > 0.75$）界面残基对，并用**分类雅可比（Categorical Jacobian）**确认界面是否存在强跨链/跨亚基上位性耦合。
> 3. **组合突变体零样本排序**：针对选定的界面热点设计组合突变库，使用 MSA Pairformer 计算掩码边际伪似然进行初筛排序，再与 AF3 结构指标（ipSAE / pLDDT）交叉验证以确定湿实验候选。
>
> **需警惕的失效风险**：
> - 若该特征本身是全家族高度保守的单体折叠核心而非亚家族特异界面，开启查询偏置会不必要地削减有效深度 $N_{\text{eff}}$，此时应关闭查询偏置对照验证；
> - 若目标蛋白存在基因环状置换、结构域重复或大段固有无序区（IDR），标准 MSA 对齐假设失效，需先做结构域切分后再建模；
> - 若涉及异源双组分且缺乏原核操纵子共定位信息（或迁移至真核系统），应改用 **MP-EM** 迭代配对，同时注意预处理物种内两条链拷贝数不相等的情况（当前 MP-EM 假设物种内等拷贝一对一匹配）。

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
