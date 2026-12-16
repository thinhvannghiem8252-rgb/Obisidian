---
title: "2026年度精读 Top #4｜Immunity：乳酸直接结合 STING cGAMP 结合域阻断先天免疫逃逸"
date: 2026-12-16
type: deep-read-note
annual_rank: 4
journal: "Immunity"
pub_date: "2026-06-30"
issue_date: "2026-07-14"
volume_issue_pages: "59(7):1811-1824.e7"
pmid: "42379164"
doi: "10.1016/j.immuni.2026.06.004"
openalex_id: "W7166668723"
cited_by_2026: 11
fwci: 14.65
first_author: "Dong Guo"
corresponding_authors:
  - "Dong Guo"
  - "Ying Yuan"
  - "Zhimin Lu"
source_digest: "[[2026年度_肿瘤代谢与微环境Top50推荐笔记]]"
zotero-key: VB9HD6FL
zotero_uri: "zotero://select/library/items/VB9HD6FL"
fulltext_status: "fulltext_user_pdf_processed"
pdf_pages: 22
figures_extracted: 7
tags:
  - "肿瘤代谢/每日追踪"
  - "肿瘤代谢/免疫代谢与微环境"
  - "肿瘤代谢/糖代谢与TCA循环"
  - "肿瘤代谢/致癌代谢物与表观修饰"
  - "肿瘤代谢/系统代谢与临床转化"
  - "肿瘤微环境/免疫生态位"
  - "实验证据/体内模型"
  - "实验证据/临床队列"
---

# 2026年度精读 Top #4｜Immunity：乳酸直接结合 STING cGAMP 结合域阻断先天免疫逃逸

