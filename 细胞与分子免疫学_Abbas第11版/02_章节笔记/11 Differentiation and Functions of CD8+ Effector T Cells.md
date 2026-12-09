---
book: Cellular and Molecular Immunology
edition: 11
chapter: 11
title_en: "Differentiation and Functions of CD8+ Effector T Cells"
title_zh: CD8+效应T细胞的分化与功能
status: 待核对
source_pdf_pages: "271-280"
chapter_pdf_pages: 10
tags:
  - 免疫学
  - Abbas11
---

# 11 Differentiation and Functions of CD8+ Effector T Cells · CD8+效应T细胞的分化与功能

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/10 Differentiation and Functions of CD4+ Effector T Cells|上一章]] · [[02_章节笔记/12 B-Cell Activation and Antibody Production|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/11 Differentiation and Functions of CD8+ Effector T Cells.pdf|打开本章PDF]]
- 原始 PDF 第 271–280 页；拆分后共 10 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- Differentiation of CD8+ T Cells Into Cytotoxic T Lymphocytes（原PDF第271页；本章PDF第1页）
  - Nature of Antigen and Antigen-Presenting Cells for Activation of CD8+ T Lymphocytes（原PDF第272页；本章PDF第2页）
  - Role of Costimulation and Helper T Cells（原PDF第272页；本章PDF第2页）
  - Role of Cytokines and Transcription Factors（原PDF第273页；本章PDF第3页）
  - Inhibition of CD8+ T-Cell Responses: T-Cell Exhaustion（原PDF第273页；本章PDF第3页）
- Effector Functions of CD8+ Cytotoxic T Lymphocytes（原PDF第275页；本章PDF第5页）
  - Mechanisms of Cytotoxic T Lymphocyte–Mediated Cytotoxicity（原PDF第275页；本章PDF第5页）
    - Recognition of Antigen and Activation of Cytotoxic T Lymphocytes（原PDF第276页；本章PDF第6页）
    - Killing of Target Cells by Cytotoxic T Lymphocytes（原PDF第277页；本章PDF第7页）
  - Cytokine Production by CD8+ Effector T Cells（原PDF第278页；本章PDF第8页）
  - CD8+ T-Cell Memory（原PDF第278页；本章PDF第8页）
- Roles of CD8+ Cytotoxic T Lymphocytes in Host Defense（原PDF第278页；本章PDF第8页）
- Summary（原PDF第279页；本章PDF第9页）
- Selected Readings（原PDF第279页；本章PDF第9页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 病毒作为专性胞内寄生体，一旦侵入宿主细胞，抗体与吞噬细胞便难以触及，必须依靠 **[[细胞毒性T淋巴细胞|CTL]]（CD8+ 效应 T 细胞）**精准识别并处决受感染细胞或肿瘤细胞。初始 CD8+ T 细胞的激活通常高度依赖 **cDC1 的交叉呈递**、**CD4+ 辅助性 T 细胞的“许可（Licensing）”**以及 IL-2/IL-12/I 型 IFN 细胞因子信号；在慢性病毒感染或肿瘤微环境中，持续抗原刺激会诱导以 **TOX** 与 **PD-1/TIM-3/LAG-3** 高表达为特征的 **[[T细胞耗竭|T细胞耗竭]]**。成熟 CTL 杀伤靶细胞的核心武器是经由高度极化的分泌突触定向释放 **[[穿孔素|Perforin]]、[[颗粒酶|Granzymes]] 与 [[颗粒溶素|Granulysin]]** 诱导靶细胞凋亡（辅以 **[[FAS/FASL]]** 死亡受体途径），并在连续“连环杀伤”过程中自身完好无损。

