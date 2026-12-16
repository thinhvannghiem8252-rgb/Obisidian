---
title: Obesity Shapes Metabolism in the Tumor Microenvironment to Suppress Anti-Tumor Immunity
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/全身代谢
- 免疫代谢/脂质竞争
- 饮食干预/高脂饮食
- 代谢调控/PHD3-ACC2轴
- 文献精读/Cell2020
authors:
- Alison E Ringel
- Jefte M Drijvers
- Gregory J Baker
- Alessia Catozzi
- Juan C García-Cañaveras
- Brandon M Gassaway
- Brian C Miller
- Vikram R Juneja
- Thao H Nguyen
- Shakchhi Joshi
- Cong-Hui Yao
- Haejin Yoon
- Peter T Sage
- Martin W LaFleur
- Justin D Trombley
- Connor A Jacobson
- Zoltan Maliga
- Steven P Gygi
- Peter K Sorger
- Joshua D Rabinowitz
- Arlene H Sharpe
- Marcia C Haigis
journal: Cell
year: 2020
doi: 10.1016/j.cell.2020.11.009
status: 精读完成
related: []
collections:
- 肿瘤代谢/7. 宿主全身代谢、饮食干预、恶病质与微生物组
citekey: ringel2020Obesity
zotero-key: MX26LA6I
zotero_uri: zotero://select/library/items/MX26LA6I
published: '2020-12-23'
---

