---
book: Cellular and Molecular Immunology
edition: 11
chapter: 13
title_en: "Effector Mechanisms of Humoral Immunity"
title_zh: 体液免疫的效应机制
status: 待核对
source_pdf_pages: "307-331"
chapter_pdf_pages: 25
tags:
  - 免疫学
  - Abbas11
---

# 13 Effector Mechanisms of Humoral Immunity · 体液免疫的效应机制

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/12 B-Cell Activation and Antibody Production|上一章]] · [[02_章节笔记/14 Specialized Immunity at Epithelial Barriers and in Immune-Privileged Tissues|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/13 Effector Mechanisms of Humoral Immunity.pdf|打开本章PDF]]
- 原始 PDF 第 307–331 页；拆分后共 25 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- Overview of Humoral Immunity（原PDF第307页；本章PDF第1页）
- Neutralization of Microbes and Microbial Toxins（原PDF第309页；本章PDF第3页）
- Fc RECEPTOR-Mediated ANTIBODY EFFECTOR FUNCTIONS（原PDF第310页；本章PDF第4页）
  - Leukocyte Fc Receptors（原PDF第310页；本章PDF第4页）
    - Role of Fcγ Receptors in Phagocytosis and Activation of Phagocytes（原PDF第313页；本章PDF第7页）
    - Inhibitory Signaling by the FcγRIIB Receptor（原PDF第314页；本章PDF第8页）
  - Antibody-Dependent Cell-Mediated Cytotoxicity（原PDF第314页；本章PDF第8页）
  - Antibody-Mediated Clearance of Helminths（原PDF第314页；本章PDF第8页）
- The Complement System（原PDF第314页；本章PDF第8页）
  - Pathways of Complement Activation（原PDF第315页；本章PDF第9页）
    - The Alternative Pathway（原PDF第315页；本章PDF第9页）
    - The Classical Pathway（原PDF第319页；本章PDF第13页）
    - The Lectin Pathway（原PDF第320页；本章PDF第14页）
    - Late Steps of Complement Activation（原PDF第321页；本章PDF第15页）
  - Receptors for Complement Proteins（原PDF第321页；本章PDF第15页）
  - Regulation of Complement Activation（原PDF第323页；本章PDF第17页）
  - Functions of Complement（原PDF第326页；本章PDF第20页）
    - Opsonization and Phagocytosis（原PDF第326页；本章PDF第20页）
    - Stimulation of Inflammatory Responses（原PDF第327页；本章PDF第21页）
    - Complement-Mediated Cytolysis（原PDF第328页；本章PDF第22页）
    - Other Functions of the Complement System（原PDF第328页；本章PDF第22页）
  - Complement Deficiencies（原PDF第329页；本章PDF第23页）
  - Pathologic Effects of the Complement System（原PDF第330页；本章PDF第24页）
  - Therapies Targeting the Complement System（原PDF第330页；本章PDF第24页）
  - Evasion of Complement by Microbes（原PDF第330页；本章PDF第24页）
- Summary（原PDF第331页；本章PDF第25页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 分泌型抗体本身大多不能直接杀死病原体，其防御胞外微生物与毒素的威力通过四大效应机制兑现：**中和作用**（仅靠 Fab 段物理阻断病毒入侵与毒素结合）、**[[调理吞噬|Opsonization]]**（IgG1/IgG3 经吞噬细胞 **[[Fcγ受体|FcγR]]** 触发吞噬杀菌）、**[[抗体依赖性细胞介导的细胞毒作用|ADCC]]**（NK 细胞经 **Fc$\gamma$RIIIA/CD16** 杀伤抗体包被靶细胞）及**IgE-肥大细胞/嗜酸性粒细胞抗蠕虫反应**。与抗体紧密联动的另一大杀器是 **[[补体系统|Complement]]**：**旁路、经典、凝集素**三条激活途径（以及近年发现的**颗粒酶 K 途径**）均汇聚于 **C3 转化酶**与 **C5 转化酶**，生成 **C3b 调理素**、**C3a/C5a 过敏毒素**与 **[[膜攻击复合体|MAC]]（C5b-9）**；同时由 **C1-INH、DAF、MCP、H 因子、I 因子与 CD59** 等精密调控蛋白严防补体误伤宿主自身细胞。

