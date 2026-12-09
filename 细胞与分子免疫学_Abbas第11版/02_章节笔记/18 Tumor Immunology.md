---
book: Cellular and Molecular Immunology
edition: 11
chapter: 18
title_en: "Tumor Immunology"
title_zh: 肿瘤免疫学
status: 待核对
source_pdf_pages: "431-453"
chapter_pdf_pages: 23
tags:
  - 免疫学
  - Abbas11
---

# 18 Tumor Immunology · 肿瘤免疫学

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/17 Transplantation Immunology|上一章]] · [[02_章节笔记/19 Hypersensitivity Disorders|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/18 Tumor Immunology.pdf|打开本章PDF]]
- 原始 PDF 第 431–453 页；拆分后共 23 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- OVERVIEW OF TUMOR IMMUNITY（原PDF第431页；本章PDF第1页）
- TUMOR ANTIGENS（原PDF第433页；本章PDF第3页）
  - Neoantigens Encoded by Mutated Genes（原PDF第433页；本章PDF第3页）
  - Abnormally Expressed Unmutated Cellular Proteins（原PDF第433页；本章PDF第3页）
  - Antigens of Oncogenic Viruses（原PDF第435页；本章PDF第5页）
  - Other Antigens of Tumors（原PDF第435页；本章PDF第5页）
    - Oncofetal Antigens（原PDF第435页；本章PDF第5页）
    - Altered Glycolipid and Glycoprotein Antigens（原PDF第436页；本章PDF第6页）
- IMMUNE RESPONSES TO TUMORS（原PDF第436页；本章PDF第6页）
  - T Lymphocytes（原PDF第436页；本章PDF第6页）
  - Antibodies（原PDF第438页；本章PDF第8页）
  - Natural Killer Cells（原PDF第438页；本章PDF第8页）
  - Macrophages（原PDF第438页；本章PDF第8页）
  - The Role of Innate and Adaptive Immunity in Promoting the Development of Tumors（原PDF第438页；本章PDF第8页）
- EVASION OF IMMUNE RESPONSES BY TUMORS（原PDF第439页；本章PDF第9页）
  - Loss of Tumor Antigen Expression（原PDF第439页；本章PDF第9页）
  - Molecules and Cells That Inhibit Immune Responses to Tumors（原PDF第440页；本章PDF第10页）
  - Immunosuppressive Features of the Tumor Microenvironment（原PDF第440页；本章PDF第10页）
- IMMUNOTHERAPY FOR TUMORS（原PDF第442页；本章PDF第12页）
  - Passive Immunotherapy With Monoclonal Antibodies and Antibody-Like Molecules（原PDF第442页；本章PDF第12页）
  - Adoptive Cellular Therapy With Antitumor T Cells（原PDF第444页；本章PDF第14页）
    - Adoptive Cellular Therapy With Autologous Tumor-Specific T Cells（原PDF第445页；本章PDF第15页）
    - Chimeric Antigen Receptor T-Cell Therapy（原PDF第446页；本章PDF第16页）
  - Immune Checkpoint Blockade: Targeting T-Cell Inhibitory Pathways（原PDF第447页；本章PDF第17页）
  - Vaccination With Tumor Antigens（原PDF第449页；本章PDF第19页）
  - Other Approaches for Stimulating Antitumor Immunity（原PDF第450页；本章PDF第20页）
    - Cytokine Therapy（原PDF第450页；本章PDF第20页）
    - Oncolytic Viruses（原PDF第451页；本章PDF第21页）
    - Nonspecific Inflammatory Stimuli（原PDF第451页；本章PDF第21页）
    - Graft-Versus-Leukemia Effect（原PDF第451页；本章PDF第21页）
