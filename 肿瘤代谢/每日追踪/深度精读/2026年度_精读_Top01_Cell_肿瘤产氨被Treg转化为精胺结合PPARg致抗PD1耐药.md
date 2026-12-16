---
title: "2026年度 Top #1 深度精读｜Cell：肿瘤产氨被 Treg 转化为精胺并结合 PPARγ 驱动 OXPHOS 与抗 PD-1 耐药"
date: 2026-12-16
publish_date: 2025-12-24
issue_date: 2026-01-22
type: deep-read
rank: 1
journal: "Cell"
volume_issue: "189(2), 418-434.e11"
pmid: "41448182"
doi: "10.1016/j.cell.2025.11.034"
pdb_id: "9MAH"
citations_2026: 62
fulltext_status: "open_access_hybrid_ccby_fulltext_processed"
fulltext_source: "FreiDok plus (CC BY 4.0 Hybrid OA, 42 pages, 15 figures, 8 tables)"
source_digest: "[[2026年度_肿瘤代谢与微环境Top50推荐笔记]]"
zotero-key: WYWCFUCK
zotero_uri: "zotero://select/library/items/WYWCFUCK"
tags:
  - "肿瘤代谢/每日追踪"
  - "肿瘤代谢/免疫代谢与微环境"
  - "肿瘤代谢/氨基酸与一碳代谢"
  - "肿瘤代谢/线粒体与氧化还原"
  - "肿瘤代谢/系统代谢与临床转化"
  - "肿瘤微环境/空间组学"
  - "实验证据/体内模型"
  - "实验证据/临床队列"
  - "实验证据/同位素示踪"
  - "实验证据/代谢组与空间技术"
---

# 2026年度 Top #1 深度精读｜肿瘤产氨被 Treg 转化为精胺并结合 PPARγ 驱动 OXPHOS 与抗 PD-1 耐药

