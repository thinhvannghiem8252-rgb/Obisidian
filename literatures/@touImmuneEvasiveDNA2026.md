---
title: Immune evasive DNA donors and recombinases license kilobase-scale writing
tags:
- Literature/GeneEditing
- gene-editing/recombinase
- gene-editing/dna-delivery
- gene-editing/large-insertion
- immunology/innate-sensing
- literature/nature-2026
authors:
- Connor J. Tou
- Keqiang Xie
- Joana Ferreira Da Silva
- Pazhanichamy Kalailingam
- Eliz Amar-Lewis
- David Rufino-Ramos
- William Sawyer
- Madeline L. Eller
- Jakob Starzyk
- Ishita Majumdar
- Jiao Wang
- Danna Lee
- Shaobo Yang
- Ronald J. Meis
- Gary A. Dahl
- Jiahe Li
- Richard Shan
- Natalie Artzi
- Patricia L. Musolino
- Hao Wu
- Benjamin P. Kleinstiver
journal: Nature
year: 2026
published: '2026-05-14'
doi: 10.1038/s41586-026-10241-z
status: 精读完成
related: []
collections:
- 基因编辑/1. Bridge RNA 与大片段基因组重组
citekey: touImmuneEvasiveDNA2026
zotero-key: 9IU7DXGW
zotero_uri: zotero://select/library/items/9IU7DXGW
---

