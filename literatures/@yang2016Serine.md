---
title: Serine and one-carbon metabolism in cancer
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/丝氨酸代谢
- 肿瘤代谢/一碳代谢
- 肿瘤代谢/叶酸循环
- 肿瘤代谢/氧化还原稳态
- 肿瘤代谢/靶向治疗
- 文献精读/NatureReviewsCancer
authors:
- Ming Yang
- Karen H Vousden
journal: Nature Reviews. Cancer
year: 2016
doi: 10.1038/nrc.2016.81
status: 精读完成
related: []
collections:
- 肿瘤代谢/2. 核心代谢通路重构：营养摄取、氨基酸、脂质与核苷酸
citekey: yang2016Serine
zotero-key: BGWQ92H8
zotero_uri: zotero://select/library/items/BGWQ92H8
published: 2016-10
---

# Serine and one-carbon metabolism in cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/BGWQ92H8)
> - **PDF 附件**：[Yang and Vousden - 2016 - Serine and one-carbon metabolism in cancer.pdf](zotero://open-pdf/library/items/PFFHUYL7)
> - **Citekey**：`@yang2016Serine`

---

> [!abstract] 文献核心定位与范式摘要
> - **文献信息**：Yang, M. & Vousden, K. H. *Serine and one-carbon metabolism in cancer*. **Nature Reviews Cancer** 16, 650–662 (2016). DOI: `10.1038/nrc.2016.81`（英国癌症研究中心 Beatson 研究所；*Focus on Tumour Metabolism* 专题核心综述）。
> - **核心范式**：[[非必需氨基酸|Non-essential amino acids, NEAAs]] 中的[[丝氨酸|Serine]]在快速增殖的肿瘤细胞中呈现高度[[条件性必需|Conditionally essential]]特征。它不仅是蛋白质、[[甘氨酸|Glycine]]、[[半胱氨酸|Cysteine]]与膜磷脂的合成前体，更是向[[叶酸循环|Folate cycle]]提供[[一碳单位|One-carbon units]]的首要供体，深度偶联**核苷酸从头合成**、**表观遗传甲基化（[[甲硫氨酸循环|Methionine cycle]]）**与**线粒体/胞质抗氧化防御（NADPH 与 [[谷胱甘肽|Glutathione, GSH]]）**。
> - **核心机制亮点**：⭐ (1) 丝氨酸丰度通过 **PKM2 与 2-PG 双重变构开关**及 **GCN2–ATF4 转录轴**精准门控糖酵解向[[丝氨酸从头合成通路|Serine synthesis pathway, SSP]]的分流；(2) 胞质与线粒体**双区室叶酸循环**在氧化还原电位驱动下默认执行“线粒体氧化→[[甲酸|Formate]]单向跨膜穿梭→胞质还原”的极性通量，但具备高度可塑性；(3) 揭示了 **PHGDH 扩增瘤的外源丝氨酸不可挽救悖论**、**甘氨酸的双路径细胞毒性**以及 **p53 在丝氨酸剥夺下的命运分叉**，为饮食丝氨酸/甘氨酸剥夺（`-SG` diet）及双区室靶向干预奠定理论基础。

---

## 一、丝氨酸的来源与从头合成通路（SSP）：糖酵解分支的双层调控

### 1.1 外源摄取与从头合成的生理分工及肿瘤依赖性

尽管高等哺乳动物细胞具备完整的丝氨酸从头合成酶系，但快速增殖的肿瘤细胞在体外培养中仍高度贪婪地摄取外源丝氨酸（通过多种中性氨基酸转运体，原文未限定单一转运体亚型或具体 $K_m$ 值，标注：**原文未报告**）。一旦转入无丝氨酸培养基，细胞内丝氨酸浓度呈现断崖式下降，绝大多数细胞被迫减缓增殖以启动代谢重编程来上调内源合成。

在机体稳态层面，丝氨酸的供给呈现显著的**器官特异性分工**：
- **外周循环稳态**：人类 SSP 关键酶（如 PHGDH、PSAT1、PSPH）存在先天性突变所致的丝氨酸缺乏综合征患者，在正常进食状态下血浆丝氨酸水平并不降低，表明**膳食来源足以维持外周血浆丝氨酸稳态**。此外，细胞蛋白的自噬降解与甘氨酸转化亦可补充胞内丝氨酸池。
- **中枢神经系统特例**：血浆丝氨酸跨越血脑屏障的转运效率极低，而脑组织对作为神经递质的 [[D-丝氨酸|D-serine]] 需求旺盛。因此，敲除 SSP 首步限速酶 *Phgdh* 的小鼠虽可完成胚胎发育，但出生即伴随严重神经发育缺陷并迅速死亡；人类 SSP 突变患者则表现为严重神经系统病变，且需通过**极高剂量的膳食丝氨酸补充**方可部分缓解。
- **碳源的进食-禁食切换**：在充分进食的人类与大鼠中，葡萄糖是 SSP 的主要碳源；而在**禁食状态**下，[[糖异生|Gluconeogenesis]]（源自丙酮酸、乳酸或氨基酸的非糖碳骨架）可贡献高达 **~70%** 的总丝氨酸从头合成通量。

### 1.2 SSP 三步酶促反应与精确生化计量

SSP 是糖酵解（或糖异生）主干在 [[3-磷酸甘油酸|3-phosphoglycerate, 3-PG]] 节点分出的经典旁路，由三种胞质酶依次催化完成：

1. **氧化脱氢（限速/承诺步骤）**：由[[3-磷酸甘油酸脱氢酶|Phosphoglycerate dehydrogenase, PHGDH]] 催化 3-PG 发生 $\text{NAD}^+$ 依赖性氧化，生成 [[3-磷酸羟基丙酮酸|3-phosphohydroxypyruvate, 3-PHP]] 并释放 1 分子 $\text{NADH}$：
$$\text{3-PG} + \text{NAD}^+ \xrightarrow{\text{PHGDH}} \text{3-PHP} + \text{NADH} + \text{H}^+$$
2. **转氨基反应（氮源偶联与 TCA 回补）**：由[[磷酸丝氨酸氨基转移酶 1|Phosphoserine aminotransferase 1, PSAT1]] 催化，利用[[谷氨酸|Glutamate, Glu]] 提供的 $\alpha$-氨基将 3-PHP 转化为 [[3-磷酸丝氨酸|3-phosphoserine, 3-PS]]，同时生成 1 分子 [[α-酮戊二酸|α-ketoglutarate, α-KG]]（可直接进入三羧酸循环）：
$$\text{3-PHP} + \text{Glutamate} \xrightarrow{\text{PSAT1}} \text{3-PS} + \alpha\text{-KG}$$
3. **去磷酸化水解（不可逆终步）**：由[[磷酸丝氨酸磷酸酶|Phosphoserine phosphatase, PSPH]] 催化 3-PS 水解，释放无机磷酸并生成游离 L-丝氨酸：
$$\text{3-PS} + \text{H}_2\text{O} \xrightarrow{\text{PSPH}} \text{Serine} + \text{P}_i$$

综合净反应计量式如下：
$$\text{3-PG} + \text{NAD}^+ + \text{Glutamate} + \text{H}_2\text{O} \xrightarrow{\text{SSP}} \text{Serine} + \text{NADH} + \text{H}^+ + \alpha\text{-KG} + \text{P}_i$$

> [!info] 物理/生理直觉类比
> 糖酵解主干与 SSP 旁路的关系如同一个配备**背压阀门（PKM2）与泄压闸门（PHGDH）的并联水利系统**。外源丝氨酸充足时，它作为正反馈信号将下游主干阀门 PKM2 推至全开状态，碳流高速倾泻向丙酮酸；一旦外源丝氨酸断供，PKM2 阀门骤然关小，上游水压（3-PG 与 2-PG）瞬间壅高，而蓄积的 2-PG 又直接顶开侧支闸门 PHGDH，将主干碳流精准导流至丝氨酸合成支路。

### 1.3 PKM2 / 2-PG 双重变构开关与 GCN2–ATF4 转录重编程

面对葡萄糖、谷氨酰胺或丝氨酸匮乏等代谢应激，肿瘤细胞通过**毫秒级变构调控**与**小时级转录重编程**的双层机制协同启动 SSP：

- ⭐ **第一层：丝氨酸–PKM2 与 2-PG–PHGDH 协同变构分流**
  - 在生理浓度下，丝氨酸是增殖细胞特异表达的[[丙酮酸激酶 M2 亚型|Pyruvate kinase isoform M2, PKM2]] 的天然变构激活剂。当胞内丝氨酸水平骤降，PKM2 失去变构激活而活性大幅下降，减缓了糖酵解终步（磷酸烯醇式丙酮酸 PEP → 丙酮酸）的碳通量。
  - 上游碳流受阻导致 3-PG 与其经[[磷酸甘油酸变位酶 1|Phosphoglycerate mutase 1, PGAM1]] 催化生成的 [[2-磷酸甘油酸|2-phosphoglycerate, 2-PG]] 同步蓄积。关键在于，==2-PG 本身是 PHGDH 的变构激活剂==，因此 PKM2 抑制引发的 3-PG（底物增多）与 2-PG（变构激活）蓄积形成了**正协同分流效应**。
  - **药理反证**：小分子 PKM2 激活剂能够强制锁死 PKM2 于高活性状态，阻断 3-PG 向 SSP 的重定向，从而人为将癌细胞转化为对丝氨酸高度依赖的**[[营养缺陷型|Auxotrophic]]细胞**。
- ⭐ **第二层：GCN2–ATF4 转录感应轴**
  - 与代谢物变构分流同步，胞内丝氨酸耗竭被氨基酸匮乏感受器 [[GCN2|General control non-derepressible 2, eIF2AK4]] 感知，进而激活下游转录因子 [[ATF4|Activating transcription factor 4]]，全面转录上调 *PHGDH*、*PSAT1* 与 *PSPH* 的表达，持续补充内源丝氨酸池。
- **能量与氧化应激代价**：PKM2 活性下调直接削减了糖酵解终步的底物水平磷酸化 ATP 产出，诱发能量应激，迫使细胞代偿性上调[[氧化磷酸化|Oxidative phosphorylation, OXPHOS]]以维持 ATP，但随之伴生线粒体 [[活性氧|Reactive oxygen species, ROS]] 的剧烈升高。同时，糖酵解中上游中间体蓄积也会分流至氧化型[[磷酸戊糖途径|Pentose phosphate pathway, PPP]]，产生胞质 NADPH 以协助抵御此阶段爆发的氧化应激。

![yang2016_fig1](../attachments/Zotero/yang2016Serine/yang2016_fig1.webp)

**原图 Figure 1 逐要素精讲（The serine synthesis pathway）**：
- **膜转运层（顶部）**：葡萄糖、甘氨酸与丝氨酸均可通过细胞膜相应转运体进入胞质；胞内丝氨酸与甘氨酸之间存在双向互变箭头。
- **糖酵解/糖异生主干（左侧）**：向下箭头标注糖酵解（Glucose → 3-PG → 2-PG → PEP → Pyruvate），向上箭头标注糖异生（Pyruvate → 3-PG），在禁食条件下可为 3-PG 贡献约 70% 的 SSP 碳源。
- **SSP 三步旁路（中右）**：3-PG 经 PHGDH（$\text{NAD}^+ \to \text{NADH}$）→ 3-PHP，经 PSAT1（$\text{Glu} \to \alpha\text{-KG}$）→ 3-PS，经 PSPH → Serine。
- **双重变构虚线箭头（底部与中下）**：一条长虚线由 Serine 指向 PKM2 并标注 `+`，表示生理浓度丝氨酸对 PKM2 的变构激活；一条短虚线由 2-PG 指向 PHGDH 并标注 `+`，表示 2-PG 对 PHGDH 的变构激活，直观呈现丝氨酸匮乏时的双锁协同分流机制。

![yang2016_illust1_ssp_pkm2_switch](../attachments/Zotero/yang2016Serine/yang2016_illust1_ssp_pkm2_switch.webp)

> [!tip] 原理插图导读
> 本图将原文 Figure 1 的静态通路图拆解为**外源丝氨酸充足（左）vs 匮乏（右）**的双态动力学对比。重点关注右侧状态：PKM2 变构激活丧失（四聚体向低活性二聚体偏移 `[背景补充]`）后，3-PG 与 2-PG 的壅积不仅提供质量作用力，更通过 2-PG 变构激活 PHGDH 与 GCN2–ATF4 转录程序形成时间尺度的接力；底部的代谢权衡框直接揭示了为何癌细胞在切入 SSP 时必须同步强化抗氧化系统。

---

## 二、丝氨酸的代谢枢纽地位与线粒体-胞质双区室叶酸循环

### 2.1 丝氨酸的多维生物合成辐射网络

丝氨酸并非单纯的蛋白组装砖块，而是连接四大生命大分子合成与氧化还原系统的核心十字路口：
1. **脂质生物合成**：直接作为极性头基或骨架前体参与**鞘脂（sphingolipids）**与**磷脂酰丝氨酸（phosphatidylserine）**的合成。
2. **氨基酸与谷胱甘肽合成**：经 SHMT 生成甘氨酸，经[[转硫通路|Transsulfuration pathway]] 与同型半胱氨酸缩合生成半胱氨酸；甘氨酸、半胱氨酸与谷氨酸在两步 ATP 依赖反应中组装为胞内核心抗氧化剂 **GSH**。
3. **一碳代谢与核苷酸合成**：丝氨酸是向叶酸循环捐献一碳单位（$\beta$-碳）的首要供体（其他次要供体包括甘氨酸、胆碱、甜菜碱、肌氨酸、组氨酸及色氨酸分解产生的甲酸），支撑**腺苷酸（ATP）、鸟苷酸（GTP）与胸苷酸（dTTP）**的从头合成。
4. **辅因子与甲基化偶联**：通过叶酸循环再生 **NADPH、NADH 与 ATP**，并通过偶联甲硫氨酸循环为 DNA、RNA、蛋白质及脂质甲基化提供甲基与 ATP 支撑。

![yang2016_fig2](../attachments/Zotero/yang2016Serine/yang2016_fig2.webp)

**原图 Figure 2 逐要素精讲（Overview of serine metabolism）**：
- **上游输入层**：顶部的丝氨酸既可直接流向磷脂（Phospholipids）合成，又可与甘氨酸互变并共同向叶酸循环（Folate cycle）输送一碳单位；甘氨酸还直接汇入 GSH 与嘌呤合成。
- **双环核心偶联（中部）**：叶酸循环与甲硫氨酸循环并列耦合。叶酸循环向下输出三类关键产物：① 辅因子（NADPH、NADH、ATP）；② dTTP 与 ATP/GTP（共同汇入 Nucleic acids，其中嘌呤环组装同时消耗整分子甘氨酸）；③ 甲基供体流向甲硫氨酸循环。
- **硫代谢与表观遗传输出（右侧）**：外源甲硫氨酸驱动甲硫氨酸循环，向下支持 DNA/RNA/蛋白/脂质甲基化；其中间产物与丝氨酸共同经转硫途径生成半胱氨酸，进而与甘氨酸共同合成 GSH。

### 2.2 线粒体-胞质双区室叶酸循环与单向甲酸穿梭

叶酸代谢在真核细胞内严格分隔于**线粒体**与**胞质（及细胞核）**两个独立区室，由高度同源但亚细胞定位与辅因子偏好截然不同的同工酶催化。由于携带一碳单位的多聚谷氨酸化叶酸中间体**无法跨越线粒体内膜**，跨区室的一碳传递必须依赖游离小分子**甲酸（Formate）**作为唯一穿梭载体。

| 代谢步骤 / 功能 | 线粒体区室同工酶 | 胞质（及核）区室同工酶 | 辅因子与能量偶联 | 肿瘤中的表达谱与核心功能 |
| :--- | :--- | :--- | :--- | :--- |
| **丝氨酸 $\leftrightarrow$ 甘氨酸 + 5,10-亚甲基-THF** | **[[SHMT2\|SHMT2]]**（主导分解方向） | **[[SHMT1\|SHMT1]]**（默认逆向合成丝氨酸；可代偿反转） | 吡哆醛磷酸（PLP）`[背景补充]` | SHMT2 在多种肿瘤显著高表达并被 siRNA 筛选证实为存活必需；SHMT1 在 S 期经 SUMO 化入核保障 dTTP |
| **甘氨酸裂解提供 5,10-亚甲基-THF** | **[[甘氨酸裂解系统\|GLDC]]**（GCS 核心组分） | 无 | 生成 $\text{CO}_2 + \text{NH}_4^+$ | 在多数癌细胞中一碳贡献极低，但高表达于胶质瘤等以清除过量甘氨酸毒性 |
| **5,10-亚甲基-THF $\leftrightarrow$ 5,10-次甲基-THF $\leftrightarrow$ 10-甲酰-THF** | **[[MTHFD2\|MTHFD2]]**（肿瘤主导）或 **MTHFD2L**（成人正常组织） | **[[MTHFD1\|MTHFD1]]**（三功能酶：脱氢酶/环水解酶/合成酶） | MTHFD2 依赖 $\text{NAD}^+$ 产 NADH；MTHFD2L 可用 $\text{NAD}^+/\text{NADP}^+$；MTHFD1 还原方向消耗 NADPH | MTHFD2 为泛癌种潜在致癌驱动酶，兼具调控 DNA 合成与波形蛋白（vimentin）促迁移的非经典功能 |
| **10-甲酰-THF $\leftrightarrow$ 甲酸 + THF** | **[[MTHFD1L\|MTHFD1L]]**（裂解方向） | **MTHFD1**（合成酶域，缩合方向） | 线粒体 MTHFD1L **再生 ATP**（ADP $\to$ ATP）；胞质 MTHFD1 **消耗 ATP** | 实现甲酸从线粒体向胞质的单向输出，并在胞质重建 10-甲酰-THF 供嘌呤合成体 |
| **10-甲酰-THF $\to$ THF + $\text{CO}_2$（碳释放产 NADPH）** | **[[ALDH1L2\|ALDH1L2]]** | **[[ALDH1L1\|ALDH1L1]]** | 均以 $\text{NADP}^+ \to \text{NADPH}$ 偶联释放 $\text{CO}_2$ | ==肿瘤普遍下调胞质 ALDH1L1==（防止耗竭核苷酸合成底物），==显著上调线粒体 ALDH1L2==（专司清除线粒体 ROS） |
| **线粒体翻译起始** | **MTFMT**（利用 10-甲酰-THF 修饰 fMET-tRNA） | 无 | 消耗少量 10-甲酰-THF | 保障线粒体 DNA 编码呼吸链亚基的正常翻译 |

### 2.3 为何细胞选择绕道线粒体？——热力学驱动、空间偶联与代谢可塑性

既然胞质 MTHFD1 与 SHMT1 理论上可以双向运转，为何绝大多数增殖细胞仍默认先将丝氨酸送入线粒体氧化为甲酸、再运回胞质还原利用？Yang & Vousden 总结了三大深层机制：

1. **热力学与氧化还原电位驱动（核心机制）**：胞质维持极高的 $\text{NADPH}/\text{NADP}^+$ 比值，热力学上强烈驱动胞质 MTHFD1 执行**还原方向**（10-甲酰-THF $\to$ 5,10-亚甲基-THF，消耗 NADPH）；相反，线粒体基质具备更偏氧化的电位且富含 $\text{NAD}^+$，强力驱动 $\text{NAD}^+$ 依赖型 MTHFD2 执行**氧化方向**（5,10-亚甲基-THF $\to$ 10-甲酰-THF，生成 NADH）。这一电位差锁定了双区室循环的顺时针极性。
2. **叶酸酶组织表达与中间体池限制**：不同组织中同工酶丰度差异决定默认路径；更重要的是，胞内携带一碳的叶酸中间体总量通常处于限速水平。当线粒体通路被遗传或药理抑制时，胞质 10-甲酰-THF 浓度断崖式骤降，质量作用力打破原有平衡，迫使**胞质 MTHFD1 与 SHMT1 逆向运转**以代偿性维持核苷酸合成与增殖——这直接证明了叶酸网络的极高**代谢可塑性（plasticity）**。
3. **超越一碳供给的副产物红利与空间偶联**：同位素示踪（如突变型 IDH 捕获 NADPH、标记丝氨酸追踪 dTTP）证实，线粒体叶酸通量**显著超过细胞生物合成的一碳需求**，过剩甲酸甚至直接外排至胞外。细胞维持这种“超额运转”的深层收益在于：① 持续产出甘氨酸；② 维持线粒体 **NADH**（喂养呼吸链）与 **NADPH**（清除 ROS）；③ 经 MTHFD1L 再生线粒体 **ATP**。同时，线粒体叶酸通量与电子传递链（ETC）存在**互惠依赖**：ETC 障碍会导致 $\text{NAD}^+$ 再生受阻，进而直接削弱丝氨酸向线粒体甲酸的转化。在空间结构上，嘌呤从头合成多酶复合体——**[[嘌呤合成体|Purinosomes]]**——在嘌呤匮乏条件下以 **mTOR 依赖方式与线粒体共定位**，极大缩短了线粒体甲酸向胞质嘌呤合成的扩散路径。

![yang2016_fig3](../attachments/Zotero/yang2016Serine/yang2016_fig3.webp)

**原图 Figure 3 逐要素精讲（Serine and the folate cycle）**：
- **跨膜穿梭边界（中央双层磷脂膜）**：明确标注三条虚线跨膜通道——丝氨酸、甘氨酸与甲酸（Formate）可自由或经载体跨越线粒体膜，而所有带电叶酸辅酶（THF 衍生物）被严格限制在各自区室内。
- **线粒体右侧闭环**：丝氨酸经 SHMT2、甘氨酸经 GLDC（释放 $\text{CO}_2 + \text{NH}_4^+$）汇聚至 5,10-亚甲基-THF；经 MTHFD2/MTHFD2L（生成 NADH/NADPH）氧化至 10-甲酰-THF；后者分流三条去向：① MTHFD1L 产甲酸并再生 ATP；② ALDH1L2 产 $\text{CO}_2$ 与线粒体 NADPH；③ 供 fMET-tRNA 线粒体翻译起始。
- **胞质左侧闭环**：跨膜进入的甲酸经三功能酶 MTHFD1（消耗 ATP）重建 10-甲酰-THF，主供嘌呤合成（旁路 ALDH1L1 在肿瘤中下调）；进一步经 MTHFD1（消耗 NADPH）还原为 5,10-亚甲基-THF，分流向 TYMS（胸苷酸合成）、MTHFR（生成 5-甲基-THF 进入甲硫氨酸循环）以及 SHMT1（默认将甘氨酸转回丝氨酸）。

![yang2016_illust2_dual_compartment_folate](../attachments/Zotero/yang2016Serine/yang2016_illust2_dual_compartment_folate.webp)

> [!tip] 原理插图导读
> 本图在原文双区室架构上叠加了**热力学驱动力注释（左高 $\text{NAD}^+/\text{NADH}$ vs 右高 $\text{NADPH}/\text{NADP}^+$）**、**肿瘤特异酶表达重塑（MTHFD2/ALDH1L2 上调 vs ALDH1L1 下调）**与**核内 S 期 SUMO 化转位区室**。底部特别提炼了 Ducker et al. (2016) 的关键转化结论：单靶向线粒体通路会诱发胞质逆向代偿，而**联合靶向 SHMT1 + MTHFD2** 可封死逃逸通道，实现体内强协同抑瘤。

```mermaid
flowchart LR
    subgraph MITO["线粒体基质（高氧化电位 / NAD+ 驱动）"]
        M_SER["丝氨酸 (Serine)"] -->|"SHMT2"| M_METH["5,10-亚甲基-THF + 甘氨酸"]
        M_GLY["过量甘氨酸"] -->|"GLDC（主司解毒）"| M_METH
        M_METH -->|"MTHFD2 (NAD+ -> NADH)"| M_FORMYL["10-甲酰-THF"]
        M_FORMYL -->|"MTHFD1L (ADP -> ATP)"| M_FORMATE["甲酸 (Formate)"]
        M_FORMYL -->|"ALDH1L2（肿瘤高表达）"| M_NADPH["CO2 + 线粒体 NADPH（抗ROS）"]
        M_FORMYL -->|"MTFMT"| M_TRNA["fMET-tRNA（线粒体翻译）"]
    end

    M_FORMATE ==>|"甲酸单向跨膜穿梭（叶酸不可跨膜）"| C_FORMATE["胞质甲酸 (Formate)"]

    subgraph CYTO["胞质与细胞核（高 NADPH/NADP+ 驱动还原）"]
        C_FORMATE -->|"MTHFD1 (消耗 ATP)"| C_FORMYL["胞质 10-甲酰-THF"]
        C_FORMYL -->|"Purinosome（mTOR 促线粒体共定位）"| PUR["从头嘌呤合成 (ATP / GTP)"]
        C_FORMYL -.->|"ALDH1L1（肿瘤下调）"| C_WASTE["THF + CO2 + NADPH"]
        C_FORMYL -->|"MTHFD1 (消耗 NADPH)"| C_METH["胞质 5,10-亚甲基-THF"]
        C_METH -->|"S期 SUMO 化入核 (TYMS / DHFR / SHMT1)"| DTTP["胸苷酸合成 (dTTP)"]
        C_METH -->|"MTHFR（不可逆）"| METH5["5-甲基-THF -> 甲硫氨酸循环"]
        C_METH -.->|"线粒体受阻时逆向代偿"| C_REV["SHMT1 + MTHFD1 逆向流"]
    end
```

---

## 三、氧化还原稳态耦合与甲硫氨酸循环的“解偶联-ATP 桥梁”机制

### 3.1 线粒体 NADPH 贡献与 SSP–PPP 协同防御网络

长期以来，胞质 NADPH 的主要来源被归因于氧化型 PPP 与苹果酸酶（malic enzyme），用于支撑脂质合成、NOX 信号与抗氧化防御；IDH1 与 IDH2 则分别在胞质与线粒体双向调控 NADPH。然而，不同组织与应激状态存在显著的通路切换（如分化脂肪细胞默认依赖苹果酸酶，缺氧时切入 PPP，叶酸贡献极微）；而在**肿瘤细胞**中，一碳代谢构成了**线粒体 NADPH 的关键来源**。

叶酸循环中理论上存在两个产 NADPH 位点，但在肿瘤中呈现出截然不同的取舍：
1. **5,10-亚甲基-THF 氧化步骤（非癌细胞产 NADPH 主力）**：线粒体 MTHFD2L 虽可利用 $\text{NADP}^+$，但肿瘤中普遍不表达，取而代之的是严格依赖 $\text{NAD}^+$ 的 MTHFD2；胞质 MTHFD1 在默认方向上则是**消耗**而非生成 NADPH。
2. ⭐ **10-甲酰-THF 脱氢步骤（ALDH1L1 vs ALDH1L2 的镜像调控）**：ALDH1L1（胞质）与 ALDH1L2（线粒体）催化 10-甲酰-THF 彻底氧化为 $\text{CO}_2$ 并伴随 $\text{NADP}^+ \to \text{NADPH}$。这一看似“浪费一碳单位”的反应实则是调节各区室一碳池大小与平衡氨基酸氧化的精密泄洪阀。肿瘤细胞**普遍下调胞质 ALDH1L1**（以免掠夺嘌呤/胸苷酸所需的一碳底物），却**显著高表达线粒体 ALDH1L2**——其生物学意义在于，线粒体 OXPHOS 在缺氧、致癌转化或失巢生长（anchorage-independent growth）时产生大量致死性线粒体 ROS。尽管适度 ROS 可促进增殖信号，但**清除过量线粒体 ROS 是肿瘤存活与远处转移的先决条件**：例如，人肺癌细胞在失巢生长时利用胞质 IDH1 还原羧化 $\alpha$-KG 生成柠檬酸并运入线粒体经 IDH2 氧化产 NADPH；同样，线粒体丝氨酸分解与 **ALDH1L2 活性被证实对缺氧下线粒体 ROS 控制及黑色素瘤远处转移至关重要**。

大样本肿瘤转录组与计算建模进一步揭示：尽管不同瘤种间丝氨酸利用度差异巨大，但**核苷酸合成、GSH 合成与 NADPH 生成基因在泛癌种中呈现高度共调控**，反映了增殖细胞将核酸组装与氧化防御刚性耦合的底层逻辑。这种偶联在 **SSP 与 PPP 的交汇**中体现得淋漓尽致：两者共享葡萄糖上游碳源，PPP 提供核糖-5-磷酸（R5P）与胞质 NADPH，SSP 提供一碳单位、甘氨酸/半胱氨酸（GSH 前体）与线粒体 NADPH，双轨护航快速增殖。

![yang2016_fig4](../attachments/Zotero/yang2016Serine/yang2016_fig4.webp)

**原图 Figure 4 逐要素精讲（Intersection of metabolic pathways to support nucleotide production and antioxidant defence）**：
- **左纵轴（糖酵解碳流）**：Glucose → G6P → F6P → FBP → G3P → 3-PG。
- **上部交汇（PPP，浅橙氧化支与深橙非氧化支）**：G6P 经 6PG 至 R5P 生成两分子胞质 NADPH，服务于脂质合成、NOX 信号以及还原型 GSH 再生（实心圆点代表正向支持）；非氧化支在 F6P、G3P 与 R5P 间灵活调配碳骨架；R5P 向下直接汇入 Nucleotides。
- **底部交汇（SSP）**：3-PG 经 SSP 生成 Serine 与 Glycine，一方面向上与 R5P 汇合共同构成核苷酸合成的完整原料，另一方面向右直接合成 GSH，并向下通过线粒体叶酸循环产生 NADPH 共同维持 GSH 还原态以执行抗氧化防御。

### 3.2 甲硫氨酸循环、叶酸陷阱与“ATP 桥梁”新范式

甲硫氨酸循环的核心产物是通用甲基供体 **[[S-腺苷甲硫氨酸|S-adenosylmethionine, SAM]]**，由[[甲硫氨酸腺苷转移酶|Methionine adenosyltransferase, MAT]]（亦称 SAM 合成酶）以甲硫氨酸和 **ATP** 为底物催化生成：

$$\text{Methionine} + \text{ATP} + \text{H}_2\text{O} \xrightarrow{\text{MAT}} \text{SAM} + \text{PP}_i + \text{P}_i$$

SAM 在众多甲基转移酶催化下将甲基转移至 DNA、RNA、组蛋白及脂质，生成副产物 **[[S-腺苷同型半胱氨酸|S-adenosylhomocysteine, SAH]]**，进而水解为[[同型半胱氨酸|Homocysteine]]。同型半胱氨酸的再甲基化回补甲硫氨酸依赖两条途径：
- **叶酸依赖途径（全身普适）**：[[亚甲基四氢叶酸还原酶|Methylenetetrahydrofolate reductase, MTHFR]] 催化 5,10-亚甲基-THF **不可逆**还原为 5-甲基-THF；随后，广谱表达的[[甲硫氨酸合成酶|Methionine synthase, MS]] 以**维生素 $\text{B}_{12}$** 为辅因子，将 5-甲基-THF 的甲基转移给同型半胱氨酸生成甲硫氨酸并释放游离 THF。==若缺乏维生素 $\text{B}_{12}$，MS 失活将导致所有叶酸被不可逆地锁死在 5-甲基-THF 形式，即经典的“叶酸陷阱（folate trapping）”==。人体稳态同位素示踪证实，全身同型半胱氨酸再甲基化所需的大多数甲基均源自丝氨酸。
- **胆碱-甜菜碱途径（肝肾特异）**：胆碱氧化为甜菜碱（betaine），在[[甜菜碱-同型半胱氨酸甲基转移酶|Betaine-homocysteine S-methyltransferase, BHMT]] 催化下将同型半胱氨酸甲基化为甲硫氨酸，副产物二甲基甘氨酸（DMG）可进一步进入线粒体叶酸循环提供一碳单位。

> [!warning] 颠覆性机制修正：癌细胞中叶酸循环与甲硫氨酸循环的“解偶联”与 ATP 桥梁
> 尽管经典教科书强调丝氨酸通过 5-甲基-THF 直接向甲硫氨酸循环供甲基，但 Maddocks et al. (2016) 等研究揭示了一个关键事实：⭐ ==在含足量外源甲硫氨酸的培养基中，许多癌细胞的叶酸循环与甲硫氨酸再甲基化实际上处于**解偶联（uncoupled）**状态==（仅当外源甲硫氨酸耗竭时才重新激活再甲基化）。然而，即便在完全检测不到同型半胱氨酸循环的情况下，**剥夺丝氨酸依然会导致 SAM 水平暴跌及 DNA/RNA 甲基化受损**！其真实机制在于：**丝氨酸通过叶酸循环驱动从头嘌呤合成，维持细胞内总体 ATP（与 GTP）库容，而 ATP 是 MAT 催化甲硫氨酸转化为 SAM 的刚性共底物**。这提示学界不能仅关注 $\text{ATP}/\text{AMP}$ 磷酸基团周转比值，而必须高度重视**嘌呤从头合成速率对细胞总 ATP 池稳态的全局性决定作用**。

此外，同型半胱氨酸与丝氨酸还通过**转硫通路**缩合生成胱硫醚（cystathionine），进一步裂解为半胱氨酸用于 GSH 合成，使丝氨酸同时从“甘氨酸前体”、“半胱氨酸前体”和“NADPH 还原力”三个维度锚定细胞抗氧化容量。

![yang2016_fig5](../attachments/Zotero/yang2016Serine/yang2016_fig5.webp)

**原图 Figure 5 逐要素精讲（The methionine cycle）**：
- **左环（Folate cycle）**：10-甲酰-THF 顶部引出一条长实线经过 Purine synthesis 指向右环顶部的 **ATP**，精准图解了“丝氨酸 → 叶酸循环 → 从头嘌呤合成 → ATP 池 → MAT 合成 SAM”的非甲基直接供体桥梁；左环底部的 5,10-亚甲基-THF 经 MTHFR 不可逆生成 5-甲基-THF。
- **双环交界（再甲基化枢纽）**：5-甲基-THF 经维生素 $\text{B}_{12}$ 依赖的 MS 将甲基交给同型半胱氨酸，同时再生游离 THF 回左环；右内侧的 Choline → Betaine 经 BHMT 同样完成再甲基化并产出 DMG。
- **右环及下游分支（Methionine cycle & Transsulfuration）**：Methionine + ATP 经 MAT 产 SAM（释放 $\text{P}_i + \text{PP}_i$）；SAM 供甲基转移酶反应后变为 SAH → Homocysteine；底部 Homocysteine 与外源/内源 Serine 缩合生成 Cystathionine，经转硫通路生成 Cysteine 并最终合成 Glutathione。

---

## 四、肿瘤中的 SSP 扩增悖论、胞核一碳分配与甘氨酸双面毒性

### 4.1 PHGDH 扩增瘤的“外源丝氨酸不可挽救”悖论

早在 30 年前即观察到肿瘤中 SSP 活性增强，而近年在**乳腺癌、黑色素瘤及结直肠癌**中频发 *PHGDH* 基因拷贝数扩增或过表达（与乳腺癌不良预后显著相关），甚至在非肿瘤性乳腺上皮细胞中过表达 PHGDH 即可诱发类似癌细胞的紊乱腺泡结构；此外，降脂药 [[PPARα 激动剂|Peroxisome proliferator-activated receptor-α agonists]] 的潜在致癌效应也被发现与其激活 SSP 密切相关。

然而，一个极具迷惑性的实验悖论曾长期困扰学界：高表达 PHGDH 的肿瘤细胞虽对外源丝氨酸依赖性低，但**即便在培养基中提供充足外源丝氨酸（且丝氨酸摄取率并未下降）的情况下，敲低或药理抑制 PHGDH（或其他 SSP 酶）仍会强烈抑制其体内外增殖与存活**；相反，非 PHGDH 扩增的癌细胞在有外源丝氨酸时对 PHGDH 抑制完全无感。

⭐ **同位素示踪破案（Pacold et al. 2016 等机制）**：
使用 `[U-13C]serine` 示踪 PHGDH 被抑制后的扩增型癌细胞发现，虽然细胞内标记的外源丝氨酸大量累积，但其**掺入 dTMP 与 AMP 的通量却反常骤降**！更为震撼的是，**进一步敲除胞质酶 SHMT1 可完全恢复外源丝氨酸向 dTMP 和 AMP 的掺入**。其核心机制如下：
1. 在 PHGDH 扩增瘤中，活跃的 SSP 通量正常情况下会对胞质 SHMT1 催化“甘氨酸 → 丝氨酸”的逆向反应施加负调控；
2. 当 PHGDH 被抑制、SSP 通量中断后，这种束缚被解除，SHMT1 启动**无效循环（futile regeneration）**——疯狂将甘氨酸与 5,10-亚甲基-THF 缩合为丝氨酸，**反向抽干胞质与细胞核内专供胸苷酸与嘌呤合成的 5,10-亚甲基-THF 池**！
3. 其他辅助成因还包括：SSP 失活扰乱葡萄糖碳分流与胞质 $\text{NAD}^+/\text{NADH}$ 比值，或削减 SSP 副产物 $\alpha$-KG 及 PHGDH 副反应生成的[[致癌代谢物|Oncometabolite]] **R-2-羟戊二酸（R-2-hydroxyglutarate）**。

需要指出的是，SSP 的促瘤必需性具有强烈的**细胞与器官背景特异性**：在 MYC 驱动的小鼠淋巴瘤模型中，造血干细胞敲除 *Phgdh* 并未显著影响淋巴瘤的发生。

### 4.2 胞核一碳分配、SUMO 化转位与基因组稳定性

胞内 5,10-亚甲基-THF 处于三条竞争路径的交汇点：胸苷酸（dTTP）合成、同型半胱氨酸再甲基化（经 MTHFR）以及甘氨酸向丝氨酸的转化（SHMT1）。为在 DNA 复制高峰期优先保障 dTTP 供应，细胞演化出精密的**细胞周期依赖性核转位机制**：
- **S 期 SUMO 化入核**：SHMT1 与胸苷酸合成酶（TYMS）、二氢叶酸还原酶（DHFR）在细胞周期 S 期发生 **SUMO（small ubiquitin-like modifier）修饰**并集体转位至细胞核，原位合成 dTTP。若缺失 SHMT1，5,10-亚甲基-THF 过度流向 SAM 合成，导致 dTTP 供应不足与 **DNA 尿嘧啶错配（uracil incorporation）**增加，诱发基因组不稳定性。
- **MTHFD1 核内富集**：脱氧胸苷酸从头合成所需的大多数 5,10-亚甲基-THF 源自线粒体甲酸经 MTHFD1 重建。在 **S 期、G2/M 期或叶酸缺乏**状态下，MTHFD1 亦富集于细胞核，牺牲胞质同型半胱氨酸再甲基化以力保核内 dTTP 合成。因此，*MTHFD1* 功能缺失突变或小鼠 *Mthfd1* 半合子缺失可通过 DNA 尿嘧啶错配累积、表观遗传甲基化改变或 NADPH 失衡显著调控肠癌发生。

### 4.3 甘氨酸的“一碳反向消耗悖论”与双路径细胞毒性

尽管甘氨酸既是 GSH 与嘌呤的必需前体，理论上又能通过 GLDC 提供一碳单位并经 SHMT 转化为丝氨酸，但在多种癌细胞中，==外源甘氨酸不仅无法替代丝氨酸支持增殖，反而在丝氨酸匮乏时呈剂量依赖性地进一步抑制增殖==。Yang & Vousden 清晰辨析了甘氨酸毒性的**两种截然不同机制**（临床与科研中极易混淆）：

| 比较维度 | 机制 A：一碳单位反向耗竭悖论 | 机制 B：毒性醛类代谢产物蓄积 |
| :--- | :--- | :--- |
| **典型触发场景** | 外源丝氨酸匮乏 + 补充高浓度甘氨酸；或 PHGDH 扩增瘤抑制 PHGDH 后解除 SHMT1 抑制 | **SHMT2 高表达/扩增肿瘤**（如胶质瘤）持续大量产甘氨酸，且伴随 **GLDC 缺失/失活** |
| **核心驱动酶与反应** | SHMT1 / SHMT2 催化逆向反应：$\text{Glycine} + \text{5,10-CH}_2\text{-THF} \to \text{Serine} + \text{THF}$ | **甘氨酸 C-乙酰转移酶（glycine C-acetyltransferase）**将过量甘氨酸转化为毒性副产物 |
| **直接致死/抑瘤介质** | 胞质/核内 5,10-亚甲基-THF 一碳池枯竭 → 嘌呤与胸苷酸合成阻断 | **氨基丙酮（aminoacetone）**与**甲基乙二醛（methylglyoxal）**等强毒性醛/酮类蓄积 |
| **外源甲酸（Formate）挽救实验** | **可完全挽救 ✓**（直接补充一碳池） | **无法挽救 ✗**（毒性完全独立于一碳匮乏） |
| **生物学与病理启示** | 解释了为何多数癌细胞中甘氨酸裂解系统对一碳池贡献极低；高膳食甘氨酸具潜在抑瘤价值 | 揭示 **GLDC 的核心生理与促瘤功能是“清除过量甘氨酸解毒”**而非主供一碳（与人类 *GLDC* 胚系突变致非酮症性高甘氨酸血症/甘氨酸脑病高度吻合） |

![yang2016_illust3_glycine_paradox_toxicity](../attachments/Zotero/yang2016Serine/yang2016_illust3_glycine_paradox_toxicity.webp)

> [!tip] 原理插图导读
> 本图将极易混淆的“甘氨酸双面毒性”以左右对照清晰剥离。左栏机制 A 的试金石是**外源甲酸可完全挽救**，本质是 SHMT 逆向反应抽干了 5,10-亚甲基-THF；右栏机制 B 的试金石是**外源甲酸无法挽救**，本质是 SHMT2 产能过剩叠加 GLDC 解毒缺位，使过量甘氨酸溢出至 GCAT 途径生成氨基丙酮与甲基乙二醛。

---

## 五、致癌基因、抑癌基因、表观遗传调控网络与 p53 命运分叉

### 5.1 多层级转录与表观遗传调控图谱

肿瘤细胞通过致癌信号激活、抑癌约束解除与染色质表观重塑三大维度，全面劫持 SSP 与线粒体一碳代谢酶系：

1. **核心枢纽 ATF4 及其上游协同网络**：
   - **NRF2（NFE2L2）–ATF4 轴**：在人非小细胞肺癌（NSCLC）中，抗氧化核心转录因子 NRF2 依赖 ATF4 上调 *PHGDH*、*PSAT1* 与 *SHMT2*，并与 NRF2 对 PPP 基因的转录激活形成完美协同，一站式偶联 GSH、NADPH 与核苷酸合成。
   - **表观遗传去抑制（KDM4C）与激活（G9A/EHMT2）**：ATF4 激活 SSP 基因需要组蛋白去甲基化酶 **KDM4C** 清除抑制性标记 H3K9me3（*KDM4C* 本身在多种人类癌症中扩增）；同时，组蛋白 H3K9 甲基转移酶 **G9A** 响应丝氨酸剥夺，通过在相应基因座催化 **H3K9 单甲基化（H3K9me1）**上调 *PHGDH*、*PSAT1*、*PSPH* 与 *SHMT2*（G9A 依赖性可被外源丝氨酸挽救；是否依赖 ATF4 原文标注尚不明确）。
   - **MDM2 的非经典 p53 非依赖功能**：在丝氨酸饥饿下，传统 p53 负调控因子 E3 泛素连接酶 **MDM2** 被直接招募至染色质，以 **p53 非依赖但 ATF3/ATF4 依赖**的方式促进 SSP 酶转录。
2. **经典致癌驱动因子与代谢感应器**：
   - **MYC 与 HIF1α**：MYC 直接诱导全部三种 SSP 酶，使 MYC 高表达瘤在营养匮乏下高度依赖 SSP；MYC 还与缺氧诱导因子 **HIF1α** 协同诱导线粒体 **SHMT2**，维持缺氧下线粒体 NADPH 与氧化还原稳态。有趣的是，在肿瘤微环境中，基质成纤维细胞缺失自噬接头蛋白 **p62** 会导致 MYC 下降、SSP 受损及 ROS 诱导炎症，反而间接促进邻近肿瘤进展。在 MYC 驱动的 B 细胞淋巴瘤小鼠中，虽伴随 SHMT1/2 上调，但两者对肿瘤起始均非必需。
   - **HER2、SP1 与 NF-Y**：乳腺上皮细胞中 *HER2*（*ERBB2*）过表达以及泛癌上调的基础转录因子 SP1、NF-Y 均可正向调控 *PHGDH* 启动子。
   - **KRAS 与 mTORC1**：NSCLC 中 *KRAS* 激活突变显著上调包括 **MTHFD2** 在内的叶酸代谢酶；生长调控核心 **mTORC1** 诱导 MTHFD2 表达以强力驱动从头嘌呤合成通量。
3. **抑癌基因与反向代谢重编程**：
   - **AMPK–PGC1α–ERRα 轴**：能量应激感受器 AMPK 通过激活 PGC1α 与 ERRα **转录抑制** *MTHFD1*、*MTHFD1L* 与 *MTHFD2*。在 AMPK 活性低下的乳腺癌中，过表达 PGC1α 可显著增强肿瘤对**抗叶酸治疗**的敏感性。
   - **PKCζ 缺失与谷氨酰胺-糖异生代偿**：抑癌激酶 [[PKCζ|Protein kinase Cζ]] 正常情况下间接限制 PHGDH 与 PSAT1 的表达与活性。PKCζ 缺失后，肿瘤细胞在葡萄糖受限时能够上调[[谷氨酰胺分解|Glutaminolysis]]，经 TCA 循环与糖异生将谷氨酰胺碳源导入 SSP，同时利用谷氨酰胺 $\alpha$-氮支撑 PSAT1 转氨基反应，从而在肠癌小鼠模型中加速肿瘤发展。
   - **TAp73 的反常促瘤作用**：通常被视为抑癌基因的 p53 家族成员 **TAp73**，反而通过增强谷氨酰胺分解间接上调 PHGDH 与 PSAT1，在特定代谢应激下支持癌细胞存活。

![yang2016_fig6](../attachments/Zotero/yang2016Serine/yang2016_fig6.webp)

**原图 Figure 6 逐要素精讲（Regulation of serine metabolism genes in cancer）**：
- **图例规范**：实线箭头/平头线代表直接转录激活/抑制，虚线代表间接调控；橙色椭圆代表 SSP 三酶（PHGDH、PSAT1、PSPH），深蓝色椭圆代表一碳叶酸酶（MTHFD1/1L、MTHFD2、SHMT2）。
- **上半区（应激与表观输入）**：氧化应激经 NRF2、丝氨酸饥饿经 MDM2、组蛋白甲基化经 KDM4C 三路汇聚至核心枢纽 **ATF4**，后者全面激活 PHGDH、PSAT1、PSPH 与 MTHFD2；G9A 平行激活 SSP 三酶与 SHMT2；左侧 AMPK–PGC1α/ERRα 强力抑制 MTHFD1/1L/2，与 KRAS 激活 MTHFD2 形成拮抗。
- **下半区（致癌与抑癌交错调控）**：SP1、NF-Y 与 HER2（虚线）激活 PHGDH，p53 直接抑制 PHGDH；TAp73（虚线激活）与 PKCζ（虚线抑制）双向微调 PHGDH 与 PSAT1；底部 MYC 广谱激活 SSP 三酶及 SHMT2，并与 HIF1α 协同聚焦于 SHMT2。

### 5.2 p53 在丝氨酸剥夺中的双相命运开关

> [!info] 物理/生理直觉类比
> 面对外源丝氨酸骤然断供引发的“燃料危机与引擎过热（OXPHOS-ROS 飙升）”，野生型 p53 扮演了**智能应急配电控制器**：它果断按下 p21 急停开关（暂停耗材巨大的 DNA 复制与核苷酸装配），把仅存的丝氨酸全部切入灭火系统（GSH 合成），保住细胞熬过切换期；而 p53 缺失的癌细胞如同拆除熔断器的失控引擎，在燃料枯竭时仍全速强行合成核苷酸，最终因 GSH 耗尽与 ROS 爆燃而自毁。

p53 对丝氨酸代谢的调控呈现高度**语境依赖的双相性**：
- **急性强激活促凋亡**：非基因毒性 MDM2 抑制剂 **Nutlin-3** 强烈激活 p53 时，p53 可直接转录抑制 *PHGDH* 表达并推动细胞凋亡。
- ⭐ **生理性丝氨酸剥夺下的存活适应（Maddocks et al. 2013 经典机制）**：当细胞遭遇外源丝氨酸剥夺，一碳中间体匮乏首先引发**嘌呤合成下降**，进而激活野生型 p53；p53 诱导 **p21 依赖性细胞周期阻滞**，暂停增殖与核苷酸消耗，使细胞得以将有限的丝氨酸优先分流至 **GSH 合成**，成功中和从糖酵解切入 SSP/OXPHOS 所伴随的剧烈 ROS 爆发。
- **肿瘤选择性脆弱性**：鉴于 **>50% 的人类癌症存在 *TP53* 突变或缺失**，p53 缺失虽赋予细胞抵御致癌应激的早期优势，却剥夺了其在丝氨酸剥夺下的代谢灵活性，使其对膳食丝氨酸限制产生高度选择性脆弱性（注：表达错义突变型 p53 的肿瘤是否复现 p53 缺失表型，原文明确指出**尚待确定**）。

```mermaid
flowchart TD
    STRESS["外源丝氨酸剥夺 / 营养与氧化应激"] --> ONCO["致癌与表观激活：MYC / NRF2-ATF4 / MDM2 / KDM4C / G9A / KRAS / mTORC1"]
    STRESS --> P53_TRIG["一碳不足 -> 嘌呤合成初降 + 代偿性 OXPHOS 升高产 ROS"]
    ONCO --> ENZ["上调 SSP (PHGDH/PSAT1/PSPH) 与线粒体一碳酶 (SHMT2/MTHFD2)"]
    AMPK["能量应激：AMPK -> PGC1a / ERRa"] -.->|"转录抑制"| FOL["下调 MTHFD1 / MTHFD1L / MTHFD2"]

    P53_TRIG --> WT{"p53 功能状态分叉"}
    WT -->|"p53 野生型 (WT)"| P21["诱导 p21 细胞周期阻滞"]
    P21 --> GSH_SAVE["暂停核苷酸合成 -> 丝氨酸优先分流至 GSH"]
    GSH_SAVE --> SURV["有效清除 OXPHOS-ROS -> 完成 SSP 代谢适应并存活"]

    WT -->|"p53 缺失型 (>50% 人类癌症)"| NO_STOP["丧失 p21 阻滞 -> 强行继续合成核苷酸"]
    NO_STOP --> ROS_DIE["丝氨酸与 GSH 枯竭 + ROS 爆发 -> 氧化应激死亡（-SG 敏感）"]
```

---

## 六、临床转化全景、精准分层策略与免疫微环境警示

基于对丝氨酸与一碳代谢网络脆弱性的深度解构，Yang & Vousden 系统梳理了四大临床转化方向及其潜在瓶颈与生物标志物分层策略：

| 干预维度 | 核心策略与代表药物/方案 | 精准获益人群 / 生物标志物 | 协同联用方案 | 关键毒性、耐药机制与局限性 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 外源营养限制（饮食干预）** | **无丝氨酸/甘氨酸饮食（`-SG` diet）**（类比苯丙酮尿症的苯丙氨酸限制临床方案）；探索性**高甘氨酸饮食** | **无 SSP 扩增**且伴 **p53 缺失**的肿瘤（小鼠 `-SG` 饮食可选择性降低血浆 Ser/Gly 达 **50%** 且健康耐受，显著延缓移植瘤生长） | 联用 **OXPHOS 抑制剂（二甲双胍、苯乙双胍）**可放大能量危机；联用促 ROS 或抗氧化抑制剂具强协同潜力 | SSP 扩增瘤天然耐药；错义突变 p53 的响应尚不明确；肝肾内源合成限制血浆进一步清零 |
| **2. 靶向从头合成（SSP 抑制）** | **PHGDH 小分子抑制剂**（临床前研发阶段；原文未报告具体化合物 $IC_{50}$ 值，标注：**原文未报告**） | **PHGDH / SSP 扩增型肿瘤**（如特定乳腺癌、黑色素瘤、结直肠癌） | 潜在与限制外源丝氨酸评估平衡（需警惕膳食补丝氨酸抵消抑瘤效果） | ① **中枢神经系统毒性**（血脑屏障限制外源丝氨酸入脑，虽可试探高膳食丝氨酸挽救但恐逆转抗瘤）；② **阶段依赖性争议**：诱导型 shRNA 在已建立移植瘤中敲除 *PHGDH* 未能抑瘤，提示 SSP 依赖可能局限于肿瘤起始阶段 |
| **3. 下游一碳通路与双区室协同** | 经典抗叶酸药（**甲氨蝶呤 MTX、5-氟尿嘧啶 5-FU**）；新型 **SHMT2、MTHFD2、SHMT1** 靶向抑制剂 | 肿瘤丝氨酸/叶酸基因高表达谱、血浆/尿液对 MTX 的代谢组学响应、**丝氨酸正电子发射断层扫描（PET）**高摄取瘤；PGC1α 过表达可增敏抗叶酸治疗 | ⭐ **联合靶向 MTHFD2（线粒体）+ SHMT1（胞质）**，在体内产生强协同抑瘤效应 | 单药抑制线粒体通路极易诱发**胞质 MTHFD1/SHMT1 逆向代偿耐药** |
| **4. 肿瘤免疫微环境约束（警示）** | 系统性一碳或丝氨酸剥夺联合**免疫检查点抑制剂（ICI）** | 需审慎评估肿瘤微环境免疫浸润状态 | 避免盲目与免疫激活疗法同步全天候叠加 | ==效应 T 细胞激活与抗肿瘤功能高度依赖代谢重塑与一碳供应==，系统性剥夺丝氨酸/一碳代谢可能削弱抗肿瘤 T 细胞免疫并拮抗 ICI 疗效 |

![yang2016_illust4_p53_metabolic_therapy](../attachments/Zotero/yang2016Serine/yang2016_illust4_p53_metabolic_therapy.webp)

> [!tip] 原理插图导读
> 本图左侧聚焦 `-SG` 饮食触发的 **p53 命运二分法**（直观区分 p53 WT 通过 p21 阻滞与 GSH 分流逃生 vs p53 缺失因 ROS 爆燃致死），右侧将全文临床转化部分凝练为四张决策卡片。尤其需要重视卡片 04 的**免疫微环境警示**——这是肿瘤代谢治疗从“杀伤裸鼠移植瘤”迈向“真实免疫健全患者临床试验”时必须跨越的核心鸿沟。

```mermaid
flowchart TD
    DX["肿瘤分子分型与代谢显像（基因测序 + 丝氨酸 PET）"] --> CHECK1{"是否存在 PHGDH / SSP 扩增？"}
    CHECK1 -->|"是（SSP 扩增型）"| TX1["策略 A：靶向 PHGDH 抑制剂（解除 SHMT1 抑制触发一碳耗竭）"]
    TX1 --> WARN1["监测：脑神经毒性 + 评估肿瘤分期（起始期 vs 已形成期）"]

    CHECK1 -->|"否（依赖外源丝氨酸）"| CHECK2{"p53 是否缺失 / 失活？"}
    CHECK2 -->|"是（p53 缺失型）"| TX2["策略 B：-SG 饮食（降血浆 Ser/Gly 50%）+ 二甲双胍/苯乙双胍或促 ROS 药物"]
    CHECK2 -->|"否（p53 野生型）"| TX3["策略 C：抑制线粒体一碳通路（MTHFD2）+ 联合阻断胞质代偿（SHMT1）"]

    TX1 --> IMM["统一临床准入评估：审慎评估对效应 T 细胞及免疫检查点抑制剂 (ICI) 疗效的影响"]
    TX2 --> IMM
    TX3 --> IMM
```

---

## 七、高阶自测题（概念辨析与实验设计）

**1. 【变构调控与药理反证】在缺乏外源丝氨酸时，癌细胞如何通过糖酵解末端的 PKM2 协同激活上游 SSP？为何使用小分子 PKM2 激活剂反而会诱发癌细胞的“丝氨酸营养缺陷（auxotrophy）”？**

> [!success]- 参考答案与深度解析
> - **内源协同机制**：生理浓度丝氨酸是 PKM2 的天然变构激活剂。外源丝氨酸骤降导致 PKM2 失活、糖酵解终步受阻，引起上游 3-PG 与 2-PG 蓄积；其中 **3-PG 为 PHGDH 提供高浓度底物**，而 **2-PG 直接作为变构激活剂增强 PHGDH 催化活性**，同时配合 GCN2–ATF4 轴转录上调 SSP 三酶，实现高效分流。
> - **PKM2 激活剂致营养缺陷机制**：小分子激活剂绕过丝氨酸浓度信号，将 PKM2 强制锁定在高活性状态，使葡萄糖碳流高速冲向丙酮酸而无法在 3-PG/2-PG 节点蓄积，彻底切断 SSP 的底物供给与 2-PG 变构激活，导致细胞完全丧失内源合成丝氨酸的能力，被迫绝对依赖外源丝氨酸。

**2. 【热力学与代谢可塑性】为什么绝大多数增殖癌细胞不直接用胞质 SHMT1/MTHFD1 满足全部一碳需求，而要默认“线粒体 SHMT2/MTHFD2/MTHFD1L 氧化产甲酸 → 跨膜 → 胞质 MTHFD1 还原”的迂回路径？当药物阻断线粒体通路后，肿瘤细胞如何产生耐药，应采取何种联合策略？**

> [!success]- 参考答案与深度解析
> - **迂回路径的三大驱动力**：① **氧化还原电位差**：胞质高 $\text{NADPH}/\text{NADP}^+$ 驱动 MTHFD1 偏向还原方向，线粒体高氧化电位与高 $\text{NAD}^+$ 驱动 MTHFD2 偏向氧化方向；② **副产物红利**：线粒体超额运转可额外产出甘氨酸、线粒体 NADH（供呼吸链）、线粒体 NADPH（经 ALDH1L2 清除 ROS）以及线粒体 ATP（经 MTHFD1L 再生），并配合 mTOR 诱导嘌呤合成体与线粒体共定位；③ 组织差异性酶表达。
> - **耐药与协同策略**：阻断线粒体通路会使胞质 10-甲酰-THF 池急剧下降，质量作用力逆转胞质 MTHFD1/SHMT1 的反应方向，从而代偿性维持 dTTP 与嘌呤合成。因此，**联合靶向线粒体 MTHFD2 与胞质 SHMT1** 可彻底封死逆向代偿，实现强协同抑瘤。

**3. 【机制悖论破案】在 PHGDH 扩增的乳腺癌细胞中，即使培养基含有充足的外源丝氨酸，抑制 PHGDH 仍会显著抑制细胞增殖；而外源补充高浓度甘氨酸同样在丝氨酸匮乏时抑制增殖。请从同位素示踪与 SHMT1/2 反应方向的角度，揭示这两个现象背后共同的底层生化机制。**

> [!success]- 参考答案与深度解析
> - **共同底层机制——SHMT 驱动的一碳池反向耗竭**：
>   - 在 **PHGDH 扩增瘤**中，活跃的 SSP 正常情况下抑制胞质 SHMT1 的逆向反应；一旦抑制 PHGDH，SHMT1 解除抑制并启动无效循环（$\text{Glycine} + \text{5,10-CH}_2\text{-THF} \to \text{Serine} + \text{THF}$），反向抽干胞质/核内 5,10-亚甲基-THF，导致即便胞内累积了大量外源 `[U-13C]serine`，其向 dTMP 和 AMP 的掺入仍严重受阻（敲除 SHMT1 可完全挽救）。
>   - 在 **丝氨酸匮乏 + 高甘氨酸**条件下，质量作用力同样驱动 SHMT1/2 执行上述逆向反应消耗一碳单位，阻断嘌呤合成（外源补充甲酸可完全挽救）。
> - **延伸鉴别**：需与 SHMT2 扩增胶质瘤中“GLDC 缺失导致过量甘氨酸经 GCAT 转化为氨基丙酮与甲基乙二醛”的醛类毒性区分——后者**无法被外源甲酸挽救**。

**4. 【表观遗传代谢偶联】某实验团队在含足量甲硫氨酸的培养基中，用同位素示踪发现某癌细胞系的丝氨酸 $\beta$-碳完全未进入甲硫氨酸（叶酸循环与甲硫氨酸循环解偶联），但剥夺丝氨酸后该细胞系的 SAM 水平与 DNA 甲基化依然显著下降。请解释这一看似矛盾的实验现象。**

> [!success]- 参考答案与深度解析
> - **核心机制为“ATP 桥梁”而非直接甲基传递**：在含甲硫氨酸培养基中，癌细胞可直接摄取外源甲硫氨酸而关闭同型半胱氨酸再甲基化，使丝氨酸碳不直接出现在甲硫氨酸的甲基上。
> - 然而，甲硫氨酸必须在 **MAT** 催化下消耗 **1 分子 ATP** 才能转化为甲基供体 SAM（$\text{Methionine} + \text{ATP} \to \text{SAM} + \text{PP}_i + \text{P}_i$）。丝氨酸通过叶酸循环为**从头嘌呤合成**提供关键一碳单位，维持细胞内总 ATP（及 GTP）池的绝对容量。剥夺丝氨酸会导致从头嘌呤合成受阻、总 ATP 池萎缩，从而从共底物端卡死 MAT 反应，间接导致 SAM 枯竭与 DNA/RNA 甲基化下降。

**5. 【临床转化与联合用药设计】针对一名 *TP53* 缺失、无 *PHGDH* 扩增的实体瘤患者，基于 Yang & Vousden (2016) 的机制框架，请设计一套以膳食干预为核心的代谢联合治疗方案，并指出在将其与 PD-1 免疫检查点抑制剂联用时必须警惕的核心生物学风险。**

> [!success]- 参考答案与深度解析
> - **精准代谢联合方案**：
>   1. **基石干预**：采用**无丝氨酸/甘氨酸饮食（`-SG` diet）**将循环 Ser/Gly 降低约 50%。因肿瘤无 *PHGDH* 扩增且缺失 *TP53*，其在丝氨酸受限时无法启动 p53–p21 周期阻滞，被迫继续消耗有限丝氨酸合成核苷酸，导致 GSH 枯竭而暴露于致命的氧化应激。
>   2. **协同增效**：联合 **OXPHOS 抑制剂（如二甲双胍或苯乙双胍）**，精准打击癌细胞在 PKM2 活性下降后赖以维系 ATP 的代偿性氧化磷酸化；或联合促 ROS 药物进一步放大 GSH 耗竭引发的氧化应激杀伤。
> - **免疫联合警示**：效应 T 细胞的活化、克隆扩增与肿瘤杀伤同样高度依赖丝氨酸与一碳代谢重塑。系统性剥夺丝氨酸或抑制一碳通路可能直接钝化抗肿瘤 T 细胞免疫应答，因此与 PD-1/PD-L1 免疫检查点抑制剂联用时存在显著的**免疫抑制拮抗风险**，必须在临床前免疫健全模型中严格评估给药时序与窗口。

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
