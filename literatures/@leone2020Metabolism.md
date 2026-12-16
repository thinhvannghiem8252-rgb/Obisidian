---
title: Metabolism of immune cells in cancer
tags:
- Literature/TumorMetabolism
- tumor-metabolism/immunometabolism
- tumor-metabolism/tme
- immunology/t-cell-metabolism
- immunotherapy/metabolic-reprogramming
- literature/nature-reviews-cancer
authors:
- Robert D Leone
- Jonathan D Powell
journal: Nature Reviews. Cancer
year: 2020
doi: 10.1038/s41568-020-0273-y
status: 精读完成
related: []
collections:
- 肿瘤代谢/4. 肿瘤微环境（TME）与肿瘤免疫代谢
citekey: leone2020Metabolism
zotero-key: IB2HKJXX
zotero_uri: zotero://select/library/items/IB2HKJXX
published: 2020-09
---

# Metabolism of immune cells in cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/IB2HKJXX)
> - **PDF 附件**：[Leone and Powell - 2020 - Metabolism of immune cells in cancer.pdf](zotero://open-pdf/library/items/QX7R8MXH)
> - **Citekey**：`@leone2020Metabolism`

---

> [!abstract] 文献核心定位与范式跃迁
> 本综述由约翰斯·霍普金斯大学 Bloomberg~Kimmel 肿瘤免疫治疗研究所的 **Robert D. Leone** 与 **Jonathan D. Powell** 撰写（*Nature Reviews Cancer*, 2020, 20: 516–531），系统构建了“==肿瘤代谢即免疫检查点（Tumour metabolism itself is a checkpoint）==”的理论框架。文章的核心洞见在于：尽管增殖期肿瘤细胞与活化效应免疫细胞在宏观上共享有氧糖酵解、谷氨酰胺回补与氨基酸合成等代谢通路，但两者及不同免疫亚群之间存在本质的**代谢异质性（metabolic heterogeneity）与代谢可塑性差值（differential metabolic plasticity）**。精准识别并利用这一差值，既可在代谢层面瓦解肿瘤与免疫抑制细胞，又能逆向赋能抗肿瘤效应细胞与记忆细胞，从而打破免疫检查点阻断（ICB）与过继性细胞治疗（ACT/CAR-T）的耐药瓶颈。

---

## 一、 肿瘤微环境（TME）的代谢失衡与免疫图景

### 1.1 肿瘤代谢作为物理化学免疫检查点

传统肿瘤代谢研究将氧充足条件下葡萄糖经[[有氧糖酵解|Aerobic glycolysis]]转化为乳酸的现象——即[[瓦博格效应|Warburg effect]]——视为恶性肿瘤的标志。然而，Leone 与 Powell 指出，肿瘤代谢具有高度异质性，除有氧糖酵解外，线粒体[[氧化磷酸化|Oxidative phosphorylation, OXPHOS]]同样对肿瘤生长与增殖至关重要。高速运转的肿瘤代谢叠加结构紊乱、渗漏的肿瘤微血管（leaky blood vessels），在[[肿瘤微环境|Tumour microenvironment, TME]]中共同塑造出四大病理微环境特征：**营养剥夺（nutrient depletion）**、**缺氧（hypoxia）**、**酸中毒（acidosis）**与**免疫毒性代谢物堆积（toxic metabolite accumulation）**。

⭐ **常被忽视的酸化来源**：TME 的胞外酸化不仅源自糖酵解产生的乳酸与 $\text{H}^+$ 共转运外排；在**中度缺氧区域（moderately hypoxic regions）**，线粒体呼吸产生的 $\text{CO}_2$ 可经胞外[[碳酸酐酶|Carbonic anhydrase]]水合生成碳酸氢根与质子，构成氧化代谢驱动的重要酸化通路：

$$\text{CO}_2 + \text{H}_2\text{O} \xrightarrow{\text{Extracellular Carbonic Anhydrase}} \text{HCO}_3^- + \text{H}^+$$

这种微环境酸化不仅直接削弱效应 T 细胞功能，还能直接诱导酸敏感型免疫检查点通路激活（如 Ref. 13 所示的酸性 pH 选择性配体 [[VISTA|V-domain Ig suppressor of T cell activation]]）。同时，肿瘤细胞表面的免疫检查点信号（如 PD-1、PD-L1、B7-H3）自身亦可正向驱动肿瘤 AKT–mTOR 通路与糖酵解，进一步加剧 TME 葡萄糖耗竭；反之，免疫检查点阻断抗体（anti-PD-1/PD-L1、anti-CTLA-4）可通过抑制肿瘤细胞糖酵解、回升 TME 葡萄糖浓度，从而解除对浸润 T 细胞糖酵解与细胞因子分泌的代谢压制。

> [!info] 物理直觉类比：生态位竞争与“代谢焦土”
> 可将实体瘤微环境视为一个供水管道破损（异常血管网）且高耗能工厂（肿瘤细胞）全速运转的封闭街区：工厂不仅抢占了几乎全部燃料与氧气（营养剥夺与缺氧），还持续向公共空间排放酸性废水与有毒副产物（乳酸、$\text{H}^+$、腺苷、犬尿氨酸、$\text{K}^+$）。同样需要高燃料补给才能作战的“消防与特警部队”（$\text{T}_{\text{eff}}$、NK、M1、DC）在此陷入燃料断供与中毒瘫痪；而擅长利用废料或低能耗潜伏的“维稳破坏者”（$\text{T}_{\text{reg}}$、M2 TAM）反而获得生态位优势。

![leone2020_fig1](../attachments/Zotero/leone2020Metabolism/leone2020_fig1.webp)

**原文献 Fig. 1 逐模块深度精讲（Cancer cell metabolism and derangements in the TME）**：
- **左侧微环境生态模块（Tumour microenvironment）**：展示了渗漏微血管（Leaky blood vessel）周围高度异质性的细胞生态，包含肿瘤细胞、$\text{T}_{\text{eff}}$ 细胞、$\text{T}_{\text{reg}}$ 细胞、[[髓源抑制细胞|Myeloid-derived suppressor cells, MDSCs]]、[[肿瘤相关巨噬细胞|Tumour-associated macrophages, TAMs]]、[[树突状细胞|Dendritic cells, DCs]] 与成纤维细胞（Fibroblast）。营养与氧气经畸形血管扩散受限，迅速被近血管端高代谢肿瘤细胞截留。
- **底部肿瘤细胞核心代谢网络（Cancer cell）**：
  1. **糖酵解及其三大合成代谢分支**：葡萄糖（Glucose）进入糖酵解生成葡萄糖-6-磷酸（G6P）、果糖-6-磷酸（F6P）与 3-磷酸甘油酸（3-PG），分别分流进入[[戊糖磷酸途径|Pentose phosphate pathway, PPP]]（提供 NADPH 维持氧化还原稳态与脂质合成，提供核糖-5-磷酸用于核苷酸合成）、[[己糖胺生物合成途径|Hexosamine biosynthesis pathway, HBP]]（合成 UDP-GlcNAc 调控蛋白糖基化与细胞信号）以及[[丝氨酸-甘氨酸-一碳代谢途径|Serine–glycine–one-carbon pathway, SGOC]]（支持氧化还原平衡、核苷酸、脂质与氨基酸/蛋白质合成）。
  2. **有氧糖酵解与线粒体排碳/回补耦合**：丙酮酸（Pyruvate）经有氧糖酵解转化为乳酸与 $\text{H}^+$ 外排，以快速再生 $\text{NAD}^+$ 维持糖酵解高通量，同时保留线粒体 [[三羧酸循环|Tricarboxylic acid cycle, TCA cycle]] 用于生物合成；谷氨酰胺（Glutamine）通过[[回补反应|Anaplerosis]]补充 TCA 循环碳骨架并提供氮源；柠檬酸（Citrate）转运至胞质裂解为乙酰辅酶 A（Acetyl-CoA）用于脂质合成；线粒体电子传递链（ETC）同时释放活性氧（ROS）及突变体衍生的 $(R)\text{-2-羟基戊二酸}$ ($R\text{-2-HG}$)。
- **顶部胞外酶促耗竭与坏死释放模块**：微环境内多种细胞表达胞外/胞内降解酶——[[吲哚胺 2,3-双加氧酶|Indoleamine 2,3-dioxygenase, IDO]] 将色氨酸转化为犬尿氨酸（Kynurenine）；[[精氨酸酶 1|Arginase 1, ARG1]] 将精氨酸转化为多胺（Polyamines）；胞外核苷酸酶 [[CD39]] 与 [[CD73]] 级联水解胞外 ATP 生成腺苷（Adenosine）；此外，肿瘤坏死（Necrosis）直接向胞外释放高浓度钾离子（$\text{K}^+$）。深蓝色图例标注被耗竭的营养底物，灰绿色图例标注累积的免疫抑制代谢物。

### 1.2 TME 免疫细胞谱系与代谢表型总览

TME 中的免疫浸润谱系分为**抗肿瘤效应臂**（适应性免疫：$\text{CD8}^+$ $\text{T}_{\text{eff}}$、常规 $\text{CD4}^+$ $\text{T}_{\text{conv}}$ 如 $\text{T}_{\text{H}}1$、$\text{CD8}^+$ $\text{T}_{\text{mem}}$、部分 B 细胞；固有免疫：NK 细胞、炎性巨噬细胞、交叉呈递 DC）与**免疫抑制臂**（$\text{CD4}^+\text{FOXP3}^+$ $\text{T}_{\text{reg}}$、MDSC、抑炎性 TAM、部分抑制性 B 细胞）。

![leone2020_illust1_immune_metabolic_spectrum](../attachments/Zotero/leone2020Metabolism/leone2020_illust1_immune_metabolic_spectrum.webp)

> [!tip] 原理插图导读：免疫细胞代谢谱系的二分规律
> 本图将 Leone & Powell (2020) Table 1 与正文机制整合为左右对照架构：左侧**抗肿瘤效应臂**普遍在活化瞬间切换至高通量有氧糖酵解与合成代谢分支（PPP、HBP、SGOC），以支撑爆发式克隆扩增与细胞因子/毒性颗粒合成（唯独静息态 $\text{T}_{\text{mem}}$ 以高备用呼吸容量的 OXPHOS 维持长期潜伏）；右侧**免疫抑制臂**则以线粒体 OXPHOS 与脂肪酸氧化（FAO）为主轴（MDSC 为糖酵解与 OXPHOS 双高），并具备耐受甚至利用 TME 低糖、高乳酸与缺氧环境的独特代谢弹性。

---

## 二、 各类肿瘤浸润免疫细胞的代谢重编程特征

### 2.1 抗肿瘤效应 T 细胞（$\text{CD4}^+_{\text{conv}}$ 与 $\text{CD8}^+$ $\text{T}_{\text{eff}}$）

静息初始（naive）T 细胞处于低耗能静息态；一旦 T 细胞受体（TCR）识别同源抗原并接收共刺激信号（如 CD28 激活 PI3K–AKT），细胞迅速启动剧烈的代谢重编程以支撑爆发性生物合成：

1. **动力学时序**：有氧糖酵解上调为超早期事件，在活化后 **6 h 内**即显著启动；TCA 循环与 OXPHOS 增强则在活化后 **24 h 内**跟进。
2. **转录主控开关**：[[MYC]] 与[[缺氧诱导因子-1|Hypoxia-inducible factor 1, HIF-1]] 均在 TCR 活化后上调（⭐ 注意：==HIF-1 在常氧条件下即可由 T 细胞活化直接诱导，不依赖缺氧==），共同上调葡萄糖转运体 **GLUT1**、限速酶 **HK2** 与丙酮酸激酶 **PKM1**。
3. **四大糖代谢分支耦合**：
   - **PPP 分支**：活化 $\text{CD4}^+$ 与 $\text{CD8}^+$ T 细胞显著增加葡萄糖向 PPP 的分流，生成的 **NADPH** 既是脂肪酸与质膜从头合成的还原力，也是维持氧化还原稳态的核心。适量线粒体 ROS 是活化必需信号，可促进 [[NFAT|Nuclear factor of activated T cells]] 依赖的 IL-2 表达，但失控 ROS 则产生细胞毒性。
   - **HBP 分支**：依赖葡萄糖与谷氨酰胺共同供底，生成 **UDP-GlcNAc** 介导蛋白 $O$-GlcNAc 糖基化修饰，是效应 $\text{CD4}^+$ 与 $\text{CD8}^+$ T 细胞克隆扩增与功能的关键控制点。
   - **SGOC 分支**：从 3-磷酸甘油酸分流生成丝氨酸、甘氨酸、NADPH 与叶酸循环一碳单位；体外与体内实验均证实 $\text{T}_{\text{eff}}$ 扩增高度依赖充足的丝氨酸代谢。
   - **TCA 循环与[[分解代谢外流|Cataplerosis]]**：未转化为乳酸的葡萄糖碳流进入 TCA 循环，其中间产物被持续抽离用于合成代谢——典型如柠檬酸输出至胞质重新生成乙酰辅酶 A，驱动膜脂与胆固醇合成。
4. **氨基酸转运与代谢依赖**：
   - 活化 T 细胞显著上调氨基酸转运体 **SLC7A5（LAT1）**、**SLC38A1（SNAT1）**、**SLC38A2（SNAT2）** 与 **SLC1A5（ASCT2）**。
   - **亮氨酸（Leucine）**：经 SLC7A5 摄取，激活 mTORC1 信号。小鼠模型中敲除 *Slc7a5* 会导致 $\text{T}_{\text{H}}1$、$\text{T}_{\text{H}}17$ 与 $\text{CD8}^+$ $\text{T}_{\text{eff}}$ 代谢衰竭，但**完全不影响 $\text{T}_{\text{reg}}$ 分化**。
   - **谷氨酰胺（Glutamine）**：在 MYC 驱动下经[[谷氨酰胺酶|Glutaminase, GLS]]转化为谷氨酸，再经[[谷氨酸脱氢酶 1|Glutamate dehydrogenase 1, GLUD1]]转化为 $\alpha$-酮戊二酸（$\alpha$-KG）回补 TCA 循环，并供给核酸与氨基酸合成氮源。
   - **精氨酸（Arginine）、色氨酸（Tryptophan）、半胱氨酸（Cysteine）与丝氨酸（Serine）**：均为效应 T 细胞维持增殖与活性的必需底物；外源补充精氨酸可显著提升 T 细胞适应度并促进中央记忆 T 细胞（$\text{T}_{\text{CM}}$）生成。
5. **脂质与胆固醇代谢的双刃剑**：
   - [[固醇调节元件结合蛋白|SREBP1 / SREBP2]] 分别驱动活化 T 细胞的从头脂质合成与胆固醇摄取，缺失 SREBP1/2 会严重损害 $\text{CD8}^+$ T 细胞扩增与效应功能。
   - **胆固醇酯化酶 ACAT1 的悖论**：敲除 *Acat1* 或使用小分子抑制剂 **avasimibe**（Table 2 亦列出 pactimibe）可提高质膜游离胆固醇含量，促进 TCR 成簇（clustering）与信号放大，增强小鼠过继治疗抗肿瘤疗效；然而，Ma 等人（Ref. 77）发现 TME 中**过高的胆固醇**会诱发内质网应激（ER stress）进而导致 T 细胞功能失调，提示靶向胆固醇代谢需精确把握胞内区室与剂量窗口。

### 2.2 记忆 T 细胞（$\text{CD8}^+$ $\text{T}_{\text{mem}}$）

与短命、高糖酵解的 $\text{T}_{\text{eff}}$ 不同，长寿命 $\text{CD8}^+$ $\text{T}_{\text{mem}}$ 细胞偏好依赖线粒体 **OXPHOS**，其标志性生物能特征为极高的[[备用呼吸容量|Spare respiratory capacity, SRC]]，使其在二次遭遇抗原时能够迅速拉升线粒体氧化产能。

> [!warning] 经典教条的实验纠偏：Etomoxir 脱靶效应与 FAO 依赖性重估
> 早期研究使用 CPT1A 抑制剂 **etomoxir** 得出“[[脂肪酸 $\beta$-氧化|Fatty acid $\beta$-oxidation, FAO]]是 $\text{T}_{\text{mem}}$、$\text{T}_{\text{reg}}$ 与 M2 巨噬细胞不可或缺的唯一供能途径”的结论。然而，T 细胞特异性 *Cpt1a* 基因敲除模型（Raud et al., 2018, Ref. 82）证实，早期表型主要源于高浓度 etomoxir（**200 $\mu$M**）的脱靶效应。修正后的准确认知是：CPT1A 在 $\text{CD8}^+$ $\text{T}_{\text{mem}}$ 中确实稳定高表达，FAO 参与支持 OXPHOS 与 SRC，但并非唯一底物来源；唯独[[组织驻留记忆 T 细胞|Tissue-resident memory T cells, T_RM]]特异性依赖 **FABP4 与 FABP5** 摄取胞外脂肪酸进行 FAO 以维持长期存活。

此外，$\text{T}_{\text{mem}}$ 的命运决定高度受控于**代谢物-表观遗传耦合**与**替代碳源可塑性**：
- TCA 循环中间产物（$\alpha$-KG、琥珀酸、富马酸）通过调控[[2-氧戊二酸依赖性双加氧酶|2-oxoglutarate-dependent dioxygenases, 2OGDD]]（依赖 $\alpha$-KG、$\text{Fe}^{2+}$、抗坏血酸与 $\text{O}_2$ 作为辅因子的去甲基化羟化酶家族）的活性，重塑染色质表观修饰，驱动 $\text{CD8}^+$ T 细胞向记忆表型分化。
- **乙酸（Acetate）代谢通路**：乙酸经线粒体 **ACSS1** 转化为乙酰辅酶 A 进入 TCA 循环供能，或经胞质 **ACSS2** 生成乙酰辅酶 A 参与脂肪酸合成及组蛋白/蛋白乙酰化修饰，成为 $\text{T}_{\text{mem}}$ 维持功能及在葡萄糖或谷氨酰胺受限时实现代谢挽救的关键燃料。
- **代谢可塑性的例外**：条件敲除 *Vhl* 强制维持持续性 HIF-1$\alpha$ 活性与糖酵解，在小鼠疫苗模型中反而能促进长寿命效应记忆 T 细胞（$\text{T}_{\text{EM}}$）形成，说明糖酵解与氧化代谢在记忆亚群分化中的分工远比简单的二元对立复杂。

### 2.3 耗竭 T 细胞（Exhausted $\text{CD8}^+$ T cells, $\text{T}_{\text{ex}}$，对应 Box 1）

在慢性病毒感染（如小鼠 LCMV clone 13、人 HCV）与实体瘤 TME 中，长期抗原刺激与共抑制受体（以 **PD-1** 为核心）信号共同驱动 $\text{CD8}^+$ T 细胞进入增殖停滞、细胞毒性丧失的[[T 细胞耗竭|T cell exhaustion]]状态。Box 1 揭示其底层驱动力是**线粒体生物能崩塌**：

- **PD-1–PGC-1$\alpha$ 抑制轴**：PD-1 信号直接抑制线粒体生物发生主调控因子 **PGC-1$\alpha$**（peroxisome proliferator-activated receptor-$\gamma$ co-activator 1$\alpha$）的表达，导致线粒体质量锐减、氧化代谢容量丧失及动力学紊乱（如肾细胞癌浸润 $\text{CD8}^+$ T 细胞呈现线粒体超极化与过高线粒体 ROS，体外可通过线粒体 ROS 清除剂或补充丙酮酸挽救）。同时，PD-1 信号亦抑制 mTORC1 与糖酵解活性。
- **临床相关性与可逆性**：慢性淋巴细胞白血病（CLL）患者外周静息 $\text{CD8}^+$ T 细胞的线粒体适应度受损，且回输 CAR-T 细胞的线粒体损伤程度与患者临床应答呈显著负相关；相反，在过继转移的 $\text{CD8}^+$ T 细胞中**强制过表达 PGC-1$\alpha$**，可重建线粒体生物发生并直接逆转功能耗竭，证明==代谢程序本身足以跨越并克服功能性耗竭==。

### 2.4 调节性 T 细胞（$\text{CD4}^+\text{FOXP3}^+$ $\text{T}_{\text{reg}}$）

$\text{T}_{\text{reg}}$ 通过竞争性消耗 IL-2、削弱 APC 共刺激、分泌 IL-10/TGF-$\beta$ 及生成腺苷发挥免疫抑制作用。其代谢程序与 $\text{T}_{\text{eff}}$ 呈镜像互补：
- **FOXP3 主导的氧化代谢重编程**：与 $\text{T}_{\text{eff}}$ 相比，$\text{T}_{\text{reg}}$ 葡萄糖摄取减少且 GLUT1 低表达，偏好依赖 TCA 循环、OXPHOS 与部分 FAO。谱系决定转录因子 **FOXP3** 直接抑制 MYC，推动代谢向 OXPHOS 与 $\text{NAD(H)}$ 氧化倾斜。⭐ 这一机制使 $\text{T}_{\text{reg}}$ 在**低糖、高乳酸的 TME 中获得绝对代谢优势**，完美抵抗乳酸诱导的增殖与功能抑制（Angelin et al., 2017, Ref. 149）。
- **代谢弹性与亚群分化**：尽管糖酵解并非 $\text{T}_{\text{reg}}$ 分化所必需，但高活性亚群——**效应型 $\text{T}_{\text{reg}}$（effector $\text{T}_{\text{reg}}$）**——需上调糖酵解以实现最佳抑制功能；此外，脑肿瘤模型中 $\text{T}_{\text{reg}}$ 特异性敲除 *Hif1a* 或经二氯乙酸（DCA）抑制糖酵解后，其向肿瘤内迁移受阻。
- **TME 信号的正向招募与争议**：葡萄糖或谷氨酰胺剥夺（致胞内 $\alpha$-KG 降低）使 $\text{CD4}^+$ T 细胞向 $\text{T}_{\text{reg}}$ 偏斜；缺氧通过趋化因子（如 CCL28）招募 $\text{T}_{\text{reg}}$ 并经腺苷–A2AR 信号促进其扩增；IDO1 介导的色氨酸耗竭与犬尿氨酸–AHR 轴强力诱导 $\text{FOXP3}^+$ $\text{T}_{\text{reg}}$。值得注意的是，缺氧诱导的 HIF-1$\alpha$ 对 $\text{T}_{\text{reg}}$ 稳定性存在文献争议：部分研究发现 HIF-1$\alpha$ 可直接上调 *FOXP3* 转录，另一些研究则报道 HIF-1$\alpha$ 与 FOXP3/ROR$\gamma$t 相互作用，反而去稳定 $\text{T}_{\text{reg}}$ 并促进 $\text{T}_{\text{H}}17$ 分化。

### 2.5 固有免疫效应与抑制谱系：NK、TAM（M1 vs M2）、MDSC、DC 与 B 细胞

1. **自然杀伤细胞（NK cells）**：
   - 负责 MHC-I 下调肿瘤细胞的非特异性杀伤（穿孔素、颗粒酶、FASL、TRAIL、IFN-$\gamma$、TNF）。IL-12 与 IL-15 刺激下同步上调**有氧糖酵解与 OXPHOS**，且该重编程严格依赖 **SREBP** 转录因子（TME 中升高的内源性 SREBP 抑制物 **27-羟基胆固醇**可抑制 NK 细胞代谢与功能）。
   - **TGF-$\beta$–FBP1 失能轴**：肺癌进展中肿瘤相关 TGF-$\beta$ 诱导 NK 细胞高表达糖异生关键酶[[果糖-1,6-二磷酸酶 1|Fructose-1,6-bisphosphatase, FBP1]]，强力阻断糖酵解导致 NK 细胞失能与凋亡；药理抑制 FBP1 可恢复糖酵解与杀伤活性（该挽救效应可被 2-DG 阻断）。此外，低精氨酸、缺氧（下调活化受体 **NKp46、NKp30**）、乳酸/低 pH（抑制 NFAT）及腺苷（A2AR）均显著抑制 NK 细胞。
2. **炎性（M1 样）vs 抑炎性（M2 样）巨噬细胞（TAMs）**：
   - 原文特别强调：经典体外细胞因子诱导的 M1/M2 二分法在体内缺乏截然界限，体内 TAM 呈现连续转录谱系；但 M1/M2 代谢范式对理解功能极化仍具高度指导意义。
   - **M1 样炎性巨噬细胞**：TLR 激动剂激活后高表达糖酵解基因、强化葡萄糖摄取与谷氨酰胺回补，导致**琥珀酸（succinate）累积**，进而稳定 HIF-1$\alpha$ 驱动促炎因子 **IL-1$\beta$** 表达；同时高度依赖 **PPP** 生成 NADPH（经 $^{13}\text{C}$-葡萄糖示踪证实），驱动呼吸暴发产生高水平 ROS；高表达[[诱导型一氧化氮合酶|Inducible nitric oxide synthase, iNOS]] 消耗精氨酸生成细胞毒性 $\text{NO}$。2-DG 或 TME 低糖/低精氨酸严重抑制 M1 效应功能。
   - **M2 样抑炎性 TAM**：偏好 **OXPHOS、FAO 与 HBP**（同样受 etomoxir 脱靶效应修正，但强制过表达 *Pgc1a* 确可诱导 M2 抑炎表型）；高表达 **ARG1** 消耗精氨酸并生成促组织修复兼强免疫抑制的**多胺（polyamines）**，同时分泌 IL-10 与 VEGF。缺氧、腺苷（A2AR/A2BR）与高乳酸均强力诱导 M2 极化与 ARG1 表达。
3. **髓源抑制细胞（MDSCs）**：
   - 肿瘤相关 MDSC（及荷瘤小鼠脾脏粒细胞样 MDSC）表现出**有氧糖酵解与 OXPHOS 双重高活性**。三阴性乳腺癌（TNBC）的高糖酵解通过分泌 G-CSF/GM-CSF 促进 MDSC 发育与募集；2-DG 阻断糖酵解可升高 MDSC 胞内 ROS，从而削弱其扩增与 TME 浸润。缺氧通过 HIF-1$\alpha$ 促使 MDSC 分化为 M2 样 TAM（*Hif1a* 敲除反而改变肿瘤生长动力学）。此外，MDSC 高表达 **CD36**（摄取脂肪酸驱动 FAO）、ARG1 与 IDO。
4. **树突状细胞（DCs）**：
   - 肿瘤内具备[[抗原交叉呈递|Antigen cross-presentation]]能力的 DC 是维系适应性抗肿瘤免疫的枢纽。LPS/TLR 活化驱动 DC 成熟时，经 **HIF-1$\alpha$** 与 **PI3K–AKT** 介导发生从 **OXPHOS 向有氧糖酵解的强制转换**，这对 DC 存活、刺激性细胞因子分泌与 T 细胞激活至关重要；药理激活 **AMPK**（促进线粒体氧化呼吸）足以在体外阻断 DC 成熟。因此，TME 中的葡萄糖竞争直接削弱 DC 抗原呈递功能。
5. **B 细胞（B cells）**：
   - 原文在免疫图景（p. 518）中指出 B 细胞在 TME 中兼具潜在的抗肿瘤效应与免疫抑制双重亚群，但关于 B 细胞在 TME 中的具体代谢重编程通路与定量参数，**原文未报告**。`[背景补充]` 后续肿瘤免疫代谢研究表明，三级淋巴结构（TLS）中的抗肿瘤浆细胞/生发中心 B 细胞高度依赖糖酵解、mTORC1 与氧化磷酸化以维持高通量抗体分泌，而调节性 B 细胞（Breg）在低糖或特定脂质环境下可通过短链脂肪酸或 ROS 调控 IL-10 分泌。

### 2.6 核心免疫细胞代谢全景对比表

| 免疫细胞亚群 | 免疫功能定位 | 核心代谢通路特征 | 关键转录/信号/酶节点 | 对 TME 代谢胁迫的敏感性 |
| :--- | :--- | :--- | :--- | :--- |
| **$\text{CD8}^+/\text{CD4}^+_{\text{conv}}$ $\text{T}_{\text{eff}}$** | 抗肿瘤效应（穿孔素/颗粒酶、FASL、IFN-$\gamma$、TNF） | 高有氧糖酵解 + PPP + HBP + SGOC + 谷氨酰胺回补 + OXPHOS | MYC、HIF-1$\alpha$、mTORC1、GLUT1、HK2、PKM1、SLC7A5/1A5、SREBP1/2 | 极度敏感（低糖、缺氨基酸、高乳酸、腺苷、高 $\text{K}^+$、$R$-2-HG 均致失能） |
| **$\text{CD8}^+$ $\text{T}_{\text{mem}}$** | 长期抗肿瘤免疫记忆 | OXPHOS 主导（高 SRC）+ FAO + 乙酸代谢 | CPT1A、FABP4/5（$\text{T}_{\text{RM}}$）、ACSS1/2、2OGDD、低 mTORC1 | 具较强代谢弹性（可利用乙酸与多底物维持氧化产能） |
| **$\text{CD8}^+$ $\text{T}_{\text{ex}}$（耗竭）** | 增殖与杀伤功能丧失 | 糖酵解受抑 + 线粒体质量与氧化容量崩塌 | PD-1 $\dashv$ PGC-1$\alpha$、PD-1 $\dashv$ mTORC1、高 mtROS | 由慢性抗原刺激与 TME 代谢胁迫共同诱导并锁定 |
| **$\text{CD4}^+\text{FOXP3}^+$ $\text{T}_{\text{reg}}$** | 免疫抑制（IL-2 夺取、IL-10/TGF-$\beta$、腺苷） | OXPHOS + TCA + FAO（效应 $\text{T}_{\text{reg}}$ 兼需糖酵解） | FOXP3 $\dashv$ MYC、低 GLUT1、CD73、A2AR、AHR | 高度耐受并受益（耐受低糖/高乳酸，缺氧/腺苷/犬尿氨酸促其扩张） |
| **NK 细胞** | MHC 非依赖先天杀伤（穿孔素/颗粒酶、IFN-$\gamma$） | 有氧糖酵解 + OXPHOS | SREBP（受 27-HC 抑制）、TGF-$\beta \to$ FBP1 $\dashv$ 糖酵解 | 敏感（低精氨酸、缺氧降 NKp46/30、高乳酸、腺苷、FBP1 致失能） |
| **炎性 TAM（M1 样）** | 促炎杀伤（TNF、IL-1$\beta$、ROS、NO、抗原呈递） | 有氧糖酵解 + PPP（NADPH/ROS）+ 谷氨酰胺回补 | GLUT1、琥珀酸 $\to$ HIF-1$\alpha \to$ IL-1$\beta$、iNOS | 敏感（低糖抑 PPP/ROS/琥珀酸，低精氨酸抑 iNOS 产 NO） |
| **抑炎 TAM（M2 样）** | 免疫抑制与促血管（IL-10、VEGF、多胺） | OXPHOS + FAO + HBP | PGC-1$\alpha$、ARG1、IDO、PGM3、A2AR/A2BR | 高度适应（缺氧、高乳酸、腺苷促其极化并上调 ARG1） |
| **MDSC** | 强效免疫抑制（IL-10、TGF-$\beta$、氨基酸耗竭） | 有氧糖酵解 + OXPHOS 双高 | CD36、FAO、ARG1、IDO、HIF-1$\alpha$ | 高度适应（肿瘤高糖酵解促其募集；缺氧促其向 M2 TAM 转化） |
| **交叉呈递 DC** | DAMP 处理、抗原交叉呈递与激活 $\text{T}_{\text{eff}}$ | 活化时从 OXPHOS 强制切换至有氧糖酵解 | HIF-1$\alpha$、PI3K–AKT（AMPK 激活阻断成熟） | 敏感（TME 葡萄糖竞争严重削弱其存活与激活 T 细胞能力） |
| **B 细胞** | 兼具抗肿瘤效应与免疫抑制亚群 | **原文未报告**具体代谢表型参数 | **原文未报告** | **原文未报告** |

---

## 三、 TME 代谢免疫抑制双重屏障的分子机制

肿瘤细胞、基质细胞与抑制性免疫细胞共同构建了**营养剥夺**与**毒性代谢物堆积**两大代谢屏障，从信号转导、翻译后调控到表观遗传多维度封锁效应 T 细胞。

![leone2020_fig2](../attachments/Zotero/leone2020Metabolism/leone2020_fig2.webp)

**原文献 Fig. 2 逐模块深度精讲（Metabolic derangements in the TME inhibit T cell function）**：
- **左翼（Depleted nutrients，营养剥夺轴）**：葡萄糖、色氨酸、谷氨酰胺、精氨酸与氧气耗竭共同指向 $\text{T}_{\text{eff}}$ 细胞内蓝色功能受损模块，诱发六大级联效应：① 代谢紊乱（糖酵解 $\downarrow$、AMP:ATP 比值 $\uparrow$）；② 活化受阻（NFAT 与 $\text{Ca}^{2+}$ 信号 $\downarrow$）；③ 效应功能受抑（IFN-$\gamma$、IL-2、IL-17、颗粒酶 B 与细胞毒杀伤 $\downarrow$）；④ 信号网络偏移（mTOR $\downarrow$、AMPK $\uparrow$）；⑤ miRNA 活性改变（存活率、NOTCH 信号与表观甲基转移酶 EZH2 $\downarrow$）；⑥ 分化命运偏斜（$\text{T}_{\text{eff}}$ $\downarrow$，$\text{T}_{\text{reg}}$ 与 $\text{T}_{\text{mem}}$ $\uparrow$）。
- **右翼（Immunosuppressive metabolites，抑制性代谢物轴）**：$\text{H}^+$、乳酸、腺苷、犬尿氨酸/氨/多胺、$R$-2-HG 与高 $\text{K}^+$ 共同指向 $\text{T}_{\text{eff}}$ 细胞内绿色功能受损模块，诱发五大级联效应：① 活化中断（TCR 信号与 NFAT $\downarrow$）；② 效应功能受抑（IFN-$\gamma$、IL-2、TNF$\alpha$ 与细胞毒杀伤 $\downarrow$）；③ 信号重塑（cAMP 与 PKA $\uparrow$）；④ 分化偏斜（$\text{T}_{\text{H}}1$ $\downarrow$，$\text{T}_{\text{reg}}$、$\text{T}_{\text{eff}}$ 耗竭与干细胞样记忆 T 细胞 $\text{T}_{\text{SCM}}$ $\uparrow$）；⑤ 表型与迁移障碍（失能 anergy $\uparrow$，迁移与增殖 $\downarrow$）。

![leone2020_illust2_tme_metabolic_barriers](../attachments/Zotero/leone2020Metabolism/leone2020_illust2_tme_metabolic_barriers.webp)

> [!tip] 原理插图导读：双重屏障向胞内信号节点的精准映射
> 本图将 Fig. 2 的宏观效应拆解至分子靶点层面：左侧展示四大营养耗竭如何精准打击 PEP–$\text{Ca}^{2+}$–NFAT、GAPDH–*Ifng* mRNA、EZH2–NOTCH 及 mTORC1/AMPK 枢纽；右侧展示乳酸/酸化、CD39–CD73–A2AR 腺苷轴、IDO1–犬尿氨酸–AHR、IDH 突变 $R$-2-HG 及坏死高 $\text{K}^+$ 如何从胞外受体、离子平衡与表观修饰多路合围效应 T 细胞。

### 3.1 屏障一：关键营养底物剥夺（Nutrient Depletion）

1. **葡萄糖剥夺（Glucose restriction）的三重分子断点**：
   - **PEP–$\text{Ca}^{2+}$–NFAT 代谢检查点**：低糖条件（**0.1 mM**）下，T 细胞糖酵解中间产物[[磷酸烯醇式丙酮酸|Phosphoenolpyruvate, PEP]] 锐减，导致肌浆/内质网钙泵（SERCA）抑制解除 `[背景补充]`，破坏胞质 $\text{Ca}^{2+}$ 稳态与钙依赖性 NFAT 信号传导（Ho et al., 2015, Ref. 18）。TCGA 黑色素瘤转录组分析证实，效应 T 细胞基因（*CD40lg*、*IFNG*）表达与肿瘤限速酶 *HK2* 表达呈显著负相关；而在过继转移的 $\text{CD4}^+$ T 细胞中过表达 **PEPCK**（磷酸烯醇式丙酮酸羧激酶）可将草酰乙酸转化为 PEP，有效恢复体内抗肿瘤应答。
   - **GAPDH 兼职（Moonlighting）翻译阻遏**：在无糖（以半乳糖替代抑制有氧糖酵解）培养条件下，闲置的糖酵解酶 **GAPDH** 脱离催化岗位，直接结合 *Ifng* mRNA 的 **3'-UTR**，在转录后水平阻断 IFN-$\gamma$ 蛋白翻译（Chang et al., 2013, Ref. 31）。
   - **miRNA–EZH2–NOTCH 表观存活轴**：原代卵巢癌细胞条件培养基诱导的葡萄糖剥夺通过上调特定 microRNA 抑制组蛋白甲基转移酶 **EZH2**，削弱 NOTCH 信号，降低 $\text{T}_{\text{eff}}$ 存活率与细胞因子分泌（Zhao et al., 2016, Ref. 54）。
2. **氨基酸剥夺（色氨酸、精氨酸、谷氨酰胺、亮氨酸、半胱氨酸）**：
   - **色氨酸**：肿瘤细胞、TAM、MDSC、抑制性 DC 与 CAF 高表达 **IDO1** 耗竭色氨酸，触发 T 细胞增殖停滞与失能（Ref. 67 证实由 GCN2 激酶介导）；IDO 高表达与胃癌、结直肠癌、NSCLC 及黑色素瘤患者不良预后显著相关。
   - **精氨酸**：M2 TAM 与 MDSC 高表达 **ARG1** 耗竭精氨酸，同时抑制 $\text{T}_{\text{eff}}$、NK 细胞（下调 NKp46/NKp30）与 M1 巨噬细胞（限制 iNOS 生成 NO）。
   - **谷氨酰胺与亮氨酸**：分化后的 $\text{CD8}^+$ $\text{T}_{\text{eff}}$ 在低谷氨酰胺下增殖与效应功能受损；但若在**活化初期**限制谷氨酰胺（致 $\alpha$-KG 降低），反而诱导 $\text{CD8}^+$ T 细胞向长寿命记忆表型分化，同时促使 $\text{CD4}^+$ T 细胞偏向 $\text{T}_{\text{reg}}$。
3. **缺氧（Hypoxia，中位氧饱和度 $<2\%$ vs 正常组织 $\sim 5\%$）**：
   - 缺氧对 T 细胞呈双相复杂效应：小鼠暴露于 **8% $\text{O}_2$** 较 **20% $\text{O}_2$** 显著削弱脾脏 T 细胞活化；体外缺氧诱发胞内 **$(S)\text{-2-羟基戊二酸}$ ($S$-2-HG)** 累积，虽短期抑制细胞因子分泌与杀伤，却显著增强过继回输后的体内增殖、长期存活与抗肿瘤疗效（Tyrakis et al., 2016, Ref. 84）。此外，缺氧强力诱导 TME 细胞表达 **CD39/CD73**，启动腺苷免疫抑制轴；给小鼠补充高浓度氧气（respiratory hyperoxygenation）可通过下调腺苷信号显著增强抗肿瘤免疫。

### 3.2 屏障二：抑制性代谢物与离子堆积（Toxic Metabolites & Ions）

1. **乳酸与胞外酸化（Lactate & $\text{H}^+$）**：
   - 抑制人/鼠 $\text{CD8}^+$ T 细胞与 NK 细胞的增殖、存活、细胞毒性与细胞因子分泌，直接阻断 **NFAT** 基因上调及 **p38/JNK MAPK** 信号通路；小鼠黑色素瘤敲低 *Ldha* 减少乳酸生成后，免疫介导的肿瘤排斥显著增强。相反，乳酸诱导巨噬细胞向 M2 极化并上调 ARG1。
2. **胞外腺苷轴（ATP $\to$ CD39 $\to$ CD73 $\to$ Adenosine $\to$ A2AR/A2BR）**：
   - 缺氧与细胞应激释放的胞外 ATP 经两步胞外核苷酸酶级联水解生成腺苷：

   $$\text{ATP} / \text{ADP} \xrightarrow{\text{CD39 (ENTPD1)}} \text{AMP} \xrightarrow{\text{CD73 (NT5E)}} \text{Adenosine} + \text{P}_i$$

   - 腺苷结合免疫细胞表面的 **A2AR / A2BR** 嘌呤能受体，激活胞内 **cAMP–PKA** 信号轴，广谱抑制 $\text{T}_{\text{eff}}$ 与 NK 细胞活化增殖，同时促进 $\text{T}_{\text{reg}}$ 增殖及抑炎性 M2 巨噬细胞分化。
3. **犬尿氨酸（Kynurenine）与 IDO1–AHR 轴**：
   - IDO1 催化色氨酸降解产生的犬尿氨酸作为[[芳香烃受体|Aryl hydrocarbon receptor, AHR]] 的内源性配体，一方面直接诱导活化 $\text{CD8}^+$ T 细胞高表达 **PD-1** 并减少 IFN-$\gamma$/TNF 分泌，另一方面驱动 $\text{CD4}^+$ T 细胞向 $\text{FOXP3}^+$ $\text{T}_{\text{reg}}$ 分化。
4. **致癌代谢物 $R$-2-HG（$(R)\text{-2-hydroxyglutarate}$）**：
   - [[异柠檬酸脱氢酶|IDH]] 突变胶质瘤释放的 $R$-2-HG 被 T 细胞摄取后，抑制组蛋白去甲基化酶等 2OGDD 表观酶，干扰 TCR 信号、NFAT 活性与多胺生物合成，并在体内抑制补体介导的抗肿瘤反应与 T 细胞迁移。
5. **坏死释放的高浓度胞外钾离子（$\uparrow \text{K}^+$）的“失能-干性悖论”**：
   - ⭐ 肿瘤广泛坏死释放高浓度胞外 $\text{K}^+$，一方面经 PP2A 依赖机制抑制 AKT–mTOR 信号（Ref. 110）并降低胞质 **乙酰辅酶 A** 水平引发染色质表观重塑，导致 TME 内 $\text{T}_{\text{eff}}$ 效应功能受限；但另一方面，这种表观重塑竟意外富集了 **T 细胞干性（stemness）特征**——在体外高 $\text{K}^+$ 条件下扩增的 $\text{T}_{\text{eff}}$ 回输体内后展现出卓越的持久性、多能性与肿瘤清除能力（Vodnala et al., 2019, Ref. 111）。
6. **关于 CD36 与脂质过氧化的零幻觉界定**：
   - 本综述在 Fig. 3 与 Table 2 中明确将 **CD36** 列为 **MDSC** 摄取脂肪酸与驱动 FAO 的代谢靶点（代表药物 **ABT-511**，Phase II 临床阶段）；对于“CD36 介导氧化低密度脂蛋白（oxLDL）摄取并诱发 $\text{CD8}^+$ TIL 脂质过氧化与铁死亡”，**原文未报告**。`[背景补充]` 该机制于本综述发表次年由 Ma 等人（*Cell Metabolism*, 2021）与 Xu 等人（*Immunity*, 2021）阐明，进一步拓展了 CD36 靶向治疗同时打击 MDSC 与保护 $\text{CD8}^+$ T 细胞的双重价值。

```mermaid
flowchart LR
    subgraph TME["肿瘤微环境 (TME) 代谢源头"]
        C["高代谢肿瘤细胞 (Warburg + OXPHOS)"]
        E["胞外酶系 (IDO1 / ARG1 / CD39-CD73)"]
        N["坏死肿瘤细胞 (Necrosis)"]
    end

    subgraph B1["屏障一：营养剥夺"]
        G["葡萄糖耗竭 (0.1 mM)"]
        AA["色氨酸 / 精氨酸 / 亮氨酸耗竭"]
        O2["缺氧 (O2 < 2%)"]
    end

    subgraph B2["屏障二：毒性代谢物与离子"]
        L["乳酸与 H+ (含 CO2 水合酸化)"]
        AD["胞外腺苷 (Adenosine)"]
        KYN["犬尿氨酸 (Kyn) 与 R-2-HG"]
        K["高钾离子 (K+↑)"]
    end

    subgraph OUT["免疫结局分化"]
        TEFF["Teff / NK / M1 / DC 功能瘫痪<br/>(PEP↓-NFAT↓, GAPDH锁Ifng, mTORC1↓, cAMP-PKA↑)"]
        SUPP["Treg / M2 TAM / MDSC 生态位扩张<br/>(FOXP3耐受乳酸, AHR/A2AR正向驱动)"]
        STEM["高 K+ / 低 Gln / S-2-HG 副效应:<br/>诱发 T 细胞干性与记忆潜能 (可逆向用于体外预适应)"]
    end

    C --> G & L
    E --> AA & AD & KYN
    C --> O2
    O2 --> E
    N --> K
    G & AA & O2 --> TEFF
    L & AD & KYN --> TEFF
    L & AD & KYN & O2 --> SUPP
    K --> TEFF
    K --> STEM
```

---

## 四、 破局之道：利用“代谢可塑性差值”联合免疫治疗

### 4.1 谷氨酰胺拮抗剂 JHU083（DRP-083）的差异重编程范式

既然肿瘤细胞与活化 $\text{T}_{\text{eff}}$ 均高度嗜好葡萄糖与谷氨酰胺，直接抑制这两条通路岂非“杀敌一千，自损八百”？Leone 与 Powell 团队（*Science*, 2019, Ref. 16）给出了颠覆性答案：**利用肿瘤细胞与效应 T 细胞之间的代谢可塑性差值**。

- **作用机制与化学结构定位**：**JHU083**（目前已进入转化开发，代号 **DRP-083**，见文末利益冲突声明）是广谱谷氨酰胺拮抗剂 **DON**（6-diazo-5-oxo-L-norleucine）的肿瘤微环境优先活化前药，可广谱抑制谷氨酰胺依赖酶系。
- **肿瘤细胞的代谢僵化崩塌**：JHU083 阻断谷氨酰胺代谢后，肿瘤细胞同时发生有氧糖酵解与 OXPHOS 的全面下调，生长停滞；随之而来的是 TME 物理化学环境的显著改善——**缺氧缓解、酸化减轻、葡萄糖与营养底物回升**。
- **$\text{CD8}^+$ 效应 T 细胞的双旁路代偿赋能**：面对谷氨酰胺阻断，浸润 $\text{CD8}^+$ T 细胞展现出惊人的代谢可塑性，迅速激活两条替代通路以维持 TCA 循环与生物能稳态：
  1. **丙酮酸羧化酶（PC）介导的葡萄糖回补**：
     $$\text{Pyruvate} + \text{HCO}_3^- + \text{ATP} \xrightarrow{\text{Pyruvate Carboxylase (PC)}} \text{Oxaloacetate (OAA)} + \text{ADP} + \text{P}_i$$
  2. **ACSS1 / ACSS2 介导的乙酸（Acetate）替代燃料利用**：
     $$\text{Acetate} + \text{CoA} + \text{ATP} \xrightarrow{\text{ACSS1 (线粒体) / ACSS2 (胞质)}} \text{Acetyl-CoA} + \text{AMP} + \text{PP}_i$$
- **表型重编程与免疫协同**：上述代偿不仅保住了 $\text{CD8}^+$ T 细胞活力，还将其导向**长寿命、高活化、记忆样效应表型**，在多种小鼠肿瘤模型中与抗 PD-1 检查点阻断产生强效协同。

![leone2020_illust3_glutamine_plasticity_jhu083](../attachments/Zotero/leone2020Metabolism/leone2020_illust3_glutamine_plasticity_jhu083.webp)

> [!tip] 原理插图导读：单药双向调控的底层逻辑
> 本图对比了 JHU083（DON 前药）在肿瘤细胞与效应 $\text{CD8}^+$ T 细胞中的截然相反结局：肿瘤细胞因缺乏替代回补弹性而陷入糖酵解/OXPHOS 双崩塌并“吐出”微环境营养；$\text{CD8}^+$ T 细胞则凭借 PC（丙酮酸$\to$草酰乙酸）与 ACSS1/2（乙酸$\to$乙酰辅酶 A）双旁路完美渡劫并升级为长寿命记忆样效应态，堪称“代谢手术刀”范式。

### 4.2 靶向 TME 代谢与免疫检查点阻断（ICB）的协同矩阵

![leone2020_fig3](../attachments/Zotero/leone2020Metabolism/leone2020_fig3.webp)

**原文献 Fig. 3 逐模块深度精讲（Potential metabolic targets for enhancing immune response in cancer）**：
- **肿瘤细胞（Cancer cell，顶部中央）**：靶向 **IDO** 抑制犬尿氨酸生成与色氨酸耗竭；靶向 **CD73** 阻断胞外腺苷产生；（正文亦强调靶向肿瘤 HBP 途径可增敏胰腺癌对抗 PD-1 治疗，Ref. 15；以及抗叶酸药**培美曲塞 pemetrexed** 联合抗 PD-L1 既能直接杀伤肿瘤并诱导免疫原性细胞死亡 ICD，又能增强 $\text{CD8}^+$ T 细胞代谢适应度，Ref. 183）。
- **MDSC（左上绿色细胞）**：多靶点瓦解其抑制表型——阻断 **CD36** 与 **FAO** 切断脂肪酸氧化；**二甲双胍（Metformin）** 抑制线粒体 ETC；阻断 **ARG1** 与 **IDO** 解除氨基酸耗竭。
- **TAM 巨噬细胞（左下蓝紫色细胞）**：阻断 **ARG1** 与 **IDO**；靶向 **PGM3**（磷酸葡萄糖变位酶 3，抑制剂 FR054）阻断 HBP 糖基化通路以削弱 M2 极化；阻断 **FAO** 与 **ETC（Metformin）** 打击氧化代谢。
- **$\text{T}_{\text{reg}}$ 细胞（右下浅紫色细胞）**：靶向 **CD73** 与 **A2AR** 切断腺苷正反馈环；使用 **AOA（amino-oxyacetic acid）** 阻断谷氨酸转氨基生成 $\alpha$-KG；靶向 **G6PD** 阻断 PPP/HBP 关联合成；阻断 **FAO** 与 **ETC（Metformin）** 瓦解其赖以生存的线粒体呼吸。
- **$\text{T}_{\text{eff}}$ 细胞（右上浅黄色细胞）**：采取**保护与记忆赋能**策略——阻断 **A2AR** 解除腺苷刹车；在体外或特定时间窗使用 **2-DG**（抑糖酵解）或 **DON**（抑谷氨酰胺）诱导长寿命记忆表型。

### 4.3 临床转化代谢抑制剂全景表（完整整合自原文献 Table 2）

| 代谢通路 | 分子靶点 | 代表性药物 | 代表性 II/III 期临床试验（$^*$ 示联合免疫治疗） | 核心作用逻辑与转化注记 |
| :--- | :--- | :--- | :--- | :--- |
| **糖酵解** | GLUT1 / HK / PFKFB3 | WZB117 / 2-DG, 3-BP / 3-PO, PFK158 | NA | 抑制肿瘤糖酵解；2-DG 可用于体外诱导 T 细胞记忆表型 |
| **糖酵解** | GAPDH / PDHK1 / LDHA | DMF / DCA / NCI-737, NCI-006 | DMF: Phase II$^*$; DCA: Phase II | 减少乳酸堆积与酸化；DCA 亦抑制 $\text{T}_{\text{reg}}$ 迁移 |
| **脂肪酸氧化 (FAO)** | CPT1A / CD36 | Etomoxir, Perhexidine / ABT-511 | ABT-511: Phase II | 打击 MDSC/M2/$\text{T}_{\text{reg}}$ 脂质摄取与氧化（注意 etomoxir 脱靶） |
| **脂质/胆固醇** | ACC1 / ACAT | Firsocostat / Pactimibe（正文亦提 Avasimibe） | NA | ACAT 抑制升高 T 细胞膜胆固醇促进 TCR 成簇 |
| **线粒体/ETC** | AMPK / Complex I | Metformin（二甲双胍） | Phase II$^*$ | 抑制肿瘤耗氧缓解缺氧，兼抑 MDSC/M2/$\text{T}_{\text{reg}}$ ETC |
| **谷氨酰胺代谢** | GLS / 广谱谷氨酰胺酶 | BPTES, CB-839 / DON, JHU083 (DRP-083) | CB-839: Phase II$^*$ | JHU083 借代谢可塑性差值抑瘤并赋能 $\text{CD8}^+$ T 细胞 |
| **一碳代谢** | SHMT2 / TS, DHFR, GARFT | RZ-2994 / Pemetrexed, Methotrexate, 5-FU | Pemetrexed: Phase II$^*$ & III$^*$; MTX: II$^*$; 5-FU: III$^*$ | 培美曲塞联合抗 PD-L1 增强 T 细胞适应度并诱发 ICD |
| **氧化还原** | ROS 清除 / GSH 消耗 | NAC / Menadione | NAC: Phase II | 调控线粒体 ROS 平衡（如挽救 RCC 浸润 T 细胞） |
| **PPP / HBP** | G6PD / PGM3 | Polydatin / FR054 | NA | 阻断肿瘤/M2 HBP 增敏抗 PD-1（如胰腺癌模型） |
| **精氨酸通路** | ARG1 / 精氨酸脱亚胺酶 | CB-1158 / ADI-PEG20 | CB-1158: Phase II$^*$ | CB-1158 阻断 M2/MDSC 精氨酸耗竭，恢复 T/NK 活性 |
| **色氨酸通路** | IDO1 | Epacadostat, Indoximod, Navoximod | Epacadostat & Indoximod: Phase II$^*$ | 阻断色氨酸耗竭与犬尿氨酸生成（临床转化教训见下文） |
| **致癌代谢物** | 突变型 IDH1 | FT-2102 (Olutasidenib) | Phase II$^*$ | 减少 $R$-2-HG 释放，解除对 T 细胞 NFAT 与补体的抑制 |
| **腺苷通路** | CD73 / A2AR | Oleclumab, BMS-986179, NZV930, CPI-006 / PBF-509, CPI-444, AZD4635 | Oleclumab, BMS-986179, PBF-509, CPI-444, AZD4635: 均为 Phase II$^*$ | 临床管线最密集的代谢免疫检查点，解除 cAMP–PKA 抑制 |

> [!warning] 临床转化反思：IDO1 抑制剂（Epacadostat）的教训与下游转向
> 原文 Table 2 收录了 Epacadostat 与 Indoximod 的 II 期联合试验，但在正文中**原文未报告** III 期临床试验（ECHO-301/KEYNOTE-252）失败的具体数据细节；不过原文所引 Ref. 106（Labadie et al., *Clin. Cancer Res.* 2019）已明确提出“重新构想 IDO 通路抑制：聚焦下游色氨酸–犬尿氨酸–AHR 轴”。
> `[背景补充]` Epacadostat 联合帕博利珠单抗在黑色素瘤 III 期试验中未达主要终点，核心教训包括：① 未按肿瘤 IDO1 表达或基线犬尿氨酸水平筛选患者；② 仅抑制 IDO1 无法阻断 **TDO2** 与 **IDO2** 的代偿性犬尿氨酸合成；③ 临床剂量下瘤内犬尿氨酸清除不彻底，残留犬尿氨酸仍可持续激活 **AHR**。因此，当前研发已转向 **IDO1/TDO2 双靶点抑制剂**、**犬尿氨酸降解酶（Kynureninase）** 及直接阻断下游 **AHR 拮抗剂**。

### 4.4 过继性细胞治疗（ACT / CAR-T）的代谢工程赋能（对应 Box 2）

相比全身给药面临的靶向选择性与系统毒性挑战，**过继性 T 细胞疗法（尤其是 CAR-T）** 为代谢工程提供了前所未有的精准干预窗口——既可在体外扩增阶段进行化学/营养预适应，亦可通过基因编辑直接重写 T 细胞线粒体与代谢程序。

![leone2020_box2](../attachments/Zotero/leone2020Metabolism/leone2020_box2.webp)

**原文献 Box 2 图示逐模块精讲（Adoptive T cell therapies & metabolic conditioning）**：
- **左段（白细胞单采 Leukapheresis）**：从肿瘤患者外周血分离 T 细胞进入体外制备流程。
- **中段（CAR-T 细胞体外代谢预适应与基因赋能）**：
  - **化学/离子预适应诱导增强记忆表型（Enhanced memory phenotype）**：体外活化扩增期间加入 **2-DG**（抑制糖酵解）、**DON**（抑制谷氨酰胺代谢）、**Rapalog**（雷帕霉素类似物抑制 mTORC1）、**AKT inhibitor VIII**（抑制 AKT 信号）或提升培养液 **$\text{K}^+$** 浓度（正文亦提及补充精氨酸），可系统性抑制终末效应分化、锁定高 SRC 的长寿命记忆样表型。
  - **基因工程线粒体赋能（Enhanced antitumour function）**：强制过表达 **PGC-1$\alpha$** 增强线粒体生物发生以抵抗 TME 耗竭；在 CAR 结构设计中引入 **4-1BB（CD137）共刺激域**，强力促进线粒体健康、生物发生与体内长期持久性（显著优于单纯 CD28 共刺激域的短命糖酵解倾向）。
- **右段（回输与体内联合干预）**：将代谢强化型 CAR-T 细胞回输患者体内，并可在体内联合药理代谢干预（Pharmacologic metabolic intervention，如 JHU083、A2AR 拮抗剂、CD73 单抗等）实现持久肿瘤清除。

![leone2020_illust4_cart_metabolic_engineering](../attachments/Zotero/leone2020Metabolism/leone2020_illust4_cart_metabolic_engineering.webp)

> [!tip] 原理插图导读：CAR-T 三阶段代谢转化路线图
> 本图将 Box 2 与正文中的分散工程策略整合为“体外预适应 $\to$ 基因与共刺激域重塑 $\to$ 体内微环境联合增敏”的三级闭环，清晰呈现了如何将 PEPCK（对抗低糖）、PGC-1$\alpha$ / 4-1BB（对抗线粒体耗竭）与体内 CD73/A2AR/ARG1/JHU083 阻断无缝串联。

### 4.5 代谢串扰（Metabolic Crosstalk）的前沿展望

在文末展望（p. 528）中，Leone 与 Powell 指出，TME 不仅存在“竞争与毒害”，还存在高度精密的**跨细胞代谢共生与劫持（metabolic crosstalk）**：
- 胰腺星状细胞（pancreatic stellate cells）向胰腺癌细胞分泌**丙氨酸（alanine）**作为替代碳源驱动增殖（Ref. 184）；
- 骨髓基质细胞向慢性淋巴细胞白血病（CLL）细胞供给**半胱氨酸（cysteine）**以维持其存活与抗氧化能力（Ref. 185）；
- 肿瘤细胞谷氨酰胺分解产生的**氨（ammonia）**扩散至 TME，诱发肿瘤相关成纤维细胞（CAFs）发生自噬，后者降解蛋白释放出谷氨酰胺反哺肿瘤细胞（Ref. 186）。

未来研究的核心命题在于揭示：免疫逃逸型肿瘤是否以及如何**劫持浸润免疫细胞的代谢机器**，并反向利用免疫细胞卓越的代谢可塑性来为自身恶性进展供能。

```mermaid
flowchart TD
    subgraph S1["策略一：体外代谢预适应 (Ex Vivo)"]
        A1["2-DG / DON / AKT抑制剂VIII / Rapalog / 高K+ / 精氨酸"] --> B1["抑制终末分化 → 锁定高 SRC 长寿命 Tmem/Tscm"]
    end
    subgraph S2["策略二：基因工程赋能 (Genetic)"]
        A2["4-1BB 共刺激域 + 过表达 PGC-1α + 过表达 PEPCK"] --> B2["线粒体生物发生↑ + 抗PD-1耗竭 + 低糖维持Ca2+-NFAT"]
    end
    subgraph S3["策略三：体内 TME 代谢重塑 (In Vivo)"]
        A3["JHU083 (利用可塑性差值) + CD73/A2AR阻断 + ARG1/PGM3抑制"] --> B3["肿瘤/MDSC/Treg崩塌 + TME营养回升与去酸化"]
    end

    B1 --> M["回输联合抗 PD-1/PD-L1 免疫检查点阻断"]
    B2 --> M
    B3 --> M
    M --> END["突破实体瘤代谢免疫检查点 → 持久抗肿瘤清除"]
```

---

## 五、 高阶自测题（含折叠参考答案）

**题目 1（机理辨析）**：为什么在低糖的肿瘤微环境中，效应 T 细胞（$\text{T}_{\text{eff}}$）的 IFN-$\gamma$ 分泌与活化会迅速崩溃，而调节性 T 细胞（$\text{T}_{\text{reg}}$）却能在同样的低糖高乳酸环境下维持功能与增殖优势？请分别从至少两条具体分子机制展开说明。

> [!success]- 参考答案与解析
> 1. **$\text{T}_{\text{eff}}$ 在低糖高乳酸下崩溃的三重核心机制**：
>    - **PEP–$\text{Ca}^{2+}$–NFAT 检查点断裂**：低糖（0.1 mM）降低糖酵解中间产物 PEP，破坏钙依赖性 NFAT 信号传导，直接阻断 T 细胞活化与效应基因转录；
>    - **GAPDH 兼职阻遏翻译**：糖酵解通量下降使闲置的 GAPDH 结合 *Ifng* mRNA 的 3'-UTR，在转录后水平阻断 IFN-$\gamma$ 翻译；
>    - **高乳酸/$\text{H}^+$ 与表观抑制**：胞外乳酸与酸化抑制 NFAT 上调及 p38/JNK MAPK 信号；低糖还通过 miRNA 抑制 EZH2–NOTCH 轴降低细胞存活。
> 2. **$\text{T}_{\text{reg}}$ 的代谢耐受与生态位优势机制**：
>    - **FOXP3–MYC 轴重编程**：谱系转录因子 FOXP3 主动抑制 MYC 表达，下调糖酵解（低 GLUT1 与低葡萄糖摄取），同时强化线粒体 OXPHOS 与 $\text{NAD(H)}$ 氧化；
>    - **抗乳酸抑制能力**：在低糖高乳酸环境下，FOXP3 驱动的氧化代谢程序使 $\text{T}_{\text{reg}}$ 得以抵抗乳酸对增殖与功能的抑制，从而在 TME 中形成相对竞争优势。

**题目 2（实验批判与方法学）**：早期免疫代谢文献普遍认为“脂肪酸 $\beta$-氧化（FAO）是 $\text{CD8}^+$ $\text{T}_{\text{mem}}$、$\text{T}_{\text{reg}}$ 与 M2 巨噬细胞分化存活的绝对必需途径”。Leone & Powell (2020) 指出该结论存在何种关键实验陷阱？修正后的精准认知是什么？

> [!success]- 参考答案与解析
> - **实验陷阱**：早期结论高度依赖使用小分子药物 **etomoxir** 抑制肉碱棕榈酰转移酶 1A（CPT1A）。后续利用 T 细胞特异性 *Cpt1a* 基因敲除模型（Raud et al., 2018）证实，高剂量 etomoxir（**200 $\mu$M**）存在显著的 **CPT1A 非依赖性脱靶效应**，早期的表型抑制主要源于该脱靶毒性。
> - **修正后的精准认知**：CPT1A 在 $\text{CD8}^+$ $\text{T}_{\text{mem}}$ 中确实稳定上调，FAO 确实为 $\text{T}_{\text{mem}}$、$\text{T}_{\text{reg}}$ 与 M2 巨噬细胞的 OXPHOS 和备用呼吸容量（SRC）提供重要支撑，但**并非唯一必需底物**（这些细胞具备利用多种碳源如乙酸、氨基酸等维持 OXPHOS 的弹性）。唯独特定亚群如**组织驻留记忆 T 细胞（$\text{T}_{\text{RM}}$）**明确依赖 FABP4/FABP5 摄取胞外脂肪酸进行 FAO 以维持长期存活。

**题目 3（转化医学设计）**：谷氨酰胺拮抗剂 JHU083（DON 前药）如何巧妙地避免“抑制肿瘤代谢的同时误伤高度依赖谷氨酰胺的活化 $\text{CD8}^+$ T 细胞”？请写出 $\text{CD8}^+$ T 细胞启动的两条核心代偿生化反应路径。

> [!success]- 参考答案与解析
> JHU083 利用的是**肿瘤细胞与效应 T 细胞之间的代谢可塑性差值**：
> - **对肿瘤细胞**：广谱阻断谷氨酰胺代谢酶导致其糖酵解与 OXPHOS 双重崩塌，增殖受抑，同时改善 TME 缺氧、酸化与营养耗竭；
> - **对效应 $\text{CD8}^+$ T 细胞**：激活两条替代燃料通路维持 TCA 循环与表观稳态，并促使其向长寿命记忆样效应表型分化：
>   1. **丙酮酸羧化酶（PC）介导的葡萄糖回补**：$\text{Pyruvate} + \text{HCO}_3^- + \text{ATP} \xrightarrow{\text{PC}} \text{Oxaloacetate} + \text{ADP} + \text{P}_i$；
>   2. **ACSS1/ACSS2 介导的乙酸代谢**：$\text{Acetate} + \text{CoA} + \text{ATP} \xrightarrow{\text{ACSS1/2}} \text{Acetyl-CoA} + \text{AMP} + \text{PP}_i$（线粒体 ACSS1 供 TCA 产能，胞质 ACSS2 供脂质合成与表观乙酰化）。

**题目 4（悖论解析）**：肿瘤坏死释放的高浓度胞外钾离子（$\text{K}^+$）在体内 TME 中抑制 $\text{T}_{\text{eff}}$ 效应功能，为何在 Box 2 中却被列为 **CAR-T 体外扩增预适应（ex vivo conditioning）** 的赋能策略？其共同的底层分子机制是什么？

> [!success]- 参考答案与解析
> - **共同底层机制**：高浓度胞外 $\text{K}^+$ 一方面经 PP2A 抑制 AKT–mTOR 信号，另一方面**降低 T 细胞胞质乙酰辅酶 A（acetyl-CoA）水平**，引发染色质组蛋白乙酰化等**表观遗传重塑**。
> - **体内抑制 vs 体外赋能的时空悖论**：在体内 TME 中，该表观重塑抑制效应基因程序，表现为急性杀伤功能失能；但与此同时，它阻止了 T 细胞向终末耗竭分化，强制富集了**干细胞样记忆（stemness / $\text{T}_{\text{SCM}}$）表型**。因此，若将高 $\text{K}^+$ 严格限定在**体外扩增阶段**，待回输至生理钾浓度循环与肿瘤位点后，这些高干性 T 细胞反而展现出远超常规扩增 T 细胞的体内持久性、多能性与彻底清除肿瘤的能力（类似逻辑也适用于体外短暂使用 2-DG、DON 或雷帕霉素类似物）。

**题目 5（靶点机制综合）**：除 T 细胞外，肿瘤微环境还通过哪两条极具特色的代谢酶通路直接瘫痪**固有免疫杀伤细胞（NK 细胞）**与**抗原交叉呈递细胞（DC）**？若拟设计联合干预策略，应如何针对性解救？

> [!success]- 参考答案与解析
> 1. **NK 细胞的双重代谢断点与解救**：
>    - **TGF-$\beta$–FBP1 轴**：肺癌等进展中 TGF-$\beta$ 诱导 NK 细胞高表达糖异生酶 **FBP1**，强力阻断糖酵解导致失能与凋亡 $\to$ 药理抑制 FBP1 可恢复糖酵解与杀伤活性；
>    - **27-羟基胆固醇–SREBP 轴**：TME 中累积的 27-羟基胆固醇抑制 **SREBP** 转录因子，阻断细胞因子诱导的糖酵解与 OXPHOS 重编程 $\to$ 需降低瘤内氧化固醇或保护 SREBP 活性（同时联合阻断腺苷 A2AR 与 ARG1）。
> 2. **DC 的代谢转换断点与解救**：
>    - TLR/LPS 激活下 DC 成熟严格依赖 **HIF-1$\alpha$ 与 PI3K–AKT** 介导的从 **OXPHOS 向有氧糖酵解的切换**，而 **AMPK 激活**会阻断 DC 成熟；TME 葡萄糖剥夺直接瘫痪 DC 交叉呈递 $\to$ 可通过抑制肿瘤糖酵解（如免疫检查点阻断或 JHU083）回升 TME 葡萄糖浓度，同时避免在 DC 活化窗口过度激活 DC 内的 AMPK 信号。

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