# Immune evasive DNA donors and recombinases license kilobase-scale writing

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/9IU7DXGW)
> - **PDF 附件**：[Tou 等 - 2026 - Immune evasive DNA donors and recombinases license kilobase-scale writing.pdf](file:///C:/Users/yang/Zotero/storage/DX7WZIPC/Tou%20%E7%AD%89%20-%202026%20-%20Immune%20evasive%20DNA%20donors%20and%20recombinases%20license%20kilobase-scale%20writing.pdf)
> - **Citekey**：`@touImmuneEvasiveDNA2026`

---

> [!abstract] 文献核心摘要与科学定位
> 传统基于[[位点特异性重组酶|site-specific recombinases]]（如[[大丝氨酸重组酶|large serine recombinases, LSRs]]）的千碱基级（kilobase-scale）基因写入技术在机制上严格依赖大型[[双链 DNA|double-stranded DNA, dsDNA]]供体。然而，外源 dsDNA 进入哺乳动物细胞质后会强烈激活以[[环磷酸鸟苷-腺苷酸合酶–干扰素基因刺激因子|cGAS–STING]]和[[黑色素瘤缺乏因子 2|AIM2]]为核心的先天免疫感受通路，引发剧烈的细胞因子风暴、细胞凋亡与体内致死性毒性，迫使该领域长期受限于免疫缺陷细胞系、离体操作或高成本且无法重复给药的[[腺相关病毒|adeno-associated virus, AAV]]载体。
>
> 麻省总医院/哈佛医学院 Benjamin P. Kleinstiver 团队与 Full Circles Therapeutics 的 Hao Wu 团队受整合型原核环状单链 DNA 病毒及整合子（integrons）生命周期的启发，在 *Nature*（2026）提出 **INSTALL**（**IN**tegration through nucleus-**S**ynthesized **T**emplate **A**ddition of **L**arge **L**engths）技术平台。该平台将免疫隐身的[[环状单链 DNA|circular single-stranded DNA, cssDNA]]供体与退火复性的短双链寡核苷酸（`<50 bp`，低于 cGAS 激活长度阈值）结合形成[[寡核苷酸退火环状单链 DNA|oligo-annealed cssDNA, oDNA]]，并通过化学修饰增强型引物（**ePIP**）、供体 **CpG 最小化**（11.7% → 4.42%）以及稳定标签工程化重组酶（**St.eeBxb1** / **St.reBxb1**）的协同优化，在原代人 T 细胞中联合 [[PASSIGE]] 实现相较 dsDNA 高达 **54.8 倍**的整合提升，并首次通过非病毒 [[MC3-LNP]] 实现了免疫健全小鼠的**系统性可重复给药**与全肝千碱基级精准基因整合。

## 1. 科学背景与核心工程矛盾

在哺乳动物基因组中实现不依赖[[DNA 双链断裂|DNA double-strand breaks, DSBs]]的大片段（>1 kb）精准插入，是实现“突变无关型（mutation-agnostic）”基因治疗（覆盖 ClinVar 中 672 种各自拥有 >100 个致病突变位点的遗传病）的关键路径。然而，非病毒大片段 DNA 写入长期面临一组看似不可调和的物理与免疫学悖论：

1. **酶学底物刚性约束**：Bxb1 等经典 LSR 以及转座酶、RNA 引导重组酶均要求双链构象的识别位点（`attP`/`attB` 或末端反向重复序列 ITR/LTS/RTS）才能形成活性突触复合物（synaptic complex）。
2. **胞质先天免疫监控壁垒**：哺乳动物胞质内普遍存在针对长链 dsDNA（长度阈值通常 >45 bp）的[[模式识别受体|pattern recognition receptors, PRRs]]，包括 [[cGAS]]（催化合成 2′3′-cGAMP 激活内质网/高尔基体上的 [[STING]]，下游驱动 TBK1–IRF3 与 NF-κB 核转位）以及 [[AIM2]]（组装炎性小体诱导细胞焦亡）。此外，内吞体中的[[Toll 样受体 9|Toll-like receptor 9, TLR9]]能特异性识别未甲基化的 CpG 二核苷酸基序。
3. **核输入与病毒载体瓶颈**：大分子量超螺旋或线性 dsDNA 构象刚性强，难以被动穿过核孔复合物（NPC），高度依赖细胞有丝分裂期的核膜崩解；而借道 AAV 递送虽能绕过胞质免疫感应，却面临 **4.7 kb 包装容量上限**、随机串联体整合、预存抗体限制、因获得性衣壳免疫导致的**不可重复给药（inability to redose）**、HUSH 复合物介导的转基因沉默以及高昂 CMC 制造成本。

> [!tip] 机制直觉类比：光学潜行衣与“局部对接法兰”
> 若将传统的千碱基级 dsDNA 供体比作一艘未经隐身涂装的巨型金属货轮，其庞大刚性的双链骨架在穿越细胞质“雷达区”（cGAS/AIM2 监控网）时会产生极强的散射回波，立即触发防空火力（细胞因子风暴与凋亡）；而裸露的环状单链 cssDNA 则如同一条高度柔韧、缺乏刚性双链特征的隐身软管，能够悄无声息地穿过胞质雷达网，却因为缺少标准金属接口而无法与港口起重机（重组酶）对接。**INSTALL-2/2e 的精妙之处在于：仅在隐身软管的极小局部（<50 bp）装配一段“标准化对接法兰”（PIP/ePIP 短双链区）——其物理尺寸严格低于 cGAS 阶梯多聚化的长度检测阈值，却恰好满足重组酶的高亲和力结合与核定位信号（NLS）牵引入核需求。**

![p06_tou2026_mech1](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_mech1.webp)

> [!tip] 原理插图导读
> 上图对比了传统 dsDNA 供体（左）与 INSTALL-2e 免疫隐身供体（右）在哺乳动物细胞内的命运分叉。传统 dsDNA 在内吞体激活 TLR9–MyD88 通路，并在胞质诱发 cGAS 阶梯多聚化（生成 cGAMP 进而引起 STING 磷酸化 `p-STING`）及 AIM2 炎性小体激活，最终在原代人 T 细胞中引起 **586 个差异表达基因（DEGs）**、在小鼠中导致高剂量 100% 致死。相反，经 CpG 最小化改造（4.42%）的 INSTALL-2e oDNA 凭借单链主体（cGAS 亲和力低 >1 个数量级）与 `<50 bp` 局部双链 ePIP 同时逃逸胞质 cGAS/AIM2 与内吞体 TLR9，将 T 细胞 DEGs 压低至 **30 个**（巨噬细胞仅 **8 个**），实现小鼠 100% 存活并解锁 LNP 重复给药。

## 2. 核心工程参数速查表

下表严格依据论文正文、Methods、Extended Data 与 Figure Legends 提取全套工程化参数。原文未明确报告的指标均严格标注“原文未报告”，必要领域常识标注 `[背景补充]`。

| 参数维度 | 具体指标与实测数据（严格核对原文） |
| :--- | :--- |
| **工具架构与代际演进** | **INSTALL-1**：裸 cssDNA + 重组酶（被动入核，依赖宿主引物酶合成第二链后整合）；<br>**INSTALL-2**：oDNA（cssDNA + 未修饰 `<50 bp` PIP，通常为 `40 nt`）+ 重组酶（NLS 主动入核，不依赖引物酶直接整合，随后 Polε/Polδ 补齐第二链）；<br>**INSTALL-2e**：增强型 oDNA（cssDNA + 3′-端化学修饰 **ePIP**）+ 工程化重组酶（抵御胞质 [[TREX1]] 外切酶降解，核内经 [[RNase H2]] 切割释放 3′-OH 引导快速补齐）。 |
| **蛋白尺寸与工程化改造** | 兼容 LSRs（Bxb1、Pa01、BceINT、SacINT、Dn29/superDn29）、RNA 引导重组酶（IS621 Bridge recombinase、ePiv）及 PiggyBac 转座酶；具体氨基酸长度/分子量**原文未报告**（`[背景补充]` WT Bxb1 约 500 aa / ~57 kDa）。<br>从 16 种 Bxb1 变体（A–P）筛选出最优 **St.eeBxb1**（变体 P：`N-bpNLS-Exin21-dStab-Bxb1(V74A, E229K, V375I)-dStab-C`）及结合带状工程化的 **St.reBxb1**（体内存活与整合表现最佳）；对照变体含 `I87L/A369P/E434G` 与 `A315R`。 |
| **供体拓扑、制备与修饰** | **制备方法**：(1) M13 噬菌体辅助质粒法（XL1-Blue 发酵 24 h，产率 ~10 μg ml⁻¹ 菌液，`A260/280 ≈ 1.8`，`A260/230 > 2`）；(2) 优化酶法“缺口-消化（nick-and-digest）”（`Nt.BbvCI` 50 U + ExoIII 50 U + ExoI 100 U，37 °C 90 min → 80 °C 20 min，**完全去除 M13 起源序列**）。<br>**退火比例**：常规体外/细胞实验 cssDNA:PIP = 1:5（95 °C 3 min 缓冷至 10 °C）；体内 LNP 实验 1:3；iPSC/PiggyBac 实验 1:2。<br>**ePIP 化学结构**：5′—`att` 互补区—单 **RNA 碱基**（G）—**3×PS**（硫代磷酸键）—**Inv-dT**（3′ 反向脱氧胸苷封端）—3′。<br>**CpG 最小化**：原始 oDNA CpG 含量 **11.7%** → CpG-min oDNA **4.42%**。<br>**载荷规模**：验证 2 kb、2.5 kb、4.8 kb（*ABCD1*）至 **6 kb**，突破 AAV 4.7 kb 极限。 |
| **靶向与识别约束** | **双步/一锅着陆垫模式**：需通过 Cas9 RNP HDR（`RAB11A`）、PASSIGE（PE7 + twinPE，`AAVS1`/`ACTB`）或 Click Editing（*ABCD1* 内含子 1）预装 `attP`/`attB`。<br>**免着陆垫内源直写模式**：Dn29/superDn29 直接靶向人内源 `attH1` 位点；IS621/ePiv 由非编码 RNA 编程靶向；PiggyBac 需双端 ePIP 同时复性左/右 ITR 及 `TTAA` 剪切基序。 |
| **在靶整合效率（体外与细胞）** | **HEK293T 裂解液动力学**：dsDNA 7.20%、oDNA 6.35% vs cssDNA 0.028%（oDNA 较 cssDNA 高 **~225 倍**）。<br>**HEK293T 直接内源整合**：superDn29 靶向 `attH1` 达 **4.0%**（oDNA）vs 2.7%（dsDNA，**1.4×**）。<br>**递送时序优化（HEK293T）**：先转染重组酶质粒 36 h 后递送 oDNA 较 dsDNA 提升 **3.18×**；mRNA 共递送提升 **1.53×**。<br>**G2/M 周期阻滞（35 ng ml⁻¹ Nocodazole）**：INSTALL-2 不受阻滞影响，较 dsDNA 高 **3.8×**（dsDNA 降幅近 2×）。<br>**原代人 T 细胞（一锅法 Cas9 HDR + Bxb1，*RAB11A*）**：INSTALL-2e 绝对整合 **6.59%** vs dsDNA **1.57%**（**4.2×**），较 INSTALL-2 提升 **1.6×**。<br>**人 iPSC（Day 16 GFP+）**：INSTALL-2e **8.49%** vs dsDNA **4.57%**（**1.9×**），INSTALL-1 仅 **0.74%**。<br>**原代人 T 细胞（PASSIGE: PE7 + St.eeBxb1，*AAVS1* site 2）**：INSTALL-2e 达 **15.72%** 着陆垫转化率（**2.19%** 绝对整合），较 dsDNA（0.04% 整合）提升 **54.8×**，较 bpNLS-Bxb1（0.47% 整合）提升 **4.66×**；且 dsDNA 导致 PE `attP` 写入效率暴跌 **9.4–10.8×**。<br>**原代人肝细胞（PHHs，有丝分裂后细胞）**：仅 INSTALL-2e 检出 ~0.35–0.4% 绝对整合（~8–9% `attP` 转化），dsDNA/INSTALL-1/INSTALL-2 均接近 0%。 |
| **体内整合效率与耐受性** | **P3 新生 `attP` 小鼠（MC3-LNP 眶后静脉，Day 0 + Day 7 重复给药）**：1.5 mg kg⁻¹ INSTALL-2e oDNA + 1.5 mg kg⁻¹ mRNA，**St.reBxb1 全肝整合逼近 1%**（约 0.6%–1.0%，较 0.3 mg kg⁻¹ dsDNA 提升 **15.8×**），St.eeBxb1 提升 **22.5×**；**100% 存活**（单次耐受最高至 2 mg kg⁻¹），而 dsDNA 0.7/1.4 mg kg⁻¹ 分别于第 3/1 天 **100% 致死**，0.3 mg kg⁻¹ 重复给药致死率仍达 **31.3%**。<br>**8 周龄成年 `attP` 小鼠（MC3-LNP 尾静脉）**：1.5 mg kg⁻¹ INSTALL-2e + St.reBxb1 100% 存活且第 6–7 天恢复体重，全肝整合约 **0.023%**（Sanger 验证精确 `attR` 接头），而 dsDNA >0.5 mg kg⁻¹ 即致严重体重下降与死亡（1.5 mg kg⁻¹ 第 2 天 100% 致死）。 |
| **先天免疫抑制与生理指标** | **原代人 T 细胞**：dsDNA 诱导 TNF 升高 **~4.6×**、高剂量活细胞减少 **~25%**；cssDNA 接近 Mock。<br>**CD-1 小鼠（5 μg 流体力学尾静脉，6 h）**：dsDNA 诱导血浆 IL-6 升高 **~41×**；cssDNA 接近对照。<br>**转录组（6 h RNA-seq，\|log₂FC\|>1, FDR<0.05）**：原代人 T 细胞 dsDNA **586 DEGs** vs INSTALL-2e **30 DEGs**；THP-1 巨噬细胞 dsDNA **134 DEGs** vs INSTALL-2e **8 DEGs**（无显著 GO 通路富集）；原代人角质形成细胞 HEKa 中 dsDNA 诱导 *IL6* mRNA 较 cssDNA/oDNA 高 >3×。<br>**体内免疫与血液学（6 h）**：肝脏 `p-STING` MFI 与 CD68⁺ 巨噬细胞浸润在 INSTALL-2e 组接近 PBS/mRNA 对照；dsDNA 引起血液异常黏稠、可采血量骤降及外周单核细胞/血小板耗竭，INSTALL-2e 完全正常；CpG-min oDNA（4.42%）进一步将成年鼠血浆 IL-6、IFNβ、TNF、CXCL1 压低至接近检出限。 |
| **保真度、脱靶与安全性** | **第二链合成保真度**：Nanopore R10.4.1 长读长测序（37.2万–39.7万 reads）显示 INSTALL-1/2 错误率与未转染模拟整合质粒对照无差异（均 ~1.8% 测序本底），证实由高保真 Polε/Polδ 执行。<br>**基因组随机捕获**：HEK293T 传代 4 周后 ddPCR 显示 cssDNA 基因组随机捕获率低于 dsDNA。<br>**全基因组脱靶**：原代 T 细胞 PASSIGE 靶向检测 4 个既往预测脱靶位点（OT1–OT4）均为 **~0%**；改良 UDiTaS 全基因组分析显示 INSTALL-2e 检出 7 条在靶读长、**0 条脱靶读长**。 |
| **递送体系与实验模型** | **离体递送**：Lonza 4D-Nucleofector（T 细胞 EO-115 / EH-115，K562 FF-120，THP-1 巨噬细胞 EA-100）、TransIT-X2 / TransIT-mRNA（HEK293T/HeLa/HCT-116）、Lipofectamine MessengerMAX（PHHs）。<br>**体内 LNP 配方**：DLin-MC3-DMA : Cholesterol : DOPE : DMG-PEG2k = **50 : 38.5 : 10 : 1.5**（摩尔比），总脂质:核酸 = **34:1（w/w）**；粒径 **150–160 nm**，PDI **0.078–0.112**，Zeta 电位近中性，RiboGreen 包封率 **>80%**；mRNA 与 DNA 供体**分别包封后共注射**。<br>**mRNA 修饰**：N1-甲基假尿苷（体外）或 CELLSCRIPT 全假尿苷 + 100% Cap 1 + >200 nt poly(A) + dsRNA 清除（体内/T 细胞）。 |

## 3. 正文核心图表逐 Panel 深度拆解

### 3.1 Figure 1：dsDNA 与 cssDNA 的先天免疫激活差异及自然界启示

![p06_tou2026_fig1](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_fig1.webp)

Figure 1 从第一性原理确立了使用 cssDNA 替代 dsDNA 作为重组酶供体的免疫学依据与进化生物学灵感：

- **Panel a–c（核心矛盾与单链优势）**：经典重组酶（识别 `attP`/`attB`）与转座酶（识别 LTS/RTS）均以 dsDNA 为底物（a）；但 dsDNA 在胞质触发 cGAS–cGAMP–STING（驱动 NF-κB/IRF3 转录）与 AIM2 炎性小体（b）。相比等质量 dsDNA，cssDNA 天然具备四大物理与免疫学优势（c）：(1) 规避 cGAS（亲和力低 >10 倍）、IFI16 与 AIM2；(2) **同等质量下摩尔拷贝数翻倍（2× copies）**；(3) 结构更柔韧利于核定位；(4) 胞内滞留半衰期更短，降低长期毒性与随机整合风险。唯一障碍在于其单链构象无法被依赖双链底物的重组酶直接识别。
- **Panel d（自然界原核病毒的两种整合范式）**：作者系统梳理了自然界环状单链 DNA 病毒整合入细菌双链基因组的两条进化路径：(1) **先合成第二链再整合**（左路）：病毒 cssDNA 经宿主 DNA 聚合酶（DNAP）引物合成并复制为双链复制型，随后由病毒重组酶催化 `attP × attB → attL/attR` 整合；(2) **先整合再合成第二链**（右路，如霍乱弧菌 CTXφ 噬菌体与整合子）：cssDNA 自身形成局部发夹双链 `attP` 结构，由细菌重组酶直接将其单链基因组整合入宿主 `dif` 位点，随后由宿主 DNAP 补齐互补链。这两条天然路径直接催生了 INSTALL-1 与 INSTALL-2 的架构设计。
- **Panel e–g（免疫健全原代人 T 细胞验证）**：在原代人 T 细胞中电转 1 μg 或 3 μg 噬菌体法制备的 cssDNA 与等质量 dsDNA（e）。dsDNA 呈剂量依赖性诱导促炎核心因子 TNF 分泌激增 **~4.6 倍**，且 3 μg 高剂量导致 7-AAD 活细胞率下降 **~25%**；而 cssDNA 即便在提供 **2 倍分子拷贝数**的高剂量下，TNF 水平与细胞活力均与 Mock 电转无显著差异（f–g）。
- **Panel h–i（免疫健全小鼠体内验证）**：向 6 周龄成年 CD-1 小鼠流体力学尾静脉注射 5 μg dsDNA 或 cssDNA，6 h 后检测血浆 IL-6。dsDNA 引发高达 **~41 倍**的 IL-6 爆发（>2,000 pg ml⁻¹），而 cssDNA 几乎完全静默（接近 Mock 与注射前基线）。

### 3.2 Figure 2：INSTALL-1/2 分子机制、体外动力学、保真度与广谱酶学兼容性

> [!tip] 机制直觉类比：被动等待“铺路” vs 随身携带“预制桥面板”
> INSTALL-1（裸 cssDNA）相当于先将施工材料运入核内，被动等待细胞自身的筑路队（内源引物酶 PRIM1/PRIMPOL）从零铺设完整双车道（全长第二链），然后重组酶才开始吊装整合——在筑路队人手不足的细胞（如 iPSC 或静息细胞）中极易陷入停滞。INSTALL-2（oDNA）则是预先在单链环上卡装一块 `<50 bp` 的“预制桥面板”（PIP 寡核苷酸），重组酶一进入胞质即可识别并利用自身的核定位信号（NLS）将其“主动拖入”细胞核，完全绕过引物酶限速步骤，直接完成整合后再由高保真聚合酶 Polε/Polδ 顺着单链缺口无缝填平第二链。

![p06_tou2026_fig2](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_fig2.webp)

- **Panel a–c（INSTALL-1 与 INSTALL-2 机制对比）**：INSTALL-1 依赖被动入核 → PRIM1/PRIMPOL 引物合成 → Polε/Polδ 合成完整 dsDNA → 重组酶整合（a）；INSTALL-2 通过将 `<50 bp` 的 PIP 退火至 cssDNA 形成局部双链 oDNA（b），赋予其三大动力学优势：重组酶即时结合、NLS 介导的主动入核、以及**不依赖引物酶的直接整合**（随后由 Polε/Polδ 高保真补齐第二链，c）。
- **Panel d–f（细胞内分子内重组与体外 3′-P 消融验证）**：在 K562 细胞中共电转 Bxb1 mRNA 与同时携带 `attP`/`attB` 的 cssDNA 或双 PIP 退火 oDNA（d），24 h 后诊断性 PCR 显示 oDNA 产生清晰的 ~250 bp `attL` 重组条带，而裸 cssDNA 条带极其微弱（e）。更关键的机制证据来自 Extended Data Fig. 2a–b 与 Fig. 2f：在含 Bxb1 的 HEK293T 裂解液中，即使将 PIP 的 3′-端以**磷酸基团（3′-P）完全封闭**（彻底阻断任何聚合酶以 PIP 为引物延伸第二链），INSTALL-2 依然产生强烈的正确 `attL` 整合产物（Sanger 测序精确验证，f），**直接证实重组酶可在第二链合成之前直接催化单链供体整合**。
- **Panel g–h（体外整合动力学）**：等摩尔浓度下（g），dsDNA 与 oDNA 均表现出快速的初始整合爆发并趋于平台（最高分别达 **7.20%** 与 **6.35%**），而裸 cssDNA 在全程 480 min 内几乎无整合（最高仅 **0.028%**，较 oDNA 低 **~225 倍**，h），从酶动力学层面证实局部双链 `att` 位点的不可或缺性。
- **Panel i–j（长读长测序验证第二链合成高保真度）**：针对 HEK293T 中质粒靶向整合产物进行 Oxford Nanopore R10.4.1 长读长测序（37.2万–39.7万 reads），INSTALL-1 与 INSTALL-2 的平均错误率与未经细胞转染的合成模拟对照质粒完全一致（均约 1.8% 平台本底错误率），说明宿主高保真复制型聚合酶（Polε/Polδ）主导了第二链补齐过程，未引入显著聚合酶错配。
- **Panel k–m（跨越重组酶系统发育树的广谱兼容性）**：作者采用无 M13 起源的“缺口-消化”法制备供体，在免疫缺陷的 `attB` HEK293T 细胞系中系统测试了系统发育树上分布广泛的 LSRs（Bxb1、BceINT、Pa01、SacINT，k–l），oDNA 在所有酶中均稳定优于 dsDNA（即便在 cGAS 缺陷的 HEK293T 中亦然）。进一步地，针对可直接靶向人类基因组内源 `attH1` 位点（无需预装着陆垫）的 **Dn29** 及其增强版 **superDn29**，oDNA 使 superDn29 整合率达到 **4.0%**（dsDNA 为 2.7%，提升 **1.4×**，m）。此外，补充数据证实 INSTALL 同样兼容 RNA 引导的 **IS621 Bridge 重组酶**与工程化 **ePiv** 倒位酶。
- **Panel n（供体半衰期与酶表达动力学的时序对齐）**：由于 cssDNA/oDNA 在胞内半衰期短于 dsDNA，若与重组酶质粒同时共转染（质粒需先转录翻译导致酶表达滞后），oDNA 尚未等到酶达峰即已部分降解（此时相对 dsDNA 反而 <1×）。当改为**mRNA 共递送**（快速翻译，提升 **1.53×**）或**先表达重组酶 36 h 再序贯递送 oDNA**（提升 **3.18×**）以最大化酶与供体的时间窗口重叠后，oDNA 的效率优势被彻底释放。

### 3.3 Figure 3：ePIP 化学防降解设计、St.eeBxb1 蛋白工程与体内 MC3-LNP 可重复给药

![p06_tou2026_mech2](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_mech2.webp)

> [!tip] 原理插图导读
> 上图完整呈现了 INSTALL 从第一代裸 cssDNA 到第三代 INSTALL-2e 的工程化跃迁，并放大解析了 **ePIP（enhanced PIP）** 的“胞质铠甲 + 核内定点解锁”双功能化学设计：未修饰 PIP 的 3′-OH 末端在免疫健全细胞（高表达胞质 3′→5′ 外切酶 [[TREX1]]）中极易被迅速啃噬降解；ePIP 在 3′-端依次引入 `Inv-dT` 反向封端与 `3×PS` 硫代磷酸修饰构筑防降解屏障，并在其上游埋入单个 **RNA 碱基（G）**。一旦 oDNA 被 NLS-重组酶带入细胞核，核内富集的 **RNase H2** 会精准识别并切开该 DNA–RNA 杂合位点，卸掉 3′-端修饰帽并释放游离 `3′-OH`，随即高效招募 Polε/Polδ 沿环状单链完成第二链补齐。

![p06_tou2026_fig3](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_fig3.webp)

- **Panel a–c（多细胞系与细胞周期非依赖性入核验证）**：在 dsDNA 感应受损的 HeLa（2.6×，a）与 HCT-116（1.5×，b）细胞中，INSTALL-2 均持平或显著优于 dsDNA；在 HeLa 中 INSTALL-2 大幅领先 INSTALL-1，提示细胞内引物酶/核酸酶本底决定对 PIP 的依赖度。在 35 ng ml⁻¹ Nocodazole 诱导 G2/M 期阻滞（非分裂状态）的 HEK293T 细胞中（c），dsDNA 整合效率暴跌近 2 倍，而 INSTALL-1 与 INSTALL-2 几乎完全不受影响（INSTALL-2 较 dsDNA 高 **3.8×**），强有力地证明单链/局部双链拓扑结构显著克服了传统 dsDNA 对有丝分裂核膜崩解的依赖。
- **Panel d–h（ePIP 机制与原代人 T 细胞、iPSC 一锅法整合）**：Panel d 展示 ePIP（5′—`Bxb1 attB`—`G(RNA)`—`C*G*A*C(3×PS)`—`Inv-dT`—3′）的核内 RNase H2 切割解锁路径。在免疫健全原代人 T 细胞中采用 Cas9 RNP HDR 预装 `attP`（`RAB11A` 位点）+ Bxb1 mRNA + 供体的一锅法反应（e），在各组 HDR 着陆垫写入率相当的前提下（Extended Data Fig. 4a），INSTALL-2e 实现 **6.59%** 绝对整合（dsDNA 仅 **1.57%**，提升 **4.2×**；较未修饰 INSTALL-2 提升 **1.6×**，着陆垫转化率提升 **3.5×**，f）。在人 iPSC 中整合 EF1α-GFP 载荷 16 天后（g–h），INSTALL-2e 达 **8.49%** GFP⁺（流式代表图 10.6%，较 dsDNA 4.57% 提升 **1.9×**），而裸 cssDNA（INSTALL-1）仅 **0.74%**，证明 iPSC 中引物酶活性极低，必须依赖 oDNA/ePIP 策略。
- **Panel i–l（无 DSB 的 PASSIGE 联用与 St.eeBxb1 蛋白工程）**：为彻底摆脱 Cas9 DSB 毒性，作者将 INSTALL 与 **PASSIGE**（PE7 mRNA + 双 pegRNA 写入 `attP` + Bxb1 重组酶）联用（i）。针对低剂量酶/供体条件（更贴近原代细胞与体内真实瓶颈），作者系统筛选了 16 种融合不同核定位信号（bpNLS/SV40/NPL）、稳定标签（果蝇 [[dStab]] / Exin21）与高活性突变的 Bxb1 变体（j 与 Extended Data Fig. 5b–e），锁定最优变体 **St.eeBxb1**（`bpNLS-Exin21-dStab-Bxb1(V74A, E229K, V375I)-dStab`）。在原代人 T 细胞 `AAVS1` site 2 开展 PASSIGE 一锅法实验（k–l）：
  - 使用传统 `bpNLS-Bxb1` 时，INSTALL-2e 较 dsDNA 提升 11 倍（着陆垫转化率 3.82%）；
  - 换用 **St.eeBxb1** 后，INSTALL-2e 着陆垫转化率跃升至 **15.72%**（绝对整合 **2.19%**），较 dsDNA（0.04% 整合）实现惊人的 **54.8 倍**提升，且较 `bpNLS-Bxb1` 提升 **4.66 倍**！
  - 尤为关键的是，Extended Data Fig. 5f 揭示了一个重要隐蔽机制：共递送 dsDNA 供体会引发强烈细胞应激，直接导致上游 PE7 写入 `attP` 着陆垫的效率暴跌 **9.4–10.8 倍**，而 INSTALL 供体完全保护了先导编辑的正常进行。
  - 全长 2.1 kb 接头 PCR（l）及 HEK293T 中 2 kb vs **6 kb** 载荷对比（Extended Data Fig. 5h–i）证实 INSTALL-2e 对大载荷无明显效率衰减，并成功在原代人肝细胞（PHHs，有丝分裂后细胞）中检出唯一可测的整合信号，以及在 *ABCD1* 内含子 1 实现 4.8 kb 治疗性外显子 2–11 融合蛋白的高水平表达。
- **Panel m–q（非病毒 MC3-LNP 体内递送、可重复给药与全肝精准整合）**：采用 FDA 批准的 DLin-MC3-DMA 脂质纳米颗粒分别包封 Bxb1 变体 mRNA 与 DNA 供体（粒径 150–160 nm，包封率 >80%），向携带 *Rosa26*-`attP` 位点的 P3 新生小鼠眶后静脉注射（m）。
  - **急性毒性与剂量窗口（n）**：0.7 mg kg⁻¹ 或 1.4 mg kg⁻¹ dsDNA + 1 mg kg⁻¹ mRNA 分别在 3 天与 1 天内导致 **100% 死亡**；同等甚至高达 2 mg kg⁻¹（Extended Data Fig. 6e）的 INSTALL-2e oDNA（分子拷贝数为 dsDNA 的 2 倍）组小鼠 **100% 存活**且行为与 PBS 组无异。
  - **可重复给药与体内整合（o–q）**：利用非病毒 LNP 无衣壳中和抗体的天然优势，作者于 Day 0 和 Day 7 实施双剂给药（1.5 mg kg⁻¹ mRNA + 1.5 mg kg⁻¹ INSTALL-2e oDNA vs 最大耐受剂量 0.3 mg kg⁻¹ dsDNA）。即便 dsDNA 拷贝数比 oDNA 低 **10 倍**，重复给药仍造成 **31.3%** 死亡率，而 INSTALL-2e 组 **100% 存活**（o）。第 10 天取全肝 ddPCR 检测显示，INSTALL-2e 联合 **St.eeBxb1**（22.5×）与 **St.reBxb1**（15.8×，**全肝整合率逼近 1%**）显著超越几乎归零的 dsDNA 组（p），全长 2.1 kb 接头 PCR（q）与长读长/Sanger 测序确认了无疤痕精准插入。

### 3.4 Figure 4：单细胞/转录组级免疫逃逸证据、cGAS–STING 静默与 CpG 最小化消除 TLR9 残余激活

![p06_tou2026_fig4](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_fig4.webp)

- **Panel a–e（原代人 T 细胞与 THP-1 巨噬细胞早期转录组学）**：电转 St.eeBxb1 mRNA + 各供体 6 h 后行 Bulk RNA-seq（a）。火山图与维恩图（b–c）呈现压倒性反差：dsDNA 在原代 T 细胞与 THP-1 巨噬细胞中分别引发 **586 个**（465 上调 + 121 下调；注：Venn 图展示重叠关系 444+21 上调、142 下调，总计 586 个两倍以上 DEGs）和 **134 个** DEGs，弦图（d）与 GO 富集（e）显示其剧烈上调 *IFIT1/2/3*、*IDO1*、*ACOD1*、*RSAD2*、*OASL*、*IL6*、*MX1*、*ISG15* 等抗病毒干扰素刺激基因（ISGs）、炎症及凋亡通路。相反，INSTALL-2e 在 T 细胞仅引起 **30 个** DEGs，在巨噬细胞仅 **8 个** DEGs 且**无任何显著 GO 富集通路**。
- **Panel f–i（体内肝脏 `p-STING` 免疫荧光与全身血液学稳态）**：在 P3 新生鼠（0.7/1.5 mg kg⁻¹）及 8 周龄成年鼠（1 mg kg⁻¹）注射 LNP 6 h 后解剖取肝与采血（f）。肝脏切片 `p-STING`（磷酸化激活态 STING）免疫荧光定量（g–h）直接给出体内机制实锤：dsDNA 组肝脏呈现弥漫性极强 `p-STING` 荧光，伴随 CD68⁺ 单核/巨噬细胞大量浸润（Extended Data Fig. 8a–b）；而提供 2 倍拷贝数的 INSTALL-2e 组 `p-STING` MFI 与 PBS、mRNA-only 对照几乎持平。血液学检查进一步发现，dsDNA 组小鼠血液异常黏稠、可采血量急剧萎缩（提示毛细血管渗漏或弥散性凝血，i），且外周血单核细胞与血小板显著耗竭（Extended Data Fig. 8c）；INSTALL-2e 组各项生理指标完全正常。
- **Panel j–l（Olink 血浆蛋白组与 CpG 最小化彻底封堵 TLR9 残余信号）**：Olink Target-48 蛋白组检测证实 P3 小鼠经 dsDNA 处理后血浆 IL-6、IFNα、IFNγ、TNF、CXCL2、IL-22 暴涨，而 INSTALL-2e 接近基线（j）。然而，在成年小鼠 1 mg kg⁻¹ 高灵敏度多重流式因子检测中，作者敏锐地捕捉到原始 INSTALL-2e oDNA（CpG 含量 **11.7%**）仍诱导了轻度的 IL-6、TNF、CXCL1 残余升高（l）。作者提出精准假设：LNP 经内吞途径入胞时，**内吞体 [[TLR9]] 会识别单链 DNA 上残留的未甲基化 CpG 基序**（k）。于是团队将供体 CpG 比例压缩至 **4.42%**（CpG-min oDNA），结果彻底抹平了 IL-6、IFNβ、TNF 与 CXCL1 的残余波动，使其曲线与 PBS/mRNA 对照完全重合（l）！
- **Panel m（下一代 INSTALL 演进路线图）**：作者前瞻性指出三大协同优化方向：(1) **oDNA 工程化**（CpG 最小化 + 新一代化学修饰 ePIP）；(2) **递送载体优化**（开发适配单链 DNA 的下一代可电离脂质 LNP）；(3) **重组酶定向进化与重编程**（直接靶向内源基因座的免着陆垫重组酶）。

## 4. 系统机制流图与转化全景

下面的 Mermaid 流程图凝练了 INSTALL-2e 克服传统 dsDNA 两大生理障碍（先天免疫壁垒与入核/动力学壁垒）的完整分子闭环。

```mermaid
flowchart TD
    A["供体制备：M13噬菌体法 或 Nt.BbvCI+ExoIII/I 无起源酶法"] --> B["CpG最小化 cssDNA (4.42% CpG, 2-6 kb)"]
    B --> C["退火复性 ePIP (<50 bp, 含RNA碱基+3xPS+Inv-dT)"]
    C --> D["形成免疫隐身供体 oDNA (INSTALL-2e)"]
    D --> E{"胞内递送：电转 或 MC3-LNP (与mRNA分别包封)"}
    E --> F["内吞体阶段：低CpG含量规避 TLR9 识别"]
    F --> G["胞质阶段：单链主体+>10倍低亲和力 & <50bp短双链 规避 cGAS-STING / AIM2"]
    G --> H["3'端 3xPS+Inv-dT 抵御胞质 TREX1 外切酶降解"]
    H --> I["NLS工程化重组酶 (St.eeBxb1 / St.reBxb1) 结合局部双链 att 并主动牵引入核"]
    I --> J["不依赖引物酶与有丝分裂：直接催化单链供体整合入靶位点 (attP/attB/attH1)"]
    J --> K["核内 RNase H2 定点切割 ePIP 内 RNA 碱基，释放游离 3'-OH"]
    K --> L["招募宿主高保真 Polε / Polδ 完成第二链无缝补齐"]
    L --> M["高保真千碱基级精准基因写入 (支持体内LNP重复给药)"]
```

![p06_tou2026_mech3](../attachments/Zotero/touImmuneEvasiveDNA2026/p06_tou2026_mech3.webp)

> [!tip] 原理插图导读
> 上图全景式总结了 INSTALL 作为底层核酸供体平台的模块化扩展能力与临床转化蓝图。左侧展示其对四类酶学工具的无缝兼容——从经典与内源直写 LSRs（Bxb1、Pa01、BceINT、SacINT、superDn29）、无 DSB 着陆垫写入（PASSIGE、Click Editing）、RNA 引导重组与转座系统（IS621 Bridge 重组酶、ePiv、PiggyBac），到 Bxb1 的三代蛋白工程迭代（`bpNLS-Bxb1` → `St.eeBxb1` → `St.reBxb1`）。右侧勾勒出非病毒 MC3-LNP 分别包封共递送的转化路径：通过 Day 0/Day 7 可重复给药打破 AAV 的免疫天花板，最终面向 ClinVar 中 672 种多突变遗传病实现“突变无关型”大片段外显子替换（如 *ABCD1* 内含子 1 插入外显子 2–11）。

## 5. 横向技术对比与批判性审视

为清晰界定 INSTALL 在当前大片段基因写入技术版图中的生态位，下表将其与常规 dsDNA 重组酶、AAV 介导重组酶及传统 CRISPR–Cas9 HDR 进行多维工程对比：

| 对比维度 | 传统 dsDNA + LSR（如常规 PASSIGE） | AAV 供体 + LSR（如病毒型 PASTE/PASSIGE） | CRISPR–Cas9 + cssDNA HDR | **INSTALL-2e（CpG-min oDNA + St.ee/reBxb1）** |
| :--- | :--- | :--- | :--- | :--- |
| **核心先天免疫风险** | 极高（强烈激活 cGAS–STING、AIM2、TLR9；小鼠 >0.5 mg kg⁻¹ 致死） | 胞质免疫较低，但存在强衣壳适应性免疫与预存抗体 | 低（cssDNA 逃逸 cGAS/AIM2） | **极低（双重规避 cGAS–STING 与 TLR9；小鼠耐受至 2 mg kg⁻¹）** |
| **有效载荷上限** | 高（>10 kb，但越大入核越差） | 受限于衣壳容量（**≤4.7 kb**） | 中低（通常 ≤2–3 kb，随长度剧降） | **高（已验证至 6 kb，突破 AAV 上限）** |
| **DNA 双链断裂（DSB）** | 无（联合 PE 时） | 无（联合 PE 时） | **强依赖 DSB**（伴随大量 Indel 与染色体易位风险） | **无（联合 PASSIGE/Click Editing/Dn29 时）** |
| **细胞周期依赖性** | 强依赖有丝分裂（G2/M 阻滞效率降 ~2×） | 非分裂细胞可用 | 严格限于 S/G2 期（HDR 活性细胞） | **非分裂细胞兼容**（G2/M 阻滞不受影响；PHHs 有效） |
| **体内重复给药能力** | 极差（0.3 mg kg⁻¹ 重复给药致死率 31.3%） | **不可重复给药**（中和抗体阻断） | 受限于体内 HDR 低效 | **支持安全重复给药**（LNP Day 0/7 100% 存活） |
| **随机整合与产物纯度** | 较高随机基因组捕获 | 较高随机/串联体整合风险 | 竞争性 NHEJ 导致产物不纯 | **极低随机捕获，UDiTaS 0 脱靶读长，高保真全长整合** |

> [!warning] 当前局限性与待突破的工程瓶颈
> 尽管 INSTALL 完成了从“不可行”到“可行”的范式跨越，精读数据仍可识别四个关键现实局限，值得后续研究者重点攻关：
> 1. **体内绝对整合效率仍处早期概念验证水平**：P3 新生鼠经双剂 MC3-LNP 重复给药后全肝整合率逼近 ~1%，而 8 周龄成年鼠单剂全肝整合率仅 **~0.023%**（Extended Data Fig. 6j），在原代人肝细胞（PHHs）中联合 PASSIGE 的绝对整合率亦仅 ~0.35–0.4%。这距离多数代谢性肝病所需的治疗阈值（通常 5%–20% `[背景补充]`）仍有 1–2 个数量级的差距。
> 2. **供体半衰期短与双组分 LNP 递送时序难题**：oDNA 在体内代谢较快，本研究采用 mRNA 与 oDNA **分别包封**于 MC3-LNP 后共注射，无法保证每个肝细胞同步获得最佳比例的酶与供体；且未在体内系统验证“先递送 mRNA、待重组酶蛋白达峰后再递送 oDNA”的序贯 LNP 策略（体外已证明序贯可提升 3.18×）。
> 3. **CMC 生产与监管复杂度**：相较单一 dsDNA 质粒，INSTALL-2e 需要先制备高纯度无内毒素 cssDNA，再与化学修饰的 ePIP 精确退火复性并控制游离寡核苷酸残留；如何在 GMP 级别放大生产数克至千克级高纯度 CpG-min oDNA 仍具挑战。
> 4. **双步着陆垫的系统复杂度**：目前最高效的 Bxb1 体系在多数内源基因座仍需先借助 PE7/twinPE 或 Click Editing 写入 `attP`/`attB`，而直接靶向内源 `attH1` 的 superDn29 仅覆盖极少数天然伪位点；真正释放 INSTALL 临床潜力仍需与下一代可编程/重靶向 LSRs 或高效真核 Bridge 重组酶深度耦合。

## 6. 高阶深度自测题（含解析）

1. **机制辨析题**：在 Figure 2 的体外裂解液实验中，作者为何专门设计了一个 3′-端带磷酸基团（`3′-P`）封端的 PIP 对照？该实验与 Figure 3d 中 ePIP 引入 `RNA 碱基 + RNase H2 切割` 的设计在逻辑上是否存在矛盾？

> [!success]- 点击展开深度解析
> **完全不矛盾，两者分别揭示了“整合催化”与“整合后修复”两个独立时序步骤的分子机制：**
> 1. **`3′-P` 封端 PIP 实验（Extended Data Fig. 2a–b & Fig. 2f）**：目的是证伪“oDNA 必须先以 PIP 为引物合成完整双链才能被 Bxb1 整合”的假说。由于 `3′-P` 彻底阻断了 DNA 聚合酶的 3′-OH 延伸能力，却依然能高效产生正确的 `attL` 整合产物，从而铁证 **Bxb1 只需要局部 `<50 bp` 双链 `att` 区即可在第二链合成之前直接完成链交换与单链供体整合**。
> 2. **ePIP 引入 RNA 碱基（Fig. 3d）**：则是为了解决**细胞内动态环境**下的双重需求——在胞质中，3′-端必须被 `3×PS + Inv-dT` 严密封闭以抵御 3′→5′ 外切酶 **TREX1** 的降解（否则短 PIP 被啃噬殆尽，连局部双链都会丧失）；而在入核并完成整合（或准备补齐）后，虽然单链整合本身不依赖 PIP 作为引物，但通过核内富集的 **RNase H2** 精准切开 RNA 碱基、释放游离 `3′-OH`，即可直接将其转化为现成的高效复制引物，大幅加速 Polε/Polδ 对整合后单链环的第二链补齐，避免裸露单链在核内被修复系统切除或降解。这正是 INSTALL-2e 在 TREX1 高表达的原代人 T 细胞中表现远超未修饰 INSTALL-2（提升 1.6×）的根本原因。

2. **实验设计与数据解读题**：在原代人 T 细胞的 PASSIGE（PE7 + St.eeBxb1）一锅法实验中（Fig. 3k & Extended Data Fig. 5f–g），INSTALL-2e 相比 dsDNA 带来了 **54.8 倍**的绝对整合效率提升（2.19% vs 0.04%）。请结合正文与扩展数据，拆解这一惊人倍数背后的**三重乘数效应**。

> [!success]- 点击展开深度解析
> 54.8 倍的绝对整合提升并非单一因素所致，而是以下三重机制叠加产生的乘数效应：
> 1. **上游保护效应（9.4–10.8 倍）**：Extended Data Fig. 5f 明确显示，当与 dsDNA 共电转时，dsDNA 触发的剧烈 cGAS–STING 应激与细胞毒性（586 DEGs）严重抑制了上游 PE7 先导编辑机器的正常工作，导致 `attP` 着陆垫本身的写入效率暴跌 **9.4–10.8 倍**；而 INSTALL 免疫隐身供体完全保护了 PE7 的写入活性，为下游整合提供了高出近一个数量级的底物池。
> 2. **中游底物与防降解增益（约 4–5 倍）**：在已生成的 `attP` 着陆垫基础上，等质量 oDNA 提供 2 倍拷贝数、NLS 主动入核克服核膜屏障，叠加 ePIP 抵抗 T 细胞内高活性 TREX1 外切酶及核内 RNase H2 解锁，使着陆垫转化率大幅领先 dsDNA。
> 3. **下游酶学稳定与催化增益（4.66 倍）**：将普通 `bpNLS-Bxb1` 升级为融合果蝇稳定标签 `dStab`、`Exin21` 及活性突变（V74A/E229K/V375I）的 **St.eeBxb1**，在原代 T 细胞有限的表达窗口内显著提升了有效重组酶浓度与低剂量催化活性，最终在相同 INSTALL-2e 条件下再带来 **4.66 倍**的绝对整合跃升。

3. **转化医学与免疫学推理题**：在成年小鼠 MC3-LNP 体内实验中（Fig. 4l），为何在肝脏 `p-STING` 信号已经几乎归零的前提下，原始 INSTALL-2e oDNA 依然在血浆中诱导了轻度可测的 IL-6、TNF 与 CXCL1 升高？作者如何通过单一序列工程参数消除该残余免疫原性？这对未来临床级非病毒 DNA 药物的序列设计有何启示？

> [!success]- 点击展开深度解析
> 1. **解剖定位与感受器分流机制**：肝脏 `p-STING` 归零证明 oDNA 成功规避了**胞质** dsDNA 感受器（cGAS–STING）；但 LNP 递送核酸必然经过**内吞-内体（endosome）**途径。内体膜上的 **TLR9** 并不要求长双链构象，而是特异性识别单链或双链 DNA 上**未甲基化的 CpG 二核苷酸基序**（细菌噬菌体或质粒来源 DNA 的典型特征），通过 MyD88–NF-κB/IRF7 轴诱导残余炎性因子释放。
> 2. **序列工程解决方案**：作者对供体骨架与载荷进行密码子/非编码区优化，将 oDNA 的 CpG 含量从原始的 **11.7%** 压降至 **4.42%**（CpG-min oDNA），结果彻底消除了血浆 IL-6、IFNβ、TNF 与 CXCL1 的残余升高，使其与 PBS/mRNA 对照无异。
> 3. **临床转化启示**：正如 2005 年 Karikó 与 Weissman 通过 N1-甲基假尿苷修饰规避内体 TLR7/8 从而催生 mRNA 药物革命一样，未来临床级非病毒 DNA 治疗载体必须贯彻**“拓扑隐身（规避胞质 cGAS/AIM2）+ 序列去 CpG 化（规避内体 TLR9）+ 末端化学防护（规避胞质 TREX1）”**的三维免疫工程准则。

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
