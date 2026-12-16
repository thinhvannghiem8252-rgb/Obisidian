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

> [!abstract] 🎯 本章核心脉络与学习路线图
> 适应性免疫应答与固有免疫效应的精准启动，本质上是一场**将细胞外分子识别事件转化为胞内生化级联与核内基因转录重编程**的精密信息工程。[[T细胞受体|TCR]] 与 [[B细胞受体|BCR]] 这两类克隆分布的抗原受体自身胞质尾极短且不具备任何酶活性，必须依赖跨膜静电组装的信号亚基（CD3$\gamma\varepsilon$/$\delta\varepsilon$、$\zeta\zeta$ 或 Ig$\alpha$/Ig$\beta$）胞质尾中的 **[[免疫受体酪氨酸活化基序|ITAM]]**，借助辅助受体（CD4/CD8 或 CR2/CD19/CD81）招募 **Src 家族激酶（LCK/LYN）** 与 **Syk 家族激酶（ZAP-70/SYK）**，并在质膜脂筏与**免疫突触（SMAC）**内通过**液-液相分离（LLPS）**装配适配器信号体（LAT/SLP-76 或 BLNK）。信号体随后以 **PLC$\gamma$1/2** 和 **PI3K** 为分水岭，同步引爆 **Ca$^{2+}$-STIM1/ORAI1-钙调神经磷酸酶-[[NFAT]]**、**DAG-PKC$\theta$/$\beta$-CBM-IKK-[[NF-κB通路|NF-κB]]**、**RAS/RAC-MAPK-AP-1** 与 **PI3K-PDK1-AKT-mTOR** 四大下游分支。与此同时，含 **[[ITIM]]/ITSM** 的抑制性受体（Fc$\gamma$RIIB、CD22、PD-1、KIR）借 **SHP-1/SHP-2/SHIP1** 磷酸酶与 E3 泛素连接酶（**CBL-b**）构成严格刹车；而六大细胞因子受体家族（**[[JAK-STAT通路|JAK-STAT]]**、TNFR-TRAF、IL-1R-TIR、IL-17R-SEFIR、GPCR、TGF-$\beta$R-SMAD）与内外源**细胞凋亡（Apoptosis）**网络则共同主宰免疫细胞的谱系分化、克隆扩增、收缩与耐受命运。
>
> **💡 初学者全景直觉类比（“精密雷达—中继母板—多核转录”架构）**：把淋巴细胞想象成一艘高度戒备的现代潜艇——抗原受体（TCR/BCR）只是露在艇外的**声呐探头**，本身不通高压电；辅助受体（CD4/CD8 或 CD21/CD19）是紧贴探头的**高压点火器**（携 LCK 或招募 PI3K）；一旦探头锁定目标，点火器在信号链（ITAM）上打火，激活核心放大器（ZAP-70/SYK），随后在艇壁内侧通过油滴相分离（LLPS）搭建一块布满插槽的**模块化主电路板（LAT/SLP-76 或 BLNK）**。主板同时向四条独立电缆供电（钙离子线、PKC-NF-$\kappa$B 线、MAPK-AP-1 线、PI3K-mTOR 代谢线），最终三把核内钥匙（NFAT、AP-1、NF-$\kappa$B）必须在 *IL2* 等基因启动子上**同时插齐转动**，潜艇才会全速启动增殖程序；而抑制性受体（ITIM/ITSM）与泛素化系统则是随时待命的**物理断路器与自毁回收阀**。

> [!info] 🧬 核心信号分子、激酶与结构域速查词典
> - **模块化识别结构域**：**SH2 域**（约 100 aa，识别磷酸化酪氨酸 pTyr 及其侧翼序列，如 `pYxxM` 招募 PI3K）；**SH3 域**（约 100 aa，识别富含脯氨酸序列）；**PH 域**（识别质膜内叶脂质第二信使 **PIP$_3$**，见于 BTK、ITK、PLC$\gamma$、PDK1、AKT）；**PTB 域**（磷酸酪氨酸结合域）。
> - **[[T细胞受体|TCR]] 复合体**：TCR$\alpha\beta$ 异二聚体（跨膜区含带正电 Lys/Arg）+ CD3$\gamma\varepsilon$、CD3$\delta\varepsilon$（各 1 ITAM）+ $\zeta\zeta$ 同二聚体（各 3 ITAM，共 **10 个 ITAM**；跨膜区含带负电 Asp）/ 识别 APC 表面的 pMHC / 启动 T 细胞近端信号。
> - **[[LCK]]、[[ZAP70]] 与 [[CD45]]**：LCK（绑定 CD4/CD8 胞质尾的 Src 家族激酶，受 CSK 磷酸化 Y505 抑制、CD45 去磷酸化 Y505 预激活）；ZAP-70（含串联双 SH2 域，结合双磷酸化 ITAM 后由 LCK 激活）；CD45（跨膜蛋白酪氨酸磷酸酶，既预激活 LCK 又在免疫突触 cSMAC 被物理排挤）。
> - **LAT / GADS / SLP-76 信号体**：跨膜适配蛋白 **LAT** 与胞质适配蛋白 **SLP-76**（由 GADS 桥联）经 ZAP-70 磷酸化后发生相分离凝聚，招募 **PLC$\gamma$1、ITK、GRB2-SOS、VAV**，是 T 细胞下游信号的超级中枢。
> - **[[B细胞受体|BCR]] 复合体与 [[CR2]]（CD21）辅助受体**：膜型 Ig（mIgM/mIgD 胞质尾仅 3 aa `KVK`；记忆 B 细胞 mIgG/mIgE 含 **ITT 基序**）+ Ig$\alpha$（CD79a）/Ig$\beta$（CD79b）（共 **2 个 ITAM**）；辅助受体 **CR2（CD21）/CD19/CD81** 结合补体片段 **C3d**，经 CD19 招募 PI3K 将抗原活化敏感度放大 **1000–10000 倍**。
> - **[[LYN]]、[[SYK]]、BLNK 与 [[BTK]]**：B 细胞同源激酶与适配器阵列（对应 T 细胞的 LCK、ZAP-70、LAT/SLP-76、ITK），最终激活 **PLC$\gamma$2** 与 **PKC-$\beta$**；==BTK 突变致 X-连锁无丙种球蛋白血症（XLA）==。
> - **三大核心转录因子**：**[[NFAT]]**（Ca$^{2+}$-STIM1/ORAI1-Calcineurin 去磷酸化入核）、**[[NF-κB通路|NF-κB]]**（PKC$\theta$/$\beta$-CBM-TRAF6-IKK 降解 I$\kappa$B$\alpha$ 入核）、**AP-1**（RAS-ERK 诱导 FOS 合成 + RAC-JNK 磷酸化 JUN 组装亮氨酸拉链二聚体）。
> - **抑制性磷酸酶与 E3 连接酶**：**SHP-1/SHP-2**（蛋白酪氨酸磷酸酶，被 KIR、CD22、PD-1 招募）；**SHIP1**（肌醇 5'-脂质磷酸酶，被 **Fc$\gamma$RIIB** 招募水解 PIP$_3\to$PIP$_2$）；**CBL-b**（催化 TCR/ZAP-70 单泛素化并引导溶酶体降解，诱导无能 Anergy）。
> - **[[JAK-STAT通路|JAK-STAT]] 与负反馈**：4 种 JAK（JAK1/2/3、TYK2，其中 **JAK3 仅限免疫细胞且专一偶联 $\gamma_c$ 链**）与 7 种 STAT（STAT1–4、5a、5b、6），受 **SOCS**（E3 泛素化降解）、**SHP-1/2**（去磷酸化）与 **PIAS**（阻断核内 DNA 结合）三级负调控。

---

## 1. 免疫信号转导的通用原理与免疫受体超家族

### 1.1 历史源流、两阶段信号架构与受体触发机制

现代免疫学对细胞表面受体的认识可追溯至 1897 年免疫学奠基人 **Paul Ehrlich** 提出的“**侧链学说（Side Chain Theory）**”——他极富远见地设想免疫细胞表面镶嵌着特异性抗体样侧链，结合外来抗原后便指令细胞合成并释放更多同种抗体。尽管激素受体在 20 世纪下半叶才陆续阐明，而淋巴细胞抗原受体直至 1980 年代初才被克隆鉴定，但对其信号转导酶学机制的破译已直接催生了现代靶向免疫治疗的黄金时代（如 BTK 抑制剂、JAK 抑制剂、钙调神经磷酸酶抑制剂与检查点阻断抗体）。

细胞表面受体在免疫系统中承担三大核心职能：**启动胞内信号转导、介导细胞间或细胞与细胞外基质黏附、以及内吞胞外分子或颗粒**。典型的质膜受体信号转导严格划分为两个连续的时空阶段：
1. **胞质相（Cytosolic Phase）**：配体结合受体胞外域后，受体的胞质尾或与之紧密偶联的信号蛋白发生酶促共价修饰（最常见为磷酸化或泛素化），进而招募并逐级激活下游酶系，对静息状态下滞留于胞质的转录因子进行翻译后修饰。
2. **核相（Nuclear Phase）**：被修饰活化的转录因子转位进入细胞核，结合靶基因启动子或增强子区的特异性 DNA 元件，重编程细胞转录组（驱动谱系定向、抗凋亡存活、克隆增殖、效应功能执行，或反向触发细胞周期停滞与凋亡）。
3. **非转录快速效应**：部分信号通路（如趋化因子 GPCR 或 VAV-RAC 轴）可直接驱动肌动蛋白细胞骨架重排、细胞迁移或细胞毒颗粒胞吐，无需等待基因转录。

配体触发质膜受体的物理机制主要分为两类：一是**配体诱导的受体簇集/交联（Cross-linking）**，将原本分散的受体及相关激酶拉至彼此触手可及的距离内引发反式磷酸化；二是**配体诱导的构象改变（Conformational Alteration）**，例如解开静息状态下隐藏或贴附于质膜内侧脂双层的胞质尾，暴露出原本不可及的酪氨酸磷酸化位点或适配器结合界面。

### 1.2 免疫系统五大类信号受体全景

依据跨膜拓扑结构、是否自带酶活性以及下游偶联的生化通路，Abbas 第 11 版将免疫系统中的信号受体归纳为五大基本类别：

1. **偶联非受体酪氨酸激酶的受体（Nonreceptor Tyrosine Kinase-Based Receptors）**：受体本身**不具备任何内在酶活性**，完全依赖胞质侧物理偶联的非受体酪氨酸激酶（如 Src 家族、Syk 家族或 JAK 家族）在配体结合后磷酸化受体或其伴侣链。这是适应性免疫与细胞因子网络中的**绝对主角**，涵盖 **TCR、BCR、NK 细胞活化/抑制受体、髓系与肥大细胞 Fc 受体、I 型/II 型细胞因子受体**，以及部分通过非受体激酶（如 FAK/PYK2/Src）传信的**整合素（Integrins）**。
2. **受体酪氨酸激酶（RTKs）与受体丝/苏氨酸激酶**：跨膜蛋白胞质尾自带催化激酶结构域，多价配体交联后发生自磷酸化激活。RTK 在造血干/祖细胞发育中至关重要（典型代表为结合干细胞因子 SCF 的 **c-KIT**，此外还有胰岛素受体、EGFR、PDGFR），但在成熟淋巴细胞抗原活化中不占主导；而自带**丝/苏氨酸激酶结构域**的跨膜受体在免疫调节中的经典代表则是 **TGF-$\beta$ 受体（TGF$\beta$RI / TGF$\beta$RII）**。
3. **核受体（Nuclear Receptors）**：本身即是受脂溶性小分子配体调控的转录因子。一类静息时位于胞质、结合配体后入核，另一类常驻核内、结合配体后切换转录激活或抑制状态。免疫学中的核心代表包括**糖皮质激素受体（Glucocorticoid Receptor）**（临床最常用强效抗炎免疫抑制剂的靶点）与**维生素 D 受体（VDR）**，二者可深刻重塑免疫细胞成熟度与细胞因子基因表达。
4. **G 蛋白偶联受体（GPCRs / 七次跨膜蛇形受体）**：多肽链 7 次穿越质膜，配体结合诱发构象变化，促使偶联的异源三聚体 G 蛋白将 **GDP 置换为 GTP** 而活化，进而调控**腺苷酸环化酶（ATP $\to$ cAMP）**或**磷脂酶 C（PLC）**。免疫与炎症中的关键 GPCR 包括：**全部趋化因子受体（CCR/CXCR）**、**1-磷酸鞘氨醇受体（S1PR1）**、补体过敏毒素受体（**C3aR、C5aR**）、细菌甲酰肽受体（**FPR**）以及白三烯、前列腺素和组胺受体。
5. **发育调控型受体（NOTCH 与 WNT 通路）**：原本在胚胎发育中发现，现已证实是淋巴细胞谱系决定的核心开关。**NOTCH** 识别邻近细胞表面配体后发生蛋白酶解切割，释放**胞内段 NOTCH（IC Notch）**直接入核充当转录复合体亚基（主导胸腺 T 细胞谱系定向）；**WNT** 结合跨膜受体后阻止 **$\beta$-catenin** 降解，使其入核激活淋巴细胞发育相关转录程序（详见第 8 章）。

### 1.3 模块化结构域、三大酪氨酸激酶家族与适配器“社交网络”

细胞内信号转导并非分子间的随机碰撞，而是由高度保守的**模块化功能域（Modular Domains）**精确编排的“分子社交网络（Social Networking）”：

