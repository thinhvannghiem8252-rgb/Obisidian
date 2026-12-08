---
book: Cellular and Molecular Immunology
edition: 11
chapter: 4
title_en: "Innate Immunity"
title_zh: 固有免疫
status: 待核对
source_pdf_pages: "75-118"
chapter_pdf_pages: 44
tags:
  - 免疫学
  - Abbas11
---

# 04 Innate Immunity · 固有免疫

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/03 Leukocyte Circulation and Migration Into Tissues|上一章]] · [[02_章节笔记/05 Antibodies and Antigens|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/04 Innate Immunity.pdf|打开本章PDF]]
- 原始 PDF 第 75–118 页；拆分后共 44 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- OVERVIEW OF INNATE IMMUNITY（原PDF第75页；本章PDF第1页）
  - Functions of Innate Immune Responses（原PDF第75页；本章PDF第1页）
  - Comparative Features of Innate and Adaptive Immunity（原PDF第76页；本章PDF第2页）
  - Evolution of Innate Immunity（原PDF第76页；本章PDF第2页）
- RECOGNITION OF MICROBES AND DAMAGED TISSUE BY THE INNATE IMMUNE SYSTEM（原PDF第77页；本章PDF第3页）
- CELLULAR PATTERN RECOGNITION RECEPTORS（原PDF第79页；本章PDF第5页）
  - Toll-Like Receptors（原PDF第79页；本章PDF第5页）
  - Cytosolic Receptors for Pathogen-Associated Molecular Patterns and Damage-Associated Molecular Patterns（原PDF第83页；本章PDF第9页）
    - NOD-Like Receptors: NOD1 and NOD2（原PDF第85页；本章PDF第11页）
    - Inflammasomes（原PDF第86页；本章PDF第12页）
    - RIG-Like Receptors（原PDF第89页；本章PDF第15页）
    - Cytosolic DNA Sensors and the STING Pathway（原PDF第90页；本章PDF第16页）
  - Other Cell-Associated Pattern Recognition Receptors（原PDF第92页；本章PDF第18页）
    - C-Type Lectins: Receptors for Microbial Carbohydrates（原PDF第92页；本章PDF第18页）
    - Scavenger Receptors（原PDF第93页；本章PDF第19页）
    - Formyl-Peptide Receptors（原PDF第93页；本章PDF第19页）
- CELLULAR COMPONENTS OF THE INNATE IMMUNE SYSTEM（原PDF第93页；本章PDF第19页）
  - Epithelial Barriers（原PDF第93页；本章PDF第19页）
  - Phagocytes（原PDF第94页；本章PDF第20页）
  - Dendritic Cells（原PDF第95页；本章PDF第21页）
  - Cytokine-Producing Innate Lymphoid Cells（原PDF第95页；本章PDF第21页）
  - Natural Killer Cells（原PDF第96页；本章PDF第22页）
    - Functions of Natural Killer Cells（原PDF第96页；本章PDF第22页）
    - Activating and Inhibitory Receptors of Natural Killer Cells（原PDF第97页；本章PDF第23页）
  - T and B Lymphocytes with Limited Antigen Receptor Diversity（原PDF第99页；本章PDF第25页）
  - Mast Cells（原PDF第100页；本章PDF第26页）
- SOLUBLE EFFECTOR MOLECULES OF INNATE IMMUNITY（原PDF第100页；本章PDF第26页）
  - The Complement System（原PDF第100页；本章PDF第26页）
  - Pentraxins（原PDF第101页；本章PDF第27页）
  - Collectins and Ficolins（原PDF第102页；本章PDF第28页）
- THE INFLAMMATORY RESPONSE（原PDF第103页；本章PDF第29页）
  - The Major Proinflammatory Cytokines of Innate Immunity（原PDF第104页；本章PDF第30页）
    - Tumor Necrosis Factor（原PDF第105页；本章PDF第31页）
    - Interleukin-1（原PDF第106页；本章PDF第32页）
    - Interleukin-6（原PDF第107页；本章PDF第33页）
    - Other Cytokines Produced During Innate Immune Responses（原PDF第107页；本章PDF第33页）
  - Sequence of Events in Inflammation: Vascular Changes and Leukocyte Migration Into Tissues（原PDF第108页；本章PDF第34页）
  - Ingestion and Killing of Microbes by Activated Phagocytes（原PDF第109页；本章PDF第35页）
  - Role of Macrophages in Tissue Repair（原PDF第110页；本章PDF第36页）
  - Systemic and Pathologic Consequences of Inflammation（原PDF第110页；本章PDF第36页）
- THE ANTIVIRAL RESPONSE（原PDF第111页；本章PDF第37页）
- STIMULATION OF ADAPTIVE IMMUNITY（原PDF第114页；本章PDF第40页）
- MECHANISMS THAT LIMIT INNATE IMMUNE RESPONSES（原PDF第115页；本章PDF第41页）
- SUMMARY（原PDF第116页；本章PDF第42页）
- Selected Readings（原PDF第117页；本章PDF第43页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> **固有免疫**是宿主体内预先存在、最先响应病原入侵与组织损伤的第一道防线（进化史约 7.5 亿年，人基因组含约 850 个相关基因），其两大核心效应反应为**急性炎症**与**抗病毒防御**。本章首先阐明固有免疫如何利用胚系编码的**模式识别受体（PRRs：膜/内体 TLR、胞质 NLR/炎症小体/RLR/cGAS-STING、CLR 等）**跨区室精准识别微生物必需结构（**PAMPs**）与细胞损伤分子（**DAMPs**）；随后系统拆解固有细胞成分（屏障上皮、吞噬细胞、DC、ILC1–3、依赖 **ITAM/ITIM 平衡与“自我缺失”机制**的 NK 细胞）及体液可溶性效应分子（补体三条途径、五聚蛋白、胶原凝素与纤维胶凝蛋白）；最终揭示固有炎症因子网络、吞噬杀菌、**I 型干扰素抗病毒状态**、**双信号激活并塑形适应性免疫**以及防止组织误伤的**负反馈制动机制**。

