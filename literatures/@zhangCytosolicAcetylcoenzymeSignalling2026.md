---
title: Cytosolic acetyl-coenzyme A is a signalling metabolite to control mitophagy
tags:
- Literature/TumorMetabolism
- tumor-metabolism/acetyl-coa
- cell-biology/mitophagy
- signaling/metabolite-sensing
- cancer-therapy/kras-resistance
- literature/nature-2026
authors:
- Yifan Zhang
- Xiao Shen
- Yuan Shen
- Chao Wang
- Chengping Yu
- Jiangxue Han
- Siyi Cao
- Lin Qian
- Miaolian Ma
- Shijing Huang
- Wenyu Wen
- Miao Yin
- Qun-Ying Lei
journal: Nature
year: 2026
doi: 10.1038/s41586-025-09745-x
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: zhangCytosolicAcetylcoenzymeSignalling2026
zotero-key: 8G24LSNY
zotero_uri: zotero://select/library/items/8G24LSNY
published: '2026'
---

# Cytosolic acetyl-coenzyme A is a signalling metabolite to control mitophagy

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/8G24LSNY)
> - **PDF 附件**：[Zhang et al. - 2026 - Cytosolic acetyl-coenzyme A is a signalling metabolite to control mitophagy.pdf](zotero://open-pdf/library/items/LQ75ZMK9)
> - **Citekey**：`@zhangCytosolicAcetylcoenzymeSignalling2026`

---

> [!abstract] 一句话核心定位（TL;DR）
> 复旦大学雷群英团队在 *Nature*（2026）发表里程碑研究，首次揭示==胞质[[乙酰辅酶A|Acetyl-CoA]]（AcCoA）本身就是一种直接的信号代谢物==，可在**不依赖蛋白质乙酰化、不依赖 [[AMPK|AMP-activated protein kinase]]/[[mTORC1|mechanistic target of rapamycin complex 1]]、亦不依赖 [[PINK1-Parkin通路|PINK1–Parkin pathway]]** 的前提下，直接结合位于线粒体外膜（面向胞质）的受体 [[NLRX1|NOD-like receptor family member X1]] 的 [[LRR结构域|Leucine-rich repeat (LRR) domain]] 保守口袋（$K_d \approx 6.6\ \mu\text{M}$），充当“分子胶水”锁死其自抑制构象；当轻度饥饿、[[非经典三羧酸循环|Non-canonical TCA cycle]]（SLC25A1–ACLY）受抑、线粒体蛋白导入应激（MPIS）或 **KRAS 抑制剂**（MRTX1133 / RMC-6236）导致胞质 AcCoA 下降时，NLRX1 解除自抑制并发生寡聚化、招募 [[LC3|Microtubule-associated protein 1A/1B-light chain 3]] 触发选择性[[线粒体自噬|Mitophagy]]——该代谢-自噬轴既是生理禁食下维持线粒体稳态的统一开关，也是 KRAS 突变型肿瘤清除 [[活性氧|Reactive oxygen species (ROS)]]、介导靶向药获得性耐药的关键元凶 ⭐。

---

## 一、文献元数据与科学背景定位

### 1.1 论文基本信息

- **题目**：*Cytosolic acetyl-coenzyme A is a signalling metabolite to control mitophagy*
- **发表信息**：*Nature*, Vol. 649, pp. 1022–1031（2026 年 1 月 22 日正式见刊；2025 年 11 月 12 日在线发表；收稿 2024-09-17，接收 2025-10-13）
- **DOI**：`10.1038/s41586-025-09745-x`
- **通讯作者**：雷群英（Qun-Ying Lei，复旦大学附属肿瘤医院、复旦大学基础医学院、生物医学研究院、新基石科学实验室）
- **共同第一作者**：Yifan Zhang、Xiao Shen、Yuan Shen、Chao Wang
- **核心研究对象**：胞质乙酰辅酶 A 代谢池、线粒体自噬受体 NLRX1、非经典 TCA 循环关键转运体与代谢酶（SLC25A1、ACLY、ACSS2）、KRAS 突变型[[胰腺导管腺癌|Pancreatic ductal adenocarcinoma (PDAC)]]与肺癌耐药机制。

### 1.2 领域痛点与核心科学问题

细胞主要通过两条经典途径选择性清除线粒体：其一是响应线粒体膜电位崩溃的 **PINK1–Parkin 泛素化通路**，其二是依赖线粒体外膜驻留蛋白直接结合 LC3 的**线粒体自噬受体通路**。然而，在生理营养波动（如短期禁食）与肿瘤靶向治疗背景下，领域内长期悬而未决三大核心谜题：

1. **生理禁食如何选择性诱导线粒体自噬？** 既往研究表明，小鼠禁食 24 小时即可在骨骼肌中观察到线粒体自噬结构，且在 *Pink1* 敲除小鼠中基础与代谢需求相关线粒体自噬依然完整。禁食虽可转录上调部分受体，但究竟是否存在某一特异受体将营养缺乏直接偶联至选择性线粒体清除，始终未知。
2. **乙酰辅酶 A 能否以“非乙酰化底物”的信号模式发挥调控作用？** 在经典认知中，胞质 AcCoA 水平下降主要通过减少 [[EP300|E1A binding protein p300]] 介导的蛋白质乙酰化修饰来激活一般性巨自噬（Macroautophagy）。AcCoA 位于碳代谢枢纽，穿梭于经典与非经典 TCA 循环（线粒体柠檬酸经 [[SLC25A1|Solute carrier family 25 member 1]] 导出至胞质，由 [[ACLY|ATP-citrate lyase]] 裂解产生草酰乙酸与胞质 AcCoA）。**AcCoA 是否能够作为直接的变构配体（Allosteric ligand），独立于蛋白乙酰化与 AMPK/mTOR 信号来精准控制线粒体自噬？**
3. **肿瘤代谢重塑是否驱动 KRAS 抑制剂获得性耐药？** *KRAS* 突变驱动约 30% 的人类癌症及超过 90% 的 PDAC。尽管 KRAS(G12D) 非共价抑制剂 **MRTX1133** 和泛 RAS 抑制剂 **RMC-6236** 展现出广阔的临床前景，但获得性耐药迅速限制其持久疗效。靶向抑制 KRAS 后引发的代谢重编程是否会借道线粒体自噬协助肿瘤逃逸杀伤，亟待阐明。

---

## 二、胞质乙酰辅酶 A 代谢池与非经典线粒体自噬的因果确立

### 2.1 生化化学计量与跨区室代谢架构

乙酰辅酶 A 无法自由穿透生物膜，因此**线粒体基质 AcCoA 池**与**胞质 AcCoA 池**在空间和浓度调控上高度区隔。胞质 AcCoA 的两条主要来源——非经典 TCA 循环出口（SLC25A1–ACLY 轴）与外源/内源乙酸挽救途径（[[ACSS2|Acyl-CoA synthetase short-chain family member 2]] 轴）——遵循如下生化化学计量：

$$\text{Citrate}_{\text{mito}} + \text{Malate}_{\text{cyto}} \xrightarrow{\text{SLC25A1}} \text{Citrate}_{\text{cyto}} + \text{Malate}_{\text{mito}}$$

$$\text{Citrate}_{\text{cyto}} + \text{ATP} + \text{CoASH} \xrightarrow{\text{ACLY}} \text{Acetyl-CoA}_{\text{cyto}} + \text{OAA}_{\text{cyto}} + \text{ADP} + \text{P}_i$$

$$\text{Acetate} + \text{ATP} + \text{CoASH} \xrightarrow{\text{ACSS2}} \text{Acetyl-CoA}_{\text{cyto}} + \text{AMP} + \text{PP}_i$$

线粒体基质内，丙酮酸经[[丙酮酸脱氢酶复合体|Pyruvate dehydrogenase (PDH) complex]]（核心亚基 PDH-E1 由 *PDHA1* 和 *PDHB* 编码）催化生成基质 AcCoA：

$$\text{Pyruvate} + \text{NAD}^+ + \text{CoASH} \xrightarrow{\text{PDH complex}} \text{Acetyl-CoA}_{\text{mito}} + \text{NADH} + \text{H}^+ + \text{CO}_2$$

![zhang2026_illust1_cytosolic_accoa_metabolism_mitophagy](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_illust1_cytosolic_accoa_metabolism_mitophagy.webp)

> [!tip] 原理插图导读
> **图 1（机制全景）**系统整合了原文 Fig. 1 及 Extended Data Fig. 1–5 的因果链条：左侧展示非经典 TCA 循环（SLC25A1–ACLY）与乙酸-ACSS2 旁路如何共同决定胞质 AcCoA 池，而下游脂肪酸合成限速酶 ACC1/FASN 敲低并不影响线粒体自噬，从而将信号源精确锁定在“胞质 AcCoA 本身”；右侧提炼了该通路颠覆教科书认知的三大“非依赖”特征（独立于 AMPK、mTORC1、PINK1–Parkin 与蛋白乙酰化）以及“无功能损伤即可触发”的独特表型，并呈现全基因组 CRISPR 筛选锁定 NLRX1 的核心路径。

### 2.2 体外轻度饥饿（SM）与体内禁食：胞质 AcCoA 特异下降触发自噬

研究团队首先检测了隔夜禁食（16 h）C57BL/6 小鼠的血清代谢物变化：血糖由约 **11–13 mM** 显著下降至 **5–7 mM**，血清谷氨酰胺下降约 **30%**（Extended Data Fig. 1a–c）。据此，作者精准配制了模拟生理禁食的**轻度饥饿培养基（Starvation medium, SM）**：含 **5 mM 葡萄糖、2 mM 谷氨酰胺、1 mM 丙酮酸钠**及 10% 透析血清。

- **多维表型验证**：在 SM 培养 16 h 后，HeLa、A549、MCF7 细胞均出现显著线粒体自噬：线粒体蛋白（TIM23、MT-CO2、HSP60）降解、线粒体组分 LC3 招募增加、酸性 [[mt-Keima|Mitochondria-targeted Keima]] 荧光报告信号上升、$\text{mtDNA}/\text{nDNA}$ 比值下降；上述表型可被溶酶体酸化抑制剂 **BafA1（200 nM）** 阻断，也可在换回正常培养基（NM）后完全逆转（Extended Data Fig. 1d–i）。
- **排除线粒体生物合成抑制**：线粒体生物合成主调控基因（*PPARGC1A*、*NRF1*、*NRF2*）及核编码线粒体管家基因（*TFAM*、*TIM23*、*HSP60*）在 SM 处理后整体未见下降（仅 A549 中 *NRF1* 轻度下降）；而敲低核心自噬基因 *FIP200* 或 *ATG7* 可彻底阻断 SM、HC 或 BTC 诱导的线粒体减少（Extended Data Fig. 1j–k, 3a–f）。
- **细胞系异质性揭开代谢线索**：值得注意的是，**U-2 OS 细胞对 SM 诱导的线粒体自噬毫无响应**。代谢组学（GC–MS / LC–MS）与蛋白印迹对比显示：SM 响应型细胞（HeLa、A549、MCF7）高表达胞质 AcCoA 代谢网络关键蛋白（ACLY、SLC25A1、IDH1、ACC1、FASN），在 SM 培养后**仅胞质 AcCoA 显著下降，线粒体基质 AcCoA 保持不变**；而 U-2 OS 上述酶表达极低，SM 下胞质 AcCoA 未降低（Extended Data Fig. 1n–p）。
- **体内组织特异性验证**：野生型 C57BL/6 小鼠禁食 24 h 后，**腓肠肌与脑组织**的胞质 AcCoA 显著下降（基质 AcCoA 不变）并伴随显著线粒体自噬（TIM23/CYTB 下降、线粒体 LC3 招募增加、mtDNA/nDNA 降低及 AAV-mt-Keima 酸性信号升高），而**肝脏**由于代谢缓冲特征，禁食 24 h 后胞质 AcCoA 不降且未出现线粒体自噬（Extended Data Fig. 4a–e）。复食 24 h 或腹腔注射**乙酸钠（1 g/kg，处死前 10 h 和 1 h 给药）**可恢复胞质 AcCoA 并完全阻断禁食诱导的腓肠肌线粒体自噬；反之，直接腹腔注射 ACLY 抑制剂 **HC（100 mg/kg，4 h）** 可降低肝脏胞质 AcCoA 并强力诱发肝脏线粒体自噬（Extended Data Fig. 4f–u）。

### 2.3 代谢干预全景与“零损伤、三独立”范式突破

| 干预方式 | 靶点 / 机制 | 实验剂量与时长 | 胞质 AcCoA | 基质 AcCoA | 线粒体自噬表型 | 乙酸挽救效果 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **轻度饥饿（SM）** | 5 mM Glc + 2 mM Gln | 体外 16 h | 显著 ↓ | 不变 | HeLa/A549/MCF7 强诱导；U-2 OS 无响应 | 10 mM 乙酸完全阻断 |
| **HC（羟基柠檬酸钾）** | ACLY 抑制剂 | 体外 20 mM (16 h)；体内 100 mg/kg i.p. (4 h) | 显著 ↓ | 不变 | 体外 mt-Keima 42.91% vs Mock 7.92%；体内诱发肝自噬 | 乙酸可拮抗 |
| **SB204990（SB）** | ACLY 特异抑制剂 | 体外 100 μM (16 h) | 显著 ↓ | 不变 | 体外 mt-Keima 23.72% vs Mock 7.92% | 原文未单独测乙酸 |
| **BTC（1,2,3-苯三甲酸）** | SLC25A1 抑制剂 | 体外 5 mM (16 h) | 显著 ↓ | 不变 | 体外 mt-Keima 35.21% vs Mock 7.92% | 原文未单独测乙酸 |
| **siACLY / siSLC25A1 / siACSS2** | 基因敲低阻断胞质 AcCoA 合成 | 正常培养基（NM）48 h | 预期 ↓ | 不变 | 均在 NM 中显著诱发线粒体自噬（BafA1 敏感） | 10 mM 乙酸阻断 siACLY 自噬 |
| **siACC1 / siFASN** | 下游脂肪酸合成酶敲低 | 正常培养基（NM）48 h | 不降/↑ | 不变 | **无影响**（排除脂肪酸缺乏导致自噬） | 不适用 |
| **24 h 小鼠禁食** | 生理营养限制 | 禁食 24 h（自由饮水） | 腓肠肌/脑 ↓；肝不变 | 不变 | 腓肠肌/脑强诱导；肝脏无诱导；复食 24 h 逆转 | 1 g/kg i.p. 乙酸完全阻断 |

**颠覆性发现——无需线粒体损伤、独立于经典感知器**：
- **AMPK 与 mTORC1 双独立**：与阳性对照寡霉素（Oligomycin, 5 μM, 5 min，强激活 p-AMPK 与 p-ULK1-S555）及 Torin-1（100 nM, 16 h，强抑制 p-S6K-T389 与 p-ULK1-S757）相比，SM 培养**完全不改变 AMPK 或 mTORC1 活性**（Extended Data Fig. 1l–m）。这与此前报道“5 mM 葡萄糖不足以触发溶酶体醛缩酶-AMPK 轴”高度一致。
- **线粒体功能“零损伤”与 PINK1–Parkin 无关**：SM、HC、SB、BTC 处理 16 h 后，线粒体膜电位（TMRM）、线粒体 ROS（MitoSOX）、胞内 ATP 产生、线粒体蛋白导入（Tet-On-MTS-EGFP）、线粒体通透性转换（细胞质 Cytochrome c 释放）、常规耗氧率（Seahorse OCR）以及细胞死亡（LDH 释放）**均未见异常**；且与解偶联剂 CCCP（10 μM）截然不同，上述处理既不引起 PINK1 蛋白稳定，也不诱导 GFP-Parkin 泛素化活性或向线粒体（TOM20）的招募（Extended Data Fig. 5a–j）。

---

## 三、全基因组 CRISPR 筛选锁定核心受体 NLRX1 与亚细胞拓扑解析

### 3.1 全基因组 CRISPR–Cas9 筛选锁定 NLRX1

为无偏倚地寻找介导胞质 AcCoA 下降诱导线粒体自噬的特异受体，团队在 **HeLa-Tet-On-mt-Keima** 细胞中开展了全基因组 CRISPR 敲除筛选（**GeCKO v2.0 人类文库**：19,050 个基因，6 条 sgRNA/基因，共 123,411 条 sgRNA；MOI ≈ 0.3，维持 >500 细胞/sgRNA）。经强力霉素（1 μg/mL）诱导 mt-Keima 表达并用 **20 mM HC 处理 16 h** 后，流式分选线粒体自噬最强的 **Top 25%–30%** 与最弱的 **Bottom 25%–30%** 细胞群进行二代测序与 MAGeCK 分析（Fig. 1d）：

- **筛选质量控制**：经典自噬核心基因 *ULK1*、*ATG4A*、*WIPI2*、*LAMP1* 均在自噬增强群中显著缺失（Extended Data Fig. 5k）。将候选基因映射至 **MitoCarta 3.0** 线粒体蛋白数据库后，Top 100 基因的 GO 富集分析排名第一的通路为**羧酸代谢过程（Carboxylic acid metabolic process）**（Extended Data Fig. 5l）。
- **NLRX1 脱颖而出**：在全部已知线粒体自噬受体中，**NLRX1 排名第 1**，在全部线粒体蛋白中排名第 10（按负 $\log_2$ 倍数变化与 $P < 0.05$ 排序，Fig. 1e）。
- **体内外遗传学充分必要验证**：
  - 体外：CRISPR 敲除 *NLRX1*（sgNLRX1）几乎完全废除了 SM、HC、BTC、SB 以及 siACLY/siSLC25A1/siACSS2 诱导的线粒体蛋白降解、LC3 招募、mtDNA 下降与酸性 mt-Keima 信号（Fig. 1f–g, Extended Data Fig. 6a–o）。
  - **高度选择性（不影响一般自噬与乙酰化）**：敲除 *NLRX1* 既不改变胞质 AcCoA 水平，也不影响 SM/HC/BTC 引起的全蛋白乙酰化变化、p62 降解或 LC3 脂化（LC3-II/LC3-I）；甚至在彻底饥饿（EBSS, 2 h）条件下，sgNLRX1 细胞中一般性自噬体形成（LC3 斑点与透射电镜 TEM）及 p62 降解均保持完好，**唯有线粒体自噬被特异性废除**（Extended Data Fig. 7a–i）。
  - 体内：在 $Nlrx1^{-/-}$ 全身敲除小鼠及 AAV2/9-sh*Nlrx1* 局部敲低小鼠中，HC 诱导的肝脏线粒体自噬与 24 h 禁食诱导的腓肠肌线粒体自噬均被彻底消除，且基础酸性 mt-Keima 信号亦下降，但不影响小鼠进食或禁食后的体重（Fig. 1h–j, Extended Data Fig. 7j–s）。

![zhang2026_fig1](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_fig1.webp)

### 3.2 面向胞质的线粒体外膜拓扑决定信号可及性

NLRX1 是哺乳动物中**唯一已知定位于线粒体的 NOD 样受体**，其 N 端含有线粒体靶向序列（[[线粒体靶向序列|Mitochondrial targeting sequence (MTS)]]，1–86 aa）。既往研究（Killackey et al., *Mol. Cell* 2022）发现，在线粒体蛋白导入应激（MPIS，如 CCCP 或 MIA40–ERV1 抑制剂 MitoBloCK-6 / MB-6）下，未切割的 NLRX1 滞留于胞质促进 LC3 脂化。但本研究发现了一个截然不同的生理拓扑机制：

1. **胞质 AcCoA 下降不引起未切割 NLRX1 胞质滞留**：与 30 μM CCCP（20 h）不同，SM、HC、BTC 处理不会在胞质组分中产生未切割的 NLRX1；且缺失 MTS 而纯滞留胞质的突变体 **NLRX1($\Delta$N-ter, 156–975 aa)** 无法挽救 sgNLRX1 细胞的 SM/HC/BTC/SB 线粒体自噬（Extended Data Fig. 8a–c）。
2. **Split-GFP 活细胞拓扑定量**：利用分别定位于胞质（cytoGFP$_{1-10}$）与线粒体基质（matrixGFP$_{1-10}$）的互补荧光系统（以 HSP60-GFP11 为基质阳性对照、GFP11-TOM20 为外膜阳性对照），流式定量（$\text{GFP}^+\text{RFP}^+/\text{RFP}^+$）首次证明：**约 45% 的细胞存在定位于线粒体外膜且面向胞质的 NLRX1，约 70% 的细胞存在基质定位的 NLRX1**，且 SM 培养不改变这一双定位分布比例（Extended Data Fig. 8d–f）。
3. **ER-NLRX1 嵌合体增益实验（“指哪打哪”）**：将 NLRX1 的 MTS 替换为内质网自噬受体 FAM134B 的内质网锚定域（81–250 aa），构建出外表面面向胞质的嵌合蛋白 **NLRX1(ER)**。在 HC 或 BTC 降低胞质 AcCoA 后，NLRX1(ER)（而非游离胞质的 NLRX1(Cyto)）可直接诱导内质网标志蛋白 **CLIMP63** 发生 BafA1 敏感的自噬降解（Extended Data Fig. 8g–j）。这铁证如山地说明：**只要 NLRX1 锚定在细胞器外膜并面向胞质，就足以作为胞质 AcCoA 感受器触发该细胞器的选择性自噬**。

---

## 四、NLRX1 直接感受胞质 AcCoA 的结构机制与选择性门控

### 4.1 亲和力定量与 LRR 结构域保守四残基口袋

研究团队首先排除了 AcCoA 通过改变 NLRX1 自身赖氨酸乙酰化来调控其活性的可能（SM 或补乙酸均不改变 NLRX1 乙酰化，Extended Data Fig. 9a）。随后，作者将生物素偶联至 AcCoA 的氨基合成 **biotin–AcCoA** 探针，展开一系列生物化学与结构生物学验证（Fig. 2）：

- **内源/外源直接结合与竞争饱和**：在 HEK293T（NLRX1–HA）与 A549（内源 NLRX1）细胞中，SM 饥饿降低了内源游离 AcCoA，因而大幅增强了外加 biotin–AcCoA 对 NLRX1 的 pull-down 富集，而补加 10 mM 乙酸则将其阻断；另一 NLR 成员 **NLRP3** 完全不被 pull-down（Fig. 2a–b, Extended Data Fig. 9b）。游离 AcCoA 呈剂量依赖性竞争抑制该结合：在线粒体裂解液中饱和浓度 **>0.5 mM**（Fig. 2c），在昆虫细胞 Sf9 纯化的重组蛋白 **MBP–NLRX1 (87–975 aa)** 体系中饱和浓度 **>25 μM**（Extended Data Fig. 9c）。
- **结构域定位与分子对接（PDB: 3UN9）**：截短体 pull-down 明确锁定 **LRR 结构域（669–975 aa）** 为 AcCoA 直接结合域（$\Delta$LRR 1–668 aa 与单独 NACHT 160–483 aa 均不结合，Fig. 2d）。基于已解析的人源 NLRX1-LRR 晶体结构（PDB: 3UN9），利用 Schrödinger Maestro 分子对接发现，AcCoA 精准嵌入 LRR 经典口袋中，与**四个跨物种高度保守的氨基酸残基**形成关键相互作用（Fig. 2e–f, Extended Data Fig. 9d）：
  - **Lys754（K754）与 Arg958（R958）**：携带正电荷，通过静电/氢键作用牢牢锚定 AcCoA 的**负电荷磷酸基团**；
  - **Gln758（Q758）**：特异性识别并结合 AcCoA 的**乙酰基（Acetyl group）**；
  - **Glu729（E729）**：共同构筑保守结合口袋。
  这种识别模式与细菌杂合苹果酸酶（Hybrid malic enzymes）的磷酸转乙酰酶结构域高度相似。将上述四位点全部突变为丙氨酸（E729A/K754A/Q758A/R958A，简称 **4A 突变体**）后，biotin–AcCoA 结合被彻底废除（Fig. 2g）。
- **放射性配体精确测定 $K_d$**：在大肠杆菌中纯化重组 MBP–LRR(WT) 与 MBP–LRR(4A)（629–975 aa，凝胶过滤验证单体均一性），通过 $2\ \mu\text{M}\ [\text{}^3\text{H}]\text{AcCoA}$ 竞争结合闪烁计数实验，测得野生型 LRR 与 AcCoA 的解离常数为：

$$K_d = \frac{[\text{NLRX1-LRR}][\text{AcCoA}]}{[\text{NLRX1-LRR}\cdot\text{AcCoA}]} \approx 6.6\ \mu\text{M}$$

这一 $K_d$ 值**完美落入已报道的哺乳动物细胞胞质 AcCoA 生理浓度范围（微摩尔级）**，使 NLRX1 成为灵敏度极佳的生理代谢变阻器；而 MBP–LRR(4A) 的 $[\text{}^3\text{H}]\text{AcCoA}$ 结合活性几乎降至 MBP 阴性对照本底水平（Fig. 2h–i, Extended Data Fig. 9e）。

![zhang2026_fig2](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_fig2.webp)

### 4.2 配体化学选择性与亚细胞微环境 pH 门控

为什么 NLRX1 能够从结构相近的诸多辅酶 A 衍生物中精准分辨出 AcCoA，并且只响应**胞质**而非**线粒体基质**的 AcCoA 变化？论文给出了两层令人拍案叫绝的生物物理解释：

| 对比维度 | Acetyl-CoA (AcCoA) ⭐ | CoASH (游离辅酶 A) | Malonyl-CoA / Succinyl-CoA |
| :--- | :--- | :--- | :--- |
| **Pull-down 结合能力** | 强结合（重组与内源均证实） | 弱结合（明显弱于 AcCoA） | 未检测到结合 |
| **分子对接结合自由能（$\Delta G$）** | **$-7.804\ \text{kcal}\cdot\text{mol}^{-1}$** | $-5.56\ \text{kcal}\cdot\text{mol}^{-1}$ | 原文未报告 |
| **关键相互作用残基** | **4 位点**：E729、K754、**Q758**、R958 | 3 位点：E729、K754、R958（缺失 Q758 接触） | 不结合 |
| **交叉竞争实验** | AcCoA 可强力竞争置换 biotin–CoASH | CoASH 无法有效竞争置换 biotin–AcCoA | 不适用 |
| **细胞热漂移分析（CETSA）** | 500 μM 显著提升 NLRX1 热稳定性（44.6–65 °C） | 500 μM 稳定作用明显弱于 AcCoA | 原文未报告 |
| **营养饥饿时生理变化** | 胞质浓度显著下降 | 保持稳定或轻度上升 | 原文未报告 |
| **功能输出（LRR–NACHT 结合）** | 显著增强 LRR 与 NACHT 结合 | **不能**增强 LRR 与 NACHT 结合 | 原文未报告 |

- **微环境 pH 静电门控（为何不感受基质 AcCoA）**：胞质呈中性（**pH ≈ 7.2**），而线粒体基质呈强碱性（**pH ≈ 8.0**）。NLRX1 蛋白理论等电点（pI）约为 **6.8–7.4**，且口袋中两个关键正电残基 K754、R958 依赖静电作用结合 AcCoA 的负电磷酸基。作者将线粒体裂解于不同 pH（6.8、7.4、8.0）缓冲液中进行 biotin–AcCoA pull-down，结果发现：**pH 8.0 的碱性环境会显著削弱 NLRX1 与 AcCoA 的结合**，而在中性 pH（6.8 / 7.4）下结合强劲（Extended Data Fig. 9j）。这从物理化学层面完美解释了为何 NLRX1 是专一的**胞质 AcCoA 感受器**。

![zhang2026_illust2_nlrx1_accoa_binding_pocket](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_illust2_nlrx1_accoa_binding_pocket.webp)

> [!tip] 原理插图导读
> **图 2（结构与选择性）**汇总了原文 Fig. 2 与 Extended Data Fig. 8–9 的全部结构生物学与生物物理证据：顶部 A 区给出人源 NLRX1 全长 1–975 aa 精确结构域坐标（MTS、X、NACHT 含 LIR 461–466 aa、LRR 669–975 aa）以及 Split-GFP 双定位与 ER-NLRX1 嵌合体证据；左下 B 区呈现 LRR 四残基保守口袋（E729 / K754 / Q758 / R958）的分工识别及 $K_d \approx 6.6\ \mu\text{M}$ 定量参数；右下 C 区直观对比了 AcCoA 与 CoASH 的热力学差异（$\Delta G = -7.804$ vs $-5.56\ \text{kcal/mol}$）及胞质 pH 7.2 与基质 pH 8.0 的静电门控开关。

---

## 五、AcCoA 门控 NLRX1 自抑制–寡聚化开关与“改变的自我”统一模型

### 5.1 分子胶水机制：NACHT–AcCoA–LRR 自抑制锁钥

在静息状态下，NLR 家族蛋白通常通过 LRR 结构域折返结合 NACHT 结构域维持自抑制关闭态；激活时自抑制解除，NACHT 介导寡聚化并暴露效应基序。对于 NLRX1，其 NACHT 结构域内含有一个保守的 **LC3 相互作用区（[[LIR基序|LC3-interacting region (LIR)]]，461–466 aa）**。作者通过一系列精巧实验证实了 **AcCoA 作为“分子胶水”锁死自抑制态**的完整构象开关（Fig. 3）：

1. **LIR 必需性**：利用内源 HA 标签敲入细胞（HeLa-NLRX1-HA KI），共聚焦显微证实 SM、HC、BTC、SB 或 CCCP 均显著提升内源 NLRX1 与 LC3 的共定位（Pearson 系数升高），而 10 mM 乙酸彻底阻断该共定位（Fig. 3a, Extended Data Fig. 10a–e）。在 sgNLRX1 细胞中回补野生型 NLRX1 可恢复线粒体自噬，而回补缺失 LIR 的 **NLRX1($\Delta$LIR, $\Delta$461–466 aa)** 则完全失效（Fig. 3b–c, Extended Data Fig. 10f–h）。
2. **NACHT–AcCoA–LRR 三元复合物**：单独表达 NACHT 结构域时 biotin–AcCoA 无法将其拉下，但当 NACHT 与 LRR 共表达时，biotin–AcCoA 不仅拉下 LRR，还能同步共拉下大量 NACHT（Fig. 2d）。进一步在 SM 饥饿细胞裂解液中免疫共沉淀 Flag–LRR 与 NACHT–HA，外加 **250–500 μM AcCoA**（而非等浓度 CoASH）显著增强野生型 LRR 与 NACHT 的结合；而 **LRR(4A)** 在正常培养基下与 NACHT 的结合本就减弱，且对 AcCoA 毫无响应（Fig. 3e, Extended Data Fig. 10i）。
3. **寡聚化与 LC3 招募的构象切换**：采用 **1 mM 戊二醛交联 + SDS–琼脂糖凝胶电泳（SDS–agarose）**，作者直接观测到：HC、SB、BTC 或 SM 培养均促使 NLRX1 WT 的单体条带减弱、高分子量**寡聚体（Oligomer）**条带剧增；补加 10 mM 乙酸则逆转 SM 或 CCCP 诱导的寡聚化并恢复单体（Fig. 3f, Extended Data Fig. 10j）。
4. **4A 突变体的组成型激活（体内外终极证明）**：无法结合 AcCoA 的 **NLRX1(4A)** 在正常营养条件下即呈现**组成型高水平寡聚化**与**组成型 GST–LC3 强结合**，不再响应 SM 刺激（Fig. 3g–h, Extended Data Fig. 10k）。在 sgNLRX1 细胞中回补 NLRX1(4A) 即可在基础营养状态下触发 BafA1 敏感的酸性 mt-Keima 上升与 mtDNA 下降；更震撼的是，通过 AAV2/9 在自由进食（*ad libitum*）的野生型小鼠肝脏和腓肠肌中过表达 **Nlrx1(4A)**（而非 Nlrx1 WT），**无需禁食即可在体内持续诱发线粒体自噬**（CYTB/Tubulin 显著下降、线粒体 LC3 招募增加、mtDNA/nDNA 降低，Fig. 3i–j, Extended Data Fig. 10l–o）。

> [!info] 机制类比：手榴弹的“保险销（Safety Pin）”模型
> 可以将线粒体外膜上的 NLRX1 想象成一枚时刻待命的分子手榴弹：其 **NACHT 结构域（含 LIR）** 是引信与弹体，**LRR 结构域** 是握把，而高浓度的**胞质 AcCoA 就是那根插在 LRR 与 NACHT 之间的金属保险销**。只要细胞营养充足、胞质 AcCoA 浓度高于 $K_d \approx 6.6\ \mu\text{M}$，保险销就牢牢锁死握把（自抑制单体），LC3 无法接近；一旦饥饿、代谢酶抑制或药物切断了胞质 AcCoA 供应（或 4A 突变直接拆掉销孔），保险销脱落，握把弹开，NLRX1 迅速寡聚化“引爆”，暴露 LIR 招募 LC3 自噬体将线粒体打包送入溶酶体。

![zhang2026_fig3](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_fig3.webp)

### 5.2 “改变的自我（Altered-Self）”统一模型：整合 MPIS 与营养应激

本论文在机制整合上最精彩的回马枪，是将先前看似独立的**线粒体蛋白导入应激（MPIS）**通路完美纳入了胞质 AcCoA 信号框架（Extended Data Fig. 8k–t）：

- 作者发现，MPIS 诱导剂 **MB-6（100 μM）** 和解偶联剂 **CCCP（20 μM）** 均会显著降低 HeLa 细胞的**胞质 AcCoA 水平**，而且**外加 10 mM 乙酸能够直接阻断 MB-6 和 CCCP 诱导的线粒体自噬**！
- 重新分析已发表的线粒体蛋白导入蛋白质组学数据（Schäfer et al., *Mol. Cell* 2022）发现：MB-6 显著抑制了**丙酮酸脱氢酶复合体（PDH-E1，由 *PDHA1* 和 *PDHB* 编码）**向线粒体的导入；而 CCCP 的蛋白导入抑制更为广泛，同时阻断了 PDH、柠檬酸合酶（Citrate synthase）、SLC25A1 与线粒体丙酮酸载体（MPC）的导入。
- 实验验证：siRNA 敲低 **PDH-E1（*PDHA1* + *PDHB*）** 足以显著降低胞质 AcCoA 并触发可被乙酸挽救的线粒体自噬；且在 PDH-E1 敲低背景下叠加 MB-6 仅引起微弱的额外 MT-CO2 下降，说明 MB-6 的促自噬效应部分正是经由阻断 PDH-E1 导入、切断丙酮酸→柠檬酸→胞质 AcCoA 供应链来实现的。

由此，作者提出了 NLR 家族经典的**“改变的自我（Altered-self）”免疫监视统一模型**：正如 NLRP3 感受分散高尔基体上的 PtdIns4P，线粒体驻留的 NLRX1 将**胞质 AcCoA 水平下降**作为感知细胞代谢危机与线粒体导入障碍的统一“改变的自我”内源信号！

```mermaid
flowchart TD
    S1["① 生理营养限制<br/>轻度饥饿 SM / 24h 禁食 / EBSS"] --> POOL["胞质 AcCoA 代谢池耗竭<br/>(浓度跌破 Kd ≈ 6.6 μM 阈值)"]
    S2["② 胞质代谢酶抑制<br/>BTC(SLC25A1) / HC·SB(ACLY) / siACSS2"] --> POOL
    S3["③ 线粒体蛋白导入应激 (MPIS)<br/>MB-6 阻断 PDH-E1 导入<br/>CCCP 阻断 PDH·CS·SLC25A1·MPC"] --> POOL
    S4["④ KRAS 靶向治疗<br/>MRTX1133 / RMC-6236 下调 ACLY"] --> POOL
    ACE["外源乙酸 (10 mM / 1 g/kg)<br/>经 ACSS2 补足"] -. "完全挽救/逆转" .-> POOL
    POOL -->|"AcCoA 从 LRR 4残基口袋解离"| UNLOCK["LRR 与 NACHT 解离<br/>(解除分子内自抑制)"]
    UNLOCK --> OLIGO["NLRX1 发生寡聚化<br/>(OMM 面向胞质拓扑)"]
    OLIGO --> LC3["暴露 NACHT 上 LIR (461-466 aa)<br/>招募 LC3 修饰的自噬体膜"]
    LC3 --> MITO["FIP200 / ATG7 依赖的<br/>选择性线粒体自噬 (溶酶体降解)"]
```

![zhang2026_illust3_nlrx1_autoinhibition_unified_model](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_illust3_nlrx1_autoinhibition_unified_model.webp)

> [!tip] 原理插图导读
> **图 3（构象开关与统一模型）**上半部动态呈现了 AcCoA 浓度梯度如何门控 NLRX1 的双态切换：左侧关闭态中，AcCoA 像分子胶水一样将 LRR 与 NACHT 紧锁为单体并遮蔽 LIR；右侧激活态中，AcCoA 耗竭（或 4A 突变）促使 NLRX1 寡聚化并暴露 LIR 结合 LC3 双层吞噬泡膜（ΔLIR 则彻底阻断该步骤）。下半部清晰勾勒了“改变的自我”统一模型，展示四类截然不同的生理/药理应激如何殊途同归于胞质 AcCoA 下降。

---

## 六、经典 PINK1–Parkin 通路 vs. 胞质 AcCoA–NLRX1 通路深度对比

| 比较维度 | 经典 PINK1–Parkin 通路 [背景补充结合原文] | 胞质 AcCoA–NLRX1 通路（Zhang et al., 2026）⭐ |
| :--- | :--- | :--- |
| **核心上游触发信号** | 线粒体严重损伤（膜电位 $\Delta\psi_m$ 去极化、高剂量解偶联剂 CCCP） | **胞质 AcCoA 浓度下降**（轻度饥饿、禁食、ACLY/SLC25A1/ACSS2 抑制、MPIS、KRASi） |
| **是否需要线粒体功能受损** | 必须（依赖膜电位崩溃阻断 PINK1 降解） | **不需要**（膜电位、ROS、ATP、OCR、蛋白导入与膜完整性均完好） |
| **能量感受器依赖性** | 常与能量危机/AMPK 协同 | **独立于 AMPK、mTORC1 及 EP300 蛋白乙酰化** |
| **核心分子感受器与拓扑** | PINK1（激酶稳定于外膜）+ Parkin（胞质 E3 泛素连接酶招募） | **NLRX1**（线粒体外膜面向胞质拓扑，约 45% 细胞存在） |
| **激活开关机制** | PINK1 磷酸化泛素 (pS65-Ub) 与 Parkin → 外膜蛋白多聚泛素化 | **配体解离解除自抑制**：AcCoA 脱离 LRR 四残基口袋 → LRR–NACHT 解离 → 寡聚化暴露 LIR |
| **LC3 招募方式** | 间接招募（经泛素链结合 OPTN / NDP52 等接头蛋白） | **直接招募**（NLRX1-NACHT 上 LIR 461–466 aa 直接结合 LC3） |
| **对一般性自噬的影响** | 专一于受损线粒体清除 | **高度选择性**：不影响 p62 降解、全蛋白乙酰化或 EBSS 一般性自噬体形成 |
| **典型生理/病理场景** | 神经退行性疾病（帕金森病）、急性线粒体毒理损伤 | 生理短期禁食（骨骼肌/脑）、**KRAS 突变肿瘤靶向药适应性耐药** |

---

## 七、肿瘤转化价值：KRAS 抑制剂经由 ACLY–AcCoA–NLRX1 轴介导获得性耐药

### 7.1 KRAS 抑制剂下调 ACLY 诱发保护性线粒体自噬

在确立了 AcCoA–NLRX1 的分子开关后，作者将其推向肿瘤转化医学前沿——**KRAS 突变型癌症的靶向药耐药**（Fig. 4 & Extended Data Fig. 11）：

1. **抑制 KRAS → ACLY 骤降 → 胞质 AcCoA 耗竭**：在携带 *KRAS* G12D 突变的小鼠 PDAC 细胞 **KPC（$Kras^{G12D/+};Trp53^{R172H/+}$）** 与人源 PDAC 细胞 **AsPC-1（$KRAS^{G12D}$）** 中，KRAS(G12D) 特异抑制剂 **MRTX1133**（1–100 nM, 24 h）与泛 RAS 抑制剂 **RMC-6236**（3–30 nM, 24 h）均呈剂量依赖性地显著下调 *ACLY* mRNA 与蛋白水平，导致胞质 AcCoA 骤降约 50%–65%（Fig. 4a–c, Extended Data Fig. 11a–b）。
2. **NLRX1 依赖性线粒体自噬**：随之而来的是显著的线粒体蛋白（TIM23、HSP60）降解、线粒体 LC3 招募增加、酸性 mt-Keima 比例上升及 mtDNA/nDNA 下降；上述反应可被 **BafA1（200 nM）**、**10 mM 乙酸**或 **CRISPR 敲除 *NLRX1*** 几乎完全阻断（Fig. 4c–f, Extended Data Fig. 11c–p）。

### 7.2 氧化还原稳态维持与氧化崩溃致死机制

氧化还原稳态管理是 KRAS 突变肿瘤赖以生存的核心标志（Hallmark），而线粒体正是细胞内 ROS 的主要发源地。作者揭示了肿瘤细胞“断尾求生”的耐药逻辑：

- **耐药保护**：单药 KRASi 治疗时，肿瘤细胞通过激活 ACLY↓–AcCoA↓–NLRX1 线粒体自噬主动清除线粒体，将细胞内 ROS 与 $\text{NADP}^+/\text{NADPH}$ 比值压制在低位（在体内对照肿瘤切片中，MRTX1133 甚至显著降低了肿瘤 ROS 强度，Fig. 4l），从而抵御药物杀伤。
- **敲除 NLRX1 引爆氧化崩溃**：在 sg*NLRX1* 的 KPC 和 AsPC-1 细胞中，由于无法启动线粒体自噬，MRTX1133 或 RMC-6236 处理导致**细胞内 ROS（CM-H$_2$DCFDA）与 $\text{NADP}^+/\text{NADPH}$ 比值飙升**（KPC 中 $\text{NADP}^+/\text{NADPH}$ 飙升至约 70–105，$P < 0.0001$，Fig. 4g–h, Extended Data Fig. 11q）。
- **抗氧化剂挽救证实因果**：在低剂量 MRTX1133（1 nM）处理的 sg*Nlrx1* KPC 细胞中，次日加入抗氧化剂 **NAC（N-乙酰半胱氨酸，4 mM）** 几乎完全逆转了细胞死亡（Extended Data Fig. 11s），确证**氧化应激崩溃是阻断线粒体自噬实现 KRASi 增敏的直接致死机制**。

### 7.3 跨癌种药敏 $\text{IC}_{50}$ 定量与体内移植瘤协同抑瘤

研究团队在 3 种携带不同 KRAS 突变的胰腺癌与肺癌细胞系中，系统评估了**遗传敲除 *NLRX1*** 以及**联用小分子线粒体自噬抑制剂 Mdivi-1（20 μM）**对 KRASi 的增敏效应（Fig. 4i & Extended Data Fig. 11r, t）：

| 细胞系 | KRAS 突变型 | 癌种 | MRTX1133 $\text{IC}_{50}$ (nM)<br/>sgNC → sg*NLRX1* | RMC-6236 $\text{IC}_{50}$ (nM)<br/>sgNC → sg*NLRX1* | MRTX1133 $\text{IC}_{50}$ (nM)<br/>Mock → +Mdivi-1 | RMC-6236 $\text{IC}_{50}$ (nM)<br/>Mock → +Mdivi-1 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **KPC**（5 d） | $Kras^{G12D}$ | 小鼠胰腺癌 | **18.34 → 3.12**（增敏 5.9×） | **9.01 → 3.81**（增敏 2.4×） | **19.26 → 9.04**（增敏 2.1×） | **8.34 → 3.21**（增敏 2.6×） |
| **AsPC-1**（3 d） | $KRAS^{G12D}$ | 人胰腺癌 | **94.00 → 64.96**（增敏 1.4×） | **4.89 → 3.23**（增敏 1.5×） | **58.05 → 34.27**（增敏 1.7×） | **2.45 → 0.84**（增敏 2.9×） |
| **A549**（3 d） | $KRAS^{G12S}$ | 人肺癌 | n.d.（G12D 特异药） | **17.94 → 5.37**（增敏 3.3×） | n.d. | **14.24 → 5.36**（增敏 2.7×） |

- **NSG 小鼠体内移植瘤验证（盲法随机设计）**：将 $1 \times 10^6$ 个 sgNC 或 sg*Nlrx1* KPC 细胞皮下接种至 6–8 周龄 NSG 小鼠，待瘤体长至约 **300 mm³**（第 17 天）后，腹腔注射溶剂或 **MRTX1133（30 mg/kg，每日两次，连给 6 天）**（$n = 5$ 只/组）。
  - 肿瘤生长：sgNC + MRTX1133 仅使肿瘤生长停滞（维持约 300 mm³），而 **sg*Nlrx1* + MRTX1133 引发肿瘤显著退缩至约 100 mm³**（$P = 0.0092$，瘤重亦显著下降，$P = 0.0018$，Fig. 4j, Extended Data Fig. 11u–v）。
  - 分子与氧化表型：两组给药后肿瘤 ACLY 蛋白同等程度下调（降至 0.3–0.4），但 TIM23/HSP60 降解仅发生在 sgNC 组，sg*Nlrx1* 组线粒体蛋白得以保留且肿瘤切片 ROS 荧光强度暴增（$P < 0.0001$，Fig. 4k–l, Extended Data Fig. 11w）。
- **人类临床队列数据说明**：**原文未报告**人类肿瘤患者临床组织样本、临床队列生存分析或临床试验数据（Reporting Summary 明确标注 Clinical data 为 N/A）。

![zhang2026_fig4](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_fig4.webp)

```mermaid
flowchart LR
    subgraph MONO["单药 KRASi 治疗 (获得性耐药)"]
        direction TB
        K1["MRTX1133 / RMC-6236"] --> A1["ACLY 转录与蛋白 ↓"]
        A1 --> C1["胞质 AcCoA ↓50%-65%"]
        C1 --> N1["激活 NLRX1 线粒体自噬"]
        N1 --> R1["清除线粒体 → ROS ↓<br/>NADP+/NADPH 低位"]
        R1 --> S1["维持氧化还原稳态<br/>肿瘤存活与耐药"]
    end
    subgraph COMBO["联合阻断自噬 (协同增敏致死)"]
        direction TB
        K2["KRASi + sgNLRX1 / Mdivi-1"] --> A2["ACLY 仍 ↓ 但自噬被阻断"]
        A2 --> M2["产 ROS 线粒体蓄积"]
        M2 --> R2["ROS 暴增 & NADP+/NADPH 飙升<br/>(NAC 4 mM 可逆转)"]
        R2 --> S2["氧化应激崩溃<br/>IC50 骤降 · 移植瘤萎缩"]
    end
```

![zhang2026_illust4_krasi_resistance_redox_therapy](../attachments/Zotero/zhangCytosolicAcetylcoenzymeSignalling2026/zhang2026_illust4_krasi_resistance_redox_therapy.webp)

> [!tip] 原理插图导读
> **图 4（肿瘤耐药与转化）**左右对照了 KRASi 单药与联合自噬阻断的命运分叉：左侧揭示 KRASi 下调 ACLY 意外开启了肿瘤细胞经由 AcCoA–NLRX1 清除线粒体以规避 ROS 毒性的“保护伞”；右侧展示了敲除 NLRX1 或联用 Mdivi-1 如何撕破这把保护伞，触发氧化还原崩溃并使 KPC 移植瘤从 ~300 mm³ 显著退缩至 ~100 mm³；底部完整汇总了三大癌种细胞系的双药 $\text{IC}_{50}$ 定量增敏倍数。

---

## 八、关键实验方法学与技术亮点

1. **亚细胞区室精准分离与 HILIC–LC–MS/MS 绝对靶向定量**：采用 Dounce 匀浆器冷差速离心（1,300g 去核，10,000g 收集线粒体沉淀与胞质上清；组织采用 IBm1/IBm2 与 IBc 缓冲液），10% TCA 淬灭并经 Waters Oasis HLB SPE 柱富集，在 SCIEX QTRAP 7500 负离子模式下利用 MRM 特征离子对（`808.0945 > 407.9000`）精准区分胞质与线粒体 AcCoA 池。
2. **双亚细胞 Split-GFP 拓扑验证与 ER-NLRX1 异位重构**：将 GFP11 融合于 NLRX1 C 端，与胞质或基质表达的 GFP1–10 互补，结合 IRES-RFP 内参流式定量，首次在活细胞中量化 NLRX1 外膜（~45%）与基质（~70%）双分布，并用 FAM134B 跨膜域异位锚定至 ER 完成充分性因果证明。
3. **重组蛋白纯化与 $[\text{}^3\text{H}]\text{AcCoA}$ 同位素竞争结合**：分别在 Sf9 昆虫细胞（MBP–NLRX1 87–975 aa）与大肠杆菌 BL21(DE3)（MBP–LRR WT/4A 629–975 aa）中表达并经 Superdex 200 分子筛纯化，避免细胞裂解液间接因素干扰，直接测定生理级解离常数 $K_d \approx 6.6\ \mu\text{M}$。
4. **戊二醛交联 + SDS–琼脂糖凝胶电泳**：针对 NLR 家族超大分子量寡聚体难以进入常规聚丙烯酰胺凝胶的痛点，利用 1 mM 戊二醛（16 °C, 10 min）轻度交联并采用 SDS–agarose 电泳，清晰捕捉了 AcCoA 波动下 NLRX1 单体与寡聚体的动态互变。
5. **体内 AAV2/9 递送体系**：无需构建昂贵耗时的组织特异性基因敲入鼠，通过尾静脉（肝脏，$1 \times 10^{11}$ copies）或腓肠肌多点注射（$5 \times 10^{10}$–$3 \times 10^{11}$ copies）AAV2/9，高效实现了体内 mt-Keima 实时成像、sh*Nlrx1* 敲低以及 *Nlrx1*(4A) 组成型激活验证。

---

## 九、批判性评价、研究局限与未来展望

### 9.1 重大科学贡献
- **确立代谢物直接变构调控细胞器稳态的新范式**：此前已知 Sestrin2 感受亮氨酸、SAMTOR 感受 SAM、醛缩酶感受 FBP，本研究将 **NLRX1** 正式写入“哺乳动物代谢物直接感受器”殿堂，证明 AcCoA 不仅是乙酰化供体和碳源，更是直接操控线粒体质量的变构信使。
- **打通营养、蛋白导入与肿瘤治疗三条孤立领域**：以“胞质 AcCoA 下降”这一单一节点，统一解释了生理禁食、MPIS（MB-6/CCCP）及 KRASi 治疗诱导 NLRX1 线粒体自噬的分子机制。
- **为 KRAS 靶向药耐药提供可成药的联合策略**：明确了靶向 ACLY–AcCoA–NLRX1 轴（如开发 NLRX1 变构激动/稳定剂或高效特异的线粒体自噬抑制剂）与 KRASi 联用的氧化崩溃增敏逻辑。

### 9.2 局限性与未解问题
1. **缺少高分辨率 NLRX1–AcCoA 复合物实验结构**：目前 4 个结合位点（E729/K754/Q758/R958）基于已有 LRR 单体晶体结构（PDB: 3UN9）的分子对接与 4A 点突变功能验证，尚未解析全长 NLRX1 结合 AcCoA（自抑制闭合态）与解离后寡聚态的冷冻电镜（Cryo-EM）或 X 射线共晶结构，LRR 与 NACHT 界面精确互作细节仍待揭示。
2. **体内肿瘤模型单一且缺乏免疫健全与临床队列验证**：体内抗肿瘤实验仅在免疫缺陷 NSG 小鼠皮下 KPC 模型中进行了 6 天短期给药，未在免疫健全原位 PDAC 模型（评估肿瘤微环境与免疫应答影响）及人类 PDAC 患者耐药样本中验证 NLRX1 表达/线粒体自噬标志物与 KRASi 疗效的相关性；同时，Mdivi-1 尚未在体内与 MRTX1133 联用验证（且 Mdivi-1 在领域内已知存在抑制复合物 I 等脱靶效应 [背景补充]）。
3. **NLRX1 约 45% 细胞外膜分布的调控机制未知**：为何同一细胞群中约 45% 呈现外膜拓扑、70% 呈现基质定位？是否存在翻译后修饰或分子伴侣动态调控 NLRX1 在外膜与基质间的分配比例，原文未深入探讨。
4. **KRAS 抑制剂下调 ACLY 的上游转录/翻译机制未详述**：原文证实 MRTX1133 与 RMC-6236 显著降低 *ACLY* mRNA 与蛋白，但具体由哪一下游转录因子（如 SREBP1、MYC 等 [背景补充]）介导，原文未展开实验验证。

---

## 十、高阶科研自测题（Active Recall）

**1. 为何轻度饥饿培养基（SM: 5 mM Glc + 2 mM Gln）或 ACLY/SLC25A1 抑制诱导的线粒体自噬被作者定义为“非经典”通路？请列举至少 4 项排除经典途径的直接实验证据。**

> [!success]- 点击展开参考答案
> 1. **独立于 AMPK**：SM 处理不引起 p-AMPK 或 p-ULK1(S555) 磷酸化升高（与寡霉素对照形成鲜明对比）。
> 2. **独立于 mTORC1**：SM 处理不抑制 p-S6K(T389) 或 p-ULK1(S757) 磷酸化（与 Torin-1 对照不同）。
> 3. **独立于线粒体损伤与 PINK1–Parkin 通路**：SM/HC/SB/BTC 处理 16 h 后，线粒体膜电位（TMRM）、ROS（MitoSOX）、ATP、OCR、蛋白导入（MTS-EGFP）和细胞色素 c 释放均无异常，且不引起 PINK1 稳定或 GFP-Parkin 泛素化与线粒体招募。
> 4. **独立于 EP300 蛋白乙酰化与一般性自噬**：NLRX1 敲除完全阻断线粒体自噬，但对全蛋白乙酰化、p62 降解、LC3 脂化及 EBSS 诱导的一般性自噬体形成无明显影响，且 NLRX1 自身的乙酰化水平也不受 SM 或乙酸调控。

**2. 请从分子识别与亚细胞微环境物理化学两个层面，解释为何 NLRX1 专一感受“胞质 AcCoA”而非 CoASH、其他酰基辅酶 A 或“线粒体基质 AcCoA”？**

> [!success]- 点击展开参考答案
> - **配体化学选择性**：AcCoA 结合 NLRX1-LRR 的 4 个保守残基（E729、K754、Q758、R958），其中 **Gln758 特异性识别乙酰基**，对接自由能 $\Delta G = -7.804\ \text{kcal/mol}$；CoASH 缺少乙酰基，仅与 E729/K754/R958 三位点结合（$\Delta G = -5.56\ \text{kcal/mol}$），亲和力弱、不能竞争置换 AcCoA、不能增强 LRR–NACHT 结合，且饥饿时胞内 CoASH 不降反稳/略升；Malonyl-CoA 和 Succinyl-CoA 则完全不结合。
> - **亚细胞 pH 静电门控与拓扑限制**：胞质呈中性（pH ≈ 7.2），与 NLRX1 等电点（pI ≈ 6.8–7.4）匹配，口袋内正电残基 K754/R958 得以稳定结合 AcCoA 负电磷酸基；而线粒体基质呈强碱性（pH ≈ 8.0），体外 pH 梯度 pull-down 证实 pH 8.0 显著破坏 NLRX1 与 AcCoA 的结合。此外，线粒体内外膜在 AcCoA 下降时保持完整，唯有外膜面向胞质的 NLRX1（~45% 细胞）能够接触胞质 AcCoA 与 LC3 自噬体。

**3. 基因编辑构建的 NLRX1(4A) 突变体与 NLRX1($\Delta$LIR) 突变体在构象状态、LC3 结合及体内表型上呈现怎样截然相反的行为？这如何构成完整的“功能获得 + 功能丧失”逻辑闭环？**

> [!success]- 点击展开参考答案
> - **NLRX1(4A)（E729A/K754A/Q758A/R958A，丧失 AcCoA 结合）**：模拟“永久无 AcCoA”状态，LRR 与 NACHT 结合减弱且不再响应 AcCoA → 在正常营养条件下呈**组成型寡聚化**与**组成型 GST–LC3 强结合** → 在体外基础条件下及**自由进食小鼠肝脏/腓肠肌（AAV 递送）中持续诱发线粒体自噬**（功能获得型）。
> - **NLRX1($\Delta$LIR)（缺失 461–466 aa，丧失 LC3 结合）**：即便处于 SM、HC、BTC、SB 刺激下也**完全无法恢复 sgNLRX1 细胞的线粒体自噬**（功能丧失型）。
> - 两者互为镜像：4A 证明“AcCoA 解离足以解除自抑制启动自噬”，$\Delta$LIR 证明“最终清除必须经由 NACHT-LIR 直接招募 LC3”。

**4. 原文如何利用“乙酸挽救”与蛋白质组学数据，将此前报道的线粒体蛋白导入应激（MPIS：MB-6 与 CCCP）统一纳入胞质 AcCoA–NLRX1 模型？**

> [!success]- 点击展开参考答案
> 1. 作者首先证实 MB-6（100 μM）与 CCCP（20 μM）均显著降低胞质 AcCoA 水平，且外源补充 10 mM 乙酸不仅逆转了 CCCP 诱导的 NLRX1 寡聚化及与 LC3 的共定位，还直接阻断了 MB-6 和 CCCP 诱导的线粒体自噬。
> 2. 结合已发表的线粒体蛋白导入蛋白质组学数据，发现 MB-6 显著阻断 **PDH-E1（PDHA1/PDHB）** 导入线粒体，而 CCCP 更广泛地抑制 PDH、柠檬酸合酶、SLC25A1 和 MPC 的导入，从而从源头切断了丙酮酸→基质 AcCoA→柠檬酸导出→胞质 AcCoA 的代谢流。
> 3. 直接敲低 PDH-E1 可降低胞质 AcCoA 并诱发可被乙酸挽救的线粒体自噬，且在 PDH-E1 敲低基础上叠加 MB-6 效应大幅减弱，从而证明胞质 AcCoA 下降是连接营养胁迫与 MPIS 的统一“改变的自我”信号。

**5. 在 KRAS 突变型肿瘤中，为何抑制 NLRX1 介导的线粒体自噬能使 MRTX1133 / RMC-6236 产生 1.4–5.9 倍的显著增敏？若要将该发现推向临床转化，你认为最值得优先开发的药物策略是什么？**

> [!success]- 点击展开参考答案
> - **增敏机制**：KRASi（MRTX1133 / RMC-6236）下调 ACLY 并导致胞质 AcCoA 骤降，意外激活 NLRX1 线粒体自噬，帮肿瘤细胞清除产 ROS 的线粒体以维持低 ROS 和低 $\text{NADP}^+/\text{NADPH}$ 比值；敲除 *NLRX1* 或联用 Mdivi-1 阻断该适应性自噬后，肿瘤细胞内及移植瘤组织中 ROS 剧增、NADPH 还原力耗竭，触发氧化应激致死（可被 4 mM NAC 完全挽救）。
> - **优先转化策略（开放思考）**：① 开发**特异结合 NLRX1-LRR 口袋的不可代谢 AcCoA 模拟物/变构稳定剂（“分子胶水”）**，在胞质 AcCoA 下降时仍能人工锁死 NLRX1 自抑制构象，避免 Mdivi-1 等广谱药物的线粒体复合物 I 脱靶毒性；② 探索 **KRASi + 线粒体自噬抑制剂 + 促氧化/铁死亡诱导剂** 的联合方案，并在免疫健全原位 PDAC 模型及患者来源类器官（PDO）中验证长期生存获益与安全治疗窗。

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
