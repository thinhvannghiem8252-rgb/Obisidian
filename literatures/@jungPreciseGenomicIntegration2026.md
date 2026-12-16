---
title: Precise genomic integration of large DNA fragments by donor-directed annealing using prime editing
tags:
- Literature/GeneEditing
- gene-editing/large-fragment-integration
- gene-editing/prime-editing
- gene-editing/dna-repair
- gene-editing/car-t
- gene-editing/in-vivo-delivery
authors:
- Hojun Jung
- Bada Jeong
- Yong-Woo Kim
- Chanju Jung
- Seoho Lee
- Heesoo Uhm
- Hyoungrak Kim
- Ye Eun Oh
- Yoonseo Park
- Yeji Lee
- Miseung Kang
- Hyeon Woo Im
- Doyoon Kim
- Soyoon Lee
- Yohan Kim
- Kyungho Choi
- Sangsu Bae
journal: Nature Biotechnology
year: 2026
published: '2026-08-28'
doi: 10.1038/s41587-026-03301-2
status: 精读完成
related: []
collections:
- 基因编辑/3. CRISPR 编辑拓展与先导编辑
citekey: jungPreciseGenomicIntegration2026
zotero-key: 29SV83L7
zotero_uri: zotero://select/library/items/29SV83L7
---

# Precise genomic integration of large DNA fragments by donor-directed annealing using prime editing

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/29SV83L7)
> - **PDF 附件**：[Jung 等 - 2026 - Precise genomic integration of large DNA fragments by donor-directed annealing using prime editing.pdf](file:///C:/Users/yang/Zotero/storage/YD2T6CFU/Jung%20%E7%AD%89%20-%202026%20-%20Precise%20genomic%20integration%20of%20large%20DNA%20fragments%20by%20donor-directed%20annealing%20using%20prime%20editing.pdf)
> - **Citekey**：`@jungPreciseGenomicIntegration2026`

---

> [!abstract] 文献核心摘要与学术定位
> **论文标题**：*Precise genomic integration of large DNA fragments by donor-directed annealing using prime editing*
> **作者团队**：Hojun Jung、Bada Jeong、Yong-Woo Kim（共同一作）……Kyungho Choi、Sangsu Bae（通讯作者，韩国首尔国立大学医学院）
> **发表期刊与标识**：*Nature Biotechnology* (2026)，收稿 2026-07-12，接收 2026-08-07，DOI: `10.1038/s41587-026-03301-2`
>
> **核心突破**：在人类细胞中不引入[[双链断裂|Double-Strand Break, DSB]]的前提下同步实现“兆碱基（Mb）级内源序列切除”与“多千碱基（kb）级外源片段精准替换”长期是基因编辑领域的技术空白。本研究提出[[先导组装|Prime Assembly, PA]]系统（包含 **SF-PA**、**SFn-PA** 与 **DF-PA** 三种构型），利用 PE7（nCas9–MMLV RT–La）在基因组靶位点与供体 DNA 上同步逆转录合成互补的单链 3′-翼片（3′-flap），借由类似体外 Gibson 组装（Gibson assembly）或点击化学（click chemistry）的核酸互补退火锚定供体，驱动细胞内 **RAD51 依赖性类[[合成依赖性链退火|Synthesis-Dependent Strand Annealing, SDSA]]通路**完成大片段整合与替换。PA 兼容环状质粒 dsDNA、线性 dsDNA 及[[环状单链DNA|Circular Single-Stranded DNA, cssDNA]]（载荷 1.0–6.5 kb），在 HEK293T 细胞内源位点实现高达 **57.8%** 的 2.9 kb 片段替换效率（长读长精准整合占比最高 **93.7%**，靶点非预期编辑率仅 **0.4%–0.6%**，全基因组脱靶整合 **<0.06%**）；同时验证了 **1 Mb** 级大片段同步敲除替换、跨染色体易位、多类单基因遗传病（*HTT*、*ALB*/*F9*、*GSDME*、*SLC39A14*）修正、无病毒原代人[[嵌合抗原受体T细胞|Chimeric Antigen Receptor T Cell, CAR-T]]精准工程（最高 **28.1%**）及小鼠肝脏体内整合（**4.3%**）。

## 一、研究背景与领域痛点

人类单基因遗传病常由散布在数 kb 乃至更长基因组区域内的异质性致病突变或[[短串联重复序列|Short Tandem Repeats, STRs]]异常扩增引起。现有精准基因编辑工具在“片段尺度”与“基因组安全性”之间面临显著权衡：

1. **短尺度无 DSB 工具的容量瓶颈**：碱基编辑器（Base Editors, BEs）仅能修正单碱基置换；常规[[先导编辑|Prime Editing, PE]]可修复数十 bp 级别的插入/缺失（indel），衍生工具如 twinPE、模板跳跃先导编辑（template-jumping PE）与 GRAND editing 虽将替换能力拓展至数百 bp，仍难以实现 kb 级外源基因精准插入；而 Prime-Del、Amplification Editing 与 PE 倒位工具仅能重排内源序列，无法同步引入外源治疗载荷。
2. **DSB 依赖型整合工具的遗传毒性**：基于 Cas9 核酸酶的[[同源定向修复|Homology-Directed Repair, HDR]]、非同源末端连接（NHEJ）、[[微同源介导末端连接|Microhomology-Mediated End Joining, MMEJ]]、[[同源介导末端连接|Homology-Mediated End Joining, HMEJ]]以及 PE 辅助的 PAINT 3.0 均依赖 DSB 触发修复，不可避免地在靶位点产生高比例 indel（本研究基准测试中达 **45.0%–65.4%**），并诱发大片段缺失、染色体截断及 p53 介导的细胞死亡。
3. **双步重组酶体系的效率损耗与脱靶风险**：PE 联用丝氨酸整合酶系统（如 PASTE、eePASSIGE）虽避免 DSB，但需分两步先安装着陆坪（*attB*）再由 Bxb1 重组酶介导载荷整合，易出现大量仅安装 *attB* 却未完成载荷整合的“半成品”副产物（本研究基准测试中 eePASSIGE 失败率高达 **78.8%**），且重组酶可能识别基因组内源假 *attP* 位点引发脱靶整合（单一脱靶位点占比达 **4.0%**）。

## 二、核心工程参数速查表

> [!info] 全文工程参数提取总表（正文 + Methods + Extended Data）
> 以下参数严格依据论文正文、Methods 及 Extended Data Fig. 1–10 核实提取；原文未披露的理化参数标注为“原文未报告”，补充的领域背景知识标注 `[背景补充]`。

| 维度 | 具体工程指标 | 论文实测参数 / 架构细节 |
| :--- | :--- | :--- |
| **核心效应蛋白架构** | 编辑器版本与结构域 | **PE7**（`pCMV-PE7`, Addgene #214812）：SpCas9(H840A) 切口酶（nCas9）– 工程化 MMLV 逆转录酶（MMLV RT）– 内源小 RNA 结合蛋白 **La**（稳定 pegRNA 3′-末端）；对比变体包括 PEmax 与 PE7-SB2（共表达 MLH1-SB 抑制 MMR） |
| **蛋白尺寸 / 编码长度** | 氨基酸数与分子量 | 原文未报告具体蛋白氨基酸数与 kDa；`[背景补充]` PE7 全长约 ~2,200 aa（~6.6 kb 编码序列，超出单 AAV 4.7 kb 包装上限，故本文采用质粒或体外转录 mRNA 递送） |
| **引导 RNA 体系** | 三种构型元件组合 | **SF-PA**：2 条[[先导编辑引导RNA|pegRNA]]（基因组 Flap A + 供体 Flap A′）；**SFn-PA**：2 条 pegRNA + 1 条下游同源区对侧链切口 ngRNA；**DF-PA**：4 条 pegRNA（基因组 Flap A/B + 供体 Flap A′/B′）；质粒载体为 `pU6-pegRNA-GG-acceptor`（#132777）与 `pRG2`（#104174） |
| **3′-Flap 退火约束** | 长度与 G+C 含量 | 测试范围：长度 0–50 nt（30–50 nt 以 5 nt 细化步进），G+C 含量 20%–80%；最优窗口为 **30–50 nt** 与 **60%–80% GC**；全文标准化工程参数定为 **40 nt、60% G+C** |
| **同源臂与间距约束** | 同源臂长度与跨度 | **SF/SFn-PA** 测试同源臂 100–2,000 bp，最优为 **1,000–2,000 bp**（标准定为 **1,000 bp**），Flap–同源区距离最高验证至 **11 kb**；**DF-PA** 无需同源臂，最优短距为 **100–200 bp**，但可拓展至 **100 kb**（2.5%）与 **1 Mb**（1.9%） |
| **兼容供体类型** | 核酸骨架与构型 | ① 环状双链质粒 DNA（`pUC19` 骨架，主打，免 PCR 与体外酶切）；② 线性 dsDNA（PCR 产物，*AAVS1* dPCR：SF-PA ~8.5%、SFn-PA ~11.5%、DF-PA ~21.3%）；③ 环状单链 DNA（cssDNA，经 Nt.BbvCI/Nb.BbvCI + Exo III 制备并退火 130 nt 硫代磷酸酯修饰寡核苷酸，dPCR 0.4%–1.2%） |
| **载荷容量与最高效率** | 插入片段上限与峰值 | 测试载荷 **1.0–5.1 kb**（SF/SFn-PA）与 **1.0–6.5 kb**（DF-PA）；HEK293T *HEK4* 位点 2.9 kb 供体 dPCR 整合效率最高达 **57.8%**（DF-PA）；*HTT* 外显子 1 替换 dPCR 达 **57.8%**（SFn-PA）；CMV-copGFP 流式峰值达 **73.8%**（SFn-PA @ 2 kb）与 **70.3%**（DF-PA @ 100 bp） |
| **整合精准度（长读长）** | Nanopore UMI 测序 | 在整合读长中，精准无损整合占比：**SF-PA 93.7%**、**SFn-PA 84.3%**、**DF-PA 77.5%**；占总读长比例分别为 6.6%、15.7%、12.9%（对应受损整合为 0.5%、2.9%、3.8%）；DF-PA 特有“不完全 Flap 伴随中间基因组缺失”占总读长 **6.4%** |
| **副产物与脱靶安全性** | Indel 与全基因组脱靶 | 靶点非预期编辑率（深度测序）：**SF-PA 0.6%**、**SFn-PA 0.6%**、**DF-PA 0.4%**（对比 Cas9 DSB 工具 45.0%–65.4%）；改良 GUIDE-seq 原理全基因组脱靶整合分析：三种 PA 均无任何超过 **0.06%** 总读长的显著脱靶位点（*AAVS1* 靶点捕获 5,170–6,855 reads） |
| **递送体系与验证模型** | 体外、原代与体内 | ① 细胞系（HEK293T、HEK293、HeLa、Huh7）：jetOPTIMUS 脂质体转染（总 DNA 620 ng/48 孔）；② 悬浮/小鼠细胞（K562、Hepa-1c1c7）：Neon NxT 电转（1,240 ng）；③ 原代人 T 细胞：Lonza 4D-Nucleofector（EO-138）+ **B1mix** 缓冲液，共电转 **6 µg PE7 mRNA**（N1-甲基假尿苷全替代 + CleanCap AG + 119 nt poly(A)）+ 1 µg 供体质粒 + pegRNA 质粒；④ 小鼠体内（4–8 周龄雌性 C57BL/6J）：尾静脉高压水动力注射（10% 体重生理盐水，5–7 s，共 4 质粒：40 µg PE7 + 20 µg 供体 + 合并 pegRNA 质粒） |
| **关键突变与消融实验** | 通路抑制、敲低与变体 | ① **PE 变体**：PE7 较 PEmax 提升 3–10 倍以上，PE7-SB2（抑制 MLH1）无增益（证实 MMR 非依赖）；② **切口方向消融**：SFn-PA 切口改至靶链（upper-ngRNA）则增益消失；③ **小分子抑制**：B02（RAD51）剂量依赖性显著抑制，AZD7648（DNA-PKcs）微弱降低，ART558（Polθ）无影响；④ **13 基因 siRNA**：敲低 *RAD51*/*BRCA1*/*BRCA2*/*DNA2*/*HELQ*/*LIG3* 降效，敲低 *LIG4*/*POLQ* 反而升效；⑤ **周期阻滞**：5 µM Palbociclib（G1 阻滞）下仍保留整合活性，但 SFn-PA 与 DF-PA 显著下降 |

## 三、核心分子机制深度拆解

### 3.1 三大 PA 构型与供体导向退火原理

> [!tip] 机制直觉类比：细胞内的“双端活扣分子拉链”与 Gibson 组装
> 传统同源定向修复（HDR）如同在拥挤的车间里把一根受损的钢管完全锯断（产生 DSB），再指望一根漂浮在远处的备用钢管（供体 DNA）碰巧飘过来对齐焊牢——不仅碰撞概率极低，而且锯断的管口极易被急躁的焊工（c-NHEJ）胡乱粘死留下伤疤（indel）。
> **Prime Assembly (PA)** 则彻底绕开了“锯断钢管”的步骤：它利用 PE7 这台分子打印机，直接在原位钢管（基因组）和备用零件（供体质粒）的接口处各自打印出一段 40 nt 长、富含 G+C 的“魔术贴 / 尼龙搭扣”（互补 3′-Flap A 与 A′）。两者一经相遇便以极高的热力学亲和力精准扣合（供体导向退火），将原本低浓度扩散的供体质粒物理锚定在靶位点旁，随即以供体为蓝图顺势延伸合成新链：
> - **SF-PA** 在另一端借助 1 kb 同源臂完成“单扣锚定 + 同源链入侵”；
> - **SFn-PA** 在下游同源区对侧链轻轻划开一道微口（ngRNA），释放双螺旋拓扑张力，让新合成链更轻松地滑入置换；
> - **DF-PA** 则在两端同时打印两对不同的魔术贴（A/A′ 与 B/B′），双向延伸出的两条互补新链在细胞内直接拉合配对，如同分子生物学中经典的体外 **Gibson 组装（Gibson assembly）**，无需同源臂即可一步切掉中间长达 1 Mb 的旧区段并换入新载荷。

![c3p04_jung2026_mech1](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_mech1.webp)

> [!tip] 原理插图导读
> 上图全景对比了 **SF-PA**、**SFn-PA** 与 **DF-PA** 三种构型的四步分子流程（PE7 同步逆转录生成 3′-Flap → 互补退火锚定 → 供体模板 DNA 延伸与链入侵/配对 → 5′-Flap 切除连接与大片段精准替换）。工程选型上存在清晰的“精度—灵活性”权衡：**SF-PA** 具备最高连接保真度（93.7%）且仅需 2 条 pegRNA；**SFn-PA** 凭借下游同源区对侧链切口（注意必须切在对侧链，切在靶链无效）在保持 84.3% 高保真度的同时显著拔高整合效率，并在小鼠肝脏体内表现最佳；**DF-PA** 免除了供体同源臂构建负担，在体外大载荷整合、原代 CAR-T 及 100 kb–1 Mb 巨型敲除替换中独占优势，但伴随 6.4% 的不完全 Flap 缺失副产物。

从核酸热力学与动力学角度审视，PA 的高效性取决于三个耦合条件：
1. **pegRNA 3′-末端稳定性（La 蛋白的决定性作用）**：在 Extended Data Fig. 7a 的 *TRAC* 位点对比中，传统 PEmax 驱动 PA 的效率仅约 1%，而融合了内源 RNA 结合蛋白 La 的 **PE7** 将 DF-PA 效率跃升至 ~13%（提升超 10 倍）。这是因为 PA 需同时在基因组与质粒上合成长达 40 nt 的高 GC 3′-Flap，延长了 pegRNA 的 RTT 区段，使其极易受胞内 3′→5′ 外切酶降解；La 蛋白对 pegRNA 3′-polyU 尾的保护保障了足量全长 3′-Flap 的稳态供应。
2. **退火动力学阈值（长度 × GC 含量）**：3′-Flap 长度为 0–10 nt 时几乎无整合，20 nt 时开始显现，在 **30–50 nt** 进入平台峰值；当 GC 含量低于 40% 时退火热力学稳定性不足（$T_m$ 偏低），在 **60%–80% GC** 区间效率最高（但 80% GC 略低于 60% GC，提示过高 GC 可能引发 RTT 二级结构阻碍逆转录延伸）。因此 **40 nt + 60% GC** 成为兼顾逆转录流畅度与链间杂交亲和力的帕累托最优解。
3. **拓扑与链入侵促进（SFn-PA 的对侧切口效应）**：在 SFn-PA 中，ngRNA 必须在下游同源区的**对侧链（opposite strand）**引入切口才能显著增强效率；若改在靶链（upper-ngRNA）引入切口，效率退化至与 SF-PA 无异（Extended Data Fig. 2b–c）。这表明对侧链切口通过释放双链 DNA 的局部超螺旋约束并暴露互补单链，大幅降低了 RAD51 介导同源链入侵形成 D-loop 的活化能垒。

### 3.2 细胞内 DNA 修复通路机制与竞争调控网络

> [!tip] 机制直觉类比：精密装配线上的“总工程师”与“抢单外包队”
> 当互补 3′-Flap 扣合且 DNA 聚合酶沿供体延伸出长单链后，这根悬空的单链中间体成为细胞内多条 DNA 修复通路争夺的底物。**RAD51/BRCA1/BRCA2** 如同精密装配线的总工程师，给单链套上刚性核蛋白导轨并将其精准导入基因组同源轨道形成 D-loop；**HELQ** 负责拆除导轨协助轨道成熟，**DNA2** 充当精准剪刀裁掉被挤出的旧 5′-翼片，最后由 **LIG3** 完成无缝焊合。与此同时，细胞内还游荡着两条粗放的“抢单外包队”——**c-NHEJ（LIG4）**与 **TMEJ（Polθ）**；一旦压制这两支竞争队伍，更多中间体就会流向精密装配线，PA 整合效率反而上升。

![c3p04_jung2026_mech2](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_mech2.webp)

> [!tip] 原理插图导读
> 上图基于小分子抑制剂滴定（Extended Data Fig. 6b–d）、13 基因 siRNA 敲低谱（Extended Data Fig. 6e）及细胞周期阻滞实验（Extended Data Fig. 7b–c），完整重构了 PA 的细胞内 **RAD51 依赖性类 SDSA 修复网络**。左侧拆解四个分子阶段与核心酶分工，右侧以对照（1.00）为基线可视化呈现正调控驱动因子（RAD51、BRCA1/2、DNA2、HELQ、LIG3）与竞争负调控因子（LIG4、POLQ）的双向调控格局。

```mermaid
flowchart TD
    A["PE7 复合物 (nCas9-MMLV RT-La)"] --> B["基因组与供体同步逆转录合成互补 3'-Flap (40 nt, 60% GC)"]
    B --> C["Flap A-A' (及 DF-PA 的 B-B') 互补退火锚定"]
    C --> D["以供体 DNA 为模板延伸合成长单链"]
    D --> E["BRCA1 / BRCA2 招募 RAD51 组装核蛋白丝 (B02 抑制)"]
    E --> F["同源链入侵 / 双向新链配对形成 D-loop 类似中间体"]
    F --> G["HELQ 解旋重塑 RAD51/RPA 丝与 D-loop 成熟"]
    G --> H["DNA2 加工切除被置换的 5'-Flap"]
    H --> I["LIG3 封闭退火连接处单链切口"]
    I --> J["精准大片段整合/替换 (非预期编辑仅 0.4%-0.6%, MMR 非依赖)"]
    D -.->|"通路竞争 (敲低 LIG4 升效)"| K["c-NHEJ 通路 (DNA-PKcs / LIG4)"]
    D -.->|"通路竞争 (敲低 POLQ 升 DF-PA)"| L["TMEJ 通路 (Polθ / POLQ)"]
```

机制解析中的四个关键定量发现值得重点关注：
- **三构型共享同一类 SDSA 核心引擎**：在 13 个 DNA 修复基因的 siRNA 敲低两两相关性散点图中（Extended Data Fig. 6e），SF-PA、SFn-PA 与 DF-PA 的敲低响应几乎完美落在对角线上，说明即便 DF-PA 不依赖传统长同源臂，其双端延伸出的长单链配对与整合依然高度依赖 **RAD51**（敲低后降至对照的 ~0.2–0.3×；10 nM RAD51 抑制剂 **B02** 对 SFn-PA 与 DF-PA 呈极显著剂量依赖性抑制，$P < 0.0001$）、**BRCA1/BRCA2**、**HELQ**、**DNA2** 与 **LIG3**。
- **MMR 非依赖性**：在传统短片段 PE 中，错配修复（[[错配修复|Mismatch Repair, MMR]]）是导致编辑效率受限的主要障碍（常需共表达 MLH1dn 或 MLH1-SB 抑制）。然而在 HEK293 细胞中，使用共表达 MLH1 小分子结合蛋白的 **PE7-SB2** 并未显著提高三种 PA 的整合效率（Extended Data Fig. 7a），证明大尺度供体退火形成的长异源双链天然逃逸了 MMR 的识别与逆转。
- **细胞周期依赖性与非分裂细胞可行性**：使用 5 µM CDK4/6 抑制剂 Palbociclib 处理 K562 细胞，将 G1 期比例由 ~35% 提升至 ~56% 后，三种 PA 在 *HPRT1* 与 *VEGFA* 位点仍可检测到明确整合，表明 PA 在非分裂/G1 阻滞细胞中具有可行性；但 SFn-PA 与 DF-PA 效率显著下降（$P < 0.0001$ 或 $0.0115$），提示完整发挥峰值效率仍部分依赖 S/G2 期活跃的同源重组修复酶系（与 RAD51/BRCA1/2 依赖性高度吻合）。
- **竞争通路启示**：敲低 *LIG4*（c-NHEJ 终末连接酶）或 *POLQ*（TMEJ 聚合酶 Polθ）反而分别提升 SF-PA/DF-PA 效率约 1.2 倍，提示未来通过瞬时靶向抑制竞争性末端连接通路，有望进一步释放 PA 的整合潜能。

## 四、正文核心图表逐 Panel 深度拆解

### 4.1 Figure 1：PA 三种架构概念验证与跨度测试

![c3p04_jung2026_fig1](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_fig1.png)

- **Panel a–c（三种 PA 策略分子示意图）**：清晰刻画了 **SF-PA**（单对互补 3′-Flap A/A′ + 下游同源臂链入侵）、**SFn-PA**（在下游同源区对侧链引入 ngRNA 切口以强化链入侵）与 **DF-PA**（两对互补 3′-Flap A/A′ 与 B/B′ 双向锚定与互补链配对替换）的分子机制差异。
- **Panel d（CMV 启动子报告细胞系设计）**：作者预先在 HEK293T 细胞的 *AAVS1* 安全港位点敲入 CMV 启动子与杀稻瘟菌素抗性基因（Extended Data Fig. 1），并设计**无启动子 copGFP 供体质粒**（SF/SFn-PA 供体长 4.3 kb，含下游 1 kb 同源臂；DF-PA 供体长 2.9 kb）。唯有发生精准定点整合使 copGFP 落入内源 CMV 启动子下游，细胞才表达绿色荧光，彻底排除了游离质粒瞬时表达的假阳性干扰。
- **Panel e（SF-PA 与 SFn-PA 跨度流式结果）**：在 Flap–同源区距离从 0 bp 逐步拉大至 **11,000 bp（11 kb）** 的全范围内，供体对照（SF donor + PE7，无 pegRNA）GFP⁺ 背景仅 0.15%–3.57%；而 SF-PA 与 SFn-PA 均表现出极高效率，在 100 bp 处分别达 **44.1%** 与 **54.2%**，在 2,000 bp 处达到峰值 **71.9%** 与 **73.8%**，即便拉远至 **11,000 bp** 仍稳居 **42.2%** 与 **44.9%**。
- **Panel f（DF-PA 双翼片间距流式结果）**：在 Flap-to-flap 距离 100–10,000 bp 范围内，DF donor + PE7 背景仅 0.70%，而 DF-PA 在 100 bp 处即达 **70.3%**，在 1,000 bp 为 **57.2%**，在 **10,000 bp（10 kb）** 仍保持 **42.1%** 的强劲替换效率。

### 4.2 Figure 2：定量校准、参数系统优化与跨细胞系普适性

![c3p04_jung2026_fig2](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_fig2.png)

- **Panel a（流式细胞术 vs 数字 PCR 校准）**：由于二倍体/多倍体细胞只需单条等位基因整合即可呈 GFP⁺，流式结果会系统性高估等位基因水平的真实整合率。作者建立基于 FAM（整合连接区）/ HEX（内源野生型内参）双探针的 **QIAcuity dPCR** 定量体系，测得 DF-PA 的 dPCR 结果与流式呈高度正相关（$R = 0.96$），但绝对数值更保守准确（例如 100 bp 处流式 ~53% 对应 dPCR ~42%），奠定了全篇严谨定量基准。
- **Panel b–d（Flap 长度与 G+C 含量优化）**：在 0–50 nt 梯度中，0–10 nt 几乎无活性，**30–50 nt** 达峰值（SF-PA 在 40 nt 达最高 ~55%，DF-PA 在 40–50 nt 达 ~60%）；在 20%–80% G+C 梯度中，20% 几乎归零，**60%–80%** 最优，且 60% 处 DF-PA 峰值超过 50%（略优于 80%）。由此确立 **40 nt、60% G+C** 为 PA 黄金标准。
- **Panel e（同源臂长度 × Flap–同源区距离二维热图）**：针对 SF-PA 与 SFn-PA 扫描 100–2,000 bp 同源臂与 100–11,000 bp 跨度，显示二者存在协同效应，且 **1,000–2,000 bp 同源臂**在所有跨度下表现最稳健（尤其在 2,000 bp 跨度处最亮），因此选定 **1,000 bp** 作为标准同源臂。
- **Panel f–g（内源位点与载荷尺寸上限测试）**：
  - **SF-PA / SFn-PA（Panel f）**：在 *HPRT1*、*AAVS1* 与 *VEGFA* 三个内源位点（跨度 ~2,000 bp）测试 **1.0–5.1 kb** 载荷，SFn-PA 普遍优于 SF-PA（如 *AAVS1* 平均 **36.2%** vs **27.6%**），且载荷从 1.0 kb 增至 5.1 kb 时效率衰减极小，表现出卓越的尺寸宽容度。
  - **DF-PA（Panel g）**：在 *HPRT1*、*AAVS1*、*VEGFA* 与 *HEK4* 四个内源位点（间距 100–200 bp）测试 **1.0–6.5 kb** 载荷，所有组合均成功整合，其中 *HEK4* 位点 2.9 kb 载荷创下 **57.8%** 的 dPCR 峰值，6.5 kb 超大载荷在 *HPRT1* 仍高达 ~35%。
- **Panel h（跨人源细胞系普适性）**：在 **HEK293**、**HeLa** 与 **K562** 细胞系的 *VEGFA* 和 *HEK4* 位点测试三种 PA，dPCR 效率虽因细胞系和位点而异（如 K562 *HEK4* 三者均超 40%），但全部实现高效精准整合，证明 PA 不局限于 HEK293T 细胞。

### 4.3 Figure 3：长读长保真度验证与全基因组脱靶安全评估

![c3p04_jung2026_fig3](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_fig3.png)

- **Panel a（基于 Cas9 RNP 与 UMI 的 Oxford Nanopore 长读长建库策略）**：为了无偏量化多 kb 整合产物的全长序列完整性，作者先对基因组 DNA 去磷酸化，再用 Cas9–RNP 在靶点上游定点切割并连接含[[唯一分子标识符|Unique Molecular Identifier, UMI]]的接头，长程 PCR 扩增后行 Nanopore 测序，消除扩增偏倚并同时捕获野生型与整合型等位基因。
- **Panel b（五类读长结构分类与保真度对比）**：在总读长中，SF-PA、SFn-PA、DF-PA 的**精准整合**分别为 **6.6%**、**15.7%** 与 **12.9%**，**受损整合**（Flap 区损伤或供体内部损伤）仅 **0.5%**、**2.9%** 与 **3.8%**。换算为整合读长内部纯度，精准整合占比高达 **93.7%（SF-PA）**、**84.3%（SFn-PA）** 与 **77.5%（DF-PA）**。需注意的是，DF-PA 额外产生了 **6.4%** 的“不完全 Flap 伴随中间基因组缺失”（Extended Data Fig. 4 证实为两端 Flap 部分整合且切除了中间序列，但未拉入完整供体载荷），这是 DF-PA 相对 SF/SFn-PA 的主要结构副产物。
- **Panel c–d（全基因组脱靶整合追踪）**：参考 GUIDE-seq 原理将 gDNA 超声打断至 ~500 bp 并连接接头，**关键工程巧思在于引入体外 Cas9–RNP 消化步骤**（靶向 SpCas9 支架及 pegRNA 下游延伸区）彻底清除残留供体质粒背景，随后进行两步锚定 PCR 与 Illumina 测序。全基因组曼哈顿图显示，*AAVS1* 靶位点分别捕获 **5,386**（SF-PA）、**5,170**（SFn-PA）与 **6,855**（DF-PA）条高置信整合读长，而在人类全部 24 条染色体及线粒体上**未检出任何超过 0.06% 总读长的显著脱靶整合位点**。

### 4.4 Figure 4：Mb 级基因组替换与多类单基因遗传病治疗验证

![c3p04_jung2026_fig4](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_fig4.png)

- **Panel a–b（100 kb 与 1 Mb 巨型序列一步替换）**：利用 DF-PA 在 *AAVS1* 周边将长达 **100 kb** 或 **1 Mb** 的内源基因组区段一步切除并替换为 2.9 kb 外源片段。跨越切除边界外侧约 3 kb 的长程 PCR 扩增出预期 ~3 kb 条带，Sanger 测序证实双侧连接位点精确无误；dPCR 定量效率分别为 **2.5%（100 kb）** 与 **1.9%（1 Mb）**。此外，Extended Data Fig. 8 证实 DF-PA 可在 19 号染色体（*AAVS1*）与 14 号染色体（*TRAC*）之间精准编程诱导染色体易位。
- **Panel c（亨廷顿病 *HTT* CAG 重复收缩）**：在 HEK293T 细胞中用含 10 个 CAG 重复的合成外显子 1 整体替换内源含 16/17 个 CAG 重复的 *HTT* 外显子 1。dPCR 整合效率均值达 **49.7%（SF-PA）**、**57.8%（SFn-PA）**、**49.1%（DF-PA）**；靶向深度测序进一步证实含收缩 CAG 重复数的精准替换读长高达 **67.1%**、**68.1%** 与 **68.7%**。
- **Panel d（血友病 B：*ALB* 安全港肝脏特异表达 *F9*）**：向肝癌细胞系 HuH7 的白蛋白（*ALB*）内含子 1 精准插入带剪接受体（SA）的人凝血因子 IX（*F9* 外显子 2–8）编码片段，借由内源 *ALB* 强启动子与外显子 1 分泌信号肽驱动表达。dPCR 效率达 **3.6%（SF-PA）**、**8.0%（SFn-PA）**、**1.6%（DF-PA）**，cDNA 连接 PCR 检出预期 **94 bp** 条带，证实转录后正确剪接。
- **Panel e（常染色体显性非综合征性耳聋 *GSDME*/*DFNA5* 剪接缺陷修正）**：在携带患者源性 `c.991-15_991-13del` 突变（导致外显子 8 跳跃）的 HeLa 疾病模型细胞中，将完整 *GSDME* 编码序列（外显子 2–10）整合至内含子 1，dPCR 效率达 **5.2%（SF-PA）**、**16.8%（SFn-PA）** 与 **19.0%（DF-PA）**。
- **Panel f（高锰血症伴肌张力障碍 *SLC39A14* 突变热点双策略修正）**：针对横跨外显子 3–4 的突变热点，作者演示两种通用治疗策略——**策略 1（内含子 2 整合 SA–外显子 3–9 旁路）**在 HEK293T 达 **14.4% / 14.6% / 28.4%**；**策略 2（直接原位替换外显子 3–4 基因组区段）**达 **15.4% / 16.0% / 19.0%**，灵活覆盖不同临床基因结构需求。

### 4.5 Figure 5：无病毒原代人 CAR-T 工程与小鼠肝脏体内基因整合

![c3p04_jung2026_fig5](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_fig5.png)

- **Panel a–b（B1mix 缓冲液破解原代 T 细胞 DNA 感知毒性）**：将多质粒体系电转入原代人 T 细胞时，常规 P3 缓冲液会强烈激活 cGAS–STING 介导的 I 型干扰素反应（*IFNB1* 与 *ISG15* mRNA 飙升）并诱发凋亡。作者采用渗透压调节配方 **B1mix 缓冲液**并结合 **PE7 mRNA**（减少质粒负荷），显著下调 *IFNB1*（$P = 0.0006$）与 *ISG15*（$P < 0.0001$）表达；电转后 T 细胞活率（7-AAD⁻ Annexin V⁻）与凋亡率接近单转 PE7 mRNA 对照，7 天内稳健扩增约 **20 倍**至 **$>10^7$ 细胞**。
- **Panel c（*AAVS1* 位点定点整合 CD19 CAR）**：电转后流式检测显示，三种 PA 均在 CD8⁺ 与 CD4⁺ T 细胞亚群中成功表达 EF1α–anti-CD19 CAR，其中 CD8⁺ T 细胞阳性率分别达 **8.3%（SF-PA）**、**19.1%（SFn-PA）** 与 **28.1%（DF-PA）**（CD4⁺ 分别为 6.25%、15.2%、23.7%），而无 pegRNA 对照组背景仅 0.22%–0.41%。
- **Panel d–e（体外肿瘤杀伤与细胞因子分泌）**：与 CD19⁺ Raji-luc 淋巴瘤细胞共培养 24 h 后，PA-CAR-T 细胞呈效靶比（0:1 至 5:1）依赖性高效裂解靶细胞（SFn-PA 与 DF-PA 在 5:1 时特异性裂解率均超 40%），并大量分泌抗原依赖性 **IFNγ**（最高 >30,000 pg/mL）与 **IL-2**（DF-PA 超过 50,000 pg/mL）。在 NSG 小鼠 Raji 异种移植模型中（Extended Data Fig. 9），未分选富集的 PA-CAR-T 输注即显著抑制肿瘤生物发光负荷并延长小鼠生存期，且 SFn-PA 与 DF-PA 组抗肿瘤疗效显著优于 SF-PA 组。
- **Panel f（小鼠肝脏体内定点整合）**：为降低体内多质粒共转染难度，作者先将双 pegRNA 合并至单表达质粒（共 4 质粒体系），经尾静脉高压水动力注射递送至 C57BL/6J 小鼠肝脏靶向 *H11* 位点（预先在 Hepa-1c1c7 筛选出最优 site-#5，Extended Data Fig. 10）。7 天后分离肝细胞并流式分选 GFP⁺ 转染阳性细胞行深度测序，测得体内整合平均效率为 **4.3%（SFn-PA）** 与 **1.1%（DF-PA）**，且单读长等位基因图证实了精准的连接边界。

## 五、横向技术对比与临床转化格局

![c3p04_jung2026_mech3](../attachments/Zotero/jungPreciseGenomicIntegration2026/c3p04_jung2026_mech3.webp)

> [!tip] 原理插图导读
> 上图左侧定量复现了 *AAVS1* 位点 4.3 kb 同尺寸载荷下的 9 种大片段整合技术头对头基准测试（Extended Data Fig. 5b–e），直观凸显 PA 在“高整合率 × 极低副产物”象限的代际优势；右侧系统归纳了 PA 从 1 Mb 染色体重排、四大遗传病模型、无病毒 CAR-T 到小鼠肝脏体内验证的完整转化版图。

| 整合技术 | 核心机制与 DSB 依赖 | 4.3 kb 整合率 (流式) | 靶点非预期编辑 / 失败率 | 长读长精准度 / 脱靶特征 | 同步大片段替换能力 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **HDR** | Cas9 DSB + 同源臂 | 4.2% | **65.4%** Indel | 高 Indel 风险 | 仅短距替换 |
| **NHEJ** | Cas9 DSB + 末端直接连接 | 6.4% | **45.0%** Indel | 方向不可控、易移码 | 不支持 |
| **MMEJ** | Cas9 DSB + 微同源臂 | 9.7% | **45.4%** Indel | 高 Indel 伴随 | 不支持 |
| **HMEJ** | Cas9 DSB + 线化同源臂 | 36.7% | **45.0%** Indel | Nanopore 精准仅 **7.7%**，小 Indel **59.3%**，受损整合 **5.8%**，大缺失 **1.2%** | 不支持 Mb 级替换 |
| **PAINT 3.0** | SaCas9 DSB + PE7 微同源翼片 | 12.1% | **64.6%** Indel | 仍受 DSB 诱导 Indel 困扰 | 不支持 |
| **eePASSIGE** | 无 DSB，PE7 装 *attB* + 进化 Bxb1 | 18.1% | **78.8%** 仅装 *attB* 未整合 | 存在显著假位点脱靶（最高单一脱靶占 **4.0%** reads） | 不支持同步大缺失 |
| **SF-PA** | 无 DSB，单对 3′-Flap + 1 kb 同源臂 | **32.5%** | **0.6%** | 精准整合占比 **93.7%**；脱靶 **<0.06%** | 支持最高 **11 kb** 替换 |
| **SFn-PA** | 无 DSB，单对 3′-Flap + 对侧切口 | **35.4%** | **0.6%** | 精准整合占比 **84.3%**；脱靶 **<0.06%** | 支持最高 **11 kb** 替换 |
| **DF-PA** | 无 DSB，双对 3′-Flap（免同源臂） | **50.5%** | **0.4%** | 精准整合占比 **77.5%**（6.4% 不完全 Flap 缺失）；脱靶 **<0.06%** | 支持最高 **1 Mb** 同步替换与易位 |

## 六、局限性、工程边界与未来演进方向

> [!warning] 客观审视：当前 PA 系统的技术边界与转化挑战
> 1. **dsDNA 供体的天然免疫原性与递送瓶颈**：虽然环状质粒供体免去了 PCR 与体外酶切步骤，但大剂量 dsDNA 在原代免疫细胞及体内易激活 cGAS–STING 感知通路引发细胞毒性（本研究在 T 细胞中借助 B1mix 缓冲液缓解，而在小鼠体内仅验证了非临床适用的尾静脉高压注射）。虽然论文证明了 cssDNA 的兼容性，但目前 cssDNA 整合效率仍偏低（0.4%–1.2%）。
> 2. **多组分递送复杂度**：DF-PA 需要共递送 PE7（~6.6 kb 编码序列）、供体 DNA 以及 4 条 pegRNA，多质粒共转染在体内实体组织中难以保证单细胞同时摄取全部元件（这也是体内 SFn-PA 4.3% 高于 DF-PA 1.1% 的重要工程原因）。
> 3. **DF-PA 的结构性副产物与细胞周期制约**：DF-PA 在长读长测序中存在 6.4% 的“不完全 Flap 伴随基因组缺失”副产物（相当于仅触发了类似 Prime-Del 的双切口删除而未能完整整合供体）；此外，PA 高度依赖 RAD51/SDSA 机制，在完全终末分化、静止期（G0/G1）的神经元或心肌细胞中的真实效率尚待进一步验证。
> 4. **同期竞品与演进路线**：论文在 Discussion 中客观对比了 2025–2026 年同期发表的多个基于 Flap 退火的大片段整合方案（如线性 dsDNA 3′-悬垂加工、合成 ssDNA 供体及四重 pegRNA 策略，文献 50–54），并指出未来两大核心突破方向：① 开发 **RNA 模板供体**替代 dsDNA，以兼顾极低免疫原性与脂质纳米颗粒（LNP）体内递送潜力；② 开展全基因组 **CRISPR 遗传筛选**以精细解析 PA 修复辅因子，通过共表达关键正向因子或瞬时抑制竞争通路（如 LIG4/POLQ）突破体内与非分裂细胞效率天花板。

## 七、高阶学术自测题

> [!example]- 自测题 1：工程构型选择与分子权衡
> 某团队计划开展两项基因治疗研发：① 在成人肝细胞中将 3.2 kb 治疗性编码序列定点整合至 *ALB* 内含子 1，要求极高连接保真度且尽量减少共递送元件数；② 在造血干细胞中一步切除 250 kb 异常基因组区域并原位换入 4.0 kb 修复盒，且希望免去冗长的供体同源臂构建。请分别推荐最合适的 PA 构型（SF-PA / SFn-PA / DF-PA），并结合本文实验数据说明理由及需重点监控的副产物风险。

> [!success]- 参考解析 1
> 1. **场景①（成人肝脏 *ALB* 内含子 1 整合）推荐 SFn-PA（若极致追求序列保真度可选 SF-PA）**：
>    - **理由**：在 HuH7 细胞 *ALB*–*F9* 模型中，**SFn-PA** 效率最高（8.0%，高于 SF-PA 的 3.6% 与 DF-PA 的 1.6%）；在小鼠肝脏体内高压注射验证中，**SFn-PA** 同样显著优于 DF-PA（4.3% vs 1.1%），因为其仅需 2 条 pegRNA + 1 条 ngRNA，对多组分同步入核的协同要求低于 4-pegRNA 的 DF-PA；同时 SFn-PA 长读长精准整合占比高达 **84.3%**（SF-PA 达 93.7%），避免了 DF-PA 特有的 6.4% 不完全 Flap 缺失副产物。
>    - **工程注意点**：设计 SFn-PA 的 ngRNA 时，必须将其定位在下游 1 kb 同源区的**对侧链**（切在靶链则丧失增益）；同时需注意成人肝细胞多处于静止期，Palbociclib 阻滞实验提示 SFn-PA 对 S/G2 修复环境存在一定依赖，体内转化需评估细胞周期状态。
> 2. **场景②（250 kb 巨型切除 + 4.0 kb 替换，免同源臂）唯一推荐 DF-PA**：
>    - **理由**：SF-PA 与 SFn-PA 依赖同源臂链入侵，其跨度仅验证至 11 kb，且需要 1 kb 同源臂；唯独 **DF-PA** 依靠两对互补 3′-Flap（A/A′ 与 B/B′）双向锚定配对，无需同源臂即可支持 **100 kb（2.5%）至 1 Mb（1.9%）** 的巨型区段一步切除并插入多 kb 载荷。
>    - **副产物监控**：必须通过 UMI 长读长测序重点监控 **“不完全 Flap 伴随 250 kb 纯缺失（未插入 4.0 kb 载荷）”** 的副产物比例（类似 Fig. 3b 中占 6.4% 的类别），并优先采用 40 nt、60% G+C 的标准 Flap 设计以最大化双端退火同步性。

> [!example]- 自测题 2：DNA 修复机制辨析与实验证据链
> 在常规短片段先导编辑（PE2/PE3）中，抑制错配修复（MMR，如共表达 MLH1dn 或 MLH1-SB）通常会带来数倍的效率提升；但在本研究的 Prime Assembly 中，PE7-SB2 并未提高整合效率，而敲低 *RAD51* 或加入 B02 却几乎摧毁了 PA 活性。请从分子中间体结构与修复酶分工的角度解释这一根本差异，并说明 *LIG4* 与 *POLQ* 敲低反而提升 PA 效率的生物学意义。

> [!success]- 参考解析 2
> 1. **为何 PA 呈现 MMR 非依赖而高度依赖 RAD51/SDSA**：
>    - 传统 PE 在基因组上仅引入数个至数十个 bp 的短 3′-Flap，退火后形成局部短碱基错配或小环（insertion/deletion loop），恰好落入 MutSα/MutSβ–MLH1 介导的 MMR 识别窗口，容易被 MMR 切除并恢复为野生型。
>    - 相反，PA 经 40 nt 互补 3′-Flap 锚定后，以供体为模板延伸出长达 **数千碱基（1.0–6.5 kb）** 的长单链 DNA。如此大尺度的单链中间体超出了 MMR 复合物的经典识别范围，无法直接通过简单碱基配对完成整合，必须依赖 **BRCA1/BRCA2** 将 **RAD51** 装载至单链上形成核蛋白丝，驱动同源链入侵（SF/SFn-PA）或长链配对（DF-PA），再经 **HELQ** 重塑 D-loop、**DNA2** 切除被置换的 5′-Flap 并由 **LIG3** 封闭切口——这是一条典型的 **RAD51 依赖性类 SDSA 通路**。
> 2. **为何敲低 *LIG4* 与 *POLQ* 反而提升 PA 效率**：
>    - *LIG4* 是经典非同源末端连接（c-NHEJ）的终末连接酶，*POLQ*（Polθ）是微同源末端连接（TMEJ）的核心引擎。尽管 PA 不主动制造 DSB，但在逆转录延伸、多切口共存或链置换过程中产生的瞬时单链/末端中间体，仍会被 c-NHEJ 与 TMEJ 两条竞争性修复通路截留消耗（尤其在 DF-PA 双侧切口场景下）。敲低 *LIG4* 或 *POLQ* 削弱了竞争性分流，将更多反应中间体导向 RAD51 驱动的类 SDSA 主通路，因而反而使 PA 效率提升约 1.2 倍。

> [!example]- 自测题 3：长读长与全基因组脱靶检测的方法学严谨性
> 在评估大片段整合工具时，为什么仅依赖流式细胞术（GFP⁺ %）和传统短读长扩增子测序不足以完整刻画真实性能？本研究在 Figure 3 中分别引入了哪两项关键测序技术设计来克服假阳性与定量偏倚？

> [!success]- 参考解析 3
> 1. **传统检测手段的两大盲区**：
>    - **流式细胞术高估等位基因整合率**：细胞基因组为二倍体或多倍体（如 HEK293T 常为近三倍体），只要任意一条染色体成功整合无启动子 copGFP 即呈现 GFP 阳性，导致流式百分比系统性高于真实的等位基因整合率（Fig. 2a 中流式显著高于 dPCR，尽管 $R = 0.96$）。
>    - **短读长测序无法跨越 kb 级全长载荷且易受残留质粒污染**：Illumina 短读长（150–300 bp）只能读取单侧连接点，无法检测 2.9–4.3 kb 插入片段内部是否发生重排/缺失，也难以准确量化 DF-PA 中跨双侧 Flap 的大片段缺失；同时，转染残留的大量游离供体质粒会在全基因组整合位点捕获中造成压倒性的背景噪声。
> 2. **本研究 Figure 3 的两项关键方法学创新**：
>    - **Cas9–RNP 定点切割 + UMI 接头连接的 Oxford Nanopore 长读长测序（Fig. 3a–b）**：先对 gDNA 去磷酸化封闭随机断裂末端，再用 Cas9–RNP 在靶点上游统一产生新切口并连接 UMI 接头，使得单条长读长完整覆盖整个靶位点与数 kb 插入片段，同时通过 UMI 去除 PCR 扩增偏倚，精确区分野生型、精准整合、Flap 损伤、内部损伤以及 DF-PA 特有的不完全 Flap 缺失五类事件。
>    - **改良 GUIDE-seq 原理 + 体外 Cas9–RNP 残留质粒清除（Fig. 3c–d）**：在将超声打断的 ~500 bp gDNA 连接接头后、锚定 PCR 富集前，专门引入靶向 SpCas9 支架和 pegRNA 下游延伸区的 **Cas9–RNP 体外酶切步骤**，选择性切碎并耗竭残留供体质粒，从而在极低背景噪声下实现灵敏度高达 **0.06%** 的全基因组无偏脱靶整合扫描。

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