导航索引：[[2026年度_肿瘤代谢与微环境Top50推荐笔记]] ｜ [[00_肿瘤代谢文献全景导航_MOC]] ｜ Zotero 条目与 PDF：[在 Zotero 中打开](zotero://select/library/items/VB9HD6FL)（`VB9HD6FL` / PDF `NTRC97Q7` / 笔记 `Q2ZWHQ6R`）

![[assets/Annual2026_Top04_GA.webp]]

> [!abstract] 一句话核心结论（全文精读版｜22 页完整 PDF + 6 张主图 + STAR★Methods）
> 浙江大学医学院吕志民（Zhimin Lu）、郭栋（Dong Guo）、袁瑛（Ying Yuan）团队在 *Immunity*（2026, 59(7):1811–1824.e7）揭示了一条直连癌基因信号、[[瓦伯格效应|Warburg Effect]] 与先天免疫沉默的完整因果轴：**EGFR 激活诱导 PKM2（经外显子 10 特异残基 `K433`，而非 PKM1）与 LDHA 形成复合物，并以磷酸烯醇式丙酮酸（PEP）为磷酸供体直接磷酸化 LDHA `Ser161`；pS161 使 LDHA 与辅酶 NADH 亲和力提升 8.1 倍（$K_D$: $6.05\ \mu\text{M} \to 0.75\ \mu\text{M}$），将胞内乳酸推升至 $2.0$–$2.75\ \text{mM}$；高浓度乳酸直接结合 STING 的 cGAMP 结合域（CBD 残基 `Y163/Y167/E260/T263`，$K_D \approx 32.7\ \mu\text{M}$），竞争性排斥天然配体 2',3'-cGAMP、阻断 STING 寡聚化与 TBK1-IRF3 级联激活**。在颅内原位 EGFRvIII-CT2A 胶质母细胞瘤（GBM）小鼠模型中，PKM2 特异抑制剂 **PKM2-IN-1**（$10\ \text{mg/kg}$ i.p.）可降低瘤内乳酸、重启 STING 与 $\text{CD8}^+$ T 细胞浸润，并与抗 PD-1 抗体产生显著叠加抑瘤与生存获益；60 例浙大一院人 GBM 临床队列进一步证实 `LDHA pS161` 与 `TBK1 pS172`、`IRF3 pS396`、`CD8` 浸润及总生存期均显著负相关（$P = 0.0009$）。

## 1. 文献元数据、研究脉络与学术影响力

下表综合 PubMed（[PMID: 42379164](https://pubmed.ncbi.nlm.nih.gov/42379164/)）、OpenAlex（[W7166668723](https://openalex.org/W7166668723)）及原版 PDF 首页与文末信息核实：

| 维度 | 核实信息 |
| :--- | :--- |
| **英文原题** | Lactate binds and inhibits the innate immune sensor STING to promote tumor immune evasion. |
| **期刊与时间线** | *Immunity* ｜ Vol. 59, Issue 7, pp. 1811–1824.e7 ｜ 投稿：2024-06-20 → 修回：2026-02-03 → 接收：2026-06-09 → 在线：2026-06-30 → 刊出：2026-07-14 |
| **标准标识** | PMID: `42379164` ｜ DOI: [`10.1016/j.immuni.2026.06.004`](https://doi.org/10.1016/j.immuni.2026.06.004) ｜ OpenAlex: `W7166668723` |
| **第一与通讯作者** | 共同第一作者（6 人）：Dong Guo（郭栋，兼通讯）、Ying Meng、Qingqing Yang、Shudi Luo、Xiaoming Jiang、Yanhua Zheng（MD Anderson Cancer Center）；共同通讯：Dong Guo、Ying Yuan（袁瑛）、Zhimin Lu（吕志民，Lead Contact） |
| **核心依托机构** | 浙江大学医学院附属第一医院（临床标本来源）/ 附属第二医院 / 转化医学研究院 / 浙江省肿瘤代谢前沿医学研究重点实验室 / 浙江大学癌症研究院；合作单位含 MD Anderson Cancer Center、广西大学、首都医科大学北京潞河医院、青岛大学附属医院、浙大儿院 |
| **基金资助** | 国家自然科学基金（82188102, 82522060, 82372816, 82573014, 82203553）、国家科技重大专项（026ZD0552900, 2024ZD0524900）、浙江省自然科学基金重点项目（LZ26H160002） |
| **2026 年度影响力** | 半年内被引 **11** 次 ｜ FWCI = **14.65** ｜ 学科归一化引文百分位 **99.15%**（全球 Top 1%） ｜ 参考文献 52 篇 |
| **2026 年代表性跟进引用** | 1. *Cell Metabolism* Preview（2026-09-01, `10.1016/j.cmet.2026.08.008`）专题评述；2. *Trends in Biochemical Sciences*（2026-10-01, `10.1016/j.tibs.2026.09.006`）纳入“代谢酶兼职蛋白激酶/磷酸酶”前沿范式；3. *Materials Today Bio*（2026-11-20, `10.1016/j.mtbio.2026.103853`）设计清乳酸纳米酶水凝胶重启 STING 抗肿瘤免疫 |

> [!tip] 科学背景与领域范式坐标（融合全文 Discussion 与 OpenAlex 文献脉络）
> 1. **回应 STING 激动剂临床折戟之谜**：肿瘤细胞因染色体不稳定和线粒体应激富含胞质双链 DNA（本文 Figure S1U 实证 GBM 细胞胞质 mtDNA 显著高于正常星形胶质细胞），但临床 STING 激动剂疗效有限——本研究揭示高乳酸微环境直接在配体结合口袋竞争拮抗 cGAMP/环二核苷酸，构成天然“代谢盾牌”。
> 2. **区别于既有的乳酸–cGAS 乳酸化与 MAVS 抑制机制**：此前研究报道乳酸结合 MAVS 抑制 RNA 感知（*Cell* 2019）、经 AARS1/2 乳酸化 cGAS K131/156（*Nature* 2024）或乳酸化 cGAS K21 促降解（*Cell Rep* 2025），以及 TAM 来源乳酸乳酸化 KU70 K317 增强 NHEJ 修复减少胞质 DNA。本文明确排除 cGAMP 合成变化、cGAS/STING 乳酸化及胞质 mtDNA 改变，确立**乳酸作为非共价直接配体锁死 STING CBD** 的独立上游机制。
> 3. **解释“为什么癌细胞丙酮酸优先转乳酸而非入线粒体”**：EGFR 激活促使肿瘤特异表达的 **PKM2（而非 PKM1）** 与 LDHA 物理结合并磷酸化激活 LDHA，在局部形成 **PKM2–LDHA 代谢枢纽（metabolic hub）**，就地截留 PKM2 催化生成的丙酮酸直接转化为乳酸；而正常组织表达的 PKM1 缺乏与 LDHA 结合能力，丙酮酸更易进入线粒体氧化。
> 4. **补全“STING ↔ 糖酵解”双向闭环与“EGFR → STING”双面悖论**：2023 年 *Nat Cell Biol*（`10.1038/s41556-023-01185-x`）报道 STING 靶向 HK2 抑制糖酵解，本文揭示糖酵解乳酸反向关闭 STING；UniProt（`P00533`/`Q86WV6`, PubMed:32926474）记录抗病毒时 EGFR 直接磷酸化 STING Y245 促 IFN，而在高糖酵解 GBM 中 EGFR 驱动的 PKM2–LDHA–乳酸轴占主导，反而沉默 STING。

## 2. 核心机制通路全景图（Mermaid）

以下机制图严格依据 22 页全文实证数值与突变位点绘制：

```mermaid
flowchart LR
  A["EGFR 激活 / EGFRvIII 突变 (约 60% 原发 GBM)"] --> B["诱导 PKM2 外显子10 K433 结合 LDHA (PKM1 不结合)"]
  B --> C["PKM2 以 PEP 为供体直接磷酸化 LDHA S161 (pS161)"]
  C --> D["LDHA-NADH 亲和力提升 8.1 倍 (KD: 6.05 uM -> 0.75 uM; H键 3 -> 7-10)"]
  D --> E["PKM2-LDHA 代谢枢纽: 胞内乳酸升至 2.0-2.75 mM"]
  E -->|"直接结合 STING CBD (Y163/Y167/E260/T263; KD=32.7 uM)"| F["每个 STING 单体结合1分子乳酸: 竞争排斥 cGAMP (KD=7.2 nM)"]
  F --> G["阻断 STING 寡聚化及 TBK1 pS172 / STING pS366 / IRF3 pS396"]
  G --> H["抑制 IRF3 入核与 IFNB1 / CXCL10 表达 (肿瘤细胞 + CD8+ T 细胞)"]
  H --> I["CD8+ / CD69+CD8+ T 细胞浸润下降: 免疫逃逸与 GBM 预后不良"]
  J["PKM2-IN-1 (10 mg/kg i.p.) / shPKM2"] -.->|"阻断 LDHA pS161 与降乳酸"| C
  J -.->|"重启 STING 并协同抗 PD-1 抗体"| I
```

## 3. 逐图深度精读（Figure 1 – Figure 6 全文数据拆解）

### Figure 1｜高糖与 LDHA 生成的乳酸抑制 GBM 及免疫细胞 STING 激活

- **实验设计与核心数据**：
  - **高糖剂量依赖抑制（Fig 1A–B, S1B–D）**：在人 GBM 细胞（U251、LN229）、小鼠 GBM 细胞（CT2A）和人肝癌细胞（Huh7）中，以 $1, 2, 5, 10\ \text{mM}$ 葡萄糖梯度处理后，用鲱鱼精 DNA（HT-DNA, $1\ \mu\text{g/mL}$）转染或洋地黄皂苷透化导入 2',3'-cGAMP（$100\ \text{nM}$）刺激 4 h，高糖呈剂量依赖性显著压低 **TBK1 pS172、STING pS366（小鼠 S365）及 IRF3 pS396**。
  - **乳酸直接抑制与细胞普适性（Fig 1C–D, S1G–K）**：外源 L-乳酸预处理（$20\ \text{mM}$, 1 h）在 GBM 细胞、人单核白血病 THP-1 细胞以及 **原代 $\text{CD8}^+$ T 细胞（Fig S1J）** 中均显著抑制 HT-DNA/cGAMP 诱导的 STING 通路激活；细菌来源的 **D-乳酸** 亦具抑制效应（Fig S1I）；而 **MCT1 抑制剂 MCT1-IN-2**（MCE `HY-18974`）可显著缓解胞外乳酸对 STING 的抑制（Fig S1K），证明肿瘤分泌的微环境乳酸经 MCT1 转运入胞即可压制邻近免疫细胞 STING。
  - **IRF3 核转位与 I 型干扰素下游读出（Fig 1E–F, S1L–N）**：$10\ \text{mM}$ 葡萄糖或 $20\ \text{mM}$ 乳酸将 cGAMP 诱导的核内 IRF3 阳性细胞比例由 **约 55%–60% 压降至约 15%–16%**（$P < 0.0001$）；*IFNB1* mRNA 与 ELISA 测得的 IFN-β 蛋白分泌均大幅跳水（由 **约 $135\ \text{pg/mL}$ 降至 $26$–$32\ \text{pg/mL}$**，$P < 0.0001$），*CXCL10* 同步下调。
  - **LDHA 遗传/药理阻断反向验证（Fig 1G, S1O–W）**：`shLDHA` 或选择性 LDHA 抑制剂 **GSK2837808A**（MCE `HY-100681`）均大幅提升基础及 cGAMP/HT-DNA 诱导的 TBK1–STING–IRF3 磷酸化与 *IFNB1* 表达；同时，乳酸提高氧耗率（OCR, Fig S1V）但**不改变胞质 mtDNA 水平（Fig S1W）**，排除 DNA 来源减少假说。

> [!example]- 点击展开 Figure 1 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig1.webp]]

### Figure 2｜乳酸作为 STING 天然内源配体直接结合 CBD 竞争性阻断 cGAMP

- **排除间接修饰与 cGAMP 降解（Fig S2A–B）**：乳酸处理不改变细胞内 cGAMP 浓度，也不引起 cGAS 或 STING 的赖氨酸乳酸化（Kla），将作用位点精准锁定在 STING 蛋白本身。
- **阻断 STING 自组装与寡聚化（Fig 2A–B, S2C）**：$10$–$20\ \text{mM}$ 乳酸在 Co-IP 中剂量依赖性破坏 FLAG-GFP-STING 与内源 STING 的结合；Native-PAGE 与 SDD-AGE（半变性琼脂糖凝胶电泳）均证实 $10\ \text{mM}$ 乳酸抑制 cGAMP 诱导的 STING 二聚体向高聚体（polymer）的活化聚集。
- **四重正交生物物理实证直接结合与竞争（Fig 2C–G, S2D–H）**：
  1. **生物素-乳酸 Pull-down（Fig 2C, S2D）**：固定化 Biotin-L-lactate 从 U251/LN229 裂解液及纯化 STING CBD 中特异性拉下 STING，并被 $20\ \text{mM}$ 游离乳酸完全竞争消除。
  2. **热位移实验 Thermal Shift Assay（Fig 2D）**：在 $40.0$–$60.0\ ^\circ\text{C}$ 梯度下，**$1\ \text{mM}$ 乳酸** 与 **$10\ \mu\text{M}$ cGAMP** 呈现高度相似的 STING 热稳定保护曲线，而 **$1\ \text{mM}$ 丙酮酸（Pyruvate）完全无保护作用**。
  3. **Biacore 8K SPR 定量亲和力（Fig 2E, S2E, S2H）**：纯化 His-STING-CBD 与 L-乳酸的解离常数 **$K_D = 32.7\ \mu\text{M}$**（测定梯度 $70$–$600\ \mu\text{M}$），虽低于天然激动剂 2',3'-cGAMP（$K_D \approx 7.2\ \text{nM}$），但高糖刺激下 GBM 胞内实测乳酸浓度高达 **$2.0$–$2.75\ \text{mM}$**（超出 $K_D$ 约 60–84 倍），完全满足生理竞争占据条件。
  4. **体外与胞内竞争排斥 cGAMP（Fig 2F–G, S2F–G）**：乳酸（而非丙酮酸）剂量依赖性将 His-STING-CBD 与 Biotin-cGAMP 的结合由 `1.0` 压降至 `0.7 → 0.5 → 0.4 fold`；流式细胞术显示 $10\ \text{mM}$ 乳酸显著降低透化 U251 细胞内 **Cy5-cGAMP（$10\ \mu\text{M}$）** 滞留信号，表明其促使结合态 cGAMP 解离释放。
- **分子对接、精准位点突变与跨膜口袋对照（Fig 2H–J, S2I–M）**：
  - 基于 AlphaFold 人 STING 结构（`Q86WV6`）与 Schrödinger OPLS3 分子对接，乳酸嵌入 STING CBD 口袋，与 **`Y167`（3.4 Å）、`E260`（3.1 Å）、`Y163`（3.0 Å）、`T263`（3.0 Å）** 形成氢键网络；结构上，**1 分子 cGAMP 横跨桥连 STING 二聚体的两个亚基，而乳酸则是每个 STING 单体各自结合 1 分子**，从而阻断 cGAMP 的跨二聚体桥接闭合。
  - 双点突变 **`STING T263/E260A`** 使 Biotin-lactate 结合彻底归零（`1.0 → 0 fold`，Fig 2I），同时使 Biotin-cGAMP 结合下降 90%（`1.0 → 0.1 fold`，Fig 2J）；`T263/Y167A` 亦大幅削弱乳酸结合（Fig S2I）。
  - **关键阴性/机制特异性对照（Fig S2K–M）**：乳酸**完全不能抑制**结合 STING 跨膜区隐匿口袋的小分子激动剂 **Compound 53（C53, MCE `HY-147010`）** 所诱发的 STING 激活，仅部分抑制 cGAMP+C53 联用；对不依赖 cGAMP 的持续活化型 SAVI 突变体 **`STING V147L` 与 `N154S`** 亦无抑制作用。这构成了“乳酸专一靶向 CBD 竞争 cGAMP”的最强反证。

> [!example]- 点击展开 Figure 2 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig2.webp]]