> [!abstract] 文献档案与全文精读速览
> **英文原题**：Tumor-produced ammonia is metabolized by regulatory T cells to further impede anti-tumor immunity
> **期刊与卷期**：*Cell*, Vol. 189, Issue 2, pp. 418–434.e11（在线发表：2025-12-24；正式出刊：2026-01-22；2026 OpenAlex 被引：**62**）
> **作者与单位**：古鉴（Jian Gu，第一作者兼共同通讯）、李彧（Yu Li，共一）、陈秋阳（Qiuyang Chen，共一）、宋子延（Ziyan Song，共一）、钱去非（Qufei Qian，共一）等 16 位作者；德国弗莱堡大学医学中心 Robert Zeiser 参与；**吕凌（Ling Lu，Lead Contact，南京医科大学第一附属医院肝胆中心 / 徐州医科大学附属医院江苏省器官移植与移植免疫重点实验室）**
> **标识符与开放获取**：PMID [`41448182`](https://pubmed.ncbi.nlm.nih.gov/41448182/) ｜ DOI [`10.1016/j.cell.2025.11.034`](https://doi.org/10.1016/j.cell.2025.11.034) ｜ PDB [`9MAH`](https://www.ebi.ac.uk/pdbe/entry/pdb/9mah) ｜ CC BY 4.0 混合开放获取（通过 `paper-finder` 合规自弗莱堡大学机构库 [FreiDok plus](https://freidok.uni-freiburg.de/data/275480) 获取 42 页完整 PDF，并经 `paper-processing` 全文拆解）
> **Zotero 文献与 PDF**：[在 Zotero 中打开并阅读 PDF](zotero://select/library/items/WYWCFUCK)（Item Key: `WYWCFUCK` ｜ PDF 附件: `VMS85HFN` ｜ Zotero 关联笔记: `USUPK2T5` ｜ 合集: `4. 肿瘤微环境（TME）与肿瘤免疫代谢`）
> **知识库导航**：[[2026年度_肿瘤代谢与微环境Top50推荐笔记]] ｜ [[00_肿瘤代谢文献全景导航_MOC]]

## Graphical Abstract 与核心突破一览

本研究直击肿瘤免疫代谢领域一个长期悬而未决的核心难题：为什么在恶劣的[[肿瘤微环境|Tumor Microenvironment (TME)]]中，效应 $\text{CD8}^+$ 与 $\text{CD4}^+$ T 细胞会因代谢毒物而凋亡或耗竭，而[[调节性T细胞|Regulatory T Cells (Tregs)]]却能逆势富集并持续放大免疫抑制功能？作者在人类肝细胞癌（HCC）中构建了空间转录组与[[空间代谢组学|Spatial Metabolomics]]的像素级对齐图谱，⭐ ==首次揭示肿瘤局部“高谷氨酰胺分解 + 低尿素循环”所积累的氨（$\text{NH}_3/\text{NH}_4^+$）并非单纯的代谢废物，而是驱动 Treg 选择性存活与功能增益的双重信号分子==：一方面，氨像分子桥一样将 SRC3 与 STAT3 锚定（亲和力提升约 6 倍），不依赖 Tyr705 磷酸化即激活 `ASL` 转录并启动[[尿素循环|Urea Cycle]]完成氨解毒；另一方面，尿素循环中间产物鸟氨酸分流进入[[多胺代谢|Polyamine Metabolism]]，在 `FOXP3` 直接转录激活的精胺合酶（`SMS`）催化下生成内源性精胺（Spermine），直接结合核受体 `PPARγ`（关键位点 `Glu319`/`Ser370`/`Glu371`），全面上调线粒体呼吸链复合物 I–V 亚基并增强[[氧化磷酸化|OXPHOS]]。更具临床震撼力的是，⭐ ==抗 PD-1 治疗诱导的肿瘤细胞凋亡会经由谷氨酸脱氢酶（`GLUD1`）介导的联合脱氨基（Transdeamination）暴发式释放氨（患者肿瘤氨浓度飙升超 15 倍），形成“杀瘤产氨 → 强化 Treg → 免疫治疗继发耐药”的负反馈闭环==，而靶向 `GLUD1`（小分子抑制剂 R162）而非 `GLS1`（CB839）可有效打破该耐药闭环。

![[assets/Annual2026_Top01_GA.png]]

## 全局机制通路图

下面通过 Mermaid 通路图梳理本研究从肿瘤微环境氨积累、Treg 双轨氨代谢重编程（解毒轴 + 供能轴）到抗 PD-1 继发耐药与靶向逆转的完整分子因果链。

```mermaid
flowchart TD
    TME["肿瘤微环境: 高谷氨酰胺分解 (GLS1) + 低尿素循环"] --> NH3["局部氨 (NH3/NH4+) 显著蓄积"]
    PD1["抗 PD-1 诱导肿瘤细胞凋亡"] --> GLUD["联合脱氨基激活: 谷氨酸经 GLUD1 生成 α-KG + 氨"]
    GLUD -->|"氨暴发释放 (3.70-6.46 mM)"| NH3
    R162["GLUD1 抑制剂 R162 (优于 GLS1 抑制剂 CB839)"] -.->|"阻断凋亡后产氨"| GLUD

    NH3 -->|"诱导溶酶体/线粒体损伤与 Caspase-3 剪切"| EFF["CD8+ / CD4+ 效应 T 细胞凋亡与增殖受抑"]
    NH3 -->|"胞内氢键桥接 SRC3-STAT3 (KD = 16.08 nM, 提升~6倍)"| ASL["Treg 特异性上调 ASL 与尿素循环解毒"]
    ASL -->|"维持胞浆/溶酶体 pH 稳态与存活"| SURV["Treg 抵抗氨诱导凋亡 (5 mM NH4Cl 耐受)"]
    ASL -->|"中间产物鸟氨酸分流"| POLY["多胺代谢: 鸟氨酸 -> 腐胺 -> 亚精胺"]

    FOXP3["Treg 主控转录因子 FOXP3 (结合 SMS 启动子 Region 2 & 5)"] --> SMS["精胺合酶 SMS 特异性高表达"]
    POLY --> SMS
    SMS --> SPM["内源性精胺 (Spermine, 胞外无法跨膜进入)"]
    SPM -->|"直接结合 PPARγ LBD (Glu319 / Ser370 / Glu371, MST KD=11.56 μM)"| PPARG["PPARγ 转录激活线粒体复合物 I-V (NDUFA1/NDUFC1/SDHC/UQCRQ/COX5B/ATP1B1 等)"]
    PPARG --> OXPHOS["Treg 线粒体 OXPHOS / ATP / 膜电位 TMRM 显著增强"]
    OXPHOS -->|"正反馈稳定 FOXP3 表达与 CTLA-4/PD-1"| RESIST["Treg 免疫抑制增强 -> 抗 PD-1 治疗继发耐药"]
```

## 逐图深度拆解与核心实验证据

### 1. 空间多组学锁定“高谷氨酰胺分解 / 低尿素循环”氨生态位（Figure 1 & Figure S1）

作者收集了 6 例初治人类 HCC 患者的手术配对冰冻切片（每例均含肿瘤区与癌旁正常肝组织，年龄 50–89 岁，4 男 2 女，详细临床分期见原文 Table S1），在连续 10 μm 切片上分别实施 **10× Visium CytAssist 空间转录组** 与 **AFADESI-MSI 空间代谢组（50 μm 空间分辨率，正负离子双模式 m/z 70–1000）**，通过统一空间坐标转换将代谢像素点离子强度聚合映射到转录组 Spot，再结合 Harmony 去批次与 WNN（Weighted Nearest Neighbor）加权聚类识别出 `CD4Tem`、`CD4Tn`、`CD8CTL`、`CD8Tex`、`CD8Tn` 与 `Tregs` 六大 T 细胞富集亚区。

关键定量发现包括：第一，与常驻于癌旁或肿瘤边缘的其他 T 细胞不同，Tregs 显著扩张于肿瘤核心内部，且 KEGG 能量代谢富集显示 **谷氨酰胺/谷氨酸代谢（Alanine, aspartate and glutamate metabolism）是肿瘤区 Treg 富集亚区区别于正常肝区的最显著特征**（而非单纯糖酵解或脂肪酸氧化）；第二，在 C57BL/6 小鼠原位 Hep-53.4 肝癌模型（第 1、2、3 周动态追踪）中，随肿瘤进展，高谷氨酰胺分解亚区与 $\text{FOXP3}^+$ Treg 浸润同步共定位扩增；第三，作者敏锐地注意到一个看似矛盾的队列异质性——在 6 例患者 Top 20 高谷氨酰胺分解 Spot 中，患者 1、2、5、6 的 Treg 占比高达 **42.86%、33.33%、30.39% 和 99.19%**，而患者 3、4 仅占 **10.16% 和 11.46%**。排除临床分期、染色体拷贝数变异（inferCNV）与其他免疫细胞干扰后，作者发现患者 3、4 肿瘤区同时保留了较高的**尿素循环活性**及更低的组织氨浓度。因此，**仅“谷氨酰胺分解 / 尿素循环比值（Glutaminolysis/Urea cycle ratio）”而非任一单一通路，在全部 6 例患者中均与 `FOXP3` 表达（$R = 0.057\text{–}0.28$，$P \le 0.035$）及 Treg 功能 GSVA 评分（$R = 0.06\text{–}0.12$，$P \le 0.036$）呈稳定正相关**。

因果验证层面：瘤内直接注射 5 mM 或 10 mM $\text{NH}_4\text{Cl}$ 显著升高瘤内氨含量、Treg 比例并加速皮下 Hep-53.4 肿瘤生长；在病毒性肝炎、MASLD 肝组织及对应病因 HCC 患者中，肝内氨与 Treg 浸润呈现阶梯式递增；在高压尾静脉注射诱导（HTVI-HCC，Akt+Myc）、MASH-HCC 以及结直肠癌（MC38）与肺癌（Lewis）模型中，谷氨酰胺拮抗剂 **DRP-104**（0.5 mg/kg/d）均同步降低瘤内氨浓度、削减 Treg 浸润并抑制肿瘤进展；且在人类肺腺癌（LUAD, $n=10$）与结肠腺癌（COAD, $n=10$）临床组织中同样验证了 GLS1 高表达区 Treg 聚集及组织氨与 Treg 比例的强正相关，证明该机制具有跨癌种普适性。

> [!example]- 点击展开 Figure 1 高清原图（人类 HCC 空间转录组与 AFADESI-MSI 空间代谢组联合解析）
> ![[assets/Annual2026_Top01_Fig1.png]]

### 2. Treg 特异性抵抗瘤内生理浓度氨诱导的凋亡（Figure 2 & Figure S2）

为验证氨是否直接筛选 Treg，作者从健康人外周血 PBMC 分选 Treg（$\text{CD4}^+\text{CD25}^+\text{CD127}^-$）、$\text{CD8}^+$ T 与 $\text{CD4}^+$ 常规 T 细胞，在严格校正培养基 pH 条件下暴露于梯度浓度 $\text{NH}_4\text{Cl}$（0、5、10、20 mM）。

核心结果清晰划出一条**浓度阈值与细胞命运分界线**：在模拟瘤内水平的 **5 mM $\text{NH}_4\text{Cl}$** 下，$\text{CD8}^+$ 与 $\text{CD4}^+$ 效应 T 细胞增殖大幅受抑、Annexin $\text{V}^+$ 凋亡率与 Cleaved Caspase-3 显著上升，而 **Treg 细胞数与凋亡率完全不受影响（NS）**，且维持正常的胞浆 pH（BCECF-AM 检测）、低胞内氨水平以及完整的溶酶体（LysoSensor 测定）与线粒体稳态（低 MitoSOX ROS）；直至 10–20 mM 极高浓度时 Treg 才失去耐受。更为关键的是，5 mM $\text{NH}_4\text{Cl}$ 处理 3 天使人类 Treg 的 **FOXP3 MFI 近乎翻倍（4,671 升至 8,710，$P < 0.0001$）**，显著上调 PD-1 与 CTLA-4，并在 CFSE 共培养抑制实验中全方位增强对 $\text{CD8}^+$ T 细胞增殖的抑制（例如 CD8:Treg = 1:1 时，分裂细胞比例由 44.9% 降至 33.1%，$P < 0.0001$）。作者还通过无 pH 校正（pH 7.0）vs 校正至 pH 7.3 以及单纯 HCl 调酸对照（pH 7.0 / 6.8），严密排除了胞外酸碱度变化造成的混杂效应。

体内实验进一步提供强力佐证：给予 25% 乙酸铵高氨饮食（Ammonia Diet, AD）1 个月使小鼠血清氨由 ~25 $\mu\text{mol/L}$ 升至 ~160 $\mu\text{mol/L}$（$P < 0.0001$），在 `Rag1-/-` 过继转移模型与 `Foxp3-GFP` 免疫健全鼠中均显著提高脾脏及外周血 Treg 比例与绝对数，同时诱发 $\text{CD8}^+$（凋亡率升至 ~40%）与 $\text{CD4}^+$ T 细胞（~27%）大量凋亡；而每日腹腔注射临床降氨药物**鸟氨酸（Ornithine, 100–200 $\mu\text{mol/kg}$）**可在不影响基线 T 细胞的前提下将血氨拉回正常，并完全逆转效应 T 细胞凋亡与 Treg 异常扩增。

> [!example]- 点击展开 Figure 2 高清原图（氨选择性杀伤效应 T 细胞并增强 Treg 免疫抑制功能）
> ![[assets/Annual2026_Top01_Fig2.png]]

### 3. 氨经 SRC3–STAT3 氢键桥接激活 `ASL` 转录与尿素循环解毒（Figure 3 & Figure S3）

为什么唯独 Treg 能耐受 5 mM 氨？作者首先直接测定临床 HCC 肿瘤组织分选的 T 细胞亚群代谢物：相比肿瘤浸润 $\text{CD8}^+$（~1.15 ng/μg 蛋白）和 $\text{CD4}^+$ T 细胞，**Treg 胞内氨浓度显著更低（~0.4 ng/μg 蛋白，$P < 0.0001$）**，而全部尿素循环中间产物——氨基甲酰磷酸（CP）、鸟氨酸（Orn）、瓜氨酸（Cit）、精氨琥珀酸（Arg-succ）、精氨酸（Arg）及尿素（Urea）——均高出 2–4 倍。利用 **1 mM $^{15}\text{N-NH}_4\text{Cl}$ 24 小时[[同位素示踪|Isotopologue Tracing]]**（LC-MS/MS）直接证实，Treg 将外源 $^{15}\text{N}$ 掺入 `CP m+1`、`Cit m+1`、`Arg-succ m+1`、`Arg m+1` 和 `Urea m+1` 的通量显著高于效应 T 细胞（均 $P \le 0.0139$）。

基因表达溯源（重分析人 HCC 单细胞数据集 `GSE149614` 与外周血 `HRA001748`）发现，肿瘤浸润 Treg 特异性高表达尿素循环关键裂解酶**精氨琥珀酸裂解酶（`ASL`）**，而外周血 Treg 并无基础优势，提示 `ASL` 属于“氨诱导型”适应基因。体外 5 mM $\text{NH}_4\text{Cl}$ 与体内高氨饮食均仅在 Treg 中诱导 `ASL` mRNA 飙升约 3.8 倍（$P < 0.0001$）及蛋白上调，对 $\text{CD8}^+$ 与 $\text{CD4}^+$ T 细胞无此诱导。遗传学验证中，无论人类 Treg 的 `shASL` 敲低还是 `Asl^fl/fl Foxp3^YFP-Cre` 条件敲除小鼠，均导致 Treg 胞内氨蓄积（0.5 升至 1.15 ng/μg 蛋白）、上游 CP/Cit/Arg-succ 堆积而下游 Orn/Arg/Urea 枯竭，使 Treg 彻底丧失抗氨凋亡能力（Annexin $\text{V}^+$ 从 ~20% 升至 ~42%），并在体内显著削减瘤内 Treg、抑制 Hep-53.4 肿瘤进展并**显著增敏抗 PD-1 治疗**。

本节最精妙的分子生物学发现在于上游“氨感知”机制（Figure S3N–AE）：结合转录组、JASPAR 启动子预测与 `STAT3` 抑制剂（AZD9150）/ 敲低实验，作者锁定 `STAT3` 为 Treg 特异性驱动 `ASL` 转录（依赖启动子 Motif 1: 263–271 `GTAGACA`）的因子，但令人意外的是 **$\text{NH}_4\text{Cl}$ 既不增加 STAT3 Tyr705 磷酸化，也不增加 STAT3 核转位**。通过 STAT3 IP-MS 质谱筛选，作者发现类固醇受体共激活因子 **`SRC3`（`NCOA3`）** 在氨刺激下与 STAT3 结合剧增，且跨三个 HCC 单细胞队列（`GSE151530`、`GSE156625`、`GSE189903`）显示 `SRC3` 选择性富集于肿瘤 Treg 并与 `ASL` 呈显著正相关（MAGIC 插补后 Pearson $r = 0.51, P = 2.2 \times 10^{-16}$）。结构模拟与表面等离子共振（**SPR**）证明，铵离子通过四个酸性残基界面（SRC3 `Asp272`/`Asp281`/`Glu597`/`Glu733` 与 STAT3 `Glu753`/`Glu742`/`Asp187`/`Glu204`）形成多点氢键网络，**将 SRC3–STAT3 结合亲和力提高约 6 倍（20 mM $\text{NH}_4\text{Cl}$ 下 $K_D = 1.608 \times 10^{-8}\ \text{M}$）**；将上述 4 个 SRC3 酸性残基突变为丙氨酸后，完全消除氨诱导的核内 SRC3–STAT3 互作、`ASL` 转录与 Treg 抗凋亡能力。

> [!example]- 点击展开 Figure 3 高清原图（$^{15}\text{N}$ 同位素示踪与 Treg 特异性 ASL/尿素循环氨解毒机制）
> ![[assets/Annual2026_Top01_Fig3.png]]

### 4. `FOXP3` 直接转录激活 `SMS`，将氨导流为精胺以驱动 Treg OXPHOS（Figure 4 & Figure S4）

仅靠 `ASL` 解毒足以解释 Treg 存活，却不足以解释氨为何大幅提升 Treg 的免疫抑制活性：`shASL` 仅部分降低氨诱导的耗氧率（OCR），且在 $\text{CD8}^+$ T 细胞中过表达 `ASL` 并不能恢复其 OXPHOS。作者对 5 mM $\text{NH}_4\text{Cl}$ 处理 3 天的人类 Treg 进行 RNA-seq，KEGG 富集排名第一的正是**氧化磷酸化（Oxidative phosphorylation）**，线粒体呼吸链复合物 I–V 基因全面上调；Seahorse XF96 代谢分析、透射电镜与功能检测同步证实，5 mM $\text{NH}_4\text{Cl}$ 显著提升 Treg 最大呼吸能力（Maximal OCR 由 ~210 升至 ~300 pmol/min，$P < 0.0001$）、细胞总 ATP（0.30 升至 0.55 $\mu\text{mol/mg}$ 蛋白，$P < 0.0001$）及线粒体膜电位（TMRM MFI 由 14,693 升至 21,541，$P < 0.0001$），而 $\text{CD8}^+$ 和 $\text{CD4}^+$ T 细胞则呈现线粒体肿胀嵴破坏和 OCR 塌陷。进一步通过 RNA-seq、核糖体印迹测序（**Ribo-seq**）与定量修饰组学，作者证明氨经由 OXPHOS 能量增益在转录、翻译效率（TE）及翻译后修饰（Kac/Kcr/Ksu/Ub/O-GlcNAc/ArgMe）多维度稳定 `FOXP3` 并上调 CTLA-4、PD-1、TGF-$\beta$1、ICOS、TIGIT 与 CD39，且该效应可被 ATP 合酶抑制剂寡霉素（Oligomycin, 50 ng/mL）显著削弱。

为了寻找连接尿素循环与 OXPHOS 的缺失一环，作者排查了氨下游代谢网络，发现无论在人 HCC 肿瘤还是外周血单细胞数据中，Treg 均特异性高表达**精胺合酶（`SMS`）**；临床 HCC 组织代谢组显示，虽然腐胺（PUT）和亚精胺（SPD）在三类 T 细胞中无显著差异，但**精胺（Spermine, SPM）在 Treg 中特异性富集（~47 ng/mg 蛋白，远高于 $\text{CD8}^+$ 的 ~19 和 $\text{CD4}^+$ 的 ~15 ng/mg 蛋白，$P < 0.0001$）**。补充 1 mM 鸟氨酸可直接提升 Treg 胞内 SPD 与 SPM，打通“尿素循环鸟氨酸 → 多胺合成”通路；而 `shSMS` 敲低完全废除氨诱导的 Treg SPM 积累、线粒体结构维持、OXPHOS 增强及对 $\text{CD8}^+$ T 细胞的免疫抑制能力。启动子缺失突变、双荧光素酶报告基因、ChIP-qPCR 与凝胶迁移实验（EMSA）共同确证，Treg 谱系主控因子 **`FOXP3` 直接结合 `SMS` 启动子的 Region 2 和 Region 5 并激活其转录**，完美解答了该代谢增益轴的 Treg 谱系特异性。

> [!example]- 点击展开 Figure 4 高清原图（FOXP3-SMS-精胺轴驱动氨诱导的 Treg 线粒体 OXPHOS 增强）
> ![[assets/Annual2026_Top01_Fig4.png]]

### 5. 化学蛋白质组学（AfBPP）锁定核受体 `PPARγ` 为内源精胺的直接靶点（Figure 5 & Figure S5）

一个精妙的实验细节凸显了本工作的严谨性：向培养基直接添加 5–20 $\mu\text{M}$ 外源精胺既不提升 `FOXP3` 也不增加 Treg OCR，Cy5-SPM 荧光示踪证实**外源精胺无法有效跨膜进入完整 Treg**。因此，作者在 `shSMS` Treg 中分别回补能入胞的前体亚精胺（SPD）或精胺（SPM），证明只有当胞内 SPD 被 `SMS` 转化为内源精胺时才能驱动 OXPHOS；反之，过表达精胺降解限速酶 `SAT1`（增加 $N^1$-乙酰精胺输出、耗竭内源精胺）则显著压低氨诱导的 OCR，彻底锁死“内源精胺”为核心效应代谢物。

为捕捉内源精胺的直接结合蛋白，作者合成了带重氮丙啶光交联基团与炔基点击化学手柄的精胺探针 **`SPM-DA`**，利用**基于亲和力的蛋白质组学（AfBPP）**在 Treg 裂解液中进行 UV 光交联、TAMRA/生物素点击标记及 20 倍过量未标记精胺竞争拉下。将 AfBPP 直接结合与竞争交集的 **6 个候选蛋白**（`PPARγ`、`SLC25A22`、`PSBM1`、`NUP133`、`ATP5FB1`、`HLA-A`）、基于精胺结构的反向靶标预测 Top 10（Target Fishing）以及氨处理 Treg 差异基因上游预测的 10 个转录因子三路取交集，**唯一重叠的靶点正是核受体 `PPARγ`**。虽然 $\text{NH}_4\text{Cl}$ 不改变 PPARγ 总蛋白表达水平，但人 Treg `shPPARγ` 与小鼠 `Pparγ^fl/fl Foxp3^YFP-Cre` 条件敲除均彻底阻断了氨诱导的线粒体形态改善、OXPHOS 跃升、体外免疫抑制增强以及高氨饮食下的体内促瘤与 Treg 聚集效应。

> [!example]- 点击展开 Figure 5 高清原图（SPM-DA 光交联探针与三路交集鉴定 PPARγ 为内源精胺直接靶标）
> ![[assets/Annual2026_Top01_Fig5.png]]

### 6. 生物物理与 X 射线晶体学（PDB `9MAH`）确证精胺–PPARγ 结合位点及呼吸链转录程序（Figure 6 & Figure S6）

作者运用四重正交生物物理手段验证精胺与重组人 `PPARγ` 的直接互作：**微量热泳动（MST）**测得 $K_D = 11.557 \pm 3.075\ \mu\text{M}$，**等温滴定量热法（ITC）**测得 $K_D = 5.21\ \mu\text{M}$，同时 **CETSA**（60–85°C 热稳定性提升）与 **DARTS**（Pronase 蛋白酶抗降解增强）进一步确证了物理结合。

在结构解析中，作者如实记录了关键技术挑战：由于天然精胺分子呈高度柔性的长链结构，将其浸泡于 PPARγ LBD（`P234–Y505`）apo 晶体中未能直接分辨完整配体电子密度；结合 SMINA 分子对接预测精胺与亲水残基 **`Glu319`、`Ser370`、`Glu371`** 形成静电互补与氢键（周围疏水口袋含 `Ile309`、`Val367`、`Leu381`），作者设计并合成了在 N1 位引入刚性苯环、保留关键 $N$-(3-氨丙基)-$N$-甲胺氢键模块的**精胺类似物（PDB 配体码 `A1ENO`：$N'$-methyl-$N'$-phenyl-propane-1,3-diamine，MW = 164.25 Da）**，最终在同步辐射光源成功解析 **PPARγ–精胺类似物共晶结构（PDB `9MAH`；PDBe 收录 SPring-8 BL45XU 2.10 Å 数据，$R_{\text{work}}/R_{\text{free}} = 0.1845/0.2336$；STAR Methods 亦报告 SSRF 2.25 Å 精修数据，$R_{\text{work}}/R_{\text{free}} = 17.11\%/23.26\%$）**，以 $1.0\,\sigma$ $2F_o\text{-}F_c$ 电子密度图直接证实该配体与 `Glu319`、`Ser370`、`Glu371` 形成静电互补与氢键相互作用。

随后的定点突变验证堪称“教科书级闭环”：构建 **`PPARγ-MUT`（E319A/S370A/E371A 三突变体）**后，MST 亲和力暴跌约 78 倍（$K_D = 904.02 \pm 643.2\ \mu\text{M}$），ITC、CETSA 与 DARTS 结合信号完全消失；利用 CRISPR-Cas9 + Cre-loxP 构建的 `Pparγ^(E319A/S370A/E371A) Foxp3^YFP-Cre` 点突变小鼠中，Treg 对 5 mM $\text{NH}_4\text{Cl}$ 刺激不再呈现 OCR、ATP、TMRM 或免疫抑制功能增强。进一步整合 JASPAR、RNA-seq 与 **PPARγ CUT&Tag**，锁定 26 个直接靶基因，涵盖线粒体呼吸链全部五大复合物的关键亚基——复合物 I（`NDUFA1`、`NDUFC1`）、复合物 II（`SDHAF1`、`SDHC`）、复合物 III（`UQCRQ`、`UQCRH`）、复合物 IV（`COX6C`、`COX5B`）及复合物 V（`ATP1B1`、`ATP1B3`），并以 `NDUFC1` 启动子（PPARγ DNA 结合域 `Arg161`/`Tyr150`/`Lys132` 结合靶序列）经双荧光素酶与 ChIP-qPCR 完成转录机制确证。头对头体内对比还表明，敲除 `Asl`（切断生存解毒底盘）对缩小肿瘤、降氨与减 Treg 的幅度大于单敲除 `Pparγ`（切断功能增益轴），说明“先活下来（ASL）、再强起来（SMS–Spermine–PPARγ）”存在清晰的功能层级；跨癌种单细胞队列（LUAD `GSE189357`、COAD `GSE166555`、胆管癌 CCA `HRA002645`）均重现了 GLS 高表达肿瘤中 Treg 同步高表达 `ASL`/`PPARG` 与高 OXPHOS/免疫抑制评分的保守表型。

> [!example]- 点击展开 Figure 6 高清原图（MST/ITC/CETSA/DARTS、结合口袋结构与 E319A/S370A/E371A 突变验证）
> ![[assets/Annual2026_Top01_Fig6.png]]

### 7. 临床转化重磅：抗 PD-1 诱导的肿瘤凋亡借 `GLUD1` 联合脱氨基产氨驱动继发耐药（Figure 7 & Figure S7）

前六幅图已足够奠定顶刊机制高度，而 Figure 7 将该研究推向临床转化新高度。作者分析了接受 **4 周期抗 PD-1 转化治疗后行肝切除术的临床 HCC 患者样本（$n=5$）** 对比未接受抗 PD-1 治疗的 HCC 患者（$n=5$），惊人地发现：伴随 TUNEL 阳性肿瘤细胞凋亡大增，**抗 PD-1 治疗组肿瘤组织氨浓度暴增至 3.70–6.46 mM（5 例实测值：`3.6986`、`3.9237`、`4.2931`、`5.3312`、`6.4597 mM`），较未治疗组（`0.1759–0.3565 mM`）飙升逾 15 倍！** 与此同时，瘤内 $\text{FOXP3}^+$ Treg 比例从 8.43%–13.4% 近乎翻倍至 **19.6%–26.2%**。

关键机制转折在于：**凋亡肿瘤细胞产氨的来源并非经典谷氨酰胺分解，而是联合脱氨基（Transdeamination）！** 在 10 株横跨肝癌、肺癌、结肠癌与黑色素瘤的细胞系中，无论用 5-氟尿嘧啶（5-FU, 5 $\mu\text{M}$）、抗 Fas 抗体还是 TNF-$\alpha$+SM-164（凋亡/坏死性凋亡）诱导死亡，上清氨均显著上升；靶向氨基酸代谢组在体外凋亡上清与临床抗 PD-1 治疗组织中一致检测到**谷氨酸脱氢酶（`GLUD1`）介导的谷氨酸 → $\alpha\text{-KG}$ + $\text{NH}_3$ 通路（联合脱氨基）剧烈激活**（$\alpha\text{-KG}$、丙酮酸、苯丙酮酸升高）。用无谷氨酰胺培养基或 `GLS1` 抑制剂 **CB839（1 $\mu\text{M}$）** 均无法阻止凋亡产氨，而 **`GLUD1` 特异性抑制剂 R162（20 $\mu\text{M}$）** 则强力阻断凋亡氨释放。

动物疗效对比给出极具指导意义的临床策略：在 Hep-53.4 皮下瘤中，单用抗 PD-1 在第 9 天初步抑瘤，但第 18 天出现明显耐药反弹并伴随瘤内氨、$\alpha\text{-KG}$ 与 Treg 剧增；**联用 CB839（GLS1i）未能逆转抗 PD-1 耐药或降低瘤内氨（NS），而联用 R162（GLUD1i）则显著压低瘤内氨、$\alpha\text{-KG}$ 与 Treg 比例，彻底遏制耐药反弹（$P < 0.0001$）**。在原位 Hep-53.4-Luc、HTVI-HCC 及 MASH-HCC 三个更贴近临床的肝癌模型中，R162 + 抗 PD-1 均实现最强抑瘤，并同步提高瘤内 $\text{CD8}^+$ T 细胞比例、IFN-$\gamma$/GZMB 分泌与 $\text{Ki67}^+$ 增殖、降低其凋亡；跨模型汇总显示联用使抗肿瘤疗效提升 **33.1% ± 3.5% 至 63.2% ± 5.4%**（Table S3），且在免疫“热”肿瘤（如 OT-1 识别的 MC38-OVA / B16-OVA）中增效尤为突出。

> [!example]- 点击展开 Figure 7 高清原图（临床抗 PD-1 治疗 HCC 组织氨暴发、联合脱氨基解析及 R162 逆转耐药）
> ![[assets/Annual2026_Top01_Fig7.png]]

## Science 插件多学科交叉核查（UniProt / PubChem / PDB / Open Targets / ClinicalTrials）

本节严格调用已安装的官方 Science 插件工具（`uniprot-database`、`pubchem-database`、`opentargets-database`、`clinical-trials-database`）并结合 PDBe 晶体数据库对本研究的核心蛋白靶点、关键代谢物及临床转化格局进行独立核查（数据库使用条款参见 [UniProt License](https://www.uniprot.org/help/license)、[PubChem Citation Guidelines](https://pubchem.ncbi.nlm.nih.gov/docs/citation-guidelines)、[Open Targets Licence](https://platform-docs.opentargets.org/licence) 与 [ClinicalTrials.gov](https://clinicaltrials.gov/)）。

### 1. 核心蛋白靶点注释与成药性评估（UniProt + Open Targets Platform）

下表整合了人类 Reviewed（Swiss-Prot）UniProtKB 条目及 Open Targets `get-target-druggability` 评估结果，用于判别直接靶向 Treg 代谢酶/核受体 vs 上游降氨的临床转化可行性与安全性窗口。

| 基因符号 | UniProt Accession / 长度 | Ensembl Gene ID | 亚细胞定位（UniProt / GO CC） | PDB 结构数 | 核心 Reactome 通路与催化/分子功能 | Open Targets 成药性（Tractability）与遗传约束（LoF o/e） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`ASL`** | [`P04424`](https://www.uniprot.org/uniprotkb/P04424)（464 aa） | `ENSG00000126522` | 胞质/胞浆（GO: `cytoplasm`, `cytosol`, `extracellular exosome`） | 2（`1AOS`, `1K62`） | `R-HSA-70635`（尿素循环）、`R-HSA-9956529`（精氨琥珀酸尿症）；EC 4.3.2.1，可逆裂解 L-精氨琥珀酸为延胡索酸 + L-精氨酸 | **SM**：仅中等质量口袋（Med-Quality Pocket），无已上市/临床配体；**PR**：含泛素化与半衰期数据；LoF `o/e = 0.738`；安全负债 0 条（但全身抑制有诱发高氨血症/尿素循环障碍风险） |
| **`SMS`** | [`P52788`](https://www.uniprot.org/uniprotkb/P52788)（366 aa） | `ENSG00000102172` | 胞浆（GO: `cytosol`, `extracellular exosome`） | 2（`3C6K`, `3C6M`） | `R-HSA-351202`（多胺代谢）；EC 2.5.1.22，催化亚精胺 + 脱羧 SAM 生成精胺 + MTA | **SM**：有配体共晶、高质量口袋、可药化家族，但无已批准或临床候选药；**PR**：含小分子结合物与泛素化数据；⭐ **LoF `o/e = 0.091`（pLI = 0.99999，极度缺失不耐受）**，提示全身抑制神经发育毒性窗口极窄 |
| **`PPARG`** | [`P37231`](https://www.uniprot.org/uniprotkb/P37231)（505 aa） | `ENSG00000132170` | 细胞核、细胞质（UniProt + GO: `chromatin`, `nucleoplasm`） | **380**（含本文 **`9MAH`**） | 8 条通路：`R-HSA-383280`（核受体转录）、`R-HSA-381340`（脂肪细胞分化）、`R-HSA-9841922`（肝脂肪变性靶基因）等；脂质配体激活型核受体 | **SM**：最高成熟度（**Approved Drug**、高质量配体/口袋、可药化家族）；LoF `o/e = 0.433`；⚠️ **20 条安全警示**（含 `AOP-Wiki` 肝脂肪变性 `Liver Steatosis`、血糖/血小板/炎症与心血管-肾脏系统效应） |
| **`FOXP3`** | [`Q9BZS1`](https://www.uniprot.org/uniprotkb/Q9BZS1)（431 aa） | `ENSG00000049768` | 细胞核、细胞质（UniProt + GO: `chromatin`, `transcription regulator complex`） | 2（`3QRF`, `4WK8`） | `R-HSA-8877330`（RUNX1 与 FOXP3 调控 Treg 发育）、`R-HSA-8939256`（WNT 信号转录调控）；Treg 发育与抑制功能主控转录因子 | 传统“难成药”核内转录因子（未作为直接小分子靶点，多通过上游代谢或蛋白降解策略间接调控） |

### 2. 核心代谢物理化性质与结构核查（PubChem + PDB `9MAH`）

通过 `pubchem_api.py` 核实氨与精胺的标准理化参数，并与本文 PDB `9MAH` 结构及图件标注进行了逐项交叉比对。

| 代谢物 / 配体 | PubChem CID / PDB 配体码 | 分子式 | 精确分子量（MW, Da） | XLogP3 | TPSA ($\text{\AA}^2$) | 氢键供体 / 受体 / 可旋转键 | 关键机制与核查要点 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ammonia（氨）** | CID [`222`](https://pubchem.ncbi.nlm.nih.gov/compound/222) | $\text{H}_3\text{N}$ | `17.031` | `-0.7` | `1.0` | `1 / 1 / 0` | 极小极性分子，弱碱性（生理 pH 主要以 $\text{NH}_4^+$ 存在），可作为多点氢键供体桥接 SRC3–STAT3 酸性界面 |
| **Spermine（精胺）** | CID [`1103`](https://pubchem.ncbi.nlm.nih.gov/compound/1103) | $\text{C}_{10}\text{H}_{26}\text{N}_4$ | **`202.34`** | `-1.1` | `76.1` | `4 / 4 / 11` | 强亲水线性四胺（11 个可旋转键），生理条件下带正电难以被动跨膜（解释外源精胺无法入胞进入 Treg），且柔性高致共晶电子密度难以直接捕获 |
| **Spermine Analog（共晶配体）** | PDB `9MAH` 配体 `A1ENO` | $\text{C}_{10}\text{H}_{16}\text{N}_2$ | `164.25` | — | — | — | 化学名 $N'$-methyl-$N'$-phenyl-propane-1,3-diamine；在 2.10 Å 晶体中占据 PPARγ LBD（链 A/B 残基 601），稳定结合 `Glu319`/`Ser370`/`Glu371` |

> [!warning] 跨库核查发现的一处原文配图笔误与结构解读边界
> 通过 PubChem 交叉比对发现，原文 **Figure 5G 与 Figure 6E** 中虽然正确绘制了精胺（Spermine, $\text{C}_{10}\text{H}_{26}\text{N}_4$）的 10 碳 4 氮化学结构式，但括号内标注的分子量 `MW: 174.29` 存在笔误（正确 MW 为 **`202.34`**；`174.29` 实为少两个亚甲基的同系物或精氨酸分子量）。此外，PDB `9MAH` 的共晶配体为引入苯环以降低构象熵的精胺类似物（`A1ENO`, MW 164.25），而非天然精胺本身——尽管作者已用天然精胺的 MST/ITC/CETSA/DARTS 及 `E319A/S370A/E371A` 体内外点突变补齐了功能因果证据，但精胺诱导 PPARγ LBD 发生构象激活并招募共激活因子的全原子动力学细节仍值得后续冷冻电镜或 NMR 进一步解析。

### 3. 临床试验格局核查（ClinicalTrials.gov API v2）

调用 `clinical_trials_api.py` 系统检索 HCC 及实体瘤中针对谷氨酰胺酶、氨代谢与 PPAR 通路的注册临床试验，结果直接映射出本研究的**临床转化机会与潜在用药警示**：

1. **HCC × 谷氨酰胺酶抑制剂（0 项）与泛癌种 CB-839 试验（21 项）**：ClinicalTrials.gov 中尚无针对 HCC 的谷氨酰胺酶抑制剂专项试验；泛癌种共检索到 **21 项** glutaminase 试验（主力为 `CB-839` / Telaglenastat，覆盖肾癌 `NCT03163667`、NSCLC `NCT03831932`/`NCT04250545`、胶质瘤 `NCT03528642`、三阴性乳腺癌 `NCT03057600` 等，多项已终止或完成）。本研究 Figure 7 恰好为 **CB-839 单用或联合 ICB 在临床上屡遭瓶颈**提供了关键机制注脚：当免疫治疗杀伤肿瘤时，产氨主通道从 `GLS1` 切换至凋亡驱动的 `GLUD1` 联合脱氨基，因此仅抑制 `GLS1` 无法清除耐药期氨风暴。
2. **HCC × 氨相关试验（1 项）**：仅检索到 1 项以 $^{13}\text{N}$-氨作为 PET/CT 灌注显像示踪剂评估肝癌消融的已完成研究（`NCT02018107`），**尚无任何以“清除瘤内氨或抑制 GLUD1”为核心机制联合 ICB 的 HCC 临床试验**，属于极具先发优势的空白转化赛道。
3. **HCC × PPAR 调节剂（4 项代表试验，呈现鲜明亚型分化）**：
   - **`NCT06680258`（Phase 3, NOT_YET_RECRUITING）**：`TPST-1120`（Amezalpat，**PPARα 拮抗剂**，前期 I 期 `NCT03829436` 已完成）联合阿替利珠单抗 + 贝伐珠单抗一线治疗不可切除/转移性 HCC——阻断 PPAR 脂肪酸/氧化代谢以削弱肿瘤与免疫抑制生态位，与本研究大方向契合；
   - **`NCT04114136`（Phase 2, RECRUITING）**：抗 PD-1（纳武利尤单抗或帕博利珠单抗）联合代谢调节剂二甲双胍或 **罗格列酮（Rosiglitazone，经典 PPARγ 激动剂）** 治疗实体瘤——⭐ **本研究对此类 PPARγ 激动剂联合 ICB 方案敲响警钟**：在高氨负荷肿瘤（尤其是肝癌、高 GLS 肿瘤或抗 PD-1 治疗后凋亡产氨期）中，外源激活 PPARγ 可能非但不能持久增敏，反而进一步放大 Treg 线粒体 OXPHOS 与免疫抑制；临床试验有必要分层监测瘤内/血氨水平与 Treg 比例。

## 方法学批判性评估与研究局限

本文在技术整合深度（人 HCC 空间双组学像素对齐 + $^{15}\text{N}$ 同位素示踪 + Ribo-seq + 化学蛋白组学 AfBPP + 同步辐射晶体学 + 3 种基因工程鼠/点突变鼠 + 4 种肝癌与泛癌体内模型 + 抗 PD-1 临床转化队列）方面堪称 2026 年度标杆，但结合原文 Limitations 与独立科研审视，仍需清醒把握以下 4 项事实边界：

1. **氨的直接空间成像瓶颈**：受限于氨分子极小（17 Da）、高挥发性与易反应性，AFADESI-MSI（m/z 70–1000）无法直接原位检测氨离子，本文采用的是“谷氨酰胺分解/尿素循环代谢物比值”作为空间代理指标，并以整块组织试剂盒测定加以佐证；未来若结合高分辨率氨荧光探针或原位化学衍生质谱，将更精准描绘单细胞尺度氨梯度。
2. **临床队列样本量仍偏小**：空间多组学发现队列为 6 例初治 HCC，抗 PD-1 转化手术验证队列为每组 5 例（共 10 例），虽然机制效应量极大（氨浓度差超 15 倍），但距离确立“治疗期组织/外周氨或 Treg `ASL`/`SMS` 评分作为抗 PD-1 耐药伴随诊断标志物”仍需前瞻性大样本临床队列验证。
3. **GLUD1 抑制剂 R162 的成药与毒理窗口尚待开发**：R162 属临床前工具化合物（红紫素衍生物），且本文同时指出单靠 GLS1 或 GLUD1 抑制均无法 100% 清除肿瘤氨（尤其在肝脏本身承担全身氨解毒任务的背景下，系统性抑制 `GLUD1` 或 `ASL` 需严密监测血氨升高、肝性脑病与代谢毒性）。开发肿瘤微环境响应型**原位氨清除纳米酶/工程益生菌/尿素循环酶递送系统**，或研发靶向 Treg 特异性 `SRC3–STAT3` 氨桥界面的小分子阻断剂，可能比直接抑制全身 `SMS`（LoF `o/e = 0.091`）或 `PPARγ`（20 条安全负债）更具临床安全性。
4. **微环境其他细胞与协同代谢物未穷尽**：氨同样可抑制树突状细胞、NK 细胞（降低成熟穿孔素）并激活肿瘤细胞 SREBP1 促脂质合成；同时本文第一/通讯团队前期曾报道乳酸经 MOESIN 乳酸化与 MGAT1 糖基化增强 Treg，未来值得探索“高糖酵解乳酸 + 高谷氨酰胺/凋亡产氨”在肿瘤空间生态位中对 Treg 是否存在协同或时空接力效应。

> [!tip] 面向个人课题与后续延伸的可执行启发
> 1. **实验范式借鉴**：本文用“上游生成/下游清除比值（Glutaminolysis / Urea cycle）”在常规 MSI 质谱盲区中反推极小不稳定代谢物（$\text{NH}_3$）的空间分布，并用 AfBPP 光交联探针 + Target Fishing + 转录组 TF 预测三路交集精准捕获代谢物直接受体（精胺 → PPARγ），这套组合拳极适合迁移到其他易挥发/难捕捉代谢物（如 $\text{H}_2\text{S}$、一氧化氮、短链脂肪酸、多胺）的免疫代谢机制挖掘。
> 2. **临床与课题切入点**：重点关注“**免疫治疗/放化疗诱导肿瘤死亡后的二次代谢风暴**”——肿瘤死前释放的不仅是抗原（DAMPs），更是经由 `GLUD1` 联合脱氨基释放的巨量氨（以及其他代谢免疫抑制物如胞外 GPX4、钾离子、腺苷），针对治疗后时间窗口（而非基线）设计序贯代谢干预（如抗 PD-1 后序贯 GLUD1i 或局部氨清除剂），是极具转化潜力的联合免疫治疗新范式。
