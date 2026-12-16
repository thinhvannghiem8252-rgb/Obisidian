---
title: NOTCH-induced aldehyde dehydrogenase 1A1 deacetylation promotes breast cancer stem cells
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/乙酰化调控
- 肿瘤干细胞/乳腺癌干细胞
- 信号转导/NOTCH通路
- 文献精读/JCI2014
authors:
- Di Zhao
- Yan Mo
- Meng-Tian Li
- Shao-Wu Zou
- Zhou-Li Cheng
- Yi-Ping Sun
- Yue Xiong
- Kun-Liang Guan
- Qun-Ying Lei
journal: The Journal of clinical investigation
year: 2014
doi: 10.1172/JCI76611
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: zhaoNOTCHinducedAldehydeDehydrogenase2014
zotero-key: CHTHZXJP
zotero_uri: zotero://select/library/items/CHTHZXJP
published: '2014'
---

# NOTCH-induced aldehyde dehydrogenase 1A1 deacetylation promotes breast cancer stem cells

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/CHTHZXJP)
> - **PDF 附件**：[Zhao et al. - 2014 - NOTCH-induced aldehyde dehydrogenase 1A1 deacetylation promotes breast cancer stem cells.pdf](zotero://open-pdf/library/items/VIC3YCAK)
> - **Citekey**：`@zhaoNOTCHinducedAldehydeDehydrogenase2014`

---

> [!abstract] 一句话核心结论（TL;DR）
> 复旦大学雷群英、管坤良、熊跃团队在 *JCI* 发表的这项里程碑研究首次揭示：[[乙醛脱氢酶1A1|ALDH1A1]] 并非仅仅是分选[[乳腺癌干细胞|Breast Cancer Stem Cells (BCSCs)]] 的被动荧光标签，其 **Lys-353（K353）位点的可逆赖氨酸乙酰化**直接充当酶活性的分子开关——由乙酰转移酶 [[PCAF|KAT2B]] 催化乙酰化而**抑制**活性，由胞质去乙酰化酶 [[去乙酰化酶2|SIRT2]] 催化去乙酰化而**激活**活性；上游 [[NOTCH信号通路|NOTCH Signaling]] 通过间接转录上调 *SIRT2* 表达，驱动 ALDH1A1 K353 去乙酰化激活，从而维持 BCSC 的自我更新能力与体内致瘤起始频率（TIC）。

---

## 一、文献元信息与研究背景定位

### 1.1 出版元数据与团队背景

| 元数据项 | 精确信息 |
| :--- | :--- |
| **英文标题** | *NOTCH-induced aldehyde dehydrogenase 1A1 deacetylation promotes breast cancer stem cells* |
| **发表期刊与卷期** | *The Journal of Clinical Investigation* (*J Clin Invest.*), 2014 Dec; 124(12): 5453–5465 |
| **DOI 与审稿周期** | `10.1172/JCI76611`；Submitted: 2014-04-14；Accepted: 2014-10-02 |
| **第一与共同作者** | Di Zhao（第一作者）；Yan Mo、Meng-Tian Li（共同贡献，Authorship note 标注等同贡献） |
| **通讯作者与单位** | Qun-Ying Lei（复旦大学上海医学院/生物医学研究院）、Kun-Liang Guan（UCSD Moores 癌症中心）、Yue Xiong（UNC Lineberger 癌症中心）；临床原代乳腺癌样本合作单位为同济大学附属上海市第十人民医院（伦理批号 `SHSY-IEC-pap3.0/14-13`） |

### 1.2 核心科学空白与物理/生理直觉类比

人类基因组共编码 19 个 [[乙醛脱氢酶家族|ALDH Family]] 成员，分布于细胞质、线粒体或细胞核，催化内/外源有毒醛类氧化为羧酸，并参与维生素 A、酒精及 [[活性氧|ROS]] 代谢。其中胞质型的 [[乙醛脱氢酶1A1|ALDH1A1]]（又称视黄醛脱氢酶 1，RALDH1）主要催化全反式视黄醛向[[视黄酸|Retinoic Acid (RA)]] 的不可逆氧化：

$$\text{all-trans-Retinaldehyde} + \text{NAD}^+ + \text{H}_2\text{O} \xrightarrow[\text{10 mM }\text{Na}_4\text{P}_2\text{O}_7,\ \text{pH }7.5]{\text{ALDH1A1 (K353 去乙酰化激活态)}} \text{all-trans-Retinoic Acid (RA)} + \text{NADH} + \text{H}^+$$

生成的 RA 进入细胞核结合核受体 [[视黄酸受体|RARs]] / [[视黄醇X受体|RXRs]]，调控细胞分化、增殖与脂代谢。自 1990 年发现造血干细胞（HSC）高表达 ALDH1、2007 年 Ginestier 等人证实 **ALDH1⁺** 是人正常乳腺干细胞与恶性 BCSC 的核心标志物（且与三阴性乳腺癌、晚期分期及新辅助化疗预后不良相关）以来，领域内长期存在两个悬而未决的深层问题：

1. **高活性之谜**：BCSC 中极高的 ALDH1 催化活性，究竟仅靠转录/蛋白表达量的提升，还是存在==翻译后修饰（PTM）层面的“比活性门控”==？
2. **信号-代谢偶联之谜**：已知经典干性发育通路 [[NOTCH信号通路|NOTCH Signaling]]（哺乳动物含 NOTCH1–4 受体与 DLL1/3/4、JAG1/2 配体）能促进 BCSC 自我更新与致瘤，但 NOTCH 信号是否以及如何直接接管 ALDH1A1 的酶学活性？

⭐ **物理/生理直觉类比**：如果把 BCSC 维持干性所需的醛类解毒与 RA 合成比作一台**涡轮增压引擎**，既往研究只看到了“引擎数量增加（ALDH1A1 蛋白量上调）”，而 Zhao et al. (2014) 发现了装在每个引擎上的**机械手刹——K353 赖氨酸乙酰化**。常态下 PCAF 拉起手刹使酶处于半休眠低活状态；当肿瘤微环境中的 DLL4 激活 NOTCH 信号后，NICD1 间接触发 SIRT2 表达飙升，SIRT2 迅速松开 K353 手刹，使 ALDH1A1 在“量增”的同时发生“质变（比活性跃升）”，驱动 BCSC 跨过自我更新与致瘤阈值。

![zhao2014b_illust1_notch_sirt2_aldh1a1_axis](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_illust1_notch_sirt2_aldh1a1_axis.webp)

> [!tip] 原理插图导读（图解 1：NOTCH–SIRT2–ALDH1A1 信号-代谢全景轴）
> 本图浓缩了全文从细胞外微环境到体内致瘤的完整因果链条：
> - **上游信号（左）**：胞外配体 DLL4（5–10 nM）结合 NOTCH 受体，经 γ-分泌酶切割（可被 DAPT 5–20 μM 或体内 20 mg/kg 阻断）释放 NICD1 入核，**间接**转录上调 *SIRT2* mRNA 与蛋白（ChIP-PCR 排除 HES1/HEY1/HEY2 直接结合 *SIRT2* 启动子）。
> - **核心开关（中）**：胞质中 SIRT2（需催化中心 H187，受 NAM 与 AGK2 抑制）与 PCAF（KAT2B）动态拮抗调控 ALDH1A1 K353 乙酰化状态，决定酶比活性而不改变蛋白稳定性。
> - **下游表型（右下）**：去乙酰化激活的 ALDH1A1 驱动醛类代谢解毒、ALDH1⁺ 亚群扩增、连续 3 代乳腺微球自我更新，以及正位移植瘤中高达 9 倍的 TIC 频率跃升。

---

## 二、全链条逻辑架构与核心实验参数总表

### 2.1 研究推理全景流程图（Mermaid）

```mermaid
flowchart TD
    A["乙酰化蛋白质组学筛选<br>10个ALDH1A1潜在赖氨酸位点"] --> B["单点突变筛选与NAM/TSA药理实验<br>锁定主位点 K353 + SIRT家族调控"]
    B --> C["三质粒遗传密码子扩展 (E. coli)<br>100%均一 K353Ac 彻底清零酶活"]
    C --> D["互作与功能筛选 Writer & Eraser<br>PCAF (KAT2B) 乙酰化↓ vs SIRT2 (H187) 去乙酰化↑"]
    D --> E["临床原代乳腺癌 & MDA-MB-468 FACS分选<br>ALDH1+ 亚群: K353Ac↓77%-81%, SIRT2↑, PCAF↓"]
    E --> F["上游信号耦合: DLL4 / NICD1 / DAPT<br>NOTCH 间接上调 SIRT2 转录 → K353去乙酰化"]
    F --> G["遗传上位性 (Epistasis) 验证<br>K353R/Q 阻断 DLL4 促微球与 DAPT 抑微球效应"]
    G --> H["NOD/SCID 乳腺脂肪垫极限稀释移植瘤<br>K353Q 使 TIC 频率骤降 9 倍 (1:868 → 1:7,796)"]
```

### 2.2 零幻觉精确实验参数与模型汇总表

下表严格核对正文、Figures 与 Methods 提取所有关键参数（原文未报告项明确标注）：

| 维度 | 具体对象/试剂 | 精确浓度 / 剂量 / 序列 / 参数 | 实验体系与核心读出 |
| :--- | :--- | :--- | :--- |
| **核心修饰位点** | [[乙醛脱氢酶1A1|ALDH1A1]] **Lys-353 (K353)** | 进化保守（果蝇至哺乳动物）；抗原肽 `DKEQYDK(Ac)ILDLIES`-KLH | K353R 降泛乙酰化 80%；K353Q 降 78%；其他 9 个位点无明显影响 |
| **酶活检测体系** | 体外全反式视黄醛氧化 | 10 mM 焦磷酸钠 (pH 7.5)、1 mM NAD⁺、100 μM all-trans-retinaldehyde；250 μg/ml FLAG 肽洗脱 | 340 nm NADH 荧光（Hitachi F-4600），结果按蛋白量归一化 |
| **遗传密码子扩展** | *M. barkeri* AcKRS / $\text{tRNA}_{\text{CUA}}$ 三质粒系统 | pTEV-8 (pET-21b-His₆)，K353 AAA→TAG；$\text{OD}_{600}=0.6$，0.5 mM IPTG + **2 mM** Nε-AcK + **20 mM** NAM | 制备 100% 均一 K353Ac-ALDH1A1，催化活性几乎完全丧失（≈0） |
| **去乙酰化酶抑制剂** | **NAM**（SIRT 抑制剂） / **TSA**（HDAC I/II 抑制剂） | Fig 1A 处理时间：TSA 16 h，NAM 8 h（细胞实验具体浓度：**原文未报告**） | NAM 使泛乙酰化 ↑2.3×、酶活 ↓50%；TSA 仅 ~1.3× |
| **SIRT2 特异性抑制剂** | **AGK2** | **5 μM**（4 h、8 h）、**10 μM**（8 h） | 原代乳腺癌细胞 ALDH1⁺ 亚群时间/剂量依赖性下降（10 μM 8 h 降至 ~47%） |
| **NOTCH 抑制剂** | **DAPT**（γ-分泌酶抑制剂，Selleck） | HEK293T：**5 μM** (24 h)；MDA-MB-468 / 原代癌：**20 μM** (12/24/48 h)；体内：**20 mg/kg/周** 瘤内注射 × 6 周 | SIRT2↓、K353Ac↑、ALDH1A1 活性↓、ALDH1⁺ 亚群与微球数↓；PCAF 不变 |
| **NOTCH 激活配体** | **DLL4**（胞外配体） | HEK293T：**5 nM** (24 h)；MDA-MB-468 / 原代癌：**10 nM** (24/48 h) | SIRT2 mRNA & 蛋白↑、K353Ac↓、ALDH1A1 活性↑、ALDH1⁺ 亚群与微球数↑ |
| **RNAi 靶序列** | `siSIRT2` / `siPCAF` | `siSIRT2`: `ATGACAACCTAGAGAAGTA`；`siPCAF`: `GCAATTCCCTCAACCAGAAACCAAA` | 敲低 SIRT2 降酶活 31% (*P*=0.0006)；敲低 PCAF 降 K353Ac、升酶活 ~1.5× |
| **稳定敲低与回补** | pMKO.1-puro + pQCXIH (3 同义突变) | shALDH1A1 病毒 + 8 μg/ml polybrene 感染 48 h，Puromycin **2 μg/ml** 筛 1 周；回补 Hygromycin **2 μg/ml** 筛 2 周 | MDA-MB-468 敲低后 ALDH1⁺ ↓>80%、微球 ↓>90%；WT 可完全回补，K353R/Q 均缺陷 |
| **ALDEFLUOR 分选** | STEMCELL 试剂盒 + **DEAB** 对照 | $2\times 10^6\text{/ml}$ 细胞，BAAA 37°C 孵育 40 min，± **50 mM DEAB**；FITC 通道 | 细胞系分选 Top 10% vs Bottom 10%；原代乳腺癌分选 Top 3% vs Bottom 10% |
| **微球传代培养** | MammoCult 悬浮培养 | 含 4 μg/ml 肝素 + 0.48 μg/ml 氢化可的松；超低吸附 6 孔板，$2\times 10^4$ 细胞/2 ml，7–10 天/代 × **3 代** | 仅计数直径 **> 50 μm** 的微球，按每 10,000 接种细胞换算 |
| **体内移植瘤模型** | 5–6 周龄雌性 NOD/SCID 小鼠 | 两侧乳腺脂肪垫配对注射 WT vs K353Q（$40$ 至 $5\times 10^5$ 细胞/100 μl 含 50 μl Matrigel） | W3 测成瘤率（L-Calc 算 TIC），W4–W7 测瘤径，W7 取瘤称重 |
| **临床队列与双标数据** | 上海市第十人民医院新鲜乳腺癌组织 | 胶原酶消化 2 h；原文仅提及 "several breast cancer tissue samples" | 患者例数 $n$、分子分型统计、生存曲线及 CD44⁺/CD24⁻ 双标共分选比例：**原文未报告** |

---

## 三、逐图（Figure 1–8）与核心机理超深度精讲

### 3.1 Figure 1：ALDH1A1 Lys-353 乙酰化鉴定及其对酶活性的直接抑制

![zhao2014b_fig1](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig1.webp)

**逐 Panel 证据链拆解**：
- **Panel A（药理初筛锁定 SIRT 家族）**：在 HEK293T 中外源表达 FLAG-ALDH1A1，分别用 HDAC I/II 抑制剂 TSA（16 h）或 SIRT 家族抑制剂 NAM（8 h）处理。泛乙酰赖氨酸抗体（$\alpha$-Ac）免疫印迹显示，NAM 使 ALDH1A1 乙酰化水平显著跃升至 **2.3 倍**（TSA 单独处理仅 1.3 倍，联用 2.8 倍），直接指向 **SIRT 家族去乙酰化酶**主导其去乙酰化。
- **Panel B（10 位点逐一突变锁定 K353）**：基于 Choudhary 等人（2009, *Science*）乙酰化质谱数据库检索出 ALDH1A1 的 10 个潜在位点（Suppl Table 1），分别突变为 R 或 Q。结果显示仅 **K353R（相对信号 0.20，↓80%）** 与 **K353Q（0.22，↓78%）** 大幅消除泛乙酰化信号，其余 9 个位点几乎无影响（Suppl Fig 1B），确立进化高度保守的 **K353** 为最核心乙酰化位点。
- **Panel C–F（位点特异性抗体验证与体内存在性）**：作者用乙酰化肽段 `DKEQYDK(Ac)ILDLIES` 制备兔多抗 $\alpha$-K353Ac。点杂交（Panel C）证实在 0.2–2 μg 梯度下仅识别乙酰化肽而不结合未修饰肽；Panel D 证实其识别 WT 而不识别 K353R；Panel E 显示 NAM 显著增强 HEPG2 细胞**内源** ALDH1A1 的 K353Ac；Panel F 在两例**人正常肝组织（#1, #2）**中检测到内源 K353Ac，且可被乙酰化抗原肽预孵育完全竞争阻断（peptide block），确凿证实 K353 乙酰化在人体内真实发生。
- **Panel G–H（NAM 抑活与 K353R/Q“双失活”关键细节）**：NAM 处理使 WT ALDH1A1 催化全反式视黄醛氧化的活性下降 **50%**（Panel G）。极为关键的是 Panel H（结合 Suppl Fig 1E）：==K353R（残余活性仅 ~40%）与 K353Q（残余活性仅 ~50%）基础酶活均大幅下降，且二者均丧失对 NAM 的敏感性==。
- **Panel I（三质粒遗传密码子扩展一锤定音）**：由于 K353R 与 K353Q 均损伤活性，常规点突变无法完全排除“赖氨酸侧链本身破坏构象”的质疑。作者引入 [[遗传密码子扩展|Genetic Code Expansion]] 技术，在大肠杆菌中利用巴氏甲烷八叠球菌（*M. barkeri*）AcKRS/$\text{tRNA}_{\text{CUA}}$ 正交系统定点将 Nε-乙酰赖氨酸掺入 K353（UAG 密码子），制备 **100% 均一乙酰化的 K353Ac-ALDH1A1**。体外酶活测定显示，与未乙酰化重组蛋白（UnAc-ALDH1A1 = 1.0）相比，K353Ac-ALDH1A1 的催化活性**几乎完全清零（abolished）**！同时 Suppl Fig 1F 证实乙酰化不影响 ALDH1A1 蛋白半衰期/稳定性。

![zhao2014b_illust2_k353_acetylation_biochemistry](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_illust2_k353_acetylation_biochemistry.webp)

> [!tip] 原理插图导读（图解 2：K353 点突变“双失活陷阱”与遗传密码子扩展破局）
> 本图重点拆解了生化学顶刊最看重的“因果严谨度”闭环：
> - **为何不能把 K353R 当成“模拟激活态”？** `[背景补充]` 在许多非酶蛋白或远离活性口袋的赖氨酸位点中，精氨酸（R）因保留正电荷常模拟去乙酰化态；但在酶活性中心附近，精氨酸庞大的平面胍基会破坏氢键网络或造成空间位阻，导致 K353R 同样失活（仅剩 40% WT 活性）。
> - **正交验证的价值**：三质粒琥珀密码子抑制系统（加入 20 mM NAM 阻断细菌内源去乙酰化酶 CobB）直接比较“真实未乙酰化 K353”与“真实 100% 乙酰化 K353Ac”，从零伪影层面证实 K353 乙酰化是强效的酶学抑制开关。

---

### 3.2 Figure 2 & Figure 3：鉴定胞质“橡皮擦”SIRT2 与“书写器”PCAF

![zhao2014b_fig2](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig2.webp)

**Figure 2（SIRT2 特异性去乙酰化并激活 ALDH1A1）逐 Panel 解析**：
- **Panel A（SIRT2 vs SIRT1 特异性）**：鉴于 ALDH1A1 定位在细胞质，作者测试两种胞质 SIRT 成员（SIRT1、SIRT2）。共表达 HA-SIRT2（而非 HA-SIRT1）显著降低 K353Ac 并使 ALDH1A1 酶活提升 **52%**（约 1.52 倍）。
- **Panel B（依赖催化活性中心 H187）**：共表达野生型 SIRT2（WT）可降低 K353Ac 并激活酶活，而催化失活突变体 **SIRT2-H187Y** 完全无效，证明该激活严格依赖 SIRT2 的 NAD⁺ 依赖性去乙酰化酶活。
- **Panel C（敲低 SIRT2 的反向验证）**：`siSIRT2` 敲低升高外源 ALDH1A1 的 K353Ac，并使酶活显著下降 **31%**（*P* = 0.0006）。
- **Panel D–E（HEPG2 内源验证）**：在肝癌细胞 HEPG2 中过表达 WT SIRT2（非 H187Y）下调**内源** ALDH1A1 K353Ac（Panel D）；`siSIRT2` 敲低（Panel E）及 SIRT2 抑制剂 AGK2 处理（Suppl Fig 2B）均上调内源 K353Ac。
- **Panel F–G（物理直接结合）**：在 HEK293T（外源，Panel F）与 HEPG2（内源，Panel G）中，双向/内源免疫共沉淀（co-IP）均证实 ALDH1A1 与 SIRT2 存在稳定的物理结合。

![zhao2014b_fig3](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig3.webp)

**Figure 3（PCAF 乙酰化 K353 并抑制 ALDH1A1 活性）逐 Panel 解析**：
- **Panel A–B（12 种 KAT 筛选与过表达抑活）**：作者系统筛选了 12 种赖氨酸乙酰转移酶（KATs，Suppl Fig 3），发现**唯有 PCAF（p300/CBP-associated factor，亦称 KAT2B）**能显著提升 ALDH1A1 K353Ac（Panel A），并使 ALDH1A1 酶活下降 **50%**（Panel B）。
- **Panel C（敲低 PCAF 激活酶活）**：两条独立 `siPCAF` 显著降低 K353Ac，同时使 ALDH1A1 相对酶活提升至约 **1.4–1.5 倍**。
- **Panel D–E（HEPG2 内源双向验证）**：剂量递增过表达 FLAG-PCAF 呈剂量依赖性升高内源 K353Ac（Panel D）；`siPCAF` 敲低大幅削减内源 K353Ac（Panel E），且均不改变总 ALDH1A1 蛋白量。
- **Panel F–G（物理结合）**：HEK293T 外源 co-IP（Panel F）与 HEPG2 内源 co-IP（Panel G）证实 PCAF 与 ALDH1A1 在细胞内直接结合。

---

### 3.3 Figure 4 & Figure 5：BCSC 亚群的低 K353Ac 特征与干性自我更新因果证明

![zhao2014b_fig4](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig4.webp)

**Figure 4（高干性 ALDH1⁺ 乳腺癌细胞普遍呈低 K353Ac / 高 SIRT2 特征）逐 Panel 解析**：
- **Panel A–C（MDA-MB-468 细胞系分选）**：利用 [[ALDEFLUOR流式分选|ALDEFLUOR Assay]]（以 50 mM DEAB 设门，阴性对照仅 0.11%）测得 MDA-MB-468 中 ALDH1⁺ 细胞占比 **14.98%**（与既往报道一致）。分选荧光最高的 Top 10%（ALDH1⁺）与最低的 Bottom 10%（ALDH1⁻）：ALDH1⁺ 组微球形成数暴增（约 224 vs 32 / 10,000 细胞，*P* = 0.0002，Panel B）。Western Blot（Panel C）揭示了极其精妙的**双重增幅机制**：ALDH1⁺ 细胞不仅总 ALDH1A1 蛋白表达升高，其 **K353Ac / ALDH1A1 相对比值更骤降 81%（1.0 → 0.19）**，且伴随 **SIRT2 表达上调**与 **PCAF 表达下调**！MCF-7 细胞系亦复现相同趋势（Suppl Fig 4）。
- **Panel D–F（临床新鲜原代乳腺癌组织验证）**：在原代乳腺癌细胞中，ALDH1⁺ 亚群占比约 **3.59%**（DEAB 对照 0.1%，Panel D）。分选 Top 3%（ALDH1⁺）vs Bottom 10%（ALDH1⁻）后，ALDH1⁺ 细胞微球形成能力显著增强（约 78 vs 15 / 10,000 细胞，Panel E），且 **SIRT2 蛋白明显上调**、**相对 K353Ac / ALDH1A1 下降 77%（1.0 → 0.23，Panel F）**。

![zhao2014b_fig5](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig5.webp)

**Figure 5（ALDH1A1 K353 乙酰化/突变直接抑制 ALDH1⁺ 亚群与连续 3 代自我更新）逐 Panel 解析**：
- **Panel A–B（内源敲低确立必需性）**：在 MDA-MB-468 中稳定敲低 `shALDH1A1` 后，ALDH1⁺ 细胞比例下降 **>80%**（Panel A），微球形成数骤降 **>90%**（从 ~78 降至 ~8 / 10,000 细胞，Panel B），证明 ALDH1A1 是维持该细胞系 BCSC 干性的核心必需酶。
- **Panel C–D（耐 shRNA 回补与连续 3 代微球传代）**：在敲低背景中以同等蛋白表达水平回补耐 shRNA 的 WT、K353R 或 K353Q。结果显示，与回补 WT 相比，K353R 与 K353Q 细胞的 ALDH1⁺ 亚群比例分别降至约 **46%** 与 **28%**（Panel C）；在最严苛的连续 **3 代乳腺微球传代（1st → 2nd → 3rd）**实验中，WT 组持续保持高微球数（~74 → ~53 → ~40），而 K353R 与 K353Q 在第 1 代即暴跌至 ~12–16，至第 3 代几乎枯竭（K353Q 接近 0，Panel D），确证低酶活突变体无法维持干细胞自我更新。
- **Panel E（SIRT2 药理抑制削减原代 BCSC）**：用 SIRT2 抑制剂 **AGK2** 处理人原代乳腺癌细胞，ALDH1⁺ 亚群呈现显著的时间与剂量依赖性下降：5 μM 4 h（~0.95）→ 5 μM 8 h（~0.64）→ **10 μM 8 h（~0.47，降幅 >50%）**。

---

### 3.4 Figure 6 & Figure 7：NOTCH–SIRT2 信号轴及其与 ALDH1A1 K353 的遗传上位性

![zhao2014b_fig6](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig6.webp)

**Figure 6（NOTCH 信号通过上调 SIRT2 驱动 ALDH1A1 K353 去乙酰化激活）逐 Panel 解析**：
- **Panel A–C（HEK293T 双向扰动与酶活偶联）**：
  - **DAPT 抑制（5 μM, 24 h，Panel A）**：NICD1 切割受阻 → **SIRT2 蛋白下调**（而 PCAF 无变化）→ K353Ac 升高 → ALDH1A1 酶活下降约 **47%**。
  - **DLL4 激活（5 nM, 24 h，Panel B）**：激活 NOTCH 信号 → **SIRT2 蛋白上调** → K353Ac 下降 → ALDH1A1 酶活上升约 **48%**。
  - **NICD1 过表达（Panel C）**：直接转染激活态胞内段 FLAG-NICD1 → 强力诱导 SIRT2 表达 → K353Ac 显著降低 → ALDH1A1 酶活飙升至约 **1.62 倍**。
- **Panel D–E（MDA-MB-468 与原代乳腺癌内源动力学）**：
  - **DAPT（20 μM，12/24/48 h，Panel D）**：在 MDA-MB-468 和原代乳腺癌细胞中均呈时间依赖性降低 NICD1 与 SIRT2 蛋白，同步升高内源 K353Ac（PCAF 与总 ALDH1A1 保持稳定）。
  - **DLL4（10 nM，24/48 h，Panel E）**：同步上调 NICD1 与 SIRT2 蛋白，强力降低内源 K353Ac。
- **关键机制限定（Suppl Fig 6D–E）**：qRT-PCR 证实 NOTCH 信号在转录水平上调 *SIRT2* mRNA；但作者对经典 NOTCH 下游转录因子 **HES1、HEY1、HEY2** 进行 ChIP-PCR（MCF-7 细胞）后，**未检测到三者与 *SIRT2* 启动子的显著结合**，因此作者严谨地将此定义为 **NOTCH 对 SIRT2 的间接转录诱导机制**。

![zhao2014b_fig7](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig7.webp)

**Figure 7（NOTCH 调控体内外 BCSC 干性必需依赖 ALDH1A1 K353 位点）逐 Panel 解析**：
- **Panel A–D（体外双向调控 BCSC）**：在 MDA-MB-468 中，**20 μM DAPT** 使 ALDH1⁺ 亚群暴跌近 **90%**（Panel A），并在连续 3 代微球中逐代清空（第 3 代几乎为 0，Panel B）；反之，**10 nM DLL4** 使 ALDH1⁺ 亚群扩增至 **1.72 倍**（Panel C），并显著提升 1st–3rd 代微球形成数（Panel D）。
- **Panel E（体内 DAPT 瘤内给药验证）**：将 $10^4$ 个 MDA-MB-468 细胞接种至 NOD/SCID 小鼠乳腺脂肪垫，每周瘤内注射 **DAPT 20 mg/kg/只** 持续 6 周。取瘤消化成单细胞悬液检测发现，DAPT 组（3 只独立荷瘤鼠）与对照组相比，**ALDH1⁺ 细胞比例断崖式下跌（降至 ~4%–23%）**，同时肿瘤组织内源 **K353Ac 信号显著飙升**，在活体层面闭环验证了 NOTCH→K353Ac 轴。
- **Panel F（遗传上位性 Epistasis 终极锁定）**：对比回补 WT、K353R、K353Q 的 MDA-MB-468 细胞对 DLL4（10 nM）和 DAPT（20 μM）的响应：
  - **KD + WT 组**：微球数对 NOTCH 高度双向敏感（对照 ~106 → DLL4 飙升至 ~146；DAPT 骤降至 ~32）。
  - **KD + K353R 与 KD + K353Q 组**：基础微球数已处于低位（~30 与 ~42），且**对 DLL4 激活与 DAPT 抑制均呈现明显钝化（blunted response，仅在 24–36 间微幅波动）**。这强有力证明：NOTCH 促进 BCSC 自我更新的效应，至少在很大程度上必须通过 ALDH1A1 K353 去乙酰化来执行。

![zhao2014b_illust3_aldefluor_and_genetic_epistasis](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_illust3_aldefluor_and_genetic_epistasis.webp)

> [!tip] 原理插图导读（图解 3：ALDEFLUOR 活细胞分选机制与遗传上位性因果锁定）
> - **左侧（ALDEFLUOR 原理）**：揭示为何该实验能精准捕获“高酶活”而非仅仅“高表达”的细胞——电中性荧光底物 BAAA 自由扩散入胞后，只有被去乙酰化激活的 ALDH1A1 氧化为带负电的 BAA⁻，才会因无法外排而在胞内富集并发出 FITC 强荧光。
> - **右侧（Epistasis 矩阵）**：直观对比了 WT 与 K353R/Q 突变体在 DLL4/DAPT 扰动下的响应幅度差异（Δ=114 vs 钝化平台期），同时指出残留的 ~24–42 个本底微球提示非 ALDH1A1 依赖的旁路干性机制依然存在。

---

### 3.5 Figure 8 与 Table 1–2：正位极限稀释致瘤评估与 SIRT2 悖论辨析

![zhao2014b_fig8](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_fig8.webp)

**Figure 8 逐 Panel 与 Table 1–2 定量精讲**：
- **Panel A（体外增殖曲线）**：在 8 天增殖计数中（起始 $1\times 10^5$ 细胞），`KD + ALDH1A1^K353Q` 的细胞扩增速率明显慢于 `KD + ALDH1A1^WT`（第 8 天约 $13\times 10^5$ vs $28\times 10^5$），提示 K353 乙酰化亦抑制整体乳腺癌细胞群体增殖。
- **Panel B & Table 1（正位极限稀释移植瘤与 TIC 频率）**：在 5–6 周龄雌性 NOD/SCID 小鼠左右两侧乳腺脂肪垫**配对注射** `KD+WT` 与 `KD+K353Q` MDA-MB-468 细胞（6 个细胞数梯度：$5\times 10^5$ 至 $40$ 细胞/侧），第 3 周评估成瘤率并用 L-Calc 软件计算[[肿瘤起始细胞频率|TIC Frequency]]：

| 接种细胞数 / 侧 | KD + ALDH1A1^WT（W3 成瘤率） | KD + ALDH1A1^K353Q（W3 成瘤率） | 第 7 周平均瘤径 WT vs K353Q (mm) | 瘤径 *P* 值 |
| :---: | :---: | :---: | :---: | :---: |
| **$5 \times 10^5$** | 9 / 9 (100%) | 9 / 9 (100%) | $3.995 \pm 0.459$ vs $3.520 \pm 0.509$ | `0.037` |
| **$5 \times 10^4$** | 9 / 9 (100%) | 9 / 9 (100%) | $3.777 \pm 0.169$ vs $3.000 \pm 0.276$ | `< 0.001` |
| **$5 \times 10^3$** | **8 / 9 (89%)** | **4 / 9 (44%)** | $4.077 \pm 0.864$ vs $2.835 \pm 0.274$ | `< 0.001` |
| **$1 \times 10^3$** | **10 / 12 (83%)** | **2 / 12 (17%)** | 原文未报告 | — |
| **$200$** | **5 / 12 (42%)** | **0 / 12 (0%)** | 原文未报告 | — |
| **$40$** | 0 / 5 (0%) | 0 / 5 (0%) | 原文未报告 | — |

  - **核心定量跃迁**：K353Q 模拟乙酰化使体内 **TIC 频率暴跌约 9.0 倍**（**1:868 [~0.115%] → 1:7,796 [~0.013%]，*P* = 0.0001**），在 200 细胞严苛极限剂量下成瘤能力彻底清零（5/12 → 0/12）。
- **Panel C & Table 2（肿瘤生长动力学与终末瘤重）**：在 $5\times 10^3$ 细胞接种组中，从第 4 周至第 7 周 K353Q 组瘤径持续显著小于 WT 组（W4 *P*<0.001，W5 *P*=0.05，W6 *P*<0.001，W7 *P*<0.001）；第 7 周解剖称重亦证实所有高/中剂量组 K353Q 瘤重均显著下降（Suppl Fig 7A & Suppl Table 2），且回补的 WT 与 K353Q 蛋白表达量严格一致（Suppl Fig 7B）。
- **Panel D（作者总结模型图）**：清晰勾勒出“DLL4 → NOTCH →（DAPT 阻断）→ NICD →（虚线间接诱导）→ SIRT2 → 去乙酰化激活 ALDH1A1（拮抗 PCAF）→ 自我更新 → 肿瘤发生与生长”的核心机制。

![zhao2014b_illust4_limiting_dilution_and_sirt2_paradox](../attachments/Zotero/zhaoNOTCHinducedAldehydeDehydrogenase2014/zhao2014b_illust4_limiting_dilution_and_sirt2_paradox.webp)

> [!tip] 原理插图导读（图解 4：极限稀释致瘤定量与 SIRT2“情境依赖性双重角色”）
> - **左侧**：完整呈现了配对正位移植瘤中 TIC 频率（9 倍差值）与低剂量成瘤断崖，说明只有在 $1\times 10^3$ 和 $200$ 细胞这类限制性稀释梯度下，才能真正剥离普通增殖效应、直接度量 BCSC 的肿瘤起始潜能。
> - **右侧**：系统辨析了 Discussion 中极具学术深度的 **SIRT2 悖论**——为何 Kim et al. (2011, *Cancer Cell*) 报道 *Sirt2*⁻/⁻ 小鼠会因 APC/C 失调、基因组不稳定而自发乳腺肿瘤（抑癌），而本研究中 SIRT2 却通过激活 ALDH1A1 促进人乳腺癌 BCSC 干性（促癌）？核心在于**底物主导的细胞情境依赖性**（类似 SHP2 与 PAR3）：正常上皮细胞中 SIRT2 守护有丝分裂基因组稳定，而在已恶性转化、NOTCH 亢进的 BCSC 中，SIRT2 的主导效应转为激活代谢引擎 ALDH1A1。

---

## 四、批判性学术评价、信号-代谢决策流与局限性

### 4.1 审稿人视角：核心贡献与研究边界

```mermaid
flowchart LR
    subgraph S1["已确立的严谨因果链"]
        direction TB
        M1["NOTCH激活 (DLL4/NICD1)"] --> M2["SIRT2 mRNA与蛋白↑<br>(间接转录调控)"]
        M2 --> M3["ALDH1A1 K353去乙酰化<br>(拮抗PCAF, 活性↑)"]
        M3 --> M4["BCSC自我更新↑ & TIC↑9倍<br>(体外3代微球 + 正位移植瘤)"]
    end
    subgraph S2["尚未阐明的机制缺口与转化挑战"]
        direction TB
        G1["中间转录因子未知<br>(HES1/HEY1/HEY2 ChIP阴性)"]
        G2["下游直接干性代谢物未知<br>(RA/RAR信号 vs 醛/ROS解毒?)"]
        G3["临床队列深度不足<br>(缺乏大样本K353Ac预后生存分析)"]
        G4["靶向SIRT2的选择性风险<br>(抑癌APC/C轴 vs 促癌ALDH1A1轴)"]
    end
    S1 -. "未来研究突破口" .-> S2
```

**优势与里程碑价值**：
1. **生化学严谨度典范**：不仅制备了高特异性的位点抗体 $\alpha$-K353Ac 并做足肝组织肽段竞争对照，更在遭遇 K353R/Q 双失活陷阱时果断引入**三质粒遗传密码子扩展**制备 100% 均一 K353Ac 重组蛋白，彻底封堵了审稿人对点突变构象伪影的质疑。
2. **多维度闭环验证**：从 HEK293T/HEPG2 生化机制 → MDA-MB-468/MCF-7 细胞系 → 临床新鲜原代乳腺癌组织 → 体外连续 3 代微球与遗传上位性（Epistasis）→ 体内 DAPT 瘤内给药与 6 梯度极限稀释配对正位移植瘤，逻辑严丝合缝。

**客观局限性与未解之谜**：
1. **ALDH1A1 活性如何精确执行“干性程序”尚未展开**：作者在 Discussion 坦承 ALDH1A1 维持 CSC 的精确下游机制尚未完全明晰——究竟是依赖视黄酸（RA）/RAR-RXR 转录轴，还是依赖清除脂质过氧化有毒醛类（如 4-HNE）与 ROS 解毒保护干细胞免于氧化应激，原文未做进一步代谢组或 RA 回补实验。
2. **NOTCH 间接激活 *SIRT2* 的中间环节缺失**：ChIP-PCR 排除了经典靶因子 HES1、HEY1、HEY2 直接结合 *SIRT2* 启动子，真正的中间转录因子或表观遗传桥梁仍待发掘。
3. **临床队列与分型覆盖有限**：虽然纳入了新鲜人原代乳腺癌组织进行 ALDEFLUOR 分选与 AGK2 干预，但未开展大样本乳腺癌组织芯片（TMA）的 $\alpha$-K353Ac 免疫组化染色，也未分析 K353Ac 水平与三阴性乳腺癌（TNBC）亚型、化疗耐药或患者总生存期（OS）的临床相关性，亦未联合检测 CD44⁺/CD24⁻ 表面标志物亚群与 ALDH1⁺ 亚群的重叠关系。
4. **K353R 未纳入体内移植瘤对比**：由于 K353R 在体外已表现为失活突变体（仅 40% 活性），作者体内极限稀释实验仅对比了 WT 与 K353Q，因此无法在体内测试“持续去乙酰化激活态”的功能获得（Gain-of-Function）表型。

---

## 五、高阶自测题（点击折叠块核对解析）

### 自测题 1：为什么在 Zhao et al. (2014) 中，K353R 突变体不能作为“模拟去乙酰化激活态”的阳性对照？作者采用了什么方法解决这一困境？

> [!success]- 点击展开参考答案与解析
> 1. **K353R 的“双失活”表型**：虽然精氨酸（R）与未乙酰化的赖氨酸（K）一样携带正电荷，但实验表明 `ALDH1A1^K353R` 的基础酶活性仅剩 WT 的 **40%**（甚至略低于模拟乙酰化的 `K353Q` 的 **50%**），且同样丧失对 NAM 的敏感性、无法支持 MDA-MB-468 的 ALDH1⁺ 亚群与 3 代微球自我更新（Fig 1H、Fig 5C–D）。这说明 K353 赖氨酸侧链本身精确的几何构象与微环境互作对酶催化不可或缺，R 取代引入的胍基空间位阻同样破坏了催化中心。
> 2. **破局方法**：作者采用**三质粒遗传密码子扩展技术**（*Methanosarcina barkeri* AcKRS/$\text{tRNA}_{\text{CUA}}$ 正交系统），在 *E. coli* 中将 K353 密码子突变为琥珀终止密码子 UAG，并在诱导时加入 2 mM Nε-乙酰赖氨酸和 20 mM NAM，直接合成 **100% 均一 K353Ac 重组蛋白**，证实真实 K353 乙酰化几乎**完全清零** ALDH1A1 酶活（Fig 1I），从根本上排除了点突变构象伪影。

### 自测题 2：在 ALDH1⁺ 乳腺癌干细胞中，细胞是如何同时在“蛋白量”和“修饰态”两个维度上放大 ALDH1A1 催化输出的？

> [!success]- 点击展开参考答案与解析
> 根据 Fig 4C（MDA-MB-468）和 Fig 4F（原代乳腺癌组织）的 Western Blot 结果，与 ALDH1⁻ 细胞相比，ALDH1⁺ 细胞存在**双重增幅门控**：
> 1. **蛋白表达量上调**：总 ALDH1A1 蛋白水平显著升高；
> 2. **比活性跃升（去乙酰化驱动）**：在按总 ALDH1A1 蛋白量归一化后，相对 K353Ac/ALDH1A1 比值在 MDA-MB-468 中下降 **81%**（1.0 → 0.19），在人原代乳腺癌中下降 **77%**（1.0 → 0.23）。其背后的酶谱重塑是**去乙酰化酶 SIRT2 表达显著上调**，同时（在细胞系中）**乙酰转移酶 PCAF 表达下调**。

### 自测题 3：请解释 Figure 7F 遗传上位性（Epistasis）实验的设计逻辑：为何该实验能证明 ALDH1A1 K353 位于 NOTCH 信号下游，同时又提示 NOTCH 还有其他并行通路？

> [!success]- 点击展开参考答案与解析
> 1. **实验逻辑**：在敲低内源 ALDH1A1 的 MDA-MB-468 中分别回补 WT、K353R 或 K353Q，再用 NOTCH 激活剂 DLL4（10 nM）或抑制剂 DAPT（20 μM）处理。结果显示 WT 组对 DLL4（微球数 ~106 → ~146）和 DAPT（~106 → ~32）双向高度敏感；而当 K353 位点被突变为不可调控的 K353R/Q 后，DLL4 无法再提升微球数，DAPT 也无法再进一步显著压低微球数。这在遗传学上构成典型的**上位性阻断**，证明 NOTCH 促进 BCSC 自我更新必需依赖 ALDH1A1 K353 去乙酰化。
> 2. **并行通路提示**：即便在 K353R/Q 突变组中，细胞仍保留了约 24–42 个/10,000 细胞的本底微球形成能力，说明除了 NOTCH–SIRT2–ALDH1A1 代谢轴外，NOTCH 的经典转录靶基因及其他干性通路仍在独立贡献一部分基础自我更新能力。

### 自测题 4：如何调和 Kim et al. (2011)“SIRT2 是乳腺癌抑癌基因”与 Zhao et al. (2014)“SIRT2 促进乳腺癌干细胞”这两个看似矛盾的结论？这对靶向 SIRT2 药物开发有何警示？

> [!success]- 点击展开参考答案与解析
> 1. **情境依赖的底物主导原则**：SIRT2 拥有众多生理底物，其净生物学效应取决于特定细胞状态下占据主导地位的下游底物（类似于 SHP2 与 PAR3）。在正常乳腺上皮细胞中，SIRT2 通过去乙酰化调控 **APC/C 复合物**维持有丝分裂期基因组稳定性，缺失会导致染色体不稳定与自发肿瘤（Kim et al., 2011）；而在已经恶性转化、NOTCH 信号亢进的 **BCSC 亚群**中，SIRT2 的主导促癌底物切换为 **ALDH1A1（K353）**，通过解除乙酰化制动来维持干细胞自我更新与致瘤潜能（Zhao et al., 2014）。
> 2. **药物开发警示**：全身性长期使用广谱 SIRT2 抑制剂（如 AGK2 类化合物）虽然有望耗竭 ALDH1⁺ BCSC，但可能干扰正常组织中 SIRT2–APC/C 基因组稳态保护轴，带来继发基因组不稳定风险；因此更优策略可能是精准阻断 **SIRT2–ALDH1A1 蛋白互作界面**，或联合靶向肿瘤微环境特异激活的 **NOTCH 信号轴**。

### 自测题 5：在 NOD/SCID 小鼠极限稀释移植瘤实验（Table 1 & Table 2）中，为何必须同时设置从 $5\times 10^5$ 到 $40$ 细胞的 6 个梯度，而不能只注射 $5\times 10^5$ 细胞？

> [!success]- 点击展开参考答案与解析
> 1. **区分“群体增殖”与“肿瘤起始干性（TIC）”**：在高剂量（$5\times 10^5$ 与 $5\times 10^4$ 细胞）下，即便 K353Q 组的干性严重受损，其包含的绝对干细胞总数仍超过成瘤阈值，因此两组在第 3 周均表现为 100%（9/9）成瘤，只能看出第 7 周肿瘤体积与瘤重的差异（反映生长速率）。
> 2. **暴露干性频率断崖**：只有在低剂量限制性稀释梯度（$5\times 10^3$、$1\times 10^3$、$200$ 细胞）下，单个移植位点内是否含有至少 1 个真正具备肿瘤起始能力的 BCSC 才成为成瘤瓶颈——此时 K353Q 组成瘤率断崖式下跌（$1\times 10^3$：83% → 17%；$200$ 细胞：42% → 0%），使 L-Calc 得以精确量化出 **9 倍的 TIC 频率差距（1:868 vs 1:7,796，*P* = 0.0001）**。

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
