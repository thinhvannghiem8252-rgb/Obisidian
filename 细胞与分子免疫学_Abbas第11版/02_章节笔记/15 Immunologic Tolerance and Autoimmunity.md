---
book: Cellular and Molecular Immunology
edition: 11
chapter: 15
title_en: "Immunologic Tolerance and Autoimmunity"
title_zh: 免疫耐受与自身免疫
status: 待核对
source_pdf_pages: "358-380"
chapter_pdf_pages: 23
tags:
  - 免疫学
  - Abbas11
---

# 15 Immunologic Tolerance and Autoimmunity · 免疫耐受与自身免疫

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/14 Specialized Immunity at Epithelial Barriers and in Immune-Privileged Tissues|上一章]] · [[02_章节笔记/16 Immunity to Microbes|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/15 Immunologic Tolerance and Autoimmunity.pdf|打开本章PDF]]
- 原始 PDF 第 358–380 页；拆分后共 23 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- Overview of Immunologic Tolerance（原PDF第358页；本章PDF第1页）
- T-Lymphocyte Tolerance（原PDF第360页；本章PDF第3页）
  - Central T-Cell Tolerance（原PDF第360页；本章PDF第3页）
  - Peripheral T-Cell Tolerance（原PDF第362页；本章PDF第5页）
    - Suppression by Regulatory T Cells（原PDF第362页；本章PDF第5页）
      - Phenotypic Markers and Heterogeneity of Regulatory T Cells.（原PDF第364页；本章PDF第7页）
      - Generation and Maintenance of Regulatory T Cells.（原PDF第365页；本章PDF第8页）
      - Mechanisms of Action of Regulatory T Cells.（原PDF第365页；本章PDF第8页）
      - Inhibitory Cytokines Produced by Regulatory T Cells.（原PDF第365页；本章PDF第8页）
      - Role of Regulatory T Cells in Self-Tolerance.（原PDF第366页；本章PDF第9页）
  - Anergy and Exhaustion（原PDF第367页；本章PDF第10页）
    - Deletion of T Cells by Apoptotic Cell Death（原PDF第368页；本章PDF第11页）
- B-Lymphocyte Tolerance（原PDF第368页；本章PDF第11页）
  - Central B-Cell Tolerance（原PDF第368页；本章PDF第11页）
  - Peripheral B-Cell Tolerance（原PDF第369页；本章PDF第12页）
- Tolerance to the Fetus, Commensal Microbes, and Other Foreign Antigens（原PDF第370页；本章PDF第13页）
  - Therapeutic Tolerance Induction（原PDF第370页；本章PDF第13页）
- Mechanisms of Autoimmunity（原PDF第371页；本章PDF第14页）
  - General Features of Autoimmune Disorders（原PDF第371页；本章PDF第14页）
  - Immunologic Abnormalities Leading to Autoimmunity（原PDF第372页；本章PDF第15页）
  - Genetic Basis of Autoimmunity（原PDF第372页；本章PDF第15页）
    - Association of MHC Alleles With Autoimmunity（原PDF第373页；本章PDF第16页）
    - Polymorphisms in Non-HLA Genes Associated With Autoimmunity（原PDF第374页；本章PDF第17页）
    - Inherited Single-Gene (Mendelian) Abnormalities That Cause Autoimmunity（原PDF第376页；本章PDF第19页）
  - Role of Infections in Autoimmunity（原PDF第376页；本章PDF第19页）
  - Other Factors in Autoimmunity（原PDF第378页；本章PDF第21页）
- Summary（原PDF第378页；本章PDF第21页）
- SELECTED READINGS（原PDF第379页；本章PDF第22页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 免疫耐受（Immunologic Tolerance）是指淋巴细胞接触特定抗原后产生的主动无应答状态，其核心使命是防止免疫系统攻击自身组织，同时保持对病原体的高效清除。本节围绕“==中枢耐受（胸腺与骨髓）与外周耐受（无能、抑制、凋亡）双重防线==”展开，系统解析 T 细胞与 B 细胞耐受的分子机制（如 AIRE、CTLA-4、PD-1、FOXP3+ Treg、受体编辑等），并阐明当遗传易感基因（以 HLA 为首）与环境触发因素（感染、组织损伤、菌群失调）协同打破耐受阈值时，如何引爆自身免疫性疾病。