- **SH2 结构域（Src Homology 2，约 100 aa）**：折叠成特异性口袋，精准识别**磷酸化酪氨酸（pTyr）**及其 C 端紧邻的 3–5 个侧翼氨基酸。侧翼序列决定了结合的严格专一性——例如，磷酸化后的 `pYxxM` 基序（如 CD28 或 CD19 胞质尾）专一招募 **PI3K** 的 SH2 域，却不会结合其他 SH2 蛋白；而双磷酸化的 ITAM 则专一招募 **ZAP-70 / SYK** 的串联双 SH2 域。
- **SH3 结构域（Src Homology 3，约 100 aa）**：无需磷酸化即可结合目标蛋白中富含**脯氨酸（Proline-rich，如 PxxP）**的短肽序列（例如适配器 GADS 借 SH3 域结合 SLP-76 的富脯氨酸区，GRB2 借 SH3 域结合 SOS）。
- **PH 结构域（Pleckstrin Homology）**：专一识别质膜内叶特定肌醇磷脂，尤其是 PI3K 催化生成的脂质第二信使 **PIP$_3$（磷脂酰肌醇-3,4,5-三磷酸）**。凡是携带 PH 域的胞质酶（如 **BTK、ITK、PLC$\gamma$1/2、PDK1、AKT**），均仅在局部生成 PIP$_3$ 时才被精准招募并锚定到质膜内侧发挥催化作用。
- **PTB 结构域（Phosphotyrosine-Binding）**与 **TH 结构域（Tec Homology）**：PTB 域同样识别特定序列背景的 pTyr；TH 域则是 TEC 家族激酶（BTK/ITK）特有的调控模块。

驱动抗原受体近端信号的非受体酪氨酸激酶分属三大结构清晰的家族：
1. **SRC 家族激酶（c-SRC、LCK、LYN、FYN、BLK）**：从 N 端至 C 端依次包含 **独特结构域（U，含共价连接肉豆蔻酸 Myristic acid 的脂质锚定位点，将激酶锚定于质膜内叶）+ SH3 域 + SH2 域 + 酪氨酸激酶催化域（K）+ C 端抑制性调节酪氨酸**。
2. **SYK 家族激酶（SYK、ZAP-70）**：N 端拥有**两个串联的 SH2 结构域（Tandem SH2）**，C 端为激酶催化域（K）。这种“双爪结构”使其必须同时抓住单个 ITAM 上**两个均已磷酸化**的酪氨酸才能高亲和力停靠并解除自抑制构象。
3. **TEC 家族激酶（TEC、BTK、ITK）**：域构成最为丰富，依次包含 **N 端 PH 域（结合 PIP$_3$）+ TH 域 + SH3 域 + SH2 域 + 激酶催化域（K）**，充当连接 PI3K 脂质信号与 PLC$\gamma$ 钙信号的必经枢纽。

**适配器蛋白（Adaptor Proteins）**本身无酶活性，却同时携带多个可被磷酸化的酪氨酸位点、富脯氨酸区以及 SH2/SH3 域，充当将上游激酶与下游底物强行“拉到同一张办公桌旁”的分子集线器（Molecular Hubs）。适配器分为**跨膜型**（如 T 细胞的 **LAT**）与**胞质型**（如 **SLP-76、GADS、GRB2、BLNK/SLP-65**）。

### 1.4 液-液相分离（LLPS）与膜脂筏微域放大

Abbas 第 11 版专门新增了一节强调**液-液相分离（Liquid-Liquid Phase Separation, LLPS）**作为免疫信号转导的底层物理法则：
- **生物分子凝聚体（Biomolecular Condensates）**：活化后的多价信号蛋白（经典范例即被 ZAP-70 多位点磷酸化的跨膜适配器 **LAT**，以及与之多价交联的 **GRB2、SOS1、GADS、SLP-76**）通过大量弱亲和力相互作用自发组装成类似“水中油滴”的无膜微相凝聚体（Signalosome condensates），这一过程在物理机制上类似神经退行性疾病中构象传播聚集的“**类朊病毒化（Prionization）**”。
- **为何免疫系统极度依赖相分离？** ① **极致浓缩与反应加速**：将激酶、适配器与底物在二维膜微滴内浓缩数十至数百倍，产生陡峭的“开关式（Switch-like）”阈值响应，滤除低水平随机噪声；② **物理排斥负调控酶**：带负电荷的 LAT 凝聚体能主动排斥带有负电胞质尾的跨膜酪氨酸磷酸酶 **CD45**，在局部创造一个“零刹车、全油门”的微环境。除 TCR 信号体外，胞质核酸感受器（如 cGAS-DNA）与炎症小体（Inflammasome）的组装同样高度依赖相分离。
- **膜脂筏（Lipid Rafts / 糖脂富集微域）**：质膜上富含胆固醇与鞘糖脂的有序微域天然富集肉豆蔻酰化/棕榈酰化修饰的 Src 家族激酶（LCK、LYN）和跨膜适配器 LAT；抗原交联促使 TCR/BCR 迅速迁入脂筏，并经肌动蛋白骨架重排使分散脂筏融合成宏观的**免疫突触**。

### 1.5 可逆翻译后修饰双开关：磷酸化与泛素化三态密码

除了占据主导地位的**可逆磷酸化**（蛋白酪氨酸激酶 PTK、丝/苏氨酸激酶、脂质激酶 PI3K $\leftrightarrow$ 蛋白酪氨酸磷酸酶 PTP、丝/苏氨酸磷酸酶、肌醇脂质磷酸酶 SHIP/PTEN）以及调控染色质可及性的**组蛋白/转录因子乙酰化与甲基化**之外，**泛素化（Ubiquitination）**是免疫信号中另一套极其精妙的分子语言。

泛素（Ubiquitin）是仅 76 个氨基酸的小分子蛋白，经 **E1 激活酶（耗 ATP）$\to$ E2 结合酶 $\to$ E3 泛素连接酶（决定底物特异性）** 级联反应，将其 C 端共价连接至靶蛋白的赖氨酸（Lys）残基上。当后续泛素分子串联到前一个泛素的不同赖氨酸位点时，会折叠出截然不同的空间拓扑构型，赋予靶蛋白三种迥异的命运：
1. **单泛素化（Monoubiquitination）**：不走蛋白酶体，而是作为内吞分选标签，引导质膜受体或近端激酶（如 TCR-CD3 与 ZAP-70）经晚期内体进入**溶酶体降解**（代表酶：**CBL-b**）。
2. **K48 连接多聚泛素链（Lys48-linked Polyubiquitin）**：形成紧凑的构象，被 **26S 蛋白酶体（Proteasome）** 调节帽识别，导致靶蛋白彻底水解破坏（代表底物：**I$\kappa$B$\alpha$** 及被 SOCS 标记的 JAK/STAT）。
3. **K63 连接多聚泛素链（Lys63-linked Polyubiquitin）**：形成伸展的链状结构，**绝不介导降解**，而是充当全新的**非降解性蛋白对接支架（Signaling Scaffold）**，将下游激酶（如 TAK1 与 IKK 复合体）锚定在一起实现磷酸化激活（代表酶：**TRAF6、TRAF2**，典型底物：**NEMO/IKK$\gamma$、RIP1**）。

### 1.6 免疫受体家族与三大酪氨酸基序（ITAM / ITIM / ITSM）

**免疫受体家族（Immune Receptor Family）**特指免疫细胞中一类经典跨膜受体复合体：通常由属于免疫球蛋白（Ig）超家族的**配体识别链**，与胞质尾携带特征性酪氨酸基序的**跨膜信号链**非共价组装而成（少数抑制性受体将识别域与信号基序整合在同一条多肽链上），包括 **TCR、BCR、髓系/肥大细胞 Fc 受体（如 Fc$\varepsilon$RI、Fc$\gamma$RIIIA、Fc$\gamma$RIIB）以及 NK/T/B 细胞的活化与抑制受体**。

胞质尾中的三大酪氨酸基序决定了信号的方向与性质：
- **ITAM（免疫受体酪氨酸活化基序）**：共识序列 `YxxL/I-(x)6-8-YxxL/I`（两个 `YxxL/I` 间隔 6–8 个任意氨基酸）。Src 激酶将**两个酪氨酸同时磷酸化**后，精准停靠 **ZAP-70（T 细胞）或 SYK（B 细胞）**的串联双 SH2 域，诱发激酶构象开放并激活。分布于 CD3$\gamma$/$\delta$/$\varepsilon$、$\zeta$ 链、Ig$\alpha$/Ig$\beta$、Fc$\varepsilon$RI $\beta$/$\gamma$ 链及部分 NK 活化受体伴侣链。
- **ITIM（免疫受体酪氨酸抑制基序）**：共识序列 `I/V/L-x-Y-x-x-L/V`。经活化伴随的 Src 激酶磷酸化后，单酪氨酸即能招募含 SH2 域的蛋白酪氨酸磷酸酶 **SHP-1 / SHP-2** 或肌醇脂质磷酸酶 **SHIP1**，精准拮抗 ITAM 活化信号。分布于 **Fc$\gamma$RIIB、CD22、KIR、CD94/NKG2A** 及 PD-1。
- **ITSM（免疫受体酪氨酸转换基序）**：共识序列 `T-x-Y-x-x-V/I`。之所以称为“**转换（Switch）**”基序，是因为它能根据胞内是否存在适配器蛋白 **SAP（SLAM-Associated Protein，由 *SH2D1A* 编码）**而在抑制与活化之间切换——在 **PD-1**（胞质尾同时含 ITIM 与 ITSM）中缺乏 SAP，磷酸化 ITSM 强力招募抑制性磷酸酶 **SHP-2**；而在 **SLAM 家族受体（如 SLAM、2B4）**中，若存在 **SAP**，SAP 抢先结合 ITSM 并架桥招募 Src 激酶 **FYN**，将信号切换为**正向活化**！

> [!tip] 💡 进阶原理：抗原受体的“渐进式 ITAM 编码”与三级调控分层
> 为什么同样一条 TCR 既能在胸腺低亲和力刺激下诱导**阳性选择（存活）**，又能在高亲和力自身抗原下诱导**阴性选择（凋亡）**，还能在外周驱动**克隆扩增**？Abbas 11e 指出了三大精细调谐机制：
> 1. **渐进式 ITAM 动用（Progressive ITAM Use）**：单个 TCR 复合体多达 **10 个 ITAM**。抗原结合亲和力越强、滞留时间越长或抗原丰度越高，被磷酸化的 ITAM 数量就越多，招募的 ZAP-70 分子密度随之阶梯式攀升，从而将胞外亲和力信息定量翻译为胞内信号强度；BCR 虽只有 **2 个 ITAM**，但多价抗原交联的 BCR 数量直接决定了被同时激活的 ITAM 总量。
> 2. **辅助受体（Coreceptors）**：不识别抗原表位本身，而是同步结合同一抗原复合物上的**非多态性恒定区**（T 细胞的 CD4/CD8 结合 MHC 恒定区；B 细胞的 CR2 结合共价附着于抗原上的补体 **C3d**），将激酶（LCK）或 PI3K 平台直接拽到抗原受体身旁。
> 3. **协同刺激受体（Costimulatory）与抑制性受体（Inhibitory）**：结合 APC 上完全独立的第二套配体（由病原体“危险信号”诱导的 B7-1/B7-2，或组织/肿瘤表达的 PD-L1），分别充当“第二信号油门”与“外周耐受刹车”。

---

## 2. T 细胞受体（TCR）复合体与 T 细胞信号转导全景

### 2.1 TCR 复合体的分子解剖与跨膜电荷组装

绝大多数 MHC 限制性 T 细胞（CD4$^+$ 辅助性 T 细胞与 CD8$^+$ CTL）表达 **$\alpha\beta$ TCR**（少数黏膜与固有样 T 细胞表达 $\gamma\delta$ TCR）。TCR $\alpha$ 链与 $\beta$ 链通过胞外铰链区的半胱氨酸形成**链间二硫键**构成共价异二聚体，每条链依次包含 1 个 N 端 Ig 样可变区（V 域）、1 个 Ig 样恒定区（C 域）、疏水跨膜区和仅 **5–12 个氨基酸**的极短胞质尾。因此，TCR $\alpha\beta$ 胞外段在三维结构上酷似抗体的 **Fab 片段**，由 V$\alpha$ 的 3 个 CDR 环与 V$\beta$ 的 3 个 CDR 环（共 **6 个 CDR**）共同构成识别 pMHC 复合物的结合面（V$\beta$ 另含第 4 个高变区，但不参与常规 pMHC 结合）。

由于 TCR $\alpha\beta$ 自身胞质尾太短而毫无传信能力，它必须在内质网中与非多态性的 **CD3 蛋白**及 **$\zeta$ 链**非共价组装成完整的八聚体 **TCR 复合体**，方可成功转运至细胞表面表达：
- **跨膜区正负电荷静电锚定**：疏水脂双层中极少出现带电残基，但 TCR 复合体反其道而行之——TCR $\alpha$ 链跨膜区携带带**正电荷**的赖氨酸（Lys），TCR $\beta$ 链跨膜区携带带**正电荷**的赖氨酸与精氨酸（Lys、Arg）；而 **CD3$\gamma$、CD3$\delta$、CD3$\varepsilon$ 以及 $\zeta$ 链**的跨膜区均含有带**负电荷**的天冬氨酸（Asp）。正负电荷在疏水膜内形成极其稳固的盐桥网络，确保精准按 **1 个 TCR$\alpha\beta$ : 1 个 CD3$\gamma\varepsilon$ : 1 个 CD3$\delta\varepsilon$ : 1 个二硫键连接的 $\zeta\zeta$ 同二聚体**的比例装配。
- **10 个 ITAM 的几何矩阵**：
  - **CD3$\gamma$、CD3$\delta$、CD3$\varepsilon$**：彼此同源，胞外均含 1 个 Ig 样域，胞质尾长 44–81 aa，**各含 1 个 ITAM**（CD3$\gamma\varepsilon$ + CD3$\delta\varepsilon$ 合计 **4 个 ITAM**）。
  - **$\zeta$ 链（CD247）**：胞外段极短（仅 9 aa），胞质尾长达 **113 aa**，每条链含 **3 个 ITAM**，二硫键连接的 $\zeta\zeta$ 同二聚体贡献 **6 个 ITAM**（注：$\zeta$ 链亦作为 NK 细胞 Fc$\gamma$RIIIA 的信号伴侣链）。
  - **总计**：$4 + 6 = \mathbf{10}$ **个 ITAM**（共 20 个可磷酸化酪氨酸残基），赋予 TCR 惊人的信号增益与渐进编码能力。