> [!info] 🧬 关键分子与细胞速查
> - **[[Toll样受体|TLRs]]**（人 `TLR1–10`）：胞膜（`TLR1/2/4/5/6`）与内体膜（`TLR3/7/8/9`，依赖 `UNC93B` 转运） / 胞外 LRR 结合细菌脂多糖/肽聚糖/鞭毛蛋白与微生物核酸，胞质 **TIR 结构域**招募 **`MyD88`** 或 **`TRIF`** / 激活 `NF-κB`（促炎）与 `IRF3/7`（I 型 IFN 抗病毒）。
> - **[[炎症小体|Inflammasomes]]**（经典：`NLRP3`/`NLRC4`/`NLRP1`/`AIM2`/`Pyrin` + `ASC` + `Caspase-1`；非经典：`Caspase-4/5/11`）：胞质多蛋白酶复合物 / 响应 $K^+$ 外流、ROS、结晶、鞭毛蛋白、胞质 dsDNA 或胞质 LPS / 切割活化 **`IL-1β`**、`IL-18` 及 **`Gasdermin D`**（成孔释放 IL-1β 并介导**细胞焦亡**）。
> - **[[RIG样受体|RLRs]]**（`RIG-I`、`MDA5`）：广泛分布于胞质 / `RIG-I` 识别无帽 `5'-三磷酸`短 RNA，`MDA5` 识别长 dsRNA（1–6 kb）及未 2'-O 甲基化 RNA / 经线粒体外膜 **`MAVS`** 聚集激活 `TBK1`/`IKK` → `IRF3/7` & `NF-κB` 诱导 I 型 IFN。
> - **[[cGAS-STING通路]]**：胞质 DNA 感受器 `cGAS` 结合微生物或损伤自身 dsDNA 合成 **`2'3'-cGAMP`** → 结合内质网 **`STING`** 并转位至高尔基体 / 激活 `TBK1` → `IRF3/7`（产 I 型 IFN）并诱导**自噬（Autophagy）**。
> - **[[C型凝集素受体|CLRs]]**（`Dectin-1/2`、`Mincle`、甘露糖受体 `CD206`、`DC-SIGN`）：吞噬细胞与 DC 表面 $Ca^{2+}$ 依赖糖识别受体 / 结合真菌 $\beta$-葡聚糖与甘露糖 / `Dectin-1/2` 经 **`ITAM`–`SYK`–`CARD9`** 激活 `NF-κB`，驱动抗真菌 **Th17** 分化。
> - **[[自然杀伤细胞|NK细胞]]**（`CD56+ CD3- CD16+`）：血液/脾脏占淋巴细胞 5%–20%，肝与胎盘富集 / 平衡**活化受体**（`NKG2D`/`CD16`/`KIR-S`，连 `ITAM`/`DAP10`）与**抑制受体**（`KIR-L`/`CD94-NKG2A`，连 `ITIM` 识别健康细胞 **`MHC-I`**） / 释放穿孔素/颗粒酶杀伤靶细胞，分泌 `IFN-γ` 激活巨噬细胞。
> - **[[补体系统|Complement]]**：血浆蛋白酶原级联（经典 `C1q`、替代 `C3` 自发活化、凝集素 `MBL`/纤维胶凝蛋白） / 汇聚于 **`C3 转化酶`** 生成 `C3a`/`C5a`（促炎）、**`C3b`**（调理吞噬）与 **`MAC (C5b–9)`**（裂解病原体）。
> - **[[I型干扰素|Type I IFNs]]**（`IFN-α` 13 种、`IFN-β` 1 种，编码于 9 号染色体）：pDC（主产 IFN-α）及受感染细胞分泌 / 结合 `IFNAR1/IFNAR2` 激活 **`JAK-STAT (STAT1/STAT2/IRF9)`** / 诱导 `PKR`、`OAS/RNase L`、`IFIT`、`IFITM`、`Mx` 建立**抗病毒状态**，上调 `MHC-I` 与 `CD69`。
> - **[[肿瘤坏死因子|TNF]] / [[白细胞介素-1|IL-1]] / [[白细胞介素-6|IL-6]]**：巨噬细胞与 DC 早期分泌的三大核心促炎因子 / 局部激活内皮与白细胞募集，全身诱导发热、白细胞增多与肝脏急性期蛋白（`CRP`、`SAP`）；过量 `TNF` 诱发**脓毒性休克**与恶病质。
> - **[[白细胞介素-10|IL-10]] / [[IL-1受体拮抗剂|IL-1RA]]**：巨噬细胞、DC 及 Treg 分泌的负反馈制动分子 / `IL-10` 抑制 `IL-12`/共刺激分子/`MHC-II` 表达，`IL-1RA` 竞争阻断 I 型 IL-1R / 限制炎症幅度与持续时间，防止宿主组织损伤。

## 1. 核心机制与过程拆解

### 1.1 固有免疫的识别逻辑：PAMPs、DAMPs 与自我识别
- **识别对象（约 1000 种保守模式）**：
  - **⭐ 病原体相关分子模式（PAMPs）**：由大类微生物共享、哺乳动物细胞不产生，且**通常为微生物生存所必需**（如病毒复制必需的 `dsRNA`、革兰阴性菌细胞壁 `LPS`、阳性菌脂磷壁酸 `LTA`、细菌起始 `N-甲酰甲硫氨酸`、未甲基化 `CpG DNA`、真菌 $\beta$-葡聚糖/甘露聚糖），使微生物难以通过丢失这些结构来逃逸固有识别。
  - **损伤相关分子模式（DAMPs）**：由受损或**坏死细胞**释放或暴露的内源分子（⭐ **凋亡细胞一般不释放 DAMPs**），如热休克蛋白（`HSPs`）、尿酸钠结晶、胞外 `ATP`/`HMGB1`/组蛋白/胞质 `dsDNA`；其中由健康细胞预存、受损释放即发出警报的细胞因子（如核内预存的 **`IL-33`**）又称**警报素（Alarmins）**。
- **不攻击健康自身细胞的三大机制**：① 正常细胞不产生多数 PRR 配体；② 核酸 PRR 位于正常宿主核酸不出现的区室（内体腔或胞质）；③ 正常宿主细胞表达主动抑制性调节蛋白（如补体调节蛋白、结合 NK 抑制受体的 `MHC-I`）。

