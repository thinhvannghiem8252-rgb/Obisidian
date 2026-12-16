---
title: Programmable design of synthetic plant immune receptors for pathogen protein
  recognition
tags:
- Literature/GeneEditing
- 蛋白质设计/合成免疫受体
- 植物免疫/NLR工程
- 定向进化/GRAPE筛选
- 农业生物技术/抗病育种
authors:
- Haocheng Zhu
- Dandan Jiang
- Qiao Zhang
- Kang Zhang
- Kevin Tianmeng Zhao
- Jin-Long Qiu
- Caixia Gao
journal: Science
year: 2026
published: '2026-09-03'
doi: 10.1126/science.aee1792
status: 精读完成
related: []
collections:
- 基因编辑/6. 结构生物学与前沿实验技术
citekey: zhuProgrammableDesignSynthetic2026
zotero-key: J37GPJBK
zotero_uri: zotero://select/library/items/J37GPJBK
---

# Programmable design of synthetic plant immune receptors for pathogen protein recognition

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/J37GPJBK)
> - **PDF 附件**：[Zhu 等 - 2026 - Programmable design of synthetic plant immune receptors for pathogen protein recognition.pdf](file:///C:/Users/yang/Zotero/storage/ICM4CL9U/Zhu%20%E7%AD%89%20-%202026%20-%20Programmable%20design%20of%20synthetic%20plant%20immune%20receptors%20for%20pathogen%20protein%20recognition.pdf)
> - **Citekey**：`@zhuProgrammableDesignSynthetic2026`
> - **所属专题导读**：[[00_导读_基因编辑_06_结构生物学与前沿实验技术|6. 结构生物学与前沿实验技术]]

---

> [!abstract] 核心摘要
> 天然植物[[核苷酸结合富亮氨酸重复序列受体|NLR]]（Nucleotide-Binding Leucine-Rich Repeat）受限于基因组库存与[[富亮氨酸重复序列|LRR]]（Leucine-Rich Repeat）结构域的工程改造难度，难以跟上快速变异病原体的演化节奏。中国科学院遗传与发育生物学研究所**高彩霞**团队（共同一作：**Haocheng Zhu**、**Dandan Jiang**、**Qiao Zhang**，合作者包括齐禾生科 **Kevin Tianmeng Zhao** 与中国科学院微生物研究所 **Jin-Long Qiu**）在 *Science*（2026 年 7 月 23 日在线首发）发表里程碑研究，创立了可编程**[[合成植物免疫受体|SPIR]]**（Synthetic Plant Immune Receptor）平台。研究团队利用 **AlphaFold 3 → BindCraft → HelixFold 3** 计算管线从头设计靶向病原蛋白的紧凑[[结合子|Binder]]（70–150 aa），原位替换水稻传感器 NLR **Pikm-1** 的[[整合诱饵结构域|ID]]（Integrated Decoy Domain），并通过 **T-Brick** 体内 DNA 退火与 **NpuDnaE** [[内含肽|Intein]]反式剪接实现高通量瞬时组装。在测试的 391 个 SPIR 中，71 个（18.2%）特异性激活[[过敏性坏死反应|HR]]（Hypersensitive Response），覆盖 **14 种病毒、2 种细菌、1 种真菌与 1 种卵菌**。针对静息泄漏自激活与弱响应瓶颈，研究进一步耦合 **SolubleMPNN** 序列多样化与植物体内**[[GRAPE定向进化系统|GRAPE]]**（Geminivirus Replicon-Assisted in Planta Directed Evolution）负向筛选，成功进化出识别突破天然 *Tm-2²* 抗性的番茄褐色皱果病毒（ToBRFV）及蚕豆萎蔫病毒 2 号（BBWV2）的高信噪比受体，并证实其可在稳定转基因烟草中赋予抗病性。

## 1. 核心工程参数与方法学速查表

| 参数维度 | 核心指标 / 工具 / 数值 | 备注与来源核实 |
| :--- | :--- | :--- |
| **受体工程支架** | 水稻成对 NLR：**Pikm-1**（传感器）+ **Pikm-2**（协同辅助 NLR） | Pikm-1 骨架含 CC、ID（被替换）、NB-ARC、LRR；若用 Pikp-2 替代 Pikm-2 会同时削弱自激活与目标免疫响应 |
| **靶标遴选四原则** | ① 序列小（`< 300 aa`）；② 构象稳定；③ 胞质定位；④ 高表达丰度 | 匹配 NLR 胞质激活区室并保障 AF3 建模精度 |
| **计算设计管线** | **AlphaFold 3**（修剪 N/C 端 `pLDDT < 70`，核心 `pTM > 0.8`）→ **BindCraft**（`default_4stage_multimer`，无热点预设，70–150 aa，生成 80–240 个/靶标）→ **HelixFold 3** 过滤 | HelixFold 3 三态截断：异源二聚体 `ipTM ≥ 0.85`、同源二聚体 `ipTM ≤ 0.60`、单体 `pTM ≥ 0.85`；剔除棍状及大环设计，精选 8–48 个/靶标 |
| **体内模块化组装** | **T-Brick**（合成内含子 GU–AG 同源臂退火）+ **NpuDnaE** 内含肽反式剪接 | 瞬时筛选用；稳定转化与多受体堆叠改用全长单链 SPIR 表达框 |
| **稳定转化载体** | pCambia 三联表达框：`KanR` + `CaMV 35S::SPIR` + `DMV::Pikm-2`（BDMV 终止子） | 本氏烟（*N. benthamiana*）叶盘法转化 |
| **定量表型基准** | 本氏烟农杆菌共浸润（`OD600 = 0.12`，共表达 `0.08 p19` 与 `0.1 35S-RUBY`），**3 dpi** 评估 9 级 HR 评分（0–8 分） | 自激活阈值：AVR-PikD 对照组 `HR > 1`；失活阈值：靶标组 `HR < 2`；`n = 8` 或 `16` 生物学重复 |
| **全库筛选战绩** | 共测试 **391 个 SPIR**：功能性 **71 个（18.2%）**、自激活 **227 个（58.1%）**、无活性 **93 个（23.8%）** | 覆盖 18 种病原体（PVY-CP 成功率 11/48 ≈ 22.9%；CMV-CP 为 0/24） |
| **SolubleMPNN + GRAPE** | `solublempnn_v_48_010.pt`（`T = 0.10`）生成 ~500 变体 → Top 72 经 HelixFold 3 过滤 → 9–18 aa 片段随机拼接至 **BeYDV** 双拷贝 LIR 复制子 | 4 dpi 提取 DNA 行 Illumina NovaSeq 测序；耗竭分数 $DS = (1-j)/(1-i)$，优选高 $DS\text{ ratio} = DS(+)/DS(-)$ |
| **结构数据库（PDB/EMDB）** | **原文未报告**实验解析的冷冻电镜或晶体结构登录号 | 结构验证均基于 AlphaFold 3 / HelixFold 3 计算预测模型 |
| **代码、测序与专利** | Zenodo 代码与 SPIR 结构模型：[10.5281/zenodo.19450351](https://doi.org/10.5281/zenodo.19450351)；NCBI BioProject：`PRJNA1464064` | 专利申请：`CN202511737076.7`（中科院遗传发育所 & 齐禾生科） |

## 2. 研究背景与物理机制直觉

传统作物抗病育种高度依赖从野生种质资源中挖掘天然[[抗病基因|R gene]]（Resistance Gene），周期常以年计且受限于有限的遗传多样性。大多数 R 基因编码的 NLR 受体通过高度重复、结构复杂的 LRR 结构域识别病原体效应子，几乎无法进行理性重编程。然而，非经典 **ID-NLR**（如水稻 Pik-1/Pik-2、RGA5/RGA4 `[背景补充]`）将识别职责解耦至一个紧凑的**整合诱饵结构域（ID）**——例如 Pikm-1 中仅数十个氨基酸的[[重金属相关结构域|HMA]]（Heavy Metal-Associated Domain）。过往研究虽已证明可用天然宿主靶标（如 OsHIPP43）或纳米抗体替换 HMA，但仍受限于天然互作蛋白的发现难度及纳米抗体从头设计的瓶颈。

> [!tip] 机制直觉类比：模块化生物传感器换能与变构门控开关
> 要精准理解 SPIR 的工作物理机制，可将其映射为一套**“模块化生物传感器换能器 + 弹簧加载变构门控开关”**（Modular Biosensor Transducer & Allosteric Gated Switch）：
> 1. **前端可换式亲和探头（AI Binder）**：相当于生物传感器的识别元件，负责以高亲和力与正交特异性捕获细胞质中的特定病原蛋白，但不负责信号放大。
> 2. **预紧力自抑制换能底盘（Pikm-1 CC–NB-ARC–LRR）**：相当于一套精密预紧的机械门控开关。在静息状态下，NB-ARC 与 LRR 维持闭合自抑制构象；一旦 Binder 结合靶标引发局部空间位阻或微弱构象扰动，便会解锁 NB-ARC 的[[变构激活|Allosteric Activation]]开关。
> 3. **下游执行继电器（Pikm-2 Helper NLR）**：接收解锁信号后寡聚化并触发细胞坏死（HR）`[背景补充]`。
> 
> **为何高亲和力设计仍有 58.1% 自激活？** 因为门控开关的“解锁阈值”极其敏感。若人工 Binder 与 Pikm-1 支架表面存在微弱的构象冲突（提前拉松弹簧），或与植物宿主内源蛋白发生非特异性碰撞，门控就会在无病原体时发生**泄漏放电（自激活）**；反之，若 Binder 结合靶标后未能将力学形变传导至 NB-ARC，开关则**锁死失活（23.8%）**。

![c6p06_mech1](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech1.webp)

> [!tip] 原理插图导读
> 上图对比了天然 Pikm-1/Pikm-2 受体与 SPIR 的模块化重构（Panel A），并将 391 个实验测试受体的三种功能态（23.8% 失活态、58.1% 自激活泄漏态、18.2% 精准门控态）映射为生物传感器换能-变构门控开关的物理状态空间（Panel B）。

## 3. 核心技术管线：AI 从头设计与体内模块化组装

### 3.1 AlphaFold 3 → BindCraft → HelixFold 3 计算设计漏斗

为了在无需实验筛选天然互作蛋白的前提下直接锁定任意胞质病原蛋白，作者构建了一套全自动计算筛选漏斗（Fig. 1C）：

```mermaid
flowchart LR
    A["病原蛋白序列 (< 300 aa, 胞质高表达)"] --> B["AlphaFold 3 预测与修剪 (切除 pLDDT < 70 末端)"]
    B --> C{"核心区 pTM > 0.8?"}
    C -- "是" --> D["BindCraft 从头设计 (70-150 aa, 无热点预设, 80-240 个)"]
    D --> E["HelixFold 3 三态预测 (异源/同源二聚体 + 单体)"]
    E --> F{"异源 ipTM >= 0.85 且 同源 ipTM <= 0.60 且 单体 pTM >= 0.85?"}
    F -- "是 (剔除棍状/大环)" --> G["精选 8-48 个候选者进行体内验证"]
```

在概念验证阶段，作者选择了危害马铃薯等茄科作物的正链单股 RNA 病毒——马铃薯 Y 病毒（PVY）的外壳蛋白（PVY-CP）。在测试的 48 个 PVY-CP-SPIR 中，11 个（~22.9%）仅在 PVY-CP 存在时特异性激发 HR（#9、#20、#38、#43 活性最强且零自激活），26 个表现为自激活，11 个无响应。免疫共沉淀（Co-IP）与 Western blot 证实：所有测试的 SPIR 均正常全长表达，且通过人工 Binder 结构域直接与 PVY-CP 物理结合激活免疫（补充材料 fig. S4–S6，注：补充图未随首发 PDF 附带）。值得注意的是，这些功能性 Binder 的三维折叠拓扑差异显著，说明 Pikm-1 支架对 ID 几何形态具有极强的宽容度。

![c6p06_mech2](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech2.webp)

> [!tip] 原理插图导读
> 该图全景拆解了四阶段计算设计漏斗的每一项定量参数：从靶标四原则与 AF3 无序末端裁剪，到 BindCraft 的无偏表位采样，再到 HelixFold 3 独创的“异源高亲和 + 同源防自聚 + 单体高稳定”三态过滤器，最后呈现 391 个 SPIR 的真实实验转化分布。

### 3.2 T-Brick 体内退火与 NpuDnaE 内含肽反式剪接

若为数百个候选 Binder 逐一合成全长 *Pikm-1*（约数千碱基），时间与经济成本极高。为此，作者开发了一套“DNA 层面退火 + 蛋白层面剪接”的体内模块组装策略（Fig. 1D）：
1. **模块拆分**：模块 1 携带 `CmYLCV` 启动子驱动的 Pikm-1 `CC` 结构域及下游含 `GU` 剪接位点的合成内含子同源臂；模块 2 携带含 `AG` 剪接位点的合成内含子、短片段 `AI Binder` 及点状念珠藻（*Nostoc punctiforme*）`NpuDnaE` 内含肽的 N 端（N-intein）；模块 3 携带 `DMV` 启动子驱动的 `C-intein` 融合 `NB-ARC–LRR` 支架。
2. **双层组装**：农杆菌共浸润至本氏烟后，模块 1 与模块 2 的 T-DNA 通过 **T-Brick** 机制在细胞核内同源退火，经前体 mRNA 内含子剪接与翻译生成 `CC–Binder–N-intein`；随后 `N-intein` 与 `C-intein` 发生高效率**蛋白反式剪接**（Protein Trans-Splicing），脱除内含肽并无痕连接出全长功能性 SPIR。

> [!warning] 工程边界：T-Brick 与稳定遗传转化的兼容性
> 作者明确指出，T-Brick 依赖瞬时 T-DNA 退火，**不完全兼容农杆菌介导的稳定遗传转化及多基因稳定堆叠**。因此，在后续多受体堆叠（Fig. 4C–F）及转基因抗病植株构建中，均需切换为全长单链 SPIR 表达框。

![c6p06_mech3](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech3.webp)

> [!tip] 原理插图导读
> 上图分步拆解了 T-Brick 体内退火与 NpuDnaE 反式剪接的双层组装路径（Panel A），并在右侧（Panel B）对比了瞬时高通量筛选构型与稳定转基因 pCambia 三联表达载体之间的工程切换逻辑。

![c6p06_fig1](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_fig1.webp)

## 4. 跨界病原蛋白识别广度（18 种病原体）

利用上述标准化管线，研究团队将 SPIR 的识别疆域从 PVY-CP 迅速拓展至**四界 18 种重要植物病原体**（Fig. 1E–P, Fig. 2）：
- **14 种植物病毒**：涵盖正链 RNA 病毒（PVY-CP、UCBSV-CP、PVX-CP、TuMV-CP、BBMV-CP、BaMV-CP、CGMMV-CP、FoMV-CP、ToBRFV-CP、BBWV2-Pro）、负链 RNA 病毒（番茄斑萎病毒 TSWV 核衣壳蛋白 N）及双生病毒等 DNA 病毒/柑橘病毒（ToLCNDV-CP、TYLCV-CP、CYVCV-CP）。其中黄瓜花叶病毒（CMV-CP）测试的 24 个 SPIR 全部失活或自激活（0/24），提示部分高度动态或表面理化性质特殊的病毒衣壳仍具挑战。
- **2 种植物病原细菌**：丁香假单胞菌（*Pseudomonas syringae* pv. *tomato*）III 型分泌效应子 **HopF2**（如 HopF2-SPIR#2）与野油菜黄单胞菌（*Xanthomonas campestris* pv. *campestris*）效应子 **XopG**（如 XopG-SPIR#3）。
- **1 种植物病原真菌**：玉米黑粉菌（*Ustilago maydis*）效应子 **Tip6**（Tip6-SPIR#1/3/9/25 均引发强烈 HR）。
- **1 种植物病原卵菌**：大豆疫霉（*Phytophthora sojae*）效应子 **Avh331**（Avh331-SPIR#2/9/10/11 均引发强烈 HR）。

![c6p06_fig2](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_fig2.webp)

## 5. AI 序列多样化与 GRAPE 植物体内定向进化

尽管从头设计已能获得 18.2% 的功能受体，但仍有大量靶标面临“有结合但无/弱激活”或“强激活伴随强自激活”的困境。由于植物细胞内微环境与 Pikm-1/Pikm-2 变构耦合过于复杂，纯理性设计难以一步到位。作者将 **SolubleMPNN**（用于提高可溶性并降低非特异性表面黏附）与本课题组前期开发的 **GRAPE** 植物体内定向进化平台（*Science* 2025, `eady2167`）深度融合（Fig. 3A–B）：

```mermaid
flowchart TB
    S1["AF3 预测 Binder-靶标异源二聚体"] --> S2["SolubleMPNN (T = 0.10) 生成 ~500 变体 -> 选 Top 72"]
    S2 --> S3["HelixFold 3 三态过滤 -> 切分 9-18 aa 高多样性片段"]
    S3 --> S4["Golden Gate / 重叠 PCR 随机组合 -> 克隆至 BeYDV (2x LIR) 复制子"]
    S4 --> S5["双轨共浸润本氏烟 (+Rep/RepA, +Pikm-2): 对照组(-靶标) vs 实验组(+靶标)"]
    S5 --> S6["HR 细胞死亡抑制滚环复制 (RCR) -> 4 dpi 提取 DNA 行 NGS 测序"]
    S6 --> S7["计算 DS = (1-j)/(1-i) 与 DS ratio = DS(+)/DS(-) -> 锁定高信噪比进化体"]
```

**物理与筛选逻辑**：GRAPE 的精妙之处在于将**细胞死亡表型直接转化为病毒复制子拷贝数的负向选择信号**。在无靶标对照组中，自激活变体会杀死宿主细胞并阻断双子病毒（BeYDV）滚环复制（RCR），从而在 NGS 文库中被提前耗竭；而在加入病原蛋白的实验组中，唯有“静息时不泄漏、遇靶标时强激活 HR”的理想变体才会产生最高的 **DS ratio**（$DS(+) / DS(-)$，Fig. 3C–E）。

作者通过两个典型案例验证了该闭环系统的双向纠偏能力：
1. **由弱变强（ToBRFV-CP-SPIR#20）**：针对突破番茄天然 *Tm-2²* 抗性的 ToBRFV 外壳蛋白，原始 `#20` 虽无自激活但仅引发微弱 HR。经 GRAPE 筛选并单独验证 7 个高 DS ratio 变体后，**6 个变体**（如 `evo2`）的 HR 强度显著跃升至接近满分（6–8 分），且保持零自激活。Co-IP 与植物体内双杂交（PhlF-VP64 驱动 `RUBY` 甜菜红素定量，`OD550`）证实其源于靶标结合亲和力的提升。
2. **去伪存真（BBWV2-Pro-SPIR#13）**：针对蚕豆萎蔫病毒 2 号半胱氨酸蛋白酶，原始 `#13` 响应强但自激活严重（AVR-PikD 对照组 HR 达 3–4 分）。经 GRAPE 优化后，7 个候选变体中有 **6 个**（如 `evo6`）几乎**完全消除了自激活**（对照 HR ≈ 0），同时保留了稳健的靶标特异性 HR（Fig. 3K–O）。

![c6p06_mech4](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech4.webp)

> [!tip] 原理插图导读
> 上图展示了 SolubleMPNN 片段重组建库（Panel A）与 GRAPE 滚环复制负向筛选的核心物理机制（Panel B），并并列呈现了 ToBRFV（增强响应）与 BBWV2（消除自激活）两大双轨进化战果。

![c6p06_fig3](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_fig3.webp)

## 6. 正交特异性、多靶标堆叠与活体病毒抗病验证

### 6.1 9×9 正交矩阵与“串联失败 vs. 共表达成功”的堆叠法则

农业生产中作物常面临多病原复合侵染。作者首先构建了包含 Pikm-1 及 9 个不同 SPIR 的 **9×9 交叉矩阵**（Fig. 4A–B），结果显示所有 SPIR 仅对各自同源靶标产生 HR，跨靶标交叉反应完全不可检测，证明了极高的正交性。

在探索多靶标堆叠策略时，作者发现了一个极具指导意义的**反面工程教训**：
- **单链串联双结合子（失效）**：将两个不同 Binder 串联嵌入同一条 Pikm-1 骨架中，虽在体内双杂交中仍能正常结合两种病原蛋白，但在烟草叶片中**完全无法激活 HR**。作者推测，双结合子模块过大的空间体积或过强的构象刚性阻断了 ID 向 NB-ARC/LRR 的变构传导。
- **独立全长 SPIR 共表达（成功）**：同时共表达多条全长单链 SPIR（例如病毒三联组 `ToBRFV-CP-SPIR#20-evo2 + BBWV2-Pro-SPIR#13-evo6 + PVX-CP-SPIR#16`，以及跨界效应子三联组 `HopF2-SPIR#2 + XopG-SPIR#3 + Tip6-SPIR#25`），可对所有对应病原蛋白产生互不干扰的叠加式强免疫激活（Fig. 4C–F）。

![c6p06_mech5](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech5.webp)

> [!tip] 原理插图导读
> 上图汇总了 SPIR 覆盖四界 18 种病原的战绩与 9×9 正交矩阵结果（Panel A），并在右侧（Panel B）对比了单受体串联双结合子变构锁死与多条全长 SPIR 独立共表达堆叠的机制差异。

![c6p06_fig4](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_fig4.webp)

### 6.2 活体病毒侵染性克隆、双对照排他性验证与转基因抗病

蛋白瞬时过表达往往高于真实病毒侵染丰度。为此，作者在 `n = 16` 生物学重复下测试了 SPIR 对 **ToBRFV、PVX 与 BBWV2 活体病毒侵染性克隆**的响应（Fig. 5），所有对应 SPIR 均在 3 dpi 激发出强烈 HR，而野生型 Pikm-1 完全无效。

为严密排除假阳性，作者针对 ToBRFV 设计了两项精妙的机制排他性对照（补充图 fig. S35）：
1. **嵌合病毒置换对照（ToBRFV-TMGMV-CP）**：将 ToBRFV-GFP 的外壳蛋白替换为不被识别的烟草轻绿花叶病毒外壳蛋白（TMGMV-CP）。该嵌合病毒可正常复制，但完全无法触发 SPIR 免疫，证明识别严格依赖 **ToBRFV-CP 序列特异性**。
2. **RdRp 终止密码子失活对照**：在 ToBRFV 的 RNA 依赖的 RNA 聚合酶（RdRp）中引入两个提前终止密码子，阻断病毒基因组复制及 CP 亚基因组 RNA 的转录。该突变体在共浸润时彻底丧失 HR 激发能力，排除了 T-DNA 本底渗漏表达干扰，确证 SPIR 识别的是**真实病毒复制周期中由病毒 RNA 翻译产生的 CP**。

最后，作者将 `ToBRFV-CP-SPIR#20-evo2 + Pikm-2` 稳定转入本氏烟中。无论是通过农杆菌浸润接种还是含病毒汁液的机械摩擦接种，转基因植株均展现出对 ToBRFV-GFP 侵染的显著抗性（补充图 fig. S34）。

![c6p06_mech6](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_mech6.webp)

> [!tip] 原理插图导读
> 上图全景总结了三大活体病毒侵染克隆的 HR 激活表现与稳定转基因抗病表型（Panel A），并以矢量示意图拆解了证实序列特异性与病毒 RNA 复制依赖性的双对照实验（Panel B）。

![c6p06_fig5](../attachments/Zotero/zhuProgrammableDesignSynthetic2026/c6p06_fig5.webp)

## 7. 局限性评估与未来工程展望

> [!warning] 当前技术边界与未解难题
> 1. **靶标范围受限**：当前管线要求靶标具备稳定的结构核心（`pTM > 0.8`）且定位于**植物细胞质**；对于高度无序蛋白、质外体（Apoplast）效应子或如 CMV-CP（0/24）等特殊衣壳蛋白仍难以奏效。
> 2. **初始成功率偏低**：总体 18.2% 的功能率与高达 58.1% 的自激活率表明，现有静态复合物预测指标（ipTM/pTM）尚未纳入 NLR 动态寡聚化与变构门控阈值约束。
> 3. **作物底盘迁移**：本研究表型与转基因验证均在模式植物本氏烟中完成，未来将其部署至番茄、马铃薯、水稻等主粮与经济作物时，需结合内源辅助 NLR 兼容性评估及大片段精准基因组整合技术（如迭代重组酶）`[背景补充]`。

## 8. 深度自测与工程实践思考题

1. **计算过滤阈值的物理意义**：在 HelixFold 3 过滤阶段，作者除了要求异源二聚体 `ipTM ≥ 0.85` 和单体 `pTM ≥ 0.85` 外，为何还专门设置了“结合子同源二聚体 `ipTM ≤ 0.60`”这一逆向阈值？若忽略该阈值会带来什么实验后果？

> [!success]- 参考解析
> NLR 受体的激活高度依赖寡聚化（如抗病小体形成）。若从头设计的 Binder 自身倾向于形成同源二聚体（`ipTM > 0.60`），在没有病原体蛋白存在的情况下，它就可能驱动两个 Pikm-1 分子发生非特异性邻近二聚化，从而拉松 NB-ARC 的自抑制锁，导致严重的**自激活细胞坏死（Autoactivity）**。设置 `ipTM ≤ 0.60` 是从计算源头剔除易自聚、易引发植物细胞毒性的候选设计。

2. **GRAPE 负向筛选的双轨对照必要性**：在利用 GRAPE 优化 `BBWV2-Pro-SPIR#13` 时，仅对 `+BBWV2-Pro` 样本进行测序能否筛选出低自激活的理想变体？为什么必须同时设置 `-BBWV2-Pro` 对照组并计算 $DS\text{ ratio}$？

> [!success]- 参考解析
> 不能。因为无论是“靶标诱导的特异性 HR”还是“无靶标时的自激活 HR”，都会杀死宿主细胞并抑制 BeYDV 滚环复制，导致该变体在 `+BBWV2-Pro` 组中均呈现高耗竭分数（DS）。只有同时测定 `-BBWV2-Pro` 组的本底耗竭分数 $DS(-)$，并按 $DS\text{ ratio} = DS(+) / DS(-)$ 排序，才能精确区分出“仅在靶标存在时才被耗竭、静息时复制子高拷贝存活”的高信噪比变体。

3. **多靶标堆叠的架构陷阱**：实验证明，将两个针对不同病毒的 AI Binder 串联放入同一个 Pikm-1 的 ID 位点时，双杂交证实其仍能结合两种靶标，却无法激发植物 HR 免疫。如果你需要在一个水稻或番茄品种中同时赋予对 ToBRFV、PVX 和 BBWV2 的抗性，应采用何种基因工程策略？为什么？

> [!success]- 参考解析
> 应采用**多条独立的全长单链 SPIR 共表达堆叠策略**（配合共表达 Pikm-2），而**非**单受体内部串联双结合子，也**非**依赖 T-DNA 体内退火的 T-Brick 系统。原因有二：（1）单受体内串联双结合子会因体积增大或构象刚性增强而阻断 ID 向 NB-ARC/LRR 的变构信号传递；（2）T-Brick 依赖瞬时 T-DNA 同源退火，不完全兼容稳定遗传转化，只有独立的全长 SPIR 表达框才能在稳定转基因株系中实现互不干扰的多重正交抗病性。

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