> [!info] 🧬 关键分子与细胞速查
> - **[[Fcγ受体|FcγR]]**：包括高亲和力 **Fc$\gamma$RI（CD64）**（巨噬/中性粒细胞，可结合游离单体 IgG）、低亲和力活化型 **Fc$\gamma$RIIA（CD32A）**与 **Fc$\gamma$RIIIA（CD16A，NK 细胞 ADCC 核心）**，以及唯一抑制型 **Fc$\gamma$RIIB（CD32B，ITIM→SHIP）**
> - **[[FcεRI]]**：肥大细胞与嗜碱性粒细胞表达的超高亲和力 IgE 受体（$\alpha\beta\gamma_2$ 四聚体） / 游离 IgE 预先致敏结合，抗原交联后经 ITAM 触发迅速脱颗粒 / 介导抗蠕虫与 I 型超敏反应
> - **[[TRIM21]]**：几乎所有细胞胞质内表达的胞内高亲和力 IgG Fc 受体（E3 泛素连接酶） / 识别附着在闯入胞质的无包膜病毒表面的 IgG / 介导病毒泛素化与蛋白酶体**胞内中和降解**
> - **[[C3转化酶]]**：补体级联的绝对核心放大器 / 经典与凝集素途径为 **C4b2a**；旁路途径为 **C3bBb**（由**备解素 Properdin** 稳定） / 催化裂解海量 C3 为 C3b（共价锚定微生物表面）与 C3a
> - **[[膜攻击复合体|MAC]]（C5b-9）**：C5b 依次招募 C6、C7、C8 并聚合 10–16 个 **C9** 分子形成跨膜亲水孔道 / 破坏革兰阴性菌（尤其是奈瑟菌）渗透平衡致其裂解
> - **[[C1抑制剂|C1-INH]]**：血浆丝氨酸蛋白酶抑制剂 / 模拟底物结合并灭活 **C1r、C1s** 及 MASP-1/2 / 缺陷导致**遗传性血管性水肿（HAE）**
> - **[[DAF]]（CD55）、[[MCP]]（CD46）、[[H因子|Factor H]] 与 [[CD59]]**：宿主细胞表面及血浆补体调控蛋白 / DAF、MCP 与 H 因子协同 **I 因子**解离 C3 转化酶并裂解 C3b；CD59 直接阻断 C9 聚合形成 MAC / 缺陷引发 **PNH** 与 **aHUS**

## 1. 核心机制与过程拆解

### 1.1 中和作用（Neutralization）与胞内 TRIM21 防御

- **空间位阻与构象锁定**：中和作用是==唯一仅依赖抗体 **Fab 可变区**、无需 Fc 段或补体参与的效应功能==。高亲和力 IgG 与黏膜分泌型 **sIgA** 直接结合病毒表面刺突/衣壳蛋白或细菌外毒素结合亚基，阻断其与宿主细胞受体结合（这是绝大多数现代疫苗提供保护的首要机制，如破伤风、白喉、新冠、乙肝、HPV 疫苗）。
- **胞内中和（TRIM21）**：若抗体包被的无包膜病毒（如腺病毒）仍设法进入宿主细胞胞质，胞质内的高亲和力 Fc 受体 **TRIM21** 会识别该 IgG Fc 段，发挥 E3 泛素连接酶活性将病毒-抗体复合物送入蛋白酶体彻底销毁并激活固有免疫信号。

### 1.2 白细胞 Fc 受体、调理吞噬与 ADCC

