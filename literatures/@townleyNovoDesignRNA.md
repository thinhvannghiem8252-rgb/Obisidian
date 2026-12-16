---
title: De novo design of RNA pseudoknots with deep learning
tags:
- Literature/GeneEditing
- AI分子设计/RNA从头设计
- 结构生物学/RNA假结
- 实验表征/SHAPE化学映射
- 实验表征/冷冻电镜
authors:
- Jill Townley
- Wipapat Kladwang
- David Baker
- Hamish M. Blair
- Christian A. Choe
- Gina El Nesr
- Andrew Favor
- Eli Fisker
- Daniel B. Haack
- Shujun He
- Jason Hingey
- Po-Ssu Huang
- Rui Huang
- Chaitanya K. Joshi
- Thomas Karagianes
- Andrew Kubaney
- Pietro Liò
- Adamo Mancino
- Jonathan Romano
- Boris Rudolfs
- Nicholas Spellmon
- Navtej Toor
- Jigyasa Verma
- Vivian Wu
- Zhiheng Yu
- Eterna Participants
- Rhiju Das
journal: ''
year: 2026
published: '2026'
doi: 10.1126/science.aeg6829
status: 精读完成
related: []
collections:
- 基因编辑/5. AI 与大模型驱动的分子计算与设计
citekey: townleyNovoDesignRNA
zotero-key: C5NUZRFD
zotero_uri: zotero://select/library/items/C5NUZRFD
---

