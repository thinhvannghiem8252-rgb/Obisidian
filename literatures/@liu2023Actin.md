---
title: Actin cytoskeleton vulnerability to disulfide stress mediates disulfidptosis
tags:
- Literature/TumorMetabolism
- tumor-metabolism/cell-death
- tumor-metabolism/redox-homeostasis
- cell-biology/actin-cytoskeleton
- literature-note/nature-cell-biology
- target/slc7a11
authors:
- Xiaoguang Liu
- Litong Nie
- Yilei Zhang
- Yuelong Yan
- Chao Wang
- Medina Colic
- Kellen Olszewski
- Amber Horbath
- Xiong Chen
- Guang Lei
- Chao Mao
- Shiqi Wu
- Li Zhuang
- Masha V Poyurovsky
- M James You
- Traver Hart
- Daniel D Billadeau
- Junjie Chen
- Boyi Gan
journal: Nature Cell Biology
year: 2023
doi: 10.1038/s41556-023-01091-2
status: 精读完成
related: []
collections:
- 肿瘤代谢/6. 代谢物的非经典功能：致癌代谢物、乳酸化与新型细胞死亡
citekey: liu2023Actin
zotero-key: Y33QMU6W
zotero_uri: zotero://select/library/items/Y33QMU6W
published: 2023-03
---

