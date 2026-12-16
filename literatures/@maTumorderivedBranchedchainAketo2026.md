---
title: Tumor-derived branched-chain α-keto acids activate Notch signaling in tumor-associated macrophages to limit immunity
tags:
- Literature/TumorMetabolism
- tumor-metabolism/bcaa-bcka
- tumor-immunology/tam-reprogramming
- signaling/notch2-idr
- literature-note/nature-immunology
authors:
- Qi-Xiang Ma
- Ru Zhao
- Jiang-Xue Han
- Wen-Ying Zhu
- Mi-Die Xu
- Xiao-Yan Zhang
- Guo-Quan Yan
- Wen-Yu Wen
- Guang-Chun Han
- Min Luo
- Miao Yin
- Jin-Tao Li
- Qun-Ying Lei
journal: Nature immunology
year: 2026
doi: 10.1038/s41590-026-02484-9
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: maTumorderivedBranchedchainAketo2026
zotero-key: QKMLU4SI
zotero_uri: zotero://select/library/items/QKMLU4SI
published: '2026'
---

# Tumor-derived branched-chain α-keto acids activate Notch signaling in tumor-associated macrophages to limit immunity

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/QKMLU4SI)
> - **PDF 附件**：[Ma et al. - 2026 - Tumor-derived branched-chain α-keto acids activate Notch signaling in tumor-associated macrophages t.pdf](zotero://open-pdf/library/items/WBLEHHH8)
> - **Citekey**：`@maTumorderivedBranchedchainAketo2026`

---

> [!abstract] 文献元数据与核心范式突破
> - **英文原题**：*Tumor-derived branched-chain α-keto acids activate Notch signaling in tumor-associated macrophages to limit immunity*
> - **期刊与卷期**：*Nature Immunology*, Vol. 27, June 2026, pp. 1169–1183（2025-09-16 投稿，2026-03-04 接收，2026-04-14 在线发表；DOI: `10.1038/s41590-026-02484-9`）
> - **核心作者团队**：马启祥（Qi-Xiang Ma）、赵茹（Ru Zhao）为共同第一作者；尹淼（Miao Yin）、李进涛（Jin-Tao Li）、雷群英（Qun-Ying Lei）为共同通讯作者（复旦大学附属肿瘤医院、生物医学研究院、基础医学院及新基石科学实验室）
> - **核心范式突破** ⭐：首次确立了[[支链α-酮酸|Branched-chain α-keto acids (BCKAs)]]作为**肿瘤微环境（TME）胞外免疫抑制信号代谢物**的直接分子受体机制——肿瘤细胞通过胞质[[支链氨基酸转氨酶1|BCAT1]]而非线粒体[[支链氨基酸转氨酶2|BCAT2]]将支链氨基酸转化为 BCKAs 并主动外排；[[肿瘤相关巨噬细胞|Tumor-associated macrophages (TAMs)]]经单羧酸转运蛋白[[单羧酸转运蛋白1|SLC16A1 (MCT1)]]摄取 BCKAs 后不将其氧化分解，而是由 **KIC/KMV 直接结合切割活化态 [[NICD2|Notch2 intracellular domain (NICD2)]] 的固有无序 [[PEST结构域|PEST domain]]（核心锚点 W2427，协同 C-端 5A 构象支架）**，空间屏蔽 E3 泛素连接酶 [[FBXW7|SCF^FBXW7]] 对降解子 `TPSPESPD` 的识别，从而稳定 NICD2、重编程 TAMs 走向免疫抑制表型并驱动 CD8⁺ T 细胞耗竭与抗 PD-1 治疗耐药。

## 一、研究背景、科学问题与核心生化逻辑

### 1.1 肿瘤支链氨基酸代谢的未解之谜：从营养燃料到信号代谢物

[[支链氨基酸|Branched-chain amino acids (BCAAs)]]（包括亮氨酸 Leu、异亮氨酸 Ile 和缬氨酸 Val）是人体必需氨基酸，在肿瘤代谢中长期被视为两类经典功能载体：其一是为肿瘤细胞生物合成提供碳源与氮源（如雷群英团队前期证实线粒体 BCAT2 促进胰腺导管腺癌核苷酸合成，而胞质 BCAT1 功能获得性突变 E61A 通过 RhoC 促进胃癌迁移）；其二是作为经典营养感应信号激活[[雷帕霉素靶蛋白复合物1|mTORC1]]通路。

在细胞内，BCAAs 首先在[[支链氨基酸转氨酶|Branched-chain amino acid aminotransferases (BCATs)]]催化下发生可逆转氨反应，将氨基转移至[[α-酮戊二酸|α-ketoglutarate (α-KG)]]生成谷氨酸（Glu）及对应的三种支链 α-酮酸（BCKAs）：亮氨酸对应[[α-酮异己酸|α-ketoisocaproate (KIC)]]，异亮氨酸对应[[α-酮-β-甲基戊酸|α-ketomethylvalerate (KMV)]]，缬氨酸对应[[α-酮异戊酸|α-ketoisovalerate (KIV)]]。随后，线粒体中的[[支链α-酮酸脱氢酶复合体|Branched-chain α-ketoacid dehydrogenase (BCKDH) complex]]催化 BCKAs 发生不可逆氧化脱羧，最终进入[[三羧酸循环|Tricarboxylic acid (TCA) cycle]]：

$$\text{BCAA (Leu / Ile / Val)} + \alpha\text{-KG} \xrightleftharpoons[\text{PLP}]{\text{BCAT1 (胞质) / BCAT2 (线粒体)}} \text{BCKA (KIC / KMV / KIV)} + \text{Glu}$$

$$\text{BCKA} + \text{CoA-SH} + \text{NAD}^+ \xrightarrow{\text{BCKDH 复合体 (含 BCKDHA)}} \text{支链酰基-CoA} + \text{CO}_2 + \text{NADH} + \text{H}^+ \longrightarrow \text{Acetyl-CoA / Succinyl-CoA} \to \text{TCA 循环}$$

`[背景补充]` 既往肿瘤代谢研究已知，KRAS 突变驱动的肺癌等实体瘤呈现高度活跃的 BCAA 摄取与分解代谢，且 BCAT1 与 BCAT2 在多种恶性肿瘤中高表达并与不良预后相关。然而，一个长期悬而未决的核心问题是：**胞质型 BCAT1 与线粒体型 BCAT2 催化完全相同的化学反应，二者在肿瘤演进中为何不可相互代偿？肿瘤大量生成的 BCKAs 究竟仅是线粒体燃料，还是能够外排至[[肿瘤微环境|Tumor microenvironment (TME)]]作为跨细胞“信号代谢物（signaling metabolites）”重塑免疫微环境？**

### 1.2 核心科学假设与研究逻辑闭环

作者团队围绕上述问题构建了严密的五层递进论证链条：
1. **亚型分工解耦**：利用原发肺癌基因工程模型与免疫缺陷小鼠对照，区分胞质 BCAT1（免疫微环境调控）与线粒体 BCAT2（细胞内在供能）的本质差异；
2. **微环境代谢物定位**：提取小鼠与临床肺癌[[肿瘤间质液|Tumor interstitial fluid (TIF)]]进行 LC–MS 绝对定量，并用饮水补给与低 BCAA 饮食建立 BCKA 与 TAM 浸润的体内因果关系；
3. **跨细胞转运解析**：利用 `[13C]Leu` 同位素示踪与巨噬细胞代谢库 CRISPR 筛选，锁定肿瘤高耗 BCAA 外排 BCKA、TAM 经 SLC16A1 摄取且“只收不烧”的代谢特征；
4. **直接分子受体鉴定**：利用全基因组 CRISPR 筛选结合等温热聚集蛋白质组（iTSA）、ITC 及丙氨酸扫描，揭示 NICD2-PEST 结构域 W2427 位点直接结合 KIC/KMV 并屏蔽 FBXW7 降解的原子级机制；
5. **体内精准解偶联验证**：构建巨噬细胞特异性条件点突变 `Lyz2-Cre;Notch2^W2427A` 小鼠，在完整保留经典配体激活 Notch2 活性的前提下，彻底消除 BCKA 驱动的免疫抑制与促瘤效应。

```mermaid
flowchart LR
    A["肿瘤细胞 (KRAS突变 / SLC7A5高表达)"] --> B["胞质 BCAT1 (T333活性位点)"]
    A --> C["线粒体 BCAT2 (含MTS)"]
    B --> D["胞质 BCKA 池 (KIC/KMV/KIV)"]
    C --> E["线粒体 BCKA -> BCKDH -> TCA/OCR"]
    D -->|"主动外排至 TIF"| F["微环境高浓度 BCKAs (47–84 uM)"]
    F -->|"经 SLC16A1 (MCT1) 摄取"| G["TAM (BCAT1/2低, BCKDHA低)"]
    G -->|"KIC/KMV 结合 NICD2-W2427 (KD=55 uM)"| H["屏蔽 SCF-FBXW7 降解子 TPSPESPD"]
    H --> I["NICD2 稳定累积 -> Hes1/Hey1 与 M2 转录程序"]
    I --> J["TAM 吞噬受损 + PD-L1/IL-10/TGF-b1 上调"]
    J --> K["CD8+ T 细胞耗竭 (PD-1+Tim-3+) 与抗 PD-1 耐药"]
```

---

## 二、亚细胞区室化分工：BCAT1 塑造免疫微环境，BCAT2 维持肿瘤内在供能

### 2.1 原发肺癌先导编辑模型（KP / KPB1 / KPB2）的巧妙构建

在构建原发肺癌遗传模型时，作者遇到一个经典的遗传学障碍：小鼠 *Kras* 与 *Bcat1* 基因在 **12 号染色体上紧密连锁**，常规杂交极难获得同时携带 `Kras^LSL-G12D` 与 `Bcat1^fl/fl` 的双等位基因小鼠。作者巧妙采用气管内递送编码 Cre 重组酶与 `Kras^G12D` [[先导编辑|Prime editing (PE)]]元件的腺病毒策略，感染 `Trp53^fl/fl`、`Trp53^fl/fl;Bcat1^fl/fl` 与 `Trp53^fl/fl;Bcat2^fl/fl` 小鼠，成功构建出三组原发肺癌模型：**KP**（`Trp53^KO;Kras^G12D`）、**KPB1**（`Trp53^KO;Kras^G12D;Bcat1^KO`）与 **KPB2**（`Trp53^KO;Kras^G12D;Bcat2^KO`）。

![ma2026_fig1](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig1.webp)

组织学定量（Fig. 1a–b）表明，敲除 *Bcat1* 或 *Bcat2* 均显著降低肺肿瘤面积（KP 约 40%，KPB1 降至约 16%，$P = 0.0003$；KPB2 降至约 23%，$P = 0.0346$）并显著延长荷瘤小鼠生存期（KPB1 vs KP $P = 0.0001$；KPB2 vs KP $P = 0.0474$，$n = 10$）。在皮下移植模型（结肠腺癌 MC38、Lewis 肺癌 LLC、黑色素瘤 B16-F10）中也复现了相同的抑瘤表型（Extended Data Fig. 1g–h）。

然而，后续转录组与免疫缺陷对照实验揭示了两者截然不同的深层机制：
- **转录组分化（Fig. 1c–d）**：KPB1 肿瘤相比 KP 的差异基因高度富集于**白细胞活化、炎症反应、白细胞迁移、IL-6 产生、吞噬体成熟及干扰素-β 响应**等免疫通路；而 KPB2 肿瘤主要富集于细胞外基质（ECM）、血管发育、低氧响应等非免疫通路。
- **体外与免疫缺陷解耦（Extended Data Fig. 1k–n）**：==*Bcat1* 敲除既不影响 LLC/MC38/B16 细胞在培养基中的体外增殖，在缺乏成熟免疫系统的 **NOD-SCID 小鼠**中也完全丧失抑瘤效应==；相反，*Bcat2* 敲除显著抑制体外细胞增殖、大幅降低肿瘤细胞线粒体耗氧率（OCR，Extended Data Fig. 4o），且在 NOD-SCID 小鼠中依然显著抑瘤。
- **免疫图谱重塑（Fig. 1e–g）**：MC38 全瘤单细胞测序（scRNA-seq，12 个细胞亚群）显示，*Bcat1*-KO 肿瘤中**巨噬细胞比例显著下降**（约 9% → 5%，$P = 0.0055$），伴随 CD8⁺ T 细胞（$P = 0.0201$）与 NK 细胞（$P = 0.0050$）显著增加；且巨噬细胞中抗原提呈相关抑瘤基因显著上调，CD8⁺ T 细胞活化基因富集。在原发 KPB1 肺癌多重免疫荧光中（Fig. 1g），CD3⁺ T、CD20⁺ B、CD11c⁺ DC、Ly6G⁺ 中性粒细胞与 NK1.1⁺ NK 细胞比例无统计学差异，==唯有 **F4/80⁺ TAMs** 呈现高度一致且极显著的下降（$P < 0.0001$）==。

### 2.2 亚细胞定位决定代谢物外排命运：嵌合体定位互换实验

为何催化相同转氨反应的 BCAT1 与 BCAT2 具有如此迥异的微环境效应？作者通过**亚细胞组分分离 + BCKA 定量**（Extended Data Fig. 4k–n）与**定位序列互换嵌合体实验**（Extended Data Fig. 4p–q）给出了教科书级的证明：
- 尽管**线粒体 BCKAs 占肿瘤细胞胞内 BCKA 总量的绝大部分**，但 *Bcat2* KO 仅降低线粒体 BCKA 池并损害细胞呼吸（OCR），几乎不改变培养基（CM）或肿瘤间质液（TIF）中的胞外 BCKA 浓度；
- 相反，*Bcat1* KO 选择性耗竭**胞质 BCKA 池**，并导致胞外 CM 与体内 TIF 中 KIC、KMV、KIV 浓度断崖式下降；
- 将 *Bcat1*/*Bcat2* 双敲除 LLC 细胞分别回补四种构型：**WT BCAT1**、去除了线粒体靶向序列的胞质化 **Cyto-BCAT2**、**WT BCAT2**、以及融合了线粒体靶向序列的 **MTS-BCAT1**。结果显示，只有定位于胞质的 WT BCAT1 与 Cyto-BCAT2 能显著恢复 CM 中 BCKAs 的分泌，而定位于线粒体的 WT BCAT2 与 MTS-BCAT1 几乎无法促进外排。

![ma2026_illust1_bcat_compartmentalization](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_illust1_bcat_compartmentalization.webp)

> [!tip] 原理插图导读（图解 1）
> 该图对比了肿瘤细胞内 **BCAT1（胞质外排轴）** 与 **BCAT2（线粒体供能轴）** 的空间区室化分工。左侧肿瘤高表达 SLC7A5 摄取 Leu/Ile/Val 后，经胞质 BCAT1（T333 活性中心）生成的 BCKA 虽非胞内总量主体，却是驱动 TIF 富集（KP 小鼠 KMV ~84 μM、KIV ~50 μM、KIC ~47 μM）的唯一主导池；底部三张卡片汇总了 `Bcat1^T333A` 酶活失活、定位嵌合体互换与低 BCAA 饮食三大核心验证证据。

| 比较维度 | 胞质 BCAT1（Cytosolic BCAT1） | 线粒体 BCAT2（Mitochondrial BCAT2） |
| :--- | :--- | :--- |
| **亚细胞定位** | 细胞质（Cytosol） | 线粒体基质（含 MTS 定位序列） |
| **胞内 BCKA 池占比** | 占胞内 BCKA 总量较小部分 | 占胞内 BCKA 总量主体 |
| **对胞外 TIF/CM BCKA 的贡献** | ⭐ **主导外排**（KO 致 TIF BCKA 骤降，$P<0.0001$） | 几乎无贡献（KO 不显著改变 TIF/CM BCKA） |
| **对肿瘤细胞体外增殖与 OCR 影响** | 无显著影响 | 显著降低肿瘤 OCR 并抑制体外增殖 |
| **NOD-SCID 免疫缺陷小鼠抑瘤效果** | **完全消失**（严格依赖宿主免疫系统） | **仍然显著抑瘤**（依赖细胞内在代谢） |
| **对 TAMs M2 极化与 T 细胞耗竭影响** | 显著驱动 CD206⁺/CD301⁺ TAM 与 PD-1⁺Tim-3⁺ T 细胞 | 无显著影响 |
| **临床 NSCLC 组织芯片 (n=80) 相关性** | 与 CD68⁺CD206⁺ TAM 显著正相关（$r=0.4776, P<0.0001$） | 与 CD68⁺CD206⁺ TAM 无显著相关 |

> [!info] 机制类比：工厂的“外贸车间”与“自备发电厂”
> 同一个肿瘤细胞内，BCAT1 与 BCAT2 就像使用相同原料（BCAAs）制造同款半成品（BCKAs）的两座车间：**线粒体 BCAT2 是“自备发电厂”**，产物就地送入紧邻的 BCKDH 锅炉燃烧发电（TCA/OCR），绝不外流；而**胞质 BCAT1 是“外贸车间”**，产物在胞质中直接装车外排至微环境（TIF），专门用于“贿赂和驯化”邻近的巨噬细胞。

---

## 三、临床队列验证、TAM 因果必要性与 BCKA 驱动的免疫抑制级联

### 3.1 临床 NSCLC 双队列与公共数据库验证

作者通过多维度临床队列确立了 BCAT1–BCKA 轴与人肺癌 TAM 浸润及预后的直接关联（Fig. 2a–c, j–k）：
1. **NSCLC 组织芯片队列（n = 80，上海 YEPCOME）**：多重免疫荧光证实肿瘤组织 BCAT1 蛋白表达显著高于配对癌旁组织（与 cProSite $n=110$ 蛋白质组数据一致）。**BCAT1（而非 BCAT2）蛋白水平与 CD68⁺CD206⁺ M2 样巨噬细胞浸润比例呈显著正相关**（$r = 0.4776, P < 0.0001$）。按表达量平分为 BCAT1^high（$n=40$）与 BCAT1^low（$n=40$）组后，高表达患者总生存期（OS）显著缩短（$P = 0.0371$，TCGA 生存分析及 CIBERSORTx/GEPIA2 亦一致）。
2. **新鲜人 NSCLC 活检 TIF 队列（n = 20，复旦大学附属肿瘤医院）**：直接离心提取新鲜肺癌组织间质液并用 LC–MS 绝对定量，测得人肺癌 TIF 中三种 BCKAs 浓度分别处于：**KMV 约 30–90 μM、KIV 约 20–50 μM、KIC 约 15–42 μM**。三者浓度均与同一肿瘤冰冻切片中 CD68⁺CD206⁺ TAM 比例显著正相关，其中 **KMV 相关性最强（$r = 0.6847, P = 0.0009$），其次为 KIV（$r = 0.6452, P = 0.0021$）与 KIC（$r = 0.4728, P = 0.0353$）**。

![ma2026_fig2](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig2.webp)

### 3.2 酶活依赖性、TAM 清除与 BCKA 饮水回补的因果闭环

为确证“BCAT1 → BCKA → TAM → 促瘤”的因果链条，作者实施了三项关键体内干预：
- **TAM 清除实验（Fig. 2d & Extended Data Fig. 3e–i）**：在 KP/KPB1 模型中每日口服 CSF1R 抑制剂 **BLZ945**（200 mg/kg），或在 MC38 皮下瘤中腹腔注射**抗 CSF1R 单抗**（200 μg，第 −2、3、6、9 天）。清除 TAMs 后，不仅肿瘤负荷大幅缩小，而且 **KP 与 KPB1 之间的瘤面积差异完全消失（$P = 0.7658$）**，确证 BCAT1 的促瘤效应完全由 TAMs 介导。
- **内源酶活失活突变（Extended Data Fig. 3j–k）**：利用先导编辑（PEmax mRNA + pegRNA 电转）在肿瘤细胞内源构建转氨酶活性失活突变 **`Bcat1^T333A`**，同样显著抑制免疫健全 C57BL/6 小鼠荷瘤生长，排除了 BCAT1 的非酶促支架功能。
- **TIF 代谢组学与 BCKA 饮水回补（Fig. 2e–i）**：非靶向与绝对定量 LC–MS 表明，KPB1 肺瘤 TIF 中仅 BCKAs 呈现最显著且一致的下调（KP vs KPB1：KMV ~84 vs ~46 μM、KIV ~50 vs ~23 μM、KIC ~47 vs ~19 μM，均 $P < 0.0001$）。在 KPB1 小鼠饮水中补充等比例 BCKA 混合物（**KIC、KMV、KIV 各 1 mg/mL**，自腺病毒诱导起持续约 13 周）后，TIF BCKA 水平恢复，==KPB1 肿瘤面积（$P < 0.0001$）与 F4/80⁺CD206⁺ TAM 浸润比例（$P = 0.0010$）被完全逆转回 KP 水平==。

### 3.3 BCKAs 重编程 TAM 代谢与功能：抑制吞噬并间接驱动 CD8⁺ T 细胞耗竭

利用抗 F4/80 磁珠从 KP 与 KPB1 肿瘤中分选原代 TAMs 进行 bulk RNA-seq（Fig. 3a–c），发现 KPB1 来源 TAMs 显著富集急性炎症、抗细菌/抗病毒防御及干扰素-β 响应通路，抑瘤/促炎基因（*Tnf*、*Nos2*、*Il1a*、*Il1b*、*Il6*）上调，而促瘤/M2 标志物（*Clec10a*、*Tgm2*、*Mrc1*、*Retnla*、*Pparg*、*Arg1*、*Chil3*、*Ear2*）下调。

在体外骨髓来源巨噬细胞（BMDMs）条件培养基（CM）体系中（Fig. 3d–g），WT LLC 细胞的 CM 富含高浓度 BCKAs（KMV ~80 μM、KIV ~68 μM、KIC ~56 μM），而 *Bcat1*-KO CM 降至约 17–24 μM（$P = 0.0008\text{–}0.0061$）。WT CM 显著诱导 BMDMs 高表达 CD206、CD301 及 *Vegf*、*Il10*、*Tgfb1*、*Cd274*（PD-L1），并经 Seahorse 检测证实显著提升**基础与最大线粒体耗氧率（OCR）**——符合 M2 样免疫抑制巨噬细胞依赖线粒体氧化磷酸化（OXPHOS）的代谢特征；*Bcat1*-KO CM 显著削弱上述效应，而外源回补 BCKAs 完全挽救（均 $P < 0.0001$）。

![ma2026_fig3](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig3.webp)

在抗肿瘤免疫效应层面，BCKAs 通过双重途径瓦解微环境免疫监视（Fig. 3i–l & Extended Data Fig. 5）：
1. **直接压制 TAM 吞噬清除能力**：在 LLC-GFP 皮下瘤体内吞噬模型中，WT 肿瘤内吞噬了 GFP 肿瘤信号的 F4/80⁺CD11b⁺ TAMs 比例仅约 **6%**（代表流式图 P3 = 8.34%）；*Bcat1*-KO 肿瘤中飙升至约 **25%**（P3 = 21.86%，$P < 0.0001$）；而饮水补给 BCKAs 后再次骤降至约 **8%**（P3 = 14.12%，$P < 0.0001$）。
2. **TAM 依赖性地驱动 CD8⁺ T 细胞耗竭与抗 PD-1 耐药**：在 LLC、MC38、B16 皮下瘤及 KP 原发肺癌中，*Bcat1*-KO 显著降低 **PD-1⁺Tim-3⁺**（及 KP 肺瘤中 PD-1⁺CD8⁺，$P = 0.0008$）耗竭 T 细胞比例、提升 CD44⁺ 效应 T 细胞，且均被 BCKA 补给逆转。关键的是，**脾脏原代 CD8⁺ T 细胞体外实验证实**：只有当 T 细胞与经肿瘤 CM 预处理的巨噬细胞共培养时，*Bcat1*-KO 组才显著提升 T 细胞 IFN-γ⁺GZB⁺ 杀伤比例（Extended Data Fig. 5e）；**若在无巨噬细胞条件下直接用含 BCKA 的 CM 处理 CD8⁺ T 细胞，则无任何显著差异（Extended Data Fig. 5f）**。在临床单细胞数据集（`EMTAB8107`）中，肿瘤 BCAT1（非 BCAT2）表达与 TAM 的 *CD274*（PD-L1）表达呈显著正相关；且在 LLC 皮下瘤中，*Bcat1*-KO 联合**抗 PD-1 单抗**（第 9 天起每 2 天腹腔注射 200 μg，共 3 次）产生深度协同抑瘤并显著延长生存期（$n = 7$，Extended Data Fig. 5h–i）。

---

## 四、跨细胞代谢传递与“只收不烧”特征：SLC16A1 (MCT1) 介导 TAM 摄取 BCKA

### 4.1 肿瘤竞争性掠夺 BCAA 与 `[13C]Leu` 同位素示踪

为什么微环境中的 BCKAs 几乎全部来自肿瘤细胞而非巨噬细胞自身？作者从转运体与代谢酶两个层面给出了完整解释（Fig. 4a–c & Extended Data Fig. 6a–d）：
- **供需不对称**：免疫印迹与 scRNA-seq 显示，巨噬细胞中 BCAT1、BCAT2 及高亲和力 BCAA 转运蛋白 **SLC7A5** 的表达均远低于肿瘤细胞。在 Transwell 非接触共培养体系中，`[13C]Leu` 示踪证实肿瘤细胞摄取亮氨酸的速率远超 BMDMs，并在 48 小时共培养后导致 BMDMs 胞内总亮氨酸水平下降。
- **跨细胞 KIC 传递实证**：用 `[13C]Leu`（M+6）标记 LLC 肿瘤细胞 12 小时后彻底洗去标记培养基、换用无标记新鲜培养基继续培养 4 小时收集 CM（此时 CM 中检测不到 `[13C]Leu_M+6`，排除了游离标记亮氨酸干扰），再用该 CM 培养 BMDMs 12 小时。LC–MS 在 BMDMs 胞内清晰检出大量肿瘤来源的 **`[13C]KIC_M+6`**（*Bcat1*-KO 组骤降，$P = 0.0020$），而 BMDMs 胞内几乎检测不到由 `[13C]KIC` 逆转氨生成的 `[13C]Leu_M+6`（Fig. 4c）。
- **低 BCAA 饮食验证**：给予 KP 与 KPB1 小鼠 **1/5× 低 BCAA 饲料**（对照为 1× AIN-93G），显著降低 TIF 中 BCKAs 浓度、缩小肺瘤面积并减少 CD206⁺F4/80⁺ TAMs；更重要的是，在低 BCAA 饮食下，KPB1 相比 KP 不再产生额外的 BCKA 下降或抑瘤获益（Extended Data Fig. 6e–h）。
- *注*：关于肿瘤细胞侧主动外排 BCKAs 至胞外的具体转运蛋白亚型，**原文未报告**（仅在 Fig. 7e 模式图中以跨膜外排通道示意）。

![ma2026_fig4](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig4.webp)

### 4.2 代谢库 CRISPR 筛选锁定 SLC16A1 (MCT1) 及骨髓移植细胞特异性验证

为了鉴定巨噬细胞摄取胞外 BCKAs 的关键转运蛋白，作者从 `Lyz2-Cre/Cas9` 小鼠分离 BMDMs，转导靶向全套代谢/溶质载体基因的慢病毒 sgRNA 文库（Addgene `#160129`，MOI ≈ 0.5，感染 $1 \times 10^8$ 细胞），经 400 μM BCKAs + CM 刺激 24 小时后，利用流式分选维持 **CD206^low** 状态的细胞进行深度测序与 MAGeCK–VISPR 分析（Fig. 4d–e）。经过两轮独立筛选，单羧酸转运蛋白 **`Slc16a1`（MCT1）** 以 RRA 评分约 $10^{-9}$ 遥遥领先（Top 5 为 *Slc16a1*、*Gpi1*、*Vdac1*、*Hk2*、*Galnt2*）。

随后的基因敲低、药理阻断与骨髓移植三级验证确立了 SLC16A1 的充分必要性：
1. **体外摄取阻断（Fig. 4f–g & Extended Data Fig. 6i–n）**：siRNA 敲低 *Slc16a1* 或使用选择性 MCT1 抑制剂 **AZD3965** 处理 BMDMs，均彻底阻断胞内 BCKAs 累积与肿瘤来源 `[13C]KIC_M+6` 的摄取（$P = 0.5063$ vs KO），并完全取消 BCKA 诱导的 CD206/CD301 上调及线粒体 OCR 升高。
2. **体内药理干预（Extended Data Fig. 7a–g）**：腺病毒诱导肺癌第 10 天起每日两次口服 **AZD3965（50 mg/kg，bid）**，显著抑制 LLC 皮下瘤与 KP 原发肺癌生长，消除 M2 样 TAM 表型及 PD-1⁺Tim-3⁺ CD8⁺ T 细胞耗竭，并抹平 KP 与 KPB1 之间的差异。
3. **巨噬细胞特异性骨髓移植（BMT，Fig. 4h–i & Extended Data Fig. 7h–j）**：由于 KP 模型需在肿瘤细胞中利用 loxP-Cre 敲除 *Trp53* 与 *Bcat1*，若直接杂交 `Lyz2-Cre` 会误切巨噬细胞自身基因；作者巧妙地将 `Lyz2-Cre;Slc16a1^fl/fl` 供体小鼠的骨髓细胞（$1 \times 10^7$）移植入接受 **9.5 Gy 全身辐照**的 KP 或 KPB1 受体小鼠。结果显示，仅在巨噬细胞中缺失 *Slc16a1* 即导致 KP 与 KPB1 小鼠的肺瘤面积（$P = 0.9916$）、F4/80⁺CD206⁺ TAM 比例（$P > 0.9999$）及促瘤基因表达完全趋同。

![ma2026_illust2_tme_bcka_tam_crosstalk](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_illust2_tme_bcka_tam_crosstalk.webp)

> [!tip] 原理插图导读（图解 2）
> 该图全景展示了 TME 内的跨细胞代谢-免疫接力：① 肿瘤细胞经 SLC7A5 掠夺 BCAA 并由 BCAT1 转化为 KIC/KMV/KIV 释放入 TIF；② TAM 经 SLC16A1 (MCT1)（可被 AZD3965 阻断）摄取 BCKAs，因自身极低表达 BCAT1/2 与 BCKDHA，使完整 BCKA 分子滞留胞内并激活 Notch2，诱导 OXPHOS 升高、M2 极化与吞噬受抑（GFP⁺ TAM 由 ~25% 降至 ~6%）；③ 经由 PD-L1/IL-10/TGF-β1 等 TAM 依赖途径驱动 CD8⁺ T 细胞耗竭与抗 PD-1 耐药。

---

## 五、核心分子突破：Notch2 是 BCKA 的直接传感器，W2427 结合屏蔽 FBXW7 降解

### 5.1 排除下游分解代谢 + 全基因组 CRISPR 筛选锁定 Notch2

在 TAM 摄取 BCKAs 之后，BCKAs 既几乎不逆转为 BCAAs（Fig. 4c），那么它是否通过线粒体 BCKDH 氧化分解产生下游酰基-CoA 或 TCA 中间体来起作用？作者检测发现，小鼠肿瘤与临床 scRNA-seq（`GSE139555`、`GSE162498`）中的 TAMs 均**极低表达 BCKDH 核心亚基 BCKDHA**，且在 BMDMs 中敲低 *Bckdha* 对 BCKA 诱导的 *Vegf*、*Arg1*、*Mgl2*、*Ccl2* 上调**毫无影响**（Extended Data Fig. 8a–c）。这一关键阴性结果彻底颠覆了传统代谢流假设，指向==BCKA 分子本身直接作为信号配体结合胞内靶蛋白==。

![ma2026_fig5](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig5.webp)

作者随即将 `Lyz2-Cre/Cas9` BMDM 筛选升级为**全基因组 CRISPR 敲除文库筛选**（Addgene `#73633`，覆盖 ~20,000 基因，同样分选 BCKA 刺激后的 CD206^low 群体，Fig. 5a–b）。在 RRA 排名前五的候选基因（*Fam110c*、***Notch2***、*Gm10147*、*Hus1*、*Stxbp5l*）中，逐一 siRNA 验证表明**唯有敲低 *Notch2* 完全废除 BCKA 诱导的 CD206 升高**（$P = 0.7413$，Extended Data Fig. 8d）。

构建巨噬细胞特异性敲除小鼠 `Lyz2-Cre;Notch2^fl/fl` 后：
- **体外验证（Fig. 5c–e）**：*Notch2*-KO BMDMs 对 BCKA 刺激完全失敏——CD206/CD301 流式 MFI（$P = 0.1552$、$0.7611$）、*Mgl2*/*Ccl2*/*Vegf*/*Arg1* mRNA 及 Seahorse 基础/最大 OCR（$P = 0.7602$、$0.1793$）均不再响应 BCKA；
- **体内验证（Fig. 5f–i）**：在 `Lyz2-Cre;Notch2^fl/fl` 宿主皮下接种 LLC 肿瘤，或将 `Lyz2-Cre;Notch2^fl/fl` 骨髓移植入 KP/KPB1 小鼠，均观察到 **TAM 缺失 *Notch2* 后，肿瘤 *Bcat1*-KO 的抑瘤效应（$P = 0.4142$ / $P = 0.9843$）、CD206⁺ TAM 减少（$P = 0.9080$）及 PD-1⁺Tim-3⁺ T 细胞耗竭差异被完全消除**。

### 5.2 翻译后稳定机制：BCKA 不增强切割，而是阻断 FBXW7 介导的 NICD2 泛素化

在经典 Notch 通路中，肿瘤细胞表面配体（如 DLL4、Jagged1/2）结合巨噬细胞膜上 Notch2，引发蛋白酶级联切割并释放胞内活性片段 **NICD2** 入核激活 *Hes1*、*Hey1* 等靶基因。作者通过一系列精密的生化实验锁定了 BCKA 作用的精确步骤（Fig. 6a–c & Extended Data Fig. 8j–o）：
1. **转录后与切割后调控**：BCKA 显著上调 DLL4 刺激的 BMDMs 中 *Hes1*/*Hey1*（临床 `EMTAB8107` 队列中肿瘤 BCAT1 与 TAM *HES1* 正相关，$r = 0.3161, P = 0.0364$），但 *Notch2* mRNA 与全长 Notch2 蛋白水平完全不变，**仅选择性升高切割态 NICD2 蛋白**（Fig. 6a）。
2. **DAPT 与外源 NICD2 排除切割增效**：即便加入 γ-分泌酶/切割抑制剂 **DAPT (GSI-IX)**，或直接过表达已切割态 **Flag-NICD2**，BCKA 仍能显著升高 NICD2 蛋白水平（Extended Data Fig. 8n–o），证明 BCKA 并非促进 Notch2 切割，而是**稳定 NICD2 蛋白本身**。
3. **蛋白半衰期与泛素化**：放线菌酮（CHX）追踪实验显示，200 μM BCKAs 显著延长 BMDMs 内源 NICD2 蛋白半衰期（$P < 0.0001$，Fig. 6b）；在蛋白酶体抑制剂 MG132 存在下，BCKAs 大幅削弱 Flag-NICD2 的**多聚泛素化修饰**（Fig. 6c）。

![ma2026_fig6](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig6.webp)

### 5.3 原子级结合界面解析：iTSA + ITC + 丙氨酸扫描 + 嵌合体构象揭秘

为寻找 BCKA 直接结合的蛋白靶点，作者采用无偏倚的**质谱等温热偏移分析（iTSA，56 °C 加热 3 分钟，定量 8,591 个蛋白，Fig. 6d–e）**，惊人地发现 **NOTCH2** 直接位列 BCKA 组显著热稳定富集的顶级靶蛋白（免疫印迹热偏移实验进一步证实 BCKAs 而非 BCAAs 提升 NICD2 热稳定性，$P < 0.0001$）。随后通过四重直接物理化学与结构突变证据刻画出精细结合口袋（Fig. 6f–k & Extended Data Fig. 8q–t, 9–10）：

1. **直接结合与配体选择性（ITC & Pull-down LC–MS）**：
   - 大肠杆菌表达纯化的重组 NICD2 经等温滴定量热法（ITC）测得与 BCKAs 混合物直接结合，解离常数 ==**$K_D = 55\ \mu\text{M}$**==（与 TIF 中 47–84 μM 生理病理浓度完美匹配！Fig. 6f）。
   - 从 BCKA 处理的 BMDMs 中免疫沉淀 Flag-NICD2 并经 LC–MS 检测，直接检出共沉淀的 **KIC**（$P = 0.0241$，而 Flag-NICD1 未检出，$P = 0.9525$，Extended Data Fig. 8q）。
   - 单组分 ITC 显示 **KIC 与 KMV 均对 NICD2 呈现强放热结合，而 KIV 结合极微弱**（单组分各自精确 $K_D$ 数值**原文未报告**，Extended Data Fig. 8r）。体内 KPB1 饮水回补完美印证：**KMV + KIC 双组分联合即可完全复现全套 BCKA 混合物的促瘤与 M2 极化表型（$P = 0.9350$），而单独 KIV 几乎无效**（Extended Data Fig. 8s–t）。
2. **阻断 E3 连接酶 SCF^FBXW7 结合**：体内 Co-IP 与 293T 纯化蛋白体外 Pull-down 实验（Fig. 6g）证实，200 μM BCKAs 直接削弱 NICD2 与其经典 E3 泛素连接酶 **FBXW7** 的相互作用；截除 PEST 结构域（`NICD2^ΔPEST`）后，NICD2 彻底丧失与 BCKA 的 ITC 结合及 BCKA 响应（Fig. 6h & Extended Data Fig. 9b–c）。
3. **PEST 结构域逐位丙氨酸扫描锁定 W2427（Fig. 6i–k）**：在 BCAT 敲除的 HEK293T 细胞中对 NICD2-PEST 全序列进行逐位丙氨酸扫描，清晰分辨出两类功能区域：
   - **FBXW7 经典降解子核心**：`TPSPESPD`（T2418、S2420、P2421、E2422、S2423、P2424）突变为丙氨酸后，无论有无 BCKA，NICD2 基线蛋白水平均大幅飙升；
   - **BCKA 直接结合锚点**：紧邻降解子 C-端仅隔 1 个残基的色氨酸 **W2427**（序列 `...TPSPESPDQWSSSS...`）突变为丙氨酸（**`W2427A`**）后，==完全不影响经典配体（DLL4）刺激的 Notch2 切割与基础转录活性，也不改变基线 NICD2 水平，但彻底废除 ITC 结合（Fig. 6k）、解除对 FBXW7 的屏蔽（Fig. 6j）并消除 BCKA 诱导的巨噬细胞 M2 极化==。
4. **亚型特异性（Notch2 vs Notch1）的构象密码：C-端 5A 支架簇（Extended Data Fig. 9h–k, 10a–o）**：
   - 一个极其精妙的谜题在于：Notch1 同样含有与 W2427 高度保守的同源位点，但 **BCKA 完全不结合也不稳定 NICD1**！
   - 序列比对揭示 NICD1 与 NICD2 差异最大的区域位于 **PEST 结构域 C-端**。作者构建结构域互换嵌合体：将 NICD2-PEST 移植至 NICD1（**`NICD1-2PEST`**）竟然赋予 NICD1 全新的 BCKA 稳定与功能响应；反之将 NICD1-PEST 换入 NICD2（**`NICD2-1PEST`**）或仅替换 C-端段（**`NICD2-PEST1`**）则彻底丧失结合。
   - 进一步联合突变 PEST C-端 5 个残基（**`NICD2-5A`：G2451A / G2453A / G2456A / T2459A / Q2470A**），即使保留了 W2427，也完全丧失对 BCKA 的结合与响应。这证明：**尽管 PEST 属于[[固有无序区|Intrinsically disordered region (IDR)]]，但 NICD2-PEST 的 C-端序列共同编织了局部瞬时折叠构象，以空间暴露 W2427 形成特异的 BCKA 结合口袋**。

![ma2026_illust3_nicd2_pest_fbxw7_mechanism](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_illust3_nicd2_pest_fbxw7_mechanism.webp)

> [!tip] 原理插图导读（图解 3）
> 该图以原子/结构域分辨率对比了低 BCKA（状态 A）与高 BCKA（状态 B）下 NICD2 的降解开关：正常情况下 SCF^FBXW7 识别 `TPSPESPD`（2418–2425）触发 NICD2 快速泛素化降解；当 KIC/KMV（$K_D = 55\ \mu\text{M}$）锚定紧邻的 **W2427**（由 C-端 5A 构象簇维持暴露）时，空间位阻直接屏蔽 FBXW7 识别，使 NICD2 稳定累积并持续驱动免疫抑制转录。中栏总结了 5 种核心突变体与嵌合体的构效对照。

```mermaid
flowchart TD
    S1["肿瘤配体 DLL4 / Jagged 结合 TAM 表面 Notch2"] --> S2["蛋白酶级联切割释放 NICD2 (DAPT敏感)"]
    S2 --> S3{"TME 中 BCKA (KIC/KMV) 浓度水平"}
    S3 -->|"低 BCKA (Bcat1 KO / 低BCAA饮食)"| S4["PEST 降解子 TPSPESPD (2418-2425) 暴露"]
    S4 --> S5["SCF-FBXW7 结合并催化 NICD2 多聚泛素化"]
    S5 --> S6["蛋白酶体快速降解 -> Hes1/Hey1 低表达 -> 抗肿瘤 TAM"]
    S3 -->|"高 BCKA (47-84 uM, 经 SLC16A1 摄取)"| S7["KIC/KMV 锚定 W2427 (依赖 C-端 5A 构象支架)"]
    S7 --> S8["空间屏蔽 SCF-FBXW7 识别 TPSPESPD"]
    S8 --> S9["NICD2 泛素化骤降、CHX 半衰期显著延长"]
    S9 --> S10["核内持续激活 Hes1/Hey1 与 M2 免疫抑制程序"]
```

---

## 六、体内金标准验证（Notch2^W2427A）与转化医学前景

### 6.1 条件性 `Lyz2-Cre;Notch2^W2427A` 基因敲入小鼠确立体内因果

基因敲除 *Notch2* 虽能证明其必要性，但同时抹去了经典配体激活的基础 Notch2 信号。为了在活体动物中**精准只切断“BCKA 感应”而不干扰“经典 Notch2 信号”**，作者构建了条件性点突变小鼠（在 *Notch2* 内含子 33–34 间插入 `loxP–exon–CDS–Stop–loxP` 盒及携带第 34 外显子 **TGG → GCC [W2427A]** 突变的拷贝，由 `Lyz2-Cre` 在巨噬细胞中特异激活表达，Fig. 7a–d & Extended Data Fig. 10p）。

![ma2026_fig7](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_fig7.webp)

体内验证结果极具说服力：
- **原发肺癌骨髓移植（KP vs KPB1，Fig. 7a–c）**：在移植对照 `Lyz2-Cre` 骨髓的小鼠中，KPB1 肺瘤面积显著小于 KP（$P < 0.0001$）、F4/80⁺CD206⁺ TAM 显著减少（$P < 0.0001$）；而在移植 **`Lyz2-Cre;Notch2^W2427A`** 骨髓的小鼠中，KP 与 KPB1 的**肺瘤面积（$P > 0.9999$）、CD206⁺ TAM 比例（$P = 0.9363$）以及 TAM 中 *Vegf*、*Il10*、*Tgfb1*、*Cd274* mRNA 水平（$P = 0.3350\text{–}0.7674$）全部不再存在统计学差异**。
- **多癌种皮下瘤泛化验证（Fig. 7d）**：将 LLC、MC38 或 B16 肿瘤细胞（WT vs *Bcat1*-KO）直接接种于 `Lyz2-Cre;Notch2^W2427A` 小鼠后，*Bcat1*-KO 在三种瘤种中的抑瘤效应均被彻底废除（LLC $P = 0.1143$、MC38 $P = 0.3234$、B16 $P = 0.0971$）。

### 6.2 实验模型、干预策略与转化靶点系统汇总

| 干预节点 | 具体干预方式与剂量方案 | 动物模型与样本量 | 核心表型与统计结果 | 转化潜力与局限性 |
| :--- | :--- | :--- | :--- | :--- |
| **源头限供（饮食）** | 低 BCAA 饲料（1/5× BCAAs vs 1× AIN-93G） | KP / KPB1 原发肺癌（$n=6$） | TIF BCKA 显著下降，KP 瘤面积与 CD206⁺ TAM 显著降低，消除 KP/KPB1 差异 | 易于临床营养干预转化；需权衡荷瘤患者恶病质/肌少症风险 |
| **源头阻断（肿瘤酶）** | *Bcat1* KO 或先导编辑失活突变 `Bcat1^T333A` | KP/KPB1（$n=6\text{–}10$）；LLC/MC38/B16（$n=6$） | KPB1 瘤面积 ~16% vs KP ~40%（$P=0.0003$）；生存显著延长（$P=0.0001$） | 肿瘤高表达且敲除不损正常免疫；需开发高选择性 BCAT1（非 BCAT2）小分子抑制剂 |
| **联合免疫治疗** | LLC *Bcat1*-KO + 抗 PD-1 单抗（200 μg i.p.，d9 起 q2d × 3） | LLC 皮下瘤（$n=7$） | 协同深度抑制肿瘤生长并显著延长总生存期（ED Fig. 5h–i） | 为冷肿瘤/抗 PD-1 耐药 NSCLC 提供明确代谢联合策略 |
| **跨膜阻断（MCT1）** | 口服 **AZD3965**（50 mg/kg, bid，d10 起）或 `Lyz2-Cre;Slc16a1^fl/fl` BMT | KP/KPB1 及 LLC 皮下瘤（$n=6$） | 阻断 TAM 摄取 BCKA，消除 M2 极化与 T 细胞耗竭，BMT 抹平 KP/KPB1 差异（$P=0.9916$） | AZD3965 已有临床研究基础；因 MCT1 同时转运乳酸，需关注系统多效性 |
| **微环境细胞清除** | 口服 **BLZ945**（200 mg/kg/d）或抗 CSF1R 单抗（200 μg i.p., d-2/3/6/9） | KP/KPB1 及 MC38 皮下瘤（$n=6$） | 大幅抑瘤且彻底消除 KP/KPB1 差异（$P=0.7658$） | 验证 TAM 因果必要性；临床单用 CSF1R 抑制剂易触发 CSF2 代偿耐药 |
| **精准变构靶向** | `Lyz2-Cre;Notch2^W2427A` 基因敲入（BMT & 皮下荷瘤） | KP/KPB1、LLC、MC38、B16（$n=6$） | 完美保留经典 Notch2 活性，彻底废除 BCKA 促瘤（KP/KPB1 $P>0.9999$） | ⭐ 揭示靶向 **NICD2-PEST 固有无序区 (IDR)** 的全新成药策略，有望规避 GSI 胃肠道毒性 |

![ma2026_illust4_therapeutic_intervention_map](../attachments/Zotero/maTumorderivedBranchedchainAketo2026/ma2026_illust4_therapeutic_intervention_map.webp)

> [!tip] 原理插图导读（图解 4）
> 该图梳理了 BCAT1–BCKA–SLC16A1–Notch2 通路从上游营养到下游构象界面的四大干预节点（饮食/BCAT1 → SLC16A1/AZD3965 → CSF1R/Notch2 → W2427 IDR 变构界面），底部整合了复旦肿瘤医院新鲜活检 TIF（$n=20$）、NSCLC 组织芯片（$n=80$）及 TCGA/cProSite/EMTAB8107 多重临床转化证据。

---

## 七、方法学亮点、研究局限与深度批判性思考

### 7.1 四大方法学创新亮点

1. **攻克染色体连锁的先导编辑原发瘤建模**：面对 *Kras* 与 *Bcat1* 同处小鼠 12 号染色体无法常规杂交的难题，采用气管递送腺病毒 `Cre + Kras^G12D Prime Editor` 直接在 `Trp53^fl/fl;Bcat1^fl/fl` 肺上皮实现原位致癌与基因敲除同步发生。
2. **双轨 CRISPR 筛选精准解构跨细胞通路**：利用 `Lyz2-Cre/Cas9` 原代 BMDMs，先以代谢转运体库锁定入口蛋白 **SLC16A1**，再以全基因组库锁定胞内传感器 **Notch2**，实验设计层层递进、逻辑无懈可击。
3. **骨髓移植解决双 Cre 系统冲突**：在保留肿瘤细胞 `Cre` 诱导敲除的同时，以 9.5 Gy 辐照 + `Lyz2-Cre` 条件基因型骨髓移植实现严格的巨噬细胞特异性遗传操控（*Slc16a1* KO、*Notch2* KO 与 *Notch2^W2427A* 敲入）。
4. **物理化学与遗传学双重闭环攻克 IDR 靶点**：联合无偏倚 iTSA 蛋白质组（8,591 蛋白）、纯化蛋白 ITC、IP–LC–MS 代谢物共沉淀、全 PEST 丙氨酸扫描及 NICD1/2 嵌合体互换，为固有无序蛋白结合内源小分子代谢物树立了验证标杆。

### 7.2 局限性与待探索的前沿科学问题

- **肿瘤侧 BCKA 外排机制尚未明晰**：原文证明了胞质 BCAT1 池主导外排及巨噬细胞侧通过 SLC16A1 摄取，但肿瘤细胞膜上具体由哪一种单羧酸转运蛋白（例如 MCT4/SLC16A3 或 MCT1/SLC16A1 双向转运）主导 BCKA 外排，**原文未报告**。
- **高分辨率复合物结构缺失**：由于 PEST 结构域为固有无序区（IDR），常规 X-射线晶体学或冷冻电镜难以直接解析 NICD2-PEST 与 KIC/KMV 的原子复合物结构；未来结合核磁共振（NMR）化学位移扰动或分子动力学模拟揭示 W2427 与 5A 簇形成的瞬时疏水口袋，将极大加速针对该界面的小分子拮抗剂设计。
- **BCKA 对微环境其他免疫/基质细胞的潜在影响**：尽管 MC38 scRNA-seq 中基质细胞（Stromal cells）亦呈现统计学差异（$P = 0.0074$），且原文排除了 BCKA 对 CD8⁺ T 细胞的直接作用，但 BCKA 是否通过 Notch2 或其他受体（如文献 15 报道的血管细胞 HIF1α 激活）间接调控肿瘤相关成纤维细胞（CAFs）或内皮细胞，仍值得进一步拓展。
- **样本性别与盲法限制**：作者在 Methods 中坦诚说明，临床队列未纳入性别因素分析，动物实验仅使用 6–20 周龄雌性小鼠，且数据采集未设盲（虽采用自动化无监督分析）。

```mermaid
flowchart LR
    Q1["待解问题 1: 肿瘤侧 BCKA 外排转运蛋白是谁?"] --> R1["排查 SLC16A3 (MCT4) / SLC16A1 双向转运"]
    Q2["待解问题 2: KIC/KMV 与 W2427+5A 簇原子级口袋构象?"] --> R2["溶液 NMR + 分子动力学模拟解析 IDR 瞬时折叠"]
    Q3["待解问题 3: 如何避免 GSI 毒性精准靶向 NICD2?"] --> R3["筛选竞争性阻断 W2427 结合的小分子或 PROTAC"]
    Q4["待解问题 4: 临床转化人群如何精准分层?"] --> R4["以肿瘤 BCAT1 高表达 + 高 TIF BCKA 筛选联合抗 PD-1 获益人群"]
```

---

## 八、高阶科研自测题（检验深度理解）

**问题 1**：胞质 BCAT1 与线粒体 BCAT2 催化完全相同的 BCAA 转氨反应，且线粒体 BCKA 占肿瘤细胞胞内 BCKA 总量的绝大部分。作者通过哪三项核心实验证明了“BCAT1 调控微环境免疫、BCAT2 维持细胞内在供能”的本质分工，且证明该分工由亚细胞定位而非酶催化特异性决定？

> [!success]- 参考答案与解析
> 1. **免疫缺陷对照与体外增殖解耦（Extended Data Fig. 1k–n & 4o）**：*Bcat1* KO 不影响肿瘤细胞体外增殖与 OCR，在 NOD-SCID 免疫缺陷小鼠中完全丧失抑瘤效应；而 *Bcat2* KO 显著降低 OCR、抑制体外增殖，且在 NOD-SCID 小鼠中仍显著抑瘤。
> 2. **亚细胞组分定量与 TIF 代谢组学（Fig. 2g & Extended Data Fig. 4k–n）**：*Bcat1* KO 选择性降低胞质 BCKA 池并导致胞外 CM 与体内 TIF 中 KIC/KMV/KIV 浓度断崖式下降（$P < 0.0001$）；*Bcat2* KO 仅降低线粒体 BCKA 池，不显著改变 TIF/CM BCKA 水平与 TAM 表型。
> 3. **定位序列互换嵌合体实验（Extended Data Fig. 4p–q）**：在 *Bcat1*/*Bcat2* 双敲除 LLC 细胞中，回补胞质定位的 **WT BCAT1** 或去除线粒体定位序列的 **Cyto-BCAT2** 均显著恢复 CM 中 BCKAs 分泌；而回补线粒体定位的 **WT BCAT2** 或融合 MTS 的 **MTS-BCAT1** 几乎不分泌 BCKAs，直接证明亚细胞定位决定了 BCKA 的外排命运。

**问题 2**：为什么作者在发现 TAM 摄取肿瘤来源 BCKAs 后，推断 BCKAs 是以“完整信号代谢物”而非“传统代谢燃料/前体”发挥作用？原文提供了哪两条直接的代谢流与基因敲低证据？

> [!success]- 参考答案与解析
> 1. **排除逆转氨为 BCAA（Fig. 4c & Extended Data Fig. 6a）**：TAMs 极低表达 BCAT1/BCAT2；在 `[13C]Leu` 标记肿瘤细胞产生的 `[13C]KIC_M+6` 被 BMDMs 摄取后，LC–MS 在 BMDMs 胞内清晰检出 `[13C]KIC_M+6`，但几乎未检出逆转氨生成的 `[13C]Leu_M+6`。
> 2. **排除线粒体氧化分解（Extended Data Fig. 8a–c）**：小鼠肿瘤与临床 scRNA-seq 数据均显示 TAMs 极低表达 BCKDH 复合体核心亚基 **BCKDHA**；且在 BMDMs 中敲低 *Bckdha* 对 BCKA 诱导的 *Vegf*、*Arg1*、*Mgl2*、*Ccl2* 上调毫无影响，说明不依赖 BCKAs 进入 TCA 循环的下游代谢产物。

**问题 3**：Notch1 与 Notch2 在 W2427 同源位点附近序列高度保守，为何 BCKAs 仅结合并稳定 NICD2，而不结合或稳定 NICD1？作者设计了哪些嵌合体与联合突变体来证实这一构象机制？

> [!success]- 参考答案与解析
> 尽管 W2427 附近局部序列在 Notch1/Notch2 间保守，但两者 **PEST 结构域的 C-端序列存在显著分化**，而该固有无序区（IDR）的 C-端序列负责维持暴露 W2427 所需的空间构象。作者通过三步实验证实：
> 1. **功能获得嵌合体（`NICD1-2PEST`）**：将 NICD2 的 PEST 结构域移植至 NICD1 后，NICD1 获得了 BCKA 结合稳定响应，且能部分挽救 *Notch2*-KO BMDMs 对 BCKA 的响应；
> 2. **功能丧失嵌合体（`NICD2-1PEST` 与 `NICD2-PEST1`）**：将 NICD2 的 PEST 整体或仅 C-端段替换为 NICD1 对应序列后，NICD2 彻底丧失与 BCKA 的 ITC 结合与稳定效应；
> 3. **C-端构象支架联合突变（`NICD2-5A`）**：同时将 C-端 5 个残基突变为丙氨酸（**G2451A / G2453A / G2456A / T2459A / Q2470A**），即使完整保留了 W2427，也几乎完全丧失 BCKA 结合与稳定响应，复现了 W2427A 表型。

**问题 4**：在体内验证 Notch2 作为 BCKA 靶点时，相比直接敲除巨噬细胞 *Notch2*（`Lyz2-Cre;Notch2^fl/fl`），构建条件性点突变 `Lyz2-Cre;Notch2^W2427A` 小鼠具有怎样不可替代的科学价值与临床转化启示？

> [!success]- 参考答案与解析
> 1. **科学严谨性（精准解偶联）**：敲除整个 *Notch2* 基因会同时消除经典配体（DLL4/Jagged）驱动的基础 Notch2 生理信号，难以排除非特异的表型干扰；而 **W2427A 点突变完整保留了经典配体诱导的 Notch2 切割与基础转录活性**（Extended Data Fig. 9e–f），仅选择性废除了 BCKA 结合（ITC 完全平直）及其对 FBXW7 的屏蔽效应，从而在体内给出了无混杂因素的金标准因果证据（Fig. 7a–d）。
> 2. **临床转化启示**：传统靶向 Notch 通路的 γ-分泌酶抑制剂（GSI，如 DAPT）广谱阻断所有 Notch 受体切割，在临床上常引发严重胃肠道及系统毒性；W2427A 的成功提示，**针对 NICD2-PEST 固有无序区（IDR）变构界面的小分子拮抗剂**可以仅阻断肿瘤代谢物驱动的病理性 Notch2 过度稳定，同时保留正常组织的基础 Notch 信号，兼具高选择性与低毒性潜力。

**问题 5**：在三种 BCKAs（KIC、KMV、KIV）中，体内与体外实验如何揭示它们对 NICD2 的功能权重差异？这一差异与人 NSCLC 临床 TIF 相关性数据是否矛盾？请进行批判性解读。

> [!success]- 参考答案与解析
> - **分子与体内功能权重**：单组分 ITC 显示 **KIC 与 KMV** 对纯化 NICD2 具有强放热结合，而 **KIV 结合极弱**（Extended Data Fig. 8r）；KPB1 小鼠饮水回补实验完美一致：**KMV + KIC 双组分即可完全复现全套 BCKA 混合物的促瘤与 M2 极化表型（$P = 0.9350$），而单独 KIV 作用极微弱**（Extended Data Fig. 8s–t）。
> - **与临床 TIF 相关性的辩证关系（不矛盾）**：在人 NSCLC 活检 TIF 队列（$n=20$，Fig. 2k）中，KIV 浓度亦与 CD68⁺CD206⁺ TAM 显著正相关（$r = 0.6452, P = 0.0021$）。这并非因为 KIV 本身直接高效激活 NICD2，而是因为 **BCAT1 同步催化 Leu、Ile、Val 三种支链氨基酸转氨**，使得肿瘤 TIF 中 KMV、KIC、KIV 浓度高度共变；因此 KIV 在临床队列中可作为肿瘤 BCAT1 活性的伴随生物标志物，而真正驱动分子机制的核心效应配体是 **KIC 与 KMV**。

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