- SUMMARY（原PDF第451页；本章PDF第21页）
- SELECTED READINGS（原PDF第452页；本章PDF第22页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 免疫系统通过**免疫监视**与**免疫编辑（清除、平衡、逃逸）**持续塑造肿瘤的演化命运。本节系统解析肿瘤抗原（尤其是体细胞突变产生的新抗原 Neoantigen）的分类与呈递规律、CD8+ CTL 与 NK 细胞主导的抗肿瘤效应机制、以及肿瘤细胞通过内源性抗原呈递缺陷和重塑抑制性**肿瘤微环境（TME：Treg、MDSC、M2 巨噬细胞、PD-L1/TGF-$\beta$）**实现免疫逃逸的分子博弈；最终全景式拆解改变现代肿瘤学格局的四大免疫治疗革命——单抗与 ADC/双抗、**免疫检查点阻断（ICB）**、**CAR-T 与 TIL 过继细胞疗法**及个性化新抗原肿瘤疫苗。

> [!info] 🧬 关键分子与细胞速查
> - **[[肿瘤新抗原|Neoantigen]]**：肿瘤体细胞点突变或移码突变产生的全新多肽 / 未经胸腺中枢阴性选择 / 免疫原性最强、完全肿瘤特异性，是 ICB 疗效与个性化 mRNA 癌症疫苗的核心靶标
> - **[[肿瘤免疫编辑|Immunoediting]]**：免疫系统与肿瘤互作的动态三阶段学说 / 清除（Elimination）→ 平衡（Equilibrium）→ 逃逸（Escape） / 解释为何免疫健全宿主仍会长出经“达尔文筛选”的低免疫原性恶性肿瘤
> - **[[交叉呈递|Cross-Presentation]]**：常规 1 型树突状细胞（**cDC1**，CD141+/BATF3+）专属绝技 / 将吞噬的外源性肿瘤细胞碎片经 MHC-I 呈递给初始 CD8+ T 细胞 / 启动抗肿瘤 CTL 应答不可或缺的起点
> - **[[肿瘤微环境|TME]]**：由肿瘤细胞、成纤维细胞（CAF）、血管及浸润免疫细胞组成的复杂生态 / 富含 Treg、MDSC、M2-TAM、TGF-$\beta$、VEGF、腺苷与乳酸 / 导致抗肿瘤 T 细胞代谢耗竭与功能瘫痪
> - **[[髓源性抑制细胞|MDSC]]**：未成熟骨髓髓系细胞（PMN-MDSC 与 M-MDSC） / 受肿瘤 GM-CSF/IL-6 募集 / 通过高表达精氨酸酶-1（Arg1）、iNOS、ROS 与 TGF-$\beta$ 强烈抑制 T 细胞与 NK 细胞
> - **[[PD-1]] / [[PD-L1]]**：T 细胞耗竭标志性抑制轴 / 肿瘤细胞受 IFN-$\gamma$ 诱导高表达 PD-L1（适应性免疫抵抗） / 阻断该轴可逆转外周肿瘤床内已存在的耗竭 T 细胞功能
> - **[[CTLA-4]]**：活化 T 细胞与 Treg 表达的共抑制受体 / 竞争 B7-1/B7-2 并介导转胞吞 / 抗 CTLA-4 单抗在引流淋巴结解除初始 T 细胞启动限制并可借 ADCC 清除瘤内 Treg
> - **[[嵌合抗原受体T细胞|CAR-T]]**：基因工程改造的自体 T 细胞 / 胞外单链抗体（scFv）+ 铰链跨膜区 + 胞内 CD3$\zeta$ 及共刺激域（CD28 或 4-1BB） / ==非 MHC 限制性==直接识别肿瘤表面完整蛋白（如 CD19、BCMA），彻底革新血液瘤治疗
> - **[[双特异性T细胞衔接器|BiTE]]**：双特异性抗体（如 Blinatumomab 抗 CD19×CD3） / 一端锚定肿瘤抗原、另一端交联 T 细胞 CD3 / 强行将任意多克隆 T 细胞拉近肿瘤细胞形成人工免疫突触实现杀伤
> - **[[抗体偶联药物|ADC]]**：单克隆抗体通过可裂解连接子偶联高毒力化疗小分子（如 T-DXd 抗 HER2 载拓扑异构酶抑制剂） / 抗体精准导航内化释放毒素，兼具“旁观者效应”

## 1. 核心机制与过程拆解

