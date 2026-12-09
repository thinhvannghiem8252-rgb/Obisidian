---
book: Cellular and Molecular Immunology
edition: 11
chapter: 7
title_en: "Immune Receptors and Signal Transduction"
title_zh: 免疫受体与信号转导
status: 待核对
source_pdf_pages: "168-204"
chapter_pdf_pages: 37
tags:
  - 免疫学
  - Abbas11
---

# 07 Immune Receptors and Signal Transduction · 免疫受体与信号转导

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/06 Antigen Presentation to T Lymphocytes and the Role of Major Histocompatibility Complex Molecules|上一章]] · [[02_章节笔记/08 Lymphocyte Development and Antigen Receptor Gene Rearrangement|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/07 Immune Receptors and Signal Transduction.pdf|打开本章PDF]]
- 原始 PDF 第 168–204 页；拆分后共 37 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- Overview of Signal Transduction（原PDF第169页；本章PDF第2页）
  - Modular Signaling Proteins and Adaptors（原PDF第171页；本章PDF第4页）
  - Phase Separation of Signaling Proteins（原PDF第173页；本章PDF第6页）
- The Immune Receptor Family（原PDF第173页；本章PDF第6页）
  - General Features of Antigen Receptor Signaling（原PDF第173页；本章PDF第6页）
- The T-Cell Receptor Complex and T-Cell Signaling（原PDF第175页；本章PDF第8页）
  - The T-Cell Receptor for Antigen（原PDF第175页；本章PDF第8页）
  - The Role of the CD4 and CD8 Coreceptors in T-Cell Activation（原PDF第177页；本章PDF第10页）
  - Activation of Tyrosine Kinases and a Lipid Kinase During T-Cell Activation（原PDF第179页；本章PDF第12页）
  - Recruitment and Modification of Adaptor Proteins（原PDF第181页；本章PDF第14页）
  - Formation of the Immune Synapse（原PDF第181页；本章PDF第14页）
  - Mitogen-Activated Protein Kinase Signaling Pathways in T Lymphocytes（原PDF第183页；本章PDF第16页）
  - Calcium- and Protein Kinase C-Mediated Signaling Pathways in T Lymphocytes（原PDF第184页；本章PDF第17页）
  - Activation of Transcription Factors That Regulate T-Cell Gene Expression（原PDF第186页；本章PDF第19页）
  - Modulation of T-Cell Signaling by Protein Tyrosine Phosphatases（原PDF第187页；本章PDF第20页）
  - Costimulatory Receptor Signaling in T Cells（原PDF第188页；本章PDF第21页）
    - The CD28 Family of Costimulatory Receptors（原PDF第188页；本章PDF第21页）
    - The CD2/Signaling Lymphocytic Activation Molecule Family of Costimulatory Receptors（原PDF第188页；本章PDF第21页）
- The B-Lymphocyte Antigen Receptor Complex（原PDF第188页；本章PDF第21页）
  - Structure of the B-Cell Receptor for Antigen（原PDF第188页；本章PDF第21页）
  - Signal Initiation by the B-Cell Receptor（原PDF第189页；本章PDF第22页）
  - Role of the CR2/CD21 Complement Receptor as a Coreceptor for B Cells（原PDF第189页；本章PDF第22页）
  - Signaling Pathways Downstream of the B-Cell Receptor（原PDF第191页；本章PDF第24页）
- The Attenuation of Immune Receptor Signaling（原PDF第192页；本章PDF第25页）
  - Inhibitory Receptors of Natural Killer Cells, B Cells, and T Cells（原PDF第192页；本章PDF第25页）
  - Ubiquitin-Dependent Degradation of Signaling Proteins（原PDF第193页；本章PDF第26页）