---

### 1.2 细胞模式识别受体（PRRs）与跨区室信号转导

#### 1.2.1 [[Toll样受体|TLRs]]（结构-功能与 MyD88/TRIF 分流）
- **结构与辅助分子**：人有 10 种功能性 TLR（`TLR1–10`，其中 `TLR10` 机制未明，可能具抗炎作用）。胞外/内体腔侧含 **16–28 个富含亮氨酸重复序列（LRR，`LxxLxLxxN`）**，通过形成同源或异源二聚体拓展识别谱（如 `TLR1/2` vs `TLR2/6` 识别不同脂肽，`TLR2/2` 识别肽聚糖）；胞质尾含保守 **TIR 结构域**。⭐ **TLR4 识别 LPS 的经典接力**：血浆 `LBP` → 膜/可溶性 **`CD14`** → 胞外蛋白 **`MD2`** 结合 LPS 脂质 A → 与 `TLR4` 结合并二聚化启动信号。
- **⭐ 亚细胞定位决定识别安全**：
  - **质膜定位（`TLR1, 2, 4, 5, 6`）**：识别胞外细菌/真菌表面成分（`TLR4`→LPS/HSPs；`TLR2`→肽聚糖/LTA/HMGB1；`TLR5`→鞭毛蛋白）。
  - **内体膜定位（`TLR3, 7, 8, 9`）**：依赖内质网伴侣蛋白 **`UNC93B`** 转运至内体；专一识别吞噬消化后释放的微生物核酸（`TLR3`→dsRNA；`TLR7/8`→富含 G/U 的 ssRNA；`TLR9`→未甲基化 CpG DNA），通过空间隔离避免误认宿主核酸。
- **⭐ 下游接头蛋白精确分流（高频考点）**：
  - **`MyD88` 依赖通路（除 TLR3 外的所有 TLR）**：表面 `TLR1/2/5/6` 经 `MyD88` → `TRAF` → `IKK` 激活 **`NF-κB`**（及 `AP-1`/`CREB`），强诱导炎症基因（`TNF`、`IL-1`、`IL-6`、趋化因子、`E-selectin`、`CD80/CD86`）；内体 `TLR7/8/9` 经 `MyD88` 同时激活 `TBK1` 与 `IKK`，兼促 **`IRF7`（I 型 IFN）** 与 `NF-κB`。
  - **`TRIF` 依赖通路（仅 TLR3 与 TLR4）**：`TLR3` **仅**用 `TRIF` 激活 `IRF3` 与 `NF-κB`；**`TLR4` 唯一同时招募 `MyD88`（促炎）与 `TRIF`（抗病毒）双通路**。

![[Abbas11e_Fig_4.3.png|600]]
> **🖼️ Fig. 4.3 看图要点**：牢记两条核心例外——① 唯一不用 `MyD88` 的是内体 `TLR3`（纯 `TRIF`）；② 唯一同时走 `MyD88` 与 `TRIF` 双接头的是 `TLR4`；内体 `TLR7/8/9` 虽走 `MyD88`，但因激活 `TBK1` 同样高效诱导 `IRF` 与 I 型 IFN。

#### 1.2.2 胞质 PRRs：NLRs、[[炎症小体|Inflammasomes]]、RLRs 与 cGAS-STING
- **NOD 样受体（NLRs）结构通式**：C 端 **LRR**（配体感知）+ 中央 **NOD/NACHT**（寡聚化）+ N 端效应结构域（决定四大家族：`NLRA/CIITA` 含 TA 域促 MHC-II 表达；`NLRB/NAIP` 含 BIR 域；`NLRC` 含 **CARD** 域；`NLRP` 含 **PYD/Pyrin** 域）。
  - **`NOD1` 与 `NOD2`（NLRC 家族）**：分别识别革兰阴性菌肽聚糖 **`DAP`** 与广谱细菌肽聚糖 **`MDP`**（胞外菌需经 III/IV 型分泌系统注入胞质），经 CARD 招募激酶 **`RIP2`** 组装 NOD 信号体激活 `NF-κB`；肠道 Paneth 细胞高表达 `NOD2` 诱导防御素分泌。
- **⭐ 炎症小体与细胞焦亡（Pyroptosis）**：
  - **经典炎症小体（Canonical）**：由胞质感受器（`NLRP3` 感知低胞质 $K^+$、ROS、胞外 ATP、尿酸/明矾/胆固醇/二氧化硅结晶、细菌毒素；`NLRC4` 联 `NAIP5` 感知鞭毛蛋白/III 型分泌系统；`NLRP1` 感知炭疽致死毒素；`AIM2` 感知胞质 dsDNA；`Pyrin` 感知修饰 Rho GTP 酶的细菌毒素）+ 接头 **`ASC`**（自蔓延形成丝状聚合体）+ **`Procaspase-1`** 组装，自催化产生活性 **`Caspase-1`**。
  - **双信号产生 `IL-1β` 与 `Gasdermin D` 成孔**：信号 1（TLR/NF-κB）转录合成无活性 33 kD `pro-IL-1β` 与 `pro-IL-18`；信号 2（炎症小体活性 `Caspase-1`）切割生成 17 kD 成熟 **`IL-1β`** 与 `IL-18`。因 IL-1β 缺乏分泌信号肽，`Caspase-1` 同时切割胞质蛋白 **`Gasdermin D`** 释放 N 端片段在质膜聚合成孔，既供 IL-1β 释放，又引发水/离子内流导致巨噬细胞与 DC 发生渗透性裂解死亡——**细胞焦亡（Pyroptosis）**（⭐ 中性粒细胞一般不发生焦亡；Gasdermin 孔进一步促进 $K^+$ 外流正反馈放大 NLRP3 活化）。
  - **非经典炎症小体（Noncanonical）**：胞质 **LPS** 直接结合并寡聚激活小鼠 **`Caspase-11`**（人类为 **`Caspase-4/5`**），直接切割 `Gasdermin D` 诱发焦亡，并间接触发 NLRP3 活化产生活性 IL-1β。