# De novo design of RNA pseudoknots with deep learning

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/C5NUZRFD)
> - **PDF 附件**：[Townley 等 - De novo design of RNA pseudoknots with deep learning.pdf](file:///C:/Users/yang/Zotero/storage/HNYS6A42/Townley%20%E7%AD%89%20-%20De%20novo%20design%20of%20RNA%20pseudoknots%20with%20deep%20learning.pdf)
> - **Citekey**：`@townleyNovoDesignRNA`
> - **所属专题导读**：[[00_导读_基因编辑_05_AI与大模型驱动的分子计算与设计|5. AI 与大模型驱动的分子计算与设计]]

---

> [!abstract] 核心摘要
> RNA [[从头设计|de novo design]] 长期受限于合成 RNA 三维（3D）结构预测的低精度，难以像蛋白质设计那样依赖高精度的 3D 预测器构建闭环。Townley 等人通过 Eterna 平台上的四轮 OpenKnot 盲测竞赛（共 57 个天然及合成 [[RNA假结|RNA pseudoknot]] 靶标，长度最长达 240 nt），系统评估了多种深度学习生成模型与人类专家的表现。研究发现：在基于 100 万条历史化学映射数据训练的基础模型 **RNet** 引导下，包括消息传递神经网络（MPNN）、几何图神经网络（gRNAde）和深度 Q 强化学习（Struct2SeQ）在内的深度学习方法，在不到一年内实现了与顶尖人类设计者持平的水平，在 57 个靶标中解决了 **>95%** 的挑战。高通量 [[选择性2'-羟基酰化引物延伸分析|SHAPE]]（约 50,000 条序列）、[[突变-映射-救援高通量测序|M2R-seq]] 补偿突变救援（>10,000 条突变体）以及 [[冷冻电子显微镜|Cryo-EM]]（最高 2.9 Å 分辨率）共同证实：仅通过精确设计假结的二级结构，AI 生成的 RNA 分子即可自发折叠为全新的非同源 3D 拓扑，并自发涌现出设计阶段未显式建模的 [[非经典碱基对|noncanonical base pairs]] 与 [[碱基三联体|base triplets]]。

## 1. 核心工程参数速查表

| 维度 | 核心参数与实验指标 | 数值 / 详细规格 |
| :--- | :--- | :--- |
| **发表信息** | 期刊 / 卷期 / 日期 / DOI | *Science* 393(6814), 931–937 (2026-08-27) · DOI: `10.1126/science.aeg6829` |
| **靶标规模** | OpenKnot 竞赛总靶标数 | 57 个假结（Round 1/2: 17 个 [11 PDB + 6 合成]；Round 3: 20 个新靶标 [≤100 nt]；Round 4: 20 个长链 [117–240 nt]） |
| **AI 设计框架** | 参比深度学习与物理基线 | DL：`MPNN-fixbb`, `MPNN-RFdiff`, `codesign-RFdiff`, `gRNAde`, `gRNAde-no3d`, `Struct2SeQ`, `Struct2SeQ-SHAPE`；物理基线：`3DRNA`, `Rosetta`, `Rosetta-LoRes` |
| **指导引擎** | 核心基础模型与训练数据 | **RNet**（基于 Ribonanza 数据集 100 万条 RNA 实验化学映射数据训练），用于前瞻性 SHAPE 模拟与二级结构（RNet-SS）过滤及 RL 奖励 |
| **损失/目标函数** | 优化与过滤准则 | 具体网络训练损失函数原文正文未报告（详见引用预印本及在线补充材料）；评估采用 OpenKnot Score（0–100，成功阈值 >90，基于 SHAPE ~10% 固有误差）与 Z-score |
| **化学映射通量** | SHAPE & M2R-seq 规模 | 合计约 ~50,000 条序列；Round 3 M2R-seq 涵盖 20 个靶标的 >10,000 条单/双突变体序列（均在无配体条件下探测） |
| **折叠保真度** | 靶标解决率与茎恢复率 | AI 与 Eterna 人类均解决 >95% 靶标；Round 3 M2R-seq：17/20 靶标达 100% 茎恢复，19/20 达 ≥80% 茎恢复（All AI 90% vs Eterna 75%） |
| **3D 结构解析** | P20 (Kissing Multiloops) Cryo-EM | `gRNAde` (Mol9, PDB: `10ZT`): 2.9 Å (原始 3.6 Å), F1=0.95；`MPNN-fixbb` (Mol14, PDB: `10ZU`): 4.0 Å (原始 4.8 Å), F1=0.95；`Struct2SeQ-SHAPE` (Mol13, PDB: `11EH`): 4.8 Å (原始 5.2 Å), F1=0.89；`MPNN-RFdiff` 二聚体 (Mol11, PDB: `11AG`) |
| **热稳定性表征** | 熔解温度 ($T_m$) / 热力学参数 | 原文未报告（折叠稳定性主要通过尺寸排阻色谱 SEC 单体峰筛选、无配体 SHAPE 保护及 M2R-seq 验证） |
| **数据与代码** | 公共数据库与 Zenodo 仓库 | RMDB: `OK45LIB_2A3_0000`, `OK6LIB_2A3_0000`, `OK7ALIB_2A3_0000`, `OK7BLIB_2A3_0000/0001`；Zenodo: `10.5281/zenodo.20101887`, `18666308`, `20649966`；EMDB/EMPIAR 已全部公开 |

## 2. 科学背景与核心瓶颈：为什么 RNA 假结难于从头设计？

在生物大分子设计领域，深度学习已经使蛋白质的从头设计进入常规化阶段，其核心驱动力在于 AlphaFold2、RoseTTAFold 等高精度 3D 结构预测工具能够作为可靠的“计算筛选器”。然而，RNA 分子的从头设计却长期滞后，核心障碍集中在两个层面：

1. **进化同源序列（MSA）的缺失**：对于天然不存在的合成 RNA 序列，既没有进化相关的同源序列可供提取共变信号，也缺乏已知 3D 晶体/电镜结构的覆盖，导致 AlphaFold 3、trRosettaRNA 等现有 RNA 3D 结构预测模型在合成 RNA 上的置信度和精度极低。
2. **假结的非局部交叉拓扑约束**：常规 RNA 二级结构（如发夹、内环、多分支环）呈嵌套树状结构，易于通过动态规划最小自由能模型预测；而 **RNA 假结** 是指发夹环内的核苷酸与茎环外部的互补序列发生配对，形成非嵌套的交叉碱基对（Non-nested crossing base pairs）。这种拓扑纠缠使得局部茎区的稳定性高度依赖长程相互作用，极易陷入替代折叠态（Alternative states）或发生分子间二聚/聚集。

> [!tip] 机制直觉类比
> 可以将 RNA 假结的从头设计类比为 **“非嵌套交叉张拉索网的模态反演工程”**。在常规的嵌套结构（如普通桁架）中，每一根支撑杆的受力可以逐层局部求解；但在假结结构中，跨越主环的拉索（如 P3/P4 伪结茎）将原本分离的两个力学子域强行耦合，任何一处局部刚度不足都会导致整个索网坍缩或滑移到另一个能量极小态。由于目前缺乏能够精确模拟全原子级摩擦与接触力学的“3D 有限元求解器”（即高精度 RNA 3D 预测器），研究者转而利用 **“声学/振动模态指纹传感器”**（即基于 100 万条实验 SHAPE 数据训练的 **RNet** 模型）——无需预先算清每一个原子的 3D 坐标，只需确保每根拉索节点在化学探针下的局部柔顺度剖面（SHAPE reactivity）与目标锁死状态严丝合缝，就能反向锁定唯一正确的全局拓扑构型。

![c5p09_mech1](../attachments/Zotero/townleyNovoDesignRNA/c5p09_mech1.webp)

> [!tip] 原理插图导读
> **图 M1** 概括了本研究的范式跃迁：左侧展示了假结特有的非嵌套交叉配对拓扑及传统 3D 预测器在合成 RNA 上的失效困境；中间展示了如何以海量化学映射数据训练的 **RNet** 替代 3D 预测器，驱动 MPNN、gRNAde 与 Struct2SeQ 三大框架实现高稳定序列筛选；右侧总结了 SHAPE、M2R-seq 与 Cryo-EM 的三重实验验证闭环及“二级结构约束诱发涌现 3D 折叠”的核心结论。

## 3. 深度学习设计框架与 RNet 协同架构

本研究在 OpenKnot 竞赛中同台竞技并迭代了多类物理基线与深度学习架构，其核心差异在于输入表征（3D 骨架 vs. 纯 2D 拓扑）以及如何与 **RNet** 耦合。

```mermaid
flowchart TD
    T["目标假结二级结构 (W01–Q20, 57 靶标)"] --> M["3D 骨架路径: PDB 或 RFDpoly 建模"]
    T --> D2["纯 2D 拓扑路径: 无需 3D 坐标"]
    M --> MPNN["MPNN 系列 (MPNN-fixbb / MPNN-RFdiff / codesign-RFdiff)"]
    M --> GR3["gRNAde (3D 几何图神经网络)"]
    D2 --> GR2["gRNAde-no3d (纯 2D 拓扑图神经网络)"]
    D2 --> S2S["Struct2SeQ / Struct2SeQ-SHAPE (Deep Q-Learning)"]
    MPNN --> RNet["RNet 基础模型过滤与引导 (1M RNA SHAPE 数据训练)"]
    GR3 --> RNet
    GR2 --> RNet
    S2S -->|"RL 训练期实时奖励信号"| RNet
    RNet --> Wet["湿实验三重验证: SHAPE -> M2R-seq -> Cryo-EM"]
```

### 3.1 四大核心模型架构解析

1. **NA-MPNN 与 RFdiffusion 系列（`MPNN-fixbb`、`MPNN-RFdiff`、`codesign-RFdiff`）**：
   - 将蛋白质逆折叠模型 ProteinMPNN 的消息传递机制迁移至核酸（NA-MPNN）[背景补充：基于距离与几何特征编码核苷酸骨架]。`MPNN-fixbb` 针对固定 3D 骨架设计序列；`MPNN-RFdiff` 先用 RFdiffusion 生成 RNA 骨架再由 MPNN 填充序列；Round 2 新增的 `codesign-RFdiff` 则尝试联合共设计骨架与序列。
   - **局限性**：当目标假结没有实验 PDB 结构时（如 Round 3/4 中的多数合成或天然未解析靶标），必须依赖 `RFDpoly` 生成的近似 3D 模型作为输入，因此受限于输入 3D 构象的质量。
2. **几何图神经网络（`gRNAde` 与 `gRNAde-no3d`）**：
   - `gRNAde` 是一种基于多构象等变图神经网络的 3D RNA 逆折叠方法。在 Round 3 和 Round 4 中，作者团队引入了剥离 3D 坐标输入的变体 **`gRNAde-no3d`**，仅以目标二级结构图作为拓扑输入。
   - **关键发现**：在长链靶标（Round 4，117–240 nt）中，`gRNAde-no3d` 的单方法成功率达到 **60%**，甚至高于依赖预测 3D 坐标的 `gRNAde`（50%），说明带有噪声的 3D 预测输入反而可能误导序列生成。
3. **深度 Q 强化学习（`Struct2SeQ` 与 `Struct2SeQ-SHAPE`）**：
   - 无需任何 3D 结构输入，将 RNA 逆折叠建模为序列空间上的马尔可夫决策过程，通过 Deep Q-Learning 智能体逐步优化碱基组成。
   - **`Struct2SeQ-SHAPE`** 直接将 **RNet** 预测的 SHAPE 反应性剖面作为强化学习的显式奖励信号，在 Round 4 长链盲测中取得了高达 **90%** 的单方法成功率（注：该方法在 Round 4 初步结果公布后提交，获得了额外的开发与调优时间）。
4. **RNet 基础模型（核心催化剂）**：
   - RNet 是在 Ribonanza 项目约 100 万条 RNA 化学映射实验数据上训练的神经网络。Round 1 结束后，研究人员发现 RNet 模拟的 SHAPE 反应性能够高度复现实验 OpenKnot 得分（尤其是准确识别出低分失败设计）。
   - 在 Round 2–4 中，RNet 被同时用于两种角色：一是作为 **RNet-SS** 二级结构一致性前瞻过滤器，二是作为人类 Eterna 玩家界面中的实时交互式评估工具以及 Struct2SeQ 的强化学习奖励函数。

![c5p09_mech2](../attachments/Zotero/townleyNovoDesignRNA/c5p09_mech2.webp)

> [!tip] 原理插图导读
> **图 M2** 系统对比了 NA-MPNN/RFdiff、gRNAde/gRNAde-no3d 与 Struct2SeQ 三大深度学习家族的输入依赖与架构差异，并揭示了 RNet 如何通过“事后过滤”与“训练期奖励”双重机制，将全 AI 设计成功率从 Round 1 推升至 Round 2–4 的 95%–100%，彻底拉开与传统物理能量基线（3DRNA、Rosetta）的差距。

## 4. OpenKnot 四轮盲测基准与泛化性能

### 4.1 Round 1 到 Round 2：RNet 带来的跃升（17 个起始靶标）

Round 1 选取了 17 个假结靶标（11 个来自 PDB 实验结构，6 个来自 Eterna 人类玩家的早期合成假结尝试）。为了防止配体诱导折叠掩盖序列本身的设计缺陷，所有 SHAPE 实验均在**无小分子配体**条件下进行。例如，在天然 *Clostridium acetobutylicum* c-di-GMP-II 核糖开关（靶标 W03）中，野生型序列在无配体时 P3 茎区表现出高 SHAPE 反应性（未折叠），初始得分仅 **74.1**。

- **Round 1 表现**：传统物理基线（`3DRNA` 0%、`Rosetta` 18%、`Rosetta-LoRes` 29%）及多数初版 AI 方法均未达到 90 分成功线；仅 `MPNN-fixbb` 在 W03 上平均表现优于野生型序列，最高分达 88.7。
- **低同源性规律**：高分设计（OpenKnot Score > 90）普遍与起始天然序列存在显著差异（序列一致性 **< 50%**），而序列一致性 > 90% 的设计得分全部低于 80，表明 AI 必须通过深度序列重编程才能在无配体状态下稳定目标假结。
- **Round 2 表现**：引入 RNet 前瞻过滤后，所有测试的 AI 方法在各自提交的靶标上均实现了 **≥ 80%** 的成功率，All AI 与 Eterna 人类均达到 **100%** 靶标覆盖（17/17），AI 与人类之间已无统计学显著差异。

![c5p09_fig1](../attachments/Zotero/townleyNovoDesignRNA/c5p09_fig1.png)

### 4.2 Round 3 与 Round 4：向未知结构与 240 nt 长链泛化（40 个新靶标）

为排除训练集记忆效应，Round 3（20 个 ≤100 nt 新靶标）与 Round 4（20 个 117–240 nt 长链靶标）大幅减少了 PDB 来源比例（每轮仅 5 个来自 PDB，其余来自 Pseudobase 数据库及 Eterna 玩家原创设计）。

- **整体突破**：在 Round 3 与 Round 4 中，AI 综合（All AI）与 Eterna 人类均攻克了 **19/20 (95%)** 的靶标。尤其在 Round 4 长链靶标上，起始序列的成功率暴跌至仅 **4/20 (20%)**，而深度学习方法成功解决了包括结构未知的劳斯肉瘤病毒（Rous Sarcoma Virus）移码信号（Q08，gRNAde 得分 95.7）和复杂人工假结 SV_i（Q20，MPNN-RFdiff 得分 90.0）在内的 19 个靶标。
- **正交序列空间**：序列空间聚类分析（fig. S14）显示，MPNN、gRNAde 与 Struct2SeQ 分别采样于紧密且**互不重叠（mutually disjoint）**的序列子空间，联合部署不同架构能够提供互补的序列覆盖。
- **唯一失败案例**：靶标 **P16 (AK_PK100-3)** 是唯一未被任何 AI 或人类攻克的靶标，暴露了单维 SHAPE 评分的潜在歧义。

![c5p09_fig2](../attachments/Zotero/townleyNovoDesignRNA/c5p09_fig2.png)

![c5p09_mech3](../attachments/Zotero/townleyNovoDesignRNA/c5p09_mech3.webp)

> [!tip] 原理插图导读
> **图 M3** 量化呈现了 OpenKnot Round 1–4 的演化轨迹：在 Round 4 长链（117–240 nt）中天然参考序列成功率跌至 20% 的情况下，AI 仍维持 95% 的高成功率；右侧进一步揭示了“<50% 低序列同源性解锁高分折叠”以及三大 AI 框架在序列空间中互不重叠的互补特性。

## 5. 实验验证闭环：SHAPE 歧义与 M2R-seq 因果确证

> [!warning] 化学映射的假阳性陷阱
> SHAPE 试剂检测的是核糖 2'-OH 的局部骨架柔性：低反应性只能说明该核苷酸处于受保护状态（配对或堆叠），但**无法直接证明其与哪一个特定位点配对**。在失败靶标 P16 上，`Struct2SeQ-SHAPE` 虽然获得了高达 96.4 的表面 OpenKnot Score，但实际折叠成了非目标的替代二级结构（Alternative structure）。

为确立碱基对的因果物理存在，研究团队对 Round 3 全部 20 个靶标的顶尖设计（超过 10,000 条单点与双点突变体序列）实施了 **M2R-seq（Mutate-Map-Rescue）** 实验：
1. **单点破坏**：如在 P20（Kissing Multiloops）的 gRNAde 设计中，引入单点突变 `G38C` 或 `C61G`，破坏原有 `G38-C61` 配对，导致突变位点邻近区域出现剧烈的 SHAPE 反应性升高。
2. **双点补偿救援**：同时引入 `G38C + C61G`，将碱基对翻转为 `C38-G61`。实验结果显示异常的 SHAPE 信号完全消失，整体反应性剖面恢复至野生型水平，从而以 **Rescue Factor（救援因子）** 实证了该碱基对的真实存在。
3. **全靶标统计**：在 20 个 Round 3 靶标中，**17/20 (85%)** 至少有一个设计实现了 100% 目标茎区的 M2R-seq 恢复；**19/20 (95%)** 实现了 ≥80% 的茎区恢复。横向对比中，All AI（90%）、`MPNN-fixbb`（85%）和 `gRNAde`（80%）均略高于 Eterna 人类（75%，差异不显著），且所有深度学习方法均显著优于 `Rosetta` 基线（40%，$P < 0.05$）。

![c5p09_fig3](../attachments/Zotero/townleyNovoDesignRNA/c5p09_fig3.png)

![c5p09_mech4](../attachments/Zotero/townleyNovoDesignRNA/c5p09_mech4.webp)

> [!tip] 原理插图导读
> **图 M4** 剖析了从“相关性探测（SHAPE）”到“因果性验证（M2R-seq）”的实验闭环：通过 P16 假阳性案例警示了替代构象风险，并以 P20 的 G38-C61 翻转实验直观演示了 Rescue Factor 如何逐一对位验证每一条假结茎区。

## 6. Cryo-EM 原子级解析：全新 3D 折叠与涌现的非经典相互作用

研究团队进一步挑选了连接子较短、构象刚性较强的 Round 3 原创靶标 **P20（Kissing Multiloops，含 P1–P7 七个茎区）** 进行冷冻电镜结构解析。为克服约 100 nt RNA 分子量过小和伪对称性难题，作者将 P20 设计嵌入**环状置换 II 类内含子支架（circularly permuted group II intron scaffold）**中。

### 6.1 折叠稳定性与寡聚态分化

- **M2R-seq < 80% 的设计被自然淘汰**：起始序列、Rosetta、Eterna 人类设计及初版 Struct2SeQ 在尺寸排阻色谱（SEC）纯化中均表现为聚集或未折叠，未能进入电镜成像，直接印证了 M2R-seq 茎恢复率对物理折叠稳定性的强预测价值。
- **二聚体特例**：`MPNN-RFdiff`（M2R-seq 恢复率 80%，Mol11，PDB: `11AG`）在电镜条件下形成二聚体，7 个茎区全部存在，但 P4 茎发生了分子间链交换（domain-swapped dimer）。
- **三种单体高分辨结构**：M2R-seq 恢复率达 100% 的三个设计均以稳定单体解析：
  - **`gRNAde` (Mol9, PDB: `10ZT`, EMD-75574)**：原始 3.6 Å，锐化后 **2.9 Å**，碱基对精度 **F1 = 0.95**。
  - **`MPNN-fixbb` (Mol14, PDB: `10ZU`, EMD-75575)**：原始 4.8 Å，锐化后 **4.0 Å**，碱基对精度 **F1 = 0.95**。
  - **`Struct2SeQ-SHAPE` (Mol13, PDB: `11EH`, EMD-75648)**：原始 5.2 Å，锐化后 **4.8 Å**，碱基对精度 **F1 = 0.89**。

### 6.2 颠覆性结构生物学发现

1. **全新非同源 3D 拓扑与 AF3 偏离**：无偏手动追踪建模证实，三种单体设计均精确形成了目标假结的全部七个茎区（P1–P7），但它们的三维空间折叠不仅与 PDB 中所有已知天然 RNA 无同源性，而且**彼此之间形态各异，且均显著偏离 AlphaFold 3 的预测模型**。
2. **未建模非经典相互作用的自发涌现**：在 `gRNAde`（2.9 Å）和 `MPNN-fixbb`（4.0 Å）的高分辨密度图中，作者清晰观测到了丰富的非经典碱基配对、碱基三联体（如 Mol9 中的 `G36-C63-C75`、Mol14 中的 `G1-C56-G94`）以及跨茎三级堆积相互作用。这些精细的三级稳定模块**在 AI 设计阶段从未被显式建模或约束**，而是由准确的假结二级结构拓扑与紧凑的短连接子几何约束自发诱导涌现的。

![c5p09_fig4](../attachments/Zotero/townleyNovoDesignRNA/c5p09_fig4.png)

![c5p09_mech5](../attachments/Zotero/townleyNovoDesignRNA/c5p09_mech5.webp)

> [!tip] 原理插图导读
> **图 M5** 展示了 P20 嵌入 II 类内含子支架后的 Cryo-EM 原子级解析结果：M2R-seq 恢复率精准分选出聚合态、二聚体（11AG）与三大高分辨单体（2.9–4.8 Å），并直观呈现了超越 AlphaFold 3 预测的全新 3D 拓扑以及自发涌现的跨茎碱基三联体。

## 7. 工程启示、局限性与未来方向

1. **“绕过 3D 预测”的 RNA 设计新路线**：在核糖体重设计、RNA 聚合酶核酶工程以及扩充非冗余 RNA 结构数据库等任务中，研究者不必等待原子级 RNA 3D 结构预测器的完美突破；利用海量高通量化学映射数据训练的基础模型（如 RNet）耦合二级结构约束，已足以驱动可靠的三维折叠。
2. **模型集成策略**：鉴于 MPNN、gRNAde 和 Struct2SeQ 探索的是互不重叠的序列空间，实际工程应用中应采用多架构并行生成 + RNet 联合过滤的集成管线。
3. **尚未解决的边界（局限性）**：对于依赖特定活性口袋几何构型的小分子适配体（Aptamers）或高催化活性核酶（Ribozymes），仅靠自发涌现的非经典三级相互作用尚不足以实现原子级精准定位，未来仍需将高分辨非经典相互作用建模纳入设计目标。

## 8. 深度自测题与工程实践思考

1. **为什么在 OpenKnot Round 1 中，与天然野生型序列保持 >90% 序列一致性的设计反而普遍得分低于 80？这一现象对改造天然核糖开关（Riboswitch）或病毒移码元件有何工程指导意义？**

> [!success]- 参考解析
> 天然假结序列（如 W03 c-di-GMP-II 核糖开关）在进化上往往被筛选为“双稳态或配体依赖型开关”，其在无配体状态下故意保留了部分不稳定茎区（如 W03 的 P3 茎）以便与替代构象切换。若保留过高的野生型序列一致性（>90%），设计出的序列仍会被锁定在天然的构象平衡态中，无法在无配体条件下独立折叠。因此，在需要将天然动态 RNA 改造为静态结构支架或高稳定性元件时，必须允许模型进行深度序列重编程（一致性降至 <50%），以消除竞争性替代折叠态。

2. **在 Round 4 长链假结（117–240 nt）设计中，为什么去除 3D 坐标输入的 `gRNAde-no3d` 反而优于依赖预测 3D 坐标的 `gRNAde`？在实际工程管线中应如何权衡 3D 骨架输入？**

> [!success]- 参考解析
> Round 4 中的绝大多数长链合成/天然靶标缺乏实验 PDB 晶体或电镜结构，必须使用 `RFDpoly` 等计算工具预测近似 3D 骨架作为 `gRNAde` 的输入。对于 117–240 nt 的长链假结，3D 预测误差会随链长显著累积，引入大量几何噪声与局部空间冲突；`gRNAde` 若强行拟合这些不准确的 3D 坐标，反而会牺牲碱基配对的合理性。相反，`gRNAde-no3d` 剥离了噪声 3D 坐标，仅依赖精确的 2D 拓扑连接图进行逆折叠，再配合 RNet 过滤，从而获得了更高的鲁棒性。工程上，仅当拥有高分辨实验 3D 骨架时才强约束 3D 几何；对于无实验结构的新拓扑，应优先使用纯 2D 拓扑/RL 驱动模型（如 `gRNAde-no3d`、`Struct2SeQ-SHAPE`）。

3. **假如你在实验室通过 AI 设计了 10 个全新假结序列，且均获得了 OpenKnot Score > 95 的 SHAPE 数据，为什么仍不能直接送去冷冻电镜或晶体学筛选？应如何设计低成本、高通量的中间质控流程？**

> [!success]- 参考解析
> SHAPE 反应性仅反映核苷酸骨架的局部柔性（是否受保护），无法区分“目标假结配对”与“高保护度的替代非目标配对”（如本研究中 P16 在 SHAPE 得分高达 96.4 却折叠成替代结构）。若直接送去电镜解析，极易因构象异质性或聚集（如 SEC 淘汰的 4 个设计）导致失败。正确的中间质控流程应为：首先利用高通量 **M2R-seq（补偿突变救援）** 在序列库中验证所有关键茎区的 Rescue Factor，设定 **≥80%（理想为 100%）茎区恢复率** 作为硬性门槛；随后通过 **尺寸排阻色谱（SEC）** 筛选出单分散、无聚集的单体峰样品，再投入高成本的 Cryo-EM 原子级结构解析。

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