- Cytokine Receptors and Signaling（原PDF第193页；本章PDF第26页）
  - Families of Cytokines and Cytokine Receptors（原PDF第193页；本章PDF第26页）
    - Type I Cytokines and Receptors (Hematopoietin Receptor Family)（原PDF第193页；本章PDF第26页）
    - Type II Cytokine Receptors (Interferon Receptor Family)（原PDF第194页；本章PDF第27页）
    - TNF and TNF Receptor Families（原PDF第194页；本章PDF第27页）
    - Interleukin-1 Family（原PDF第196页；本章PDF第29页）
    - Interleukin-17 Family（原PDF第196页；本章PDF第29页）
  - Signaling by Janus Kinases and Signal Transducers and Activators of Transcription（原PDF第197页；本章PDF第30页）
  - Pathways of NF-κB Activation（原PDF第198页；本章PDF第31页）
    - Transforming Growth Factor–β Signaling（原PDF第200页；本章PDF第33页）
    - APOPTOSIS IN THE IMMUNE SYSTEM（原PDF第201页；本章PDF第34页）
  - Pathways of Apoptosis（原PDF第201页；本章PDF第34页）
    - Apoptosis in Lymphocyte Development and Function（原PDF第202页；本章PDF第35页）
- Summary（原PDF第203页；本章PDF第36页）
- Selected Readings（原PDF第204页；本章PDF第37页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 适应性免疫应答的启动高度依赖抗原受体（[[T细胞受体|TCR]] 与 [[B细胞受体|BCR]]）将细胞外的抗原结合事件转化为胞质磷酸化级联与核内基因转录重编程。这两类受体自身胞质尾极短且无酶活性，必须借助相关信号链的 **[[免疫受体酪氨酸活化基序|ITAM]]** 招募 Src 家族与 Syk/[[ZAP70]] 酪氨酸激酶，并在细胞膜上通过**液-液相分离（Phase separation）**组装适配器蛋白信号体（LAT/SLP-76 或 BLNK），继而同步激活 **RAS-MAPK（AP-1）、PLC$\gamma$-Ca$^{2+}$/钙调神经磷酸酶（[[NFAT]]）、PKC/CBM（[[NF-κB通路|NF-κB]]）与 PI3K-AKT** 四大核心通路。与此同时，含 **[[ITIM]]/ITSM** 的抑制性受体（如 PD-1、CD22、Fc$\gamma$RIIB）与 E3 泛素连接酶（CBL-b）构成精密负反馈，而细胞因子受体（[[JAK-STAT通路|JAK-STAT]]、TNF-TRAF、TGF-$\beta$-SMAD）与凋亡通路则共同主宰免疫细胞的分化、增殖与命运抉择。

> [!info] 🧬 关键分子与细胞速查
> - **[[T细胞受体|TCR]] 复合体**：$\alpha\beta$ 识别异二聚体 + CD3$\gamma\varepsilon$、CD3$\delta\varepsilon$（各含 1 个 ITAM） + $\zeta\zeta$ 同二聚体（各含 3 个 ITAM，共 **10 个 ITAM**） / 识别 pMHC / 启动 T 细胞胞内信号
> - **[[B细胞受体|BCR]] 复合体**：膜型 Ig + Ig$\alpha$（CD79a）/Ig$\beta$（CD79b）异二聚体（各含 1 个 ITAM，共 **2 个 ITAM**） / 识别天然抗原 / 启动 B 细胞胞内信号
> - **[[LCK]] 与 [[ZAP70]]**：T 细胞 Src 家族激酶（结合于 CD4/CD8 胞质尾）与 Syk 家族激酶（含串联双 SH2 结构域） / LCK 磷酸化 ITAM 后招募并激活 ZAP70 / 启动 LAT/SLP-76 信号体组装
> - **[[LYN]]、[[SYK]] 与 [[BTK]]**：B 细胞 Src 家族激酶、Syk 激酶与 Tec 家族激酶（含 PH 结构域结合 PIP$_3$） / 介导 BCR 信号与 PLC$\gamma$2 活化 / ==BTK 突变致 X-连锁无丙种球蛋白血症（XLA）==
> - **[[CR2]]（CD21）/CD19/CD81**：B 细胞辅助受体复合体 / CR2 结合包被在抗原上的补体片段 **C3d** / 将 B 细胞对抗原的敏感度提高 **1000–10000 倍**
> - **[[NFAT]]、[[NF-κB通路|NF-κB]] 与 AP-1**：抗原受体下游三大核心转录因子 / 分别由 Ca$^{2+}$-Calcineurin、PKC$\theta$/$\beta$-CBM-IKK 及 RAS-ERK/JNK 激活 / 协同结合 IL-2 等增殖活化基因启动子
> - **[[JAK-STAT通路|JAK-STAT]]**：I 型与 II 型细胞因子受体偶联的酪氨酸激酶与转录因子家族 / 受体二聚化激活 JAK 磷酸化 STAT 形成二聚体入核 / 介导绝大多数白细胞介素与干扰素信号