### 2.2 CD4/CD8 辅助受体与 LCK 的“双锁”活性调控

成熟 $\alpha\beta$ T 细胞互斥表达 **CD4** 或 **CD8**，二者不仅是区分辅助性与细胞毒性 T 细胞的标志物，更是递送第一位激酶的物理桥梁：
- **CD4**：单链跨膜糖蛋白（单体），胞外含 **4 个 Ig 样域**（N 端 2 个域结合 MHC-II 类分子非多态性 **$\alpha_2$ 与 $\beta_2$ 域**），胞质尾长 38 aa 且高度带正电（亦为 HIV-1 gp120 入侵 T 细胞的主受体）。
- **CD8**：多为二硫键连接的 **CD8$\alpha\beta$ 异二聚体**（活化 T 细胞与 $\gamma\delta$ T 细胞亦可表达 CD8$\alpha\alpha$ 同二聚体），每条链含 **1 个胞外 Ig 域**（主要结合 MHC-I 非多态性 **$\alpha_3$ 域**，并接触部分 $\alpha_2$ 域与 $\beta_2$ 微球蛋白）及约 25 aa 碱性胞质尾。

CD4 与 CD8 的胞质尾均通过锌离子配位非共价结合 Src 家族酪氨酸激酶 **LCK**。当 TCR 结合 APC 上的 pMHC 时，CD4/CD8 同步结合**同一个 MHC 分子**的恒定区，瞬间将 LCK 精准送至 CD3 与 $\zeta$ 链 ITAM 身旁。LCK 自身的活性受到精密的“双酪氨酸开关”调控：
1. **静息闭合态（CSK 上锁）**：胞质酪氨酸激酶 **CSK（C-terminal Src Kinase）** 磷酸化 LCK C 端的抑制性酪氨酸（**Y505**），磷酸化的 Y505 回折结合到 LCK 自身的 SH2 域上，将整个激酶折叠锁定在无活性的闭合构象。
2. **预备开放态（CD45 解锁）**：所有造血细胞表面均高表达的跨膜受体酪氨酸磷酸酶 **CD45**（胞质尾含串联双磷酸酶域）持续切除 LCK 的 **Y505** 磷酸基团，打开闭合构象使 LCK 处于随时可触发的“预备活性态（Primed）”。
3. **完全活化态与基础张力信号**：当 LCK 随 TCR-CD4/CD8 簇集而彼此靠近时，发生活化环酪氨酸（**Y394**）反式自磷酸化，催化活性暴增。值得注意的是，即便在未遇外来抗原的静息外周 T 细胞中，由于频繁与低亲和力自身 pMHC 发生瞬时接触，CD3/$\zeta$ ITAM 仍存在低水平**基础磷酸化与少量 ZAP-70 招募（Tonic Signaling）**，这是维持初始 T 细胞长期存活的必要条件。

### 2.3 免疫突触（SMAC）与动态排除模型（Kinetic Segregation）

TCR 与 pMHC 结合后数分钟内，T 细胞与 APC 接触界面通过肌动蛋白细胞骨架重排和脂筏融合，自组装成高度有序的同心圆“靶心”结构——**免疫突触（Immunological Synapse / 超分子活化簇 SMAC）**（Monks & Kupfer 经典三维荧光显微成像证实）：
- **cSMAC（中央超分子活化簇）**：位于靶心正中，T 细胞与 APC 质膜间距极窄（约 **15 nm**，恰好匹配 TCR-pMHC 与 CD28-B7 的分子总长度），高度富集 **TCR-CD3-$\zeta$、CD4/CD8、CD28-B7、PKC-$\theta$** 及核心适配器信号体。
- **pSMAC（外周超分子活化簇）**：环绕 cSMAC 的黏附环，双膜间距约 **40 nm**，富集高亲和力整合素 **LFA-1:ICAM-1** 及连接细胞骨架的 **Talin**，像“密封垫圈”一样将 T 细胞牢牢钉在 APC 上。
- **dSMAC（远端超分子活化簇）**：最外围富含肌动蛋白的边缘区。**动态排除模型（Kinetic Segregation Model）**揭示了信号净放大最精妙的物理机制：跨膜磷酸酶 **CD45** 拥有极其庞大且高度糖基化的胞外段（长度远超 15 nm），在 cSMAC 紧密贴合的 15 nm 缝隙中根本容身不下，被**物理排挤**到外围 dSMAC！这一空间隔离彻底阻止了 CD45 继续去磷酸化 ITAM 与活化激酶，使留守 cSMAC 内的 LCK 激酶活性瞬间压倒磷酸酶，引爆不可逆的磷酸化级联。

免疫突触在 T 细胞生物学中承担**三大核心功能**：① **克服低亲和力与低拷贝数瓶颈**：TCR 对 pMHC 的亲和力极低（$K_d \approx 10^{-5}\text{–}10^{-7}\text{ M}$），且 APC 表面呈递特定抗原肽的 MHC 分子屈指可数；稳定突触允许极少数 pMHC 持续、反复触发大量 TCR（连续触发 Serial Triggering），累积足够信号；② **定向精准投递（Vectorial Delivery）**：确保 CTL 胞吐的穿孔素/颗粒酶、辅助 T 细胞的 CD40L 以及局部细胞因子（如 IL-2、IFN-$\gamma$）仅释放入突触间隙，精准打击靶细胞而不伤及无辜旁观细胞；③ **信号终止与周转枢纽**：cSMAC 后期亦是 TCR 发生泛素化、内吞并送往晚期内体/溶酶体降解的主要场所。

### 2.4 近端信号级联与 LAT/SLP-76 信号体装配

TCR 识别 pMHC 触发构象变化暴露 ITAM 后，数秒内按严格时序展开近端级联：
1. **ITAM 双磷酸化**：CD4/CD8 递送的 **LCK** 磷酸化 CD3 与 $\zeta$ 链 ITAM 中的成对酪氨酸残基。
2. **ZAP-70 招募与双步激活**：胞质中的 Syk 家族激酶 **ZAP-70（70 kD $\zeta$ 链相关蛋白）**凭借其 N 端**串联双 SH2 域**高亲和力停靠于双磷酸化的 $\zeta$/CD3 ITAM 上（单个酪氨酸磷酸化不足以稳定结合）；停靠本身引起初步构象舒展，紧接着邻近的 **LCK** 磷酸化 ZAP-70 特定酪氨酸位点，使其获得完全催化活性。必须有**多个 ZAP-70 分子**同步集结在 10 个 ITAM 上跨越活性阈值，下游通路才会全面开启。
3. **信号体（TCR Signalosome）装配**：活化的 ZAP-70 磷酸化两大核心适配蛋白——跨膜适配器 **LAT（Linker for Activation of T cells）** 与胞质适配器 **SLP-76**。多磷酸化位点的 **LAT** 通过 SH2-pTyr 作用直接停靠 **PLC$\gamma$1**、**GRB2**（携 Ras 鸟苷酸交换因子 **SOS**）与 **GADS**；而 **GADS** 另一端的 SH3 域结合 **SLP-76** 的富脯氨酸区，将 SLP-76 拉至膜下；被 ZAP-70 磷酸化的 SLP-76 则进一步招募 **VAV**（Rac 鸟苷酸交换因子）与 **ITK**（Tec 家族激酶，同时借 PH 域结合膜上 PIP$_3$）。由此，LAT-GADS-SLP-76 通过液-液相分离在 cSMAC 膜下搭起一座超高密度的信号发射台。

![[Abbas11e_Fig_7.11.webp|600]]
> **🖼️ Fig. 7.11 看图要点**：牢记 T 细胞近端信号级联不可逆转的四步时序：① pMHC 结合促使 TCR 与 CD4/CD8 在脂筏簇集 → ② CD4/CD8 携带的 **LCK** 磷酸化 CD3/$\zeta$ 链的 ITAM → ③ **ZAP-70** 以串联双 SH2 结合双磷酸化 ITAM 并被 LCK 磷酸化活化 → ④ ZAP-70 磷酸化 **LAT** 与 **SLP-76**，借助 GADS、GRB2、PIP$_3$ 招募 PLC$\gamma$1、ITK 与 SOS，搭建起完整的信号体平台。

![[Extra_Ch07_01_TCR_Proximal_ITAM_ZAP70_LAT.webp|680]]
> **🖼️ 拓展图解看图要点**：重点关注本图补充的**空间与动力学细节**——静息态 CSK 对 LCK 的闭合锁定与 CD45 的解锁预激活、cSMAC（15 nm）排挤庞大 CD45 进入 dSMAC 的动态排除机制，以及 ZAP-70 磷酸化 LAT/SLP-76 后形成的相分离信号体如何精准对接下游四大分支的入口分子（PLC$\gamma$1、ITK、GRB2-SOS、VAV）。

### 2.5 TCR 下游四大核心信号分支深度拆解

以信号体上的 **PLC$\gamma$1、GRB2-SOS/VAV** 以及协同刺激驱动的 **PI3K** 为枢纽，TCR 信号分流为四条既独立运行又在核内高度汇合的生化干线：

#### 分支一：PLC$\gamma$1 – IP$_3$ – Ca$^{2+}$ – STIM1/ORAI1（CRAC）– 钙调神经磷酸酶 – NFAT 通路
1. **PLC$\gamma$1 双重锚定与活化**：**PLC$\gamma$1** 与 Tec 家族激酶 **ITK** 均携带 **PH 域**（结合 PI3K 生成的膜脂 **PIP$_3$**）和 **SH2 域**（结合磷酸化的 LAT/SLP-76 信号体）。双重定位将 ITK 与 PLC$\gamma$1 锁定在一起，由 **ITK 磷酸化激活 PLC$\gamma$1**。
2. **双信使裂解**：活化的 PLC$\gamma$1 水解质膜内叶的 **PIP$_2$（磷脂酰肌醇-4,5-二磷酸）**，生成水溶性的 **IP$_3$（肌醇-1,4,5-三磷酸）** 和留驻质膜的脂溶性 **DAG（二酰甘油）**。
3. **两阶段钙离子暴涨（钙池操纵钙内流 SOCE）**：
   - **第一阶段（ER 瞬时释钙）**：水溶性 IP$_3$ 迅速扩散至滑面内质网（ER），结合配体门控钙通道 **IP$_3$R**，打开内质网钙库。数分钟内，胞质游离 Ca$^{2+}$ 浓度从静息态约 **100 nM** 飙升至峰值 **600–1000 nM**。
   - **第二阶段（STIM1/ORAI1 持续外钙内流）**：ER 钙库耗竭被内质网膜上的钙感受器 **STIM1** 感知；STIM1 迅速寡聚化并贴近 ER-质膜极近接触点，直接结合并打开质膜上的**钙池操纵钙通道 CRAC**（其核心孔道亚基为 **ORAI1**）。大量胞外 Ca$^{2+}$ 涌入，将胞质 Ca$^{2+}$ 浓度稳定维持在 **300–400 nM 长达 1 小时以上**（仅靠 ER 瞬时释钙不足以驱动持久转录，CRAC 平台期不可或缺）。
4. **钙调蛋白 – 钙调神经磷酸酶 – NFAT 入核**：胞质 Ca$^{2+}$ 结合**钙调蛋白（Calmodulin）**，激活丝/苏氨酸磷酸酶**钙调神经磷酸酶（Calcineurin）**。静息 T 细胞中的转录因子 **NFAT（活化 T 细胞核因子）**因多个丝氨酸高度磷酸化而被困在胞质；活化的 Calcineurin 切除 NFAT 的磷酸基团，暴露其**核定位信号（NLS）**，驱动 NFAT 转位入核，与 AP-1 协同结合 *IL2*、*IL4*、*TNF* 等基因启动子。

#### 分支二：DAG – PKC-$\theta$ – CBM 复合体 – IKK – 经典 NF-$\kappa$B 通路
膜结合的 **DAG**（部分经典 PKC 亚型亦需 Ca$^{2+}$ 协同）招募并激活富集于 cSMAC 的核心蛋白激酶 C 亚型 **PKC-$\theta$**（B 细胞中对应 **PKC-$\beta$**）。活化的 PKC-$\theta$ 磷酸化支架蛋白 **CARMA1（即 CARD11）**，诱导其构象开放并与 **BCL10** 及类半胱天冬酶蛋白 **MALT1** 组装成 **CBM 信号复合体（CARMA1-BCL10-MALT1）**。CBM 复合体进一步招募并激活 K63 型 E3 泛素连接酶 **TRAF6**，后者激活上游激酶 **TAK1** 并给 **IKK 复合体**的调节亚基 **NEMO（IKK$\gamma$）** 挂上 **K63 多聚泛素链**。随后 TAK1 磷酸化激活催化亚基 **IKK$\beta$**，IKK$\beta$ 磷酸化抑制蛋白 **I$\kappa$B$\alpha$** 的两个保守丝氨酸位点，触发其 **K48 多聚泛素化与 26S 蛋白酶体降解**，彻底释放原本被扣押在胞质的经典 **NF-$\kappa$B 异二聚体（p50/RelA(p65) 或 p50/c-Rel）**入核启动炎性与增殖基因转录。

