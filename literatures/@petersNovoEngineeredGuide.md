---
title: De novo engineered guide RNA-directed transposition with TnpB-family proteins reveals features of naturally evolved systems
tags:
- Literature/GeneEditing
- gene-editing/non-crispr
- transposon/tnpb-tldr
- transposon/cast
- protein-engineering/interface-gating
- literature/deep-reading
authors:
- Joe E Peters
journal: ''
year: 2026
published: '2026'
doi: ''
status: 精读完成
related: []
collections:
- 基因编辑/2. 祖先型及新型非CRISPR引导系统
citekey: petersNovoEngineeredGuide
zotero-key: BD623SQU
zotero_uri: zotero://select/library/items/BD623SQU
---

# De novo engineered guide RNA-directed transposition with TnpB-family proteins reveals features of naturally evolved systems

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/BD623SQU)
> - **PDF 附件**：[Peters - De novo engineered guide RNA-directed transposition with TnpB-family proteins reveals features of na.pdf](file:///C:/Users/yang/Zotero/storage/NFH4V7KP/Peters%20-%20De%20novo%20engineered%20guide%20RNA-directed%20transposition%20with%20TnpB-family%20proteins%20reveals%20features%20of%20na.pdf)
> - **Citekey**：`@petersNovoEngineeredGuide`

---

> [!abstract] 文献元数据与核心贡献速览
> - **原文标题**：*De novo engineered guide RNA-directed transposition with TnpB-family proteins reveals features of naturally evolved systems*
> - **作者团队**：Richard D. Schargel¹, Laura Chacon Machado¹, Shravanika Kumaran¹, Jordan E. Thesier¹, Alba Guarné², Joseph E. Peters¹,³,*（康奈尔大学微生物学系 & 麦吉尔大学生物化学系）
> - **发表平台与日期**：bioRxiv 预印本，2025 年 8 月 27 日｜**DOI**：`10.1101/2025.08.27.672191`
> - **核心突破**：首次利用天然核酸酶失活的 [[TnpB样核酸酶失活阻遏子|TnpB-like nuclease-dead repressors (TldRs)]] 替代 [[V-K型CRISPR关联转座子|Type V-K CRISPR-associated transposon (CAST)]] 中的 Cas12k 效应蛋白，通过柔性连接肽将其与 [[TniQ衔接蛋白|TniQ]] 融合，从头构建了不依赖 CRISPR 阵列与宿主核糖体因子 [[核糖体蛋白S15|ribosomal protein S15]] 的极简 RNA 引导转座系统——**ROUTE**（[[阻遏子驱动的单向转座元件|Repressor Operated Unidirectional Transposable Elements]]）。该系统在大肠杆菌质粒与染色体靶标上均实现了媲美天然 ShCAST 的高效单向整合（质粒最优在靶率约 86%–99%，染色体在靶率约 58%–83%），完整保留 [[靶向免疫|target immunity]]，并可通过融合 [[归巢缺口内切酶nAniI|nicking homing endonuclease nAniI]] 至 [[TnsB转座酶|TnsB]] 将 [[复制型转座|replicative transposition]] 转化为干净的 [[剪切-粘贴型转座|cut-and-paste transposition]]（共整合体比例由 ~40% 降至 <4%）。与此同时，作者通过结构导向的 [[TniQ-TnsC界面工程|TniQ–TnsC interface engineering]]，揭示了单点适度削弱界面结合能可选择性抑制 ShCAST 的效应子非依赖性脱靶并反升在靶活性。

## 1. 研究背景与分子工程痛点

[[CRISPR关联转座子|CRISPR-associated transposons (CASTs)]] 是天然进化出的 [[Tn7样转座子|Tn7-like transposons]]，通过劫持失活的 CRISPR-Cas 效应复合物实现不依赖宿主 [[同源重组|homologous recombination (HR)]] 与靶标 DNA [[双链断裂|double-strand break (DSB)]] 的大片段可编程整合。然而，现有天然 CAST 系统在向真核生物与临床转化时面临三重核心工程瓶颈：

1. **编码体积负担（Coding burden）**：I 型 CAST（I-F3、I-B1、I-B2、I-D）依赖多亚基 [[级联复合物|Cascade]]，基因编码容量庞大，严重受限于 [[腺相关病毒|adeno-associated virus (AAV)]] 等载体的包装上限（约 4.7 kb `[背景补充]`）。
2. **宿主因子依赖与脱靶背景**：尽管单效应子 V-K 型 CAST（以 *Scytonema hofmannii* 来源的 [[ShCAST系统|ShCAST]] 为代表）结构更为紧凑，但其功能严格依赖细菌宿主核糖体蛋白 S15 结合 [[单向导RNA|single-guide RNA (sgRNA)]] 骨架并变构招募 TniQ 与 [[TnsC ATP酶|TnsC]]；同时，ShCAST 存在高背景的效应子非依赖性（TnsB+TnsC+TniQ-only）脱靶转座。
3. **复制型转座导致的共整合体副产物**：V-K 型 CAST 缺乏天然 [[TnsA核酸内切酶|TnsA]] 亚基，仅能通过 TnsB 切割转移链，经由复制型转座产生包含完整供体质粒骨架的 [[共整合体|cointegrate]]，需依赖宿主同源重组二次解离为单拷贝插入。

从分子进化视角看，Cas12 家族效应蛋白起源于 [[IS200/IS605转座子|IS200/IS605 transposon]] 编码的祖先型 RNA 引导核酸酶 [[TnpB核酸酶|TnpB]]（约 400 aa）及其真核同源物 [[Fanzor核酸酶|Fanzors]]。近期发现的 TldR 亚家族是从转座子驯化而来的 RNA 引导转录阻遏子，因催化结构域与 [[锌指结构域|zinc-finger (ZnF) domain]] 天然缺失而丧失核酸酶活性，尺寸更极致地压缩至约 300–350 aa。Peters 团队由此提出核心科学问题：**能否跳出自然界 CRISPR 劫持路径，直接将极简的 TnpB 家族成员（尤其是 TldR）与 Tn7 样转座引擎偶联，从头工程化一类“去 CRISPR 化”的高性能 RNA 引导转座系统？**

![c2p06_peters_mech1](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_mech1.webp)

> [!tip] 原理插图导读
> 上图对比了天然 V-K 型 ShCAST 与从头构建的 ROUTE（ShTniQ-TldR）转座复合体架构。天然 ShCAST（左）需要 639 aa 的 Cas12k、约 230 nt 的长 sgRNA 以及宿主核糖体蛋白 S15 共同搭建变构桥梁，才能招募 TniQ 与 TnsC 螺旋丝；而 ROUTE 系统（右）通过一条 25 aa 柔性连接肽将 ShTniQ 直接共价锚定至天然核酸酶失活的极简 TldR（310–356 aa）上，配以约 100 nt 极简骨架与 20 nt 引导序列，彻底解除了对宿主因子 S15 的依赖，并在 TAM 下游 47–68 bp（主峰 60–61 bp）维持严格的单向插入与靶向免疫。

## 2. 核心工程参数速查表

> [!info] 参数提取原则
> 下表所有数值均直接提取自论文正文、Methods、Figures 及 Supplementary Figures；原文未测定或未披露的参数严格标注“原文未报告”，必要的领域常识标注 `[背景补充]`。

| 参数维度 | 具体指标 | ROUTE (ShQ-25aa-Efa1 / ShQ-25aa-Eho) | 天然参照 ShCAST (WT / 界面突变体) |
| :--- | :--- | :--- | :--- |
| **系统架构与蛋白尺寸** | 靶向效应蛋白尺寸 | Efa1TldR 与 EhoTldR 分别为 356 aa / 310 aa（Fig S1 所列两数，正文综述区间 ~300–350 aa） | ShCas12k：639 aa（对比：Dra2TnpB 408 aa，ApmFanzor2 520 aa） |
| **系统架构与蛋白尺寸** | TniQ 衔接蛋白尺寸 | ShTniQ 约 170–190 aa（原文未报告 ShTniQ 精确 aa 数；同族 AcTniQ 184 aa，N7TniQ 167 aa） | ShTniQ（约 170–190 aa） |
| **系统架构与蛋白尺寸** | 融合方式与连接肽 | N-ShTniQ — 柔性连接肽（测试 15/25/35 aa，**优选 25 aa**）— C-TldR | 非共价组装（依赖 Cas12k–sgRNA–S15 复合物变构招募 TniQ） |
| **系统架构与蛋白尺寸** | 转座引擎与总编码长度 | ShTnsB + ShTnsC + ShTniQ-25aa-TldR（具体 kb 总长原文未报告；较 ShCAST 省去 ~283–329 aa 的效应子冗余） | ShTnsB + ShTnsC + ShTniQ + ShCas12k + 宿主因子 S15 |
| **宿主因子依赖性** | 细菌核糖体蛋白 S15 | **不需要**（彻底解除 S15 依赖） | **严格依赖** S15 结合 sgRNA 骨架并招募 TniQ/TnsC |
| **gRNA 设计与识别约束** | TAM / PAM 序列约束 | 5 nt 严格 TAM：Efa1TldR 为 `5'-TTTAA-3'`；EhoTldR 为 `5'-GTTAT-3'`（第 1 位突变 `ATTAA`/`ATTAT` 丧失特异性） | ShCas12k 识别 5'-GTN-3' PAM `[背景补充]`（原文未详列 ShCas12k PAM 序列） |
| **gRNA 设计与识别约束** | gRNA 骨架与加工 | 极简骨架 ~100 nt（Efa1：−100 至 0；Eho：−97 至 0），两端加 **5' HH 与 3' HDV 核酶**自切割定长 | 原生 sgRNA ~230 nt + 24 nt spacer（依赖宿主 RNase 加工；3' HDV 自加工在 *E. coli* 中无显著增益） |
| **gRNA 设计与识别约束** | 最优引导序列（Spacer）长度 | **20 nt 全长互补**（显著优于转录抑制所用的 9 nt/16 nt；Efa1 40 nt 仍高活，Eho 40 nt 频率骤降） | 24 nt spacer（Fig S4A） |
| **gRNA 设计与识别约束** | 茎环截短耐受性 | Efa1 容忍 T1（−24 nt，在靶 ~84%），T2（−39 nt）降至 ~50%；Eho 对 T1（−12 nt）/T2（−29 nt）高度敏感 | 原文未报告 |
| **插入特征与效率** | 插入窗口与主峰 | TAM 下游 **47–68 bp**（约 20 bp 窗口），主峰高度富集于 **60–61 bp** | PAM 下游 **60–66 bp** |
| **插入特征与效率** | 插入方向性 | **100% 单向插入**（单一定向，与天然 V-K CAST 一致） | 单向插入 |
| **插入特征与效率** | F 质粒在靶率（Mating-out） | 初始 `Plac` 位点 ~39%–46%；优化 `lacZ` 靶点最优达 **~99%**（Efa1 guide 3，频率 ~4.3%）与 **~86%**（Eho guide 2，频率 ~6%；guide 3 频率达 ~15%） | 文献报道 WT ShCAST ~50%–60%；本研究 `lacZ` 靶点下 WT 脱靶高，单点突变体（F12V/H34D）在靶菌落 >5000 且脱靶极低 |
| **插入特征与效率** | 染色体在靶率（Mating-in） | ShQ-25aa-Efa1：**~58%**；ShQ-25aa-Eho：**~83%** | WT ShCas12k：**~79%** |
| **插入特征与效率** | 载荷能力（Cargo size） | 实验采用含 KanR 的 miniShDonor（具体最大载荷 kb 上限**原文未报告**） | 多 kb 级（引言泛述 multi-kilobase；具体上限原文未报告） |
| **脱靶与安全性** | 共整合体比例（Cointegrate） | 配 WT ShTnsB：~40%；配 **nAniI-ShTnsB 融合蛋白**：降至 **<4%**（同时在靶率维持 ~88%–99%） | 配 WT ShTnsB 高共整合体；配 nAniI-ShTnsB 显著降低共整合体与脱靶（Fig S7） |
| **脱靶与安全性** | 靶向免疫（Target immunity） | **完整保留**：靶点下游 50/250/500 bp 处预存供体元件时，二次插入频率被抑制近 **100 倍** | 天然保留 `[背景补充]` |
| **脱靶与安全性** | 错配敏感性（Seed/Distal） | TAM 近端种子区 1–2 nt 错配即致在靶率骤降（Efa1 <30%，Eho <10%）；远端 10–13 nt 错配同样大幅削弱活性 | 原文未报告 |
| **递送与验证体系** | 验证模型与方法 | 原核 *E. coli* 体系（BW27783 供体 / CW51 受体 mating-out；BW20767 供体 / PO6196 受体 mating-in）；真核细胞递送与编辑**原文未报告** | *E. coli* 质粒与染色体蓝白斑筛选及 Illumina 测序（BBMap 比对） |
| **关键消融与突变** | 跨家族效应子与 TniQ 消融 | dTnpB (D191A) / dFz2 (E467A) 融合 ShTniQ **失败**；N7TniQ 及 I-B1/I-D/I-F3b/Tn6022 TniQ 融合 TldR **失败**；仅 ShTniQ 与 AcTniQ 有效 | ShTniQ 单点突变（W10F/F12V/N33L/H34D/H34E）降脱靶升在靶；双环叠加失活；同源突变在 AcCAST/N7CAST 无益，在 ROUTE 中无效（Fig S9） |

## 3. 核心机制与工程设计深度拆解

### 3.1 去 CRISPR 化的极简模块偶联：ShTniQ–TldR 融合架构（ROUTE）

> [!tip] 机制直觉类比
> 可以将天然 V-K 型 ShCAST 想象成一台“多级齿轮传动的重型塔吊”：Cas12k（定位雷达）必须先借助宿主因子 S15（专用离合器）和超长 sgRNA 支架，才能把定位信号传递给 TniQ（吊钩接口），进而组装 TnsC 螺旋丝轨道并唤醒 TnsB 吊装 DNA。而 ROUTE 系统则像“直连式柔性机械臂”：作者用体积极小的天然死核酸酶 TldR（精密磁吸定位夹）直接替代 Cas12k，舍弃了 S15 离合器，改用一根 25 aa 的柔性连接肽（万向节软缆）将 TniQ 拴在 TldR 旁。只要 TldR 锚定靶标 DNA，被拴在附近的 TniQ 就能顺势搭上 TnsC 螺旋丝，直接启动下游转座。

作者选取了 TldR 两个主要进化分支的代表蛋白：来自 *Enterococcus faecalis* 的 **Efa1TldR** 与来自 *Enterobacter hormaechei* 的 **EhoTldR**。

> [!warning] 原文细节勘误提示
> 精读核对发现，正文第 4 页文字将 Efa1TldR 描述为 `fliCp-TldR`、将 EhoTldR 描述为 `oppF-TldR`；但 **Fig 1C** 明确标注为 `*E. faecalis* opp-TldR (TTTAA)-TAM` 与 `*E. hormaechei* fliCp-TldR (GTTAT)-TAM`（且据前人研究 Wiegand et al. *Nature* 2024，肠球菌属携带 opp-TldR、肠杆菌科噬菌体携带 fliCp-TldR）。因此 Fig 1C 的标注符合原始分类，正文第 4 页该句存在分支名称互换的微小笔误。

结构预测（AlphaFold3）表明，TldR 的 N 端在空间上远离下游靶标 DNA（即 TnsC/TnsB 需要招募的一侧）。若直接将 ShTniQ 融合至 TldR 的 N 端而不加连接肽，空间位阻将阻止 TniQ 正确贴合下游 DNA。因此，作者在 ShTniQ（C 端）与 TldR（N 端）之间插入了 **15 aa、25 aa、35 aa** 三种长度的柔性连接肽（Fig 1C–D）。AlphaFold3 复合物预测证实，柔性连接肽能够绕过 TldR 蛋白表面，将 ShTniQ 精准摆放到位，使其 N 端 TnsC 结合结构域朝向下游靶 DNA，呈“待命招募”构象。

![c2p06_peters_fig1](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_fig1.webp)

**Figure 1 逐 Panel 深度拆解**：
- **Panel A**：概念架构演进图。上半部展示天然 ShCAST（Cas12k + S15 + TniQ + TnsC 螺旋丝 + TnsB 二聚体结合 LE/RE 转座子末端）；左下展示天然 TldR 的 RNA 引导转录阻遏功能；右侧展示经柔性连接肽融合成型的极简嵌合体 ROUTE（TniQ–TldR），无需 Cas12k 与 S15 即可招募 TnsC/TnsB 完成整合。
- **Panel B**：F 质粒靶标报告构建体示意图。在 `lacZ` 上游 `Plac`（−35/−10 区）与 `lacO` 之间精准插入 `TTTAA`（Efa1）或 `GTTAT`（Eho）TAM 序列，用于同步评估 β-半乳糖苷酶（β-gal）转录抑制活性与转座靶向效率。
- **Panel C**：融合蛋白与初始 gRNA 表达盒设计。左侧为 `TniQ–[15/25/35 aa Linker]–Efa1TldR` 配 240 nt 骨架 + 20 nt spacer；右侧为对应的 `EhoTldR` 构型。
- **Panel D**：AlphaFold3 预测的 `ShTniQ-35aa-Efa1`–DNA 复合物（左）与冷冻电镜解析的 `ShCas12k-ShTniQ-S15`（PDB: 8EA3，右）结构比对。可见尽管缺少 Cas12k 与 S15 的刚性支架，35 aa 柔性连接肽仍能绕行至 DNA 下游，使黄色的 TniQ 及其 N 端 TnsC 结合域占据与天然复合物高度一致的几何位置。

#### 功能验证、插入窗口特征与跨家族边界（Figure 2）

在确认 ShTniQ 融合未破坏 TldR 的 DNA 结合能力（β-gal 抑制实验中，ShQ-Efa1 达到约 75% 抑制，ShQ-Eho 达到约 45%–60% 抑制，Fig 2A）后，作者利用 [[交配转出实验|mating-out assay]]（Fig 2B）与 Illumina 测序系统评估了转座性能：

![c2p06_peters_fig2](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_fig2.webp)

**Figure 2 逐 Panel 深度拆解**：
- **Panel A**：β-gal 转录阻遏实验（Miller Assay）。所有连接肽长度（15/25/35 aa）的 ShQ-Efa1 均比 WT Efa1TldR 展现出更强的抑制（约 75% 抑制，残余活性 ~25%）；ShQ-Eho 则略弱于 WT EhoTldR（残余活性 ~40%–55%），作者推测与 N 端融合影响蛋白表达水平有关。
- **Panel B**：Mating-out 实验流程示意图。供体菌株 *E. coli* BW27783 携带转座机器、miniElement（KanR）及目标 F 质粒（SpecR）；诱导转座 20 h 后与受体菌 CW51（NalR/RifR）接合，通过 `KanR / SpecR` 菌落比值定量转座频率，并辅以 X-gal 蓝白斑筛选定量 `lacZ` 在靶率。
- **Panel C**：`Plac` 靶点转座频率。相较 ShQ-only 与空载体（EV）对照，Efa1（最高 ~0.82%，25 aa）与 Eho（最高 ~0.89%，15/25 aa）融合体均显著提升转座频率。
- **Panel D**：Illumina 测序定位 F 质粒插入位点分布（TAM 下游 0–100 bp）。TnsBC-only 对照在靶率 <0.1%；除 `ShTniQ-15aa-Eho`（<0.1%）外，其余融合体在靶率均达 **32.5%–46.4%**（与 WT V-K CAST 在同类体系中 ~50%–60% 接近）。插入窗口集中于 **TAM 下游 47–68 bp**，主峰极其稳定地锁定在 **60–61 bp**，且为 **100% 单向插入**。值得注意的是，连接肽从 15 aa 增至 35 aa 并未进一步展宽插入窗口，说明 ~20 bp 的窗口宽度（较 WT ShCAST 的 60–66 bp 略宽）主要源于 TniQ 与 TldR 之间缺乏直接刚性蛋白-蛋白界面，而非连接肽本身长度。
- **Panel E**：多靶点 `lacZ` 蓝白斑筛选与 TAM 突变测试（均采用最优 25 aa 连接肽）。不同 gRNA 间转座频率差异高达 20 倍（含 μTAM 达 40 倍）：`ShQ-25aa-Efa1` 在 guide 3 实现 **~99% 在靶率**（频率 ~4.3%）；`ShQ-25aa-Eho` 在 guide 2 实现 **~86% 在靶率**（频率 ~6%），guide 3 频率高达 ~15%。第 1 位点突变的 μTAM（`ATTAA` / `ATTAT`）导致特异性崩塌（Efa1 在靶率 <5%，Eho 虽频率高达 ~11% 但在靶率仅 ~12%）。
- **Panel F–H**：基于 6,580 个蓝细菌基因组构建的 V-K CAST TnsB 系统发育树（外群 Tn5053），以及跨系统 TniQ 兼容性测试。`AcTniQ`（184 aa，来自 *Anabaena cylindrica* AcCAST）融合 TldR 可实现可检测的在靶转座（Efa1 在靶 ~37%，Eho ~11%），但效率低于 ShTniQ；而与 ShCAST 亲缘更近的 `N7TniQ`（167 aa，来自 *Nostoc* sp. PCC7101）却完全无转座活性。结合补充实验 **Fig S2**（I-B1、I-D、I-F3b、截短型 I-F3 及非 CRISPR Tn6022 的 TniQ 均失败）与 **Fig S3**（催化失活的 `Dra2 dTnpB [D191A]` 与 `Apm dFanzor2 [E467A]` 融合 ShTniQ 均无高于背景的在靶插入），表明：**V-K 型 TniQ 的小尺寸（~170–190 aa vs 其他家族 300–500 aa）是必要非充分条件，且 TldR 作为专职转录阻遏子可能进化出了显著高于核酸酶型 TnpB/Fanzor2 的 DNA 驻留亲和力与 RNP 稳定性。**

### 3.2 向导 RNA 的从头重构与“20 nt 全长互补”反直觉规律

> [!tip] 机制直觉类比
> 既往认为 TldR 仅需 9–16 nt 引导序列即可工作，就像“轻触式门禁卡”——短暂贴合足以挡住 RNA 聚合酶前进（转录阻遏）；但驱动大型转座体组装并完成 DNA 链转移，则如同“重型液压锁紧”——需要更长的 R-loop 结合锚（完整 20 nt 碱基配对）来维持足够长的滞留时间与构象稳定性，才能抗衡脱靶噪声并成功招募 TnsC 螺旋丝。

在天然 TldR 中，gRNA 带有长达 ~240 nt 的 5' 延伸序列，且依赖未知宿主 RNA 加工机制，此前测得 Efa1TldR 与 EhoTldR 的最大功能引导长度仅为 9 nt 和 16 nt。作者对 TldR gRNA 实施了两步精密工程改造：
1. **骨架极简化**：切除冗余 5' 延伸尾，将骨架压缩至 **~100 nt**（Efa1：−100 至 0；Eho：−97 至 0）。
2. **核酶自切割精密定长**：在转录本 5' 端加装 [[锤头核酶|hammerhead (HH) ribozyme]]，3' 端加装 [[丁型肝炎病毒核酶|hepatitis delta virus (HDV) ribozyme]]，使其在体内不依赖宿主 RNase 即可自切割释放长度严格锁定的成熟 gRNA（Fig 3A）。

![c2p06_peters_fig3](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_fig3.webp)

**Figure 3 逐 Panel 深度拆解**：
- **Panel A**：常规 240 nt 未加工 gRNA 表达盒（上）与 `J23119–HH–[~100 nt 骨架 + 6–40 nt Spacer]–HDV–T7t` 自加工极简表达盒（下）结构对比。
- **Panel B–C**：引导序列长度对转座频率（B）与在靶率（C）的影响。自加工 20 nt gRNA 较原始 20 nt-REG 显著提升转座频率（Efa1 由 ~3.1% 升至 ~4.3%，Eho 由 ~1.4% 升至 ~2.7%）。令人意外的是，先前报道的“最大长度” **9 nt（Efa1）与 16 nt（Eho）均表现不佳**：Efa1 9 nt 在靶率骤降至仅 **19%**；而完整 **20 nt** 使两者的频率与在靶率同步达到峰值（~70%–77%）。延长至 40 nt 时，Efa1 仍保持高活性（~5.1%），但 Eho 转座频率几乎归零（尽管少数插入仍在靶）。（对照实验 **Fig S4** 显示，在天然 ShCAST 中加装 3' HDV 核酶并未在 *E. coli* 中带来增益，因宿主 RNase 已能有效加工 Cas12k sgRNA，但在缺乏兼容 RNase 的异源/真核宿主中可能仍有价值。）
- **Panel D–E**：碱基错配耐受图谱（Efa1 与 Eho）。TAM 近端种子区 1 nt（MM-1）或 2 nt（MM-2）错配即导致在靶率崩溃（Efa1 降至 ~6%–26%，Eho 降至 ~3%–9%）；远端第 17–20 位 4 nt 错配（MM-3）仍维持较高在靶率（Efa1 ~83%，Eho ~65%），但远端扩展至 10 nt（MM-4，仅留近端 10 nt 配对）或 13 nt（MM-5，仅留近端 7 nt 配对）时，转座频率与在靶率双双暴跌。这证明 **20 nt 的序列特异性碱基配对（而不仅是 RNA 物理长度）是驱动高效、高特异转座的核心需求**。
- **Panel F–K**：gRNA 最大茎环截短工程。对 Efa1TldR gRNA（F）截短 24 nt（T1）几乎不影响频率与在靶率（~84%，G–H），截短 39 nt（T2）则使在靶率降至 ~50%；而 EhoTldR gRNA（I）对截短极为敏感，T1（−12 nt）与 T2（−29 nt）均致频率与在靶率大幅衰减（J–K），揭示了不同 TldR 分支在 RNA 骨架刚性上的显著差异。

### 3.3 剪切-粘贴转化、靶向免疫保留与染色体整合验证

> [!tip] 机制直觉类比
> 复制型转座就像“撕胶带没带剪刀”——只割断了一条边（转移链），结果把整个胶带卷（供体质粒骨架）一起粘到了墙上（形成共整合体）。将 nAniI 缺口酶融合到 TnsB 上，相当于在转座酶旁配了一把精准的“副剪刀”，同步剪断另一条边（非转移链），从而干脆利落地把目标片段“剪切-粘贴”进靶 DNA，不留任何质粒骨架残渣。

为克服 V-K 型转座引擎的三大应用障碍，作者在 **Figure 4** 中依次验证了剪切-粘贴转化、靶向免疫与细菌染色体原位整合：

![c2p06_peters_mech2](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_mech2.webp)

> [!tip] 原理插图导读
> 上图整合了 ROUTE 系统的两大关键工程升级：上半部（模块一）展示 5' HH 与 3' HDV 核酶如何将初级转录本自切割为 `5' ~100 nt 极简骨架 + 3' 20 nt 引导序列` 的精密定长成熟 gRNA，并与 TldR 在 5 nt TAM 旁形成完整 20 nt R-loop；下半部（模块二）对比野生型 ShTnsB 介导的复制型转座（~40% 含 TetR 骨架的共整合体）与工程化 nAniI-ShTnsB 介导的剪切-粘贴型转座（nAniI 切割非转移链，使共整合体骤降至 <4%，产出干净的单拷贝简单插入）。

![c2p06_peters_fig4](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_fig4.webp)

**Figure 4 逐 Panel 深度拆解**：
- **Panel A**：复制型转座（左，WT ShTnsB 形成含 KanR 双拷贝与 TetR 骨架的共整合体，仅极低频经同源重组变为简单插入）与剪切-粘贴型转座（右，天然 Tn7 TnsA/TnsB 或工程化 `nAniI-ShTnsB` 直接产出简单插入）机制对比。
- **Panel B–D**：引入供体质粒骨架抗性标记 TetR 后，通过 `KanR+TetR / KanR` 比值精确量化共整合体比例。配对 `nAniI-ShTnsB` 后，ShQ-Efa1 与 ShQ-Eho 的共整合体比例均由 **~40% 骤降至 <4%**（D），同时在靶率进一步攀升（C，Efa1 达 ~99%，Eho 达 ~88%），且 ShQ-Eho + nAniI-B 的总体转座频率反而提升至 ~4%（B）。
- **Panel E**：靶向免疫（Target immunity）测定。在预设靶点下游 50 bp、250 bp 或 500 bp 处预埋一个 miniShDonor 拷贝后，无论是 ShQ-25-Efa1 还是 ShQ-25-Eho，其二次转座频率均较无预埋对照（~3%）骤降近 **100 倍**（跌至 ~0.01%–0.03%）。这证明尽管靶向模块完全脱离了 CRISPR 体系，由 TnsB–TnsC 介导的防重复插入安全机制依然完整运行。
- **Panel F–H**：[[交配转入实验|Mating-in assay]] 评估大肠杆菌染色体 `lacZ` 原位整合。供体菌 BW20767 携带条件复制型 `oriR6K` 供体质粒（在缺乏 `pir` 基因的受体菌 BW27783 `lacZYA+` 中无法复制，唯有整合入染色体方可存活）。结果显示，`ShQ-25aa-Efa1` 与 `ShQ-25aa-Eho` 在染色体上分别取得 **~58%** 与 **~83%** 的在靶率（H），其中 Eho 融合体的菌落数（~3,750，G）与在靶率（~83%）全面媲美乃至微超天然 `ShCas12k`（菌落数 ~3,100，在靶率 **~79%**）。

### 3.4 TniQ–TnsC 界面能量门控：选择性抑制 ShCAST 脱靶转座

> [!tip] 机制直觉类比
> 野生型 ShCAST 的 TniQ–TnsC 结合界面像一块“吸力过强的磁铁”：即便没有 Cas12k 导航员发号施令，TniQ 也能靠自身强吸力随处吸住 TnsC 螺旋丝，引发大量无导航的随机脱靶。作者通过单点突变把磁铁吸力稍微调弱一档（精确削弱界面结合能）——单独的 TniQ 吸不住 TnsC 了（背景脱靶断崖式消失），但一旦 Cas12k-sgRNA 在真靶点就位，它提供的额外协同扶手力刚好补足这部分能量缺口，让所有原本被脱靶分流的转座机器集中涌向正确靶点，反而在靶效率大增。

在并行研究中，作者解析了 ShCAST 脱靶高发的结构根源：在 ShCAST 转座体（PDB: 8EA3）中，TniQ 分别与 TnsC 螺旋丝末端第 11 亚基（**TnsC11**，包埋表面积约 **900 Å²**）和第 12 亚基（**TnsC12**，包埋表面积约 **300 Å²**）接触。其中，与 TnsC11 的结合由 TniQ 的 N 端锚定区（Met1–Leu13，关键残基 **W10**、**F12**）及第二环区（**N33**、**H34**）介导；与 TnsC12 的结合由 **E147–D148** 及 **R155** 介导（Fig 5A–C）。

![c2p06_peters_mech3](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_mech3.webp)

> [!tip] 原理插图导读
> 上图阐释了 TniQ–TnsC 界面微调门控 V-K 型 CAST 脱靶的分子能量学逻辑。左侧（a）标示了 TniQ 与 TnsC11（~900 Å²，由 W10/F12 与 N33/H34 介导）及 TnsC12（~300 Å²，由 E147/D148 介导）的接触热点；右侧（b）对比了三种能量状态：野生型强界面允许无 Cas12k 的自发脱靶组装；单点适度削弱突变（W10F、F12V、N33L、H34D）阻断自发结合，仅在 Cas12k-sgRNA 协同补偿下高效触发在靶转座；双环叠加突变则过度破坏界面，超出 Cas12k 补偿阈值而彻底失活。

![c2p06_peters_fig5](../attachments/Zotero/petersNovoEngineeredGuide/c2p06_peters_fig5.webp)

**Figure 5 逐 Panel 深度拆解**：
- **Panel A–C**：ShCAST 转座体局部冷冻电镜结构及 TniQ–TnsC11（B，展示 W10–L113、F12/N33–Y115、H34–E131 氢键与疏水作用网络）和 TniQ–TnsC12（C，展示 E147、D148）放大视图。
- **Panel D**：ShCAST 中 TniQ 界面突变体在无效应子（BCQ only，`-`）与有效应子（BCQ + sgRNA + Cas12k，`+`）条件下的蓝白斑菌落统计。WT TniQ 在 `-` 条件下产生极高的脱靶菌落（>4,000，绿色柱），而在 `+` 条件下在靶菌落反而很低（<500）；引入单点突变 **W10F、F12V、N33L、H34D、H34E** 后，效应子非依赖性脱靶几乎清零，而在靶菌落数飙升至 **~1,800–5,600**（F12V 与 H34D 表现尤为惊艳）。补充图 **Fig S5** 进一步证实，同时突变 TnsC11 的两个接触环（如 `W10F+N33L` 或 `F12V+H34D`）会导致转座活性严重衰退或归零；而叠加 TnsC12 界面突变（`E147R D148R`）与 W10F/H34D 仅产生与单点突变相近的效果。
- **Panel E–F**：将 ShCAST 的有益突变按序列比对（**Fig S6**）移植至 `AcCAST`（E）与 `N7CAST`（F）。结果发现，AcCAST 与 N7CAST 在野生型状态下本身几乎无脱靶（且 AcCAST 在靶频率比 ShCAST 高约 10 倍），移植同源突变（如 AcTniQ N48L/S49D 或 N7TniQ F11V/Y33D）大多无益甚至显著损害活性（仅 AcTniQ K23F 略有微升）。此外，在 ROUTE（ShTniQ-TldR）中引入 N33A/H34A 并未降低脱靶（**Fig S9**），印证了 TldR 与 TniQ 之间缺乏类似 Cas12k–TniQ 的直接协同变构界面。

### 3.5 ROUTE 系统全流程分子机制图（Mermaid）

```mermaid
flowchart TD
    A["极简核酶自切割转录本 (J23119-HH-100nt骨架-20nt引导-HDV-T7t)"] --> B["5' HH / 3' HDV 自切割释放定长成熟 gRNA"]
    B --> C["与融合蛋白 ShTniQ-25aa-TldR 组装 RNP (无需宿主因子 S15)"]
    C --> D{"识别 5 nt 严格 TAM (TTTAA 或 GTTAT) 与 20 nt 靶标序列"}
    D -- "种子区错配或 μTAM" --> E["R-loop 失稳: 靶向转座终止"]
    D -- "20 nt 全长互补配对" --> F["TldR 稳定锚定靶标 DNA"]
    F --> G["25 aa 柔性连接肽将 ShTniQ 定位至下游 DNA"]
    G --> H{"下游 50-500 bp 是否存在预存转座元件?"}
    H -- "是 (靶向免疫激活)" --> I["TnsB 清除局部 TnsC: 转座抑制约 100 倍"]
    H -- "否 (允许整合)" --> J["ShTniQ 招募 TnsC 螺旋丝并激活转座酶"]
    J --> K{"转座酶构型选择"}
    K -- "WT ShTnsB (仅切转移链)" --> L["复制型转座: 产生约 40% 共整合体"]
    K -- "nAniI-ShTnsB (双链切割)" --> M["剪切-粘贴单向插入 (TAM 下游 47-68 bp, 主峰 60-61 bp, 共整合体 <4%)"]
```

## 4. 横向工程对比：ROUTE vs 主流 RNA 引导转座系统

| 比较维度 | ROUTE (ShQ-25aa-TldR + nAniI-B) | 天然 V-K 型 ShCAST (WT / 界面优化版) | I-F3 型 CAST (如 *V. cholerae* INTEGRATE) `[背景补充]` |
| :--- | :--- | :--- | :--- |
| **靶向效应模块** | 单蛋白 TldR（310–356 aa，非 CRISPR） | 单蛋白 Cas12k（639 aa） | 多亚基 Cascade（TniQ–Cas6/7/8，编码总长 >3.5 kb） |
| **宿主因子需求** | **无（解除 S15 依赖）** | 严格依赖细菌核糖体蛋白 S15 | 无需 S15（真核化改造仍需多蛋白共表达） |
| **gRNA 长度与加工** | ~100 nt 骨架 + 20 nt 引导（HH/HDV 自切割） | ~230 nt sgRNA + 24 nt 引导 | ~60 nt crRNA（需 Cas6 加工） |
| **靶标识别约束** | 5 nt 严格 TAM（`TTTAA` / `GTTAT`） | 较宽松 PAM（5'-GTN-3'） | 较宽松 PAM（5'-CC-3'） |
| **插入模式与产物** | **剪切-粘贴**（配 nAniI-TnsB，共整合体 <4%） | 原生为复制型（~40% 共整合体）；配 nAniI-TnsB 可转剪切-粘贴 | 天然含 TnsA，原生为剪切-粘贴（简单插入） |
| **插入窗口与方向** | TAM 下游 47–68 bp（主峰 60–61 bp），100% 单向 | PAM 下游 60–66 bp，单向 | PAM 下游 ~48–50 bp，双向（偏置单向） |
| **细菌染色体在靶率** | 58%（Efa1）– 83%（Eho） | 79%（WT ShCas12k） | >95% `[背景补充]` |
| **核心局限与优化方向** | 5 nt TAM 限制靶点密度；尚未在真核细胞验证；TniQ-TldR 间无直接协同界面 | 依赖 S15 阻碍真核移植；WT 脱靶高（界面突变体可大幅改善） | 蛋白组分过多、编码体积庞大，不利于单载体 AAV 递送 |

## 5. 审稿人视角深度评析与转化前景

> [!note] 优势与方法学亮点
> 1. **范式级概念突破**：这是全球首次证明无需依赖天然 CRISPR 效应蛋白或 CRISPR 阵列，仅凭祖先型 TnpB 家族中的天然失活分支（TldR）即可从头重构具备单向整合、剪切-粘贴与靶向免疫三大核心特征的 RNA 引导转座子（ROUTE），为超越天然 CAST 进化约束打开了全新设计空间。
> 2. **反直觉机制发现极具启发价值**：揭示了 TldR 在“转录阻遏（9–16 nt 足够）”与“大分子转座体招募（必须 20 nt 全长配对）”之间的功能阈值差异，以及 TniQ–TnsC 界面单点微调的能量门控机制，对整个 TnpB/CAST 领域具有普遍指导意义。
> 3. **严谨的阴性对照与边界探索**：作者坦诚披露了 dTnpB、dFanzor2 以及 N7TniQ / I 型 TniQ / Tn6022 TniQ 融合失败的完整数据（Fig S2–S3），明确划定了当前工程范式的适用边界。

> [!warning] 当前局限性与待解科学问题
> 1. **严格 5 nt TAM 限制靶向覆盖度**：`TTTAA` 与 `GTTAT` 在基因组中出现频率远低于 2–3 nt PAM，未来需借鉴 Dra2TnpB 与 Fanzor2 的定向进化/理性突变策略（参考文献 48、49）放宽 TAM 约束。
> 2. **尚未在真核/哺乳动物细胞中验证**：全文实验均基于大肠杆菌（mating-out / mating-in）。尽管解除 S15 依赖扫除了 V-K 系统进入真核细胞的一大障碍，但 TnsB/TnsC 的核定位、染色质可及性、核酶自切割在真核 Pol II/Pol III 启动子下的效率及真核最大载荷能力仍有待验证。
> 3. **蛋白-蛋白协同界面缺失**：因 ShTniQ 与 TldR 之间仅靠 25 aa 柔性连接肽维系、缺乏刚性变构界面，导致插入窗口略宽（47–68 bp）且无法直接复用 ShCAST 的 TniQ 界面减脱靶突变（Fig S9）。未来可通过从头蛋白界面设计（如 RFdiffusion / ProteinMPNN `[背景补充]`）在 TldR 与 TniQ 之间构建人工协同界面，进一步收窄插入窗口并压缩背景脱靶。

## 6. 高阶自测题（科研思维检验）

**问题 1**：在 ROUTE 系统中，为什么将 ShTniQ 融合至催化失活的 *D. radiodurans* dTnpB（D191A）或 *A. polyphaga* dFanzor2（E467A）均无法实现高于背景的在靶转座，而仅 TldR 亚家族获得成功？同时，为何在 ShCAST 中显著降脱靶的 ShTniQ 界面突变（如 N33A、H34A）在 ROUTE 系统中失效？

> [!success]- 点击查看深度解析
> 1. **效应子差异（TldR vs dTnpB / dFz2）**：尽管 AlphaFold3 预测显示三者共享高度保守的双叶核心结构（Fig S1），但在自然进化中，TnpB 与 Fanzor2 被塑造成高效切割 DNA 的核酸酶（偏向快速周转），而 TldR 长期作为 RNA 引导的**转录阻遏子**进化，天然演化出了极高的 DNA 结合亲和力、更长的靶标驻留时间（residence time）与更高的 RNP 复合物稳定性——这对于耗时较长的 TnsC 螺旋丝招募与转座体组装至关重要。此外，作者也指出尚未对 dTnpB/dFz2 进行系统性的 guide-walking 筛选，不能完全排除特定 gRNA 活性差异的影响。
> 2. **界面突变在 ROUTE 中失效的原因（Fig S9）**：在天然 ShCAST 中，Cas12k–sgRNA–S15 与 TniQ 之间存在直接且紧密的蛋白-蛋白接触界面，能够提供额外的协同结合能来“补偿”TniQ–TnsC 界面的轻微单点突变缺陷（从而仅抑制无 Cas12k 时的自发脱靶）。而在 ROUTE 系统中，AlphaFold3 模型显示 TldR 与 ShTniQ 之间仅靠柔性连接肽物理拴系、**缺乏直接的变构接触界面**，因此 TldR 无法提供补偿性结合能来选择性挽救削弱后的 TniQ–TnsC 界面。

**问题 2**：既往研究报道 Efa1TldR 仅需 9 nt 引导序列即可实现最大转录抑制，但本研究发现在 ROUTE 转座中 9 nt 引导序列的在靶率仅 19%，必须使用 20 nt 全长互补序列且远端错配（MM-4/MM-5）会显著损害转座。请从分子热力学与生物工程应用两个层面阐释这一发现的意义。

> [!success]- 点击查看深度解析
> 1. **分子热力学层面**：转录阻遏只需 RNP 短暂结合启动子形成空间位阻即可阻断 RNA 聚合酶起始，9–16 nt 的 R-loop 结合自由能已越过阻遏阈值；但 RNA 引导转座需要 RNP 在靶点长时间稳定驻留以诱导下游 TnsC 螺旋丝成核并等待 TnsB–供体 DNA 复合体对接。16 nt 之外至 20 nt 的远端碱基配对提供了关键的额外热力学稳定能与构象锁定，防止 R-loop 在转座体组装前过早解离。
> 2. **生物工程与治疗应用层面**：9 nt 识别序列在人类 3 Gb 基因组中理论上每 $4^9 \approx 2.6 \times 10^5$ bp 就会随机出现一次（全基因组上万个潜在脱靶位点 `[背景补充]`），根本无法用于临床基因治疗；本研究证实 TldR 在转座语境下天然偏好并依赖完整 20 nt 特异性配对（理论随机频次降至 $4^{20} \approx 1.1 \times 10^{12}$ bp 级别），不仅大幅压低了潜在脱靶风险，还提示配合 HH/HDV 核酶自切割定长策略，可普遍提升 TldR 作为通用极简 DNA 靶向平台（如碱基编辑、表观调控）的精准度。

**问题 3**：为什么在 ShCAST 中同时突变 TniQ 与 TnsC11 接触的两个环（例如 `W10F + N33L`）会导致转座活性完全丧失，而单点保守突变（如 `W10F`、`F12V`、`H34D`）却能在几乎清零脱靶的同时使在靶转座菌落数反超野生型？这一规律为何无法直接平移到 AcCAST 与 N7CAST？

> [!success]- 点击查看深度解析
> 1. **单点削弱反升在靶 vs 双环叠加失活**：ShCAST 中存在两类竞争通道——效应子非依赖性脱靶通道与 Cas12k 引导的在靶通道。野生型 TniQ–TnsC11 界面（~900 Å²）结合过强，导致大量有限的 TnsB/TnsC/供体资源被脱靶通道消耗。单点保守突变恰到好处地将界面结合能拉低至“自发组装阈值以下、但仍处于 Cas12k 协同补偿阈值以上”的**黄金窗口**，既切断了脱靶分流，又将转座通量集中释放到在靶位点，因此出现“脱靶清零、在靶反升”；而双环叠加突变破坏了过多的关键氢键/疏水锚点，能量缺口超出了 Cas12k 复合物的补偿极限，导致整个转座体无法组装。
> 2. **跨同源系统不可直接平移的原因**：AcCAST 与 N7CAST 在原生状态下已经处于低脱靶、高在靶的平衡点（暗示其天然 TniQ–TnsC 界面本就相对较弱，进化上承受更强的精准靶向选择压），再施加削弱突变只会将其推入“失活区”；同时，AcTniQ/N7TniQ 与 ShTniQ 存在序列分歧，基于序列比对推导的“同源残基”在三维结构上未必承担完全等价的力学锚定角色。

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