## 1. 核心机制与过程拆解

### 1.1 免疫信号转导的模块化原则与液-液相分离

- **模块化结构域（Modular Domains）**：胞内信号蛋白通过特定保守结构域实现精准对接：
  - **SH2 结构域**：识别**磷酸化酪氨酸（pTyr）**及其邻近序列（如 ZAP70、SYK、PLC$\gamma$、GRB2、STAT）。
  - **SH3 结构域**：识别富含**脯氨酸（Proline-rich）**的基序（如 GRB2、LCK）。
  - **PH 结构域（Pleckstrin Homology）**：识别质膜内侧脂质第二信使 **PIP$_3$**（如 AKT、PDK1、ITK、BTK、PLC$\gamma$）。
- **液-液相分离（Liquid-Liquid Phase Separation, LLPS）**：Abbas 11e 新增前沿概念——活化后的适配器蛋白（如多磷酸化位点的 **LAT** 与 GRB2、SOS1）通过多价弱相互作用在质膜内侧凝聚形成无膜微液滴（Signalosome condensates），==浓缩激酶与底物、排斥抑制性磷酸酶（如 CD45）==，极大提高信号放大效率与开关式阈值响应。
- **三大酪氨酸调控基序**：
  - **ITAM**（`YxxL/I-x6-8-YxxL/I`）：活化基序，双酪氨酸磷酸化后招募含串联 SH2 的 **ZAP70**（T 细胞）或 **SYK**（B 细胞）。
  - **ITIM**（`I/V/LxYxxL/V`）：抑制基序，磷酸化后招募蛋白酪氨酸磷酸酶 **SHP-1/SHP-2** 或肌醇磷酸酶 **SHIP**（如 CD22、Fc$\gamma$RIIB、KIR）。
  - **ITSM**（`TxYxxV/I`）：免疫受体酪氨酸转换基序（如 **PD-1**、SLAM 家族），在缺乏适配蛋白 **SAP** 时招募抑制性磷酸酶 **SHP-2**，存在 SAP 时可切换招募激酶 FYN。

### 1.2 TCR 复合体结构与近端信号启动

- **TCR-CD3-$\zeta$ 复合体**：$\alpha\beta$ 链通过跨膜区带**正电荷**的氨基酸残基，与带**负电荷**的 **CD3$\gamma\varepsilon$、CD3$\delta\varepsilon$ 及 $\zeta\zeta$** 链非共价组装（整个复合体共含 **10 个 ITAM**）。
- **CD4/CD8 辅助受体与动态排除模型（Kinetic Segregation）**：
  1. CD4（单链，4 个 Ig 域，结合 MHC-II $\beta_2$）与 CD8（$\alpha\beta$ 异二聚体，结合 MHC-I $\alpha_3$）的胞质尾均结合 Src 家族激酶 **LCK**。
  2. 静息状态下，LCK 的 C 端抑制性酪氨酸（Y505）被 **CSK** 磷酸化而处于闭合失活态；跨膜酪氨酸磷酸酶 **CD45** 切除 Y505 磷酸基团使 LCK 处于“预备态”。
  3. ⭐ **TCR 识别 pMHC 后**：T 细胞与 APC 形成紧密接触的**免疫突触（Immunological Synapse / SMAC）**——中心区 **cSMAC** 富集 TCR-pMHC、CD28-B7 与 PKC-$\theta$，外周环 **pSMAC** 富集整合素 **LFA-1:ICAM-1**，而胞外段极其庞大的磷酸酶 **CD45** 被物理排挤至最外圈 **dSMAC**，解除对 pTyr 的去磷酸化，使 LCK 迅速磷酸化 CD3/$\zeta$ 链的 ITAM。
  4. **ZAP70 招募与信号体组装**：串联双 SH2 域的 **ZAP70** 结合至双磷酸化的 ITAM 并被 LCK 磷酸化激活，继而磷酸化跨膜适配器 **LAT** 与胞质适配器 **SLP-76**，招募 **PLC$\gamma$1、GRB2-SOS、GADS、VAV、ITK** 组装成功能信号体。