### Figure 3｜EGFR 激活诱导 PKM2（K433）结合并磷酸化 LDHA Ser161

- **EGFR 激活依赖 LDHA 抑制 STING（Fig 3A, S3A–D）**：约 60% 原发 GBM 存在 EGFR 过表达或突变；EGF（$100\ \text{ng/mL}$）显著提高 LDHA 酶活与乳酸产量并压制 HT-DNA 诱导的 STING 激活，而 `shLDHA` 在 U251 与 LN229 中几乎完全逆转 EGF 的抑制作用。
- **EGF 特异诱导 PKM2（非 PKM1）与 LDHA 互作（Fig 3B–D, S3E–I）**：
  - IP-MS 筛选与内源 Co-IP 证实，EGF 刺激在 U251 与 CT2A 细胞中以时间依赖方式诱导内源 PKM2–LDHA 结合，于 **4 h 达峰值（U251 `3.7-fold`，CT2A `3.9-fold`）**，该互作可被 EGFR 抑制剂 **AG1478** 阻断，且剪接异构体 **PKM1 完全不与 LDHA 结合**。
  - **双分子荧光互补（BiFC, Fig 3C）**：在活细胞 LN229 中，EGF 刺激 2 h 仅触发 FLAG-PKM2-GFP(1–172) 与 HA-LDHA-GFP(155–238) 产生强烈胞质 GFP 荧光互补（相对荧光强度升高至 ~17，$P < 0.0001$），而 PKM1 组无信号（`ns`）。
  - **PKM2 外显子 10 表面残基扫描（Fig 3D）**：针对 PKM2 独有外显子 10 编码的 8 个表面残基（`R400A, L401A, P403A, I404A, D407A, P408A, T409A, K433E`）逐一突变，发现**仅 `PKM2 K433E` 丧失与 LDHA 的结合能力**。