### 1.1 免疫监视、免疫编辑与肿瘤抗原谱系
⭐ Paul Ehrlich 与 Burnet 提出“免疫监视”假说，现代肿瘤免疫学由 Schreiber 发展为更完备的**[[肿瘤免疫编辑|免疫编辑（Immunoediting）]]三阶段模型（3E）**：
1. **清除期（Elimination）**：固有免疫（NK、巨噬细胞）与适应性免疫（cDC1 交叉呈递启动 CTL）联手彻底消灭新生转化细胞。
2. **平衡期（Equilibrium）**：少数存活的肿瘤克隆与免疫系统陷入长达数年的动态僵持；免疫压力如同自然选择，不断淘汰高免疫原性克隆，筛选出基因不稳定的耐受变体。
3. **逃逸期（Escape）**：经筛选的肿瘤获得抗原丢失、MHC-I 缺失或建立强抑制性 TME 的能力，突破免疫防线形成临床可见肿瘤。

**肿瘤抗原五大分类**（决定免疫原性强弱与脱靶毒性风险）：
- **突变体细胞蛋白（[[肿瘤新抗原|Neoantigens]]）**（⭐ 免疫原性最高）：包括致癌驱动突变（如 KRAS、TP53、BRAF V600E）及更大量的随机**乘客突变（Passenger Mutations）**。因属于全新非我序列，不受中枢耐受限制；**高肿瘤突变负荷（TMB-High）**及**微卫星高度不稳定（MSI-H / dMMR）**肿瘤（如结直肠癌、黑色素瘤、吸烟相关肺癌）富含新抗原，对免疫检查点阻断反应最佳。
- **致癌病毒抗原**：如 HPV E6/E7（宫颈癌/头颈癌）、EBV EBNA/LMP（鼻咽癌/Burkitt 淋巴瘤）、HBV/HCV、默克尔细胞多瘤病毒。同样完全非我，是预防性疫苗（HPV/HBV 疫苗）的绝佳靶点。
- **过表达或异常表达的自身蛋白**：如 **HER2/neu**（乳腺癌/胃癌过表达）、**癌-睾丸抗原（Cancer-Testis Antigens，如 MAGE、NY-ESO-1）**（正常仅限于免疫豁免且无 MHC-I 表达的睾丸生殖细胞，肿瘤中因去甲基化重新表达）。
- **组织分化抗原**：如黑色素瘤的 **Tyrosinase、gp100、MART-1**，B 细胞淋巴瘤的 **CD19、CD20**，前列腺癌的 **PSA**。因正常组织也表达，靶向治疗可能伴随“在靶脱瘤毒性”（如抗黑色素瘤伴白癜风、CD19 CAR-T 伴长期 B 细胞发育不全）。
- **癌胚抗原与异常糖基化抗原**：如 CEA、AFP、MUC-1（异常短糖链暴露核心肽表位），主要用作肿瘤血清标志物，免疫原性较弱。

---

### 1.2 抗肿瘤免疫效应机制与肿瘤逃逸的分子博弈

#### 1.2.1 抗肿瘤核心效应流水线
1. **cDC1 [[交叉呈递|交叉呈递]]启动 CTL**：绝大多数实体瘤细胞不表达 B7 共刺激分子，无法直接激活初始 CD8+ T 细胞。必须由浸润肿瘤的 **cDC1**（依赖 BATF3 分化，由 NK 细胞分泌的 XCL1/CCL5 招募）吞噬凋亡肿瘤碎片，经 MHC-I 交叉呈递给初始 CD8+ T 细胞，并在 CD4+ Th1 细胞辅助（CD40L 授权 DC + 分泌 IL-2）下，分化为高杀伤力效应 CTL。
2. **CD8+ CTL 杀伤与 IFN-$\gamma$ 放大**：CTL 迁移至肿瘤床识别肿瘤表面 MHC-I-肿瘤肽，释放穿孔素/颗粒酶诱导凋亡，同时分泌 **IFN-$\gamma$** 上调肿瘤细胞 MHC-I 表达、抑制肿瘤血管生成并极化 M1 巨噬细胞。
3. **NK 细胞“兜底”**：当肿瘤为躲避 CTL 而下调或丢失 MHC-I 时，正好触发 NK 细胞的“自我缺失”识别，同时肿瘤 DNA 损伤诱导的应激配体（**MICA/MICB**）结合 NK 激活受体 **NKG2D** 实现高效裂解。