- **Fc$\gamma$R 家族的结构-功能对应**：
  - **高亲和力活化型**：**Fc$\gamma$RI（CD64）**（3 个 Ig 域，与单体 IgG1/IgG3 高亲和力结合，偶联含 ITAM 的 FcR $\gamma$ 链二聚体）。
  - **低亲和力活化型**：**Fc$\gamma$RIIA（CD32A）**（单链自带胞质 ITAM，吞噬细胞主力）与 **Fc$\gamma$RIIIA（CD16A）**（偶联 FcR $\gamma$/$\zeta$ 链，==NK 细胞介导 ADCC 的核心受体==）；低亲和力特性确保它们**不会结合血浆中游离的单体 IgG**，仅被病原体表面高密度聚集的 IgG 复合物交联激活！
  - **抑制型**：**Fc$\gamma$RIIB（CD32B）**（胞质含 ITIM，招募 SHIP，抑制 B 细胞、巨噬细胞与树突状细胞过度活化）。
- ⭐ **调理吞噬与 ADCC**：
  - **调理作用（Opsonization）**：**IgG1 与 IgG3** 包被细菌后交联巨噬细胞/中性粒细胞表面 Fc$\gamma$R → ITAM 磷酸化激活 SYK → 重排肌动蛋白形成吞噬杯吞入病原体，同时激活吞噬体氧化酶与 iNOS 产生 **ROS/NO** 杀菌。
  - **ADCC（抗体依赖性细胞毒作用）**：NK 细胞表面 **Fc$\gamma$RIIIA（CD16A）**识别包被在病毒感染细胞或肿瘤细胞表面的 IgG1/IgG3 → 触发 NK 细胞释放**穿孔素与颗粒酶**诱发靶细胞凋亡（临床抗 CD20 单抗 Rituximab、抗 HER2 单抗 Trastuzumab 的重要杀瘤机制）。
  - **抗蠕虫防御**：嗜酸性粒细胞通过 Fc 受体识别包被蠕虫的 IgE/IgG，在 Th2 细胞 IL-5 协同下脱颗粒释放主要碱性蛋白（MBP）裂解蠕虫。

![[Abbas11e_Fig_13.3.png|600]]
> **🖼️ Fig. 13.3 看图要点**：牢记各类 Fc$\gamma$R 的信号链差异——Fc$\gamma$RI 与 Fc$\gamma$RIIIA 借用外源 $\gamma$ 链提供 ITAM；Fc$\gamma$RIIA 自身胞质尾自带 ITAM；Fc$\gamma$RIIB 是唯一的 ITIM 抑制受体；中性粒细胞特异的 Fc$\gamma$RIIIB 为 GPI 锚定无胞质尾。

### 1.3 补体系统（Complement System）：激活途径与级联放大

补体由 30 余种血浆与膜结合蛋白组成，核心在于通过**蛋白水解级联**在微生物表面精准组装 **C3 转化酶**与 **C5 转化酶**：

1. ⭐ **旁路途径（Alternative Pathway —— 固有免疫，不依赖抗体）**：
   - 血浆中 C3 内部不稳定的**硫酯键（Thioester bond）**不断发生极低速自发水解（**Tick-over**），生成 $C3(H_2O)$ 并结合 **B 因子**，经血浆 **D 因子**切割为液相 C3 转化酶，持续产生少量 **C3b**。
   - **自我 vs 非我辨别精髓**：C3b 暴露的活性硫酯键会瞬间与附近细胞表面形成共价键。在**宿主细胞表面**，高表达的唾液酸招募 **H 因子**协同 **DAF/MCP/I 因子**迅速灭活 C3b；而在**缺乏调控蛋白的微生物表面**，C3b 结合 B 因子被 D 因子切割组装成膜结合 **旁路 C3 转化酶（C3bBb）**，由血浆唯一正调控蛋白 **备解素（Properdin / Factor P）**稳定，形成爆发式**正反馈放大环**（连经典和凝集素途径生成的 C3b 也会借此旁路放大！）。