- **PKM2 以 PEP 为供体直接磷酸化 LDHA S161（Fig 3E–H, S3J–M）**：
  - 体外激酶实验（重组 GST-PKM2 + His-LDHA，加入生理磷酸供体 **$0.5\ \text{mM}$ PEP** 与 $0.05\ \text{mM}$ FBP，$30\ ^\circ\text{C}$ 反应 1 h）结合 LC-MS/MS 鉴定出跨物种高度保守的 **`LDHA S161`** 磷酸化位点。
  - 使用自制并经阻断肽验证的抗 `LDHA pS161` 抗体（抗原肽 `SGFPKNRVIG(pS)GCNLDSARF`），证实 **GST-PKM1** 与激酶失活突变体 **`GST-PKM2 K367M`** 均不能磷酸化 LDHA S161，底物突变 **`His-LDHA S161A`** 彻底消除条带（Fig 3E–F）。
  - 在 U251 细胞内，EGF（6 h）将 WT LDHA pS161 提升 **4.5–4.6 倍**，而 `S161A` 归零（`0 fold`）、`shPKM2` 将 EGF 诱导的 pS161 从 `4.6 fold` 压回 `0.8 fold`（基础从 `1.0` 降至 `0.1`，Fig 3G–H）。

> [!example]- 点击展开 Figure 3 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig3.webp]]

### Figure 4｜LDHA S161 磷酸化大幅增强 NADH 亲和力、驱动乳酸生成并关闭 STING

- **酶活与胞内乳酸定量提升（Fig 4A–C）**：
  - 体外经 WT PKM2 磷酸化后，WT LDHA 催化活性提升约 **1.6 倍**（$P < 0.05$），而 `LDHA S161A`、或换用 `PKM2 K367M` / `K433E` 均无激活效应；拟磷酸化突变体 **`LDHA S161D`** 在无 PKM2 时即具 **~2.0 倍**组成型高酶活（$P < 0.001$）。
  - 在 U251 细胞中，EGF 使 WT LDHA 胞内乳酸由 **~1.1 mM 跃升至 ~2.8 mM**（$P < 0.05$）；`S161A` 组停留在 **~0.7–0.8 mM** 且对 EGF 无响应；`S161D` 组无论有无 EGF 均维持 **~2.9–3.0 mM** 高乳酸（$P < 0.0001$）。
- **结构与动力学机制：增强辅酶 NADH 结合（Fig 4D–I, S4A）**：
  - **Cibacron Blue 3GA（NADH 拟态染料）Pull-down（Fig 4D–E）**：WT PKM2 磷酸化（体外 `5.44-fold`）或 EGF 刺激（细胞内 `5.39-fold`）均使 WT LDHA 结合 NADH 拟态珠的能力激增 5 倍以上，而 `S161A`、`K367M`、`K433E` 保持基线（`0.95–1.06 fold`）；`S161D` 组成型高达 `5.52–5.63 fold`。
  - **SPR 测定 NADH 亲和力（Fig 4F）**：重组 **`LDHA-WT` 结合 NADH 的 $K_D = 6.05\ \mu\text{M}$**，而 **`LDHA-S161D` 降至 $K_D = 0.75\ \mu\text{M}$**——**亲和力直接提升 8.1 倍！**
  - **结构定位与 80 ns Amber16 分子动力学模拟（Fig 4G–I）**：S161 紧邻 NADH 结合口袋；S161 磷酸化后，NADH 构象 RMSD 从剧烈漂移（最高 ~10 Å）转为高度稳定（~1–2 Å），LDHA–NADH 氢键数由 **约 3 条增至 7–10 条**，MM-GB/PBSA 结合自由能 $\Delta G_{\text{binding}}$ 由 **$-55.35 \pm 3.26\ \text{kcal/mol}$ 显著优化至 $-110.85 \pm 6.18\ \text{kcal/mol}$**（结合能翻倍！）。
- **下游 STING 调控与 PKM2-IN-1 药理验证（Fig 4J–K, S4B–M）**：
  - 内源 LDHA 敲低后回补 `FLAG-rLDHA`：`rLDHA S161A` 彻底阻断 EGF 对 cGAMP 诱导 TBK1/STING/IRF3 磷酸化的压制，将 IFN-β 分泌推高至 **~245 pg/mL**（加 EGF 仍达 ~210 pg/mL）；`rLDHA S161D` 则完美模拟 EGF 效应，压低 IFN-β 至 ~55–75 pg/mL。且 `rLDHA S161A` 的 STING 激活依赖 cGAS（`shcGAS` 消除，Fig S4G）。
  - 回补 `PKM2 K433E` 或使用 **PKM2 特异抑制剂 `PKM2-IN-1`（MCE `HY-103617`）** 均可阻断 EGF 诱导的 LDHA pS161 与乳酸上升，并全面恢复 STING 激活（Fig S4H–M）。

> [!example]- 点击展开 Figure 4 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig4.webp]]

### Figure 5｜LDHA pS161–乳酸轴驱动颅内 GBM 免疫逃逸，PKM2-IN-1 协同抗 PD-1 治疗

