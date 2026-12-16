---
title: "One-shot design of functional protein binders with BindCraft"
aliases:
  - BindCraft 2025 Nature 原文精读
  - Pacesa 2025 BindCraft
tags:
  - Literature/ProteinDesign
  - BinderDesign
  - AlphaFold2Hallucination
  - ProteinMPNN
  - CryoEM
  - XRayCrystallography
  - AAVRetargeting
  - Nature2025
authors:
  - "Martin Pacesa"
  - "Lennart Nickel"
  - "Christian Schellhaas"
  - "Joseph Schmidt"
  - "Ekaterina Pyatova"
  - "Lucas Kissling"
  - "Patrick Barendse"
  - "Jagrity Choudhury"
  - "Srajan Kapoor"
  - "Ana Alcaraz-Serna"
  - "Yehlin Cho"
  - "Kourosh H. Ghamary"
  - "Laura Vinué"
  - "Brahm J. Yachnin"
  - "Andrew M. Wollacott"
  - "Stephen Buckley"
  - "Adrie H. Westphal"
  - "Simon Lindhoud"
  - "Sandrine Georgeon"
  - "Casper A. Goverde"
  - "Georgios N. Hatzopoulos"
  - "Pierre Gönczy"
  - "Yannick D. Muller"
  - "Gerald Schwank"
  - "Daan C. Swarts"
  - "Alex J. Vecchio"
  - "Bernard L. Schneider"
  - "Sergey Ovchinnikov"
  - "Bruno E. Correia"
journal: "Nature"
year: 2025
published: "2025-10-09"
doi: "10.1038/s41586-025-09429-6"
status: 精读完成
related:
  - "[[@watson2023Novo]]"
  - "[[@bennett2023Improving]]"
  - "[[@cao2022Design]]"
  - "[[@anishchenko2021Novo]]"
  - "[[@goverde2024Computational]]"
  - "[[@bennett2026Atomically]]"
  - "[[@gao2026Novo]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.1 通用结合蛋白（One-shot Binders）"
citekey: pacesa2025Oneshot
zotero-key: Q4SFV35D
zotero_uri: zotero://select/library/items/Q4SFV35D
---