#### 1.2.2 肿瘤免疫逃逸的双重维度
1. **肿瘤细胞内源性逃逸**：
   - **抗原呈递机器损毁**：*B2M*（$\beta_2$-微球蛋白）突变导致全细胞表面 MHC-I 完全丧失；TAP、蛋白酶体亚基（LMP2/7）下调；抗原丢失变体（免疫编辑筛选出不表达靶抗原的克隆）。
   - **IFN-$\gamma$ 信号通路突变**：*JAK1/JAK2* 失活突变使肿瘤对 IFN-$\gamma$ 的抗增殖与上调 MHC-I 作用产生原发或获得性耐药。
   - **上调抑制配体与“别吃我”信号**：高表达 **PD-L1** 瘫痪 CTL；高表达 **CD47** 结合巨噬细胞 SIRP$\alpha$ 阻断吞噬。
2. **重塑免疫抑制性[[肿瘤微环境|肿瘤微环境（TME）]]**：
   - **抑制细胞富集**：**Treg**（经 CCL22 招募）、**[[髓源性抑制细胞|MDSC]]**（耗竭 L-精氨酸并产 ROS/NO）、**M2 型肿瘤相关巨噬细胞（TAM）**（由 CCL2 招募，分泌 IL-10、TGF-$\beta$、VEGF 促血管生成与基质重塑）。
   - **代谢剥夺与物理屏障**：肿瘤糖酵解（Warburg 效应）耗竭局部葡萄糖并堆积**乳酸**，外核苷酸酶 CD39/CD73 产生**腺苷**，肿瘤与髓系细胞表达 **IDO** 消耗色氨酸——三重代谢窒息直接诱发 T 细胞耗竭（表达 TOX 转录因子及 PD-1、TIM-3、LAG-3）；致密胶原基质（CAF 产生）将 T 细胞物理排斥在肿瘤边缘（形成“免疫排斥型”或“冷肿瘤”）。

![[Abbas11e_Fig_18.5.png|600]]
> **🖼️ Fig. 18.5 看图要点**：归纳肿瘤内源性逃逸（抗原丢失、MHC-I 缺失、PD-L1 表达）与外源性抑制因子（Treg、MDSC、TGF-$\beta$）如何分别斩断 T 细胞识别与效应链条。

![[Abbas11e_Fig_18.6.png|600]]
> **🖼️ Fig. 18.6 看图要点**：聚焦肿瘤微环境内 M2-TAM、MDSC 与 Treg 的细胞互作网络，注意观察细胞因子（IL-10、TGF-$\beta$、VEGF）与代谢酶（Arg1、iNOS）如何协同抑制 CTL 与 NK 细胞。

---

### 1.3 现代肿瘤免疫治疗四大革命

#### 1.3.1 靶向单克隆抗体、ADC 与双特异性抗体
- **裸单抗机制**：① **ADCC 与补体激活**（如抗 CD20 利妥昔单抗 Rituximab）；② **阻断致癌生长信号**（抗 HER2 曲妥珠单抗 Trastuzumab、抗 EGFR 西妥昔单抗）；③ **阻断血管生成**（抗 VEGF 贝伐珠单抗）。
- **[[抗体偶联药物|ADC]]**：抗体偶联超强效细胞毒载荷，内化后精准释放（如 T-DXd 在 HER2 低表达乳腺癌中的突破）。
- **[[双特异性T细胞衔接器|BiTE]]**：如 **Blinatumomab**（抗 CD19 × 抗 CD3），无需 MHC 呈递即可将任意循环 T 细胞强行桥接至 B-ALL 细胞表面引发裂解。

![[Abbas11e_Fig_18.8.png|600]]
> **🖼️ Fig. 18.8 看图要点**：一图看懂抗肿瘤单抗的五大作战模式——阻断生长因子受体、触发 NK 细胞 ADCC、巨噬细胞吞噬（ADCP）、补体经典溶瘤及作为载体递送毒素/放射性核素（ADC）。

