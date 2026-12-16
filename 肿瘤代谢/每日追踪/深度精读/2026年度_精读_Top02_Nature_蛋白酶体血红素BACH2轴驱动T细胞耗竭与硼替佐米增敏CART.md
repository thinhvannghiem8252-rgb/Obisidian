---
title: "2026年度深度精读 Top #2｜Nature：蛋白酶体-调节性血红素-BACH2轴驱动CD8+ T细胞耗竭与硼替佐米体外增敏CAR-T"
date: 2026-12-16
pub_date: 2026-03-18
type: deep-read
annual_rank: 2
journal: "Nature"
volume_issue: "653(8114):548-557"
pmid: "41851457"
pmcid: "PMC13658038"
doi: "10.1038/s41586-026-10250-y"
openalex_id: "W7138882916"
cited_by_2026: 15
oa_status: "hybrid"
license: "CC BY 4.0"
fulltext_status: "open_access_cc_by_fulltext_processed"
source_digest: "[[2026年度_肿瘤代谢与微环境Top50推荐笔记]]"
zotero-key: 9WBX52KW
zotero_uri: "zotero://select/library/items/9WBX52KW"
tags:
  - "肿瘤代谢/每日追踪"
  - "肿瘤代谢/免疫代谢与微环境"
  - "肿瘤代谢/线粒体与氧化还原"
  - "肿瘤代谢/系统代谢与临床转化"
  - "肿瘤微环境/免疫生态位"
  - "实验证据/体内模型"
  - "实验证据/临床队列"
---

# 2026年度深度精读 Top #2｜Nature：蛋白酶体-调节性血红素-BACH2 轴驱动 T 细胞耗竭与硼替佐米增敏 CAR-T