2. ⭐ **经典途径（Classical Pathway —— 适应性体液免疫主力）**：
   - 仅当 **IgM（五聚体，单分子结合抗原后呈“订书机”构象即可激活，效率最高）**或 **至少两个邻近的 IgG1/IgG3 分子**（IgG4、IgA、IgE 不激活经典途径）的 Fc 段（$C_H2$ 域）结合到多价抗原表面时，才可被六聚体花束状 **C1q** 识别。
   - C1q 构象改变激活相连的丝氨酸蛋白酶 **C1r → C1s**；C1s 依次切割 **C4 → C4b + C4a** 和 **C2 → C2a + C2b**（注：Abbas 11e 沿用传统命名 C4b2a，文献亦作 C4b2b），组装成 **经典 C3 转化酶（C4b2a）**。
3. **凝集素途径（Lectin Pathway —— 固有免疫，不依赖抗体）**：
   - 血浆**甘露糖结合凝集素（MBL）**或**纤维胶凝蛋白（Ficolins）**（结构酷似 C1q）直接结合微生物表面的末端甘露糖/N-乙酰葡糖胺，激活相连的 **MASP-1 / MASP-2**（功能同 C1r/C1s），同样切割 C4 与 C2 组装成 **C4b2a**。
4. **颗粒酶 K 补体激活途径（Abbas 11e 新兴机制提示）**：组织中 CD8+ T 细胞/NK 细胞分泌的 **颗粒酶 K（Granzyme K）**可直接切割 C4 与 C2 生成 C4b2a，在不依赖传统补体起始因子的情况下局部放大炎症。

![[Abbas11e_Fig_13.6.png|600]]
> **🖼️ Fig. 13.6 看图要点**：一眼抓住补体三条途径的“殊途同归”——经典与凝集素途径共享 C4b2a，旁路途径生成 C3bBb，三条线全部汇入 C3 裂解与 C3b 共价沉积。

- ⭐ **终末共同途径（Late Steps）与膜攻击复合体（MAC）**：
  - 新生的 C3b 结合至现有 C3 转化酶，转化为 **C5 转化酶**（经典/凝集素为 **C4b2a3b**；旁路为 **C3bBb3b**）。
  - C5 转化酶切割 C5 生成强效趋化过敏毒素 **C5a** 与大片段 **C5b**；此后==不再有蛋白酶切割==，而是纯物理自组装：**C5b + C6 + C7** 插入脂质双层 → 结合 **C8** → 催化 **10–16 个 C9 分子**聚合成直径约 100 Å 的跨膜桶状孔道 **MAC（C5b-9）**，导致水分与离子大量涌入、靶细胞渗透裂解。

![[Abbas11e_Fig_13.12.png|600]]
> **🖼️ Fig. 13.12 看图要点**：分清 C5 裂解前后的本质区别——前半段是酶促级联放大（产生 C3a/C3b/C5a），后半段是 C5b→C6→C7→C8→poly-C9 的非酶促膜插孔组装。

### 1.4 补体受体、三大生理功能与严密调控网络

- **三大核心生理功能**：
  1. **调理吞噬（最重要功能）**：微生物表面沉积的 **C3b 与 iC3b** 被吞噬细胞表面 **CR1（CD35）**、**CR3（CD11b/CD18，Mac-1）**与 **CR4** 识别，高效促吞噬清除（CR1 亦位于红细胞表面，负责将循环免疫复合物搬运至肝脾巨噬细胞清除）。
  2. **激发急性炎症（过敏毒素）**：**C5a（效力最强）> C3a > C4a** 结合肥大细胞、中性粒细胞与内皮细胞表面 GPCR（C5aR/C3aR），诱导肥大细胞释放组胺、血管通透性激增并强力趋化中性粒细胞。
  3. **溶菌与促进体液免疫**：MAC 裂解薄壁革兰阴性菌（特别是**奈瑟菌属**）；C3d 结合 B 细胞 **CR2（CD21）**放大抗体应答 1000 倍。