#### 1.3.2 免疫检查点阻断疗法（Immune Checkpoint Blockade, ICB）
⭐ 2018 年诺贝尔生理学或医学奖成果（James Allison 与 Tasuku Honjo），策略是“**松开免疫系统的刹车而非踩油门**”：
- **抗 [[CTLA-4]] 单抗（Ipilimumab）**：阻断 CTLA-4 与 B7 结合，主要在**肿瘤引流淋巴结**扩大新抗原特异性 T 细胞启动谱系（增加新克隆），同时在小鼠（及部分人 Fc$\gamma$R 环境下）可通过 ADCC 清除高表达 CTLA-4 的瘤内 Treg。
- **抗 [[PD-1]]（Nivolumab、Pembrolizumab）与抗 [[PD-L1]]（Atezolizumab 等）**：主要作用于**肿瘤床外周组织**，逆转高表达 PD-1 的“前体耗竭 T 细胞（$T_{PEX}$，TCF1+）”的功能，唤醒抗肿瘤 CTL 增殖与杀伤。
- **新一代检查点与联合策略**：抗 **LAG-3**（Relatlimab 联合抗 PD-1 获批用于黑色素瘤）；**抗 CTLA-4 + 抗 PD-1 联合**显著提升晚期黑色素瘤/肾癌 5 年生存率，但免疫相关不良事件（irAEs）发生率亦同步攀升。

![[Abbas11e_Fig_18.11.png|600]]
> **🖼️ Fig. 18.11 看图要点**：精准对比上栏抗 CTLA-4（在淋巴结解除 B7 竞争抑制，扩大初始 T 细胞活化）与下栏抗 PD-1/PD-L1（在肿瘤局部解除效应 T 细胞抑制），理解两者联合产生协同效应的解剖学基础。

#### 1.3.3 过继性细胞治疗（ACT）：CAR-T、TCR-T 与 TIL
- **[[嵌合抗原受体T细胞|CAR-T]] 结构-功能对应**（⭐ 高频考点）：
  - **胞外识别区**：源自单抗的**单链可变区（scFv）**，直接结合肿瘤表面完整天然蛋白（如 CD19、BCMA），==完全摆脱 MHC 限制性==（可无视肿瘤 MHC-I 缺失逃逸！）。
  - **跨膜区与胞内信号域**：第二代临床标准 CAR 将 **CD3$\zeta$ 链（含 3 个 ITAM，提供 Signal 1）**与 **CD28 或 4-1BB 共刺激域（提供 Signal 2）**串联融合，使 T 细胞单凭抗原结合即可自主爆发扩增与持久化存活（CD28 域起效迅猛，4-1BB 域偏氧化磷酸化代谢、体内持久性更佳）。
  - **核心毒性管理**：① **细胞因子释放综合征（CRS）**：CAR-T 激活巨噬细胞狂泻 **IL-6**，首选**抗 IL-6R 单抗（Tocilizumab 托珠单抗）**精准拦截而不损伤 CAR-T 活性；② **免疫效应细胞相关神经毒性（ICANS）**；③ **靶抗原丢失复发**（如 CD19 阴性逃逸克隆，正通过双靶点 CD19/CD22 CAR-T 攻克）。
  - **实体瘤瓶颈**：缺乏完全肿瘤特异的表面抗原、难以浸润致密纤维化基质及 TME 迅速耗竭。
- **肿瘤浸润淋巴细胞（TIL）与 TCR-T**：从患者肿瘤组织分离扩增天然 TIL 回输（Lifileucel 已获 FDA 批准用于晚期黑色素瘤）；**TCR-T** 则通过转入工程化天然 TCR 识别经 MHC 呈递的**胞内肿瘤抗原**（克服 CAR-T 仅能识别膜表面抗原的局限）。

#### 1.3.4 肿瘤疫苗与溶瘤病毒
- **预防性疫苗**：HPV 疫苗、HBV 疫苗（在源头阻断致癌病毒感染，最为成功）。
- **治疗性个性化新抗原 mRNA 疫苗**：对患者肿瘤行全外显子+RNA 测序，经生物信息学预测与患者 HLA 结合最强的新抗原表位，定制编码数十个新抗原的 **mRNA-LNP 疫苗**联合抗 PD-1，已在黑色素瘤与胰腺癌临床试验中展现显著降低复发率的突破。
- **溶瘤病毒（如 T-VEC，改造 HSV-1 表达 GM-CSF）**：选择性在缺乏 IFN 防御的肿瘤细胞内复制裂解，释放海量肿瘤抗原并招募 DC，实现“原位疫苗”转化，将冷肿瘤点燃为热肿瘤。

