---
title: 'Protein lactylation in cancer: mechanisms and potential therapeutic implications'
tags:
- Literature/TumorMetabolism
- topic/tumor-metabolism
- topic/epigenetics
- ptm/lactylation
- mechanism/writers-erasers
- therapy/metabolic-targeting
- paper/review
authors:
- Hyunsoo Rho
- Nissim Hay
journal: Experimental & Molecular Medicine
year: 2025
doi: 10.1038/s12276-025-01410-7
status: 精读完成
related: []
collections:
- 肿瘤代谢/6. 代谢物的非经典功能：致癌代谢物、乳酸化与新型细胞死亡
citekey: rho2025Protein
zotero-key: NTK6T6HN
zotero_uri: zotero://select/library/items/NTK6T6HN
published: 2025-03
---

# Protein lactylation in cancer: mechanisms and potential therapeutic implications

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/NTK6T6HN)
> - **PDF 附件**：[NTK6T6HN.pdf](zotero://open-pdf/library/items/7J9DT5FY)
> - **Citekey**：`@rho2025Protein`

---

> [!abstract] 文献核心定位与期刊勘误说明
> - **原文题录**：Rho, H. & Hay, N. *Protein lactylation in cancer: mechanisms and potential therapeutic implications*. **Experimental & Molecular Medicine** (2025) **57**, 545–553. DOI: `10.1038/s12276-025-01410-7`（注：原文载于 Nature Portfolio 旗下 *Experimental & Molecular Medicine*，非 *Nature Reviews Cancer*；收稿 2024-08-01，修回 2024-11-14，接收 2024-12-06，线上发表 2025-03-24）。
> - **核心主旨**：系统整合了截至 2024 年底肿瘤领域关于[[蛋白质乳酸化|Protein Lactylation]]的最新范式突破——涵盖 **L-乳酸化（$K(\text{L-la})$）、D-乳酸化（$K(\text{D-la})$）与半胱氨酸 S-乳酸化（$S\text{-la}$）** 三条化学/手性分化通路、[[丙氨酰-tRNA合成酶|Alanyl-tRNA Synthetase, AARS]] 作为非 CoA 依赖型新型乳酰基转移酶的发现、核/质/线粒体写入酶与擦除酶的区室化分工、组蛋白与非组蛋白乳酸化驱动肿瘤进展/免疫逃逸/治疗耐药的全景网络，以及基于可逆性表观-代谢干预的抗肿瘤转化策略与瓶颈。

---

## 1. 范式演进：从“代谢废物”到立构异构体分化的三大乳酸化通路

1920 年代 Otto Warburg 揭示肿瘤细胞在富氧条件下仍优先进行[[有氧糖酵解|Aerobic Glycolysis]]（[[瓦博格效应|Warburg Effect]]），其分子基础在于肿瘤特异性诱导一系列糖酵解关键同工酶高表达，包括[[己糖激酶2|Hexokinase 2, HK2]]、[[磷酸果糖激酶1|Phosphofructokinase 1, PFK1]]、[[6-磷酸果糖-2-激酶/果糖-2,6-二磷酸酶3|PFKFB3]]、[[丙酮酸激酶M2|Pyruvate Kinase M2, PKM2]] 以及[[乳酸脱氢酶A|Lactate Dehydrogenase A, LDHA]]。长期被视作代谢终末废物的乳酸，近年来被陆续确立为四重生物学角色：① [[G蛋白偶联受体81|GPR81]] 的细胞外信号配体；② 直接结合[[可溶性腺苷酸环化酶|Soluble Adenylyl Cyclase, sAC]] 的胞内信号分子；③ 经乳酸穿梭进入线粒体网状结构的氧化能量底物；④ ⭐ **驱动组蛋白与非组蛋白[[翻译后修饰|Post-Translational Modification, PTM]]——乳酸化（Lactylation）的直接或间接酰基供体**。

与不可逆的体细胞基因突变不同，==蛋白质乳酸化是一类受代谢通量动态驱动且具有化学可逆性的表观-代谢修饰==，这使其具备成为抗肿瘤药理学干预靶点的天然优势。Rho & Hay (2025) 的首要贡献在于将肿瘤乳酸化从单一的“乳酸-组蛋白修饰”视角，拓展为**底物来源、酶学机制与立体构型（Stereoisomerism）三重分化**的三通路体系。

![rho2025_fig1](../attachments/Zotero/rho2025Protein/rho2025_fig1.webp)

**原文 Fig. 1 逐要素精讲（糖酵解重编程与 L-、D-、S-乳酸化分流）**：
- **肿瘤糖酵解主干与同工酶切换**：图中黄色椭圆标注代谢酶，其中**红色字体**标示肿瘤中频繁上调的同工酶/转运体（`GLUT1`、`HK2`、`PFKFB3`、`PFK1`、`PKM2`、`LDHA`、`MCT1–4`），箭头粗细定量象征代谢通量大小——通量高度偏向从葡萄糖经 `G3P`、丙酮酸（Pyruvate）生成 `L-lactate`，而进入线粒体 `TCA cycle` 的支路相对收窄。
- **左下支路（L-Lactylation）**：由 `LDHA` 催化丙酮酸还原产生的 `L-lactate`（红色前体）存在两条并行酶促写入路径（绿色椭圆）：① 经 `ACSS2` 或 `GTPSCS` 激活为 `L-lactyl-CoA`，再由 `HATs` 催化转移至赖氨酸；② 直接由 `AARS1` / `AARS2` 催化形成 `L-Lactylation`。细胞内外的 `L-lactate` 通过 `MCT1–4` 实现双向跨膜穿梭。
- **右上支路（D-Lactylation 与 S-Lactylation）**：糖酵解中段三碳磷酸酯 `G3P`（红色前体，与 `DHAP` 经 `TPI` 互变）发生两路非酶促分流：① `G3P` 直接通过[[非酶促共价修饰|Nonenzymatic Covalent Modification, NECM]] 修饰半胱氨酸巯基生成 `S-Lactylation`；② `G3P` 自发脱磷酸生成[[甲基乙二醛|Methylglyoxal, MGO]]，进入[[乙二醛酶通路|Glyoxalase (GLO) Pathway]]，经 `GLO1` 与谷胱甘肽（Glutathione, GSH）缩合生成 `LGSH`（红色前体），`LGSH` 既可被 `GLO2` 水解为 `D-lactate` 并再生 GSH，又可直接通过 `NECM` 修饰赖氨酸生成 `D-Lactylation`。注意右侧 `D-lactate → D-lactyl-CoA → D-Lactylation` 标注双问号 `?`，明确提示哺乳动物中 D-乳酸是否能走类似 L-乳酸的酶促酰基辅酶 A 途径**目前尚无定论**。

![rho2025_illust1_stereoisomers_pathways](../attachments/Zotero/rho2025Protein/rho2025_illust1_stereoisomers_pathways.webp)

> [!tip] 原理插图导读：乳酸化三大生化通路与立构异构体分化全景
> 该原理图将肿瘤糖酵解通量重编程视为一个“三叉分流阀”：**左侧主阀（酶促 L-乳酸化）**将高通量终产物 L-乳酸分别经 CoA 依赖的 HATs 轴与 ATP 依赖的 AARS1/2 轴转化为 `+72.021 Da` 的 $K(\text{L-la})$，主导基因转录、DNA 修复与免疫重塑；**中路泄压阀（非酶促 D-乳酸化）**捕获糖酵解中段溢出产物 MGO，经 Glo1 生成硫酯活性体 LGSH，自发修饰糖酵解酶赖氨酸形成负反馈刹车；**右侧应急阀（非酶促 S-乳酸化）**则在 G3P 异常蓄积时直接修饰 KEAP1 半胱氨酸，释放 NRF2 启动抗氧化基因转录以中和 MGO 伴生的 ROS 胁迫。

### 1.1 三类乳酸化修饰的化学计量式与热力学驱动力

从物理有机化学直觉看，游离乳酸的羧基在生理 pH 下以共振稳定的羧酸根（$\text{R-COO}^-$）形式存在，其羰基碳亲电性极弱，==无法直接与赖氨酸侧链 $\varepsilon$-氨基自发缩合==。因此，细胞必须通过**硫酯化（CoA / GSH）**或**腺苷酸化（AMP）**将其转化为高能活化中间体，或利用糖酵解活性羰基（G3P）的固有亲电性完成修饰：

1. **酶促 L-乳酸化——CoA 依赖途径（GTPSCS / ACSS2 + HATs）**：
   $$\text{L-Lactate} + \text{CoA-SH} + \text{GTP (或 ATP)} \xrightarrow{\text{GTPSCS / ACSS2}} \text{L-Lactyl-CoA} + \text{GDP} + \text{P}_i \text{ (或 AMP} + \text{PP}_i\text{)}$$
   $$\text{L-Lactyl-CoA} + \text{Protein-Lys-}\varepsilon\text{-NH}_2 \xrightarrow{\text{HATs (p300/CBP, GCN5, HBO1, MOF, TIP60)}} \text{Protein-Lys-}K(\text{L-la}) + \text{CoA-SH}$$
   - **关键参数**：组蛋白赖氨酸乳酸化在胰蛋白酶消化后的高效液相色谱-串联质谱（HPLC-MS/MS）中呈现特征性质量偏移 **$\Delta m = +72.021\text{ Da}$**（Zhao 等，2019）。2024 年 Zhao 团队进一步证实，$K(\text{L-la})$ 是响应糖酵解增强的**主导立构异构体**。

2. **酶促 L-乳酸化——ATP 依赖直接转移途径（AARS1 / AARS2）**：
   $$\text{L-Lactate} + \text{ATP} \xrightarrow{\text{AARS1 / AARS2}} [\text{L-Lactyl-AMP}] + \text{PP}_i \xrightarrow{+\,\text{Protein-Lys-}\varepsilon\text{-NH}_2} \text{Protein-Lys-}K(\text{L-la}) + \text{AMP}$$
   - **分子机制直觉**：[[丙氨酰-tRNA合成酶|AARS]] 的经典功能是将 L-丙氨酸（$\text{CH}_3\text{CH(NH}_2\text{)COOH}$）活化为丙氨酰-AMP 并装载至 $\text{tRNA}^{\text{Ala}}$。由于 L-乳酸（$\text{CH}_3\text{CH(OH)COOH}$）仅在 $\alpha$-位以羟基取代了氨基，空间构型与 L-丙氨酸高度相似，AARS1/2 得以直接“兼职（moonlight）”充当胞内**乳酸传感器与乳酰基转移酶**，绕过极低丰度的 L-乳酰-CoA 瓶颈。

3. **非酶促 D-乳酸化（MGO–Glo1–LGSH 轴）**：
   $$\text{G3P / DHAP} \xrightarrow{\text{自发脱磷酸}} \text{MGO} + \text{P}_i \xrightarrow{+\,\text{GSH},\;\text{Glo1}} S\text{-D-Lactoylglutathione (LGSH)}$$
   $$\text{LGSH} + \text{Protein-Lys-}\varepsilon\text{-NH}_2 \xrightarrow{\text{NECM (非酶促亲核酰基转移)}} \text{Protein-Lys-}K(\text{D-la}) + \text{GSH}$$
   $$\text{LGSH} + \text{H}_2\text{O} \xrightarrow{\text{Glo2 (解毒分流)}} \text{D-Lactate} + \text{GSH}$$
   - **基因敲除表型分化**：在 `Glo1` 敲除细胞中，高活性二羰基化合物 MGO 蓄积，主要修饰组蛋白**精氨酸**残基形成氢咪唑酮衍生物（[[氢咪唑酮衍生物|Hydroimidazolone Derivatives, MG-H]]）；而在 `Glo2` 敲除细胞中，硫酯中间体 `LGSH` 蓄积，非酶促修饰赖氨酸形成 $K(\text{D-la})$。

4. **非酶促半胱氨酸 S-乳酸化（G3P–KEAP1 轴）**：
   $$\text{G3P (蓄积)} + \text{KEAP1-Cys-SH} \xrightarrow{\text{NECM}} \text{KEAP1-Cys-}S\text{-la} \implies \text{NRF2 解离入核} \implies \text{抗氧化基因转录}\uparrow$$

### 1.2 三种乳酸化修饰的系统对比表

| 比较维度 | 酶促 L-乳酸化 $K(\text{L-la})$ | 非酶促 D-乳酸化 $K(\text{D-la})$ | 非酶促 S-乳酸化 $S\text{-la}$ |
| :--- | :--- | :--- | :--- |
| **修饰残基** | 赖氨酸 $\varepsilon$-氨基（Lys） | 赖氨酸 $\varepsilon$-氨基（Lys） | 半胱氨酸巯基（Cys） |
| **直接代谢前体** | L-乳酰-CoA 或 L-乳酰-AMP | S-D-乳酰谷胱甘肽（LGSH） | 3-磷酸甘油醛（G3P） |
| **上游来源** | 糖酵解终产物 L-乳酸（LDHA） | 糖酵解中间体 G3P/DHAP → MGO → Glo1+GSH | 糖酵解中段 G3P 蓄积（如 PKM2 抑制剂 sAKZ692） |
| **安装机制** | **酶促**：GTPSCS/ACSS2+HATs 或 AARS1/2（+ATP） | **非酶促共价修饰（NECM）**（D-乳酰-CoA 途径未定） | **非酶促共价修饰（NECM）** |
| **质谱质量偏移** | `+72.021 Da`（与 $K(\text{D-la})$ 同质量） | `+72.021 Da`（立体异构体） | 原文未报告具体质量偏移 |
| **主要靶蛋白与定位** | 核组蛋白（H3K18la 等）及广谱非组蛋白（核/质/线粒体） | 主要富集于**糖酵解酶**（胞质为主） | **KEAP1**（NRF2 抑制蛋白） |
| **核心生理/肿瘤效应** | ⭐ 糖酵解主导异构体；驱动致癌转录、DNA 修复、免疫逃逸与耐药 | 抑制糖酵解酶活性，形成**糖酵解负反馈调节** | 释放 NRF2 入核激活抗氧化基因，抵御 MGO/ROS 毒性 |
| **已知擦除酶偏好** | SIRT2 偏好 $K(\text{L-la})$；HDAC1/3 为核内主要擦除酶 | HDAC3 偏好 $K(\text{D-la})$；SIRT2 对其活性极低 | 原文未报告 |

---

## 2. 写入酶（Writers）、擦除酶（Erasers）与阅读器（Readers）全景图谱

蛋白质酰化稳态类似于一套精密的**多区室可逆电位开关**：如果把细胞内 L-乳酸池比作高压电网，那么**局部酰基供体合成酶（GTPSCS / ACSS2）**与**直接感应转移酶（AARS1/2）**就是将代谢电压精准耦合到特定染色质或功能蛋白的“降压变压器”，而 **Class I HDACs** 与 **Class III Sirtuins** 则分别在细胞核与胞质/线粒体执行差异化的“复位清零”。

![rho2025_fig4](../attachments/Zotero/rho2025Protein/rho2025_fig4.webp)

**原文 Fig. 4 逐要素精讲（潜在乳酰基转移酶与去乳酸化酶）**：
- **红色边框（Writers）**：呈现两条 L-乳酸化写入分支——① `L-lactate` 经 `ACSS2` / `GTPSCS` 转化为 `L-lactyl-CoA`，再由五大 HAT（`P300/CBP`、`GCN5`、`HBO1`、`MOF`、`TIP60`）催化生成 `L-Lactylation`；② `L-lactate` 由 `AARS1` / `AARS2` 直接催化生成 `L-Lactylation`。顶部 `G3P` 经 `Glyoxalase pathway` 与 `Non-enzymatic` 途径生成 `D-Lactylation`。
- **蓝色边框（Erasers）**：左下角 `HDAC1`、`HDAC3`（以及带问号的 `HDAC8 ?`）抑制 `L-Lactylation`；右下角 `SIRT2`、`SIRT3` 抑制 `L-Lactylation`，并向右上角 `D-Lactylation` 伸出一条带问号 `?` 的抑制线，凸显 Sirtuins 对非酶促 D-乳酸化的清除能力尚存争议。

![rho2025_illust2_writers_erasers_compartment](../attachments/Zotero/rho2025Protein/rho2025_illust2_writers_erasers_compartment.webp)

> [!tip] 原理插图导读：乳酸化 Writers 与 Erasers 的亚细胞区室化与催化图谱
> 本图将原文分散在生化与细胞生物学证据中的酶学定位整合为三区室空间模型：**细胞核**是“局部供体偶联写入 + $\text{Zn}^{2+}$ 依赖 HDAC 擦除”的主战场（GTPSCS–p300、ACSS2–GCN5、MYST 家族及核转位 AARS1 共同写入；HDAC1–3 与 SIRT3 执行位点特异性擦除）；**细胞质**由 AARS1 直接感应乳酸驱动非组蛋白修饰，由 $\text{NAD}^+$ 依赖的 SIRT2 执行 L-Kla 偏好性清除；**线粒体**则由 AARS2 与 SIRT3 构成局域代谢-免疫修饰闭环。

### 2.1 Writers、Erasers 与 Readers 详尽分类汇总表

| 角色分类 | 家族/亚类 | 具体成员 | 亚细胞定位 | 催化机制/辅因子 | 代表底物与位点 | 关键动力学/特异性特征（零幻觉提取） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **供体合成酶** | 酰基-CoA 合成酶 | **GTPSCS** | 细胞核 | GTP 依赖生成 L-乳酰-CoA | 偶联 p300 → `H3K18la` | 核内与 p300 直接互作，解决局部 L-乳酰-CoA 供给 |
| **供体合成酶** | 酰基-CoA 合成酶 | **ACSS2** | 细胞核/胞质 | ATP 依赖生成 L-乳酰-CoA | 偶联 GCN5 → `H3K14la`, `H3K18la` | 局部合成 L-乳酰-CoA 供给 GCN5（KAT2A） |
| **Writer** | HAT（p300/CBP） | **p300 / CBP** | 细胞核/胞质 | L-乳酰-CoA | 组蛋白（`H3K18la` 等）、非组蛋白（`HMGB1` 等） | 底物谱广；⭐ 体外组蛋白乳酸化动力学**远慢于**乙酰化 |
| **Writer** | HAT（GNAT） | **GCN5（KAT2A）** | 细胞核 | L-乳酰-CoA | `H3K14la`、`H3K18la` | 与 ACSS2 形成功能偶联复合体 |
| **Writer** | HAT（MYST） | **HBO1** | 细胞核 | L-乳酰-CoA | `H3K9la`（Ref. 62） | 介导特定组蛋白位点转录激活 |
| **Writer** | HAT（MYST） | **MOF（KAT8）** | 细胞核/胞质 | L-乳酰-CoA | `eEF1A2-K408la`（Ref. 50） | 催化翻译延伸因子乳酸化促 CRC 蛋白合成 |
| **Writer** | HAT（MYST） | **TIP60** | 细胞核 | L-乳酰-CoA | `NBS1-K388la`（Ref. 55） | 参与 DNA 损伤修复复合物 MRN 乳酸化 |
| **Writer** | 氨酰-tRNA 合成酶 | **AARS1** | 胞质（含保守 NLS 可入核） | **ATP 依赖**（L-乳酰-AMP 中间体） | `p53`（阻断 DNA 结合）、`YAP-K90`、`METTL16` | ⭐ 直接感应 L-乳酸；在多种肿瘤高表达；敲除不损害正常蛋白合成 |
| **Writer** | 氨酰-tRNA 合成酶 | **AARS2** | 线粒体为主 | **ATP 依赖**（L-乳酰-AMP 中间体） | 巨噬细胞 `cGAS-K131`、`METTL16`、线粒体蛋白 | 介导固有免疫抑制与线粒体代谢蛋白修饰 |
| **Eraser** | Class I HDAC | **HDAC1** | 细胞核 | $\text{Zn}^{2+}$ 依赖 | 核小体组蛋白 `H2B` 等 | 在 MiDAC 与 RERE 复合物中以中等速率去除核小体 H2B-Kla |
| **Eraser** | Class I HDAC | **HDAC2** | 细胞核 | $\text{Zn}^{2+}$ 依赖 | 体外组蛋白 Kla | 体外具去乳酸化活性；体内主导地位弱于 HDAC1/3 |
| **Eraser** | Class I HDAC | **HDAC3** | 细胞核 | $\text{Zn}^{2+}$ 依赖 | 特定核内组蛋白/非组蛋白位点 | ⭐ 体外活性比 SIRT2 高**数千倍**；具高度**位点特异性**（过表达不显著降 `H3K18la`、pan-Kla 或 `DHRS7-K321la`）；手性上偏好 **$K(\text{D-la})$** |
| **Eraser** | Class I HDAC | **HDAC8** | 细胞核 | $\text{Zn}^{2+}$ 依赖 | 原文 Fig. 4 标 `?` | 体内功能尚待确证 |
| **Eraser** | Class III HDAC | **SIRT1** | 细胞核/胞质 | $\text{NAD}^+$ 依赖 | 体外组蛋白 Kla | 泛 Sirtuin 抑制剂 NAM 不影响细胞内组蛋白 L-Kla |
| **Eraser** | Class III HDAC | **SIRT2** | 胞质为主（有丝分裂期入核） | $\text{NAD}^+$ 依赖 | 非组蛋白（如 `METTL16`） | ⭐ 手性上偏好 **$K(\text{L-la})$**，对 $K(\text{D-la})$ 活性极低；主导胞质非组蛋白去乳酸化 |
| **Eraser** | Class III HDAC | **SIRT3** | 线粒体为主（亦见于核） | $\text{NAD}^+$ 依赖 | `CCNE2`（抑 HCC 生长）、`H4K16la` | 在人类 Sirtuin 家族中对 `H4K16la` 具最强去乳酸化活性 |
| **Reader** | 乳酸化阅读器 | **原文未报告** | 原文未报告 | 原文未报告 | 原文未报告 | `[背景补充]` 目前领域内仅有零星候选蛋白报道（如染色质重塑因子 Brg1 识别 H3K18la），尚缺乏经严格结构与亲和力验证的专一性 Kla Reader，是当前机制研究的核心空白 |

> [!warning] 关键酶学争议：HDACs vs. Sirtuins 的体内主导权与手性悖论
> 原文特别指出了去乳酸化酶领域的三大未解争议：① **体外活性 vs. 体内效应背离**：Zhao 团队发现泛 Sirtuin 抑制剂[[烟酰胺|Nicotinamide, NAM]] 并不改变细胞内组蛋白 L-Kla 水平，支持核内组蛋白去乳酸化主要由 Class I 的 **HDAC1/HDAC3** 承担，而非 Sirtuins；② **HDAC3 的位点选择性之谜**：尽管 HDAC3 体外去乳酸化活性可达 SIRT2 的数千倍，但其过表达却无法显著降低经典标志物 `H3K18la`、全蛋白 pan-Kla 或 `DHRS7-K321la`，提示其可能受复合物招募或局部染色质构象的严格限制；③ **手性偏好分化**：SIRT2 偏好清除酶促来源的 $K(\text{L-la})$（对 GLO 通路产生的 $K(\text{D-la})$ 活性极弱），而 HDAC3 则在手性上偏好 $K(\text{D-la})$——二者的亚细胞定位（核内 HDAC3 vs. 胞质 SIRT2）与手性分工如何协同维持肿瘤乳酸化稳态，仍是核心前沿问题。

---

## 3. 肿瘤生物学功能全景：组蛋白、非组蛋白与微环境免疫重塑

### 3.1 组蛋白乳酸化：表观转录、非编码 RNA、RNA 甲基化与治疗耐药

组蛋白乳酸化最早于 2019 年在 M1 极化巨噬细胞中被确立生物学功能：糖酵解驱动的晚期乳酸蓄积诱导组蛋白 Kla 上升，激活 `Arg1` 及伤口愈合等 **M2 样稳态修复基因**；而早期促炎基因启动子上的组蛋白乙酰化（Kac）与 Kla 呈负相关。更重要的是，组蛋白 Kla 富集于许多**缺乏 Kac 标记的基因启动子**，证明其编码了一套独立于乙酰化的独特转录程序。

![rho2025_fig2](../attachments/Zotero/rho2025Protein/rho2025_fig2.webp)

**原文 Fig. 2 逐 Panel 精讲（肿瘤中的组蛋白赖氨酸乳酸化）**：
- **Panel a（基因表达的上调与下调）**：涵盖五种代表性肿瘤/微环境场景——① 乳腺癌：`H3K18la` 激活 `c-Myc` → 上调剪接因子 `SRSF10` → 调控 `MDM4` 与 `Bcl-x` 的可变剪接；② 膀胱癌：`H3K18la` 激活脂质运载蛋白 `LCN2`；③ 结直肠癌（CRC）：`H3K18la` 激活趋化因子 `CXCL1` 与 `CXCL5` 促肝转移；④ 肿瘤相关巨噬细胞（TAM）：摄取 CRC 来源乳酸后，`H3K18la` 反常**抑制**维甲酸受体-γ（`RARγ`）表达 → 解除抑制并激活 `IL-6` / `STAT3` 通路促 CRC 发生；⑤ 非小细胞肺癌（NSCLC）：`H4K8la` **抑制**糖酵解酶 `HK1` 表达 → 降低糖酵解。
- **Panel b（lincRNA 与 circRNA 的转录激活）**：① CRC 中肠道细菌来源脂多糖（LPS）特异性通过 `H4K8la`（而非 `H3K18la` 或 `H4K5la`）上调致癌 `LINC00152`，促进迁移与侵袭；② 肿瘤特异性细胞毒性 T 淋巴细胞（CTL）中，突变 KRAS 驱动 CRC 产生的乳酸诱导 `H3K18la` → 激活环状 RNA `circATXN7` → 结合并将 NF-κB 亚基 `p65` 滞留于胞质 → 诱发 CTL **激活诱导细胞死亡（AICD）**，导致免疫逃逸。
- **Panel c（与三大 RNA 甲基化修饰的跨层偶联）**：建立“表观遗传（组蛋白 Kla）→ 表观转录组（RNA 甲基化）”级联——① 眼黑色素瘤：`H3K18la` 激活 $\text{m}^6\text{A}$ 阅读器 `YTHDF2` → 加速 $\text{m}^6\text{A}$ 修饰的抑癌基因 `PER1` 与 `TP53` mRNA 降解；② 肿瘤浸润髓系细胞（TIM）：`H3K18la` 激活 $\text{m}^6\text{A}$ 甲基转移酶 `METTL3` → 催化 `Jak1` mRNA $\text{m}^6\text{A}$ 修饰 → 经 `YTHDF1` 增强 JAK1 翻译，驱动 TIM 免疫抑制功能；③ 眼黑色素瘤：`H3K18la` 激活 $\text{m}^1\text{A}$ 去甲基化酶 `ALKBH3` → 去除 `SP100A` mRNA 的 $\text{m}^1\text{A}$ 修饰 → 降低 SP100A 翻译并破坏早幼粒细胞白血病（PML）核体组装；④ CRC：`H3K18la` 激活 $\text{m}^5\text{C}$ 甲基转移酶 `NSUN2` → $\text{m}^5\text{C}$ 稳定烯醇化酶 `ENO1` mRNA → 形成⭐ **“糖酵解 → H3K18la → NSUN2 → ENO1 → 更高糖酵解”致癌正反馈环**。
- **Panel d（驱动多模式抗肿瘤治疗耐药）**：① CRC 抗血管生成药贝伐珠单抗（Bevacizumab）耐药：缺氧增强糖酵解 → `H3K18la` 激活自噬增强子 `RUBCNL` → 结合 Beclin-1 促自噬体成熟；② CRC 伊立替康（Irinotecan）等化疗耐药：`H4K12la` 上调 `ABC transporter` 药物外排泵；③ 膀胱癌顺铂（Cisplatin）耐药：`H3K18la` 诱导转录因子 `YBX1` 与 `YY1`；④ 肺癌脑转移培美曲塞（Pemetrexed）耐药：高表达 `AKR1B10` 促进 LDHA → `H4K12la` 激活细胞周期蛋白 `CCNB1`；⑤ 胶质母细胞瘤（GBM）CAR-T 耐药：Treg 细胞中 `H3K18la` 激活趋化因子受体 `CCR8` 强化免疫抑制微环境；⑥ 急性髓系白血病（AML）免疫逃逸：STAT5 促糖酵解 → `H4K5la` 直接激活免疫检查点 `PD-L1`。
- **Panel e（组蛋白变体乳酸化）**：除经典核心组蛋白外，肝细胞癌（HCC）中组蛋白 H3 变体[[着丝粒蛋白A|Centromere Protein A, CENPA]] 在 **K124** 位点发生乳酸化，增强其与 `YY1` 的互作，协同激活 `CCND1`（Cyclin D1）和 `NRP2` 转录以驱动 HCC 增殖。

### 3.2 非组蛋白乳酸化：蛋白活性重编程、DNA 损伤修复与稳定性调控

在肝细胞癌（HCC）多组学乳酸化修饰组（Lactylome）分析中，共鉴定出 **9,275 个 Kla 位点**，其中高达 **9,256 个（99.8%）位于非组蛋白**——这一数量级悬殊的事实彻底打破了“乳酸化仅是组蛋白表观标记”的早期认知，证明非组蛋白乳酸化才是肿瘤代谢适应的绝对主体。

![rho2025_fig3](../attachments/Zotero/rho2025Protein/rho2025_fig3.webp)

**原文 Fig. 3 逐 Panel 精讲（肿瘤中的非组蛋白赖氨酸乳酸化）**：
- **Panel a（调控蛋白活性：代谢、翻译、免疫与 DNA 修复）**：
  - *能量代谢*：HCC 中线粒体[[腺苷酸激酶2|Adenylate Kinase 2, AK2]] 在 **K28** 高乳酸化 → 抑制 $\text{ATP} + \text{AMP} \rightleftharpoons 2\text{ADP}$ 磷酸转移活性 → 能量稳态紊乱与不良预后。
  - *信号传导*：肝内胆管癌（iCCA）中[[核仁素|Nucleolin]] 在 **K477** 乳酸化 → 上调 `MADD` 表达 → 激活经典 MAPK 通路。
  - *蛋白翻译*：CRC 中真核翻译延伸因子 `eEF1A2` 在 **K408** 高乳酸化（由 KAT8/MOF 催化）→ 加速翻译延伸速率以满足肿瘤旺盛的生物合成需求。
  - *TME 免疫抑制*：Treg 细胞中细胞骨架锚定蛋白 **MOESIN** 在 **K72** 乳酸化 → 增强与 `TGF-βRI` 互作 → 促进 `SMAD3` 磷酸化入核 → 上调 `FOXP3` 维持 Treg 免疫抑制表型；巨噬细胞（致癌病毒感染背景下）中 DNA 感受器 **cGAS** 在 **K131** 被 AARS2 乳酸化 → 降低与双链 DNA 的静电亲和力 → 削减 `cGAMP` 与 `IFN-β` 生成 → 削弱固有免疫监视。
  - *⭐ DNA 损伤修复三剑客（放化疗耐药核心枢纽）*：
    1. **GBM `XRCC1-K247la`**：增强与核输入蛋白 `Importin-α` 的结合亲和力 → 促进 XRCC1 核转位 → 增强单链/碱基修复，抵御放化疗。
    2. **胃癌 `NBS1-K388la`**：促进 `MRE11–RAD50–NBS1 (MRN)` 复合物形成 → 加速双链断裂（DSB）修复，介导顺铂与电离辐射耐药。
    3. **化疗耐药肿瘤 `MRE11-K673la`**：直接增强 MRE11 的 DNA 结合能力 → 促进同源重组修复（HRR）。
- **Panel b（调控蛋白稳定性：拮抗泛素化与旁分泌穿梭）**：
  - *缺氧诱导稳定*：食管癌中缺氧诱导 `SHMT2` 乳酸化稳定 → 增强与一碳代谢酶 `MTHFD1L` 互作，促糖酵解与干性；CRC 中缺氧诱导 `β-catenin` 乳酸化稳定，驱动 Wnt 通路与干性。
  - *拮抗泛素化降解*：宫颈癌中 `DCBLD1` 在 **K172** 乳酸化 → 阻断泛素（Ub）介导的降解 → 激活磷酸戊糖途径（PPP）；胃癌中 AARS1 催化 `YAP` 在 **K90** 乳酸化 → 抑制泛素化并促核转位增殖。
  - *细胞间乳酸穿梭与旁分泌稳定*：CRC 中高表达 `ALDOB` 的肿瘤细胞激活 `PDK1`（抑制丙酮酸氧化、增加乳酸输出），分泌的乳酸进入邻近肿瘤细胞并乳酸化稳定 `CEACAM6`，驱动增殖与化疗耐药；前列腺癌中乳酸经 `MCT1` 摄取入胞，乳酸化稳定 `HIF1α` 以促进血管生成。

![rho2025_illust3_cancer_hallmarks_tme](../attachments/Zotero/rho2025Protein/rho2025_illust3_cancer_hallmarks_tme.webp)

> [!tip] 原理插图导读：肿瘤细胞与微环境（TME）中的乳酸化致癌、免疫逃逸与耐药网络
> 本图以 `MCT4 → MCT1` 跨细胞乳酸穿梭为中轴，将肿瘤乳酸化功能划分为两大协同战场：**左侧（肿瘤细胞内自主程序）**通过组蛋白修饰、RNA 甲基化正反馈（NSUN2–ENO1）、DNA 修复三剑客（XRCC1/NBS1/MRE11）及抑泛素化蛋白稳定（DCBLD1/YAP/HIF1α）筑起增殖与耐药壁垒；**右侧（TME 非细胞自主免疫重塑）**则展示高浓度微环境乳酸如何同时“策反”四大免疫细胞——令 TAM 失活 RARγ 激活 STAT3、令 TIM 经 METTL3–JAK1 极化、令 Treg 经 MOESIN/CCR8 扩增并拮抗 CAR-T、令 CTL 经 circATXN7 发生 AICD 且令巨噬细胞 cGAS 失能，实现全谱系免疫逃逸。

### 3.3 肿瘤微环境（TME）乳酸穿梭与免疫逃逸机制拓扑图

```mermaid
flowchart LR
    TC["高糖酵解肿瘤细胞 (HK2 / PKM2 / LDHA ↑)"] -->|"MCT4 外排 L-乳酸"| TME["酸性高乳酸 TME"]
    TME -->|"MCT1 摄取"| TAM["TAM 巨噬细胞: H3K18la 抑制 RARγ → IL-6/STAT3 ↑"]
    TME -->|"MCT1 摄取"| TIM["TIM 髓系细胞: H3K18la → METTL3 → m6A-JAK1 ↑"]
    TME -->|"MCT1 摄取"| TREG["Treg 细胞: MOESIN-K72la (TGF-βRI/SMAD3/FOXP3 ↑) + H3K18la (CCR8 ↑)"]
    TME -->|"MCT1 摄取"| CTL["肿瘤特异性 CTL: H3K18la → circATXN7 滞留 p65 → AICD ↑"]
    TME -->|"AARS2 感应"| MAC["病毒感染巨噬细胞: cGAS-K131la → cGAMP / IFN-β ↓"]
    TAM --> ESC["免疫逃逸与免疫治疗 (CAR-T / ICB) 耐药"]
    TIM --> ESC
    TREG --> ESC
    CTL --> ESC
    MAC --> ESC
```

---

## 4. 非酶促乳酸化：糖酵解负反馈刹车与抗氧化应激防线

在酶促 L-乳酸化之外，Rho & Hay (2025) 专设独立章节剖析了由糖酵解中段活性代谢物驱动的**非酶促共价修饰（NECM）**——这一机制与 1,3-二磷酸甘油酸（1,3BPG）自发修饰赖氨酸生成 3-磷酸甘油酰赖氨酸（pgK）一脉相承，体现了细胞在无酶催化条件下利用代谢物固有化学反应性实现的“硬连线（hard-wired）反馈回路”。

![rho2025_fig5](../attachments/Zotero/rho2025Protein/rho2025_fig5.webp)

**原文 Fig. 5 逐 Panel 精讲（赖氨酸与半胱氨酸的非酶促乳酸化）**：
- **Panel a（非酶促赖氨酸 D-乳酸化，D-Kla）**：糖酵解中间体 `G3P` 或 `DHAP` 自发脱磷酸生成 `MGO`，进入 `Glyoxalase pathway` 后经 Glo1 转化为 `LGSH`（红色）。除被 Glo2 水解为 `D-lactate` 外，`LGSH` 直接将 D-乳酰基非酶促转移至蛋白赖氨酸形成 `D-Kla`。Galligan 团队证实，`D-Kla` 高度富集于**糖酵解酶**并抑制其催化活性，从而在糖酵解通量过载时触发**负反馈抑制（Glycolytic flux ↓）**。
- **Panel b（非酶促半胱氨酸 S-乳酸化，S-lactylation）**：当糖酵解中段 `G3P` 异常蓄积时（例如使用 PKM2 小分子抑制剂 `sAKZ692` 阻断下游消耗），`G3P` 直接通过非酶促机制修饰抗氧化主调控因子 NRF2 的胞质抑制蛋白 `KEAP1` 的半胱氨酸残基（S-lactylation），促使 `NRF2` 解离入核，激活抗氧化与促生存基因转录（`Anti-oxidant & prosurvival genes ↑`），抵御伴随 G3P/MGO 蓄积而飙升的活性氧（ROS）损伤。

---

## 5. 靶向乳酸化抗肿瘤治疗策略与临床转化瓶颈

由于肿瘤细胞具有极强的**代谢可塑性（metabolic flexibility）**，单纯靶向糖酵解代谢酶在临床上往往面临代偿逃逸。因此，Rho & Hay (2025) 重点评估了直接干预**乳酸化写入酶、擦除酶与非酶促前体通路**的四大药理学策略，并警示了临床已获批表观药物的潜在反向风险。

![rho2025_illust4_therapeutic_strategy_bottlenecks](../attachments/Zotero/rho2025Protein/rho2025_illust4_therapeutic_strategy_bottlenecks.webp)

> [!tip] 原理插图导读：靶向肿瘤乳酸化的四大治疗策略与临床转化瓶颈矩阵
> 本矩阵将抗乳酸化治疗解构为“写入端抑制（HATs / AARS1/2）、非酶促轴截断（Glo1）、擦除端警示（HDACis）”四大模块，并在底部锚定临床转化必须跨越的四道关卡：酰化酶底物多效性、L/D 手性异构体分化、亚细胞主导酶界定以及 PTM 动态串扰。其中 **β-丙氨酸竞争性抑制 AARS** 兼具高安全性与翻译无害性，是原文最具转化潜力的新兴策略。

### 5.1 靶向乳酸化治疗策略与药物管线全景对比表

| 治疗策略方向 | 核心靶点 | 代表化合物 / 药物 | 作用机制与实验效应（严格依据原文） | 临床阶段与安全性/风险评估 |
| :--- | :--- | :--- | :--- | :--- |
| **策略一：抑制 HAT 写入酶** | p300/CBP（HAT 结构域） | **C646**、**A485** | `C646` 降低 HMGB1-Kla 与 `H3K18la`；`A485` 降低 CRC 与 HCC 中的 `H3K18la` 及非组蛋白 Kla | 临床前阶段；广谱抑制乙酰化与其他酰化，选择性受限 |
| **策略一：抑制 HAT 写入酶** | p300/CBP（BRD 溴结构域） | **CCS1477**、**FT-7051** | 靶向 p300 溴结构域（原文未报告具体 Kla 降幅） | ⭐ **已进入临床试验**，但抗癌疗效是否由抑制 Kla 介导尚待验证 |
| **策略二：竞争抑制 AARS 写入酶** | AARS1 / AARS2 催化口袋 | **β-丙氨酸（β-Alanine）** | 结构模拟 L-乳酸，竞争性阻断乳酸与 AARS 结合，**全局抑制蛋白质乳酸化**并显著抑制肿瘤增殖 | ⭐ **转化前景极佳**：AARS1 敲除不损害正常蛋白合成；β-丙氨酸已作为运动增能补剂广泛使用，毒性可控 |
| **策略三：截断 Glo1 / 非酶促轴** | 乙二醛酶 1（Glo1） | **S-p-溴苄基谷胱甘肽环戊基二酯（BBGC）**、**甲氨蝶呤（MTX）** | 抑制高表达的 Glo1 → 蓄积细胞毒性 MGO 抑制肿瘤生长，同时减少 LGSH 生成 | MTX 为 **FDA 获批化疗药**（用于急性淋巴细胞白血病）；抗癌效应是否部分经抑制 LGSH 介导的 D-Kla 实现尚待确证 |
| **策略四：审慎评估 HDAC 抑制剂** | Class I / 广谱 HDACs | **Vorinostat**、**Belinostat**、**Panobinostat**、**Romidepsin** | 临床已获批用于特定肿瘤治疗，毒性相对较低 | ⚠️ **重大双向风险**：因 HDAC1–3 为核内主要去乳酸化酶，使用 HDACis 可能**反常升高组蛋白/非组蛋白 Kla**，诱发意外的不良预后 |
| **策略五：上游乳酸生成与转运** | LDHA / MCT1 / MCT4 | **Oxamate**（Ref. 46 提及抑制 LDHA 增强 GBM CAR-T 疗效）；其他临床药原文未展开 | 阻断 L-乳酸生成或跨膜穿梭以削减乳酸化底物供给 | 原文指出肿瘤代谢可塑性使单靶糖酵解干预临床推进困难；`[背景补充]` AZD3965（MCT1 抑制剂）等处于早期临床探索，单药易受 MCT4 代偿 |

### 5.2 临床转化与分析方法学核心瓶颈（Mermaid 决策拆解）

```mermaid
flowchart TD
    G["目标：将靶向蛋白质乳酸化转化为临床抗癌疗法"] --> B1["瓶颈 1：酶底物多效性"]
    G --> B2["瓶颈 2：手性异构体分化 (L-Kla vs D-Kla)"]
    G --> B3["瓶颈 3：亚细胞主导酶界定"]
    G --> B4["瓶颈 4：PTM 动态串扰"]

    B1 --> S1["HAT/HDAC 共享 Kac/Kla/Kcr → 需开发 Kla 选择性小分子或靶向 AARS1/2"]
    B2 --> S2["质谱质量偏移同为 +72.021 Da → 需区分手性丰度、半衰期及 SIRT2/HDAC3 偏好"]
    B3 --> S3["厘清核 (GTPSCS-p300/HDAC3)、质 (AARS1/SIRT2)、线粒体 (AARS2/SIRT3) 主导权"]
    B4 --> S4["解析同位点 Kla 与 Kac、泛素化 (Ub) 的竞争/协同及 HDACi 反向升 Kla 风险"]
```

> [!info] 方法学瓶颈补充说明 `[背景补充]`
> 原文在结论中强调了立体异构体（$K(\text{L-la})$ vs. $K(\text{D-la})$）区分的紧迫性。从分析化学视角补充：由于 $K(\text{L-la})$、$K(\text{D-la})$ 以及 $N\text{-}\varepsilon\text{-(羧乙基)赖氨酸}$（CEL，由 MGO 衍生的另一同质异构修饰）三者在常规 LC-MS/MS 中具有完全相同的单同位素质量偏移（`+72.021 Da`），早期泛 Kla 抗体与常规质谱极易混淆三者。2024 年 Zhao 团队开发的**手性特异性单克隆抗体**与**化学衍生化/特征环状亚胺离子（cyclic immonium ion）质谱策略**（Ref. 24），才首次在全蛋白组尺度上确立了 L-乳酸化作为糖酵解主导异构体的地位。

---

## 6. 核心知识点高阶自测（Active Recall）

### 题 1：立构异构体与代谢分流的因果解耦
在肿瘤细胞中，分别敲除 `Glo1` 与 `Glo2` 会导致哪两类截然不同的非酶促蛋白修饰蓄积？相比之下，敲除 `LDHA` 或补充 `β-丙氨酸` 主要影响哪一类乳酸化修饰？请从代谢前体与化学机制层面阐明。

> [!success]- 参考答案与深度解析
> 1. **敲除 `Glo1`**：阻断 MGO 向 LGSH 的转化，导致高活性二羰基化合物 **MGO** 蓄积，主要非酶促修饰组蛋白**精氨酸**残基形成氢咪唑酮衍生物（**MG-H**），而减少 LGSH 生成。
> 2. **敲除 `Glo2`**：阻断 LGSH 水解为 D-乳酸与 GSH，导致活性硫酯中间体 **LGSH** 蓄积，通过非酶促亲核酰基转移（NECM）修饰赖氨酸形成 **$K(\text{D-la})$**（主要富集于糖酵解酶并负反馈抑制糖酵解通量）。
> 3. **敲除 `LDHA` 或补充 `β-丙氨酸`**：主要靶向**酶促 L-乳酸化（$K(\text{L-la})$）**——敲除 `LDHA` 切断终产物 L-乳酸供应（同时削弱 L-乳酰-CoA/HATs 与 AARS1/2 双通路）；而 `β-丙氨酸` 因结构模拟 L-乳酸，特异性竞争结合 **AARS1/2** 催化口袋，阻断 `L-乳酰-AMP` 形成，从而在不干扰正常蛋白翻译的前提下全局下调 $K(\text{L-la})$。

### 题 2：AARS1/2 写入机制为何能突破传统 HAT 途径的动力学瓶颈？
原文指出 p300 体外催化组蛋白乳酸化的动力学远慢于乙酰化。请结合底物活化形式与亚细胞定位，对比 `GTPSCS–p300` / `ACSS2–GCN5` 轴与 `AARS1/2` 轴在肿瘤细胞中克服乳酸化动力学/底物瓶颈的不同策略。

> [!success]- 参考答案与深度解析
> 1. **HAT 途径的“局部供体偶联”策略**：胞内游离 L-乳酰-CoA 浓度极低且 p300 对其催化速率远慢于乙酰-CoA。肿瘤细胞通过将酰基-CoA 合成酶直接锚定至核内写入酶——即 **GTPSCS 偶联 p300**（催化 `H3K18la`）以及 **ACSS2 偶联 GCN5**（催化 `H3K14la`/`H3K18la`）——在染色质局部微区高浓度合成并直接递送 L-乳酰-CoA，克服底物稀释瓶颈。
> 2. **AARS1/2 的“免 CoA 直接感应”策略**：AARS1（胞质，且含保守 NLS 可入核）与 AARS2（线粒体）直接识别高丰度 L-乳酸，利用 **ATP** 将其活化为高能混合酸酐 **L-乳酰-AMP**，无需 CoA 参与即可一步转移至 `p53`、`YAP`、`cGAS`、`METTL16` 等非组蛋白赖氨酸上，使细胞内高浓度乳酸得以直接转化为广泛的非组蛋白功能重编程。

### 题 3：HDAC 抑制剂在肿瘤临床应用中的“乳酸化双刃剑”风险
Vorinostat、Panobinostat 等 HDAC 抑制剂（HDACis）已获批用于临床肿瘤治疗。结合原文关于 Class I HDACs 与 Sirtuins 去乳酸化活性的实验证据，解释为何盲目使用 HDACis 可能在特定高糖酵解肿瘤中引发不良预后？

> [!success]- 参考答案与深度解析
> 1. **核内主导擦除酶属性**：Zhao 等证实，泛 Sirtuin 抑制剂烟酰胺（NAM）不影响细胞内组蛋白 L-Kla，而 **HDAC1 和 HDAC3** 是细胞核内组蛋白去乳酸化的主要执行者（HDAC3 体外去乳酸化活性甚至比 SIRT2 高数千倍）。
> 2. **反向升 Kla 的致癌风险**：当高糖酵解肿瘤接受广谱或 Class I HDACis 治疗时，虽然药物通过升高组蛋白乙酰化（Kac）发挥部分抗癌作用，但同步抑制 HDAC1–3 的去乳酸化活性会导致**组蛋白（如 H3K18la、H4K12la）及部分核内非组蛋白乳酸化反常升高**，进而可能激活致癌转录（c-Myc、LCN2）、增强 DNA 损伤修复（MRN/XRCC1）或上调耐药/免疫抑制基因（RUBCNL、ABC 转运蛋白、PD-L1），反而导致意外的不良预后。

### 题 4：肿瘤放化疗耐药中组蛋白与非组蛋白乳酸化的协同防线
请整合原文 Fig. 2d 与 Fig. 3a，列举肿瘤细胞利用乳酸化抵御**顺铂/放疗**与**贝伐珠单抗/免疫治疗（CAR-T）**的四条独立分子轴（须包含精准修饰位点与下游效应器）。

> [!success]- 参考答案与深度解析
> 1. **顺铂/电离辐射耐药（双层协同）**：① **组蛋白层**：膀胱癌中 `H3K18la` 诱导转录因子 `YBX1` 与 `YY1` 介导顺铂耐药；② **非组蛋白 DNA 修复层**：胃癌中 `NBS1-K388la` 促进 MRN 复合物组装、化疗耐药肿瘤中 `MRE11-K673la` 增强 DNA 结合促同源重组修复、GBM 中 `XRCC1-K247la` 增强与 `Importin-α` 结合促核转位修复。
> 2. **抗血管生成药（贝伐珠单抗）耐药**：CRC 中缺氧增强糖酵解 → `H3K18la` 激活 `RUBCNL` → 结合 Beclin-1 促自噬体成熟，维持肿瘤存活。
> 3. **CAR-T 与免疫治疗耐药**：① GBM 微环境 Treg 细胞中 `H3K18la` 诱导 `CCR8` 拮抗 CAR-T；② CRC 肿瘤特异性 CTL 中 `H3K18la` 激活 `circATXN7`，将 NF-κB `p65` 滞留胞质诱发 AICD；③ 巨噬细胞中 AARS2 催化 `cGAS-K131la` 抑制 cGAMP/IFN-β 削弱固有免疫；④ AML 中 `H4K5la` 直接激活 `PD-L1`。

### 题 5：非酶促 S-乳酸化与肿瘤氧化应激防御的耦合逻辑
使用 PKM2 小分子抑制剂 `sAKZ692` 抑制糖酵解下游后，为何反而触发了肿瘤细胞的抗氧化防御？请写出完整的分子传导链条并评估其对靶向糖酵解药物研发的启示。

> [!success]- 参考答案与深度解析
> 1. **分子传导链条**：`sAKZ692` 抑制 PKM2 → 上游糖酵解中间体 **`G3P` 蓄积** → 一方面 `G3P` 自发脱磷酸生成 MGO 诱发 ROS 升高；另一方面，蓄积的 `G3P` 通过非酶促共价修饰（NECM）在 **`KEAP1` 的半胱氨酸残基**上安装 **S-乳酸化（$S\text{-la}$）** → 诱导 `NRF2` 从 KEAP1 复合体解离并入核 → 激活抗氧化与促生存基因转录。
> 2. **药物研发启示**：该机制揭示了肿瘤细胞应对糖酵解中段阻断的“内置代偿回路”——单纯抑制 PKM2 可能无意间激活 KEAP1–NRF2 抗氧化轴而削弱杀伤效果；未来联合靶向糖酵解中段酶与 NRF2/抗氧化通路（或 Glo1 抑制剂）可能产生更强的合成致死效应。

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
