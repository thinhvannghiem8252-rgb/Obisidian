---
title: "2026年度 精读 Top #5｜Cell：铁死亡释放胞外 GPX4 结合树突状细胞 ZP3 抑制抗肿瘤免疫"
date: 2026-12-16
pub_date: 2026-01-05
issue_date: 2026-02-19
journal: "Cell"
volume_issue_pages: "189(4): 1056-1073.e24"
pmid: "41494530"
doi: "10.1016/j.cell.2025.12.002"
openalex_id: "W7118190624"
cited_by_2026: 83
annual_rank: 5
ai_score: 4.85
type: deep-read-note
source_digest: "[[2026年度_肿瘤代谢与微环境Top50推荐笔记]]"
zotero-key: VI9DI3TC
zotero_uri: "zotero://select/library/items/VI9DI3TC"
fulltext_status: "fulltext_user_pdf_processed"
pdf_pages: 43
figures_extracted: 8
tags:
  - "肿瘤代谢/每日追踪"
  - "肿瘤代谢/免疫代谢与微环境"
  - "肿瘤代谢/线粒体与氧化还原"
  - "肿瘤代谢/糖代谢与TCA循环"
  - "肿瘤代谢/系统代谢与临床转化"
  - "肿瘤微环境/免疫生态位"
  - "实验证据/体内模型"
  - "实验证据/临床队列"
---

# Extracellular GPX4 impairs antitumor immunity via dendritic ZP3 receptors