```mermaid
graph TD
    A["肿瘤细胞发生免疫原性死亡 / 释放新抗原"] --> B["cDC1 摄取并经 MHC-I 交叉呈递至引流淋巴结"]
    B -->|"抗 CTLA-4 解除启动刹车"| C["初始 CD8+ T 细胞激活扩增为效应 CTL"]
    C --> D["CTL 经血液浸润肿瘤微环境 (TME)"]
    D -->|"遭遇抵抗：PD-L1 / Treg / MDSC / MHC-I 丢失"| E{"精准免疫治疗破局"}
    E -->|"抗 PD-1 / PD-L1"| F["逆转耗竭 T 细胞恢复杀伤"]
    E -->|"CAR-T / BiTE"| G["绕过 MHC-I 限制性直接裂解肿瘤"]
    E -->|"个性化新抗原 mRNA 疫苗 / 溶瘤病毒"| H["重燃热肿瘤并扩大新抗原 T 细胞库"]
```

![[Custom_Ch18_Tumor_Immunity_TME_Immunotherapy.png|700]]
> **🖼️ 拓展机制全景图看图要点**：从左上“肿瘤免疫编辑三阶段与 TME 抑制堡垒”过渡至右侧“四大免疫治疗破局矩阵（ICB、CAR-T、ADC/BiTE、新抗原疫苗）”，清晰定位每种疗法破解的逃逸环节。

## 2. 核心概念与亚群对比

### 2.1 四大肿瘤免疫治疗平台多维度对比
| 疗法类别 | 代表药物/产品 | 靶向抗原位置与 MHC 依赖 | 核心杀伤/激活机制 | 优势适应症 | 代表性不良反应 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **免疫检查点阻断（ICB）** | Pembrolizumab（抗 PD-1）、Ipilimumab（抗 CTLA-4） | 间接依赖肿瘤内源新抗原（**严格依赖 MHC-I**） | 阻断抑制受体，唤醒内源抗肿瘤 T 细胞 | 黑色素瘤、非小细胞肺癌、MSI-H 实体瘤、肾癌 | **irAEs**（自身免疫性结肠炎、肺炎、甲状腺炎、心肌炎） |
| **CAR-T 细胞疗法** | CD19 CAR-T、BCMA CAR-T | **仅限细胞膜表面蛋白**（**非 MHC 限制性**） | scFv 直接结合 + CD3$\zeta$/CD28 或 4-1BB 驱动剧烈杀伤 | 复发难治 B-ALL、DLBCL、多发性骨髓瘤 | **CRS（IL-6 驱动，用托珠单抗）**、ICANS、B 细胞耗竭 |
| **TCR-T 细胞疗法** | 靶向 NY-ESO-1、MAGE-A4 TCR-T | 可识别**胞内蛋白肽段**（**严格 HLA 限制性**） | 工程化 TCR 识别特定 HLA-肽复合物 | 滑膜肉瘤、葡萄膜黑色素瘤等实体瘤 | 交叉反应性脱靶毒性（如心肌毒性）、CRS |
| **双特异性抗体（BiTE）/ ADC** | Blinatumomab（CD19×CD3）、T-DXd（抗 HER2 ADC） | 细胞膜表面蛋白（**非 MHC 限制性**） | 现货型桥接内源 T 细胞或内化精准释放化疗药 | 血液瘤及多种实体瘤（乳腺癌、胃癌、尿路上皮癌） | CRS/神经毒性（BiTE）；间质性肺病/骨髓抑制（ADC） |