> [!info] 🧬 关键分子与细胞速查
> - **[[细胞毒性T淋巴细胞|CTL]]**：初始 CD8+ T 细胞经抗原 + 协同刺激 + 细胞因子分化而成 / 识别任何有核靶细胞表面的 **MHC-I-肽复合物** / 通过颗粒胞吐与 FASL 途径精准诱导靶细胞凋亡，并分泌 IFN-$\gamma$
> - **[[穿孔素|Perforin]]（PRF1）**：CTL 与 NK 细胞胞质溶细胞颗粒核心膜打孔蛋白（与补体 C9 同源） / 在靶细胞质膜或内体膜上聚合形成跨膜孔道 / ==专职递送颗粒酶进入靶细胞胞质==（自身缺陷致 2 型家族性噬血综合征 FHL2）
> - **[[颗粒酶|Granzymes]]（A、B 等）**：CTL 颗粒内的丝氨酸蛋白酶家族 / 经穿孔素孔道进入靶细胞胞质 / **颗粒酶 B** 直接切割并激活 **Caspase-3** 与 **BID**（经线粒体释放细胞色素 c），迅速触发靶细胞凋亡
> - **[[颗粒溶素|Granulysin]]**：人类 CTL 颗粒特有的抗菌/溶细胞肽（小鼠无同源基因） / 破坏胞内细菌与真菌细胞膜 / 使 CTL 能直接杀灭寄生于靶细胞内的结核杆菌等胞内微生物
> - **[[T细胞耗竭|T细胞耗竭]]（Exhaustion）**：慢性感染与肿瘤中 CD8+ T 细胞分化出的功能低能状态 / 由转录因子 **[[TOX]]** 表观遗传锁定，高表达 **PD-1、TIM-3、LAG-3、CTLA-4** / 分为可被免疫检查点阻断唤醒的 **TCF1+ 前体耗竭细胞（$T_{PEX}$）**与不可逆的 **终末耗竭细胞（$T_{TEX}$）**
> - **[[FAS/FASL]]（CD95/CD178）**：活化 CTL 表达 FASL，靶细胞表达死亡受体 FAS / 结合后经 FADD 招募激活 **Caspase-8 → Caspase-3** / 辅助溶细胞途径（在颗粒途径完好时仅占次要地位，但对淋巴细胞稳态至关重要）

## 1. 核心机制与过程拆解

### 1.1 初始 CD8+ T 细胞的激活与 CD4+ T 细胞的辅助机制

- **交叉呈递的必要性**：多数病毒仅感染上皮细胞或实质细胞而不感染 DC，且肿瘤细胞不表达 B7 协同刺激分子；因此初始 CD8+ T 细胞的启动极度依赖 **cDC1** 通过**交叉呈递（Cross-presentation）**将外源病毒/肿瘤蛋白装载到 MHC-I 上，并同步提供高水平 B7 协同刺激。
- ⭐ **CD4+ 辅助性 T 细胞助力 CD8+ T 细胞（尤其是记忆生成）的两大机制**：
  1. **间接“许可（Licensing）”APC**：识别同一 APC 上 MHC-II 肽段的 CD4+ 辅助 T 细胞上调 **CD40L**，结合 DC 表面 **CD40**，使 DC 高度活化并上调 B7 与 IL-12/IL-15 表达，赋予 DC 强效激活初始 CD8+ T 细胞的能力。
  2. **直接分泌细胞因子**：CD4+ T 细胞在微环境中分泌 **IL-2 与 IL-21**，直接驱动 CD8+ T 细胞爆发式克隆扩增、获得杀伤装备，并==决定性地保障长寿命、能二次扩增的 **CD8+ 记忆 T 细胞**形成==（缺乏 CD4+ 辅助时，初次 CTL 仍可在强炎症下产生，但形成的记忆 CD8+ T 细胞在二次感染时存在严重扩增缺陷）。
- **核心细胞因子与转录因子**：**IL-12 与 I 型干扰素（IFN-$\alpha/\beta$）**提供关键“第三信号”，联合 IL-2 激活主控转录因子 **T-bet** 与 **Eomesodermin（Eomes）**，开启穿孔素、颗粒酶 B 与 IFN-$\gamma$ 的基因转录。

![[Abbas11e_Fig_11.2.png|600]]
> **🖼️ Fig. 11.2 看图要点**：牢记 CD4+ T 细胞帮助 CD8+ T 细胞的两条并行路径——上方为 CD4+ 直接分泌 IL-2/IL-21 作用于 CD8+；下方为 CD4+ 借由 CD40L-CD40 反向升级（License）同一 DC 的 B7 表达，形成“三细胞（DC + CD4 + CD8）协作平台”。

### 1.2 慢性抗原刺激与 CD8+ T 细胞耗竭（Exhaustion）