# One-shot design of functional protein binders with BindCraft

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Q4SFV35D)
> - **PDF 附件**：[s41586-025-09429-6.pdf](file:///C:/Users/yang/Zotero/storage/ELP3BZS6/s41586-025-09429-6.pdf)
> - **Citekey**：`@pacesa2025Oneshot`
> - **代码与 Colab**：`https://github.com/martinpacesa/BindCraft`（MIT 开源） · 结构模型档案 `https://doi.org/10.5281/zenodo.14249738`
> - **赛道定位**：[[@watson2023Novo|RFdiffusion (2023)]] · [[@bennett2023Improving|AF2-filtering (Nat Commun 2023)]] · [[@bennett2026Atomically|RFdiffusion 抗体全从头设计 (Nature 2026)]]

---

> [!abstract] 一句话核心定位（TL;DR）
> **BindCraft** 是由 EPFL（Bruno E. Correia 组）与 MIT（Sergey Ovchinnikov 组）等团队推出的开源、全自动从头蛋白结合剂（*de novo* protein binder）设计管线。它摒弃了传统“先刚性骨架生成、再逆折叠填序列、最后事后过滤”的割裂范式，直接利用 **ColabDesign 对 AlphaFold2-Multimer 全部 5 套权重做反向传播幻觉（backpropagation hallucination）**，在允许靶蛋白产生 **0.5–5.5 Å 诱导契合柔性** 的前提下同步协同生成结合剂骨架、序列与界面，再经 **4 Å 界面锁定 + `MPNN_sol` 核心/表面重设计** 与 **AF2-Monomer 无偏重预测 + Rosetta 9 项物理硬阈值过滤**。在涵盖细胞受体、无天然同源物从头β桶、结构蛋白、高电荷过敏原与多结构域核酸酶的 **12 个极难靶点** 上，BindCraft 实现了 **10%–100%（平均 46.3%）** 的湿实验成功率，无需高通量建库筛选或亲和力成熟即可直出纳摩尔级功能性结合剂，并首次实现将设计微蛋白直接插入 **AAV6 VP3 497–498 位点** 完成细胞特异性基因递送重靶向。

## 一、研究背景与范式痛点：为什么需要“一击命中（One-shot）”？

蛋白质几乎不孤立发挥功能，而是依赖蛋白质–蛋白质相互作用（PPI）执行信号转导、免疫调控、催化与细胞组装。传统结合蛋白（抗体、纳米抗体、DARPins）依赖动物免疫、抗体库展示或定向进化，不仅周期长、成本高，而且极难精确指定结合表位（epitope）。

在计算蛋白设计领域，此前经历了两代范式演进，但均存在结构性瓶颈：

1. **第一代：基于物理能函数的刚性对接（Rosetta / RIFdock）**
   - 依赖预定义支架（scaffold）与刚性靶蛋白表面对接并进行侧链优化。
   - **核心痛点**：湿实验成功率极低（$< 0.1\%$），需要合成并筛选数万条设计，且刚性假设难以适配许多天然动态结合位点。
2. **第二代：深度学习骨架扩散 + 逆折叠（RFdiffusion + ProteinMPNN + AF2 过滤）**
   - RFdiffusion 在刚性靶点表面生成无侧链骨架，再交由 ProteinMPNN 填充序列，最后靠 AF2 复合物预测筛出合理界面。
   - **核心痛点**：骨架生成阶段“看不到”精细侧链相互作用，靶点骨架全程锁死（刚性靶点局限），导致骨架生成与功能性界面设计之间存在显著鸿沟（gap），最终仍高度依赖 AF2 事后“大海捞针”。

> [!tip] 物理直觉：BindCraft 如何一举打破“刚性靶点”与“生成-过滤割裂”？
> 既然大家最后都要用 AlphaFold2 来裁判一个复合物界面是否可信，为什么不直接把 AF2 当作“可微分的物理-进化引擎”，通过反向传播把界面误差梯度直接灌回序列空间，让 AF2 自己“画”出既能折叠又能紧密咬合靶点的结合剂？更重要的是，BindCraft 在每一步迭代都重新预测 **靶点–结合剂复合物**，从而天然释放了靶蛋白侧链与骨架的 **诱导契合（induced-fit）柔性**（靶蛋白 $C_\alpha$ RMSD 可达 **0.5–5.5 Å**），就像给靶蛋白装上了可微调的“记忆海绵”，而非硬邦邦的石膏模具。

## 二、全文图表与扩展数据总览索引

| 编号 | 所在页码 | 图表标题与核心内容 | 关键定量证据 |
| :--- | :--- | :--- | :--- |
| **Fig. 1** | p. 484 (PDF p. 2) | BindCraft 四步闭环管线与 12 个跨类别靶点全景 | 平均湿实验成功率 **46.3%**（10%–100%），涵盖受体、过敏原、从头β桶、结构蛋白、核酸酶 |
| **Fig. 2** | p. 486 (PDF p. 4) | 细胞表面受体结合剂与 CLDN1 抗肠毒素功能验证 | PD-1（$<1$ nM）、PD-L1（615 nM）、IFNAR2（260 nM）、CD45（14.7 nM）、CLDN1（$<200$ nM，保护细胞抗 CpE 致死） |
| **Fig. 3** | p. 488 (PDF p. 6) | 常见过敏原表位遮蔽、晶体结构验证与患者血清 IgE 阻断 | Der f7（12.8 nM，晶体 1.7 Å）、Der f21（793 nM，晶体 3.1 Å）、Bet v1（120 nM，阻断患者血清 IgE 达 50%） |
| **Fig. 4** | p. 489 (PDF p. 7) | 多结构域核酸引导核酸酶（SpCas9 与 CbAgo）抑制 | SpCas9（6/6，100% 成功率，抑制 HEK293T 编辑 + Cryo-EM）；CbAgo（2/12，5 nM，$k_{\text{cat}}$ 降 **80 倍**） |
| **Fig. 5** | p. 490 (PDF p. 8) | AAV6 病毒载体 VP3 497–498 插入重靶向基因递送 | HER2（17× SNR）、PD-L1（最高 100× SNR，b202 在 MOI $10^5$ 下 47% vs 5.8%，可被抗 PD-L1 抗体阻断） |
| **Extended Data Fig. 1** | PDF p. 17–18 | 计算机模拟基准：靶点柔性、负螺旋损失、GPU 耗时、界面氨基酸偏好、折叠/界面新颖性 | 靶点 $\text{RMSD}_{C\alpha}$ 0.5–5.5 Å；负螺旋权重 `-3` 产出全 β 结合剂；PDB 平均折叠 TM = 0.62，界面 TM = 0.15 |
| **Extended Data Fig. 2** | PDF p. 19–20 | 细胞受体结合模式、SEC-MALS 寡聚态、竞争实验与正交特异性 | Pembrolizumab/DBL2_04/IFNA2 竞争验证；Ig-like 受体间零脱靶且 `i_pTM` 精准区分 |
| **Extended Data Fig. 3** | PDF p. 21–22 | BBF-14 从头β桶晶体结构与电子密度、SAS-6 单体/二聚体结合与环状组装兼容 | BBF-14–b4 $K_d = 20.9$ nM，晶体 $\text{RMSD}_{C\alpha} = 1.7$ Å；SAS-6–b4 单体 5.7 μM / 二聚体 4.2 μM |
| **Extended Data Fig. 4** | PDF p. 23 | 过敏原复合物电子密度图（P2₁/C121）、SEC-MALS 与交叉特异性 | Der f7–b2 单体（13.2 kDa）、Der f21–b10 二聚（27.8 kDa）、Bet v1–b2 二聚（22.6 kDa）；10 μM 下零交叉结合 |
| **Extended Data Fig. 5** | PDF p. 24 | SpCas9 Cryo-EM 2D/局部分辨率与对接、CbAgo BLI/SEC 竞争验证 | SpCas9 局部分辨率图；CbAgo–b2 $K_d = 5$ nM；gDNA 加入破坏 CbAgo–b2 复合物证实占据 gDNA 通道 |
| **Extended Data Fig. 6** | PDF p. 25 | AAV 小规模上清直转筛选流程、病毒滴度与稳转细胞受体表达 | 21 株 AAV 变体滴度分布在 $1.7 \times 10^7$ 至 $8.5 \times 10^9$ vg/mL；APC 抗体流式确认 HER2/PD-L1 过表达 |
| **Extended Data Fig. 7** | PDF p. 26 | 跨管线预测精度基准（AF2-Monomer vs Multimer）及 AF2 vs AF3 对比 | AF2 `i_pTM` 是极佳二分类器，但 AF3（含 MSA 与模板）仍存在大量假阳性 |
| **Extended Data Table 1** | PDF p. 27 | 4 套 X 射线晶体学数据收集与精修统计表 | `9HAC`（BBF-14–b4, 3.10 Å）、`9HAD`（DerF21–b10, 2.75 Å）、`9HAE`（DerF7–b2 P2₁, 2.22 Å）、`9HAF`（DerF7–b2 C2, 2.99 Å） |

## 三、BindCraft 核心架构与算法深度拆解

### 3.1 端到端四步闭环架构与“防过拟合交叉验证”机制

BindCraft 的核心工程哲学在于**用不同训练分布的模型相互制衡，杜绝神经网络“自产自销”式的对抗性幻觉（adversarial hallucination）**。

![BindCraft 四步闭环架构与防过拟合交叉验证机制](../attachments/Zotero/pacesa2025Oneshot/concept1_bindcraft_closed_loop.webp)

> [!tip] 原理插图导读
> 上图展示了 BindCraft 的四步闭环流水线：
> 1. **阶段 1（AF2-Multimer 反向传播协同生成）**：以靶蛋白 PDB 模板和随机初始化的结合剂序列为输入，在单序列模式（single-sequence mode）下通过 ColabDesign 对 **AF2-Multimer 全部 5 套模型权重**进行反向传播，每步随机切换 5 套权重之一防止对单模型过拟合，生成 $L \times 20$ 维序列梯度并同步塑形骨架、序列与界面；同时允许靶蛋白侧链和骨架产生 **0.5–5.5 Å** 的诱导契合柔性（开启 `rm_target_seq` 掩蔽模板序列仅保留 $C_\alpha$ 坐标时柔性还可进一步放大）。
> 2. **阶段 2（界面锁定 + `MPNN_sol` 非界面重设计）**：AF2 幻觉生成的序列往往存在溶解度低、表达差的问题。BindCraft 将靶点界面 **4 Å 半径以内** 的结合剂残基严格锁定，仅使用 **SolubleMPNN（`MPNN_sol`）**（采样温度 $T = 0.1$，骨架噪声 $0.0$，全局排除半胱氨酸 Cys）为剩余的疏水核心与溶剂暴露表面生成 **20 条新序列**，每条轨迹最多仅允许 **2 条**序列通过最终过滤以保障界面多样性。
> 3. **阶段 3（AF2-Monomer 无偏重预测）**：将 `MPNN_sol` 优化后的复合物序列送入 **AF2-Monomer**（仅在单体蛋白上训练的 Model 1 和 Model 2 模板模型，3 recycles，单序列模式）进行重新预测。由于 AF2-Monomer 从未在 PPI 复合物上训练过，它没有 PPI 记忆偏置，能极为严苛地剔除 AF2-Multimer 的虚假幻觉。
> 4. **阶段 4（Rosetta 物理精修与 9 条硬阈值门控）**：对 AF2-Monomer 预测的两个模型分别执行 Rosetta `FastRelax`（200 步能量最小化）与 `InterfaceAnalyzer`（开启侧链与骨架微调），最后通过 **9 条 AF2 + Rosetta 联合硬阈值** 筛选出高置信度候选者。

```mermaid
flowchart LR
    A["靶蛋白 PDB 结构<br/>(可选热点 / 长度范围)"] --> B["Stage 1: AF2-Multimer 反向传播<br/>(5套权重随机切换, L×20 梯度)<br/>靶点柔性 0.5–5.5 Å"]
    B --> C{"轨迹初筛:<br/>pLDDT >= 0.7?<br/>接触数 >= 7? 无严重冲突?"}
    C -- "否 (丢弃)" --> B
    C -- "是" --> D["Stage 2: 锁定界面 4 Å 残基<br/>MPNN_sol 重设计核/表<br/>(T=0.1, 20条/轨迹, 去Cys)"]
    D --> E["Stage 3: AF2-Monomer 无偏重预测<br/>(Model 1&2 模板, 3 recycles, 单序列)"]
    E --> F["Stage 4: Rosetta FastRelax (200步)<br/>+ InterfaceAnalyzer 物理打分"]
    F --> G{"9 项硬阈值过滤<br/>(每轨迹最多留 2 条)"}
    G -- "未达标 (循环至 >=100 条)" --> B
    G -- "达标 (按 i_pTM 排序)" --> H["从 Top 20 精选 10 条<br/>直接湿实验验证"]
```

> [!info] 为什么设计阶段用 AF2-Multimer，而过滤阶段必须换用 AF2-Monomer？
> 作者在正文（p. 485）与 Methods（p. 12）中专门做了交叉对照实验（各跑 200 条轨迹）：
> - **AF2-Multimer 负责设计**：因其训练自蛋白复合物，比 AF2-Monomer 幻觉出的界面平均 **大 20%**，包含更多柔性环（loop）比例且置信度更高，适合从零构建大而互补的结合面。
> - **AF2-Monomer 负责过滤**：仅在单体蛋白上训练，缺乏 PPI 过拟合偏置，反而成为极佳的“独立第三方裁判”。

### 3.2 九项复合损失函数（Design Loss Function）与精确权重

在反向传播优化阶段，BindCraft 将多目标物理与几何约束整合为 9 项加权复合损失函数（Methods p. 11），经反向传播产生 $L \times 20$（$L$ 为结合剂长度）位置特异性误差梯度，通过随机梯度下降（SGD）迭代更新输入序列：

| 序号 | 损失项名称 | 默认权重 | 物理与几何意义 |
| :---: | :--- | :---: | :--- |
| 1 | 结合剂置信度 `pLDDT` | `0.1` | 鼓励结合剂自身形成稳定、高置信度的局部立体化学结构 |
| 2 | 界面置信度 `i_pTM` | `0.05` | 鼓励复合物界面整体取向与结合可信度 |
| 3 | 结合剂内部归一化 `pAE` | `0.4` | 约束结合剂自身跨残基相对位置误差，确保整体折叠紧密 |
| 4 | 结合剂–靶点间归一化 `pAE` | `0.1` | 降低跨链相对位置不确定性，锁死结合构象 |
| 5 | 结合剂内部残基接触损失 | `1.0` | 形成致密的内部残基接触网络与疏水核心 |
| 6 | 靶点–结合剂界面残基接触损失 | `1.0` | 驱动结合剂紧贴靶点；若指定热点（hotspots），则将靶点其余区域从该损失中掩蔽（mask）；若未指定则由综合损失自动发现最佳位点 |
| 7 | 结合剂回转半径（Radius of gyration） | `0.3` | 防止结合剂过度伸展成松散链条，维持紧凑球状折叠 |
| 8 | **螺旋损失（Helicity loss）** | **`-0.3`** | 惩罚（负权重）或促进（正权重）每隔 3 个残基（$i \to i+3$）的骨架接触；默认 `-0.3` 避免清一色全 α 螺旋，调至 `-3` 可强制生成全 β 折叠结合剂 |
| 9 | **可选 N/C 端距离损失** | **`0.1`** | 拉近结合剂 N 端与 C 端的空间距离，便于无缝拼接嵌入目标蛋白环区（如 AAV6 衣壳 VP3 497–498 位点） |

### 3.3 四阶段连续-离散序列梯度优化退火机制

神经网络梯度下降天然运行在连续实数空间，但真实蛋白质由 20 种离散氨基酸组成。如果直接暴力取 `argmax`，界面微小的侧链几何错配就会导致结合崩溃。BindCraft 设计了极其精巧的 **四阶段序列离散化退火协议（总计 140 步）**（Methods p. 11）：

![四阶段连续-离散序列梯度优化与退火机制](../attachments/Zotero/pacesa2025Oneshot/concept2_four_stage_optimization.webp)

> [!tip] 原理插图导读
> 上图直观拆解了序列表示从“连续云雾”一步步坍缩为“离散晶体”的四个阶段：
> - **Stage 1（连续 Logit 线性混合探索：50 + 25 = 75 步）**：在每个位点同时考量多种氨基酸，序列表示定义为连续 logits 与 softmax 的线性混合：
>   $$S_{\text{stage1}} = (1 - \lambda)\cdot \text{logits} + \lambda \cdot \text{softmax}\!\left(\frac{\text{logits}}{T}\right), \quad \lambda = \frac{\text{step}+1}{\text{iterations}},\ T = 1.0$$
>   **关键工程巧思**：在第 **50 步**设置早停闸门（early stopping），直接砍掉 AF2 置信度差的轨迹（因为这类轨迹极少收敛）；同时检测是否出现 **β-sheet 轨迹**——一旦检测到 β 折叠，立刻将 AF2 的 `recycles` 从 **1 次提升至 3 次**，因为 β 折叠涉及长程氢键配对，单次 recycle 容易预测失真；随后继续优化 25 步。
> - **Stage 2（Softmax 温度退火收敛：45 步）**：去掉原始 logits 项，仅用带温度参数的 $\text{softmax}(\text{logits}/T)$ 将概率分布逐步锐化，温度按二次函数从 $1.0$ 降至 $0.01$，并同步缩放学习率实现学习率衰减：
>   $$T(\text{step}) = 10^{-2} + \left(1 - 10^{-2}\right)\left(1 - \frac{\text{step}+1}{\text{iterations}}\right)^2$$
> - **Stage 3（直通估计器 Straight-Through Estimator, STE：5 步）**：前向传播喂给 AF2 严格的 **One-hot 离散序列**，让网络提前适应离散化冲击；反向传播时绕过不可微的 `argmax`，继续沿 Softmax 分布回传平滑梯度。
> - **Stage 4（One-hot 离散贪心微调：15 步）**：彻底进入真实离散序列空间。每步按结合剂长度 $L$ 的 $5\%$（$X = 0.05 \times L$）从上一阶段 Softmax 概率分布中独立采样 $X$ 个随机突变并逐一评估，仅保留令总损失最低的突变。最终剔除 `pLDDT < 0.7`、界面接触数 `< 7` 或存在显著主链冲突的轨迹。

### 3.4 九条硬阈值过滤标准与全流程推荐配置

通过 `MPNN_sol` 优化、AF2-Monomer 重预测与 Rosetta FastRelax（200 步）后，候选设计必须同时跨过 **9 条硬阈值红线**（Methods p. 11）：

| 编号 | 过滤指标 | 阈值要求 | 来源工具 | 设计意图与防雷逻辑 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | 复合物置信度 `pLDDT` | **`> 0.8`** | AF2-Monomer | 保证整体三维骨架高置信度折叠 |
| 2 | 界面置信度 `i_pTM` | **`> 0.5`** | AF2-Monomer | 核心二分类指标，筛选真实 PPI 复合物 |
| 3 | 界面预测对齐误差 `i_pAE` | **`< 0.35`** | AF2-Monomer | 归一化跨链对齐误差，确保结合取向刚性稳定 |
| 4 | 界面形状互补度 `SC` | **`> 0.60`** | Rosetta | 量化凹凸咬合紧密程度，过滤“悬空”假界面 |
| 5 | 界面氢键数量 | **`> 3`** | Rosetta | 保证界面极性特异性与定向识别能力 |
| 6 | 界面未饱和埋藏氢键 | **`< 4`** | Rosetta | 严控去溶剂化能量惩罚（desolvation penalty），防止极性基团被强行埋入疏水口袋 |
| 7 | 结合剂表面疏水性 | **`< 35%`** | Rosetta | 防止蛋白非特异性黏附、聚集与表达沉淀 |
| 8 | 结合态 vs 游离态 $\text{RMSD}$ | **`< 3.5 Å`** | AF2-Monomer | 保证结合剂为预组织构象，减少结合时的构象熵损失 |
| 9 | 界面 Lys + Met 总数 | **`< 3`** | Rosetta | 限制过长柔性带电赖氨酸与易氧化甲硫氨酸在界面的富集 |

- **多样性控制与采样推荐**：每条独立 AF2 轨迹最多仅放行 **2 条** `MPNN_sol` 序列；作者建议持续循环采样直至累积 **$\ge 100$ 条**通过过滤的设计（通常需采样 **300–3,000 条轨迹**），随后按 `i_pTM` 降序排列，从 **Top 20 中精选 10 条**送湿实验测试。

### 3.5 图解：Fig. 1 与 Extended Data Fig. 1 深度剖析

![Figure 1: BindCraft 管线概览与 12 个测试靶点全景](../attachments/Zotero/pacesa2025Oneshot/fig1_pipeline_and_targets.webp)

- **Fig. 1a（管线示意图）**：从左至右依次展示靶蛋白输入 → AF2-Multimer 迭代协同生成骨架与序列 → `MPNN_sol` 保留界面并重设计非界面核心/表面 → AF2-Monomer 验证与过滤的端到端流程。
- **Fig. 1b（12 个跨类别靶点全景）**：绿色区域为实际参与设计的结构域，灰色区域被裁剪排除以节约显存；蓝框为湿实验 SPR/BLI 验证成功数/测试总数，黄框为未经实验序列优化测得的最高亲和力 $K_d$，橙框为因拟合欠佳给出的表观估计值 $K_d^*$（PD-1 以二价 Fc 融合形式测试）。
- **Extended Data Fig. 1（五大计算机模拟基准结论）**：
  - **Panel a（靶点构象柔性）**：设计前后靶蛋白主链 $\text{RMSD}_{C\alpha}$ 分布在 **0.5–5.5 Å**，如 SpCas9、IFNAR2、CLDN1 等均发生明显局部构象重排；若开启 `rm_target_seq` 掩蔽靶点模板序列，柔性还可进一步提高。
  - **Panel b（负螺旋损失的定量调控）**：在 PD-L1 上扫描 `weights_helicity` $\in \{+1, 0, -0.3, -1, -2, -3\}$（每组 200 条轨迹），当权重从 $+1$ 降至 $-3$ 时，结合剂 β-sheet 含量从接近 0% 飙升至中位数约 55% 以上，可生成全 β 折叠结合剂（代价是计算机模拟通过率有所下降）。
  - **Panel c（算力效率对标 RFdiffusion）**：在 PD-L1、IFNAR2、BBF-14、Der f7 四个靶点与 3 种长度区间（60–70、120–130、180–190 aa）下，生成 100 条通过过滤的设计所需的 GPU 小时数与 RFdiffusion 相当（注意 BindCraft 采用了 2 个 AF2 模板模型评估，而 RFdiffusion 基准仅用单模型）。
  - **Panel d（界面氨基酸分布差异）**：对比 1,214 个 BindCraft 设计与 1,207 个 RFdiffusion 设计，发现 **RFdiffusion 生成的界面显著低估大体积/芳香族氨基酸（如 Phe、Tyr、Trp、Met、His 等）**，而 BindCraft 能自然招募更丰富的大侧链残基实现高形状互补。
  - **Panel e（结构与界面新颖性）**：通过 Foldseek（TMalign 模式）检索 PDB，191 个 BindCraft 设计的平均折叠 TM-score 为 **0.62**、序列一致性仅 **14.4%**；通过 PPIRef（界面 6 Å 半径）+ USalign 检索天然 PPI 界面，平均界面 TM-score 仅 **0.15**，证明 BindCraft 创造了与自然界截然不同的全新结合界面。

## 四、12 个跨类别极难靶点的全量湿实验战绩解剖

### 4.1 全量湿实验核心数据总表

| 靶点类别 | 靶点名称 | 成功数 / 测试数 | 湿实验成功率 | 最优亲和力 $K_d$（无优化） | 测定方法与形式 | 结构 / 功能验证亮点 |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **细胞表面受体** | **PD-1** | 13 / 53 | 24.5% | $K_d^* < 1\text{ nM}$ | BLI（二价 Fc 融合） | 与抗 PD-1 单抗 Pembrolizumab（$K_d = 27\text{ pM}$）竞争同一表位 |
| **细胞表面受体** | **PD-L1** | 7 / 9 | 77.8% | $K_d^* = 615\text{ nM}$ | SPR | SEC-MALS 显示溶液二聚但与 PD-L1 1:1 结合；与从头结合剂 DBL2_04 竞争，结合模式不同于 PD-1 |
| **细胞表面受体** | **IFNAR2** | 3 / 9 | 33.3% | $K_d = 260\text{ nM}$ | SPR | 溶液单体（10.1 kDa），与天然细胞因子 IFNA2 竞争结合位点，Ig-like 受体间零脱靶 |
| **细胞表面受体** | **CD45** | 4 / 16 | 25.0% | $K_d = 14.7\text{ nM}$ | SPR | 无已知结合位点的重度 N-糖基化四结构域受体，精准靶向 d3–d4 连接区 |
| **细胞表面受体** | **CLDN1** | 6 / 7 | 85.7% | $K_d^* < 200\text{ nM}$ | SPR（sCLDN1）+ MST（WT） | 借可溶类似物 sCLDN1 预筛，b9/b12 浓度依赖性保护 Sf9 细胞免受 CpE 肠毒素致死 |
| **从头设计蛋白** | **BBF-14** | 6 / 11 | 54.5% | $K_d = 20.9\text{ nM}$ | SPR | 无天然同源物的从头 β 桶；X 射线晶体（`9HAC`, 3.10 Å）验证 $\text{RMSD}_{C\alpha} = 1.7\text{ Å}$ |
| **结构蛋白** | **SAS-6** | 3 / 9 | 33.3% | $5.7\text{ }\mu\text{M}$ / $4.2\text{ }\mu\text{M}$ | SPR（单体 / 二聚体） | 中心粒组装核心蛋白，兼容寡聚体形态，与单抗样结合体 $\text{MB}_{\text{CRS6}}$-15 表位重叠 |
| **常见过敏原** | **Der f7** | 4 / 10 | 40.0% | $K_d = 12.8\text{ nM}$ | SPR | 尘螨过敏原；2 套晶体（`9HAE` 2.22 Å / `9HAF` 2.99 Å）验证 $\text{RMSD}_{C\alpha} = 1.7\text{ Å}$ |
| **常见过敏原** | **Der f21** | 4 / 7 | 57.1% | $K_d^* = 793\text{ nM}$ | SPR | 高电荷螺旋表位；晶体（`9HAD`, 2.75 Å / 正文记 2.6 Å）验证 1:1 结合，$\text{RMSD}_{C\alpha} = 3.1\text{ Å}$ |
| **常见过敏原** | **Bet v1** | 2 / 7 | 28.6% | $K_d = 120\text{ nM}$ | SPR | 桦树花粉主要过敏原；C 端螺旋插入配体口袋，与 REGN5713 竞争，阻断患者血清 IgE 达 **50%** |
| **多结构域核酸酶** | **SpCas9** | 6 / 6 | **100%** | $K_d^* \approx 267\text{ nM}$ | SPR（约 300 nM） | 靶向 REC1 高电荷 gRNA 口袋；抑制 HEK293T 基因编辑（优于 AcrIIC2）+ Cryo-EM 密度验证 |
| **多结构域核酸酶** | **CbAgo** | 2 / 12 | 16.7% | $K_d = 5\text{ nM}$ | BLI | 首个 Argonaute 蛋白抑制剂；b2 令 $k_{\text{cat}}$ 暴跌 **80 倍**（b3 降 40 倍），占据 gDNA 结合通道 |

> [!note] 关于“平均成功率 46.3%（范围 10%–100%）”的统计口径说明
> 原文 Conclusions（p. 491）报告跨 12 个靶点的湿实验成功率为 **10%–100%**，平均值 **46.3%**。若仅对 Fig. 1b 中 12 个体外靶点直接求算术平均约为 48.1%（最低为 CbAgo 16.7%），而若纳入 AAV 靶向测试的 HER2（1/10 = **10%**）等，下限即对应 **10%**。本文忠实保留原文总表与各分靶点原始分子/分母数据。

### 4.2 细胞表面受体与膜蛋白抗毒素保护（Fig. 2 & Extended Data Fig. 2–3）

![Figure 2: 细胞表面受体结合剂设计与 CLDN1 抗肠毒素功能验证](../attachments/Zotero/pacesa2025Oneshot/fig2_cell_surface_receptors.webp)

1. **免疫检查点与细胞因子受体（Fig. 2a–h & Extended Data Fig. 2a–h）**：
   - **PD-1（Fig. 2a–b）**：早期概念验证测试了 53 条设计（二价 Fc 融合），13 条结合，最优 `binder2` 因极慢解离与亲合力效应测得 $K_d^* \le 1\text{ nM}$；在 BLI 竞争实验中无法置换高亲和力单抗 Pembrolizumab（$K_d = 27\text{ pM}$），证实二者表位重叠（Extended Data Fig. 2a）。此后作者信心大增，将后续靶点测试量锐减至个位数到十几条。
   - **PD-L1（Fig. 2c–d）**：仅测 9 条即中 7 条，`binder4` 的 $K_d^* = 615\text{ nM}$。SEC-MALS 显示游离态 `binder4` 为二聚体（19.2 kDa），但与 PD-L1-Fc 形成 1:1 复合物（124.2 kDa vs PD-L1-Fc 114.1 kDa，Extended Data Fig. 2b）；与已知从头结合剂 `DBL2_04` 竞争同一位点（Extended Data Fig. 2c），却采用与天然 PD-1 截然不同的结合姿态（Extended Data Fig. 2d）。
   - **IFNAR2（Fig. 2e–f）**：测 9 中 3，`binder5` 亲和力 $K_d = 260\text{ nM}$，溶液单体（10.1 kDa，Extended Data Fig. 2e），与天然配体 IFNA2 竞争结合位点（Extended Data Fig. 2f–g）。
   - **正交特异性（Extended Data Fig. 2h）**：将 `PD-L1_b4`、`IFNAR2_b5`、`PD1_b4` 在 1 μM 浓度下交叉测试这三种结构高度相似的免疫球蛋白样（Ig-like）受体，**零脱靶结合**，且 AF2 `i_pTM` 完美区分靶向（0.76–0.85）与脱靶（0.08–0.17）。
   - **无已知结合位点的重度糖基化受体 CD45（Fig. 2g–h）**：CD45 胞外域含 4 个重度 N-糖基化的 Ig 样结构域（d1–d4），缺乏明确配体位点。测试 16 条中 4 条，`binder1` 达 $K_d = 14.7\text{ nM}$，精准结合于 **d3–d4 结构域交界处**。
2. **四次跨膜蛋白 CLDN1 的“可溶类似物桥接”策略（Fig. 2i–l & Extended Data Fig. 2i）**：
   - 紧密连接蛋白 Claudin-1（CLDN1）缺乏独立胞外域，直接表达筛选极难。作者巧妙利用前期设计的**可溶类似物 sCLDN1**（保留天然胞外表位）作为诱饵设计并预筛 7 条结合剂，**6 条**结合 `sCldn1-14` 和 `sCldn1-18`，其中 `CLDN1-b12` 呈纳摩尔级亲和力（$<200\text{ nM}$，Fig. 2j）。
   - **细胞抗毒素保护（Fig. 2i, k）**：产气荚膜梭菌肠毒素（CpE）结合 CLDN1 后寡聚成孔致细胞死亡。在表达野生型 CLDN1 的 Sf9 细胞中，`CLDN1-b12` 与 `CLDN1-b9`（来自同一条轨迹、共享界面残基）呈浓度依赖性抑制 CpE 细胞毒性，保护效力媲美已知 CpE 抑制剂 COP4 Fab。
   - **MST 直接竞争验证（Fig. 2l）**：微量热泳动（MST）证实 `CLDN1-b12` 直接结合野生型 CLDN1，预孵育后彻底阻断 CpE 结合。由于 CpE 对 CLDN4 的亲和力高出约 400 倍，结合剂无法保护 CLDN4 表达细胞。
3. **无天然同源物的从头 β 桶 BBF-14 与中心粒结构蛋白 SAS-6（Extended Data Fig. 3）**：
   - **BBF-14**：β 桶极少作为天然 PPI 伙伴，且 BBF-14 是完全从头设计的蛋白，**零进化同源序列**。BindCraft 测试 11 条中 6 条，最优 `binder4` 为混合 α/β 折叠（由分裂 β-sheet 与螺旋共同构成界面，且 β 界面由**侧链相互作用而非主链氢键**介导），$K_d = 20.9\text{ nM}$。3.10 Å 晶体结构（PDB `9HAC`）与设计模型按靶点对齐后主链 $\text{RMSD}_{C\alpha} = \mathbf{1.7\text{ Å}}$，铁证 BindCraft 纯靠结构物理与深度学习先验即可设计界面，不依赖共进化信息。
   - **SAS-6**：测试 9 条中 3 条，`binder4` 结合单体 CrSAS-6（$K_d = 5.7\text{ }\mu\text{M}$）与二聚体（$4.2\text{ }\mu\text{M}$），兼容高阶环状寡聚体组装，且结合位点与已知可改变 SAS-6 组装形态的单体抗体 $\text{MB}_{\text{CRS6}}$-15 重叠。

### 4.3 高电荷常见过敏原的表位遮蔽与患者血清 IgE 阻断（Fig. 3 & Extended Data Fig. 4）

![Figure 3: 常见过敏原表位遮蔽、晶体结构比对与患者血清 IgE 阻断](../attachments/Zotero/pacesa2025Oneshot/fig3_allergens.webp)

过敏原表面通常高度带电，传统计算设计偏爱疏水口袋，往往束手无策。BindCraft 在三大临床常见过敏原上全部告捷：

1. **尘螨过敏原 Der f7（Fig. 3a–b & Extended Data Fig. 4a–c）**：测试 10 中 4，`binder2` 亲和力达 **$K_d = 12.8\text{ nM}$**，溶液单体（13.2 kDa）。解析了两种晶型（P2₁ 2.22 Å `9HAE` 与 C121/C2 2.99 Å `9HAF`）的复合物晶体结构，按 Der f7 对齐后主链 $\text{RMSD}_{C\alpha} = \mathbf{1.7\text{ Å}}$，且精准命中与抗 Der f7 小鼠单抗相同的表位。
2. **尘螨过敏原 Der f21（Fig. 3c–d & Extended Data Fig. 4d–e）**：测试 7 中 4，`binder10` 表观 $K_d^* = 793\text{ nM}$。尽管溶液中呈二聚体（27.8 kDa），晶体结构（PDB `9HAD`，Extended Data Table 1 精修分辨率 2.75 Å，正文记 2.6 Å）证实其以 **1:1 模式**结合 Der f21 高电荷螺旋位点；主链 $\text{RMSD}_{C\alpha} = \mathbf{3.1\text{ Å}}$，偏差源于界面处一个酪氨酸（Tyr）的侧链旋转异构体（rotamer）取向变化。
3. **桦树花粉主要过敏原 Bet v1（Fig. 3e–i & Extended Data Fig. 4f–g）**：Bet v1 导致高达 95% 的桦树花粉过敏。测试 7 中 2，`binder2` 的 $K_d = 120\text{ nM}$，溶液二聚（22.6 kDa），与 Bet v1 形成 27.8 kDa 的 **1:1 复合物**（Fig. 3f）。其 C 端螺旋巧妙插入 Bet v1 的配体结合口袋，与再生元（Regeneron）三抗鸡尾酒中的 **REGN5713** 占据重叠表位（SPR 竞争证实 REGN5713 固定 Bet v1 后 REGN5714 仍可结合而 `binder2` 被阻断，Fig. 3g–h）。
   - **患者血清功能验证（Fig. 3i）**：在 3 位桦树过敏患者高滴度抗 Bet v1 IgE 血清阻断 ELISA 实验中，三抗鸡尾酒 REGN 阻断率达 90%，而 BindCraft 设计的**单条 `binder2`** 在 3 位供体中的 2 位实现了高达 **50% 的 IgE 阻断**——与文献报道的单一单抗阻断率相当！
   - **超高特异性（Extended Data Fig. 4g）**：即使在 **10 μM** 高浓度下，三种抗过敏原结合剂彼此间也完全无交叉反应。

### 4.4 攻克“不可成药”核酸结合面：SpCas9 与 CbAgo（Fig. 4 & Extended Data Fig. 5）

![Figure 4: 多结构域核酸引导核酸酶 SpCas9 与 CbAgo 的从头抑制剂设计](../attachments/Zotero/pacesa2025Oneshot/fig4_nucleases.webp)

核酸结合界面面积大、电荷密度高且常呈凸面，小分子几乎无法靶向。BindCraft 在两大核心核酸酶上实现了突破：

1. **CRISPR–SpCas9 人工抗 CRISPR 蛋白（Fig. 4a–d & Extended Data Fig. 5a–d）**：
   - 靶向 SpCas9 的双叶 **REC1 结构域**高电荷 guide RNA（gRNA）结合口袋（Fig. 4a）。**6 条测试设计 100% 全部结合全长 apo-SpCas9**，最优 `binder3` 与 `binder10` 的表观 SPR $K_d^*$ 约 267–300 nM。
   - **Cryo-EM 验证（Fig. 4b–c & Extended Data Fig. 5a–d）**：尽管 apo-SpCas9 构象高度动态导致局部区域分辨率受限（无法搭建原子模型），但在 REC1 位点清晰观测到结合剂电子密度，成功对接 `binder3`（EMD-53510）与 `binder10`（EMD-53511）。*(精读勘误注：原图 Fig. 4b/c 面板内标字分别为 Binder10 与 Binder3，而图注文字 b/c 顺序写反；对照 Extended Data Fig. 5c/d 可确认为 c=binder3、d=binder10。)*
   - **哺乳动物细胞基因编辑抑制（Fig. 4d）**：在 HEK293T 细胞（靶向 *NSD2* 基因）中共转染测试中，所有 6 条设计均显著降低 SpCas9 基因编辑效率，**抑制效力超越天然抗 CRISPR 蛋白 AcrIIC2**（后者以不同机制阻断 gRNA 加载），而阻断靶 DNA（tDNA）结合的 AcrIIA2/AcrIIA4 几乎完全消除编辑，凸显不同作用机制的调控梯度。
2. **全球首个原核 Argonaute（CbAgo）蛋白抑制剂（Fig. 4e–g & Extended Data Fig. 5e–h）**：
   - 此前自然界从未发现过任何 Argonaute 核酸酶的天然蛋白抑制剂。作者针对 *Clostridium butyricum* Argonaute（CbAgo）的 **N-PIWI 通道**与 **PAZ 结构域**（Fig. 4e）测试了 12 条设计，其中 `binder2` 和 `binder3` 强效抑制 tDNA 切割（Fig. 4f）。
   - **酶动力学剧降（Fig. 4g）**：0.4 μM 游离 CbAgo 的初速度常数 $k_{\text{cat}} = 0.004\text{ s}^{-1}$；加入 2 μM `binder2` 后 $k_{\text{cat}}$ 暴跌 **80 倍**至 $5 \times 10^{-5}\text{ s}^{-1}$，加入 `binder3` 后暴跌 **40 倍**至 $9.8 \times 10^{-5}\text{ s}^{-1}$。
   - **机制证实（Extended Data Fig. 5e–h）**：BLI 测得 `binder2` 亲和力达 **$K_d = 5\text{ nM}$**；SEC 显示其与 CbAgo 形成稳定复合物，而加入 16-nt 引导 DNA（gDNA）会破坏该复合物，直接证实 `binder2` 占据了 gDNA 结合通道。

## 五、高阶应用突破：AAV6 病毒载体衣壳重靶向基因递送

### 5.1 负螺旋损失与 N/C 端距离损失的协同工程美学

要将从头设计的微蛋白直接“嫁接”到病毒衣壳表面环（loop）上而不撑破衣壳组装，结合剂必须满足一个严苛的几何条件：**它的 N 端和 C 端必须在三维空间中彼此紧挨着**，才能像发夹一样插进衣壳蛋白的裂口中。

![负螺旋损失调控二级结构拓扑与 N/C 端距离损失驱动 AAV6 衣壳重靶向](../attachments/Zotero/pacesa2025Oneshot/concept3_helicity_and_aav_retargeting.webp)

> [!tip] 原理插图导读
> 上图左右双面板并列呈现了 BindCraft 最具特色的两项“可编程几何损失”：
> - **左图（A. 负螺旋损失调控二级结构拓扑）**：通过调节 `weights_helicity`（从 `+1.0` 经默认 `-0.3` 调至 `-3.0`），控制骨架 $i \to i+3$ 接触的奖惩，驱动设计结果从纯 α 螺旋束平滑过渡到混合 α/β 折叠，直至纯 β 折叠结合剂，打破传统深度生成模型“万物皆螺旋束”的审美单一性。
> - **右图（B. N/C 端距离损失与 AAV6 VP3 497–498 重靶向）**：开启 `N&C termini loss = 0.1` 将微蛋白两末端拉近，两端仅接极短的 `-(GSG)1-` 柔性连接肽；同时对 AAV6 衣壳引入 **5 个敲除点突变**（`K459S`/`K531E` 去除肝素结合，`V473D`/`N500E`/`T502S` 去除唾液酸结合）消除天然广谱嗜性，再将微蛋白插入 **VP3 497–498 位点（VR-V 三重对称轴环区）**，与敲除质粒按 **1:2 比例**共转染组装嵌合衣壳，最终实现绕过生化预筛的直接细胞转导重靶向。

### 5.2 Fig. 5 与 Extended Data Fig. 6 逐 Panel 解剖

![Figure 5: 基于 BindCraft 微蛋白插入的 AAV6 靶向基因递送重编程](../attachments/Zotero/pacesa2025Oneshot/fig5_aav_retargeting.webp)

- **Fig. 5a–b（去靶向 + 嵌合重靶向机制）**：野生型 AAV6（AAV WT）通过细胞表面聚糖实现非特异性感染；5 点敲除突变体（AAV KO）丧失感染力；将结合剂插入 VP3 497–498 位点并与 KO 亚基以 1:2 比例嵌合组装（AAVeng），赋予病毒全新的从头 PPI 识别能力。
- **Fig. 5c & Extended Data Fig. 6（免生化预筛的小规模上清直转筛选）**：因为 BindCraft 成功率极高，作者直接把 24 孔板包装细胞的上清液转移到稳转过表达 HER2 或 PD-L1 的 HEK293（HEKExpress）细胞上测 GFP 阳性率。仅筛 **10 个 HER2 设计**即命中 `HER2-b1`（信噪比 **17×**），仅筛 **11 个 PD-L1 设计**即命中 **4 个**特异性变体：`PD-L1-b200`（**100×**）、`b201`（**61×**）、`b202`（**27×**）、`b203`（**16×**），且病毒滴度保持在 $10^7$–$10^9$ vg/mL 级别（Extended Data Fig. 6b）。
- **Fig. 5d–g（归一化 MOI 验证与抗体阻断铁证）**：在 300 mL 生物反应器放大并在归一化感染复数 $\text{MOI} = 1 \times 10^5\text{ vg/cell}$ 下定量（Fig. 5f）：WT 对两种细胞无差别狂轰（98% vs 96%），KO 几乎归零（0.9% vs 0.6%），而 `HER2-b1`（18% vs 8.3%）与 `PD-L1-b202`（**47% vs 5.8%**）均展现显著靶向富集。加入靶向同一位点的抗 PD-L1 抗体后，`PD-L1-b202` 对 PD-L1(+) 细胞的转导被**完全阻断**（Fig. 5g），证明基因递送严格由设计的微蛋白界面介导。

## 六、晶体学数据精读（Extended Data Table 1）与四大诚实局限（Extended Data Fig. 7）

### 6.1 4 套高分辨率复合物 X 射线晶体学精修参数总览

| 复合物（PDB ID） | 空间群 | 分辨率范围（最高壳层） | $R_{\text{merge}}$ | $I/\sigma I$ | 完整度（%） | $R_{\text{work}} / R_{\text{free}}$ | 键长 / 键角 RMSD | 与设计模型 $\text{RMSD}_{C\alpha}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BBF-14–b4** (`9HAC`) | $P1$ | 45.64–3.10 Å (3.55–3.10) | 0.129 (2.56) | 4.15 (0.28) | 90.1 (76.3) | 0.2388 / 0.2840 | 0.004 Å / 0.800° | **1.7 Å** |
| **DerF21–b10** (`9HAD`) | $P2_1$ | 46.98–2.75 Å (3.02–2.75) | 0.057 (2.000) | 6.70 (0.26) | 89.4 (87.9) | 0.2149 / 0.2675 | 0.003 Å / 0.530° | **3.1 Å** |
| **DerF7–b2 P2₁** (`9HAE`) | $P2_1$ | 42.93–2.22 Å (2.30–2.22) | 0.058 (0.640) | 6.25 (0.94) | 95.2 (96.5) | 0.2017 / 0.2361 | 0.003 Å / 0.690° | **1.7 Å** |
| **DerF7–b2 C121** (`9HAF`) | $C2$ | 59.61–2.99 Å (3.18–2.99) | 0.055 (0.601) | 7.77 (1.09) | 94.0 (96.7) | 0.2202 / 0.2734 | 0.004 Å / 0.790° | **1.7 Å** |

### 6.2 作者诚实坦承的四大核心局限与未来方向

> [!warning] 科研批判视角：BindCraft 的 4 大已知短板（Conclusions p. 491 & Extended Data Fig. 7）
> 1. **GPU 算力开销高昂**：通过 AF2-Multimer 网络进行反向传播需要大量显存与计算时间，尤其对大尺寸靶蛋白或长结合剂（180–190 aa）耗时显著上升（Extended Data Fig. 1c 显示有时需数百至上千 GPU 小时产出 100 条过滤后设计）。
> 2. **AF2-Monomer 单序列过滤会误杀真阳性**：虽然 AF2-Monomer 能强力剔除假阳性，但在单序列模式下它过于保守，可能排除了部分潜在的高亲和力结合剂（Extended Data Fig. 7a–b 对比了 EvoPro、RFdiffusion、RIFdock、Masif-seed 在 AF2-Monomer 与 Multimer 下的打分分布）。
> 3. **AlphaFold 3 仍存在大量假阳性**：作者专门评估了用最新发布的 **AlphaFold 3**（开启 MSA 与模板）替代 AF2 过滤的可行性，结果在 Extended Data Fig. 7c 中发现，AF3 对 BindCraft 湿实验验证为“不结合（Non-binder）”的设计仍频繁给出高 `i_pTM` 假阳性预测。
> 4. **`i_pTM` 是极佳二分类器，但不与亲和力 $K_D$ 强相关**：AF2 `i_pTM` 能极其可靠地预测“结合 vs 不结合”，但在已结合的样本内部，它无法准确排序谁是 1 nM、谁是 500 nM（Supplementary Fig. 6）。此外，AF2 本身对单点突变不敏感，在 PPI 界面处存在隐患，因此必须依赖 Rosetta 等正交物理打分函数兜底；而合成蛋白（60–240 aa）的免疫原性与体内递送问题亦需临床前研究进一步解决。

## 七、横向定位：BindCraft vs. RFdiffusion vs. AlphaProteo

| 对比维度 | **BindCraft**（*Nature* 2025） | **RFdiffusion + ProteinMPNN**（*Nature* 2023） | **AlphaProteo**（DeepMind 2024 预印本） |
| :--- | :--- | :--- | :--- |
| **开源与可及性** | **完全开源（MIT 协议）+ Google Colab** | 开源（学术/商用许可） | **闭源**（因生物安全与商业考量未公开模型方法） |
| **生成范式** | AF2-Multimer 反向传播骨架+序列协同幻觉 | SE(3) 扩散生成骨架 → ProteinMPNN 填序列 | 专有结构-序列联合生成模型 + 专有过滤器 |
| **靶蛋白柔性** | **天然支持诱导契合（0.5–5.5 Å）** | 靶点骨架刚性锁死 | 原文未报告靶点柔性机制（以晶体结构为输入） |
| **界面氨基酸偏好** | 富含大体积/芳香族侧链，高形状互补 | 界面大体积残基显著不足（Extended Data Fig. 1d） | 原文未报告 |
| **湿实验成功率** | **10%–100%（平均 46.3%）**，12 靶点 | 约 0%–33%（视靶点与检测法而定） | 9%–88%（7 成功靶点；第 8 靶点 TNFα 为 0%） |
| **典型最优亲和力** | 低至亚纳摩尔–纳摩尔（$<1\text{ nM}$ 至数百 nM） | 纳摩尔–微摩尔 | 亚纳摩尔–低纳摩尔（最佳 82 pM） |
| **代表性高阶功能** | 抗肠毒素、阻断过敏原 IgE、抑制 Cas9/CbAgo、**AAV6 重靶向** | 受体结合、螺旋肽结合 | 活病毒中和（SARS-CoV-2）、阻断 VEGF-A 信号 |

> [!note] `[背景补充]` 社区公开赛实战战绩
> 正文 Conclusions（p. 491）特别提及：BindCraft 在开源后迅速接受了社区盲测检验——在 Adaptyv Bio 主办的全球开放式 **EGFR 结合剂设计竞赛**中，采用 BindCraft 管线设计的结合剂斩获**第一名**，实测对极难靶点 EGFR 的亲和力高达 **82 nM**，进一步印证了其零调参泛化能力。

## 八、精读自测题（点击展开解析）

> [!success]- 自测题 1：为什么 BindCraft 必须采用“AF2-Multimer 设计 + AF2-Monomer 过滤”的交叉架构，而不是全程使用 AF2-Multimer？
> **解析**：AF2-Multimer 在大量蛋白复合物上训练，因此“想象力”强——幻觉生成的界面比 AF2-Monomer 平均大 20%、环区更丰富，适合从零构建高互补性界面；但也正因如此，它容易产生针对自身权重的对抗性过拟合幻觉（Extended Data Fig. 7b 显示 Multimer 对假阳性区分度下降）。而 AF2-Monomer 仅在单体蛋白上训练，缺乏 PPI 记忆偏置，将其作为独立验证器（配合 2 套模板模型、3 recycles、单序列模式）能无偏地检验结合剂与靶点的物理折叠自洽性，大幅拉高湿实验命中率。

> [!success]- 自测题 2：在四阶段序列优化（Stage 1–4）中，为什么要在 Stage 1 第 50 步检测 β-sheet 并把 recycles 从 1 增加到 3？为什么不能直接从 Stage 2 跳到 Stage 4？
> **解析**：(1) β-sheet 依赖跨越较远序列距离的链间主链氢键配对，单次 recycle 的前向传播往往无法准确解析 β 折叠的长程拓扑，将 recycles 提至 3 可防止假 β 折叠轨迹蒙混过关；(2) Stage 2 输出的仍是连续的 Softmax 概率分布，直接截断为 One-hot 离散序列会产生分布偏移（discretization gap），因此必须引入 **Stage 3（Straight-Through Estimator, 5 步）**——前向强制看 One-hot 离散序列、反向仍沿 Softmax 回传梯度，平滑桥接连续空间与离散空间，最后才交由 Stage 4 做离散贪心微调。

> [!success]- 自测题 3：为什么 BindCraft 在 `MPNN_sol` 序列重设计阶段必须锁定界面 4 Å 半径内的残基，且每条轨迹最多只允许 2 条序列通过过滤？
> **解析**：(1) AF2-Multimer 反向传播最珍贵的产物是经过梯度精雕细琢、与靶点诱导契合咬合的界面侧链网络，而它的短板在于核心与表面易出现低溶解度/难表达序列。锁定 4 Å 界面残基并用 `MPNN_sol`（SolubleMPNN, $T=0.1$）仅重设计核心与溶剂暴露表面，既保住了纳摩尔级结合界面，又大幅提升了大肠杆菌可溶表达与稳定性；(2) 限制每条 AF2 轨迹最多放行 2 条 `MPNN_sol` 序列，是为了防止所有湿实验名额被同一条高分轨迹的“孪生兄弟”垄断，确保最终挑选的 10 条候选具有充分的拓扑与界面多样性。

> [!success]- 自测题 4：在靶向四次跨膜蛋白 CLDN1 和改造 AAV6 基因治疗载体时，BindCraft 分别借助了哪两项关键的“领域工程巧思”？
> **解析**：(1) **CLDN1**：四次跨膜蛋白极难纯化做体外筛选，作者采用保留天然胞外环表位的**计算设计可溶类似物（sCLDN1-14 / sCLDN1-18）**作为设计模板与 SPR 预筛诱饵，再将命中结合剂直接转入表达野生型 CLDN1 的细胞与 MST 体系验证抗 CpE 肠毒素活性；(2) **AAV6 重靶向**：一方面开启 **`N&C termini loss = 0.1`** 强制拉近微蛋白 N/C 端距离并配以极短 `-(GSG)1-` 连接肽，使其能无应力插入 **VP3 497–498（VR-V 环区）**；另一方面引入 **5 个去靶向点突变**敲除天然肝素/唾液酸结合，并以 **1:2 比例**嵌合组装衣壳，凭借高命中率直接跳过生化预筛进行细胞转导筛选。

> [!success]- 自测题 5：如果你正在用 BindCraft 为一个全新靶点设计结合剂，为什么不能完全依赖 `i_pTM` 来预测最终的 $K_D$ 大小，又该如何规避 AF2 的固有盲区？
> **解析**：原文通过大规模回溯分析明确指出，`i_pTM` 是一个极强的**二分类器**（能精准区分是否结合），但在结合剂内部**并不与实验测得的 $K_D$ 呈强线性相关**；此外，AF2 对单点突变不敏感，且即便换用 AlphaFold 3 仍存在较多假阳性。因此实战中必须严格遵守作者的组合策略：(1) 跑满至少 100 条通过 **9 项 AF2 + Rosetta 联合硬阈值**（特别是形状互补度 $>0.60$、未饱和氢键 $<4$、表面疏水性 $<35\%$）的候选，用 Rosetta 物理能项弥补 AF2 的点突变盲区；(2) 从 Top 20 中精选 **约 10 条来自不同轨迹的高多样性设计**进行小规模湿实验验证，而非把全部希望押注在 `i_pTM` 排名第一的单条序列上。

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