#### 分支三：RAS/RAC 小 G 蛋白 – MAPK（ERK/JNK/p38）– AP-1 与细胞骨架重排
抗原信号同时启动两条平行的小 G 蛋白（GTP/GDP 分子开关）—丝裂原活化蛋白激酶（MAPK）三级磷酸化级联：
- **RAS – RAF – MEK1 – ERK – FOS 轴**：两条途径共同催化质膜脂锚定小 G 蛋白 **RAS** 将 GDP 置换为 GTP（变为活性 **RAS$\cdot$GTP**）——① 磷酸化 LAT 招募 **GRB2-SOS**（经典鸟苷酸交换因子 GEF）；② 膜上 **DAG** 直接激活 T 细胞特有的 **RasGRP**（另一重要 Ras-GEF）。**RAS$\cdot$GTP** 依次激活丝/苏氨酸激酶 **RAF** $\to$ 双特异性 MAPKK **MEK1** $\to$ 同时磷酸化苏氨酸与酪氨酸位点激活 **ERK1/2**。活性 ERK 入核磷酸化转录因子 **ELK**，强力诱导即刻早期基因 ***FOS*** 的新合成。（注：正常 RAS 自身具微弱 GTPase 活性，可将 GTP 水解回 GDP 自动熄火；而肿瘤中持续结合 GTP 的突变型 RAS 则驱动恶性转化。）
- **VAV – RAC – JNK/p38 – JUN 与细胞骨架轴**：磷酸化 SLP-76 招募另一鸟苷酸交换因子 **VAV**，催化小 G 蛋白 **RAC-GDP $\to$ RAC$\cdot$GTP**。一方面，**RAC$\cdot$GTP** 激活应激活化蛋白激酶 **JNK（c-Jun N-terminal Kinase / SAPK）** 磷酸化胞内**业已存在**的 **JUN** 蛋白，并同步激活第三条 MAPK **p38**；另一方面，**RAC$\cdot$GTP** 直接驱动**肌动蛋白细胞骨架重排**，正是它推动脂筏聚合与免疫突触的物理成型！
- **AP-1 组装与负反馈**：新合成的 **FOS** 与被 JNK 磷酸化的 **JUN** 借助保守的**亮氨酸拉链（Leucine Zipper）**基序二聚化，组成活性转录因子 **AP-1**。ERK 与 JNK 活化后会反向诱导**双特异性酪氨酸/苏氨酸磷酸酶（DUSPs/MKPs）**的表达或活化，形成精准的自动熄火负反馈。

#### 分支四：PI3K – PIP$_3$ – PDK1/AKT – mTOR 代谢重编程与存活通路
主要在协同刺激受体 **CD28**（胞质尾含 `YMNM` 基序，磷酸化后直接招募 PI3K 调节亚基 p85 的 SH2 域）与 TCR 适配器协同下强力激活。脂质激酶 **PI3K** 将膜脂 **PIP$_2$** 磷酸化为 **PIP$_3$**，在膜内叶招募所有含 PH 域的关键酶：
- 招募 **ITK** 与 **PLC$\gamma$1**（直接支撑分支一的钙信号）；
- 招募丝/苏氨酸激酶 **PDK1** 与 **AKT（蛋白激酶 B）**，由 PDK1 磷酸化激活 **AKT**；
- 活化的 **AKT** 执行三大核心生存与扩增任务：① 激活中枢代谢激酶 **mTOR**（雷帕霉素靶蛋白），大幅上调葡萄糖转运与有氧糖酵解、加速核糖体蛋白合成，推动静息小淋巴细胞膨大为代谢旺盛的母细胞（Blasts）；② 上调抗凋亡蛋白 **BCL-2、BCL-X$_L$** 并抑制促凋亡因子，保护活化 T 细胞免于早期凋亡；③ 磷酸化并**抑制 E3 泛素连接酶 CBL-b**，解除对 TCR 信号体的降解刹车。

![[Abbas11e_Fig_7.16.webp|600]]
> **🖼️ Fig. 7.16 看图要点**：清晰把握 TCR 下游“三路并进、核内会师”的架构——**Ca$^{2+}$-Calmodulin-Calcineurin** 负责去磷酸化激活 **NFAT**；**RAS-ERK（合成 FOS）+ RAC-JNK（磷酸化 JUN）** 负责拼装 **AP-1**；**DAG-PKC$\theta$-CBM-IKK** 负责降解 I$\kappa$B 释放 **NF-$\kappa$B（p50/p65）**。三者在 *IL2* 启动子约 300 bp 的增强子区协同占位，缺一不可。

![[Extra_Ch07_02_TCR_Four_Downstream_Branches.webp|680]]
> **🖼️ 拓展图解看图要点**：重点对照查看 PLC$\gamma$1 裂解 PIP$_2$ 后的 IP$_3$/DAG 双分支（含 STIM1-ORAI1 CRAC 通道两阶段钙内流与 CBM-IKK 泛素化细节）、RasGRP/SOS 与 VAV-RAC 双 MAPK 轴，以及 CD28 驱动的 PI3K-PDK1-AKT-mTOR 第四分支，构建完整的四维信号网络。

### 2.6 转录协同、miRNA 翻译后调控与协同刺激受体家族

- **增强体（Enhanceosome）的“与门”逻辑**：以经典增殖细胞因子基因 *IL2* 为例，其 5' 上游约 **300 bp** 的启动子/增强子区密布 **NFAT、AP-1、NF-$\kappa$B** 等多个结合位点，**必须全部被占据**才能实现最大效率转录。这从分子层面解释了为何单一信号（例如仅有高钙激活 NFAT 而缺乏 AP-1，见于无 CD28 协同刺激时）非但不能激活 T 细胞，反而会诱导 NFAT 同二聚体启动**无能（Anergy）相关基因**（如 E3 连接酶基因）。
- **microRNA（miRNA）与 Argonaute 降解调控（Abbas 11e 精细机制）**：miRNA 是长度仅 21–22 bp 的非编码小 RNA——核内初级转录本经核酸内切酶 **Drosha** 切割为茎环状 pre-miRNA 导出至胞质，再经 **Dicer** 切割为成熟双链 miRNA，其引导链与 **Argonaute** 蛋白组装成 **RISC（RNA 诱导沉默复合体）**，以 6–8 bp 的“种子序列（Seed Sequence）”配对靶 mRNA（不完全配对抑制翻译，完全配对引导 mRNA 降解）。当 T 细胞受抗原活化后，**绝大多数 miRNA 表达全局下调，且 Argonaute 蛋白发生泛素化降解**，从而一键解除对大量细胞周期推进蛋白的翻译抑制，为快速克隆扩增扫清障碍。
- **协同刺激受体两大家族**：
  1. **CD28 家族**：经典代表 **CD28** 识别成熟 APC 上由病原体危险信号诱导的 **B7-1（CD80）/ B7-2（CD86）**，提供不可或缺的“**第二信号**”（强力激活 PI3K-AKT、增强 NF-$\kappa$B、稳定 *IL2* mRNA、抑制 CBL-b）；另一重要活化成员 **ICOS（诱导性协同刺激分子）**主要在活化 T 细胞表达，对生发中心 **Tfh（滤泡辅助性 T 细胞）** 分化与 T-B 协作至关重要。
  2. **CD2 / SLAM 家族**：**CD2** 在人类 T 细胞兼具细胞黏附与信号转导功能；其亚家族 **SLAM（信号淋巴细胞活化分子）家族**（含 2 个胞外 Ig 域和长胞质尾，如 **SLAM** 与表达于 NK/CD8$^+$ T/$\gamma\delta$ T 细胞的 **2B4**）介导同嗜性（Homophilic）或配体结合，胞质尾携带 **ITSM 基序**。在适配器 **SAP** 存在时，ITSM-SAP 桥联招募 Src 激酶 **FYN** 传递强烈协同活化信号；若编码 SAP 的 ***SH2D1A*** 基因突变，ITSM 反而切换结合抑制性磷酸酶 SHP-2，导致 **2B4/SLAM 活化彻底失效**，引发对 EBV 感染极度致命的 **X-连锁淋巴增生综合征（XLP）**。

```mermaid
graph TD
    A["TCRαβ 识别 pMHC + CD4/CD8 同步结合 MHC 恒定区"] --> B["免疫突触 cSMAC(15nm) 物理排挤 CD45<br/>LCK(Y505去磷酸化预备态) 磷酸化 CD3/ζ 共10个ITAM"]
    B --> C["ZAP-70 串联双SH2结合双pITAM<br/>被LCK磷酸化激活"]
    C --> D["ZAP-70 磷酸化 LAT & SLP-76<br/>液-液相分离(LLPS)组装信号体"]
    D --> E1["ITK(PH结合PIP3) 激活 PLCγ1<br/>水解 PIP2 → IP3 + DAG"]
    D --> E2["GRB2-SOS & DAG-RasGRP<br/>RAS-GDP → RAS-GTP"]
    D --> E3["SLP-76 招募 VAV<br/>RAC-GDP → RAC-GTP"]
    A2["CD28 结合 B7-1/B7-2 (信号2)"] --> E4["YMNM 招募 PI3K<br/>PIP2 → PIP3"]
    E1 --> F1["IP3 → ER释钙 → STIM1开ORAI1(CRAC)<br/>Ca2+/CaM → Calcineurin → NFAT入核"]
    E1 --> F2["DAG → PKCθ → CBM(CARMA1-BCL10-MALT1)<br/>TRAF6(K63-Ub NEMO)/TAK1 → IKKβ降解IκBα → NF-κB入核"]
    E2 --> F3["RAF → MEK1 → ERK → ELK → 诱导FOS合成"]
    E3 --> F4["JNK 磷酸化 JUN + p38 + 肌动蛋白重排"]
    F3 --> G["AP-1 (FOS/JUN 亮氨酸拉链) 入核"]
    F4 --> G
    E4 --> F5["PDK1/AKT → mTOR代谢重编程<br/>上调BCL-2/BCL-XL & 抑制CBL-b"]
    F1 --> H["核内增强体协同占位 (如 IL-2 300bp启动子)<br/>驱动增殖、分化与效应功能"]
    F2 --> H
    G --> H
```

---

## 3. B 细胞受体（BCR）复合体与补体协同放大机制

### 3.1 BCR 复合体结构：初始 mIgM/mIgD 与记忆 mIgG/mIgE 的分子跃升

B 细胞无需 MHC 呈递即可直接识别天然构象的蛋白质、多糖、脂质与核酸抗原，其信号引擎与 TCR 高度平行，但在细节上存在精妙分化：
- **初始成熟 B 细胞（Naive B Cells）**：表面共表达膜型 **mIgM** 与 **mIgD**。二者的重链跨膜区后仅拖着短短 **3 个氨基酸（赖氨酸-缬氨酸-赖氨酸，KVK）** 的胞质尾，完全无法传信。它们必须在内质网中与二硫键连接的非多态性异二聚体 **Ig$\alpha$（CD79a）/ Ig$\beta$（CD79b）** 非共价组装成 **BCR 复合体**，才能被运送至质膜表面。Ig$\alpha$ 与 Ig$\beta$ 胞质尾**各含 1 个 ITAM（整个 BCR 复合体共 2 个 ITAM）**，且静息状态下即非共价关联 Src 家族激酶 **LYN（主力）、FYN 与 BLK**。
- **类别转换记忆 B 细胞（Class-Switched Memory B Cells）的“涡轮增压器”**：经历类别转换后表达 **mIgG** 或 **mIgE** 的记忆 B 细胞依然与 Ig$\alpha$/Ig$\beta$ 偶联，但 mIgG 与 mIgE 自身拥有**显著延长的胞质尾**，其中包含一段高度保守的 **Ig 尾酪氨酸基序（Ig Tail Tyrosine motif, ITT，序列 `D/E-Y-R-N-M`）**。该基序在序列与功能上酷似 T 细胞 CD28 的 `YMNM` 基序——抗原交联后，ITT 酪氨酸迅速被磷酸化并直接招募 **GRB2**，大幅放大 **ERK 活化与 Ca$^{2+}$ 内流**！这正是记忆 B 细胞在二次免疫应答中反应速度远快于初始 B 细胞、且能以极低抗原剂量迅速分化为浆细胞的分子秘密。

### 3.2 BCR 近端与下游同源信号级联