- **发生背景**：急性感染中抗原迅速清除，CTL 正常收缩并生成高功能记忆细胞；而在**慢性病毒感染（如 HIV、HBV、HCV、小鼠 LCMV Clone 13）**或**实体肿瘤**中，持续不断的 TCR 抗原刺激将 CD8+ T 细胞推向一种独特的表观遗传分化轨道——**T 细胞耗竭（Exhaustion）**。
- **分子特征与分层演化（Abbas 11e 核心更新）**：
  - **功能逐步丧失**：依次失去 IL-2 产生与增殖能力 → TNF 分泌 → IFN-$\gamma$ 分泌与杀伤活性，同时持续高表达多种抑制性受体（**PD-1、CTLA-4、LAG-3、TIM-3、TIGIT**）。
  - ⭐ **两个关键亚群与主控转录因子**：
    1. **前体耗竭 T 细胞（$T_{PEX}$，TCF1$^+$ SLAMF6$^+$ PD-1$^{int}$）**：保留干细胞样自我更新能力，==是临床抗 PD-1/PD-L1 免疫检查点阻断治疗后真正能够重新扩增、恢复杀伤活力的响应主力==！
    2. **终末耗竭 T 细胞（$T_{TEX}$，TOX$^+$ PD-1$^{hi}$ TIM-3$^+$）**：在转录因子 **TOX** 驱动下发生深度表观遗传重塑并锁定终末耗竭态，即使阻断 PD-1 也难以逆转。
- **进化意义**：耗竭并非单纯的“免疫失灵”，而是一种进化保护机制——当病毒无法被彻底清除时，适度调低 CTL 杀伤力以**避免宿主机体死于灾难性的免疫病理组织破坏**（如爆发性肝衰竭）。

![[Abbas11e_Fig_11.3.png|600]]
> **🖼️ Fig. 11.3 看图要点**：对比急性感染（产生高效效应细胞与记忆细胞）与慢性感染/肿瘤（走向耗竭并高表达 PD-1 等检查点）的分岔轨迹，并理解检查点阻断剂如何重新唤醒耗竭池中的前体细胞。

### 1.3 CTL 杀伤靶细胞的四步精准序列与“连环杀手”机制

1. **抗原识别与免疫突触形成（Conjugate Formation）**：CTL 识别靶细胞表面特异性 **MHC-I-肽复合物**（效应期对 B7 协同刺激依赖极低）；TCR 信号瞬间激活整合素 **LFA-1**（构象转为高亲和力）紧紧锚定靶细胞 **ICAM-1**，在接触面构建严密密封的**溶细胞免疫突触（Secretory synapse）**，防止毒性颗粒外泄误伤邻近正常“旁观者”细胞。
2. **细胞骨架极化与定向胞吐（Granule Exocytosis）**：数分钟内，CTL 内部的**微管组织中心（MTOC）**、高尔基体与富含毒性蛋白的溶细胞颗粒迅速向突触接触面极化移动，与质膜融合并将颗粒内容物定向倾泻入极窄的突触间隙。
3. **靶细胞死亡程序启动（Lethal Hit）**：
   - ⭐ **穿孔素-颗粒酶主途径（占绝对主导，Ca$^{2+}$ 依赖）**：在颗粒内部酸性环境中，穿孔素与颗粒酶结合于蛋白聚糖 **丝甘蛋白聚糖（Serglycin）**上处于失活安全态。释放至中性含 Ca$^{2+}$ 的突触间隙后，**穿孔素（Perforin）**插入靶细胞质膜（或内吞后的内体膜）聚合成孔，将 **颗粒酶 B** 与 **颗粒酶 A** 送入靶细胞胞质。颗粒酶 B 精准切割并激活 **Caspase-3**（直接凋亡）及 BH3-only 蛋白 **BID**（tBID 触发线粒体释放细胞色素 c 激活 Caspase-9/3），促使靶细胞在 **2–6 小时内**发生 DNA 片段化凋亡（连带降解胞内病毒基因组）。颗粒溶素（Granulysin）则直接裂解胞内细菌/真菌膜。
   - **FASL-FAS 次要途径（非 Ca$^{2+}$ 依赖）**：CTL 表面 **FASL** 交联靶细胞 **FAS（CD95）**，经 FADD-Caspase-8 触发外源性凋亡。