# Actin cytoskeleton vulnerability to disulfide stress mediates disulfidptosis

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Y33QMU6W)
> - **PDF 附件**：[Liu et al. - 2023 - Actin cytoskeleton vulnerability to disulfide stress mediates disulfidptosis.pdf](zotero://open-pdf/library/items/NCLZFRPI)
> - **Citekey**：`@liu2023Actin`

---

> [!abstract] 核心一句话总结（Executive Abstract）
> **Liu et al. (2023)** 在 *Nature Cell Biology* 正式命名并阐明了一种全新的调节性细胞死亡形式——**[[双硫死亡|Disulfidptosis]]**。在 **[[SLC7A11|SLC7A11/xCT]] 高表达**（$\text{SLC7A11}^{\text{high}}$）肿瘤细胞遭遇**[[葡萄糖饥饿|Glucose Starvation]]**或**[[葡萄糖转运蛋白抑制剂|GLUT Inhibitors]]**阻断时，[[磷酸戊糖途径|Pentose Phosphate Pathway, PPP]] 来源的 [[NADPH]] 迅速耗竭，而持续高通量摄取的[[胱氨酸|Cystine]]无法被还原为[[半胱氨酸|Cysteine]]，引发剧烈的胞内**[[二硫化物应激|Disulfide Stress]]**。该应激不依赖于 [[活性氧|ROS]]、ATP 耗竭或胱氨酸结晶，而是直接诱导**肌动蛋白细胞骨架蛋白**（如 ACTB、MYH9、FLNA/B、TLN1 等 17 种核心蛋白）发生异常分子间二硫键交联，并依托 **Rac1–[[WAVE调节复合物|WAVE Regulatory Complex, WRC]]–Arp2/3** 轴构建的片状伪足分支肌动蛋白网络，触发 F-肌动蛋白（F-actin）网络剧烈收缩坍缩与质膜剥离。体内采用 GLUT1 抑制剂 **BAY-876** 可在 $\text{SLC7A11}^{\text{high}}$ 移植瘤及肺癌 PDX 模型中特异性诱导双硫死亡并展现良好治疗窗口。

---

## 1. 研究背景与核心科学问题

在肿瘤代谢重编程中，胱氨酸/谷氨酸逆向转运体 **[[SLC7A11|SLC7A11]]**（与分子伴侣 **[[SLC3A2|SLC3A2/4F2hc/CD98]]** 组成异源二聚体 $\text{System } x_c^-$）在多种人类实体瘤（如携带 *KEAP1* 或 *BAP1* 失活突变的非小细胞肺癌与肾透明细胞癌 `[背景补充]`）中呈现异常高表达。从经典抗氧化视角看，SLC7A11 介导的胞外胱氨酸摄取为[[谷胱甘肽|Glutathione, GSH]]合成提供限速前体半胱氨酸，从而赋予肿瘤细胞强大的**[[铁死亡|Ferroptosis]]抵抗能力**。

然而，Gan 团队前期研究（Liu et al., *Nat. Cell Biol.* 2020）及同行工作（Joly et al., *J. Biol. Chem.* 2020）揭示了一个极具反直觉张力的代谢悖论：**SLC7A11 高表达在抑制铁死亡的同时，却使肿瘤细胞对葡萄糖饥饿呈现极度脆弱性，迅速走向死亡**。由于胞质 NADPH 主要由葡萄糖经 PPP 途径氧化分支生成，高通量摄取的胱氨酸在还原为半胱氨酸的过程中会剧烈消耗 NADPH；一旦断绝葡萄糖供给，细胞即陷入 **NADPH 耗竭 + 胞内二硫化物（胱氨酸、谷氨酰胱氨酸）异常累积**的致命危局。

本研究直指该领域的**核心未解之谜**：
1. $\text{SLC7A11}^{\text{high}}$ 细胞在葡萄糖饥饿下的快速死亡，究竟属于凋亡、铁死亡、坏死性凋亡等已知死亡方式，还是全新的调节性细胞死亡？
2. 胞内二硫化物应激如何从“小分子代谢失衡”转化为“不可逆的细胞结构崩解”？其直接分子靶点与物理执行机制是什么？
3. 除 SLC7A11/SLC3A2 外，全基因组层面还有哪些关键调控因子决定双硫死亡的敏感性？
4. 能否借助药理学 GLUT 抑制剂在体内精准激活双硫死亡，将 $\text{SLC7A11}^{\text{high}}$ 肿瘤的“铁死亡耐药特征”转化为“可成药代谢弱点”？

⭐ **物理/生理直觉类比**：可以将 $\text{SLC7A11}^{\text{high}}$ 肿瘤细胞比作一座**全速运转的高压炼硫工厂**——SLC7A11 是无法关闸的原料传送带，源源不断地将极难溶解且具强氧化交联潜力的“二硫键原料（胱氨酸）”运入车间；PPP 途径生成的 NADPH 则是维持车间还原气氛的“冷却与还原系统”。一旦切断葡萄糖供给（停电），还原系统瞬间失灵，大量未还原的二硫化物迅速将支撑车间厂房的钢结构桁架（**肌动蛋白细胞骨架**）焊死成僵硬团块，导致整个厂房钢架内缩并与外墙（**质膜**）撕裂剥离。

![liu2023_illust1_disulfidptosis_mechanism](../attachments/Zotero/liu2023Actin/liu2023_illust1_disulfidptosis_mechanism.webp)

> [!tip] 原理插图导读：双硫死亡核心代谢与氧化还原耦合机制
> 该图左右对照呈现了 $\text{SLC7A11}^{\text{high}}$ 肿瘤细胞在**葡萄糖充足（A）**与**葡萄糖饥饿/GLUT 抑制（B）**两种状态下的命运分叉。左图展示 GLUT1/3 经 PPP 源源不断供给 NADPH，及时将 SLC7A11 摄取的胱氨酸还原为半胱氨酸，维持胞质还原态与皮层 F-actin 完整锚定；右图展示葡萄糖阻断导致 PPP 关闭、1 h 内即现 NADPH 枯竭与二硫化物剧烈累积，进而诱发 17 种肌动蛋白骨架蛋白异常分子间二硫键交联、F-actin 收缩及质膜剥离。底部栏集中对照了**有效阻断剂**（DTT/2ME/TCEP、2-DG、胱氨酸剥夺）与**无效干预**（Ferr-1/DFO、Z-VAD-fmk、Nec-1/2、CQ、Tempol/Trolox）。

---

## 2. 生化热力学与氧化还原计量学基础

理解双硫死亡的代谢驱动力，必须从定量的氧化还原计量方程切入。胞质还原电位正常维持在高度还原状态（$\text{GSH}/\text{GSSG} > 100:1$、`[背景补充]` $\text{NADPH}/\text{NADP}^+ \gg 1$），从而阻止胞质蛋白的游离巯基（$\text{-SH}$）自发氧化形成二硫键。

### 2.1 磷酸戊糖途径（PPP）的 NADPH 供给计量

葡萄糖进入胞质经己糖激酶（HK）磷酸化为 6-磷酸葡萄糖（G6P）后，进入 PPP 氧化分支，经 **G6PD**（6-磷酸葡萄糖脱氢酶）与 **6PGD**（6-磷酸葡萄糖酸脱氢酶）两步脱氢反应，每消耗 1 分子 G6P 净产生 **2 分子 NADPH**：

$$\text{G6P} + 2\,\text{NADP}^+ + \text{H}_2\text{O} \xrightarrow{\text{G6PD, 6PGD}} \text{Ribulose-5-P} + \text{CO}_2 + 2\,\text{NADPH} + 2\,\text{H}^+$$

### 2.2 胱氨酸还原的 NADPH 刚性消耗与 2-DG 悖论解析

SLC7A11/SLC3A2 以 $1:1$ 化学计量比摄取胞外[[胱氨酸|Cystine]]（$\text{Cys-S-S-Cys}$）并外排胞内谷氨酸。胞内胱氨酸需依赖谷胱甘肽/谷胱甘肽还原酶（GSH/GR）或硫氧还蛋白/硫氧还蛋白还原酶（TXN/TXNRD1）系统还原为 2 分子半胱氨酸，其净计量关系为每还原 1 分子胱氨酸刚性消耗 **1 分子 NADPH**：

$$\text{Cys-S-S-Cys} + \text{NADPH} + \text{H}^+ \xrightarrow{\text{GSH/GR or TXN/TXNRD}} 2\,\text{Cys-SH} + \text{NADP}^+$$

⭐ **为何糖酵解抑制剂 2-DG 反而能挽救双硫死亡？** 这是本文最精妙的生化验证之一（Extended Data Fig. 3k–n）：[[2-脱氧葡萄糖|2-Deoxy-D-glucose, 2-DG]] 进入细胞后仍可被己糖激酶磷酸化生成 2-脱氧葡萄糖-6-磷酸（2DG-6-P）。尽管 2DG-6-P 无法被磷酸葡萄糖异构酶（PGI）代谢而阻断糖酵解产生 ATP，但它**仍可作为 G6PD 的底物进入 PPP 第一步脱氢反应，生成 NADPH**，从而将升高的 $\text{NADP}^+/\text{NADPH}$ 比值恢复至正常基线，彻底阻断肌动蛋白二硫键交联与双硫死亡：

$$\text{2DG-6-P} + \text{NADP}^+ \xrightarrow{\text{G6PD}} \text{2-Deoxy-6-phosphogluconolactone} + \text{NADPH} + \text{H}^+$$

### 2.3 二硫化物应激下的蛋白硫醇-二硫键交换反应

当 $\text{NADP}^+/\text{NADPH}$ 比值骤升且胞内小分子二硫化物（以 $\text{R-S-S-R}$ 表示，包括胱氨酸、谷氨酰胱氨酸及 GSSG）剧烈累积时，胞质氧化还原电位急剧正移，驱动肌动蛋白骨架蛋白（$\text{P}_1\text{-SH}$、$\text{P}_2\text{-SH}$）发生**硫醇-二硫键交换反应**（先形成蛋白谷胱甘肽化/半胱氨酸化混合二硫键，继而与空间邻近的另一蛋白巯基交联形成分子间二硫键）：

$$\text{P}_1\text{-SH} + \text{R-S-S-R} \rightleftharpoons \text{P}_1\text{-S-S-R} + \text{R-SH}$$

$$\text{P}_1\text{-S-S-R} + \text{P}_2\text{-SH} \rightleftharpoons \text{P}_1\text{-S-S-P}_2 + \text{R-SH}$$

---

## 3. 全文核心实验证据链与逐 Panel 深度精讲

### 3.1 发现与定义：$\text{SLC7A11}^{\text{high}}$ 细胞在葡萄糖饥饿下发生独立于已知通路的双硫死亡（Figure 1）

作者首先在多种内源性 $\text{SLC7A11}^{\text{high}}$ 肿瘤细胞系（肾透明细胞癌 **UMRC6**、非小细胞肺癌 **NCI-H460** 与 **A549**）及外源过表达 SLC7A11 的肾癌 **786-O** 细胞中，系统排除了所有已知的调节性细胞死亡形式、ATP 耗竭假说及物理结晶假说。

![liu2023_fig1](../attachments/Zotero/liu2023Actin/liu2023_fig1.webp)

**Figure 1 逐 Panel 核心解析**：
- **Panel a–b（药理学抑制剂全面排除）**：在 UMRC6（−Glc 7 h，a）和过表达 SLC7A11 的 786-O 细胞（−Glc 3 h，b；EV 空载体对照几乎无死亡）中，联用铁死亡抑制剂 **DFO**（$100\,\mu\text{M}$）和 **Ferr-1**（$10\,\mu\text{M}$）、泛 Caspase 凋亡抑制剂 **Z-VAD-fmk**（$5\text{–}10\,\mu\text{M}$）、坏死性凋亡抑制剂 **Nec-1s**（图中标为 Nec-1，$5\text{–}10\,\mu\text{M}$）与 **Necrox-2**（图中标为 Nec-2，$5\text{–}10\,\mu\text{M}$），以及自噬抑制剂**氯喹（CQ，$25\,\mu\text{M}$）**，==均完全无法挽救葡萄糖饥饿诱导的细胞死亡==（部分抑制剂如 CQ 甚至轻微加重死亡）。阳性对照确认 Ferr-1/DFO 可有效阻断 $0.1\,\mu\text{M}$ RSL3 诱导的铁死亡（Extended Data Fig. 1f），Z-VAD 可阻断 $1\,\mu\text{M}$ 十字孢碱（STS）诱导的凋亡（Extended Data Fig. 1g）。
- **Panel c–d（还原剂特异性完全挽救的时间动力学）**：在 UMRC6（0–11 h，c）和 786-O SLC7A11（0–8 h，d）细胞中，Z-VAD 与 Ferr-1 全程无效（NS），而二硫键还原剂 **TCEP**（$1\,\text{mM}$）以及 **DTT**（$2\,\text{mM}$）、**2ME**（$2\,\text{mM}$）（Extended Data Fig. 1h）将细胞死亡率几乎完全压制至基线（$P = 6 \times 10^{-10}$ 与 $P = 2 \times 10^{-7}$）。
- **Panel e–g（遗传学排除铁死亡）**：在 UMRC6 细胞中利用 CRISPR-Cas9 敲除铁死亡必需基因 ***ACSL4***（KO1/KO2，e），可显著阻断 $1\,\mu\text{M}$ RSL3 诱导的铁死亡（f，$P = 1.6 \times 10^{-6}$），但对葡萄糖饥饿诱导的死亡时间曲线**毫无影响**（g，NS）。
- **Panel h–j（遗传学排除线粒体凋亡）**：在 H460 细胞中双敲除凋亡核心效应蛋白 ***BAX/BAK***（DKO-1/DKO-2，h），显著挽救 $1\,\mu\text{M}$ STS 诱导的细胞活力丧失（i，$P = 0.0009$），但完全不能阻断葡萄糖饥饿引起的快速死亡（j）。
- **Panel k（排除 ATP 耗竭假说）**：葡萄糖饥饿虽降低 786-O 细胞胞内 ATP 水平，但过表达 SLC7A11 反而**中度回升了 ATP 水平**（0.5–1.5 h，$P = 0.0175$ 至 $7 \times 10^{-6}$），却同时剧烈加速细胞死亡（Extended Data Fig. 1k），直接证伪“ATP 耗竭致死论”。同时，作者解释了历史文献中“葡萄糖饥饿诱导凋亡”的矛盾：$\text{SLC7A11}^{\text{low}}$ 786-O EV 与 SLC7A11-KO 细胞在 −Glc 下确实会发生**缓慢的凋亡**（约 30 h，伴 Cleaved Caspase-3/PARP 剪切，可被 Z-VAD 完全抑制；Extended Data Fig. 1i–m），而**高表达 SLC7A11 将死亡模式从迟发型凋亡彻底切换为极速非凋亡型死亡**。
- **Panel l（硫醇氧化剂加剧与 SLC7A11 严格依赖性）**：硫醇氧化剂 **Diamide**（$50, 100\,\mu\text{M}$）或 **DEM**（Extended Data Fig. 1n–r）可剂量依赖性加剧 −Glc 下的胞内胱氨酸与谷氨酰胱氨酸累积（Extended Data Fig. 1s–t）及细胞死亡，而 **SLC7A11-KO 完全消除 Diamide 的促死效应**。此外，透射电镜（TEM）证实胞质内**无胱氨酸结晶**形成（排除类似胱氨酸尿症/溶酶体胱氨酸贮积症的物理结晶机制；Extended Data Fig. 1u–v）。

> [!info] 学术命名里程碑
> 基于上述排他性药理学、遗传学、能量学与超微结构证据，作者正式将这种由二硫化物应激驱动的全新调节性细胞死亡命名为 **[[双硫死亡|Disulfidptosis]]**。

---

### 3.2 靶点锁定：生物正交化学蛋白质组学揭示肌动蛋白细胞骨架的极端脆弱性（Figure 2）

胞质蛋白在正常还原环境下极少形成二硫键。作者提出核心假说：==二硫化物应激选择性诱导特定氧化还原敏感蛋白的半胱氨酸形成异常分子内/分子间二硫键，破坏其功能并致死==。为此，团队开发并应用了结合 **[[SILAC|SILAC]]** 的**[[生物正交化学蛋白质组学|Bio-orthogonal Chemical Proteomics]]**（Extended Data Fig. 2a），在 UMRC6 细胞 −Glc 3 h 时定量绘制全蛋白质组二硫键图谱。

![liu2023_fig2](../attachments/Zotero/liu2023Actin/liu2023_fig2.webp)

**Figure 2 逐 Panel 核心解析**：
- **Panel a（正反向 SILAC 差异散点图）**：在超过 9,000 条含半胱氨酸肽段（约 3,600 种蛋白，位点定位概率 $> 0.75$）中，正反向同位素互换标记均显示二硫键丰度上调 $\ge 1.5$ 倍的位点共 **90 个**（棕色点，且 8 次独立重复均一致锁定肌动蛋白骨架蛋白为最显著富集群）。阳性内参包括已知的氧化还原感应二硫键位点 **PRDX1 C173**；而排名前列的大量位点集中于肌动蛋白细胞骨架蛋白，包括 **MYH9（C988、C1379）**、**FLNA（C547、C991、C2266、C2351）**、**FLNB（C2057）**、**TLN1（C1087）** 与 **ACTB（C17）**。
- **Panel b（GO 分子功能富集分析）**：按 $-\log(\text{FDR})$ 排序，富集度最高的功能条目呈现压倒性的**肌动蛋白骨架与细胞黏附偏向**（红色标注）：**Actin binding（首位）**、**Cadherin binding**、**Actin filament binding**、**Cell-adhesion molecule binding**、**Cytoskeletal protein binding** 与 **Actin-dependent ATPase activity**。
- **Panel c（单蛋白多二硫键位点分布）**：在二硫键上调的至少 **17 种肌动蛋白细胞骨架蛋白**中，多数蛋白携带多个受应激氧化的半胱氨酸位点，其中 **TLN1** 含 **5 个**位点，而 **FLNA、FLNB、MYH9** 更是各自拥有 **$>5$ 个**二硫键上调位点，提示其极易发生多价网络化交联。
- **Panel d（STRING 蛋白互作网络）**：以置信度 0.7 构建的 PPI 网络显示，肌动蛋白骨架调控蛋白（**ACTB、MYH9、MYH10、FLNA、FLNB、TLN1、IQGAP1、ACTN4、DSTN/Destrin、CAPZB、MYL6、PDLIM1、INF2、CD2AP**）构成全蛋白质组中最紧密的单一互作簇。同时，侧翼序列分析（Extended Data Fig. 2c）未发现保守氨基酸基序，表明二硫键形成并非由线性序列基序决定，而是取决于半胱氨酸的微环境 $\text{p}K_a$/反应活性及在骨架超结构中的空间邻近性。

---

### 3.3 直接验证：非还原电泳迁移滞留与 Actin–MYH9/10 分子间二硫键质谱确证（Figure 3）

蛋白质组学鉴定出的“二硫键上调”既可能源于蛋白谷胱甘肽化（S-glutathionylation），也可能源于分子内或分子间蛋白交联。尽管抗谷胱甘肽非还原 WB 显示 −Glc 确实以 SLC7A11 依赖方式升高蛋白谷胱甘肽化（Extended Data Fig. 3a–b），但作者通过**非还原 vs 还原 SDS-PAGE**、**内源性 Actin 免疫共沉淀（Co-IP）**及 **pLink2 天然交联肽段质谱**，直接铁证了**分子间二硫键交联**的发生。

![liu2023_fig3](../attachments/Zotero/liu2023Actin/liu2023_fig3.webp)

**Figure 3 逐 Panel 核心解析**：
- **Panel a（时间动力学因果链）**：在 UMRC6 细胞 −Glc 0–3 h 的非还原（无 2ME）WB 中，**FLNA、FLNB、MYH9、TLN1、Drebrin、Actin** 以及 **Destrin**（Extended Data Fig. 3c）在 **2 h** 起即出现显著的**电泳迁移滞留（smears）及浓缩胶交界处超高分子量条带**，而加入 2% 2ME 的还原凝胶中上述滞留完全消失、回归正常单体分子量。⭐ **极关键的因果时序**：−Glc **1 h** 时 $\text{NADP}^+/\text{NADPH}$ 比值已升高（Extended Data Fig. 3d）但尚无条带滞留；**2 h** 时出现显著二硫键交联但细胞死亡尚未启动（Extended Data Fig. 1j）——从而**彻底排除了“二硫键交联是细胞死亡后继发氧化产物”的质疑**。
- **Panel b（SLC7A11 遗传学依赖性）**：**SLC7A11-KO**（KO1/KO2）完全消除 −Glc 3 h 诱导的所有上述肌动蛋白骨架蛋白的非还原迁移滞留。同理，**葡萄糖+胱氨酸双剥夺**使 $\text{NADP}^+/\text{NADPH}$ 恢复正常并彻底消除交联与双硫死亡；而**单纯胱氨酸剥夺**虽诱发脂质过氧化与铁死亡（36–48 h，可被 Ferr-1 阻断），却**既不升高 $\text{NADP}^+/\text{NADPH}$，也不诱发肌动蛋白骨架迁移滞留**（Extended Data Fig. 3f–j），从生化本质上划清了双硫死亡与铁死亡的界限。
- **Panel c（NADPH 补给 vs ROS 清除的决定性分水岭）**：$2\,\text{mM}$ **2-DG**（经 PPP 恢复 NADPH）及 $1\,\text{mM}$ **2ME**（Extended Data Fig. 3o）彻底消除肌动蛋白骨架蛋白的非还原迁移滞留与双硫死亡；然而经典 ROS 清除剂 **Tempol**（$25\,\mu\text{M}$）和 **Trolox**（$100\,\mu\text{M}$）尽管有效清除了 −Glc 诱导的胞内 ROS（Extended Data Fig. 3n），却**完全无法恢复 $\text{NADP}^+/\text{NADPH}$ 比值、无法阻断肌动蛋白二硫键交联、也无法挽救细胞死亡**（Extended Data Fig. 3l–m）。这铁证了双硫死亡是**ROS 非依赖性（ROS-independent）的二硫化物应激机制**。
- **Panel d（内源性 Actin Co-IP 与 iBAQ 定量质谱）**：从 −Glc 3 h 的 UMRC6 细胞中免疫沉淀内源性 Actin。考马斯亮蓝染色显示，非还原胶浓缩胶交界处出现一条超高分子量复合物条带 `(i)`，经 2ME 还原后迁移至约 $250\,\text{kDa}$ 处的条带 `(ii)`。切胶进行 iBAQ 质谱定量：条带 `(i)` 丰度前三位为 **1. MYH9、2. Actin、3. MYH10**；而还原条带 `(ii)` 仅检出 **1. MYH9、2. MYH10**，**Actin 肽段完全消失**（已解离回归至 $\sim 42\,\text{kDa}$ 单体位置），直接证实 −Glc 诱导 **Actin 与 MYH9/MYH10 之间形成混合分子间二硫键**。
- **Panel e（pLink2 天然二硫键 MS/MS 谱图）**：尽管因技术限制未能直接捕获 Actin 与 MYH9 间的跨蛋白交联肽段，团队在非还原样本中利用 **pLink2** 直接解析出 **12 对天然二硫键交联肽段**（Extended Data Fig. 4–5），代表性谱图展示四价交联肽段 **MYH9 C988–C1379**（前体离子 $m/z = 900.4337$，$z = 4$，质量偏差 $\pm 4.2\,\text{ppm}$）；对照实验中经 DTT 还原与 IAA 烷基化处理后该提取离子流峰完全消失（Extended Data Fig. 5f）。

![liu2023_illust2_proteomics_crosslinking](../attachments/Zotero/liu2023Actin/liu2023_illust2_proteomics_crosslinking.webp)

> [!tip] 原理插图导读：生物正交化学蛋白质组学与肌动蛋白骨架分子间二硫键交联
> 该图完整拆解了本文从“组学发现”到“分子铁证”的三步递进逻辑：上方 **STEP 1** 呈现 IAA 封闭游离巯基 → DTT 还原原位二硫键 → IAA-alkyne 标记 → 点击化学富集的生物正交 SILAC 流程；左下 **STEP 2** 通过非还原 vs 还原电泳条带模式，直观对比 SLC7A11-KO、2-DG 与 ROS 清除剂（Tempol/Trolox）的差异效应；右下 **STEP 3** 归纳 Actin Co-IP iBAQ 与 pLink2 对 MYH9 C988–C1379 等交联网络的结构解析。

---

### 3.4 细胞力学崩解：F-肌动蛋白网络收缩与质膜剥离（Figure 4）

上述骨架蛋白的广泛异常交联在活细胞亚细胞结构层面引发了怎样的灾难性后果？作者利用鬼笔环肽（Phalloidin，标记 F-actin）与质膜染料 **CellMask**（或膜锚定 GFP，mGFP）开展共聚焦显微成像，捕捉到了双硫死亡极具辨识度的**形态学特征**。

![liu2023_fig4](../attachments/Zotero/liu2023Actin/liu2023_fig4.webp)

**Figure 4 逐 Panel 核心解析**：
- **Panel a（SLC7A11 依赖的细胞皱缩与 F-actin 收缩）**：葡萄糖充足（+Glc）时，UMRC6 细胞（及 H460、A549、786-O SLC7A11，Extended Data Fig. 6a–c）的 F-actin 呈舒展的皮层骨架与清晰的应力纤维排布；−Glc **4 h** 后，WT 细胞发生剧烈的**细胞皱缩与 F-actin 凝集收缩**（定量显示此时已有 **37%** 的 UMRC6 细胞出现 F-actin 收缩，而此时 PI⁺ 细胞死亡仍极低，参见 Fig. 1c），而 **SLC7A11-KO** 细胞完全保持正常骨架形态。
- **Panel b（时间序列共染色揭示皮层 F-actin 与质膜剥离）**：UMRC6 细胞（及 786-O SLC7A11 与 mGFP 标记细胞，Extended Data Fig. 6d–f）在 −Glc 0–7 h 期间的动态追踪显示：0–2 h 骨架与质膜紧密贴合；**3–4 h** 起，高度交联收缩的 F-actin 团块开始**从质膜内侧剧烈脱离（F-actin detachment from the plasma membrane）**，在细胞边缘留下大量空泡状/细丝状膜剥离间隙；至 **7 h** 整个骨架彻底坍缩成致密核周团块并伴随细胞裂解死亡。
- **Panel c–d（代谢与还原干预同步挽救形态坍缩）**：单纯 −Glc 引发 F-actin 坍缩，而 **−Glc −Cystine 双剥夺**或**单纯 −Cystine**（6 h，c）均不诱发 F-actin 收缩；同样，**$2\,\text{mM}$ 2-DG**（d）或 **$1\,\text{mM}$ 2ME**（Extended Data Fig. 6g）完全保护 F-actin 网络完整，而 **Tempol**（$25\,\mu\text{M}$）与 **Trolox**（$100\,\mu\text{M}$）均无保护作用（d）。

---

### 3.5 遗传学调控中枢：全基因组 CRISPR 筛选锁定 Rac1–WRC–Arp2/3 信号轴（Figure 5）

为了以无偏倚方式寻找调控双硫死亡的核心基因，作者在过表达 SLC7A11-V5 的 786-O 细胞中构建了覆盖 **18,049 个蛋白编码基因（71,090 条 gRNA，每基因 4 条，800 倍覆盖度）**的 **TKOv3 全基因组 CRISPR-Cas9 筛选文库**（Extended Data Fig. 7a），传代至 T11（22 天）后分置 +Glc 与 −Glc 培养 12 h，采用 **DrugZ（NormZ score）**算法筛选关键抑制命中（Suppressors，敲除后抵抗双硫死亡）与协同致死命中（Synergistic hits，敲除后加速死亡）。

![liu2023_fig5](../attachments/Zotero/liu2023Actin/liu2023_fig5.webp)

**Figure 5 逐 Panel 核心解析**：
- **Panel a（DrugZ NormZ 排序图，FDR < 0.1）**：
  - **协同致死命中（红色，敲除加速死亡）**：**GYS1**（糖原合酶，提示葡萄糖匮乏时细胞依赖胞内糖原储备缓冲）及一系列**线粒体氧化磷酸化（OXPHOS）核心基因**（**NDUFS1、NDUFA11、NUBPL、LRPPRC、OXSM**），反映葡萄糖饥饿下细胞向线粒体呼吸代偿转移的生存需求。
  - **抑制命中（蓝色，敲除抵抗双硫死亡）**：前两位毫无悬念是 **SLC7A11** 与 **SLC3A2**（完美验证筛选系统可靠性）；第三位是内质网 N-寡糖基转移酶亚基 **RPN1**（shRNA 敲低显著抵抗双硫死亡，但具体机制原文明确标注“尚待阐明”，Extended Data Fig. 7b–c）；==第四位则是极具突破性的 **NCKAP1**（Nck-associated protein 1）==，即 **[[WAVE调节复合物|WAVE Regulatory Complex, WRC]]** 的核心结构亚基。
- **Panel b–h（NCKAP1 敲除在代谢下游发挥特异抑制作用）**：在 UMRC6（及 A549、H460、786-O SLC7A11，Extended Data Fig. 7e–j）中敲除 *NCKAP1*，可显著延缓并减弱双硫死亡（c，虽抑制幅度弱于 SLC7A11-KO）；且 NCKAP1-KO 不影响 STS 凋亡或 RSL3 铁死亡（Extended Data Fig. 7l–m），其免疫细胞同源物 *NCKAP1L* 在这些肿瘤细胞中不表达（Extended Data Fig. 7k）。⭐ **极关键的机制定位**：NCKAP1-KO **完全不改变 SLC7A11/SLC3A2 蛋白水平（b）、$[^{14}\text{C}]$-胱氨酸摄取速率（d）或 $\text{NADP}^+/\text{NADPH}$ 比值（e）**，但却显著减弱了 −Glc 诱导的 **Actin 高分子量二硫键交联（f）**，并将 F-actin 与质膜剥离的细胞比例从 **~60% 骤降至 ~18%**（g–h，$P = 0.0104$）。
- **Panel i–j（功能获得验证）**：在 UMRC6 细胞中过表达 **NCKAP1-V5** 显著促进 −Glc 诱导的双硫死亡（$P = 0.00017$）。
- **Panel k–m（五聚体 WRC 整体稳定性与亚基必要性）**：NCKAP1 是 WRC 的结构支柱，其敲除导致其余四个亚基（**CYFIP1、WAVE-2、Abi2、HSPC300**）蛋白水平同步崩溃（k）。独立敲除 **CYFIP1、WAVE-2、Abi2 或 HSPC300** 均破坏复合物并显著抑制双硫死亡（l–m，$P = 8 \times 10^{-5}$ 至 $0.0012$）。
- **Panel n–o（WAVE-2 催化结构域 VCA 的绝对必需性）**：WAVE-2 是 WRC 中通过 C 端 **VCA 结构域**激活七亚基 **Arp2/3 复合物**以催化肌动蛋白分支聚合的催化亚基。在 WAVE-2-KO 细胞中回补野生型 **Flag–YFP–WAVE-2-WT** 可完全恢复双硫死亡敏感性（$P = 7.9 \times 10^{-5}$），而回补缺失 Arp2/3 结合能力的 **WAVE-2-ΔVCA 突变体**则完全无效（NS）。相比之下，WASP 家族其他成员 **N-WASP** 或 **WHAMM** 的敲低对双硫死亡无影响（Extended Data Fig. 7s–u），凸显了 **WRC 介导的片状伪足分支聚合的特异性**。
- **Panel p–t（上游小 GTP 酶 Rac1 经 WRC 驱动双硫死亡）**：过表达组成型激活突变体 **Rac1-Q61L-V5** 在 WT UMRC6（及 786-O SLC7A11）中强烈诱导**[[片状伪足|Lamellipodia]]**形成（t，白色箭头）并大幅加剧 −Glc 诱导的双硫死亡（q，$P = 2 \times 10^{-6}$），且该促死效应可被 **$1\,\text{mM}$ TCEP** 完全阻断（q，$P = 1 \times 10^{-7}$）。然而，在 **NCKAP1-KO** 背景下，Rac1-Q61L 既无法诱导片状伪足（t 右侧），也**彻底丧失促双硫死亡能力**（r–s，NS）。

⭐ **核心机制洞察**：为什么 Rac1–WRC–Arp2/3 驱动的片状伪足分支肌动蛋白网络会促进双硫死亡？作者提出，==片状伪足中高度致密、呈 $70^\circ$ 分支交叉排布的皮层 F-actin 及其相关结合蛋白（MYH9/FLNA/TLN1），为二硫化物应激下的分子间二硫键交联提供了理想的“空间允许条件（permissive spatial proximity）”==；一旦发生交联，紧贴质膜的皮层网络便迅速锁死收缩并与膜剥离。

![liu2023_illust3_rac_wrc_arp23](../attachments/Zotero/liu2023Actin/liu2023_illust3_rac_wrc_arp23.webp)

> [!tip] 原理插图导读：全基因组 CRISPR 筛选与 Rac1–WRC–Arp2/3 信号轴
> 左栏（A）还原了 DrugZ NormZ 筛选的 S 形排序曲线，并提炼出 NCKAP1-KO“不改上游代谢、专断下游交联”的四重证据与 OXPHOS/糖原协同致死逻辑；右栏（B）系统描绘了 Rac1-GTP → 五聚体 WRC（NCKAP1/CYFIP1/WAVE-2/Abi2/HSPC300）→ Arp2/3 → 分支片状伪足网络级联，直观对照 Rac1-Q61L 过表达与 NCKAP1-KO / WAVE-2-ΔVCA 截然相反的双硫死亡表型。

---

### 3.6 临床转化验证：GLUT 抑制剂在 $\text{SLC7A11}^{\text{high}}$ 肿瘤中精准诱导双硫死亡（Figure 6）

在体内环境中无法直接实行“完全无葡萄糖培养”，因此作者检验了药理学阻断葡萄糖转运体——选择性 **GLUT1 抑制剂 [[BAY-876]]** 与 **GLUT1/3 双重抑制剂 [[KL-11743]]**——能否在体外和体内精准复现双硫死亡并产生治疗窗口。

![liu2023_fig6](../attachments/Zotero/liu2023Actin/liu2023_fig6.webp)

**Figure 6 逐 Panel 核心解析**：
- **Panel a–d（体外 GLUT 抑制完整复现双硫死亡药理特征）**：在 UMRC6 细胞中，$5\,\mu\text{M}$ **KL-11743** 或 $5\,\mu\text{M}$ **BAY-876** 处理 **2 h** 即剧烈抑制 $[^{14}\text{C}]$-2DG 葡萄糖摄取（a，$P \le 6 \times 10^{-6}$）并使 $\text{NADP}^+/\text{NADPH}$ 比值翻倍（b，$P = 4 \times 10^{-7}$）；处理 **7 h** 诱发显著细胞死亡，且同样**无法被 DFO、Ferr-1、Z-VAD、Nec-1、Nec-2 或 CQ 挽救**（c–d）。
- **Panel e–f（GLUT 抑制诱发肌动蛋白二硫键交联与 F-actin 坍缩）**：$5\,\mu\text{M}$ KL-11743 或 BAY-876 处理 **3 h** 诱导 MYH9、TLN1 在非还原 WB 中出现典型高分子量滞留条带（e），处理 **4 h** 引发显著的细胞皱缩与 F-actin 网络坍缩（f）。
- **Panel g–h（NCI-H226 移植瘤体内抑瘤与二硫键交联确证）**：在接种 $\text{SLC7A11}^{\text{high}}$ 肺癌 **NCI-H226** 移植瘤的雌性裸鼠（$n=6$/组，瘤体积达 $50\text{–}100\,\text{mm}^3$ 启动给药）中，腹腔注射 **BAY-876（$3\,\text{mg/kg}$，每 2 天 1 次）**显著抑制肿瘤生长（g）与终末瘤重（Extended Data Fig. 8b）。H&E 染色显示 BAY-876 组出现广泛坏死区域（Extended Data Fig. 8c）；肿瘤组织裂解液非还原 WB 铁证 **FLNA、FLNB、MYH9、MYH10 与 Actin 均出现强烈高分子量二硫键交联**（h）。
- **Panel i–l（肺癌 PDX 模型的 SLC7A11 分层疗效与安全性）**：在 NSG 小鼠建立的两株人源肺癌 PDX 模型中——**TC551**（$\text{SLC7A11}^{\text{low}}$，$n=5\text{–}8$/组）与 **TC494**（$\text{SLC7A11}^{\text{high}}$，$n=8$/组，WB 见 i）——BAY-876（$3\,\text{mg/kg}$ i.p. q2d）对 **TC551 无显著抑瘤效应（j，NS）且不诱发 Actin 交联（l 左）**，却**显著抑制 TC494 肿瘤生长（k，第 32–44 天 $P = 0.047$ 至 $0.00002$）并强烈诱导瘤内 Actin 二硫键交联（l 右）**。
- **体内机制排除与安全性评估（Extended Data Fig. 8d–n）**：在 NCI-H226 与两株 PDX 肿瘤中，BAY-876 均**不改变凋亡标志物 Cleaved Caspase-3 或脂质过氧化/铁死亡标志物 4-HNE 的免疫组化评分（IRS）**；同时，三组实验小鼠均**无体重下降**，主要脏器（心、肝、脾、肺、肾等）H&E 病理未见明显毒性病变，证实了靶向 $\text{SLC7A11}^{\text{high}}$ 肿瘤诱导双硫死亡的**安全性与治疗窗口**。

> [!example]- 拓展发现：$\text{SLC7A11}^{\text{low}}$ 细胞也能发生双硫死亡吗？（Extended Data Fig. 9）
> 作者在讨论部分进一步验证了一个关键边界条件：即使在低表达 SLC7A11 的 **786-O** 细胞中，若在无糖培养基中**外源补充过量胱氨酸（最高达 $400\,\mu\text{M}$）**，同样会在 4 h 耗竭 NADPH、7 h 诱发 MYH9/TLN1 非还原迁移滞留、8 h 引起 F-actin 收缩，并在 15 h 导致可被 DTT/2ME/TCEP（7 h 补加）完全挽救、但不能被 DFO/Ferr-1/Z-VAD/Nec-1/Nec-2/CQ 阻断的细胞死亡。这表明**双硫死亡的普适充分条件是“胞内二硫化物累积速率超过 NADPH 还原能力”**，SLC7A11 高表达只是肿瘤中最常见、最易跨越该阈值的内源性代谢驱动引擎。

---

## 4. 关键调节性细胞死亡形式鉴别总表

为避免在肿瘤代谢研究中混淆**双硫死亡**与其他经典及新型金属/代谢依赖性细胞死亡，下表从触发条件、核心生化执行机制、形态学特征、特异性标志物及药理/遗传阻断谱进行严格鉴别：

| 鉴别维度 | **[[双硫死亡|Disulfidptosis]]**（本文） | **[[铁死亡|Ferroptosis]]** | **[[细胞凋亡|Apoptosis]]** | **[[坏死性凋亡|Necroptosis]]** `[背景补充]` | **[[铜死亡|Cuproptosis]]** `[背景补充]` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **典型代谢/药理诱因** | $\text{SLC7A11}^{\text{high}}$ + 葡萄糖饥饿 / GLUT 抑制（BAY-876、KL-11743）；Diamide 加剧 | 胱氨酸剥夺、System $x_c^-$ 抑制（Erastin）、GPX4 抑制（RSL3） | $\text{SLC7A11}^{\text{low}}$ 长期断糖、DNA 损伤、STS、死亡受体激活 | TNF-α + Caspase-8 抑制（Z-VAD） | 铜离子载体（Elesclomol）+ 线粒体呼吸依赖状态 |
| **核心生化驱动机制** | PPP 关闭 → **NADPH 耗竭** → 胞内二硫化物暴增 → **肌动蛋白骨架异常分子间二硫键交联** | GSH/GPX4 失活 → **铁依赖性多不饱和磷脂过氧化** | 线粒体外膜透化（BAX/BAK）→ 细胞色素 c 释放 → **Caspase-3/7 级联激活** | RIPK1–RIPK3 坏死小体 → **MLKL 磷酸化寡聚并穿孔质膜** | 铜结合**三羧酸循环硫辛酰化蛋白（DLAT 等）**引发寡聚与 Fe-S 簇蛋白丢失 |
| **动力学特征（本文体系）** | **极快**（786-O SLC7A11 3–5 h；UMRC6 6–8 h） | 较慢（UMRC6 −Cystine 36–48 h；RSL3 ~8 h） | 显著延迟（786-O EV −Glc ~30 h；STS 16 h） | 中速（通常数小时至十余小时） | 中慢速（通常 12–48 h） |
| **是否依赖 ROS / ATP 耗竭** | **否**（Tempol/Trolox 清除 ROS 无效；ATP 未致死性枯竭） | **是**（强依赖脂质 ROS 与 Fenton 反应） | 部分依赖线粒体应激与 ATP | 部分伴随线粒体 ROS | 依赖线粒体呼吸而非经典脂质 ROS |
| **特征性形态学改变** | **细胞皱缩、F-actin 剧烈收缩坍缩并与质膜剥离**；无胱氨酸结晶 | 线粒体皱缩、膜密度增高、嵴减少；核完整 | 细胞皱缩、染色质边集固缩、凋亡小体形成 | 细胞及细胞器肿胀、质膜破裂 | 线粒体形态异常与蛋白毒性应激 |
| **核心分子标志物** | 非还原 WB 见 **MYH9/FLNA/B/TLN1/ACTB 高分子量滞留带**；Cleaved Caspase-3 (−)、4-HNE (−) | **4-HNE (+)**、MDA ↑、BODIPY-C11 氧化 ↑、PTGS2 ↑ | **Cleaved Caspase-3 (+)**、Cleaved PARP (+) | **p-RIPK1 / p-RIPK3 / p-MLKL (+)** | **DLAT 寡聚化 (+)**、FDX1/LIAS/Fe-S 蛋白下调、HSP70 ↑ |
| **特异性阻断/挽救手段** | **DTT、2ME、TCEP、2-DG**、胱氨酸剥夺、**SLC7A11/SLC3A2-KO**、**WRC（NCKAP1 等）-KO**（部分） | **Ferr-1、DFO**、Lip-1、**ACSL4-KO**（对双硫死亡**无效**） | **Z-VAD-fmk**、**BAX/BAK-DKO**（对双硫死亡**无效**） | **Nec-1s、Necrox-2**、GSK'872、NSA（对双硫死亡**无效**） | 铜螯合剂（TTM）、**FDX1/LIAS-KO**、呼吸链抑制剂 |

![liu2023_illust4_therapeutic_window_comparison](../attachments/Zotero/liu2023Actin/liu2023_illust4_therapeutic_window_comparison.webp)

> [!tip] 原理插图导读：SLC7A11 代谢脆弱性分叉与 GLUT 抑制剂精准治疗窗口
> 上半部分将**双硫死亡、铁死亡与细胞凋亡**并列对比，凸显同一转运体 SLC7A11 在不同营养限制下的命运切换（断胱氨酸 → 铁死亡；断葡萄糖 → 双硫死亡；低 SLC7A11 断葡萄糖 → 迟发凋亡）；下半部分串联了 BAY-876/KL-11743 的体外验证、NCI-H226 与 TC494/TC551 PDX 体内疗效对比，以及 IHC 排除凋亡/铁死亡与脏器安全性的完整转化链条。

---

## 5. 核心信号通路与实验逻辑 Mermaid 架构图

### 5.1 双硫死亡代谢-结构-死亡级联与干预节点全景图

```mermaid
flowchart TD
    A["SLC7A11 / SLC3A2 高表达<br/>(System xc- 持续高通量摄取胱氨酸)"] --> B["胞内胱氨酸大量涌入<br/>(Cystine -S-S-)"]
    C["葡萄糖饥饿 (-Glc) 或<br/>GLUT 抑制剂 (BAY-876 / KL-11743)"] --> D["磷酸戊糖途径 (PPP) 关闭<br/>(G6P 供给中断)"]
    D --> E["胞质 NADPH 迅速耗竭<br/>(1 h 即见 NADP+/NADPH 骤升)"]
    B --> F["胞内二硫化物剧烈累积<br/>(胱氨酸 / 谷氨酰胱氨酸暴增)"]
    E --> F
    G["2-DG (2 mM) 经 G6PD 补给 NADPH"] -. "阻断 NADPH 耗竭" .-> E
    H["还原剂 DTT / 2ME / TCEP 或 胱氨酸剥夺"] -. "消除二硫化物应激" .-> F
    I["Diamide / DEM (硫醇氧化剂)"] -- "加剧应激" --> F
    F --> J["肌动蛋白细胞骨架蛋白异常分子间二硫键交联<br/>(2 h: ACTB, MYH9/10, FLNA/B, TLN1, Drebrin)"]
    K["Rac1-GTP -> 五聚体 WRC (NCKAP1 等) -> Arp2/3<br/>构建片状伪足分支 F-actin 网络"] -- "提供空间允许交联底物" --> J
    J --> L["F-actin 网络剧烈收缩坍缩与质膜剥离<br/>(3-4 h, 37% 细胞先于死亡出现)"]
    L --> M["双硫死亡 (Disulfidptosis)<br/>(6-8 h PI+ 死亡; Cleaved Caspase-3-, 4-HNE-)"]
```

### 5.2 营养限制与 SLC7A11 表达水平决定的细胞死亡模式分叉决策树

```mermaid
flowchart LR
    S["肿瘤细胞代谢状态"] --> C1{"SLC7A11 表达水平"}
    C1 -- "SLC7A11 高表达<br/>(UMRC6, H460, A549, NCI-H226)" --> C2{"遭遇何种营养限制?"}
    C1 -- "SLC7A11 低表达<br/>(786-O EV, TC551 PDX)" --> C3{"葡萄糖饥饿条件"}
    C2 -- "葡萄糖饥饿 (-Glc) 或<br/>BAY-876 / KL-11743" --> R1["极速双硫死亡 (3-8 h)<br/>DTT/2ME/TCEP/2-DG 挽救"]
    C2 -- "胱氨酸饥饿 (-Cystine) 或<br/>RSL3" --> R2["铁死亡 (8-48 h)<br/>Ferr-1 / DFO / ACSL4-KO 挽救"]
    C2 -- "葡萄糖 + 胱氨酸双剥夺" --> R3["NADPH 稳态维持<br/>阻断双硫死亡"]
    C3 -- "常规无糖培养基" --> R4["迟发型细胞凋亡 (~30 h)<br/>Cleaved Caspase-3+, Z-VAD 挽救"]
    C3 -- "无糖 + 外源过量胱氨酸 (400 uM)" --> R5["诱发双硫死亡 (15 h)<br/>还原剂完全挽救"]
```

### 5.3 生物正交化学蛋白质组学与靶点确证技术路线图

```mermaid
flowchart LR
    P1["UMRC6 细胞 SILAC 正反向标记<br/>(+Glc vs -Glc 3 h)"] --> P2["8 M 尿素裂解<br/>2 mM IAA 封闭游离 -SH (-S-CAM)"]
    P2 --> P3["4 mM DTT 还原原位 -S-S-<br/>8 mM IAA-alkyne 标记 (-S-ALK)"]
    P3 --> P4["1:1 混合 + Cu(I) 点击化学<br/>偶联 azido-azo-biotin"]
    P4 --> P5["胰酶/Lys-C 酶解 -> 磁珠富集<br/>50 mM Na2S2O4 洗脱 -> LC-MS/MS"]
    P5 --> P6["锁定 90 个 Cys 位点 / 17 种骨架蛋白<br/>(MYH9, FLNA/B, TLN1, ACTB)"]
    P6 --> P7["非还原 vs 还原 WB 验证迁移滞留<br/>+ Actin Co-IP iBAQ + pLink2 鉴定 MYH9 C988-C1379"]
```

---

## 6. 关键实验方法、模型与定量参数速查表

| 参数类别 | 具体指标 / 实验条件 | 原文报告数值 / 细节 |
| :--- | :--- | :--- |
| **核心细胞模型** | $\text{SLC7A11}^{\text{high}}$ / $\text{SLC7A11}^{\text{low}}$ | 高表达：UMRC6（Kaelin 赠）、H460、A549、NCI-H226；低表达：786-O（EV vs SLC7A11-V5 过表达） |
| **死亡抑制剂浓度** | 铁死亡/凋亡/坏死/自噬抑制剂 | DFO $100\,\mu\text{M}$、Ferr-1 $10\,\mu\text{M}$、Z-VAD-fmk $5/10/20\,\mu\text{M}$、Nec-1s $5/10\,\mu\text{M}$、Necrox-2 $5/10\,\mu\text{M}$、CQ $25\,\mu\text{M}$ |
| **还原剂与代谢干预** | 硫醇还原剂 / 氧化剂 / ROS 清除剂 | DTT $2\,\text{mM}$、2ME $1\text{–}2\,\text{mM}$、TCEP $1\,\text{mM}$；Diamide $50/100\,\mu\text{M}$；2-DG $2\,\text{mM}$；Tempol $25\,\mu\text{M}$、Trolox $100\,\mu\text{M}$ |
| **化学蛋白质组学** | SILAC 仪器与过滤阈值 | Q Exactive HF-X、MaxQuant v1.6.5.0（UniProt 人库 93,798 序列）、定位概率 $>0.75$、正反向均上调 $\ge 1.5$ 倍；MassIVE ID：`MSV000088066` |
| **非还原 WB 制样** | 缓冲液与变性条件 | NuPAGE LDS 样本缓冲液（无还原剂）vs $+2\%$ 2ME，$70\,^\circ\text{C}$ 加热 $10\,\text{min}$ |
| **同位素示踪摄取** | 胱氨酸与葡萄糖摄取 | $0.1\,\mu\text{Ci}$ $\text{L-}[1,2,1',2'\text{-}^{14}\text{C}]\text{-cystine}$ 或 $2\text{-}[1\text{-}^{14}\text{C}]\text{-deoxy-D-glucose}$，孵育 $2\,\text{h}$，液闪计数（dpm） |
| **全基因组 CRISPR** | 文库规模与筛选条件 | 786-O SLC7A11-V5，**TKOv3**（18,049 基因 / 71,090 gRNA），800 倍覆盖度，T11 分组 $\pm\text{Glc}$ $12\,\text{h}$，DrugZ 分析 |
| **体内移植瘤与 PDX** | 动物品系、给药方案与样本量 | NCI-H226（雌性裸鼠，$n=6$/组）；PDX TC551（低）/ TC494（高）（雌性 NSG 小鼠，$n=5\text{–}8$/组）；**BAY-876 $3\,\text{mg/kg}$ i.p. 每 2 天 1 次**（溶于 $100\,\mu\text{L}$ 40% DMSO/生理盐水），体积 $50\text{–}100\,\text{mm}^3$ 启动给药 |
| **患者 PDX 临床基线** | 年龄、性别、分期等 | 见 Supplementary Table 5（正文中原文未报告具体个体数值） |

---

## 7. 局限性、未解科学问题与领域前瞻

1. **WRC 缺失为何仅提供“部分抵抗”？**：与 SLC7A11-KO 几乎完全阻断双硫死亡不同，NCKAP1 或 WRC 亚基敲除仅表现为显著延缓与部分挽救。这提示除片状伪足分支肌动蛋白网络外，胞内还存在其他对二硫化物应激敏感的关键蛋白或细胞器通路共同参与死亡执行——例如在 CRISPR 筛选中排名第 3 的抑制基因 **RPN1**（内质网 N-寡糖基转移酶亚基）如何调控双硫死亡，原文明确指出机制尚不清楚，是极有价值的后续攻关方向。
2. **跨蛋白交联肽段的直接质谱覆盖度限制**：受限于质谱对超大分子量交联肽段的碎裂与检索瓶颈，本研究虽通过 Actin Co-IP iBAQ 确证了 Actin 与 MYH9/MYH10 间的混合二硫键并解析出 MYH9 C988–C1379 等 12 对天然二硫键，但尚未直接捕获 Actin 与 MYH9 之间的跨蛋白交联肽段谱图。
3. **非糖剥夺场景下的生理/病理触发边界**：原文指出，除葡萄糖饥饿和 GLUT 抑制外，未来需探索其他耗竭胞质 NADPH 的代谢应激（如 PPP 限速酶 G6PD 抑制、电离辐射或特定氧化应激微环境 `[背景补充]`）是否也能在生理或临床治疗场景下诱发双硫死亡。
4. **临床转化的联合用药空间**：CRISPR 筛选显示 **OXPHOS（NDUFS1 等）与糖原合成（GYS1）**与葡萄糖饥饿呈强烈合成致死关系；这意味着临床上将 **GLUT 抑制剂**与**线粒体复合物 I 抑制剂（如二甲双胍/IACS-010759 `[背景补充]`）**或糖原代谢抑制剂联用，有望进一步拓宽 $\text{SLC7A11}^{\text{high}}$ 肿瘤的治疗窗口并克服单药适应性耐药。

---

## 8. 高阶科研自测题（含深度解析）

**Q1. 为什么在 $\text{SLC7A11}^{\text{high}}$ 肿瘤细胞中，经典糖酵解抑制剂 2-DG（2-脱氧葡萄糖）非但不能模拟葡萄糖饥饿诱发双硫死亡，反而能像 DTT/TCEP 一样强效挽救双硫死亡？这与 ATP 耗竭假说的证伪有何逻辑呼应？**

> [!success]- 点击展开参考答案与机制解析
> **解析**：
> 1. **代谢分流差异**：2-DG 进入胞质后可被己糖激酶磷酸化为 2-脱氧葡萄糖-6-磷酸（2DG-6-P）。虽然 2DG-6-P 不能被磷酸葡萄糖异构酶（PGI）转化为果糖-6-磷酸从而阻断糖酵解生成 ATP，但它**仍可作为 G6PD 的底物进入磷酸戊糖途径（PPP）第一步氧化脱氢反应，直接生成 NADPH**（Extended Data Fig. 3k–l）。
> 2. **因果锁定**：2-DG 恢复了 $\text{NADP}^+/\text{NADPH}$ 稳态，彻底阻断肌动蛋白骨架蛋白的非还原迁移滞留与 F-actin 坍缩，从而挽救双硫死亡（Fig. 3c, Fig. 4d）。
> 3. **逻辑呼应**：这与 Fig. 1k（SLC7A11 过表达略微升高 ATP 却急剧加速 −Glc 死亡）形成双向闭环——共同铁证了双硫死亡的直接代谢扳机是 **PPP 来源的 NADPH 耗竭（二硫化物还原力崩塌）**，而非糖酵解 ATP 能量枯竭。

**Q2. 审稿人若质疑：“−Glc 条件下观察到的肌动蛋白骨架蛋白二硫键交联，会不会只是细胞死亡破裂后暴露于氧化环境的继发性假象，或者是 ROS 爆发引起的非特异性氧化？”请依据本文 Figure 3 的核心实验设计给出严谨反驳。**

> [!success]- 点击展开参考答案与机制解析
> **解析**：
> 1. **反驳“死亡后继发假象”（时间动力学解偶联）**：在 UMRC6 细胞中，−Glc **1 h** 即出现 $\text{NADP}^+/\text{NADPH}$ 比值升高，**2 h** 即在非还原 WB 中出现明显的 MYH9/FLNA/B/TLN1/Drebrin/Actin 高分子量滞留条带（Fig. 3a），**4 h** 出现 37% 细胞的 F-actin 收缩与质膜剥离（Fig. 4a–b），而此时 **PI⁺ 细胞死亡率仍极低**（大量死亡发生在 6–8 h，Fig. 1c & Extended Data Fig. 1j）。因此，二硫键交联与骨架坍缩严格**先于**细胞死亡发生。
> 2. **反驳“ROS 介导的非特异性氧化”（药理分解实验）**：ROS 清除剂 **Tempol**（$25\,\mu\text{M}$）和 **Trolox**（$100\,\mu\text{M}$）虽能有效清除 −Glc 诱导的胞内 ROS（Extended Data Fig. 3n），但**完全不能恢复 NADPH、不能消除肌动蛋白二硫键交联（Fig. 3c）、不能阻止 F-actin 坍缩（Fig. 4d），也不能挽救细胞死亡**。反之，仅恢复 NADPH（2-DG）或直接还原二硫键（2ME/TCEP）即可彻底阻断交联与死亡，确证其为 **ROS 非依赖性二硫化物应激机制**。

**Q3. 既然在 UMRC6 细胞中同时去除葡萄糖和胱氨酸（−Glc −Cystine）可以完全阻止双硫死亡，为什么临床上不采用“联合剥夺胱氨酸”而是采用“GLUT 抑制剂（BAY-876）”来治疗 $\text{SLC7A11}^{\text{high}}$ 肿瘤？**

> [!success]- 点击展开参考答案与机制解析
> **解析**：
> 1. **机制拮抗**：双硫死亡的致死前提是**持续大量的胱氨酸内流与胞质 NADPH 枯竭同时存在**。剥夺胱氨酸或抑制 SLC7A11 会切断胞内二硫化物的来源，使 $\text{NADP}^+/\text{NADPH}$ 恢复正常，反而**挽救**了葡萄糖饥饿下的双硫死亡（Extended Data Fig. 3f–h）。
> 2. **临床精准打击逻辑**：$\text{SLC7A11}^{\text{high}}$ 肿瘤（如 *KEAP1* 或 *BAP1* 突变肿瘤）因高水平胱氨酸摄取和 GSH 合成而对铁死亡诱导剂天然耐药；单用 **GLUT 抑制剂（BAY-876 / KL-11743）**恰好“借力打力”，保留其高通量 SLC7A11 胱氨酸摄取作为“内源性毒药泵”，通过阻断葡萄糖/PPP 供给引爆双硫死亡。同时，正常组织 SLC7A11 表达极低，不会发生二硫化物应激（如 $\text{SLC7A11}^{\text{low}}$ TC551 PDX 对 BAY-876 无反应，且小鼠体重与脏器无毒性），从而构建了高度特异的**肿瘤选择性治疗窗口**。

**Q4. 在全基因组 CRISPR 筛选中，NCKAP1 敲除显著抑制了双硫死亡，但却既不降低 SLC7A11 蛋白表达和胱氨酸摄取，也不改善 $\text{NADP}^+/\text{NADPH}$ 比值。请结合 WAVE-2-ΔVCA 与 Rac1-Q61L 的上位性（Epistasis）实验，阐明 WRC 调控双硫死亡的精确分子位置与生物物理学意义。**

> [!success]- 点击展开参考答案与机制解析
> **解析**：
> 1. **精确定位于“二硫化物应激下游、骨架交联环节”**：NCKAP1-KO 不改变上游代谢应激（Fig. 5b, d, e），却直接破坏整个五聚体 WRC（导致 WAVE-2、CYFIP1、Abi2、HSPC300 同步降解，Fig. 5k），进而显著减少 −Glc 下的 Actin 二硫键交联及质膜剥离（Fig. 5f–h）。
> 2. **上位性与结构域铁证**：回补野生型 WAVE-2 可恢复双硫死亡，而缺失 Arp2/3 结合域的 **WAVE-2-ΔVCA** 无效（Fig. 5n–o），证明促死功能严格依赖 **Arp2/3 介导的肌动蛋白分支聚合**；上游组成型激活 **Rac1-Q61L** 在 WT 中大幅促进片状伪足与 TCEP 敏感的双硫死亡，但在 **NCKAP1-KO** 背景下完全失效（Fig. 5p–t），确立了线性因果轴 **Rac1 → WRC → Arp2/3 → 片状伪足分支 F-actin → 双硫死亡**。
> 3. **生物物理学意义**：片状伪足内高度致密的分支肌动蛋白网络使 ACTB 与 MYH9/FLNA/TLN1 等骨架蛋白在质膜下方高度拥挤邻近，为异常分子间二硫键交联及膜-骨架力学剥离提供了关键的物理底物。

**Q5. 本文在生物正交化学蛋白质组学（Methods）中依次使用了 IAA、DTT、IAA-alkyne 和 azido-azo-biotin。请简述为什么第一步必须先用普通 IAA 处理，以及最后为何采用 $\text{Na}_2\text{S}_2\text{O}_4$ 洗脱？**

> [!success]- 点击展开参考答案与机制解析
> **解析**：
> 1. **第一步普通 IAA（$2\,\text{mM}$，室温避光 $30\,\text{min}$）的作用**：将细胞裂解液中**原本处于还原态的游离巯基（$\text{-SH}$）不可逆烷基化封闭为 $\text{-S-CAM}$**。这样在后续用 $4\,\text{mM}$ DTT（$55\,^\circ\text{C}$）还原蛋白二硫键后，新暴露出来的游离巯基就**100% 专一地来源于原位存在的二硫键（$\text{-S-S-}$）**，再被 $8\,\text{mM}$ IAA-alkyne 捕获标记（$\text{-S-ALK}$），从而避免海量游离半胱氨酸对二硫键定量的背景淹没。
> 2. **$\text{Na}_2\text{S}_2\text{O}_4$（$50\,\text{mM}$ 保险粉）洗脱的作用**：生物素-链霉亲和素结合亲和力极强（$K_d \approx 10^{-14}\,\text{M}$ `[背景补充]`），常规条件极难完整洗脱；探针 **azido-azo-biotin** 中设计了可化学裂解的**偶氮键（azo linker）**，加入 $\text{Na}_2\text{S}_2\text{O}_4$ 可温和、高效地特异性切断偶氮键，将带小分子量残留标签（$\text{H}_{15}\text{O}_2\text{C}_{13}\text{N}_5$，$273.1226\,\text{Da}$）的二硫键来源肽段完整释放出来，极大提升 Q Exactive HF-X 质谱检出灵敏度与位点定位精度。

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