> [!info] 🧬 关键分子与细胞速查
> - **[[自身免疫调节因子|AIRE]]**：胸腺髓质上皮细胞（mTECs）表达 / 结合组蛋白 H3 调控染色质重塑 / 驱动全基因组组织限制性抗原（TRAs）异位表达，确保中枢阴性选择
> - **[[调节性T细胞|Treg]]**：胸腺（tTreg）或外周（pTreg）发育的 CD4+CD25+FOXP3+ T 细胞 / 依赖 IL-2 存活 / 通过 CTLA-4 剥夺 B7、分泌 IL-10/TGF-$\beta$ 及消耗 IL-2 维持外周耐受
> - **[[FOXP3]]**：Treg 主控转录因子（X 连锁） / 结合 NFAT 协同调控抑制基因 / 维持 Treg 谱系稳定与抑制功能；突变导致 IPEX 综合征
> - **[[CTLA-4]]**（CD152）：活化 T 细胞与 Treg 表达 / 胞外区高亲和力竞争结合 APC 表面的 B7-1/B7-2（亲和力远高于 CD28） / 阻断共刺激并通过转胞吞（Transendocytosis）剥夺 APC 表面 B7
> - **[[PD-1]]**（CD279）：活化及耗竭 T 细胞表达 / 结合外周组织与 APC 表面的 PD-L1/PD-L2 / 胞内段含 ITIM 与 ITSM，招募 SHP-1/SHP-2 磷酸酶终止 TCR 与 CD28 信号
> - **[[Fas]]**（CD95）与 **[[FasL]]**：活化淋巴细胞表达 / 胞内段含死亡结构域（DD） / 结合后招募 FADD 激活 Caspase-8，介导外周活化诱导细胞死亡（AICD）
> - **[[Bim]]**：线粒体凋亡通路 BH3-only 促凋亡蛋白 / 受缺乏生存因子或持续自身抗原刺激激活 / 拮抗 Bcl-2/Bcl-xL 引发细胞色素 c 释放与 Caspase-9 级联凋亡
> - **[[白细胞介素-10|IL-10]]** 与 **[[转化生长因子-β|TGF-β]]**：Treg 及多种调节细胞分泌 / 分别结合 IL-10R 与 TGF-$\beta$R / 抑制巨噬细胞与 DC 的 MHC-II/B7 表达、阻断效应 T 细胞增殖并诱导 pTreg 分化
> - **[[FcγRIIB]]**（CD32B）：B 细胞表面抑制性 Fc 受体 / 结合 IgG 免疫复合物 / 胞内段含 ITIM，招募 SHIP 磷酸酶负调控 BCR 信号并维持外周 B 细胞耐受
> - **[[主要组织相容性复合体|MHC]]**（人类 **[[HLA]]**）：APC 与体细胞表达 / 呈递自身肽或微生物肽 / 自身免疫病最强的遗传易感位点（如 HLA-B27、DR3/DR4）

## 1. 核心机制与过程拆解

### 1.1 免疫耐受的基本概念与总览
⭐ 免疫耐受并非被动的“免疫忽视”，而是淋巴细胞在特定发育阶段或微环境下接触**耐受原（Tolerogen）**后主动启动的基因程序。同一抗原在缺乏固有免疫炎症信号（无共刺激分子 B7 与炎症因子）时作为耐受原，而在伴随佐剂或病原体感染（PAMPs/DAMPs 激活 APC）时则作为**免疫原（Immunogen）**。

耐受建立在两个解剖层次：
1. **中枢耐受（Central Tolerance）**：发生于中枢免疫器官（胸腺与骨髓），针对未成熟淋巴细胞。高亲和力识别自身抗原的克隆被清除（阴性选择）、改变受体特异性（B 细胞受体编辑）或转化为调节细胞（tTreg）。
2. **外周耐受（Peripheral Tolerance）**：发生于外周淋巴组织与实质器官，负责捕获逃逸中枢耐受的成熟自身反应性淋巴细胞，依赖==克隆无能（Anergy）、Treg 主动抑制（Suppression）与克隆清除（Deletion/Apoptosis）==三大支柱。