- **[[RIG样受体|RLRs]]（病毒 RNA 胞质感受器）**：`RIG-I` 与 `MDA5` 均含 2 个 N 端 CARD 域 + RNA 解旋酶域 + C 端识别域。`RIG-I` 识别无 `7-甲基鸟苷帽` 的 `5'-三磷酸` 短 ssRNA/dsRNA；`MDA5` 识别长 dsRNA（1–6 kb）及帽旁首核苷酸未发生 `2'-O-甲基化` 的 RNA（⭐ 冠状病毒如 SARS-CoV-2 通过加帽酶和 2'-O-甲基转移酶逃逸 RLR；mRNA 疫苗通过**假尿苷修饰**规避固有 RNA 感受器降解与过度炎症）。结合 RNA 后招募至线粒体外膜 **`MAVS`** 形成丝状聚体 → `TRAF` → `TBK1`/`IKK` → `IRF3/7` & `NF-κB` → I 型 IFN。
- **[[cGAS-STING通路]]（胞质 DNA 感受器）**：胞质微生物 dsDNA 或损伤泄露的宿主核/线粒体 dsDNA 激活 **`cGAS`**，以 ATP 和 GTP 合成第二信使 **`2'3'-cGAMP`** → 结合内质网跨膜接头 **`STING`** 并诱导其**从内质网转位至高尔基体** → 激活 `TBK1`/`IKK` → 磷酸化 `IRF3/7` 与 `NF-κB` 产 I 型 IFN，并诱导**自噬**清除胞质病原。此外，细菌第二信使 `c-di-GMP`/`c-di-AMP` 可直接激活 STING；STING 非依赖通路包括 `RNA 聚合酶 III`（将富 AT 微生物 dsDNA 转录为激活 RIG-I 的 RNA）与 `AIM2` 炎症小体。
- **其他膜 PRRs**：
  - **[[C型凝集素受体|CLRs]]**：`甘露糖受体 (CD206)` 介导吞噬；**`Dectin-1 (CD369)`**（胞质尾自带 `ITAM`，识别真菌 $\beta$-葡聚糖）与 **`Dectin-2`/`Mincle`**（借 `FcRγ` 链 `ITAM`，识别高甘露糖）经 **`ITAM`–`SYK`–`CARD9`** 激活 `NF-κB`，驱动抗真菌 **Th17** 应答；`Langerin (CD207)` 与 `DC-SIGN (CD209)` 结合甘露糖（`DC-SIGN` 可被 HIV-1 与 HCV 劫持播散）。
  - **清道夫受体（`SR-A`、`CD36`）**：介导细菌吞噬，`CD36` 兼作 `TLR2/6` 识别 LTA 的共受体。
  - **甲酰肽受体（`FPR1`，GPCR）**：专一识别细菌蛋白特有的 `N-甲酰甲硫氨酸` 起始肽（哺乳动物仅线粒体蛋白含有），是最强效的白细胞趋化剂之一。

![[Abbas11e_Fig_4.4.png|600]]
> **🖼️ Fig. 4.4 看图要点**：左侧自上而下体现“双信号”产生 IL-1β（TLR 促核内转录 + NLRP3/NLRC4/AIM2 组装激活 `Caspase-1` 切割成熟），右侧展示胞质 LPS 经 `Caspase-4/5/11` 走非经典通路，最终均汇合于 **`Gasdermin D` 切割成孔**，同步实现 IL-1β/IL-18 释放与渗透性焦亡。

![[Custom_Ch04_PRR_Signaling_Network.png|700]]
> **🖼️ 拓展机制图看图要点**：一图打通全细胞三大空间区室（质膜、UNC93B 转运的内体、胞质）的全部核心 PRR，直观呈现不同病原信号最终向 **`NF-κB`（炎症 + 适应性信号 2）**、**`IRF3/7`（I 型 IFN 抗病毒）**与 **炎症小体/焦亡**三大下游枢纽汇聚的全局逻辑。

---

### 1.3 固有免疫的细胞与体液效应臂

#### 1.3.1 屏障上皮与抗菌肽
- **物理防线**：上皮细胞间**紧密连接**、皮肤角质层、黏膜**黏蛋白（Mucins）**粘液配合呼吸道纤毛摆动与肠道蠕动。
- **化学防线（抗菌肽）**：
  - **防御素（Defensins，29–34 aa，含 3 对二硫键，分 $\alpha$/$\beta$ 两类）**：黏膜上皮（如小肠隐窝 **Paneth 细胞**主产 $\alpha$-防御素/隐窝素）、中性粒细胞、NK 与 CTL 产生，插入并破坏细菌/真菌/包膜病毒膜结构。
  - **组织蛋白酶抑制素（Cathelicidin）**：18 kD 前体切割产生的 C 端片段 **`LL-37`** 可直接杀菌、中和革兰阴性菌 `LPS`、结合 DNA 激活 pDC 产 I 型 IFN（也是银屑病潜在自身抗原）。
- **上皮内淋巴细胞（IELs）**：含受限多样性的 $\alpha\beta$ 或 $\gamma\delta$ TCR，快速识别常见微生物结构或应激信号。