- **免疫缺陷 vs 免疫健全对照确立免疫逃逸主贡献（Fig 5A–C, S5A–D）**：
  - 皮下接种 $5 \times 10^6$ CT2A 细胞（$n = 5$/组）：`shLDHA` 在 **BALB/c 裸鼠**中仅中度抑瘤（第 14 天体积约 $0.55 \to 0.34\ \text{cm}^3$，体现乳酸/糖酵解作为碳源的代谢贡献），但在 **免疫健全 C57BL/6 小鼠**中抑瘤幅度暴增（第 21 天约 $0.76 \to 0.19\ \text{cm}^3$，$P < 0.0001$）。
  - 流式免疫谱分析（第 21 天）：`shLDHA` 使瘤内 **$\text{CD3}^+$ T（~25% → ~41%）、$\text{CD4}^+$ T（~5% → ~9.5%）、$\text{CD8}^+$ T（~20% → ~33%）及活化 $\text{CD69}^+\text{CD8}^+$ T（~20% → ~36%）** 全面跃升，同时减少总巨噬细胞与 M2 型巨噬细胞，NK 与 DC 比例无明显变化；**腹腔注射抗 CD8α 清除抗体（clone 2.43, $200\ \mu\text{g}$）** 几乎逆转 `shLDHA` 的体内抑瘤效果（Fig S5C–D）。
  - **STING 上位性验证（Fig S5E–P）**：敲低 STING 显著加速 `shLDHA` 或 `LDHA S161A` 组肿瘤生长，却对高乳酸的 `LDHA S161D` 或 `EGFRvIII` 组影响微弱（因 STING 已被乳酸封锁）；且上述操作均不改变 cGAS/STING 总蛋白、胞质 mtDNA 或染色体不稳定性（anaphase bridge 指数）。回补 `PKM2 K367M` / `K433E` 同样降 pS161、降乳酸、激活 STING 并显著抑瘤。
- **颅内原位 EGFRvIII-CT2A 模型验证 S161 磷酸化因果性（Fig 5D–H, S5Q–U）**：
  - 颅内原位接种 $2 \times 10^5$ CT2A 细胞（第 14 天脑切片体积 $n = 6$，生存曲线 $n = 9$，流式 $n = 5$）：过表达持续活化型 **EGFRvIII** 使脑瘤体积由 **~28 mm³ 翻倍至 ~55 mm³**、中位生存期缩短（~22 天 → ~16 天）、肿瘤乳酸与 Ki-67 升高、TUNEL 凋亡减少、IHC 显示 TBK1 pS172 / STING pS365 / IRF3 pS396 全面受抑、$\text{CD8}^+$ T（~13% → ~6%）与 $\text{CD69}^+\text{CD8}^+$ T（~13% → ~5%）腰斩。
  - 在 EGFRvIII 背景下敲低 LDHA 或回补 **`rLDHA S161A`** 均大幅逆转脑瘤生长（体积压至 **~8–21 mm³**）、显著延长生存期（~31–40 天）、强力重启 IHC STING 通路磷酸化与 $\text{CD8}^+$（~20%–28%）/ $\text{CD69}^+\text{CD8}^+$（~22%–35%）浸润；而 **`rLDHA S161D`** 则导致最大肿瘤负荷（~68 mm³）、最短生存与最深免疫排斥。
- **PKM2-IN-1 联合抗 PD-1 的颅内原位治疗协同（Fig 5I–K, S6A–I）**：
  - 在同源 C57BL/6 颅内 EGFRvIII-CT2A 模型中，腹腔给予 **PKM2-IN-1（$10\ \text{mg/kg}$，第 3, 5, 7, 9, 11, 13 天）** 联合 **抗 PD-1 抗体（Bio X Cell `BE0146`，每只 $200\ \mu\text{g}$，第 3, 6, 9, 12 天）**：
    - 第 14 天颅内肿瘤体积：对照组 **~26 mm³** → PKM2-IN-1 单药 **~13 mm³** / 抗 PD-1 单药 **~11 mm³** → **联合组仅 ~4.5 mm³**（较各单药均 $P < 0.0001$）。
    - 小鼠总生存期：对照组全部死于第 36 天前 → PKM2-IN-1 单药延长至第 46 天 / 抗 PD-1 单药至第 50 天 → **联合组显著延至第 56 天**（联合 vs 抗 PD-1 单药 $P < 0.001$，vs 对照 $P < 0.0001$），伴随瘤内乳酸下降、p-TBK1/p-STING/p-IRF3 增强及 $\text{CD8}^+$ T 浸润活化倍增。
    - `shPKM2` 完美复现 `PKM2-IN-1` 联用抗 PD-1 的疗效；而**敲低 STING（`shSTING`）显著削弱 PKM2-IN-1 + 抗 PD-1 联合疗效（Fig S6H–I）**，证明疗效严格依赖 STING 信号恢复。

> [!example]- 点击展开 Figure 5 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig5.webp]]

### Figure 6｜60 例人 GBM 临床队列验证 EGFR–LDHA pS161 与 STING 沉默及不良生存

- **队列来源与评分体系**：60 例人胶质母细胞瘤（GBM）手术标本均来自**浙江大学医学院附属第一医院**（经伦理审查批准）；IHC 综合评分（0–8 分）= 阳性细胞比例分（0–5 分：0%, 0.1–1%, 1.1–10%, 11–30%, 31–70%, 71–100%）+ 染色强度分（0–3 分）。
- **核心相关性统计（Pearson 检验，$n = 60$，Fig 6A–C, S7A–D）**：
  - `LDHA pS161`（与 `EGFR pY1173` 同向升高）与以下免疫激活指标均呈显著**负相关**：
    - vs **`TBK1 pS172`**：**$r = -0.4803$，$P = 0.0001$**
    - vs **`IRF3 pS396`**：**$r = -0.5078$，$P < 0.0001$**
    - vs **`CD8` 浸润**：**$r = -0.4138$，$P = 0.0010$**
    - vs **`F4/80` 巨噬细胞**：**$r = -0.3044$，$P = 0.0181$**
  - 同时，`LDHA pS161` 与总 cGAS 蛋白水平（Fig S7C）及染色体不稳定性/后期桥指数（Fig S7D）均无显著关联，再次排除 DNA 损伤差异混杂。
- **生存预后价值（Kaplan-Meier 双尾 log-rank 检验，$n = 60$，Fig 6D）**：
  - 按中位/高低分组：`High LDHA pS161`（$n = 30$）vs `Low LDHA pS161`（$n = 30$），高 pS161 组患者总生存期显著更差（**$P = 0.0009$**；高表达组在 ~58 个月生存率归零，低表达组延续至 ~78 个月）。