![[Abbas11e_Fig_15.1.png|600]]
> **🖼️ Fig. 15.1 看图要点**：按“左（中枢免疫器官）→ 右（外周组织）”顺序阅读；注意中枢耐受对 T 细胞多出一条独特的“向 Treg 分化”出口，而 B 细胞则拥有 T 细胞不具备的“受体编辑”自救通路。

---

### 1.2 T 淋巴细胞的中枢耐受与外周耐受

#### 1.2.1 T 细胞中枢耐受：阴性选择与 tTreg 生成
未成熟双阳性（DP）及单阳性胸腺细胞在皮髓质交界处及髓质接受阴性选择。⭐ 核心分子难题在于：胸腺如何展示胰腺（胰岛素）、甲状腺、视网膜等外周器官特有的蛋白？
- **AIRE 与 Fezf2 驱动的异位表达**：胸腺髓质上皮细胞（mTECs）表达转录调节蛋白 **[[自身免疫调节因子|AIRE]]**（以及独立的转录因子 **Fezf2**），招募染色质修饰复合物解除外周基因沉默，使 mTECs 异位表达数千种==组织限制性抗原（Tissue-Restricted Antigens, TRAs）==。此外，胸腺内的迁移性树突状细胞（DCs）可摄取 mTECs 凋亡碎片进行交叉呈递，扩大自身抗原展示谱。
- **亲和力阈值决定命运**：
  - **高亲和力识别自身肽-MHC**：触发 **[[Bim]]** 依赖的线粒体凋亡通路，完成**阴性选择（克隆清除）**。
  - **中等偏高亲和力（介于阳性选择与凋亡阈值之间）**：部分 CD4+ 胸腺细胞保留存活并上调 **[[FOXP3]]** 与 CD25，分化为==胸腺源性调节性 T 细胞（tTreg）==，成为外周免疫稳态的主力哨兵。

![[Abbas11e_Fig_15.3.png|600]]
> **🖼️ Fig. 15.3 看图要点**：重点关注 mTEC 细胞核内 AIRE 激活外周组织特异基因的机制，以及两条呈递路径——mTEC 直接呈递与胸腺 DC 摄取后间接呈递——共同清除高亲和力自身反应性 T 细胞。

#### 1.2.2 T 细胞外周耐受三大支柱
逃逸胸腺筛选的成熟自身反应性 T 细胞在外周面临三重精准制动：

1. **克隆无能（Anergy）与共抑制受体（Coinhibitory Receptors）**：
   - **缺乏共刺激信号（Signal 2 缺失）**：静息组织中的 APC 呈递自身抗原时不表达 B7-1/B7-2。T 细胞仅接受 Signal 1（TCR 结合），导致钙离子-NFAT 信号单独激活（缺乏 AP-1/NF-$\kappa$B 协同），转而诱导泛素连接酶（**Cbl-b**、Itch、GRAIL）降解近端 TCR 信号分子，使细胞进入长期功能失活状态。
   - **[[CTLA-4]] 抑制机制**（⭐ 核心高频）：
     - *结构-功能*：胞外免疫球蛋白样结构域与 CD28 同源，但对 B7-1/B7-2 的亲和力高出 10–100 倍；胞内段缺乏经典 ITIM，但可招募磷酸酶并介导细胞内吞。
     - *双重效应*：① 竞争性阻断 CD28-B7 共刺激；② 通过==转胞吞（Transendocytosis）==直接将 APC 膜上的 B7 分子“撕扯”并内化降解，从源头瘫痪 APC 激活邻近初始 T 细胞的能力。CTLA-4 主要作用于**次级淋巴器官的 T 细胞启动阶段**。
   - **[[PD-1]] 抑制机制**：
     - *结构-功能*：胞外区结合广泛表达于外周实质细胞、肿瘤细胞及 APC 表面的 **PD-L1** 与 **PD-L2**；胞内段含 **ITIM**（免疫受体酪氨酸抑制基序）与 **ITSM**（免疫受体酪氨酸转换基序），配体结合后磷酸化并招募酪氨酸磷酸酶 **SHP-1/SHP-2**，直接去磷酸化 CD28 与 TCR-CD3$\zeta$ 下游激酶，终止效应 T 细胞活化与细胞因子分泌。PD-1 主要作用于**外周非淋巴组织中的效应阶段**。