- ⭐ **防误伤自身的四道补体调控防线（Abbas Table 13.9）**：
  1. **源头阻断**：**C1-INH** 灭活 C1r/C1s 与 MASP。
  2. **加速 C3 转化酶解体（Decay acceleration）**：细胞膜蛋白 **DAF（CD55，GPI 锚定）**、**CR1** 与血浆 **C4BP**（针对经典）、**H 因子**（针对旁路）将 Bb 或 C2a 从转化酶上强行剥离。
  3. **不可逆蛋白水解灭活 C3b/C4b**：血浆丝氨酸蛋白酶 **I 因子（Factor I）**在辅助因子 **MCP（CD46）**、**CR1**、**H 因子**或 **C4BP** 协助下，将活性 C3b 永久切割为无酶活性的 **iC3b、C3dg、C3d**。
  4. **终末堵孔防 MAC**：宿主细胞膜 GPI 锚定蛋白 **CD59（Protectin）**直接结合 C5b-8，==物理阻断 C9 聚合插孔==。

![[Abbas11e_Fig_13.16.png|600]]
> **🖼️ Fig. 13.16 看图要点**：对比正常宿主细胞（高表达 CD59 阻止 C9 聚合成孔）与微生物/PNH 异常红细胞（缺乏 CD59 任由 MAC 穿孔裂解）的命运反差。

![[Custom_Ch13_Humoral_Effectors_Complement_Regulators.png|700]]
> **🖼️ 拓展机制图看图要点**：一图全景贯通四大抗体效应器、补体四条激活途径，以及右下角极具临床高频考点的“补体调控蛋白/组分缺陷 → 人类疾病与靶向药”速查矩阵。

```mermaid
graph TD
    A1["经典途径: IgM/IgG-C1q -> C1r/C1s"] --> C3C["C3 转化酶<br/>经典/凝集素: C4b2a<br/>旁路: C3bBb (Properdin 稳定)"]
    A2["凝集素途径: MBL/Ficolin -> MASP1/2"] --> C3C
    A3["旁路途径: C3自发水解 + B/D因子"] --> C3C
    C3C -->|"受 DAF / H因子 / MCP + I因子 负控"| C3S["裂解 C3 -> C3a (炎症) + C3b (调理/放大)"]
    C3S --> C5C["C5 转化酶<br/>C4b2a3b / C3bBb3b"]
    C5C --> C5S["裂解 C5 -> C5a (强趋化过敏毒素) + C5b"]
    C5S -->|"C6, C7, C8 + poly-C9<br/>(受宿主 CD59 阻断)"| MAC["膜攻击复合体 MAC (C5b-9)<br/>渗透裂解靶细胞 (主杀奈瑟菌)"]
```

## 2. 核心概念与亚群对比