![[Abbas11e_Fig_7.11.png|600]]
> **🖼️ Fig. 7.11 看图要点**：牢记近端信号级联的严格先后顺序：pMHC 结合 + CD4/CD8 递送 LCK → CD3/$\zeta$ ITAM 磷酸化 → ZAP70 串联 SH2 结合并活化 → 磷酸化 LAT 与 SLP-76 搭建平台。

### 1.3 TCR 下游四大信号分支与核内转录因子协同

1. ⭐ **钙离子-钙调神经磷酸酶-NFAT 通路**：活化的 **PLC$\gamma$1**（需 Tec 激酶 **ITK** 辅助磷酸化）将膜脂 **PIP$_2$** 裂解为 **IP$_3$** 与 **DAG**。IP$_3$ 结合内质网 IP$_3$R 释放 ER 钙库；ER 钙耗竭被钙感受器 **STIM1** 感知，继而激活质膜钙池操纵通道 **CRAC（由 ORAI1 构成）**引发持久的胞外 Ca$^{2+}$ 内流。Ca$^{2+}$ 结合钙调蛋白（Calmodulin）激活丝/苏氨酸磷酸酶**钙调神经磷酸酶（Calcineurin）**，使胞质中磷酸化的 **NFAT** 去磷酸化暴露核定位信号而入核。
2. ⭐ **DAG-PKC$\theta$-CBM-NF-$\kappa$B 通路**：膜结合的 **DAG** 激活 **PKC-$\theta$**，促使其磷酸化 **CARMA1（CARD11）**并组装 **CBM 复合体（CARMA1-BCL10-MALT1）**，激活 **IKK 复合体**，磷酸化并泛素化降解抑制蛋白 **I$\kappa$B**，释放经典 **NF-$\kappa$B（p50/p65）**入核。
3. **RAS/RAC-MAPK-AP-1 通路**：DAG 激活 **RasGRP**（同时 LAT 招募 GRB2-SOS），将小 G 蛋白 **RAS-GDP** 转为 **RAS-GTP**，经 **RAF→MEK→ERK** 级联诱导 **c-Fos** 表达；**VAV** 激活 **RAC** 经 **JNK** 磷酸化激活 **c-Jun**；c-Fos 与 c-Jun 组合成活性 **AP-1** 二聚体。
4. **PI3K-PIP$_3$-AKT 存活与代谢通路**：主要受协同刺激受体 **CD28**（胞质尾含 `YMNM` 基序）强力激活，PI3K 将 PIP$_2$ 转化为 **PIP$_3$**，招募 **PDK1** 与 **AKT**，促进抗凋亡蛋白（BCL-2/BCL-X$_L$）表达、激活 **mTOR** 驱动糖酵解代谢重编程，并抑制 E3 泛素连接酶 **CBL-b**。

![[Abbas11e_Fig_7.16.png|600]]
> **🖼️ Fig. 7.16 看图要点**：看清 PLC$\gamma$1 裂解 PIP$_2$ 后分道扬镳的“双信使”格局——水溶性 IP$_3$ 走 Ca$^{2+}$-Calcineurin-NFAT 线，脂溶性 DAG 同时驱动 RasGRP-ERK-AP1 与 PKC$\theta$-CBM-NF-$\kappa$B 两条线，最终三大转录因子在核内会师。

### 1.4 BCR 信号复合体与 CR2（CD21）辅助受体放大