BCR 信号的启动典型依赖**多价抗原（Multivalent Antigen）**（如细菌荚膜多糖、病毒衣壳重复表位或被滤泡树突状细胞捕获的抗原阵列）同时交联多个膜型 Ig（注：单价抗原虽可产生微弱信号，但通常必须借助 CD4$^+$ 辅助性 T 细胞的 CD40L 与细胞因子信号方可实现完全活化）：
1. **脂筏簇集与 ITAM 磷酸化**：多价交联促使 BCR 复合体迅速迁入质膜**脂筏**，拉近 Ig$\alpha$/Ig$\beta$ 携带的 **LYN / FYN / BLK** 激酶，相互激活并磷酸化 Ig$\alpha$/Ig$\beta$ 胞质尾的 ITAM 双酪氨酸。
2. **SYK 停靠激活**：含串联双 SH2 域的 **SYK**（对应 T 细胞的 ZAP-70）精准停靠双磷酸化 ITAM，经构象变化及 LYN 磷酸化而全面激活。
3. **BLNK（SLP-65）信号体搭建**：活化的 SYK 磷酸化 B 细胞核心胞质适配蛋白 **BLNK（B-cell Linker，亦称 SLP-65**，在功能上相当于 T 细胞 LAT + SLP-76 的“二合一”版本）。磷酸化的 BLNK 借助 SH2/PTB 域招募三大下游执行组件：
   - **BTK 与 PLC$\gamma$2 轴**：Tec 家族激酶 **BTK（Bruton 酪氨酸激酶）** 凭借 N 端 **PH 域**结合膜脂 **PIP$_3$**，并被 **LYN 与 SYK** 协同磷酸化激活；活化的 BTK 在 BLNK 支架上磷酸化激活 B 细胞主力磷脂酶 **PLC$\gamma$2**（T 细胞为 PLC$\gamma$1）。PLC$\gamma$2 水解 PIP$_2$ 产生 **IP$_3$**（经 ER 释钙与 CRAC 内流激活 **Calcineurin $\to$ NFAT**）与 **DAG**（激活 B 细胞主力 **PKC-$\beta$** $\to$ CBM 复合体 $\to$ IKK $\to$ 经典 **NF-$\kappa$B**）。
   - **RAS/RAC – MAPK – AP-1 轴**：BLNK 招募 **GRB2-SOS** 激活 **RAS $\to$ ERK $\to$ FOS**，招募 **VAV** 激活 **RAC $\to$ JNK $\to$ JUNB**，同时诱导原癌基因转录因子 **MYC** 驱动细胞周期。
   - **PI3K – PIP$_3$ – AKT 轴**：经由 CD19 或适配蛋白招募 PI3K，持续供应 PIP$_3$ 以锚定 BTK/PLC$\gamma$2，并通过 PDK1-AKT 保障活化 B 细胞存活与代谢扩增。

![[Abbas11e_Fig_7.18.webp|600]]
> **🖼️ Fig. 7.18 看图要点**：将本图与 T 细胞的 Fig. 7.11/7.16 并列对照——BCR 与 TCR 共享完全一致的“逻辑电路拓扑”，仅发生细胞系特异性的同源元件替换：**LCK $\to$ LYN/FYN/BLK**、**ZAP-70 $\to$ SYK**、**LAT+SLP-76 $\to$ BLNK(SLP-65)**、**ITK $\to$ BTK**、**PLC$\gamma$1 $\to$ PLC$\gamma$2**、**PKC-$\theta$ $\to$ PKC-$\beta$**，最终在核内同样汇合于 **NF-$\kappa$B、AP-1、NFAT 与 MYC**。

### 3.3 补体受体 CR2（CD21）/CD19/CD81 协同放大与 B 细胞固有受体

在真实感染早期，微生物抗原浓度往往极低，单靠 BCR 交联难以跨过活化阈值。免疫系统为此设计了连接**固有免疫（补体系统）与适应性体液免疫**的经典桥梁——**B 细胞辅助受体复合体（CR2 / CD19 / CD81）**：
1. **补体 C3d 共价“贴标”**：微生物表面或早期抗体-抗原复合物通过旁路、凝集素或经典途径激活补体 **C3**，裂解生成的 **C3b** 共价结合于微生物表面，随后被进一步酶切降解为持久附着的片段 **C3d**。
2. **双受体桥联（Co-ligation）**：成熟 B 细胞表面表达由 **CR2（2 型补体受体，即 CD21）**、**CD19** 和四次跨膜蛋白 **CD81（亦称 TAPA1）** 组成的辅助受体复合体。当 BCR 识别微生物抗原表位、同时 **CR2（CD21）** 结合同一抗原上附着的 **C3d** 时，辅助受体复合体被物理拖拽至 BCR 紧邻处。
3. **CD19 强力招募 PI3K**：BCR 偶联的 **LYN** 迅速磷酸化 **CD19** 漫长胞质尾上的多个酪氨酸基序（含 `YxxM`），爆发式招募并激活 **PI3K**（及 VAV）。局部 **PIP$_3$** 浓度激增，成倍提高 **BTK** 与 **PLC$\gamma$2**（以及 AKT）的质膜募集与活化效率，最终将 B 细胞对该抗原的活化敏感度提高 **1,000–10,000 倍**！
4. **B 细胞 Toll 样受体（TLRs）的协同信号与种属差异**：除补体外，B 细胞自身表达多种固有免疫 **TLR**（可识别细菌鞭毛蛋白、微生物 DNA/RNA 核酸等），为 B 细胞提供独立于 T 细胞的固有共刺激。==**重要种属边界（Abbas 11e 特别提示）**：在啮齿类动物（小鼠）中，革兰氏阴性菌脂多糖（LPS，TLR4 配体）可直接作为多克隆丝裂原强烈激活 B 细胞；但**人类 B 细胞不表达高水平 TLR4，因此 LPS 不能直接激活人类 B 细胞**==。

![[Extra_Ch07_03_BCR_Signaling_CR2_Amplification.webp|680]]
> **🖼️ 拓展图解看图要点**：重点追踪图中左侧 BCR（mIg + Ig$\alpha$/Ig$\beta$）与右侧 **CR2(CD21)-CD19-CD81** 如何被“抗原-C3d 复合物”同时桥联，看清 LYN 磷酸化 CD19 胞质尾触发 **PI3K $\to$ PIP$_3$ $\to$ BTK/PLC$\gamma$2** 的千倍级放大闭环，同时留意图中标注的 BTK 抑制剂（Ibrutinib）精准阻断位点。

---

## 4. 免疫受体信号的衰减、抑制性受体与泛素化调控

免疫应答必须做到“收放自如”：一旦病原体清除或面临自身组织抗原，若缺乏迅速而彻底的信号衰减机制，持续的激酶瀑布将直接诱发自身免疫病、淋巴增殖肿瘤或致命性细胞因子风暴。Abbas 第 11 版将信号衰减归结为两大生化支柱：**抑制性受体（及其招募的磷酸酶）**与**泛素化介导的蛋白降解**。

### 4.1 ITIM/ITSM 抑制性受体与磷酸酶刹车网络

绝大多数免疫抑制性受体（包括 NK 细胞、B 细胞、T 细胞及髓系细胞）遵循同一优雅的负反馈设计——**“借力打力”**：当抑制性受体与活化性受体共同聚集时，原本用于激活信号的 **Src 家族激酶**会顺手磷酸化抑制性受体胞质尾的 **ITIM（或 ITSM）**，从而招募含 SH2 域的抑制性磷酸酶，将整个活化微域内的磷酸化信号一扫而空：

- **两类截然不同的抑制性磷酸酶**：
  1. **蛋白酪氨酸磷酸酶 SHP-1 与 SHP-2**：直接切除蛋白质底物（如 CD3/$\zeta$ ITAM、ZAP-70、SYK、CD28、LAT、VAV）上的酪氨酸磷酸基团（pTyr），从蛋白层面对抗 PTK。
  2. **肌醇 5'-脂质磷酸酶 SHIP1（SH2-containing Inositol Phosphatase）**：**不作用于蛋白质**，而是专一水解质膜内叶的脂质第二信使 **PIP$_3$**（切除 5' 位磷酸生成 PI(3,4)P$_2$），彻底拮抗 **PI3K**，使依赖 PH 域停靠的 **BTK、ITK、PLC$\gamma$ 与 AKT** 无法锚定于质膜！

- **各免疫细胞代表性抑制受体精解**：
  - **B 细胞与髓系细胞——Fc$\gamma$RIIB（CD32B）与抗体负反馈**：Fc$\gamma$RIIB 胞外 Ig 域识别游离或抗原结合的 **IgG 免疫复合物**。当体液免疫后期产生足量 IgG 时，IgG-抗原免疫复合物同时交联 BCR（识别抗原）与 **Fc$\gamma$RIIB**（识别 IgG Fc 段）。LYN 磷酸化 Fc$\gamma$RIIB 的 **ITIM**，专一招募 **SHIP1** 水解 PIP$_3$，迅速熄灭 BTK 与 AKT 信号，阻止更多 B 细胞被同一抗原过度激活（经典“抗体负反馈抑制”，详见第 12 章）。
  - **B 细胞——CD22（Siglec-2）**：胞外域识别广泛分布于哺乳动物自身细胞表面的**唾液酸（Sialic Acid）**修饰糖链，胞质尾含多个 **ITIM**，磷酸化后招募 **SHP-1** 提高 B 细胞活化阈值，防止对自身抗原产生误反应。
  - **T 细胞共抑制受体（Coinhibitors）——PD-1 vs CTLA-4**：
    - **PD-1（程序性死亡蛋白-1，CD279）**：识别 APC、外周组织细胞或肿瘤细胞表面的 **PD-L1 / PD-L2**。胞质尾同时含 **ITIM 与 ITSM**，其中磷酸化的 **ITSM** 强力招募 **SHP-2**，优先去磷酸化 **CD28 协同刺激受体**以及 TCR/ZAP-70 近端元件，直接导致效应 T 细胞功能耗竭（Exhaustion）。
    - **CTLA-4（CD152）**：虽同属 CD28 家族共抑制受体，但 Abbas 11e 明确指出其主要机制**并非传递经典 ITIM 磷酸酶抑制信号**，而是凭借比 CD28 **高出数十倍的亲和力**竞争性抢夺 APC 表面的 **B7-1/B7-2**，并通过**跨细胞内吞（Trans-endocytosis）**将 B7 分子直接从 APC 膜上剥离吞噬，从源头剥夺 CD28 的配体（详见第 9 章）。
  - **NK 细胞——KIR 与 CD94/NKG2A**：**KIR（杀伤细胞免疫球蛋白样受体）**识别正常有核细胞表面的经典 **HLA-I** 分子，**CD94/NKG2A** 异二聚体识别非经典 **HLA-E** 分子（NKG2A 链含 ITIM），二者均通过招募 **SHP-1/SHP-2** 抑制 NK 细胞杀伤活性，落实“**自我缺失（Missing-Self）**”监视原则。

### 4.2 泛素化降解刹车与 CBL-b 主导的 T 细胞无能

在免疫突触 cSMAC 后期以及缺乏协同刺激的耐受场景中，E3 泛素连接酶扮演了不可替代的“物理清除器”角色：
- **CBL-b 的单泛素化降解机制**：**CBL-b**（以及同功能 E3 连接酶 **ITCH**、GRAIL）是终止 T 细胞应答的原型 E3 连接酶。当 T 细胞持续受刺激或在无 CD28 协同刺激下仅接收 TCR 信号（信号 1）时，CBL-b 被招募至 TCR 复合体与活化激酶旁，催化 **CD3、ZAP-70、PLC$\gamma$1** 等核心信号元件发生**单泛素化（Monoubiquitination）**，驱动其从 cSMAC 内吞并送入**溶酶体**彻底水解，从而迅速降低细胞表面 TCR 密度并切断信号传递。
- **CD28 对 CBL-b 的拮抗与经典敲除实验**：正常免疫应答中，**CD28 协同刺激信号**（经 PI3K-AKT 等途径）直接抑制并促进 CBL-b 降解，解除这层刹车。在经典的 ***Cbl-b* 基因敲除小鼠**实验中，T 细胞即便完全没有 CD28 协同刺激也能响应抗原、大量分泌 IL-2 并自发诱发严重全身性自身免疫病。这雄辩地证明：**外周 T 细胞无能（Anergy）并非被动“没启动”，而是由耐受性自身抗原主动诱导 CBL-b 等 E3 连接酶拆毁信号机器的主动沉默过程**！

![[Deep_Ch07_02_ITIM_Inhibitory_Signaling_SHP_SHIP_FcRIIB.webp|700]]
> **🖼️ 深度机制图看图要点**：一图彻底理清免疫信号衰减的三套底层逻辑——**A 栏**看清 B 细胞 Fc$\gamma$RIIB 借 **SHIP1** 水解膜脂 PIP$_3\to$PIP$_2$（脂质刹车，截断 BTK/AKT）；**B 栏**对比 T 细胞 PD-1（ITSM-SHP-2 蛋白去磷酸化）、NK 细胞 KIR（ITIM-SHP-1）与 CTLA-4（高亲和力竞争 B7）；**C 栏**区分泛素化三态密码——CBL-b 单泛素化走溶酶体降解（致无能）、K48 多聚泛素化走 26S 蛋白酶体降解（如 I$\kappa$B$\alpha$）、K63 多聚泛素化充当非降解支架（TRAF6-NEMO 激活 IKK）。

---

## 5. 细胞因子受体六大家族、JAK-STAT、NF-$\kappa$B 与 TGF-$\beta$ 通路

细胞因子（Cytokines）是免疫细胞间远程或近距通讯的分泌型信使。绝大多数细胞因子受体由配体诱导二聚化/寡聚化以拉近胞质非受体激酶（唯独 **TNF 受体家族以预组装三聚体形式存在**，结合三聚体配体后经构象变化启动信号）。

### 5.1 细胞因子受体六大家族（与 TGF-$\beta$ 受体）结构全景

依据胞外结合域的保守结构特征与胞内共享信号机制，Abbas 第 11 版将细胞因子受体划分为以下六大类（外加独立成节的 **TGF-$\beta$ 受体家族**）：