#### 1.3.2 固有淋巴细胞（ILC1–3）与 [[自然杀伤细胞|NK细胞]]
- **ILC 三大辅助亚群（驻留黏膜上皮，无 TCR，由警报素/细胞因子快速激活）**：均源自表达 `Id2` 的共同 ILC 前体——**`ILC1`**（`T-BET`，受 `IL-12/15/18` 激活产 `IFN-γ`，抗病毒，属 1 型免疫）、**`ILC2`**（`GATA3`，受 `IL-25/IL-33/TSLP` 激活产 `IL-5/IL-13`，抗蠕虫/过敏，属 2 型免疫）、**`ILC3`**（`RORγt`，受 `IL-1β/IL-23` 激活产 `IL-17/IL-22`，维护肠屏障，其亚型 `LTi` 表达淋巴毒素促淋巴器官发育，属 3 型免疫）。
- **⭐ NK 细胞的双效功能与 `ITAM`/`ITIM` 平衡调控**：
  - **两大功能**：① 颗粒胞吐释放**穿孔素（Perforin）**助**颗粒酶（Granzymes）**入胞诱发靶细胞凋亡（早期清除病毒/肿瘤，并弥补 CTL 被 MHC-I 下调逃逸的盲区）；② 响应巨噬细胞 `IL-12`/`IL-15`/`IL-18` 分泌 **`IFN-γ`**，反过来激活巨噬细胞杀灭胞内菌（正反馈抗胞内菌环路）。
  - **活化受体（结构-功能）**：胞质尾自带或非共价耦联含 **`ITAM`** 的信号亚基（`FcεRIγ`、`ζ`、`DAP12`），激活蛋白酪氨酸激酶（PTK）；主要成员包括 **`CD16 (FcγRIIIA)`**（识别靶细胞表面 `IgG1`/`IgG3` Fc 段，介导**抗体依赖细胞介导的细胞毒作用 ADCC**）、自然细胞毒受体（`NCRs`：`NKp46/30/44`）、活化型 `KIR2DS/3DS`、`CD94/NKG2C` 以及凝集素样受体 **`NKG2D`**（耦联含 `YxxM` 基序的 **`DAP10`**，识别病毒/肿瘤应激上调的 `MIC-A`/`MIC-B`/`ULBP`）。
  - **抑制受体与“自我缺失（Missing-self）”假说**：主要包括抑制型 **`KIR2DL/3DL`**（识别经典 `HLA-A/B/C`）与 **`CD94/NKG2A`**（识别展示其他 MHC-I 信号肽的非经典 **`HLA-E`**）。胞质尾含 **`ITIM`**，配体结合后磷酸化并招募**蛋白酪氨酸磷酸酶（PTP）**，去磷酸化阻断活化受体信号。⭐ ==健康细胞高表达 `MHC-I` → 抑制信号占优（不杀伤）；病毒或肿瘤下调 `MHC-I` 且上调应激配体 → 抑制解除 + 活化占优（精准杀伤）==。

![[Abbas11e_Fig_4.11.png|600]]
> **🖼️ Fig. 4.11 看图要点**：纵向对比胞质信号亚基与识别配体——上方活化受体均借外源接头（`FcεRIγ/ζ`、`DAP12` 携带 `ITAM`；`NKG2D` 独配 `DAP10` 携带 `YxxM`）传导激酶信号；下方抑制受体（`KIR2DL/3DL`、`CD94/NKG2A`）则自身胞质尾直接携带 `ITIM` 识别经典或非经典 MHC-I。

#### 1.3.3 体液可溶性效应分子（补体、五聚蛋白、胶原凝素、纤维胶凝蛋白）
- **[[补体系统|补体]]三条启动途径与共同终末效应**：
  - **替代途径（最古老，固有免疫核心）**：`C3` 在血浆低水平自发水解并沉积于细胞表面；哺乳动物细胞表面调节蛋白将其灭活，而微生物缺乏调节蛋白故在菌面级联放大。
  - **凝集素途径（固有免疫核心）**：血浆 **`MBL`**（识别末端甘露糖/岩藻糖）或**纤维胶凝蛋白（Ficolins，纤维蛋白原样头识别 N-乙酰葡糖胺与 LTA）**结合病原体后激活 **`MASP1/MASP2`**，启动与经典途径相同的 `C4`/`C2` 级联。
  - **经典途径**：**`C1q`** 结合菌面抗体 Fc 段（或五聚蛋白 `CRP`/`SAP`/`PTX3`）激活 `C1r`/`C1s`。
  - **共同效应**：均形成 `C3 转化酶` 裂解 `C3` → **`C3b`**（2–3 分钟内百万级共价包被菌面，强效**调理吞噬**）+ **`C3a`/`C5a`**（招募中性粒细胞、促肥大细胞脱颗粒与血管通透性增高，`C5a` 效力强于 `C3a`）+ **`MAC (C5b–9)`**（膜攻击复合物成孔裂解薄壁菌如奈瑟菌）。
- **五聚蛋白（Pentraxins）**：短五聚蛋白 **`CRP`**（识别细菌膜/凋亡细胞磷酸胆碱，感染时受 `IL-6`/`IL-1`/`TNF` 刺激肝脏合成飙升达 **1000 倍**，为经典临床急性期蛋白）与 **`SAP`**（识别磷脂酰乙醇胺）；长五聚蛋白 **`PTX3`**（DC/巨噬/内皮/中性粒颗粒分泌，抗烟曲霉与流感病毒）。三者均可结合 `C1q` 激活经典补体途径。
- **胶原凝素（Collectins）**：六聚体（胶原尾 + C 型凝集素头），包括血浆 **`MBL`**（兼作调理素结合吞噬细胞 C1q 受体）与肺泡表面活性蛋白 **`SP-A`/`SP-D`**（降肺泡表面张力并调理杀菌）。

---

