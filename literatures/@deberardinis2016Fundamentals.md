---
title: "Fundamentals of cancer metabolism"
tags:
  - Literature/TumorMetabolism
  - Topic/ConceptualFramework
authors:
  - "Ralph J DeBerardinis"
  - "Navdeep S Chandel"
journal: "Science Advances"
year: 2016
published: "2016-05-27"
doi: "10.1126/sciadv.1600200"
status: "精读完成"
related:
  - "[[@vanderheiden2009Understanding]]"
  - "[[@pavlova2016Emerging]]"
  - "[[@faubert2020Metabolic]]"
  - "[[@martinez-reyes2021Cancer]]"
  - "[[@pavlova2022Hallmarks]]"
  - "[[@hui2017Glucose]]"
  - "[[@bartman2023Slow]]"
collections:
  - "肿瘤代谢/1. 顶层综述与学科概念框架"
citekey: deberardinis2016Fundamentals
zotero-key: YE8ZDSS5
zotero_uri: zotero://select/library/items/YE8ZDSS5
---

# Fundamentals of cancer metabolism

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YE8ZDSS5)
> - **PDF 附件**：[DeBerardinis and Chandel - 2016 - Fundamentals of cancer metabolism.pdf](file:///C:/Users/yang/Zotero/storage/N37JWR3K/DeBerardinis%20and%20Chandel%20-%202016%20-%20Fundamentals%20of%20cancer%20metabolism.pdf)
> - **Citekey**：`@deberardinis2016Fundamentals`｜**DOI**：[10.1126/sciadv.1600200](https://doi.org/10.1126/sciadv.1600200)｜**期刊**：*Science Advances* (2016-05-27)

## 1. 核心精要与 TL;DR

> [!abstract] 核心命题（One-Sentence Takeaway）
> 肿瘤代谢绝非简单从“氧化磷酸化（OXPHOS）切换为有氧糖酵解”，而是致癌信号驱动下**生物能量（Bioenergetics）、生物合成（Biosynthesis）与氧化还原稳态（Redox balance）**三大核心需求在体内真实微环境与患者系统尺度上的协同与弹性重塑。

- **概念划界（Reprogramming vs Oncometabolites）**：作者在开篇即给出精准术语定义——**代谢重编程（Metabolic reprogramming）**指受癌基因/抑癌基因直接塑造的经典代谢通路通量增强或抑制（用于支持细胞自主生长）；而**致癌代谢物（Oncometabolites）**指由特定酶突变（如 `IDH1`/`IDH2`、`SDH`、`FH`）造成异常高浓度蓄积、并直接以“信号/表观抑制分子”驱动恶性转化的代谢物（如 `D-2HG`、琥珀酸、延胡索酸）。
- **打破“Warburg 二元开关”迷思**：利用人体原位同位素示踪数据指出，人类非小细胞肺癌（NSCLC）等实体瘤在激活高糖酵解（Glycolysis）的同时**并未关闭线粒体三羧酸循环（TCA）与 OXPHOS**，而是**糖酵解与葡萄糖氧化磷酸化并驾齐驱（双旋钮同时上调）**。
- **三大代谢约束的量化统一**：增殖细胞干重约 **60% 为蛋白质、15% 为脂质、5% 为核酸**；合成生物大分子不仅耗能（ATP），更强依赖线粒体提供的合成前体（柠檬酸、天冬氨酸）及由 PPP（戊糖磷酸途径）与一碳代谢（One-carbon metabolism）供给的还原当量 `NADPH`。
- **ROS 的“三段式阈值”与区室特异性**：适当升高的细胞内活性氧（ROS，尤其 `H2O2`）可充当第二信使促进增殖，而缺氧/失巢转移导致的过量 ROS 则触发细胞停滞或死亡；肿瘤细胞借助 NRF2、PPP 与一碳代谢来源的 `NADPH` 将 ROS 精准锁定在“促瘤而不致死”的狭窄安全窗口内。
- **靶向治疗的窗口原则**：真正有效的代谢抗癌靶点必须能区分肿瘤与高增殖正常组织（如骨髓造血干细胞、肠隐窝干细胞与活化免疫细胞）之间的**异构体/转运体依赖差异或微环境诱导脆弱性**，而非无差别封堵基础代谢。

```mermaid
flowchart TD
    S["致癌突变与生长因子 (RTK / PI3K-AKT-mTORC1 / RAS / MYC / p53 缺失)"] --> E["1. 生物能量 (Bioenergetics): 维持高 ATP/ADP 比值与 AMPK 能量应急"]
    S --> B["2. 生物合成 (Biosynthesis): 60% 蛋白 + 15% 脂质 + 5% 核酸前体与 NADPH"]
    S --> R["3. 氧化还原稳态 (Redox Balance): NRF2 / PPP / 1C 代谢动态压制致命 ROS"]
    E & B & R --> T["微环境与活体可塑性 (Hypoxia / 巨胞饮 / 自噬 / 醋酸 & BCAA 利用)"]
    T --> C["突破 Warburg 非此即彼范式: 活体糖酵解与 OXPHOS 并行上调"]
    C --> M["临床转化: 活体 13C/2H 示踪指导靶向窗口与 mIDH/代谢脆弱性干预"]
```

## 2. 领域背景与待破科学问题

- **百年“有氧糖酵解”的历史定势与局限**：自 1920 年代 Otto Warburg 发现肿瘤组织即使在氧气充足时仍将大量葡萄糖转化为乳酸并排出以来，领域长期流行一种简化叙事——“肿瘤线粒体受损，只能靠糖酵解产 ATP”。然而大量后续遗传与生物化学证据表明，绝大多数人类肿瘤保留了功能完好的线粒体，且线粒体电子传递链（ETC）与 TCA 循环对肿瘤发生不可或缺。
- **为什么不能用单一培养皿思维解释人类肿瘤**：体外培养介质普遍含有远超生理浓度的葡萄糖、谷氨酰胺与氧分压，常夸大细胞对单一营养底物或糖酵解的极端依赖。活体实体瘤处于营养、氧气与酸碱度的剧烈时空梯度中，同时存在局部缺氧坏死与血管周边富氧区域。
- **原文核心待解命题与指导原则（Box 1 精要）**：
  1. **经典代谢网络外的非经典效应**：许多代谢物（如 `D-2HG`、乙酰辅酶 A、`H2O2`）在经典产能/生物合成网络之外发挥决定性作用，直接改写信号转导与表观遗传状态。
  2. **致癌突变与组织环境共同决定代谢表型**：单一癌基因在不同组织语境或不同微环境营养配给下可呈现截然不同的代谢依赖谱。
  3. **体外模型向临床转化的关键瓶颈**：缺乏在人类真实肿瘤原位测定通量的定量工具，导致部分体外有效抑制剂（如常规环境下广谱糖酵解阻断剂）在临床中面临剧毒或旁路代偿失效。
  4. **核心科学追问**：人体原位肿瘤（In situ human tumors）究竟氧化了哪些碳源？糖酵解与 OXPHOS 如何在单瘤内时空并存？如何借助同位素示踪（`13C`/`2H`）与超极化磁共振（Hyperpolarized MRS）在患者体内实时读出代谢重编程状态？

## 3. 实验设计、代谢示踪方法原理与核心通路机制

**一、从“代谢组学静态快照”走向“同位素示踪代谢通量（MFA）”**

- **FDG-PET 与传统 MRS 的本质局限**：$^{18}\text{F}$-FDG PET 可直观显示葡萄糖摄取，磁共振波谱（MRS）和 LC-MS 代谢组学能够测出代谢物**稳态库大小（Pool size）**。但**高池容量不等于高通量**——某种代谢物积累既可能因合成加速，也可能由下游酶受阻导致滞留（例如 FH 缺失导致延胡索酸堆积）。
- **稳定同位素示踪与质量同位素异构体分布（MID）**：通过在体外培养基、动物输注或手术前患者静脉灌注 `[U-13C]`-葡萄糖、`[U-13C]`-谷氨酰胺、`[1,2-13C]`-葡萄糖或氘代底物（`2H`），质谱/NMR 检测下游产物中 `m+2`（PDH 进入 TCA）、`m+3`（丙酮酸羧化酶 PC 回补进入 OAA）、`m+5` 柠檬酸（谷氨酰胺还原羧化）等质量漂移模式，可直接定量**碳源贡献率、区室化 NADPH 生成来源及回补路径活性**。
- **人体术前稳态输注实验突破**：在清醒患者或术前临床研究方案中输注 `13C`-葡萄糖后切除肺肿瘤（NSCLC）及配对邻近肺组织对比 MID，证实人类原发性肺癌不仅高摄取葡萄糖产乳酸，同时保留并增强了经 PDH 与 PC 进入线粒体 TCA 的葡萄糖氧化通量（对应图 5）。

**二、生物能量稳态调控机制（Bioenergetics）**

- **高能量荷的维持逻辑**：活细胞须始终维持高 `ATP/ADP` 比值以在热力学上驱动大分子聚合反应。当 `ATP/ADP` 下降时，腺苷酸激酶（Adenylate kinase）迅速催化 `2 ADP <-> ATP + AMP` 生成 `AMP`，激活能量感受器 **AMPK**（受 `LKB1` 上游磷酸化与 `AMP`/`ADP` 变构保护）。
- **AMPK 在饥饿下的应急重编程**：激活后的 AMPK 通过抑制 mTORC1 与脂肪酸合成关键酶（ACC）关闭耗能的合成通路，同时促进脂肪酸氧化（FAO）、葡萄糖转运与自噬/溶酶体降解，以在实体瘤血管匮乏、营养耗竭核心区（见图 2）维持细胞存活。

**三、生物合成与细胞质/线粒体双向代谢流（Biosynthesis）**

- **合成质量配比决定碳氮双需求**：根据生物大分子组成（蛋白质约 **60%**、脂质约 **15%**、核酸约 **5%**），增殖细胞必须将部分葡萄糖在 HK2 磷酸化后分流：
  - `G6P` 进入**氧化型戊糖磷酸途径（Oxidative PPP）**经 G6PD 生成核酸骨架核糖-5-磷酸（Ribose-5-P）与细胞质 `NADPH`。
  - `F6P` 分流进入己糖胺生物合成途径（Hexosamine pathway），结合谷氨酰胺氮基生成 `UDP-GlcNAc` 支持糖基化。
  - `3-PG` 经 PHGDH 转入**丝氨酸/甘氨酸从头合成与一碳代谢（One-carbon metabolism）**（SHMT1/2、MTHFD1、MTHFD2/2L），一方面生成甲酸盐（Formate）供应嘌呤合成，另一方面贡献高比例的细胞质及线粒体 `NADPH` 并驱动 DNA/组蛋白甲基化（SAM 循环）。
- **乙酰辅酶 A（Acetyl-CoA）的双通道供应**：线粒体柠檬酸经穿梭转运至胞质后由 **ACLY** 裂解生成胞质 Acetyl-CoA（供从头脂合成与组蛋白乙酰化）；在缺氧或代谢受限条件下，肿瘤细胞则上调 **ACSS2** 直接捕获游离乙酸（Acetate）补足 Acetyl-CoA 池。
- **信号通路的直接“指令耦联”**：RTK–PI3K–AKT–mTORC1 不仅推动核糖体生成（蛋白质合成），其下游 **S6K1** 可磷酸化嘧啶从头合成限速酶 **CAD** 的 `Ser1859` 位点直接提速嘧啶组装；同时 mTORC1 抑制 Lipin-1 释放 **SREBP** 转录活性，促进脂合成程序。

**四、还原当量收支与 ROS 生理学边界（Redox Balance）**

$$
\text{ROS 稳态窗口:}\quad \text{生成通量 (致癌基因 / ETC / NOX)} \;\rightleftharpoons\; \text{清除通量 (GSH / PRX-TXN / NRF2-NADPH)}
$$

- **不同 ROS 物种的化学命运分化**：线粒体呼吸链（主要来自 Complex I 与 Complex III）漏出的电子或膜结合 NOX 产生超氧阴离子（`O2•-`），迅速被超氧化物歧化酶（SOD1/2）歧化为信号性较低毒性的过氧化氢（`H2O2`）。低-中浓度 `H2O2` 可逆氧化蛋白酪氨酸磷酸酶（如 PTEN、PTPs）的活性半胱氨酸，放大 PI3K/MAPK 增殖信号；但在游离 `Fe2+` 催化 Fenton 反应时转化成极具破坏力的羟自由基（`OH•`），导致 DNA 断裂与脂质过氧化。
- **NADPH 代谢补给体系**：维持谷胱甘肽（GSH）和硫氧还蛋白/过氧化物氧还蛋白（TXN/PRX）处于还原态的核心货币是 `NADPH`。除了 G6PD 主导的 PPP，近年发现**丝氨酸一碳代谢**（MTHFD1/2/2L）以及缺氧应激时 **AMPK**（抑制耗费 `NADPH` 的脂肪酸从头合成从而“节流”，同时促进 FAO 生成补给）构成了协同抗氧化网络。

## 4. 原文关键分类与定量/机制对比汇总

**表 1：肿瘤生物大分子干重占比与关键生物合成/信号耦合轴**

| 代谢分支/大分子类别 | 干重/功能角色 | 关键限速酶与辅助因子 | 上游致癌驱动与核心调控节点 | 原文代表性机制意义 |
| :--- | :--- | :--- | :--- | :--- |
| **蛋白质生物合成** | 增殖细胞干重约 **60%** | 氨基酸转运体、核糖体生物发生机器 | `RTK-PI3K-AKT-mTORC1`（需 EAA 协同激活） | 最大生物量消耗去向；缺营养时受 AMPK 负向关闭，经巨胞饮/自噬回收补充 |
| **脂质生物合成与乙酰化** | 增殖细胞干重约 **15%** | `ACLY`（柠檬酸裂解）、`ACSS2`（乙酸利用）、`FASN` | `mTORC1` 抑制 Lipin-1 以释放 `SREBP` 转录程序 | 同时提供膜双分子层脂肪酸原料与核内组蛋白乙酰化供体 Acetyl-CoA |
| **核苷酸与一碳代谢** | 增殖细胞干重约 **5%** | `G6PD`（OxPPP）、`PHGDH`、`SHMT1/2`、`MTHFD1/2/2L`、`CAD` | `S6K1` 磷酸化 `CAD S1859`；`MYC` 上调核苷酸合成群酶 | 提供嘌呤/嘧啶环与核糖骨架；一碳循环同时高产 `NADPH` 并维系甲基化（SAM） |
| **线粒体回补与谷氨酰胺** | 碳骨架补充与还原羧化 | `GLS`（谷氨酰胺酶）、`PC`（丙酮酸羧化酶）、`PDH`、`IDH1/2` | `MYC` 与 `mTORC1` 协同促谷氨酰胺分解 | 补充从 TCA 分流出去的天冬氨酸（嘧啶前提）与柠檬酸（脂合成前体） |
| **氧化还原防御体系** | 维系促增殖 ROS 安全窗口 | `NRF2`、`G6PD`、`MTHFD1/2/2L`、`PRX`/`TXN`/`GSH` | `KEAP1` 失活或癌基因激活上调 `NRF2`；缺糖时 `AMPK` 省 `NADPH` | 防止转化、缺氧核心区及血液失巢转移期发生 ROS 越界致死 |

**表 2：代谢重编程靶向治疗策略与临床/临床前转换前景（原文综述要点）**

| 靶向通路/靶点 | 化学阻断或干预手段 | 肿瘤敏感前提与生物标志物 | 潜在耐药/毒副作用风险及转化难点 |
| :--- | :--- | :--- | :--- |
| **门冬酰胺耗竭** | L-门冬酰胺酶（L-Asparaginase） | 缺乏门冬酰胺合成酶的急性淋巴细胞白血病（ALL） | 长期疗效确切（已上市成功范例），实体现体瘤常可内源性上调 `ASNS` 代偿 |
| **葡萄糖/糖酵解限速节点** | `HK2` 抑制剂、拟南芥式/小分子 `LDHA` 抑制剂 | 特定强糖酵解依赖模型 | 正常组织（脑、红细胞、活化的效应 T 细胞）高度依赖葡萄糖与乳酸穿梭，治疗窗窄 |
| **丝氨酸合成与一碳叶酸酶** | `PHGDH` 抑制剂、`MTHFD2` 抑制剂 | `PHGDH` 基因扩增或高依赖丝氨酸从头合成肿瘤（如部分乳腺癌/黑色素瘤） | 外源饮食丝氨酸与甘氨酸摄取可绕过 `PHGDH` 阻断；`MTHFD2` 在胚胎发育外正常成人低表达，具较好窗口 |
| **线粒体复合体 I 与乙酸代谢** | 双胍类（二甲双胍 Metformin、苯乙双胍 Phenformin）、`ACSS2` 抑制剂 | 需依赖细胞表面 `OCT` 转运体入胞（Metformin）；乏血供/低 `LKB1` 肿瘤；强乙酸利用肿瘤 | 甲双胍全身剂量受限且细胞系常用 mM 级浓度远超患者血浆 µM 浓度；`ACSS2` 对缺氧/脑转移瘤更关键 |
| **磷酸戊糖途径与高剂量促氧化** | `G6PDH` 抑制、高剂量维生素 C（经 DHA 摄取耗竭 `NADPH`/GSH） | `KRAS`/`BRAF` 突变型结直肠癌高表达 `GLUT1` 摄取 DHA | 单用抗氧化剂可能反而保护肿瘤免受 ROS 杀伤促进转移；高剂量促氧化依赖局部金属离子与转运体密度 |
| **癌突变新酶催化产物** | 突变型 `IDH1`/`IDH2` 抑制剂（抑制 `D-2HG` 生成） | 携 `IDH1/2` 错义突变的 AML 与胶质瘤患者 | 仅靶向肿瘤特异性新酶（Neomorphic enzyme），几乎不损伤正常生理酶，代表最干净治疗窗 |

## 5. 全文插图逐帧精析（正文图与机理图解）

![Fig1：调控肿瘤代谢重编程的核心致癌与生长信号网络](../attachments/Zotero/deberardinis2016Fundamentals/Fig1_Signaling_Pathways_Metabolism.png)

**图 1：调控肿瘤代谢重编程的核心致癌信号网络（Signaling pathways regulating cancer metabolism）**
- **上行生长因子与受体信号轴**：外部生长因子激活膜受体酪氨酸激酶（RTKs），经 `PI3K -> AKT -> mTORC1` 级联放大。`AKT` 与 `HIF-1`、`MYC`（`Ras -> Myc`）协同促进 **Glycolysis**，而抑癌蛋白 **p53** 直接抑制过度糖酵解。
- **营养感知与合成总控枢纽 `mTORC1`**：整合了细胞外必需氨基酸（Essential amino acids）信号与上游 AKT 磷酸化信号，直接驱动三路并行输出——激活 `SREBP` 推动 **Lipid synthesis**，上调核糖体翻译推进 **Protein synthesis**，并直接促进 **Nucleotide biosynthesis**。
- **碳氮分流与表观耦联总图**：葡萄糖进入糖酵解经 `G6P -> PPP -> NADPH`，经 `3-PG -> Serine -> One-carbon metabolism` 同时输出 `NADPH`、**Methylation** 与 **Nucleotide biosynthesis**；胞外乙酸（Acetate）与线粒体排出的柠檬酸（Citrate）共同汇聚至胞质 `Acetyl-CoA`，分流向脂合成与 **Acetylation**；线粒体通过 `Myc` 和 `mTORC1` 增强的 **Glutaminolysis** 补充 `α-KG`，同时借助草酰乙酸（Oxaloacetate）转运输出供给核苷酸，而呼吸链适度产生的 `ROS` 可反过来稳定 `HIF-1` 正反馈加固糖酵解。

![Fig2：实体瘤营养充裕 vs 营养匮乏状态下的代谢可塑性切换](../attachments/Zotero/deberardinis2016Fundamentals/Fig2_Metabolic_Pathways_Nutrient_Status.png)

**图 2：实体瘤进展过程中微环境营养梯度诱导的代谢分室与可塑性（Nutrient-replete vs nutrient-deprived metabolism）**
- **右上与左上单细胞对照图**：
  - **左上粉色细胞（Nutrient-replete conditions，营养充裕微环境）**：代表紧邻血管区域的增殖癌细胞，以高摄取的 **Glucose** 和 **Glutamine** 为双主力底物，驱动高通量糖酵解排乳酸、TCA 输出柠檬酸供给脂质合成，并输出草酰乙酸驱动核苷酸合成以实现快速分裂。
  - **右上蓝色细胞（Nutrient-deprived conditions，营养匮乏/缺氧区）**：代表远离微血管的实体瘤内部细胞，由于外部单糖、谷氨酰胺不足触发 **AMPK**，转而激活动用替代能量与应急回收通道——通过 **Fatty acid oxidation**（FAO）与 **Acetate** 产生 Acetyl-CoA，依赖 **Macropinocytosis**（巨胞饮）与 **Autophagy**（自噬）回收蛋白质生成谷氨酰胺入 TCA，并裂解支链氨基酸（**BCAAs**）经 Succinyl-CoA 补足三羧酸循环维持线粒体 ATP 与生存。
- **底部肿瘤空间演化进程箭头（Solid tumor progression）**：清晰描绘了从早期上皮增生（Hyperplasia，全员营养尚可）-> 新生血管招募阶段（Blood vessel recruitment，深处已出现蓝色低氧核心 cell）-> 致密低氧核心与基底膜浸润阶段（Dense hypoxic core formation & Basement membrane invasion），揭示了**同一肿瘤内部同时并存截然不同代谢表型的空间本质**。

![Fig3：促进增殖的细胞质-线粒体跨区室生物合成精密图谱](../attachments/Zotero/deberardinis2016Fundamentals/Fig3_Anabolic_Pathways_Growth.png)

**图 3：支持肿瘤生长的精细分解-合成耦联图（Anabolic pathways that promote growth）**
- **糖酵解分支的精准定域**：葡萄糖经 `HK2` 生成 G6P 后，一条由 `G6PD` 催化入氧化型 PPP（产生 `NADPH` 和 `Ribose-5-phosphate`），`F6P` 则分叉为非氧化型 PPP（共同汇入核苷酸）和需谷氨酰胺供氮的己糖胺途径（**Glycosylation**）；糖酵解中段 `Glyceraldehyde-3-phosphate` 一路经 `Glycerol-3-phosphate` 支持脂质甘油骨架，另一路经 `GAPDH`（`NAD+ -> NADH`）下探至 `3-phosphoglycerate` 与 `Pyruvate -> Lactate`（由 `LDH` 再生 `NAD+`）。
- **胞质-线粒体双向一碳穿梭环路**：`3-PG` 在胞质经 `PHGDH` 转为 Serine，随后在胞质（`SHMT1` -> `MTHFD1`）及线粒体（`SHMT2` -> `MTHFD2/2L`）并行推进 `THF <-> 5,10-CH2=THF <-> Formate` 反应；图明确标出 **MTHFD1 与 MTHFD2/2L 均产生 `NADPH`**，线粒体产生的甲酸穿过双层膜出胞供应核苷酸组装，同时线粒体内生成的天冬氨酸输出供嘌呤/嘧啶环构建。
- **线粒体双入口与乙酰辅酶 A/氧化还原耦联**：丙酮酸进入线粒体后既可经 **PDH** 转为 Acetyl-CoA 缩合成柠檬酸，也可经 **PC**（丙酮酸羧化酶）直接回补草酰乙酸；柠檬酸既可在线粒体经 **IDH2** 或胞质 **IDH1** 产生 `NADPH`，也可由 **ACLY** 裂解与胞外乙酸经 **ACSS2** 共同注入乙酰辅酶 A 池。下方呼吸链 **I–V 复合物** 呈现电子流（`e-`）经 `III` 到 `IV` 还原 `O2 -> H2O`、复合体 `V` 产 ATP，同时标注 `I`/`III` 复合体向胞质释放的 **`H2O2` 发挥促增殖 Redox signaling 效应**。

![Fig4：肿瘤演化三阶段的氧化还原平衡动态窗口](../attachments/Zotero/deberardinis2016Fundamentals/Fig4_Redox_Balance_ROS_NADPH.png)

**图 4：肿瘤恶性演化中的 ROS 产生与清除动态对抗模型（Cancer cells maintain redox balance）**
- **上段物理演进与下段 ROS 浓度区间柱状标尺一一对齐**：标尺纵轴由下至上划分出 **Cytostatic（细胞停滞）-> Proliferation/Survival（促增殖/存活）-> Cytotoxic（细胞毒性死亡）**三大生物学阈值区间。
- **阶段一（Hyperplasia，早期增生）**：ROS 主要由致癌基因激活与 `p53` 缺失驱动（ROS generators），此时依赖 **NRF2** 与 **PPP-NADPH** 上调进行平衡（ROS scavengers），将稳态 ROS 锚定于最适 **Proliferation** 区间。
- **阶段二（Angiogenesis & Dense hypoxic core，缺氧重构）**：血管匮乏引发缺氧与低糖诱导剧烈线粒体 ROS 爆发；肿瘤额外调动 **One carbon: NADPH** 与 **AMPK: NADPH** 与 `NRF2` 联合稳控，确保核心细胞进入 **Survival** 阈值下生存而不崩溃。
- **阶段三（Basement membrane invasion & Metastasis，转移级联）**：进入血流的循环肿瘤细胞遭受失巢（Loss of matrix attachment）与高氧血液环境（Oxidizing environment of blood）的极端氧化攻击；存活转移菌落强依赖 **One carbon: NADPH** 补给，否则迅速越界进入顶部蓝区 **Cytotoxic** 死亡（该图预测与 2015 年同期及 2020 年转移研究 `[[@piskounova2015Oxidative]]` 形成完整印证）。

![Fig5：打破“二元对立”——人类活体肿瘤中糖酵解与氧化磷酸化同时上调的实证模型](../attachments/Zotero/deberardinis2016Fundamentals/Fig5_Glycolysis_vs_OXPHOS.png)

**图 5：糖酵解与氧化磷酸化关系的范式更新（Glycolysis vs Oxidative phosphorylation）**
- **Panel A（传统单一开关拨盘，Single-dial switch model）**：面板左侧为一个非此即彼的单旋钮开关，当指针拨向红色 **Glycolysis** 时，蓝色 **OxPhos** 被动熄灭；右侧细胞图中葡萄糖向乳酸的转化激活（红色），而经 `PC`/`PDH` 入线粒体 TCA 与氧化磷酸化完全失活（蓝色）——这正是对 Warburg 假说的经典教条化简化理解。
- **Panel B（现代双独立增益旋钮模型，Dual-dial human in vivo model）**：左侧出现两个完全独立旋转至 `+` 高档位的旋钮——**Glycolysis (+)** 与 **OxPhos (+)** 同为红色激活态；右侧细胞图中不仅 `Glucose -> Pyruvate -> Lactate` 旺盛，而且丙酮酸经 `PC` 和 `PDH` 进入 **TCA cycle** 与 **Oxidative phosphorylation** 同样全面呈现红色激活！这一基于临床人类 NSCLC 同位素示踪提炼出的图谱彻底澄清：**糖酵解高通量与线粒体有氧氧化在人体活体肿瘤中不但不互斥，反而协同高转**。

## 6. 学术贡献（优点）与方法/结论局限性（缺点）辩证剖析

| 评价维度 | 突出学术贡献与创新洞见（优点） | 方法局限、适用边界与审慎 critique（缺点/注意） |
| :--- | :--- | :--- |
| **理论概念建树** | 将此前碎片化的肿瘤代谢论文精准归笼到“能量-合成-氧化还原”三大动力学支柱，明确区分了受癌信号驱动的 **Metabolic reprogramming** 与基因突变新酶产物驱动的 **Oncometabolites**，奠定高年级教科书级概念清晰度。 | 作为 2016 年综述框架，尚未系统展开后续崛起的关键方向，例如细胞死亡新模态（铜死亡/铁死亡/双硫死亡）、蛋白质翻译后乳酸化的非酶/酶促调控（`[[@zhang2019Metabolic]]`、`[[@zong2024AlanyltRNA]]`）及外周宿主全身恶病质循环对肿瘤的塑造（详见 `[[@pavlova2022Hallmarks]]` 与 `[[@fendt2024100]]`）。 |
| **破除传统教条** | 明确以人体肿瘤 `13C` 示踪数据提出图 5 的“双旋钮并激活模型”，强力修正“肿瘤必丧失线粒体功能”的误读，引导研究者重视人类真实组织内呼吸链和回补通量的不可或缺性。 | 文中关于生物大分子干重占比（60% 蛋白/15% 脂质/5% 核酸）及体外培养 MFA 定量主要反映“快速增殖状态下的平均碳流需求”；而在真正在患者体内慢增殖、高基质比例（如 PDAC 中成纤维细胞占多数）或实体瘤不同克隆间，肿瘤细胞实际平均增殖率远低于体外培养细胞系，**块状（Bulk）同位素测定容易混淆肿瘤上皮细胞与间质/免疫细胞的贡献**。 |
| **代谢空间与转化视野** | 敏锐指出实体瘤内血管远近梯度造成了增殖富氧区与巨胞饮/自噬/FAO/BCAA 应急区共存（图 2），同时深刻讨论了体外超生理葡萄糖/谷氨酰胺、大剂量二甲双胍（毫摩尔 vs 患者微摩尔血药浓度）导致的临床脱节根因。 | 当时免疫微环境单细胞代谢分配机制尚处于萌芽期，且 2016 年尚未有后来（如 `[[@reinfeld2021Cellprogrammed]]` 与 `[[@bartman2023Slow]]`）建立的分选细胞示踪或重水全谱蛋白周转通量方法，因此文中提出的“TME 竞争与人体低速三羧酸周转精确速率”当时仍停留在定性模型阶段。 |

## 7. 跨文献学术演化链条与双语核心术语表

- **学术脉络定位**：
  - 承接上游 [[@vanderheiden2009Understanding]] 对“糖酵解为生物合成提供碳架”的经典奠基，并与同年发表的 [[@pavlova2016Emerging]] 形成“双子星”配合（[[@deberardinis2016Fundamentals]] 侧重**生物物理化学三需求 + 体内同位素示踪与人体肿瘤氧化还原平衡**；[[@pavlova2016Emerging]] 则以**细胞营养摄入至微环境影响六大表型特征**梳理分子机制）。
  - 直接启发其后 2020–2024 年的范式深化：[[@faubert2020Metabolic]] 与 [[@martinez-reyes2021Cancer]] 将“人类原位通量非单一性”进一步扩展至微环境细胞互作、非经典酶核功能与转移级联适应；而 [[@bartman2023Slow]] 用实测 TCA 周转通量量化验证了实体瘤体内 ATP 产生流与体外培养的巨大背离；[[@fendt2024100]] 百年回顾中则高度肯定了本文图 5 打破糖酵解/线粒体互斥谬误对整个领域研究转向（低通量、抗氧化和代谢信号）的历史推动作用。

**表 3：双语核心术语对照表**

| 英文原词（原文/领域标准） | 简体中文规范译名 | 核心概念边界与说明 |
| :--- | :--- | :--- |
| Metabolic reprogramming | 代谢重编程 | 由致癌基因/抑癌基因变异直接调控的生理性营养吸收与通路通量重塑 |
| Oncometabolite | 致癌代谢物 | 由遗传酶突变直接导致异常蓄积，并主动驱动恶性转化的代谢物（如 `D-2HG`） |
| Bioenergetics / Biosynthesis / Redox balance | 生物能量学 / 生物合成 / 氧化还原稳态 | 本综述概括驱动肿瘤代谢重塑的三大底物转化根本生物学目标 |
| Isotope tracing / Metabolic flux analysis (MFA) | 稳定同位素示踪 / 代谢通量分析 | 通过 `13C`/`2H` 标记底物测定产物质谱异构体分布，真正定量反应流速与支路分配 |
| Anaplerosis | 回补反应（补缺反应） | 向被生物合成抽离中间产物的 TCA 循环补充碳架的反应（如 `PC` 将丙酮酸转为 OAA、谷氨酰胺补 `α-KG`） |
| One-carbon metabolism | 一碳代谢（叶酸循环偶联丝氨酸分解） | 介导核苷酸嘌呤环构建、线粒体/胞质 `NADPH` 再生及 `SAM` 甲基化供体生成的枢纽网络 |

## 8. 主动回忆自测题（含折叠解析）

> [!question] Q1：为什么不能仅靠代谢组学测得的某代谢物“含量（Pool size）升高”，就断定对应代谢通路处于激活状态？需要何种技术加以甄别？
> 请对比稳态浓度检测与同位素标记动力学追踪在解读“上游加速”与“下游阻断”上的根本差异。
>
> [!success]- 点击展开参考答案与机制解析
> - **核心辨析**：稳态代谢组学（LC-MS 或传统 MRS）只能测量特定时间点某种代谢物的绝对/相对**稳态库容量（Pool size）**。代谢物蓄积既可以由上游合成速率增加所致（通路激活），同样也可以因下游消费酶失活或受抑制造成代谢物流“交通堵塞”（如 `SDH`/`FH` 功能缺失导致的琥珀酸、延胡索酸堆积）。
> - **甄别方法**：必须采用**稳定同位素示踪与代谢通量分析（MFA）**（例如输入 `[U-13C]`-葡萄糖或 `[1,2-13C]`-葡萄糖、氘代底物），测定时间分辨的下游产物标记动力学及质谱质量同位素异构体分布（MID，如区分 `m+2` 柠檬酸代表的 `PDH` 流向与 `m+3` 柠檬酸代表的 `PC` 回补流向），方可真正读出酶促净流速及各支路相对贡献比例。

> [!question] Q2：如何理解人类非小细胞肺癌（NSCLC）体内示踪所揭示的“双旋钮”模型（图 5B）？为何这与传统理解的“Warburg 效应”似乎矛盾却并行不悖？
> 请从体外超生理培养条件假象、线粒体在合成代谢中的不可替代性两个角度阐述。
>
> [!success]- 点击展开参考答案与机制解析
> - **核心机制**：图 5A 展示的传统简化观点认为肿瘤就像一个单一拨盘开关——开启高糖酵解（红）必然同步关闭线粒体 OXPHOS（蓝）；但人体 NSCLC 术前 `[U-13C]`-葡萄糖稳态输注揭示，肿瘤不但高摄取葡萄糖产生大量乳酸，还**同时强化了葡萄糖通过 `PDH` 与 `PC` 进入线粒体 TCA 循环及氧化磷酸化的通量**（即图 5B 中两个 `+` 旋钮并行调大）。
> - **核心原因**：一方面，体外极高营养/超常氧气和单一化培养环境掩盖了肿瘤在体内的营养受限适应；另一方面，即便在有氧糖酵解活跃的增殖期，肿瘤仍极度依赖线粒体提供**天冬氨酸**（核苷酸合成原料）、**柠檬酸**（经 `ACLY` 转胞质脂质前体）以及维持生物能量荷和特定呼吸链功能（如维持辅酶 Q/电子受体再循环），因而绝不能将线粒体简单视为“受损废弃器官”。

> [!question] Q3：实体瘤核心区与血供充足外周区在营养摄取、细胞质-线粒体乙酰辅酶 A 供应以及 AMPK 角色上有何分工分化？（对应图 2 与图 3）
> 请具体说明肿瘤处于营养匮乏时调用的替代碳/氮源及酶靶点。
>
> [!success]- 点击展开参考答案与机制解析
> - **外周血供丰富区（营养充裕）**：依托高通量葡萄糖和谷氨酰胺输入支撑活跃蛋白/脂质/核苷酸合成，胞质 `Acetyl-CoA` 主要经由“葡萄糖/谷氨酰胺入线粒体生成柠檬酸 -> 穿梭出胞由 `ACLY` 裂解”路径供给。
> - **肿瘤深层低血管/缺氧区（营养匮乏）**：微环境葡萄糖和谷氨酰胺严重稀缺激活能量卫士 **AMPK**：① 一面下调 mTORC1 与 ACC 抑制耗能及耗费 `NADPH` 的从头脂肪酸合成（为氧化应急**节省 `NADPH`**）；② 另一面激发 **脂肪酸氧化（FAO）**、**自噬（Autophagy）** 与 **巨胞饮（Macropinocytosis）** 吞噬分解胞外大分子以补给谷氨酰胺，同时动员 **支链氨基酸（BCAAs）** 经 `Succinyl-CoA` 回补 TCA，并借 **ACSS2** 捕获细胞外游离乙酸（Acetate）直接合成乙酰辅酶 A 维持脂膜和表观修饰。

> [!question] Q4：在肿瘤细胞对抗 ROS 的三段式演变模型中（图 4），除经典 G6PD-PPP 外，肿瘤还依赖于哪两条关键补给或“省流”途径生成或保留 NADPH？为何转移肿瘤细胞对此极度脆弱？
> 请结合一碳代谢关键酶及血液微环境压力回答。
>
> [!success]- 点击展开参考答案与机制解析
> - **除 PPP 外的两大 `NADPH` 维持支柱**：① **丝氨酸-甘氨酸一碳代谢途径**，尤其 `SHMT1/MTHFD1`（胞质）与 `SHMT2/MTHFD2/2L`（线粒体）驱动叶酸循环同步生成大量区室特异性 `NADPH`；② **AMPK 活化的省流策略**（在低糖应激下抑制耗费大量 `NADPH` 的脂肪酸从头合成，将稀缺的 `NADPH` 保全给 GSH 与 PRX/TXN 抗氧化还原系统）。
> - **转移瓶颈机制**：原发灶基底膜浸润后的循环肿瘤细胞失去细胞外基质黏附（Loss of matrix attachment），并暴露于血液远高于实体瘤核心的高氧强氧化环境中，引发剧烈 ROS 飙升；只有高度调动一碳代谢等途径补充 `NADPH` 的克隆才能避免跃入顶部 **Cytotoxic（致死）** 阈值区，进而成功在远端器官定植。

> [!question] Q5：从体外实验室转化至人体真实癌症患者时，为什么很多直接靶向核心代谢酶（如广谱封闭葡萄糖摄取、或高浓度二甲双胍处理）在临床试验中遭遇重大挫败？哪些靶点真正拥有“治疗窗口”？
> 请依据原文表 2 与正文讨论举例对比。
>
> [!success]- 点击展开参考答案与机制解析
> - **挫败两大主因**：① **毒理窗口过窄与生理重叠**：正常人体的脑、红细胞、增殖肠隐窝细胞及执行抗瘤免疫的效应 T 细胞同样高频依赖葡萄糖分解与核心酶通路，全身强封堵极易造成严重不可耐受毒性；② **体外剂量与条件失真**：常规体外细胞培养用 `5–10 mM` 级别二甲双胍才能杀伤癌细胞，但人体安全给药稳态血浆浓度仅在 `µM` 级水平，同时受体内特定组织 `OCT` 转运体表达与高替代养分（丝氨酸、乙酸等）补救制约。
> - **理想治疗窗口示范**：① **肿瘤新生突变酶**：如突变的 `IDH1`/`IDH2`（几乎仅在携特定突变瘤株产生致癌代谢物 `D-2HG`，不扰动正常野生型酶，安全性极高）；② **微环境/基因型诱导合成脆弱性或成人低表达亚型**：如缺乏门冬酰胺合成酶的 ALL 患者使用 L-门冬酰胺酶，或在成人中几乎不表达而胚胎/肿瘤特异性高表达的一碳线粒体酶 `MTHFD2`。

## 9. PDF 高亮批注同步区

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