> [!abstract] 文献元数据与精读定位
> - **英文原题**：Proteasome-guided haem signalling axis contributes to T cell exhaustion
> - **期刊 / 卷期 / 日期**：*Nature*, Vol. 653, Issue 8114, pp. 548–557｜在线发表 `2026-03-18`（收稿 `2024-06-24`，接收 `2026-02-06`；`2026-10-12` 转为 CC BY 4.0 开放获取）
> - **核心作者与机构**：第一作者兼共同通讯 **Yingxi Xu（许瀛兮）**（中国医学科学院血液病医院/实验血液学国家重点实验室 & 瑞士洛桑大学/路德维希癌症研究所）；共同通讯 **Jianxiang Wang（王建祥）**（中国医学科学院血液病医院）与 **Ping-Chih Ho（何秉智）**（瑞士洛桑大学肿瘤学系 & 路德维希癌症研究所洛桑分部）；核心合作团队涵盖瑞士巴塞尔大学（Alfred Zippelius）、剑桥大学/Babraham 研究所（Rahul Roychoudhuri）、耶鲁大学（Rong Fan / Zhiliang Bai）与日内瓦大学（Christoph Scheiermann）。
> - **原文与开放获取直链**：[PubMed (PMID: 41851457)](https://pubmed.ncbi.nlm.nih.gov/41851457/) ｜ [DOI: 10.1038/s41586-026-10250-y](https://doi.org/10.1038/s41586-026-10250-y) ｜ [PMC 全文 (PMC13658038, CC BY 4.0)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13658038/) ｜ [OpenAlex (W7138882916, 被引 15)](https://openalex.org/W7138882916)
> - **Zotero 文献与 PDF**：[在 Zotero 中打开并阅读 PDF](zotero://select/library/items/9WBX52KW)（Item Key: `9WBX52KW` ｜ PDF 附件: `XM85KULG` ｜ Zotero 关联笔记: `ZMWQT4TC` ｜ 合集: `4. 肿瘤微环境（TME）与肿瘤免疫代谢`）
> - **导航索引**：返回总表 [[2026年度_肿瘤代谢与微环境Top50推荐笔记]] ｜ 全景地图 [[00_肿瘤代谢文献全景导航_MOC]]
> - **勘误记录（学术严谨核查）**：本文于 2026 年先后发表两篇 Author Correction（[PMID: 42098307](https://pubmed.ncbi.nlm.nih.gov/42098307/), `2026-05-07`；[PMID: 42811125](https://pubmed.ncbi.nlm.nih.gov/42811125/), `2026-09-29`），当前 PMC 开放全文（`PMC13658038.1`，更新至 `2026-11-24`）已纳入修订后版本。

## 1. 一句话核心结论与领域范式突破

肿瘤浸润 CD8⁺ T 细胞（TILs）在代谢危机与持续抗原刺激下积累大量**去极化线粒体**且无法通过线粒体自噬（mitophagy）清除；本研究首次打通了“线粒体损伤 → 耗竭转录重编程”之间缺失的代谢信号断层：⭐ ==去极化线粒体积累诱导 E3 泛素连接酶 **CBLB** 与**蛋白酶体**（proteasome）活性上调，选择性降解线粒体呼吸链中的**含血红素蛋白**（haemoproteins），释放胞质游离**调节性血红素**（regulatory haem, RH）；RH 经血红素伴侣蛋白 **PGRMC2** 转运入核后直接结合并诱导干性转录因子 **BACH2** 构象改变与降解，解除其对 **BLIMP1（*PRDM1*）** 的转录抑制，从而锁定 CD8⁺ T 细胞终末耗竭==。临床转化上，人 B-ALL 患者抗 CD19 CAR-T 细胞的**蛋白酶体基因特征评分**与临床疗效显著负相关；在 CAR-T 体外制备阶段仅短暂加入 **0.1 nM 硼替佐米（bortezomib，FDA 获批蛋白酶体抑制剂）处理 24 小时**，即可诱导持久的表观遗传重塑，显著防耗竭并延长荷瘤小鼠生存期。

```mermaid
flowchart TD
    A["肿瘤微环境代谢应激 + 持续抗原刺激: 线粒体自噬受阻"] --> B["去极化线粒体积累 (MDR/MG low)"]
    B --> C["E3 泛素连接酶 CBLB 上调 + 组成型蛋白酶体激活 (PSMB5/6/7)"]
    C --> D["选择性泛素化并降解线粒体含血红素蛋白 (ETC 复合物)"]
    D --> E["胞质游离调节性血红素 (Regulatory Haem, RH) 显著升高"]
    E --> F["核膜/内质网血红素伴侣 PGRMC2 介导 RH 入核"]
    F --> G["RH 直接结合 BACH2 (Cys369/Cys499/Cys506) 致构象失活与降解"]
    G --> H["解除 BACH2 对 BLIMP1 (PRDM1) 的转录抑制"]
    H --> I["干性丧失 (TCF-1/CD62L 下降) + 抑制性受体上调 (PD-1/TIM3/CD39): 锁定终末耗竭 T_TEX"]
    J["干预策略 1: 敲除 PGRMC2 (阻断 RH 核转运)"] -.->|"稳固 BACH2 并改善线粒体功能"| F
    K["干预策略 2: CAR-T 制备期 0.1 nM 硼替佐米 (Bortezomib) 24 h 预处理"] -.->|"抑制 PSMB5 并诱发持久表观记忆重塑"| C
    J --> L["增强抗原特异性 T 细胞与 HER2/CD19 CAR-T 体内抗肿瘤疗效"]
    K --> L
```

## 2. 全文实验逻辑链与五大主图逐层拆解

本文沿着“**表型发现（蛋白酶体与线粒体蛋白选择性降解）→ 代谢信使鉴定（调节性血红素 RH）→ 下游转录靶点解析（BACH2–BLIMP1 轴）→ 亚细胞区室化干预（PGRMC2 核转运）→ 临床队列关联与老药新用（硼替佐米体外制备 CAR-T）**”五步递进展开，证据横跨多癌种人源单细胞数据、DIA 蛋白质组/泛素化组、Bulk RNA-seq + ATAC-seq（Taiji 算法）、小鼠 P14/HER2 CAR-T/Nalm6 CD19 CAR-T 模型及 100 例人类 B-ALL CAR-T 临床数据（自建 6 例 + 公共队列 94 例）。

### 2.1 Figure 1：去极化线粒体积累驱动 CBLB 依赖的蛋白酶体选择性降解线粒体蛋白并释放 RH

1. **泛癌种人源 TIL 转录组与蛋白酶体评分（Fig. 1a, Extended Data Fig. 1a–c）**：重新分析人类黑色素瘤（`GSE72056`、`GSE115978`）、头颈鳞癌（HNSCC）与非小细胞肺癌（NSCLC）scRNA-seq 数据，基于 KEGG proteasome（`hsa03050`）计算蛋白酶体评分，发现随着 CD8⁺ TIL 从非耗竭（Non-T_EX）→ 前体耗竭（T_PEX）→ 中间耗竭（T_IEX）→ 终末耗竭（T_TEX）演进，蛋白酶体评分呈单调递升（`GSE72056` T_TEX vs T_PEX `P = 8.1 × 10⁻⁵`；`GSE115978` `P = 1.4 × 10⁻¹²`）。
2. **体外人 CD8⁺ T 细胞亚群 DIA 蛋白质组与活体探针验证（Fig. 1b–d, Extended Data Fig. 1d–e）**：在人初始（T_n）、效应（T_eff）、记忆（T_mem）、T_PEX、T_TEX 五种亚群中，T_TEX 显著上调组成型蛋白酶体催化亚基 **PSMB5、PSMB6、PSMB7** 及调节亚基 **PSME3、PSME4**，同时显著下调 TCA 循环与线粒体 ATP 合成通路。使用荧光蛋白酶体活性探针 `Me4BodipyFL-Ahx3Leu3VS` 证实，T_TEX 与 T_mem 的蛋白酶体活性均显著高于 T_PEX（`P < 0.0001`）。
3. **关键区室化分化——Mito-degron vs Cyto-degron 报告基因（Fig. 1e–f, Extended Data Fig. 1f–h）**：虽然 T_mem 和 T_TEX 均具高蛋白酶体活性，但二者底物定位截然不同。利用胞质定位（Cyto-degron-mCherry）与线粒体定位（Mito-degron-mCherry）降解报告系统加放线菌酮（CHX）阻断合成后发现：**仅 T_TEX 选择性加速降解线粒体蛋白**（`P < 0.0001`），而胞质蛋白降解速率在各亚群无显著差异（`P = 0.0645–0.1114`）。在荷 YUMM1.7-gp33 黑色素瘤小鼠过继转移的 TCF-1-GFP P14 TIL 中同样复现（T_TEX 特异性加速 Mito-degron 降解）。
4. **泛素化蛋白质组与 E3 连接酶 CBLB 的因果确证（Fig. 1g–k, q–t）**：用 MG132 短暂阻断蛋白酶体后富集泛素化蛋白行 DIA 质谱，WoLF PSORT 亚细胞定位预测显示：相较于 T_eff，**T_TEX 泛素化富集蛋白高度集中于线粒体区室**，而 T_mem 主要集中于胞质。筛选在 T_TEX 显著上调的 E3 泛素连接酶（AMFR、LTN1、RNF181、ZNRF2、RNF170、**CBLB**），通过 RNP 电转敲除人 T 细胞 `CBLB` 后，T_TEX 中 Mito-degron 的异常降解被特异性逆转（`P < 0.0001`），且不影响 Cyto-degron 或其他亚群。
5. **去极化线粒体（MDR/MG low）直接触发蛋白酶体激活与 RH 爆发（Fig. 1l–p, Extended Data Fig. 2）**：利用 MitoTracker Deep Red（膜电位）/ MitoTracker Green（质量）分选黑色素瘤 P14 TIL 中的线粒体去极化亚群（MDR/MG^low）与健康亚群（MDR/MG^high）。蛋白质组显示 MDR/MG^low 显著富集 KEGG Proteasome 通路，且 CHX 处理后被降解的蛋白集中于线粒体基质、外膜及呼吸链复合物 I 等**含血红素蛋白**。采用 **apo-HRP（脱辅基辣根过氧化物酶）TMB 比色法**定量游离调节性血红素（RH），证实 MDR/MG^low 细胞（无论是药物 Mdivi-1 + 寡霉素 A + 抗霉素 A 诱导、低氧肿瘤条件培养、NY-ESO-1 TCR-T 还是小鼠黑色素瘤 TIL）RH 浓度均显著飙升（`P = 0.0312`）；而 **MG132 抑制蛋白酶体**（剂量依赖）或**敲除 CBLB**（`P = 0.0030`）均可显著降低 MDR/MG^low 细胞中的 RH 积累。相反，T_mem 尽管蛋白酶体活性高，因不降解线粒体蛋白，其 RH 保持低水平（Extended Data Fig. 3c）。

下文折叠块收录 Figure 1 高清原图（250 DPI 裁切自 CC BY 开放获取全文）：

> [!example]- 点击展开 Figure 1 高清原图（蛋白酶体介导的 CBLB 依赖线粒体蛋白降解与 RH 释放）
> ![[assets/Annual2026_Top02_Fig1.webp]]

### 2.2 Figure 2：调节性血红素（RH）直接驱动 CD8⁺ T 细胞表观与转录终末耗竭

1. **外源血红素类似物氯化血红素（Haemin）剂量依赖性诱发耗竭表型（Fig. 2a–h, Extended Data Fig. 3e–l）**：除细胞内线粒体降解产生 RH 外，作者还发现**肿瘤间质液（TIF）中的 RH 浓度显著高于配对血清**（Extended Data Fig. 3d），提示 TIL 同时面临内源释放与外源微环境 RH 双重暴露。在反复抗 CD3ε 刺激的 CD8⁺ T 细胞中加入 12.5–50 μM Haemin 后，胞内 RH 升高，细胞增殖（CTV 稀释）受抑，但 **Nur77-GFP 报告基因证实 TCR 信号强度未受损**；功能上出现典型耗竭转变——IFNγ⁺TNF⁺ 多功能细胞比例从 58.3% 骤降至 27.9%（`P < 0.0001`），PD-1⁺TIM3⁺ 比例由 48.4% 升至 64.9%（`P < 0.0001`），干性标志物 CD62L（`P < 0.0001`）与 TCF-1（`P = 0.0051`）显著下调。
2. **转录组 + 染色质可及性多组学整合（Fig. 2i–j, Extended Data Fig. 3m–o）**：Bulk RNA-seq GSEA 显示 50 μM Haemin 强烈富集经典耗竭基因特征（`GSE41867` 效应 vs 耗竭上调基因集 `NES = -1.56, P = 0.0029`；下调基因集 `NES = 1.31, P = 0.009`），并扰动胆固醇外流与脂肪酸合成通路。利用 **Taiji 算法**整合 Bulk RNA-seq 与 ATAC-seq 推断转录调控因子活性，发现 Haemin 显著重塑耗竭核心 TF 网络——**记忆/干性 TF（*BACH2*、*MYB*、*FOXP1*、*BCL6*）活性显著受抑，而终末耗竭与节律相关 TF（*PRDM1*、*BATF3*、*MAF*、*RUNX3*、*CLOCK*、*BHLHE40*、*RORB*）活性改变**。
3. **LCMV-Arm 体内二次抗原攻击验证不可逆耗竭烙印（Fig. 2k–o）**：将经 50 μM Haemin 体外处理的 P14 CD8⁺ T 细胞过继转移入受体鼠，次日腹腔感染 LCMV Armstrong 株并在第 8 天分析。Haemin 预处理组体内再扩增能力下降超一半（`P = 0.0072`），PD-1 MFI 持续升高（`P < 0.0001`），TCF-1⁺ 干性细胞显著减少（`P = 0.0002`），IFNγ⁺TNF⁺ 与 IFNγ⁺TNF⁻ 效应亚群全面受损（`P = 0.0494` / `0.0028`），符合表观锁定的耗竭分化特征。

下文折叠块收录 Figure 2 高清原图：

> [!example]- 点击展开 Figure 2 高清原图（血红素在体外与 LCMV-Arm 体内模型中加速 CD8⁺ T 细胞终末耗竭）
> ![[assets/Annual2026_Top02_Fig2.webp]]

### 2.3 Figure 3：多维交集锁定唯一交集靶点 BACH2，阐明 RH–BACH2–BLIMP1 转录轴

1. **三数据库交集精准锁定 BACH2（Fig. 3a）**：将已知调控 T 细胞耗竭的验证 TF、体内单细胞 CRISPR 筛选（Zhou et al., *Nature* 2023）鉴定的耗竭调控因子、以及已知含血红素结合域蛋白取交集，**BACH2 成为唯一同时落入三集合的交集转录因子**（注：仅存在于 Ref. 7 与血红素蛋白交集但不在已验证耗竭 TF 集中的还有 BACH1 与 NPAS2）。
2. **血红素结合位点突变体（*Bach2*MUT）阻断降解并逆转 BLIMP1 诱导（Fig. 3b–d, Extended Data Fig. 4i–l）**：Haemin 显著下调 T 细胞 BACH2 蛋白（`P = 0.0186`）并使 BLIMP1 翻倍（`P = 0.0002`）。作者精准突变小鼠 BACH2 内在无序区（IDR）中负责结合血红素的 3 个关键半胱氨酸残基（**C369A、C499A、C506A**）构建血红素不敏感突变体 *Bach2*^MUT。在 Jurkat *Ifng* 启动子荧光素酶报告细胞中，去血红素血清（经 20 mM L-抗坏血酸处理并透析去除）条件下 *Bach2*^WT 与 *Bach2*^MUT 转录抑制能力相当；而在含正常血红素的血清中，只有 *Bach2*^MUT 抵抗蛋白降解并维持转录抑制。在 *Bach2* 条件敲除（*Cd4*^cre *Bach2*^fl/fl）P14 T 细胞中回补 *Bach2*^MUT 后，Haemin 完全丧失诱导 BLIMP1 上调的能力（`P = 0.6943` vs *Bach2*^WT `P = 0.0001`）。
3. **体内共转移竞争实验与 ProjecTILs 单细胞解析（Fig. 3e–m）**：将携带不同同源标记的 *Bach2*^WT 与 *Bach2*^MUT P14 细胞等量共转移至 YUMM1.7-gp33 黑色素瘤小鼠，第 11 天分析显示：*Bach2*^MUT 在引流淋巴结（dLN）中富集更强（`P = 0.0008`），在肿瘤内维持显著更高比例的 T_PEX（`P = 0.0184`），在 dLN 中同步富集肿瘤特异性记忆 T 细胞 T_TSM（TCF-1⁺TOX⁻PD-1^low，`P = 0.0016`）与 T_PEX（`P = 0.0145`），且两处 BLIMP1 均显著降低（肿瘤 `P = 0.0206`，dLN `P < 0.0001`）。单细胞转录组（`Bach2^WT` 3,940 细胞 vs `Bach2^MUT` 3,035 细胞）经 ProjecTILs 映射证实 *Bach2*^MUT 显著提高 T_PEX/T_EX 比值（`P = 0.0196`），并在 T_PEX 中上调染色质重塑通路（`NES = -1.9788, P = 1.11 × 10⁻⁵`）。
4. **关键机制边界与意外负结果（Fig. 3i & Discussion）**：值得注意的是，*Bach2*^MUT 并**未能修复线粒体去极化**（MDR/MG^low 比例无差异，`P = 0.8149`），证实 BACH2 位于线粒体损伤的严格下游；同时作者在 Discussion 坦诚披露：过表达 *Bach2*^MUT 虽然保住了干性（T_PEX），却**未能提升细胞因子分泌，在抗 HER2 CAR-T 体内模型中也未能延长生存期（data not shown）**——因为过度锁死在 BACH2 高表达状态会抑制效应杀伤程序分化，持久控瘤需要“干性维持”与“效应分化”之间的动态平衡。

下文折叠块收录 Figure 3 高清原图：

> [!example]- 点击展开 Figure 3 高清原图（血红素结合 BACH2 并解除对 BLIMP1 抑制的分子与单细胞证据）
> ![[assets/Annual2026_Top02_Fig3.webp]]

### 2.4 Figure 4：敲除血红素核转运伴侣 PGRMC2 同步稳定 BACH2、修复线粒体适应度并增效 CAR-T

1. **为什么靶向“亚细胞重分布”优于“清除总血红素”？**：作者在 Discussion 进行了极富洞察力的代谢权衡分析——（1）上调血红素加氧酶（HMOX1）需要 O₂ 与 NADPH，在高度缺氧的 TME 中活性受限，且分解血红素释放的游离 Fe²⁺ 会诱发 CD8⁺ T 细胞脂质过氧化与铁死亡（ferroptosis）；（2）经 FLVCR1 外排受梯度驱动，而肿瘤间质液本身富含 RH，逆梯度外排受阻；（3）抑制血红素从头合成会直接摧毁线粒体呼吸链复合物。因此，**阻断胞质 RH 向细胞核的转运**是兼顾代谢稳态与转录保护的最优解。
2. **CRISPR 敲除与条件敲除 *Pgrmc2* 的多重功能增益（Fig. 4a–m, Extended Data Fig. 5）**：PGRMC2 是定位于内质网/核膜的胞内血红素伴侣，负责将游离血红素转运入核（Galmozzi et al., *Nature* 2019）。在 Cas9-P14 小鼠 CD8⁺ T 细胞中敲除 *Pgrmc2*（gPgrmc2）并与 gCtrl 共转移入黑色素瘤小鼠，第 5 天可见 gPgrmc2 在肿瘤和 dLN 均显著占优（均 `P < 0.0001`），IFNγ⁺TNF⁺ 比例显著提升（`P = 0.0050`），BACH2 升高（`P = 0.0353`）而 BLIMP1 下降（`P = 0.0020`）。在 T 细胞特异性条件敲除模型（*Cd4*^cre *Pgrmc2*^fl/fl，*Pgrmc2*^CKO）中，过继转移 *Pgrmc2*^CKO P14 T 细胞（3 × 10⁶）显著延缓 YUMM1.7-gp33 肿瘤生长（`P = 0.0024`）并延长生存（`P = 0.018`）；在实体瘤模型（YUMM1.7-HER2）中，输注 1 × 10⁶ *Pgrmc2*^CKO 抗 HER2 CAR-T 同样显著抑瘤（`P = 0.0246`）并显著延长小鼠生存期（`P = 0.0043`）。
3. **超越 BACH2 的意外收获——线粒体适应度与 OXPHOS 依赖度双提升（Fig. 4n–q）**：与 *Bach2*^MUT 不同，缺失 PGRMC2 显著减少了 TIL 中去极化线粒体比例（MDR/MG^low 从 60.8% 降至 47.4%，`P < 0.0001`），且 **SCENITH 单细胞能量代谢检测**（寡霉素 A + 2-DG 翻译抑制法）证实 gPgrmc2 TIL 对线粒体氧化磷酸化产能的依赖度显著增强（`P = 0.0078`）。这暗示核内血红素除破坏 BACH2 外，还调控其他影响线粒体稳态的核内血红素敏感转录因子（如 REV-ERB/NR1D1 或节律因子）。

下文折叠块收录 Figure 4 高清原图：

> [!example]- 点击展开 Figure 4 高清原图（敲除 PGRMC2 阻断血红素核转运全面恢复 T 细胞与 HER2 CAR-T 抗肿瘤能力）
> ![[assets/Annual2026_Top02_Fig4.webp]]

### 2.5 Figure 5：B-ALL 临床队列验证蛋白酶体评分预测疗效，0.1 nM 硼替佐米体外制备重塑 CAR-T 表观记忆

1. **自建 B-ALL 抗 CD19 CAR-T 临床队列单细胞解析（Fig. 5a–f, Extended Data Fig. 6a–e）**：纳入中国医学科学院血液病医院临床试验 **`NCT02975687`**（4-1BB 共刺激域抗 CD19 CAR-T）中 6 例复发/难治 B-ALL 患者（3 例持久完全缓解 CR1–CR3，随访超 300–1,100 天；3 例快速复发 RE1–RE3，含 CD19⁺ 与 CD19⁻ 复发）。外周血 CAR-T 扩增峰值与持久度在 CR 与 RE 组间无显著差异，但对输注后第 9 天和第 21 天分选的 **30,392 个 CD45⁺CD3⁺Fab⁺ CAR-T 细胞**行 scRNA-seq 后，划分出 `Memory-like`（*TCF7*/*CCR7*/*IL7R*）与 `Cytot-MKI67`、`Cytot-GZMK`、`Cytot-GZMB` 四个亚群。`miloR` 差异丰度分析显示 CR 组富集 `Memory-like`，RE 组富集高耗竭、晚拟时序的 `Cytot-GZMB`；关键发现是：**`Cytot-GZMB` 的蛋白酶体评分远高于 `Memory-like`（`P < 1 × 10⁻¹²`），且无论在 `Memory-like` 还是 `Cytot-GZMB` 亚群内部，快速复发（RE）患者的蛋白酶体评分均显著高于完全缓解（CR）患者（均 `P < 1 × 10⁻¹²`）**。
2. **94 例外部独立 B-ALL 输注前（pre-infusion）CAR-T 单细胞队列复现（Fig. 5g）**：在 Bai et al.（*Sci. Adv.* 2022, `GSE197215` 与 *Nature* 2024, `GSE262072`）两套公共数据中验证，长期完全缓解（CR）患者的输注前 CAR-T 制品蛋白酶体评分显著低于晚期复发（LR, CR > 1.5 年）及快速复发/无应答组（RE/NR，`P < 2.2 × 10⁻¹⁶`）。这直接奠定了“输注前制备窗口干预蛋白酶体”的临床转化基础。
3. **0.1 nM 硼替佐米体外制备 24 小时显著增敏 CD19 CAR-T（Fig. 5h–k）**：在人抗 CD19 CAR-T 病毒转导后第 5 天（Fig. 5i 示意为 Day 3 预处理 24 h 后 Day 4 分选转移），仅使用超低剂量 **0.1 nM 硼替佐米（Bortezomib）体外预处理 24 小时**，随后反复以 Nalm6 白血病细胞抗原攻击，预处理组 PD-1⁺TIM3⁺CD39⁺ 终末耗竭 CAR-T 比例显著下降（`P = 0.0242`）。在静脉接种 5 × 10⁵ Nalm6 细胞的 C-NKG 免疫缺陷小鼠中（输注 1 × 10⁶ CD8⁺ CAR-T），`CAR + Bort` 组相较常规 `CAR` 组显著维持体重并大幅延长生存期（Log-rank `P < 0.0001`）。
4. **单细胞多组学（scRNA-seq + scATAC-seq）揭示持久表观重编程机制（Fig. 5l–r, Extended Data Fig. 6g–k）**：使用 SeekOne DD 单细胞多组学对预处理前后及 Nalm6 共培养后的 CAR-T 联合测序（wnnUMAP 聚为 6 群）。未遇抗原前（`pre_Bort` vs `pre_Ctrl`）转录差异微小，但**经靶细胞反复刺激后表观优势全面释放**：`Co-cultured_Bort` 维持更高比例的记忆样亚群（`CAR-T_2`），即使在耗竭亚群（`CAR-T_4`）内其增殖（`P = 9.55 × 10⁻⁴⁷`）、细胞毒（`P = 1.1 × 10⁻⁷`）、干扰素（`P = 3.37 × 10⁻⁹`）与白介素评分（`P = 7.69 × 10⁻²⁷`）也全面高于对照组；`PRDM1`（BLIMP1）与 `PDCD1`（PD-1）位点染色质可及性显著关闭。Motif 富集显示 **229 个记忆/干性 TF motif 上调（KLF2、EGR2、RUNX2、FOXO1–ELK3）**，**587 个终末耗竭 TF motif 下调（KLF12、ETS1、RBPJ、PRDM1）**；同时硼替佐米组高度富集的 `CAR-T_5` 亚群显著激活**丝氨酸/脯氨酸/丙氨酸跨膜转运及 IL-4 响应通路**（呼应 Bai et al. *Nature* 2024 报道的 Type-2/IL-4 信号维持 8 年长期缓解机制）。

下文折叠块收录 Figure 5 高清原图：

> [!example]- 点击展开 Figure 5 高清原图（B-ALL 临床队列蛋白酶体评分分层与 0.1 nM 硼替佐米体外制备单细胞多组学机制）
> ![[assets/Annual2026_Top02_Fig5.webp]]

## 3. Science 插件多学科交叉核查（靶点、化学与临床转化全景）

本节数据均通过官方文档/API 工具链实时拉取核验（OpenTargets Platform GraphQL API、RCSB PDB Search API、PubChem PUG-REST/PUG-View、ClinicalTrials.gov APIv2）。注：本次运行期间 EBI `rest.uniprot.org` 响应超时，故人类 reviewed Swiss-Prot 登录号、亚细胞定位、Reactome 通路与功能注释均经由 OpenTargets Platform（同步自 UniProt Swiss-Prot / Reactome / Ensembl / HPA）提取，实验 3D 结构数量直接由 RCSB PDB Search API 按 UniProt Accession 精确统计。

### 3.1 核心靶点蛋白与成药性全景（UniProt / Ensembl / RCSB PDB / OpenTargets）

除任务必查的 **BACH2、PSMB5、HMOX1** 外，一并核查了本文两个上游/关键节点蛋白 **CBLB** 与 **PGRMC2**，形成完整通路成药性对比表：

| 基因符号 | 人类 Swiss-Prot / Ensembl ID | 亚细胞定位（UniProt / HPA） | RCSB PDB 实验结构数 | 代表性 Reactome 通路 | OpenTargets 成药性（Tractability）与遗传约束（gnomAD LoF o/e） | 在本文机制中的定位与转化评估 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BACH2** | `Q9BYV9` / `ENSG00000112182` | 细胞质、胞浆、核质、细胞核 | **2** | `R-HSA-9938024`（免疫球蛋白体细胞高频突变） | **SM**：仅 `Med-Quality Pocket = True`（无上市药/临床分子/配体结构）；**PR**：泛素化与半衰期数据齐全；**LoF o/e = 0.081**（高度功能丧失不耐受） | 血红素敏感干性 TF；血红素结合域位于内在无序区（IDR），直接小分子稳固难度极大，且过度锁定 BACH2 抑制效应杀伤 |
| **PSMB5** | `P28074` / `ENSG00000100804` | 细胞质、核质、细胞核、中心体 | **159** | `R-HSA-983168`（抗原提呈：泛素化与蛋白酶体降解）、`R-HSA-8941858`（RUNX3 调控）等 **50+** 条 | **SM**：`Approved Drug = True`、`Structure with Ligand = True`、`High-Quality Ligand = True`、`Druggable Family = True`；**OC**：`Approved Drug = True`；**LoF o/e = 0.088**；在研/上市药 **7** 种（Bortezomib、Carfilzomib、Ixazomib、Marizomib、Oprozomib 等） | 20S 蛋白酶体 β5 催化亚基（胰凝乳蛋白酶样活性），本文证实于 T_TEX 上调，**转化路径最短**（FDA 获批药体外低剂量重定位） |
| **HMOX1** | `P09601` / `ENSG00000100292` | 内质网膜（单次 IV 型跨膜，胞质侧）、高尔基体、质膜 | **26** | `R-HSA-9707616`（Heme signaling）、`R-HSA-9707564`（Cytoprotection by HMOX1）、`R-HSA-6785807`（IL-4/IL-13 信号）等 **10** 条 | **SM**：`Structure with Ligand = True`、`High-Quality Ligand = True`、`High-Quality Pocket = True`（尚无临床药）；**PR**：`Small Molecule Binder = True`；**LoF o/e = 0.792** | 经典血红素分解限速酶（生成胆绿素+CO+Fe²⁺）；本文讨论指出 TME 缺氧限制其酶活且释放 Fe²⁺ 易诱发 T 细胞铁死亡，故非理想激活靶点 |
| **PGRMC2** | `O15173` / `ENSG00000164040` | 核膜（Nucleus envelope）、内质网、核体、胞浆、质膜 | **0** | `R-HSA-9707616`（Heme signaling）、RAC2/RHOA GTPase 循环等 **6** 条 | **SM**：全项 `False`（无晶体结构与已知小分子口袋）；**AB**：高置信膜定位（但主要在胞内 ER/核膜）；**LoF o/e = 0.466** | 血红素核转运伴侣蛋白；目前缺乏小分子抑制剂，最适合通过 **CAR-T 体外 CRISPR-Cas9 基因敲除**实现细胞疗法工程化改造 |
| **CBLB** | `Q13191` / `ENSG00000114423` | 细胞质、胞浆、核质 | **38** | `R-HSA-983168`（抗原提呈：泛素化与蛋白酶体降解） | **SM**：`Structure with Ligand = True`、`High-Quality Ligand = True`；**PR**：`Small Molecule Binder = True`、`UniProt Ubiquitination = True`；**LoF o/e = 0.295** | 介导去极化线粒体蛋白选择性泛素化的关键 E3 连接酶；同时也是经典 TCR 负调控免疫检查点（已有口服小分子 CBL-B 抑制剂管线布局） |

### 3.2 核心代谢物与老药新用小分子理化核查（PubChem）

| 化合物名称 | PubChem CID | 分子式 | 分子量 (Da) | 精确质量 (Da) | XLogP3 | TPSA (Å²) | 氢键供体 / 受体 / 可旋转键 | 药理与结构特征核注 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Heme（血红素 b / 亚铁原卟啉 IX）** | `26945`（互变异构体 `4973`） | `C34H32FeN4O4` | `616.5` | `616.177291` | `N/A`（PubChem 未计算：含 Fe²⁺ 金属卟啉配合物超出 XLogP3 原子参数覆盖） | `102`（CID 4973 为 `101`） | `2 / 8 / 8` | 呼吸链复合物核心辅基；线粒体蛋白降解后以游离调节性血红素（RH）释放，结合 BACH2 半胱氨酸-脯氨酸（CP）基序；实验外源添加采用三价铁氯化物 **Hemin**（CID `455658`） |
| **Bortezomib（硼替佐米 / Velcade）** | `387447` | `C19H25BN4O4` | `384.2` | `384.1968855` | `N/A`（PubChem 未计算：含硼酸基团 `-B(OH)2` 超出 XLogP3 原子参数覆盖） | `124` | `4 / 6 / 9` | FDA 获批可逆性 26S 蛋白酶体（PSMB5 胰凝乳蛋白酶样位点）二肽硼酸抑制剂（FDA UNII: `69G8BD63PP`）；临床全身给药 1 小时可抑制全血 >75% 蛋白酶体活性，而本文**仅用 0.1 nM 体外预处理 CAR-T 24 小时**即可产生持久抗耗竭表观重塑 |

### 3.3 临床试验格局核查（ClinicalTrials.gov APIv2）

1. **本文核心临床队列溯源**：`NCT02975687`（*CD19 CAR T Cells in Patients With Resistant or Refractory CD19+ Acute Lymphoblastic Leukemia*，Phase 1，状态 `COMPLETED`，中国医学科学院血液病医院主导，成人 18–70 岁复发/难治 B-ALL，采用慢病毒转导 anti-CD19 scFv-4-1BB-CD3ζ CAR-T 分次输注 `10%/30%/60%`）。
2. **硼替佐米 + 急性淋巴细胞白血病（ALL）临床格局**：ClinicalTrials.gov 共检索到 **`52` 项**相关临床试验，其中 **`9` 项**正在招募（`RECRUITING`）。代表性试验包括：
   - **`NCT07513129`**（Phase 1，`RECRUITING`，MD Anderson，2026-06 启动，n=18）：Venetoclax + 地塞米松 + 硼替佐米 + 达雷妥尤单抗治疗 R/R T-ALL/T-LL；
   - **`NCT06034561`**（Phase 2，`RECRUITING`，巴西圣保罗肿瘤研究所，n=50）：含硼替佐米方案治疗 R/R ALL；
   - **`NCT03643276`**（Phase 3，`RECRUITING`，AIEOP-BFM ALL 2017，n=5,000）与 **`NCT02112916`**（Phase 3，`ACTIVE_NOT_RECRUITING`，NCI，n=847）：儿童/青少年高危 ALL 联合硼替佐米标准化疗；
   - **`NCT03117751`**（Phase 2/3，`ACTIVE_NOT_RECRUITING`，St. Jude Total Therapy XVII，n=790）。
3. **硼替佐米 + CAR-T 临床格局与转化空白**：以 `bortezomib AND CAR-T` 联合检索共命中 **`21` 项**临床试验（高级字段限定 `11` 项），**绝大多数集中于多发性骨髓瘤（MM）或浆细胞白血病（PCL）的体内诱导/桥接/对照方案**，代表性试验包括：
   - **`NCT05257083`**（Phase 3，`ACTIVE_NOT_RECRUITING`，n=759，EMN）与 **`NCT04923893`**（Phase 3，`ACTIVE_NOT_RECRUITING`，n=743，Janssen）：D-VRd / VRd（含硼替佐米）诱导序贯 BCMA CAR-T（Cilta-cel）；
   - **`NCT07391657`**（Phase 3，`RECRUITING`，n=508，AstraZeneca，DURGA-4）：BCMA/CD19 双靶 CAR-T（AZD0120）对照含硼替佐米标准方案；
   - **`NCT05870917`**（Phase 2，`ACTIVE_NOT_RECRUITING`，n=25）与 **`NCT05979363`**（Phase 2，`RECRUITING`，n=20）：均由本文共同通讯单位**中国医学科学院血液病医院**主导，采用 VRd 诱导联合抗 BCMA CAR-T 治疗原发性浆细胞白血病。

> [!tip] 极高价值的临床转化空白洞察
> 尽管全球已有 52 项 ALL 硼替佐米试验与 21 项硼替佐米联合 CAR-T 试验，但**全部现行试验均将硼替佐米作为患者体内全身化疗/诱导药物**，伴随外周神经病变、血小板减少等剂量限制性毒性；**目前尚无任何注册临床试验采用“CAR-T 体外制造环节 0.1 nM 超低剂量短时（24 h）硼替佐米表观预处理”工艺**。由于 GMP 级硼替佐米已高度成熟且洗脱后无体内药代毒性负担，该发现极易快速转化为 IIT（研究者发起的临床试验）或下一代 CAR-T CMC 工艺升级。

## 4. 关键方法学亮点、实验细节与开放数据索引

1. **方法学三大巧思**：
   - **亚细胞定位降解报告系统（Mito-degron vs Cyto-degron）**：把相同的 degron-mCherry 分别加上线粒体前导序列或留于胞质，配合 CHX 阻断新合成，一举破解“为什么 T_mem 和 T_TEX 蛋白酶体活性同样高，却走向相反命运”的核心悖论。
   - **apo-HRP 游离调节性血红素（RH）微量定量**：仅需流式分选 8,000 个细胞温和裂解（0.1% Triton X-100），利用游离血红素重构脱辅基辣根过氧化物酶活性的原理，区分“与血红素蛋白紧密结合的结构性血红素”与“具有转录信号活性的可交换游离 RH”。
   - **SCENITH 单细胞能量代谢谱学 + 单细胞多组学（SeekOne DD RNA+ATAC）**：在不依赖高细胞量 Seahorse 的情况下，直接解析小鼠瘤内少量 TIL（gPgrmc2 vs gCtrl）的线粒体 ATP 依赖度，并在人 CAR-T 中捕获“预处理时静默、再刺激后全面释放”的染色质潜伏重编程（epigenetic priming）。
2. **本文公开多组学数据索引（可直接用于二次挖掘）**：
   - **小鼠 Bulk RNA-seq（Haemin 处理）**：NCBI GEO [`GSE312103`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE312103)
   - **小鼠 Bulk ATAC-seq（Haemin 处理）**：NCBI GEO [`GSE312102`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE312102)
   - **小鼠 P14 TIL scRNA-seq（*Bach2*^WT vs *Bach2*^MUT）**：NCBI GEO [`GSE312100`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE312100)
   - **人 B-ALL 患者输注后 CD19 CAR-T scRNA-seq（30,392 细胞）**：国家基因组科学数据中心 GSA-Human [`HRA012311`](https://ngdc.cncb.ac.cn/gsa-human/browse/HRA012311)
   - **健康供者人 CD19 CAR-T 硼替佐米预处理单细胞多组学（RNA+ATAC）**：GSA-Human [`HRA014168`](https://ngdc.cncb.ac.cn/gsa-human/browse/HRA014168)

## 5. 批判性审视、局限边界与延伸研究方向

> [!warning] 科研批判与转化落地必须警惕的五大边界条件
> 1. **剂量窗口与个体化基线异质性（窄治疗窗风险）**：既往研究（Widjaja et al., *J. Clin. Invest.* 2017）表明，过度抑制蛋白酶体会阻断不对称分裂并损害记忆 CD8⁺ T 细胞形成。本文仅在体外使用极低浓度 `0.1 nM` 硼替佐米短时处理 24 h；不同癌症患者来源 T 细胞的基线蛋白酶体活性存在显著个体差异，临床转化中必须基于患者单采 T 细胞的蛋白酶体评分或探针 MFI 建立**个体化剂量/时程滴定标准**。
> 2. **干性 vs 效应杀伤的跷跷板效应（*Bach2*^MUT 的教训）**：过表达血红素不敏感 *Bach2*^MUT 虽然保住了 T_PEX 池，但因持续抑制效应基因程序，在抗 HER2 CAR-T 模型中**未能改善动物生存**。这警示代谢工程化改造不能单纯“锁死干性”，而应像 *Pgrmc2* 敲除或短时硼替佐米预处理那样保留“静息储干、遇抗原爆发效应”的动态可塑性。
> 3. **供体/模型外推边界**：硼替佐米预处理体内验证仅采用免疫缺陷 C-NKG 小鼠皮下/静脉 Nalm6 血液瘤模型（n=6/组，2 次独立实验），尚未在免疫健全实体瘤微环境（含肿瘤间质液高外源 RH、低氧与髓系抑制细胞）中验证短时硼替佐米预处理 CAR-T 的持久度；且自建临床单细胞队列样本量较小（n=6，3 CR vs 3 RE），虽然有 94 例公共队列佐证，但尚缺乏前瞻性大样本阈值验证。
> 4. **探针与工具的潜在干扰**：作者明确提示 MitoTracker Deep Red（MDR）本身可能影响线粒体膜电位与动力学（Buckman et al., 2001），密集依赖 MDR 分选需辅以非荧光电位探针或基因编码线粒体报告鼠（如 mito-QC）交叉确认。
> 5. **待解机制蓝海——“血红素–生物节律–线粒体”三角轴**：Taiji 分析发现血红素显著扰动核心昼夜节律转录因子（**BHLHE40、CLOCK、RORB**），同时 MG132 泛素化组富集节律同步通路，且 PGRMC2 缺失能改善线粒体功能而 *Bach2*^MUT 不能。鉴于 2024 *Cell*（Wang et al.，本文共同作者 Christoph Scheiermann 团队）已证实 CD8⁺ T 细胞瘤内浸润与 PD-1 表达受昼夜节律驱动，**探索核内 RH 如何经 PGRMC2 耦合 REV-ERB/CLOCK 节律时钟调控线粒体适应度与给药时辰（chronotherapy）**，是极具潜力的下一篇 CNS 级课题方向。

## 6. 参考文献与数据源声明

- **主文献**：Xu Y, Shangguan Y, Chuang YM, ..., Wang J, Ho PC. Proteasome-guided haem signalling axis contributes to T cell exhaustion. *Nature* **653**, 548–557 (2026). [PubMed](https://pubmed.ncbi.nlm.nih.gov/41851457/) ｜ [DOI](https://doi.org/10.1038/s41586-026-10250-y) ｜ [PMC13658038](https://pmc.ncbi.nlm.nih.gov/articles/PMC13658038/)
- **关联勘误**：Author Corrections ([PMID: 42098307](https://pubmed.ncbi.nlm.nih.gov/42098307/), *Nature* May 2026; [PMID: 42811125](https://pubmed.ncbi.nlm.nih.gov/42811125/), *Nature* Oct 2026)
- **前置奠基工作**：Yu YR et al., *Nat. Immunol.* 2020 ([PMID: 33020660](https://pubmed.ncbi.nlm.nih.gov/33020660/)); Yao C et al., *Nat. Immunol.* 2021 ([PMID: 33574619](https://pubmed.ncbi.nlm.nih.gov/33574619/)); Galmozzi A et al., *Nature* 2019 ([PMID: 31748741](https://pubmed.ncbi.nlm.nih.gov/31748741/)); Bai Z et al., *Nature* 2024 ([PMID: 39322664](https://pubmed.ncbi.nlm.nih.gov/39322664/))
- **本次核查使用的官方科学数据库与合规声明**：PubMed / PMC Open Access Subset（CC BY 4.0）、OpenAlex（`W7138882916`）、OpenTargets Platform GraphQL API（整合 UniProt Swiss-Prot / Reactome / Ensembl / gnomAD）、RCSB PDB Search API（`https://www.rcsb.org/pages/usage-policy`）、PubChem PUG-REST / PUG-View（CID `26945`, `4973`, `455658`, `387447`）、ClinicalTrials.gov APIv2（`NCT02975687` 等）。