1. **I 型细胞因子受体（造血素受体家族，Hematopoietin Receptor Family）**：配体均为四 $\alpha$-螺旋束蛋白。受体胞外区具有一对保守半胱氨酸（形成二硫键）及近膜区特征性 **WSXWS 基序（色氨酸-丝氨酸-任意氨基酸-色氨酸-丝氨酸）**，通常由决定配体特异性的独特 $\alpha$ 链与跨家族**共享信号链**组装成二聚体或三聚体，全部走 **JAK-STAT 通路**。三大核心共享链亚家族包括：
   - **共享 $\gamma$ 链（$\gamma_c$ / CD132）亚家族**：包括 **IL-2、IL-4、IL-7、IL-9、IL-15、IL-21** 受体（其中 IL-2R 与 IL-15R 还共同共享 $\beta$ 链 **CD122**）。该亚家族全部依赖偶联于 $\gamma_c$ 链的 **JAK3**。
   - **共享 gp130 亚家族**：包括 **IL-6、IL-11、IL-27、LIF、CNTF、抑瘤素 M（Oncostatin-M）** 受体，主要经 **JAK2 激活 STAT3**。
   - **共享 $\beta$ 链（$\beta_c$ / CD131）亚家族**：包括 **GM-CSF、IL-3、IL-5** 受体，主导髓系与嗜酸性粒细胞造血活化。
   - 其他成员还包括 IL-12、IL-13、IL-23、TSLP、G-CSF 等受体。
2. **II 型细胞因子受体（干扰素受体家族）**：配体包括 **I 型干扰素（IFN-$\alpha$/$\beta$）、II 型干扰素（IFN-$\gamma$）、III 型干扰素（IFN-$\lambda$）** 以及 **IL-10、IL-20、IL-22、IL-24、IL-26**。胞外域同样含保守半胱氨酸，但**不含 WSXWS 基序**，全部走 **JAK-STAT 通路**。
3. **TNF 受体超家族（TNFR Superfamily）**：配体既含分泌型（**TNF、淋巴毒素 LT-$\alpha$/$\beta$**），也含膜结合型（**FASL、CD40L、4-1BBL、OX40L、BAFF、APRIL**），配体与受体均为**预组装三聚体**，受体胞外具富含半胱氨酸的重复结构域（CRDs）。胞质区无激酶活性，按胞质适配模块分为两支：
   - **TRAF 结合型（CD40、BAFFR、LT$\beta$R、TNFR2）**：直接招募 E3 泛素连接酶 **TRAF**，激活 **NF-$\kappa$B 与 MAPK**（促进存活、炎症与淋巴器官发育）。
   - **死亡结构域型（Death Domain, DD；典型代表 TNFR1、FAS/CD95）**：**TNFR1** 结合三聚体 TNF 后招募适配器 **TRADD**，后者站在生死十字路口——招募 **TRAF2/5 与 RIP1 激酶** 时激活 **NF-$\kappa$B 与 JNK/AP-1**（促炎与存活）；在特定条件下转而招募 **FADD 与 Caspase-8** 则触发**细胞凋亡**！
4. **IL-1 受体家族**：配体涵盖 **IL-1$\alpha$、IL-1$\beta$、IL-18、IL-33、IL-36**。受体胞外含 Ig 样域，胞质尾携带与 Toll 样受体共享的 **TIR 结构域（Toll/IL-1 Receptor domain）**。配体诱导二聚化后招募 **MyD88** 等 TIR 适配器 $\to$ **IRAK** 激酶家族 $\to$ **TRAF6** $\to$ 激活经典 **NF-$\kappa$B** 与 MAPK（TLR 通路还经 TRIF 激活 IRF3/IRF7 诱导 I 型干扰素）。该家族拥有独特的**分泌型竞争性受体拮抗剂**：**IL-1RA** 与 **IL-36RA** 可占据受体却不触发信号，天然制动过度炎症。
5. **IL-17 受体家族（Abbas 11e 完整展开）**：配体为 **IL-17A–F**（其中 IL-17A/F 强力驱动中性粒细胞炎症与自身免疫，**IL-17E 即 IL-25** 驱动 Th2 应答）。受体为至少包含一条 **IL-17RA** 链的预组装寡聚体（IL-17A/F 结合 **IL-17RA/IL-17RC**；IL-17E 结合 **IL-17RA/IL-17RB**）。胞外含两个 III 型纤连蛋白域，胞质尾含与 TIR 部分同源的 **SEFIR 基序**，招募同样携带 SEFIR 域的适配器 **ACT1** $\to$ 激活 **TRAF6** $\to$ 驱动 **NF-$\kappa$B、ERK 与 C/EBP** 转录因子。
6. **趋化因子受体家族**：七次跨膜 **GPCR**，偶联异源三聚体 G 蛋白（主要为 $G\alpha_i$），驱动整合素由内而外（Inside-out）构象激活与定向趋化迁移（详见第 3 章）。

### 5.2 JAK-STAT 信号级联与三级负反馈刹车

I 型与 II 型细胞因子受体虽然种类繁多，却共同依赖仅由 **4 种 Janus 激酶（JAK1、JAK2、JAK3、TYK2）** 与 **7 种 STAT 转录因子（STAT1、STAT2、STAT3、STAT4、STAT5a、STAT5b、STAT6）** 构成的极简高效直通车（从质膜一步直达细胞核，无须冗长中间级联）：

1. **受体二聚化与 JAK 反式磷酸化**：静息时，失活的 JAK 非共价结合于受体胞质尾近膜区。细胞因子结合使两条受体链拉近，相对的 JAK 相互**反式磷酸化（Trans-phosphorylation）**而激活。
2. **受体尾磷酸化与 STAT 特异性停靠**：活化的 JAK 磷酸化受体胞质尾上的特定酪氨酸残基，制造出供胞质单体 **STAT** 结合的停靠位点。不同细胞因子受体胞质尾的侧翼序列各异，决定了只能招募特定 **SH2 域**的 STAT（例如 IL-6 招募 STAT3、IL-4 招募 STAT6、IL-12 招募 STAT4、IFN-$\gamma$ 招募 STAT1），再叠加异源受体链组合不同 JAK 及 STAT 异源二聚化，以“4×7”的有限元件编码出极其丰富的**组合特异性（Combinatorial Diversity）**。
3. **STAT 磷酸化、互锁二聚化与入核转录**：停靠于受体上的 STAT 被邻近 JAK 磷酸化其 C 端酪氨酸；随后两个磷酸化 STAT 单体通过“**你用 SH2 抓我的 pTyr、我用 SH2 抓你的 pTyr**”形成稳定同源或异源二聚体，脱离受体直接入核结合靶基因启动子。
4. **JAK3 的独特免疫特异性与非 STAT 旁路**：**JAK3 是唯一并非全身广泛表达的 JAK**——它几乎专一表达于免疫细胞，且仅被含 **$\gamma_c$ 链**的 I 型细胞因子受体激活。此外，细胞因子受体磷酸化尾还可招募非 STAT 通路，例如 **IL-2R$\beta$ 链**可同步激活 **RAS-MAPK** 与 **PI3K-AKT-mTOR** 通路驱动 T 细胞强力增殖（mTOR 可被临床免疫抑制剂**雷帕霉素 Rapamycin** 精准阻断）。

**JAK-STAT 通路的三级精密负反馈刹车**：
- **第一级（胞质磷酸酶即时去磷酸化）**：**SHP-1** 与 **SHP-2** 直接切除 JAK 与受体尾的酪氨酸磷酸，瞬间熄灭激酶活性。
- **第二级（SOCS 家族诱导性泛素化降解）**：细胞因子与 TLR 信号会反向转录诱导 **SOCS（Suppressors of Cytokine Signaling，细胞因子信号抑制因子）**。SOCS 既能直接结合 JAK 催化位点抑制其活性，更作为**多亚基 E3 泛素连接酶复合体的适配器**，给活化的 JAK 与 STAT 贴上泛素标签，送往**蛋白酶体彻底降解**，构成经典的延时负反馈闭环。
- **第三级（核内 PIAS 阻断 DNA 结合）**：**PIAS（Protein Inhibitors of Activated STAT）** 在核内结合已磷酸化的 STAT 二聚体，物理阻断其与靶基因 DNA 的结合（PIAS 亦能抑制 NF-$\kappa$B 与 SMAD 转录因子）。

![[Deep_Ch07_01_JAK_STAT_and_Cytokine_Receptor_Families.webp|700]]
> **🖼️ 深度机制图看图要点**：左半图将六大细胞因子受体（I 型 WSXWS、II 型无 WSXWS、TNFR 三聚体、IL-1R/TIR、IL-17R/SEFIR-ACT1、TGF-$\beta$R 丝/苏氨酸激酶）的跨膜构型与下游入口一网打尽；右半图完整呈现 **JAK-STAT 六步直通车** 与 **SHP-1/2、SOCS（泛素化降解）、PIAS（核内阻断）** 三级负反馈刹车及临床 **JAK 抑制剂** 作用靶点。

### 5.3 经典 vs 非经典 NF-$\kappa$B 双途径

**NF-$\kappa$B** 是贯穿固有免疫、适应性免疫、炎症、淋巴细胞存活与次级淋巴器官发育的总控转录因子家族。哺乳动物共含 **5 个 NF-$\kappa$B 成员**，均携带负责 DNA 结合与二聚化的 **REL 同源结构域（RHD）**，但分为两类：
- **带转录激活域（3 个）**：**p65（RelA）、RelB、c-Rel**；
- **缺乏转录激活域（2 个）**：**NF-$\kappa$B1（p50，由前体 p105 加工）** 与 **NF-$\kappa$B2（p52，由前体 p100 加工）**。正因 p50 与 p52 缺乏激活域，它们必须分别与 RelA/c-Rel 或 RelB 组成**异二聚体**方可启动转录（p50/p50 同二聚体反而起转录抑制作用）。

两条 NF-$\kappa$B 激活途径在触发受体、激酶复合体、泛素化逻辑与生理功能上泾渭分明：
1. **经典途径（Canonical Pathway）——快速炎症与淋巴细胞活化**：
   - **上游入口**：**TCR/BCR**（经 PKC$\theta$/$\beta \to$ CBM $\to$ **TRAF6**）、**TLR / IL-1R / IL-17R**（经 **TRAF6**）、**TNFR1 / CD40**（经 **TRAF2/3/5**）。
   - **双泛素接力机制**：① **K63 非降解支架**：TRAF E3 连接酶给三聚体 IKK 复合体（**IKK$\alpha$ / IKK$\beta$ / NEMO[IKK$\gamma$]**）中的非催化调节亚基 **NEMO** 挂上 **K63 多聚泛素链**，并激活上游激酶 **TAK1**；TAK1 磷酸化激活 **IKK$\beta$**；② **K48 降解销毁**：活性 IKK$\beta$ 磷酸化结合于 p50/RelA 上的抑制蛋白 **I$\kappa$B$\alpha$** 的两个丝氨酸位点，触发其 **K48 多聚泛素化与 26S 蛋白酶体完全降解**，释放 **p50/RelA（p65）** 或 **p50/c-Rel** 迅速入核。
2. **非经典途径（Noncanonical Pathway）——B 细胞长期存活与淋巴器官发生**：
   - **上游入口**：仅由少数 TNFR 家族成员触发，最典型为 **BAFFR**（维持成熟 B 细胞存活）、**LT$\beta$R（淋巴毒素 $\beta$ 受体**，驱动淋巴结与脾脏等次级淋巴器官发育）及 **CD40**。
   - **p100 部分加工机制**：受体招募 TRAF 解除对激酶 **NIK（NF-$\kappa$B 诱导激酶）** 的抑制 $\to$ 稳定的 NIK 磷酸化激活由 **IKK$\alpha$ 同二聚体**组成的激酶复合体（**不依赖 IKK$\beta$ 与 NEMO**）$\to$ IKK$\alpha$ 磷酸化与 RelB 结合的前体蛋白 **p100** $\to$ 触发 p100 泛素化并在蛋白酶体中进行**部分水解切除 C 端抑制域**，生成成熟 **p52** $\to$ **p52/RelB** 异二聚体入核启动淋巴器官稳态与 B 细胞存活基因。

![[Abbas11e_Fig_7.25.webp|600]]
> **🖼️ Fig. 7.25 看图要点**：左右对照死磕两条 NF-$\kappa$B 路径的分子分野——左栏经典途径靠 **K63 泛素化 NEMO + TAK1 + IKK$\beta$** 实现对 **I$\kappa$B$\alpha$ 的 K48 彻底降解**（释放 p50/RelA）；右栏非经典途径靠 **NIK + IKK$\alpha$ 同二聚体**实现对 **p100 的部分酶切加工**（释放 p52/RelB）。

### 5.4 TGF-$\beta$ 机械激活与 SMAD 信号通路

**转化生长因子-$\beta$1（TGF-$\beta$1）**是免疫耐受与黏膜免疫的核心调控因子，主导外周调节性 T 细胞（**pTreg**，诱导 **FoxP3**）、Th17 分化（联合 IL-6）以及 B 细胞 **IgA 类别转换**。其激活与传信方式在细胞因子中独树一帜：
1. **潜伏复合体与整合素机械牵拉激活**：新合成的 TGF-$\beta$ 在高尔基体中被切割为 C 端活性二聚体与 N 端前导域二聚体——**潜伏相关肽（LAP, Latency-Associated Peptide）**，二者依然紧密结合并在分泌后借二硫键共价锚定于细胞外基质（ECM），构成无活性的**潜伏复合体（Latent Complex）**。临近细胞表面的 **$\alpha_V$ 整合素（$\alpha_V$ Integrins）** 结合 LAP 后施加**物理机械拉力**，硬生生掰开潜伏复合体释放出自由活性 TGF-$\beta$ 二聚体。
2. **受体丝/苏氨酸激酶级联与 SMAD 入核**：活性 TGF-$\beta$ 二聚体结合细胞表面的 **TGF$\beta$RII 二聚体**（自带胞质丝/苏氨酸激酶域）$\to$ 激活的 TGF$\beta$RII 招募并磷酸化激活 **TGF$\beta$RI 二聚体**（亦为丝/苏氨酸激酶）$\to$ TGF$\beta$RI 磷酸化胞质中的受体调节型 **R-SMAD（SMAD2 或 SMAD3）** $\to$ 磷酸化 R-SMAD 与通用伴侣 **Co-SMAD（SMAD4）** 结合成异源复合物入核，依细胞微环境精准启动 *FOXP3* 或 *IgA* 转换转录程序。

