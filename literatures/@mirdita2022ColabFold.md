---
title: "ColabFold: making protein folding accessible to all"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 结构预测
  - ColabFold
  - MMseqs2
  - 复合物建模
authors:
  - "Milot Mirdita"
  - "Konstantin Schütze"
  - "Yoshitaka Moriwaki"
  - "Lim Heo"
  - "Sergey Ovchinnikov"
  - "Martin Steinegger"
journal: "Nature Methods"
year: 2022
published: "2022-05-30"
doi: "10.1038/s41592-022-01488-1"
status: "精读完成"
related:
  - "[[@jumper2021Highly]]"
  - "[[@baek2021Accurate]]"
  - "[[@liu2023Enhancing]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: mirdita2022ColabFold
zotero-key: BIN8QJVJ
zotero_uri: zotero://select/library/items/BIN8QJVJ
---

# ColabFold: making protein folding accessible to all — `ColabFold`：基于 MMseqs2 极速同源检索的普惠化高通量蛋白结构与复合物预测平台

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/BIN8QJVJ)
> - **PDF 附件**：[BIN8QJVJ.pdf](zotero://open-pdf/library/items/7J4CXX4T)
> - **核心元数据**：*Nature Methods* 19, 679–682 (2022-06; online 2022-05-30) · DOI: `10.1038/s41592-022-01488-1` · 开源仓库：[sokrypton/ColabFold](https://github.com/sokrypton/ColabFold) & [localcolabfold](https://github.com/YoshitakaMo/localcolabfold) · 环境序列库：[colabfold.mmseqs.com](https://colabfold.mmseqs.com)
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（`MMseqs2` 极速 MSA 构建 × 精简冗余宏基因组库 `ColabFoldDB` × JAX 编译复用与 `pLDDT` 早停加速 × 从头设计蛋白多轮循环调优接口）

---

> [!abstract] 核心速览（Executive Summary）
> **ColabFold**（Mirdita, Ovchinnikov, Steinegger 等，*Nature Methods* 2022）并非重新训练了一个全新的结构预测神经网络，而是对 AlphaFold2、AlphaFold-Multimer 与 RoseTTAFold 的**上游同源检索引擎、环境宏基因组数据库与下游神经网络推理工程栈**进行了系统级重构。其三大核心突破为：
> 1. **40–60 倍同源检索加速**：用 **MMseqs2** 级联轮廓检索 + `vmtouch` 内存预计算索引 + **三阶段多样性感知过滤器（Diversity-Aware Filter）**替代原版 JackHMMER/HHblits，单蛋白整体预测（MSA + 推理）平均提速 **5 倍**，CASP14 自由建模（FM）靶点平均 TM-score 达 **0.826**（原版 AlphaFold2 为 0.79）。
> 2. **轻量化与扩容并重的数据库工程**：将 2.5B 序列的 BFD + MGnify 聚类去冗余为 **513M 序列（84 GB 内存）**的 `BFD/MGnify`，并进一步整合真核生物与噬菌体/病毒宏基因组构建 **ColabFoldDB**（2.09 亿代表序列 / 7.39 亿成员序列），显著提升低同源（Pfam 成员 $<30$）蛋白的 MSA 多样性。
> 3. **复合物建模与 ~90 倍批量预测加速**：结合 **Paired + Unpaired MSA 块对角拼接**、**Residue-Index 偏置（$>32$）**与 AlphaFold-Multimer，在 ClusPro 基准上追平官方表现；并通过**单模型编译权重复用、升序长度分桶 +10% 填充（`make_fixed_size`）规避 JAX 重编译、动态 Early-Stopping（$\text{pLDDT} \ge 85$）**，在单张 Nvidia Titan RTX 上仅用 **48 小时**完成詹氏甲烷球菌（*Methanocaldococcus jannaschii*）全蛋白质组 **1,762 个蛋白**的结构预测（较 AlphaFold2 的 $\approx 4,200$ 小时提速约 **90 倍**）。

---

## 一、 文献元数据与研究背景

### 1.1 文献档案与开源生态

| 信息维度 | 文献精确记录 |
| :--- | :--- |
| **论文标题** | ColabFold: making protein folding accessible to all |
| **共同第一/通讯作者** | Milot Mirdita（马普多学科科学研究所）、Sergey Ovchinnikov（哈佛大学）、Martin Steinegger（首尔国立大学） |
| **其他作者** | Konstantin Schütze（SNU）、Yoshitaka Moriwaki（东京大学）、Lim Heo（密歇根州立大学） |
| **发表期刊与栏目** | *Nature Methods*, Vol. 19, June 2022, pp. 679–682（Brief Communication） |
| **时间线** | 投稿 2021-10-29；接收 2022-04-11；在线发表 2022-05-30 |
| **DOI** | `10.1038/s41592-022-01488-1` |
| **主代码库（MIT）** | `https://github.com/sokrypton/ColabFold`（论文开发版：`konstin/ColabFold`） |
| **本地命令行版** | LocalColabFold：`https://github.com/YoshitakaMo/localcolabfold` |
| **服务端与检索引擎（GPLv3）** | `https://github.com/soedinglab/mmseqs2-app`；MMseqs2（版本 `edb822`）：`https://mmseqs.com` |
| **数据库发布（CC-BY-SA 4.0）** | `https://colabfold.mmseqs.com` |

### 1.2 领域痛点：为什么原版 AlphaFold2 难以普及？

AlphaFold2 在 CASP14 中取得了 **92.4%** 的中位 GDT\_TS 精度，RoseTTAFold 独立复现并拓展了三轨网络架构，随后 AlphaFold-Multimer 进一步实现了蛋白质复合物的端到端预测。然而，普通湿实验与中小计算课题组在落地部署时面临两座难以逾越的大山：

1. **MSA 生成的存储与算力黑洞**：为了构建足够深且多样化的多序列比对（MSA），原版 AlphaFold2 依赖基于轮廓隐马尔可夫模型（Profile HMM）的 **HMMer（JackHMMER）** 与 **HHblits**，在包含数十亿条宏基因组/转录组蛋白的参考库与环境库（UniRef90、BFD、MGnify 等）中进行搜索。仅数据库硬盘空间就超过 **2 TB**，单条蛋白的同源检索往往耗时**数小时**。对于长度 $\sim 1,000$ 残基以内的常见蛋白，**MSA 生成时间完全主导了端到端总耗时**。
2. **高显存 GPU 门槛与早期云端方案的妥协**：深度神经网络推理需要大显存 GPU；虽然 DeepMind 团队同期推出了基于 Google Colaboratory 的 **AlphaFold-Colab**（Tunyasuvunakool et al., 2021），但其采用 HMMer（8 线程）检索 UniRef90 与缩小 8 倍的环境数据库（small BFD + MGnify 2019\_05），结果是**既牺牲了预测精度（CASP14 FM 均值跌至 0.744），检索耗时依然漫长**。

> [!info] 蛋白质设计干实验视角下的 ColabFold 战略价值 `[背景补充]`
> 在现代从头蛋白质设计（*de novo* protein design）工作流（如 RFdiffusion / ProteinMPNN 后的干实验自洽性验证 `scRMSD` / `pLDDT` / `ipAE` 过滤）中，研究人员动辄需要对成百上千条候选序列进行高通量结构回折与复合物打分。ColabFold 通过将 MSA 检索与批量推理加速近两个数量级，直接把结构预测从“重型集群任务”变成了“单卡工作站/免费 Colab 的日常过滤筛子”。

---

## 二、 全文图表索引与总体架构解剖

### 2.1 全文图表全景索引

本篇 *Nature Methods* Brief Communication 的 PDF 全文共 10 页（正文 4 页 + 在线 Methods 3 页 + Nature Research Reporting Summary 3 页），正文包含 **2 张主图（Fig. 1–2）**；原文提及的 **Supplementary Figs. 1–6** 与 **Supplementary Table 1** 属于期刊在线补充材料，未打包在本 PDF 中（下文对其在正文与 Methods 中披露的定量结论予以精确摘录，未披露的图内原始数值标注“原文未报告”）。

| 图表编号 | 所在页码 | 核心内容与科学结论 | 对应本地资产路径 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | Page 2 (p. 680) | ColabFold 端到端系统架构：Web/CLI 接口、MMseqs2 3 轮迭代检索、单体 vs. 复合物 MSA 特征构建、pLDDT/PAE/序列覆盖度可视化 | `assets/fig1_colabfold_schematic.webp` |
| **Fig. 2** | Page 3 (p. 681) | 四大核心基准测试：CASP14 91 结构域 TM-score（a）、单序列 MSA vs. 推理耗时分解（b）、ClusPro 17 复合物 DockQ（c）、*M. jannaschii* 全蛋白组批处理耗时（d） | `assets/fig2_benchmark_comparison.webp` |
| **自制原理图 1** | — | 传统 JackHMMER/HHblits vs. ColabFold MMseqs2 k-mer 预过滤 + 聚类库 + 三阶段多样性过滤 40–60× 加速对比 | `assets/custom_01_mmseqs2_pipeline.webp` |
| **自制原理图 2** | — | 复合物预测中 Paired MSA（同物种直系同源配对）+ Unpaired MSA 块对角拼接矩阵与 Residue-Index 偏置原理 | `assets/custom_02_paired_unpaired_msa.webp` |
| **自制原理图 3** | — | 干实验工程优化：长度升序分桶 +10% 填充（规避 JAX 重编译）、权重复用与动态 Early-Stopping 机制 | `assets/custom_03_batch_early_stopping.webp` |

### 2.2 Fig. 1 逐 Panel 深度解剖：ColabFold 三大组件与交互工作流

![Fig. 1 | ColabFold 系统架构示意图](../attachments/Zotero/mirdita2022ColabFold/fig1_colabfold_schematic.webp)

ColabFold 在软件工程上被解耦为**三大模块**：① 远程/本地 **MMseqs2 同源检索服务器**；② 负责与服务器通信、构造单体/复合物输入特征并绘制结果图的 **Python 核心库与命令行工具**；③ 面向不同用户的 **4 个主 Jupyter Notebook**。对照 **Fig. 1** 各 Panel：

- **Panel a（Interface，用户接口层）**：提供浏览器端（Google Colaboratory / 本地 Jupyter）与命令行端（`colabfold_batch` / `LocalColabFold`）两种入口，用户仅需提交 FASTA（或 A3M/CSV）序列即可触发全流程。
- **Panel b（MSA generation，同源检索层）**：将查询序列发送至 MMseqs2 服务器，先后对 **UniRef100（经由 UniRef30 共识序列）** 和 **环境宏基因组数据库（BFD/MGnify 或 ColabFoldDB）** 各执行 **3 轮（3×）** 序列轮廓迭代检索。关键设计在于：**第二轮环境库检索直接复用第一轮 UniRef100 检索构建的序列轮廓（Sequence Profile）作为输入**，最终返回两份包含全部检出序列的 A3M 格式比对文件。
- **Panel c-i（Structure prediction，单体结构预测）**：两份 A3M 文件经由**多样性感知过滤器（Diversity-Aware Filter）**去冗余后合并，作为 MSA 特征送入 AlphaFold2 的 5 个模型（Model 1–5）进行推理，输出结构默认按 **pLDDT** 从高到低排序。
- **Panel c-ii（Complexes prediction，复合物结构预测）**：从 UniRef30/UniRef100 检索结果中按物种提取最高分匹配构建 **Paired MSA（UniRef30 paired）**，用以捕获跨链共进化接触信号；同时拼接两链各自的 **Unpaired MSA**（块对角排列，非本链区域用 Gap 填充），用以保障单链内部折叠精度。5 个模型预测结果默认按 **pTM-score**（或 AlphaFold-Multimer 的接口 pTM，即 ipTM）排序。
- **Panel d（质量诊断可视化层）**：自动生成四联诊断图帮助研究者判读可信度：
  1. **Sequence coverage（单体序列覆盖度图）**：横轴为残基位点（0–180），纵轴为比对上的同源序列数（0–1,200），颜色映射序列一致性，黑线标示每个位点的有效覆盖深度；
  2. **Sequence coverage complexes（复合物序列覆盖度图）**：清晰呈现顶部横跨 A/B 两链的 Paired 区块与下方呈块对角分布的 A 链、B 链 Unpaired 区块；
  3. **pLDDT 曲线（0–100）**：叠加展示 Model\_1 至 Model\_5 的逐残基局部置信度，C 端无序区（残基 160 后）的置信度骤降一目了然；
  4. **PAE 热图（0–30 Å）**：深蓝代表低预期比对误差，黑线分隔链 A 与链 B，非对角区块（A–B 与 B–A）若呈现深蓝色，则表明链间相对取向与对接界面高度可信。

#### ColabFold 四大官方 Notebook 与双 CLI 矩阵（Methods 2.1）

| 入口工具 | 目标场景 | 支持的关键高级功能 |
| :--- | :--- | :--- |
| **`AlphaFold2_mmseqs2`** | 基础单链/复合物预测 | MMseqs2（`edb822`）检索、自定义 MSA 上传（FASTA/A3M/STOCKHOLM/Clustal，经 HH-suite `reformat.pl` 转为 A3M）、模板检索、AMBER（OpenMM7）力场弛豫 |
| **`AlphaFold2_advanced`** | 进阶科研与构象采样 | 额外支持 HMMer 检索（同 AlphaFold-Colab）、多随机种子迭代（`num_samples`）、自定义 `max_recycle`、`num_ensemble`、`is_training`（推理期开启 Dropout 采样贝叶斯不确定性） |
| **`AlphaFold2_batch`** | 中大规模批量预测 | 长度分桶填充，避免为每条序列重复触发 JAX 编译 |
| **`RoseTTAFold`** | RoseTTAFold 快速体验 | MMseqs2 / 自定义 MSA、SCWRL4 侧链预测、可选更慢但更准的 PyRosetta 折叠协议 |
| **`LocalColabFold`** | 个人电脑/工作站本地运行 | 支持 Windows 10+（WSL2）、macOS、Linux；若具备 CUDA 11.1+ GPU 则自动加速推理与能量最小化 |
| **`colabfold_batch`** | 服务器/全蛋白质组高通量 | `pip` 安装，支持 `colabfold_batch input output`（FASTA/A3M/CSV），可与独立检索脚本 `colabfold_search` 解耦运行 |

---

## 三、 核心原理一：MMseqs2 40–60 倍加速检索与数据库重构

### 3.1 物理/工程直觉：为什么不需要拿 25 亿条序列逐条跑 HMM？

传统 JackHMMER 与 HHblits 之所以极慢，是因为它们在海量未充分压缩的序列库上执行昂贵的 Profile HMM 动态规划比对，且磁盘 I/O 与内存占用高达数 TB / 500+ GB。但 AlphaFold2 原论文（Jumper et al., 2021, Fig. 5a）早已揭示一个关键规律：**深度神经网络并不需要数万条高度冗余的近缘序列；往往只需约 30 条足够多样化（evenly covering sequence space）的同源序列，就足以产生极高精度的 3D 结构预测**。

因此，ColabFold 为 MMseqs2 设定了三大刚性优化目标：**① 检索极快**；**② 充分捕获进化多样性**；**③ 最终 MSA 与服务端索引足够小，能适配内存受限的 Google Colab 环境**。

![自制原理插图 1：传统 JackHMMER/HHblits 与 ColabFold MMseqs2 40–60 倍加速检索流水线对比](../attachments/Zotero/mirdita2022ColabFold/custom_01_mmseqs2_pipeline.webp)

> [!tip] 原理插图导读
> 上图对比了原版 AlphaFold2（上轨）与 ColabFold（下轨）的 MSA 生成管线。原版管线直接用 JackHMMER/HHblits 在超过 2 TB 磁盘（约 517 GB 内存需求）的 UniRef90 + BFD（22 亿）+ MGnify（3 亿）上执行耗时数小时的迭代搜索；ColabFold 则通过**四重加速杠杆**将耗时压缩 40–60 倍至分钟级：① `vmtouch` 驻留内存的预计算索引 + MMseqs2 快速 k-mer 预过滤；② 先在仅含 2,930 万条共识序列的 UniRef30 上做 3 轮迭代（较 2.775 亿条 UniRef100 提速约 10 倍且灵敏度更高），再按簇展开重比对；③ 用第一阶段得到的序列轮廓去检索每簇最多保留 10 条最具多样性序列的精简库（BFD/MGnify 仅占 84 GB 内存，或扩容后的 ColabFoldDB）；④ 最后通过 5 个序列一致性分桶（0–20% 至 80–100%）的三阶段多样性感知过滤器，均匀采样进化空间。

### 3.2 硬核算法与工程参数：三步走检索与三阶段多样性过滤（Methods 2.2）

#### 1. 级联轮廓检索与簇展开（Cascaded Profile Search & Cluster Expansion）
1. **UniRef30 三轮迭代**：将查询序列在 **UniRef30** 的 **2,930 万（29.3M）** 条簇共识序列（cluster consensus sequences）上进行 3 轮迭代检索，接受阈值 $\text{E-value} < 0.1$。相较直接搜索全部 **2.775 亿（277.5M）** 条 UniRef100 序列，这一步单独就带来了约 **10 倍加速**，同时由于共识序列整合了簇内进化信息，**远缘同源检测灵敏度反而更高**。
2. **UniRef100 簇成员展开与重比对**：对每个命中的 UniRef30 簇，提取其对应的 UniRef100 成员序列，使用最后一轮迭代生成的序列轮廓（profile）进行重比对，过滤后加入 MSA。
3. **环境库接力检索**：将第一阶段从 UniRef30 获得的序列轮廓直接作为输入，以完全相同的参数、过滤器与簇展开策略，对 **BFD/MGnify** 或 **ColabFoldDB** 执行 3 轮迭代检索。

#### 2. `mmseqs createindex` + `vmtouch` 零开销内存索引
MMseqs2 原本面向“多对多（Many-against-Many）”批处理检索，为支持 Web 服务器场景下的“单对多（Single-against-Many）”实时交互，作者扩展了 `mmseqs createindex` 预计算索引结构：不仅存储簇共识序列，还一并预存**所有成员序列**以及**簇代表序列与成员之间的两两比对（pairwise alignments）**，并通过 **`vmtouch`** 将索引强制锁入操作系统页面缓存（OS cache），从而几乎完全消除了 MMseqs2 各子模块调用的磁盘加载开销。

#### 3. 三阶段多样性感知过滤器（3-Stage Diversity-Aware Filter）
ColabFold 将 HHblits（v3.3.0）的多样性过滤算法移植并扩展到 MMseqs2 中，分三个阶段精细控制 MSA 冗余度与覆盖均匀性（见原论文 Supplementary Fig. 1）：

| 过滤阶段 | 执行时机 | 核心命令行参数 | 物理与统计含义 |
| :--- | :--- | :--- | :--- |
| **第一阶段** | UniRef30 簇展开加入 MSA 之前 | `--max-seq-id 0.95` | 簇内预去冗余：确保任意两条簇成员的序列一致性不超过 95% |
| **第二阶段** | 轮廓重比对（realignment）之后 | `--qsc 0.8 --qid 0 --diff 0 --max-seq-id 1.0 --filter-min-enable 100` | 仅当命中数 $\ge 100$ 时启用；只保留单列比对得分（score per column）$\ge 0.8$ 的高质量同源序列 |
| **第三阶段** | 最终 MSA 构建时（分桶多样性过滤） | `--filter-min-enable 1000 --diff 3000 --qid 0.0,0.2,0.4,0.6,0.8,1.0 --qsc 0 --max-seq-id 0.95` | 将序列按与查询序列的一致性划分为 **5 个独立分桶**：$[0.0, 0.2]$、$(0.2, 0.4]$、$(0.4, 0.6]$、$(0.6, 0.8]$、$(0.8, 1.0]$；桶内命中 $<1,000$ 时不过滤，否则每桶独立保留 **3,000 条最具多样性**的序列，且禁止跨桶消除冗余 |

> [!warning] 避坑指南：成分偏倚过滤器（Compositional Filter）的极端案例
> 在 CASP14 评估中，靶点 **T1084** 在默认设置下 ColabFold 仅得到 TM-score = **0.457**；但当关闭 MMseqs2 的成分偏倚过滤器（compositional filter）后，TM-score 飙升至 **0.872**（原论文 Supplementary Fig. 3）。对于富含低复杂度区域或氨基酸组成高度偏倚的蛋白，检索时需警惕默认成分过滤可能误杀真实同源序列。

### 3.3 数据库工程：`BFD/MGnify` 瘦身与 `ColabFoldDB` 真核/病毒扩容（Methods 2.3）

原版 AlphaFold2 使用的 BFD（约 22 亿蛋白，6,400 万簇）与 MGnify 2019\_05（约 3 亿环境蛋白）总计约 **25 亿条序列**，仅序列头与序列本体就需要约 **517 GB 内存**，无法常驻常规服务器内存。ColabFold 通过两级聚类与每簇限流（`--diff 10`）完成了极致瘦身与生态位补盲：

| 数据库版本 | 收录数据来源 | 聚类合并规则 | 簇内去冗余策略 | 最终规模与内存占用 |
| :--- | :--- | :--- | :--- | :--- |
| **原版 BFD + MGnify** | BFD（2.2B）+ MGnify 2019\_05（300M） | 分开独立存储 | 无统一每簇限流 | $\sim 2.5\times 10^9$ 序列；仅头与序列需 **~517 GB RAM**（总磁盘 $>2$ TB） |
| **BFD/MGnify（ColabFold 精简版）** | BFD（64M 簇）+ MGnify 2019\_05 | MGnify 比对至 BFD 代表序列（$>30\%$ 一致性，$\ge 90\%$ 长度覆盖）；未分配序列聚类（正文述 30% 一致性/90% 覆盖，Methods 给出命令行 `--min-seq-id 0.3 -c 0.3 --cov-mode 1 -s 3`） | `mmseqs filterresult --diff 10`（每簇仅留 10 条最具多样性序列） | **1.82 亿簇**，**5.13 亿序列**（压缩近 5 倍），头与序列仅需 **84 GB RAM** |
| **ColabFoldDB** | BFD/MGnify + 真核宏基因组（**SMAG**、**MetaEuk**、**TOPAZ**）+ 肠道 DNA 病毒（**MGV**，189,680 病毒）+ 肠道噬菌体（**GPD**）+ 更新版 **MetaClust** | 搜索并归并至 BFD/MGnify 质心（`-c 0.9 --cov-mode 1 --min-seq-id 0.3`），剩余序列同参数聚类后追加 | `mmseqs filterresult --diff 10` | **209,335,865** 条代表序列，**738,695,580** 条成员序列（全蛋白质组检索峰值 RSS 为 **308 GB**） |

> [!important] 严谨文献核查注记
> 1. **原文单位笔误勘误**：Methods 第 2.3.2 节（p. 5）原文写作 *"209,335,865 million representative sequences and 738,695,580 members"*，此处 `million` 显然为排版冗余笔误，实际代表序列数为 **209,335,865（约 2.093 亿）**，成员序列数为 **738,695,580（约 7.387 亿）**。
> 2. **为什么真核蛋白需要 ColabFoldDB？** 细菌原核基因结构连续，易于在常规宏基因组组装中预测；而真核生物含有复杂的内含子/外显子剪接结构，导致常规基因注释管线严重漏检，在 BFD 和 MGnify 中代表性不足。补充 MetaEuk/SMAG/TOPAZ 等真核海洋浮游生物宏基因组与 MGV/GPD 病毒库后，针对 Pfam34.0 中成员数 $<30$ 的稀有结构域，ColabFoldDB 显著生成了更具多样性的 MSA（Supplementary Fig. 2）。
> 3. **模板检索提速**：原版 AlphaFold2 直接用 HHsearch 扫整个 PDB70；ColabFold 先在服务器端用 MMseqs2 对 PDB70 簇代表进行预过滤，仅把 E-value 排名前 **20** 的候选模板的 PDB70 HMM 子集与 mmCIF 文件传回客户端，由客户端用 HHsearch 精比对。（注：本文所有 CASP14 与蛋白质组基准测试中，ColabFold 均**关闭模板**。）

---

## 四、 核心原理二：复合物预测中的 Paired + Unpaired MSA 与 Residue-Index 机制

### 4.1 物理/工程直觉：单链模型为什么能“无师自通”地折叠多聚体？

AlphaFold2 最初发布时并不原生支持蛋白质复合物。社区很快发现了两个巧妙的“黑客技巧”：
1. **甘氨酸连接肽法（Glycine linker，Moriwaki 2021）**：把链 A 和链 B 用一段长甘氨酸连接子拼成一条假单链；
2. **残基编号跳变法（Residue-Index offset，Baek 2021，源自 RoseTTAFold）**：不加任何真实氨基酸，直接把链 B 的内部 `residue_index` 整体加上一个大于 32 的偏置！

其背后的数学原理在于 AlphaFold2 的**相对位置编码（Relative Positional Encoding）截断机制**：网络只对序列距离 $|i - j| < 32$ 的残基对赋予不同的相对位置嵌入，而所有满足以下条件的残基对均映射到同一个“远距”位置编码桶：
$$
\text{clip}(i - j, -32, 32) = \begin{cases} -32, & i - j \le -32 \\ i - j, & -32 < i - j < 32 \\ +32, & i - j \ge 32 \end{cases}
$$
因此，只要在链 A 末尾残基与链 B 起始残基之间人为制造一个 **$>32$ 的 `residue_index` 跳变**，Evoformer 注意力机制就会自动将其识别为“不存在共价肽键连接的两条独立多肽链”，从而在空间中自由对接！

![自制原理插图 2：多聚体预测中 Paired + Unpaired MSA 块对角拼接矩阵与 Residue-Index 偏置原理](../attachments/Zotero/mirdita2022ColabFold/custom_02_paired_unpaired_msa.webp)

> [!tip] 原理插图导读
> 上图拆解了 ColabFold 预测异源二聚体（Heterodimer）的核心数据流：**左栏（a）**展示链 A 与链 B 分别在 UniRef100 中检索，并由 MMseqs2 新增模块 `pairaln` 依据 NCBI Taxonomy 的物种标签筛选同物种直系同源配对（最小 E-value 且查询覆盖度 $\ge 50\%$）；**中栏（b）**是整套机制的灵魂——**块对角混合 MSA 矩阵**：顶部 **Paired MSA** 完整横跨两链，提供跨链共进化信号以锁定结合界面；中左与右下两块 **Unpaired MSA**（另一链位置填充 Gap `-`）则保留每条链极深的独立进化信息，保证各自单体折叠精准；底部施加 $>32$ 的 **Residue Index Offset** 突破相对位置编码上限；**右栏（c）**经 AlphaFold2/AlphaFold-Multimer 推理输出 3D 复合物构象及 **Inter-PAE 矩阵**（非对角区块呈深蓝色低误差即指示可信结合界面）。

### 4.2 硬核算法与工程细节：同源配对规则与同源多聚体技巧（Methods 2.4）

1. **异源复合物的物种配对（`mmseqs pairaln`）**：
   - 仅当真正发生共进化的**直系同源基因（orthologous genes）**被正确配对时，Paired MSA 才有助于界面预测。
   - ColabFold 借鉴 Bryant et al.（2022）的策略，从 `uniref100.xml`（2021\_03）的最低共同祖先字段（`common taxon ID`）提取每条 UniRef100 序列的 **NCBI Taxonomy ID**。
   - **严格配对条件**：仅保留在同一物种内**同时覆盖复合物所有亚基**的命中，且每个亚基只取**E-value 最小**且**比对覆盖查询序列长度 $\ge 50\%$** 的最佳命中进行配对。
   - **原核生物特化协议**：针对原核生物常以操纵子（operon）形式成簇编码互作蛋白的生物学特性，ColabFold 额外实现了 RoseTTAFold 的策略——根据 **UniProt 登录号（accession numbers）推断基因组距离**来进行配对。
2. **同源多聚体（Homo-oligomers）的意外发现**：
   - 对于由多个相同亚基构成的同源寡聚体（如 Supplementary Fig. 4a 展示的同源六聚体），直觉上可能会把单链 MSA 从左到右直接横向复制拼接；但作者发现，**将同一份 MSA 分块独立拷贝并对其余亚基位点填充 Gap（块对角形式）的效果显著优于横向直接拼接**。
3. **复合物置信度评估体系**：
   - 由于 pLDDT 仅反映局部残基/单链内部的折叠质量，ColabFold 调用微调后的 `use_ptm` 或 AlphaFold-Multimer 参数输出 **PAE（Predicted Alignment Error）**，并利用 **inter-PAE**、**pTM-score** 或 **interface pTM-score（ipTM）** 对复合物对接构象进行排序和真假界面判别。
   - **里程碑应用**：ColabFold 预测的复合物模型已被成功用于辅助解析 **120 MDa 人类核孔复合物（human nucleopore complex）**的冷冻电镜结构（Mosalaganti et al., 2021）。

---

## 五、 核心原理三：干实验工程优化 —— 规避 JAX 重编译与动态 Early-Stopping

### 5.1 物理/工程直觉：为什么批量跑 AlphaFold2 时 GPU 大量时间在“空转”？

AlphaFold2 底层基于 Google 的 **JAX** 框架运行。JAX 的即时编译（JIT / XLA）会将神经网络静态编译为针对**特定输入张量形状（序列长度 $L$、MSA 深度 $N_{\text{seq}}$、模板数）**高度优化的 GPU 机器码。这在单次推理时很快，但在批量预测不同长度的蛋白质时会酿成性能灾难：
- 每遇到一条新长度的蛋白，JAX 都要重新花几分钟编译 5 个模型的计算图；
- 对于那些结构极其清晰、第一轮 Model 1 就已经拿到 $\text{pLDDT} \ge 85$ 的简单蛋白，机械地跑完 5 个模型 $\times$ 3 轮 Recycling 造成了巨大的算力浪费。

![自制原理插图 3：ColabFold 批量长度分桶填充规避 JAX 重编译、权重复用与动态 Early-Stopping 优化](../attachments/Zotero/mirdita2022ColabFold/custom_03_batch_early_stopping.webp)

> [!tip] 原理插图导读
> 上图展示 ColabFold 实现批量预测约 **90 倍提速**的工程组合拳：**上半部分**展示如何彻底驯服 JAX 重编译——首先将待测蛋白按长度**升序排列**，调用原版隐藏函数 `make_fixed_size` 施加默认 **+10% 长度填充（Padding）**，使落入同一长度窗口 $[L, 1.1L]$ 的多条序列共享同一份 XLA 编译图；同时在无模板模式下仅编译 **Model 5 架构**并在推理时动态替换 Model 1–5 的权重（单次即省 7 分钟编译时间）。**下半部分**展示动态早停回路：只要任意一次 Recycle 达到用户设定的阈值（如 $\text{pLDDT} \ge 85$ 或 ipTM 阈值），立即终止后续 Recycle 与其余模型的推理。右下角柱状图直观呈现了 *M. jannaschii* 全蛋白组（1,762 蛋白，单张 Titan RTX）从 ~4,200 小时一路压缩至 **48 小时**的惊人收益。

### 5.2 硬核工程参数与高级控制机制（Methods 2.5–2.6）

```mermaid
flowchart TD
    A["批量输入 FASTA / A3M / CSV"] --> B["解耦阶段 1: colabfold_search 批量生成 MSA"]
    B --> C["按序列长度升序排序 (Ascending Order)"]
    C --> D["make_fixed_size (+10% 默认长度 Padding)"]
    D --> E{"当前长度是否落在已编译窗口 [L, 1.1L] 内?"}
    E -- "是" --> F["直接复用已有 XLA 编译图 (零重编译)"]
    E -- "否" --> G["触发单次编译 (无模板仅编 Model 5, 省 7 min; 有模板编 Model 1 & 3, 省 5 min)"]
    G --> F
    F --> H["执行 Model 推理与 Recycling 迭代 (默认 3 轮, 可调 max_recycle)"]
    H --> I{"是否满足 Early-Stopping 条件 (如 pLDDT >= 85 或 ipTM 达标)?"}
    I -- "是" --> J["立即早停: 跳过剩余 Recycles 与 Models 2–5"]
    I -- "否" --> K{"是否达到 max_recycle 或收紧 tolerance 阈值?"}
    K -- "否" --> H
    K -- "是" --> L["切换下一组模型权重 (复用编译图)"]
    L --> H
    J --> M["输出结构 + 轻量级 2D 矢量飘带图 / py3Dmol 3D 视图"]
```

1. **单图编译 + 权重热替换（Avoid Recompiling Models）**：
   - **无模板模式**：仅编译配置最通用的 **Model 5** 一次，推理时依次载入 Model 1–5 的权重，直接节省 **7 分钟**编译时间。
   - **有模板模式**：由于 Model 1/2 接收模板而 Model 3/4/5 不接收模板，分别编译 **Model 1**（复用给 Model 2）与 **Model 3**（复用给 Model 4/5），节省 **5 分钟**编译时间。
   - 只要序列长度与 MSA 深度不变，修改序列或超参也不会触发重新编译。
2. **升序分桶填充（`make_fixed_size`）**：
   - 激活了原版 AlphaFold2 中未对外暴露的 `make_fixed_size` 填充函数。
   - 在 `AlphaFold2_batch` 与 `colabfold_batch` 中，所有查询按长度**升序排序**，并在当前编译长度基础上预留 **+10% Padding 裕度**，极大减少短蛋白占多数的蛋白质组预测中的重编译次数。
3. **可定制 Recycling 与收敛容差（Tolerance）**：
   - 默认为 3 轮 Recycling，ColabFold 将 `max_recycle` 与早停容差阈值开放给用户。
   - **对从头设计蛋白的意义**：对于缺乏同源序列的难靶点或人工设计的 *de novo* 蛋白，增加 Recycling 轮数能显著提升折叠成功率（Supplementary Fig. 5）。在 CASP14 全基准上将 Recycle 从 3 提高到 **12**，低 MSA 靶点明显改善，整体平均 TM-score 从 0.887 进一步跃升至 **0.898**（Supplementary Fig. 6）。
4. **构象多样性采样（Stochastic Ensemble Sampling）**：
   - AlphaFold2 单次推理受显存所限，仅随机子采样最多 **512 个聚类中心 + 1,024 条额外序列**。
   - ColabFold 通过暴露随机种子遍历（`num_samples`）、`use_ptm` 权重切换以及 **`is_training=True`（推理期激活 Dropout）**，使研究者能够像贝叶斯近似一样（Gal & Ghahramani, 2016）对柔性区或共进化约束模糊区采样构象系综。
5. **轻量级 2D 伪 3D 飘带渲染器（Lightweight 2D Structure Renderer）**：
   - 基于 `matplotlib` 开发：将蛋白飘带分解为线段，严格按照 **z 轴深度排序绘制**并叠加 z 轴阴影，以极低开销模拟 3D 渲染质感，可直接导出**无损矢量图**或生成动画；同时在 Notebook 内置 `py3Dmol` 满足交互式 3D 检视。

---

## 六、 Fig. 2 逐 Panel 深度解剖：四大硬核基准测试全景

![Fig. 2 | 单链、耗时、复合物与全蛋白质组基准测试全面对比](../attachments/Zotero/mirdita2022ColabFold/fig2_benchmark_comparison.webp)

### 6.1 Panel a：CASP14 91 个结构域（65 靶点）单链精度对决

实验设定：使用 `TMalign`（2021-02-24 版）评估 CASP14 全部 **65 个靶点（共 91 个结构域）**，其中左侧 **20 个自由建模（FM）靶点（28 个结构域）**曾用于调优 MMseqs2 检索参数，右侧为其余 63 个结构域。**所有三种 ColabFold 模式与 AlphaFold-Colab 均关闭模板（no templates）**，而原版 AlphaFold2 使用 `full_dbs` 且**启用模板**。

| 方法（版本 / Commit） | 数据库配置 | 是否用模板 | CASP14 FM 均值（28 结构域） | CASP14 全部均值（91 结构域） | 核心观察 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **ColabFold-AF2-BFD/MGnify** (`2b49880`) | UniRef30 (2021\_03) + BFD/MGnify | 否 | **0.826** | 0.887 | FM 靶点反超带模板的原版 AF2（+0.036），全靶点持平 |
| **ColabFold-AF2-ColabFoldDB** (`2b49880`) | UniRef30 (2021\_03) + ColabFoldDB | 否 | **0.818** | 0.886 | 与 BFD/MGnify 几乎一致，且在稀疏真核/病毒 Pfam 家族更具优势 |
| **AlphaFold2** (`b88f8da`, `full_dbs`) | 默认全库（`download_all_data.sh`） | **是** | 0.79 | **0.888** | 官方金标准基线 |
| **AlphaFold-Colab** | UniRef90 + MGnify + small BFD | 否 | 0.744 | 原文未报告（非独立版未跑全集） | 8 倍缩减环境库导致 FM 精度显著下滑 |
| **ColabFold-RoseTTAFold** (`ae2b519`, PyRosetta) | 同 ColabFold-AF2-BFD/MGnify MSA | 否 | 0.62 | 0.754 | 共享同一份高质量 MSA，差距纯粹反映网络架构差异 |
| **ColabFold-AF2（12 Recycles）** | 同上（补充实验，Supp. Fig. 6） | 否 | 原文未报告 | **0.898** | 增加循环次数显著补强低 MSA 靶点，全集反超原版 AF2 |

### 6.2 Panel b：单蛋白运行时间分解（MSA 生成 vs. 模型推理）

实验硬件严格对齐（Methods 2.7.2）：
- **MSA 检索环境**：双路 14 核 Intel E5-2680v4 CPU + 768 GB RAM；原版 AlphaFold2 数据库存于 6×1 TB Samsung 970 EVO Plus NVMe 组成的 Linux `mdadm` RAID5 阵列上；为保证绝对公平，**原版 AlphaFold2 与 ColabFold 均限制使用单 CPU 核心（1 core）**，每条序列重复测 5 次取平均。AlphaFold-Colab 在浏览器 Google Colab Pro 上运行（JackHMMER 使用 **8 线程**）。
- **模型推理环境**：双路 16 核 Intel Gold 6242 CPU + 192 GB RAM + 4× Nvidia Quadro RTX5000（每次仅用 **1 张 GPU**）。

**核心量化规律（横轴按 20 个 FM 靶点长度从 95 aa 升序排至 949 aa，纵轴为对数时间）**：
- **MSA 生成耗时（虚线）**：ColabFold（蓝色/紫色底部虚线）稳定在 **~0.2–6 分钟**（仅在 949 aa 的 T1061 达到 ~6 分钟）；而原版 AlphaFold2（橙色虚线）与 AlphaFold-Colab（绿色虚线）高达 **~15–200 分钟**，ColabFold 实现 **40–60 倍检索加速**。
- **模型推理耗时（点线）**：ColabFold-AF2 与 AlphaFold2 的纯推理耗时曲线高度贴合（约 **5–70 分钟**随长度增长），而使用 PyRosetta 折叠的 ColabFold-RoseTTAFold 推理最慢（高达 $>1,000$ 分钟）。
- **端到端总提速**：综合 MSA 与模型推理，单蛋白查询时 ColabFold 平均比 AlphaFold2 与 AlphaFold-Colab 快 **5 倍**。

### 6.3 Panel c：ClusPro 17 个复合物基准测试（DockQ 评分）

使用 `colabfold_batch`（commit `45ad0e9`）与 `BFD/MGnify` 对比了 **17 个 ClusPro 复合物靶点**（使用 `DockQ` commit `3735c16` 评估，AlphaFold-Multimer 参考分值由 DeepMind 的 R. Evans 直接提供）：
- **`ColabFold-unpaired + paired-multimer`（浅蓝方块）** 与 **`AlphaFold-multimer`（橙色圆点）** 整体精度高度一致，在 `6u08`、`6q76`、`7m5f`、`7aye`、`7n10`、`7p8k`、`6h4b`、`6ii6` 等绝大多数靶点上均取得 $\text{DockQ} > 0.75$ 的高质量对接。
- **`ColabFold-unpaired + paired-residue-index`（深蓝菱形，基于单链 AF2 权重 + 残基编号偏置）** 虽然在 `6u08`、`7p8k`、`6h4b`、`6pnq` 等靶点上显著落后于 Multimer 权重，但在 **`6a6i`** 与 **`5zng`** 两个困难靶点上**反超了 AlphaFold-Multimer**！这一发现告诉干实验工程师：**当 AlphaFold-Multimer 对某个困难复合物预测失败时，切换回 Residue-Index 偏置模式往往能起到奇兵作用**。

### 6.4 Panel d：*Methanocaldococcus jannaschii* 全蛋白质组高通量基准

为验证大规模吞吐极限，作者对古菌 *M. jannaschii* 蛋白质组（原共 1,787 条蛋白，剔除 25 条长度 $>1,000$ aa 的蛋白，保留 **1,762 条蛋白**，平均长度 **268 aa**）执行了端到端无模板预测：

- **MSA 检索阶段**：`colabfold_search` 对抗 `ColabFoldDB`，在 AMD EPYC 7402P 24 核 CPU（无超线程）+ 512 GB RAM 上仅耗时 **113 分钟（~1.9 小时）**，峰值内存占用（max RSS）**308 GB**。
- **结构推理阶段**：单张 **Nvidia Titan RTX（24 GB 显存）**，与原版 AlphaFold2（`reduced_dbs` v2.1.1，修改源码启用全部 CPU 核心，基于随机抽样 50 条蛋白外推）对比：

| 预测模式 | 总耗时（含 MSA） | 相对提速倍率 | 50 抽样蛋白平均 pLDDT | 全蛋白组平均 pLDDT（对比 AlphaFoldDB） |
| :--- | :---: | :---: | :---: | :---: |
| **AlphaFold2 (`reduced_dbs`)** | $\approx 4,200\text{ h}$（50 蛋白外推） | $1\times$ | **90.68**（注见下方核查） | **89.75**（AlphaFoldDB 下载基线） |
| **ColabFold Recompile**（总是重编译） | **242 h** | $\sim 17\times$ | 原文未报告 | 原文未报告 |
| **ColabFold Default**（分桶防重编译 + 跑满 5 模型） | **174 h** | $\sim 24\times$ | **90.22** | **89.38** |
| **ColabFold Stop $\ge 85$**（早停阈值 $\text{pLDDT}\ge 85$） | **48 h**（推理 46 h + MSA 113 min） | **$\sim 90\times$**（较 Default 快 $3.7\times$，较 Recompile 快 $4.8\times$） | **89.33**（注见下方核查） | **88.77** |

> [!warning] 科研诚信与文本细读核查：正文 vs. Methods 的微小数值差异
> 细读原文可发现一处有趣的数字偏差：
> - **正文第 3 页（p. 681）** 写道：*"The average pLDDTs of AlphaFold2 and ColabFold Stop ≥ 85 were 89.75 and 88.78 in a subsampled set of 50 proteins."*
> - **Methods 第 2.7.4 节（p. 7）** 则给出更精细的拆解：**在 50 条随机抽样蛋白上**，AlphaFold2（`reduced_dbs` v2.1.1）、ColabFold Default 与 ColabFold Stop $\ge 85$ 的平均 pLDDT 分别为 **90.68、90.22、89.33**；而 **在全蛋白质组上**，AlphaFoldDB、ColabFold Default 与 ColabFold Stop $\ge 85$ 的平均 pLDDT 分别为 **89.75、89.38、88.77**。
> 可见正文大概率是将“全蛋白质组对比 AlphaFoldDB 的 89.75 vs. 88.77（四舍五入差异 0.01）”误写成了“50 条抽样集”。无论按哪组口径，**$\text{pLDDT} \ge 85$ 早停策略仅牺牲 $<1$ 分的 pLDDT（约 1%），却换来了 3.7 倍的推理加速与总计近 90 倍的端到端提速**！

---

## 七、 深度点评、局限性与蛋白质设计干实验实操指南

### 7.1 本文的范式意义与边界局限

1. **核心局限（基于原文与实验设定）**：
   - **长蛋白显存天花板**：在 *M. jannaschii* 蛋白质组基准中，仍需剔除 $>1,000$ aa 的 25 条长蛋白以适配单张 24 GB 显存 GPU；超长单链或超大复合物仍受限于 Evoformer $O(L^2)$ 显存开销。
   - **成分偏倚过滤的潜在误杀**：如 T1084 所示，MMseqs2 默认成分过滤器在特殊序列组成蛋白上可能导致同源序列丢失，需人工排查 MSA 深度图（Fig. 1d）。
   - **公共服务器依赖与隐私考量**：免费 Colab 模式默认将序列发送至官方 MMseqs2 远程服务器；涉及未公开专利序列或企业级高通量筛选时，必须在本地部署 `colabfold_search` + 本地索引（完整检索 ColabFoldDB 需准备 $\ge 308$ GB 内存的节点，或使用较小的 BFD/MGnify 精简索引）。
   - **CASP14 FM 调参偏差**：作者坦诚指出 CASP14 的 20 个 FM 靶点曾用于优化 MMseqs2 检索参数，因此 Fig. 2a 特意将 FM 与其余 63 个非调参结构域分开展示，后者同样取得了 0.887 vs. 0.888 的完全持平表现，验证了泛化性。

### 7.2 蛋白质设计干实验最佳实践清单 `[背景补充]`

- **高频筛选（如筛选 500 条 ProteinMPNN 设计序列）**：优先使用 `colabfold_batch`，配合长度升序排序 + 默认 +10% Padding 与 `--stop-at-score 85` 早停；若目标为人工从头设计（无自然同源序列），可直接单序列模式（`--msa-mode single_sequence`）并将 `--num-recycle` 调高至 **6–12**。
- **复合物/结合蛋白（Binder）过滤**：务必同时输出 PAE 矩阵，重点监控 **ipTM** 与 **inter-PAE**；若 AlphaFold-Multimer 对某些抗原-纳米抗体或短肽复合物预测失准，可尝试切换至 `residue-index` 模式或开启 `is_training`（Dropout）+ 多随机种子采样构象系综。
- **结果质检铁律**：永远先看 **Fig. 1d** 风格的四联图——若某区域 pLDDT 低，先核对 Sequence Coverage 图判断是“MSA 太浅（$<30$ 条）”还是“内禀无序区”；若 MSA 异常浅，检查是否可换用 `ColabFoldDB` 或关闭成分过滤。

---

## 八、 深度自测题（5 道折叠思考题）

> [!success]- 思考题 1：为什么 ColabFold 用 UniRef30 的 2,930 万条共识序列替代 UniRef100 的 2.775 亿条序列，不仅提速约 10 倍，还能提升远缘同源检索灵敏度？
> **解析**：UniRef30 是 UniRef100 经 30% 序列一致性聚类后的数据库，每条代表序列是整个蛋白簇的**共识序列（consensus sequence）**，凝聚了该家族在进化过程中的保守位点信息，信噪比远高于单条孤立序列。先对 2,930 万条共识序列做 3 轮迭代轮廓搜索，搜索空间直接缩小近 10 倍；随后再对命中的簇展开其全部 UniRef100 成员，并用最后一轮高灵敏度序列轮廓重比对，既保住了召回深度，又大幅压缩了计算量。

> [!success]- 思考题 2：ColabFold 的第三阶段多样性感知过滤器为什么要按 `[0.0–0.2], (0.2–0.4], (0.4–0.6], (0.6–0.8], (0.8–1.0]` 划分 5 个序列一致性分桶，且禁止跨桶去冗余？
> **解析**：如果全局统一执行多样性过滤，大量高一致性的近缘序列（或反之，极端发散的远缘序列）可能会挤占配额，导致进化距离分布失衡。通过将序列按与查询序列的一致性划分为 5 个独立分桶，并在每个命中 $\ge 1,000$ 的桶内独立保留 3,000 条最具多样性的序列，ColabFold 确保最终 MSA 在**从近缘到远缘的整个序列空间内均匀采样**，在控制总序列数适配低内存环境的同时，最大化 Evoformer 提取共进化约束的信息量。

> [!success]- 思考题 3：在未经过复合物训练的原版 AlphaFold2 中，为什么只需将第二条链的 `residue_index` 加上一个大于 32 的偏置，模型就能将其当作两条独立多肽链进行对接？
> **解析**：AlphaFold2 在计算残基对的相对位置编码（Relative Positional Encoding）时，对残基索引差值进行了截断处理，上限为 $|i - j| \ge 32$——即任何序列间距 $\ge 32$ 的残基对都会获得完全相同的“远距”位置嵌入。因此，在链 A 末端与链 B 起始之间人为插入 $>32$ 的索引跳变后，网络不再强制将二者视为共价相连的相邻肽键，而是完全依据 MSA 共进化信号与物理相互作用将其自由折叠并对接为独立亚基。

> [!success]- 思考题 4：为什么 ColabFold 在预测异源复合物时，既需要顶部的 Paired MSA，又必须在下方拼接块对角排列的 Unpaired MSA？
> **解析**：**Paired MSA**（同物种直系同源配对）是捕获**跨链共进化接触（inter-chain contacts）**的关键，但同时在单个物种内凑齐所有亚基的严格条件往往导致 Paired MSA 深度较浅；而下方块对角排列（另一链以 Gap 填充）的 **Unpaired MSA** 引入了来自全数据库（含宏基因组）的海量单链同源序列，专门负责把链 A 和链 B 各自的**单体内部 3D 结构**折叠到最高精度。两者互补，缺一不可。

> [!success]- 思考题 5：在 *M. jannaschii* 全蛋白质组基准测试中，ColabFold 如何实现从 ~4,200 小时到 48 小时的 ~90 倍端到端提速？其中哪几项优化贡献了关键阶跃？
> **解析**：整个 ~90 倍提速由**四级串联杠杆**共同铸就：
> 1. **MSA 检索革命**：`colabfold_search` + `ColabFoldDB` 将全蛋白组 1,762 条蛋白的 MSA 生成压缩至仅 **113 分钟**（较原版 AlphaFold2 `reduced_dbs` 消除数千小时瓶颈，推动总耗时从 $\approx 4,200$ h 骤降至 242 h）；
> 2. **防 JAX 重编译 + 权重复用**：升序排序 + `make_fixed_size`（+10% 长度分桶填充）+ 单模型编译权重热替换，将总耗时从 **242 h 降至 174 h**；
> 3. **动态 Early-Stopping（$\text{pLDDT} \ge 85$）**：高置信度蛋白在首次达标时即刻跳过后续 Recycle 与剩余模型，将总耗时从 **174 h 进一步压低至 48 h**（较 Default 再提速 3.7 倍），且全蛋白组平均 pLDDT 仅从 89.38 微降至 88.77。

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