### 2.2 “热肿瘤”与“冷肿瘤”微环境特征对比
| 特征指标 | 免疫炎症型（热肿瘤，Hot） | 免疫排斥型（Excluded） | 免疫荒漠型（冷肿瘤，Cold） |
| :--- | :--- | :--- | :--- |
| **肿瘤突变负荷（TMB）与新抗原** | 通常较高（如 MSI-H、黑色素瘤） | 中等 | 通常极低（如多数胰腺癌、前列腺癌） |
| **CD8+ T 细胞空间分布** | 深入浸润至肿瘤实质核心，伴 IFN-$\gamma$ 特征 | 滞留于肿瘤外周致密胶原基质，无法入核 | 肿瘤内外均极度缺乏 T 细胞 |
| **PD-L1 表达与 ICB 疗效** | 适应性高表达，**对单一抗 PD-1 响应率最高** | 中低响应，需联合抗 TGF-$\beta$/抗血管生成 | 对单药 ICB 几乎无效，需联合放化疗/溶瘤病毒/疫苗“加热” |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **临床关联 1：MSI-H / dMMR——FDA 首个“不限癌种（Tumor-Agnostic）”生物标志物**：DNA 错配修复缺陷（dMMR）导致全基因组移码突变爆炸，产生海量全新移码新抗原。无论肿瘤原发于结直肠、子宫内膜还是胃，Pembrolizumab 均展现惊人缓解率（部分局部晚期 dMMR 直肠癌甚至实现 100% 临床完全缓解免除手术），开创了以免疫基因组特征而非解剖部位指导治疗的新纪元。
> - **临床关联 2：肠道菌群决定 ICB 疗效**：临床研究发现，对 PD-1 阻断敏感的患者肠道富集*嗜黏蛋白阿克曼氏菌（Akkermansia muciniphila）*等共生菌，而治疗前滥用广谱抗生素会显著削弱 ICB 生存获益；粪菌移植（FMT）已初步证实可逆转部分抗 PD-1 耐药黑色素瘤患者。
> - **经典实验：Coley 毒素与甲基胆蒽（MCA）肉瘤移植实验**：19 世纪末 William Coley 注射灭活细菌提取物（Coley's Toxins）意外治愈部分肉瘤患者，是最早通过激活固有免疫抗癌的探索；20 世纪中叶近交系小鼠 MCA 诱导肉瘤移植实验首次确凿证明了**肿瘤特异性抗原**的存在（小鼠对自身初次清除的肉瘤产生特异性排斥记忆，但不排斥另一只小鼠独立诱发的肉瘤）。

> [!warning] ⚠️ 易错点、例外与边界条件
> - **易错点 1：PD-L1 高表达并不总是坏预兆**：肿瘤细胞表达 PD-L1 往往是由浸润 CTL 分泌的 **IFN-$\gamma$** 诱导产生的（称为**适应性免疫抵抗**），反而恰恰说明肿瘤内已经有活跃的抗肿瘤 T 细胞蓄势待发——因此 PD-L1 高表达的肿瘤通常对**抗 PD-1/PD-L1 治疗获益最大**。
> - **易错点 2：CRS 的主谋并非 CAR-T 自己分泌的 IL-6**：尽管 CAR-T 触发了级联反应（分泌 IFN-$\gamma$、GM-CSF），但真正制造海量致病性 **IL-6 与 IL-1** 引爆 CRS 与神经毒性的细胞是受激活的宿主**巨噬细胞与单核细胞**；因此用抗 IL-6R（托珠单抗）灭火通常不会削弱 CAR-T 的抗肿瘤杀伤力。
> - **易错点 3：B2M 突变致 MHC-I 丢失后如何应对？**：一旦肿瘤因 *B2M* 失活而丧失 MHC-I 表达，抗 PD-1 与 TCR-T 将彻底失效；此时唯有**非 MHC 限制性策略**（如 CAR-T、BiTE、ADC 或激活 NK 细胞疗法）才能破局。

---
**🔗 关联概念索引**：[[肿瘤新抗原|Neoantigen]] · [[肿瘤免疫编辑|Immunoediting]] · [[交叉呈递|Cross-Presentation]] · [[肿瘤微环境|TME]] · [[髓源性抑制细胞|MDSC]] · [[PD-1]] · [[CTLA-4]] · [[嵌合抗原受体T细胞|CAR-T]] · [[双特异性T细胞衔接器|BiTE]] · [[抗体偶联药物|ADC]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
