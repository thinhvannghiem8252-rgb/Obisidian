---
title: Palmitoylation of MDH2 by ZDHHC18 activates mitochondrial respiration and accelerates ovarian cancer growth
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/三羧酸循环
- 肿瘤代谢/氧化磷酸化
- 翻译后修饰/棕榈酰化
- 妇科肿瘤/高级别浆液性卵巢癌
- 文献精读/研究论文
authors:
- Xuan Pei
- Kai-Yue Li
- Yuan Shen
- Jin-Tao Li
- Ming-Zhu Lei
- Cai-Yun Fang
- Hao-Jie Lu
- Hui-Juan Yang
- Wenyu Wen
- Miao Yin
- Jia Qu
- Qun-Ying Lei
journal: Science China. Life sciences
year: 2022
doi: 10.1007/s11427-021-2048-2
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: peiPalmitoylationMDH2ZDHHC182022
zotero-key: M8TW3WKG
zotero_uri: zotero://select/library/items/M8TW3WKG
published: '2022'
---

# Palmitoylation of MDH2 by ZDHHC18 activates mitochondrial respiration and accelerates ovarian cancer growth

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/M8TW3WKG)
> - **PDF 附件**：[Pei et al. - 2022 - Palmitoylation of MDH2 by ZDHHC18 activates mitochondrial respiration and accelerates ovarian cancer.pdf](zotero://open-pdf/library/items/JGPGFGD4)
> - **Citekey**：`@peiPalmitoylationMDH2ZDHHC182022`

---

> [!abstract] 一句话核心结论（Executive Summary）
> 复旦大学雷群英与屈佳团队在 *Science China Life Sciences* (2022) 发表研究，首次鉴定棕榈酰转移酶 **ZDHHC18** 可作为线粒体底物的棕榈酰化“书写器”，在肿瘤微环境**谷氨酰胺剥夺**应激下增强与 [[苹果酸脱氢酶2|MDH2]] 的结合，催化其高度保守的 **Cys138** 位点发生 ==S-棕榈酰化==；该修饰通过远端变构选择性增强 MDH2 对辅酶 $\text{NAD}^+$ 的亲和力（降低 $K_m(\text{NAD}^+)$ 而 $K_m(\text{Malate})$ 不变），显著驱动 [[三羧酸循环|TCA cycle]] 与 [[氧化磷酸化|OXPHOS]] 产出 ATP 和 NADH，从而维持卵巢癌细胞在营养匮乏条件下的增殖与体内成瘤能力。

---

## 1. 文献元数据与研究背景

### 1.1 论文基本信息与临床科学问题

| 信息维度 | 原文精确记录 |
| :--- | :--- |
| **英文标题** | Palmitoylation of MDH2 by ZDHHC18 activates mitochondrial respiration and accelerates ovarian cancer growth |
| **发表期刊与卷期** | *Science China Life Sciences*，2022 年 10 月，Vol. 65, No. 10, pp. 2017–2030 |
| **收稿 / 接收 / 在线日期** | Received: 2021-08-17；Accepted: 2021-12-16；Published online: 2022-03-25 |
| **DOI** | `10.1007/s11427-021-2048-2` |
| **通讯作者与单位** | 屈佳（`jqu@fudan.edu.cn`）、雷群英（`qlei@fudan.edu.cn`）；复旦大学附属肿瘤医院、复旦大学生物医学研究院、医学表观遗传学上海市重点实验室等 |
| **核心研究对象** | [[上皮性卵巢癌|EOC]]，尤其是最常见且预后最差的亚型——[[高级别浆液性卵巢癌|HGSOC]] |
| **关键词** | EOC, MDH2, cysteine palmitoylation, ZDHHC18, glutamine |

[[上皮性卵巢癌|Epithelial ovarian cancer (EOC)]] 是女性第六大常见恶性肿瘤，具有极高的治疗耐药性与致死率，约占女性所有癌症相关死亡的 **4%**。其中 [[高级别浆液性卵巢癌|High-grade serous ovarian cancer (HGSOC)]] 是最常见的组织学亚型，过去数十年的密集研究仍未使其患者总生存期获得显著改善。

在肿瘤代谢范式演进方面，尽管 [[瓦博格效应|Warburg effect]]（常氧糖酵解增强）长期被视为癌症代谢重编程的经典特征，但近年研究表明多数肿瘤细胞的线粒体功能依然完好。在卵巢癌中，肿瘤细胞表现出对 **TCA 循环与 OXPHOS 的强烈依赖**：与正常输卵管上皮细胞相比，卵巢癌细胞显著上调 TCA 循环酶表达并优先利用 [[谷氨酰胺|Glutamine]] 驱动 TCA 回补反应；具有高 [[细胞生物能学指数|Bioenergetic Cellular (BEC) index]]（活跃 OXPHOS 指标）的卵巢癌患者预后显著差于低 BEC 指数患者，且增强的 OXPHOS 直接促进卵巢癌的干性维持、铂类化疗耐药及肿瘤微环境重塑。

### 1.2 核心分子背景：MDH2 与 S-棕榈酰化

[[苹果酸脱氢酶2|Malate dehydrogenase 2 (MDH2)]] 是 TCA 循环终末氧化步骤的关键限速节点之一，同时参与线粒体基质与胞质之间的 [[苹果酸-天冬氨酸穿梭|Malate-aspartate shuttle]]。它以 $\text{NAD}^+$ 为辅酶，催化 L-苹果酸可逆氧化为草酰乙酸（OAA）：

$$\text{L-Malate} + \text{NAD}^+ \xrightleftharpoons{\text{MDH2}} \text{Oxaloacetate (OAA)} + \text{NADH} + \text{H}^+$$

生成的 $\text{NADH}$ 作为核心还原当量输入线粒体 [[电子传递链|Electron transport chain (ETC)]] 复合物 I，驱动跨膜质子梯度、耗氧与 ATP 合成。此前已知 MDH2 的异常功能与副神经节瘤、子宫内膜癌、前列腺癌等肿瘤发生及耐药密切相关；在翻译后修饰（PTM）层面，已知葡萄糖浓度可通过调控 MDH2 的 **Lys185、Lys301、Lys307 与 Lys314 乙酰化**来激活其酶活（Zhao et al., 2010）。尽管早期棕榈酰化蛋白质组学（Kostiuk et al., 2008）已提示包括 MDH2 在内的多种线粒体蛋白存在 S-棕榈酰化修饰，但 ==MDH2 棕榈酰化的具体位点、催化“书写器”及在肿瘤代谢中的功能此前完全未知==。

[[S-棕榈酰化|S-palmitoylation]] 是指在 [[棕榈酰转移酶|Protein acyltransferases (ZDHHCs)]] 催化下，将 16 碳饱和脂肪酸（棕榈酸，C16:0）通过**不稳定的高能硫酯键**共价连接到靶蛋白半胱氨酸（Cys）侧链巯基上的可逆脂质修饰：

$$\text{Protein—SH} + \text{CH}_3(\text{CH}_2)_{14}\text{CO—S—CoA} \xrightarrow{\text{ZDHHC18 (Cys222)}} \text{Protein—S—CO—}(\text{CH}_2)_{14}\text{CH}_3 + \text{CoA—SH}$$

哺乳动物基因组共预测编码 **23 个**跨膜锌指 Asp-His-His-Cys 结构域蛋白（ZDHHCs，作为“书写器”/Writer），传统上认为它们主要定位于高尔基体、内质网与质膜；而去棕榈酰化“擦除器”（Eraser）则由 [[酰基蛋白硫酯酶|Acyl protein thioesterases (APTs)]] 承担，包括溶酶体定位的 PPT1/2、胞质定位的 APT1/2 与 ABHD17A/B/C（近年已证实 APT1 与 ABHD10 可定位于线粒体执行去棕榈酰化，但线粒体蛋白的“书写器”一直缺位）。

![pei2022_illust1_zdhhc18_mdh2_axis](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_illust1_zdhhc18_mdh2_axis.webp)

> [!tip] 原理插图导读
> 本图全景汇总了 Pei et al. (2022) 揭示的三级级联机制：**左侧（模块 1）**展示了肿瘤微环境谷氨酰胺剥夺（−Gln）如何触发高尔基体/膜界面来源的 ZDHHC18 与线粒体 MDH2 结合并完成 C138 棕榈酰化，同时列出 ZDHHC9、ZDHHC18-C222S 与 2-BP 的关键阴性/特异性对照；**中部（模块 2）**聚焦线粒体基质内 C138 硫酯键修饰如何变构优化 $\text{NAD}^+$ 亲和力、驱动苹果酸氧化及 ETC 产能量，并总结 Fig 4 的遗传上位性逻辑；**右侧（模块 3）**将分子机制落脚至体外克隆、裸鼠成瘤、TCGA 预后与 8 例 HGSOC 临床样本及未来靶向转化策略。

---

## 2. 核心研究发现逐图精读（双轨图解）

### 2.1 发现一：MDH2 在高度保守的 Cys138 位点发生 S-棕榈酰化（Fig 1）

为确证 MDH2 的棕榈酰化修饰并锁定修饰位点，作者首先在 HEK293T 细胞中结合了**正交双轨化学检测策略**——[[Click-iT 代谢标记法|Click-iT assay]] 与 [[酰基-生物素交换法|Acyl-biotin exchange (ABE) assay]]：

1. **Click-iT 验证外源 MDH2 棕榈酰化（Fig 1A）**：在 HEK293T 细胞中过表达 Flag-MDH2，加入 50 μmol/L 叠氮棕榈酸（Palmitic acid-azide）代谢标记 6 h，裂解后通过点击化学偶联生物素-炔烃（Biotin-alkyne），再经链霉亲和素磁珠下拉并用抗 Flag 抗体检测。结果显示 MDH2 在 34 kD 处呈现清晰条带，加入 Click-iT 探针后棕榈酰化信号比值（Ratio）从 `1` 升至 **`4.3`**。
2. **2-BP 剂量依赖性抑制（Fig 1B）**：使用广谱棕榈酰化抑制剂 [[2-溴十六烷酸|2-bromohexadecanoic acid (2-BP)]] 以 **0、25、50、100 μmol/L** 浓度梯度处理 6 h，MDH2 棕榈酰化比值依次为 **`1`、`1`、`0.1`、`0`**——在 50 μmol/L 时修饰即骤降 90%，100 μmol/L 时几乎完全消除，确证修饰来源于典型的酶促脂酰化途径。
3. **质谱定位与六位点定点突变筛选（Fig 1C）**：基于课题组前期发展的半胱氨酸稳定同位素代谢标记质谱定量平台（Zhang et al., 2018），鉴定出 MDH2 存在 **6 个潜在棕榈酰化半胱氨酸位点**：`Cys89`、`Cys93`、`Cys138`、`Cys212`、`Cys275` 与 `Cys285`。将上述 6 个位点分别突变为丝氨酸（C→S）后进行 Click-iT 检测，各突变体相对棕榈酰化 Ratio 分别为：WT (`1`)、C89S (`1`)、C93S (`1.4`)、**C138S (`0.1`)**、C212S (`1.1`)、C275S (`0.8`)、C285S (`2.1`)。唯有 **C138S** 使 MDH2 棕榈酰化几乎完全丧失（下降 90%）。
4. **药理-遗传交叉验证（Fig 1D）**：以 50 μmol/L 2-BP 处理过表达 $\text{MDH2}^{\text{WT}}$ 或 $\text{MDH2}^{\text{C138S}}$ 的 HEK293T 细胞，WT 的棕榈酰化 Ratio 从 `1` 降至 `0.2`，而 C138S 本底即为 `0.1` 且加药后维持 `0.1` 不变，证明 **Cys138 是实验条件下 MDH2 的绝对主修饰位点**。
5. **跨物种进化保守性与内源 ABE 验证（Fig 1E–F）**：多序列比对显示，Cys138 及其周围微环境序列（人源 121–139：`VATLTAACAQHCPEAMICV`）在人类（*H. sapiens*）、犬（*C. lupus*）、牛（*B. taurus*）、小鼠（*M. musculus*）、热带爪蟾（*X. tropicalis*）与斑马鱼（*D. rerio*，第 138 位）6 个脊椎动物物种中 **100% 绝对保守**。进一步通过 ABE 实验（使用 50 mmol/L NEM 封闭游离巯基、1 mol/L 羟胺 HAM 断裂硫酯键、2 μmol/L Biotin-BMCC 标记），仅在抗 MDH2 免疫沉淀且加入 HAM（`HAM+`）的泳道检测到内源 MDH2 棕榈酰化信号，且同样可被 2-BP 抑制（Fig S1）。

![pei2022_fig1](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig1.webp)

为深入理解本文反复使用的两种核心化学生物学检测手段，下文通过原理插图对比 Click-iT 与 ABE 的化学反应机理与适用边界。

![pei2022_illust3_clickit_abe_workflow](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_illust3_clickit_abe_workflow.webp)

> [!tip] 原理插图导读
> 本图并排拆解了 Pei et al. (2022) 采用的双轨棕榈酰化化学检测流程：**上轨（Click-iT）**通过活细胞 6 h 代谢掺入 50 μmol/L 叠氮棕榈酸与 CuAAC 点击化学偶联，精准捕获**动态新发生**的修饰周转（如 2-BP 急性抑制、ZDHHC18 过表达与 6 h 谷氨酰胺剥夺实验）；**下轨（ABE）**通过 NEM 封闭游离巯基 + 1 mol/L 羟胺（HAM）选择性断裂硫酯键 + pH 6.2 Biotin-BMCC 置换，摆脱对活细胞探针掺入的依赖，成为检测内源蛋白稳态修饰及 **8 例冰冻 HGSOC 临床手术标本**的关键工具。底部同时如实标出了作者尝试 LC-MS 非标定量测定 C138 绝对修饰占比未果的技术局限。

---

### 2.2 发现二：Cys138 棕榈酰化通过选择性增强 $\text{NAD}^+$ 亲和力激活 MDH2 酶活（Fig 2）

S-棕榈酰化经典功能常涉及调控蛋白稳定性或膜定位，但作者首先排除了这两条常规路径：MDH2 棕榈酰化对 **MDH2 蛋白表达水平及线粒体亚细胞定位均无显著影响**（Fig S2A–B）。

转而从三维晶体结构切入（基于蛋白数据库 **PDB: 2DFD**，Fig S2C），作者发现 ==Cys138 恰好位于 MDH2 催化中心的紧邻区域==。由此提出假设：C138 棕榈酰化直接调控 MDH2 催化动力学。实验验证层层推进：

1. **2-BP 剂量依赖性压低酶活（Fig 2A）**：从经 0、25、50、100 μmol/L 2-BP 处理的 HEK293T 细胞中免疫纯化 Flag-MDH2 并用 Flag 肽洗脱，在标准体系（50 mmol/L 磷酸盐缓冲液 pH 8.0、2 mmol/L $\text{NAD}^+$、4 mmol/L 苹果酸、37°C，荧光监测 NADH 生成：Ex 350 nm / Em 470 nm）测定活性（$n = 5$）。结果显示 MDH2 相对活性呈显著剂量依赖性下降：25 μmol/L 降至 ~85%（$P < 0.05$），50 μmol/L 降至 ~55%（$P < 0.0001$），100 μmol/L 降至 ~50%（$P < 0.0001$）。
2. **米氏动力学揭示辅酶 $\text{NAD}^+$ 特异性调控（Fig 2B, D）**：在不同浓度 $\text{NAD}^+$（0, 50, 250, 500, 1,000, 2,000 μmol/L）与苹果酸（0, 50, 250, 500, 1,000, 2,500, 5,000 μmol/L）下拟合米氏方程（$n = 3$）：

$$v = \frac{V_{\max}[S]}{K_m + [S]}$$

| 比较分组 | 辅酶 $\text{NAD}^+$ 的 $K_m$ 比值 | 统计学显著性 | 底物 Malate 的 $K_m$ 比值 | 统计学显著性 | 动力学结论 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **2-BP− vs 2-BP+**（Fig 2B） | $K_{m[\text{2-BP}-]} / K_{m[\text{2-BP}+]} = \mathbf{0.53}$ | $P < 0.05$ | $K_{m[\text{2-BP}-]} / K_{m[\text{2-BP}+]} = \mathbf{0.92}$ | $P > 0.05$ (n.s.) | 2-BP 使 $K_m(\text{NAD}^+)$ 升高约 1.89 倍，显著削弱 $\text{NAD}^+$ 亲和力 |
| **WT vs C138S**（Fig 2D） | $K_{m[\text{WT}]} / K_{m[\text{C138S}]} = \mathbf{0.61}$ | $P < 0.05$ | $K_{m[\text{WT}]} / K_{m[\text{C138S}]} = \mathbf{1.09}$ | $P > 0.05$ (n.s.) | C138S 使 $K_m(\text{NAD}^+)$ 升高约 1.64 倍，底物苹果酸亲和力不变 |

此外，2-BP 处理与 C138S 突变均导致催化转换数 $k_{cat}$ 同步降低（Fig S2D）。在总活性对比中，$\text{MDH2}^{\text{C138S}}$ 较 $\text{MDH2}^{\text{WT}}$ 活性下降约 **30%**（$P < 0.0001$，正文讨论区表述为 ~20%–30%）；2-BP 可将 WT 活性压低约 **2 倍**，但对 C138S 突变体完全无效（n.s.，Fig 2C）。

3. **卵巢癌稳转敲除/回补细胞系验证（Fig 2E–F）**：作者筛选高表达 MDH2 的人卵巢癌细胞系 **OVCA433** 与 **A2780**，利用 CRISPR-Cas9（`lentiCRISPRv2`）敲除内源 MDH2，再通过逆转录病毒（`pQCXIH`）稳定回补 $\text{MDH2}^{\text{WT}}$ 或 $\text{MDH2}^{\text{C138S}}$。在两株卵巢癌细胞中（OVCA433 $n = 5$，A2780 $n = 3$），2-BP 均显著抑制 WT 酶活（OVCA433 $P < 0.001$，A2780 $P < 0.0001$），而 C138S 基础活性已处于低位且对 2-BP 不敏感（n.s.）。

![pei2022_fig2](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig2.webp)

> [!info] 机制直觉类比：催化口袋旁的“疏水楔子”
> 原文基于 PDB: 2DFD 晶体结构特别指出：**Cys138 并不与 $\text{NAD}^+$ 发生直接接触**。这就好比一只精密机械手（催化口袋）去抓取钥匙（$\text{NAD}^+$），Cys138 并非手掌内侧的防滑纹，而是位于手腕关节外侧的调节螺母——当 ZDHHC18 在 C138 上接上一条 16 碳疏水棕榈酰长链时，相当于在关节旁插入一枚“疏水楔子”，通过**远端变构效应**微调直接结合 $\text{NAD}^+$ 的氨基酸残基空间排布，使手掌抓紧 $\text{NAD}^+$ 而不干扰另一侧苹果酸的结合槽。

![pei2022_illust2_c138_kinetics_structure](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_illust2_c138_kinetics_structure.webp)

> [!tip] 原理插图导读
> 本图从结构生物学与酶动力学双视角解析了 C138 棕榈酰化的激活机制：**面板 A** 基于 PDB: 2DFD 对比了未修饰/C138S 与棕榈酰化状态的催化口袋构象，明确区分 C138（变构调节残基）与 R104（核心催化残基）；**面板 B–C** 呈现 6 个候选位点突变的定量筛选结果与 6 物种序列保守性；**面板 D–E** 则将 Fig 2 的米氏动力学 $K_m$ 比值与 2-BP 剂量/位点特异性柱状图整合对照，直观凸显“只改 $K_m(\text{NAD}^+)$、不改 $K_m(\text{Malate})$”的精确生化特征。

---

### 2.3 发现三：ZDHHC18 感应谷氨酰胺剥夺并特异性催化 MDH2-C138 棕榈酰化（Fig 3）

为寻找催化 MDH2 棕榈酰化的上游“书写器”，作者构建了覆盖人类 ZDHHC 家族主要成员（Fig 3A 展示 19 个 Flag-ZDHHC 质粒：ZDHHC1–9、11–14、16、18、20–24；由余发星教授惠赠）的免疫共沉淀（Co-IP）筛选体系：

1. **结合筛选与功能确证（Fig 3A–B）**：Co-IP 筛选显示，内源 MDH2 仅与 **ZDHHC9** 和 **ZDHHC18** 存在显著结合（ZDHHC8 处有极微弱条带）。然而在 HEK293T 中进一步共转染 Click-iT 检测时，共表达 ZDHHC9-Myc 并未增加 MDH2 棕榈酰化（Ratio = `0.9`），而共表达 **ZDHHC18-Myc** 使 MDH2 棕榈酰化飙升至 **`21` 倍**！这一“结合≠催化”的对照极具说服力。
2. **内源敲低与催化失活突变验证（Fig 3C–D）**：在 OVCA433 细胞中以两条独立 shRNA（`shZDHHC18#1`、`#2`）稳定敲低 ZDHHC18 后，ABE 检测显示内源 MDH2 棕榈酰化水平均由 `1` 骤降至 **`0.3`**（下降 70%）。将 ZDHHC18 经典 DHHC 催化基序中的半胱氨酸突变为丝氨酸构建催化失活突变体 **$\text{ZDHHC18}^{\text{C222S}}$** 后，ABE 检测显示 $\text{ZDHHC18}^{\text{WT}}$ 使 MDH2 棕榈酰化提高至 `2` 倍，而 $\text{ZDHHC18}^{\text{C222S}}$ 完全丧失催化效应（Ratio = `1`）。
3. **跨细胞器共定位（Fig 3E）**：尽管既往文献认为 ZDHHC18 主要定位于高尔基体（Ohno et al., 2006），而 MDH2 定位于线粒体，但作者在 OVCA433 细胞中的免疫荧光双染（抗 MDH2 红色，抗 Flag-ZDHHC18 绿色，标尺 12.5 μm）清晰证实了二者在胞内的明显共定位（Merge 呈黄色）。作者在讨论中指出，==这是领域内首次报道能够催化线粒体蛋白发生棕榈酰化的“书写器”（palmitoylation installer）==。
4. **谷氨酰胺剥夺作为上游营养开关（Fig 3F–G）**：为探索 ZDHHC18–MDH2 轴是否参与营养感知，作者测试了不同营养条件（含 Fig S3B–C）。令人振奋的是，在无谷氨酰胺培养基（DMEM without glutamine + 10% 透析胎牛血清 dFBS）中培养 **6 h** 后，MDH2 与 ZDHHC18 的 Co-IP 结合显著增强（Fig 3F）；同步进行的 Click-iT 检测证实，谷氨酰胺剥夺使 $\text{MDH2}^{\text{WT}}$ 的棕榈酰化水平从 `1` 跃升至 **`2.9` 倍**，而 $\text{MDH2}^{\text{C138S}}$ 在有无谷氨酰胺条件下均停留在极低水平 **`0.2`**（Fig 3G）。

![pei2022_fig3](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig3.webp)

---

### 2.4 发现四：ZDHHC18–MDH2-C138 轴维持线粒体呼吸与能量产出，且 C138S 展现“不成比例”强抑制（Fig 4）

作者利用 **Seahorse XF96 细胞能量代谢分析仪**测定 [[耗氧率|Oxygen consumption rate (OCR)]]（线粒体呼吸指标：依次注射 1 μmol/L Oligomycin、0.5 μmol/L FCCP、1 μmol/L Rotenone）与 [[细胞外酸化率|Extracellular acidification rate (ECAR)]]（糖酵解指标：依次注射 10 mmol/L Glucose、1 μmol/L Oligomycin、100 mmol/L 2-DG），并同步测定 6 h 谷氨酰胺剥夺下的相对 ATP 与 NADH 水平：

1. **敲低 ZDHHC18 选择性抑制线粒体呼吸（Fig 4A–B）**：在 OVCA433 细胞中，`shZDHHC18#1/#2` 显著降低基础与最大 **OCR**（$P < 0.05$ 或 $P < 0.01$），但对 **ECAR** 无显著影响（n.s.）。
2. **MDH2 敲除/回补与酶失活突变体 R104G 的精妙对比（Fig 4C–F）**：作者引入了源自家族性嗜铬细胞瘤/副神经节瘤的酶活性几乎完全丧失突变体 **$\text{MDH2}^{\text{R104G}}$**（Calsina et al., 2018；Fig S4A–B）作为参照。结果显示：
   - `sgMDH2` 敲除同时显著降低 OVCA433 细胞的 OCR 和 ECAR，并在 6 h 无 Gln 条件下使相对 ATP 降至 ~0.68（$P < 0.0001$）、NADH 降至 ~0.75（$P < 0.01$）；
   - 回补 **$\text{MDH2}^{\text{WT}}$** 可有效恢复 OCR、ECAR、ATP（~0.95，n.s. vs scr）与 NADH（~0.99，n.s. vs scr）（A2780 结果见 Fig S4C–D）；
   - 回补 **$\text{MDH2}^{\text{C138S}}$** 完全无法挽救 OCR、ECAR、ATP（~0.80）与 NADH（~0.68），甚至其 OCR 曲线与 NADH 水平**比 `sgMDH2` 单独敲除组还要更低**；
   - 回补酶失活突变体 **$\text{MDH2}^{\text{R104G}}$** 反而使 OCR、ECAR、ATP 与 NADH 较 `sgMDH2` 组略有小幅回升。
3. **⭐ 深度解读 C138S 的“不成比例抑制（Disproportionate Effect）”**：作者在 Discussion 中坦诚而敏锐地剖析了这一看似矛盾的数据——$\text{MDH2}^{\text{C138S}}$ 在体外纯化酶活中仅下降 20%–30%，但对完整细胞线粒体呼吸的打击甚至强于几乎无酶活的 R104G。作者推测：当细胞完全缺失 MDH2 时，可能会启动某种代谢代偿机制（参考酵母线粒体 MDH 冗余靶向信号研究 Small & McAlister-Henn, 1997）来部分维持呼吸与糖酵解；而回补不能被棕榈酰化的 **$\text{MDH2}^{\text{C138S}}$ 蛋白可能会干扰（interfere with）该代偿机制**，或者 C138 棕榈酰化与其他 PTM 协同调控了 MDH2 尚未被揭示的**非经典功能（noncanonical function）**。
4. **严格的遗传上位性验证（Fig 4G–H）**：在 OVCA433 细胞中，于 6 h 无 Gln 条件下单独敲低 `shZDHHC18#1/#2` 可显著降低 ATP 与 NADH；但在已敲除内源 MDH2 的 `sgMDH2#1` 或 `sgMDH2#2` 细胞中，再敲低 ZDHHC18 **不再引起 ATP 或 NADH 的进一步下降（n.s.）**（A2780 验证见 Fig S4E–H）。这一经典遗传上位性实验严格证明：**ZDHHC18 调控线粒体能量代谢的效应完全经由 MDH2 介导**。

![pei2022_fig4](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig4.webp)

---

### 2.5 发现五：MDH2-C138 棕榈酰化驱动卵巢癌体外增殖、体内成瘤并在临床 HGSOC 中显著升高（Fig 5 & Fig 6）

1. **体外克隆形成与 6 天增殖曲线（Fig 5A–H）**：
   - 在 **OVCA433** 与 **A2780** 两株细胞中，`sgMDH2` 显著抑制克隆形成能力（500 细胞/孔，12 孔板培养 10–14 天，计数 >50 细胞集落）与 6 天细胞增殖（$1 \times 10^4$ 细胞/孔，6 孔板每 48 h 计数）。回补 $\text{MDH2}^{\text{WT}}$ 可将两项恶性指标完全恢复至对照组水平（n.s. vs scr），而回补 **$\text{MDH2}^{\text{C138S}}$** 则无法恢复（Fig 5A–D；Fig S5A–B）。
   - 遗传上位性同样在细胞表型层面成立：`shZDHHC18#1/#2` 显著抑制对照组（`scr`）卵巢癌细胞的克隆形成与增殖，但在 `sgMDH2#1` 或 `sgMDH2#2` 细胞中敲低 ZDHHC18 **无任何叠加抑瘤效果（n.s.）**（Fig 5E–H；Fig S5C–D）。

![pei2022_fig5](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig5.webp)

2. **裸鼠皮下移植瘤体内验证（Fig 6A–D）**：
   - 选用 5 周龄雌性 **BALB/c-nude** 裸鼠（购自南京集萃药康 GemPharmatech，**$n = 8$ / 组**），皮下接种 $5 \times 10^6$ 个稳转 A2780 细胞（50% DMEM + 50% Matrigel 混悬）。自第 4 天起每 2 天卡尺测量长径（$L$）与短径（$W$），按公式计算瘤体积：

$$V = \frac{1}{2} \times L \times W^2$$

   - 接种 **2 周（第 14 天）**处死取瘤。结果显示：`sgMDH2` 组肿瘤体积（~270 mm³ vs `scr` ~750 mm³，$P < 0.01$）与瘤重（~130 mg vs `scr` ~450 mg，$P < 0.01$）大幅萎缩；回补 $\text{MDH2}^{\text{WT}}$ 完全恢复体内成瘤能力（~670 mm³、~350 mg，n.s. vs `scr`），而 **$\text{MDH2}^{\text{C138S}}$** 组肿瘤生长被显著遏制（~280 mm³、~150 mg，$P < 0.01$ vs `scr`，n.s. vs `sgMDH2`）。
   - 免疫组化（IHC，抗 Ki-67 1:2,000，每样本定量 3 个不同视野）显示，增殖指数 **Ki-67 阳性细胞比例**在 `scr` 组约 76%、`sgMDH2` 组骤降至 ~27%（$P < 0.001$）、`MDH2^WT` 回补组恢复至 ~79%（n.s. vs `scr`），而 **`MDH2^C138S` 组仍停留在 ~25%**（$P < 0.001$ vs `scr`，n.s. vs `sgMDH2`）。
3. **临床生存预后与 HGSOC 组织样本验证（Fig 6E–F）**：
   - **TCGA 卵巢癌队列（$n = 285$，Log-rank 检验）**：*ZDHHC18* mRNA 高表达（`ZDHHC18^high`）患者总生存期显著短于低表达患者（**$P = 0.0038$**）。
   - **复旦大学附属肿瘤医院 HGSOC 临床配对标本（$n = 8$ 对，癌组织 T vs 配对正常组织 N）**：全细胞裂解液（WCL）印迹显示癌组织总 MDH2 蛋白表达普遍高于配对正常组织；免疫沉淀内源 MDH2 后行 ABE 检测，证实 ==人类 HGSOC 肿瘤组织中的 MDH2 棕榈酰化水平显著高于正常对照组织==（尤以 1、2、5、6、7 号样本极为突出）。注：8 例患者的具体年龄、FIGO 分期及化疗耐药史**原文未报告**。

![pei2022_fig6](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_fig6.webp)

---

## 3. 信号转导逻辑与实验设计全景流程（Mermaid）

### 3.1 谷氨酰胺剥夺–ZDHHC18–MDH2 代谢重编程机制流

```mermaid
flowchart LR
    A["肿瘤微环境 (TME)<br/>谷氨酰胺剥夺 (-Gln, 6 h)"] -->|"营养应激感知"| B["ZDHHC18 与 MDH2<br/>物理结合显著增强"]
    C["Palmitoyl-CoA (C16:0)"] -->|"ZDHHC18 Cys222 催化<br/>释放 CoA-SH"| D["MDH2 Cys138<br/>S-棕榈酰化 (↑2.9 倍)"]
    B --> D
    X["2-BP (50 μmol/L) /<br/>ZDHHC18-C222S / MDH2-C138S"] -.->|"阻断修饰"| D
    D -->|"PDB 2DFD 邻近催化中心<br/>远端变构重排"| E["选择性降低 Km(NAD+)<br/>Km(Malate) 保持不变"]
    E -->|"加速 L-Malate → OAA"| F["TCA 循环通量增强<br/>NADH 与 ATP 产出↑"]
    F -->|"注入 ETC 复合物 I"| G["线粒体呼吸激活 (OCR ↑)<br/>维持混合糖酵解/OXPHOS 可塑性"]
    G --> H["加速卵巢癌体外克隆/增殖<br/>与裸鼠皮下成瘤 (Ki-67 ↑)"]
```

### 3.2 基因敲除/回补与遗传上位性（Epistasis）验证闭环

```mermaid
flowchart TD
    S["高表达 MDH2 卵巢癌细胞<br/>(OVCA433 & A2780)"] --> K1["单敲除: lentiCRISPRv2-sgMDH2"]
    S --> K2["单敲低: pMKO.1-shZDHHC18"]
    K1 --> R1["回补 MDH2-WT<br/>(pQCXIH, Hygromycin B 筛选)"]
    K1 --> R2["回补 MDH2-C138S<br/>(棕榈酰化缺失突变)"]
    K1 --> R3["回补 MDH2-R104G<br/>(催化失活参照突变)"]
    K1 --> D1["双干预: sgMDH2 + shZDHHC18"]

    R1 --> O1["OCR/ECAR/ATP/NADH 恢复<br/>体外克隆 & 裸鼠成瘤完全挽救"]
    R2 --> O2["代谢与成瘤均无法挽救<br/>(OCR/NADH 甚至低于 KO)"]
    R3 --> O3["OCR/ECAR/ATP/NADH<br/>较 KO 略有小幅回升"]
    K2 --> O4["OCR/ATP/NADH 与增殖显著↓<br/>ECAR 无显著变化 (n.s.)"]
    D1 --> O5["相对 sgMDH2 无叠加抑制 (n.s.)<br/>严格确立 ZDHHC18→MDH2 线性轴"]
```

---

## 4. 关键实验参数、模型与试剂精准汇总表

| 维度类别 | 具体项目 | 原文精确参数 / 细节 |
| :--- | :--- | :--- |
| **细胞系** | 工具细胞 / 卵巢癌细胞 | HEK293T、OVCA433、A2780；常规培养：DMEM + 10% FBS + 1% 青链霉素，37°C、5% $\text{CO}_2$ |
| **谷氨酰胺剥夺** | 培养基与处理时间 | Gibco 无谷氨酰胺 DMEM + 10% 透析胎牛血清（dFBS）；处理 **6 h** |
| **核心抑制剂** | 2-BP（Sigma-Aldrich） | 梯度浓度 0、25、50、100 μmol/L；常规工作浓度 **50 μmol/L**，收样前处理 **6 h** |
| **基因编辑序列** | `sgMDH2`（lentiCRISPRv2） | `#1`: `5'-GGTGTTGAACAGGTCGTCCC-3'`；`#2`: `5'-GGTGGCCACAATCGTGGCAT-3'` |
| **基因敲低序列** | `shZDHHC18`（pMKO.1） | `#1`: `5'-GTTTATTCTCTCCCTCTCATT-3'`；`#2`: `5'-GCAATACTTGAAACGGGTTTA-3'` |
| **抗性筛选条件** | 稳转细胞池构建 | 敲除/敲低：1 μg/mL Puromycin 筛选 1 周；回补（pQCXIH）：200 μg/mL Hygromycin B 筛选 2 周 |
| **Click-iT 检测** | 代谢标记与点击反应 | 50 μmol/L Click-iT Palmitic acid-azide 处理 6 h；1% SDS/50 mM Tris-HCl (pH 8.0) 裂解超声；Biotin-alkyne 偶联；Streptavidin Sepharose 下拉 |
| **ABE 检测** | 酰基-生物素交换 | 1% NP-40 (pH 7.5, 10% 甘油) + **50 mmol/L NEM** 4°C 封闭 1 h；**1 mol/L 新鲜 HAM** (pH 7.2) 室温 1 h；**2 μmol/L Biotin-BMCC** (pH 6.2) 4°C 1 h；Streptavidin-HRP 检测 |
| **体外酶活与 $K_m$** | 荧光法监测 NADH | 50 mmol/L 磷酸盐缓冲液 (pH 8.0)、2 mmol/L $\text{NAD}^+$、4 mmol/L Malate，200 μL，37°C；Ex 350 nm / Em 470 nm；$K_m$ 梯度：$\text{NAD}^+$ 0–2,000 μmol/L，Malate 0–5,000 μmol/L |
| **Seahorse XF96** | Mito / Glycolysis Stress | OVCA433 $2 \times 10^4$ 细胞/孔；缓冲液含 25 mmol/L 葡萄糖 + 2 mmol/L 谷氨酰胺；OCR：1 μM Oligo、0.5 μM FCCP、1 μM Rotenone；ECAR：10 mM Glc、1 μM Oligo、100 mM 2-DG |
| **动物移植瘤** | BALB/c-nude（GemPharmatech） | 雌性、5 周龄、$n = 8$ / 组；皮下接种 $5 \times 10^6$ A2780（50% DMEM + 50% Matrigel）；第 4 天起每 2 天测量，第 14 天处死；Ki-67 抗体 1:2,000（Abcam） |
| **临床队列与统计** | 生存分析与配对组织 | TCGA 卵巢癌 $n = 285$（Log-rank 检验，$P = 0.0038$）；复旦肿瘤医院 HGSOC 配对样本 $n = 8$ 对；其余统计用 GraphPad Prism 9.0（One-way ANOVA、非配对双尾 Student's *t* 检验，mean ± SEM） |
| **原文未报告参数** | 明确缺口标注 | ① C138 绝对棕榈酰化化学计量占比（作者尝试 LC-MS 非标定量但因技术原因未成功）；② 8 例 HGSOC 患者临床病理基线特征；③ R104G 突变体的增殖与成瘤表型；④ 体内小分子药理抑制实验 |

---

## 5. 深度讨论：代谢可塑性、领域突破与转化展望

### 5.1 超越经典 Warburg 效应：卵巢癌的“混合糖酵解/OXPHOS”表型

本文结果表面上似乎与经典的有氧糖酵解（Warburg 效应）存在张力，但作者在讨论中将其精准定位于 [[肿瘤代谢可塑性|Cancer metabolic plasticity]] 框架之下：越来越多的证据表明，恶性肿瘤并非在糖酵解与 OXPHOS 之间“非此即彼”，而是能够呈现 **“混合糖酵解/OXPHOS 表型（Hybrid glycolysis/OXPHOS phenotype）”**，同时动用两条供能与生物合成引擎。

在正常培养条件下，癌细胞 TCA 循环由葡萄糖来源的乙酰-CoA 与谷氨酰胺来源的回补碳流共同支撑；但在实体瘤严苛的微环境中，谷氨酰胺经常局部匮乏。既往研究表明，高 OXPHOS 型 HGSOC 会通过增强脂肪酸氧化（FAO）应对谷氨酰胺缺乏（Gentric et al., 2019），且谷氨酰胺不足会诱导卵巢癌细胞干性富集与化疗耐药。Pei 等人的工作填补了关键分子拼图：==当微环境谷氨酰胺受限时，卵巢癌细胞通过 ZDHHC18 感应信号、强化 MDH2-C138 棕榈酰化，将有限的 TCA 碳流催化效率推至高位，从而维持线粒体呼吸与增殖优势==。

![pei2022_illust4_metabolic_plasticity_therapy](../attachments/Zotero/peiPalmitoylationMDH2ZDHHC182022/pei2022_illust4_metabolic_plasticity_therapy.webp)

> [!tip] 原理插图导读
> 本图从系统生物学与转化医学维度综合了全文的高阶洞察：**面板 A** 对比了营养充足（+Gln）与微环境谷氨酰胺匮乏（−Gln）两种状态下卵巢癌“混合糖酵解/OXPHOS”的动态重编程；**面板 B** 以结构化矩阵完整并列了 `sgMDH2`、`WT`、`C138S`、`R104G` 与 `shZDHHC18` 五组干预的生化与细胞表型，直观凸显 C138S 的“不成比例抑制”现象；**面板 C** 凝练了临床前与人类 HGSOC 队列的定量指标及两大待解机制问题；**面板 D** 面向 OXPHOS 依赖型卵巢癌提出了三层精准靶向干预策略。

### 5.2 领域里程碑与批判性审视（局限与未解之谜）

1. **填补线粒体棕榈酰化“书写器”空白**：此前研究已证实 APT1（Kathayat et al., 2018）与 ABHD10（Cao et al., 2019）定位于线粒体负责去棕榈酰化，但从未鉴定出催化线粒体蛋白发生 S-棕榈酰化的 ZDHHC 酶（此前仅间接提示 ZDHHC8/13 影响线粒体功能）。本文首次确立 ZDHHC18 作为线粒体代谢酶 MDH2 的“书写器”，拓展了 ZDHHC18 既往极为有限的底物谱（此前仅报道 Lck [原文拼写为 Lcy]、H-RAS、VAMP7）。
2. **细胞器跨界互作的空间机制尚待阐明**：ZDHHC18 传统定位于高尔基体，而 MDH2 位于线粒体基质。尽管 Fig 3E 展示了荧光共定位，但 ZDHHC18 究竟是**在谷氨酰胺剥夺时易位至线粒体外膜/内膜**，还是**在 MDH2 新合成入线粒体转运前于高尔基体-线粒体膜接触位点完成修饰**？这需要免疫电镜、亚线粒体分级分离（Mitochondrial subfractionation）及蛋白酶 K 保护实验进一步解析 `[背景补充]`。
3. **营养感知的分子开关与 PTM 串扰**：谷氨酰胺剥夺如何具体增强 ZDHHC18 与 MDH2 的结合（是通过胞内 α-酮戊二酸/mTORC1/AMPK 信号触发 ZDHHC18 磷酸化，还是通过谷氨酰胺直接变构结合）？同时，MDH2 已被报道受葡萄糖调控发生 Lys185/301/307/314 乙酰化激活——**葡萄糖感应（乙酰化）与谷氨酰胺感应（C138 棕榈酰化）如何在同一枚 TCA 酶上实现双营养门控协同**，是极具潜力的后续课题。
4. **转化医学挑战 `[背景补充]`**：文中使用的 2-BP 属于不可逆广谱脂酰化抑制剂，在体内存在严重脱靶毒性与代谢干扰，无法直接成药。未来需基于 ZDHHC18 活性口袋（Cys222）开发高选择性抑制剂或 PROTAC 降解剂，或探索将其与谷氨酰胺酶抑制剂（如 Telaglenastat / CB-839）联合应用，阻断高 BEC 指数 HGSOC 的营养应激逃逸环路。

---

## 6. 高阶科研自测题（Self-Assessment）

**问题 1（酶动力学与结构解析）**：为什么作者通过测定 $K_m(\text{NAD}^+)$ 与 $K_m(\text{Malate})$，能够推断 Cys138 棕榈酰化是通过“远端变构优化辅酶口袋”而非“改变底物结合或蛋白稳定性”来激活 MDH2 的？请给出原文精确的 $K_m$ 比值证据。

> [!success]- 点击展开参考答案
> 1. **排除表达与定位假说**：Fig S2A–B 证实修饰不影响 MDH2 的蛋白表达水平与线粒体定位。
> 2. **动力学选择性证据**：2-BP 处理使 $K_{m[\text{2-BP}-]}/K_{m[\text{2-BP}+]}$ 对于 $\text{NAD}^+$ 为 **`0.53`**（$P < 0.05$，即 $K_m$ 增大近 2 倍、亲和力下降），而对于苹果酸为 **`0.92`**（$P > 0.05$，无变化）；同样，C138S 突变使 $K_{m[\text{WT}]}/K_{m[\text{C138S}]}$ 对于 $\text{NAD}^+$ 为 **`0.61`**（$P < 0.05$），对于苹果酸为 **`1.09`**（$P > 0.05$），同时 $k_{cat}$ 降低（Fig S2D）。
> 3. **结构推理**：基于晶体结构 **PDB: 2DFD**，Cys138 邻近催化中心但**不与 $\text{NAD}^+$ 直接接触**，因此其 16 碳棕榈酰链只能通过改变催化口袋内直接结合 $\text{NAD}^+$ 残基的空间排布来选择性提升辅酶亲和力。

**问题 2（化学生物学方法学设计）**：作者为何在 Fig 1 与 Fig 3 中同时使用 Click-iT 与 ABE 两种方法，并在 Fig 6F 的 8 例人类 HGSOC 临床样本中唯独选择了 ABE？ABE 实验中 `NEM`、`HAM` 与 `pH 6.2` 各自承担什么化学功能？

> [!success]- 点击展开参考答案
> 1. **双轨互补原因**：**Click-iT** 依赖活细胞在 6 h 内代谢掺入叠氮棕榈酸（50 μmol/L），适合动态捕获急性干预（2-BP、−Gln、ZDHHC18 过表达）引起的新合成棕榈酰化变化；而 **ABE** 无需活细胞代谢标记，可直接检测细胞内源稳态水平及手术切除的冰冻人类 HGSOC 临床组织（Fig 6F）。
> 2. **ABE 三步化学精要**：① **50 mmol/L NEM** 不可逆封闭蛋白上所有游离巯基（—SH），消除假阳性背景；② **1 mol/L 新鲜羟胺（HAM，pH 7.2）**选择性断裂不稳定的棕榈酰硫酯键（—S—CO—R），仅在原棕榈酰化位点重新暴露游离巯基（设 `HAM−` 作为阴性对照）；③ 在 **pH 6.2** 弱酸性缓冲液中加入 **2 μmol/L Biotin-BMCC**，酸性条件可抑制马来酰亚胺与赖氨酸氨基的副反应，特异标记新暴露的巯基供 Streptavidin-HRP 检测。

**问题 3（遗传上位性与表型矛盾深度剖析）**：在 Fig 4 中，为什么单独敲低 ZDHHC18 只降低 OCR 而不影响 ECAR，但敲除 MDH2 却同时降低 OCR 和 ECAR？此外，如何理解 $\text{MDH2}^{\text{C138S}}$ 体外酶活仅降 ~30%，却在细胞内表现出比酶失活突变体 $\text{MDH2}^{\text{R104G}}$ 更强烈的 OCR/NADH 抑制？

> [!success]- 点击展开参考答案
> 1. **OCR vs ECAR 分化**：敲除 MDH2 彻底清除了蛋白本体，不仅阻断 TCA 循环（OCR ↓），也破坏了依赖 MDH2 的苹果酸-天冬氨酸穿梭与胞质 $\text{NAD}^+$ 再生平衡，从而牵连糖酵解通量（ECAR ↓）；而 `shZDHHC18` 仅将内源 MDH2 棕榈酰化降至 0.3，保留了 MDH2 蛋白本体及基础活性，因此主要削弱高度依赖高活 MDH2 驱动的线粒体呼吸（OCR ↓），对 ECAR 影响未达显著。
> 2. **C138S 的“不成比例抑制”**：作者在讨论中提出假说——MDH2 完全敲除后，卵巢癌细胞可能激活了某种代谢代偿通路以部分维持 OCR/ECAR/ATP/NADH；酶失活突变体 R104G 未干扰（甚至部分保留了结构支架或未阻断）该代偿，而**棕榈酰化缺失的 C138S 突变体可能以显性负效应干扰了该代偿机制**，或破坏了 MDH2 依赖 C138 棕榈酰化（及潜在 PTM 串扰）的非经典功能。

**问题 4（实验对照与因果论证）**：在 Fig 3A 的 ZDHHC 家族 Co-IP 筛选中，ZDHHC9 与 MDH2 的结合条带甚至比 ZDHHC18 更强，作者是如何一步步排除 ZDHHC9 并严格确立“ZDHHC18 是通过催化 MDH2 棕榈酰化而非其他底物来促进卵巢癌生长”的？

> [!success]- 点击展开参考答案
> 1. **排除 ZDHHC9（Fig 3B）**：共转染 Click-iT 实验直接证明 ZDHHC9 过表达不增加 MDH2 棕榈酰化（Ratio = `0.9`），而 ZDHHC18 过表达使其飙升 **`21` 倍**，区分了“物理结合”与“酶促催化”。
> 2. **确立酶活依赖性（Fig 3C–D）**：内源 `shZDHHC18` 使修饰降至 `0.3`，且催化失活突变体 $\text{ZDHHC18}^{\text{C222S}}$ 无法提升 MDH2 棕榈酰化（Ratio = `1` vs WT `2`），排除了 ZDHHC18 的非酶促支架作用（注：既往报道 ZDHHC18 在胶质瘤干细胞中可非棕榈酰化依赖发挥作用，故 C222S 对照尤为关键）。
> 3. **排除 ZDHHC18 其他底物混杂（Fig 4G–H & Fig 5E–H）**：在 `sgMDH2#1/#2` 敲除细胞中再敲低 `shZDHHC18`，ATP、NADH、克隆形成与细胞增殖均**无任何叠加抑制（n.s.）**，以严格的遗传上位性闭环证明 ZDHHC18 的促癌与促呼吸效应特异性依赖于 MDH2。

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