# Obesity Shapes Metabolism in the Tumor Microenvironment to Suppress Anti-Tumor Immunity

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/MX26LA6I)
> - **PDF 附件**：[Ringel et al. - 2020 - Obesity Shapes Metabolism in the Tumor Microenvironment to Suppress Anti-Tumor Immunity.pdf](zotero://open-pdf/library/items/BG6RXZPF)
> - **Citekey**：`@ringel2020Obesity`

---

> [!abstract] 一句话核心结论与学术定位
> **Ringel et al. (2020) *Cell***（哈佛医学院 Marcia C. Haigis 与 Arlene H. Sharpe 团队联合普林斯顿大学 Joshua D. Rabinowitz、哈佛系统药理学 Peter K. Sorger 及 Steven P. Gygi 团队）首次在单细胞转录组、空间多路成像、深度定量蛋白组及区室化代谢组维度系统揭示：⭐ ==高脂饮食（HFD，60% kcal 脂肪）诱导的肥胖在肿瘤微环境（TME）中引发了肿瘤细胞与浸润 $\text{CD8}^+$ T 细胞之间的脂质“代谢拔河”（Metabolic Tug-of-War）==。在肥胖宿主体内，肿瘤细胞通过显著下调[[脯氨酰羟化酶 3|PHD3 (*Egln3*)]]解除其对线粒体外膜[[乙酰-CoA 羧化酶 2|ACC2]]的羟基化激活，从而降低局部丙二酰-CoA 水平、释放[[肉碱棕榈酰转移酶 1A|CPT1A]]介导的长链脂肪酸氧化（FAO），并同步上调 SLC27A1/FABP5 与 $\beta$-氧化酶谱疯狂掠夺间质游离脂肪酸（FFA）；而浸润的 $\text{CD8}^+$ T 细胞缺乏相应的脂肪酸利用适应程序，陷入==“富脂全身环境中的局部游离脂肪酸荒漠”==，导致增殖与细胞毒功能受损、抗肿瘤免疫崩溃。仅在肿瘤细胞中恢复表达 PHD3 即可逆转局部 FFA 耗竭、恢复 $\text{CD8}^+$ T 细胞浸润并在 T 细胞依赖的机制下抑制肥胖小鼠肿瘤生长。

![ringel2020_ga](../attachments/Zotero/ringel2020Obesity/ringel2020_ga.webp)

---

## 1. 研究背景、核心科学问题与实验体系全景

### 1.1 宿主全身代谢如何跨尺度耦合至局部肿瘤免疫微环境

流行病学研究表明，肥胖是至少 13 种人类恶性肿瘤（包括结直肠癌、肝癌、胰腺癌、甲状腺癌与子宫内膜癌）的独立危险因素；在美国 30 岁以上癌症患者中，约 5% 的男性病例与 10% 的女性病例可归因于超重或肥胖。既往关于肥胖促瘤机制的研究几乎全部聚焦于**肿瘤细胞内源性信号**（如肠道上皮干性与表观遗传重塑）或**内分泌—肿瘤细胞轴**（如高胰岛素血症、瘦素与慢性低度炎症），而**宿主全身代谢状态如何重塑[[肿瘤微环境|Tumor Microenvironment (TME)]]的局部营养分配，进而直接调控抗肿瘤免疫应答**，在本研究之前尚未得到系统阐明。

从生物物理学与代谢耦联视角来看，实体瘤因血管灌注受限构成了一个半封闭的**资源受限代谢生态位**。激活态效应 $\text{CD8}^+$ T 细胞与快速增殖的肿瘤细胞共享高度重叠的碳源与脂质需求（包括葡萄糖、谷氨酰胺及用于膜生物合成与信号转导的游离脂肪酸）。此前已有研究证明肿瘤细胞过度消耗葡萄糖可通过糖酵解中间体磷酸烯醇式丙酮酸（PEP）耗竭抑制 T 细胞 $\text{Ca}^{2+}$–NFAT 信号（Chang et al., 2015; Ho et al., 2015）[背景补充]。本研究进一步将“代谢竞争”范式从局部肿瘤内源性拓展至**“全身饮食/肥胖 → 肿瘤细胞适应性重编程 → 间质脂质区室重分配 → 免疫细胞非细胞自主性失能”**的跨尺度因果链条。

### 1.2 全文核心逻辑与多组学交叉验证路线

```mermaid
flowchart TD
    A["宿主高脂饮食 (HFD: 60% kcal 脂肪, 8–10 周)"] --> B["系统性代谢重塑: 血浆 FFA/胆固醇/瘦素↑, 轻度高血糖"]
    B --> C["肿瘤间质液 (TIF) TAG/DAG 显著富集 (局部 LPL 活性稳定)"]
    C --> D["肿瘤细胞高可塑性适应: PHD3 (Egln3) ↓↓"]
    D --> E["ACC2 羟基化丧失 → 丙二酰-CoA ↓ → CPT1A 门控解除"]
    E --> F["SLC27A1/FABP5/CPT1A/β-氧化酶谱 ↑↑, HK1/PFK/LDHB ↓"]
    F --> G["肿瘤细胞作为代谢汇疯狂掠夺 TIF 游离脂肪酸 (C16:0/C18:1 ↓↓)"]
    G --> H["CD8+ TIL 无 FAO 适应性上调, 陷入局部 FFA 匮乏"]
    H --> I["CD8+ TIL 数量↓, Ki67/ICOS/PD-1/GZMB ↓, 被排斥出 GLUT1 高区"]
    I --> J["抗肿瘤免疫崩溃 → 免疫原性肿瘤 (MC38/E0771/B16-OVA) 加速生长"]
    K["遗传干预: MC38 过表达 PHD3 (PHD3-OE)"] -.->|"恢复 ACC2-OH, 阻断肿瘤 FFA 摄取"| G
    K -.->|"TIF C16:0 回升 → CD8+ TIL 浸润恢复"| J
```

![ringel2020_illust1_metabolic_tug_of_war](../attachments/Zotero/ringel2020Obesity/ringel2020_illust1_metabolic_tug_of_war.webp)

> [!tip] 原理插图导读：脂质“代谢拔河”（Metabolic Tug-of-War）全景机制
> 上图对比了对照饮食（CD，13.2% kcal 脂肪）与高脂饮食（HFD，60% kcal 脂肪）下 TME 内的代谢耦合格局。理解全文的关键在于打破直觉误区：**肥胖并不等于肿瘤微环境内所有脂质形式都过剩**。相反，虽然 HFD 使血浆 FFA 与 TIF 中的甘油三酯（TAG）/甘油二酯（DAG）大幅升高，但拥有极强代谢可塑性的肿瘤细胞通过下调 PHD3 并上调脂肪酸摄取与线粒体 $\beta$-氧化引擎，将局部游离脂肪酸（C16:0、C18:1 等）抽干；缺乏同等适应能力的 $\text{CD8}^+$ TIL 因此在“脂质丰沛的宿主”体内反而遭遇局部游离脂肪酸饥饿，呈现典型的**活化受阻态**而非不可逆终末耗竭。

### 1.3 核心实验体系与定量方法学参数速查

为保证精读的零幻觉严谨度，下表完整汇总了原文 STAR★Methods 中的全部饮食配比、动物模型、抗体清除方案、流式探针及多组学质控参数：

| 实验模块 | 精确参数与试剂/平台规格 | 关键质控与统计学方法 |
| :--- | :--- | :--- |
| **饮食诱导肥胖（DIO）模型** | 5 周龄雌性 C57BL/6J、TCR$\alpha$-KO（`B6.129S2-Tcra^tm1Mom/J`）或 OT-1 小鼠，自由摄食 **8–10 周**；**CD**：PicoLab Rodent Diet 20（LabDiet #5053，**13.2% kcal 脂肪**）；**HFD**：Research Diets **#D12492**（**60% kcal 脂肪**，含饱和与不饱和脂肪酸） | 8–10 周后体重、尾静脉血糖（Contour）、16 h 禁食/进食心腔采血测血浆胆固醇、胰岛素、瘦素、IL-6、抵抗素、脂联素（VUMC Lipid/Hormone Core） |
| **同系移植瘤与体积计算** | 2.5% Avertin 麻醉后皮下接种 $10^5$（MC38、LLC、B16）或 $2.5\times 10^5$（B16-OVA-RFP、CT26、RENCA）细胞，或乳腺脂肪垫原位接种 $2\times 10^5$ E0771 细胞；每 2–3 天卡尺测量，体积按椭球公式 $V = 0.5 \times D \times d^2$ 计算 | 肿瘤生长曲线以 $\text{mean} \pm \text{SEM}$ 表示，采用**双因素方差分析（two-way ANOVA）联合 Bonferroni 事后检验**；组织取材窗口为接种后 **Day 10–14**（肿瘤体积相近时） |
| **$\text{CD8}^+$ T 细胞体内清除** | 腹腔注射 6 剂：Day -1（**300 $\mu$g**），Day 1/4/8/12/16（各 **200 $\mu$g**）；MC38 实验用抗 CD8a（Clone `2.43`）vs Rat IgG2b（Clone `LTF-2`）；PHD3-OE 实验用抗 CD8b（Clone `53-5.8`）vs Rat IgG1（Clone `TNP6A7`） | Day 3、10、18 颊静脉采血，用非竞争性 CD8 表位抗体流式验证清除效率 |
| **脂质染色与体外脂肪酸摄取** | **中性脂质**：HCS LipidTOX Deep Red（1:200，MACS buffer，37 °C 孵育 1 h）；**棕榈酸摄取**：离体 TIL 或解离肿瘤细胞于 R2 培养基（含 2% FBS）中加 **1 $\mu$M BODIPY FL C16**，37 °C 过夜孵育后流式检测 gMFI（注：原文 PDF 字符提取将 $\mu$M 误识别为 mM，据 ThermoFisher D3821 标准工作浓度及生理脂毒阈值核实应为 1 $\mu$M） | 体外 T 细胞增殖：50,000 个 CTV 标记初始 $\text{CD8}^+$ T 细胞/孔，板包被 $\alpha$CD3/$\alpha$CD28（1–8 $\mu$g/mL），去脂血清（Charcoal-stripped FBS）中补充 BSA 偶联棕榈酸 + 油酸（6:1 摩尔比，各 **100 $\mu$M**；MC38 体外增殖实验为各 **200 $\mu$M**） |
| **单细胞 RNA-seq（scRNA-seq）** | Day 12 MC38 肿瘤经 Collagenase P（2 mg/mL）+ DNase I（50 $\mu$g/mL）消化，CD45 磁珠正选；每样本混合 3 只小鼠肿瘤（最终 2 个 CD 样本即 $n=6$，1 个 HFD 样本即 $n=3$，另 1 个 HFD 样本上机失败）；10X Chromium 3' v2，Illumina NextSeq500 75-bp PE | SoupX（v1.2.2）去除环境 RNA；质控过滤：400–2,500 基因、线粒体比例 0.25%–12%、UMI $\le 12,000$ → 保留 **9,104 个细胞 × 13,484 基因**（CD 5,721 + HFD 3,383）；`sctransform` + CCA 整合，前 48 个 PC 行 UMAP，Louvain（`resolution = 0.5`）；VISION（v2.1.0）计算 61 个 KEGG 代谢特征与 MSigDB C7 免疫特征 |
| **循环免疫荧光（CyCIF）** | FFPE 切片，7 例 CD + 7 例 HFD 共 14 张 MC38 切片，4 轮循环共 **23-plex** 抗体（免疫谱系 + 代谢酶/转运体 + 增殖/信号）；CyteFinder 20x 扫描，BaSiC 平场校正 + ASHLAR 拼接 + U-Net 细胞分割 | 高斯核密度估计剔除周围脂肪组织；t-SNE + HDBSCAN 聚类得 9 类细胞；采用**泊松圆盘采样（Poisson-disc sampling）**生成同数量均匀随机零分布，计算归一化空间重叠度 |
| **TMT 深度定量蛋白组** | Day 12 分选活 $\text{CD45}^-\text{GFP}^+$ MC38 肿瘤细胞（每通道混合 3 只小鼠，CD 与 HFD 各 5 通道组成 **TMT10-plex**）；LysC + Trypsin 酶解，基础反相色谱 96 组分棋盘合并为 12 非相邻组分，**Orbitrap Lumos + FAIMS（40/60/80 CV）+ SPS-MS3** | 共鉴定定量 **7,178 种蛋白**（蛋白水平 FDR < 1%）；fgsea（v1.14.0）按 $\log_2\text{FC} \times (-\log_{10} p)$ 预排序富集 Hallmark 通路；ProteomeXchange: `PXD019495` |
| **TIF 提取与 LC-MS 代谢/脂质组** | Day 12–14 肿瘤包裹尼龙滤网，**400 g、4 °C 离心 15 min** 收集肿瘤间质液（TIF）；**极性代谢物**：HILIC（XBridge BEH Amide）+ Q Exactive（140,000 分辨率）；**游离脂肪酸（FFA）**：离子对反相 Luna C8 + Exactive 负离子模式（100,000 分辨率）；**脂质组**：Kinetex evo C18 + Q Exactive HF-X 正离子模式（内标 4 $\mu$M TAG 19:0/19:0/19:0） | 以丙氨酸归一化的 $\text{NAD}^+$ 信号对比 TIF 与全肿瘤组织裂解液，验证 TIF 几乎无胞内内容物污染；GEO SuperSeries: `GSE157999` |

---

## 2. 逐图深度拆解与核心机制剖析

### 2.1 Figure 1：HFD 加速肿瘤生长严格依赖于肿瘤免疫原性与 $\text{CD8}^+$ T 细胞

![ringel2020_fig1](../attachments/Zotero/ringel2020Obesity/ringel2020_fig1.webp)

**逐 Panel 深度解析**：
- **Panel A（实验设计）**：5 周龄 C57BL/6J 雌鼠随机分组饲喂 CD（13.2% kcal 脂肪）或 HFD（60% kcal 脂肪）8–10 周后皮下接种 $10^5$ MC38 结直肠腺癌细胞。HFD 小鼠体重显著增加，出现高胆固醇血症、轻度高血糖及血浆瘦素（Leptin）、抵抗素（Resistin）、脂联素（Adiponectin）与 IL-6 水平改变，但**进食与空腹胰岛素水平均无显著差异**（Figure S1C–I），提示本研究中的肥胖模型尚未进展至严重高胰岛素血症，从而排除了高胰岛素直接促肿瘤增殖的单一解释。
- **Panel B–E（跨癌种免疫原性梯度验证）**：HFD 对不同同系肿瘤模型生长动力学的影响呈现清晰的**免疫原性依赖梯度**——强免疫原性的 MC38（Panel B）与原位乳腺腺癌 E0771（Panel C）在 HFD 小鼠中显著加速生长（$p \le 0.0001$）；中度免疫原性的 B16 黑色素瘤在 HFD 下仅呈现中等程度加速（Panel D）；而低免疫原性的 Lewis 肺癌（LLC）在 CD 与 HFD 组之间**完全无差异**（Panel E）。进一步地，当给 B16 细胞外源表达强模型抗原卵清蛋白（B16-OVA-RFP）以人为提高其免疫原性后，即便在接种后第 11 天早期，HFD 组肿瘤体积也已显著大于 CD 组（Figure S1J）。在 BALB/cJ 品系中，CT26 结肠癌受 HFD 加速，而 RENCA 肾癌无变化（Figure S1K–L）。
- **Panel F–G（遗传与抗体清除因果证明）**：在缺乏成熟 $\alpha\beta$ T 细胞的 **TCR$\alpha$-KO 小鼠**中，尽管 HFD 仍诱导了与野生型（WT）相同的体重增长（Figure S1B），CD 与 HFD 组 MC38 肿瘤生长曲线却**完全重合**（Panel F）。同样，使用抗 CD8a 抗体（Clone `2.43`）体内清除 $\text{CD8}^+$ T 细胞后，HFD 组与 CD 组的肿瘤生长差异彻底消失（Panel G）。值得注意的是，虽然清除 $\text{CD8}^+$ T 细胞在两组均加速了肿瘤生长，但 **HFD 组在清除前后的增速差值显著小于 CD 组**（Figure S1O–P），直接证明 HFD 环境下内源性 $\text{CD8}^+$ T 细胞的抗肿瘤控制能力本就处于高度受损状态。

| 肿瘤模型 | 宿主品系 | 接种细胞数与部位 | 免疫原性等级 | HFD 促瘤效应 | 瘤内 $\text{CD8}^+$ TIL 变化 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MC38**（结直肠腺癌） | C57BL/6J | $10^5$，腹部皮下 | 高 | 显著加速（$****$） | 比例/数量↓，Ki67/ICOS/PD-1/GZMB↓，C16 摄取↓ |
| **E0771**（乳腺腺癌） | C57BL/6J | $2\times 10^5$，乳腺脂肪垫原位 | 高 | 显著加速（$****$） | 比例未变，GZMB/PD-1↓，C16 摄取↓ |
| **B16-OVA-RFP**（黑色素瘤+模型抗原） | C57BL/6J | $2.5\times 10^5$，皮下 | 高（人工增强） | 第 11 天即显著增大 | 比例↓，GZMB/PD-1↓，C16 摄取↓ |
| **B16**（野生型黑色素瘤） | C57BL/6J | $10^5$，皮下 | 中等 | 中度加速 | 原文未单独报告流式（以 B16-OVA 替代） |
| **LLC**（Lewis 肺癌） | C57BL/6J | $10^5$，皮下 | 低 | **无显著差异（ns）** | 原文未报告 |
| **CT26**（结肠癌） | BALB/cJ | $2.5\times 10^5$，皮下 | 高 | 显著加速 | $\text{CD8}^+$ 浸润与 GZMB 无显著变化（提示存在菌株/模型特异性机制） |
| **RENCA**（肾腺癌） | BALB/cJ | $2.5\times 10^5$，皮下 | 低/中 | **无显著差异（ns）** | 原文未报告 |

---

### 2.2 Figure 2：HFD 特异性削减瘤内 $\text{CD8}^+$ T 细胞数量并抑制其活化与杀伤功能

![ringel2020_fig2](../attachments/Zotero/ringel2020Obesity/ringel2020_fig2.webp)

**逐 Panel 深度解析**：
- **Panel A–D（微环境特异性的 $\text{CD8}^+$ TIL 数量锐减）**：为排除肿瘤体积差异带来的次级效应，作者选择在接种后 Day 10–14、CD 与 HFD 组肿瘤大小尚相近的时间窗进行流式分析（Panel A）。HFD 显著降低瘤内 $\text{CD45}^+$ 白细胞中 $\text{CD8}^+$ T 细胞的比例，而**脾脏和引流淋巴结（dLN）中无此变化**（Panel B），说明该表型严格局限于 TME。利用 GFP 标记的 MC38 细胞计算绝对细胞比值发现，HFD 显著降低了白细胞/肿瘤细胞比值（Panel C，$p=0.052$）以及 $\text{CD8}^+$ T 细胞/肿瘤细胞比值（Panel D，$p \le 0.01$）。相比之下，$\text{CD4}^+$ T 细胞/肿瘤细胞比值、Treg 占 $\text{CD4}^+$ 比例及 NK 细胞数均无显著变化，从而导致瘤内 $\text{CD8}^+/\text{Treg}$ 比值下降（Figure S2C–F）。尽管 $\text{CD11b}^+$ 髓系细胞（含 $\text{GR1}^+\text{CD11b}^+$ MDSC 与 $\text{F4/80}^+\text{GR1}^-\text{CD11b}^+$ TAM）占白细胞比例相对上升，但由于总白细胞浸润减少，其相对于肿瘤细胞的绝对数量比值并未增加（Figure S2G–J）；同时 $\text{CD11c}^+$ 树突状细胞比例及其 MHC-I、MHC-II、CD40 表达，以及肿瘤细胞表面的 MHC-I 和 PD-L1 表达均不受饮食影响（Figure S2K–P）。
- **Panel E–L（活化受阻表型而非典型终末耗竭）**：⭐ HFD 组 MC38 瘤内 $\text{CD8}^+$ TIL 表现出增殖标志物 **Ki67 显著下降**（Panel E）、共刺激受体 **ICOS 下降**（Panel F），以及激活诱导型共抑制受体 **PD-1 同步下降**（Panel G）。共刺激与共抑制受体的**同步下调**强烈提示 T 细胞在 HFD 微环境中遭遇了**活化障碍（Activation Defect）**，而非典型的 $\text{PD-1}^\text{hi}$ 终末耗竭。与之吻合，细胞毒效应分子**颗粒酶 B（GZMB）表达显著降低**（Panel H–I）。经离体 PMA/离子霉素刺激后，IFN$\gamma$（Panel J）与 TNF$\alpha$（Panel K）产生能力未受损，而与早期/未充分分化状态相关的 **IL-2 产生反而升高**（Panel L，$p \le 0.05$）。
- **Panel M–N 与离体对照**：E0771（Panel M）与 B16-OVA-RFP（Panel N）模型中均重现了 HFD 导致瘤内 $\text{CD8}^+$ TIL 的 GZMB 与 PD-1 显著下降。尤为关键的是，将 HFD 与 CD 小鼠脾脏初始 $\text{CD8}^+$ T 细胞取出进行体外抗 CD3/CD28 抗体刺激后，HFD 来源 T 细胞的增殖、GZMB 与 Ki67 表达**与 CD 组相当甚至更优**（Figure S2Y–AA）。这铁证如山地排除了肥胖导致 T 细胞内源性缺陷的可能，将致病根源牢牢锁定于**体内局部 TME 的代谢微环境**。

---

### 2.3 Figure 3：单细胞代谢图谱揭示免疫浸润细胞的全局与细胞特异性代谢重编程

![ringel2020_fig3](../attachments/Zotero/ringel2020Obesity/ringel2020_fig3.webp)

**逐 Panel 深度解析**：
- **Panel A–C（9,104 个 $\text{CD45}^+$ 白细胞单细胞图谱）**：对 Day 12 MC38 肿瘤中磁珠分选的 $\text{CD45}^+$ 白细胞进行 10X scRNA-seq，质控整合后获得 9,104 个细胞（CD 5,721 + HFD 3,383），无监督聚类解析出 16 个免疫/基质细胞亚群（Panel B），涵盖 M2 样 TAM（#0、#3、#7、#10、#12）、中性粒细胞（#1）、MDSC（#4）、M1 样 TAM（#2、#5）、单核细胞（#6、#9）、树突状细胞（#11、#14）、T 淋巴细胞（#8）、NK 细胞（#13）及少量基质细胞（#15）。比例统计再次确认 HFD 显著减少淋巴细胞浸润（$****$），同时促免疫髓系细胞比例亦发生变化（Panel C）。
- **Panel D–I（VISION 投影 61 条 KEGG 代谢与信号通路）**：在全局层面（Panel D），CD 肿瘤白细胞显著富集**糖代谢通路**（果糖/甘露糖代谢、糖酵解/糖异生、半乳糖代谢、磷酸肌醇代谢）及**氧化还原通路**（半胱氨酸/甲硫氨酸代谢、磷酸戊糖途径）；而 HFD 肿瘤白细胞则全局富集**脂质与胆固醇代谢**（鞘糖脂生物合成、类固醇合成、脂肪酸代谢、TCA 循环）及叶酸合成。分亚群散点图（Panel E–G）揭示了精细的细胞特异性：糖酵解/糖异生在 16 个亚群中有 9 个在 CD 中显著富集（Panel F），脂肪酸代谢在多个亚群中偏向 HFD（Panel G）；而氧化磷酸化（OXPHOS）在 T 细胞等 4 个亚群中偏向 CD，却在 M2 巨噬细胞（#10）中偏向 HFD（Figure S3F）。在信号通路上，胰岛素与 mTOR 信号仅在部分髓系亚群中随 HFD 富集（Figure S3I–J），而在 T 淋巴细胞（#8）中，HFD 导致**趋化因子信号（Panel H）与 TCR 信号（Panel I）显著下调**。
- **Panel J–N（$\text{CD8}^+$ T 细胞精细重聚类与代谢-活化耦联）**：将 Cluster #8 重新聚类为 4 个 T 细胞亚群（Panel J）：**T-0 `Tim3+` 细胞毒 $\text{CD8}^+$ T 细胞**、T-1 $\text{CD4}^+$ T 细胞、T-2 `Slamf6+` 干性祖细胞 $\text{CD8}^+$ T 细胞及 T-3 增殖期 $\text{CD8}^+$ T 细胞。在全部 $\text{CD8}^+$ T 细胞中（Panel K），CD 组显著富集与 T 细胞活化密切相关的糖代谢、精氨酸/脯氨酸代谢、谷胱甘肽及 OXPHOS 通路；而 HFD 组则上调支链氨基酸降解、叶酸与 $\alpha$-亚麻酸/脂肪酸代谢特征。聚焦主群 T-0 `Tim3+` 细胞毒 $\text{CD8}^+$ T 细胞，CD 组最显著上调的前 5 个差异基因全部为经典效应/趋化基因：**`Gzmb`、`Tnfrsf9`（4-1BB）、`Ifng`、`Ccl3`、`Ccl4`**（Panel L）。通过 VISION 计算 MSigDB C7 免疫特征的自相关系数 $C' = 1 - C$（Geary's $C$，Panel M）发现，HFD 组显著偏向**未刺激/初始 T 细胞特征**，而 CD 组偏向**已刺激活化特征**。更为深刻的是，在 HFD 微环境中，$\text{CD8}^+$ T 细胞的碳代谢通路评分与 TCR 信号及活化特征（`GSE15324`）呈**更强的统计学相关性**（Panel N），表明在肥胖造成的代谢高压下，单个 T 细胞的代谢状态成为限制其活化的直接瓶颈。

---

### 2.4 Figure 4：23-plex CyCIF 空间成像揭示 HFD 加剧 $\text{CD8}^+$ T 细胞被排斥出 GLUT1 高表达生态位

![ringel2020_fig4](../attachments/Zotero/ringel2020Obesity/ringel2020_fig4.webp)

**逐 Panel 深度解析**：
- **Panel A–C（亚细胞分辨率 23-plex CyCIF 图谱）**：对 7 例 CD 与 7 例 HFD MC38 肿瘤 FFPE 切片进行 4 轮循环免疫荧光成像，涵盖免疫谱系、代谢酶及增殖标志物（Panel A）。经高斯核密度剔除周围脂肪组织与 U-Net 分割后，通过 t-SNE 与 HDBSCAN 识别出 9 类空间细胞群体（Panel B–C），包括 $\text{CD8}^+$ T 细胞（#7.0）、$\text{CD4}^+$ Tconv（#4.0）、Treg（#5.0）、$\text{TCF1}^+\text{EOMES}^+$ 双阴性细胞（#3.0）、三类髓系细胞（#0.0、#8.1、#8.3）以及两类肿瘤/基质群——其中 **#8.0 为高表达 GLUT1、ACO2、VDAC1 的代谢活跃肿瘤/基质亚群**，#8.2 为常规肿瘤/基质细胞。CyCIF 独立证实 HFD 肿瘤内 $\text{CD8}^+$ T 细胞总数减少，但并未出现传统的“肿瘤边缘滞留型排斥”（Figure S4C）。
- **Panel D–I（空间代谢异质性与泊松圆盘零分布检验）**：全切片空间映射揭示了一个极为引人注目的组织学规律：⭐ ==糖酵解标志物（GLUT1、PKM2、LDH）在肿瘤内部呈高度非均匀的斑块状分布（明暗交替），而线粒体/谷氨酰胺代谢标志物（GLUD1、ACO2、COX4、VDAC1）则呈全切片均质分布==（Panel D，Figure S4D）。为定量评估 T 细胞是否主动回避高糖酵解微区，作者将实测 $\text{CD8}^+$ T 细胞坐标（Panel E–F）与**泊松圆盘采样（Poisson-disc sampling）**生成的同数量二维均匀随机模拟零分布（Panel G）进行比对，并计算经细胞密度校正后的归一化重叠度（Normalized Overlap = 实测重叠比例 $-$ 模拟期望重叠比例）。结果显示：
  1. 在两种饮食下，$\text{CD8}^+$ 与 $\text{CD4}^+$ T 细胞落入 GLUT1-high 区的比例均显著低于随机期望（空间排斥），但在 ACO2-high 区及 $\text{CD11b}^+\text{LY6G}^+$ 髓系细胞中均无此排斥（Figure S4F–H）。
  2. 对比饮食组间差异发现，⭐ ==HFD 显著进一步降低了 $\text{CD8}^+$ T 细胞与 GLUT1-high 区的归一化重叠度（Panel H，$p \le 0.05$）==，$\text{CD4}^+$ T 细胞亦呈相同下降趋势（Panel I，$p = 0.14$）。这意味着肥胖不仅减少了瘤内 $\text{CD8}^+$ T 细胞总量，还重塑了局部代谢生态位互作，将残存的 $\text{CD8}^+$ T 细胞进一步“驱离”高代谢活性的肿瘤区域。

---

### 2.5 Figure 5：Bulk RNA-seq 与脂肪酸摄取功能实验揭示肿瘤与 $\text{CD8}^+$ TIL 的不对称代谢适应

![ringel2020_fig5](../attachments/Zotero/ringel2020Obesity/ringel2020_fig5.webp)

**逐 Panel 深度解析**：
- **Panel A–F（高度不重叠的转录响应与 *Phd3* 的发现）**：对 Day 12 MC38-GFP 肿瘤流式分选的 $\text{GFP}^+$ 肿瘤细胞、$\text{CD8}^+$ TIL 及 dLN $\text{CD8}^+$ T 细胞进行 Bulk RNA-seq。主成分分析（Panel A）显示 PC1（解释 47.9% 方差）清晰区分肿瘤 TIL 与 dLN T 细胞，而 PC2（6.4% 方差）仅在 TIL 中将 HFD 与 CD 明显分开，再次印证饮食对 T 细胞的影响具有 **TME 特异性**。令人震惊的是，在 FDR < 0.05 的严格阈值下，$\text{CD8}^+$ TIL 中仅有 **4 个基因**随 HFD 显著差异表达（Panel B）：3 个下调（**`Elovl6`**、**`Dgat1`**、**`Cherp`**），1 个上调（**`Ldlrap1`**），其中 3 个与脂肪酸延伸、甘油三酯合成及胆固醇内吞相关。而在肿瘤细胞中，有 32 个基因显著差异表达（GSEA 显示 CD 组富集缺氧与 TNF$\alpha$/NF-$\kappa$B 炎症通路，Figure S5C）；即使放宽至未校正 $p < 0.01$，肿瘤细胞与 $\text{CD8}^+$ TIL 的 703 个差异基因中也仅有 12 个重叠（Figure S5D）。在超过 1,800 个四类 GO 代谢基因中（Panel C），HFD 肿瘤细胞最显著下调的核心代谢调控因子为 **`Phd3`（*Egln3*，脯氨酰羟化酶 3）**与 `Nmnat2`；qPCR 证实至 Day 23 晚期肿瘤中 `Phd3` 仍持续显著下调（Panel D，$p \le 0.0001$），而其在 $\text{CD8}^+$ TIL 中的表达完全不受饮食影响（Panel E–F）。
- **Panel G–J（反向的 FAO 与糖酵解转录程序）**：结合 Haigis 实验室既往里程碑工作（German et al., 2016 *Mol. Cell*）——PHD3 通过羟基化激活 ACC2 从而抑制长链脂肪酸进入线粒体氧化——作者比对了 FAO 基因面板（`Phd3`、`Cpt1a`、`Cact`、`Acadvl`、`Echs1`、`Acaa2`、`Etfa`、`Lipa`）：HFD 肿瘤细胞呈现**促进 FAO 的整体上调趋势**（Panel G），而 $\text{CD8}^+$ TIL 完全缺乏该上调甚至部分下调（Panel H）。相反，糖酵解基因面板（`Hk1`–`Ldha`）在 HFD 肿瘤细胞中呈整体下降趋势（Panel J），而在 $\text{CD8}^+$ TIL 中变化微弱（Panel I）。
- **Panel K–S（C16-BODIPY 离体脂肪酸摄取与中性脂储存的功能分化）**：LipidTOX 中性脂质染色显示，CD 与 HFD 组肿瘤细胞及 $\text{CD8}^+$ TIL 的胞内脂滴储存均无显著差异（Panel K–L），说明肿瘤摄取的脂质并非囤积为惰性脂滴，而是被高速氧化消耗。采用荧光标记棕榈酸（C16-BODIPY）测定离体脂肪酸摄取率发现：⭐ ==HFD 来源的 MC38-RFP 肿瘤细胞棕榈酸摄取显著飙升（Panel M，$p \le 0.001$），而同一肿瘤内的 $\text{CD44}^+\text{CD8}^+$ TIL 棕榈酸摄取却显著下降（Panel N、P，$p \le 0.05$）==，且 dLN 中 $\text{CD8}^+$ T 细胞无变化（Panel N–O）。该**“肿瘤摄取升、$\text{CD8}^+$ TIL 摄取降”**的不对称适应在 B16-OVA-RFP（Panel Q–R）与 E0771（Panel S）模型中完美复现，且同一肿瘤中的 $\text{CD11b}^+$ 髓系细胞并未降低脂肪酸摄取（Figure S5G–I），凸显了 $\text{CD8}^+$ T 细胞的独特脆弱性。
- **Panel T–U（细胞类型特异性的游离脂肪酸依赖性）**：在缺乏脂肪酸的活性炭吸附去脂血清（Charcoal-stripped FBS）中激活初始 $\text{CD8}^+$ T 细胞，外源补充 BSA 偶联棕榈酸+油酸（各 100 $\mu$M）在 48 h 与 72 h 均**显著提升 $\text{CD8}^+$ T 细胞的扩增指数**（Panel T–U，2 与 4 $\mu$g/mL $\alpha$CD3/CD28 下 $p \le 0.0001$）；反之，在体外补充各 200 $\mu$M FFA 对 MC38 肿瘤细胞的增殖毫无影响（Figure S5J）。这一正反对照直接证明：**活化增殖中的 $\text{CD8}^+$ T 细胞对微环境游离脂肪酸供应高度敏感，而肿瘤细胞却具备极强的代谢弹性。**

| 比较维度 | HFD 肿瘤细胞（MC38） | HFD 浸润 $\text{CD8}^+$ T 细胞（TIL） | 生物学与免疫代谢意义 |
| :--- | :--- | :--- | :--- |
| **核心调控基因 `Phd3` (*Egln3*)** | **显著下调**（Day 12 RNA-seq & Day 23 qPCR $****$） | 无显著变化（ns） | 肿瘤细胞主动松开 FAO 分子刹车 |
| **转录组差异广度（FDR < 0.05）** | 32 个基因；FAO 基因群整体上升，糖酵解基因群整体下降 | 仅 4 个基因（`Elovl6`/`Dgat1`/`Cherp`↓，`Ldlrap1`↑）；无 FAO 适应性上调 | 高度不重叠（$p<0.01$ 时仅 12/703 重叠），代谢可塑性严重不对称 |
| **脂肪酸摄取（C16-BODIPY）** | **显著升高**（MC38 $***$，B16-OVA $*$） | **显著降低**（MC38 $*$，B16-OVA $***$，E0771 $***$；dLN 无变化） | 肿瘤在微环境脂质拔河中占据绝对优势 |
| **胞内中性脂储存（LipidTOX）** | 无显著变化（ns） | 无显著变化（ns） | 肿瘤摄取的 FFA 直接送入线粒体氧化而非惰性储脂 |
| **体外去脂血清补充 FFA 响应** | 增殖无显著变化（ns，200 $\mu$M） | 活化扩增指数**显著提升**（$****$，100 $\mu$M） | $\text{CD8}^+$ T 细胞在活化增殖期对游离脂肪酸高度依赖 |
| **抗原呈递/共抑制分子** | MHC-I、PD-L1 及抗原呈递基因/蛋白均无变化 | Ki67↓、ICOS↓、PD-1↓、GZMB↓、IL-2↑ | 排除肿瘤抗原呈递丧失，锁定代谢驱动的 T 细胞活化缺陷 |

---

### 2.6 Figure 6：TMT 深度定量蛋白组与脂质组学揭示肿瘤 FAO 引擎全面激活与 TIF 中性脂富集

![ringel2020_fig6](../attachments/Zotero/ringel2020Obesity/ringel2020_fig6.webp)

**逐 Panel 深度解析**：
- **Panel A–F（7,178 蛋白 TMT10-SPS-MS3 深度蛋白组）**：对分选的 Day 12 $\text{CD45}^-\text{GFP}^+$ MC38 肿瘤细胞行 TMT10 定量蛋白组分析（Panel A），PCA 与层次聚类清晰分离 CD 与 HFD 样本（Figure S6A–B）。Hallmark GSEA 显示（Panel B），HFD 肿瘤细胞最显著富集 **Adipogenesis、Fatty Acid Metabolism、Cholesterol Homeostasis 与 Oxidative Phosphorylation**，而 CD 肿瘤细胞富集 E2F Targets、G2M Checkpoint、IFN$\alpha$/IFN$\gamma$ Response（反映 CD 组更强的 $\text{CD8}^+$ T 细胞浸润与 IFN$\gamma$ 暴露）。具体到酶谱（Panel C–F）：
  - **显著上调的脂肪酸摄取与 $\beta$-氧化蛋白**：跨膜转运体 **`SLC27A1`**（FATP1）、胞质脂肪酸结合蛋白 **`FABP5`**、线粒体外膜限速酶 **`CPT1A`**、中链酰基-CoA 合成酶 **`ACSM3`**，以及线粒体 $\beta$-氧化核心酶 **`ACADVL`**（极长链酰基-CoA 脱氢酶）、**`ECHS1`**（烯酰-CoA 水合酶）、**`ACAA2`**（3-酮脂酰-CoA 硫解酶）和电子转移黄素蛋白 **`ETFB`**；下游 TCA 循环酶 **`IDH2`、`IDH3G`、`SUCLG2`、`FH`** 同步上调。
  - **显著下调的糖酵解关键酶**：不可逆起始酶 **`HK1`**、不可逆限速酶 **`PFKP` / `PFKM`** 及 **`LDHB`** 均显著下调（仅 `GAPDH` 与 `ENO1` 轻度上调）。
  - **无变化对照**：脂肪酸从头合成（De novo lipogenesis）蛋白（Figure S6C）及抗原加工呈递蛋白（Figure S6E）均无显著改变，确证 HFD 肿瘤细胞采取的是**“外源掠夺 + 线粒体燃烧”**而非“从头合成”策略。
- **Panel G–J（血浆 vs TIF 靶向脂质组学）**：对比血浆、TIF 与分选肿瘤细胞的脂质组发现，肿瘤细胞内部脂质稳态变化甚微（Figure S6F），而血浆与 TIF 变化显著（Figure S6G–H）。正常情况下，TIF 代谢物与血浆呈线性缩放关系（全脂质 TIF/血浆比值在 CD vs HFD 间 Pearson $r = 0.8071, p < 0.0001$）；但作者敏锐发现 **TAG 与 DAG 严重偏离对角线**——剔除 TAG 和 DAG 后，CD 与 HFD 间的相关性骤升至 **$r = 0.9543$**（Figure S6I–M）。具体看丰度最高的 4 种 DAG（`C34:1`、`C34:2`、`C36:2`、`C36:3`）与 4 种 TAG（`C52:2`、`C52:3`、`C54:3`、`C54:4`）：它们在**血浆中无显著饮食差异**（Panel G、I），却在 **HFD 肿瘤 TIF 中高度显著富集**（Panel H、J，TAG 全部 $p \le 0.0001$）。进一步检测局部[[脂蛋白脂肪酶|Lipoprotein Lipase (LPL)]]活性发现，CD 与 HFD 肿瘤均具备稳定的 LPL 活性（虽低于心肌阳性对照，但两组间无差异，Figure S6N），说明 HFD 肿瘤微环境持续通过局部脂解将富集的 TAG/DAG 水解为可供细胞摄取的游离脂肪酸。

![ringel2020_illust2_phd3_acc2_cpt1_axis](../attachments/Zotero/ringel2020Obesity/ringel2020_illust2_phd3_acc2_cpt1_axis.webp)

> [!tip] 原理插图导读：PHD3–ACC2–丙二酰-CoA–CPT1A 亚细胞分子开关
> 上图拆解了肿瘤细胞线粒体外膜的经典代谢门控机制。细胞内存在两种乙酰-CoA 羧化酶同工酶：**ACC1** 位于胞质，提供脂肪酸从头合成底物；**ACC2** 借其 N 端疏水跨膜结构域锚定于**线粒体外膜**，与 CPT1A 形成亚细胞微区耦联 [背景补充]。在 CD 或 PHD3 过表达条件下，PHD3 消耗 $\text{O}_2$ 与 $\alpha$-酮戊二酸（$\alpha$-KG）羟基化 ACC2 的特定脯氨酸残基并激活其催化活性，在线粒体外膜局部生成高浓度丙二酰-CoA，变构锁死 CPT1A，抑制长链脂酰-CoA 跨膜进入基质；而在 HFD 肥胖微环境中，肿瘤细胞下调 PHD3 彻底松开这一“分子刹车”，与蛋白组上调的 SLC27A1/FABP5/CPT1A/$\beta$-氧化酶协同，将线粒体推向高速脂质燃烧状态。

#### 核心生化计量与调控热力学方程

1. **PHD3（*Egln3*）催化的 ACC2 脯氨酸羟基化激活反应**（需 $\text{Fe}^{2+}$ 与抗坏血酸维持还原态）[背景补充]：
$$\text{ACC2-Pro} + \text{O}_2 + \alpha\text{-Ketoglutarate} \xrightarrow{\text{PHD3},\ \text{Fe}^{2+}} \text{ACC2-Hyp (Active)} + \text{Succinate} + \text{CO}_2$$

2. **激活态线粒体外膜 ACC2 生成丙二酰-CoA（CPT1A 内源性变构抑制剂）**：
$$\text{Acetyl-CoA} + \text{HCO}_3^- + \text{ATP} \xrightarrow{\text{ACC2-Hyp (Biotin)}} \text{Malonyl-CoA} + \text{ADP} + \text{P}_i$$

3. **CPT1A 催化的长链脂酰肉碱跨线粒体外膜限速步（受 Malonyl-CoA 变构抑制）**：
$$\text{Long-Chain Acyl-CoA} + \text{L-Carnitine} \xrightleftharpoons[\text{Inhibited by Malonyl-CoA}]{\text{CPT1A (OMM)}} \text{Long-Chain Acylcarnitine} + \text{CoA-SH}$$

4. **棕榈酸（C16:0）经活化和线粒体 $\beta$-氧化完全降解为乙酰-CoA 的化学计量总式**（消耗 2 个高能磷酸键活化，经 7 轮 $\beta$-氧化，每轮由 ACADVL/ECHS1/HADH/ACAA2 催化并经 ETFB 将电子递交呼吸链）[背景补充]：
$$\text{Palmitate (C16:0)} + 8\,\text{CoA-SH} + \text{ATP} + 7\,\text{FAD} + 7\,\text{NAD}^+ + 7\,\text{H}_2\text{O} \longrightarrow 8\,\text{Acetyl-CoA} + \text{AMP} + \text{PP}_i + 7\,\text{FADH}_2 + 7\,\text{NADH} + 7\,\text{H}^+$$

---

### 2.7 Figure 7：肿瘤细胞过表达 PHD3 逆转 TIF 脂质耗竭与肥胖免疫抑制，及人类 TCGA 临床映射

![ringel2020_fig7](../attachments/Zotero/ringel2020Obesity/ringel2020_fig7.webp)

**逐 Panel 深度解析**：
- **Panel A–G（“脂质区室悖论”与 PHD3-OE 对 TIF 游离脂肪酸的精准回补）**：作者利用 400 g 离心纯化 Day 14 MC38 肿瘤的 TIF（通过丙氨酸归一化 $\text{NAD}^+$ 信号远低于全肿瘤组织验证极低胞内污染，Figure S7I），结合离子对反相 LC-MS 精准定量血浆与 TIF 中的游离脂肪酸（Panel A）。结果揭示了一个颠覆直觉的**脂质区室悖论**：
  - 在**外周血浆**中，HFD 显著推高了棕榈酸（C16:0，Panel B，$p \le 0.05$）和油酸（C18:1，Panel C，$p \le 0.0001$）等多种循环 FFA（Figure S7J）。
  - 然而在**肿瘤间质液 TIF** 中，HFD 反而导致多种长链与多不饱和游离脂肪酸**显著下降**（Panel D，包括 `C16:0`、`C17:0`、`C18:4`、`C20:5`、`C22:5`、`C22:6`、`C24:6`，$p < 0.05$），而 TIF 中绝大多数极性代谢物并无饮食差异！
  - 为检验该悖论是否由肿瘤细胞丢失 PHD3 驱动，作者在 MC38 中慢病毒过表达 C 端 FLAG 标记的 PHD3（MC38 PHD3-OE）。体外表征证实 PHD3-OE **显著提高 ACC2 脯氨酸羟基化水平**（IP-WB，Figure S7B），且**不改变 MC38 体外增殖速率、MHC-I 或 PD-L1 表达**，但显著降低了 HFD 荷瘤小鼠 MC38 细胞的离体 C16-BODIPY 摄取（Figure S7C–H）。代谢组学给出决定性证据：PHD3-OE 对 CD 组 TIF 的 FFA 毫无影响（Panel E），却在 **HFD 组 TIF 中显著回升了棕榈酸（C16:0）、油酸（C18:1）及二十碳一烯酸（C20:1）**（Panel F–G），成功将 HFD TIF 中的棕榈酸浓度恢复至 CD 对照水平！
- **Panel H–M（非细胞自主抗肿瘤免疫救援闭环）**：
  - **同鼠双侧成对免疫荧光验证（Panel H–J）**：在同一只 CD 或 HFD 小鼠的左、右腹部胁腹分别接种空载体（EV）与 PHD3-OE MC38 细胞（彻底消除宿主个体系统代谢差异），Day 12 冰冻切片双盲计数显示：CD 组双侧 $\text{CD8}^+$ T 细胞密度无差异，而 **HFD 组 PHD3-OE 侧的 $\text{CD8}^+$ T 细胞浸润密度（cells/$\text{mm}^2$）较同鼠 EV 侧显著升高**（Panel J，配对 $t$ 检验，$p \le 0.05$）。
  - **体内生长曲线与免疫依赖性验证（Panel K–M）**：在 WT 小鼠中，PHD3-OE 不影响 CD 组肿瘤生长，却**显著减缓 HFD 组肿瘤生长**（Panel K，$p \le 0.0001$）。至关重要的是，在 **TCR$\alpha$-KO 小鼠**（Panel L）及**抗 CD8b 抗体清除小鼠**（Panel M 右图）中，PHD3-OE 在 HFD 下的抑瘤优势**完全消失**！这构成了无懈可击的因果闭环：PHD3-OE 并非直接毒杀肿瘤细胞，而是通过阻断肿瘤细胞脂质掠夺、回补 TIF 游离脂肪酸，以**非细胞自主（Non-cell autonomous）方式**重新赋能 $\text{CD8}^+$ T 细胞控制肿瘤。
- **Panel N–Q（人类 TCGA 泛癌与结肠癌队列临床转化验证）**：
  - 在具完整 BMI 临床注释的 TCGA 结肠腺癌（COAD）队列中，**肿瘤组织的 `PHD3` 表达显著低于正常结肠组织**（Panel O，$p \le 0.0001$），且**肥胖患者（$\text{BMI} \ge 30\ \text{kg/m}^2$）肿瘤的 `PHD3` 表达显著低于非肥胖患者**（Panel N，$p \le 0.05$），而同家族的 `PHD1` 和 `PHD2` 无显著变化（Figure S7K）。
  - 利用 8 个 $\text{CD8}^+$ T 细胞谱系、趋化与细胞毒基因的 Z-score 总和计算 $\text{CD8}^+$ 免疫评分（注：Methods 文本列为 `CD3D, CD8A, CXCR3, GZMA, GZMB, GZMK, ICOS, PRF1`，而 Figure 7Q 热图实际标注为 `CD3E` 替代 `CD3D`），发现**重度肥胖 COAD 患者（$\text{BMI} \ge 35\ \text{kg/m}^2$）的 $\text{CD8}^+$ 免疫评分显著降低**（Panel P，$p \le 0.05$）。
  - 泛癌 GEPIA Spearman 分析显示，`PHD3` 表达与 `MHC-I` 及 `GZMB` 在多种人类癌种中显著正相关（Figure S7L–M）。将 COAD、PRAD（前列腺癌）、KIRC（肾透明细胞癌）、LUAD（肺腺癌）、THCA（甲状腺癌）及对照 SKCM（黑色素瘤）按 $\text{CD8}^+$ 特征聚类为“冷（Cold）”“中（Intermediate）”“热（Hot）”三类肿瘤，并以 `PHD3` 最低 10% 或 20% 百分位分层行 Fisher 精确检验：在 **5/6 癌种（COAD、PRAD、KIRC、LUAD、THCA）中，`PHD3` 低表达样本均显著富集于免疫“冷肿瘤”**（Panel Q，Figure S7N–O），而无关谷氨酰胺代谢基因 `GLUD1` 阴性对照与黑色素瘤 SKCM 均无显著富集。

![ringel2020_illust3_tme_spatial_lipid_paradox](../attachments/Zotero/ringel2020Obesity/ringel2020_illust3_tme_spatial_lipid_paradox.webp)

> [!tip] 原理插图导读：血浆–TIF 脂质区室悖论与 CyCIF 空间代谢排斥
> 上图将 Figure 4、Figure 6G–J 与 Figure 7A–G 的跨尺度空间/区室发现整合在同一视图中。左侧揭示了**“代谢汇（Metabolic Sink）”物理学直觉**：尽管 HFD 经循环向肿瘤间质输送了过量 TAG/DAG，且局部 LPL 持续水解产酸，但肿瘤细胞像大功率抽水泵一样以超高通量吞噬游离 FFA，使得稳态游离 FFA 浓度反而低于瘦鼠；右侧则展示了组织切片层面的空间代谢格局——$\text{CD8}^+$ T 细胞天然回避异质性 GLUT1 高表达生态位，而 HFD 进一步放大了这种空间排斥。

![ringel2020_illust4_causal_loop_clinical_translation](../attachments/Zotero/ringel2020Obesity/ringel2020_illust4_causal_loop_clinical_translation.webp)

> [!tip] 原理插图导读：免疫原性梯度、PHD3 因果救援闭环与 TCGA 临床转化
> 上图串联了全篇从表型建立（Figure 1）到因果闭环（Figure 7A–M）再到人类队列验证（Figure 7N–Q）的三级证据链。特别值得关注的是右下角关于**“黑色素瘤肥胖悖论（Obesity Paradox）”**的精妙呼应：临床观察与 Wang et al. (2019 *Nat. Med.*) 发现肥胖黑色素瘤患者对 PD-1/PD-L1 免疫检查点阻断（ICB）反而有更好响应，而本文恰好发现 SKCM 是 6 个检验癌种中**唯一不呈现 `PHD3` 低表达与冷肿瘤富集关联的癌种**，提示不同组织起源肿瘤对全身肥胖的代谢重编程策略存在高度癌种特异性。

---

## 3. 机制深度讨论、研究局限与领域横向对话

### 3.1 肿瘤代谢重编程与“肥胖免疫治疗悖论”的精细辨析

```mermaid
flowchart LR
    subgraph S1["本研究: MC38/E0771 皮下/原位模型 (Ringel 2020)"]
        A1["HFD 肿瘤细胞 PHD3↓ → FAO↑"] --> A2["TIF 游离 FFA 耗竭"]
        A2 --> A3["CD8+ TIL 脂质匮乏 & 活化障碍 (PD-1↓, GZMB↓)"]
    end
    subgraph S2["同期对比: PyMT 乳腺脂肪垫模型 (Zhang 2020 Cell Metab)"]
        B1["富含脂肪细胞的乳腺微环境"] --> B2["瘦素–STAT3 激活 CD8+ T 细胞 FAO↑, 糖酵解↓"]
        B2 --> B3["T 细胞效应功能受损"]
    end
    subgraph S3["临床悖论: B16/人类黑色素瘤 ICB (Wang 2019 Nat Med)"]
        C1["肥胖导致基线 T 细胞功能缺陷 & PD-1↑"] --> C2["抗 PD-1 阻断后重激活窗口更大"]
        C2 --> C3["TCGA-SKCM 中 PHD3 与冷肿瘤无关联"]
    end
    S1 -.->|"机制互补: 营养剥夺 vs 细胞因子信号"| S2
    S1 -.->|"癌种代谢异质性解释"| S3
```

1. **与 Zhang et al. (2020 *Cell Metab.*) 的机制分野**：Zhang 等人在乳腺脂肪垫自发 PyMT 模型中报道，肥胖通过瘦素–STAT3 轴驱动 $\text{CD8}^+$ T 细胞自身上调 FAO 并抑制糖酵解。Ringel 等人在 Discussion 中明确指出两者的关键生态位差异：PyMT 生长于脂肪细胞高度富集的乳腺脂肪垫中，且本研究在 MC38 $\text{CD8}^+$ TIL 中**既未观察到糖酵解基因随 HFD 下调（Figure 5I），也未观察到 FAO 基因上调（Figure 5H）**。这说明局部微环境的解剖脂质背景（脂肪细胞紧邻 vs 实体瘤间质）深刻决定了免疫细胞的代谢命运。
2. **与“活化障碍 vs 终末耗竭”的免疫学区分**：传统肿瘤免疫认为代谢应激主要驱动 T 细胞进入 $\text{PD-1}^\text{hi}\text{TIM-3}^+$ 终末耗竭；但本文发现 HFD 瘤内 $\text{CD8}^+$ TIL 同时下调 ICOS、Ki67、GZMB 与 **PD-1**，上调 IL-2，且离体刺激功能完好。这指向一种**可逆的早期活化/扩增受阻态**，也从机制上解释了为何单纯改善微环境游离脂肪酸（通过 PHD3-OE）即可迅速恢复抗肿瘤控瘤能力。
3. **关于 `CD3D` vs `CD3E` 的文本细微核查**：在 STAR★Methods 的 TCGA 分析段落中，作者将 8 个 $\text{CD8}^+$ 免疫特征基因列为 `CD3D, CD8A, CXCR3, GZMA, GZMB, GZMK, ICOS, PRF1`，而在 Figure 7Q 的热图行标签中实际展示为 `CD3E`（与其余 7 个基因一致）；两者均为 TCR/CD3 复合物核心亚基，不影响冷/热肿瘤聚类结论，但体现了精读时逐图核对的严谨价值。

> [!warning] 原文作者明确指出的 4 项核心局限（Limitations of Study）
> 1. **T 细胞状态定性尚待深化**：数据提示 HFD 诱导的是 T 细胞活化缺陷而非不可逆终末耗竭，但尚未通过表观遗传（如 ATAC-seq）或克隆追踪彻底解析其分化轨迹。
> 2. **PHD3-OE 救援的充分性与非 FAO 旁路**：尽管 PHD3-OE 提高了 ACC2 羟基化、降低了肿瘤脂肪酸摄取并回补了 TIF C16:0，但本文**未在体内直接通过同位素示踪（如 $^{13}\text{C}$-棕榈酸）正式证明**抑瘤效应完全且唯一由抑制肿瘤 FAO 介导（PHD3 亦报道参与 HIF、NF-$\kappa$B/IKK$\beta$、EGFR 等通路）。
> 3. **部分救援暗示多机制并存**：PHD3-OE 仅**部分**逆转了 HFD 导致的 $\text{CD8}^+$ TIL 减少与肿瘤加速生长，提示肥胖引发的系统性激素/细胞因子改变、髓系细胞（MDSC/M2 TAM）扩张，或异常代谢产生的抑制性下游代谢物可能协同参与免疫抑制。
> 4. **癌种与宿主异质性**：CT26（BALB/cJ）虽受 HFD 加速但 $\text{CD8}^+$ TIL 功能未变，TCGA-SKCM 未呈现 PHD3-冷肿瘤富集，表明肿瘤对全身代谢压力的适应谱高度依赖癌种遗传背景与宿主生理状态。

---

## 4. 关键对照与全维度数据汇总

| 对比维度 | 对照饮食组（CD） | 高脂饮食组（HFD） | 关键统计显著性与原文出处 |
| :--- | :--- | :--- | :--- |
| **饲料脂肪供能比** | 13.2% kcal（LabDiet #5053） | 60% kcal（Research Diets #D12492） | 5 周龄起自由摄食 8–10 周（Fig. 1A, S1A） |
| **血浆系统代谢指标** | 基线正常 | 体重↑、高胆固醇、轻度高血糖、瘦素/抵抗素/IL-6/脂联素改变；**胰岛素无变化** | Student's $t$ 检验（Fig. S1B–I） |
| **血浆游离脂肪酸（FFA）** | 基线水平 | 棕榈酸（C16:0 $*$）、油酸（C18:1 $****$）等多种 FFA 显著升高 | 离子对反相 LC-MS（Fig. 7B–C, S7J） |
| **TIF 中性脂质（TAG/DAG）** | 与血浆呈常规比例 | Top 4 TAG（C52:2–C54:4，$****$）与 DAG（C34:1/C36:2/C36:3）显著富集 | TIF/血浆相关性剔除 TAG/DAG 后 $r$ 从 0.8071 升至 0.9543（Fig. 6G–J, S6I–M） |
| **TIF 游离脂肪酸（FFA）** | 基线充盈 | **反常耗竭**：C16:0、C17:0、C18:4、C20:5、C22:5、C22:6、C24:6 显著降低 | Student's $t$ 检验 $p < 0.05$；PHD3-OE 恢复 C16:0/C18:1/C20:1（Fig. 7D–G） |
| **瘤内 $\text{CD8}^+$ TIL 浸润与空间分布** | 比例与绝对数高，轻度避开 GLUT1⁺ 区 | 比例（$**$）与 $\text{CD8}^+$/肿瘤比值（$**$）下降；**更显著被排斥出 GLUT1⁺ 区（$*$）** | 流式 + 23-plex CyCIF 泊松圆盘校正（Fig. 2B–D, 4H） |
| **瘤内 $\text{CD8}^+$ TIL 功能表型** | 高表达 Ki67、ICOS、PD-1、GZMB；富集 `Gzmb/Tnfrsf9/Ifng/Ccl3/Ccl4` | Ki67↓、ICOS↓、PD-1↓、GZMB↓、IL-2↑；scRNA-seq 偏向未刺激特征，趋化/TCR 信号↓ | 流式 + 10X scRNA-seq VISION 评分（Fig. 2E–L, 3H–M） |
| **MC38 肿瘤细胞蛋白组重塑** | 富集 E2F、G2M、IFN$\alpha$/IFN$\gamma$ 响应；高表达 HK1、PFKP/M、LDHB | 富集脂肪生成、脂肪酸代谢、胆固醇稳态、OXPHOS；上调 SLC27A1、FABP5、CPT1A、ACSM3、ACADVL、ECHS1、ACAA2、ETFB | TMT10-FAIMS-SPS-MS3，7,178 蛋白（Fig. 6B–F） |

---

## 5. 深度进阶自测题（含折叠参考答案）

### 问题 1（实验逻辑与因果排除）
在 Figure 1 中，作者为何需要同时使用 **TCR$\alpha$-KO 小鼠**、**抗 CD8 抗体体内清除**，以及 **MC38 / E0771 / B16 / B16-OVA / LLC 五种模型**？仅做 MC38 在 WT 与裸鼠中的对比有哪些逻辑漏洞？

> [!success]- 参考答案与深度解析
> 1. **排除免疫原性巧合与单模型偏差**：对比不同免疫原性梯度（MC38/E0771 强 > B16 中 > LLC 弱）并人为给 B16 装入 OVA 抗原（B16-OVA-RFP），从“免疫监视强度”维度正反证明：只有当宿主免疫系统原本能够有效压制肿瘤时，HFD 的促瘤优势才充分显现。
> 2. **精确定位效应细胞亚群**：裸鼠（缺乏胸腺）或 Rag-KO（缺 T/B 细胞）无法区分 $\text{CD4}^+$ T 细胞、$\text{CD8}^+$ T 细胞、Treg 与 B 细胞的贡献；TCR$\alpha$-KO 锁定常规 $\alpha\beta$ T 细胞，而抗 CD8a（`2.43`）与抗 CD8b（`53-5.8`）体内清除则将必要媒介精确收窄至 $\text{CD8}^+$ T 细胞。
> 3. **量化基线控瘤损失**：通过对比抗 CD8 清除前后 CD 组与 HFD 组的肿瘤增速差值（Figure S1O–P），发现 HFD 组清除后的增量远小于 CD 组，直接证明 HFD 组内源性 $\text{CD8}^+$ T 细胞在基线状态下已失去大部分控瘤功能，而非单纯由激素/血糖加速肿瘤内源分裂所致。

### 问题 2（生物化学与区室化调控）
为什么 HFD 荷瘤小鼠的**外周血浆**游离脂肪酸（C16:0、C18:1）显著升高，**肿瘤间质液（TIF）**中的 TAG 和 DAG 也大幅富集，但同一份 TIF 中的**游离脂肪酸（FFA）却反常下降**？请结合 LPL 活性与 PHD3–ACC2–CPT1A 轴给出定量/动力学解释。

> [!success]- 参考答案与深度解析
> 1. **稳态浓度由“流入速率 − 消耗速率”决定**：TIF 中的游离 FFA 池处于动态稳态，其来源包括血浆 FFA 扩散以及局部 LPL 水解 TIF 中富集的 TAG/DAG；其去路主要是肿瘤细胞与免疫细胞的跨膜摄取与氧化。
> 2. **肿瘤细胞转变为高通量“代谢汇（Sink）”**：虽然 HFD 使 TIF 中 TAG/DAG 显著富集且局部 LPL 活性保持稳定（Figure 6G–J, S6N），但 HFD 诱导肿瘤细胞显著下调 **PHD3（*Egln3*）**，导致线粒体外膜 **ACC2 脯氨酸羟基化丧失、丙二酰-CoA 生成锐减**，解除了对 **CPT1A** 的变构抑制；与此同时，蛋白组证实肿瘤细胞同步上调 **SLC27A1、FABP5、CPT1A 及全套线粒体 $\beta$-氧化酶**（ACSM3、ACADVL、ECHS1、ETFB），使肿瘤对游离 FFA 的摄取和燃烧速率远超局部补给速率，从而抽干稳态游离 FFA 池。
> 3. **因果验证**：仅在肿瘤细胞中过表达 PHD3 即可恢复 ACC2 羟基化、降低肿瘤 C16-BODIPY 摄取，并使 HFD 组 TIF 中的 C16:0、C18:1、C20:1 显著回升（而对 CD 组 TIF 无影响），直接排除了血管灌注障碍或血浆输入不足的假说。

### 问题 3（免疫代谢与表型辨析）
HFD 肿瘤中的 $\text{CD8}^+$ TIL 同时出现 **PD-1 表达下降**与 **IL-2 产生增加**，这与经典肿瘤免疫学中“营养匮乏/慢性刺激导致 T 细胞耗竭（Exhaustion）”有何本质区别？结合 Figure 2 与 Figure 3 的单细胞数据加以阐述。

> [!success]- 参考答案与深度解析
> 1. **活化障碍（Activation Defect）vs 终末耗竭（Terminal Exhaustion）**：经典终末耗竭 $\text{CD8}^+$ T 细胞的特征是持续高表达多种共抑制受体（$\text{PD-1}^\text{hi}\text{TIM-3}^+\text{LAG-3}^+$）并最先丧失 IL-2 产生能力。相反，HFD 肿瘤中的 $\text{CD8}^+$ TIL 同时下调共刺激受体 **ICOS**、增殖标志 **Ki67**、细胞毒分子 **GZMB** 以及激活诱导型受体 **PD-1**，但离体刺激后 **IL-2 分泌反而上升**（Figure 2E–L），且脾脏初始 T 细胞离体刺激功能完全正常（Figure S2Y–AA）。
> 2. **单细胞转录组佐证**：Figure 3H–I、3L–M 显示，HFD 组 T 细胞趋化因子信号与 TCR 信号下调，效应基因（`Gzmb`、`Tnfrsf9`、`Ifng`、`Ccl3`、`Ccl4`）显著降低，且在 MSigDB C7 免疫特征评分中显著偏向**未刺激/初始 T 细胞态**。这表明局部游离脂肪酸匮乏主要阻滞了 $\text{CD8}^+$ T 细胞在 TME 中的充分活化、扩增与效应分化，而非将其推向不可逆的终末耗竭。

### 问题 4（空间组学方法学设计）
在 Figure 4 的 CyCIF 空间分析中，HFD 肿瘤内 $\text{CD8}^+$ T 细胞总数本来就比 CD 少，作者如何避免“细胞总数减少导致重叠绝对数下降”这一统计学假象，从而严格证明 HFD 确实加剧了 $\text{CD8}^+$ T 细胞对 GLUT1 高表达生态位的空间排斥？

> [!success]- 参考答案与深度解析
> 1. **单切片泊松圆盘零分布模拟（Poisson-disc Sampling）**：作者没有直接比较 CD 与 HFD 的原始重叠百分比，而是针对**每一张组织切片**，根据该切片实测的精确 $\text{CD8}^+$ T 细胞数量和组织轮廓，通过泊松圆盘采样在相同二维区域内生成数量匹配、空间均匀随机分布的模拟点集（Figure 4F–G，Figure S4E 验证了模拟数与实测数的高度一致性）。
> 2. **密度校正后的归一化差值检验**：先在 CD 和 HFD 组内分别检验实测重叠比例是否显著低于各自模拟零分布（确认存在生物学空间排斥），随后将每张切片的实测重叠比例减去其对应的模拟期望值得到**归一化重叠度（Normalized Overlap）**，再对 CD 与 HFD 两组归一化值行双尾 Student's $t$ 检验（Figure 4H）。该方法彻底消除了细胞密度与组织面积差异的混杂，同时以均质分布的 **ACO2-high 区**与不受排斥的 **$\text{CD11b}^+\text{LY6G}^+$ 髓系细胞**作为阴性空间与细胞对照。

### 问题 5（临床转化与“肥胖悖论”思考）
临床回顾性研究（如 McQuade et al., 2018 *Lancet Oncol.*）与动物实验（Wang et al., 2019 *Nat. Med.*）曾报告“肥胖悖论”——肥胖黑色素瘤患者接受抗 PD-1/PD-L1 免疫治疗的生存获益反而优于瘦型患者。结合本研究 Figure 7N–Q 的 TCGA 泛癌数据，应如何辩证理解这一表观矛盾？如果基于本研究设计靶向代谢的免疫联合疗法，你会优先选择哪些癌种及潜在靶点？

> [!success]- 参考答案与深度解析
> 1. **“基线受损”与“癌种特异性”双重调和**：首先，本研究与 Wang et al. (2019) 在**基线状态**上完全一致——肥胖均削弱未经治疗的基线抗肿瘤 $\text{CD8}^+$ T 细胞应答。其次，在 TCGA 6 癌种检验中，**黑色素瘤（SKCM）是唯一未出现 `PHD3` 低表达显著富集于免疫冷肿瘤的癌种**（Figure S7O），而结肠癌（COAD）、前列腺癌（PRAD）、肾透明细胞癌（KIRC）、肺腺癌（LUAD）和甲状腺癌（THCA）均呈现高度显著富集。这说明黑色素瘤在肥胖宿主体内可能并不主要通过 `PHD3↓` 驱动的局部 FFA 掠夺机制逃逸免疫，而是更多依赖瘦素诱导的 PD-1 轴上调（从而对 PD-1 阻断高度敏感）。
> 2. **精准免疫代谢联合策略**：对于 **COAD、KIRC、LUAD、PRAD、THCA** 等呈现 `PHD3` 低表达-冷肿瘤强关联的肥胖相关癌种，单纯 PD-1 阻断可能因 TME 游离脂肪酸极度枯竭及 $\text{CD8}^+$ TIL 呈现低 PD-1 活化障碍而疗效受限。此时，**选择性抑制肿瘤细胞脂肪酸摄取/氧化**（如靶向 SLC27A1、FABP5、CPT1A，或开发肿瘤靶向的 PHD3 激活/mRNA 递送策略），有望先“松绑”微环境脂质供应、恢复 $\text{CD8}^+$ TIL 浸润与活化，再与免疫检查点阻断形成强协同效应（前提是避免系统性抑制 T 细胞自身的线粒体代谢）。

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
