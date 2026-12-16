---
title: Coevolutionary mining of prokaryotic non-coding elements with a genome language
  model
tags:
- Literature/GeneEditing
- 基因组语言模型/原核非编码元件
- 分子计算/共演化挖掘
- 生物信息学/逆转录酶系统
- 结构生物学/RNA二级结构
authors:
- David B. Li
- Garyk Brixi
- Alexandra S. Kim
- Mateus B. Fiamenghi
- Claudia L. Driscoll
- Simone A. Evans
- Alex Gao
- Natalia N. Ivanova
- Nikos C. Kyrpides
- Karl Deisseroth
- Max E. Wilkinson
- Michael A. Fischbach
- Brian L. Hie
journal: ''
year: 2026
published: '2026'
doi: 10.64898/2026.09.22.753630
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: liCoevolutionaryMiningProkaryotic
zotero-key: 5M6N8M6Q
zotero_uri: zotero://select/library/items/5M6N8M6Q
---

# Coevolutionary mining of prokaryotic non-coding elements with a genome language model

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/5M6N8M6Q)
> - **PDF 附件**：[Li 等 - Coevolutionary mining of prokaryotic non-coding elements with a genome language model.pdf](file:///C:/Users/yang/Zotero/storage/EEK632UP/Li%20%E7%AD%89%20-%20Coevolutionary%20mining%20of%20prokaryotic%20non-coding%20elements%20with%20a%20genome%20language%20model.pdf)
> - **Citekey**：`@liCoevolutionaryMiningProkaryotic`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 一句话核心定位
> 本文提出 **Minerva**——一种完全**对齐无关（Alignment-Free）**且**查询无关（Query-Free）**的[[共演化挖掘|coevolutionary mining]]框架。作者基于 6.5 亿参数混合模态[[基因组语言模型|genome language model]] **Minerva-MLM**，通过“高速交互头（78 ms/8k tokens）”与“高分辨分类雅可比指纹”双通路直接从单条基因组序列解码 RNA 碱基配对、重复基序与蛋白接触图谱，在 150 个细菌基因组中预测出数万个未注释多发夹位点，揭示了 Pseudomonadota 中 `TwoAYGGAY` RNA 的 3′ 端假结延伸与高富集反向双联体架构，并在原噬菌体中发现且湿实验验证了 **UG27 逆转录酶系统**依赖三蛋白复合物合成 **50–100 nt 短链 cDNA 发夹**的全新分子机制。

## 1. 核心工程参数速查表

| 维度 | 参数/指标 | 数值与配置 | 备注与来源 |
| :--- | :--- | :--- | :--- |
| **论文元数据** | 标题 / 通讯作者 | *Coevolutionary mining of prokaryotic non-coding elements...* / Michael A. Fischbach, Brian L. Hie | 第一作者 David B. Li, Garyk Brixi（共同一作） |
| **发表信息** | 期刊 / 年份 / DOI | PDF 原文未印（`[背景补充]` bioRxiv, 2026, DOI: `10.64898/2026.09.22.753630`） | Stanford / Arc Institute / JGI / MSKCC |
| **骨干模型** | Minerva-MLM / -8k | **650M 参数**（33 层 × 20 注意力头，隐层维度 1,280，[[旋转位置编码|RoPE]]） | 基于 gLM2 650M 初始化 |
| **上下文窗口** | 训练序列长度 | **4,096 tokens**（~10 kb DNA）；**8,192 tokens**（RoPE 基数 10,000 → 20,000） | 混合模态：小写 DNA + 大写氨基酸 + `<+>`/`<->` |
| **续训语料** | 数据配比与步数 | **1 万亿 tokens**（GlobDB r226 占 75% + OMG 占 25%）；1.2M 步 + 620k 步（8k） | 核苷酸损失权重 **4.16**，氨基酸损失权重 **1.0** |
| **快速通路** | 交互头（Interaction Heads） | 末 2 层（40 头）对称注意力 + 弹性网络逻辑回归；**78 ms / 8,192 tokens** | 正则化 `C=0.01/0.10/0.15`，`L1=1.0/1.0/0.0` |
| **精细通路** | 分类雅可比指纹 | 4 阶耦合张量 `J(L,A,L,A)` 同模态优化；**1.6 hr / 8k**（原版 7.5 hr） | 余弦阈值：RNA **0.35** / 重复 **0.20** / 蛋白 **0.07** |
| **全基因组扫描** | 150 个细菌基因组 | 单张 H100 GPU 耗时 **100 min**（+31 min I/O）；稀疏 H5 存储 **18.3 GB** | 4,096-token 滑窗，步长 2,048（50% 重叠） |
| **结构挖掘产出** | 未注释多发夹位点 | **57,787** 个 ≥2 发夹位点（**69.5% 未注释**，14×）；**9,044** 个 ≥4 发夹位点（**41.1% 未注释**，132×） | 经验 FDR 分别为 **0.07**（≥2）与 **0.008**（≥4） |
| **Case Study I** | TwoAYGGAY 延伸架构 | PGDB 1,324 株中 **1,148 株**检出 **16,086** 匹配；**26.2%** 双联体（**68.4%** 反向发散） | 新增 3 发夹 + 延长基部茎 + 3′ 假结 + 5′ `GMTBT(T)` |
| **Case Study II** | UG27 逆转录酶系统 | **14,118** 去重位点共 **82,314** 个 ncRNA 单元（149/167 nt 主峰，135 nt 无假结） | **5/5** hCom2 系统湿实验验证产生 **50–100 nt ssDNA** |
| **开源仓库** | 代码与模型权重 | GitHub: `https://github.com/garykbrixi/minerva`；Hugging Face: `Minerva-MLM`, `Minerva-MLM-8k` | 含训练、微调与位点预测脚本 |

## 2. 研究背景与物理/工程级直觉

### 2.1 传统同源比对范式的结构性盲区

原核生物基因组编码了大量调控、防御与适应性非编码元件，但微生物组与宏基因组中仍有海量非编码序列处于未注释状态。传统发现管线高度依赖**以蛋白质为中心的同源检索**或基于[[多序列比对|multiple sequence alignment (MSA)]]的统计协变模型（如 Infernal 与 CMfinder）。然而，非编码 RNA（ncRNA）在演化中往往表现为**“二级结构高度保守，但一级序列剧烈分化”**。当同源序列数量不足或序列一致性跌破比对阈值时，构建高质量 MSA 不仅算力开销巨大，且极易漏掉诸如序列极度分化的新颖 RNA 阵列或谱系特异性结构延伸。

> [!tip] 机制直觉类比：高维信道中的奇偶校验矩阵解调
> 若将一段原核基因组视为经过数百万年演化噪声污染的**数字通信码流**，其中具有功能的 RNA 茎环、重复阵列与蛋白折叠核心，相当于码流中携带**远距离奇偶校验约束（Parity Checks）**的耦合位点——任何单点随机突变都会破坏能量稳定性，除非其物理配对位点发生[[补偿突变|compensatory mutations]]。
>
> 传统的 MSA 方法如同先搜集同一本书的数百个手抄本并逐字对齐，再统计哪两列字母总是协同变化；而 **Minerva** 则让一个在万亿级碱基与氨基酸语料上训练的**掩码语言模型**直接充当“全信道盲解调器”。当模型被要求根据上下文重构被遮盖的单个 token 时，它必须在内部权重中隐式重建出全套物理耦合约束：
> - **交互头（Interaction Heads）**相当于在 Transformer 末两层注意力权重中安装**线性频谱探针**，以毫秒级延迟直接读出“哪两个位点之间存在耦合”；
> - **分类雅可比指纹（Categorical Jacobian Fingerprinting）**则相当于对信道施加**全频段单比特脉冲微扰**，通过测量接收端概率分布的响应矩阵形状（例如“4×4 反向互补反对称矩阵”对应 RNA 配对，“4×4 主对角一致矩阵”对应重复基序，“20×20 类 [[Miyazawa-Jernigan 统计势|Miyazawa–Jernigan statistical potential]]”对应蛋白接触），从而在不依赖人工标签的情况下分辨耦合的物理本质。

## 3. Minerva 双通路共演化挖掘架构

### 3.1 混合模态分词与 Minerva-MLM 预训练工程

![c5p07_mech1](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_mech1.jpg)

> [!tip] 原理插图导读
> **机制图 1** 展示了 Minerva 从原始异质序列输入到统一 2D 共演化图谱输出的双通路计算流。左侧为继承自 gLM2 的混合模态分词与 650M 骨干网配置；中间对比了毫秒级“交互头”与精细“分类雅可比指纹”两条特征提取通道；右侧呈现了可同时分辨四类分子信号（RNA 配对、重复基序、蛋白接触、未定义互作）的统一二维矩阵接口。

为了在单次建模中同时保留蛋白质折叠约束与基因间区核苷酸级碱基配对信号，**Minerva-MLM** 保留了 gLM2 的[[混合模态分词|mixed-modality tokenization]]方案：将经 Pyrodigal/Bakta 注释的蛋白编码区（CDS）编码为**大写氨基酸 token**，将基因间区编码为**小写核苷酸 token**，并在基因边界插入 `<+>` 与 `<->` 方向标记（每个基因间区前均冠以 `<+>`）。

在预训练策略上，作者以 gLM2 650M 为起点，在 **GlobDB r226（75%）** 与 **Open MetaGenomic（OMG, 25%）** 混合语料上继续预训练了 **1 万亿 tokens**（120 万步，上下文 4,096 tokens），随后将 RoPE 基数从 10,000 提升至 20,000 并扩展至 8,192 tokens（额外训练 62 万步，即 **Minerva-MLM-8k**）。一个关键的工程发现是**跨模态损失均衡**：理论上氨基酸（词表 20）与核苷酸（词表 4）的均匀交叉熵基线比值为 $\ln(20)/\ln(4) \approx 2.16$，但实验中 2.16 的权重仍会导致核苷酸验证损失停滞甚至上升；作者最终将预训练阶段的核苷酸损失权重经验性上调至 **4.16**（微调阶段仍回落至 2.16），成功同步压低了基因间区困惑度。

### 3.2 双通路提取：速度与通用性的正交权衡

Minerva 提供了两种互补的共演化矩阵提取方法（**Fig. 1A, D–F**）：

1. **交互头（Interaction Heads）——全基因组高速扫描引擎**：
   在单次前向传播中提取模型**最后 2 层（40 个）对称化注意力头**，针对三类互作分别拟合轻量级[[弹性网络逻辑回归|elastic-net logistic regression]]探针（蛋白接触 `C=0.01, L1=1.0`；RNA 配对 `C=0.10, L1=1.0`；重复基序 `C=0.15, L1=0.0`）。尽管使用最后 6 层可略微提升精度（fig. S7A），但提取更多层注意力矩阵会禁用 FlashAttention 核并推高显存，因此默认采用末 2 层配置。在 8,192 tokens 长度下，交互头均摊推理耗时仅 **78 ms/序列**。
2. **分类雅可比指纹（Categorical Jacobian Fingerprinting）——无监督机制解析器**：
   通过系统性地将序列每个位置 $i$ 替换为其他同类模态 token 并记录位置 $j$ 的输出 logit 变化，构建四阶耦合张量 $J \in \mathbb{R}^{L \times A \times L \times A}$（其中 $A=24$：4 碱基 + 20 氨基酸）。与既往工作直接取 Frobenius 范数压扁为标量不同，Minerva 保留了 $(4 \times 4)$ 或 $(20 \times 20)$ 的**局部依赖矩阵内部拓扑**，将其与训练集聚类得到的参考指纹计算余弦相似度，从而按阈值（RNA $\ge 0.35$，重复 $\ge 0.20$，蛋白 $\ge 0.07$）将互作精确分流至对应通道，未达阈值但高于背景的信号则归入“other”通道以供探索。作者同时通过**批量化微扰、同模态限制替换**（20% 核苷酸 + 80% 氨基酸序列仅需约 $15.8L$ 次替换）及**即时 CPU 卸载**三项优化，将 8,192 tokens 序列的雅可比计算时间从原版 **7.5 小时**压缩至 **1.6 小时**（掩码模式进一步降至 **10 分钟**）。

![c5p07_fig1](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig1.png)

### 3.3 基准测试性能与基因组上下文鲁棒性

在三大基准（39 个/30 个保留重复基序位点、646 个保留 Rfam 细菌 ncRNA 家族、95 个保留 PDB 原核蛋白单体）上，交互头与雅可比指纹全面超越了既往标量雅可比方法（**Fig. 1E**）。值得注意的是**专才模型与通才模型的上下文边界对比**：
- **蛋白单体接触**：专用的 ESM-2 650M 仍优于 Minerva-MLM。
- **RNA 碱基配对**：即便在最有利于 RNA 专用模型 RiNALMo 的“剥离侧翼 DNA、给出精确已知边界与双链最优方向”条件下，Minerva-MLM 交互头依然在 **超过 84% 的 Rfam 家族**上击败 RiNALMo；而一旦把 RNA 放回真实的天然基因组上下文（两侧各加 500–2,000 bp 侧翼序列），**RiNALMo 性能大幅塌缩，Minerva-MLM 反而略有提升**（fig. S11C），证明了多模态上下文建模在真实基因组挖掘中的决定性优势。

> [!warning] 工程实践避坑：语言模型损失不能作为结构置信度代理
> 作者在 Supplementary Text 与 fig. S11D–E 中明确检验了交叉熵损失与交互预测质量的关系，结果证实：**序列级的语言模型交叉熵损失与 Rfam 碱基配对 AUPRC 完全不相关（$r = -0.002, p = 0.96$）**。低困惑度并不代表高结构可信度，筛选候选位点必须依赖交互头的激活强度与多发夹几何拓扑，而非 MLM loss。

## 4. 两阶段工作流与密码子周期性涌现

```mermaid
flowchart LR
    A["待扫原核基因组 (GenBank/Fasta)"] --> B["混合模态分词 (4096 tokens 滑窗, 50% 重叠)"]
    B --> C["Stage 1: 基础 Minerva-MLM 交互头全扫 (78 ms/序列)"]
    C --> D["一维轨迹汇总 & UMAP 嵌入聚类"]
    D --> E{"发现异常信号?"}
    E -- "高碱基配对 / 多发夹 / 重复富集" --> F["Stage 2: 收集同源位点 (10–200 个即可)"]
    E -- "错分词区域出现 3-nt 周期性" --> G["向上游延伸至同框 ATG 修复完整 ORF"]
    F --> H["Rank-1 LoRA / 全参数家族微调 (T4 GPU 兼容)"]
    H --> I["对比基座与微调图谱: 解析假结 + 保留侧翼重复"]
```

![c5p07_mech2](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_mech2.jpg)

> [!tip] 原理插图导读
> **机制图 2** 解析了 Minerva 在实际科研管线中的两项高价值特性：左侧展示如何通过极少量的同源序列微调（DRT2 仅需 200 个位点）及极低显存占用的 Rank-1 LoRA（仅 3.7 GB 显存）解锁基础模型漏掉的复杂假结；右侧揭示了语言模型在完全无监督的情况下自发涌现出的“每 3 碱基密码子周期性”物理表征及其在基因组注释纠错中的直接应用。

### 4.1 家族微调解锁 DRT2 假结与极低显存工程可行性

为了验证模型在特定复杂系统上的精修能力，作者选取了近期解析冷冻电镜结构（PDB 9C0I / 9C0J）的细菌抗噬菌体防御系统 **DRT2**（由 Unknown Group 2 逆转录酶与编码隐藏串联重复 ORF 的 ncRNA 组成，**Fig. 2B**）。基础版 Minerva-MLM 虽能预测 DRT2 ncRNA 的多个发夹，却遗漏了 3′ 端关键的**假结（Pseudoknot）**；而在 13,034 个 DRT2 同源位点（实际上仅需 **200 个位点**即可浮现，fig. S13）上进行家族微调后，交互头与雅可比指纹均清晰恢复了该假结（**Fig. 2C–E**）。

![c5p07_fig2](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig2.png)

从工程部署角度看（**fig. S12**），全量微调需 **17.6 GB** 峰值显存（超出 16 GB Tesla T4 上限），而采用 **Rank-1 LoRA**（batch size = 1）可将显存压低至 **3.7 GB**（batch size = 8 为 10.7 GB），在免费的 Google Colab T4 GPU 上跑 2,000 步仅需 **1.9 小时**（12 小时免费额度可完成约 12k 步），使得小实验室也能在单卡消费级环境中完成家族级精修。但需要注意，微调会在锐化 RNA 二级结构信号的同时**衰减侧翼重复与 ORF 信号**，因此工程上必须保留基础模型图谱进行双图对照。

![c5p07_sfig12](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_sfig12.png)

### 4.2 零监督密码子周期性涌现与注释错误修复

在观测 DRT2 隐藏 ORF 以及因 Bakta/mettannotator 注释遗漏而被错误分词为小写 DNA token 的蛋白编码区时，Minerva-MLM 基础模型的蛋白共演化头与雅可比矩阵自发呈现出一系列**间隔严格为 3 个核苷酸的斜向网格线**（**Fig. 2C, E, F**）。这一信号并非来自任何显式密码子监督标签，而是预训练阶段密码子简并性与氨基酸共演化约束自然耦合的结果。在 *Akkermansia muciniphila*、*Eggerthella lenta* 与 *Pseudomonas fluorescens* SBW25 中，作者沿着该 3-nt 周期性信号向上游延伸至最近的无终止密码子同框 `ATG`，成功恢复出与 RefSeq 数据库 **100% BLASTp 一致**的全长蛋白。

## 5. 全基因组尺度扫描：150 个细菌基因组中的暗物质图谱

作者选取了 **150 个细菌基因组**（包含 116 株 hCom2 人类肠道菌群、25 株病原体/特定管制菌株及 9 株模式生物），以 4,096 tokens 滑窗（步长 2,048 tokens）在单张 NVIDIA H100 GPU 上运行交互头全扫，仅耗时 **100 分钟**（外加 31 分钟 H5 写入），稀疏存储体积仅 **18.3 GB**（相当于保留编码区接触的 6%，**Fig. 3A**）。

![c5p07_fig3](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig3.png)

全基因组统计结果验证了 Minerva 的跨系统召回与去噪能力（**Fig. 3B–E**）：
- **已知元件精准富集**：CRISPR 阵列在重复基序通道信号最强，rRNA 在碱基配对通道信号最高，tRNA 簇则在双通道同时富集；同时，转座酶等核酸互作蛋白的侧翼基因间区也显著富集结构信号（fig. S14）。
- **海量未注释结构暗物质**：以“50 nt 内存在至少 2 个相邻发夹（每个茎 $\ge 5$ bp，交互得分 $>0.9$）”为阈值，Minerva 共预测出 **57,787 个多发夹位点**，其中 **40,175 个（69.5%）位于现有注释之外**（相对成分匹配 HMM 空模型富集 **14 倍**，经验 **FDR = 0.07**）；将阈值收紧至 $\ge 4$ 个发夹时，仍检出 **9,044 个复杂位点**，其中 **41.1% 未被注释**（富集 **132 倍**，经验 **FDR = 0.008**）。

## 6. 深度案例一：Pseudomonadota TwoAYGGAY RNA 的结构延伸与双联体架构

![c5p07_mech3](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_mech3.jpg)

> [!tip] 原理插图导读
> **机制图 3** 总结了 Minerva 对经典 Rfam 家族 `TwoAYGGAY`（RF01731）认知的三重改写：结构上从“双发夹”延伸至“五发夹+延长基部茎+3′假结”；侧翼上揭示了上游 5–6 nt 简并重复与下游 Group I/III REP 阵列的固定耦合；基因组拓扑上证明了其在 2 kb 内以 68.4% 比例形成反向发散双联体。

在 150 个基因组的扫描结果中，含 `TwoAYGGAY`（RF01731）匹配的基因间区脱颖而出：在 *P. fluorescens* SBW25 中，其碱基配对信号富集 **10.6 倍**，重复基序信号富集 **13.6 倍**（在其他基因组中分别为 10.9 倍与 3.7 倍）。交互头图谱揭示（**Fig. 4A–D**）：
1. **3′ 端大规模结构延伸**：经典 Rfam 模型仅覆盖两个末端环含 `AYGGAY` 基序的发夹；Minerva 预测其下游紧接**3 个额外发夹、一段延长的共同基部茎区以及一个 3′ 端假结**。扩展后的[[协变模型|covariance model (CM)]]扫描 Pseudomonadota 揭示，该延伸架构高度集中于**假单胞菌门（Pseudomonadota）**，而在厚壁菌门（Bacillota）中则缺失该延伸、转而采用单一延长基部茎构型（**Fig. 4I**，figs. S26–S29）。
2. **双层侧翼重复耦合**：5′ 上游 200 bp 内高度富集 5–6 nt 的简并串联重复序列 `GMTBT(T)`（均值 **6.18 拷贝** vs 随机背景 2.84 拷贝，部分位点超 30 拷贝），且具有严格的方向与相位一致性（**Fig. 4G–H**）；3′ 下游则常伴随 100–200 nt 长重复序列——SBW25 中**全部 11 个串联 Group I/III REP 阵列**均精准锚定于 `TwoAYGGAY` 下游固定位置。
3. **反向发散双联体与可移动性假说**：用扩展 CM 扫描 Pseudomonas Genome Database（PGDB）1,324 株完整基因组，在 **1,148 株**中检出 **16,086 个匹配**（*P. aeruginosa* 群中位数仅 1 拷贝，其余群中位数 11–23 拷贝，最高达 202 拷贝，**Fig. 4E**）。在 2 kb 邻近窗口内分析 12,076 个位点发现，**26.2% 以双联体（Doublets）形式存在**（显著富集，$p < 10^{-4}$），且双联体中 **68.4% 为反向发散排布（Divergent）**（随机期望 25%，富集 2.7 倍，$\chi^2 = 3263.4, p < 10^{-300}$），中位间距 **249 bp**（IQR 163–312 bp，**Fig. 4F**）。这种反向发散双联体与不对称侧翼重复的组合，极似非自主可移动元件 **REPIN**，提示该家族可能兼具**多价 Csr/Rsm 转录后调控海绵**与可移动扩张的双重属性。

![c5p07_fig4](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig4.png)

## 7. 深度案例二：噬菌体源 UG27 逆转录酶系统与短链 cDNA 发夹

### 7.1 计算发现：三蛋白复合物与序列分化但结构保守的 ncRNA 阵列

![c5p07_mech4](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_mech4.jpg)

> [!tip] 原理插图导读
> **机制图 4** 描绘了原生噬菌体编码的 UG27 系统的完整分子拼图：左栏展示跨越四大病毒/宏基因组数据库的 8.2 万余个 ncRNA 单元的拷贝数与三峰长度分布；中栏呈现 AlphaFold3 预测的 RT–sORF–bORF 紧密三聚体复合物（iPTM = 0.73）；右栏剖析了由两段短保守基序精确定界中央发夹的单单元二级结构与 3′ 假结。

在 hCom2 菌群的 5 个整合原噬菌体位点中，Minerva 发现 **UG27 逆转录酶（Class 2 Unknown Group RT）**相关基因间区呈现出 **11.3 倍重复基序富集**与 **6.5 倍碱基配对富集**（**Fig. 5A**）。传统序列 dotplot 因序列高度分化而无法识别出规律（**Fig. 5B**），但 Minerva 交互头清晰勾勒出由多个约 150 nt 单元串联而成的结构阵列；仅用 **10 个 UG27 位点（约 60 个单元）**和 **Rank-1 LoRA** 微调，便足以解析出每个单元基部的小发夹与 **3′ 端假结**（fig. S32）。

![c5p07_fig5](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig5.png)

基于 Minerva 引导构建的两套协变模型（含假结与无假结亚型）横扫 MetaVR、JGI IMG、UHGV 与 CGVR 四大数据库，在 **14,118 个去重 UG27 位点**中鉴定出 **82,314 个 ncRNA 单元**（**Fig. 5E**）：
- **长度三峰分布与模块化演化**：单元长度集中于 **149 nt** 与 **167 nt**，另有约 **135 nt** 的无假结亚型。近缘噬菌体基因组对比显示，阵列通过**单个 ncRNA 单元的获得或丢失**动态演化（fig. S35）。
- **核心催化与边界基序**：尽管一级序列高度分化，协变对齐锁定了一个被**不对称内环**打断的中央主发夹，内环两侧存在两段极短的保守基序：**`AUCNNNNNNNUANAG`** 与 **`UUYA`**（**Fig. 5C–D**）。
- **AlphaFold3 三聚体复合物预测**：UG27 系统编码逆转录酶（RT，含 Pfam PF00078 与 retron 保守域 cd01646）、小辅助蛋白（sORF）与大辅助蛋白（bORF）（后两者均无任何已知 InterPro 结构域，**Fig. 5F**，fig. S30）。利用 2,211 个去重共定位位点构建定制配对 MSA 后，AlphaFold3 高置信度预测三者形成紧密互作的三蛋白复合物（*B. coprophilus* 界面评分 **iPTM = 0.73**，fig. S33）。系统发育树显示 481 个 90% 一致性 RT 聚类主要感染**拟杆菌门（Bacteroidota）**与**厚壁菌门（Bacillota）**（**Fig. 5G**，**fig. S34**）。

![c5p07_sfig34](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_sfig34.png)

### 7.2 湿实验验证：依赖三蛋白的 50–100 nt 短链 cDNA 发夹合成

```mermaid
flowchart TD
    A["5 株 hCom2 菌株克隆 UG27 系统至 T7 质粒"] --> B["E. coli BL21(DE3) 诱导表达 16 h"]
    B --> C["改良乙醇沉淀小提富集短链 ssDNA"]
    C --> D["10% TBE-Urea 变性 PAGE 验证"]
    D --> E{"遗传突变对照"}
    E -- "WT (5/5 全部阳性)" --> F["检出 50–100 nt 离散 ssDNA 条带"]
    E -- "RT YSDD→YSAA / ΔbORF / ΔsORF" --> G["cDNA 产物完全消失"]
    F --> H["TdT 加尾 (dCTP/dATP) + Klenow + 链特异性 NGS"]
    H --> I["负链覆盖峰值精准对齐每个 ncRNA 中央发夹 (AUC 起始 → UUYA 终止)"]
```

![c5p07_mech5](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_mech5.jpg)

> [!tip] 原理插图导读
> **机制图 5** 完整还原了 UG27 系统的湿实验验证闭环：不同于其他 Class 2 UG RT 合成长串联多聚 cDNA，UG27 利用三蛋白全酶将阵列中的每一个 ncRNA 单元的中央发夹逆转录为 50–100 nt 的独立短链 ssDNA 发夹产物，且起始与终止位点与 Minerva 发现的不对称内环保守基序严丝合缝。

既往已知的其他 Class 2 Unknown Group RT（如 DRT2）通常以滚环或模板切换方式合成长串联多聚 cDNA。然而，当作者将 5 个进化分散的 hCom2 UG27 系统克隆入 *E. coli* BL21(DE3) 并通过改良乙醇小提法捕获 ssDNA 时（**Fig. 6A–B**，fig. S37），10% 变性 TBE-Urea PAGE 令人意外地显示：**全部 5 个 WT 系统均高丰度合成 50–100 nt 的离散短链 ssDNA**！

![c5p07_fig6](../attachments/Zotero/liCoevolutionaryMiningProkaryotic/c5p07_fig6.png)

一系列严谨的遗传学与链特异性测序实验锁定了其生化机制（**Fig. 6C–I**，figs. S38–S40）：
1. **三蛋白全酶缺一不可**：将 RT 催化基序 `YSDD` 突变为 `YSAA`，或在 *B. sp. 2-1-16* 与 *B. hansenii* 系统中分别敲除 `bORF`（$\Delta\text{bORF}$）或 `sORF`（$\Delta\text{sORF}$），**均完全消除了 cDNA 产物**（**Fig. 6B, G, H**）。
2. **精准对应 Minerva 预测基序的逆转录边界**：利用 TdT（分别加 dCTP 或 dATP 尾以消歧 3′ 端）结合 Klenow（5′ 端加 A 标记）进行链特异性测序（以 *E. coli* 内源 Ec86 retron 作为 ssDNA 捕获阳性内参，fig. S39），负链测序峰值精确覆盖阵列中每个 ncRNA 单元的中央发夹——**逆转录起始于 `AUCNNNNNNNUANAG` 基序中的 `AUC`，终止于对侧 `UUYA` 基序之后**（**Fig. 6C–E**）。
3. **多样化的单链 DNA 发夹产物**：ViennaRNA（DNA 热力学参数）折叠预测这些 cDNA 形成带有可变凸起与内环的发夹（**Fig. 6F**）。尽管尚未在噬菌体或宿主基因组中发现明显互补靶标，但这种**“序列高度多样、阵列单元可模块化增减”**的生化输出，暗示 UG27 可能代表一类全新的可重编程核酸或蛋白结合支架系统。

## 8. 方法学局限性、工程启示与展望

| 维度 | 当前局限性 | 工程规避与未来演进方向 |
| :--- | :--- | :--- |
| **上下文跨度** | 4k/8k tokens（~10–20 kb）限制了超长程基因组互作检测 | 延长双向基因组 LM 上下文窗口，优化长程 RoPE 外推 |
| **编码区遮蔽** | CDS 被分词为氨基酸 token，无法同步识别内嵌其中的核苷酸级 RNA 结构 | 探索双通道并行分词或全核苷酸细粒度混合表征 |
| **蛋白精度差距** | 单体蛋白接触预测仍逊于专用蛋白模型 ESM-2；RNA–蛋白跨模态互作仍难直接预测 | 结合 AlphaFold3 协同建模或引入跨模态对比微调 |
| **微调信号权衡** | 家族微调强化二级结构的同时会削弱侧翼重复与 ORF 信号 | 工程上必须保存并联合比对“基础模型”与“微调模型”双图谱 |

> [!example]- 工程落地复现清单（基于开源仓库 `garykbrixi/minerva`）
> 1. **环境配置**：全基因组扫描建议使用单张 H100 GPU（150 基因组约 100 min，需预留 ~20 GB 稀疏 H5 存储）；若仅针对特定候选家族精修假结，可直接在 **16 GB T4 GPU** 上使用 **Rank-1 LoRA**（batch size = 1 仅占 **3.7 GB** 显存，2,000 步约 1.9 h）。
> 2. **提取策略选择**：全基因组初筛严格采用**末 2 层交互头**（78 ms/8k）；对高优先级位点进行深度机制剖析或寻找未定义耦合类型时，再调用**同模态优化版分类雅可比指纹**（1.6 hr/8k）。
> 3. **阈值与过滤**：多发夹挖掘推荐 `茎长 >= 5 bp`、`间距 <= 50 nt`、`碱基配对得分 > 0.9`；切勿使用 MLM cross-entropy loss 作为交互可信度过滤指标。

## 9. 深度自测与工程思考题

1. **为什么在真实基因组上下文（侧翼加入 500–2,000 bp）中，专门的 RNA 语言模型 RiNALMo 的碱基配对预测性能大幅下降，而通用基因组模型 Minerva-MLM 反而略有提升？这一现象对我们设计基因编辑元件挖掘管线有何启示？**

> [!success]- 参考解析
> RiNALMo 是在孤立、边界清晰且按 Rfam 统一正链方向排列的纯 RNA 序列上训练的，它依赖人工预先切分好的 RNA 边界和链方向先验；一旦置入包含编码区、启动子与侧翼非编码 DNA 的天然基因组上下文，大量非 RNA 噪声序列会严重干扰其注意力分配。相反，Minerva-MLM 在预训练阶段（GlobDB + OMG）直接见过了完整的混杂基因组片段，并通过混合模态分词（大写氨基酸 + 小写 DNA + `<+>`/`<->`）天然学会了区分编码区与非编码结构边界，侧翼基因上下文反而为其提供了进化与共定位语境。**工程启示**：在从宏基因组从头挖掘未知 ncRNA（如引导 RNA、retron 模板或核酶）时，切忌在未知边界前强行用纯 RNA 模型做孤立窗口打分，应优先使用上下文感知的混合模态基因组语言模型完成边界定位，再转入专用结构精修。

2. **Minerva 论文在预训练阶段将核苷酸损失权重从理论平衡值 $\ln(20)/\ln(4) \approx 2.16$ 经验性地提高到 $4.16$，而在家族微调阶段又改回 $2.16$。请从信息论与优化动力学角度分析这一权重切换的合理性。**

> [!success]- 参考解析
> 在预训练阶段，基因组中蛋白编码区通常占主导比例，且 20 种氨基酸的词表熵远高于 4 种核苷酸；若仅使用理论均匀基线比值 2.16，模型梯度仍会被大量蛋白 token 主导，导致模型通过“偷懒”优先拟合氨基酸统计规律来压低总损失，从而使稀缺的基因间区核苷酸损失陷入平台期甚至反弹。上调至 4.16 强迫骨干网在表征空间中为非编码 DNA 分配足够的容量。而在进入家族微调阶段时，训练样本已聚焦于高度同源的目标位点（且数据量小得多，如 10–200 个位点），此时恢复 2.16 的自然信息熵比值可以防止模型对基因间区背景噪声过拟合，同时避免过度扭曲已学到的蛋白共演化表征。

3. **假如你正在构建一个自动化挖掘新型“逆转录酶 + ncRNA 阵列”防御系统的生信管线，结合 Minerva 对 UG27 的发现与工程权衡，你会如何设计“从计算预测到湿实验验证”的闭环筛选漏斗？**

> [!success]- 参考解析
> （1）**全扫粗筛**：用基础版 Minerva-MLM 末 2 层交互头对宏基因组/原噬菌体库进行滑窗扫描，寻找“附近存在未知或分歧 RT/核酸酶，且基因间区同时高富集重复基序与碱基配对信号”的位点；（2）**双图精修**：收集 ≥10–100 个同源位点，用 Rank-1 LoRA 微调 Minerva-MLM，结合交互头与雅可比指纹解析单单元的假结与不对称内环，并利用“基础图谱 vs 微调图谱”对比保留单元间重复边界，据此构建协变模型（CM）扩搜全库；（3）**结构与复合物验证**：对伴随的无结构域小 ORF（如 sORF/bORF）构建定制配对 MSA 并运行 AlphaFold3 评估三聚体 iPTM；（4）**湿实验捕获优化**：鉴于 UG27 产生的是 50–100 nt 短 ssDNA 而非长串联 cDNA，常规质粒小提会丢失小片段，必须在中和后加入 **2 倍体积 100% 乙醇**增强硅胶柱对短 ssDNA 的捕获，并采用 **dCTP/dATP 双路 TdT 加尾链特异性测序**（辅以内源 Ec86 retron 作内参）精确定位逆转录起止边界。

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
