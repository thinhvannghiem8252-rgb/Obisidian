---
title: AcrIIA7 hijacks tracrRNA to block CRISPR-Cas system
tags:
- Literature/GeneEditing
- prokaryotic-immunity/anti-crispr
- crispr-cas/type-ii-a
- rna-biology/tracr-rna
- structural-biology/x-ray-crystallography
- genome-engineering/off-switch
authors:
- So Yeon Lee
- Hyun Ho Park
journal: Nature Communications
year: 2026
published: '2026-03-14'
doi: 10.1038/s41467-026-70749-w
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: leeAcrIIA7HijacksTracrRNA2026
zotero-key: Q9WPAS7F
zotero_uri: zotero://select/library/items/Q9WPAS7F
---

# AcrIIA7 hijacks tracrRNA to block CRISPR-Cas system

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Q9WPAS7F)
> - **PDF 附件**：[Lee和Park - 2026 - AcrIIA7 hijacks tracrRNA to block CRISPR-Cas system.pdf](file:///C:/Users/yang/Zotero/storage/BARINL5G/Lee%E5%92%8CPark%20-%202026%20-%20AcrIIA7%20hijacks%20tracrRNA%20to%20block%20CRISPR-Cas%20system.pdf)
> - **Citekey**：`@leeAcrIIA7HijacksTracrRNA2026`

---

> [!abstract] 文献元数据与核心发现速览
> - **原文标题**：*AcrIIA7 hijacks tracrRNA to block CRISPR-Cas system*
> - **作者与通讯**：So Yeon Lee, Hyun Ho Park\*（韩国中央大学药学院，通讯邮箱 `xrayleox@cau.ac.kr`）
> - **期刊与状态**：*Nature Communications*（Article in Press；投稿 2025-07-10，接收 2026-03-03）
> - **DOI**：`10.1038/s41467-026-70749-w`
> - **结构与序列登录号**：PDB `9KZR`（2.16 Å，X 射线晶体学）；EMDB：原文未报告；测序登录号：原文未报告；蛋白参考序列登录号：`WP_038611802`（*Phocaeicola dorei* AcrIIA7）；质粒来源：Addgene `#62731`（SpyCas9）、`#71474`（NmeCas9）、`#121540`（HpaCas9）、`#121541`（SmuCas9）
> - **核心突破**：首次阐明一种完全不直接结合 Cas9 蛋白的全新 [[抗 CRISPR 蛋白|anti-CRISPR (Acr)]] 抑制范式——**tracrRNA 劫持（tracrRNA hijacking）**。AcrIIA7 以同源四聚体形式利用核心域围成的正电深沟，以结构依赖方式专一性识别 [[II-A 型 CRISPR-Cas9 系统|Type II-A CRISPR-Cas9]] 中 [[反式激活 CRISPR RNA|tracrRNA]] 的最小茎环基序（SL1 + SL2），在 [[核糖核蛋白复合物|ribonucleoprotein (RNP)]] 组装之前双阶段截断 crRNA:tracrRNA 退火与 gRNA 向 Cas9 的装载，并化解了此前 *Nature*（Li et al., 2024）关于其同源物 HgmTad2 是否具备抗 Cas9 活性的学术争议。

## 一、研究背景与科学范式跃迁

在原核生物与噬菌体的长期协同进化军备竞赛中，CRISPR-Cas 系统通过可编程的 RNA 引导核酸酶识别并裂解入侵的噬菌体或质粒 DNA，而噬菌体及可移动遗传元件（MGE）则编码了超过 100 个家族的 Acr 蛋白以瓦解宿主免疫。在靶向 [[化脓性链球菌 Cas9|Streptococcus pyogenes Cas9 (SpyCas9)]] 的 32 个 AcrIIA 家族中，已阐明机制的成员几乎全部采用**直接蛋白-蛋白结合策略**：例如 AcrIIA4 模拟 [[原间隔序列邻近基序|PAM]] 双链 DNA 占据 WED-PI 域，AcrIIA28 结合 REC3 域阻断靶 DNA 装载，AcrIIA17 结合桥螺旋（BH）域，AcrIIC1/C3 锁定 HNH 核酸酶域 `[背景补充]`。

AcrIIA7 虽早在宏基因组功能筛选中被鉴定为跨七大细菌门广谱分布的 SpyCas9 抑制蛋白（Uribe et al., 2019），但其作用机制一直悬而未决。更富戏剧性的是，2024 年一项 *Nature* 研究（Li et al., 2024）报道肠道宏基因组来源的 AcrIIA7 同源物 **HgmTad2** 实为结合环状核苷酸信使的抗 [[环状寡核苷酸抗噬菌体信号系统|CBASS]] 与抗 [[索里斯防御系统|Thoeris]]“分子海绵”，且该研究未能复现其对 SpyCas9 的抑制活性，从而动摇了 AcrIIA7 作为真正 Acr 蛋白的地位。Lee 与 Park 在本研究中通过高分辨率晶体学与系统的反应时序生化拆解，揭示 AcrIIA7 并非蛋白结合型抑制剂，而是首位被结构与机制证实的**RNA 支架劫持型 Acr 蛋白**。

> [!tip] 机制直觉类比：拆掉弹匣与枪管的接口，而非锁住扳机
> 经典 AcrIIA 蛋白（如 AcrIIA4）相当于在枪械组装完毕后，直接向枪管或扳机中塞入金属插销（直接结合 Cas9 蛋白域）使其无法击发；而 AcrIIA7 完全不触碰枪身（零结合 Cas9），它是一台专门吸走弹链固定架（tracrRNA）的强力磁吸夹具——在子弹（crRNA）尚未装填进弹链、或弹链尚未压入枪膛（RNP 组装）之前，将其整体扣留。一旦枪械已经完成上膛（Cas9-gRNA RNP 组装完成），这台外部夹具便再也无法拆解已锁合的武器。

![c4p06_lee2026_acr_mech1](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech1.webp)

> [!tip] 原理插图导读（图 1：范式跃迁与双阶段前 RNP 阻断模型）
> 左侧对比经典 AcrIIA 蛋白直接结合 SpyCas9 四大功能域（REC3、HNH/RuvC、WED-PI、BH）的传统策略；右侧呈现 AcrIIA7 零结合 Cas9、专一性靶向 tracrRNA 茎环的双闸口截断机制：**闸口 1** 劫持游离 tracrRNA 阻断 pre-crRNA 成熟与 gRNA 退火（全长与无头变体均有效）；**闸口 2** 结合游离成熟 gRNA 阻断其装载至 apo-Cas9（主要由无头变体执行）；同时明确标出已组装的活性 Cas9-gRNA RNP 对 AcrIIA7 完全免疫的动力学分水岭。

## 二、核心机制与工程参数速查表

下表严格依据原文正文、Methods 及 Figure 1–9 原始数据提取，凡原文未测定的物理化学常数或体内指标均如实标注“原文未报告”。

| 参数类别 | 关键指标 / 维度 | 实测数值或实验结论 | 原文出处 |
| :--- | :--- | :--- | :--- |
| **蛋白基本参数** | 全长 pdAcrIIA7 尺寸与标签 | 150 aa（M1–E150），源自 *Phocaeicola dorei*（`WP_038611802`）；带 C 端 6×His 理论分子量 17.81–17.82 kDa | Results, Methods, Fig. 3G |
| **蛋白基本参数** | 截短体 ΔN48AcrIIA7 / 天然无头体 meAcrIIA7 | 缺失 N 端 48 aa 头结构域（约 102 aa）；单体理论分子量分别为 12.76 kDa / 12.70 kDa（二者序列除 2 残基外高度一致） | Fig. 3B, 3G |
| **三维晶体结构** | 晶体学参数（PDB `9KZR`） | 分辨率 2.16 Å；[[硒代甲硫氨酸单波长反常散射定相|Se-SAD phasing]] 定相；空间群 $P2_12_12_1$；$R_{\text{work}} = 20.12\%$，$R_{\text{free}} = 25.14\%$；ASU 含 4 分子（Mol A–D） | Results, Data Availability |
| **结构域划分** | 三结构域拓扑（7α + 7β） | **Head 域**（1–48 aa，α1–α2，负电，柔性）；**Core 域**（β1–β2, β5–β7, α3–α4, α7，正电，刚性，$B$-factor 均值 48.12 $\text{\AA}^2$）；**Extended 域**（α5–α6, β3–β4，负电，高柔性，$B$-factor 均值 68.98 $\text{\AA}^2$） | Fig. 1C–I |
| **结构新颖性** | DALI 同源折迭检索 | 最高匹配为硫酸盐转运体（PDB `5DA0`），Z-score 仅 6.0，RMSD 2.9 Å，序列一致性 5%；与 HgmTad2 核心骨架 RMSD = 0.7 Å | Fig. 1J, Sup Fig. 13 |
| **寡聚态测定** | [[多角度光散射联用分子排阻色谱|SEC-MALS]] 绝对分子量 | pdAcrIIA7：74.86 kDa（±1.1%–1.12%）；ΔN48AcrIIA7：52.46 kDa（±5.6%）；meAcrIIA7：52.79 kDa（±6.2%）→ **三者均为稳定同源四聚体** | Fig. 2A, 3F–G |
| **四聚体界面** | PDBePISA 核心二聚体界面 | **Mol B(A)/D(C)**（CSS = 1.000，主稳定界面）：1470.8 $\text{\AA}^2$，42/41 残基，$\Delta G = -16.6\text{ kcal/mol}$，14 条氢键，6 条盐桥；**Mol B(A)/C(D)**（CSS = 0.100）：1565.6 $\text{\AA}^2$，$\Delta G = -23.9\text{ kcal/mol}$，6 条氢键 | Fig. 2B, D–F |
| **Cas9 结合验证** | 与 Cas9 全长及结构域互作 | SEC（SpyCas9, NmeCas9, HpaCas9, SmuCas9）、细胞共表达 Pull-down（SpyCas9）及单独域 SEC（REC1-2, REC3, HNH, WED；PI 不可溶）**全部阴性（零直接结合）** | Fig. 4, Sup Fig. 1–5 |
| **核酸结合界面** | 正电深沟与关键碱性残基 | 四聚体 Core 域围成表面电势达 ±7.7 $kT/e$ 的深沟；关键保守残基为 **K58, K66, K71**（核心致命）与 **K93, R101**（辅助稳定） | Fig. 5A, 7A–G |
| **RNA 识别密码** | 最小识别基序与底物特异性 | 严格**结构依赖性**（非序列、非核糖骨架依赖）：最小基序为 Type II-A tracrRNA 的 **SL1 + SL2**（SL3 增强亲和力）；结合 Spy/Sau tracrRNA 与仿 II-A 茎环 **SssDNA**；不结合 crRNA、ssDNA、dsDNA 及 Type II-C Hpa tracrRNA | Fig. 5B–G, 6A–D, Sup Fig. 7, 12 |
| **亲和力常数** | 平衡解离常数 $K_d$ / 半数抑制浓度 $\text{IC}_{50}$ | **原文未报告**（全文采用半定量 EMSA、Native-PAGE 与体外切割凝胶梯度评估） | 全文核查 |
| **组装抑制动力学** | 体外 gRNA 退火阻断（300 nM crRNA + 300 nM tracrRNA） | 全长 pdAcrIIA7 需 **20 μM** 完全阻断；无头 meAcrIIA7 仅需 **2 μM** 完全阻断（**效能高 10 倍**）；均不解离已退火的 crRNA:tracrRNA 双链 | Fig. 8A–D, Sup Fig. 9 |
| **切割抑制动力学** | 体外 SpyCas9 1100 bp dsDNA 切割抑制 | pdAcrIIA7（10 μM）对预合成 sgRNA 体系无抑制；ΔN48（2, 5, 10 μM）与 meAcrIIA7 在 **sgRNA/tracrRNA 先与 Acr 孵育**时呈剂量依赖性强效抑制；**RNP 组装后加入完全失效** | Fig. 3A, H–J, Sup Fig. 10 |
| **双功能验证** | 环状核苷酸结合（Native-PAGE） | pdAcrIIA7 与 meAcrIIA7（20 μM）均在 5–50 μM 梯度下结合 cGG（c-di-2'-dGMP）与 1''-2'-gcADPR（2'-cADPR） | Methods, Sup Fig. 14 |
| **体内噬菌体模型** | 噬菌体抗免疫逃逸效率（EOP） | **原文未报告**（本研究聚焦高分辨晶体结构解析与体外重构生化机制，未开展细菌体内噬菌体蚀斑 EOP 实验） | 全文核查 |

## 三、深度机制拆解与逐图精析

### 3.1 全新三结构域折迭与柔性头结构域的晶体学解析（Fig. 1）

> [!tip] 机制直觉类比：刚性底座配双轴云台
> pdAcrIIA7 单体如同一台精密的光学云台装置：中间的 **Core 域** 是低热振动（$B$-factor 48.12 $\text{\AA}^2$）的刚性金属底座，表面布满正电荷以锚定核酸；顶端的 **Head 域**（α1–α2）则像一根可随角度摆动的长臂，在不同结晶环境下呈现明显倾角差异，甚至导致 AlphaFold2 在单链预测时出现严重角度漂移而无法用于分子置换定相。

作者将全长 pdAcrIIA7（1–150 aa，C 端 6×His）在大肠杆菌 BL21(DE3) 中过表达，经 Ni-NTA 与 Superdex 200 Increase 10/300 GL 分子排阻色谱纯化后，主峰洗脱于约 14 mL（介于 44 kDa 与 158 kDa 蛋白标准品之间），SDS-PAGE 显示单一高纯度条带（~18 kDa）。利用 AlphaFold2 预测模型进行分子置换（MR）定相失败后，作者采用硒代甲硫氨酸（SelenoMet）标记蛋白通过 **Se-SAD** 在韩国浦项加速器实验室（PAL BL-5C 线站）成功解析了 2.16 Å 分辨率晶体结构（PDB `9KZR`）。

![c4p06_lee2026_acr_fig1](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig1.png)

**Figure 1 逐 Panel 深度拆解**：
- **Panel A（SEC 与 SDS-PAGE）**：pdAcrIIA7 主洗脱峰位于 14 mL 左右，远超 17.82 kDa 单体对应的洗脱体积，首次提示其在溶液中处于高阶寡聚态。
- **Panel B（不对称单元 ASU）**：晶体属正交晶系 $P2_12_12_1$，每个 ASU 包含 4 个分子（Mol A–D）。Mol B 与 Mol C 电子密度完整覆盖 M1–E150；而 Mol A 与 Mol D 因 N 端柔性分别缺失前 22 aa 与 28 aa 的可见密度。
- **Panel C–D（单体彩虹图与二级结构拓扑）**：pdAcrIIA7 由 7 个 α-螺旋（α1–α7）与 7 个 β-折叠（β1–β7）构成三大结构域：**Head 域**（N 端 α1–α2 两根长螺旋）、**Core 域**（β1, β2, β5–β7 五股 β-片层夹持 α3, α4, α7 三螺旋）以及**Extended 域**（由核心向外伸出的 β3–β4 与 α5–α6）。
- **Panel E–G（ASU 四亚基叠加与局部构象差异）**：四亚基全长叠加 RMSD 达 1.8 Å（B vs A）、2.6 Å（B vs C）与 2.2 Å（B vs D）；**一旦去除 Head 域，骨架 RMSD 立刻骤降至 0.6–0.8 Å**，定量证实结构异质性主要源于 Head 域 α1–α2 的倾角摆动（Panel F）。此外，Core 域的 α7 在 Mol A/B 中维持规整 α-螺旋，而在 Mol C/D 中松弛为无规卷曲 Loop（Panel G）。
- **Panel H–I（静电势与 $B$-factor 分布）**：表面静电势（$-6.9$ 至 $+6.9\text{ }kT/e$）呈极端极化分布——**负电荷集中于 Head 域与 Extended 域，正电荷高度富集于 Core 域**（Panel H）。Putty 模型显示 Core 域与 Head 域局部结晶堆积较刚性（平均 $B$-factor 48.12 $\text{\AA}^2$），而向外翼展的 Extended 域高度动态（平均 $B$-factor 68.98 $\text{\AA}^2$）（Panel I）。
- **Panel J（DALI 结构比对）**：与 PDB 库中全部已知蛋白比对，仅检出硫酸盐转运体（`5DA0`, Z = 6.0, RMSD 2.9 Å, 5% id）、亨廷顿蛋白（`4FEB`, Z = 5.7, 10% id）、PlsY 酰基转移酶（`5XJ5`, Z = 5.4, 2% id）与 ABC 转运体（`7AHH`, Z = 4.6, 9% id），证明 AcrIIA7 属于**前所未有的全新蛋白折迭**。
- **Panel K（实验结构 vs AlphaFold2 模型）**：晶体结构（洋红）与 AlphaFold2 预测模型（黄色）在 Core 域吻合较好，但在 Head 域 α1–α2 存在明显扭曲与错位，直接解释了前期 MR 定相失败的原因。

### 3.2 溶液同源四聚体装配与 PISA 界面力学（Fig. 2）

![c4p06_lee2026_acr_fig2](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig2.webp)

**Figure 2 逐 Panel 深度拆解**：
- **Panel A（SEC-MALS 绝对分子量）**：由于非球形蛋白在 SEC 中的流体力学半径容易产生偏差，作者利用 SEC-MALS 测得 pdAcrIIA7 绝对分子量为 **74.86 kDa（拟合误差 1.12%）**，对照单体理论值 17.81–17.82 kDa，确证其在溶液中以**稳固同源四聚体**（化学计量比 4.20）存在。
- **Panel B–C（四聚体四视角与 PISA 热力学界面表）**：四聚体呈“双翼对称蝶形”，由两组核心二聚体组装而成。PDBePISA 分析将晶体中的亚基接触划分为三类界面：
  1. **Mol B(A)/D(C)（主生物稳定界面，CSS = 1.000）**：埋藏面积 1470.8 $\text{\AA}^2$（占表面积 14.2%，涉及 42/41 残基），$\Delta G = -16.6\text{ kcal/mol}$，由 Core 域与 Extended 域共同贡献高达 **14 条氢键与 6 条盐桥**。
  2. **Mol B(A)/C(D)（次级疏水协同界面，CSS = 0.100）**：埋藏面积最大（1565.6 $\text{\AA}^2$，15.5%，46/48 残基），疏水自由能高达 $\Delta G = -23.9\text{ kcal/mol}$（Hydrophobic $P = 0.186$），含 6 条氢键（5 条位于 Core 域，1 条位于 Head 域），无盐桥。
  3. **Mol B(D)/A(C)（晶体堆积弱接触，CSS = 0.000）**：仅 271.1 $\text{\AA}^2$（3.2%），$\Delta G = -4.3\text{ kcal/mol}$，仅靠 2 条氢键微弱接触。
- **Panel D–F（原子级氢键与盐桥放大视图）**：
  - **AB 界面（Panel D）**：仅通过连接 β5 与 α7 的环区在 G133 与 Q138 之间形成双向氢键（3.4–3.5 Å）。
  - **BC 界面（Panel E）**：由 Head 域的 Y11–E46（3.4 Å）及 Core 域的 K58–N144（3.4 Å）、L121/W134–Q138（2.8–2.9 Å）氢键网络维系。
  - **BD 主界面（Panel F）**：形成致密的极性锁合网络，包括 **R101–E150（3.1 Å）**、**K93–D81/S94（3.3 Å）**、**R78–D81（2.9–3.0 Å）**、**K116–T118/V130（3.0–3.7 Å）** 以及 **S98–G60（2.7 Å）** 等氢键与盐桥，构成四聚体不可动摇的力学骨架。

![c4p06_lee2026_acr_mech2](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech2.webp)

> [!tip] 原理插图导读（图 2：三结构域折迭、同源四聚体与 PISA 界面力学）
> 左侧系统汇总 pdAcrIIA7 150 aa 一级序列的线性结构域排布（Head–Core–Extended–Core）及三大结构域的二级结构、电荷极化、$B$-factor 刚柔分化与 DALI 检索指标；右侧将晶体 ASU 四亚基的 CSS 界面强弱拓扑、SEC-MALS 74.86 kDa 实测曲线与 PDBePISA 完整热力学参数表有机整合，直观揭示“双强二聚体（B/D + A/C）通过 B/C 疏水界面拼合为同源四聚体”的装配法则。

### 3.3 N 端头结构域的“空间门控效应”与前 RNP 抑制窗口（Fig. 3）

> [!tip] 机制直觉类比：带限位盖的卡槽
> 全长 pdAcrIIA7 的 N 端 48 aa Head 域（强负电、双长螺旋）如同安装在正电结合深沟上方的一块“限位挡板”：短小的游离 tracrRNA 仍可侧身钻入深沟，但带有长臂双链的成熟 sgRNA/gRNA 在接近深沟时会与这块挡板发生空间碰撞与负电排斥；一旦通过人工截短（ΔN48）或自然进化（meAcrIIA7）卸掉这块挡板，深沟彻底敞开，长短 RNA 均可被高速钳位。

在体外 SpyCas9 切割 1100 bp 含 5'-NGG-3' PAM 靶 dsDNA 的实验中，作者意外发现高达 **10 μM** 的全长 pdAcrIIA7 在任何加样顺序下均无法抑制 SpyCas9 切割（Fig. 3A）。通过与文献报道的活性肠道宏基因组变体 **meAcrIIA7** 进行序列比对，作者发现了决定性的结构差异：pdAcrIIA7 在 N 端多出整整 **48 个氨基酸残基**（恰好对应整个 Head 域），而核心与延伸域仅存在 2 个残基差异（Fig. 3B–D）。

![c4p06_lee2026_acr_fig3](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig3.png)

**Figure 3 逐 Panel 深度拆解**：
- **Panel A（全长 pdAcrIIA7 体外切割测试）**：无论按 `Cas9→sgRNA→Acr→DNA`、`Cas9→Acr→sgRNA→DNA` 还是 `sgRNA→Acr→Cas9→DNA` 顺序加入 10 μM pdAcrIIA7，1100 bp 底物均被完全切为两条产物带，表明全长体在预合成 sgRNA 体系中无抑制活性。
- **Panel B–E（序列比对、结构域设计与无头四聚体模型）**：敲除 N 端 1–48 aa 构建工程截短体 **ΔN48AcrIIA7**，基于晶体结构同源建模显示去头后四聚体的 Core 与 Extended 域完整保留。
- **Panel F–G（三变体 SEC-MALS 对比）**：ΔN48AcrIIA7（洗脱峰 ~15.6 mL，实测 **52.46 ± 5.6% kDa**，理论单体 12.76 kDa）与 meAcrIIA7（洗脱峰 ~15.8 mL，实测 **52.79 ± 6.2% kDa**，理论单体 12.70 kDa）均为**稳定四聚体**，证实 Head 域对四聚体组装并非必需。
- **Panel H–I（meAcrIIA7 与 ΔN48AcrIIA7 的顺序依赖性抑制）**：二者均恢复强效抗 SpyCas9 活性，但呈现出鲜明的**加样顺序依赖性**——当 Acr 在 Cas9 与 sgRNA 形成 RNP 之前与 sgRNA 预孵育（顺序 `sgRNA(1) + Acr(2) → Cas9(3) → DNA(4)` 或 `Cas9(1) + Acr(2) → sgRNA(3) → DNA(4)`）时，出现明显的未切割完整 dsDNA 条带；而在 `Cas9(1) + sgRNA(2) → Acr(3) → DNA(4)`（RNP 已预组装）条件下，抑制效应大幅削弱或消失。
- **Panel J（ΔN48 浓度梯度与时序对照）**：在 2、5、10 μM 递增梯度下，仅 `sgRNA > Acr > Cas9 > DNA` 组呈现清晰的剂量依赖性未切割 DNA 恢复；而 `sgRNA > Cas9 > Acr > DNA` 组即使在 10 μM 下仍完全切割，铁证 AcrIIA7 作用于 **RNP 组装之前**。

![c4p06_lee2026_acr_mech3](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech3.webp)

> [!tip] 原理插图导读（图 3：头结构域空间门控效应与 10 倍效能跃迁）
> 顶部三联卡并列对比全长 pdAcrIIA7、人工去头体 ΔN48 与天然无头体 meAcrIIA7 的分子量、寡聚态与抑制谱；左下用几何模型阐释 N 端负电头结构域如何阻挡长链 sgRNA 却允许短链 tracrRNA 钻入（导致双带构象异质性）；右下结合 Fig. 8 与 Fig. 3J 定量对比 20 μM vs 2 μM 的 10 倍 gRNA 组装阻断效能差距及四种加样顺序的生化结果。

### 3.4 零直接结合 Cas9 与 tracrRNA 专一性劫持确证（Fig. 4 & Fig. 5）

为排除 AcrIIA7 通过直接结合 Cas9 发挥作用的可能性，作者展开了堪称“地毯式”的阴性排除实验（Fig. 4 与 Sup Fig. 1–5）：
1. **跨物种全长 Cas9 SEC 共迁移**：pdAcrIIA7、ΔN48AcrIIA7 与 meAcrIIA7 分别与 SpyCas9（Type II-A）、NmeCas9、HpaCas9、SmuCas9（Type II-C）共孵育后上样 SEC，洗脱峰位置与 SDS-PAGE 泳道均**未检出任何共迁移复合物**（Fig. 4A–C, Sup Fig. 1–3）。
2. **细胞内共表达 Ni-NTA Pull-down**：为捕捉 SEC 难以检出的弱或瞬时互作，在大肠杆菌中共表达 His-SpyCas9 与无标签 pdAcrIIA7 / ΔN48AcrIIA7，洗脱组分仍**未检出任何 AcrIIA7 共沉淀**（Sup Fig. 4）。
3. **SpyCas9 拆分结构域 SEC**：单独纯化 SpyCas9 的 REC1-2、REC3、HNH 与 WED 域（PI 域不溶），与全长及 ΔN48AcrIIA7 共孵育，**全部无共迁移**（Sup Fig. 5）。

![c4p06_lee2026_acr_fig4](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig4.png)

**Figure 4 逐 Panel 深度拆解**：Panel A（pdAcrIIA7）、Panel B（ΔN48AcrIIA7）与 Panel C（meAcrIIA7）的 SEC 色谱曲线（黑线：单独 Acr；蓝线：单独 SpyCas9；红线：混合体系）及下方对应馏分 SDS-PAGE 清楚表明，SpyCas9（~160 kDa，前段馏分）与各类 AcrIIA7（13–18 kDa，后段主峰）完全独立洗脱，彻底否定了蛋白-蛋白直接结合假说。

转折点来自**四聚体表面静电势图**（Fig. 5A）：当四个亚基组装完毕后，Core 域在四聚体中央围出一条深邃且高度富集正电荷的沟槽（$-7.7$ 至 $+7.7\text{ }kT/e$），强烈提示其天然配体为带负电的核酸！

![c4p06_lee2026_acr_fig5](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig5.png)

**Figure 5 逐 Panel 深度拆解**：
- **Panel A（四聚体静电势）**：旋转 90° 视角清晰可见贯穿四聚体核心区域的深蓝色正电沟槽。
- **Panel B（sgRNA EMSA，2.5 / 5 / 10 μM）**：缓冲液对照（B）自身会引起一条较低位置的非特异性 RNA 构象微移带，而 **ΔN48 与 meAcrIIA7 在 2.5–10 μM 下均诱导出显著更高位置的特异性 RNA/AcrIIA7 超级迁移带**（红箭头）；相反，全长 pdAcrIIA7 完全无超级迁移带，与 Fig. 3 的切割抑制结果严丝合缝。同时，N 端 His 标签构建体呈现完全相同的结合行为（Sup Fig. 6），排除了 C 端标签干扰。
- **Panel C–D（ssDNA 与 dsDNA EMSA）**：三种 AcrIIA7 变体对常规单链与双链 DNA 均**完全无结合**。
- **Panel E–G（拆分 crRNA+repeat 与 tracrRNA 的 EMSA）**：将靶向 mIRGM3 的 SpyCas9 sgRNA 拆分为 `(1) crRNA+repeat` 与 `(2) tracrRNA`（含 Stem loop 1–3）。三种变体均**完全不结合 crRNA**（Panel F），却**全部结合游离 tracrRNA**（Panel G）！极具启发性的是：**全长 pdAcrIIA7 虽不结合长链 sgRNA，却能明确结合较短的游离 tracrRNA，并产生两条不同迁移率的复合条带**——作者认为这源于柔性 Head 域导致的多种构象异质态。

### 3.5 核酸识别的“结构依赖性密码”与 SL1+SL2 最小基序（Fig. 6）

> [!tip] 机制直觉类比：钥匙齿形识别而非材质鉴定
> 细菌细胞内充斥着海量 rRNA、tRNA 和 mRNA，AcrIIA7 如何在不“迷路”的前提下精准抓住 tracrRNA？答案在于它是一把**纯几何拓扑锁**：它既不检测钥匙是铜做的还是铁做的（RNA 核糖骨架 vs DNA 脱氧核糖骨架均可开锁），也不读钥匙上的编号（一级序列无关），它只认准 Type II-A tracrRNA 独有的“双联凸齿”三维形状（SL1 + SL2 茎环）。

![c4p06_lee2026_acr_fig6](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig6.png)

**Figure 6 逐 Panel 深度拆解**：
- **Panel A（Type II-C HpaCas9 tracrRNA 对照）**：HpaCas9 属于 Type II-C 系统，其 tracrRNA 具有截然不同的长倾斜茎环构象。EMSA（2.5–10 μM）显示 pdAcrIIA7、ΔN48 与 meAcrIIA7 **均完全不结合 Type II-C tracrRNA**，从分子层面阐明了 AcrIIA7 专一性抑制 Type II-A 系统的根源。此外，作者将 Type II-A tracrRNA 的茎环拓扑移植到单链 DNA 上构建**结构化单链 DNA（SssDNA，Sup Fig. 7）**，结果 ΔN48 与 meAcrIIA7 均可明确结合 SssDNA，一举证明其识别机制是**纯粹的三维结构依赖性（structure-dependent）**，而非 RNA 化学本质或碱基序列依赖性。
- **Panel B–D（渐进式茎环截短实验 SL123 → SL12 → SL1 → SL0）**：在 10 μM meAcrIIA7（Panel C）与 10 μM ΔN48AcrIIA7（Panel D）条件下：
  - **SL123**（完整三茎环支架）：结合最强，出现清晰超级迁移带；
  - **SL12**（敲除 SL3）：亲和力明显下降，但仍保留可检出的特异性超级迁移带；
  - **SL1**（同时敲除 SL2 与 SL3）：结合几乎完全消失；
  - **SL0**（敲除全部茎环，仅保留 repeat:anti-repeat 双链区）：完全零结合。
  由此精准锁定：**SL1 + SL2 是 AcrIIA7 识别的最小必要结构基序**，SL3 则作为亲和力增强元件起辅助稳定作用；同时证实 AcrIIA7 的结合区位于 tracrRNA 茎环区，与 crRNA:tracrRNA 互补配对区不重叠。

![c4p06_lee2026_acr_mech4](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech4.webp)

> [!tip] 原理插图导读（图 4：结构依赖性核酸识别密码与 SL1+SL2 最小基序）
> 左侧对比四大类核酸底物（Type II-A tracrRNA、仿 II-A 茎环 SssDNA、Type II-C Hpa tracrRNA、线性 crRNA/ssDNA/dsDNA）的二级拓扑与三变体结合矩阵，突出 SssDNA 阳性结果对“纯结构识别”的决定性证伪价值；右侧以梯度进度条定量可视化 SL123 → SL12 → SL1 → SL0 的结合断崖，锁定 SL1+SL2 最小基序。

### 3.6 正电深沟静电钳位界面与五位点结构导向突变验证（Fig. 7）

为在残基尺度绘制 tracrRNA 结合界面，作者联合 **ConSurf** 进化保守性分析与 **AlphaFold3** 复合物结构预测，在四聚体 Core 域正电深沟内筛选出五个高度保守的碱性残基：**K58、K66、K71、K93、R101**，并在 ΔN48AcrIIA7 背景下引入电荷反转（K58D）或大侧链空间位阻（K66W, K71W, K93W, R101W）点突变。

![c4p06_lee2026_acr_fig7](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig7.webp)

**Figure 7 逐 Panel 深度拆解**：
- **Panel A–C（ConSurf 保守性映射）**：高度保守残基（深紫红色）主要富集在 Core 域（含 K58, R65, K66, W68, N69, K71, Q138, E150 等），Head 域亦有少数保守位点（E6, K7, E10）。
- **Panel D（深沟表面残基定位）**：四聚体表面视图标出由 Core 域围成的黑色虚线深沟（Deep groove），K58、R65、K66、N69、K71 等直接暴露于沟槽内壁。
- **Panel E（AlphaFold3 四聚体-tracrRNA 复合物模型）**：预测模型直观显示 tracrRNA 嵌入四聚体核心深沟，与来自 **多个亚基**（Mol A、B、C）的 K58(B/C)、K66(A/B/C)、K71(A/C)、K93(A) 及 R101(A) 形成跨亚基多价静电钳位，揭示了四聚体组装对形成完整 RNA 结合沟槽的结构必然性。
- **Panel F（突变体 sgRNA EMSA）**：
  - **K58D、K66W、K71W**：超级迁移带**完全消失**，RNA 结合能力彻底丧失；
  - **K93W、R101W**：仍可见上移带，但迁移位置较野生型明显下移且条带弥散，提示结合亲和力减弱或复合物构象改变。
- **Panel G（突变体体外 SpyCas9 DNA 切割抑制）**：结果与 EMSA 高度一致——**K58D 与 K71W** 的 Cas9 抑制活性显著丧失（靶 DNA 被大量切割）；**K93W 与 R101W** 抑制活性呈部分减弱；而 **K66W** 在 37°C 切割反应条件下表现出严重蛋白热不稳定性，导致该泳道靶 DNA 无法检出。整套突变数据形成了“深沟正电残基 → tracrRNA 结合 → Cas9 切割抑制”的严密因果闭环。

![c4p06_lee2026_acr_mech5](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech5.webp)

> [!tip] 原理插图导读（图 5：正电深沟跨亚基静电钳位与五位点突变表型阶梯）
> 左侧还原 AlphaFold3 模型中亚基 A/B/C/D 核心域共同围成 ±7.7 $kT/e$ 深沟、跨亚基钳位 tracrRNA 负电磷酸骨架的几何协同；右侧以结构化对照表与双轨保留率柱状图对比五种突变体在 sgRNA 结合与 SpyCas9 抑制中的严格正相关性，并指出 K58 与 R101 兼顾四聚体界面的双关结构角色。

### 3.7 体外 gRNA 组装阻断动力学与双阶段模型验证（Fig. 8 & Fig. 9）

为直接证明 AcrIIA7 能从源头截断 crRNA 与 tracrRNA 的退火组装，作者合成了 `crRNA_repeat`（300 nM）与 `anti-repeat_tracrRNA`（300 nM），在 37°C 退火 2 小时后通过 10% 天然聚丙烯酰胺凝胶（Native PAGE）监测成熟 gRNA 复合物条带（Fig. 8）。

![c4p06_lee2026_acr_fig8](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig8.png)

**Figure 8 逐 Panel 深度拆解**：
- **Panel A–B（浓度依赖性退火阻断——10 倍效能差距）**：随蛋白浓度升高，成熟 gRNA 条带单调减弱直至完全消失。全长 **pdAcrIIA7** 在 0.5–20 μM 梯度中需 **20 μM** 方可完全阻断 gRNA 形成；而无头 **meAcrIIA7** 在 0.05–2 μM 梯度中仅需 **2 μM** 即可实现完全阻断（**效能高出 10 倍**），且在凝胶顶部同步出现清晰的 `AcrIIA7 + tracrRNA` 超级迁移带。
- **Panel C–D（加样顺序实验与“不解离双链”机制辨析）**：
  - 对于 **pdAcrIIA7（20 μM，Panel C）**：先将 crRNA 与 tracrRNA 预退火再加 Acr（顺序 `1,1 → 2`）时，gRNA 条带完好无损；唯有 Acr 先与任一 RNA 孵育或三者同时共孵育时，gRNA 组装才被显著抑制。
  - 对于 **meAcrIIA7（2 μM，Panel D）**：无论何种加样顺序，原有游离 gRNA 条带均消失并转化为顶部超级迁移带。作者在 Discussion 中做出了极为审慎且精准的机制区分：**meAcrIIA7 并非“撕开/解离”已退火的 crRNA:tracrRNA 双链**（因结合位点在 SL1+SL2 而非配对区），而是直接结合到已成型 gRNA 的 tracrRNA 茎环上，将其“锁死”在 `AcrIIA7–gRNA` 复合物中，使其无法装载至 Cas9。
- **独立双 RNA 体系 Cas9 切割验证（Sup Fig. 10）**：尽管无蛋白辅助的体外 RNA 退火效率偏低，但使用独立合成的 crRNA 与 tracrRNA 激活 SpyCas9 时，其切割活性与 gRNA 退火条带强度完全同步；只要 tracrRNA 或 gRNA 在接触 Cas9 之前遇到 AcrIIA7，Cas9 活性即被彻底阻断，而先形成 RNP 后加入 AcrIIA7 则完全无效。

![c4p06_lee2026_acr_fig9](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_fig9.webp)

**Figure 9 逐 Panel 深度拆解**：该模型图全景总结了宿主 CRISPR-Cas9 免疫通路（Panel A：适应 → crRNA 成熟与 gRNA 形成 → Cas9 RNP 组装 → R-loop 形成与噬菌体 DNA 裂解）与 AcrIIA7 介入后的双闸口反防御机制（Panel B：闸口 1 劫持游离 tracrRNA 阻断 crRNA 成熟与 gRNA 形成；闸口 2 结合 gRNA 阻止 Cas9 RNP 组装，使 apo-Cas9 持续失活，最终助推噬菌体完成溶原整合或裂解复制）。

```mermaid
flowchart TD
    A["噬菌体入侵宿主细菌<br/>表达 AcrIIA7 同源四聚体"] --> B{"AcrIIA7 分子形态"}
    B -->|"全长 pdAcrIIA7<br/>(含 48 aa N 端 Head 域)"| C["空间位阻限制<br/>仅结合游离短链 tracrRNA"]
    B -->|"无头变体 ΔN48 / meAcrIIA7<br/>(正电深沟完全敞开)"| D["无阻碍钳位<br/>效能提升 10 倍 (2 μM)"]
    C --> E["闸口 1: 劫持游离 tracrRNA<br/>识别最小基序 SL1+SL2"]
    D --> E
    D --> F["闸口 2: 结合游离 gRNA 茎环<br/>不解离 crRNA:tracrRNA 双链"]
    E --> G["阻断 pre-crRNA 成熟与 gRNA 组装"]
    F --> H["阻断 gRNA 向 apo-Cas9 装载"]
    G --> I["功能性 Cas9-gRNA RNP 形成受阻<br/>噬菌体逃逸免疫 (溶原/裂解)"]
    H --> I
    J["已预组装之活性 Cas9-gRNA RNP"] -.->|"AcrIIA7 无法侵入或解离"| K["保持完整靶 DNA 切割活性"]
```

## 四、学术争议化解、跨物种广谱性与工程启示

### 4.1 化解 2024 *Nature*（HgmTad2）争议：一蛋白双功能的进化统一

> [!important] 方法学与进化生物学双重里程碑
> 2024 年 Li 等人在 *Nature* 报道肠道宏基因组同源物 **HgmTad2** 通过螯合环状核苷酸（cGG、1''-2'-gcADPR）抑制 CBASS 与 Thoeris 免疫系统，并因未观察到抗 SpyCas9 活性而质疑 AcrIIA7 的抗 CRISPR 身份。本研究通过三组关键实验彻底化解了这一分歧：
> 1. **结构近乎等同**：pdAcrIIA7 核心骨架与 HgmTad2 的 RMSD 仅为 **0.7 Å**，同为四聚体（Sup Fig. 13）。
> 2. **环状核苷酸结合完全复现**：Native-PAGE 证实无论是全长 pdAcrIIA7 还是无头 meAcrIIA7（20 μM），均能在 5–50 μM 浓度下结合 **cGG（c-di-2'-dGMP）** 与 **1''-2'-gcADPR**（Sup Fig. 14），说明其确具备抗 CBASS/Thoeris 潜能。
> 3. **揭示假阴性根源**：Li 等人仅在 **Cas9 与 gRNA 已预组装为成熟 RNP 之后**才加入 HgmTad2 进行切割测试，恰好落入了 AcrIIA7 的“失效窗口”。一旦将加入时机提前至 RNP 组装之前，其强效抗 Type II-A Cas9（包括 SpyCas9 与 **SauCas9**，Sup Fig. 12）活性立即可被稳健检出。

因此，AcrIIA7 并非“被误判的 Tad2”，而是一种罕见的**双功能噬菌体免疫逃逸枢纽（Bifunctional immune-evasion hub）**——噬菌体仅凭一个 102–150 aa 的小蛋白四聚体，便在基因组高度受限的条件下同时瓦解了细菌的适应性免疫（CRISPR-Cas9）与流产感染先天免疫（CBASS/Thoeris）。

![c4p06_lee2026_acr_mech6](../attachments/Zotero/leeAcrIIA7HijacksTracrRNA2026/c4p06_lee2026_acr_mech6.webp)

> [!tip] 原理插图导读（图 6：AcrIIA7 / HgmTad2 双功能统一、争议复盘与合成生物学前景）
> 左上展示同一四聚体骨架（RMSD 0.7 Å）如何经正电深沟与配体口袋分别瓦解 CRISPR-Cas9 与 CBASS/Thoeris 两大防线；右上列表复盘 2024 *Nature* 与 2026 *Nat Commun* 的实验条件差异，指出“预组装 RNP 筛选法”对前 RNP 型 Acr 的系统性漏检风险；底部凝练两项基因编辑工程转化方向与三大待解科学问题。

### 4.2 基因组工程转化价值与当前研究局限

从基因组工程视角看，AcrIIA7 的“RNA 靶向劫持”机制带来了经典蛋白结合型 Acr 难以企及的工程优势：
- **跨直系同源广谱开关**：无需针对不同 Cas9 蛋白的表面突变逐一改造接口，仅凭识别 Type II-A 保守茎环即可同步调控 SpyCas9 与 SauCas9。
- **可编程“头域门控”条件开关设想**：鉴于全长 pdAcrIIA7 因 N 端 48 aa Head 域存在而对预合成 sgRNA 完全失活（10 μM 阴性），去头后活性暴增 10 倍，工程上可在 Head 域与 Core 域的连接区插入特异性蛋白酶切位点（如 TEV 酶切位点），构建受小分子或蛋白酶精准触发的“去盖激活型”基因编辑关闭开关 `[背景补充]`。

> [!warning] 研究局限与客观审视
> 1. **缺乏原子级复合物实验结构**：目前 AcrIIA7–tracrRNA 的互作模式仍依赖 AlphaFold3 预测模型与五位点突变间接验证，尚未获得共晶或冷冻电镜复合物结构以解析 SL1+SL2 碱基/磷酸与正电深沟的精确氢键几何。
> 2. **缺乏精确热力学常数与体内 EOP 数据**：全文未通过 ITC、SPR 或 MST 测定 $K_d$，未拟合精确 $\text{IC}_{50}$，亦未在细菌宿主中进行噬菌体蚀斑效率（EOP）或哺乳动物细胞基因编辑抑制验证。
> 3. **双功能位点协同或竞争关系未明**：环状核苷酸（cGG / gcADPR）结合口袋与 tracrRNA 正电深沟在空间上是否重叠、在噬菌体感染微环境中是否存在变构竞争，尚待进一步解析。

## 五、高阶自测题（概念内化与科研思维训练）

> [!question] 自测题 1：实验设计与争议排查
> 某课题组在筛选新型抗 SpyCas9 蛋白时，采用标准高通量体外切割体系：先将 100 nM SpyCas9 与 120 nM 合成 sgRNA 在 25°C 预孵育 30 分钟形成 RNP，再加入 10 μM 候选全长蛋白（与 pdAcrIIA7 同源）孵育 15 分钟，最后加入靶 dsDNA，结果未观察到任何抑制。请结合本研究指出该方案存在的**两重系统性盲区**，并给出改进后的筛选流程。
>
> > [!success]- 点击展开解析
> > 该方案同时触发了 AcrIIA7 机制中的两重假阴性陷阱：
> > 1. **时序窗口盲区（Pre-RNP 限制）**：AcrIIA7 不直接结合 Cas9，也无法侵入或解离已组装完成的 Cas9-sgRNA RNP（Fig. 3J, Sup Fig. 10）；若先预组装 RNP 再加候选蛋白，所有作用于 RNA 生物发生或 RNP 装载上游的 RNA 靶向型 Acr 均会被漏检（这也是 2024 年 Li et al. 研究 HgmTad2 未检出抗 Cas9 活性的直接原因）。
> > 2. **结构域空间门控盲区（全长 Head 域位阻）**：全长 pdAcrIIA7 携带 N 端 48 aa 负电头结构域，对长链预合成 sgRNA 存在空间冲突（即使先与 sgRNA 预孵育，10 μM 亦无抑制，Fig. 3A, 5B），仅在面对游离短链 tracrRNA 与 crRNA 分离体系时才能发挥阻断退火的作用（20 μM 完全阻断，Fig. 8A）。
> > **改进方案**：① 改变加样顺序，在加入 apo-Cas9 之前先将候选蛋白与 RNA 预孵育；② 并行测试**分离式 crRNA + tracrRNA 退火体系**（而非仅测预合成 sgRNA），或对预测含柔性 N 端延伸域的同源物进行截短筛查。

> [!question] 自测题 2：核酸识别机制辨析
> 在 Fig. 6 与 Sup Fig. 7 中，作者证明无头 AcrIIA7 能够结合“仿 Type II-A tracrRNA 茎环构造的工程单链 DNA（SssDNA）”，却完全不结合 Type II-C 的 HpaCas9 tracrRNA 与常规线性 ssDNA/dsDNA。这一组对照实验组合排除了哪两种常见的核酸结合假说？它在细菌胞内生理环境中具有怎样的生物学意义？
>
> > [!success]- 点击展开解析
> > 1. **排除的两大假说**：
> >    - 结合 SssDNA（脱氧核糖骨架）直接证伪了“**严格核糖 2'-OH 化学骨架依赖**（纯 RNA 专一性）”假说；
> >    - 不结合 Type II-C tracrRNA 与线性 ssDNA/dsDNA，结合 SL123→SL12→SL1→SL0 截短断崖（仅保留 SL1+SL2 即维持结合，敲除 SL2 即丧失），排除了“**一级线性序列识别**或**非特异性静电吸附**”假说，确立了**纯粹的三维茎环拓扑结构依赖性识别**。
> > 2. **胞内生理意义**：细菌胞质中 rRNA、tRNA、mRNA 与基因组 DNA 浓度极高，如果 AcrIIA7 仅靠正电深沟非特异性吸附负电核酸，将瞬间被宿主背景核酸稀释耗竭；唯有通过几何匹配 Type II-A tracrRNA 特有的串联双茎环（SL1+SL2），才能在复杂胞内环境中以极高信噪比精准劫持目标，并天然获得跨 Type II-A 直系同源系统（如 SpyCas9 与 SauCas9）的广谱抑制能力。

> [!question] 自测题 3：结构与功能偶联的深度解读
> 结合 Fig. 2F（PISA 界面分析）与 Fig. 7F–G（五位点突变表型），解释为什么 AcrIIA7 必须组装为同源四聚体才能高效劫持 tracrRNA，以及为何 K66W 与 R101W 在结构和功能上具有特殊的双关意义？
>
> > [!success]- 点击展开解析
> > 1. **同源四聚体组装的必然性**：单体 pdAcrIIA7 表面虽在 Core 域局部带正电，但不足以形成完整包裹多茎环 RNA 的深槽；唯有经由高亲和力主界面 Mol B(A)/D(C)（CSS = 1.000，14 条氢键 + 6 条盐桥）与次级界面 B/C 拼合为同源四聚体后，来自 Mol A、B、C 等多个亚基的保守碱性残基（K58、K66、K71、K93、R101）才在空间上汇聚成一条连续的高正电深沟（±7.7 $kT/e$），提供足以跨接 SL1+SL2 的多价静电钳位平台。
> > 2. **关键残基的双关角色**：
> >    - **K66W** 不仅彻底消除 EMSA 中的 sgRNA 结合（核心结合位点），还在 37°C 切割体系中导致蛋白热失稳（条带无法检出），提示其同时维系深沟局部构象或四聚体热稳定性；
> >    - **R101** 在 PISA 界面中直接与相邻亚基的 **E150 形成 3.1 Å 关键极性键**（B/D 主界面，Fig. 2F），而 **K58** 亦参与 B/C 界面的 **K58–N144（3.4 Å）** 氢键（Fig. 2E），说明 RNA 钳位深沟与四聚体亚基交界区在演化上高度耦合，既保证了四聚体的结构刚性，又精准定位了带正电侧链的空间朝向。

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
