---
title: 'Ferroptosis turns 10: Emerging mechanisms, physiological functions, and therapeutic applications'
tags:
- Literature/TumorMetabolism
- tumor-metabolism/ferroptosis
- cell-death/regulated-necrosis
- lipid-peroxidation/iron-metabolism
- redox-biology/antioxidant-defense
- literature-review/cell-2022
authors:
- Brent R Stockwell
journal: Cell
year: 2022
doi: 10.1016/j.cell.2022.06.003
status: 精读完成
related: []
collections:
- 肿瘤代谢/6. 代谢物的非经典功能：致癌代谢物、乳酸化与新型细胞死亡
citekey: stockwell2022Ferroptosis
zotero-key: QC3UKK3I
zotero_uri: zotero://select/library/items/QC3UKK3I
published: '2022-07-07'
---

# Ferroptosis turns 10: Emerging mechanisms, physiological functions, and therapeutic applications

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/QC3UKK3I)
> - **PDF 附件**：[Stockwell - 2022 - Ferroptosis turns 10 Emerging mechanisms, physiological functions, and therapeutic applications.pdf](zotero://open-pdf/library/items/GI8E5EU2)
> - **Citekey**：`@stockwell2022Ferroptosis`

---

> [!abstract] 文献核心摘要与学术定位
> 本文是铁死亡（[[铁死亡|Ferroptosis]]）概念提出者 **Brent R. Stockwell** 于 2022 年在 *Cell* 发表的十周年里程碑综述。文章跳出了传统“氧化应激致死”的笼统叙事，首次系统性地将铁死亡锚定在**代谢（Metabolism）**、**活性氧生物学（ROS Biology）**与**铁稳态调控（Iron Regulation）**三大学科的交叉枢纽上。全文不仅完整梳理了从膜结合多不饱和脂肪酸磷脂（PUFA-PL）生物合成、亚细胞器时空级联（以内质网为核心枢纽）、四大平行抗铁死亡防线，到肿瘤免疫微环境双向博弈、多器官病理损伤及四类铁死亡诱导剂（FIN Class I–IV）的转化蓝图，更直面领域内最具挑战的六大核心辨析与未来十年三大未解之谜。

---

## 一、学术史源流、十年里程碑与核心生化定义

### 1.1 三大经典学科的百年交汇与铁死亡的诞生

铁死亡并非凭空出现的新现象，而是 18 世纪以来三大独立研究领域跨越两百余年最终交汇的产物：

1. **氨基酸与脂质代谢流**：1955 年 Harry Eagle 证实[[半胱氨酸|Cysteine]]（cys）是小鼠成纤维细胞 L 株与 HeLa 细胞存活增殖的必需氨基酸；1973 年 Jerry Mitchell 发现对乙酰氨基酚所致大鼠肝坏死依赖于[[谷胱甘肽|Glutathione]]（GSH）与半胱氨酸耗竭；1977 年 Shiro Bannai 证实剥夺细胞外[[胱氨酸|Cystine]]引发的细胞死亡伴随 GSH 耗竭且可被维生素 E 逆转。在脂质侧，Chevreul（1823）分离脂肪酸，Burr 夫妇（1929）证实亚油酸（18:2）与亚麻酸（18:3）等[[多不饱和脂肪酸|Polyunsaturated Fatty Acids (PUFAs)]]为必需营养素，Vauquelin、Gobley 与 Thudichum（1813–1874）确立了膜[[磷脂|Phospholipids (PLs)]]的化学基础。
2. **ROS 生物学与硒蛋白防御**：Thénard（1818）合成 $\text{H}_2\text{O}_2$，Berzelius（1818）发现硒元素；1980 年 Bannai 与 Kitamura 鉴定出负责输入胱氨酸的反向转运体 [[System xc-|System xc-]]；1982 年 Fulvio Ursini 团队发现定位于膜界面的硒蛋白[[谷胱甘肽过氧化物酶4|Glutathione Peroxidase 4 (GPX4)]]，专司还原膜脂质氢过氧化物；1985 年 Helmut Sies 提出“氧化应激（Oxidative stress）”概念。
3. **铁稳态与自由基化学**：1876 年 Henry Fenton 提出亚铁离子催化过氧化物裂解生成羟自由基的[[芬顿反应|Fenton Reaction]]；随后[[铁蛋白|Ferritin]]（Laufberger, 1937）、[[转铁蛋白|Transferrin (Tf)]]（Holmberg & Laurell, 1945）、二价金属转运体 [[DMT1|DMT1 (NRAMP2)]]（Andrews 团队, 1997）及铁外排蛋白[[膜铁转运蛋白|Ferroportin]]的相继发现，构筑了细胞铁稳态的分子框架。

2001–2003 年，Stockwell 实验室在针对 $HRAS^{\text{V12}}$ 突变细胞的选择性致死小分子高通量筛选中发现 **Erastin**（*eradicator of RAS-transformed cells*），并于 2008 年鉴定出 **RSL3**（*RAS-selective-lethal-3*），证实二者均诱发一种不依赖半胱天冬酶（Caspase）、但严格依赖细胞内铁水平与氧化应激的非凋亡性死亡。同年，Marcus Conrad 团队在遗传学层面证实 *Gpx4* 基因失活诱发可被 $\alpha$-生育酚（维生素 E）挽救的脂质过氧化死亡，而过表达 System $x_c^-$ 轻链（SLC7A11/xCT）具有保护作用。最终在 **2012 年**，Stockwell 与 Scott Dixon 等人正式命名这一独立于凋亡、坏死性凋亡（Necroptosis）与无序坏死的调节性细胞死亡形式为**铁死亡（Ferroptosis）**。

![stockwell2022_fig1](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig1.webp)

> [!info] 原文献 Figure 1 逐项精读：铁死亡十年文献爆发与核心术语表
> - **文献增长曲线（2012–2021）**：PubMed 年度铁死亡相关论文量呈现典型指数级攀升，从 2012 年的寥寥数篇跃升至 2021 年近 **1,600 篇/年**。
> - **十年关键里程碑时间轴**：
>   - **2012**：正式命名铁死亡；确立 System $x_c^-$ 的抑制作用；发现首个诱导剂 Erastin 与首个抑制剂 Ferrostatin-1。
>   - **2014**：确立 GPX4 为铁死亡核心抑制酶（RSL3 分子靶点）。
>   - **2015**：发现 p53 通过调控铁死亡发挥抑癌功能；单倍体遗传筛选鉴定出 **ACSL4** 与 **LPCAT3** 为促铁死亡基因。
>   - **2016**：发现 GPX4 降解剂 **FIN56** 与铁氧化型过氧化物 **$\text{FINO}_2$**；证实脂氧合酶（ALOXs）参与铁死亡。
>   - **2017**：在植物（拟南芥）中发现铁死亡；脂质组学锁定含 AA/AdA 尾链的磷脂酰乙醇胺（PE）为核心致死脂质。
>   - **2018**：揭示硒代半胱氨酸（Sec）版 GPX4 在特定脑区中间神经元中的不可替代性。
>   - **2019**：发现细胞间接触（E-cadherin–Hippo–YAP）抑制铁死亡；$\text{CD8}^+$ T 细胞经 IFN-γ 诱导肿瘤铁死亡；鉴定出 GPX4 非依赖性防线 **FSP1–$\text{CoQ}_{10}$**。
>   - **2020**：发现 **GCH1–$\text{BH}_4$** 抗铁死亡轴；证实电离辐射可诱导铁死亡。
>   - **2021**：鉴定出线粒体特异性防线 **DHODH–$\text{CoQH}_2$**。
> - **原图术语表（Glossary）核心锚点**：明确区分还原态单硫醇**半胱氨酸（Cysteine）**与氧化态二硫键二聚体**胱氨酸（Cystine）**；定义**过氧化（Peroxidation）**为在分子碳链上引入过氧基团（$\text{O–O}$）；界定 **PUFA-PL** 为驱动铁死亡的真正膜结合底物。

### 1.2 铁死亡的严格定义与判定操作标准

⭐ **核心定义**：铁死亡是一种由**铁依赖性膜脂质过氧化（Iron-dependent lipid peroxidation）**驱动的调节性细胞死亡。在体外细胞培养体系中，其操作性判定标准为**细胞死亡可被铁螯合剂与亲脂性自由基捕获抗氧化剂双重抑制**；在人体或动物组织标本中，则需同时证实**铁依赖性脂质过氧化标志物阳性**，且**排除凋亡、坏死性凋亡等其他细胞死亡途径的激活**。

---

## 二、铁死亡的生化本质与三大促铁死亡支柱

铁死亡的分子逻辑可凝练为一个**“原料上膜—铁酶点火—链式失控”**的物理化学级联过程。如果把细胞膜比作一座建筑的承重墙，那么正常饱和脂肪酸（SFA）与单不饱和脂肪酸（MUFA）就像耐火砖石，而多不饱和脂肪酸磷脂（PUFA-PL）则是嵌在墙体中带有易燃引信（双烯丙基弱 $\text{C–H}$ 键）的木质横梁；一旦细胞内不稳定亚铁池（Labile Iron Pool, LIP）或含铁氧化酶擦出火星，且消防系统（GPX4/FSP1/DHODH/GCH1）失灵，火焰便会在脂双层内呈链式蔓延，最终导致膜刚度剧增、穿孔与崩塌。

### 2.1 自由基链式脂质过氧化的化学计量本质

多不饱和脂肪酸（如花生四烯酸 AA, $\text{C20:4}$ 与肾上腺酸 AdA, $\text{C22:4}$）之所以对过氧化高度敏感，根本原因在于其相邻 $\text{C=C}$ 双键之间夹着的**双烯丙基亚甲基（$-\text{CH=CH–CH}_2\text{–CH=CH}-$）**上的 $\text{C–H}$ 键解离能极低，极易被自由基夺氢。完整的铁驱动自由基链式反应如下：

$$\text{Fenton 起始反应：}\quad \text{Fe}^{2+} + \text{H}_2\text{O}_2 \longrightarrow \text{Fe}^{3+} + \text{OH}^- + \cdot\text{OH}$$

$$\text{链起始（双烯丙基夺氢）：}\quad \text{PUFA-PL-H} + \cdot\text{OH}\;(\text{或}\;\text{ALOX/POR}) \longrightarrow \text{PUFA-PL}^\bullet + \text{H}_2\text{O}$$

$$\text{氧加成与链式传播：}\quad \text{PUFA-PL}^\bullet + \text{O}_2 \longrightarrow \text{PUFA-PL-OO}^\bullet$$

$$\text{PUFA-PL-OO}^\bullet + \text{PUFA-PL-H} \longrightarrow \text{PUFA-PL-OOH} + \text{PUFA-PL}^\bullet$$

$$\text{亚铁介导链分支扩增：}\quad \text{PUFA-PL-OOH} + \text{Fe}^{2+} \longrightarrow \text{PUFA-PL-O}^\bullet + \text{OH}^- + \text{Fe}^{3+}$$

其中生成的烷氧自由基（$\text{PUFA-PL-O}^\bullet$）与过氧自由基（$\text{PUFA-PL-OO}^\bullet$）继续攻击邻近 PUFA-PL，形成自催化指数级链式扩散，同时发生 $\beta$-断裂生成 **4-羟基壬烯醛（4-HNE）** 与 **丙二醛（MDA）** 等高活性亲电醛类，共价交联蛋白质并破坏脂双层完整性。

![stockwell2022_illust1_triad_lipid_peroxidation](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_illust1_triad_lipid_peroxidation.webp)

> [!tip] 原理插图导读：三元交汇与双烯丙基链式过氧化拆解
> 本图将铁死亡拆解为从左到右的三个因果模块：**模块 1（脂质底物上膜）**阐明游离 PUFA 必须经 **ACSL4 + LPCAT3** 酯化嵌入磷脂双分子层才具备致死潜能，且 **PKCβII** 磷酸化 ACSL4 的 Thr328 位点构成强正反馈放大器，而 **ACSL3–MUFA** 则通过竞争性稀释膜内 PUFA 发挥保护作用；**模块 2（铁驱动链式过氧化）**聚焦 Tf/TfR1–DMT1 维持的游离 $\text{Fe}^{2+}$ 池与铁蛋白储存池之间的动态平衡，以及非酶促 Fenton 反应与酶促 **ALOX/PEBP1、POR** 共同攻击双烯丙基弱 $\text{C–H}$ 键启动自催化循环；**模块 3（修复与膜破坏终点）**对比了 **GPX4**（直接还原氢过氧化物为无毒醇）与 **iPLA2β**（剪切切除氧化尾链）两条解毒出口，以及一旦失控后由内质网膜硬化传导至质膜穿孔破裂的终末路径。

### 2.2 支柱一：脂质代谢与膜磷脂底物重塑（为何游离 PUFA 不致死？）

⭐ **范式颠覆：==游离 PUFA 本身不驱动铁死亡，只有被酯化掺入膜磷脂（PUFA-PL）的氧化尾链才具致死性==**。这一结论由两条独立遗传学证据锁死：

1. **ACSL4 与 LPCAT3 的底物激活与上膜通路**：在近单倍体 KBM7 细胞插入诱变筛选（Dixon et al., 2015）及 CRISPR 抑制筛选（Doll et al., 2017）中，失活[[长链脂酰辅酶A合成酶4|ACSL4]]（将长链 PUFA 激活为 PUFA-CoA）或[[溶血磷脂酰胆碱酰基转移酶3|LPCAT3]]（将 PUFA-CoA 酯化至膜溶血磷脂 $sn\text{-}2$ 位）均可使细胞对 RSL3 与 ML162 产生强耐药性。最新研究进一步揭示 **ACSL4 并非被动的管家酶，而更类似凋亡中的执行者 Caspase-3**：蛋白激酶 C $\beta\text{II}$ 亚型（**PKCβII**）能够感知早期的微弱脂质过氧化信号，随即磷酸化 ACSL4 的 **Thr328** 位点生成活化的 pACSL4，形成加速 PUFA 上膜与死亡执行的**前馈放大环路（Feedforward loop）**（Zhang et al., 2022）。此外，细胞密度与细胞间接触通过 **E-cadherin–Merlin–Hippo–YAP** 信号轴直接调控 *ACSL4* 转录，使高密度致密生长的上皮细胞对铁死亡显著耐受（Wu et al., 2019a）。
2. **iPLA2β 的反向剪切验证**：钙非依赖性磷脂酶 A2$\beta$（**iPLA2β / PLA2G6**）能够将已经过氧化的 PUFA-OOH 尾链从膜磷脂上直接水解切除，生成游离 PUFA-OOH 与溶血磷脂（lysoPL），从而强力抑制 p53 驱动的铁死亡（Chen et al., 2021b）。这一发现从反面证明：**氧化的 PUFA 尾链一旦脱离膜磷脂骨架便丧失致死能力**。临床遗传学上，*iPLA2β/PLA2G6* 功能缺陷与帕金森病运动障碍及胎盘滋养层细胞过度铁死亡（致胎儿发育不良）密切相关。
3. **ACSL 家族的功能分化与特定致死脂质谱**：
   - **ACSL1**：介导植物源共轭亚麻酸（如 $\alpha$-桐酸，$\alpha$-eleostearic acid）的促铁死亡效应（Beatty et al., 2021）。
   - **ACSL3**：激活油酸（Oleic acid）等[[单不饱和脂肪酸|Monounsaturated Fatty Acids (MUFAs)]]并掺入膜磷脂，通过置换膜内易氧化 PUFA 显著抑制铁死亡（Magtanong et al., 2019）。
   - **关键致死脂质分子**：Kagan 等人（2017）经 LC-MS/MS 鉴定 350 种磷脂（含 130 种氧化脂质），锁定含单个花生四烯酸（20:4）或肾上腺酸（22:4）尾链的**磷脂酰乙醇胺（PE）**与铁死亡敏感性相关性最高；此外，罕见的**双-PUFA 尾链磷脂（bis-PUFA-PLs）**（Kraft et al., 2020）、过氧化物酶体合成的 **PUFA-醚脂/缩醛磷脂（Plasmalogens）**（Zou et al., 2020a）以及 **2-花生四烯酸甘油（2-AG）** 均参与驱动铁死亡。
   - **能量应激对 PUFA 合成的闸门控制**：细胞能量危机激活 **AMPK**，通过磷酸化抑制乙酰辅酶 A 羧化酶（**ACC**）来限制 PUFA 从头生物合成，从而赋予细胞铁死亡抗性（Lee et al., 2020a）。

### 2.3 支柱二：铁代谢稳态与氧化态的辩证调控

细胞内铁的**化学价态**与**区室化储存**决定了 Fenton 反应与铁酶活性的上限：

- **输入与释放**：胞外携带 $\text{Fe}^{3+}$ 的转铁蛋白（Tf）经细胞膜**转铁蛋白受体 1（TfR1）**介导内吞进入内体，还原为 $\text{Fe}^{2+}$ 后经 **DMT1** 转运至胞质进入不稳定铁池（LIP）。
- **储存、自噬释放与伴侣递送**：多余铁以惰性 $\text{Fe}^{3+}$ 形式安全封存于铁蛋白（Ferritin）中。关键的是，铁装载进入铁蛋白依赖于 **GSH–$\text{Fe}^{2+}$ 复合物**的形成并由分子伴侣 **PCBP1**（poly(rC) binding protein 1）递送（Patel et al., 2021）；因此，**GSH 耗竭具有双重促铁死亡效应——既令 GPX4 失活，又从缓冲池动员游离 $\text{Fe}^{2+}$ 助燃 Fenton 化学**。反之，当细胞发生[[铁蛋白自噬|Ferritinophagy]]（`[背景补充]`：由自噬选择性接头蛋白 NCOA4 介导铁蛋白向溶酶体靶向降解；原文正文提及 ferritinophagy 与 Gao 2016/Hou 2016 文献，但未在正文中展开 NCOA4 蛋白命名）时，大量 $\text{Fe}^{2+}$ 释放入胞质，急剧放大铁死亡敏感性。此外，DNA 损伤应答激酶 **ATM** 可通过调控铁蛋白丰度影响铁死亡（Chen et al., 2020b）；线粒体半胱氨酸脱硫酶 **NFS1** 通过维持铁硫（Fe-S）簇生物合成防止铁饥饿反应与游离铁超载，从而抑制肺癌铁死亡（Alvarez et al., 2017）。
- **外排耐药**：除经典铁外排蛋白 Ferroportin 外，**Prominin-2（prom2）** 可促进含铁蛋白的多泡体（MVBs）和外泌体向胞外排出，大幅降低胞内铁库并介导铁死亡耐药（Brown et al., 2019）。
- **氧化态辩证法则**：非酶促 Fenton 传播严格需要还原态 **$\text{Fe}^{2+}$**，而脂氧合酶（ALOXs）催化活性中心则必须处于氧化态 **$\text{Fe}^{3+}$** 才能被激活（Schilstra et al., 1994）。

### 2.4 支柱三：酶促与非酶促氧化引擎

脂质氢过氧化物的初始生成由两套并行引擎协同驱动：

1. **铁依赖性脂质过氧化酶系**：
   - **脂氧合酶家族（ALOXs）**：催化 PUFA 生成初始脂质氢过氧化物作为 Fenton 链式反应的“火种”（Yang et al., 2016）。其中，**15-LOX** 与磷脂酰乙醇胺结合蛋白 1（**PEBP1**）形成复合物后，其底物特异性从游离 PUFA 精准切换为膜结合 PE 上的 PUFA 尾链（Wenzel et al., 2017）；而 **12-LOX（ALOX12）** 则是 p53 介导铁死亡所必需的关键酶（Chu et al., 2019）。
   - **细胞色素 P450 氧化还原酶（POR）**：CRISPR 筛选证实定位于内质网膜的黄素蛋白 POR 可直接向氧分子传递电子生成 $\text{H}_2\text{O}_2$ 并协同铁催化膜脂质过氧化（Zou et al., 2020b）。
2. **线粒体与氧化应激来源**：在半胱氨酸饥饿诱导的铁死亡中，线粒体电子传递链（ETC）的电子泄漏产生超氧阴离子（$\text{O}_2^{\bullet-}$）与 $\text{H}_2\text{O}_2$，与 $\text{Fe}^{2+}$ 反应放大脂质过氧化（Gao et al., 2019）。至于质膜 NADPH 氧化酶（NOX 家族）的作用，**本综述正文未作展开（原文未报告）**（`[背景补充]`：在 Dixon 2012 等早期研究及特定肿瘤如肾癌/胰腺癌中，NOX1/NOX4 产生的胞质 ROS 亦被证实可协同促进脂质过氧化）。

![stockwell2022_fig2](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig2.webp)

> [!info] 原文献 Figure 2 逐标注（i–ix）深度精讲：铁死亡核心分子网络
> 图中以**红色**标识促铁死亡因子/诱导剂、**蓝色/绿色**标识抑铁死亡因子/抑制剂，沿细胞膜至内质网构建了完整的 9 步逻辑链：
> - **（i）System $x_c^-$（SLC7A11/SLC3A2）**：位于右下角质膜，以 1:1 反向转运输入胞外胱氨酸、输出谷氨酸；受 **Erastin / IKE / Sulfasalazine / 高浓度 Glutamate** 抑制。
> - **（ii）GSH 生物合成与耗竭分流**：胱氨酸还原为半胱氨酸后，经 **GCLC** 与谷氨酸缩合生成 GSH；两条负向分流途径——**MDR1（ABCB1）** 外排 GSH 与 **CDO1** 分解代谢半胱氨酸——均可消耗 GSH 库并敏化铁死亡。
> - **（iii）GPX4 解毒通道**：利用 GSH 将致命的 **PUFA-PL-OOH** 还原为无毒的 **PUFA-PL-OH**；受 **RSL3 / ML162 / ML210 / FIN56** 靶向抑制或降解。
> - **（iv）iPLA2β 剪切修复通道**：直接水解切除氧化的 **PUFA-OOH** 尾链，留下溶血磷脂（lysoPL），阻断膜破坏。
> - **（v）PUFA-PL-OOH 死亡决胜节点**：位于中央内质网膜绿色框内，其下游受 **$\text{FINO}_2$** 促氧化推向细胞死亡，或被亲脂性自由基捕获剂 **Ferrostatin / Liproxstatin** 阻断。
> - **（vi）铁与氧化酶点火区**：游离 **$\text{Fe}^{2+}$** 与 **ALOXs/PEBP1、POR、$\text{O}_2$、ROS** 共同驱动 PUFA-PL 过氧化；上游受三条平行防线抑制——**FSP1/$\text{CoQ}_{10}$/NADPH、DHODH、GCH1/$\text{BH}_4$** 通路，**IL4i1–In3Py** 代谢轴，以及 **ACSL3–MUFA-PL** 膜稀释机制。
> - **（vii）铁稳态调控模块**：**Tf/TfR1** $\to$ **DMT1** 供给 $\text{Fe}^{2+}$；**Ferritin** 封存惰性 $\text{Fe}^{3+}$（受 **ATM** 负向调控）；**prom2** 经 **MVB 外泌体**排铁抑死。
> - **（viii）脂质从头合成上游**：**Acetyl-CoA** 经 **ACC** 催化流向游离 PUFA 合成，受能量感受器 **AMPK** 抑制。
> - **（ix）PUFA 酯化上膜与正反馈**：**ACSL4 + LPCAT3**（及 **ACSL1**）催化游离 PUFA 生成膜结合 **PUFA-PL**，受 **E-cadherin/Merlin/Hippo/YAP** 轴抑制；早期生成的 PUFA-PL-OOH 反向激活 **PKCβII** 磷酸化 ACSL4 生成 **pACSL4**，形成致死正反馈。

```mermaid
flowchart LR
    subgraph M1["1. 脂质代谢底物轴"]
        AC["Acetyl-CoA"] -->|"ACC (AMPK抑制)"| FPUFA["游离 PUFA (AA/AdA)"]
        FPUFA -->|"ACSL4 + LPCAT3"| PUFAPL["膜结合 PUFA-PL"]
        MUFA["单不饱和脂肪酸 (MUFA)"] -->|"ACSL3"| MUFAPL["MUFA-PL (稀释保护)"]
        MUFAPL -.->|"拮抗过氧化"| PUFAPL
    end

    subgraph M2["2. 铁稳态与过氧化引擎"]
        TF["Tf-Fe(III) / TfR1"] --> DMT["DMT1 -> 游离 Fe(II) 池"]
        FER["Ferritin Fe(III)"] <-->|"铁蛋白自噬 / PCBP1-GSH"| DMT
        DMT -->|"Fenton 反应"| OX["PUFA-PL-OOH 链式扩增"]
        ENZ["ALOX/PEBP1 & POR"] --> OX
        PUFAPL --> OX
        OX -->|"正反馈激活"| PKC["PKCβII -> pACSL4 (Thr328)"]
        PKC --> PUFAPL
    end

    subgraph M3["3. 解毒出口与铁死亡终点"]
        OX -->|"GPX4 + 2 GSH"| SAFE1["PUFA-PL-OH (无毒醇)"]
        OX -->|"iPLA2β 剪切"| SAFE2["游离 PUFA-OOH + lysoPL"]
        OX -->|"防线崩溃"| ER["内质网膜硬化 -> 质膜破裂"]
        ER --> DEATH["铁死亡 (Ferroptosis)"]
    end
```

---

## 三、四大亚细胞抗铁死亡防线与耐药调控中枢

铁死亡研究近五年最大的突破，在于彻底打破了“GPX4 唯一防线”的认知局限，确立了**四大空间区室化、机制互补的抗铁死亡防御系统**以及多条新兴代谢解毒分支。

### 3.1 防线一：System $x_c^-$–GSH–GPX4 经典主轴（胞质/全膜系统）

[[GPX4|GPX4]] 是唯一能够直接还原嵌入脂双层内部复杂磷脂氢过氧化物的硒依赖性谷胱甘肽过氧化物酶，其催化循环严格遵循以下化学计量：

$$\text{PUFA-PL-OOH} + 2\,\text{GSH} \xrightarrow{\text{GPX4 (Sec)}} \text{PUFA-PL-OH} + \text{GSSG} + \text{H}_2\text{O}$$

$$\text{GSSG} + \text{NADPH} + \text{H}^+ \xrightarrow{\text{谷胱甘肽还原酶 (GR)}} 2\,\text{GSH} + \text{NADP}^+$$

- **硒代半胱氨酸（Sec）的遗传背景依赖性**：将 GPX4 活性中心的硒代半胱氨酸替换为普通半胱氨酸（Sec $\to$ Cys）后，在 **C57BL/6J $\times$ 129S6SvEv** 混合背景小鼠中仅选择性损伤脑内特定中间神经元（Ingold et al., 2018）；而在纯系 **C57BL/6** 小鼠中却导致**胚胎致死**。这表明硒催化抗过氧化氧化失活的必需性存在显著的遗传与微环境背景依赖。
- **上游 GCLC 的非经典双功能**：谷氨酸-半胱氨酸连接酶催化亚基（**GCLC**）不仅合成 GSH，还能在半胱氨酸受限时将胞内过剩的谷氨酸转化为 $\gamma$-谷氨酰肽（$\gamma$-glutamyl peptides），从而直接削减谷氨酸本身的促铁死亡毒性（Kang et al., 2021）。
- **GPX4 蛋白稳态降解**：除酶活抑制外，**伴侣介导的自噬（Chaperone-mediated autophagy, CMA）**（Wu et al., 2019b）以及小分子 **FIN56** 均可通过诱导 GPX4 蛋白降解来瓦解这一防线。

### 3.2 防线二：FSP1–$\text{CoQ}_{10}$–NAD(P)H 轴（质膜特异性防线）

2019 年，Bersuker 等人与 Doll 等人同期独立证实，原名凋亡诱导因子线粒体相关蛋白 2（AIFM2）的蛋白实为独立的铁死亡抑制核心，遂更名为[[铁死亡抑制蛋白1|Ferroptosis Suppressor Protein 1 (FSP1)]]。
- **分子机制**：FSP1 经 N 端豆蔻酰化锚定于质膜及非线粒体膜，利用胞质还原力 **NADPH** 将氧化态泛醌（$\text{CoQ}_{10}$）持续再生为还原态泛醇（$\text{CoQ}_{10}\text{H}_2$）。$\text{CoQ}_{10}\text{H}_2$ 作为强效亲脂性自由基捕获抗氧化剂（RTA），直接猝灭质膜上的脂质过氧自由基（$\text{PL-OO}^\bullet$），阻断链式传播。
- **NADPH 代谢节点**：在 NCI60 肿瘤细胞系中，**基础 NADPH 丰度是预测铁死亡耐药的独立生物标志物**（Shimada et al., 2016a）；胞质 NADPH 磷酸酶 **MESH1** 可通过降解 NADPH 显著提升细胞对铁死亡的敏感性（Ding et al., 2020）。

### 3.3 防线三：DHODH–$\text{CoQH}_2$ 轴（线粒体内膜防线）

2021 年，Mao 等人发现定位于**线粒体内膜外表面**的[[二氢乳清酸脱氢酶|Dihydroorotate Dehydrogenase (DHODH)]]——经典嘧啶从头合成途径的限速酶——构成了线粒体区室专属的 GPX4 非依赖性防线。DHODH 在催化二氢乳清酸（DHO）氧化为乳清酸（OA）的同时，将电子直接传递给线粒体膜内的 $\text{CoQ}_{10}$ 生成还原态 $\text{CoQH}_2$，精准中和线粒体脂质过氧化（尤其在半胱氨酸饥饿或 GPX4 活性低下时）。高表达 DHODH 的肿瘤对 GPX4 抑制呈现显著耐受。

### 3.4 防线四：GCH1–$\text{BH}_4$–膜脂重塑轴与新兴 IL4i1–In3Py 轴

2020 年，Kraft 等人（CRISPR 激活筛选）与 Soula 等人（CRISPR 缺失筛选）双向锁定[[三磷酸鸟苷环化水解酶1|GTP Cyclohydrolase 1 (GCH1)]]及其产物[[四氢生物蝶呤|Tetrahydrobiopterin (BH4)]]为第四大抗铁死亡系统。其独特之处在于**“双管齐下”的协同防御**：
1. **直接自由基捕获**：$\text{BH}_4$ 本身可作为亲脂性抗氧化剂直接阻断膜脂质过氧化传播；
2. **膜磷脂环境重塑**：GCH1 表达促使膜内还原态 $\text{CoQ}_{10}$ 丰度升高，并选择性**耗竭高度致死的双-PUFA 尾链磷脂（bis-PUFA-PLs）**，从源头减少“易燃底物”。

此外，2021 年发现的氨基酸氧化酶 **IL4i1**（Interleukin-4-induced-1）将色氨酸代谢生成**吲哚-3-丙酮酸（Indole-3-pyruvate, In3Py）**，独立于上述四大防线，既直接清除自由基，又通过转录重编程下调促铁死亡基因表达（Zeitler et al., 2021）。

![stockwell2022_illust2_four_antiferroptotic_defenses](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_illust2_four_antiferroptotic_defenses.webp)

> [!tip] 原理插图导读：四大亚细胞抗铁死亡防线的空间分工
> 本图以细胞横截面呈现了抗铁死亡系统的空间互补逻辑：**防线 1（System $x_c^-$–GSH–GPX4）**横跨胞质与全膜系统，负责化学还原已生成的脂质氢过氧化物（PUFA-PL-OOH $\to$ PUFA-PL-OH）；**防线 2（FSP1–$\text{CoQ}_{10}$–NADPH）**驻守质膜内叶，阻断终末质膜穿孔前的自由基链式蔓延；**防线 3（DHODH–$\text{CoQH}_2$）**专职镇守线粒体内膜，将嘧啶合成电子流转化为线粒体抗过氧化盾牌；**防线 4（GCH1–$\text{BH}_4$）**则统筹胞质与膜脂重构，同步清除自由基、再生 $\text{CoQH}_2$ 并剔除双-PUFA-PL；底部辅以 **IL4i1–In3Py** 代谢清除与 **iPLA2β** 脂质剪切两条应急支线。

### 3.5 四大亚细胞抗铁死亡防线高密度对比表

| 维度 | 防线一：System $x_c^-$–GSH–GPX4 | 防线二：FSP1–$\text{CoQ}_{10}$–NADPH | 防线三：DHODH–$\text{CoQH}_2$ | 防线四：GCH1–$\text{BH}_4$ 膜重塑轴 |
| :--- | :--- | :--- | :--- | :--- |
| **核心酶/转运体** | SLC7A11/SLC3A2、GCLC、GPX4 (含 Sec) | FSP1 (原 AIFM2) | DHODH (嘧啶合成酶) | GCH1 (GTP 环化水解酶 1) |
| **主要亚细胞定位** | 质膜输入；胞质/内质网/线粒体全膜防御 | 质膜及非线粒体膜（豆蔻酰化锚定） | 线粒体内膜外表面 | 胞质及整体膜脂微环境 |
| **核心效应分子/还原力** | 胱氨酸 $\to$ 半胱氨酸 $\to$ GSH | $\text{CoQ}_{10}\text{H}_2$（依赖 NADPH 再生） | 线粒体 $\text{CoQH}_2$（偶联 DHO $\to$ OA） | $\text{BH}_4$ + 协同提升 $\text{CoQH}_2$ |
| **抗过氧化生化机制** | 酶促还原 $\text{PUFA-PL-OOH} \to \text{PUFA-PL-OH}$ | 亲脂性自由基捕获（阻断 $\text{PL-OO}^\bullet$ 传播） | 亲脂性自由基捕获（阻断线粒体脂质过氧化） | ① $\text{BH}_4$ 捕获自由基；② 重塑膜脂耗竭双-PUFA-PL |
| **是否依赖 GPX4** | 核心主轴（直接依赖） | 独立于 GPX4（平行互补） | 独立于 GPX4（线粒体区室互补） | 独立于 GPX4（代谢与膜重塑双轨） |
| **关键药理/基因弱点** | Erastin/IKE（阻断 $x_c^-$）；RSL3/FIN56（抑/降解 GPX4） | 耗竭 $\text{CoQ}_{10}$（FIN56/甲羟戊酸通路）；MESH1 降 NADPH | DHODH 抑制剂（原文未报告具体临床药名） | 低 GCH1 表达细胞敏感 |

### 3.6 整合代谢、ROS 与铁稳态的三大耐药中枢

肿瘤细胞常通过以下三大系统性枢纽获得多维度铁死亡耐药：

1. **NRF2 转录中枢（组织特异性机制）**：作为抗氧化应答总开关，NRF2 在不同癌种中调用不同下游效应器——在**胰腺癌**中激活微粒体谷胱甘肽 S-转移酶 1（**MGST1**）直接抑制 ALOX5（Kuang et al., 2021）；在**肝细胞癌**中则通过上调铁蛋白（Ferritin）封存游离铁实现耐药（Sun et al., 2016）；在**肺癌球体**中也是维持存活的必需因子（Takahashi et al., 2020）。
2. **转硫途径（Transsulfuration Pathway）**：将甲硫氨酸转化为半胱氨酸，绕过 System $x_c^-$ 阻断导致的半胱氨酸饥饿。siRNA 筛选发现敲低半胱氨酰-tRNA 合成酶（**CARS**）可通过激活转硫途径强力拮抗 Erastin 诱导的铁死亡（Hayano et al., 2016）。但需注意一个反直觉现象：外源补充转硫途径中间产物**同型半胱氨酸（Homocysteine）**反而增强而非抑制铁死亡（Wallis et al., 2021），提示其存在独立于供给半胱氨酸之外的促死机制。
3. **mTOR 信号通路**：通过双重机制赋能耐药——既促进 **GPX4 蛋白翻译合成**（Zhang et al., 2021），又激活 **SREBP** 驱动脂质生成（偏向合成保护性 MUFA 等）（Yi et al., 2020）。

```mermaid
flowchart TB
    subgraph RES["三大整合耐药中枢"]
        NRF2["NRF2 转录中枢"] -->|"胰腺癌: MGST1 抑制 ALOX5<br/>肝癌: 上调 Ferritin 封存铁"| D1["铁/酶促引擎熄火"]
        TS["转硫途径 (CARS 敲低激活)"] -->|"甲硫氨酸 -> 半胱氨酸"| GSH["维持胞内 GSH 库"]
        MTOR["PI3K / mTOR 通路"] -->|"促 GPX4 翻译"| GPX4["防线1: GPX4 轴"]
        MTOR -->|"激活 SREBP 脂质生成"| MUFA["MUFA-PL 膜稀释"]
    end

    subgraph DEF["四大平行抗铁死亡防线"]
        GSH --> GPX4
        FSP1["防线2: FSP1-CoQ10-NADPH (质膜)"] --> STOP["阻断脂质过氧化链式传播"]
        DHODH["防线3: DHODH-CoQH2 (线粒体)"] --> STOP
        GCH1["防线4: GCH1-BH4-膜重塑 (胞质/膜)"] --> STOP
        GPX4 --> STOP
        IL4["辅助轴: IL4i1-In3Py & iPLA2β"] --> STOP
    end
```

---

## 四、亚细胞器时空级联与全身器官病理图谱

### 4.1 以内质网为核心枢纽的亚细胞器协同网络

⭐ **空间定位核心发现**：借助受激拉曼散射（SRS）显微成像追踪炔基标记的 Ferrostatin 类似物（Gaschler et al., 2018），尽管抑制剂同时富集于溶酶体、线粒体与内质网，但**唯独其在内质网（ER）中的分布决定了抑制铁死亡的效力**。这确立了**内质网是铁死亡脂质过氧化的绝对核心枢纽**，各细胞器之间形成严谨的时空分工：

- **内质网（ER）——脂质过氧化主战场**：作为细胞内脂质与 PUFA-PL 合成重塑的中心，ER 体积本身即可决定细胞对铁死亡的敏感性。铁死亡进程中，氧化 PUFA-PL 在 ER 膜局部聚集，导致 **ER 膜黏度显著升高与膜硬化（Stiffening）**（Agmon et al., 2018; Hao et al., 2021; Chng et al., 2021）。内质网自噬（**ERphagy**）可通过清除受损膜片赋予耐药性。值得注意的是，**储存在脂滴（Lipid droplets）中的 PUFA 不参与驱动铁死亡**。
- **线粒体（Mitochondria）——半胱氨酸饥饿下的起始/放大器**：在线粒体缺失或抑制呼吸链（ETC）复合物后，**半胱氨酸饥饿/GSH 耗竭诱导的铁死亡被显著削弱**（Gao et al., 2019），但直接抑制 GPX4 时线粒体并非绝对必需。铁死亡时线粒体呈现标志性的**体积皱缩、膜密度增高**形态，且受线粒体 DHODH/$\text{CoQ}_{10}$ 守卫。
- **过氧化物酶体（Peroxisomes）——醚脂供应站**：CRISPR 筛选证实过氧化物酶体通过合成 **PUFA-醚脂（缩醛磷脂）** 驱动铁死亡，且其内源产生的 $\text{H}_2\text{O}_2$ 可能协同过氧化物酶体 $\text{Fe}^{2+}$ 启动过氧化（Zou et al., 2020a）。
- **溶酶体（Lysosomes）——潜在铁库与触发器**：常规 Erastin/RSL3 诱导下溶酶体并非主要作用位点；但溶酶体富含不稳定铁，将 $\text{FINO}_2$ 类过氧化物定向递送至溶酶体可起始铁死亡（其传播仍需经由 ER 完成）。此外，神经元中敲除溶酶体蛋白 **Prosaposin** 会导致脂褐素（Lipofuscin）堆积、溶酶体铁与 ROS 激增并触发神经元铁死亡（Tian et al., 2021）。
- **高尔基体（Golgi）——应激源与 TfR1 死亡开关**：布雷菲德菌素 A（Brefeldin A）诱发的高尔基体应激可在特定环境下触发铁死亡（Alborzinia et al., 2018）。更关键的是，铁死亡进程中 **TfR1 从高尔基体及内体循环区室（ERC）大规模转位至质膜**——这一变化既是不依赖 ROS 的高特异性标志物，又通过加速摄取载铁转铁蛋白构成正反馈“死亡开关”（Feng et al., 2020）。
- **质膜（Plasma Membrane）——终末破裂与非溶解性波状传播**：过氧化脂质最终由 ER 扩散至质膜引发穿孔破裂。质膜上的 **FSP1/$\text{CoQ}_{10}$** 与 **ESCRT-III 膜修复复合物**（Pedrera et al., 2021）共同构成最后一道防线延缓死亡。引人注目的是，铁死亡在细胞群体中的**波状邻近传播（Cell-to-cell propagation）并不依赖质膜破裂**（Riegman et al., 2020），而可能是通过完整质膜释放含氧化脂质的外排囊泡感染邻近细胞。

![stockwell2022_illust3_organelle_propagation_axis](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_illust3_organelle_propagation_axis.webp)

> [!tip] 原理插图导读：以内质网为枢纽的亚细胞器铁死亡级联网络
> 本图将六大细胞器整合为“上游多源触发 $\to$ 内质网核心扩增 $\to$ 质膜终末破裂与波状传播”的三级空间轴。左侧四大细胞器（线粒体 ETC 漏电子、溶酶体铁蛋白自噬与脂褐素、过氧化物酶体醚脂前体、高尔基体 TfR1 转位）分别向中央内质网输送 ROS、$\text{Fe}^{2+}$ 与 PUFA 醚脂底物；中央内质网发生 PUFA-PL-OOH 级联扩增与膜黏度剧增（也是 Ferrostatin-1 的核心拦截点）；右侧质膜则在 FSP1 与 ESCRT-III 防线失守后破裂，并可通过非溶解性囊泡向邻近细胞播散死亡波。

### 4.2 全身多器官病理损伤全景与 Oxytosis 辨析

![stockwell2022_fig3](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig3.webp)

> [!info] 原文献 Figure 3 逐 Panel 精讲：亚细胞器分工与全身疾病谱
> - **Panel A（六大细胞器功能汇总）**：直观对比了 ER（富含 PUFA-PL、ERphagy 耐药、Ferrostatin 作用位点、黏度升高）、高尔基体（TfR1 转位）、质膜（ESCRT-III 修复、FSP1 防御）、溶酶体（富铁起始）、过氧化物酶体（醚脂富集）及线粒体（半胱氨酸饥饿促 ROS、DHODH 防御）的定位与分工。
> - **Panel B（全身 10 大系统/器官铁死亡病理图谱）**：
>   - **脑与脊髓**：神经退行性疾病（HD、PD、AD、ALS）、$\text{FeCl}_3$ 铁过载脑外伤、脊髓运动神经元变性（ALS 中 GPX4 耗竭，过表达 GPX4 或临床前/临床药物 **$\text{Cu}^{\text{II}}(\text{atsm})$** 抑制铁死亡延缓 G93A SOD1 小鼠发病）、以及罕见新生儿遗传病 **SSMD（Sedaghatian 型脊柱干骺端发育不良）**——4 种 *GPX4* 截短突变致出生后夭折，而新发现的 **GPX4 R152H** 部分失活点突变虽保留存活能力并阻止两个赖氨酸泛素化降解，但仍致严重骨骼与神经发育异常（Liu et al., 2022）。
>   - **多器官功能障碍与血管/血液损伤**：在 ICU **176 例危重成人多器官功能障碍综合征（MODS）**队列中，血浆催化铁与 MDA 水平与序贯器官衰竭评分（SOFA）呈显著正相关；小鼠硫酸亚铁模型诱发的肾、肝、肌、心多器官损伤可被维生素 E、GPX4 及 Ferrostatin 类药物挽救（Van Coillie et al., 2022）。此外，**镰状细胞病**红细胞裂解释放的游离血红素诱发心肌铁死亡；**脓毒症**血管渗漏与**肾小管修复障碍/炎症化**均呈现典型铁死亡特征。
>   - **肝、肺与环境毒理**：遗传性血色病与高脂/高铁饮食致肝铁死亡（低铁饮食与 Fer-1 可逆转）；**5 $\mu\text{m}$ 微塑料**诱发小鼠肝铁死亡，**$\text{PM}_{2.5}$** 颗粒物诱发小鼠肺铁死亡。
>   - **视网膜变性**：年龄相关性黄斑变性（AMD）中视网膜色素上皮细胞死亡可被清除 $\text{Fe}^{2+}$ 的普鲁士蓝纳米粒抑制；全反式视黄醛清除障碍诱发光感受器细胞铁死亡。
>   - **感染与自身免疫的双刃剑**：
>     - **宿主抑病原体**：**丙型肝炎病毒（HCV）** 复制受宿主脂肪酸去饱和酶 **FADS2** 介导的铁死亡限制（敲低 FADS2 促进 HCV 复制）；**锥虫（Trypanosomes）** 缺乏 GPX4 同源物锥虫硫氧还蛋白过氧化物酶（Tryparedoxin）时死于铁死亡，提示潜在抗寄生虫靶点。
>     - **病原体劫持促感染**：**结核分枝杆菌（Mtb）** 诱导巨噬细胞铁死亡促进播散；**海分枝杆菌**感染受 HMOX1 与 Fer-1 抑制；**铜绿假单胞菌**分泌脂氧合酶 **pLoxA** 诱发宿主肺铁死亡加重囊性纤维化预后；**SARS-CoV-2** 感染叙利亚仓鼠出现肺铁死亡脂质谱及 TfR1 上调（因果角色尚待明确）。
>     - **自身免疫病**：**系统性红斑狼疮（SLE）** 患者血清经 **CaMKIV–CREM$\alpha$** 轴下调中性粒细胞 GPX4 诱发铁死亡释放自身抗原（中性粒细胞特异性 *Gpx4* 敲除小鼠重现 SLE 表型）；**哮喘**中 15-LOX 驱动气道上皮细胞铁死亡并释放免疫原性线粒体 DNA 加重气道炎症。
>   - **农业与生态热应激**：气候变暖引发的热应激可在植物（拟南芥 *Arabidopsis thaliana*）与光合蓝藻（*Synechocystis* sp. PCC 6803）中诱发铁死亡。

在神经退行性疾病与谷氨酸兴奋性毒性研究中，学界长期存在一个极易与铁死亡混淆的历史概念——氧化毒性死亡（Oxytosis），Stockwell 在综述中对其进行了明确的机制划界：

> [!warning] 概念边界辨析：Oxytosis（氧化毒性死亡）与 Ferroptosis（铁死亡）是否等同？
> 2001 年针对神经元谷氨酸毒性提出的 **Oxytosis** 同样涉及 System $x_c^-$ 抑制、GSH 耗竭与脂氧合酶激活，但 Stockwell 在文中审慎指出：Oxytosis 伴随**过度 $\text{Ca}^{2+}$ 内流、cGMP 门控通道开放、eIF2$\alpha$ 参与、线粒体肿胀与 DNA 片段化**，而这些表型在经典铁死亡中并不存在（经典铁死亡呈线粒体皱缩而非肿胀）。二者在不同细胞与组织中的精确重叠边界仍有待标准化头对头实验厘清。

---

## 五、铁死亡的生理功能与多维检测标志物体系

### 5.1 从“病理副产物”到“古老的生理工具”

铁死亡并非仅在病理状态下失控触发，进化早已将其收编为**肿瘤抑制、免疫稳态、衰老与发育**的天然调控工具：

![stockwell2022_fig4](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig4.webp)

> [!info] 原文献 Figure 4 逐 Panel 精讲：铁死亡的四大生理功能
> - **Panel A（抗病毒免疫稳态）**：生发中心滤泡辅助性 $\text{CD4}^+$ T 细胞（**$\text{T}_{\text{FH}}$**）的数量受 GPX4 介导的铁死亡精密调控。富硒饮食通过提升硒蛋白 GPX4 表达抑制 $\text{T}_{\text{FH}}$ 铁死亡，进而促进记忆 B 细胞生成与流感疫苗接种后的持久抗体应答（Yao et al., 2021；原文亦客观提示部分临床补硒研究获益有限，需进一步验证）。
> - **Panel B（肿瘤抑制与免疫代谢双向博弈）**：
>   - **抑癌基因网络**：**p53** 下调 SLC7A11 并激活位于 17p 染色体的 **ALOX12** 驱动肿瘤铁死亡；非洲裔人群特有的 **p53 S47 变异体**导致 GSH、CoA 与铁蓄积，虽削弱抑癌与促铁死亡能力，却赋予对疟原虫毒素血红素（Hemozoin）的抗性，解释了其在疟疾高发区的进化正向选择（Singh et al., 2020）。此外，皮肤鳞癌常见突变表观遗传因子 **MLL4** 缺失会导致 SLC7A11/GPX4/SCD1 上调及 ALOX12/12B/E3 丢失从而逃逸铁死亡；去泛素化酶 **BAP1**（抑制 SLC7A11）与 **NFS1** 同样通过铁死亡网络抑癌。
>   - **首个天然生理触发器与微环境博弈**：活化 $\text{CD8}^+$ T 细胞分泌 **IFN-γ**（同时下调肿瘤 SLC7A11 并上调 ACSL4）联合肿瘤微环境中的**花生四烯酸（AA）**，足以直接诱发肿瘤细胞铁死亡——Stockwell 强调 **IFN-γ + AA 可能是迄今发现的首个天然生理性铁死亡触发器**（Wang et al., 2019; Liao et al., 2022）。富 PUFA 饮食亦可显著延缓 HCT116 移植瘤生长。
>   - **肿瘤的代谢反制**：微环境中过量**胆固醇**诱导 $\text{CD8}^+$ T 细胞高表达清道夫受体 **CD36**，促使 T 细胞过度摄取 PUFA 并发生自身铁死亡，导致抗肿瘤免疫耗竭（Ma et al., 2021）。同时，转移性黑色素瘤选择**淋巴道转移**而非血道转移，正是因为淋巴液富含抗铁死亡的**油酸（MUFA）**，保护转移灶免于氧化死亡（Ubellacker et al., 2020）。
> - **Panel C（跨物种衰老）**：利用抗 4-HNE 蛋白加合物抗体（HNEJ-1）在大鼠（E9.5 至 2.5 岁）及加速衰老小鼠（SAMP8）多器官中检出铁死亡标志物随年龄递增；秀丽隐杆线虫（*C. elegans*）衰老同样伴随铁蓄积、GSH 耗竭与铁死亡敏感性剧增（Jenkins et al., 2020）。
> - **Panel D（跨界发育程序）**：大鼠胚胎期 E13.5 的**有核红细胞**在脱核成熟前呈现铁死亡标志物，抑制铁死亡会延缓红细胞脱核成熟；在植物病原真菌**稻瘟病菌（*Magnaporthe oryzae*）**中，发育性铁死亡更是其形成侵染结构感染水稻的必需步骤（Shen et al., 2020）。

### 5.2 铁死亡四维检测标志物与“三重锁定”判定准则

由于单一氧化应激、铁应激或线粒体应激均可引发部分标志物假阳性，Stockwell 在 Figure 5 中确立了严格的实验鉴定标准：

![stockwell2022_fig5](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig5.webp)

> [!info] 原文献 Figure 5 逐项精讲：四大类标志物与多应激鉴别矩阵
> - **四大标志物维度**：
>   1. **脂质过氧化标志物（必检项）**：TBARS 比色法、荧光探针（**C11-BODIPY**、**Liperfluo**）、**LC-MS/MS 氧化脂质组学**、以及抗脂质过氧化加合物抗体（抗 MDA 抗体 **1F83**，抗 4-HNE 抗体 **HNEJ-1** 与 **FerAb**）。
>   2. **线粒体超微形态（电镜 EM）**：呈现标志性的**皱缩、膜致密化**线粒体。
>   3. **基因表达谱（qPCR）**：**CHAC1 ↑、PTGS2 ↑、SLC7A11 ↑、ACSL4 ↑**，以及 **RGS4 ↓**（注意：部分基因表达变化可能不被铁死亡抑制剂完全逆转）。
>   4. **ROS 非依赖型标志物（TfR1 质膜转位）**：采用 **3F3-FMA** 等抗 TfR1 抗体免疫荧光检测其丰度上升与向质膜重定位，结合机器学习可精准区分铁死亡与细胞凋亡（Jin et al., 2022）。
> - **四条黄金检测法则**：① 必须联合检测**至少三种标志物**（或采用**脂质过氧化 + TfR1 质膜转位**的精准双联组合），且脂质过氧化为必检项；② 标志物必须在**细胞彻底裂解死亡之前**检出；③ 脂质过氧化与 TfR1 动员必须**可被铁死亡特异性抑制剂逆转**；④ 底部热图清晰显示：凋亡与坏死性凋亡在四项均呈阴性；氧化应激与线粒体应激可致脂质过氧化及线粒体改变，铁应激可致线粒体与 TfR1 动员，唯有四维交叉（尤其是**基因表达谱 + 脂质过氧化 + TfR1 动员**）才能零歧义锁定真正铁死亡。

---

## 六、临床转化：四类诱导剂 (FIN Class I–IV)、抑制剂与未来十年三大谜题

### 6.1 铁死亡诱导剂（FIN Class I–IV）完整药理矩阵

| 诱导剂分类 | 核心代表化合物 | 分子靶点与作用机制 | 生化特征与优势/局限 |
| :--- | :--- | :--- | :--- |
| **Class I** | **Erastin**、**IKE**（咪唑酮埃拉斯汀）、**Sulfasalazine**（柳氮磺吡啶）、高浓度 **Glutamate**、胞外胱氨酸耗竭 | 抑制质膜 **System $x_c^-$（SLC7A11）**，阻断胱氨酸摄取 $\to$ 耗竭半胱氨酸与 **GSH** $\to$ 间接失活 GPX4 并动员游离 $\text{Fe}^{2+}$ | IKE 药代动力学优良，已在弥漫大 B 细胞淋巴瘤（DLBCL）移植瘤验证体内抑瘤效力；可被**转硫途径**激活绕过耐药 |
| **Class II** | **RSL3**、**ML162**、**ML210** | 直接共价结合并抑制 **GPX4** 催化活性中心（无需耗竭 GSH） | 绕过 System $x_c^-$ 与转硫耐药；但全身靶向 GPX4 面临严重的**肾损伤与神经退行性毒性**风险 |
| **Class III** | **FIN56**（源自 CIL56 结构优化） | **双重机制**：① 诱导 **GPX4 蛋白降解**；② 作用于甲羟戊酸途径耗竭内源性 **$\text{CoQ}_{10}$** | 同步瓦解 GPX4 与 FSP1/$\text{CoQ}_{10}$ 两条主防线，选择性诱导铁死亡而不激活无序坏死 |
| **Class IV** | **$\text{FINO}_2$**（1,2-二氧杂环戊烷内过氧化物）、青蒿素类衍生物 | 不抑制 $x_c^-$、不耗竭 GSH、不直接抑/降解 GPX4；直接**氧化 $\text{Fe}^{2+} \to \text{Fe}^{3+}$** 经类 Fenton 反应产生烷氧自由基，并可能通过氧化非血红素铁激活 **ALOX** | 诱发的氧化脂质谱比 Erastin 更广泛；对铁螯合剂的抑制尤为敏感；提示内源性内过氧化物（如前列腺素）可能作为天然触发器 |

### 6.2 肿瘤精准治疗脆弱性与患者分层生物标志物

铁死亡诱导剂在肿瘤治疗中的核心价值并非“广谱化疗”，而是精准打击对传统凋亡疗法天然或获得性耐药的“硬骨头”亚群：
- **特定高敏癌种与联合策略**：除 DLBCL（对 IKE 敏感）与胰腺癌（*SLC7A11* 敲除显著抑瘤；天冬氨酸氨基转移酶 **GOT1** 敲低敏化铁死亡）外，铁死亡诱导剂可作为强效**放疗增敏剂**（电离辐射本身即诱导铁死亡）并与**免疫检查点抑制剂**协同增效（Lang et al., 2019; Lei et al., 2020; Ye et al., 2020）。
- **耐药态的“铁死亡脆弱性”**：经历**上皮-间质转化（EMT）**的侵袭性肿瘤（Viswanathan et al., 2017）、对凋亡型靶向药产生耐药的**残留耐药持留细胞（Persister cells）**（Hangauer et al., 2017），以及因 **BRAF 扩增**对 BRAF 抑制剂耐药的肿瘤（Song et al., 2022），均会向高 PUFA 膜脂状态重塑，从而暴露出极高的铁死亡敏感性。
- **八大预测性患者分层生物标志物**：① 低转硫代谢物水平；② 低胞内 NADPH；③ 高光化学脂质过氧化敏感性；④ PI3K/mTOR 通路失活；⑤ Hippo/YAP 通路突变；⑥ PUFA 延伸/去饱和酶 **ELOVL5** 与 **FADS1** 高表达；⑦ **MDM2/MDMX** 扩增；⑧ **透明细胞癌形态（Clear cell morphology）**。

### 6.3 铁死亡抑制剂、脱靶警示与膳食干预

针对缺血再灌注、神经退行性变、ICU 多器官衰竭及铁过载疾病，抑制铁死亡聚焦三大控制点——**阻断脂质过氧化传播**、**上调 GPX4**、**限制底物（ACSL4）与游离铁**：
- **亲脂性自由基捕获抗氧化剂（RTAs）**：**Ferrostatin-1**、**Liproxstatin-1** 及**维生素 E** 通过捕获脂质过氧自由基阻断链式传播（Zilka et al., 2017），在谷氨酸毒性、HD、脑室周围白质软化及肾/肝损伤模型中疗效确切；降脂老药**普罗布考（Probucol）**及其类似物亦具抗铁死亡活性。
- **多靶点与递送策略**：靶向脑卒中的**硒递送**通过转录程序上调 GPX4 保护神经元（Alim et al., 2019）；线粒体靶向氮氧自由基 **XJB-5-131** 可同步抑制凋亡与铁死亡，有效缓解创伤性脑损伤与 HD。
- **关键实验脱靶警示**：坏死性凋亡（RIPK1）抑制剂 **Necrostatin-1（Nec-1）** 在高浓度下存在显著的**脱靶抑制铁死亡效应**，在细胞死亡分型实验中必须审慎控制浓度或选用更高选择性对照！
- **膳食变量的深远影响**：膳食中的 **PUFA、维生素 E、硒与铁**直接重塑动物与人类的铁死亡阈值——这既是动物实验必须严格控制的混杂变量，也为未来开发“精准抗癌促铁死亡膳食”或“神经保护抑铁死亡膳食”打开了大门。

![stockwell2022_illust4_fin_classes_and_tumor_immunity](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_illust4_fin_classes_and_tumor_immunity.webp)

> [!tip] 原理插图导读：肿瘤免疫铁死亡博弈与药理靶点全景
> 左图（Panel A）揭示肿瘤微环境中围绕铁死亡展开的代谢拉锯战：$\text{CD8}^+$ T 细胞释放 IFN-γ 与 AA 联手抑癌因子（p53/BAP1/MLL4）诱发肿瘤铁死亡，而微环境高胆固醇经 CD36 反向诱导 T 细胞铁死亡、淋巴液高油酸则庇护转移性黑色素瘤；右图（Panel B）系统归档了四类诱导剂（Class I–IV）与三大抑制策略（自由基捕获、铁螯合、补硒）的精准分子靶点。

```mermaid
flowchart TD
    START["临床/转化场景判定"] --> Q1{"治疗目标是消除病变细胞还是保护正常器官？"}
    Q1 -->|"消除肿瘤/耐药持留细胞"| BIO["生物标志物分层<br/>(EMT / 透明细胞 / 低NADPH / Hippo突变 / ELOVL5高)"]
    BIO --> FIN{"选择诱导策略"}
    FIN -->|"转硫途径低"| C1["Class I: IKE / Erastin<br/>(抑 System xc-)"]
    FIN -->|"局部递送/需绕过转硫"| C2["Class II/III: RSL3 / FIN56<br/>(抑/降解 GPX4 + 耗 CoQ10)"]
    FIN -->|"富铁肿瘤/广谱氧化"| C4["Class IV: FINO2 / 联合放疗+免疫(IFN-γ)"]

    Q1 -->|"保护器官损伤/神经退行/MODS"| INH{"选择抑制控制点"}
    INH -->|"阻断链式过氧化"| RTA["Ferrostatin-1 / Liproxstatin-1 / Vit E"]
    INH -->|"降低游离铁池"| CHEL["铁螯合剂 (DFO) / 普鲁士蓝纳米粒 / 低铁饮食"]
    INH -->|"增强内源修复"| SE["精准补硒上调 GPX4 / XJB-5-131"]
```

### 6.4 六大核心认知框架与未来十年三大未解之谜

在综述收官处，Stockwell 用 Figure 6 提炼出理解铁死亡不可逾越的**六大核心公理**，并抛出了决定下一个十年的**三大终极问题**：

![stockwell2022_fig6](../attachments/Zotero/stockwell2022Ferroptosis/stockwell2022_fig6.webp)

> [!info] 原文献 Figure 6 逐 Panel 精讲：铁死亡六大核心概念辨析
> - **Panel A（脂质种类决定生杀）**：饱和脂肪酸（SFA）通常对铁死亡**无显著影响**；单不饱和脂肪酸（MUFA）**抑制**铁死亡；多不饱和脂肪酸（PUFA）嵌入磷脂后**驱动**铁死亡。
> - **Panel B（ROS 并非铁死亡同义词）**：水溶性 ROS 堆积可引发广泛氧化应激，但若未触发特定膜磷脂过氧化，则**不会**发生铁死亡。
> - **Panel C（铁毒性不等于铁死亡，且价态决定功能）**：铁具有独立于脂质过氧化的毒性；促 Fenton 传播依赖 **$\text{Fe}^{2+}$**，而脂氧合酶激活反需 **$\text{Fe}^{3+}$**。
> - **Panel D（炎症与免疫原性程度尚无定论）**：铁死亡虽释放部分炎性因子，但其整体免疫原性与焦亡、坏死性凋亡相比的量化定位仍不明确。
> - **Panel E（与“坏死”的分类学关系待厘清）**：铁死亡虽在分子上清晰区别于凋亡、焦亡、坏死性凋亡及无序坏死，但“坏死”究竟是涵盖铁死亡的上位伞状概念还是独立进程，仍有待学界重新界定。
> - **Panel F（代谢-铁稳态-ROS 防御三元闭环总图）**：红色（代谢底物合成与重塑）、绿色（铁输入/储存/外排与 Fenton 催化）与蓝色（System $x_c^-$–GSH–GPX4、$\text{CoQ}_{10}$/NADPH/$\text{BH}_4$）三大模块交织闭环，共同决定最终是走向膜损伤/亲电产物致死，还是被 GPX4 与 iPLA2β 化解。

**未来十年三大未解之谜**：
1. **终末执行机制之谜（Execution Mechanism）**：膜结合 PUFA-PL-OOH 在内质网等细胞器累积后，究竟通过何种确切的生物物理机制（如膜曲率突变、脂质孔道形成还是特定亲电醛修饰靶蛋白）最终跨膜传播并导致不可逆细胞死亡？至今仍是黑箱。
2. **内源性触发器全谱之谜（Endogenous Triggers）**：除谷氨酸、铁过载、SLC7A11 抑制、GPX4 耗竭及 IFN-γ + AA 外，生理与病理状态下还有哪些天然内源触发信号（如内源性前列腺素内过氧化物）启动铁死亡？
3. **组织选择性与治疗窗之谜（Selective Control）**：全身抑制 GPX4 必然带来肾脏与神经系统毒性，如何借助靶向药物递送、药代动力学优化及癌种特异防线差异（如靶向耐药持留肿瘤细胞），在疗效与安全性之间开辟临床可用治疗窗，是决定铁死亡能否真正走向床旁的关键。

---

## 七、高阶自测题与深度解析

### 1. 为什么外源性补充游离多不饱和脂肪酸（如花生四烯酸 AA）本身不足以直接杀死 *ACSL4* 敲除细胞？*iPLA2β* 的发现如何从相反方向印证了同一生化原则？

> [!success]- 点击展开深度解析
> **核心逻辑在于“膜双分子层原位过氧化”的拓扑约束**：
> 1. 游离 PUFA 即使发生氧化，也不会破坏细胞膜脂双层的物理结构完整性，也不具备内在细胞毒性；必须经 **ACSL4** 激活为 PUFA-CoA 并经 **LPCAT3** 酯化掺入膜磷脂（尤其是 PE-AA 20:4 和 PE-AdA 22:4）后，其过氧化才能诱发内质网膜黏度升高、膜硬化与质膜穿孔破裂。因此 *ACSL4* 敲除阻断了底物“上膜”，使细胞对铁死亡高度耐受。
> 2. **iPLA2β（PLA2G6）** 则从下游反向验证了这一原则：它并不还原过氧基团，而是直接将**已经过氧化的 PUFA-OOH 尾链**从膜磷脂上水解剪切释放为游离 PUFA-OOH 与溶血磷脂，结果同样彻底阻断了铁死亡。这双侧夹击证明：**氧化的 PUFA 尾链必须停留在膜磷脂骨架上，才能作为致死执行单元**。

### 2. 耗竭细胞内谷胱甘肽（GSH）为何比单纯的“GPX4 辅因子缺失”具有更强的促铁死亡放大效应？请结合铁稳态与谷氨酸代谢给出至少两条机制。

> [!success]- 点击展开深度解析
> 1. **直接失活 GPX4**：GPX4 还原 1 分子 $\text{PUFA-PL-OOH}$ 需要消耗 2 分子 GSH，GSH 耗竭直接导致膜脂质氢过氧化物清除停摆。
> 2. **动员不稳定亚铁池（LIP）助燃 Fenton 反应**：胞内游离 $\text{Fe}^{2+}$ 部分以低分子量 **GSH–$\text{Fe}^{2+}$ 复合物**形式存在，且铁蛋白（Ferritin）安全储存铁依赖分子伴侣 **PCBP1** 递送 GSH–$\text{Fe}^{2+}$ 复合物（Patel et al., 2021）。因此 GSH 耗竭不仅关闭“消防水枪（GPX4）”，还同步打开“油罐阀门”，释放大量催化性 $\text{Fe}^{2+}$ 加速链式传播。
> 3. **上游 GCLC 与谷氨酸蓄积联动**：当半胱氨酸匮乏导致 GCLC 无法合成 GSH 时，若 GCLC 活性同时受阻，将无法把多余谷氨酸转化为 $\gamma$-谷氨酰肽缓冲，进一步放大谷氨酸的促铁死亡效应。

### 3. 在肿瘤细胞系中发现某候选化合物诱发细胞死亡，且 C11-BODIPY 荧光增强、电镜见线粒体皱缩、*PTGS2* mRNA 上调。仅凭这三项证据能否确证该死亡为铁死亡？还需补充哪些关键验证？

> [!success]- 点击展开深度解析
> **尚不足以 100% 确证**。依据 Stockwell Figure 5 的多应激鉴别矩阵与四条法则：
> 1. **单纯氧化应激或线粒体应激**同样可以引起脂质过氧化（C11-BODIPY 阳性）及线粒体形态改变，而部分基因（如 *PTGS2*）的表达上调并不总是能被铁死亡抑制剂逆转。
> 2. **必须补充的决定性验证**：
>    - **药理拯救实验（黄金标准）**：证实该细胞死亡及脂质过氧化可被**铁螯合剂**（如 DFO）与**亲脂性自由基捕获剂**（如 Ferrostatin-1 或 Liproxstatin-1）显著逆转，同时排除高浓度 Nec-1 的脱靶干扰；
>    - **ROS 非依赖型标志物**：检测 **TfR1 丰度上调及向质膜转位**（如 3F3-FMA 抗体染色），且证实该动员发生在死亡之前并可被铁死亡抑制剂抑制；
>    - **排除其他死亡途径**：确认 Caspase 裂解（凋亡）与 RIPK1/RIPK3/MLKL 磷酸化（坏死性凋亡）呈阴性。

### 4. 同样是通过还原 $\text{CoQ}_{10}$ 生成 $\text{CoQH}_2$ 发挥自由基捕获作用，FSP1 与 DHODH 在亚细胞空间、还原力来源及药物诱导场景上存在哪些本质分工？

> [!success]- 点击展开深度解析
> 1. **亚细胞空间分工**：**FSP1** 经 N 端豆蔻酰化锚定于**质膜及非线粒体膜**，专司阻断终末质膜脂质过氧化破裂；**DHODH** 定位于**线粒体内膜外表面**，专司清除线粒体膜脂质过氧化。
> 2. **还原力来源**：FSP1 直接消耗胞质 **NADPH** 再生 $\text{CoQ}_{10}\text{H}_2$；DHODH 则将线粒体嘧啶从头合成反应（**二氢乳清酸 DHO $\to$ 乳清酸 OA**）释放的电子直接偶联传递给线粒体 $\text{CoQ}_{10}$。
> 3. **诱导场景互补性**：在**半胱氨酸饥饿/System $x_c^-$ 抑制**导致线粒体 ETC 电子泄漏放大 ROS 的场景下，DHODH 的线粒体保护作用尤为关键；而当 GPX4 失活且脂质过氧化物从内质网向质膜蔓延时，FSP1 成为守卫质膜完整性的关键平行防线。

### 5. 为什么转移性黑色素瘤倾向于经淋巴道而非血道实现远处定植？而肿瘤微环境中过量胆固醇又如何通过铁死亡削弱抗肿瘤免疫？这两大现象对联合免疫治疗有何启示？

> [!success]- 点击展开深度解析
> 1. **淋巴道转移的脂质庇护**：血液循环中较高的氧化应激与铁暴露易诱发循环肿瘤细胞铁死亡；而**淋巴液富含单不饱和脂肪酸——油酸（Oleic acid）**，可经 ACSL3 掺入黑色素瘤细胞膜磷脂（MUFA-PL），显著降低膜脂质过氧化敏感性，护送肿瘤细胞存活并转移（Ubellacker et al., 2020）。
> 2. **微环境胆固醇对 T 细胞的“精准反杀”**：虽然活化 $\text{CD8}^+$ T 细胞可通过分泌 **IFN-γ + 花生四烯酸（AA）** 诱导肿瘤铁死亡，但肿瘤微环境中蓄积的过量**胆固醇**会诱导 $\text{CD8}^+$ T 细胞上调清道夫受体 **CD36**，促使 T 细胞大量摄取胞外 PUFA 并发生自身铁死亡，导致抗肿瘤免疫崩溃（Ma et al., 2021）。
> 3. **临床联合治疗启示**：在临床联合“铁死亡诱导剂 + 免疫检查点抑制剂（如 PD-1/PD-L1 抗体）”时，必须警惕**双向杀伤风险**——若全身性促铁死亡策略同时杀死肿瘤浸润 $\text{CD8}^+$ T 细胞或 $\text{T}_{\text{FH}}$ 细胞，反而会削弱免疫疗效。理想策略应结合降胆固醇/阻断 T 细胞 CD36、靶向肿瘤特异性递送系统或利用肿瘤独有的代谢脆弱性（如高 ELOVL5/FADS1、EMT 状态）来拉开肿瘤细胞与免疫细胞之间的铁死亡阈值差。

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