关联导航：[[2026年度_肿瘤代谢与微环境Top50推荐笔记]] ｜ [[00_肿瘤代谢文献全景导航_MOC]] ｜ Zotero 条目与 PDF：[在 Zotero 中打开](zotero://select/library/items/VI9DI3TC)（`VI9DI3TC` / PDF `QN4BDPLK` / 笔记 `I4K75IR7`）

> [!abstract] 全文精读核心结论（基于 43 页原版 *Cell* PDF 完整拆解）
> **核心突破**：在严格头对头比较凋亡、坏死性凋亡、铜死亡与铁死亡四类调节性细胞死亡后，本研究揭示了铁死亡免疫原性偏低的特异性分子刹车——**肿瘤细胞发生铁死亡时选择性向胞外释放经典抗氧化酶 GPX4**（非酶活依赖的月光免疫抑制性 DAMP），通过其 **M129/K135** 残基直接结合树突状细胞（主导亚群为 **cDC1**）表面的古老受精受体 **ZP3（E378 残基）**，激活 **ADCY–cAMP–PRKA（PKA）** 信号级联并磷酸化双功能糖酵解调节酶 **PFKFB2**，压低变构激活剂 **果糖-2,6-二磷酸（F-2,6-BP）** 水平，从而在不改变葡萄糖摄取与糖酵解基因转录的前提下直接卡死 DC 糖酵解瓶颈，诱导 **IL-10** 分泌并瘫痪 DC 成熟、向引流淋巴结迁移及 $\text{CD8}^+$ T 细胞交叉启动。
>
> **转化价值**：经 SPR 筛选的高亲和力抗 GPX4 中和单抗（克隆 3F5G5，$K_d = 1.5\text{ nM}$）、抗 ZP3 阻断单抗（`sc-398359`）、PKA 抑制剂 H89 或 cDC1 条件敲除 *Zp3*（`Xcr1-Cre`），均能恢复 DC 糖酵解并显著增敏原位/皮下肿瘤对**一线化疗（吉西他滨+白蛋白紫杉醇、顺铂）**、**化学免疫治疗（抗 PD-1+卡铂+白蛋白紫杉醇）**及**放疗**的 $\text{CD8}^+$ T 细胞依赖性应答；在 35 例初治 PDAC 患者队列中，血清 GPX4 升高（$p = 0.000042$）与瘤内 $\text{ZP3}^+\text{CD11c}^+$ DC 富集（$p = 0.000325$）精准关联一线化疗耐药，且高 ZP3 在 TCGA 9 种实体瘤中显著预示更差生存期。

![[Annual2026_Top05_GA.webp]]

原文 *Cell* Highlights 四大要点：
- **铁死亡特异释放**：铁死亡癌细胞释放 GPX4 作为免疫抑制性 DAMP（immunosuppressive DAMP）。
- **受体与信号代谢轴**：胞外 GPX4 结合树突状细胞表面 ZP3，激活 cAMP–PRKA 级联并抑制 DC–T 细胞启动。
- **治疗免疫增敏**：阻断胞外 GPX4–ZP3 信号可显著强化放化疗与免疫治疗诱发的抗肿瘤免疫。
- **临床预后与耐药**：循环血清 GPX4 升高及 DC 中 ZP3 表达上调与患者一线治疗耐药及不良预后密切相关。

## 一、文献元信息、审稿历程与公开数据资产

本项研究由全球**免疫原性细胞死亡（ICD，Guido Kroemer）**与**铁死亡/DAMP 生物学（Daolin Tang / Rui Kang / Jiao Liu）**两大权威学派联合**临床实体瘤检验转化团队（Jiayi Wang，Lead Contact）**共同完成，2026 年 1 月上线以来年内 OpenAlex 被引已达 **83 次**，位列 [[2026年度_肿瘤代谢与微环境Top50推荐笔记]] 年度 **Top #5（4.85 / 5.0）**。

| 字段 | 核实结果（源自 43 页原版 *Cell* PDF + PubMed XML + OpenAlex `W7118190624`） |
| :--- | :--- |
| **英文原题** | Extracellular GPX4 impairs antitumor immunity via dendritic ZP3 receptors |
| **期刊与卷期** | *Cell*, 2026; 189(4): 1056–1073.e24（含正文 18 页 + STAR★Methods e1–e11 + Supplemental Figures S1–S7 共 43 页） |
| **审稿与发表时间线** | Received: `2024-12-20` → Revised: `2025-07-10` → Accepted: `2025-12-03` → Published online: `2026-01-05` → Issue: `2026-02-19` |
| **标识符与直链** | PMID: [`41494530`](https://pubmed.ncbi.nlm.nih.gov/41494530/) ｜ DOI: [`10.1016/j.cell.2025.12.002`](https://doi.org/10.1016/j.cell.2025.12.002) ｜ OpenAlex: `W7118190624` |
| **第一作者（兼通讯）** | **Jiao Liu**（广州医科大学附属第三医院 DAMP 实验室 / 呼吸疾病全国重点实验室） |
| **共同通讯作者（4 位）** | **Jiao Liu**（广医三院）、**Guido Kroemer**（法国巴黎 Cordeliers 研究中心 / Gustave Roussy / HEGP）、**Daolin Tang**（UT Southwestern Medical Center，共同最后作者）、**Jiayi Wang**（王佳谊，上海交通大学医学院附属胸科医院，**Lead Contact**） |
| **核心合作作者** | Xiutao Cai, Junhao Lin, Zhenhui Zhang, Qile Zhou, Xiao Zhang, Lifang Ma, Yayou Miao, Ruoxi Zhang, Chunhua Yu, Yingyi Yang, Yangchun Xie, **Rui Kang**（UT Southwestern）, **Daniel J. Klionsky**（University of Michigan）, **Peng Liu**（Kroemer 组） |
| **公开原始数据仓库** | 1）上清无靶向蛋白组原始数据：Mendeley Data [`10.17632/k6zwycmnzb.1`](https://doi.org/10.17632/k6zwycmnzb.1)；2）原始 Western Blot 全膜图：Mendeley Data [`10.17632/r6r8hh57m7.1`](https://doi.org/10.17632/r6r8hh57m7.1) |
| **PubMed MeSH 标引** | Dendritic Cells (`metabolism`, `immunology`); Phospholipid Hydroperoxide Glutathione Peroxidase (`EC 1.11.1.12`); Ferroptosis; Egg Proteins; Membrane Glycoproteins; Receptors, Cell Surface; Neoplasms (`immunology`, `pathology`); Signal Transduction |

## 二、逐图机制全景深度精读（Figure 1 – Figure 7 + Figures S1 – S7）

本节严格按照 *Cell* 原文 7 张主图与 7 张补充图的递进逻辑，逐一拆解实验设计、关键定量数据与生物学推论，每节均附 250 DPI 去页眉页脚高清原图供折叠对照。

### 1. Figure 1（& Figure S1）：四种调节性细胞死亡头对头比较——铁死亡免疫原性显著最弱

- **通路特异性建模（Fig 1A–B, Fig S1A–B）**：在小鼠 KPC（$Kras^{\text{G12D}}; Trp53^{\text{R172H}}; Pdx1\text{-Cre}$）PDAC 细胞中，以各自 $\text{IC}_{50}$ 浓度处理 24 h 精准诱导四种细胞死亡——**凋亡**（Oxaliplatin $4\ \mu\text{M}$）、**坏死性凋亡**（Aurora 激酶抑制剂 CCT137690 $5\ \mu\text{M}$）、**铁死亡**（Erastin $4\ \mu\text{M}$）与**铜死亡**（Elesclomol $50\ \text{nM} + \text{CuCl}_2\ 1\ \mu\text{M}$，ES-Cu）。各死亡表型与通用刺激性 DAMP **HMGB1** 释放（高达 ~30–40 ng/mL）均被对应特异性抑制剂严格逆转（Z-VAD-FMK $5\ \mu\text{M}$、necrosulfonamide $1\ \mu\text{M}$ / Nec-1s $30\ \mu\text{M}$、liproxstatin-1 $1\ \mu\text{M}$、tetrathiomolybdate $10\ \mu\text{M}$）；在 *MLKL*-KO 人源 PANC1 细胞中仅阻断 CCT137690 而不影响其他三种死亡，排除铁死亡与坏死性凋亡串扰。
- **肿瘤疫苗金标准对比（Fig 1C–E）**：C57BL/6 小鼠左侧皮下接种 $2 \times 10^6$ 濒死肿瘤细胞免疫，第 10 天对侧接种 $2 \times 10^5$ 活同源瘤细胞攻毒（$n = 10$–$20$/组）。结果显示：**Erastin 诱导的铁死亡肿瘤细胞疫苗保护率最低（KPC 无瘤率仅 ~20%，Panc02 仅 ~10%）**，远弱于 Oxaliplatin（~50–60%）、CCT137690（~60–80%）与 ES-Cu（~70–80%）。该缺陷在野生型 *Kras*/*Trp53* 的 Panc02 模型中完全重现，证实与癌基因突变谱无关；抗 HMGB1 中和抗体（$5\ \mu\text{g}$ 共注射 + 第 3、6 天腹腔 $10\ \text{mg/kg}$）则一致废除全部四种死亡的疫苗效应。
- **$\text{PGE}_2$ 为非特异性共有抑制因子（Fig S1C–F）**：四种死亡诱导剂均触发前列腺素 $\text{PGE}_2$ 释放（非铁死亡独有）；中和 $\text{PGE}_2$ 虽能提升各组尤其是铁死亡组的疫苗保护力，但仍未彻底弥合免疫原性差距，提示存在铁死亡独有的蛋白类免疫抑制性 DAMP。

> [!example]- 点击展开 Figure 1 高清原图（四种细胞死亡方式疫苗免疫原性对比）
> ![[Annual2026_Top05_Fig1.webp]]

### 2. Figure 2（& Figure S1G, S2）：铁死亡特异性释放胞外 GPX4，充当免疫抑制性 DAMP

- **60 株泛癌细胞系筛选与无靶向蛋白组证实（Fig 2A, Fig S1G, S2A–B）**：研究者对比两大内源铁死亡防线蛋白 **GPX4** 与 **AIFM2（FSP1）**。在横跨 16 种组织来源的 **60 株人类癌细胞系**（乳腺、骨、膀胱、中枢神经、宫颈、结直肠、胃、白血病、肝、肺、黑色素瘤、卵巢、胰腺、前列腺、肾）中，Erastin（$4\ \mu\text{M}$）或 RSL3（$200\ \text{nM}$）处理 24 h 普遍诱发大量 **GPX4 释放至培养上清**（可被 Lip-1 $1\ \mu\text{M}$ 完全阻断，$p < 0.0001$），而 **AIFM2 全程几乎零释放**。KPC 上清无靶向 LC–MS/MS 蛋白组学（已公开至 Mendeley Data）与 PANC1/KPC 上清 WB 同样印证 GPX4 释放具有严格的**铁死亡特异性**（凋亡、坏死性凋亡、铜死亡均不释放 GPX4）。
- **体内循环 GPX4 飙升（Fig 2B）**：接种铁死亡 KPC 疫苗第 10 天的小鼠血清 GPX4 显著升高至 **~35–40 ng/mL**（$n = 10$/组，$p < 0.0001$），而 PBS 及凋亡/坏死性凋亡/铜死亡疫苗组均维持在 ~10–15 ng/mL 基线。
- **SPR 筛选超高亲和力中和单抗及体内功能挽救（Fig 2C–F, Fig S2C–D）**：研究者用 Biacore SPR 系统评估了 5 款商用小鼠抗 GPX4 单抗，筛选出亲和力最高且经 *Gpx4*-KO 严格验证特异性的 **Thermo Fisher 克隆 `3F5G5`（Cat# `67763-1-IG`，IgG2b，$K_d = 1.5 \times 10^{-9}\text{ M}$）**。体内给予 3F5G5 抗 GPX4 单抗（$5\ \mu\text{g}$ 共注射 + 第 3、6 天 $10\ \text{mg/kg}$ i.p.）将 KPC 与 Panc02 铁死亡疫苗无瘤保护率从 **~20–30% 大幅跃升至 ~70%**（$n = 20$/组，$p < 0.01$），而对凋亡/坏死性凋亡/铜死亡无额外增益。更关键的是，**抗 GPX4 + 抗 $\text{PGE}_2$ 双重中和产生显著协同效应，将铁死亡疫苗无瘤保护率推高至 ~90%**（$p < 0.0001$，Fig 2F），揭示 GPX4 依赖与 $\text{PGE}_2$ 依赖两条并行刹车轴。
- **外源 rGPX4 充分性及结构依赖性（Fig S2E–I）**：局部共注射仅 **20 ng** 天然重组小鼠 GPX4（rGPX4）即可无差别压制全部四种死亡方式的疫苗效应，而**热变性 rGPX4** 或结合缺陷突变体 **M129A/K135A** 完全丧失抑制活性；此外，肿瘤细胞 CRISPR 敲除 *Gpx4*（`KO1`/`KO2`）既增敏 Erastin 杀伤又大幅提升疫苗免疫原性，且可被外源回补 20 ng rGPX4 逆转。

> [!example]- 点击展开 Figure 2 高清原图（60 株癌细胞系 GPX4 释放与抗 GPX4 疫苗增效）
> ![[Annual2026_Top05_Fig2.webp]]

### 3. Figure 3（& Figure S3）：STRING-siRNA 筛选锁定树突状细胞受体 ZP3 与 E378–M129/K135 结合界面

- **锁定 DC 源 IL-10 且排除经典 PRR（Fig S3A–G）**：Transwell 非接触共培养证实铁死亡细胞可溶性因子诱导 BMDC（而非 BMDM）高表达 *Il10*，该效应被抗 GPX4 单抗阻断；DC 条件敲除 *Il10*（`Il10^DC-/-`, *Itgax/Cd11c-Cre*）——而非髓系巨噬细胞敲除（`Il10^Mye-/-`, *Lyz2-Cre*）——降低血清 IL-10 并显著增强铁死亡疫苗效力。rGPX4 诱导 IL-10 在 *Tlr4*⁻/⁻ 和 *Ager*⁻/⁻ BMDC 中丝毫不受影响，且不被内毒素中和剂多黏菌素 B（Polymyxin B, $10\ \text{ng/mL}$）阻断，排除了 LPS 污染与经典 DAMP 受体 TLR4/AGER。
- **25 基因 siRNA 筛选 + CRISPR 敲除确证 ZP3（Fig 3A–C, Fig S3H）**：基于 STRING 数据库筛选 25 个潜在 GPX4 结合蛋白的 siRNA 池，在小鼠 DC2.4 与 JAWSII 双细胞系中以 rGPX4（$20\ \text{ng/mL}$, 3 h）诱导 IL-10 释放为读出，**`Zp3` 断层排名第一**（$p < 0.0001$）。CRISPR-Cas9 敲除 `Zp3` 彻底废除 rGPX4 及 Erastin/RSL3 铁死亡细胞诱导的 *Il10* mRNA（~40 AU → 基线）与 IL-10 分泌（~400–600 pg/mL → <100 pg/mL）；WB 证实 DC2.4 中不表达 ZP1/ZP2/ZP4（以小鼠卵巢组织为阳性对照），且 `Zp3` 敲除不影响凋亡/坏死性凋亡/铜死亡诱发的 *Tnf* 表达（Fig S3I）。
- **外源结合验证与原子级互作界面解析（Fig 3D–H）**：将铁死亡（非凋亡）肿瘤上清孵育 WT 或 **`Gpx4-/-` BMDC**（彻底排除胞内内源 GPX4 干扰）1 h 后行抗 ZP3 Co-IP，均清晰拉下 20 kDa 的外源性 GPX4。AlphaFold 结构预测结合 ClusPro 分子对接锁定关键界面：**ZP3 的 E378** 分别与 **GPX4 的 M129（距离 $3.26\ \text{\AA}$）和 K135（距离 $2.37\ \text{\AA}$）** 形成紧密互作。**双向 Biacore SPR**（分别固定 rZP3 测 GPX4 WT vs M129A/K135A、固定 rGPX4 测 ZP3 WT vs E378A）直接证实上述点突变几乎彻底消除结合信号（响应值 RU 从 ~35 暴跌至 ~5，$p < 0.0001$）。在 `Zp3-/-` DC2.4 中回补 WT ZP3 恢复 IL-10 响应，回补 **ZP3 E378A** 则完全失效。
- **损害初始 $\text{CD8}^+$ T 细胞交叉启动与抗病原体免疫（Fig 3I–M）**：与铁死亡 KPC 共培养后，`Zp3-/-` DC 激活脾脏初始 $\text{CD8}^+$ T 细胞分泌 **IL-2** 与 **IFN-γ** 的能力显著高于 WT DC（对凋亡/坏死性凋亡/铜死亡及 anti-CD3/CD28 直接刺激无影响）。在经典模型抗原病原体体系（**Lm-OVA** 与 **VV-OVA** 感染 DC 后与 **OT-I $\text{CD8}^+$ T 细胞**共培养）中，预先给予天然 rGPX4（非热灭活 rGPX4）同样剧烈压制 OT-I T 细胞的 TNF 与 IFN-γ 分泌（$p < 0.0001$），证明胞外 GPX4 具有广谱瘫痪 DC 抗原提呈的能力。

> [!example]- 点击展开 Figure 3 高清原图（ZP3 受体筛选、AlphaFold/SPR 界面鉴定与 T 细胞启动）
> ![[Annual2026_Top05_Fig3.webp]]

### 4. Figure 4（& Figure S4A）：体内阻断 ZP3 全面释放 DC 成熟、淋巴结迁移与 $\text{CD8}^+$ T 细胞浸润

- **三癌种疫苗模型与外源 rGPX4 逆转（Fig 4A–C）**：在 **KPC（胰腺癌）、MC38（结肠癌）、TC1（肺癌）** 三大 C57BL/6 同源模型中（$n = 20$/组），抗 ZP3 单抗（Santa Cruz `sc-398359`；$5\ \mu\text{g}$ 共注射 + 第 3、6 天 $10\ \text{mg/kg}$ i.p.）显著提升 Erastin 与 RSL3 铁死亡疫苗无瘤率（KPC ~20–30% → ~70%，MC38 0% → ~50–60%，TC1 ~30% → ~80%），且**完全抵消外源 rGPX4（20 ng）对凋亡、坏死性凋亡、铜死亡与铁死亡疫苗的全面压制**，确立 ZP3 是 rGPX4 体内起效的必需受体。
- **DC 活化表型、细胞因子谱与引流淋巴结迁移（Fig 4D–I, Fig S4A）**：在铁死亡 KPC 疫苗攻毒第 10 天，抗 ZP3 组瘤内 $\text{ITGAX/CD11c}^+$ DC 表面 **MHC-II、CD80、CD86、CD40、ICAM1** 的 MFI 均显著上调 2–4 倍；血清促炎与效应因子 **IL-12、TNF、IL-6、IFN-γ、IL-2** 全面攀升，而免疫抑制因子 **IL-10** 显著下降；IHC 与定量显示瘤内 **$\text{CD8}^+$ T 细胞浸润暴增约 5 倍**（$p < 0.0001$，$\text{CD4}^+$ T 无变化）。CFSE 荧光追踪证实，抗 ZP3 处理使 48 h 迁入肿瘤引流淋巴结的 **$\text{CFSE}^+$ DC 比例从 ~4% 跃升至 ~16%**（$p < 0.0001$）。系统免疫谱分析进一步显示，抗 ZP3 仅在脾脏选择性扩增 **cDC1（$\text{CD103}^+\text{CD11c}^+$）与 $\text{CD8}^+$ T 细胞**，而骨髓中 7 大造血/免疫谱系均无扰动，提示良好的全身免疫稳态安全性。

> [!example]- 点击展开 Figure 4 高清原图（抗 ZP3 阻断增强铁死亡疫苗、DC 迁移与 cDC1/CD8⁺ T 扩增）
> ![[Annual2026_Top05_Fig4.webp]]

### 5. Figure 5（& Figure S4B–E）：cAMP–PRKA–PFKFB2 代谢检查点在酶学瓶颈处锁死 DC 糖酵解

- **翻译后瓶颈式糖酵解抑制（Fig 5A–D, Fig S4B–C）**：Seahorse XF 糖酵解压力测试显示，rGPX4（$20\ \text{ng/mL}$, 24 h）——而非同源胞外蛋白 **rGPX3** 或 ZP3 结合缺陷突变体 **M129A/K135A**——将 WT BMDC 的 **ECAR 从 ~40 mpH/min 剧烈压低至 ~12 mpH/min**（$p < 0.0001$），胞内乳酸从 ~1.5–1.8 mM 降至 ~0.5 mM；在 `Zp3-/-` BMDC 中该抑制完全消失，且 rGPX4 对 BMDM 的 ECAR/乳酸/cAMP/PRKA 均无影响（Fig S4B–E）。值得注意的是，rGPX4 **既不抑制 2-NBDG 葡萄糖摄取（Fig 5C），也不改变 *Slc2a1/Glut1*、*Hk1*、*Hk2*、*Pfkm*、*Ldha*、*Aldoa* 等 6 个糖酵解核心基因的 mRNA 水平（Fig 5D，阳性对照 $\text{CoCl}_2\ 50\ \mu\text{M}$ 显著上调）**。
- **ADCY–cAMP–PRKA 信号级联与药理挽救（Fig 5E–J）**：受 ZP 家族在受精中经腺苷酸环化酶（ADCY）激活 cAMP–PRKA（PKA）启发，作者证实天然 rGPX4（非 M129A/K135A）以 ZP3 依赖方式将 DC 胞内 **cAMP 从 ~1 飙升至 ~15 $\text{pM}/10^6\text{ cells}$**、**PRKA 激酶活性暴涨 ~15 倍**（对照 $\text{PGE}_2\ 200\ \text{nM}$ 激活 cAMP–PRKA 不依赖 ZP3）。细胞通透性 ADCY 抑制剂 **SQ22536（$5\ \mu\text{M}$）** 或 PKA 抑制剂 **H89（$1\ \mu\text{M}$）** 均彻底阻断 rGPX4 诱导的 PRKA 激活，完全恢复 ECAR（回到 ~45 mpH/min）与乳酸产出并压回 *Il10* 转录。
- **PFKFB2 磷酸化压低 F-2,6-BP 及体内 H89 验证（Fig 5K–P）**：Western blot 显示 rGPX4（非 M129A/K135A）在 WT（非 `Zp3-/-`）DC 中特异性增加 **p-PFKFB2** 与 **p-PRKACA**（不影响终末酶 p-PKM/PKM2），并通过 ELISA 证实糖酵解限速酶 PFKM 的强效变构激活剂 **果糖-2,6-二磷酸（F-2,6-BP）暴降 >50%**（$p < 0.001$）。体内联合 **H89（共孵育 $1\ \mu\text{M}$ + 第 3、6 天腹腔 $5\ \text{mg/kg}$）** 可在 KPC、MC38、TC1 三模型中显著提高铁死亡疫苗无瘤保护率（Fig 5N）与 DC 乳酸水平（Fig 5O），并完全逆转外源 rGPX4 对全部四种死亡疫苗的抑制作用（Fig 5P）。

> [!example]- 点击展开 Figure 5 高清原图（GPX4–ZP3–cAMP–PRKA–PFKFB2 阻断 DC 糖酵解全套证据）
> ![[Annual2026_Top05_Fig5.webp]]

### 6. Figure 6（& Figure S4F–I, S5, S6）：cDC1 主导 ZP3 抑制，阻断该轴全面增敏放化疗与化学免疫治疗

- **四大临床一线疗法均诱发铁死亡依赖性 GPX4 释放，且被 ZP3/GPX4 阻断显著增敏**：
  1. **原位 PDAC（KPC）+ 一线 G/P 化疗（Fig 6A–E, Fig S5A–B）**：吉西他滨（$100\ \text{nM}$）+ 白蛋白紫杉醇（$100\ \text{nM}$）处理 KPC 12–24 h 诱发 ~20–22 ng/mL GPX4 释放（Lip-1 完全阻断）。原位胰腺成瘤（$1 \times 10^6$ KPC，$n = 20$/组）自第 7 天起每周 2 次给予 G/P（$50\ \text{mg/kg} + 10\ \text{mg/kg}$）× 8 周，联合 **anti-ZP3（$10\ \text{mg/kg}$）** 或 **anti-GPX4（$10\ \text{mg/kg}$）** 将 150 天长期生存率从 IgG+G/P 组的 **0% 显著提升至 ~40%**（$p < 0.01$），伴瘤内 $\text{CD8}^+$ T 细胞浸润及血清 TNF/IFN-γ/IL-2 大幅升高；**抗 CD8 耗竭抗体（$200\ \mu\text{g}$/鼠，Day 3/10/17/21）完全废除增敏收益，而抗 CD4 无影响**。
  2. **多癌种顺铂化疗（Fig 6F–H, Fig S5E–F）**：顺铂（$5\ \mu\text{M}$）在小鼠 **LLC1（肺癌）、ID8（卵巢癌）、MB49（膀胱癌）** 中诱发 Lip-1 敏感（Z-VAD-FMK 不敏感）的 GPX4 释放；体内顺铂（$5\ \text{mg/kg}$，每周 2 次）联合 anti-ZP3（或 anti-GPX4）在三癌种皮下模型（$n = 6$/组）中显著缩小瘤体（$p < 0.001$），同样严格依赖 $\text{CD8}^+$ T 细胞。
  3. **局部放疗增敏（Fig S4F–H, Fig S5C–D）**：5 Gy X 射线诱发 ID8、LLC1、MB49 与 KPC 的 Lip-1 敏感 GPX4 释放；每周 2 次局部 5 Gy 放疗联合 anti-ZP3 或 anti-GPX4 均产生显著的 $\text{CD8}^+$ T 依赖性放疗增敏。
  4. **一线鳞状 NSCLC 化学免疫治疗 P/C/P（Fig 6I–K, Fig S5G–H）**：抗小鼠 PD-1（$200\ \mu\text{g}$/鼠）+ 卡铂（$15\ \text{mg/kg}$）+ 白蛋白紫杉醇（$10\ \text{mg/kg}$）在 LLC1 皮下瘤（$n = 8$/组）中联合 anti-ZP3 或 anti-GPX4 实现更深抑瘤（$p < 0.0001$），亦依赖 $\text{CD8}^+$ T 细胞。
- **肿瘤内源 GPX4 回补遗传学因果验证（Fig S5I–L）**：*Gpx4*-KO KPC 肿瘤对 G/P 化疗及放疗高度敏感；**回补 WT GPX4 可重新赋予治疗抵抗，而回补 ZP3 结合缺陷突变体 M129A/K135A 无法恢复耐药**，直接证明 GPX4 介导的体内治疗抵抗高度依赖其胞外免疫检查点界面！
- **cDC1 谱系特异性遗传锁定（Fig S6A–E）**：Human Protein Atlas 单细胞图谱显示人类正常组织中 *ZP3* 高度富集于卵母细胞及特定 DC 簇；KPC 胰腺瘤微环境中 ZP3 最高表达于 **cDC1（$\text{CD103}^+\text{CD11c}^+$）**，高于 cDC2、moDC 与巨噬细胞，在 T/B 细胞与 VIM⁺ 成纤维细胞中极低。作者新构建 **`Zp3^flox/flox`** 条件敲除小鼠分别杂交 **`Xcr1-Cre`（`Zp3^cDC1-/-`）**、**`Itgax/Cd11c-Cre`（`Zp3^DC-/-`）** 与 **`Lyz2-Cre`（`Zp3^Mye-/-`）**（$n = 10$/组）：**`Zp3^cDC1-/-` 与 `Zp3^DC-/-` 同等强劲地恢复铁死亡疫苗效力（$p < 0.001$），且对其他三种死亡无影响，而 `Zp3^Mye-/-` 仅呈轻微改善**，彻底锚定 cDC1 为主导靶细胞。

> [!example]- 点击展开 Figure 6 高清原图（抗 ZP3 增敏原位 PDAC G/P 化疗、顺铂与 P/C/P 化学免疫治疗）
> ![[Annual2026_Top05_Fig6.webp]]

### 7. Figure 7（& Figure S7）：临床 PDAC 一线化疗耐药队列与泛癌 9 癌种预后全景

- **多中心初治 PDAC 一线 G/P 化疗队列（Fig 7A–B）**：纳入来自广医三院、上海胸科医院与中南大学湘雅二医院的 **35 例**经病理确诊的初治成人 PDAC 患者（45–78 岁，均龄 61.3 岁，19 男 16 女，ECOG 0–2，RECIST v1.1 分层为 **15 例 G/P 无应答者 [SD/PD] vs. 20 例 G/P 应答者 [CR/PR]**）：
  - **血清 GPX4 液体活检（Fig 7A）**：无应答组治疗前/评估期血清 GPX4 显著高于应答组（均值约 **36 ng/mL** vs. **15 ng/mL**，**$p = 0.000042$**）。
  - **瘤内 $\text{ZP3}^+\text{CD11c}^+$ DC 组织共定位（Fig 7B）**：免疫荧光定量显示，无应答组肿瘤内 ZP3 与 ITGAX/CD11c 共定位比例显著高于应答组（约 **36%** vs. **16%**，**$p = 0.000325$**）。
- **TCGA 泛癌表达谱与免疫浸润负相关（Fig 7C–D）**：TIMER 2.0 泛癌分析显示 *ZP3* 在 **18 种癌症**中较癌旁正常组织显著高表达；在 **PAAD**（$\text{Rho} = -0.163, p = 3.35 \times 10^{-2}$）与 **LUSC**（$\text{Rho} = -0.145, p = 1.46 \times 10^{-3}$）中，*ZP3* 表达均与 $\text{CD8}^+$ T 细胞浸润呈显著负相关，而与 $\text{CD4}^+$ T 细胞浸润无关（PAAD $p = 0.758$；LUSC $p = 0.219$）。
- **TCGA 9 大实体瘤生存预后验证（Fig S7A–I）**：基于 Human Protein Atlas 最佳截断值，高 *ZP3* 表达在以下 **9 种实体瘤**中均显著预测总生存期缩短：
  - 胶质母细胞瘤 GBM（Low $n = 63$ vs. High $n = 78$, **$p = 0.000035$**）
  - 肝细胞癌 LIHC（Low $n = 286$ vs. High $n = 76$, **$p = 0.00053$**）
  - 肾透明细胞癌 KIRC（Low $n = 384$ vs. High $n = 137$, **$p = 0.00082$**）
  - 胰腺导管腺癌 PAAD（Low $n = 131$ vs. High $n = 45$, **$p = 0.0022$**）
  - 头颈鳞癌 HNSC（Low $n = 387$ vs. High $n = 105$, **$p = 0.0037$**）
  - 膀胱尿路上皮癌 BLCA（Low $n = 34$ vs. High $n = 135$, **$p = 0.011$**）
  - 结肠腺癌 COAD（Low $n = 81$ vs. High $n = 173$, **$p = 0.020$**）
  - 肺腺癌 LUAD（Low $n = 382$ vs. High $n = 115$, **$p = 0.021$**）
  - 前列腺腺癌 PRAD（Low $n = 291$ vs. High $n = 189$, **$p = 0.043$**）

> [!example]- 点击展开 Figure 7 高清原图（PDAC 临床队列、泛癌 ZP3 表达、CD8⁺ T 负相关与机制总结图）
> ![[Annual2026_Top05_Fig7.webp]]

下文以一张核心机制与干预闭环图串联全篇 7 张主图的因果主干：

```mermaid
flowchart LR
  A["放疗 / 化疗 / 化学免疫治疗 / Erastin-RSL3 诱发肿瘤铁死亡"] --> B["特异性释放胞外 GPX4 (60 株癌细胞系与血清证实)"]
  B --> C["GPX4 (M129/K135) 直接结合 cDC1 表面 ZP3 (E378)"]
  C --> D["激活 ADCY-cAMP-PRKA (PRKACA 磷酸化) 信号级联"]
  D --> E["磷酸化 PFKFB2 压低 F-2,6-BP: 不改糖摄取与转录而锁死糖酵解"]
  E --> F["cDC1 成熟/迁移受阻并分泌 IL-10: CD8+ T 细胞交叉启动瘫痪"]
  F --> G["肿瘤免疫逃逸与一线化疗/放疗/ICB 临床耐药"]
  H["抗 GPX4 单抗 (3F5G5, KD=1.5 nM) / 抗 ZP3 单抗 / Xcr1-Cre Zp3 敲除 / H89"] -.->|"阻断胞外互作或下游 PKA: 恢复 DC 糖酵解与淋巴结迁移"| C
  H -.->|"协同抗 PGE2 或一线放化疗/抗 PD-1"| I["重建 CD8+ T 细胞依赖性抗肿瘤免疫与长期生存"]
```

## 三、STAR★Methods 硬核实验参数与可复现性档案

以下核心试剂、基因工程动物与模型参数均逐条核自 *Cell* 原文 STAR★Methods（e1–e11 页），便于课题组直接复用或对照设计后续实验：

| 类别 | 原文精确规格与操作参数 |
| :--- | :--- |
| **5 款抗 GPX4 单抗 SPR 亲和力排名（Fig S2D）** | 1）**Thermo Fisher `67763-1-IG`（克隆 3F5G5，IgG2b）：$K_d = 1.5 \times 10^{-9}\text{ M}$**（正文选用）；2）Santa Cruz `sc-166120`（B-12，IgG1κ）：$5.5 \times 10^{-8}\text{ M}$；3）R&D `MAB5457`（565320，IgG2b）：$2.2 \times 10^{-7}\text{ M}$；4）Santa Cruz `sc-166570`（E-12，IgG2bκ）：$2.9 \times 10^{-7}\text{ M}$；5）Santa Cruz `sc-166437`（D-3，IgG2aκ）：$3.2 \times 10^{-7}\text{ M}$ |
| **抗 ZP3 与核心通路抗体** | 体内阻断/WB 抗 ZP3：Santa Cruz `sc-398359`（RRID: `AB_3717370`）；抗 ZP3 多抗：Proteintech `21279-1-AP`；PFKFB2 / p-PFKFB2：Thermo `PA5-115742` / `PA5-106066`；PRKACA / p-PRKACA：CST `4782` / `4781`；体内耗竭抗体：Bio X Cell 抗 CD8A `BE0061`、抗 CD4 `BE0003-1`；抗小鼠 PD-1：BioLegend `135245` |
| **关键新建基因工程鼠** | **`Zp3^flox/flox`**（GemPharmatech，C57BL/6JGpt，CRISPR/Cas9 在 `Zp3-201` 转录本 `ENSMUST00000005073.12` 的 **exons 2–4 共 407 bp 关键编码区**两侧插入 LoxP），分别与 JAX `Xcr1-Cre` (`035435`)、`Itgax/Cd11c-Cre` (`008068`)、`Lyz2-Cre` (`004781`) 杂交；另有 `Gpx4^flox/flox` (`027964`)、`Il10^flox/flox` (`036598`)、`Tlr4-/-` (`029015`)、`OT-I` (`003831`) |
| **原代 BMDC 培养与 T 细胞启动** | BMDC 由 6–8 周龄雌性 C57BL/6 骨髓经 **FLT3L（Bio X Cell `BE0098`, $200\ \text{ng/mL}$）** 诱导 8 天（收集非贴壁/松散贴壁细胞富集常规 DC；T 细胞启动实验另用 CSF2 诱导 7 天）；脾脏 $\text{CD8}^+$ T 细胞经 MACS 磁珠正选后以 **1:10（BMDC:T）** 共培养 24 h |
| **关键代谢与生物物理检测** | Seahorse XF Glycolysis Stress Test（Agilent `103020-100`：葡萄糖 $10\ \text{mM}$ → 寡霉素 $1\ \mu\text{M}$ → 2-DG $50\ \text{mM}$）；葡萄糖摄取用 2-NBDG（$100\ \mu\text{M}$, 30 min）；Biacore SPR 用 CM5 芯片氨基偶联（流速 $30\ \mu\text{L/min}$，Glycine-HCl pH 2.5 再生）；上清蛋白浓缩用 Centricon YM-10（截留 $\ge 10\ \text{kDa}$）后上 Q Exactive HF 质谱（Proteome Discoverer 3.0，FDR 1%） |
| **动物伦理与临床伦理批准** | 动物伦理：广医 `S2023-786`、UTSW `102605`、上海胸科 `KS23027`（8–10 周龄，雌雄 1:1 匹配）；人类样本伦理：广医三院 `2023021`、上海胸科 `KS23027`、中南湘雅二院 `Z0183-01`（所有患者签署书面知情同意，采血后 2 h 内处理冻存 $-80^\circ\text{C}$） |

## 四、Science 插件多学科交叉核查（蛋白 / 代谢物 / 成药性 / 临床试验）

结合官方 Science 插件实时数据库核查，对本研究主轴分子从结构生物学、化学信息学、靶点成药性与临床试验版图进行全方位立体剖析：

### 1. 核心靶标蛋白档案（UniProtKB Human Reviewed）

通过 `uniprot_tools.py` 核实人类已审核蛋白（`organism_id:9606 AND reviewed:true`）中的 `GPX4`, `ZP3`, `PRKACA` 及下游效应酶 `PFKFB2`：

| 基因符号 | UniProt Accession / Entry | 蛋白全称与 EC 编号 | 长度 / 分子量 | Ensembl Gene ID | 亚细胞定位 | PDB 结构数（代表） | 关键 Reactome 通路与功能要点 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GPX4** | `P36969` (`GPX4_HUMAN`) | Phospholipid hydroperoxide glutathione peroxidase GPX4 (`EC 1.11.1.12`) | 197 aa / 22,175 Da | `ENSG00000167468` | 线粒体、胞质（传统无膜/分泌注释） | **23**（`2GS3`, `2OBI`, `5H5Q`, `6ELW`, `7L8K` 等） | 7 条通路（二十碳四烯酸及 D/E 系列消退素合成 `R-HSA-2142688` 等）；活性中心含非标准**硒代半胱氨酸 Sec**（全长前体第 73 位，成熟胞质亚型常称 Sec46）；**抵抗铁死亡及维持 T 细胞扩增与精子发育所必需**；双等位基因缺陷致新生儿致死性 SMDS |
| **ZP3** | `P21754` (`ZP3_HUMAN`) | Zona pellucida sperm-binding protein 3 | 424 aa / 47,018 Da | `ENSG00000188372` | 透明带、**质膜（单次 I 型跨膜蛋白）** | **0**（人类 ZP3 尚无实验解析 3D 结构） | 1 条通路（`R-HSA-2534343` 卵丘细胞与透明带互作）；含信号肽 `[1–22]`、ZP 结构域 `[45–307]`、前肽 `[351–424]` 与跨膜螺旋 `[388–408]`；致病突变引起常染色体显性卵母细胞成熟停滞不孕 **OZEMA3** |
| **PRKACA** | `P17612` (`KAPCA_HUMAN`) | cAMP-dependent protein kinase catalytic subunit alpha (`EC 2.7.11.11`) | 351 aa / 40,590 Da | `ENSG00000072062` | 胞质、质膜（脂锚定）、核、线粒体、精子鞭毛中段 | **54**（`2GU8`, `3AGL`, `3L9L`, `3MVJ` 等） | 39 条通路，**直接包含 `R-HSA-9634600`（果糖-2,6-二磷酸调控糖酵解）、`R-HSA-163358`（PKA 磷酸化关键代谢因子）、`R-HSA-9664323`（IL-10 合成）与 `R-HSA-5621575`（DC-SIGN 信号）**；激酶域 `[44–298]`；突变致库欣综合征（PPNAD4）与心面发育不良（CAFD1） |
| **PFKFB2** | `O60825` (`F262_HUMAN`) | 6-phosphofructo-2-kinase / fructose-2,6-bisphosphatase 2 | 505 aa / 58,477 Da | `ENSG00000123836` | 胞质 | **1**（`5HTK`） | 1 条通路（**`R-HSA-9634600` 果糖-2,6-二磷酸调控糖酵解**）；催化 F-2,6-BP 合成与水解；UniProt 明确注释 **Ser29 为 PKA 磷酸化位点**（另有 Ser466 受 AMPK、Ser483 受 BRAF 磷酸化） |

> [!note] 交叉核查对原文结构模型的硬核印证
> 1. 正因为**人类 ZP3 在 PDB 中的实验结构数为 0**，本文 Figure 3F 才必须借助 AlphaFold + ClusPro 预测 GPX4–ZP3 界面（并成功经 E378A 与 M129A/K135A 双向 SPR 证实）；未来直接解析人源 GPX4–ZP3 复合物冷冻电镜结构将是药物化学设计的制高点。
> 2. 需留意小鼠 ZP3 E378 位于前肽/膜近端区（UniProt 人类 ZP3 前肽注释为 `[351–424]`，跨膜螺旋 `[388–408]`），揭示 DC 表面 ZP3 可能以未切除跨膜锚定的膜结合构象暴露该膜近端酸性残基供 GPX4 识别——这与卵母细胞透明带中被 Furin 切割后分泌聚合的 ZP3 存在引人深思的加工差异！

### 2. 关键小分子代谢物档案（PubChem PUG-REST）

通过 `pubchem_api.py` 核查该轴两大核心小分子（下游第二信使 `cyclic AMP` 与 GPX4 经典共底物 `glutathione`）：

| 代谢物名称 | PubChem CID | 分子式 | 分子量 (MW, g/mol) | XLogP | TPSA ($\text{\AA}^2$) | 氢键供体 / 受体 / 可旋转键 | 在本轴中的生化角色 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **3',5'-Cyclic AMP (cAMP)** | [`6076`](https://pubchem.ncbi.nlm.nih.gov/compound/6076) | $\text{C}_{10}\text{H}_{12}\text{N}_5\text{O}_6\text{P}$ | `329.21` | `-2.6` | `155` | 3 / 10 / 1 | 极性高、刚性环磷酸核苷酸第二信使；由 ZP3–ADCY 催化 ATP 生成（rGPX4 处理后从 ~1 飙升至 ~15 $\text{pM}/10^6\text{ cells}$），激活 PRKA/PKA |
| **Glutathione (GSH)** | [`124886`](https://pubchem.ncbi.nlm.nih.gov/compound/124886) | $\text{C}_{10}\text{H}_{17}\text{N}_3\text{O}_6\text{S}$ | `307.33` | `-4.5` | `160` | 6 / 8 / 9 | GPX4 胞内还原磷脂氢过氧化物的经典共底物；Erastin 阻断 System $\text{X}_c^-$ 耗竭胞内 GSH 触发铁死亡，继而诱发 GPX4 释放切换为非酶活免疫抑制信号 |

### 3. 靶点成药性、遗传约束与安全性评估（Open Targets Platform）

通过 `query_opentargets.py get-target-druggability` 对比 3 个核心靶点，深刻揭示了为何**“胞外拦截 GPX4–ZP3 互作（中和抗体/局部递送）+ 胞内 GPX4 PROTAC”**在治疗窗上全面优于传统全身抑制策略：

| 靶点 (Ensembl ID) | 小分子成药性 (SM) | 抗体成药性 (AB) | PROTAC 潜力 (PR) | 遗传缺失约束 (`lof oe` / score) | Open Targets 安全警示 (`safetyLiabilities`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GPX4** (`ENSG00000167468`) | 无临床药物；有配体结构 (`Structure/High-Quality Ligand = true`)，但 **无高/中质量口袋 (`false`)** | 传统数据库定位全为 `false`（**本论文首辟胞外 GPX4 中和抗体新范式**） | `Database Ubiquitination`, `Half-life Data`, `Small Molecule Binder` 三项均为 `true` | `lof oe = 1.008`（但人类纯合失活致新生儿致死 SMDS） | 无临床试验记录（尚无进入临床的 GPX4 药物） |
| **ZP3** (`ENSG00000188372`) | 全部 `false`（无配体、无晶体口袋、非成药家族） | **高抗体可及性**：`GO CC high conf = true`, `UniProt loc med conf = true`, **`UniProt SigP or TMHMM = true`** | 仅 `Database Ubiquitination = true` | `lof oe = 0.590`（中度约束） | 无临床试验安全记录；但 UniProt 明确关联 **OZEMA3 女性不孕**，全身给药须警惕卵巢生殖毒性 |
| **PRKACA** (`ENSG00000072062`) | 高度可成药激酶：`Phase 1 Clinical = true`, `High-Quality Pocket = true`, `Druggable Family = true` | 胞内激酶，不适合常规裸抗体 | 三项 PROTAC 指标均为 `true` | **极强缺失不耐受**：`lof oe = 0.197`（`obs=9 / exp=45.8`, `score = 0.99999`） | **2 项重大安全风险**：1）**心律失常（`cardiac arrhythmia`, `EFO_0004269`）**（Lamore et al., 2017 确认其为心肌节律必需激酶）；2）ToxCast `NVS_ENZ_hPKA` 毒理信号 |

成药策略战略推论：虽然本文 Figure 5N–P 用 PKA 抑制剂 H89 成功完成了机制概念验证，但 Open Targets 的 **`lof oe = 0.197` 与心脏心律失常安全负债**表明全身性 PRKACA 小分子抑制剂难以直接推向肿瘤临床；相比之下，**中和胞外 GPX4（不破坏胞内 T 细胞/正常器官 GPX4 抗氧化防线，且避开 ZP3 卵巢暴露）** 或 **肿瘤靶向 GPX4 PROTAC（在质膜破裂前降解肿瘤胞内 GPX4 从源头断供胞外 GPX4）** 具备最优临床可转化性。

### 4. 肿瘤铁死亡相关临床试验全景（ClinicalTrials.gov API v2）

实时检索 ClinicalTrials.gov（2026-12-16）：全库提及 `ferroptosis` 共 **32 项**，限定 `cancer` / `Neoplasms` 共 **5 项**（另含 1 项 SF3B1 突变骨髓增生异常综合征观察性研究 `NCT05924074`）；而限定 `Neoplasms` 直接检索 **`GPX4`** 为 **0 项**（全库仅脊柱关节病 `NCT06554392` 测血清 GPX4），凸显循环 GPX4 伴随诊断与中和治疗在肿瘤临床中的巨大空白：

| NCT 编号 | 试验名称与干预方案 | 适应症 | 阶段 / 状态 / 样本量 | 申办方 | 与本论文的转化关联 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`NCT07433283`](https://clinicaltrials.gov/study/NCT07433283) | **碳纳米颗粒载铁（CNSI-Fe）** 瘤内注射 | 肺癌、胰腺癌、甲状腺癌、结直肠癌等晚期实体瘤 | Phase I/II ｜ 招募中 (`RECRUITING`) ｜ `N = 54` | Sichuan Enray Pharmaceutical Sciences | 借芬顿反应诱发肿瘤铁死亡（I 期 16 例 DCR 87%，1 CR + 1 PR）；**本论文提示联合抗 GPX4/ZP3 有望解除 CNSI-Fe 诱导铁死亡后的 cDC1 刹车** |
| [`NCT06048367`](https://clinicaltrials.gov/study/NCT06048367) | **CNSI-Fe(II)** 瘤内注射 I 期剂量递增（30–150 mg） | 晚期实体瘤（重点关注 *KRAS* 突变胰腺癌） | Phase I ｜ 已完成 (`COMPLETED`) ｜ `N = 19` | Sichuan Enray Pharmaceutical Sciences | 重点覆盖 **PDAC**（与本论文核心临床/动物癌种高度重合），可前瞻性回顾血清 GPX4 预测疗效 |
| [`NCT07969117`](https://clinicaltrials.gov/study/NCT07969117) | **DHODH 抑制剂 JBZ-001** | 复发/难治 AML | Phase I ｜ 尚未招募 (`NOT_YET_RECRUITING`, 2027-01) ｜ `N = 40` | Alice Mims | 靶向线粒体抗铁死亡防线 DHODH，需关注是否同步诱发白血病细胞释放胞外 GPX4 |
| [`NCT06218524`](https://clinicaltrials.gov/study/NCT06218524) | **氟哌啶醇（DRD2 拮抗剂）+ 替莫唑胺（TMZ）** | 成人复发 GBM | Phase II ｜ 尚未招募 (`NOT_YET_RECRUITING`) ｜ `N = 200` | Southern Medical University, China | 阻断 TMZ 诱导 DRD2 上调以恢复自噬与铁死亡敏感性；而 TCGA 显示 **GBM 中高 ZP3 生存惩罚最显著（$p = 0.000035$）** |
| [`NCT05493800`](https://clinicaltrials.gov/study/NCT05493800) | **MIT-001** 预防 auto-HSCT 口腔黏膜炎 | 淋巴瘤、多发性骨髓瘤 | Phase II ｜ 状态未知 (`UNKNOWN`) ｜ `N = 60` | MitoImmune Therapeutics | 反向抑制正常黏膜铁死亡/坏死，凸显系统调控铁死亡的组织选择性挑战 |

## 五、批判性方法学审视、原文 Limitations 与精读勘误

综合原文 *Limitations of the study*、原作者团队同期 Gold OA 评述（Tang et al., *OncoImmunology* 2026, PMC12885394）、独立同行 Gold OA 评述（Wang et al., *JNCC* 2026, PMC13731671）以及本次逐页全文精读的直接核验，梳理以下 5 项深度批判与客观勘误：

1. **ZP3 偶联 cAMP–ADCY 的跨膜转导机制仍为黑箱（原文 Limitations #1）**：ZP3 是单次跨膜糖蛋白而非经典 7 次跨膜 GPCR，其结合胞外 GPX4 后究竟通过何种共受体（co-receptor）或 $G_s$ 蛋白接头激活腺苷酸环化酶 ADCY，原文尚未阐明；此外，GPX4 在铁死亡期间具体是通过质膜破裂被动外泄还是伴随特定通道/外泌体分选释放，也值得后续深入解析。
2. **ZP3 质膜外侧构象与 PFKFB2 不可磷酸化挽救实验待补强（*JNCC* 同行评述）**：原研究依赖 RNAi/CRISPR 与 Co-IP 确立互作，但临床免疫荧光进行了透膜处理（STAR★Methods 第 e9 页），缺乏非透膜流式/超高分辨成像直接展示活 cDC1 表面 ZP3 的精确拓扑（尤其是结合残基 E378 在人类 ZP3 中靠近跨膜区/前肽切割区）；同时，在 DC 中导入不可磷酸化 PFKFB2 突变体是否足以直接挽救 T 细胞交叉启动仍有待正式功能挽救验证。
3. **代谢检查点悖论：PFKFB2 抑制 vs. HK2 抑制（*OncoImmunology* 原作者评述）**：Guido Kroemer 团队此前发现己糖激酶-2（HK2）抑制剂 ikarugamycin 抑制糖酵解反而**增强** cDC1 驱动的 ICD，而本研究 ZP3–PKA–PFKFB2 抑制糖酵解却**瘫痪** cDC1。原作者推测，阻断糖酵解入口 HK2 可能诱导代偿性磷酸戊糖途径（PPP）或线粒体活化，而 PFKFB2 磷酸化卡住了无法绕过的限速瓶颈——这一节点差异为精准操控 DC 代谢提供了绝佳切入点。
4. **生殖毒性、远端循环因果与临床样本泛化边界（原文 Limitations #2–3 + STAR★Methods）**：本文虽验证了骨髓与脾脏免疫稳态，但**未报道抗 ZP3 长期给药对雌性小鼠卵巢形态、卵泡发育及生育力的毒理评估**；35 例 PDAC 临床队列全为汉族且样本量有限（未按性别分层、未报告 ROC 截断值与独立外部验证队列），循环 GPX4 是否直接作用于远端引流淋巴结 DC 亦待前瞻性多中心队列与药代示踪验证。
5. **逐页全文精读发现的 2 处原文细微笔误（客观记录，供引证避坑）**：
   - **临床分组人数文字颠倒**：正文 Results（p. 1066）与 Figure 7A 图注（p. 1070）及 Figure 7A 散点图实际点数均为 **15 例 G/P 无应答者 vs. 20 例 G/P 应答者**（总计 35 例），但 STAR★Methods 的 Human samples 段落（e7 页）误写为 `20 non-responders and 15 responders`；引用时应以正文和图 7A 实测散点（15 无应答 / 20 应答）为准。
   - **机制模式图酶名笔误与摘要缩写歧义**：正文（p. 1064）明确指出 F-2,6-BP 变构激活的糖酵解限速酶是 **PFKM（PFK-1）**，但 Figure 7E 示意图误将其标为 `PFKFB1`；另外摘要中将 `PRKA` 写作 `protein kinase AMP-activated (PRKA)`，实则正文 Figure 5K 及 STAR★Methods 确凿证实为 **cAMP 依赖性蛋白激酶 PKA（PRKACA/PKAC-α）**，而非能量感受器 AMPK（`PRKAA1/2`）。

## 六、在 2026 年度肿瘤代谢全景中的学术坐标与联动

在 [[2026年度_肿瘤代谢与微环境Top50推荐笔记]] 的年度图谱中，本篇 Top #5 与多篇重磅 *Cell* / *Nature* 共同构筑了**“2026 治疗诱导细胞死亡-免疫代谢双刃剑矩阵”**：

- **与 Top #1（*Cell*, 肝癌氨–Treg 精胺轴）的双璧呼应**：Top #1 揭示抗 PD-1 杀瘤释放的代谢废物“氨”反向武装 Treg；本篇 Top #5 揭示放化疗/铁死亡杀瘤释放的抗氧化酶“GPX4”反向瘫痪 cDC1。两篇 *Cell* 共同确立了 2026 年肿瘤免疫代谢新法则——**“治疗诱导的肿瘤死亡副产物主动筑起继发免疫耐药刹车”**。
- **与 Top #3（*Cell*, 穿孔素–线粒体铁死亡）及 Top #11（*Cell*, 铜死亡–免疫正反馈）的横向对照**：Top #11 证明铜死亡天然触发适应性免疫正反馈闭环，而本篇 Top #5 从分子层面解答了为何铁死亡疫苗效力弱于铜死亡（ES-Cu 70–80% vs. Erastin 10–20%），并证明解除 GPX4–ZP3 刹车即可让铁死亡释放出与铜死亡媲美的免疫原性。
- **与 Top #16（*Cell*, 口服 GPX4 抑制剂 KY0418 清除 CTC）及 Top #13（*Cell*, PSTK 调控硒蛋白组）的临床协同**：随着高生物利用度 GPX4 抑制剂（KY0418）与铁死亡纳米制剂（CNSI-Fe，NCT07433283）迈向临床，本篇 Top #5 提前敲响了“单一抑制 GPX4 酶活诱发胞外 GPX4 免疫逃逸”的警钟，指明了**“铁死亡诱导剂 / 肿瘤靶向 GPX4 PROTAC + 胞外 GPX4 中和抗体（如 3F5G5 人源化）+ 抗 PD-1”**的下一代联合治疗蓝图。

## 七、数据来源与合规引用清单

本全文精读笔记严格遵循科研可复现性与零幻觉规范，所依据的原始论文、同期开放获取评述与官方科学数据库如下：

- **原版精读全文（本地用户 PDF，43 页）**：Liu J, Cai X, Lin J, Zhang Z, Zhou Q, Zhang X, Ma L, Miao Y, Zhang R, Yu C, Yang Y, Xie Y, Kang R, Klionsky DJ, Liu P, Kroemer G, Tang D, Wang J. *Extracellular GPX4 impairs antitumor immunity via dendritic ZP3 receptors.* Cell. 2026;189(4):1056–1073.e24. [PubMed](https://pubmed.ncbi.nlm.nih.gov/41494530/) ｜ [DOI](https://doi.org/10.1016/j.cell.2025.12.002) ｜ [OpenAlex](https://openalex.org/W7118190624)。公开原始数据集：Mendeley Data [蛋白组 `10.17632/k6zwycmnzb.1`](https://doi.org/10.17632/k6zwycmnzb.1) 与 [原始 WB `10.17632/r6r8hh57m7.1`](https://doi.org/10.17632/r6r8hh57m7.1)。PubMed 遵守 [NCBI 免责声明](https://pubmed.ncbi.nlm.nih.gov/disclaimer/)；OpenAlex 遵守 [OpenAlex 条款](https://help.openalex.org/)。
- **同期合法 Gold OA 评述（PMC S3）**：1）原作者团队 Author's View：Tang D, Kang R, Liu P, Kroemer G. *Enhancing immunogenic cell death by targeting the GPX4-ZP3 immune checkpoint.* OncoImmunology. 2026;15(1):2624244. [PubMed](https://pubmed.ncbi.nlm.nih.gov/41639774/) ｜ [DOI](https://doi.org/10.1080/2162402X.2026.2624244)（PMCID: `PMC12885394`, CC BY-NC）；2）独立同行评述：Wang X, Wang D, Zhu H. *Moonlighting function of extracellular GPX4 on immunogenicity of ferroptosis.* J Natl Cancer Cent. 2026;6:453–454. [DOI](https://doi.org/10.1016/j.jncc.2026.06.005)（PMCID: `PMC13731671`, CC BY-NC-ND）。
- **蛋白质数据库（UniProtKB）**：经官方 `uniprot_tools.py` 检索 `P36969` (GPX4)、`P21754` (ZP3)、`P17612` (PRKACA)、`O60825` (PFKFB2)，详见 [UniProt License](https://www.uniprot.org/help/license)。
- **小分子化学数据库（PubChem）**：经官方 `pubchem_api.py` 检索 CID `6076` (cyclic AMP) 与 CID `124886` (glutathione)，详见 [PubChem Citation Guidelines](https://pubchem.ncbi.nlm.nih.gov/docs/citation-guidelines)。
- **靶点成药性与安全数据库（Open Targets Platform）**：经官方 `query_opentargets.py` 检索 `ENSG00000167468` (GPX4)、`ENSG00000188372` (ZP3)、`ENSG00000072062` (PRKACA)，详见 [Open Targets Licence](https://platform-docs.opentargets.org/licence)。
- **临床试验注册库（ClinicalTrials.gov API v2）**：经官方 `clinical_trials_api.py` 检索 `ferroptosis` 与 `cancer`/`Neoplasms`（2026-12-16），代表项 `NCT07433283`、`NCT06048367`、`NCT07969117`、`NCT06218524`、`NCT05493800`，详见 [ClinicalTrials.gov](https://clinicaltrials.gov/)。