```mermaid
graph LR
    subgraph S1["JAK-STAT 直通车与三级刹车"]
        C1["I型(WSXWS: γc/gp130/βc) / II型细胞因子受体"] --> J1["受体二聚化 → JAK1/2/3/TYK2 反式磷酸化"]
        J1 --> J2["磷酸化受体尾 → STAT(SH2)停靠并被JAK磷酸化"]
        J2 --> J3["pSTAT 互锁二聚体入核 → 靶基因转录"]
        B1["刹车1: SHP-1/SHP-2 去磷酸化"] -.->|抑制| J1
        B2["刹车2: SOCS 招募E3蛋白酶体降解"] -.->|降解| J2
        B3["刹车3: PIAS 阻断核内DNA结合"] -.->|阻断| J3
    end
    subgraph S2["NF-κB 经典 vs 非经典双分流"]
        N1["TCR/BCR(CBM) · TLR/IL-1R/IL-17R · TNFR1"] --> N2["TRAF6/2 → K63-Ub NEMO + TAK1 → IKKβ"]
        N2 --> N3["磷酸化 IκBα → K48-Ub 蛋白酶体完全降解"]
        N3 --> N4["p50 / RelA(p65) 入核 (快速炎症/活化)"]
        M1["BAFFR · LTβR · CD40"] --> M2["TRAF → 稳定并激活 NIK → IKKα 同二聚体"]
        M2 --> M3["磷酸化 p100 → 蛋白酶体部分加工切除C端"]
        M3 --> M4["p52 / RelB 入核 (B细胞存活/淋巴器官发育)"]
    end
```

---

## 6. 免疫系统中的细胞凋亡（Apoptosis）与淋巴细胞命运抉择

### 6.1 三种程序性细胞死亡与“免疫静默”清除

免疫系统存在三种主要程序性细胞死亡方式：
- **细胞凋亡（Apoptosis）**：**非炎性、“免疫静默（Immunologically Silent）”**的程序性死亡。细胞核与胞质浓缩，染色质被核酸内切酶切割成核小体大小的规律片段，细胞膜保持完整并打包成膜包裹的**凋亡小体（Apoptotic Bodies）**；质膜内叶的**磷脂酰丝氨酸（Phosphatidylserine, PS）**外翻至外表面充当“吃我（Eat-me）”信号，被吞噬细胞迅速吞噬清除——这一过程称为**胞葬作用（Efferocytosis）**，不仅不引发炎症，反而诱导巨噬细胞分泌抗炎介质（如 TGF-$\beta$、IL-10）。
- **细胞焦亡（Pyroptosis，第 4 章）**与 **坏死性凋亡（Necroptosis）**：均为**裂解性、促炎性**程序性死亡（焦亡由人 Caspase-1/4/5 或鼠 Caspase-1/11 驱动），细胞肿胀破裂释放炎性介质与微生物抗原以协助清除胞内病原体。

### 6.2 凋亡的两大生化通路与跨通路放大

凋亡由一类活性中心含半胱氨酸、专一在天冬氨酸后切割底物的蛋白酶家族——**Caspases（半胱天冬酶）**执行，分为始动者（Initiator，如 Caspase-8、Caspase-9）与效应/执行者（Executioner，如 Caspase-3、Caspase-7）：

1. **线粒体（内源性）通路（Mitochondrial / Intrinsic Pathway）**：
   - **触发条件**：缺乏生长因子/存活细胞因子（如免疫应答后期 IL-2/IL-7 撤退）、DNA 损伤、蛋白错误折叠，或未成熟淋巴细胞遭受高亲和力自身抗原强烈刺激。
   - **BCL-2 家族三方博弈**：胞内应激激活促凋亡 **BH3-only 感受器蛋白**（淋巴细胞中最核心为 **BIM**，DNA 损伤时为 **PUMA**）；BIM 一方面拮抗抗凋亡调节蛋白 **BCL-2、BCL-X$_L$**，另一方面直接激活促凋亡效应蛋白 **BAX 与 BAK**。活化的 BAX/BAK 寡聚化并插入线粒体外膜打孔（MOMP），导致膜间隙的**细胞色素 c（Cytochrome c）**大量泄漏入胞质。
   - **凋亡小体级联**：细胞色素 c 结合胞质适配器 **APAF-1**，促使其寡聚组装成轮状**凋亡小体（Apoptosome）**，招募并激活始动酶 **Caspase-9**，进而切割激活执行酶 **Caspase-3/7**。
2. **死亡受体（外源性）通路（Death Receptor / Extrinsic Pathway）**：
   - **触发条件**：反复受抗原刺激的成熟 T 细胞（尤其是 Th1 细胞）共表达死亡受体 **FAS（CD95）** 及其配体 **FASL**（属 TNF 家族），或生发中心未获正向选择的 B 细胞受 FASL 作用，以及 TNFR1 在特定条件下转向凋亡。
   - **DISC 组装与 tBID 跨通路放大**：FAS 三聚化后借胞质**死亡结构域（DD）**招募适配器 **FADD** 与 **Procaspase-8** 形成死亡诱导信号复合体（DISC），Procaspase-8 寡聚自切割生成活性 **Caspase-8**，直接切割激活 **Caspase-3**。此外，在多种细胞中，**Caspase-8 还能切割 BH3-only 蛋白 BID 生成截短型 tBID**，后者激活 BAX/BAK 借道线粒体通路将死亡信号成倍放大！

### 6.3 凋亡在免疫发育、收缩、记忆与耐受中的分工

- **阳性选择与记忆存活（高 BCL-2）**：胸腺/骨髓发育中成功组装功能性抗原受体的淋巴细胞，以及感染清除后转化为长期**记忆淋巴细胞**的群体，均依赖高表达 **BCL-2 / BCL-X$_L$** 锁死 BAX/BAK 以获得长寿。
- **阴性选择与外周无协同刺激清除（BIM 主导）**：中枢自身反应性未成熟淋巴细胞，以及外周在缺乏 CD28 协同刺激与生长因子时高亲和力识别自身抗原的成熟 T 细胞，均激活 **BIM** 经**线粒体通路**被清除。
- **免疫应答后收缩（Growth Factor Withdrawal）**：病原体清除后抗原与细胞因子骤降，绝大多数效应淋巴细胞因丧失存活信号、BCL-2 下降而经线粒体通路凋亡，使淋巴器官恢复稳态。
- **反复刺激的外周耐受（FAS-FASL AICD）**：持续存在的自身抗原反复刺激成熟 T 细胞，诱发 **FAS/FASL** 共表达并经**死亡受体通路**启动激活诱导细胞死亡（AICD）。基因敲除任一通路均会在小鼠中诱发系统性自身免疫病，双通路缺失则表型更为剧烈。
- **CTL 与 NK 细胞的靶细胞处决**：CTL/NK 通过免疫突触向靶细胞胞质注入丝氨酸蛋白酶**颗粒酶 B（Granzyme B）**——它与 Caspase 一样专一在天冬氨酸后切割，直接切割并激活靶细胞的 **Caspase-3**（及 BID），诱导干净利落的凋亡。

![[Custom_Ch07_TCR_BCR_Cytokine_Apoptosis_Map.webp|700]]
> **🖼️ 拓展机制图看图要点**：这张全景总图将全章四大板块（TCR 信号、BCR-CR2 信号、JAK-STAT/NF-$\kappa$B 细胞因子网络与内外源凋亡通路）无缝串联，复习时建议顺着图中标注的临床靶向药位点（环孢素/他克莫司、伊布替尼、JAK 抑制剂、雷帕霉素）逆推每条通路的关键节点。

---

## 7. 高频对比表格矩阵

### 表 7.1：TCR 与 BCR 抗原受体结构、特性及同源信号元件全对照表

| 对比维度 / 信号步骤 | T 细胞（TCR 复合体与通路） | B 细胞（BCR 复合体与通路） |
| :--- | :--- | :--- |
| **抗原识别链与域架构** | TCR $\alpha\beta$ 异二聚体（每链 1 V + 1 C 域，类似 Fab；6 个 CDR） | 膜型 Ig（重链 1 V + 3–4 C 域，轻链 1 V + 1 C 域；6 个 CDR） |
| **识别抗原形式与亲和力 ($K_d$)** | 加工后的 pMHC 复合物；低亲和力（$10^{-5}\text{–}10^{-7}\text{ M}$） | 天然构象完整抗原；高亲和力（$10^{-7}\text{–}10^{-11}\text{ M}$） |
| **活化后的受体演化** | **无**分泌型、**无**类别转换、**无**体细胞高频突变 | **有**分泌型抗体、**有**类别转换、**有**体细胞高频突变（亲和力成熟） |
| **ITAM 信号链（ITAM 总数）** | CD3$\gamma\varepsilon$、CD3$\delta\varepsilon$（各 1）+ $\zeta\zeta$（各 3）= **10 个 ITAM** | Ig$\alpha$（CD79a）/ Ig$\beta$（CD79b）（各 1）= **2 个 ITAM** |
| **受体胞质尾特殊基序** | TCR$\alpha\beta$ 仅 5–12 aa，无信号基序 | mIgM/mIgD 仅 3 aa（`KVK`）；**mIgG/mIgE 含 ITT 基序**放大记忆应答 |
| **辅助受体（Coreceptor）** | **CD4**（结合 MHC-II $\alpha_2/\beta_2$）/ **CD8**（结合 MHC-I $\alpha_3$） | **CR2（CD21，结合 C3d）/ CD19 / CD81**（放大敏感度 $10^3\text{–}10^4$ 倍） |
| **起始 Src 家族激酶** | **LCK**（主力，绑定 CD4/CD8）、FYN | **LYN**（主力）、FYN、BLK |
| **Syk 家族激酶（串联双 SH2）** | **ZAP-70** | **SYK** |
| **核心适配器信号体** | 跨膜 **LAT** + 胞质 **SLP-76**（由 GADS 桥联） | 胞质 **BLNK（SLP-65）**（功能合一） |
| **Tec 家族激酶（PH 域结合 PIP$_3$）** | **ITK** | **BTK**（突变致 XLA；靶向药伊布替尼） |
| **磷脂酶 C 亚型** | **PLC$\gamma$1** | **PLC$\gamma$2** |
| **激活 CBM 的 PKC 亚型** | **PKC-$\theta$**（富集于 cSMAC） | **PKC-$\beta$** |
| **代表性抑制性受体与机制** | **PD-1**（ITSM $\to$ SHP-2）、**CTLA-4**（竞争/清除 B7） | **Fc$\gamma$RIIB**（ITIM $\to$ SHIP1 降 PIP$_3$）、**CD22**（ITIM $\to$ SHP-1） |

### 表 7.2：ITAM、ITIM 与 ITSM 三大酪氨酸调控基序对比表

| 特征维度 | ITAM（活化基序） | ITIM（抑制基序） | ITSM（转换基序） |
| :--- | :--- | :--- | :--- |
| **保守氨基酸序列** | `YxxL/I-(x)6-8-YxxL/I` | `I/V/L-x-Y-x-x-L/V` | `T-x-Y-x-x-V/I` |
| **磷酸化需求** | **双酪氨酸均须磷酸化** | 单酪氨酸磷酸化 | 单酪氨酸磷酸化 |
| **典型招募分子** | **ZAP-70**（T）、**SYK**（B）（串联双 SH2） | **SHP-1 / SHP-2**（蛋白去磷酸化）或 **SHIP1**（PIP$_3$ 水解） | 无 SAP 时招募 **SHP-2**（抑制）；有 **SAP** 时桥联 **FYN**（活化） |
| **代表性免疫受体** | CD3$\gamma$/$\delta$/$\varepsilon$、$\zeta$ 链、Ig$\alpha$/Ig$\beta$、Fc$\varepsilon$RI | **Fc$\gamma$RIIB**、**CD22**、**KIR**、CD94/NKG2A、PD-1 | **PD-1**（抑制为主）、**SLAM / 2B4**（依赖 SAP 切换活化） |

### 表 7.3：细胞因子受体六大家族与 TGF-$\beta$ 受体核心对比表