2. **[[调节性T细胞|Treg]] 主动免疫抑制**：
   - **来源与维持**：包括胸腺生成的 **tTreg** 及外周在无炎症微环境 + **[[转化生长因子-β|TGF-β]]** + 视黄酸（肠道）诱导下由初始 CD4+ T 细胞分化而来的 **pTreg**。Treg 自身不产生 IL-2，但高表达高亲和力三聚体 IL-2R（含 $\alpha$ 链 CD25），==绝对依赖外源性 IL-2（经 STAT5 通路）维持存活与 FOXP3 表达==。
   - **四大抑制机制**：
     1. 高表达 **CTLA-4** 结合并转胞吞 APC 表面 B7，降低 APC 激活效能；
     2. 高表达 **CD25** 像“海绵”一样竞争性消耗微环境中的 **IL-2**，饿死邻近效应 T 细胞；
     3. 分泌抑制性细胞因子 **[[白细胞介素-10|IL-10]]**（下调巨噬细胞/DC 的 MHC-II、B7 与 IL-12）和 **TGF-$\beta$**（抑制 T 细胞增殖并诱导更多 pTreg）；
     4. 表面外核苷酸酶 **CD39/CD73** 将促炎 ATP 水解为抑制性腺苷（Adenosine），作用于效应 T 细胞 A2A 受体。

3. **克隆清除（Deletion / 凋亡）**：
   - **线粒体（内源性）通路**：持续接触自身抗原且缺乏共刺激/存活因子（IL-2/IL-7）时，T 细胞内抗凋亡蛋白 Bcl-2/Bcl-xL 下调，BH3-only 蛋白 **[[Bim]]** 激活 Bax/Bak 穿孔线粒体外膜，释放细胞色素 c 激活 Caspase-9。
   - **死亡受体（外源性）通路（AICD）**：高浓度、反复抗原刺激促使活化 T 细胞共表达 **[[Fas]]**（CD95）与 **[[FasL]]**，同型/旁分泌结合后经 FADD 招募并激活 Caspase-8，触发程序性死亡。

```mermaid
graph TD
    A["自身反应性 T 细胞识别自身抗原"] --> B{"所处发育阶段与解剖部位"}
    B -->|"胸腺（未成熟期）"| C["mTEC 经 AIRE/Fezf2 表达 TRA 或胸腺 DC 交叉呈递"]
    C -->|"高亲和力结合"| D["Bim 介导凋亡（阴性选择/清除）"]
    C -->|"中等偏高亲和力（CD4+）"| E["上调 FOXP3/CD25 → 分化为 tTreg"]
    B -->|"外周（成熟期）"| F{"微环境共刺激与调控信号"}
    F -->|"缺乏 B7 或接合 CTLA-4/PD-1"| G["Cbl-b 泛素化 / SHP-2 去磷酸化 → 克隆无能 (Anergy)"]
    F -->|"遇 Treg 局部管控"| H["CTLA-4 剥夺 B7 + 消耗 IL-2 + IL-10/TGF-β → 主动抑制"]
    F -->|"持续无共刺激或反复强刺激"| I["Bim 线粒体通路 / Fas-FasL 外源通路 → 克隆清除 (Apoptosis)"]
```

![[Abbas11e_Fig_15.8.png|600]]
> **🖼️ Fig. 15.8 看图要点**：聚焦图中三条并行的 Treg 抑制输出箭头——作用于 APC 的 CTLA-4 阻断 B7 与 IL-10/TGF-$\beta$ 下调活化、以及直接作用于效应 T 细胞的 IL-2 竞争性消耗与细胞因子抑制。

---

### 1.3 B 淋巴细胞的中枢耐受与外周耐受
B 细胞耐受对于阻断高亲和力自身抗体（尤其是抗多糖、脂质、核酸等 T 细胞非依赖性自身抗原）至关重要：

1. **骨髓中枢耐受**：
   - **受体编辑（Receptor Editing）**（⭐ B 细胞特有首要机制）：未成熟 IgM+ B 细胞若以高亲和力结合骨髓基质细胞上的多价自身抗原，会重新激活 **RAG1/RAG2** 重排酶，启动新的轻链基因（优先另一条 $\kappa$ 链，继而 $\lambda$ 链）重排，替换掉原有自身反应性轻链，从而改变 BCR 特异性并挽救细胞。
   - **阴性选择（克隆清除）**：若受体编辑失败，高亲和力自身反应性未成熟 B 细胞发生凋亡。
   - **无能（Anergy）**：若以低亲和力结合可溶性自身抗原，B 细胞下调表面 IgM 表达（保留 IgD），降低 BCR 信号传导灵敏度，带着失能表型迁出骨髓。