### 表 13.1：补体组分及调控蛋白缺陷所致临床疾病与靶向疗法（高频必考）
| 缺陷靶点 | 病理生理后果 | 典型临床疾病 | 特征性表现 / 精准靶向治疗 |
| :--- | :--- | :--- | :--- |
| **C1q、C4、C2**（早期经典途径） | 免疫复合物与凋亡细胞碎片清除障碍 | ⭐ **系统性红斑狼疮（SLE）样自身免疫病** | C1q 缺陷者 >90% 患 SLE；无严重化脓感染（旁路可代偿） |
| **C3**（三大途径枢纽） | 调理、炎症与溶菌全面瘫痪 | **最严重的反复化脓性细菌感染** | 婴幼儿期即发致命性肺炎链球菌/金葡菌感染 + 免疫复合物肾炎 |
| **C5–C9**（终末 MAC 组分） | 无法组装 MAC 裂解革兰阴性菌 | ⭐ **反复播散性奈瑟菌感染**（脑膜炎/淋病奈瑟菌） | 唯一特征性易感菌为奈瑟菌属（厚壁革兰阳性菌原本就不怕 MAC） |
| **备解素（Properdin）/ D 因子** | 旁路途径放大失效 | X-连锁（备解素）复发性奈瑟菌感染 | 需接种脑膜炎球菌疫苗 |
| **C1-INH**（常染色体显性杂合缺陷） | 经典途径失控 + **缓激肽（Bradykinin）**过度生成 | ⭐ **遗传性血管性水肿（HAE）** | 反复无痛性皮肤、肠道及致命性喉头水肿；用 C1-INH 浓缩物或缓激肽受体拮抗剂治疗 |
| **PIGA 突变致 DAF（CD55）+ CD59 缺失** | 造血干细胞获得性 GPI 锚合成障碍，红细胞失去补体保护 | ⭐ **阵发性睡眠性血红蛋白尿（PNH）** | 血管内补体溶血、血栓形成；特效药为抗 C5 单抗 **Eculizumab / Ravulizumab** 或 C3 抑制剂 **Pegcetacoplan** |
| **H 因子、I 因子或 MCP（CD46）** | 血管内皮旁路补体持续失控激活 | ⭐ **非典型溶血性尿毒症综合征（aHUS）** | 微血管病性溶血、血小板减少与急性肾衰竭；抗 C5 单抗 **Eculizumab** 疗效显著 |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **微生物逃逸补体的精妙伪装**：金黄色葡萄球菌与链球菌的厚肽聚糖细胞壁天然免疫 MAC 穿孔；许多致病菌（如淋病奈瑟菌、化脓性链球菌）表面表达富含唾液酸的荚膜或直接表达捕获宿主 **H 因子**与 **C4BP** 的蛋白，伪装成“宿主自身细胞”诱使 I 因子降解其表面的 C3b。
> - **补体靶向药物新时代**：除抗 C5 单抗（**Eculizumab / Ravulizumab**）外，临床已获批针对 C3 的环肽抑制剂（**Pegcetacoplan**）、针对 C1s 的单抗（**Sutimlimab**，用于冷凝集素病）、针对 B 因子的小分子抑制剂（**Iptacopan**）及 C5aR 拮抗剂（**Avacopan**，用于 ANCA 相关性血管炎）。
> - **单抗药物的 Fc 段工程优化**：清除肿瘤细胞的单抗（如 Rituximab）通过去岩藻糖基化修饰增强与 NK 细胞 **Fc$\gamma$RIIIA** 亲和力以放大 ADCC；而仅需中和细胞因子或阻断检查点的单抗（如某些抗 PD-L1/IgG4 单抗）则故意突变 Fc 段以消除 ADCC 与补体激活，防止误杀表达靶点的正常 T 细胞。

> [!warning] ⚠️ 易错点、例外与边界条件
> 1. **HAE 水肿的真正元凶是缓激肽而非组胺或补体**：C1-INH 不仅抑制 C1r/C1s，还抑制凝血接触系统的激肽释放酶（Kallikrein）；因此 C1-INH 缺乏引起的 HAE 对抗组胺药和糖皮质激素**完全无效**，本质是缓激肽过量导致的血管渗漏！
> 2. **为何 C1q/C4/C2 缺陷最易患 SLE 而非化脓菌感染？**：早期经典补体是清除凋亡细胞核抗原和循环免疫复合物的“清道夫”；一旦缺失，自身核抗原暴露并持续激活自身反应性 B 细胞引发狼疮，而旁路途径仍可提供足够 C3b 对抗多数细菌。
> 3. **IgG4 与 IgA 不激活经典补体途径**：能强效激活经典补体的抗体按效力排序为 **IgM > IgG3 > IgG1 >> IgG2**；IgG4、IgA、IgD、IgE 均不能结合 C1q。
> 4. **MAC 仅对薄壁革兰阴性菌（尤其奈瑟菌）杀伤显著**：对绝大多数有厚细胞壁的革兰阳性菌，补体真正的致命武器是 **C3b 调理吞噬**而非 MAC 裂解。

---
**🔗 关联概念索引**：[[Fcγ受体|FcγR]] · [[FcεRI]] · [[TRIM21]] · [[调理吞噬|Opsonization]] · [[抗体依赖性细胞介导的细胞毒作用|ADCC]] · [[补体系统|Complement]] · [[C3转化酶]] · [[膜攻击复合体|MAC]] · [[C1抑制剂|C1-INH]] · [[DAF]] · [[MCP]] · [[H因子|Factor H]] · [[CD59]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