> [!example]- 点击展开 Figure 6 高清原图（250 DPI）
> ![[assets/Annual2026_Top04_Fig6.webp]]

## 4. 此前 8 项重点精读核查清单｜全文逐项回答汇总

导入 22 页完整 PDF 并逐页拆解后，此前在闭源阶段提出的 8 项核心核查问题已全部获得原文确切答案：

| 核查项 | 此前预设关键问题 | 全文实证答案（精准出自 22 页 PDF） |
| :--- | :--- | :--- |
| **1. 直接结合亲和力与残基** | 生物物理验证手段、$K_D$ 数值及精确结合残基？是否构建分离功能突变体？ | **已实证**：4 重正交（Biotin-lactate pulldown + Thermal shift + Biacore 8K SPR + Cy5-cGAMP 流式）；**$K_D = 32.7\ \mu\text{M}$**（vs cGAMP $7.2\ \text{nM}$；GBM 胞内乳酸 **$2.0$–$2.75\ \text{mM}$**）；结合残基 **`Y163, Y167, E260, T263`**（`T263/E260A` 同时废除乳酸与 cGAMP 结合，故未构建保留 cGAMP 但仅失乳酸结合的分离突变体，改以 **C53 跨膜激动剂**与 **V147L/N154S 突变体**完成特异性反证） |
| **2. 酸化、手性与乳酸化排除** | 是否排除纯 pH、乳酸化并测试 D-乳酸/丙酮酸？ | **已实证**：Key Resources Table 同时列明 L-(+)-乳酸与中性 **Sodium L-lactate**；**丙酮酸（1 mM）完全不结合 STING 且不竞争 cGAMP**；**D-乳酸亦抑制 STING（Fig S1I）**；明确检测确认乳酸**不诱发 cGAS 或 STING 乳酸化（Fig S2B）**、不改变 cGAMP 水平（Fig S2A） |
| **3. STING 下游分支与寡聚化** | 是否阻断寡聚化？是否检测 NF-κB 或自噬？ | **部分覆盖**：Co-IP、Native-PAGE 与 SDD-AGE 明确证实乳酸**阻断 STING 寡聚化/多聚体形成**及 TBK1 pS172 / STING pS366 / IRF3 pS396 / IRF3 入核 / *IFNB1* & *CXCL10*；正文未系统评估 STING 的 NF-κB 分支或高尔基体质子通道/自噬功能 |
| **4. PKM2 磷酸供体与酶动力学** | 磷酸供体是 PEP 还是 ATP？LDHA S161 激活机理是什么？ | **已实证**：体外激酶实验使用 **$0.5\ \text{mM}$ PEP**（配 $0.05\ \text{mM}$ FBP）作为生理磷酸供体；S161 磷酸化不是改变四聚体，而是使 **NADH 亲和力提升 8.1 倍**（SPR $K_D$: $6.05 \to 0.75\ \mu\text{M}$；Cibacron Blue 3GA 结合增 5.4 倍；MD 氢键 $3 \to 7$–$10$ 条，$\Delta G_{\text{binding}}$ 翻倍至 $-110.85\ \text{kcal/mol}$）；上游 EGFR 触发 PKM2–LDHA 结合的具体中间激酶尚未解析（作者在 Limitations 坦承） |
| **5. 药理 PKM2 抑制剂身份与剂量** | 具体化合物名称、剂量与是否伤害 T 细胞？ | **已实证**：所用化合物为 **`PKM2-IN-1`（MCE `HY-103617`）**，体内剂量为 **$10\ \text{mg/kg}$ i.p.**（第 3, 5, 7, 9, 11, 13 天共 6 针）；体内流式显示其不仅未杀伤 T 细胞，反而显著提升瘤内 $\text{CD8}^+$ 与 $\text{CD69}^+\text{CD8}^+$ T 细胞浸润与活化（Fig S6D），但未单独测试离体 T 细胞糖酵解毒理 |
| **6. 肿瘤细胞 vs 免疫细胞 STING** | 主要抑制肿瘤自身 STING 还是宿主免疫细胞 STING？ | **双室均受抑，体内主验证肿瘤细胞 STING**：体外明确证明乳酸既抑制 GBM 细胞也抑制 **原代 $\text{CD8}^+$ T 细胞**（Fig S1J）和 THP-1 的 STING（且受 MCT1-IN-2 调控）；体内上位性敲低实验（Fig S5E–J, S6H–I）是在 **CT2A 肿瘤细胞中敲低 STING（`shSTING`）** 完成的，证明**肿瘤细胞内源 STING** 是关键执行节点，但尚未使用 `Sting1-/-` 宿主小鼠拆分 DC/T 细胞内 STING 的相对贡献 |
| **7. 体内模型与定量规模** | 小鼠品系、模型类型、样本量 $n$ 与免疫表型？ | **已实证**：6 周龄雄性 **C57BL/6J** 与 **BALB/c-nude** 小鼠（GemPharmatech）；**CT2A 皮下（$5 \times 10^6$, $n=5$）+ 颅内原位 EGFRvIII-CT2A（$2 \times 10^5$, 体积 $n=6$, 生存 $n=9$, 流式 $n=5$）**；体外验证涵盖 U251、LN229、CT2A、Huh7、THP-1 与 $\text{CD8}^+$ T 细胞，但体内仅展示 CT2A GBM 模型 |
| **8. 人 GBM 队列规模与抗体信息** | 标本例数、来源、统计量与抗体透明性？ | **已实证**：**浙大一院 60 例人 GBM**（High $n=30$ vs Low $n=30$），Pearson 负相关 $r = -0.3044$ 至 $-0.5078$（$P \le 0.0181$），生存 log-rank $P = 0.0009$；自制抗 LDHA pS161 兔多抗由 **Signalway Biotechnology** 制备（通讯作者吕志民在 Declaration of Interests 规范披露持有该公司股份）；正文未列出 IDH 突变/MGMT 甲基化多因素 Cox 校正表 |

## 5. Science 插件多学科交叉核查（蛋白、配体、成药性与临床格局）