- **BCR 信号架构（高度平行于 TCR）**：抗原交联膜型 Ig 后，Src 家族激酶 **LYN（或 FYN/BLK）**磷酸化 **Ig$\alpha$/Ig$\beta$** 的 ITAM → 招募并激活 **SYK**（对应 T 细胞的 ZAP70）→ 磷酸化胞质适配蛋白 **BLNK（SLP-65）**（对应 LAT/SLP-76）→ 经 **PI3K-PIP$_3$-BTK** 激活 **PLC$\gamma$2** → 同样开启 **Ca$^{2+}$-NFAT、PKC$\beta$-CBM-NF-$\kappa$B 与 RAS-MAPK-AP-1** 通路。
- ⭐ **CR2（CD21）/CD19/CD81 辅助受体复合体**：微生物激活补体后，表面共价沉积 **C3d** 片段。B 细胞同时用 BCR 结合抗原、用 **CR2（CD21）**结合 C3d 时，紧邻的 **CD19** 胞质尾被 LYN 迅速磷酸化，强力招募 **PI3K** 与 VAV，将 B 细胞活化所需抗原阈值降低 **1000–10000 倍**（固有免疫补体放大适应性体液免疫的经典范例）。

![[Abbas11e_Fig_7.18.png|600]]
> **🖼️ Fig. 7.18 看图要点**：将本图与 Fig. 7.11/7.16 对照记忆——TCR 与 BCR 几乎共享同一套“逻辑电路”，只是分子元件发生了同源替换（LCK→LYN、ZAP70→SYK、LAT/SLP76→BLNK、ITK→BTK、PLC$\gamma$1→PLC$\gamma$2、PKC$\theta$→PKC$\beta$）。

### 1.5 信号衰减、细胞因子受体与细胞凋亡通路

- **抑制性受体与泛素化终止**：
  - **ITIM/ITSM 抑制**：NK 细胞 **KIR**、B 细胞 **CD22**（识别自身唾液酸）和 **Fc$\gamma$RIIB**（识别 IgG 免疫复合物，招募 **SHIP** 水解 PIP$_3$）、T 细胞 **PD-1**（经 ITSM 招募 **SHP-2** 去磷酸化 CD28 与 TCR 信号元件）均可迅速熄灭活化信号。
  - **CBL-b 泛素化**：E3 泛素连接酶 **CBL-b** 催化 TCR 信号元件单泛素化并引导其内吞溶酶体降解；缺乏 CD28 协同刺激时，CBL-b 主导 T 细胞进入无能（Anergy）状态。
- **五大细胞因子受体家族与信号机制**：
  1. **I 型细胞因子受体（造血素家族，含保守 WSXWS 基序）**：共享信号链分为 **$\gamma_c$ 亚家族**（IL-2/4/7/9/15/21）、**gp130 亚家族**（IL-6/11/27）和 **$\beta_c$ 亚家族**（GM-CSF/IL-3/IL-5），均走 **JAK-STAT 通路**。
  2. **II 型细胞因子受体（干扰素家族）**：IFN-$\alpha/\beta$、IFN-$\gamma$、IL-10 等，无 WSXWS 基序，同样走 **JAK-STAT 通路**。
  3. **TNF 受体超家族**：三聚体受体，胞质区无激酶活性，分为两类——含 **TRAF 结合域**（如 CD40、BAFFR、LT$\beta$R、TNFR2）激活 **NF-$\kappa$B 与 MAPK**；含 **死亡结构域（DD）**（如 **FAS、TNFR1**）可招募 FADD/TRADD 触发凋亡或炎症。
  4. **IL-1R / TLR 家族**：含 **TIR 结构域**，经 MyD88-IRAK-TRAF6 激活经典 NF-$\kappa$B 与 AP-1。
  5. **趋化因子受体**：七次跨膜 **GPCR**，偶联 $G\alpha_i$ 激活细胞骨架重排与整合素高亲和力构象转变。
  6. **TGF-$\beta$ 受体**：丝/苏氨酸激酶受体，磷酸化 **SMAD2/3** 并与 **SMAD4** 结合入核，强力抑制淋巴细胞增殖并诱导 Treg/IgA 转换。