### 1.4 急性炎症、吞噬杀菌与全身病理后果
- **急性炎症级联**：病原/损伤激活组织哨兵（肥大细胞释放组胺/前列腺素致血管扩张与血浆蛋白渗出；巨噬/DC 释放 `TNF`/`IL-1`/`IL-6`/趋化因子上调内皮 `E-selectin`/`ICAM-1`/`VCAM-1` 并动员骨髓造血）→ 中性粒细胞（早期）与单核细胞（后期）浸润 → 吞噬杀灭与 `M2`/TGF-β 介导的组织修复及 `TIM-4` 介导的**胞葬作用（Efferocytosis）**。
- **核心促炎与桥梁细胞因子**：
  - **`TNF`**：以 51 kD 三聚体结合 `TNFRI`（可募 `TRAF` 激活 NF-κB 亦可募凋亡接头激活 caspase）与 `TNFRII`；局部促内皮活化，全身致发热（内源性致热原刺激下丘脑前列腺素）、白细胞增多与急性期蛋白；⭐ ==过量全身 `TNF` 抑制心肌收缩力与血管平滑肌张力致**休克**、诱导内皮组织因子并抑制血栓调节蛋白致**弥散性血管内凝血（DIC）**，长期升高致**恶病质（Cachexia）**==。
  - **`IL-1`（`IL-1α`/`IL-1β`）**：经 **I 型 IL-1R（胞质含 TIR 域）**激活 `NF-κB`/`AP-1`；**II 型 IL-1R** 无信号功能，为竞争性**诱饵受体（Decoy receptor）**。
  - **`IL-6`**：经 `IL-6R` + 广谱信号亚基 **`gp130`** 激活 **`STAT3`**（可溶性 IL-6R 结合 IL-6 后作用于仅表达 gp130 的细胞称为**反式信号 Trans-signaling**）；强诱导肝脏急性期蛋白、浆细胞存活与 Th17 分化。
  - **`IL-12`（`p35/p40` 异二聚体）与 `IL-23`（`p19/p40` 异二聚体）**：共享 `p40` 亚基；`IL-12` 激活 **`STAT4`** 促 NK/T 细胞产 `IFN-γ` 并诱导 **Th1** 分化（与 IFN-γ 形成正反馈环）；`IL-23` 维持 **Th17** 分化。
  - **`IL-15`**（与 IL-2 共享 $\beta/\gamma$ 链，DC 可经 $\alpha$ 链**反式呈递**给 NK 细胞，维持 NK 与记忆 `CD8+` T 存活）；**`IL-18`**（依赖炎症小体切割，经 TIR 域增效 NK 产 IFN-γ）；**`IL-25`/`IL-33`/`TSLP`**（上皮来源，驱动 ILC2 与 Th2）。
- **⭐ 吞噬杀菌的三大胞内武器（吞噬溶酶体内隔离执行防误伤）**：
  1. **活性氧（ROS / 呼吸爆发）**：**吞噬细胞 NADPH 氧化酶**还原 $O_2$ 产生超氧自由基 → 歧化为 $H_2O_2$ → **髓过氧化物酶（MPO）**将卤离子转化为强杀菌次卤酸。
  2. **活性氮（NO）**：TLR + `IFN-γ` 诱导胞质 **`iNOS`** 将精氨酸转化为瓜氨酸与 `NO`，与 ROS 结合形成强杀菌过氧亚硝酸盐（`ONOO-`）。
  3. **蛋白水解酶**：中性粒细胞**弹性蛋白酶（Elastase）**、**组织蛋白酶 G（Cathepsin G）**；此外中性粒细胞依赖 **`PAD4`** 瓜氨酸化组蛋白释放 **NETs（NETosis）**捕获胞外菌。

---

### 1.5 [[I型干扰素|Type I IFNs]] 介导的抗病毒状态
- **产生与信号**：病毒核酸激活内体 `TLR3/7/8/9` 或胞质 `RLRs`/`cGAS-STING` → 诱导 `IFN-α`（主由 pDC 产）与 `IFN-β`（多细胞产）（黏膜上皮与 cDC 主产功能类似的 **III 型 IFN / `IFN-λ`**）→ 旁分泌/自分泌结合 **`IFNAR1/IFNAR2`** → 激活 **`STAT1`/`STAT2`/`IRF9`**。
- **⭐ 四大抗病毒效应**：
  1. **建立“抗病毒状态”**：诱导 **`PKR`**（dsRNA 激活后磷酸化 `eIF2α` 阻断病毒蛋白合成）、**`2',5'-寡腺苷酸合成酶（OAS）`**（激活 **`RNase L`** 降解病毒 RNA）、**`IFITs`**（结合 `eIF3` 及无帽 5'-三磷酸阻断翻译）、**`IFITMs`**（嵌入膜阻断流感/冠状等包膜病毒入侵）与 **`Mx GTPases`**（抑制病毒基因表达与组装）。
  2. **淋巴结截留淋巴细胞**：上调 **`CD69`** 抑制 `S1PR1`，延长淋巴细胞在淋巴结内遇抗原时间。
  3. **增强杀伤与 Th1 极化**：增强 NK 与 `CD8+` CTL 细胞毒活性并促 Th1 分化。
  4. **上调 `MHC-I` 表达**：增加病毒感染细胞表面病毒肽-MHC-I 呈递密度，提高对 `CD8+` CTL 杀伤的敏感性。

![[Abbas11e_Fig_4.19.png|600]]
> **🖼️ Fig. 4.19 看图要点**：清晰记忆 I 型 IFN 经旁分泌作用于**邻近未感染细胞**诱导的四条核心抗病毒效应酶支路（`IFIT` 阻 mRNA 翻译、`PKR` 磷酸化 `eIF2α` 阻蛋白合成、`OAS–RNase L` 降解病毒 RNA、`Mx GTPases` 阻基因表达与组装），提前构筑“防火墙”。

---

### 1.6 激发与塑形适应性免疫 & 固有免疫负反馈制动

```mermaid
graph LR
    subgraph DualSignal["固有免疫双信号激活与定向塑形适应性免疫"]
        Ag["微生物抗原 (Signal 1)"] --> Lym["初始 T / B 淋巴细胞"]
        PAMP["PAMPs / 疫苗佐剂 (明矾/CpG)"] --> PRR["DC / 补体替代途径"]
        PRR -->|"共刺激分子 CD80/86, 补体片段 (Signal 2)"| Lym
        PRR -->|"IL-12 -> Th1; IL-1/6/23 -> Th17; IL-25/33/TSLP -> Th2"| Diff["定向分化为最适效应亚群"]
    end
    subgraph Brake["同步启动的负反馈制动机制"]
        PAMP -->|"同步诱导"| IL10["IL-10 (抑巨噬/DC 产 IL-12 与 MHC-II)"]
        PAMP -->|"同步诱导"| IL1RA["IL-1RA 竞争阻断 + II型 IL-1R 诱饵受体"]
        PAMP -->|"TLR 诱导"| SOCS["SOCS 蛋白 (抑 JAK-STAT) & SHP1 (磷酸酶抑 TLR)"]
    end
```