结合全文精确实验结果，以下汇总官方 Science 插件（UniProt SPARQL、RCSB PDB、PubChem、Open Targets、ClinicalTrials.gov）的交叉核验结果，提供超越原文维度的结构生物学与临床转化视角。

### 5.1 核心靶标蛋白结构与功能图谱（UniProt SPARQL + OpenTargets + RCSB PDB）

| 基因名 | UniProt Accession（Reviewed） | Ensembl ID | 经典长度（aa） | RCSB PDB 实验结构数 | 核心亚细胞定位（UniProt） | 代表性 Reactome 通路 | 与本文全文实证的精准结构对应 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **STING1** | `Q86WV6` (`STING_HUMAN`) | `ENSG00000184584` | 379 | **129** | 内质网膜、ERGIC 膜、高尔基体/TGN 膜、核周胞质、自噬体/内体/溶酶体膜 | 共 8 条：`R-HSA-3134975`、`R-HSA-1834941`、`R-HSA-3270619` | **高度吻合！** UniProt 注释 CBD 为 `aa 153–340`，cGAMP 结合关键残基 `162, 167, 238–241, 263`；本文实证乳酸结合 **`Y163, Y167, E260, T263`**（精准命中 `Y167` 与 `T263`！）；TBK1 位点 `S366` 为本文核心读出；EGFR 抗病毒位点 `Y245` 亦在 CBD 内 |
| **LDHA** | `P00338` (`LDHA_HUMAN`) | `ENSG00000134333` | 332 | **46** | 细胞质（Cytoplasm） | 共 2 条：`R-HSA-70268`、`R-HSA-9861718` | 催化中心 `His193`，辅酶/底物结合位点含 `30, 31, 52, 99, 106, 136, 138, 169, 248`；**UniProt 尚未收录 `Ser161` 磷酸化**，确证其新颖性；本文 MD 模拟证实 pS161 紧邻 NADH 口袋并使 NADH 亲和力增强 8.1 倍 |
| **PKM** | `P14618` (`KPYM_HUMAN`) | `ENSG00000067225` | 531 | **61** | 细胞质、细胞核 | 共 5 条：`R-HSA-70171`、`R-HSA-70268`、`R-HSA-9861718`、`R-HSA-9764725` | 本文利用 PKM2 外显子 10 特异残基 **`K433`**（区别于 PKM1）与蛋白激酶活性中心 **`K367`**（PEP 供体）阐明其胞质底物 LDHA S161 |
| **EGFR** | `P00533` (`EGFR_HUMAN`) | `ENSG00000146648` | 1210 | **401** | 质膜、内质网、高尔基体、内体、细胞核、分泌型 | 共 37 条：`R-HSA-177929`、`R-HSA-5637810`（EGFRvIII） | 本文直接在颅内 CT2A 模型中引入 GBM 高频突变体 **EGFRvIII**，并在临床队列中以 **`EGFR pY1173`** 作为激活标志物 |

### 5.2 竞争性配体理化性质与实测亲和力对照（PubChem + 本文 SPR）

| 化合物名称 | PubChem CID | 分子式 | 分子量（MW, g/mol） | XLogP3 | 拓扑极性表面积（TPSA, Å²） | HBD / HBA | 本文 Biacore 8K SPR 实测 $K_D$（STING CBD） | GBM 胞内浓度与竞争机制解释 |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **L-lactic acid（L-乳酸）** | `107689` | `C3H6O3` | **90.08** | **-0.7** | **57.5** | 2 / 3 | **$32.7\ \mu\text{M}$**（Fig 2E） | 胞内实测 **$2.0$–$2.75\ \text{mM}$**（高于 $K_D$ 60–84 倍），单分子独立结合每个 STING 单体的 `Y163/Y167/E260/T263` |
| **2'3'-cGAMP** | `135564529` | `C20H24N10O13P2` | **674.4** | **-5.9** | **325.0** | 7 / 19 | **$7.2\ \text{nM}$**（Fig S2E） | 虽亲和力高 ~4,500 倍，但在高糖酵解肿瘤中胞内绝对浓度远低于毫摩尔级乳酸，且需桥连二聚体双亚基，易被高浓度单亚基占位型乳酸竞争排斥 |

### 5.3 靶标可成药性与遗传约束评估（Open Targets Platform）

| 靶标（Ensembl ID） | 小分子可成药性（SM Tractability） | 临床候选药与获批状态（Open Targets） | 代表性化学探针 | gnomAD LoF `oe` / score | 结合全文的药物开发启示 |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **STING1**（`ENSG00000184584`） | `Structure with Ligand` ✓；`High-Quality Ligand` ✓；SM 临床 ✗；**OC（环二核苷酸）Advanced Clinical ✓** | **1** 款收录：**ADU-S100**（Phase 2，瘤内注射） | `SN-011`（高质量抑制剂） | `0.601` / `0.0003` | **结合本文 Fig S2K 衍生出绝佳药物设计策略**：传统 CBD 结合型环二核苷酸激动剂易被高乳酸竞争失活，而**靶向跨膜隐匿口袋的非竞争型 STING 激动剂（如 Compound 53, C53）天然免疫于乳酸抑制**，非常适合高糖酵解冷肿瘤！ |
| **LDHA**（`ENSG00000134333`） | 4 项临床前 SM 指标全 ✓；**SM 临床/获批 ✗** | **1** 款获批：**NEDOSIRAN SODIUM**（肝靶向 siRNA，非肿瘤） | `MS6105`（降解剂） | **`0.275` / `0.994`**（强约束） | 正如作者在 Limitations 指出，LDHA 是正常细胞必需酶，直接全身阻断毒性窗极窄；阻断上游 **EGFR–PKM2–LDHA pS161 蛋白互作**更安全 |
| **PKM**（`ENSG00000067225`） | 4 项临床前 SM 指标全 ✓；**SM 临床/获批 ✗** | **0** 款进入临床的药物候选物 | 7 款：`DASA-58`、`TEPP-46`、`ML082` 等 | **`0.362` / `0.890`**（强约束） | 本文所用 **`PKM2-IN-1`（MCE `HY-103617`）** 尚处临床前工具药阶段，Open Targets 临床管线为空白；转化需重点攻克 **PKM2 vs PKM1 选择性、血脑屏障穿透性及长程代谢安全窗** |

### 5.4 胶质母细胞瘤（GBM）临床试验格局核查（ClinicalTrials.gov API v2）

