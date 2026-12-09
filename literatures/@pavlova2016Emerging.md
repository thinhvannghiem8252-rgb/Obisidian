---
title: "The Emerging Hallmarks of Cancer Metabolism"
tags:
  - Literature/TumorMetabolism
  - Topic/ConceptualFramework
authors:
  - "Natalya N Pavlova"
  - "Craig B Thompson"
journal: "Cell Metabolism"
year: 2016
published: "2016-01-12"
doi: "10.1016/j.cmet.2015.12.006"
status: "精读完成"
related:
  - "[[@vanderheiden2009Understanding]]"
  - "[[@deberardinis2016Fundamentals]]"
  - "[[@martinez-reyes2021Cancer]]"
  - "[[@pavlova2022Hallmarks]]"
  - "[[@commisso2013Macropinocytosis]]"
  - "[[@dang2009Cancerassociated]]"
  - "[[@chang2015Metabolic]]"
collections:
  - "肿瘤代谢/1. 顶层综述与学科概念框架"
citekey: pavlova2016Emerging
zotero-key: Y5L5MHRC
zotero_uri: zotero://select/library/items/Y5L5MHRC
---

# The Emerging Hallmarks of Cancer Metabolism

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Y5L5MHRC)
> - **PDF 附件**：[Pavlova and Thompson - 2016 - The Emerging Hallmarks of Cancer Metabolism.pdf](file:///C:/Users/yang/Zotero/storage/Y4UBGDEP/Pavlova%20and%20Thompson%20-%202016%20-%20The%20Emerging%20Hallmarks%20of%20Cancer%20Metabolism.pdf)
> - **Citekey**：`@pavlova2016Emerging`｜**DOI**：[10.1016/j.cmet.2015.12.006](https://doi.org/10.1016/j.cmet.2015.12.006)｜**期刊**：*Cell Metabolism* (2016-01-12)

## 1. 核心精要与 TL;DR

> [!abstract] 核心命题（One-Sentence Takeaway）
> 肿瘤细胞并非盲目“消耗更多葡萄糖产酸”，而是依据致癌基因指令系统性整合出**“六大肿瘤代谢新兴特征（Six Emerging Hallmarks）”**，从营养摄取自由化、机会性大分子捕食，到碳氮内部分配重塑，再到利用代谢物外溢改造表观遗传与微环境生态位，完成对贫瘠局部环境的生存反制。

- **三层架构统领六大特征（图 1）**：Pavlova 与 Thompson 按空间因果链条将复杂的代谢表型抽象为三个逻辑层级：
  - **第一层（致癌信号指令的营养跨膜输入）**：① **葡萄糖与氨基酸的去调控摄取**；② **营养匮乏时的机会性获取机制（巨胞饮、胞噬与溶脂磷脂回收）**。
  - **第二层（胞内生物合成中心重组）**：③ **利用糖酵解/TCA 循环中间体支撑生物合成与还原力（NADPH/NAD+ 平衡）**；④ **剧增的氮源需求（谷氨酰胺、非必需氨基酸与精氨酸代谢重组）**。
  - **第三层（代谢产物反向重塑细胞命运与生态环境）**：⑤ **代谢物驱动的表观遗传与基因调控**；⑥ **肿瘤微环境（TME）细胞间的互作与免疫逃逸调控**。
- **营养输入端的新视野**：除经典的 GLUT1/HK2、ASCT2/SN2 和 LAT1 转运体外，KRAS 与 c-Src 突变驱动的**巨胞饮（Macropinocytosis）**、吞噬邻近活细胞（**Entosis**）及凋亡残骸使癌细胞脱离单纯对游离单分子底物的依赖，转为直接“拆解胞外蛋白与坏死碎片”。
- **对氮源（Nitrogen）的独立强调**：增殖不但消耗碳骨架，更需要携带多枚氮原子的谷氨酰胺、天冬氨酸与精氨酸，由 **c-Myc**、**S6K1/MAPK–CAD**、**PRPS2** 与突变 **p53** 共同拉升嘌呤/嘧啶合成及多胺途径（图 5）。
- **代谢与染色质的直接共价偶联**：乙酰辅酶 A（HAT）、`SAM/SAH` 比值（HMT/DNMT）、`FAD`（LSD1）、`NAD+`（Sirtuins）以及 `α-KG`（JHDM 与 TET1/2）把核心碳循环状态直接编码到组蛋白和 DNA 化学修饰上；而 `FH`/`SDH`/`IDH1/2` 突变蓄积的反竞争性抑制物则精准“冻住”分化程序。

```mermaid
flowchart TB
    L1["第一层: 致癌信号接管营养输入"] --> H1["特征 1: 葡萄糖与氨基酸去调控摄取 (RTK-PI3K-Akt / Myc / GLUT1 / ASCT2-LAT1)"]
    L1 --> H2["特征 2: 机会性营养获取 (KRAS-c-Src 巨胞饮蛋白 / 胞噬 Entosis / 凋亡体 / LPL 回收)"]
    H1 & H2 --> L2["第二层: 胞内碳氮代谢通量重新分配"]
    L2 --> H3["特征 3: 糖酵解与 TCA 中间体分流用于生物合成与 NADPH/NAD+ 平衡"]
    L2 --> H4["特征 4: 氮需求激增 (谷氨酰胺双酰胺氮 / CAD / PRPS2 / ARG1-ODC 多胺合成)"]
    H3 & H4 --> L3["第三层: 代谢产物驱动基因调控与微环境生态位塑形"]
    L3 --> H5["特征 5: 代谢物驱动的表观基因调控 (Acetyl-CoA / SAM / NAD+ / α-KG vs 2-HG-琥珀酸-延胡索酸)"]
    L3 --> H6["特征 6: 微环境代谢互作与免疫抑制 (CAIX-MCT1 酸化重塑 / IDO1-TDO2 色氨酸耗竭-Kyn-AhR)"]
```

## 2. 领域背景与待破科学问题

- **为何亟须比“Warburg 效应”更系统化的癌症代谢分类法**：2000–2011 年 Hanahan & Weinberg 提出的《癌症标志》将代谢异常初步纳入视野，但早期讨论大多停留在“高糖摄取、产乳酸及少数 TCA 酶突变”。Pavlova & Thompson 在 2016 年指出，正如大多数临床肿瘤并不需要同时激活每一个信号分支，单一肿瘤往往组合式地呈现出六大代谢特征中的若干项——急需一套统一框架以便按特定营养依赖对患者进行**功能分型与精准靶向**。
- **核心概念跃迁——“自主失控摄取”与“营养匮乏适应”并行**：正常哺乳动物静息细胞即便暴露于富含营养的血液中，仍严格依赖细胞外生长因子（RTK 信号）授权才打开转运体摄取葡萄糖和氨基酸；癌基因激活则解除了此“门禁”，使得即便脱离增殖提示依然持续掠夺底物。但随肿瘤增长超出局部血管供应能力，微环境会迅速陷入低葡萄糖、低谷氨酰胺和低氧状态，这就倒逼癌细胞启用第二类进化保留的“应急拾荒”通路（特征 2）。
- **原文尾段前瞻性未解科学问题（Remaining Questions）**：作者专门列出四大长期悬而未决的前沿问题（后文及 2022 更新版多予以进一步追踪）：
  1. 其他重要生源元素（如**硫/硫化氢 H2S**、**胆碱/甜菜碱**及微量金属与抗氧化辅酶如**抗坏血酸/铜离子**）在肿瘤代谢重塑中承担何种独特功能？
  2. 肠道与瘤内**共生微生物群落（Microbiota）**如何以代谢对话方式塑造宿主抗肿瘤免疫和药敏反应？
  3. 随着个体在**正常发育、生理衰老、饮食限制与局部缺血应激**过程中细胞身份转换，肿瘤是如何劫持这类本来属于生理修复程序的代谢模块？
  4. **单肿瘤患者应如何结合临床代谢分类指标**（而非单纯基于原发解剖位置）选择联合代谢疗法？

## 3. 核心框架、代谢通路重塑与调控逻辑

**特征 1 & 2：葡萄糖/氨基酸去调控输入与大分子“拾荒”替代**

- **信号驱动的门禁失灵**：RTK 激活 PI3K–Akt 后直接驱动两级正反馈——既将胞内囊泡中的 `GLUT1` 转位至细胞膜表面，又协同 `HIF1` 转录增强 `GLUT1` 与 `HK2` 表达以锁住胞内磷酸化葡萄糖（图 2）。此外，脱离基底膜（ECM 脱离）会抑制 PI3K，引发葡萄糖摄取枯竭和氧化应激，而激活 ERBB2 等信号可帮助脱离基质细胞“越权”维系存活。
- **谷氨酰胺-必需氨基酸交换门控**：`c-Myc` 直接激活中性氨基酸/谷氨酰胺转运体 `ASCT2`（SLC1A5）和 `SN2`（SLC38A5）及 `GLS1`、`PRPS2`、`CAD` 表达（Rb 则负向拮抗 `ASCT2/SN2`）；胞内高浓度的谷氨酰胺通过反向转运体 **LAT1**（SLC7A5/SLC3A2 异源二聚体）以“1:1 交换”换入亮氨酸等**必需氨基酸（EAA）**，进而激活 mTORC1。
- **营养匮乏区的 4 种非常规掠夺通路（图 3）**：
  1. **巨胞饮（Macropinocytosis）**：由突变型 `KRAS` 与 `c-Src` 驱动质膜波纹内吞形成大泡（Macropinosome, MPS），将胞外血清白蛋白（Albumin）等完整蛋白运至溶酶体（Lys）消化为游离氨基酸；
  2. **活细胞吞噬（Entosis）**：同样受 `KRAS^mut` 推进，直接吞食并消化邻近完整活细胞；
  3. **凋亡体吞噬（Phagocytosis of apoptotic bodies）**：清除周边坏死凋亡残骸获取核苷与氨基酸；
  4. **脂质拾荒（Lipid scavenging）**：在缺氧导致硬脂酰辅酶 A 去饱和酶（SCD1，依赖分子氧）受阻时，癌细胞无法自行合成单不饱和脂肪酸，于是大量摄取胞外含单不饱和尾链的**溶血磷脂（Lysophospholipids, LPL）**，经巨胞饮与溶酶体脂肪酶分解释放**不饱和脂质（Unsaturated lipids）**维持内质网膜流动性（`Kamphorst et al., 2013`）。

**特征 3：糖酵解与 TCA 循环中间体的“跨分支溢出”及氧化还原约束**

- **增殖态与静息态的流向分野（图 4A）**：静息正常细胞把几乎全部葡萄糖彻底氧化经 OXPHOS 换取约 36 分子 ATP；相反，增殖态肿瘤细胞故意高流量吞吐葡萄糖与谷氨酰胺，在产生足够 ATP 与还原等价物的同时，在每一步中间节点“泄洪”供应分支合成原料。
- **氧化还原瓶颈与门控酶调节（图 4B）**：
  - 糖酵解 **GAPDH** 每催化一分子甘油醛-3-磷酸就消耗一分子 `NAD+` 生成 `NADH`。若没有充足途径再生 `NAD+`，`GAPDH` 会立即停摆进而窒息碳流！因此高糖酵解癌细胞高表达 `LDH-A` 将丙酮酸转为乳酸排出胞外（经 `MCT1`/`MCT4`），以此高速在胞质中再生 `NAD+`；同时肿瘤内皮生长因子/RTK 磷酸化抑制 **PKM2**、以及 `PDK1` 磷酸化抑制 **PDH**，均巧妙降低末段速率以促使上游 `G6P`（PPP）、`F6P`（己糖胺）、`DHAP`（甘油-3-P，膜磷脂骨架）和 `3-PG`（丝氨酸/一碳）全面“胀溢”入合成通路。
  - **线粒体柠檬酸溢出与谷氨酰胺回补**：柠檬酸输出至胞质由 **ACLY** 裂解为乙酰辅酶 A 供脂合成；在缺氧/ETC 受限条件下 `ACSS2` 吸收乙酸补足胞质乙酰辅酶 A，而线粒体 TCA 空出的碳架则需由谷氨酰胺经 `ASCT2/SN2` 与 `GLS1` 进入后转为 `α-KG` 维持氧化循环，或发生**还原性羧化（IDH 逆转）** 直接合成柠檬酸；同时草酰乙酸（OAA）转为**天冬氨酸**出胞满足核苷酸合成需求。

**特征 4：高阶氮代谢调控（Nitrogen Demand）**

- **碳架之外的“氮饥渴”**：不同于多数植物与细菌可自行固定无机氮，哺乳动物只能依赖氨基酸供应还原态有机氮，其中 **谷氨酰胺** 是最核心的跨组织便携式氮供体——提供胞质核糖磷酸氨基转移酶、PRPS2 以及 **CAD** 催化氨基甲酰磷酸（Carbamoyl-P）合成所需的 $\gamma$-酰胺氮（图 5）。
- **嘌呤、嘧啶与多胺合成信号总汇**：**S6K1** 与 **MAPK** 共同磷酸化激活 `CAD`；`c-Myc` 全局诱导 `PRPS2`、`CAD`、`IMPDH1/2`、`TS`、`ODC`，而常见肿瘤突变体 **`p53^mut`** 直接转录反式激活 **`GMPS`、`IMPDH1/2`、`DCK`、`TK`** 等核苷酸补救及合成关键酶；此外，精氨酸经 `CAT1/2` 摄入后由 `ARG1` 转为鸟氨酸，经 `ODC` 合成促进基因转录与膜稳定的**多胺（Polyamines）**。

**特征 5 & 6：代谢物表观调控与微环境生态改造**

- **表观遗传“代谢物传感器”（图 6）**：基因染色质的乙酰化与甲基化状态实时反映核心代谢物库水位：组蛋白乙酰转移酶（HAT）Km 值落于胞内乙酰辅酶 A 正常波动区间（ACLY/ACSS2 调控全局 H3K9/K27 等乙酰化）；`Sirtuins` 去乙酰化消耗 `NAD+`；`HMT` 与 `DNMT` 使用 `SAM` 并受 `SAH` 产物反馈抑制；组蛋白去甲基化酶 `LSD1` 需 `FAD`；而庞大的 α-KG 依赖型双加氧酶超家族（包括组蛋白去甲基化酶 `JHDM` 和 DNA 羟甲基化酶 `TET1/2`）要求高 `α-KG/琥珀酸` 比值。当 `FH` 失活、`SDH` 失活或 `IDH1/2` 获得新功能突变产生 **`2-HG`（尤其是 R-2HG / D-2HG）**时，这三类结构类似物竞争性抑制 `JHDM` 和 `TET1/2`（表现为 `5meCyt` 向 `5hmCyt` 转换失败与组蛋白超甲基化），直接锁死细胞分化潜能。
- **酸化、间质纤维化与免疫逃逸共谋（图 7）**：`CAIX` 将瘤内线粒体产出的 `CO2` 水合释放 `H+` 与 `HCO3-`，叠加 `MCT1/4` 共转运排出的 `乳酸 + H+`，显著拉低微环境 pH：一方面酸性激活组织蛋白酶（Cathepsins）和基质金属蛋白酶（MMPs）切割降解 ECM 助推侵袭，同时乳酸促使成纤维细胞上调透明质酸（`HA ↑`）、促进内皮细胞激活 `VEGF/HIF1α/PI3K/NF-κB` 生成新生血管、极化巨噬细胞脱离抗瘤 `M1 ↓` 转为促瘤 `M2 ↑`、直接抑制单核细胞、DC 与 T 细胞效应功能；另一方面肿瘤高表达 `IDO1`/`TDO2` 迅速耗竭局部**色氨酸（`Tryptophan ↓`）**并大量分泌**犬尿氨酸（`Kynurenine ↑`）**与甲酸盐，双重打击免疫监视：T 细胞既因缺色氨酸陷入停滞，又被犬尿氨酸通过内源性 **AhR（芳烃受体）** 激活诱导转化为免疫抑制型 **Treg 细胞（`Treg ↑`）**，构建起肿瘤自身的“代谢护城河”。

## 4. 原文六大标志核心分子、基因驱动与干预策略对照表

**表 1：Pavlova & Thompson (2016) 癌症代谢六大新兴标志全景对照**

| 标志序号与名称 | 核心生理/病理功能目标 | 关键酶/转运体/代谢物 | 关键上游癌信号驱动 | 典型代表性转化思路 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 葡萄糖与氨基酸去调控摄取** | 摆脱生长因子门控持续进口碳氮基础原料 | `GLUT1`、`HK2`、`ASCT2`、`SN2`、`LAT1` | `RTK-PI3K-Akt`、`c-Myc`；`Rb` 缺失解除抑制 | 靶向过表达转运体或阻断 Upstream PI3K-Akt 膜定位调控 |
| **2. 机会性营养获取模式** | 在血管少/营养极度贫瘠的 TME 中直接劫持胞外大分子 | 巨胞饮小体（`MPS`）、溶酶体酶、`LPL` 溶脂 | `KRAS^mut`、`c-Src`、缺氧（阻断 `SCD1` 促使拾取不饱和 `LPL`） | 抑制巨胞饮组装、溶酶体酸化（如氯喹衍生物）及脂质拾取 |
| **3. 利用中央碳中间体产原料与 NADPH** | 将葡萄糖/谷氨酰胺碳流转入核酸、脂质与还原等价物供应 | `PKM2`、`PDK1`、`LDH-A`、`ACLY`、`ACSS2`、`PHGDH` | `RTK` 抑制 `PKM2`、`HIF1` 诱导 `PDK1`、`Myc` | `LDH`/`MCT` 干扰 `NAD+` 再生；`ACLY`/`ACSS2`/`PHGDH` 截断分支流 |
| **4. 氮源需求剧增** | 高效率供给嘧啶、嘌呤、非必需氨基酸与多胺合成所需的氨/胺基 | `GLS1`、`CAD`、`PRPS2`、`ARG1`、`ODC` | `S6K1`/`MAPK` 磷酸化 `CAD`、`c-Myc`、`p53^mut` | `GLS1` 抑制、`DFMO` 靶向 `ODC` 多胺、L-门冬酰胺酶或精氨酸耗竭酶 |
| **5. 代谢物驱动基因与表观调控** | 使染色质修饰直接响应细胞中心能量与碳代谢水平或异常滞留 | `Acetyl-CoA`、`SAM/SAH`、`NAD+`、`α-KG`、`2-HG`、延胡索酸、琥珀酸 | `IDH1/2` 突变、`FH` 失活、`SDH` 失活、`ACLY`/`ACSS2` | 突变型 `IDH1/2` 抑制剂恢复 `TET/JHDM` 去甲基化能力促肿瘤重新分化 |
| **6. 微环境代谢互作** | 通过外排乳酸、质子与犬尿氨酸瘫痪免疫细胞并招募血管/基质支持 | `CAIX`、`MCT1/4`、`IDO1`/`TDO2`、犬尿氨酸、`VEGF` | `HIF1α`、`NRF2`、`AhR` 受体激活 | 联合 `IDO1` 抑制剂、中和乳酸/抑制 `MCT` 与抗 PD-1/PD-L1 免疫检查点治疗 |

## 5. 全文插图逐帧精析（正文图 1–7）

![Fig1：肿瘤代谢六大新兴特征的三层级整合全景图](../attachments/Zotero/pavlova2016Emerging/Fig1_Emerging_Hallmarks_Overview.png)

**图 1：癌症代谢六大新兴标志总览（The Emerging Hallmarks of Cancer Metabolism）**
- **上层黄色区域（ONCOGENE-DIRECTED NUTRIENT UPTAKE，癌基因指令营养输入）**：以跨膜通道代表 **Deregulated uptake of glucose and amino acids**，旁边卷曲内吞膜波纹生动象征 **Use of opportunistic modes of nutrient acquisition**。
- **中层绿色区域（REPROGRAMMING OF INTRACELLULAR METABOLISM，胞内代谢流重构）**：包含 **Use of glycolysis/TCA cycle intermediates for biosynthesis and NADPH production** 与 **Increased demand for nitrogen** 两大并行内核。
- **底层紫色区域（METABOLITE-DIRECTED CHANGES IN CELL BEHAVIOR/FUNCTION，代谢物反制行为与微环境）**：左侧原子核内染色质盘绕标示 **Alterations in metabolite-driven gene regulation**；右侧相邻基质/免疫细胞碰撞描绘 **Metabolic interactions with the microenvironment**。整幅图奠定了本综述贯穿全篇的“摄入 -> 重组 -> 信号外溢”三段式结构。

![Fig2：生长信号与癌基因如何解除葡萄糖和氨基酸跨膜转运的门控限制](../attachments/Zotero/pavlova2016Emerging/Fig2_Deregulated_Glucose_AminoAcid_Uptake.png)

**图 2：葡萄糖与氨基酸去调控摄取的信号门控逻辑（Deregulated Uptake of Glucose and Amino Acids）**
- **右上葡萄糖导入通道**：胞外生长因子激活 **RTK**（胞内段双 `P` 磷酸化）-> `PI3K` -> 磷酸化 **Akt**；同时 ECM 锚定信号也正反馈稳定 PI3K。活化的 Akt 双管齐下：一方面促进胞质囊泡携带 `GLUT1` 向质膜转位，另一方面入核促进 `GLUT1` 和 `HK2` 基因转录，确保进入的葡萄糖被迅速磷酸化为 `Glucose-6-P`。
- **左下氨基酸耦合交换与转录门控**：细胞内转录因子 **c-Myc** 转录上调谷氨酰胺转运体 `ASCT2`、`SN2` 及代谢酶 `GLS1`、`PRPS2`、`CAD`，而肿瘤抑制蛋白 **Rb** 则反过来抑制 `ASCT2`/`SN2` 转录（因此 `Rb` 缺失亦解锁谷氨酰胺摄取）。摄入细胞内的谷氨酰胺成为反向交换枢纽，被 **LAT1** 泵出以换取胞外必需氨基酸（**EAA**），完成驱动蛋白合成与 mTORC1 的持续原料投喂。

![Fig3：贫瘠微环境下肿瘤细胞调动的四大机会性营养掠夺途径](../attachments/Zotero/pavlova2016Emerging/Fig3_Opportunistic_Nutrient_Acquisition.png)

**图 3：机会性营养获取的四种非经典生物物理机制（Opportunistic Modes of Nutrient Acquisition）**
- **Panel A（巨胞饮 Macropinocytosis, MPS）**：`KRAS^mut` 与 `c-Src` 联合驱使质膜伸出巨大膜褶包裹细胞外蛋白（Protein）形成巨胞饮小体（`MPS`），继而与溶酶体（`Lys`）融合水解生成游离氨基酸（Amino acids）。
- **Panel B（活细胞吞噬 Entosis）**：`KRAS^mut` 驱动整个活细胞（Living cell）被癌细胞吞入溶酶体降解回收氨基酸。
- **Panel C（凋亡细胞残骸吞噬 Phagocytosis of apoptotic bodies）**：借助细胞膜特异受体识别并吞噬周围因缺血或放化疗产生的凋亡小体（Apoptotic body），经溶酶体分解再利用其营养基元。
- **Panel D（溶血磷脂回收 Unsaturated lipid scavenging）**：细胞外溶血磷脂（**LPL**，化学式展示明确携带顺式双键不饱和脂肪酸酰基尾链）经巨胞饮（`MPC`）内吞后，在溶酶体内经 **Lysosomal lipases** 切下并释放现成的**不饱和游离脂肪酸（Unsaturated lipids）**，直接绕过肿瘤缺氧微环境中受阻的氧依赖性去饱和步骤（SCD1）。

![Fig4：静息态与增殖态代谢分流对比及胞内糖酵解-TCA 合成枢纽明细](../attachments/Zotero/pavlova2016Emerging/Fig4_Central_Carbon_Biosynthesis_NADH.png)

**图 4：静息态 vs 增殖态中央碳分流及胞内氧化还原耦联全景（Glycolysis/TCA Intermediates for Biosynthesis and NADH）**
- **Panel A（左栏宏观通量箭头对照）**：蓝色 **Resting State（静息态）**显示绝大部分葡萄糖（加上少量乙酸补充）汇入 **OxPhos**，高效产出高 `ATP/ADP`；红色 **Proliferation（增殖态）** 则将极大倍增的葡萄糖流及新接入的谷氨酰胺流沿主干道切分成四路大动脉——外分 **Ribose-5-P/NADPH**、**One-carbon units/NADPH**、**Fatty acids/cholesterol** 及大量的 **Lactate** 排泄，仅留适度比例通量维持 OxPhos 持续周转。
- **Panel B（右栏精确分子通道图）**：精细列出糖酵解上、中、下段共十步与分支门控：
  - 上段分流：`Glucose-6-P` 分出 Pentose phosphate pathway；`Fructose-6-P` 分出 Hexosamine biosynthesis；`Glyceraldehyde-3-P <-> DHA-P` 分出 Glycerol-3 phosphate biosynthesis；`3-P-glycerate` 分出 Serine/glycine biosynthesis & One-carbon cycle；
  - 氧化还原开关：`GAPDH` 步消耗 `NAD+` 生成 `NADH`（图中用紫色弧线高亮标注 `2x` 的还原通量积累），因此必须依赖下方 **`LDH-A` 将 `Pyruvate -> Lactate`**（配合 **`MCT1`** 外排）高效再生 `NAD+`，或者依赖内源 **`RTK` 抑制 `PKM2`** 以及 **`PDK1` 抑制 `PDH`** 以迫使上游中间体高水压分流；
  - 线粒体输出端：来自 `ASCT2/SN2` 的谷氨酰胺补充 `α-ketoglutarate`，既可以反向红色虚线箭头走**还原羧化（Reductive carboxylation）** 直接补充 `Citrate`，也可顺转循环产出草酰乙酸转为 **Aspartate** 供应核苷酸，同时胞质 **ACLY** 裂解柠檬酸与胞外 **ACSS2** 吸收乙酸共同筑高胞外线粒体脂合成乙酰辅酶 A 池。

![Fig5：支链全覆盖——增殖期肿瘤对有机氮源的三条关键代谢需求通路](../attachments/Zotero/pavlova2016Emerging/Fig5_Increased_Nitrogen_Demand.png)

**图 5：生物合成中氮源需求剧增的分子通道网络（Increased Demand for Nitrogen）**
- **左列（嘧啶从头合成 PYRIMIDINES）**：`HCO3-` 与谷氨酰胺（`Gln -> Glu` 献出酰胺氮，红色标注 `Gln`）在 **CAD**（由生长信号 **S6K1** 与 **MAPK** 双双磷酸化激活，`+ P`）催化下生成 `Carbamoyl-P`，接着再并入 **Asp**（天冬氨酸，橙色）环化构建尿嘧啶 **Uracil**，进而转为**胞嘧啶（Cytosine）**（再耗 1 分子 `Gln`）与**胸腺嘧啶（Thymine）**。
- **中列（嘌呤从头合成 PURINES）**：`Ribose-5-P -> PRPP` 在 **PRPS2** 启动下游入第一枚 `Gln`，继而合环过程连续并入紫色甘氨酸 **Gly**、第二枚 `Gln`、两步由 **Asp** 供氮脱去延胡索酸（**Fum**）以及最后一枚 `Gln`，分别构筑高氮含量双环 **Guanine** 与 **Adenine**。
- **右列（精氨酸与多胺分支 POLYAMINES）**：细胞经 **CAT1/2** 摄取精氨酸（4 氮携带者），在 **ARG1** 作用下转为鸟氨酸（Ornithine），再经 **ODC** 脱羧生成 **POLYAMINES**。右下方核内清晰展现 **c-Myc** 上调 **`PRPS2, CAD, IMPDH1/2, TS, ODC`**，而功能获得型突变 **`p53^mut`** 协同诱导 **`GMPS, IMPDH1/2, DCK, TK`** 基因群的转录全景。

![Fig6：核心代谢物与致癌代谢物直接操控组蛋白与 DNA 表观修饰机制](../attachments/Zotero/pavlova2016Emerging/Fig6_Metabolite_Driven_Gene_Regulation.png)

**图 6：代谢物调控染色体表观修饰酶活性图谱（Metabolite-Driven Gene Regulation）**
- **顶部与左部乙酰化可逆轴**：**HAT**（组蛋白乙酰转移酶）消耗 `Acetyl-CoA` 挂载 `Ac` 标记；去乙酰化酶 **Sirtuins** 消耗 **`NAD+`** 生成 `Nicotinamide` 与 `Acetate` 并切除 `Ac`。
- **中右部甲基化可逆与致癌干扰轴**：**HMT**（组蛋白甲基转移酶）与 **DNMT**（DNA 甲基转移酶）均消耗 `SAM` 生成 `SAH`，给组蛋白与胞嘧啶（`Cyt -> 5meCyt`）挂上 `Me` 印记。擦除路径包括：黄素依赖的 **LSD1**（`FAD -> FADH2`）和 `α-KG` 依赖双加氧酶 **JHDM**（组蛋白去甲基）及 **TET1/2**（催化 `5meCyt -> 5hmCyt`），两者均须消耗 `α-KG` 并释放 `Succinate`。
- **下方核心癌突变阻断点**：`FH` 缺失导致 **fumarate ↑**、`SDH` 缺失导致 **succinate ↑**、以及 **`IDH1/2^mut`** 导致 **2-hydroxyglutarate ↑**；三者汇成大括号以黑色虚线阻断箭直接竞争性抑制 **JHDM** 与 **TET1/2**，将基因组永久锁定在表观分化阻滞状态。

![Fig7：肿瘤细胞分泌代谢物重塑微环境间质细胞及抑制抗瘤 T 细胞机制](../attachments/Zotero/pavlova2016Emerging/Fig7_TME_Metabolic_Interactions.png)

**图 7：肿瘤微环境代谢对话与免疫抑制生态网（Metabolic Interactions with the Microenvironment）**
- **底部肿瘤细胞状态设定**：显式列出 TME 四大典型物理化学胁迫——**hypoxia, ↓ pH, ↑ redox stress, nutrient depletion**。肿瘤细胞一方面通过 **`CAIX`**（释放 `H+ + HCO3-`）和 **`MCT1`** 联合泵出高浓度 **Lactate 与 H+**，酸化外环境激活 **Cathepsins/MMPs** 降解 **ECM**，刺激成纤维细胞（Fibroblasts）分泌透明质酸（`HA ↑`），诱导内皮细胞上调 `VEGF ↑`、`HIF1α ↑`、`PI3K ↑`、`NF-κB ↑` 驱动血管生成，迫使巨噬细胞从 `M1 ↓` 极化为免疫抑制 `M2 ↑`，同时直接阻遏单核细胞、树突状细胞（DC）及效应 **T cells**；
- **左侧色氨酸-犬尿氨酸免疫逃逸引擎**：高表达 **`IDO1/TDO2`** 迅速把胞外色氨酸耗竭（**Tryptophan ↓**）并产生犬尿氨酸（**Kynurenine ↑**）和甲酸盐（Formate）；犬尿氨酸不仅在癌细胞内结合转录因子 **AhR** 推动迁移存活基因表达，还旁分泌进入局部免疫区驱动 **`Treg ↑`** 并直接瘫痪效应 **T cells**。

## 6. 学术贡献（优点）与方法/结论局限性（缺点）辩证剖析

| 评价维度 | 突出学术贡献与创新洞见（优点） | 方法局限、适用边界与审慎 critique（缺点/注意） |
| :--- | :--- | :--- |
| **系统整合的标志学框架** | 首次成功跳脱单一糖酵解或单个酶的叙述，创造性地提炼“摄取-重分配-信息外溢”三层级六大新兴特征，并在同一年与 `[[@deberardinis2016Fundamentals]]` 构建起癌症代谢领域的“新正统范式”，极大降低了跨领域学者认知门槛。 | 2016 版框架当时以癌细胞视角为中心组织，在微环境章节主要强调“肿瘤掠夺养分 + 分泌乳酸/Kyn 打压间质和免疫”；后续研究（如 `[[@reinfeld2021Cellprogrammed]]`）证明肿瘤内髓系免疫细胞与癌细胞存在惊人的**细胞内源性营养分配分化**（并非简单的微环境彻底枯竭竞争），这一点在 2016 版中尚偏简化。 |
| **大分子回收与氮平衡意识** | 大幅拓宽了营养底物边界，把巨胞饮、活细胞吞噬（Entosis）与外源不饱和 LPL 磷脂拾取升格为独立核心特征（特征 2），同时极敏锐地专章剖析有机氮平衡（特征 4）对嘌呤/嘧啶及多胺生成的硬约束。 | 当时体内同位素示踪对“微环境蛋白巨胞饮到底能在整体氨基酸池中占比几何”、“实体瘤体内精确电子受体需求（天冬氨酸/DHODH）”的实证尚少，相关部分更多依赖少数遗传/细胞学研究外推。 |
| **表观遗传与微环境跨尺度链接** | 把中枢代谢循环中极小尺度的共价辅因子化学比值变化（`Acetyl-CoA`, `SAM/SAH`, `α-KG/2-HG`）与染色体染色质重构直接挂载，同时系统描绘了 `CAIX/MCT1` 与 `IDO1/Kyn-AhR` 的微环境生态级联。 | 随 2016–2022 临床进展（例如 IDO1 抑制剂 Epacadostat 在黑色素瘤 III 期试验失败、以及乳酸化/RNA 甲基化/铁死亡/全身宿主肥胖与恶病质等全新维度涌现），2016 版六大标志迅速在 2022 年迎来了全面迭代与扩充（详见作者团队续作 `[[@pavlova2022Hallmarks]]`）。 |

## 7. 跨文献学术演化链条与双语核心术语表

- **学术演进节点**：
  - 上承 [[@vanderheiden2009Understanding]] 对“生物合成先于 ATP”的奠基及 [[@commisso2013Macropinocytosis]] 关于 KRAS 驱动巨胞饮的开创发现，同时与 [[@dang2009Cancerassociated]] 发现的突变 IDH 生成 `2-HG`、[[@chang2015Metabolic]] 提出的免疫代谢葡萄糖竞争汇合。
  - 2016 年本文（[[@pavlova2016Emerging]]）六大标志提出后，直接推动随后多年领域向以下方向裂变：巨胞饮与溶酶体适应（Topic 2）、电子受体与 ROS 保护（Topic 3）、TME 免疫代谢精细分化与挑战（Topic 4，如 [[@reinfeld2021Cellprogrammed]]）、组蛋白乳酸化/mRNA 修饰新表观（Topic 6，[[@zhang2019Metabolic]]）以及系统全身代谢对话（Topic 7）——并于六年后由原作者升级为 [[@pavlova2022Hallmarks]] 十大新进展。

**表 2：双语核心术语对照表**

| 英文原词（原文/领域标准） | 简体中文规范译名 | 核心概念边界与说明 |
| :--- | :--- | :--- |
| Emerging hallmarks | 新兴核心标志 | 不同于偶发副产物，指普遍驱动或支撑恶性增殖生存的系统性代谢适应模块 |
| Macropinocytosis / Entosis | 巨胞饮 / 活细胞内化吞噬 | 癌细胞在单分子贫瘠时内吞胞外完整大分子蛋白或邻近活细胞并溶酶体消化的拾荒方式 |
| Lysophospholipids (LPL) | 溶血磷脂 | 仅含一条脂肪酸链的磷脂；缺氧抑制去饱和酶 `SCD1` 后癌细胞借其摄取现成不饱和脂肪酸 |
| Reductive carboxylation | 还原性羧化 | 谷氨酰胺来源 `α-KG` 逆向经 `IDH` 耗费 `NADPH` 固定 `CO2` 转为柠檬酸供脂合成的异常流向 |
| NAD+ / NADH redox constraint | NAD+ 再生氧化还原约束 | 糖酵解中 `GAPDH` 不断消耗 `NAD+`，迫使细胞经 `LDHA` 排乳酸维持还原态再生 |
| Epigenetic metabolite sensing | 代谢物表观遗传传感 | 组蛋白与 DNA 修饰酶直接依附乙酰辅酶 A、`SAM/SAH`、`NAD+` 与 `α-KG` 的胞内波动水平 |

## 8. 主动回忆自测题（含折叠解析）

> [!question] Q1：为什么增殖肿瘤细胞即使在并不缺氧且线粒体完全健全的情况下，仍然要大量把丙酮酸转化为乳酸并排出体外？（结合图 4B 从 `GAPDH` 辅酶循环角度解答）
> 请说明与抑制 `PKM2` 及 `PDH` 之间的协同关系。
>
> [!success]- 点击展开参考答案与机制解析
> - **电子受体限制原则**：在糖酵解途径中，`GAPDH` 步催化甘油醛-3-磷酸氧化为 1,3-二磷酸甘油酸时，必须持续消耗胞质氧化型辅酶 **`NAD+`** 产生 `NADH`。因为肿瘤细胞高通量推进葡萄糖碳架流入分支合成途径（并不全部送入线粒体彻底氧化），若胞质中累积的 `NADH` 得不到及时回氧再生为 `NAD+`，`GAPDH` 会发生底物耗竭性停滞。
> - **协同调控设计**：通过高表达 **`LDH-A`** 催化丙酮酸还原为乳酸，正好将 1 分子 `NADH` 氧化再生回 **`NAD+`**，配合 `MCT1/4` 快速外排乳酸避免可逆反应抑制；同时，致癌信号通过抑制末段 **`PKM2`** 以及诱导 **`PDK1`** 磷酸化抑制 **`PDH`**，人为控制“下游出口流速”，从而抬高上游 `G6P`、`F6P`、`DHAP` 与 `3-PG` 池浓度，顺利为 PPP、己糖胺、甘油磷脂与丝氨酸一碳通道持续供料。

> [!question] Q2：当实体瘤陷入局部严重缺氧（Hypoxia）时，为什么脂肪酸从头合成会受阻？肿瘤细胞如何通过“特征 2”化解此磷脂膜构建危机？（对应图 3D）
> 请指出具体限速氧依赖酶及替代摄取分子类型。
>
> [!success]- 点击展开参考答案与机制解析
> - **缺氧代谢卡点**：细胞自行从头合成长链饱和脂肪酸后，必须依赖内质网驻留酶 **硬脂酰辅酶 A 去饱和酶（SCD1）** 以分子氧为末端电子受体才能在碳链中引入双键生成不饱和脂肪酸（单不饱和脂肪酸用于维持细胞膜适宜的流动性，防止饱和脂过载引起内质网应激凋亡）。严重缺氧下，`SCD1` 因缺氧而失活。
> - **拾荒旁路化解**：由 `KRAS` 等信号驱动的缺氧肿瘤细胞激活特征 2 中的**脂质拾荒通路（图 3D）**，高效通过巨胞饮/摄取机制吞入胞外已预制好单不饱和酰基尾链的**溶血磷脂（Lysophospholipids, LPL）**，经溶酶体脂肪酶释放现成**不饱和脂肪酸**，完全绕过对 `O2` 依赖的内源去饱和合成路径。

> [!question] Q3：结合图 5 说明为什么肿瘤被称为“氮源贪婪机器”，`c-Myc` 与突变 `p53^mut` 是如何从氨基供体到核苷酸组装全程协同催化的？
> 请比较嘧啶合成与嘌呤合成中 `Gln` 与 `Asp` 的具体化学贡献。
>
> [!success]- 点击展开参考答案与机制解析
> - **高氮合成 stoichiometry**：增殖所需 DNA/RNA 与多胺构建耗费巨量有机氮。在图 5 中，谷氨酰胺（`Gln`）每脱掉一个 $\gamma$-酰胺氮转为 `Glu`，即可充当核心可移动“高能氮载具”：**嘧啶环**组装中 `CAD`（受 `S6K1`/`MAPK` 磷酸化激活）耗费 `1 Gln` + `1 Asp` 构建尿嘧啶，转胞嘧啶时再耗 `1 Gln`；**嘌呤双环**组装更是连续动用 **`PRPS2` 及下游步骤共 2–3 枚 `Gln` 酰胺氮 + 1 枚 `Gly` + 2 步 `Asp` 氨基捐赠（释放 `Fum`）** 才形成腺嘌呤/鸟嘌呤。
> - **协同基因网络**：`c-Myc` 上调 `ASCT2/SN2`（导入 `Gln`）以及 **`PRPS2, CAD, IMPDH1/2, TS, ODC`** 引擎，并推动 `ARG1 -> ODC` 多胺合成；而常见癌突变体 `p53^mut` 则进一步补齐并扩张 **`GMPS, IMPDH1/2, DCK, TK`** 等核苷酸从头和补救酶谱，全方位保障高速 DNA 复制的氮源输入。

> [!question] Q4：代谢异常如何通过两类方向截然不同的途径改写表观遗传染色质状态？（对应图 6）
> 请对比上游乙酰辅酶 A/`SAM`/`NAD+` 的浓度波动调控与 `FH`/`SDH`/`IDH1/2` 突变导致的竞争性酶抑制效应。
>
> [!success]- 点击展开参考答案与机制解析
> - **方向 A：辅因子浓度传感（生理-病理水位调控）**：组蛋白乙酰化（`HAT` 催化）对 `Acetyl-CoA` 胞内生理波动高度敏感（其米氏常数 $K_m$ 落于真实浓度变化区间内），去乙酰化酶 `Sirtuins` 受 `NAD+` 水位调控，而组蛋白/DNA 甲基化酶（`HMT`, `DNMT`）依赖 `SAM/SAH` 比值及 `LSD1` 依赖 `FAD`，使得营养状态直接动态刷写染色质开关。
> - **方向 B：突变型致癌代谢物竞争封锁（病理分化冻结）**：肿瘤中 `FH` 缺失（蓄积延胡索酸）、`SDH` 缺失（蓄积琥珀酸）以及 `IDH1/2` 错义突变获得新酶活（生成大量 `2-HG`）后，这三类高度类似 `α-KG` 结构的代谢物强烈**竞争性抑制 `α-KG` 依赖型双加氧酶**——即组蛋白去甲基酶 `JHDM` 和 DNA 羟甲基化酶 `TET1/2`，致使 `5meCyt -> 5hmCyt` 阻滞与染色质超甲基化锁定，细胞无法进入终末分化程序。

> [!question] Q5：依据图 7，肿瘤细胞外排大量乳酸与质子、并高表达 `IDO1/TDO2` 对肿瘤微环境的不同基质与免疫组分分别造成了何种级联重塑？为何单靶向 `IDO1` 抑制剂曾在后期临床中遭遇挑战？
> 请列举图 7 所示 6 类 TME 响应细胞类型的具体表型转归。
>
> [!success]- 点击展开参考答案与机制解析
> - **酸化与乳酸双联外溢的多重作用（`CAIX` + `MCT1`）**：① **ECM & 间质重塑**：`H+` 激活 `Cathepsins/MMPs` 切割基底膜帮助迁移，乳酸刺激成纤维细胞多产透明质酸（`HA ↑`）；② **血管新生**：乳酸诱发内皮细胞上调 `VEGF ↑, HIF1α ↑, PI3K ↑, NF-κB ↑`；③ **髓系与淋巴细胞瘫痪**：促使巨噬细胞从 `M1 ↓` 转为促瘤 `M2 ↑`，同时直接阻断单核细胞、树突状细胞（DC）及效应 T 细胞功能。
> - **色氨酸-犬尿氨酸双刃剑与临床反思**：`IDO1/TDO2` 消耗色氨酸（`Tryptophan ↓`）同时分泌 `Kynurenine ↑` 和甲酸盐，不仅细胞自主性经 `AhR` 助推存活侵袭，更诱导免疫抑制型 `Treg ↑` 抑制效应 T 细胞。但现实中由于 `TDO2` 等旁路酶功能互补、肿瘤免疫抑制通路高度冗余以及早期入组缺少真正高 `IDO1/Kyn` 依赖筛选，单靶 `IDO1` 抑制剂在临床上往往未能单独逆转整座“多因子 TME 护城河”。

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