4. ⭐ **脱离与连环杀伤（Serial Killing）及 CTL 自保机制**：
   - 递送致命打击后，CTL 迅速解离并去寻找下一个受感染靶细胞（靶细胞随后自行凋亡解体）。
   - **为何 CTL 不会被自己的穿孔素/颗粒酶杀伤？** ① 颗粒膜内侧附着的 **组织蛋白酶 B（Cathepsin B）**在胞吐时移至 CTL 质膜表面，直接切割回弹的穿孔素；② CTL 胞质高表达丝氨酸蛋白酶抑制剂 **Spi6（人源 PI-9 / SerpinB9）**，专一中和泄漏的颗粒酶 B。

![[Abbas11e_Fig_11.4.png|600]]
> **🖼️ Fig. 11.4 看图要点**：按 1→4 顺序追踪 CTL 作为“连环杀手”的完整循环——识别与 LFA-1 紧固 → MTOC 与颗粒向突触极化 → 释放颗粒递送致命打击 → CTL 毫发无损脱离去杀伤下一个靶细胞。

![[Abbas11e_Fig_11.6.png|600]]
> **🖼️ Fig. 11.6 看图要点**：看清穿孔素/颗粒酶（走内体/质膜成孔 → Caspase-3 & BID 线粒体凋亡）与 FASL-FAS（走死亡受体 → Caspase-8 凋亡）两条胞内死亡级联的汇合点。

![[Custom_Ch11_CD8_CTL_Killing_Exhaustion_HLH.png|700]]
> **🖼️ 拓展机制图看图要点**：四宫格系统整合了第 11 章的四大考试核心——cDC1 交叉呈递与 CD4 许可、分泌突触与自保机制（Cathepsin B/Spi6）、TCF1→TOX 耗竭演进，以及家族性噬血细胞性淋巴组织细胞增生症（FHL2–5）的分子病机。

```mermaid
graph LR
    A["cDC1 交叉呈递 MHC-I<br/>+ CD4+ 许可 (CD40L / IL-2 / IL-21)"] --> B["初始 CD8+ T 细胞<br/>T-bet / Eomes 活化"]
    B -->|"急性感染: 抗原清除"| C["高效 CD8+ CTL<br/>分泌突触: 穿孔素/颗粒酶B/颗粒溶素"]
    C --> D["靶细胞 Caspase-3/BID 凋亡<br/>+ CTL 分泌 IFN-γ 协同抗病毒"]
    C --> E["收缩期后留下 CD8+ 记忆细胞<br/>(TCM / TEM / TRM)"]
    B -->|"慢性感染 / 肿瘤持续刺激"| F["TCF1+ 前体耗竭 (TPEX)<br/>可被抗 PD-1 唤醒"]
    F -->|"TOX 表观遗传锁定"| G["终末耗竭 (TTEX)<br/>PD-1hi / TIM-3+ / LAG-3+"]
```

### 1.4 CTL 的非溶细胞功能与宿主防御

- **细胞因子分泌**：除直接杀伤外，CD8+ CTL 还能大量分泌 **IFN-$\gamma$**（激活巨噬细胞、上调靶细胞 MHC-I 表达、抑制病毒复制）与 **TNF**，因此在抗胞内菌（如结核杆菌）及迟发型超敏反应中也扮演重要角色。

## 2. 核心概念与亚群对比

### 表 11.1：CTL 两种核心杀伤途径对比
| 比较维度 | 穿孔素-颗粒酶途径（主途径） | FASL-FAS 途径（次途径） |
| :--- | :--- | :--- |
| **依赖条件** | 严格依赖胞外 **Ca$^{2+}$** 与免疫突触定向胞吐 | **不依赖 Ca$^{2+}$**，依赖膜表面配体-受体结合 |
| **关键效应分子** | 穿孔素（成孔）、颗粒酶 B（激活 Caspase-3/BID）、颗粒酶 A、颗粒溶素 | CTL 表面 FASL（CD178）结合靶细胞 FAS（CD95） |
| **下游死亡通路** | 直接激活 Caspase-3 + 切割 BID 触发线粒体内源凋亡 | 死亡结构域招募 FADD → 激活 Caspase-8 外源凋亡 |
| **生理主导地位** | **杀伤病毒感染细胞与肿瘤细胞的绝对主力** | 辅助杀伤；更核心的功能是介导免疫稳态（清除活化自身反应性淋巴细胞） |
| **基因缺陷临床表型** | **家族性噬血细胞性淋巴组织细胞增生症（FHL）** | **自身免疫性淋巴增生综合征（ALPS）** |