| 检索组合（Condition + Intervention） | 全部注册试验数 | 正在招募（RECRUITING） | 代表性在研/历史试验（NCT ID / 阶段 / 申办方） | 临床转化启示 |
| :--- | :---: | :---: | :--- | :--- |
| `glioblastoma` + `STING` | **0** | **0** | 无（`glioma + STING` 仅 `NCT03048084` 为“Seizure Treatment IN Glioma”假阳性缩写） | GBM 领域 STING 靶向临床试验完全空白；联用降乳酸或改用 C53 类跨膜激动剂有望破局 |
| `cancer` + `STING agonist`（对照） | — | **3** | `NCT06021626`（CRD3874-SI 实体瘤 Phase 1, n=81, MSKCC）；`NCT07661095`（白血病 Phase 1）；`NCT06601296`（放疗+ICI 肾癌 Phase 2） | 新一代 STING 激动剂临床试验可考虑按肿瘤糖酵解/乳酸水平或 `LDHA pS161` 分层入组 |
| `glioblastoma` + `PKM2` | **1** | **0** | `NCT03539731`（Phase 1, n=27, `TERMINATED`）：`[18F]DASA-23` PET 评估颅内瘤/复发 GBM PKM2 表达 | 0 项治疗性 PKM2 试验，但 `DASA` 骨架 PET 显像试验印证 PKM2 靶向小分子具备入脑工程可行性 |
| `glioblastoma` + `LDHA` | **0** | **0** | 无 | LDHA 直接临床干预在 GBM 为零 |
| `glioblastoma` + `PD-1` | **50** | **5** | `NCT04977375`、`NCT05083754`、`NCT05941507`、`NCT06773481`、**`NCT06936046`**（Phase 2, n=200，新诊断 GBM 强化辅助治疗，**浙江大学医学院附属第二医院申办**） | 本文共同通讯单位浙大二院正开展 200 例新诊断 GBM II 期临床（`NCT06936046`），可直接前瞻/回顾验证 **`LDHA pS161`** 对 GBM 免疫联合疗效的预测价值 |

## 6. 局限性剖析与审稿人级批判性思考

综合全文 `Limitations of the study`（p. 1822）与逐页方法学核查，以下 5 点值得后续研究重点关注：

1. **缺乏 STING–乳酸高分辨共晶或冷冻电镜结构（作者明确自陈）**：目前结合模式基于 AlphaFold 预测结构（`Q86WV6`）的分子对接与 `T263/E260A`、`T263/Y167A` 突变验证；由于这些残基同时参与 cGAMP 结合，亟待解析 **STING–乳酸共晶结构**，以明确乳酸究竟是将 STING CBD 锁定在“开放失活态”还是阻碍了盖板闭合构象。
2. **EGFR 诱导 PKM2–LDHA 结合的上游精确信号桥梁未明（作者明确自陈）**：EGF 刺激在 4 h 诱导 PKM2 `K433` 与 LDHA 结合，但该过程是否依赖 ERK1/2 磷酸化 PKM2 `S37`、c-Src 磷酸化或其他翻译后修饰，以及如何靶向阻断 PKM2–LDHA 蛋白–蛋白互作（PPI）以避免全身抑制 LDHA 毒性，是极佳的后续课题。
3. **宿主免疫细胞 STING vs 肿瘤细胞 STING 的体内相对贡献**：体外已证实乳酸抑制 $\text{CD8}^+$ T 细胞 STING（Fig S1J），但体内上位性验证（Fig S5E–J, S6H–I）仅在肿瘤细胞内敲低 STING；未来在 `Sting1-/-` 或髓系/T 细胞条件敲除宿主小鼠中进行交叉移植，可定量拆解“肿瘤细胞自主 IFN”与“宿主 DC/T 细胞 STING”的各自权重。
4. **动物模型单瘤种与 PKM2-IN-1 药代/入脑细节**：虽然体外验证了人肝癌 Huh7 和白血病 THP-1，但全部体内药效与免疫逃逸实验均基于 **CT2A 单个小鼠 GBM 模型**（未测试 GL261 或非脑瘤 MC38/HCC 体内模型）；同时 `PKM2-IN-1`（$10\ \text{mg/kg}$ i.p.）在颅内模型中虽见明显抑瘤与降乳酸效应，但未测定脑脊液/脑实质药物浓度与正常脑星形胶质细胞/免疫细胞长期毒理。
5. **全文细节勘误备忘（严谨精读校验记录）**：原版 PDF 中存在 3 处无碍核心结论的轻微编辑笔误，引用时请注意规避：（a）**Figure 6 标题**（p. 1821）误印为 *"positively correlated with STING-IRF3 pathway activation and immune cell infiltration"*，实际正文（p. 1820, 1822）与 Fig 6C 散点图均为显著**负相关**（$r = -0.4803, -0.5078, -0.4138, -0.3044$）；（b）Key Resources Table（p. e2）中 `RAW 264.7` 的 ATCC 编号误复用 `TIB-71`（实为 THP-1 编号）；（c）STAR★Methods 质谱段末（p. e5）出现“succinylation site localization”模板残留词（实为磷酸化位点定位）。

## 7. 数据溯源与合规声明

- **全文解析与高清图谱**：基于用户本地合法订阅 PDF（`PIIS1074761326002554.pdf`，共 22 页），经 `paper-processing` 完整提取文本与表项，并以 250 DPI 精准裁切 Graphical Abstract 与 Figures 1–6 存至 `assets/Annual2026_Top04_*.png`。
- **元数据与科学数据库**：PubMed（[https://pubmed.ncbi.nlm.nih.gov/42379164/](https://pubmed.ncbi.nlm.nih.gov/42379164/)）、OpenAlex（[https://openalex.org/W7166668723](https://openalex.org/W7166668723)）、UniProtKB SPARQL（[License](https://www.uniprot.org/help/license)）、RCSB PDB（[Usage Policy](https://www.rcsb.org/pages/usage-policy)）、PubChem（[Citation Guidelines](https://pubchem.ncbi.nlm.nih.gov/docs/citation-guidelines)）、Open Targets Platform（[Licence](https://platform-docs.opentargets.org/licence)）与 ClinicalTrials.gov API v2（[Terms](https://clinicaltrials.gov/)）。