| 受体家族 | 胞外结构特征 | 代表性配体 | 核心信号通路 | 关键特色与临床关联 |
| :--- | :--- | :--- | :--- | :--- |
| **I 型（造血素家族）** | 保守半胱氨酸 + **WSXWS 基序** | $\gamma_c$（IL-2/4/7/9/15/21）、gp130（IL-6/11/27）、$\beta_c$（GM-CSF/IL-3/5） | **JAK-STAT**（辅以 RAS/PI3K） | $\gamma_c$/JAK3 突变致 SCID；JAK2 激活突变致真红；JAK 抑制剂靶点 |
| **II 型（干扰素家族）** | 保守半胱氨酸、**无 WSXWS** | IFN-$\alpha$/$\beta$、IFN-$\gamma$、IFN-$\lambda$、IL-10/20/22 | **JAK-STAT** | 抗病毒状态（STAT1/2）与抗炎调节（IL-10-STAT3） |
| **TNF 受体超家族** | 预组装三聚体、富半胱氨酸域（CRD） | TNF、LT、FASL、CD40L、BAFF、APRIL | **TRAF $\to$ NF-$\kappa$B/MAPK** 或 **DD $\to$ Caspase-8** | 决定炎症/存活（TNFR1-TRADD-TRAF/RIP1）与凋亡（FAS-FADD） |
| **IL-1 受体家族** | 胞外 Ig 域 + 胞质 **TIR 域** | IL-1$\alpha$/$\beta$、IL-18、IL-33、IL-36 | **MyD88 $\to$ IRAK $\to$ TRAF6 $\to$ NF-$\kappa$B** | 存在天然竞争性拮抗剂 **IL-1RA**（阿那白滞素）与 **IL-36RA** |
| **IL-17 受体家族** | 纤连蛋白 III 域 + 胞质 **SEFIR 域** | IL-17A/F（RA+RC）、IL-17E/IL-25（RA+RB） | **ACT1 $\to$ TRAF6 $\to$ NF-$\kappa$B / ERK / C/EBP** | 主导黏膜中性粒细胞防御与银屑病/强直性脊柱炎 |
| **趋化因子受体** | 七次跨膜 **GPCR** | 全部 CC/CXC/CX3C/C 趋化因子 | 异源三聚体 **G 蛋白（$G\alpha_i$）** | 激活整合素高亲和力构象与细胞骨架定向迁移 |
| **TGF-$\beta$ 受体** | 自身携带胞质**丝/苏氨酸激酶域** | TGF-$\beta$1/2/3（需 $\alpha_V$ 整合素机械释放） | **TGF$\beta$RII $\to$ TGF$\beta$RI $\to$ SMAD2/3 + SMAD4** | 诱导 FoxP3（pTreg）、Th17（+IL-6）与 IgA 类别转换 |

### 表 7.4：经典 NF-$\kappa$B 与非经典 NF-$\kappa$B 通路核心参数对比表

| 对比维度 | 经典 NF-$\kappa$B 途径（Canonical） | 非经典 NF-$\kappa$B 途径（Noncanonical） |
| :--- | :--- | :--- |
| **典型上游触发受体** | TCR、BCR、TLR、IL-1R、IL-17R、TNFR1、CD40 | **BAFFR、LT$\beta$R**、CD40 |
| **核心上游激酶与支架** | TRAF6/2 $\to$ **K63-Ub NEMO** + **TAK1** $\to$ **IKK$\beta$** | TRAF 解除抑制 $\to$ **NIK** $\to$ **IKK$\alpha$ 同二聚体**（不依赖 NEMO） |
| **蛋白酶体处理靶点与方式** | 磷酸化 **I$\kappa$B$\alpha$** $\to$ **K48 泛素化彻底降解** | 磷酸化前体 **p100** $\to$ 泛素化后**部分酶切切除 C 端生成 p52** |
| **最终入核活性二聚体** | **p50 / RelA（p65）** 或 **p50 / c-Rel** | **p52 / RelB** |
| **主导生物学效应** | 快速炎症反应、固有/适应性淋巴细胞活化与急性抗凋亡 | 成熟 B 细胞长期稳态存活、次级淋巴器官发生（淋巴结/脾脏） |

---

> [!example]- 🏥 临床关联、靶向药物与经典免疫缺陷病（默认折叠）
> ### 1. 精准靶向信号酶的重磅临床药物
> - **钙调神经磷酸酶抑制剂（Calcineurin Inhibitors）**：真菌天然产物**环孢素 A（Cyclosporine A）**结合胞质蛋白 **Cyclophilin**，**他克莫司（Tacrolimus / FK506）**结合 **FKBP12**；二者形成的药物-免疫亲和素复合物均强效抑制 **Calcineurin** 磷酸酶活性，阻断 **NFAT** 去磷酸化入核及 *IL2* 转录（历史趣闻：NFAT 的激活机制正是借助研究环孢素作用靶点才间接破译的），至今仍是实体器官移植抗排斥的绝对基石。
> - **mTOR 抑制剂（雷帕霉素 Rapamycin / Sirolimus）**：结合 FKBP12 后直接抑制 **mTOR**，阻断 IL-2 与 CD28 下游的蛋白翻译、糖酵解代谢与 T 细胞周期增殖，用于器官移植与部分自身免疫病。
> - **BTK 共价抑制剂（伊布替尼 Ibrutinib、阿卡替尼 Acalabrutinib 等）**：不可逆共价结合 **BTK** 活性中心半胱氨酸，切断慢性淋巴细胞白血病（CLL）、套细胞淋巴瘤（MCL）及华氏巨球蛋白血症赖以生存的持续性 BCR 信号。
> - **口服小分子 JAK 抑制剂（托法替布 Tofacitinib、巴瑞替尼 Baricitinib、乌帕替尼 Upadacitinib、芦可替尼 Ruxolitinib）**：竞争性抑制 JAK 激酶 ATP 结合口袋，已广泛获批用于类风湿关节炎（RA）、银屑病、特应性皮炎（AD）、斑秃、炎症性肠病（IBD）以及骨髓增殖性肿瘤/急性髓系白血病。
> - **免疫检查点阻断抗体（抗 PD-1 / 抗 PD-L1 / 抗 CTLA-4）**：阻断 PD-1-ITSM-SHP-2 磷酸酶刹车或 CTLA-4 对 B7 的高亲和力竞争抢夺，重新释放肿瘤微环境中的耗竭型 CD8$^+$ T 细胞。
> - **重组 IL-1 受体拮抗剂（阿那白滞素 Anakinra）**：模拟天然分泌蛋白 **IL-1RA**，竞争性封闭 IL-1R 治疗痛风、斯蒂尔病及自身炎症性周期热综合征。
>
> ### 2. 信号分子单基因突变所致原发性免疫缺陷病与血液肿瘤
> - **BTK 突变 $\to$ X-连锁无丙种球蛋白血症（XLA / Bruton 病）**：前 B 细胞受体（pre-BCR）信号受阻，骨髓 B 细胞发育停滞于前 B 细胞阶段，外周几乎完全缺乏成熟 B 细胞与各类免疫球蛋白，患儿生后 6 个月母传 IgG 耗尽后反复发生化脓性胞外菌感染。
> - **ZAP-70 突变 $\to$ 选择性 CD8$^+$ T 细胞缺如伴 CD4$^+$ T 细胞无功能**：胸腺中 CD8$^+$ T 细胞阳性选择彻底失败导致外周 CD8$^+$ T 细胞缺如；外周虽存在 CD4$^+$ T 细胞（发育期曾由 SYK 部分代偿），但成熟后因缺乏 ZAP-70 无法响应 TCR 刺激。
> - **ORAI1 / STIM1 突变 $\to$ CRAC 通道缺陷型 SCID**：内质网释钙正常但胞外 Ca$^{2+}$ 持续内流完全丧失，NFAT 无法持续入核，引发严重联合免疫缺陷（SCID）合并先天性非进行性肌病与外胚层发育不良。
> - **$\gamma_c$（*IL2RG*）或 JAK3 突变 $\to$ $T^-B^+NK^-$ 型 SCID**：同时切断 IL-7（T 细胞发育必需）与 IL-15（NK 细胞发育必需）信号，导致 T 细胞与 NK 细胞几乎完全缺如（B 细胞数量正常但缺乏 T 细胞辅助而无抗体功能）。
> - **STAT3 突变的两极表型**：**显性负（LOF）突变**破坏 IL-6/IL-21-STAT3 轴，导致 Th17 分化障碍与高 IgE 综合征（Job 综合征，反复冷脓肿与皮肤真菌感染）；而**获得性激活（GOF）突变**则是 NK 细胞或 CD8$^+$ T 细胞大颗粒淋巴细胞白血病（LGL）的特征性驱动突变。
> - **JAK2 激活突变（如 V617F）**：导致造血细胞因子受体无配体持续活化，引发**真性红细胞增多症（Polycythemia Vera）**及伴再生障碍性贫血特征的骨髓增生异常综合征（MDS）。
> - **SAP（*SH2D1A*）突变 $\to$ X-连锁淋巴增生综合征（XLP）**：SLAM 与 2B4 受体 ITSM 失去 SAP 后无法招募 FYN 反而转向抑制，导致 NK 与 CD8$^+$ T 细胞无法清除 EBV 感染的 B 细胞，引发致命性暴发性传染性单核细胞增多症、噬血细胞综合征与 B 细胞淋巴瘤。
> - **FAS / FASL / Caspase-10 突变 $\to$ 自身免疫性淋巴增生综合征（ALPS）**：外源性死亡受体凋亡通路受损，自身反应性及双阴性（CD4$^-$CD8$^-$）T 细胞无法通过 AICD 清除，表现为慢性肝脾及淋巴结肿大与自身免疫性血细胞减少。

> [!warning] ⚠️ 易错点、核心边界条件与直觉纠偏
> 1. **CD45 的“一体两面”与空间解题**：切忌把 CD45 简单记成“纯活化分子”或“纯抑制分子”。它在静息期通过切除 LCK 的 **Y505** 磷酸基团充当**必需的预激活者**；但若在活化后仍留在 TCR 身旁，它又会去磷酸化 ITAM 与 LCK 活化环（Y394）而熄灭信号。正是靠免疫突触 cSMAC（15 nm 窄缝）与 LAT 液-液相分离液滴将其**物理排挤**，才把“刹车”请出了驾驶室。
> 2. **SHIP1 与 SHP-1/SHP-2 的底物类别绝对不能混淆**：**SHP-1/SHP-2** 是**蛋白酪氨酸磷酸酶**（作用于蛋白质上的 pTyr，被 KIR、CD22、PD-1 招募）；而 **Fc$\gamma$RIIB** 招募的 **SHIP1** 是**肌醇 5'-脂质磷酸酶**（作用于质膜磷脂 **PIP$_3 \to$ PI(3,4)P$_2$**），专攻 PI3K-BTK/AKT 脂质轴。
> 3. **CTLA-4 与 PD-1 的抑制机制存在本质差异**：**PD-1** 是典型的生化磷酸酶刹车（经 ITSM 招募 **SHP-2** 去磷酸化 CD28 与 TCR/ZAP-70）；而 **CTLA-4** 的主战武器是**胞外超高亲和力竞争 B7-1/B7-2 并将其从 APC 表面跨细胞内吞清除**，并非靠经典 ITIM 招募磷酸酶。
> 4. **泛素化不等于“蛋白酶体降解”**：务必按连接位点区分三态——**K48 多聚泛素链**走 26S 蛋白酶体降解（如 I$\kappa$B$\alpha$）；**K63 多聚泛素链**完全不降解，是组装 TAK1/IKK 的核心信号支架（如 TRAF6 修饰 NEMO）；**单泛素化**（如 CBL-b 修饰 CD3/ZAP-70）走内吞-**溶酶体**降解途径。
> 5. **NF-$\kappa$B 亚基 p50 与 p52 缺乏转录激活域**：不要误以为任何两个 NF-$\kappa$B 亚基配对都能激活转录。p50（NF-$\kappa$B1）与 p52（NF-$\kappa$B2）仅有 DNA 结合的 REL 同源域（RHD）而**无转录激活域**，必须分别与 **RelA(p65)/c-Rel** 或 **RelB** 组成异二聚体才能驱动转录；此外，非经典途径对 p100 是**部分酶切加工成 p52**，而非像 I$\kappa$B$\alpha$ 那样彻底毁灭。
> 6. **记住两处容易踩坑的“B 细胞专属细节”**：① 初始 B 细胞 mIgM/mIgD 胞质尾仅 3 个氨基酸（`KVK`），但类别转换后的记忆 B 细胞 **mIgG/mIgE 胞质尾自带 ITT 基序**可直接招募 GRB2 放大信号；② **LPS 仅在啮齿类（小鼠）中强力多克隆激活 B 细胞，在人类 B 细胞中不具备此效应**，阅读文献与转化研究时切勿跨种属套用。
> 7. **JAK3 的绝对排他性**：在 4 种 JAK 激酶（JAK1/2/3、TYK2）中，唯有 **JAK3** 仅限免疫细胞表达且只服务于 **$\gamma_c$ 共享链家族**；这也解释了为何 *JAK3* 突变在临床上呈现出与 X-连锁 *IL2RG*（$\gamma_c$）突变几乎一模一样的 $T^-B^+NK^-$ SCID 表型，却为常染色体隐性遗传。
> 8. **单一钙信号（仅 NFAT）不等于 T 细胞活化**：若 T 细胞仅受抗原刺激（信号 1）而缺乏 CD28 协同刺激（信号 2），此时 PLC$\gamma$1-Ca$^{2+}$-Calcineurin 仍可激活 NFAT 入核，但因缺乏充足 AP-1 与 NF-$\kappa$B 配合，且 CBL-b 未被 CD28 抑制，孤独的 NFAT 反而会启动 **CBL-b 等无能相关基因**转录，将 T 细胞推向深度失能（Anergy）。

---
**🔗 关联概念索引**：[[T细胞受体|TCR]] · [[B细胞受体|BCR]] · [[免疫受体酪氨酸活化基序|ITAM]] · [[ITIM]] · [[LCK]] · [[ZAP70]] · [[CD45]] · [[LYN]] · [[SYK]] · [[BTK]] · [[CR2]] · [[NFAT]] · [[NF-κB通路|NF-κB]] · [[JAK-STAT通路|JAK-STAT]] · [[细胞凋亡|Apoptosis]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