2. **外周 B 细胞耐受**：
   - **无能与滤泡排斥（Follicular Exclusion）**：外周识别可溶性自身抗原但缺乏辅助性 T 细胞（CD40L/IL-4）帮助的 B 细胞无法表达高水平趋化因子受体 CXCR5，被排斥在淋巴滤泡之外，因无法竞争到滤泡内有限的存活因子 **BAFF**（BLyS）而迅速凋亡。
   - **抑制性受体负调控**：**[[FcγRIIB]]**（CD32B）在结合 IgG 免疫复合物并与 BCR 交联时，经 ITIM 招募 **SHIP** 磷酸酶水解 $\text{PIP}_3$，终止 B 细胞活化；**CD22**（Siglec-2）识别宿主细胞表面唾液酸修饰并经 ITIM 招募 SHP-1，设定 B 细胞激活的高阈值。
   - **生发中心（GC）二次耐受**：体细胞高频突变（SHM）可能偶然产生新的自身反应性 BCR；此类 B 细胞因缺乏相应自身反应性 Tfh 细胞提供 CD40L 存活信号，且易受 Fas-FasL 清除，通常在生发中心内凋亡。

---

### 1.4 自身免疫病的发病机制：遗传与环境的双重打击
⭐ 自身免疫病（Autoimmunity）的本质是==自身耐受失效==，遵循“**多基因遗传易感性 + 环境触发因素 → 自身反应性淋巴细胞激活与持续组织损伤**”的双重打击模型。

1. **遗传易感因素**：
   - **[[主要组织相容性复合体|MHC]]（[[HLA]]）等位基因**（最强关联）：同卵双生子共病率显著高于异卵双生子，但仍远低于 100%（证明环境不可或缺）。特定 HLA 分子的肽结合槽结构决定了其呈递特定自身肽段或改变胸腺阴性选择效率的能力（例如强直性脊柱炎与 **HLA-B27** 相对危险度达 90–100；1 型糖尿病与 **HLA-DR3/DR4** 杂合强相关；类风湿关节炎与 **HLA-DR4** 共享表位相关；相反，HLA-DQB1\*06:02 对 1 型糖尿病具有保护作用）。
   - **非 MHC 易感基因**：
     - **PTPN22**（编码淋巴细胞酪氨酸磷酸酶 LYP，R620W 多态性与 RA、T1D、SLE 广泛相关）；
     - **NOD2**（胞内细菌肽聚糖感受器，突变致克罗恩病）；
     - **IL-23R** 与 **IL-2R$\alpha$（CD25）**（调控 Th17 与 Treg 平衡）；
     - **CTLA-4** 多态性及早期经典补体成分 **C1q、C2、C4** 缺陷（导致凋亡核碎片与免疫复合物清除障碍，极易引发 SLE）。
   - **单基因自身免疫综合征**（揭示核心耐受通路的“自然实验”）：如 *AIRE* 突变（APS-1）、*FOXP3* 突变（IPEX）、*FAS/FASL* 突变（ALPS）、*CTLA4* 单倍体不足。

2. **环境与非遗传触发因素**：
   - **感染与固有免疫激活（旁观者激活 Bystander Activation）**：病原体 PAMPs 激活组织内静息 APC，促其高表达 B7-1/B7-2 与炎症因子，使原本处于无能或忽视状态的自身反应性 T 细胞获得 Signal 2 而被打破耐受。
   - **分子模拟（Molecular Mimicry）**：微生物抗原与宿主自身蛋白存在交叉反应表位（如 A 组溶血性链球菌 M 蛋白与心肌肌球蛋白致风湿热；EB 病毒 EBNA1 与星形胶质细胞 GlialCAM 致多发性硬化）。
   - **解剖屏障破坏与隐蔽抗原释放**：外伤或感染破坏免疫豁免屏障（眼晶状体、睾丸、中枢神经系统），释放从未参与中枢耐受的自身抗原（如交感性眼炎）。
   - **蛋白翻译后修饰（PTM）与表位扩展（Epitope Spreading）**：吸烟等炎症环境诱发肺部蛋白瓜氨酸化（Citrullination），产生新表位打破耐受（RA 抗 CCP 抗体）；初始针对单一自身抗原的攻击造成组织坏死后，释放更多原本隐蔽的自身抗原，引发针对多种自身抗原的级联放大（表位扩展），这是自身免疫病迁延慢性化的核心原因。
   - **肠道菌群失调与性激素**：肠道共生菌（如分节丝状菌 SFB 促 Th17，梭菌属促 Treg）调控全身免疫平衡；多数自身免疫病（如 SLE、RA、桥本甲状腺炎）呈显著女性高发，与雌激素促 B 细胞存活及 X 染色体失活逃逸（如 *TLR7* 双等位基因过表达）密切相关。