- **双信号假说（Two-Signal Hypothesis）**：抗原提供**信号 1**（保证特异性），固有免疫诱导的共刺激分子（如 T 细胞需 `CD80`/`CD86`）、细胞因子及补体裂解产物（B 细胞）提供**信号 2**（确保仅在真正存在危险感染而非无害自身抗原时才激活适应性免疫）。**疫苗佐剂**（如人用**铝盐/明矾**可能通过激活炎症小体、乙肝疫苗 **`CpG`** 激活 `TLR9`）本质即人工模拟固有信号 2 与 DC 迁移。
- **负反馈制动机制（防炎症失控损伤宿主）**：
  - **`IL-10`**：由巨噬细胞、DC（M2 产量更高）及 Treg 产生，反过来抑制巨噬细胞与 DC 表达 `IL-1`、`TNF`、`IL-12`、共刺激分子及 `MHC-II`。
  - **IL-1 双重阻断**：天然竞争拮抗剂 **`IL-1RA`** + 无信号传导的 **II 型 IL-1 诱饵受体**。
  - **胞内信号刹车**：TLR 诱导 **`SOCS`** 蛋白抑制细胞因子受体的 `JAK-STAT` 通路；胞内酪氨酸磷酸酶 **`SHP1`** 负向调控 TLR 促炎信号；自噬蛋白亦参与限制炎症因子分泌。

---

## 2. 核心概念与亚群对比

### 表 1：固有免疫 vs 适应性免疫特异性与受体特征对比（Table 4.1）
| 比较维度 | 固有免疫（Innate Immunity） | 适应性免疫（Adaptive Immunity） |
| :--- | :--- | :--- |
| **识别特异性** | 微生物大类共享结构（PAMPs）及损伤自身分子（DAMPs）；约 1000 种模式 | 微生物及非微生物抗原精细结构细节；$>10^7$ 种抗原 |
| **受体编码与多样性** | **胚系基因直接编码**（可遗传）；<100 种不变受体 | 仅在 B/T 细胞经**体细胞基因重排**产生（不遗传）；仅 Ig 和 TCR 两类但具数百万种变体 |
| **受体分布** | **非克隆分布**：同谱系细胞表达相同受体 | **克隆分布**：不同特异性淋巴细胞克隆表达独特受体 |
| **免疫记忆** | 传统上无或极弱（新兴证据提示巨噬细胞与 NK 存在一定训练/记忆样反应） | 显著且高度特异的免疫记忆，二次应答更快速强烈 |
| **自我-非我辨别** | 高度精确（缺配体、区室隔离、调节蛋白抑制），极少直接引起自身免疫 | 依赖中枢/外周清除或失活自身反应克隆，可能失灵导致自身免疫病 |