- ⭐ **经典 vs 非经典 NF-$\kappa$B 通路**：
  - **经典途径（Canonical）**：由 TCR/BCR、TLR、IL-1R、TNFR1 触发 → **IKK$\alpha/\beta/\gamma$（NEMO）**磷酸化 I$\kappa$B$\alpha$ 致其降解 → **p50/RelA（p65）**入核，介导快速炎症与活化基因表达。
  - **非经典途径（Noncanonical）**：由 **BAFFR、CD40、LT$\beta$R** 触发 → **NIK** 激活 **IKK$\alpha$ 同二聚体** → 加工 **p100** 切除 C 端生成 **p52/RelB** 入核，主导 B 细胞长期存活与次级淋巴器官发育。

![[Abbas11e_Fig_7.25.png|600]]
> **🖼️ Fig. 7.25 看图要点**：牢记经典 NF-$\kappa$B 途径的核心开关是 IKK 复合体对 I$\kappa$B$\alpha$ 的磷酸化与 K48 泛素化降解；对比记忆非经典途径依赖 NIK-IKK$\alpha$ 加工 p100→p52/RelB。

- **免疫细胞凋亡的两大通路（Apoptosis）**：
  - **线粒体（内源性）通路**：缺乏生长因子/细胞因子（如 IL-2/IL-7）或 DNA 损伤时，促凋亡 BH3-only 蛋白（**BIM、PUMA**）拮抗抗凋亡蛋白（**BCL-2、BCL-X$_L$**），使 **BAX/BAK** 在线粒体外膜打孔释放**细胞色素 c**，与 APAF-1 组装**凋亡小体（Apoptosome）**激活 **Caspase-9 → Caspase-3/7**。
  - **死亡受体（外源性）通路**：反复抗原刺激诱导 T 细胞表达 **FASL** 结合 **FAS（CD95）**，经死亡结构域招募 **FADD** 与 **Caspase-8** 形成 **DISC**，直接激活 **Caspase-3**（即激活诱导细胞死亡 AICD）。

![[Custom_Ch07_TCR_BCR_Cytokine_Apoptosis_Map.png|700]]
> **🖼️ 拓展机制图看图要点**：将 TCR、BCR、JAK-STAT、经典/非经典 NF-$\kappa$B 与内外源凋亡网络整合在一张全景地图中，尤其注意免疫抑制剂（CsA/Tacrolimus、Ibrutinib、JAK 抑制剂）的精准作用靶点。

```mermaid
graph LR
    A["TCR / BCR 结合抗原"] --> B["Src 激酶 (LCK / LYN)<br/>磷酸化 ITAM"]
    B --> C["ZAP70 / SYK 活化<br/>磷酸化 LAT-SLP76 / BLNK"]
    C --> D["PLCγ1 / PLCγ2 裂解 PIP2"]
    D --> E["IP3 -> ER 释钙 -> STIM1/ORAI1<br/>Calcineurin -> NFAT 入核"]
    D --> F["DAG -> PKCθ/β -> CBM<br/>IKK 降解 IκB -> NF-κB 入核"]
    D --> G["DAG/SOS -> RAS-ERK & RAC-JNK<br/>诱导 AP-1 入核"]
    A --> H["CD28 / CD19 -> PI3K -> PIP3<br/>激活 ITK/BTK 与 PDK1-AKT-mTOR"]
```

## 2. 核心概念与亚群对比