![[Abbas11e_Fig_15.12.png|600]]
> **🖼️ Fig. 15.12 看图要点**：对比左侧“感染激发 APC 表达 B7 导致自身反应性 T 细胞旁观者激活”与右侧“微生物肽段结构酷似自身肽段引发分子模拟”，理清感染触发自身免疫的两条经典路径。

![[Custom_Ch15_Tolerance_Checkpoints_Autoimmunity.png|700]]
> **🖼️ 拓展机制全景图看图要点**：从上至下串联中枢耐受检查点（AIRE 阴性选择、B 细胞受体编辑）、外周三重闸门（Anergy、Treg、Fas/Bim 凋亡）与下游自身免疫破防因素（HLA + 感染/修饰/表位扩展），形成完整知识闭环。

## 2. 核心概念与亚群对比

### 2.1 T 细胞与 B 细胞中枢及外周耐受机制对比
| 比较维度 | T 淋巴细胞耐受 | B 淋巴细胞耐受 |
| :--- | :--- | :--- |
| **中枢耐受场所** | 胸腺（皮髓质交界与髓质） | 骨髓 |
| **中枢耐受核心机制** | **阴性选择（Bim 凋亡）**、**tTreg 分化（FOXP3+）** | **受体编辑（RAG 重启轻链重排，首选）**、阴性选择（凋亡）、低亲和力无能 |
| **关键自身抗原展示** | mTEC 经 **AIRE / Fezf2** 异位表达 TRA + 胸腺 DC 交叉呈递 | 骨髓内可溶性与膜结合型自身抗原直接交联未成熟 BCR |
| **外周无能机制** | 缺乏 B7 共刺激（Cbl-b 介导）+ **CTLA-4 / PD-1** 抑制信号 | 缺乏 T 细胞辅助 → **滤泡排斥** → 无法竞争 **BAFF** 存活信号 |
| **外周主动抑制/负调控** | **Treg**（CTLA-4 剥夺 B7、消耗 IL-2、分泌 IL-10/TGF-$\beta$） | **Fc$\gamma$RIIB**（ITIM/SHIP）、**CD22**（ITIM/SHP-1）抑制 BCR 信号 |
| **外周克隆清除** | **Bim**（线粒体通路）与 **Fas/FasL**（AICD 死亡受体通路） | 滤泡外缺 BAFF 凋亡、生发中心缺乏 Tfh 辅助凋亡 |