### 表 11.2：前体耗竭（$T_{PEX}$）与终末耗竭（$T_{TEX}$）CD8+ T 细胞对比
| 特征 | 前体耗竭 T 细胞（$T_{PEX}$） | 终末耗竭 T 细胞（$T_{TEX}$） |
| :--- | :--- | :--- |
| **标志分子与主控因子** | **TCF1$^+$、SLAMF6$^+$、CXCR5$^+$**、PD-1$^{int}$ | **TOX$^+$**、PD-1$^{hi}$、TIM-3$^+$、LAG-3$^+$ |
| **定位与增殖潜能** | 驻留淋巴结或肿瘤三级淋巴结构；保留自我更新与扩增潜能 | 浸润外周病灶或肿瘤实质；增殖能力丧失 |
| **对免疫检查点阻断的响应** | ⭐ **高度敏感**，抗 PD-1 治疗后剧烈扩增并分化为效应细胞 | **基本无响应**，表观遗传已锁定 |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **家族性噬血细胞性淋巴组织细胞增生症（Familial HLH, FHL）**：因 CTL 与 NK 细胞溶细胞颗粒释放或功能缺陷引起的致命性高炎症风暴——
>   - **FHL2**：**PRF1（穿孔素）**突变（无法打孔）。
>   - **FHL3**：**UNC13D（Munc13-4）**突变（颗粒预备/Priming 障碍）。
>   - **FHL4**：**STX11（Syntaxin-11）**突变（颗粒锚定/Docking 障碍）。
>   - **FHL5**：**STXBP2（Munc18-2）**突变（膜融合障碍）。
>   - **反直觉病机**：由于 CTL 无法有效杀死受感染的 APC，CTL 与 APC 保持长时间持续接触并不断疯狂分泌 **IFN-$\gamma$**，过度激活全身巨噬细胞吞噬血细胞并引发致命**细胞因子风暴**（靶向抗 IFN-$\gamma$ 单抗 **Emapalumab** 已获批治疗）。
> - **急性病毒性肝炎的免疫病理**：乙肝（HBV）与丙肝（HCV）病毒本身几乎不直接裂解肝细胞，临床上的肝细胞坏死与转氨酶升高实为宿主 **CD8+ CTL 杀伤受感染肝细胞**所致。
> - **经典实验（Barber & Ahmed, 2006）**：在慢性 LCMV 感染小鼠模型中，阻断 **PD-1/PD-L1** 信号成功逆转耗竭 CD8+ T 细胞功能并清除病毒，直接催生了现代肿瘤免疫治疗革命。

> [!warning] ⚠️ 易错点、例外与边界条件
> 1. **穿孔素本身不是靠“渗透裂解”杀死靶细胞**：早期曾误以为穿孔素像补体 MAC 一样把靶细胞胀破；现代证实其核心生理作用是在靶细胞质膜/内体膜打孔，**作为“特洛伊木马通道”将颗粒酶送入胞质诱导程序性凋亡**（凋亡可顺带激活核酸酶切碎病毒 DNA/RNA，且不引发剧烈坏死性炎症）。
> 2. **为何 CTL 杀伤必须精准不伤及无辜（旁观者）**：① 仅在识别特异性 pMHC 后触发 MTOC 极化；② LFA-1 形成的 pSMAC 密封环将穿孔素/颗粒酶严格禁锢在突触间隙内。
> 3. **CD4+ 辅助对 CD8+ 初次应答 vs 记忆应答的差异**：在强炎症急性感染（如许多病毒直接强烈激活 DC 的 TLR）中，初始 CD8+ T 细胞可不依赖 CD4+ 帮助完成初次扩增；但在弱炎症感染、肿瘤或交叉呈递情境下，以及**生成能有效二次应答的 CD8+ 记忆细胞**时，CD4+ T 细胞的辅助不可或缺。

---
**🔗 关联概念索引**：[[细胞毒性T淋巴细胞|CTL]] · [[穿孔素|Perforin]] · [[颗粒酶|Granzymes]] · [[颗粒溶素|Granulysin]] · [[FAS/FASL]] · [[T细胞耗竭|T细胞耗竭]] · [[TOX]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
