---
title: mTOR signalling and cellular metabolism are mutual determinants in cancer
tags:
- Literature/TumorMetabolism
- tumor-metabolism/mtor-signaling
- tumor-metabolism/amino-acid-metabolism
- tumor-metabolism/glucose-metabolism
- tumor-metabolism/nucleotide-metabolism
- tumor-metabolism/lipid-metabolism
- cancer-therapy/combination-strategy
authors:
- Dirk Mossmann
- Sujin Park
- Michael N Hall
journal: Nature Reviews. Cancer
year: 2018
doi: 10.1038/s41568-018-0074-8
status: 精读完成
related: []
collections:
- 肿瘤代谢/2. 核心代谢通路重构：营养摄取、氨基酸、脂质与核苷酸
citekey: mossmann2018MTOR
zotero-key: B9D5AH57
zotero_uri: zotero://select/library/items/B9D5AH57
published: 2018-12
---

# mTOR signalling and cellular metabolism are mutual determinants in cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/B9D5AH57)
> - **PDF 附件**：[Mossmann et al. - 2018 - mTOR signalling and cellular metabolism are mutual determinants in cancer.pdf](zotero://open-pdf/library/items/I6CGLABX)
> - **Citekey**：`@mossmann2018MTOR`

---

> [!abstract] 文献核心命题（One-Sentence Thesis）
> 瑞士巴塞尔大学 Biozentrum 的 [[迈克尔·霍尔|Michael N. Hall]] 团队系统论证：肿瘤中的 [[雷帕霉素靶蛋白|mTOR]] 信号通路与细胞代谢重编程并非单向的“上游指挥下游”关系，而是**双向决定因子（Mutual Determinants）**。一方面，mTORC1 与 mTORC2 驱动氨基酸、葡萄糖、核苷酸、脂肪酸及鞘脂代谢重编程以支撑生物质合成；另一方面，胞内代谢物（亮氨酸、精氨酸、谷氨酰胺/α-KG、SAM、天冬氨酸、丝氨酸、嘌呤核苷酸、S1P 等）的通量变化又持续反向激活并维持 mTOR 信号与致瘤性。单靶向 mTOR 或单靶向代谢通路均易触发代偿性耐药，因此将 **mTOR 抑制剂与肿瘤特异性代谢依赖靶点联合** 是实现协同抗肿瘤的关键策略。

## 1. mTOR 复合物亚基结构与上游双维感知网络

### 1.1 mTORC1 与 mTORC2 的分子组成与功能分化

[[雷帕霉素靶蛋白|mTOR]] 是一种非典型丝氨酸/苏氨酸蛋白激酶，作为细胞生长与代谢的总控中枢，负责促进合成代谢（核糖体生物发生、蛋白质、核苷酸、脂肪酸与脂质合成）并抑制分解代谢（如自噬）。mTOR 在哺乳动物细胞中组装为两个在亚基组成、上游输入、药物敏感性与下游效应均显著分化的多蛋白复合物：

| 对比维度 | [[mTOR复合物1|mTORC1]] | [[mTOR复合物2|mTORC2]] |
| :--- | :--- | :--- |
| **原文核心亚基** | mTOR、[[RAPTOR|RAPTOR]]、[[mLST8|mLST8]]（受负调控亚基 [[PRAS40|PRAS40]] 结合抑制） | mTOR、[[RICTOR|RICTOR]]、[[mSIN1|mSIN1]]（MAPKAP1）、mLST8 |
| **急性雷帕霉素敏感性** | **敏感**（但雷帕霉素类似物仅部分抑制 4E-BP1 磷酸化） | **不敏感**（长期处理部分细胞系可因复合物组装受阻而受抑 `[背景补充]`） |
| **上游激活条件** | **双信号门控**：必须同时具备营养（氨基酸等，介导溶酶体招募）与生长因子（PI3K–AKT–TSC–RHEB 轴） | **单信号充分**：仅生长因子信号（PI3K–PIP3）即可充分激活 |
| **核心激活机制** | $\text{RagA/B}^{\text{GTP}}\text{–RagC/D}^{\text{GDP}}$ 招募至溶酶体膜，与 RHEB-GTP 直接结合变构激活 | $\text{PIP}_3$ 结合 mSIN1 解除其自抑制；PI3K 促进 mTORC2 与核糖体结合 |
| **经典下游效应器** | [[核糖体蛋白S6激酶|S6K]]（激活）、[[真核翻译起始因子4E结合蛋白|4E-BP]]（抑制）→ 促翻译及直接磷酸化代谢酶 | [[蛋白激酶B|AKT]]（激活）→ 磷酸化代谢酶（HK2、ACLY）并抑制 FOXO 家族 |
| **核心代谢转录因子** | MYC、HIF-1α、SREBP1 | MYC（经抑制 FOXO1/3）、SREBP1、FOXO3/4（抑制 GS） |

> [!info] 物理/生理直觉类比：溶酶体表面的“双钥匙发射井”
> 将 mTORC1 视为合成代谢发射井的逻辑与门（AND Gate）：仅收到外界生长因子指令（**钥匙 2**）不足以启动增殖，若胞内缺乏氨基酸与碳氮原料强行开工将导致代谢崩溃。细胞通过空间隔离演化出双重安检——**营养信号（钥匙 1）** 经 Rag GTPases 将 mTORC1 拖曳至溶酶体膜表面，使其在物理空间上与受生长因子调控的 **RHEB-GTP（钥匙 2）** 相遇，方能完成变构点火。

### 1.2 生长因子、能量应激与营养（氨基酸/SAM）感知级联

1. **生长因子–PI3K–AKT–TSC–RHEB 轴**：胰岛素等生长因子结合 [[受体酪氨酸激酶|RTK]]，激活 [[磷脂酰肌醇3-激酶|PI3K]]，将 $\text{PIP}_2$ 转化为 $\text{PIP}_3$（受抑癌基因 [[PTEN|PTEN]] 拮抗）。$\text{PIP}_3$ 一方面结合 mSIN1 解除抑制以激活 mTORC2，另一方面招募 [[PDK1|PDK1]] 激活 AKT；AKT 磷酸化并抑制 [[TSC1-TSC2复合物|TSC1–TSC2]]——后者是小 GTP 酶 [[RHEB|RHEB]] 的 [[GTP酶激活蛋白|GAP]]。TSC 失活使 RHEB 维持在 **RHEB-GTP** 活性态，直接结合并激活溶酶体上的 mTORC1。
2. **能量应激–LKB1–AMPK 负调控轴**：能量匮乏（高 AMP/ATP）激活 [[肝激酶B1|LKB1]]（STK11）与 [[AMP活化蛋白激酶|AMPK]]，通过两条路径刹车 mTORC1：**激活 TSC 复合物**并**直接磷酸化抑制 RAPTOR**。
   - **关于葡萄糖–DHAP 感应**：*原文未报告*。`[背景补充]` 2020 年后续研究（Orozco et al., *Cell Metabolism*）揭示葡萄糖可通过糖酵解中间产物磷酸二羟丙酮（DHAP）在非 AMPK 依赖路径下经 GATOR1/2 激活 mTORC1；本文（2018）仅论述 LKB1–AMPK 能量应激轴。
   - **关于自噬 ULK1/TFEB 磷酸化位点**：原文在引言指出 mTOR 抑制自噬等分解代谢过程，但*未报告 ULK1/TFEB 具体调控细节*。`[背景补充]` mTORC1 通过磷酸化 ULK1（Ser757）阻断自噬体起始，并磷酸化转录因子 TFEB 使其滞留胞质以抑制溶酶体生物发生。
3. **溶酶体营养感知与 Rag GTPases 异源二聚体**：
   - **强制异源二聚体构象**：RagA 或 RagB 与 RagC 或 RagD 组成义务异源二聚体。活性态为 **$\text{RagA/B}^{\text{GTP}}\text{–RagC/D}^{\text{GDP}}$**，高亲和力结合 RAPTOR，将 mTORC1 招募至溶酶体表面。
   - **核心支架与 GEF/GAP 调控器**：[[RAGULATOR|RAGULATOR]] 与溶酶体 [[V型质子泵|v-ATPase]] 锚定 Rag 二聚体，并作为 RagA/B 的 [[鸟苷酸交换因子|GEF]]；[[GATOR1|GATOR1]] 在 [[KICSTOR|KICSTOR]] 招募下作为 RagA/B 的 GAP 灭活之；[[GATOR2|GATOR2]] 结合并抑制 GATOR1；[[FLCN|FLCN]]–FNIP1/2 复合物作为 RagC/D 的 GAP 促进其进入 GDP 活性态。
   - **⭐ 四大营养物精确感应通路**：
     - **亮氨酸（Leucine）**：经 SLC7A5 等转运体入胞后结合胞质感应器 **[[Sestrin 2|Sestrin 2]]**（并可由 [[亮氨酰-tRNA合成酶|LeuRS]] 感应），解除 Sestrin 2 对 GATOR2 的抑制；此外，亮氨酸可直接结合并变构激活 [[谷氨酸脱氢酶|GDH]]，促进 $\alpha\text{-KG}$ 生成。
     - **精氨酸（Arginine）**：经 SLC7A1 入胞后结合胞质感应器 **[[CASTOR1|CASTOR1]]**，解除其对 GATOR2 的抑制；同时，精氨酸结合溶酶体跨膜氨基酸转运体 **[[SLC38A9|SLC38A9]]**，刺激溶酶体腔内必需氨基酸（如亮氨酸）外排至胞质以进一步激活 Sestrin 2。
     - **S-腺苷甲硫氨酸（SAM）**：甲硫氨酸代谢产物 SAM 结合 **[[SAMTOR|SAMTOR]]**，阻止 SAMTOR 与 GATOR1–KICSTOR 结合，从而解除对 RagA/B 的抑制。
     - **谷氨酰胺（Glutamine）**：双轨激活——① **Rag 依赖途径**：经 [[谷氨酰胺酶|GLS]] 与 GDH 催化生成 [[α-酮戊二酸|α-KG]]，经 [[脯氨酰羟化酶|PHD]] 促进 RagB 结合 GTP；② **Rag 非依赖途径**：通过小 GTP 酶 **[[ADP-核糖基化因子1|ARF1]]** 激活 mTORC1。

![mossmann2018_fig1](../attachments/Zotero/mossmann2018MTOR/mossmann2018_fig1.webp)

**原图 Fig. 1 精讲（Activation of mTOR signalling）**：
- **左半区（营养摄取与氨基酸/SAM 感应）**：青绿色箭头示代谢物转运与通量（Arg 经 SLC7A1、Leu 经 SLC7A5、Gln 经 SLC1A5 入胞），黑色箭头示信号级联，浅红色节点为负调控因子（PTEN、LKB1、AMPK、TSC、CASTOR1、Sestrin 2、SAMTOR、GATOR1、KICSTOR），紫色节点为正调控因子（PI3K、PDK1、AKT、RHEB、GATOR2、GLS/GDH/PHD、FLCN/FNIP1/2、LeuRS、ARF1、RAGULATOR、v-ATPase、SLC38A9）。
- **右半区（RTK–PI3K–AKT 与 mTORC2/mTORC1 激活）**：直观展示 $\text{PIP}_3$ 的分叉点——向右直接结合 mSIN1 激活 mTORC2，向下经 PDK1–AKT 抑制 TSC 并释放 RHEB-GTP，在溶酶体表面与 Rag 二聚体招募来的 mTORC1 会师。

![mossmann2018_illust1_mtorc1_nutrient_sensing](../attachments/Zotero/mossmann2018MTOR/mossmann2018_illust1_mtorc1_nutrient_sensing.webp)

> [!tip] 原理插图导读（Illust 1：mTORC1 双钥匙激活与营养/能量整合感知网络）
> 本图将 Fig. 1 的分子元件按“左侧质膜生长因子/能量开关”与“右侧溶酶体营养定位钥匙”重构为空间逻辑架构，突出标注了 **钥匙 1（$\text{RagA/B}^{\text{GTP}}\cdot\text{RagC/D}^{\text{GDP}}$ 空间招募）** 与 **钥匙 2（RHEB-GTP 变构催化）** 的协同机制，并补充展示了 mTORC1 激活后的经典下游输出（S6K1、4E-BP1、ULK1 抑制自噬及脂质合成代谢）。*(严谨注：SAMTOR 在低 SAM 时结合并协同 GATOR1–KICSTOR 抑制 mTORC1，高 SAM 结合 SAMTOR 后使其从 GATOR1–KICSTOR 解离。)*

```mermaid
flowchart TD
    GF["生长因子 (如 Insulin)"] --> RTK["RTK 受体"] --> PI3K["PI3K (PIP2 → PIP3)"]
    PTEN["PTEN (负调控)"] -.抑制.-> PI3K
    PI3K --> mSIN1["PIP3 结合 mSIN1"] --> mTORC2["mTORC2 (mTOR/RICTOR/mSIN1/mLST8)"]
    PI3K --> PDK1["PDK1 → AKT"] -.抑制.-> TSC["TSC1/TSC2 (RHEB-GAP)"]
    Energy["能量应激 (LKB1 → AMPK)"] --> TSC
    Energy -.直接抑制.-> mTORC1["mTORC1 (mTOR/RAPTOR/mLST8)"]
    TSC -.抑制.-> RHEB["RHEB-GTP (钥匙2: 催化激活)"]

    Leu["亮氨酸 (SLC7A5)"] -.解除抑制.-> Sestrin2["Sestrin 2"] -.抑制.-> GATOR2["GATOR2"]
    Arg["精氨酸 (SLC7A1)"] -.解除抑制.-> CASTOR1["CASTOR1"] -.抑制.-> GATOR2
    Arg --> SLC38A9["溶酶体 SLC38A9 (外排 EAA)"] --> Leu
    SAM["SAM (甲硫氨酸代谢)"] -.解离.-> SAMTOR["SAMTOR"] --> GATOR1["GATOR1-KICSTOR (RagA/B-GAP)"]
    GATOR2 -.抑制.-> GATOR1 -.抑制.-> Rag["RagA/B-GTP · RagC/D-GDP (钥匙1: 溶酶体定位)"]
    Gln["谷氨酰胺 (SLC1A5)"] --> aKG["GLS/GDH → α-KG → PHD"] --> Rag
    Gln --> ARF1["ARF1 (Rag非依赖通路)"] --> mTORC1
    AA["氨基酸 → FLCN/FNIP1/2 (RagC/D-GAP)"] --> Rag

    Rag --> mTORC1
    RHEB --> mTORC1
```

## 2. mTOR 驱动的四大核心代谢通路重编程与反向决定闭环

![mossmann2018_illust2_mutual_determinism_loop](../attachments/Zotero/mossmann2018MTOR/mossmann2018_illust2_mutual_determinism_loop.webp)

> [!tip] 原理插图导读（Illust 2：mTOR 信号与肿瘤代谢重构的双向决定正反馈闭环）
> 本图以中央 mTORC1/mTORC2 为枢纽，将全文四大代谢板块（氨基酸、糖酵解/乳酸、核苷酸/PPP、脂肪酸/鞘脂）浓缩为四象限闭环。实线箭头代表 mTOR 对代谢酶与转运体的正向驱动，虚线箭头（带 `+` 号）代表代谢物（$\alpha\text{-KG}$、亮氨酸、丝氨酸、嘌呤核苷酸、S1P）与代谢酶（PKM2 磷酸化 PRAS40）对 mTOR 活性的**反向正反馈维持**。

### 2.1 氨基酸代谢：谷氨酰胺、精氨酸/多胺与支链氨基酸（BCAA）

> [!info] 物理/生理直觉类比：碳氮补给线的“双向阀门”
> 氨基酸在肿瘤中既是蛋白质与核苷酸的原材料（建筑砖块），又是维持 mTORC1 活性的传感器配体（开机密码）。肿瘤通过转运体上调与代谢酶重编程形成“高摄取 → 高 mTOR → 更高摄取/分解”的自放大回路，但同时暴露了特定营养缺陷（如 ASS1 缺失导致的精氨酸营养缺陷型）。

1. **谷氨酰胺代谢（Glutamine metabolism，Fig. 2a）**：
   - **摄取与代偿**：谷氨酰胺经 **SLC1A5（ASCT2）**、SLC38A1、SLC38A2、SLC38A5 入胞，为氨基酸、脂质、核苷酸提供碳氮源，并通过 [[回补反应|Anaplerosis]] 补充 TCA 循环。抑制 SLC1A5 可降低胃癌、前列腺癌、三阴性乳腺癌的 mTORC1 活性，但在骨肉瘤与宫颈癌中敲低 SLC1A5 会诱发 **SLC38A1 代偿性上调**。
   - **mTORC1/2 协同促谷氨酰胺分解**：
     - $\text{mTORC1} \rightarrow \text{S6K} \rightarrow \text{MYC 翻译}\uparrow \dashv \text{miR-23a/miR-23b} \dashv \text{GLS}$（解除对 GLS 的转录后抑制）。
     - $\text{mTORC1} \rightarrow \text{蛋白酶体降解 CREB2} \rightarrow \text{SIRT4}\downarrow$（SIRT4 通过 ADP-核糖基化抑制 GDH），从而激活 GDH。
     - $\text{mTORC2} \rightarrow \text{AKT} \dashv \text{FOXO3/FOXO4 入核} \rightarrow \text{谷氨酰胺合成酶 (GS) 表达}\downarrow$，阻止谷氨酸逆向合成为谷氨酰胺。
   - **关键化学计量式（谷氨酰胺回补 TCA 与激活 mTORC1）**：
     $$\text{Glutamine} + \text{H}_2\text{O} \xrightarrow{\text{GLS}} \text{Glutamate} + \text{NH}_4^+$$
     $$\text{Glutamate} + \text{NAD(P)}^+ + \text{H}_2\text{O} \xrightarrow{\text{GDH}} \alpha\text{-Ketoglutarate} + \text{NAD(P)H} + \text{H}^+ + \text{NH}_4^+$$
2. **精氨酸与多胺代谢（Arginine & Polyamine metabolism，Fig. 2b）**：
   - **SLC7A1 与索拉非尼耐药**：精氨酸主要经 **SLC7A1** 摄取；肝细胞癌（HCC）中负调控因子 **miR-122** 缺失导致 SLC7A1 与胞内精氨酸升高，激活 mTORC1 并诱导对多激酶抑制剂 [[索拉非尼|Sorafenib]] 耐药。
   - **尿素循环截断与 ASS1 缺失**：线粒体 [[氨基甲酰磷酸合成酶1|CPS1]] 由 $\text{NH}_3 + \text{HCO}_3^-$ 生成氨基甲酰磷酸，与鸟氨酸缩合为瓜氨酸；限速酶 **[[精氨琥珀酸合成酶1|ASS1]]** 催化瓜氨酸 + 天冬氨酸生成精氨琥珀酸，再由 ASL 裂解为精氨酸与延胡索酸。黑素瘤、RCC、HCC、GBM、SCLC、胰腺癌等常出现 **ASS1 低表达或缺失**，使其成为外源精氨酸依赖型（可被重组人精氨酸酶 **rhARG1** 或聚乙二醇化精氨酸脱亚胺酶 **ADI-PEG20** 靶向）。
   - **多胺合成**：精氨酸经胞质 ARG1 或线粒体 ARG2 裂解为尿素与鸟氨酸；限速酶 **[[鸟氨酸脱羧酶|ODC]]**（MYC 靶基因；mTORC1–4E-BP–eIF4E 促进其翻译，且 mTORC1 通过 RNA 结合蛋白 **HuR/ELAVL1** 稳定 *ODC1* mRNA）催化鸟氨酸脱羧为腐胺（Putrescine），再借助 **[[S-腺苷甲硫氨酸脱羧酶1|AMD1]]** 生成的脱羧 SAM（decSAM）依次合成亚精胺（Spermidine）与精胺（Spermine）。PTEN 缺失前列腺癌模型中 mTORC1 稳定 AMD1 前体；临床接受依维莫司治疗的患者肿瘤中 AMD1 表达显著下降。
   - **ccRCC 的组织特异性反例**：透明细胞肾癌（ccRCC）中 ASS1、ARG2、ODC 反而受抑；过表达 ASS1/ARG2 会分别耗竭胞内天冬氨酸与精氨酸，进而降低 mTORC1 活性并抑制肿瘤生长。
3. **支链氨基酸（BCAA）代谢（Fig. 2c）**：
   - **转运体与反馈代偿**：亮氨酸、异亮氨酸、缬氨酸主要经 **SLC7A5**（与胞内谷氨酰胺进行逆向交换；受 NOTCH、MYC、HIF-2α 诱导，受雷帕霉素下调）和 **SLC43A1**（前列腺癌中受雄激素受体 AR 诱导）摄取。抗雄激素治疗降低 SLC43A1 与亮氨酸水平，但会触发 **SLC7A5 代偿性上调** 重新激活 mTORC1，这解释了雷帕霉素联用抗雄激素治疗在 PTEN 缺失前列腺癌中的协同增效。
   - **⭐ BCAT1 催化方向决定 mTORC1 命运**：[[支链氨基酸转氨酶1|BCAT1]]/BCAT2 是**双向酶**（$\text{BCAAs} \rightleftharpoons \text{BCKAs}$）。在 GBM 中 BCAT1 主导分解方向（生成 BCKAs 与谷氨酸，随后经 BCKD 氧化脱羧为乙酰-CoA/琥珀酰-CoA 进入 TCA）；而在乳腺癌与慢性粒细胞白血病（CML）中，BCAT1 **逆向利用 BCKAs 与谷氨酸再生 BCAAs** 以持续激活 mTORC1！因此，==仅凭 BCAT1 高表达不足以预测 mTORC1 抑制剂疗效==。

![mossmann2018_fig2](../attachments/Zotero/mossmann2018MTOR/mossmann2018_fig2.webp)

**原图 Fig. 2 逐 Panel 精讲（mTOR-driven reprogramming of amino acid metabolism）**：
- **Panel a（谷氨酰胺代谢）**：展示 SLC1A5/SLC38A1/2/5 摄取谷氨酰胺，经 mTORC1–S6K–MYC ⊣ miR-23a/b ⊣ GLS 与 mTORC1 ⊣ CREB2 → SIRT4 ⊣ GDH 生成 $\alpha\text{-KG}$，同时 mTORC2 ⊣ FOXO3/4 → GS 阻断逆反应；底部虚线标注谷氨酰胺反向激活 mTORC1。
- **Panel b（精氨酸与多胺代谢）**：展示尿素循环（CPS1 → 瓜氨酸 → ASS1 → 精氨琥珀酸 → ASL → 精氨酸 → ARG1/2 → 鸟氨酸）与多胺分支（ODC → 腐胺 → 亚精胺 → 精胺，消耗 AMD1 提供的 decSAM），标注 mTORC1–4E-BP–eIF4E/MYC 促 ODC、mTORC1 促 AMD1、miR-122 ⊣ SLC7A1 及 HIF-1α 与 MYC 对 ASS1 启动子的拮抗调控。
- **Panel c（BCAA 代谢）**：展示 SLC7A5/SLC43A1 受 HIF-2α、MYC、NOTCH 及 mTORC1 调控，BCAAs 一方面反向激活 mTORC1，另一方面经 BCAT1/2 与 BCKD 生成乙酰-CoA/琥珀酰-CoA 燃料 TCA 循环。

### 2.2 葡萄糖代谢、PKM2 正反馈环与乳酸代谢共生

1. **葡萄糖摄取与糖酵解全线加速（Fig. 3）**：
   - mTOR 经 HIF-1α 与 MYC 上调 **GLUT1（SLC2A1）** 及糖酵解酶（HK2、PGI、PFK、ENO）。
   - **己糖激酶 2（HK2）双轨调控**：mTORC1 在前列腺癌中增强 *HK2* 翻译；mTORC2 经 AKT 磷酸化 HK2 促进其**与线粒体外膜结合**（并在 GBM 中直接提升 HK2 活性），同时 mTORC2 抑制 FOXO1/FOXO3 激活 MYC。糖酵解抑制剂 **2-脱氧葡萄糖（2-DG）**（磷酸化后抑制 HK2）在淋巴瘤细胞中与 MYC、PI3K 或 mTOR 抑制剂展现协同效应。
2. **⭐ PKM2 与 mTORC1 的三重正反馈放大器**：
   - **mTORC1 → PKM2**：mTORC1 依赖性地经 MYC 调控 hnRNP 介导的 *PKM2* mRNA 选择性剪接，且经 HIF-1α 转录诱导 PKM2；PKM2 还可作为 HIF-1α 的转录共激活因子形成前馈环。
   - **PKM2 → mTORC1（直接去抑制）**：PKM2 直接磷酸化 mTORC1 负调控亚基 **PRAS40**，促使其从 RAPTOR 解离，直接激活 mTORC1。
   - **PKM2–丝氨酸代谢反馈**：丝氨酸是 PKM2 的变构激活剂；丝氨酸耗竭时 PKM2 活性下降，上游糖酵解中间产物堆积并分流至**丝氨酸从头合成**，从而重新维持 mTORC1 活性。PKM2 抑制剂 [[紫草素|Shikonin]] 在膀胱癌与胃癌临床前模型中有效，但*截至原文发表尚未进入临床试验*。
3. **乳酸代谢共生（Metabolic Symbiosis，Box 1）**：
   - 远离血管的**缺氧肿瘤细胞**经 GLUT1 高速糖酵解（LDH 再生 $\text{NAD}^+$ 以维持糖酵解通量），并经 **MCT4** 排出大量乳酸；邻近血管的**常氧肿瘤细胞**经 **MCT1** 摄取乳酸，用于 TCA 循环产 ATP 及合成氨基酸，进而**激活 mTORC1**。
   - **治疗启示**：雷帕霉素抑制 mTORC1 会**打破代谢共生**——迫使常氧细胞改摄葡萄糖并启动糖酵解，导致远端缺氧细胞因葡萄糖耗竭而死亡。MCT1 抑制剂 **AZD-3965** 已进入前列腺癌、胃癌及 DLBCL 临床试验。

![mossmann2018_fig3](../attachments/Zotero/mossmann2018MTOR/mossmann2018_fig3.webp)

**原图 Fig. 3 精讲（mTOR controls glucose metabolism in cancer）**：
清晰描绘从 GLUT1 摄取葡萄糖经 HK2（G6P → 可分流至 PPP）、PGI（F6P）、PFK（F1,6BP）、ENO（PEP）至 PKM2（Pyruvate）和 LDH（Lactate）的主干，并在右侧标注 mTORC1/mTORC2 通过 AKT、FOXO1/3、MYC、HIF-1α 的多节点干预，以及底部 PKM2 通过**抑制 PRAS40** 和**促丝氨酸合成**反向激活 mTORC1 的正反馈环。

### 2.3 核苷酸代谢与磷酸戊糖途径（PPP）：合成需求与反向感应

1. **磷酸戊糖途径（PPP，Fig. 4）**：
   - **氧化分支**（限速酶 **G6PD**）产生核酮糖-5-磷酸与 NADPH；**非氧化分支**（**RPIA**）生成核糖-5-磷酸（R5P），经 **PRPS1/PRPS2** 转化为核苷酸骨架 **PRPP**。
   - mTORC2–AKT–HK2 提供底物 G6P；mTORC1 经 S6K 激活 HIF-1α 与 SREBP1，上调 **G6PD** 与 **RPIA** 表达。
2. **嘌呤从头合成与嘌呤水平对 mTORC1 的反向调控**：
   - 嘌呤环直接在 PRPP 上利用 Gln、Gly、Asp、**甲酰四氢叶酸（fTHF）** 与 $\text{CO}_2$ 组装生成 IMP。mTORC1（及 MEK1/2）经 MYC 与 eIF4E 诱导限速酶 **PRPS2**；mTORC1 上调线粒体 **[[MTHFD2|MTHFD2]]** 供应 fTHF 一碳单位。
   - **⭐ 反向调控机制分化**：**短期腺苷酸（Adenylate）剥夺**通过 **TSC 依赖、但 Rag 与 AMPK 非依赖** 的机制迅速抑制 mTORC1；**长期鸟苷酸（Guanylate）饥饿**同样抑制 mTORC1（具体机制*原文未阐明*）。GARFT 抑制剂 **AG2037** 在 NSCLC 移植瘤中部分通过抑制 mTORC1 发挥抑瘤作用。
   - **⚠️ 关键临床反例（Mizoribine）**：IMPDH 抑制剂 **米唑立宾（Mizoribine）** 杀伤肿瘤细胞依赖于“**缺乏鸟苷酸合成时 mTORC1 仍保持持续高活性**”所诱发的代谢崩溃/耗竭性死亡；因此在此情境下==联合 mTORC1 抑制剂反而会降低合成需求、保护肿瘤细胞，适得其反（Counterproductive）==。
3. **嘧啶从头合成与尿素循环交叉（Fig. 4）**：
   - 三功能酶 **[[CAD|CAD]]**（氨基甲酰磷酸合成酶 2-天冬氨酸转氨甲酰酶-二氢乳清酸酶）消耗 Gln、Asp、$\text{HCO}_3^-$ 与 ATP 生成二氢乳清酸（DHO），经 **DHOD** 氧化为乳清酸，再与 PRPP 缩合为 **OMP**。CAD 既是 MYC 靶基因，又被 **mTORC1–S6K 直接磷酸化**以促进寡聚化激活。
   - **关键计量式（CAD 启动步骤）**：
     $$\text{Gln} + \text{Asp} + \text{HCO}_3^- + 2\,\text{ATP} \xrightarrow{\text{CAD (S6K 磷酸化激活)}} \text{Dihydroorotate (DHO)} + \text{Glu} + 2\,\text{ADP} + 2\,\text{P}_i + \text{H}_2\text{O}$$
   - **跨通路偶联**：① *KRAS* 突变伴 *LKB1* 缺失的 NSCLC 中，mTORC1 持续激活且线粒体 **CPS1** 异常高表达，跨区室为嘧啶合成供应氨基甲酰磷酸；② **ASS1 缺失**使原本用于尿素循环的天冬氨酸（Asp）富集并分流至 CAD，既促嘧啶合成又反向激活 mTORC1；因此 ASS1 缺失 HCC 中 **ADI-PEG20 联合 5-FU** 具有显著协同作用。

![mossmann2018_fig4](../attachments/Zotero/mossmann2018MTOR/mossmann2018_fig4.webp)

**原图 Fig. 4 精讲（Rewiring of nucleotide metabolism by mTOR）**：
上部呈现 G6P 经氧化/非氧化 PPP（G6PD、RPIA → R5P → PRPS2 → PRPP）的骨架供给，左下呈现嘌呤分支（mTORC1 → MTHFD2 → fTHF → GARFT → IMP → IMPDH2 → 嘌呤核苷酸），右下呈现嘧啶分支（mTORC1 → S6K → CAD → DHO → DHOD → 乳清酸 + PRPP → OMP → 嘧啶核苷酸）。

### 2.4 脂肪酸、甘油磷脂与鞘脂代谢（Fig. 5）

1. **脂肪酸从头合成与外源摄取的双重控制**：
   - **SREBP1 主控轴**：mTORC1 与 mTORC2 均促进转录因子 **[[SREBP1|SREBP1]]** 的表达与蛋白水解成熟，进而上调 **ACLY**（柠檬酸 → 乙酰-CoA）、**ACC1**（乙酰-CoA → 丙二酰-CoA）、限速酶 **FASN**（合成棕榈酸）、**SCD1**（去饱和）以及外源脂肪酸转运体 **CD36**。
   - **三层精细机制**：① mTORC1 阻止负调控因子 **[[LIPIN1|LIPIN1]]** 进入细胞核，解除其对 SREBP1 的抑制；② mTORC1–S6K 磷酸化激活 **[[SRPK2|SRPK2]]**，增强 *FASN*、*ACLY*、*SCD1* mRNA 的剪接与稳定性；③ mTORC2–AKT 不仅促进 SREBP1 表达并抑制其降解，还**直接磷酸化激活 ACLY**（驱动 HER2+ 与 PI3K 突变乳腺癌生长）。
   - **关键化学计量式（棕榈酸从头合成总反应）**：
     $$\text{Acetyl-CoA} + 7\,\text{Malonyl-CoA} + 14\,\text{NADPH} + 14\,\text{H}^+ \xrightarrow{\text{FASN}} \text{Palmitate (C16:0)} + 7\,\text{CO}_2 + 8\,\text{CoA} + 14\,\text{NADP}^+ + 6\,\text{H}_2\text{O}$$
   - **单药局限与联合逻辑**：FASN 抑制剂（如首个口服选择性抑制剂 **TVB-2640**、以及 **EGCG**）可能被肿瘤上调 **CD36** 摄取外源脂肪酸绕过；而单用 mTOR 抑制剂又可能被 MYC、AKT 非依赖的 ACLY 磷酸化或 **ChREBP** 代偿。因此 **雷帕霉素 + FASN 抑制剂** 在乳腺癌中实现“合成与摄取”双阻断协同。
2. **甘油磷脂与鞘脂双向信号**：
   - **磷脂酰胆碱（PC）**：SREBP1 诱导 **ELOVL**（多不饱和脂肪酸延长）与限速酶 **CCTα（PCYT1A）**，mTORC1 亦直接刺激 CCTα 促膜磷脂合成。
   - **神经酰胺（Ceramide）清除**：促凋亡脂质神经酰胺可抑制 AKT 活性。在 *Pten/Tsc1* 双缺失小鼠 HCC 模型中，mTORC2 上调 **[[葡糖神经酰胺合酶|GCS]]** 将神经酰胺转化为葡糖神经酰胺以驱动成瘤（敲低 GCS 可阻断成瘤）。
   - **S1P 反向激活 mTOR**：低氧下 **SPHK1** 上调催化鞘氨醇生成 **1-磷酸鞘氨醇（S1P）**，反向激活 mTORC1/mTORC2 促增殖与迁移。SPT 抑制剂 **Myriocin**（临床前）与 SPHK2 抑制剂 **ABC294640**（胆管癌、多发性骨髓瘤、HCC 临床试验；并可降低结直肠癌 mTORC1/2 活性）正在评估中。

![mossmann2018_fig5](../attachments/Zotero/mossmann2018MTOR/mossmann2018_fig5.webp)

**原图 Fig. 5 精讲（Regulation of fatty acid and lipid metabolism）**：
上半部展示 CD36 外源摄取与柠檬酸 → ACLY → ACC1 → FASN → SCD1/ELOVL 从头合成链，左侧清晰区分 mTORC1（经 LIPIN1/SREBP1、S6K–SRPK2、CCTα）与 mTORC2（经 AKT–SREBP1、直接激活 ACLY、上调 GCS）的分工；右下角突出鞘脂代谢分叉点——神经酰胺被 GCS 清除，或经 SPHK1 转化为 S1P 并以黑色箭头反向激活 mTORC1/2。

## 3. 肿瘤微环境（TME）代谢互作与免疫逃逸（Box 1）

![mossmann2018_illust3_tme_metabolic_symbiosis](../attachments/Zotero/mossmann2018MTOR/mossmann2018_illust3_tme_metabolic_symbiosis.webp)

> [!tip] 原理插图导读（Illust 3：肿瘤微环境中的 mTOR 依赖性代谢共生与免疫逃逸网络）
> 本图将原文 Box 1 拆解为四个微环境功能区：血管旁常氧细胞与远端缺氧细胞间的**乳酸共生**（及雷帕霉素打破共生的致死机制）、胰腺导管腺癌（PDAC）中 **CAF 分泌丙氨酸** 的间质喂养，以及肿瘤细胞通过**葡萄糖抢夺、ARG1/2 耗竭精氨酸、IDO1/TDO2 产犬尿氨酸、MCT4 排乳酸**四重代谢武器压制效应 T 细胞。

1. **肿瘤相关成纤维细胞（CAFs）的丙氨酸喂养**：PDAC 中高 mTOR 活性的 CAF 分泌非必需氨基酸**丙氨酸（Alanine）**，供 PDAC 细胞燃料 TCA 循环与脂质合成，从而将宝贵的葡萄糖节省下来用于合成丝氨酸、甘氨酸与核苷酸。尽管 CAF 丙氨酸分泌是否直接由 mTOR 驱动*原文注明尚未证实*，但抑制 CAF 的高 mTOR 活性有望切断这一代谢供给链。
2. **肿瘤对 T 细胞的代谢压制与临床警示**：
   - **葡萄糖竞争**：小鼠肉瘤模型中，肿瘤细胞抢夺微环境葡萄糖维持自身 mTOR 信号与糖酵解，导致浸润 T 细胞 mTOR 信号、糖酵解及趋化因子分泌全面受抑，丧失抗肿瘤监控能力。
   - **精氨酸与色氨酸耗竭**：肿瘤分泌 ARG1/ARG2 耗竭精氨酸抑制 T 细胞；过表达 **IDO1/TDO2** 将色氨酸转化为**犬尿氨酸（Kynurenine）**——色氨酸匮乏诱发 T 细胞凋亡，而犬尿氨酸诱导免疫抑制性 Treg 表型。
   - **乳酸免疫抑制**：MCT4 排出的乳酸同时促进免疫抑制与血管生成。
   - **⚠️ 治疗窗口警示**：系统性精氨酸或葡萄糖剥夺疗法同样会损害效应 T 细胞的活化与增殖，设计代谢联合方案时必须权衡对 TME 免疫细胞的脱靶抑制。

## 4. 临床抑制剂、耐药适应性重编程与联合治疗全景（Table 1）

### 4.1 抑制剂代际演进与耐药机制

- **第一代 mTOR 抑制剂（Rapalogues：雷帕霉素、依维莫司、替西罗莫司）**：变构抑制 mTORC1，但**无法完全抑制 4E-BP1 磷酸化**，且因解除 S6K–IRS1 负反馈而导致 **mTORC2–AKT 代偿性反馈激活**，单药临床疗效有限。
- **第二代 mTOR 抑制剂（ATP 竞争性双靶抑制剂 / TORKi）**：原文提及正处于临床评估中，可同时抑制 mTORC1 与 mTORC2。但在肺鳞癌（LSCC）模型中，**长期双靶 mTOR 抑制**虽阻断糖酵解，却诱发适应性 **AKT 激活 ⊣ GSK3β → 稳定 JUN 与 MYC → 上调 GLS 与谷氨酰胺分解**，导致耐药；联用变构 GLS 抑制剂 **CB-839** 可有效逆转耐药。
- **关于第三代抑制剂 RapaLink-1**：*原文未报告*。`[背景补充]` RapaLink-1 通过化学连接体将雷帕霉素与 TORKi（MLN0128）偶联，可克服 mTOR 激酶区与 FRB 区的单点耐药突变。

![mossmann2018_illust4_drug_resistance_synergy](../attachments/Zotero/mossmann2018MTOR/mossmann2018_illust4_drug_resistance_synergy.webp)

> [!tip] 原理插图导读（Illust 4：mTOR 抑制剂耐药适应性重编程与“信号+代谢”协同联合治疗策略）
> 本图对照汇总了四大转化医学决策场景：Panel 1 揭示 Rapalogues 反馈激活与 LSCC 双靶抑制后 GSK3β–JUN/MYC–GLS 谷氨酰胺代偿（+ CB-839 破局）；Panel 2 展示 ADI-PEG20 诱发 RAS–PI3K–AKT–MYC 重表达 ASS1（+ PI3K/mTORi 或 5-FU 破局）；Panel 3 展示 FASN 阻断后的 CD36 代偿（+ 雷帕霉素双阻断）；Panel 4 重点警示 **Mizoribine 与 mTORC1 抑制剂的拮抗反例**。

```mermaid
flowchart LR
    subgraph Resistance["耐药适应性重编程回路"]
        R1["长期 mTOR 双靶抑制 (LSCC)"] --> R2["糖酵解受阻"] --> R3["适应性 AKT↑ ⊣ GSK3β"] --> R4["JUN/MYC 稳定 → GLS↑"] --> R5["代偿性谷氨酰胺分解 (耐药)"]
        A1["ADI-PEG20 (ASS1缺失瘤)"] --> A2["精氨酸耗竭"] --> A3["RAS → PI3K-AKT → MYC↑"] --> A4["竞争 HIF1α 重表达 ASS1 (耐药)"]
    end
    subgraph Synergy["精准协同破局策略"]
        R5 -.联用 CB-839 (GLSi).-> S1["阻断谷氨酰胺代偿 → 协同抑瘤"]
        A4 -.联用 PI3K/mTORi 或 5-FU.-> S2["阻断 ASS1 重表达 / 协同抑嘧啶"]
    end
```

### 4.2 原文 Table 1：靶向肿瘤代谢及联合 mTOR 抑制剂的在研临床试验全景

| 代谢通路 | 靶点 | 药物名称 | 适应证（原文 Table 1） | 联用/机制备注 |
| :--- | :--- | :--- | :--- | :--- |
| **氨基酸代谢** | GLS | **CB-839** | 乳腺癌、RCC、黑素瘤、间皮瘤等 | 变构 GLS 抑制剂 |
| **氨基酸代谢** | GLS + mTORC1 | **CB-839 + 依维莫司（Everolimus）** | 肾细胞癌（RCC） | 克服糖酵解/mTOR 抑制后的谷氨酰胺代偿 |
| **氨基酸代谢** | 精氨酸 | **rhARG1** | 急性髓系白血病（AML）、HCC、RCC、黑素瘤、前列腺癌 | 重组人精氨酸酶（裂解为尿素+鸟氨酸） |
| **氨基酸代谢** | 精氨酸 | **ADI-PEG20** | 前列腺癌、NSCLC、晚期实体瘤 | 聚乙二醇化精氨酸脱亚胺酶（转为瓜氨酸+氨） |
| **葡萄糖代谢** | MCT1 | **AZD-3965** | 前列腺癌、胃癌、弥漫大 B 细胞淋巴瘤（DLBCL） | 阻断常氧细胞摄取乳酸，破坏代谢共生 |
| **脂肪酸代谢** | FASN | **TVB-2640** | 实体恶性肿瘤、结肠癌、乳腺癌、星形细胞瘤 | 首个口服选择性 FASN 抑制剂 |
| **脂肪酸代谢** | FASN | **EGCG** | 结直肠癌 | 表没食子儿茶素没食子酸酯 |
| **鞘脂代谢** | SPHK2 | **ABC294640** | 晚期胆管癌、多发性骨髓瘤、晚期 HCC | 亦可在结直肠癌中降低 mTORC1/2 活性 |
| **糖脂联合** | 糖酵解 + 脂肪酸合成 | **二甲双胍（Metformin）+ 替西罗莫司 / 雷帕霉素** | 晚期癌症、乳腺/肺/肝/肾癌、淋巴瘤、胰腺癌 | 二甲双胍激活 AMPK 抑制 mTORC1，抑制蛋白/TCA/核苷酸合成 |

### 4.3 组织起源假说与精准分层展望

原文在结语中强调了一个极具前瞻性的肿瘤代谢范式转变：**肿瘤的“组织起源（Tissue of Origin）”往往比底层驱动突变更能决定其代谢重编程模式**（例如同为 BCAT1 高表达，GBM 走分解方向而乳腺癌/CML 走合成方向；ccRCC 反而下调 ASS1/ARG2/ODC）。同时，老药新用（二甲双胍、二氯乙酸盐 DCA、双硫仑 Disulfiram）与基于代谢特征谱（Metabolic Signatures，如 LSCC 的 mTOR 抑制剂敏感性标签）的患者分层，将是未来将“mTOR + 代谢”联合疗法推向临床成功的核心前提。

## 5. 高阶学术自测题（Self-Assessment）

1. **为什么单靠检测肿瘤中 BCAT1 的高表达水平，无法直接作为使用 mTORC1 抑制剂的生物标志物？**
> [!success]- 点击查看解析
> BCAT1 是双向转氨酶（$\text{BCAAs} \rightleftharpoons \text{BCKAs}$），其净反应方向具有高度的组织起源特异性。在胶质母细胞瘤（GBM）中，BCAT1 主导分解方向（将 BCAAs 脱氨为 BCKAs 与谷氨酸）；而在乳腺癌与 CML 中，BCAT1 逆向催化 BCKAs 与谷氨酸再生 BCAAs，从而持续激活 mTORC1。只有当 BCAT1 运行在再生 BCAA 方向时，肿瘤才依赖其维持 mTORC1 活性。

2. **简述在肺鳞癌（LSCC）中长期使用 mTORC1/mTORC2 双靶抑制剂产生耐药的分子机制及对应的联合破局方案。**
> [!success]- 点击查看解析
> 长期双靶抑制 mTOR 虽阻断了糖酵解，但会诱发适应性 AKT 激活；AKT 磷酸化并抑制 GSK3β，从而阻止转录因子 JUN 与 MYC 的降解。稳定积累的 JUN 与 MYC 上调谷氨酰胺酶（GLS）表达，启动代偿性谷氨酰胺分解以绕过糖酵解阻滞。联合使用变构 GLS 抑制剂 **CB-839** 可阻断这一适应性逃逸路径，显著抑制 PDX 肿瘤生长。

3. **同样是靶向嘌呤从头合成通路，为什么 GARFT 抑制剂（AG2037）的抑瘤效应与抑制 mTORC1 一致，而 IMPDH 抑制剂（Mizoribine）却切忌与 mTORC1 抑制剂联用？**
> [!success]- 点击查看解析
> AG2037 抑制 GARFT 导致整体嘌呤合成受阻，部分通过下调 mTORC1 活性抑制 NSCLC 移植瘤生长；而 IMPDH 抑制剂 Mizoribine 阻断鸟苷酸（GTP）合成后，其杀伤肿瘤细胞的核心机制正是利用“**mTORC1 持续高活性驱动旺盛的合成代谢需求，却缺乏鸟苷酸供应**”所引发的代谢危机与细胞死亡。若此时联用 mTORC1 抑制剂，会降低细胞的合成代谢需求，反而缓解 GTP 耗竭压力、保护肿瘤细胞，造成药效拮抗。

4. **ASS1 缺失型肿瘤在代谢上同时具有哪两个可被利用的脆弱性？使用 ADI-PEG20 单药为何容易产生耐药？**
> [!success]- 点击查看解析
> ① **外源精氨酸依赖性**：因尿素循环限速酶 ASS1 缺失，肿瘤无法内源合成精氨酸，对精氨酸耗竭剂（ADI-PEG20、rhARG1）敏感；② **天冬氨酸分流促嘧啶合成与 mTORC1 激活**：省下的天冬氨酸大量流向 CAD 促进嘧啶从头合成并提高 mTORC1 活性，因而对 5-FU 等嘧啶抑制剂与 ADI-PEG20 的联合方案敏感。单药耐药机制在于 ADI-PEG20 诱导的代谢应激会激活 RAS → PI3K–AKT 信号轴，稳定 MYC，使其在 *ASS1* 启动子上竞争性取代抑制因子 HIF-1α，导致 ASS1 反馈性重表达。

5. **雷帕霉素如何通过干扰肿瘤内的“乳酸代谢共生”导致远端缺氧肿瘤细胞死亡？**
> [!success]- 点击查看解析
> 在未受干预的肿瘤中，邻近血管的常氧肿瘤细胞经 MCT1 摄取远端缺氧细胞（MCT4 排出）产生的乳酸，用于 TCA 循环与氨基酸合成并激活 mTORC1，从而将血液供应的葡萄糖“让渡”给远端缺氧细胞。雷帕霉素抑制 mTORC1 后破坏了这一共生分工，迫使常氧细胞恢复高速葡萄糖摄取与糖酵解，截断了流向远端缺氧区域的葡萄糖供给，最终导致缺氧肿瘤细胞因葡萄糖剥夺而死亡。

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
