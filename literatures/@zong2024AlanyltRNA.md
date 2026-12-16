---
title: Alanyl-tRNA synthetase, AARS1, is a lactate sensor and lactyltransferase that lactylates p53 and contributes to tumorigenesis
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/乳酸化
- 肿瘤代谢/乳酸感应
- 翻译后修饰/赖氨酸乳酸化
- 抑癌基因/p53
- 分子生物物理/液液相分离
- 化学生物学/遗传密码子扩展
- 文献精读/Cell
authors:
- Zhi Zong
- Feng Xie
- Shuai Wang
- Xiaojin Wu
- Zhenyu Zhang
- Bing Yang
- Fangfang Zhou
journal: Cell
year: 2024
doi: 10.1016/j.cell.2024.04.002
status: 精读完成
related: []
collections:
- 肿瘤代谢/6. 代谢物的非经典功能：致癌代谢物、乳酸化与新型细胞死亡
citekey: zong2024AlanyltRNA
zotero-key: PNPW3TKK
zotero_uri: zotero://select/library/items/PNPW3TKK
published: '2024-05-09'
---

# Alanyl-tRNA synthetase, AARS1, is a lactate sensor and lactyltransferase that lactylates p53 and contributes to tumorigenesis

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/PNPW3TKK)
> - **PDF 附件**：[Zong et al. - 2024 - Alanyl-tRNA synthetase, AARS1, is a lactate sensor and lactyltransferase that lactylates p53 and con.pdf](zotero://open-pdf/library/items/6W9FKHBA)
> - **Citekey**：`@zong2024AlanyltRNA`

---

> [!abstract] 一句话核心突破与范式革命
> 本研究由苏州大学周芳芳团队与加州大学旧金山分校杨兵团队合作发表于 *Cell*（2024 年 5 月 9 日），彻底改写了自 2019 年 Zhang et al. 发现[[赖氨酸乳酸化|Lysine lactylation, Klac]]以来“仅依赖低丰度乳酰辅酶 A（Lactyl-CoA）与乙酰转移酶 p300 催化”的传统认知。作者通过全基因组 CRISPR 筛选锁定胞质[[丙氨酰-tRNA合成酶1|Alanyl-tRNA synthetase 1, AARS1]]（亦称 HsAlaRS）作为**直接的细胞内 L-乳酸感受器与单酶 ATP 依赖性乳酸化转移酶（Lactyltransferase）**：⭐ AARS1 直接结合 L-乳酸与 ATP 生成高能中间体 **Lactate-AMP（乳酰-AMP）**，无需 Lactyl-CoA 即可将乳酰基共价转移至靶蛋白赖氨酸残基，驱动全蛋白质组乳酸化；其中对抑癌因子 **p53 DNA 结合域（DBD）的 K120 与 K139 位点**进行乳酸化，通过电荷中和破坏 p53 与DNA的静电互作及其[[液-液相分离|Liquid-liquid phase separation, LLPS]]，抑制 p53 抑癌转录程序从而促进肿瘤发生；而运动营养补剂[[β-丙氨酸|β-alanine]]可高亲和力竞争性占据 AARS1 活性口袋，阻断 p53 乳酸化并显著增强多柔比星（Doxorubicin）化疗敏感性。

## 1. 研究背景、未解之谜与范式定位

肿瘤细胞即便在氧气充足的条件下仍高度依赖有氧糖酵解（[[瓦博格效应|Warburg effect]]），将大量葡萄糖转化为 L-乳酸并在肿瘤微环境及胞内累积至 $10\text{–}40\ \text{mM}$ 水平 `[背景补充]`。自 2019 年赵英明团队在 *Nature* 首次报道组蛋白赖氨酸乳酸化以来，L-乳酸被证实可直接作为表观遗传与蛋白质翻译后修饰（PTM）的化学供体，广泛参与免疫细胞分化、肿瘤免疫监视、纤维化与缺血性损伤等过程。然而，领域内长期存在两大核心生化瓶颈：

1. **供体丰度与催化酶悖论**：经典的[[乳酰辅酶A|Lactyl-CoA]]依赖模型（p300/CBP 催化）要求存在特异性乳酰-CoA 合成酶将 L-乳酸转化为 Lactyl-CoA；但在哺乳动物细胞中，Lactyl-CoA 的稳态浓度极低（通常低于乙酰-CoA 数百至数千倍 `[背景补充]`），且哺乳动物专一性乳酰-CoA 合成酶长期缺如，难以解释全蛋白质组范围内如此广泛且高动态的赖氨酸乳酸化修饰。
2. **代谢异常与经典抑癌通路的直接耦联缺失**：约半数人类恶性肿瘤携带 *TP53* 基因突变，而在另一半保留**野生型 p53（WT p53）**的肿瘤中，p53 抑癌活性同样常被功能性沉默。肿瘤代谢产物 L-乳酸是否能以非基因突变方式直接灭活野生型 p53，其胞内感应机制此前完全未知。

> [!info] 物理与生化直觉类比：为何氨酰-tRNA 合成酶会被“征用”为高阈值乳酸感受器？
> 经典的[[氨酰-tRNA合成酶|Aminoacyl-tRNA synthetase, ARS]]催化第一步即利用 ATP 将氨基酸羧基活化为高能氨酰-AMP（Aminoacyl-AMP）。L-乳酸（$\text{CH}_3\text{-CH(OH)-COOH}$）与 L-丙氨酸（$\text{CH}_3\text{-CH(NH}_2\text{)-COOH}$）在立体化学构型上仅相差一个 $\alpha$-羟基与 $\alpha$-氨基。在生理低乳酸状态下，AARS1 对 L-丙氨酸的催化效率（$k_{cat}/K_m$）是 L-乳酸的 **6,530 倍**，因此严格忠实于蛋白质翻译；而当肿瘤发生 Warburg 效应导致胞内 L-乳酸飙升至数十毫摩尔（逼近 AARS1 对乳酸的米氏常数 $K_m = 36\ \text{mM}$）时，AARS1 就像一个**高阈值化学开关（High-threshold Metabolic Switch）**，被高浓度 L-乳酸“劫持”并切换至乳酰-AMP 合成与蛋白乳酸化模式，将糖酵解通量直接翻译为蛋白质组功能重编程。

```mermaid
flowchart LR
    A["Warburg 有氧糖酵解亢进"] --> B["胞内 L-乳酸高度累积 (10–40 mM)"]
    B --> C{"AARS1 高阈值感应<br/>(Kd ≈ 35 μM, Km = 36 mM)"}
    D["ATP + Mg2+"] --> C
    C -->|"Step 1: 释放 PPi"| E["高能中间体 Lactate-AMP"]
    E -->|"Step 2: 释放 AMP (无需 Lactyl-CoA)"| F["全蛋白质组赖氨酸乳酸化<br/>(4,544 Klac 位点 / 1,704 蛋白)"]
    F --> G["核心底物: p53 DBD<br/>K120 / K139 位点乳酸化"]
    G --> H["赖氨酸正电荷中和 + 阻断 Tip60 乙酰化"]
    H --> I["p53RE-DNA 亲和力骤降 10–1,000 倍<br/>+ 核内 LLPS 凝聚体瓦解"]
    I --> J["p21 / PUMA / BAX 转录沉默 → 肿瘤发生"]
    K["β-丙氨酸竞争性抑制<br/>(Kd ≈ 4.0 μM)"] -.->|"表观 Kd 升至 3.9 mM<br/>(亲和力降 111 倍)"| C
```

## 2. 颠覆性双催化路径对比与化学计量机制

### 2.1 AARS1 两步单酶催化化学计量式

结合结构对接（HsAlaRS PDB: `4XEM`；EcAlaRS PDB: `3HXY`）与体外焦磷酸（$\text{PP}_i$）、Lactate-AMP 及 AMP 产物定量检测，Zong 等人确立了 AARS1 催化赖氨酸乳酸化的严格两步单酶反应机制：

**第一步：ATP 依赖性乳酸活化（生成高能混合酸酐中间体 Lactate-AMP）**
$$\text{L-Lactate} + \text{ATP} \xrightarrow[\text{Mg}^{2+}]{\text{AARS1}} \text{Lactate-AMP} + \text{PP}_i$$

**第二步：AARS1 酶控乳酰基转移（共价修饰底物赖氨酸 $\varepsilon$-氨基）**
$$\text{Lactate-AMP} + \text{Protein-Lys-}\varepsilon\text{-NH}_2 \xrightarrow{\text{AARS1}} \text{Protein-Lys-}\varepsilon\text{-NH-CO-CH(OH)CH}_3\ (\text{Klac}) + \text{AMP}$$

**总反应净化学计量式与质谱质量偏移：**
$$\text{L-Lactate} + \text{ATP} + \text{Protein-Lys-NH}_2 \xrightarrow[\text{Mg}^{2+}]{\text{AARS1}} \text{Protein-Klac} + \text{AMP} + \text{PP}_i \qquad (\Delta m = +72.0211\ \text{Da})$$

⭐ **关键机制甄别（酶控转移 vs 非酶扩散）**：作者通过脱盐柱去除预孵育体系中的 HsAlaRS 蛋白后发现，仅含 Lactate-AMP 的滤液**无法**修饰细胞裂解液或纯化 p53，只有重新补加 HsAlaRS 蛋白后才出现强乳酸化信号（Figure 3L, S6F–S6G）。这排除了 Lactate-AMP 自由扩散引起非特异性化学修饰的可能，证明 ==AARS1 既是乳酸活化酶，又是必需的乳酰基转移酶==。

### 2.2 AARS1（ATP/Lactate-AMP）vs p300/CBP（Lactyl-CoA）双路径对比

| 比较维度 | AARS1 路径（Zong et al., 2024 *Cell*） | 经典 p300/CBP 路径（Zhang et al., 2019 *Nature* `[背景补充]`） | 线粒体同源酶 AARS2（Mao et al., 2024 *Cell Res.* `[原文讨论提及]`） |
| :--- | :--- | :--- | :--- |
| **催化酶体系** | **单酶体系**（AARS1 兼具感应、活化与转移功能） | **多酶体系**（需未知酰基-CoA 合成酶 + p300/CBP 转移酶） | 单酶体系（线粒体丙氨酰-tRNA 合成酶） |
| **直接能量与化学供体** | **L-乳酸 + ATP** $\rightarrow$ **Lactate-AMP**（无需 CoA） | **Lactyl-CoA**（胞内丰度极低，受限于 CoA 池 `[背景补充]`） | L-乳酸 + ATP $\rightarrow$ Lactate-AMP |
| **乳酸结合与动力学常数** | HsAlaRS: $K_d \approx 35\ \mu\text{M}$, $K_m = 36 \pm 7.09\ \text{mM}$；EcAlaRS: $K_d \approx 13\ \mu\text{M}$ | 原文未报告（依赖上游 CoA 合成酶动力学） | 原文未报告具体数值 |
| **进化保守性** | **极高**（从原核 *E. coli* EcAlaRS 到人源 HsAlaRS 共享 73% 靶点） | 主要见于真核生物乙酰转移酶系统 `[背景补充]` | 真核线粒体保守 |
| **主要亚细胞定位** | 胞质为主，可与核内/穿梭蛋白（如 p53）直接互作；底物广布核（751）、质（54）等 | 细胞核（经典以组蛋白 H3K18la 等染色质修饰为主 `[背景补充]`） | 线粒体基质（限制氧化磷酸化 OXPHOS） |
| **全蛋白质组贡献度** | **主导性**：敲低 AARS1 致约 76%–80% Klac 肽段下降；过表达致 87%–90% 上升 | 局限于特定核内/组蛋白亚群 `[背景补充]` | 线粒体蛋白质组 |
| **特异性化学抑制策略** | **$\beta$-丙氨酸**竞争性结合（$K_d \approx 4.0\ \mu\text{M}$），下调约 89%–90% Klac 肽段 | 经典 HAT 抑制剂（如 C646/A-485，同时抑制乙酰化 `[背景补充]`） | 原文未报告 |

![zong2024_illust1_dual_catalysis](../attachments/Zotero/zong2024AlanyltRNA/zong2024_illust1_dual_catalysis.webp)

> [!tip] 原理插图导读（图 1：AARS1 单酶直接催化 vs 经典 p300/CBP 路径）
> 请重点对比左右两条路径的**化学中间体与酶学复杂度**：左侧 AARS1 绕过了“未知乳酰-CoA 合成酶”与极低丰度 Lactyl-CoA 的限速瓶颈，直接以肿瘤高浓度 L-乳酸（$10\text{–}40\ \text{mM}$）与丰沛的 ATP 为原料，经单酶两步催化生成 Lactate-AMP 并完成底物赖氨酸共价修饰；这从热力学与动力学两方面解释了为何细胞内存在数千个非组蛋白乳酸化位点。

## 3. 全文核心实验数据与逐 Figure 深度精讲

### 3.1 Figure 1：肿瘤源性乳酸是 p53 的天然抑制剂并诱导 p53 乳酸化

![zong2024_fig1](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig1.webp)

本部分从临床队列、转基因自发瘤模型、同基因细胞株与无细胞生化体系四个层级，确立了“乳酸 $\rightarrow$ 未知胞内因子 $\rightarrow$ p53 乳酸化 $\rightarrow$ p53 失活”的因果链条：

- **Panel A（临床相关性）**：在 TCGA 乳腺癌（BRCA）**野生型 *TP53*** 队列（$n = 633$）中，按 `HP_INCREASED_SERUM_LACTATE` 基因集划分为高/低乳酸组，高乳酸组（$\text{Lac}^{\text{high}}$）的 KEGG p53 信号通路 ssGSEA 评分显著更低（$p = 6.1 \times 10^{-6}$）。
- **Panel B–C（外源乳酸体内促瘤与抑 p53）**：NSG 免疫缺陷小鼠接种 MMTV-PyMT 原代乳腺癌细胞（$2.5 \times 10^6$ cells），接种前 7 天起每日腹腔注射（i.p.）PBS 或 **$1\ \text{g}\cdot\text{kg}^{-1}$ 乳酸钠（NaLac）**（$n = 5$）。NaLac 组无瘤生存期显著缩短（$p = 0.004$）、可触及肿瘤（$\approx 20\ \text{mm}^3$）出现时间提前（$p = 0.0073$）、肿瘤体积显著增大（$p < 0.0001$），且原发瘤内 p53 活性评分（以 *Cdkn1a* 与 *Puma* mRNA 归一化之和定义）显著受抑（$p < 0.001$）。此外，在 C57BL 小鼠 12.5 Gy $\gamma$-射线辐照模型中，NaLac 预处理 7 天亦显著抑制胸腺 p53 靶基因诱导与细胞凋亡（Figure S1D–S1F）。
- **Panel D–G（内源 LDHA 基因敲除验证）**：构建乳腺上皮特异性单等位基因敲除小鼠 $Ldha^{\text{fl/+}}\text{Cre}^+;\text{MMTV-PyMT}$（$n = 5$ vs $\text{Cre}^-\ n = 5$）。LDHA 蛋白下降约 50%（$p < 0.001$，Panel D），导致自发乳腺瘤无瘤生存期显著延长（$p = 0.0198$，Panel E）、瘤内乳酸浓度（$\mu\text{mol/g}$）与肿瘤负荷同步下降（Panel F），而瘤内 p53 活性评分显著回升（Panel G）。
- **Panel H–I（细胞内源与外源乳酸调控依赖 WT p53）**：在 HCT116 $p53^{+/+}$ 细胞中，糖酵解抑制剂 **2-DG（$10\ \text{mM}$, 24 h）**或 [[乳酸脱氢酶A|LDHA]] 抑制剂 **Oxamate（$10\ \text{mM}, 20\ \text{mM}$, 24 h）**显著上调 *MDM2*、*CDKN1A*、*PUMA*、*BAX*、*NOXA* 转录，而在 $p53^{-/-}$ 细胞中完全无变化（Panel H）。反之，**$25\ \text{mM}$ L-乳酸**（24 h）显著抑制 MDM2 抑制剂 **Nutlin-3（$10\ \mu\text{M}$）**诱导的 WT p53 靶基因激活（Panel I）。
- **Panel J–L（无细胞荧光素酶片段互补实验 LCA 锁定“热敏感蛋白因子”）**：作者采用体外 [[荧光素酶片段互补分析|Luciferase complementation assay, LCA]]（原理见 Figure S2A：活性 p53 结合 DNA 寡核苷酸后会排挤 ZF2-Cluc 从而**降低**荧光素酶信号；p53 失活则荧光信号**升高**）。将原核纯化 p53-His 与 **$2\ \text{mM}$ 乳酸**直接孵育无法引起乳酸化或失活；仅当同时加入 HEK293T 总细胞裂解液（TCL）时，p53 发生显著乳酸化并丧失活性，而将 TCL 在 **$95^\circ\text{C}$ 煮沸 5 min 变性**后该效应完全消失（Panel J）。同理，从 $25\ \text{mM}$ 乳酸或乳酸钠预处理 24 h 的 HEK293T 细胞中纯化的 Flag-p53 呈强乳酸化且 LCA 活性显著受损（Panel K）。⭐ 这直接证明**细胞内存在热敏感的蛋白质机器（乳酸感受器/乳酸化写入酶）**介导 p53 乳酸化（Panel L）。

### 3.2 Figure 2：全基因组 CRISPR 筛选锁定 AARS1 主导全蛋白质组乳酸化

![zong2024_fig2](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig2.webp)

- **Panel A–B（全基因组 CRISPR 筛选）**：在稳定表达 `p53RE-GFP` 报告基因的 HeLa 细胞中转导人全基因组 CRISPR-Cas9 sgRNA 文库（Addgene 1000000048，含 **123,411 条 gRNA 靶向 19,050 个基因**），经 **$25\ \text{mM}$ 乳酸 + $10\ \mu\text{M}$ Nutlin-3** 处理 24 h 后，通过 FACS 分选 **Top 10% GFP 高表达细胞**（即敲除后可解除乳酸对 p53 抑制的基因）进行深度测序与 MAGeCK RRA 评分。⭐ **AARS1** 以绝对优势位居 RRA 评分与富集倍数双第一（$\text{FDR} < 0.001$，第二名为乳酸转运体 *SLC16A1*/MCT1，印证了筛选的极高特异性）。关键对照（Figure S3H）通过嘌呤霉素（Puromycin, $1\ \mu\text{g/mL}$）掺入实验排除了 AARS1 敲低通过抑制整体蛋白质翻译而影响肿瘤生长的混杂因素。
- **Panel C–F（AARS1 敲低导致全蛋白质组乳酸化崩塌）**：采用无标记定量（LFQ）pan-anti-Klac 免疫亲和富集质谱分析（Panel C）。在 si-AARS1 敲低的 HeLa 细胞中，共鉴定 191 条 Klac 肽段（123 个蛋白），其中 **146 条肽段（76%，正文约 80%）**与 **104 个蛋白（85%）**的乳酸化强度下降（ratio $< 1$），45 条肽段（24%）下降超 2 倍，**17 条肽段（9%）与 15 个蛋白（12%）下降超 10 倍**（ratio $< 0.1$）。
- **Panel G–N（人源 HsAlaRS 与原核 EcAlaRS 高度保守的功能重叠）**：过表达人源 HsAlaRS 后，在 1,348 条 Klac 肽段（703 个蛋白）中，**1,169 条肽段（87%）与 642 个蛋白（91%）**信号增强（ratio $> 1$），**551 条肽段（41%）与 390 个蛋白（55%）增强超 10 倍**（代表靶点包括 PARP1 K637、CREB1 K122、PGAM1 K253、EP300 K17、HMGB1 K44 等，Panel G–I）。令人震撼的是，在哺乳动物细胞中异源表达大肠杆菌同源酶 **EcAlaRS** 同样强力提升全乳酸化组（1,343 条肽段中 76% 上调，33% 上调超 10 倍，Panel K–M）；HsAlaRS 与 EcAlaRS 共享 **522 个修饰位点**与 **389 个靶蛋白**（Panel N），在共同鉴定的乳酸化肽段中高达 **73%** 同步受两者增强（Figure S4C），证实 AARS1 的乳酸化催化功能是从原核到真核高度保守的古老机制。
- **Panel O–S（$\beta$-丙氨酸化学抑制完美模拟 AARS1 敲低）**：鉴于 $\beta$-丙氨酸结构酷似乳酸与丙氨酸，用 **$100\ \text{mM}\ \beta$-丙氨酸**预处理 HeLa 细胞 24 h，导致 195 条 Klac 肽段中的 **174 条（89%）**与 123 个蛋白中的 **109 个（89%）**乳酸化强度下降，15 条肽段（8%）下降超 10 倍（Panel O–Q）。更重要的是，si-AARS1 下调位点与 $\beta$-丙氨酸下调位点重叠高达 **129 个位点（占 si-AARS1 靶点的 88.4%，占 $\beta$-丙氨酸靶点的 74.1%，Panel R）**，确证 $\beta$-丙氨酸通过靶向 AARS1 抑制全局乳酸化。

### 3.3 Figure 3：AARS1 直接结合乳酸并催化 ATP 依赖性乳酸化

![zong2024_fig3](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig3.webp)

- **Panel A–C 与 Figure S5B/S5D（MST 亲和力定量与 $\beta$-丙氨酸竞争曲线）**：通过[[微量热泳动|Microscale thermophoresis, MST]]测定重组纯化蛋白与配体的直接结合常数（详细参数汇总见第 4 节表）：
  - L-乳酸结合 EcAlaRS：$K_d \approx 13\ \mu\text{M}$（重复实验 Fig 3F 为 $11\ \mu\text{M}$）；结合 HsAlaRS：$K_d \approx 35\ \mu\text{M}$（Fig 3F 为 $38\ \mu\text{M}$）；而乙酸（Acetate）完全不结合（Panel A）。
  - $\beta$-丙氨酸具有**更高亲和力**：结合 EcAlaRS $K_d \approx 2.7\ \mu\text{M}$，结合 HsAlaRS $K_d \approx 4.0\ \mu\text{M}$（比 L-乳酸高约 8.8 倍，Figure S5B）。
  - 体外加入 **$2\ \text{mM}\ \beta$-丙氨酸**后，Biotin-乳酸 Pull-down 结合被强烈阻断（Panel B），MST 中 L-乳酸的表观 $K_d$ 剧烈右移：**EcAlaRS 从 $13\ \mu\text{M}$ 升至 $0.5\ \text{mM}$（亲和力下降 ~38 倍），HsAlaRS 从 $35\ \mu\text{M}$ 升至 $3.9\ \text{mM}$（亲和力下降 ~111 倍，Figure S5D）**。
- **Panel D–F（分子对接与保守乳酸结合口袋验证）**：将 L-乳酸对接至 HsAlaRS（PDB: `4XEM`，与 Ala-AMP 类似物 Ala-SA 重叠）及 EcAlaRS（PDB: `3HXY`，含 ATP 与 2 个 $\text{Mg}^{2+}$）晶体结构中，鉴定出跨物种绝对保守的直接接触残基：
  - **HsAlaRS 乳酸结合位点**：`M46`、`R77`、`N216`、`D239` 及维持口袋尺寸的 `G241`（全部突变为丙氨酸构建 **HsAlaRS-5A**）；
  - **EcAlaRS 乳酸结合位点**：`M43`、`R69`、`W170`、`N212`、`D235` 及 `G237`（全突变构建 **EcAlaRS-6A**）。
  - Biotin-乳酸 Pull-down（Panel E）与 MST（Panel F）证实，5A/6A 突变体完全丧失乳酸结合能力；圆二色谱（CD，50 mM 乳酸）显示乳酸仅诱导 WT 而非 5A/6A 发生构象变化（Figure S5G–S5H）。
- **Panel G–L（体外重建体系确立 ATP 依赖性与校对域非必需性）**：在 HEK293T 细胞裂解液中加入纯化 EcAlaRS 或 HsAlaRS，仅当**同时存在乳酸（$2\ \text{mM}$）与 ATP（$2\ \text{mM}$）**（$37^\circ\text{C}$ 孵育 2 h）时方可催化强烈全局乳酸化，且可被 **$2\ \text{mM}\ \beta$-丙氨酸**阻断（Panel G, I）。乳酸结合缺陷突变体（EcAlaRS-6A / HsAlaRS-5A）或 **ATP 结合缺陷突变体**（EcAlaRS-`R69A&G239A` / HsAlaRS-`R77A&G243A`）完全丧失催化活性；而**校对（Editing）活性缺陷突变体**（EcAlaRS-`C666A` / HsAlaRS-`C723A`）催化效率与 WT 相当（Panel H, J, K），说明 AARS1 催化乳酸化**不依赖**其经典的氨酰-tRNA 校对功能。脱盐去除 HsAlaRS 后的回补实验（Panel L）则铁证了 AARS1 本身必须参与第二步乳酰基转移。
- **Panel M–Q（体外 EcAlaRS 乳酸化组学全景与序列基序）**：体外重建体系经 LC-MS/MS 共鉴定出 **1,704 个蛋白上的 4,544 个 Klac 位点**（包含 p53，Panel M–N），亚细胞定位以细胞核最多（751 个蛋白），其次为胞质（54）、质膜（33）、线粒体（11）。47%（801 个）蛋白含单个位点，2.8%（48 个）含超 10 个位点（如 KI67 含 60 个、TCOF 含 33 个、NCOR1 含 29 个，Panel O）。pLogo 基序分析（Panel P–Q）揭示 Klac 位点周围富含带正电荷的**赖氨酸（K）**，半胱氨酸（C）与亮氨酸（L）显著贫化，且 **$-1$ 位富集丝氨酸（S）、$+3$ 位富集脯氨酸（P）**，$+1$ 位排斥脯氨酸（P）与谷氨酸（E）。GO 分析显示靶蛋白显著富集于核糖体生物发生、染色质重塑、RNA 剪接与 DNA 复制修复（Figure S6A）。

![zong2024_illust2_pocket_beta_alanine](../attachments/Zotero/zong2024AlanyltRNA/zong2024_illust2_pocket_beta_alanine.webp)

> [!tip] 原理插图导读（图 2：AARS1 活性口袋识别与 $\beta$-丙氨酸竞争性抑制）
> 图中左侧精确呈现了 HsAlaRS 活性口袋（`M46/R77/N216/D239/G241`）在三种结构相似小分子间的竞争平衡：生理底物 L-丙氨酸（$K_m = 0.08\ \text{mM}$）、肿瘤高累积病理底物 L-乳酸（$K_d \approx 35\ \mu\text{M}, K_m = 36\ \text{mM}$）以及高亲和力竞争抑制剂 $\beta$-丙氨酸（$K_d \approx 4.0\ \mu\text{M}$）。$\beta$-丙氨酸凭借近 9 倍的亲和力优势将 L-乳酸的表观 $K_d$ 推高 111 倍至 $3.9\ \text{mM}$，从而在体液/瘤内药理浓度下有效“解锁”被乳酸沉默的 p53。

### 3.4 Figure 4：AARS1 经 Lactate-AMP 中间体特异性乳酸化 p53 的 K120 与 K139

![zong2024_fig4](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig4.webp)

- **Panel A–D（AARS1 与 p53 直接物理互作）**：公共 p53 互作组质谱网络筛选出 AARS1 为 p53 结合蛋白（Panel A）；体外 Strep Pull-down（Panel B）与 MST 定量证实纯化 p53 直接结合 HsAlaRS（**$K_d \approx 39\ \mu\text{M}$**，Panel C）与 EcAlaRS（**$K_d \approx 21\ \mu\text{M}$**，Figure S6C），但不结合 BSA 对照；内源性 Co-IP 在 HEK293T 与 HeLa 细胞中均证实内源 HsAlaRS 与 p53 结合（Panel D）。
- **Panel E–I（锁定 p53 DBD 中进化保守的 K120 与 K139 位点）**：LC-MS/MS 鉴定出 p53 DNA 结合域（DBD, aa 100–300）内的 **K120** 与 **K139** 为 AARS1 催化的乳酸化位点，二者在人、鼠、猴、鸡、爪蟾、斑马鱼中高度保守（Panel E–F）。作者自制了兔多抗 `anti-Lactyl-K120`（抗原肽 `LHSGTA(Klac)SVTCTY`）与 `anti-Lactyl-K139`（抗原肽 `FCQLA(Klac)TCPVQLW`），经 K120R、K139R、2KR 突变及 ELISA 滴度验证（Panel G, S6E）具有极高特异度。在 HEK293T 细胞中，$25\ \text{mM}$ 乳酸/乳酸钠显著增强内源 p53 K120/K139 乳酸化（Panel H），而 $10\ \text{mM}$ 2-DG 或 $20\ \text{mM}$ Oxamate 处理 16–24 h 使其显著消退（Panel I）。
- **Panel J–M（ARS 家族排除试验与体外重建验证）**：逐一敲低全部与 p53 互作的 ARS 家族成员（AARS1、LARS1、IARS1、EPRS1、MARS1、TARS1、QARS1），**唯有敲低 AARS1** 的细胞裂解液丧失对 p53 K120/K139 乳酸化及失活的能力（Panel J）。细胞内过表达 HsAlaRS-WT（而非 5A 或 R77A&G243A）强力促进 p53 双位点乳酸化且可被 $100\ \text{mM}\ \beta$-丙氨酸阻断（Panel K）；shAARS1 或 $Aars^{\text{fl/+}}\text{Cre}^+$ 原代乳腺上皮细胞完全阻断乳酸诱导的 p53 乳酸化（Panel L）；纯化组分体外反应同样完美重现（Panel M）。
- **Panel N–O 与 Figure S6H（Lactate-AMP、$\text{PP}_i$ 与 AMP 化学计量实证及酶动力学常数）**：
  - 在**无底物蛋白（No substrate）**时，EcAlaRS-WT 或 HsAlaRS-WT 与乳酸+ATP 孵育生成大量 **Lac-AMP**（质谱定量）并释放等量 **$\text{PP}_i$**，而几乎不产生 **AMP**；
  - 加入**底物蛋白 p53（+Substrate）**后，**Lac-AMP 显著消耗**，同步伴随 **AMP 大量生成**，而 $\text{PP}_i$ 保持不变，且 5A/6A 或 ATP 结合突变体均无任何产物生成（Panel N–O）。
  - **酶动力学参数（Figure S6H, $\text{PP}_i$ 交换实验）**：HsAlaRS 催化 L-丙氨酸的 $k_{cat} = 1.23 \pm 0.08\ \text{s}^{-1}$、$K_m = 0.08 \pm 0.013\ \text{mM}$、$k_{cat}/K_m = 15.78\ \text{s}^{-1}\cdot\text{mM}^{-1}$；催化乳酸钠（NaLac）的 **$k_{cat} = 0.09 \pm 0.01\ \text{s}^{-1}$、$K_m = 36 \pm 7.09\ \text{mM}$、$k_{cat}/K_m = 0.0024\ \text{s}^{-1}\cdot\text{mM}^{-1}$**（催化效率比值为 **$1/6530$**）。这精妙解释了肿瘤高乳酸微环境是触发 AARS1 乳酸化功能的热力学前提。

### 3.5 Figure 5：遗传密码子扩展（GCE）定点乳酸化证明 K120/K139 破坏 p53 DNA 结合与 LLPS

![zong2024_fig5](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig5.webp)

传统研究依赖 K$\rightarrow$Q/R 突变模拟修饰，无法区分乳酸化与其他酰化（如乙酰化）的真实化学结构效应。本研究在化学生物学方法学上实现重大突破：

- **Panel A–B 与 Figure S9（开发 LacKRS 正交翻译系统）**：晶体结构（PDB: `1TSR`）显示 K120 与 K139 紧邻 p53-DNA 结合界面（Panel A）。作者对巴氏甲烷八叠球菌吡咯赖氨酰-tRNA 合成酶（*Mb*PylRS）底物口袋的 6 个残基（L266, L270, Y271, L274, C313, Y349）进行饱和突变与正负筛选，获得高效率识别非天然氨基酸 $N^6\text{-((S)-2-hydroxypropanoyl)-L-lysine}$ (**LacK**) 的变体 4（**`L270I, Y271L, L274A, C313F`**，命名为 **LacKRS**），并成功拓展至哺乳动物细胞，在原核与真核体系均高效制备出 100% 化学均一的 `p53 Non-Lac`、`p53 K120-Lac`、`p53 K139-Lac` 与 `p53 Dual-Lac`（Panel B, I）。
- **Panel C–E（DNA 结合亲和力呈协同性断崖式暴跌）**：MST 定量测定纯化 p53 与 Cy5-p53RE DNA 的结合常数（Panel C）：
  - `p53 Non-Lac`：**$K_d \approx 51\ \text{nM}$**；
  - `p53 K139-Lac`：**$K_d \approx 860\ \text{nM}$**（下降约 **10–17 倍**）；
  - `p53 K120-Lac`：**$K_d \approx 7\ \mu\text{M}$**（下降约 **100–137 倍**）；
  - `p53 Dual-Lac`：**$K_d \approx 35\ \mu\text{M}$**（下降约 **686–1,000 倍**，呈现强协同失活效应！）。
  - EMSA 凝胶迁移实验（Panel D）与生物素化 p53RE DNA Pull-down（Panel E）完全印证上述梯度丧失。
- **Panel F–H（破坏 DNA 驱动的液-液相分离 LLPS 与流动性）**：前期实验（Figure S7–S8）已确立激活态 p53 在胞内形成可被 5% 1,6-己二醇（Hex）解聚的核内相分离凝聚体，且 **DBD 结构域与 p53RE-DNA 结合是 p53 发生高效 LLPS 的必要条件**。体外混合 $20\ \mu\text{M}$ GFP-p53 与 $500\ \text{nM}$ Cy3-p53RE DNA 时，`p53 Non-Lac` 形成致密液滴且[[荧光漂白后恢复|FRAP]] 200 s 内快速恢复；而 `K120-Lac`、`K139-Lac` 与 `Dual-Lac` 的液滴面积近乎归零（$p < 0.0001$）且 FRAP 恢复显著受阻（Panel F–G），LCA 活性亦同步丧失（Panel H）。
- **Panel I–M（哺乳动物细胞内相分离与转录失活验证）**：在 $p53^{-/-}$ HCT116、H1299 及 HeLa 细胞中，利用 N 端融合乳酸化 Flag 标签（`DYKDDDDK-Lac`）作为野生型等量表达对照（`p53WT`），证实 `p53 K120-Lac`、`K139-Lac` 与 `Dual-Lac` 丧失结合 p53RE-DNA 能力（Panel J），在丝裂霉素 C（MMC, $5\ \mu\text{M}$, 18 h）刺激下无法形成核内相分离斑点（Panel K），Nutlin-3（$5, 10\ \mu\text{M}$）刺激下无法诱导 p21 与 PUMA 表达（Panel L）；在 `p53-DBD-mCherry-Cry2` 光遗传学相分离（optoIDR）系统中，蓝光照射仅在 WT-DBD 而非乳酸化 DBD 中诱导核内液滴聚集（Panel M）。
- **Panel N–O（裸鼠体内 GCE 定点乳酸化致瘤实验）**：将稳定表达空载体（`p53null`）、`p53WT` 或 `p53Dual-Lac` 的 HCT116 $p53^{-/-}$ 细胞皮下接种裸鼠（$5 \times 10^6$ cells，$n = 8$），接种后第 3 天起通过**每日饮水（$50\ \text{mg}\cdot\text{mL}^{-1}$ LacK，每周更换 200 mL）+ 每 3 天灌胃（$200\ \mu\text{L}$ 同浓度 LacK）**维持体内定点乳酸化表达。结果显示 `p53Dual-Lac` 组肿瘤体积与瘤重显著大于 `p53WT` 组（$p < 0.05$）；更引人注目的是，即便在 `p53WT` 组内，内源 p53 K120 与 K139 乳酸化水平亦与最终肿瘤体积呈显著正相关（K120: $r = 0.740, p = 0.036$；K139: $r = 0.734, p = 0.038$，Panel N）。

![zong2024_illust3_p53_llps](../attachments/Zotero/zong2024AlanyltRNA/zong2024_illust3_p53_llps.webp)

> [!tip] 原理插图导读（图 3：p53 DBD 位点特异性乳酸化破坏 DNA 结合与 LLPS）
> 本图从分子静电学与软物质物理双视角拆解了 K120/K139 乳酸化灭活 p53 的核心机理：K120 与 K139 位于 DBD 与 DNA 磷酸骨架互作的关键静电锚点。乳酸化不仅中和了赖氨酸侧链的正电荷（导致 DNA 亲和力暴跌 10–1,000 倍，瓦解 DNA 介导的多价相分离核内凝聚体），同时还在同一赖氨酸位点上**空间排斥了 Tip60 介导的激活性乙酰化（K120Ac/K139Ac）**（见 Figure S11F–S11P），形成“电荷中和 + 乙酰化拮抗”双重抑癌锁死效应。

![zong2024_illust4_crispr_gce](../attachments/Zotero/zong2024AlanyltRNA/zong2024_illust4_crispr_gce.webp)

> [!tip] 原理插图导读（图 4：全基因组 CRISPR 筛选与 GCE 正交翻译闭环方法学）
> 本研究的技术标杆在于两大正交工具的无缝衔接：左侧利用 `p53RE-GFP` 报告系统在高乳酸+Nutlin-3 压力下逆向筛选出排名第一的乳酸感受器 AARS1；右侧自主进化出 LacKRS 正交翻译系统，首次实现从试管（MST/LLPS）到活细胞（optoIDR/ChIP）再到活体小鼠移植瘤的**100% 化学均一、位点特异性乳酸化蛋白**体内外功能验证，彻底克服了传统拟修饰点突变的假象局限。

### 3.6 Figure 6：肿瘤相关 K120/K139 电荷中和突变（拟乳酸化变体）与乙酰化互斥

![zong2024_fig6](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig6.webp)

- **Panel A–C（临床肿瘤突变谱中的“拟乳酸化”热点）**：分析 IARC TP53 数据库（R20, $n = 27,847$ 例错义突变）与 COSMIC 数据，发现人类肿瘤中天然存在多个中和或反转 K120/K139 正电荷的体细胞突变：`K120N` (1)、`K120Q` (1)、`K120E` (5) 以及 `K139N` (18)、`K139T` (3)、`K139Q` (3)、`K139E` (3)（Panel A–B）。在 Project Achilles RNAi 筛选（如携带 K120N 的 KYSE70 细胞）与 TP53 MITE 全等位基因功能筛选中，这 7 个变体均聚簇于失活突变区（与经典热点 R175H/R273H 同侧，Panel C）。
- **Panel D–H（电荷衰减幅度决定 DNA 结合与相分离丧失程度）**：MST 测定（Panel D）显示所有变体结合 Cy5-p53RE DNA 的亲和力均下降（左图 WT $K_d \approx 40\ \text{nM}$ vs K120N $192\ \text{nM}$、K120Q $317\ \text{nM}$、K120E $258\ \text{nM}$；右图 WT $K_d \approx 42\ \text{nM}$ vs K139N $122\ \text{nM}$、K139T $201\ \text{nM}$、K139Q $82\ \text{nM}$、K139E $556\ \text{nM}$）。其中将正电荷直接反转为负电荷的 **`K120E` 与 `K139E`** 在 DNA Pull-down（Panel E）、*mdm2-Luc*/*puma-Luc* 转录报告（Panel F）、体外液滴形成与 FRAP（Panel G）及细胞核内相分离斑点（Panel H）中均表现出最彻底的功能丧失。
- **Panel I–M（动物模型致瘤性与乙酰化-乳酸化互斥机制）**：在 HCT116 $p53^{-/-}$ 细胞中回补 WT p53 可强力抑制细胞增殖、克隆形成与裸鼠皮下移植瘤生长（$n = 8$），而 `K120E` 与 `K139E` 完全丧失抑癌功能（Panel I–L）。此外，正文结合 **Figure S11F–S11P** 揭示了重要的修饰串扰（PTM Crosstalk）：⭐ **p53 K120/K139 乳酸化与 Tip60 介导的激活性乙酰化（K120Ac/K139Ac）严格互斥**——定点乳酸化完全阻止 Tip60 对相应位点的乙酰化，反之定点乙酰化亦阻断 AARS1 的乳酸化；鉴于 K120Ac/K139Ac 强力增强 p53 DNA 结合与促凋亡转录，乳酸驱动的乳酸化通过占据同一赖氨酸位点直接封闭了 p53 的乙酰化激活通道。

### 3.7 Figure 7：AARS1 的临床预后价值、体内遗传验证与 $\beta$-丙氨酸化疗增敏转化

![zong2024_fig7](../attachments/Zotero/zong2024AlanyltRNA/zong2024_fig7.webp)

- **Panel A–B（AARS1 预后价值严格依赖野生型 *TP53* 状态）**：TCGA BRCA 数据显示 AARS1 在肿瘤组织中显著高表达（$p = 0.004$，Panel A）。Kaplan-Meier 生存分析极具洞见：⭐ **仅在野生型 *TP53* 乳腺癌患者中**，AARS1 高表达显著预示不良总生存期（$\text{HR} = 2.56$, 95% CI $1.39\text{–}4.72$, logrank $p = 0.0019$）；而在 **突变型 *TP53*** 患者中无统计学显著差异（$\text{HR} = 1.76$, 95% CI $0.67\text{–}4.63$, logrank $p = 0.24$，Panel B）。这一分层结果在人类群体层面强有力地印证了 AARS1 的促癌效应核心经由灭活野生型 p53 介导。
- **Panel C–G（乳腺上皮单等位基因敲除 *Aars* 解耦“乳酸-肿瘤负荷”正相关）**：构建 $Aars^{\text{fl/+}}\text{Cre}^+;\text{MMTV-PyMT}$（$n = 9$）与对照 $\text{Cre}^-$（$n = 11$）小鼠。杂合敲低 AARS1 显著延长无瘤生存期（$p = 0.033$，Panel C）并降低总肿瘤负荷（$p < 0.0001$，Panel D）。最精妙的证据在 Panel E：16 周自发瘤中，对照组瘤内乳酸与肿瘤负荷高度正相关（$r = 0.8630, p = 0.0149$），而在 $Aars^{\text{fl/+}}\text{Cre}^+$ 组中**该相关性彻底消失**（$r = 0.2245, p = 0.5614$）；同时瘤内 p53 K120/K139 乳酸化显著降低（Panel F），分离的原代乳腺上皮细胞对 $25\ \text{mM}$ 乳酸介导的 p53 抑制完全脱敏（Panel G）。
- **Panel H–L（泛癌组织芯片与新鲜脑胶质瘤临床样本验证）**：
  - 在覆盖 **16 种人类恶性肿瘤**（食管、胃、结肠、直肠、肝、肺、肾、乳腺、宫颈、卵巢、膀胱、淋巴结、皮肤、脑、前列腺、胰腺）的组织芯片（9 例正常 vs 48 例肿瘤）中，AARS1 在肿瘤中显著高表达（$p = 0.013$，Panel H），且与全局 Lactyl-K（$r = 0.5141, p < 0.001$）及 p53 Lactyl-K120（$r = 0.4072, p = 0.004$）呈显著正相关（Panel I–J）。
  - 在 TCGA 脑胶质瘤队列中，AARS1 表达与 p53 通路 ssGSEA 评分呈显著负相关（$r = -0.32, p = 4.01 \times 10^{-13}$，Panel K）；在郑州大学第一附属医院收集的 20 例新鲜人脑组织（5 例良性对照 vs 15 例胶质母细胞瘤 GBM）蛋白定量中，AARS1（$p = 0.033$）、Lactyl-K（$p = 0.044$）、p53 Lactyl-K120（$p = 0.020$）与 p53 Lactyl-K139（$p = 0.005$）均显著升高（Panel L）。
- **Panel M–P（$\beta$-丙氨酸联合多柔比星化疗增敏）**：裸鼠皮下接种 HCT116 $p53^{+/+}$ 细胞（$5 \times 10^6$ cells，$n = 8$/组），第 6 天起给予 **1.2% (w/v) $\beta$-丙氨酸**（200 mL 自由饮水每周更换 + 每周 3 次 $200\ \mu\text{L}$ 灌胃）与/或**多柔比星（Dox, $5\ \text{mg}\cdot\text{kg}^{-1}$ i.p., 每周 1 次）**至第 40 天。$\beta$-丙氨酸单药适度抑瘤（第 21 天 $p < 0.05$）并降低瘤内 p53 乳酸化（Figure S14H）；与激活 p53 的化疗药 Dox 联用后，第 14 天（$p = 0.007$）与第 21 天（$p = 0.001$）均显著增强抑瘤效果，并显著延长荷瘤小鼠至第 54 天的总生存期（Gehan-Breslow-Wilcoxon 检验 $p = 0.038$，Panel M–O）。

```mermaid
flowchart TD
    subgraph InVivo["临床与体内转化证据闭环"]
        A["TCGA BRCA WT-TP53 队列<br/>AARS1 高表达 HR = 2.56 (p = 0.0019)"] --> B["泛癌 16 瘤种芯片 (n=48) & 新鲜 GBM (n=15)<br/>AARS1 与 p53 K120/K139 乳酸化正相关"]
        C["MMTV-PyMT Aars fl/+ Cre+<br/>解耦乳酸与肿瘤负荷相关性 (r: 0.86 → 0.22)"] --> D["靶向干预策略验证"]
        B --> D
        D --> E["1.2% β-丙氨酸 (饮水+灌胃) + Dox (5 mg/kg i.p.)"]
        E --> F["阻断 p53 乳酸化 → 恢复化疗诱导凋亡<br/>显著延长荷瘤生存期 (p = 0.038)"]
    end
```

## 4. 全文零幻觉核心定量参数总表

| 参数类别 | 具体测定对象 / 实验条件 | 精确数值与单位 | 来源定位 |
| :--- | :--- | :--- | :--- |
| **AARS1-乳酸结合亲和力** | EcAlaRS 结合 L-乳酸（MST） | $K_d \approx 13\ \mu\text{M}$（复测 $11\ \mu\text{M}$） | Fig 3A, 3F |
| **AARS1-乳酸结合亲和力** | HsAlaRS 结合 L-乳酸（MST） | $K_d \approx 35\ \mu\text{M}$（复测 $38\ \mu\text{M}$） | Fig 3A, 3F |
| **AARS1-$\beta$-丙氨酸亲和力** | EcAlaRS / HsAlaRS 结合 $\beta$-丙氨酸（MST） | $K_d \approx 2.7\ \mu\text{M}$ / $4.0\ \mu\text{M}$ | Fig S5B |
| **$\beta$-丙氨酸竞争偏移** | 加 $2\ \text{mM}\ \beta$-丙氨酸后 EcAlaRS / HsAlaRS 结合乳酸 | $K_d \approx 0.5\ \text{mM}$ / $3.9\ \text{mM}$（下降 ~38 / ~111 倍） | Fig S5D |
| **AARS1-p53 蛋白互作** | p53 结合 HsAlaRS / EcAlaRS（MST） | $K_d \approx 39\ \mu\text{M}$ / $21\ \mu\text{M}$ | Fig 4C, S6C |
| **HsAlaRS 动力学（L-Ala）** | 焦磷酸交换法测定 L-丙氨酸动力学 | $k_{cat} = 1.23 \pm 0.08\ \text{s}^{-1}$, $K_m = 0.08 \pm 0.013\ \text{mM}$, $k_{cat}/K_m = 15.78\ \text{s}^{-1}\cdot\text{mM}^{-1}$ | Fig S6H |
| **HsAlaRS 动力学（NaLac）** | 焦磷酸交换法测定乳酸钠动力学 | $k_{cat} = 0.09 \pm 0.01\ \text{s}^{-1}$, $K_m = 36 \pm 7.09\ \text{mM}$, $k_{cat}/K_m = 0.0024\ \text{s}^{-1}\cdot\text{mM}^{-1}$（比值 $1/6530$） | Fig S6H |
| **乳酸化 p53-DNA 结合** | Non-Lac / K139-Lac / K120-Lac / Dual-Lac 结合 Cy5-p53RE | $K_d \approx 51\ \text{nM}$ / $860\ \text{nM}$ / $7\ \mu\text{M}$ / $35\ \mu\text{M}$ | Fig 5C |
| **致癌突变体-DNA 结合** | K120N / K120Q / K120E（对照 WT $40\ \text{nM}$） | $K_d \approx 192\ \text{nM}$ / $317\ \text{nM}$ / $258\ \text{nM}$ | Fig 6D |
| **致癌突变体-DNA 结合** | K139N / K139T / K139Q / K139E（对照 WT $42\ \text{nM}$） | $K_d \approx 122\ \text{nM}$ / $201\ \text{nM}$ / $82\ \text{nM}$ / $556\ \text{nM}$ | Fig 6D |
| **体外乳酸化反应条件** | 标准酶促反应缓冲液（$37^\circ\text{C}$, 2 h） | $500\ \text{nM}$ AARS1, $2\ \text{mM}$ 乳酸, $4\ \text{mM}$ ATP（Fig 3/4 图注中用 $2\ \text{mM}$ ATP）, $2\ \text{mM}\ \text{MgCl}_2$, pH 7.5 | STAR Methods, Fig 3G |
| **细胞处理浓度** | 外源乳酸 / 2-DG / Oxamate / Nutlin-3 / MMC / $\beta$-Ala | 乳酸 $25\ \text{mM}$；2-DG $10\ \text{mM}$；Oxamate $10/20\ \text{mM}$；Nutlin-3 $5/10\ \mu\text{M}$；MMC $5\ \mu\text{M}$；$\beta$-Ala $100\ \text{mM}$ | Fig 1–7, S1–S7 |
| **体外与体内 GCE 浓度** | *E. coli* / 哺乳动物细胞 / 裸鼠给药 LacK | 原核 $2\ \text{mM}$；细胞 $10\ \text{mM}$；裸鼠饮水+每 3 天灌胃 $200\ \mu\text{L}$ ($50\ \text{mg}\cdot\text{mL}^{-1}$) | STAR Methods, Fig 5N |
| **动物模型给药剂量** | NaLac / $\beta$-丙氨酸 / 多柔比星 Dox | NaLac $1\ \text{g}\cdot\text{kg}^{-1}$ daily i.p.；$\beta$-Ala 1.2% (w/v) 饮水+每周 3 次 $200\ \mu\text{L}$ 灌胃；Dox $5\ \text{mg}\cdot\text{kg}^{-1}$ i.p. qw | STAR Methods, Fig 1B, 7M |
| **体外 EcAlaRS 乳酸化组** | HEK293T 裂解液重建鉴定规模 | **4,544 个 Klac 位点** / **1,704 个蛋白**（质量偏移 $+72.0211\ \text{Da}$） | Fig 3N, STAR Methods |
| **AARS1 在肿瘤中绝对浓度** | 患者或小鼠肿瘤胞内 AARS1 摩尔浓度 | 原文未报告 | — |

## 5. 局限性、临床转化考量与领域启示

1. **多底物贡献度拆分尚未穷尽（原文 Limitations 明确指出）**：AARS1 驱动了上千个蛋白的乳酸化（高度富集于核糖体生物发生、RNA 剪接、染色质重塑与 DNA 修复，如 PARP1、HMGB1、NCOR1 等）。尽管本研究在 *TP53* WT vs Mut 生存分层及 GCE 定点乳酸化模型中确证了 p53 K120/K139 的核心地位，但其他非 p53 底物乳酸化在肿瘤演进中的协同权重仍有待系统解析。
2. **结构生物学细节待解析**：p53 K120/K139 乳酸化阻碍 DNA 结合与 LLPS 的原子级冷冻电镜或晶体复合物结构尚未获得；同时 AARS1 如何在氨酰化 tRNA(Ala) 与结合非经典底物蛋白（如 p53）之间切换其构象与亚细胞穿梭（胞质向细胞核的定位机制），仍是未来重要课题。
3. **$\beta$-丙氨酸转化治疗的安全性窗口与神经病变警示**：作者在 Discussion 中审慎提醒，AARS1 兼具蛋白质翻译与乳酸化双重功能，且 *AARS1* 失活突变会导致遗传性神经病变——**腓骨肌萎缩症 2N 型（Charcot-Marie-Tooth disease type 2N, CMT2N）**及婴儿早发癫痫脑病。此外，细胞实验中抑制全局乳酸化使用了高达 $100\ \text{mM}$ 的 $\beta$-丙氨酸（体内使用 1.2% 饮水+灌胃），未来需开发更高选择性、仅阻断 AARS1 乳酰转移或 p53 互作界面而不干扰正常 tRNA(Ala) 氨酰化的小分子抑制剂或 PROTAC 策略 `[背景补充]`。

> [!warning] 延伸思考：AARS1/AARS2 与“代谢物非经典感应酶谱系”的建立
> 结合同期 Mao et al. (2024 *Cell Research*) 报道的线粒体同源酶 **AARS2**（低氧诱导线粒体蛋白 PDHA1/CPT2 乳酸化以抑制 OXPHOS），以及此前报道的氨酰-tRNA 合成酶非经典修饰功能（如 LARS1 感应亮氨酸调控 mTORC1、KARS/MARS 介导赖氨酸氨酰化 `[背景补充]`），Zong et al. (2024) 标志着领域正式从“寻找未知酰基-CoA 合成酶”转向**“古老翻译机器（ARS 家族）直接作为胞内代谢物感受器与 ATP 依赖性酰基转移酶”**的新范式。

## 6. 高阶学术自测题（含折叠解析）

### 题目 1：酶动力学与代谢感应阈值
HsAlaRS 对 L-丙氨酸的 $k_{cat}/K_m$ 高达 $15.78\ \text{s}^{-1}\cdot\text{mM}^{-1}$（$K_m = 0.08\ \text{mM}$），而对乳酸钠的 $k_{cat}/K_m$ 仅为 $0.0024\ \text{s}^{-1}\cdot\text{mM}^{-1}$（$K_m = 36\ \text{mM}$，相差 6,530 倍）。请从生化动力学与肿瘤微环境代谢特征两个层面解释：为何如此低的相对催化效率非但不是缺陷，反而恰恰是 AARS1 作为“肿瘤乳酸感受器”的生理必然性？

> [!success]- 参考答案与解析
> 1. **防止正常组织误触发（保真度屏障）**：正常生理组织胞内 L-乳酸浓度仅约 $1\text{–}2\ \text{mM}$（远低于 $K_m = 36\ \text{mM}$），此时 L-丙氨酸凭借 450 倍更低的 $K_m$ 与 6,530 倍更高的催化效率绝对主导 AARS1 活性口袋，确保蛋白质翻译高保真运行且避免野生型 p53 被误乳酸化失活。
> 2. **高阈值病理感应（动态线性响应区间）**：在 Warburg 效应亢进的肿瘤中，胞内与瘤内 L-乳酸可飙升至 $10\text{–}40\ \text{mM}$，恰好落入 AARS1 对乳酸的 $K_m$（$36\ \text{mM}$）附近——在米氏动力学中，底物浓度接近 $K_m$ 时反应速率对浓度变化最为敏感，同时高浓度乳酸远超胞内游离 L-丙氨酸浓度，从而使 AARS1 能够灵敏感知肿瘤乳酸积累并启动 Lactate-AMP 合成与蛋白乳酸化。

### 题目 2：区分“酶促直接转移”与“活性中间体非酶修饰”的实验设计
假设有审稿人质疑：“AARS1 可能只是合成了化学性质活泼的 Lactate-AMP 混合酸酐，该小分子释放到溶液中后自发对暴露的赖氨酸残基进行非酶促化学修饰（类似于乙酰磷酸或琥珀酰-CoA 的非酶酰化）。”请指出 Zong 等人如何通过关键生化对照实验彻底排除了这一假说？

> [!success]- 参考答案与解析
> 作者在 **Figure 3L** 与 **Figure S6F–S6G** 中设计了精巧的**“预孵育-脱盐除酶-回补验证”实验**：
> 1. 先将 HsAlaRS、L-乳酸与 ATP 预孵育以充分生成 Lactate-AMP 中间体；
> 2. 使用离心脱盐柱（spin desalting column）将大分子 HsAlaRS 蛋白彻底去除，仅保留含 Lactate-AMP 的反应滤液；
> 3. 将该滤液与 HEK293T 细胞裂解液、纯化 p53-His 蛋白或 p53 K120/K139 合成多肽孵育，WB 与 MALDI-TOF 质谱均**未检测到任何乳酸化信号**；
> 4. 唯有向该滤液中**重新补加纯化 HsAlaRS 蛋白**后，才出现强烈的全局乳酸化及 p53 K120/K139 位点乳酸化。
> 结合 Figure 4N 中加入 p53 底物后 Lac-AMP 消耗并伴随 AMP 释放的结果，铁证了 AARS1 本身必须作为催化剂直接执行第二步乳酰基转移。

### 题目 3：遗传密码子扩展（GCE）体内实验的严格对照设计
在 Figure 5N 的裸鼠移植瘤实验中，作者要比较野生型 `p53WT` 与双位点定点乳酸化 `p53Dual-Lac` 的抑癌能力。由于琥珀终止密码子（TAG）的通读效率天然低于普通有义密码子，直接将普通 WT p53 质粒与含两个 TAG 的 `p53Dual-Lac` 质粒对比会产生什么严重混杂偏倚？作者采取了何种巧妙设计予以校正？

> [!success]- 参考答案与解析
> 1. **潜在混杂偏倚**：若对照组采用不含 TAG 的普通野生型 p53，其蛋白质翻译表达量将远高于需要依赖 LacKRS/$\text{tRNA}_{\text{CUA}}$ 通读琥珀密码子的 `p53Dual-Lac` 组；届时观察到的“WT 抑瘤更强”可能仅仅源于 p53 蛋白丰度差异，而非乳酸化本身导致的功能失活。
> 2. **巧妙校正方案（Figure 5N, S10I）**：作者在野生型 p53 的 N 端融合了携带琥珀密码子的 Flag 标签序列（`Flag-(TAG)-p53`，表达后形成 N 端标签乳酸化、但 p53 本体完全未乳酸化的 `DYKDDDDK-Lac-p53`），使其同样依赖 LacKRS 与外源 LacK 进行通读翻译，从而在细胞与裸鼠体内保证了 `p53WT` 与 `p53Dual-Lac` 具有**完全等同的蛋白表达水平**，精准隔离出 K120/K139 乳酸化本身的致瘤效应。

### 题目 4：p53 乳酸化抑制抑癌功能的双重分子机制
为何 p53 K120 与 K139 位点乳酸化对肿瘤的促生长效应如此剧烈（Dual-Lac 使 DNA 亲和力下降近 1,000 倍）？请综合静电生物物理、液-液相分离（LLPS）与 PTM 串扰三个层面阐述其机制。

> [!success]- 参考答案与解析
> 1. **静电互作破坏与协同效应**：K120 与 K139 位于 p53 DBD 直接接触带负电 DNA 磷酸骨架的核心区域。乳酸化将带正电荷的赖氨酸 $\varepsilon$-氨基转化为电中性的乳酰酰胺，单点乳酸化分别使 DNA 结合 $K_d$ 从 $51\ \text{nM}$ 恶化至 $7\ \mu\text{M}$（K120-Lac）与 $860\ \text{nM}$（K139-Lac），双点乳酸化更协同恶化至 $35\ \mu\text{M}$（下降近 1,000 倍）。
> 2. **破坏 DNA 依赖性核内 LLPS 凝聚体**：作者证实 DBD 及其与 p53RE-DNA 的多价结合是 p53 形成高动态核内相分离转录凝聚体的必要条件；乳酸化切断了 p53-DNA 锚定，导致核内液滴瓦解、FRAP 流动性丧失，无法高效富集转录机器激活 *CDKN1A (p21)*、*PUMA* 等靶基因。
> 3. **与 Tip60 激活性乙酰化的位点互斥（PTM Crosstalk）**：K120 与 K139 亦是经典的促凋亡乙酰化激活位点（Tip60 催化）。乳酸化共价占据同一赖氨酸侧链后，直接阻断了乙酰化发生（Figure S11F–S11P），双重封锁了 p53 的抑癌激活开关。

### 题目 5：$\beta$-丙氨酸抗肿瘤策略的临床适用人群与潜在瓶颈
基于 Figure 7 的临床分层数据与机制发现，如果未来设计一项“$\beta$-丙氨酸联合多柔比星”的临床转化试验，应优先筛选哪类生物标志物特征的患者？同时在给药策略上需警惕哪些潜在风险？

> [!success]- 参考答案与解析
> 1. **精准入组生物标志物特征**：
>    - **首要条件：携带野生型 *TP53*（WT *TP53*）**——TCGA 生存分析明确显示 AARS1 高表达仅在 WT *TP53* 患者中显著预测不良预后（$\text{HR} = 2.56, p = 0.0019$），而在 *TP53* 突变患者中无显著差异（$p = 0.24$）；
>    - **伴随标志物**：高糖酵解/高瘤内乳酸负荷、AARS1 高表达及免疫组化检测到高水平 p53 Lactyl-K120/K139 阳性的实体瘤患者（如乳腺癌、脑胶质瘤、结直肠癌等）。
> 2. **潜在风险与优化方向**：
>    - **高剂量与翻译脱靶风险**：细胞水平需高达 $100\ \text{mM}\ \beta$-丙氨酸方能显著抑制全局乳酸化；鉴于 AARS1 对 L-丙氨酸氨酰化至关重要且其功能丧失与 CMT2N 周围神经病变相关，长期高剂量系统性给药需严密监测神经毒性与蛋白质合成稳态；
>    - **转化优化**：未来可通过药物化学改造开发更高选择性的变构抑制剂，特异性破坏 AARS1-乳酸结合或 AARS1-p53 蛋白互作界面，而非全面抑制其翻译活性。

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