### 表 2：核心细胞模式识别受体（PRRs）全景对比（Table 4.3 & 4.4 & 4.6）
| 受体家族 | 亚细胞定位 | 代表成员与配体 | 核心接头 / 信号通路 | 主要生物学输出 |
| :--- | :--- | :--- | :--- | :--- |
| **TLRs** | 质膜（1,2,4,5,6）<br/>内体（3,7,8,9） | `TLR4`(LPS/MD2/CD14)、`TLR2`(PGN/LTA)、`TLR5`(鞭毛)、`TLR3`(dsRNA)、`TLR7/8`(ssRNA)、`TLR9`(CpG) | `TIR` 域 → `MyD88`（除 TLR3）或 `TRIF`（仅 TLR3/4） | `NF-κB`（促炎 + 共刺激）& `IRF3/7`（I 型 IFN） |
| **NLRs (非炎症小体)** | 胞质 | `NOD1`(革兰阴性菌 DAP)、`NOD2`(广谱细菌 MDP) | `CARD` 域 → `RIP2` 激酶 | `NF-κB` 促炎、自噬、肠道防御素分泌 |
| **炎症小体** | 胞质 | `NLRP3`($K^+$外流/ROS/结晶/ATP)、`NLRC4`(鞭毛)、`AIM2`(dsDNA)、`Casp4/5/11`(胞质 LPS) | `ASC` → `Caspase-1`（或非经典 `Casp4/5/11`） | 切割活化 **`IL-1β`/`IL-18`** + **`Gasdermin D` 焦亡** |
| **RLRs** | 胞质 | `RIG-I`(无帽 5'-PPP RNA)、`MDA5`(长 dsRNA) | 线粒体外膜 `MAVS` → `TRAF` → `TBK1`/`IKK` | `IRF3/7` & `NF-κB` → **I 型 IFN** |
| **CDSs** | 胞质 | `cGAS`(微生物/损伤自身 dsDNA) → `2'3'-cGAMP` | 内质网→高尔基体 **`STING`** → `TBK1` | `IRF3/7` → **I 型 IFN** + **自噬** |
| **CLRs** | 质膜 | `Dectin-1`($\beta$-葡聚糖)、`Dectin-2`/`Mincle`(高甘露糖)、`CD206`(甘露糖) | `ITAM`（或 `FcRγ`）→ `SYK` → `CARD9` | `NF-κB` 促炎、吞噬、诱导抗真菌 **Th17** |

### 表 3：单基因自身炎症综合征分类速查（Table 4.5，⭐ 临床高频）
| 类别 | 突变基因 / 蛋白 | 致病机制 | 代表疾病 | 典型临床特征与靶向思路 |
| :--- | :--- | :--- | :--- | :--- |
| **炎症小体病（IL-1/IL-18 驱动）** | `NLRP3` (cryopyrin) / `MEFV` (pyrin) | 功能获得性突变，炎症小体失控活化 | **CAPS** / **家族性地中海热 (FMF)** | 反复发热、嗜中性皮疹、浆膜炎、关节炎；**IL-1 拮抗剂（如重组 IL-1RA）**疗效显著 |
| **炎症小体病** | `IL1RN` (`IL-1RA`) / `NLRC4` | `IL-1RA` 缺失（DIRA）；`NLRC4` 增益致 `IL-18` 过量 | **DIRA** / **AIFEC** | DIRA 致严重骨与皮肤炎症；NLRC4 致婴儿肠炎与噬血细胞综合征（HLH） |
| **I 型干扰素病（Interferonopathies）** | `TREX1`/`SAMHD1`/`RNASEH2`、`ADAR1`、`TMEM173 (STING)` | 核酸酶/RNA 编辑酶缺失致核酸堆积，或 `STING` 功能获得 | **AGS** / **SAVI** | 脑白质病、皮肤血管病变、发热、间质性肺病 |
| **广谱固有调控异常** | `UBA1`（E1 泛素激活酶，体细胞 X 连锁突变） | 造血干/髓系前体泛素化缺陷 | **VEXAS 综合征** | 反复发热、软骨炎、肺嗜中性浸润、血管炎及血液学异常 |

---

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **诺贝尔奖级里程碑实验**：
>   - **Lemaitre / Hoffmann (1996)** 发现果蝇 `Toll` 基因抗真菌功能；**Medzhitov & Janeway (1997)** 首次证实人源 Toll 同源物可激活适应性免疫所需分子；**Poltorak & Beutler (1998)** 在 LPS 无应答小鼠（`C3H/HeJ`）中鉴定出 **`TLR4` 基因突变**，确立 TLR4 为 LPS 受体。
>   - **Martinon & Tschopp (2002)** 首次描述了激活 Caspase-1 与切割 pro-IL-1β 的多蛋白平台——**炎症小体**。
> - **重要人类免疫缺陷与遗传易感性**：
>   - **`TLR3` 或 `UNC93B` 缺陷**：对**单纯疱疹病毒性脑炎（HSV encephalitis）**高度易感。
>   - **`NOD2` 多态性 vs 功能获得突变**：`NOD2` 感知缺陷多态性增加**克罗恩病（Crohn's disease）**风险；`NOD2` 功能获得突变致全身炎症性疾病 **Blau 综合征**。
>   - **慢性肉芽肿病（CGD）**：吞噬细胞 **NADPH 氧化酶**亚基遗传缺陷，无法产 ROS 致严重细菌感染。
>   - **补体缺陷**：**`C3` 缺陷**致反复致命细菌感染；终末 **`MAC` 缺陷**特异增加对薄壁**奈瑟菌（*Neisseria*）**的易感性。
>   - **`IL-12Rβ1` 缺陷**：对胞内菌（**沙门氏菌、分枝杆菌**）高度易感；**`IL-10R` 失活突变**：婴儿期发生重度结肠炎。
>   - **重症 COVID-19 与 I 型 IFN 缺陷**：约 10% 重症患者存在抗自身 I 型 IFN 的自身抗体，约 4% 携带削弱 I 型 IFN 生成或信号的遗传突变。
> - **靶向生物制剂临床转化**：
>   - **抗 TNF 制剂**：类风湿关节炎、IBD、银屑病基石药物（但阻断 TNF 增加感染失控风险，且抗 TNF 临床试验对人类**脓毒性休克**未能显著降低死亡率）。
>   - **抗 IL-1 / 重组 IL-1RA**：治疗 CAPS、DIRA 及常规药物耐药的**重度痛风**（尿酸钠结晶损伤溶酶体激活 NLRP3 炎症小体），并探索用于动脉粥样硬化（胆固醇结晶）与阿尔茨海默病（$\beta$-淀粉样蛋白）。
>   - **抗 IL-6R 单抗**：治疗类风湿关节炎及 HHV-8（编码病毒 IL-6 同源物）相关 Castleman 病；**抗 p40 单抗**（同阻 IL-12 与 IL-23）：获批治疗 IBD 与银屑病；**IFN-α** 用于病毒性肝炎/部分肿瘤，**IFN-β** 用于多发性硬化。

> [!warning] ⚠️ 易错点、例外与边界条件
> 1. **自身炎症性疾病（Autoinflammatory）≠ 自身免疫病（Autoimmune）**：前者是**固有免疫**（如炎症小体、I 型 IFN 通路）单基因或体细胞突变导致的无明显诱因自发细胞因子驱动炎症；后者是**适应性免疫**（自身抗体/自身反应性 T 细胞）介导（但固有细胞因子失调可诱发继发自身免疫如 SLE）。
> 2. **坏死 vs 凋亡的 DAMP 释放差异**：细胞坏死释放 DAMPs 强力触发炎症；**细胞凋亡一般不释放 DAMPs**，且巨噬细胞经 `TIM-4` 吞噬凋亡细胞（胞葬作用）会主动**抑制**炎症反应。
> 3. **IL-1β 释放不走经典内质网-高尔基体途径**：`IL-1α`/`IL-1β` 均无疏水信号肽，成熟 `IL-1β` 依赖 `Caspase-1` 切割 **`Gasdermin D`** 在质膜打孔释放（或随焦亡释放）。
> 4. **NK 细胞 vs ILC1 的关键区别**：二者同属 1 型固有免疫且均分泌 `IFN-γ`，但 **NK 细胞具穿孔素/颗粒酶细胞毒杀伤功能**且大量循环于血与脾脏，而 **ILC1 无细胞毒功能**且主要驻留于外周组织。
> 5. **`IL-12` 与 `IL-23` 的共有亚基陷阱**：二者共享 **`p40`** 亚基（`IL-12 = p35 + p40`；`IL-23 = p19 + p40`），因此抗 p40 单抗会**同时**阻断 Th1 与 Th17 两条通路。
> 6. **脓毒性休克（Sepsis）vs SIRS**：革兰阴性菌 LPS 或阳性菌 LTA 经血流触发多器官 TLR/TNF 暴发致脓毒性休克，但严重烧伤、创伤、胰腺炎等**非感染性损伤**释放大量 DAMPs 亦可引发类似休克综合征（**SIRS**）；且实验动物中抗 TNF 可救命，但人类脓毒症临床试验失败，提示多细胞因子冗余。

---
**🔗 关联概念索引**：[[Toll样受体|TLRs]] · [[炎症小体|Inflammasomes]] · [[RIG样受体|RLRs]] · [[cGAS-STING通路]] · [[C型凝集素受体|CLRs]] · [[自然杀伤细胞|NK细胞]] · [[补体系统|Complement]] · [[I型干扰素|Type I IFNs]] · [[肿瘤坏死因子|TNF]] · [[白细胞介素-1|IL-1]] · [[白细胞介素-6|IL-6]] · [[白细胞介素-10|IL-10]] · [[IL-1受体拮抗剂|IL-1RA]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