### 表 7.1：TCR 与 BCR 核心信号转导元件同源对照表
| 信号转导步骤 | T 细胞（TCR 通路） | B 细胞（BCR 通路） |
| :--- | :--- | :--- |
| **抗原识别链** | TCR $\alpha/\beta$（识别 pMHC） | 膜型 Ig（mIgM/mIgD，识别天然抗原） |
| **ITAM 信号链（ITAM 总数）** | CD3$\gamma\varepsilon$、CD3$\delta\varepsilon$、$\zeta\zeta$（**共 10 个**） | Ig$\alpha$（CD79a）/Ig$\beta$（CD79b）（**共 2 个**） |
| **辅助受体（Coreceptor）** | CD4（结合 MHC-II）/ CD8（结合 MHC-I） | CR2（CD21，结合 C3d）/ CD19 / CD81 |
| **起始 Src 家族激酶** | **LCK**（主要）、FYN | **LYN**（主要）、FYN、BLK |
| **Syk 家族激酶** | **ZAP70** | **SYK** |
| **核心适配器信号体** | **LAT** + **SLP-76** | **BLNK（SLP-65）** |
| **Tec 家族激酶（结合 PIP$_3$）** | **ITK** | **BTK** |
| **磷脂酶 C 亚型** | **PLC$\gamma$1** | **PLC$\gamma$2** |
| **PKC 亚型（激活 CBM）** | **PKC-$\theta$** | **PKC-$\beta$** |
| **经典抑制性受体** | PD-1（ITSM→SHP-2）、CTLA-4 | Fc$\gamma$RIIB（ITIM→SHIP）、CD22（ITIM→SHP-1） |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **靶向信号通路的临床重磅药物**：
>   - **钙调神经磷酸酶抑制剂（环孢素 A / 他克莫司 FK506）**：分别结合 Cyclophilin 与 FKBP12 后抑制 **Calcineurin**，阻断 **NFAT** 入核及 IL-2 转录，是器官移植抗排斥的基石。
>   - **BTK 抑制剂（Ibrutinib / Acalabrutinib）**：共价抑制 **BTK**，阻断慢性淋巴细胞白血病（CLL）与套细胞淋巴瘤的持续 BCR 存活信号。
>   - **JAK 抑制剂（Tofacitinib、Baricitinib、Upadacitinib）**：口服小分子抑制 JAK 激酶，广泛用于类风湿关节炎、特应性皮炎及斑秃。
> - **信号分子缺陷所致原发性免疫缺陷病**：
>   - **BTK 突变** → **X-连锁无丙种球蛋白血症（XLA / Bruton 病）**：前 B 细胞停滞，外周几乎无成熟 B 细胞及抗体。
>   - **ZAP70 突变** → 选择性 **CD8+ T 细胞缺如**，且残留的 CD4+ T 细胞功能缺陷。
>   - **ORAI1 / STIM1 突变** → CRAC 通道钙内流障碍，引起严重联合免疫缺陷（SCID）伴肌病。
>   - **$\gamma_c$（IL2RG）或 JAK3 突变** → **X-连锁或常染色体隐性 SCID（$T^-B^+NK^-$）**。
>   - **FAS / FASL 突变** → **自身免疫性淋巴增生综合征（ALPS）**：淋巴细胞凋亡受阻、肝脾淋巴结肿大及自身免疫性血细胞减少。
>   - **SAP 突变** → **X-连锁淋巴增生综合征（XLP）**：EBV 感染后致命性免疫失控与噬血综合征。

> [!warning] ⚠️ 易错点、例外与边界条件
> 1. **CD45 的双重调控作用**：CD45 既能通过切除 LCK 抑制性位点（Y505）来“预激活”LCK，也能在活化后去磷酸化活化位点与 ITAM；正因免疫突触 cSMAC 将 CD45 物理排挤出去，正向信号才得以压倒负向去磷酸化。
> 2. **SHIP vs SHP-1/2 的底物截然不同**：SHP-1 和 SHP-2 是**蛋白酪氨酸磷酸酶**（去磷酸化蛋白质上的 pTyr）；而 Fc$\gamma$RIIB 招募的 **SHIP** 是**肌醇脂质磷酸酶**（将膜脂 PIP$_3$ 水解为 PIP$_2$，从而阻断 BTK 和 AKT 的招募）。
> 3. **CBL-b 与耐受阈值**：基因敲除 CBL-b 后，T 细胞即使没有 CD28 协同刺激也会过度活化并诱发自发性自身免疫病，说明信号衰减与信号启动同等重要。

---
**🔗 关联概念索引**：[[T细胞受体|TCR]] · [[B细胞受体|BCR]] · [[免疫受体酪氨酸活化基序|ITAM]] · [[ITIM]] · [[LCK]] · [[ZAP70]] · [[LYN]] · [[SYK]] · [[BTK]] · [[CR2]] · [[NFAT]] · [[NF-κB通路|NF-κB]] · [[JAK-STAT通路|JAK-STAT]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