### 2.2 经典单基因自身免疫综合征对比（Abbas 重点）
| 疾病名称 | 致病突变基因 | 受损耐受检查点 | 典型临床表型 |
| :--- | :--- | :--- | :--- |
| **APS-1 / APECED**（1 型自身免疫性多内分泌腺病综合征） | *AIRE*（常染色体隐性） | 胸腺 mTEC 异位表达 TRA 失败 → **中枢 T 细胞阴性选择障碍** | 甲状旁腺功能减退、肾上腺皮质功能减退（Addison 病）、慢性皮肤黏膜念珠菌病（伴抗 IL-17/IL-22 自身抗体） |
| **IPEX 综合征** | *FOXP3*（X 连锁隐性） | **Treg 发育与功能完全缺失** → 外周主动抑制崩溃 | 免疫失调、多内分泌腺病（新生儿 1 型糖尿病）、顽固性肠病、重度湿疹 |
| **ALPS**（自身免疫性淋巴增生综合征） | *FAS*（多见）、*FASL*、*CASP10* | **外周 Fas 介导的 AICD 障碍** → 自身反应性淋巴细胞清除失败 | 淋巴结肿大、脾大、血中双阴性 T 细胞（CD4-CD8-TCR$\alpha\beta$+）显著升高、自身免疫性血细胞减少 |
| **CTLA-4 单倍体不足** | *CTLA4*（常染色体显性，单倍体不足） | 共抑制受体缺失与 **Treg 转胞吞 B7 功能下降** | 广泛自身免疫性肠病、肺部淋巴细胞浸润、自身免疫性血细胞减少、反复感染 |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **临床关联 1：免疫检查点阻断剂（ICB）诱发的免疫相关不良事件（irAEs）**：抗 CTLA-4（Ipilimumab）和抗 PD-1/PD-L1 单抗虽通过解除 T 细胞制动强效抗肿瘤，但也同步打破了对正常组织的外周耐受，引发结肠炎、甲状腺炎、垂体炎、心肌炎等自身免疫样毒性；且抗 CTLA-4 的 irAEs 通常比抗 PD-1 更广谱且更严重，恰印证了 CTLA-4 处于淋巴结启动上游、PD-1 处于外周效应下游的生理分工。
> - **临床关联 2：低剂量 IL-2 与 CTLA-4-Ig 疗法**：因为 Treg 组成性高表达高亲和力 IL-2R$\alpha\beta\gamma$，临床尝试使用**超低剂量 IL-2** 选择性扩增 Treg 而不激活效应 T 细胞，用于治疗 SLE 与移植物抗宿主病；**Abatacept（CTLA-4-Ig）** 则模拟 CTLA-4 高亲和力结合 B7，广泛用于类风湿关节炎。
> - **经典实验：Billingham、Brent 与 Medawar 新生期耐受实验（1953）**：将 A 品系小鼠细胞经静脉注射入新生 B 品系小鼠体内，待 B 小鼠成年后再移植 A 品系皮肤，移植物竟长期存活而不被排斥（但仍排斥无关 C 品系皮肤）。这首次证明==免疫耐受是后天习得且具有抗原特异性的==，而非单纯由遗传预先写死。
> - **经典实验：Sakaguchi 发现 CD4+CD25+ Treg（1995）**：去除正常小鼠外周 CD4+CD25+ 细胞后过继转输给裸鼠，受体迅速发生多器官自身免疫病；回输 CD4+CD25+ 细胞则完全预防发病，奠定了现代调节性 T 细胞领域基石。

> [!warning] ⚠️ 易错点、例外与边界条件
> - **易错点 1：中枢耐受并非绝对完美**：健康人外周血中始终存在少量低亲和力自身反应性 T/B 细胞（可通过体外刺激检出），它们平时被外周耐受机制牢牢锁死；因此**检出自身反应性淋巴细胞 ≠ 患自身免疫病**。
> - **易错点 2：IL-2 基因敲除小鼠并非免疫缺陷，而是致命性自身免疫！**：直觉上 IL-2 是 T 细胞生长因子，敲除后应导致免疫低下；但 Abbas 反复强调，*Il2* 或 *Il2ra*（CD25）缺陷小鼠死于严重淋巴增生与多器官自身免疫病，因为==IL-2 在体内的不可替代功能是维持 Treg 存活与功能==，而效应 T 细胞增殖可由其他细胞因子代偿。
> - **易错点 3：CTLA-4 与 PD-1 的作用阶段与机制差异**：CTLA-4 无经典 ITIM，核心是竞争与转胞吞 B7，主导**次级淋巴器官启动期**；PD-1 含 ITIM/ITSM 招募 SHP-1/2，主导**外周非淋巴组织效应期**。
> - **边界条件：口服用抗原（Oral Tolerance）**：经消化道摄入的蛋白质抗原优先在肠系膜淋巴结 CD103+ DC、视黄酸与 TGF-$\beta$ 作用下诱导 **pTreg** 与全身耐受，这是机体耐受海量食物蛋白与共生菌的生理基础。

---
**🔗 关联概念索引**：[[自身免疫调节因子|AIRE]] · [[调节性T细胞|Treg]] · [[FOXP3]] · [[CTLA-4]] · [[PD-1]] · [[Fas]] · [[Bim]] · [[FcγRIIB]] · [[主要组织相容性复合体|MHC]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
