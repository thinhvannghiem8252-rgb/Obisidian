---
title: Mitochondrial Metabolism as a Target for Cancer Therapy
tags:
- Literature/TumorMetabolism
- 领域/肿瘤代谢
- 主题/线粒体代谢
- 主题/代谢靶向治疗
- 主题/免疫代谢
- 文献类型/综述精读
authors:
- Karthik Vasan
- Marie Werner
- Navdeep S Chandel
journal: Cell Metabolism
year: 2020
doi: 10.1016/j.cmet.2020.06.019
status: 精读完成
related: []
collections:
- 肿瘤代谢/3. 线粒体功能重塑、氧化还原稳态与体内通量颠覆
citekey: vasan2020Mitochondrial
zotero-key: 74T42TVU
zotero_uri: zotero://select/library/items/74T42TVU
published: '2020-09-01'
---

# Mitochondrial Metabolism as a Target for Cancer Therapy

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/74T42TVU)
> - **PDF 附件**：[Vasan et al. - 2020 - Mitochondrial Metabolism as a Target for Cancer Therapy.pdf](zotero://open-pdf/library/items/AAJ8NQX7)
> - **Citekey**：`@vasan2020Mitochondrial`

---

> [!abstract] 文献核心定位与范式颠覆
> **Vasan, K., Werner, M., & Chandel, N. S. (2020).** *Mitochondrial Metabolism as a Target for Cancer Therapy*. **Cell Metabolism**, 32(3), 341–352. (Northwestern University Feinberg School of Medicine)
>
> 自 20 世纪 20 年代 Otto Warburg 提出“呼吸损伤假说”以来，学术界长期误认为线粒体在肿瘤增殖中可有可无。本文系统整合了人体术中稳定同位素示踪（`[U-13C]` 葡萄糖/谷氨酰胺）、TCGA 泛癌线粒体基因组学、功能性分子影像（$^{18}\text{F-BnTP}$ PET）以及多项 I–III 期临床试验数据，确立了三大核心论断：
> 1. **功能必要性**：绝大多数人类肿瘤不仅保留功能性线粒体，且在进化上对其施加**正选择**；线粒体电子传递链（ETC）的必需作用并非仅是产生 ATP，更是==通过复合物 III 氧化泛醇再生泛醌（$\text{CoQ}$），同步维系氧化型 TCA 循环（天冬氨酸等生物合成）与 DHODH 偶联的嘧啶从头合成==。
> 2. **可塑性与致癌代谢物**：即使在 *SDH*、*FH* 或 *VHL* 突变导致氧化型 TCA 受阻的特殊肿瘤中，癌细胞仍通过**谷氨酰胺还原性羧化**或**丙酮酸羧化酶（PC）**维持局部 TCA 代谢池，并累积**琥珀酸、富马酸或 L-2-HG** 抑制 $\alpha$-KG 依赖性双加氧酶以驱动表观遗传恶性重塑。
> 3. **临床转化与精准分层**：靶向线粒体代谢（Metformin、CPI-613、CB-839、DHODH 抑制剂等）成败的关键在于==结合肿瘤基因组学（OCT3、BRCA/HRD、KEAP1、LKB1 等）、膜电位 PET 影像与术中同位素示踪进行患者分层==，并审慎平衡肿瘤微环境中效应 T 细胞的免疫代谢需求。

---

## 一、历史范式颠覆：为何“瓦博格效应”不等于“线粒体无用”？

Otto Warburg 在 20 世纪 20 年代观察到肿瘤组织切片在有氧条件下仍大量摄取葡萄糖并分泌乳酸，即[[有氧糖酵解|Aerobic Glycolysis]]（[[瓦博格效应|Warburg Effect]]），并据此推断“线粒体呼吸损伤（injury to respiration）”是细胞恶性转化的先决条件。这一观点曾长期主导肿瘤代谢研究，甚至被纳入经典的癌症标志（Hanahan & Weinberg, 2011）。然而，近二十年的体内遗传学与临床示踪证据彻底推翻了“线粒体可有可无”的传统认知：

1. **瓦博格效应并非体内成瘤的绝对必需**：在 B16 黑色素瘤模型中，同时敲除 *LDHA* 和 *LDHB* 以彻底消除乳酸分泌（瓦博格效应）后，肿瘤仍可通过上调线粒体氧化代谢维持体内生长（Ždralević et al., 2018）。
2. **致癌基因驱动肿瘤高度依赖线粒体功能**：在致癌基因 *Kras* 驱动的自发肺腺癌小鼠模型中，线粒体代谢与线粒体活性氧（mtROS）生成对肿瘤发生不可或缺（Weinberg et al., 2010；Guo et al., 2011）。使用检测[[线粒体膜电位|Mitochondrial Membrane Potential, MMP]]（$\Delta\Psi_m$）的 PET 示踪剂在原位肺癌小鼠模型中直接证实，肺腺癌病灶呈现极高的 $\Delta\Psi_m$（Momcilovic et al., 2019）。
3. **人类实体瘤术中同位素示踪的直接证据** ⭐：对人类肺癌和脑肿瘤患者进行术中 `[U-13C]glucose`（全碳-13 标记葡萄糖）输注后发现，肿瘤组织的葡萄糖氧化及[[三羧酸循环|Tricarboxylic Acid Cycle, TCA Cycle]]中间体标记水平显著高于邻近正常组织（Hensley et al., 2016；Maher et al., 2012）。
4. **泛癌线粒体 DNA（mtDNA）的正选择压力**：TCGA 泛癌分析显示，不同癌种的 mtDNA 拷贝数相较正常对照存在显著变异，例如肺腺癌的 mtDNA 含量显著高于癌旁正常肺组织（Reznik et al., 2016）。更为关键的是，横跨 30 余种人类癌症的体细胞突变谱分析表明，==导致呼吸链功能丧失的致病性 mtDNA 截短/失活突变在肿瘤细胞中受到强烈负选择（难以被保留），反证肿瘤生长对功能性线粒体存在正选择==（Ju et al., 2014）。相反，严重的线粒体呼吸链遗传缺陷（如肾嗜酸细胞瘤）会触发“代谢检查点（metabolic checkpoint）”，阻滞其向恶性肿瘤转化（Joshi et al., 2015）。

> [!info] 物理与生理直觉：肿瘤细胞的“双引擎架构”
> 若将增殖期肿瘤细胞比作一座高速运转的化工厂，**糖酵解**相当于提供快速现金流与碳骨架半成品的前端流水线，而**线粒体（TCA 循环 + ETC）**则是核心精炼厂与电子回收站。即使在缺血少糖的实体瘤深部核心，由于细胞色素 $c$ 氧化酶（Complex IV）对氧的极高亲和力，==ETC 在氧浓度低至 **0.5% $\text{O}_2$** 时仍能保持最优运转==（Rumsey et al., 1990）。因此，肿瘤核心虽然葡萄糖匮乏，但仍拥有足够氧气驱动线粒体氧化磷酸化以维系存活。

---

## 二、线粒体的非产能核心功能：大分子生物合成与致癌代谢物

### 2.1 糖酵解与 TCA 循环协同支撑大分子生物合成

在 *MYC*、*KRAS* 等致癌驱动基因激活及 PI3K 信号通路失调的共同作用下，肿瘤细胞同步上调糖酵解（及其分支通路）与 TCA 循环通量，以满足快速增殖对 ATP、NADPH 及三大生物大分子（核苷酸、脂质、氨基酸）的巨大需求。

![vasan2020_fig1](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_fig1.webp)

**原文献 Figure 1 逐要素精讲（*Metabolism Supports Macromolecule Synthesis for Growth*）**：
- **糖酵解分支通路**：葡萄糖经磷酸化生成 6-磷酸葡萄糖（G6P）后，一方面分流至[[磷酸戊糖途径|Pentose Phosphate Pathway, PPP]]生成 5-磷酸核糖（Ribose-5-P，核苷酸骨架）及胞质 $\text{NADPH}$（维持抗氧化还原力与脂质合成）；6-磷酸果糖（F6P）分流至己糖胺通路（Hexosamine Pathway，支持糖基化修饰）；磷酸二羟丙酮（DHAP）还原为甘油（Glycerol）参与甘油三酯/磷脂合成；3-磷酸甘油酸（3-PG）分流至丝氨酸从头合成，进而馈入[[一碳代谢|One-Carbon Metabolism]]（提供线粒体 NADPH、核苷酸碳单元及甲基化供体）。
- **TCA 循环的生物合成导出（Cataplerosis）**：
  - **柠檬酸（Citrate）** 经线粒体柠檬酸载体导出至胞质，裂解生成乙酰辅酶 A（Acetyl-CoA），驱动脂肪酸与固醇类脂质合成；
  - **草酰乙酸（Oxaloacetate, OAA）** 经转氨生成[[天冬氨酸|Aspartate]]（及天冬酰胺），导出至胞质为嘌呤与嘧啶核苷酸合成提供必需氮源与碳骨架（Birsoy et al., 2015；Sullivan et al., 2015）；
  - **琥珀酰辅酶 A（Succinyl-CoA）** 导出参与卟啉与血红素（Heme）合成。
- **补给反应（[[补给反应|Anaplerosis]]）**：由于大量 TCA 中间体被不断抽离用于生物合成，线粒体必须依赖多条补给通路维持循环碳池不枯竭，主要包括：① **谷氨酰胺分解（Glutaminolysis）** 逐步氧化生成 $\alpha$-酮戊二酸（$\alpha$-KG）；② **支链氨基酸（BCAAs）** 分解生成 Succinyl-CoA；③ **[[丙酮酸羧化酶|Pyruvate Carboxylase, PC]]** 直接将丙酮酸羧化生成 OAA。多底物馈入赋予肿瘤高度的代谢灵活性（Metabolic Flexibility）。

### 2.2 电子传递链（ETC）的本质瓶颈：泛醌再生与双轨生物合成偶联 ⭐

过去人们习惯将[[线粒体电子传递链|Mitochondrial Electron Transport Chain, ETC]]等同于“氧化磷酸化产 ATP 机器”。然而，Vasan 等人重点强调了来自 Chandel 实验室（Martinez-Reyes et al., 2020）的里程碑式机制突破：==对肿瘤体内生长而言，ETC 最核心的不可替代功能是将泛醇（$\text{CoQH}_2$，ubiquinol）重新氧化为泛醌（$\text{CoQ}$，ubiquinone）==。

![vasan2020_fig2](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_fig2.webp)

**原文献 Figure 2 逐要素精讲（*Mitochondrial ETC Serves Bioenergetic and Biosynthetic Needs of Cancer Cells*）**：
图中精准展示了线粒体内膜（IMM）上由冷冻电镜/晶体学解析的五个呼吸链复合物（CI: PDB `6RFR`；CII: PDB `1ZOY`；CIII: PDB `6Q9E`；Cyt c: PDB `2B4Z`；CIV: PDB `5Z62`；ATP 合酶: PDB `5FL7`）及锚定于内膜外侧面的 [[二氢乳清酸脱氢酶|Dihydroorotate Dehydrogenase, DHODH]]（PDB `4LS1`）：
- **质子泵化学计量**：复合物 I 泵出 $4\text{H}^+$，复合物 III 泵出 $2\text{H}^+$（净跨膜转运体系），复合物 IV 泵出 $4\text{H}^+$，ATP 合酶利用约 $\sim 3\text{H}^+$ 回流合成 1 分子 ATP。
- **电子汇流与泛醌枢纽**：复合物 I（氧化 $\text{NADH} \to \text{NAD}^+$）、复合物 II（氧化 $\text{FADH}_2 \to \text{FAD}$）以及 DHODH（氧化二氢乳清酸 $\to$ 乳清酸）均将 $2e^-$ 传递给膜内脂溶性电子载体 **CoQ**，使其还原为 $\text{CoQH}_2$。随后，**复合物 III** 将 $\text{CoQH}_2$ 氧化回 $\text{CoQ}$，并将电子经细胞色素 $c$ 传递给复合物 IV，最终将 $\text{O}_2$ 还原为 $\text{H}_2\text{O}$。

其核心氧化还原与电子传递化学计量可表示为：

$$\text{NADH} + \text{H}^+ + \text{CoQ} \xrightarrow{\text{Complex I}} \text{NAD}^+ + \text{CoQH}_2$$

$$\text{Dihydroorotate} + \text{CoQ} \xrightarrow{\text{DHODH (IMM 外侧面)}} \text{Orotate} + \text{CoQH}_2$$

$$\text{CoQH}_2 + 2\,\text{Cyt } c\,(\text{Fe}^{3+}) \xrightarrow{\text{Complex III}} \text{CoQ} + 2\,\text{Cyt } c\,(\text{Fe}^{2+}) + 2\text{H}^+_{\text{IMS}}$$

![vasan2020_illust1_etc_ubiquinone_biosynthesis](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_illust1_etc_ubiquinone_biosynthesis.webp)

> [!tip] 原理插图导读：为何复合物 III 成为肿瘤增殖的“双轨死穴”？
> 上图直观拆解了 ETC 在肿瘤中的**非产能双轨机制**：
> - **轨道一（氧化型 TCA 与天冬氨酸合成）**：一旦复合物 III 受阻，$\text{CoQ}$ 池耗竭，上游复合物 I 与 II 无法卸下电子，$\text{NAD}^+$ 与 $\text{FAD}$ 再生停滞，氧化型 TCA 循环随之锁死，导致 OAA 衍生天冬氨酸枯竭（核酸与蛋白质合成断供）。
> - **轨道二（DHODH 偶联嘧啶从头合成）**：DHODH 催化嘧啶从头合成的第四步，同样严格依赖 $\text{CoQ}$ 作为电子受体。值得注意的是，==仅当复合物 III（或下游）受抑导致 $\text{CoQ}$ 枯竭时，DHODH 活性才会崩溃；单纯抑制复合物 I 并不直接阻断 DHODH 的电子传递==（Martinez-Reyes et al., 2020）。全基因组 CRISPR 必需性筛选（Project Achilles，Dempster et al., 2019；Meyers et al., 2017）亦证实，复合物 III 亚基在绝大多数癌细胞系中均属核心必需基因。

### 2.3 DHODH 与嘧啶从头合成的物理偶联

![vasan2020_fig3](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_fig3.webp)

**原文献 Figure 3 逐要素精讲（*DHODH Links the Mitochondrial ETC to Pyrimidine Synthesis*）**：
- **亚细胞拓扑定位**：嘧啶从头合成的前三步（天冬氨酸 $\to$ 氨甲酰天冬氨酸 $\to$ 二氢乳清酸）与后两步（乳清酸 $\to$ 乳清苷酸 Orotidylate $\to$ UMP $\to$ 嘧啶核苷酸）均在胞质中进行，唯有第四步酶 **DHODH** 锚定于**线粒体内膜外侧面（面向膜间隙 IMS）**（Chen & Jones, 1976；Rawls et al., 2000）。
- **功能解耦与临床前广谱活性**：DHODH 将二氢乳清酸氧化为乳清酸时向 $\text{CoQ}$ 注入 $2e^-$，从而将核酸合成直接绑定于呼吸链状态；但 DHODH 本身并不主导 OXPHOS 产能或 TCA 循环运转。阻断 DHODH 在高度侵袭性的小细胞肺癌（SCLC）、急性髓系白血病（AML，解除分化阻滞）、三阴性乳腺癌（TNBC）及 *KRAS* 突变肿瘤模型中均展现出强劲抗肿瘤疗效。FDA 已批准的关节炎药物[[来氟米特|Leflunomide]]即靶向 DHODH，新一代高活性抑制剂（如 `[背景补充]` BAY 2402234，原文引用 Christian et al., 2019）正在推进人体抗肿瘤转化评估。

### 2.4 TCA 酶缺陷、还原性羧化与致癌代谢物（Oncometabolites）表观重塑

尽管绝大多数肿瘤保有完整线粒体，但一小类由遗传或体细胞突变驱动的肿瘤存在 TCA 关键酶失活或氧化受抑，却依然高度依赖“残余/重编程的线粒体代谢”：

1. **SDH 与 FH 功能缺失突变肿瘤**：
   - **[[琥珀酸脱氢酶|Succinate Dehydrogenase, SDH]]（即 ETC 复合物 II）**：胚系杂合突变见于遗传性副神经节瘤与嗜铬细胞瘤，体细胞发生杂合性缺失（LOH）后酶活完全丧失，导致**琥珀酸（Succinate）**大量累积。
   - **[[延胡索酸水合酶|Fumarate Hydratase, FH]]**：胚系突变加体细胞 LOH 见于遗传性平滑肌瘤病及肾细胞癌（HLRCC），导致**富马酸（Fumarate）**大量累积。
   - **代偿性碳流重塑**：这两类肿瘤虽依赖糖酵解供能，但并未放弃线粒体生物合成——*FH* 缺陷肿瘤通过谷氨酰胺驱动的**[[还原性羧化|Reductive Carboxylation]]**（$\alpha$-KG 逆向经 IDH 生成柠檬酸）维持脂质等生物合成（Metallo et al., 2011；Mullen et al., 2011；Wise et al., 2011）；*SDH* 缺陷肿瘤则高度上调**丙酮酸羧化酶（PC）**生成 OAA 以维系天冬氨酸与核苷酸合成（Cardaci et al., 2015；Lussey-Lepoutre et al., 2015）。同时，两者均仍需保留缺陷位点之前的局部氧化型 TCA 通量。
2. **完整 TCA 但氧化受抑的典型——VHL 缺失型透明细胞肾细胞癌（ccRCC）**：
   - 人类 ccRCC 患者术中 `[U-13C]glucose` 示踪显示，糖酵解中间体标记增强，但丙酮酸脱氢酶（PDH）通量被抑制、TCA 标记显著降低（Courtney et al., 2018）。其根源在于抑癌基因 *VHL* 缺失导致缺氧诱导因子（HIF）持续稳定，转录抑制丙酮酸氧化，迫使肿瘤在体内转向谷氨酰胺还原性羧化（Gameiro et al., 2013）。
   - 该类肿瘤累积**L-2-羟基戊二酸（L-2-HG）**（Shim et al., 2014），作为必需致癌代谢物驱动肿瘤生长。
3. **共同表观遗传下游与 mtROS/细胞死亡关联**：
   - 累积的**琥珀酸、富马酸与 L-2-HG** 在结构上均与 $\alpha$-KG 高度相似，可竞争性抑制[[α-酮戊二酸依赖性双加氧酶|α-KG-Dependent Dioxygenases]]（如 TET 家族 DNA 去甲基化酶与 JmjC 组蛋白去甲基化酶 `[背景补充]`），引起 DNA、组蛋白与 RNA 广泛高甲基化，驱动恶性转化与上皮-间质转化（EMT）（Xiao et al., 2012；Sciacovelli et al., 2016）。
   - **mtROS 信号与细胞死亡调控**：原文在多处提及线粒体 ROS 的信号功能——包括 *Kras* 驱动肺腺癌致瘤性（Weinberg et al., 2010）、富马酸结合谷胱甘肽放大 ROS 信号（Sullivan et al., 2013）、mROS/HIF-1α 介导淋巴瘤对双胍类药物的代谢重塑耐药（Khan et al., 2019），以及线粒体 ROS 驱动抗原特异性 T 细胞激活（Sena et al., 2013）。在细胞死亡调控方面，原文提及淋巴系统肿瘤对 BCL-2 抑制剂耐药由线粒体代谢重编程驱动（Guièze et al., 2019），且 MYC 与抗凋亡蛋白 MCL1 协同上调 OXPHOS 以维系化疗耐药乳腺癌干细胞（Lee et al., 2017）；至于线粒体外膜透化（MOMP）、铁死亡（Ferroptosis）等经典死亡执行细节，**原文未报告**（`[背景补充]`：线粒体作为内源性凋亡与脂质过氧化枢纽，其膜电位与谷胱甘肽/CoQH₂ 稳态亦直接决定细胞死亡阈值）。

![vasan2020_illust2_oncometabolite_plasticity](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_illust2_oncometabolite_plasticity.webp)

> [!tip] 原理插图导读：TCA“断路”肿瘤的生存哲学
> 本图对比了 *FH*/*VHL* 缺失与 *SDH* 缺失两类肿瘤如何在氧化型 TCA 受阻后开辟截然不同的代偿旁路（还原性羧化 vs. 丙酮酸羧化酶），并殊途同归地通过累积结构类似物（富马酸、L-2-HG、琥珀酸）锁死 $\alpha$-KG 依赖性去甲基化酶。这解释了为何即便是最具“糖酵解表型”的肾癌（ccRCC），依然存在靶向谷氨酰胺分解（如 CB-839）的线粒体脆弱性。

---

## 三、靶向线粒体代谢的药物全景：从机制到临床转化

### 3.1 靶向 ETC 复合物 I：二甲双胍（Metformin）的双重机制、OCT3 门槛与耐药图谱

作为 2 型糖尿病一线药物，[[二甲双胍|Metformin]] 是目前临床抗肿瘤证据最丰富的线粒体复合物 I 抑制剂。早期流行病学回顾研究发现服用二甲双胍的糖尿病患者癌症发病率下降、确诊后生存期延长；且小鼠抗肿瘤实验所用血药浓度与人类临床剂量具有可比性（Chandel et al., 2016；Dowling et al., 2016）。原文明确指出：==人类抗肿瘤有效剂量预计约为 **1,750 mg/day**，接近常规降糖剂量（**1,000 mg/day**）的两倍，但仍远低于最大耐受剂量（MTD）==。

近期关键临床进展包括：
- **晚期肺腺癌 II 期随机对照试验**（Arrieta et al., 2019）：二甲双胍联合标准 EGFR-TKI 显著延长无进展生存期（PFS）与总生存期（OS）；
- **卵巢癌 II 期临床试验**（Brown et al., 2020）：二甲双胍治疗组表现出优于预期的 OS；
- **乳腺癌多中心 III 期临床试验**（NCIC CTG MA.32，Goodwin et al., 2015）：多伦多大学牵头，采用 1,750 mg/day 剂量评估辅助治疗疗效（原文发表时尚待揭盲）。

**二甲双胍的两条非互斥抗肿瘤机制**：
1. **系统性间接途径**：抑制肝糖异生 $\to$ 改善胰岛素敏感性并降低循环胰岛素与 IGF 水平 $\to$ 削弱促癌 PI3K 信号通路。但该机制**仅适用于胰岛素受体（IR）/IGFR 阳性的胰岛素响应型肿瘤**。
2. **肿瘤细胞自主途径（核心主机制）** ⭐：直接抑制线粒体 ETC **复合物 I**（El-Mir et al., 2000；Owen et al., 2000；Wheaton et al., 2014），患者卵巢癌整合代谢组学证实其主要疗效源于靶向肿瘤细胞内源性线粒体代谢（Liu et al., 2016），在乳腺癌中则表现为 TCA 循环中间体显著耗竭（Janzer et al., 2014）。

**为何二甲双胍安全性极高？——OCT3 转运门控与 $\Delta\Psi_m$ 可逆富集**：
- 二甲双胍在生理 pH 下带正电荷，无法自由跨膜，必须依赖**[[有机阳离子转运蛋白|Organic Cation Transporters, OCTs]]** 进入细胞。正常组织中仅肾、肠、肝高表达 OCTs，从而限制了全身非特异性线粒体毒性。
- 作者团队在二甲双胍敏感的 A549 人肺腺癌细胞中开展了代谢基因库 CRISPR 功能筛选（原文 Figure S1–S2），结果明确指出：==**OCT3（*SLC22A3*）缺失是导致二甲双胍耐药的首位基因**==。头颈部鳞癌（HNSCC）与乳腺癌研究亦独立验证了 OCT3 表达的必要性（Cai et al., 2019；Madera et al., 2015）。因此，未来临床试验应像检测 HER2 指导赫赛汀用药一样，通过 **OCT 表达筛选获益人群**。
- 进入胞质后，带正电的二甲双胍依赖**高线粒体膜电位（$\Delta\Psi_m$）**在基质内发生**可逆性富集**（Bridges et al., 2014；Wheaton et al., 2014）——一旦复合物 I 受抑导致 $\Delta\Psi_m$ 下降，药物便停止过度蓄积，形成天然“自限性负反馈刹车”。利用 $^{18}\text{F-BnTP}$ PET 影像定量肿瘤 $\Delta\Psi_m$，可直接无创预测复合物 I 抑制剂的疗效（Momcilovic et al., 2019）。
- **合成致死新靶群**：同源重组修复缺陷（HRD，如 *BRCA* 突变）肿瘤高度依赖线粒体再生 ATP 以支持 PARP 依赖性 DNA 修复，因此对二甲双胍高度敏感（Lahiguera et al., 2020）。

![vasan2020_illust3_metformin_oct3_resistance](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_illust3_metformin_oct3_resistance.webp)

> [!tip] 原理插图导读：二甲双胍的“双重门控”与四大耐药逃逸
> 左半部分清晰刻画了二甲双胍实现高治疗指数的物理学基础：**细胞膜 OCT3 门控 + 线粒体内膜 $\Delta\Psi_m$ 电位驱动可逆富集**。右半部分汇总了临床与临床前发现的四大适应性耐药机制（为联合用药提供直接靶点）：① 乳腺癌患者药效学证实的**葡萄糖摄取通量增加与 OXPHOS 基因转录代偿上调**（Lord et al., 2018）；② **BACH1 或 mROS/HIF-1α 激活**驱动代谢重塑（Lee et al., 2019；Khan et al., 2019）；③ **下调丝氨酸一碳代谢通量**以缓解呼吸链受阻时的线粒体 NADH 蓄积毒性（Yang et al., 2020）；④ **肿瘤相关巨噬细胞（TAM）浸润**介导微环境适应性耐药（Kurelac et al., 2019）。

### 3.2 靶向 TCA 循环核心酶与谷氨酰胺补给：CPI-613 与 CB-839

![vasan2020_fig4](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_fig4.webp)

**原文献 Figure 4 逐要素精讲（*TCA Cycle Feeds Multiple Biosynthetic Pathways*）**：
Figure 4 以完整的酶学网络呈现了 TCA 循环的碳流入（PDH、PC、谷氨酰胺经 GLS $\to$ 谷氨酸 $\to$ GLUD1/GOT2/GPT2 $\to \alpha$-KG）、氧化还原产出（3 分子 NADH、1 分子 $\text{FADH}_2$、1 分子 GTP）、生物合成出口（柠檬酸 $\to$ 脂肪酸/固醇；琥珀酰-CoA $\to$ 卟啉/血红素；OAA $\to$ 天冬氨酸 $\to$ 嘌呤/嘧啶，以及 PEP $\to$ 糖异生）与两大处于中后期临床试验的明星抑制剂：

1. **CPI-613（Devimistat）——靶向 $\alpha$-KGDH 与 PDH**：
   - 首创硫辛酸类似物（lipoate analog），通过氧化还原机制同时抑制两个依赖硫辛酸辅因子的关键多酶复合物：**$\alpha$-酮戊二酸脱氢酶（$\alpha$-KGDH）**与**丙酮酸脱氢酶（PDH）**（Stuart et al., 2014）。
   - 尽管其精确抗癌机制尚未完全阐明，但 I/II 期临床在胰腺癌（联合 FOLFIRINOX）与 AML 中显示出显著的治疗指数（`NCT01835041`）。原文发表时，CPI-613 正开展针对复发/难治性 AML（`NCT03504410`）与转移性胰腺腺癌（`NCT03504423`）的两项 **III 期临床试验**。（*注：作者声明通讯作者 N.S.C. 担任研发方 Raphael Pharmaceuticals 的科学顾问委员会成员*）。
2. **CB-839（Telaglenastat）——靶向线粒体谷氨酰胺酶 GLS1**：
   - 谷氨酰胺是补充 TCA 碳池的首要底物，基因工程胰腺癌小鼠 `[U-13C]glutamine` 示踪（Hui et al., 2017）及人类肾癌示踪（Courtney et al., 2018）均证实其对 TCA 循环的显著贡献。
   - **CB-839** 抑制线粒体 **GLS1**（阻断谷氨酰胺 $\to$ 谷氨酸，进而切断 $\alpha$-KG 补给与谷胱甘肽合成），在 *KEAP1* 缺失肺腺癌、肾细胞癌及 *MYC* 驱动肝癌/淋巴瘤小鼠模型中疗效显著。
   - 临床试验：联合 mTOR 抑制剂 Everolimus（`NCT03163667`）或多靶点 TKI Cabozantinib（`NCT03428217`）治疗晚期/转移性肾细胞癌处于 **II 期临床**，同时在血液肿瘤与 NSCLC 中推进 I/II 期试验。未来可通过术中 `[U-13C]glutamine` 示踪直接筛选谷氨酰胺依赖型患者。

### 3.3 靶向线粒体代谢药物全景与临床转化对比表

为保证零幻觉与领域完整性，下表严格区分**原文直接论述/引用的药物**与**原文未具名或未报告的 `[背景补充]` 药物**：

| 药物/化合物 | 分子靶点与作用机制 | 敏感生物标志物 / 适应症 | 临床阶段（截至原文 2020） | 毒性、治疗窗口与局限性 |
| :--- | :--- | :--- | :--- | :--- |
| **Metformin（二甲双胍）** | ETC 复合物 I 抑制剂（+ 降循环胰岛素/IGF） | **OCT3（*SLC22A3*）高表达**、高 $\Delta\Psi_m$（$^{18}\text{F-BnTP}$ PET）、*BRCA*/HRD、IR/IGFR 阳性；NSCLC、卵巢癌、乳腺癌 | II 期阳性（NSCLC/卵巢癌）；III 期进行中（乳腺癌 MA.32，1,750 mg/day） | 治疗窗口宽（远低于 MTD）；受 OCT3 异质性与 BACH1/HIF-1α/糖酵解代偿限制 |
| **Phenformin（苯乙双胍）** | 亲脂性双胍类，ETC 复合物 I 抑制剂 | **LKB1 缺失** NSCLC、低糖微环境（Birsoy 2014；Shackelford 2013） | 临床前/历史退市 | `[背景补充]` 无需 OCT 即可跨膜，导致严重**乳酸酸中毒** DLT 而限制临床应用（原文未报告具体 DLT 比例） |
| **Papaverine（罂粟碱）** | ETC 复合物 I 抑制剂（降低耗氧、缓解瘤内缺氧） | 实体瘤**放疗增敏**（Benej et al., 2018） | FDA 已批准（老药新用），放疗增敏处临床前 | 通过改善瘤内氧合增强放疗杀伤，安全性基础良好 |
| **IACS-010759**（原文引用 Molina 2018，未具名） | 高效选择性 ETC 复合物 I 抑制剂 `[背景补充]` | 高 OXPHOS 依赖型 AML、脑肿瘤、套细胞淋巴瘤、*PTEN* 缺失肿瘤 | 临床前 / I 期 `[背景补充]` | `[背景补充]` 临床 I 期因**外周神经病变**与**乳酸酸中毒**等 DLT 导致治疗窗口极窄（原文未报告临床毒性细节） |
| **BAY 87-2243** `[背景补充]` | ETC 复合物 I 抑制剂（阻断 HIF-1 激活） | 黑色素瘤、高 OXPHOS 实体瘤 | **原文未报告**（`[背景补充]` I 期因毒性终止） | `[背景补充]` 剂量限制性呕吐与潜在神经/代谢毒性 |
| **Gboxin**（原文引用 Shi 2019，未具名） | 氧化磷酸化 / ATP 合酶抑制剂 `[背景补充]` | 胶质母细胞瘤（GBM，高 $\Delta\Psi_m$ 富集） | 临床前 | 依赖高 $\Delta\Psi_m$ 富集实现一定选择性，临床安全性待验证 |
| **Leflunomide / 新一代 DHODH 抑制剂**（如 BAY 2402234 `[背景补充]`） | 抑制线粒体内膜外侧 **DHODH**，阻断嘧啶从头合成 | SCLC、AML、TNBC、*KRAS* 突变、*PTEN* 缺失肿瘤 | Leflunomide 已获 FDA 批准（风湿性关节炎）；抗肿瘤处临床前/早期临床 | 需验证人类实体瘤与血液瘤的治疗窗（骨髓抑制/肝毒性为常见顾虑 `[背景补充]`） |
| **CPI-613（Devimistat）** | 硫辛酸类似物，抑制 TCA 关键酶 **$\alpha$-KGDH 与 PDH** | 复发/难治 AML、转移性胰腺腺癌 | **III 期临床**（`NCT03504410`, `NCT03504423`） | I/II 期治疗指数良好；对肿瘤微环境免疫细胞的影响尚待明确 |
| **CB-839（Telaglenastat）** | 线粒体谷氨酰胺酶 **GLS1** 抑制剂 | **KEAP1 缺失**肺腺癌、RCC、*MYC* 驱动肝癌/淋巴瘤、体内 `[U-13C]` 谷氨酰胺示踪阳性 | **II 期临床**（RCC 联合 Everolimus/Cabozantinib：`NCT03163667`, `NCT03428217`） | 单药易受代谢代偿限制；需注意对效应 T 细胞的时序影响 |
| **JHU083** | 谷氨酰胺拮抗剂 DON 的肿瘤微环境激活前药 | 实体瘤联合免疫检查点阻断（Leone et al., 2019） | 临床前 | 微环境选择性激活克服了传统 DON 的胃肠道剧毒，且增强 T 细胞 OXPHOS |
| **线粒体翻译/稳态抑制剂**（如 Tigecycline、Gamitrinib `[背景补充]`） | 抑制线粒体核糖体翻译或触发 mtUPR 削弱 ETC 稳定（Skrtić 2011；Siegelin 2011；Kuntz 2017） | 治疗耐药 CML 干细胞、AML、MAPK 抑制剂耐药黑色素瘤 | 临床前 / 老药重定位 | 需警惕对高耗能正常组织（心肌、造血干细胞）的长期线粒体毒性 |
| **IDH1/2 突变抑制剂（Ivosidenib/Enasidenib）& ClpP 激动剂（ONC201）** | 抑制突变 IDH 减少 D-2-HG；激活线粒体蛋白酶 ClpP 降解 ETC 亚基 `[背景补充]` | *IDH1/2* 突变 AML/胶质瘤；H3K27M 胶质瘤 | **原文未报告**（仅 Fig 5 提及 2-HG NMR 成像） | `[背景补充]` Ivosidenib/Enasidenib 已获 FDA 批准，代表最成功的突变酶精准靶向范例 |

> [!warning] 治疗窗口与特殊基因背景的补充辨析
> 原文特别指出：**为什么某些正常组织（如心肌、神经元）不会在二甲双胍治疗下崩溃，而其他强效 ETC 抑制剂却常面临严峻的剂量限制性毒性？** 核心在于药物动力学与转运体分布（OCT3 门控 + 膜电位可逆富集）。此外，对于近年来备受关注的 *SMARCA4*（SWI/SNF 染色质重塑复合物亚基）缺失肺腺癌对 OXPHOS 抑制剂（如 IACS-010759）的合成致死敏感性，**原文未报告**（`[背景补充]`：Lissanu Deribe 等人在 2018 年 *Nature Medicine* 证实 *SMARCA4* 突变肿瘤因 PGC1α 驱动高 OXPHOS 依赖而对 Complex I 抑制高度敏感）。

---

## 四、精准患者分层、理性联合策略与免疫代谢平衡

### 4.1 代谢依赖的动态演化：残余耐药细胞与脑转移灶的“OXPHOS 复兴”

肿瘤的代谢脆弱性并非一成不变，而是随疾病分期（起始 $\to$ 增殖 $\to$ 转移 $\to$ 治疗耐药）动态演进（Faubert et al., 2020）。原文敏锐地提炼出一个跨癌种的共性规律：
- **治疗后残余耐药群体（Persister / Resistant Cells）**：经历化疗、抗血管生成治疗或靶向治疗（如致癌 *BRAF*、*KRAS* 抑制剂及 BCL-2 抑制剂）后幸存并复发的肿瘤细胞，往往因糖酵解受抑而**高度依赖线粒体 OXPHOS 维持存活与再生**（Viale et al., 2014；Farge et al., 2017；Kuntz et al., 2017；Guièze et al., 2019）。
- **远端转移灶**：人类黑色素瘤脑转移灶显著富集氧化磷酸化基因集（Fischer et al., 2019）。尽管晚期/耐药肿瘤为何普遍转向线粒体依赖的深层原因尚不完全清楚，但这构成了一个极具临床价值的泛癌联合靶点。

```mermaid
flowchart TD
    A["肿瘤发生与治疗演进周期"] --> B["初始增殖期：糖酵解与 TCA 双轨高通量"]
    B --> C{"遭遇临床治疗压力<br/>化疗 / 抗血管生成 / BRAF·KRAS 靶向"}
    C --> D["糖酵解受抑，残余耐药群体与脑转移灶<br/>高度依赖线粒体 OXPHOS"]
    D --> E["理性联合干预：ETC / TCA 抑制剂<br/>Metformin · CPI-613 · DHODHi"]
    B --> F["微环境缺氧导致放疗抵抗"]
    F --> G["Complex I 抑制剂（如 Papaverine）<br/>降低耗氧 → 缓解瘤内缺氧 → 放疗增敏"]
    B --> H["单一抑制糖酵解或线粒体触发代谢逃逸"]
    H --> I["双通道阻断：<br/>PI3Ki / SGLT2i / LDHi + Metformin<br/>或 Metformin + CB-839 / CPI-613"]
```

### 4.2 多模态联合用药逻辑与精准分层框架

![vasan2020_fig5](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_fig5.webp)

**原文献 Figure 5 逐要素精讲（*Rational Design of Metabolic Cancer Therapy*）**：
Figure 5 构建了从“诊断分层”到“联合治疗”的闭环临床路径：
1. **双维精准分层输入**：
   - **肿瘤遗传学（Cancer Genetics）**：DNA 测序与 RNA 测序（识别 *OCT3* 表达、*BRCA*/HRD、*KEAP1*、*LKB1*、*VHL*/*FH*/*SDH* 突变等）；
   - **代谢分子影像（Imaging）**：PET 显像包括 $^{18}\text{F-FDG}$（葡萄糖摄取）与 **$^{18}\text{F-BnTP}$**（直接量化线粒体膜电位 $\Delta\Psi_m$），以及磁共振波谱成像（Imaging NMR）无创检测 **2-HG**。
2. **靶向代谢抑制剂 + 标准治疗联合矩阵**：
   - **阻断糖酵解代偿**：联合 **PI3K 抑制剂**、FDA 已批准的 **SGLT2 抑制剂（格列净类 Gliflozins**，在早期肺腺癌中疗效显著，Scafoglio et al., 2018），或 **LDH 抑制剂**（迫使丙酮酸转向线粒体氧化，从而人为制造对二甲双胍的合成致死依赖，Oshima et al., 2020）。注：成年小鼠敲除己糖激酶 2（*HK2*）耐受良好且不损伤 T 细胞免疫（Mehta et al., 2018），但目前缺乏能区分 HK2 与广泛表达的 HK1 的临床选择性药物。
   - **双线粒体靶点联合**：二甲双胍抑制葡萄糖氧化后，前列腺癌等肿瘤会代偿性上调谷氨酰胺还原性羧化（Fendt et al., 2013；Griss et al., 2015），因此将 Metformin 与 **CB-839**、**CPI-613** 或 **DHODH 抑制剂**联用具有严密机理逻辑，但核心瓶颈仍在于组合方案的**治疗指数**。

### 4.3 免疫代谢的双刃剑：靶向线粒体与免疫检查点阻断（ICB）的博弈 ⭐

免疫检查点阻断（ICB，如抗 PD-1）与过继细胞治疗（ACT）已成为肿瘤治疗基石，但**活化的免疫细胞与肿瘤细胞共享大量代谢通路**（Andrejeva & Rathmell, 2017），构成了代谢药物临床转化的最大隐忧：

- **广谱 ETC 抑制的免疫抑制风险**：
  - 初始 T 细胞识别抗原并接受共刺激后，同步上调糖酵解与 TCA 通量；抑制线粒体 ETC 会直接削弱**效应 T 细胞增殖**（Bailis et al., 2019；Sena et al., 2013；Tarasenko et al., 2017）以及**调节性 T 细胞（Treg）的免疫抑制功能**（Chapman et al., 2018；Fu et al., 2019；Weinberg et al., 2019）。
  - 维持持久抗肿瘤免疫的**记忆 CD8⁺ T 细胞**高度依赖 TCA 循环代谢物（Geltink et al., 2018）；且肿瘤微环境（TME）本身营养匮乏，常已诱发浸润 CD8⁺ T 细胞发生线粒体功能障碍（Scharping et al., 2016），此时增强而非抑制 T 细胞线粒体功能反而能提升抗肿瘤免疫（Chamoto et al., 2017；Siska et al., 2017）。
- **谷氨酰胺阻断的“分化重塑”奇效**：
  - 虽然 TCR 刺激经 MYC 上调谷氨酰胺转运体 SLC1A5（ASCT2），且基因敲除 *GLS* 会损害 T 细胞激活与 Th17 分化，但**短暂的药理学 GLS 抑制**反而能增加 Th1 与细胞毒性 T 淋巴细胞（CTL）数量，增强抗肿瘤免疫（Johnson et al., 2018）。
  - 更具突破性的是，谷氨酰胺拮抗剂 DON 的前药 **JHU083** 可在肿瘤微环境中被特异性激活：它在饥饿肿瘤细胞的同时，却能触发效应 T 细胞的适应性代谢重塑——**反而增强 T 细胞的线粒体氧化代谢与抗肿瘤杀伤活性**，与抗 PD-1 产生显著协同（Leone et al., 2019）。

![vasan2020_illust4_immunometabolism_combination](../attachments/Zotero/vasan2020Mitochondrial/vasan2020_illust4_immunometabolism_combination.webp)

> [!tip] 原理插图导读：如何避免“杀敌一千，自损八百”？
> 本图浓缩了 Vasan 等人提出的精准肿瘤代谢治疗蓝图：左侧以**基因组学 + $\Delta\Psi_m$ PET 影像 + 术中 `[U-13C]` 同位素示踪**三联工具锁定真正依赖线粒体代谢的肿瘤亚群；右侧通过四大联合范式（清除高 OXPHOS 耐药残余、Papaverine 放疗增敏、糖酵解/双线粒体协同截断、JHU083/GLS 抑制联合 ICB）实现“精准打击肿瘤代谢弱点、保全甚至增强效应 T 细胞线粒体适能”的终极平衡。

```mermaid
flowchart LR
    subgraph S1["靶向代谢干预"]
        M1["广谱 ETC 抑制剂"]
        M2["短暂 GLS 抑制 / 前药 JHU083"]
    end
    subgraph S2["对肿瘤细胞的影响"]
        T1["耗竭 CoQ · NAD+ · 天冬氨酸与 ATP"]
        T2["切断谷氨酰胺补给，诱导饥饿凋亡"]
    end
    subgraph S3["对浸润免疫细胞的影响"]
        I1["抑制效应 T 细胞增殖与记忆 CD8+ T 适能<br/>同时削弱 Treg 抑制功能（双刃剑）"]
        I2["抑制 Th17，反而促进 Th1 / CTL 扩增<br/>增强 T 细胞线粒体 OXPHOS 适能"]
    end
    M1 --> T1
    M1 --> I1
    M2 --> T2
    M2 --> I2
    I2 --> C["与抗 PD-1 / PD-L1 免疫检查点阻断强烈协同"]
```

---

## 五、高阶自测与深度思辨题

1. **为什么说“复合物 III 氧化泛醇（$\text{CoQH}_2$）再生泛醌（$\text{CoQ}$）”比单纯“产 ATP”更能代表 ETC 对肿瘤体内生长的必需功能？单用复合物 I 抑制剂与复合物 III 抑制剂在影响 DHODH 活性上有何本质区别？**

> [!success]- 参考答案
> 1. 即使在糖酵解能够代偿部分 ATP 的肿瘤细胞中，快速增殖仍严格需要两个依赖氧化型 $\text{CoQ}$ 的非产能生物合成过程：① 复合物 I/II 将电子交给 $\text{CoQ}$ 以再生 $\text{NAD}^+$ 和 $\text{FAD}$，驱动氧化型 TCA 循环合成草酰乙酸/天冬氨酸等大分子前体；② 锚定于线粒体内膜外侧的 **DHODH** 将二氢乳清酸氧化为乳清酸时，必须以 $\text{CoQ}$ 为电子受体，从而支撑嘧啶从头合成。复合物 III 是氧化 $\text{CoQH}_2$ 再生 $\text{CoQ}$ 的唯一核心枢纽（Martinez-Reyes et al., 2020）。
> 2. **本质区别**：单用复合物 I 抑制剂虽阻断 NADH 氧化与 TCA 循环，但复合物 III 仍能持续将 $\text{CoQH}_2$ 氧化回 $\text{CoQ}$，因此 $\text{CoQ}$ 池并未枯竭，DHODH 仍可正常向 $\text{CoQ}$ 传递电子维系嘧啶合成；而抑制复合物 III 会同时切断两条轨道，导致氧化型 TCA 与 DHODH 嘧啶合成同步崩溃。

2. **既然二甲双胍靶向所有正常细胞都拥有的线粒体复合物 I，为何它在高达 1,750 mg/day 的抗肿瘤探索剂量下仍远低于最大耐受剂量（MTD），而苯乙双胍或 IACS-010759 等强效复合物 I 抑制剂却容易引发严重毒性？**

> [!success]- 参考答案
> 二甲双胍的高治疗指数源于**双重物理/转运门控**：
> 1. **细胞膜转运门控**：二甲双胍在生理 pH 下带正电且亲水性强，必须依赖有机阳离子转运蛋白（如 **OCT3/SLC22A3**）才能进入细胞；正常组织仅在肝、肾、肠等有限器官表达 OCTs，避免了广泛的神经元/心肌穿透。
> 2. **线粒体膜电位自限性可逆富集**：带正电的二甲双胍依赖高 $\Delta\Psi_m$ 在基质中可逆富集；一旦复合物 I 被部分抑制、$\Delta\Psi_m$ 下降，其富集驱动力随之减弱，形成“自我刹车”。
> 3. 相比之下，苯乙双胍（亲脂性高）或 IACS-010759（高亲和力直接穿透）不依赖 OCT 转运体即可在全身高耗能正常组织（如外周神经、骨骼肌）强力阻断呼吸链，从而极易诱发乳酸酸中毒与外周神经病变等剂量限制性毒性。

3. **比较 *FH* 缺失（HLRCC）、*SDH* 缺失（副神经节瘤）与 *VHL* 缺失（ccRCC）三类肿瘤在 TCA 循环阻断机制、代偿性碳流途径以及致癌代谢物种类上的异同。**

> [!success]- 参考答案
> - **阻断机制异同**：*FH* 与 *SDH* 缺失属于 TCA 酶基因胚系突变叠加体细胞 LOH 导致的**直接酶学断路**；而 *VHL* 缺失的 ccRCC 拥有完整的 TCA 酶系，但因 HIF 持续稳定转录抑制 PDH 活性，形成**调控性氧化受抑**。
> - **代偿性碳流途径**：*FH* 缺失与 *VHL* 缺失肿瘤均依赖谷氨酰胺驱动的**还原性羧化**（$\alpha$-KG $\to$ 柠檬酸）提供脂质等生物合成前体；而 *SDH* 缺失肿瘤则高度依赖**丙酮酸羧化酶（PC）**将丙酮酸羧化为 OAA 以维系天冬氨酸与核苷酸合成。
> - **共同表观遗传机制**：三者分别累积**富马酸（FH）**、**琥珀酸（SDH）**与 **L-2-HG（VHL）**，三类致癌代谢物均作为 $\alpha$-KG 结构类似物竞争性抑制 $\alpha$-KG 依赖性双加氧酶，引发 DNA、组蛋白与 RNA 高甲基化，驱动恶性转化与 EMT。

4. **为什么抑制实体瘤的线粒体复合物 I（如使用罂粟碱 Papaverine）反而能增强放射治疗的杀伤效果？请结合瘤内氧分压阈值解释其机制。**

> [!success]- 参考答案
> 实体瘤因血管结构异常常存在严重的瘤内缺氧，而缺氧会大幅削弱放疗诱导的氧固定（ROS 介导 DNA 双链断裂）杀伤效应。由于线粒体 ETC 在氧浓度低至 **0.5% $\text{O}_2$** 时仍能高效耗氧运转，肿瘤细胞自身的线粒体呼吸是加剧瘤内缺氧的重要推手。使用复合物 I 抑制剂（如 FDA 已批准的罂粟碱 Papaverine）可迅速降低肿瘤细胞的耗氧速率，使有限的血管供氧得以向肿瘤深部弥散，从而**提高瘤内氧分压、缓解缺氧**，显著增强放疗敏感性（Benej et al., 2018）。

5. **在设计“代谢抑制剂 + 抗 PD-1 免疫检查点阻断”联合方案时，为何直接联用广谱 ETC 抑制剂可能适得其反，而谷氨酰胺前药 JHU083 却能产生强烈协同？**

> [!success]- 参考答案
> 1. **广谱 ETC 抑制剂的陷阱**：虽然抑制 ETC 能削弱 Treg 的免疫抑制功能，但同时也直接损伤效应 T 细胞的增殖与记忆 CD8⁺ T 细胞的 TCA 代谢依赖；加之肿瘤微环境中浸润的 CD8⁺ T 细胞本就处于线粒体功能受损状态，进一步抑制 ETC 极易削弱抗肿瘤免疫应答。
> 2. **JHU083 的差异化重塑**：JHU083 在肿瘤微环境中特异性释放谷氨酰胺拮抗剂 DON，一方面剥夺肿瘤细胞依赖的谷氨酰胺补给与糖酵解/氧化代谢，另一方面却能诱发效应 T 细胞的代谢适应性重塑——显著上调效应 T 细胞的线粒体氧化代谢（OXPHOS）适能并促进 Th1/CTL 扩增与长效存活，从而打破微环境免疫抑制，与抗 PD-1 形成强烈协同（Leone et al., 2019）。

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
