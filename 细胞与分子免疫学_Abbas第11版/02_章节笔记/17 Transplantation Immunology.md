---
book: Cellular and Molecular Immunology
edition: 11
chapter: 17
title_en: "Transplantation Immunology"
title_zh: 移植免疫学
status: 待核对
source_pdf_pages: "405-430"
chapter_pdf_pages: 26
tags:
  - 免疫学
  - Abbas11
---

# 17 Transplantation Immunology · 移植免疫学

[[00_免疫学知识库导航|返回总目录]] · [[02_章节笔记/16 Immunity to Microbes|上一章]] · [[02_章节笔记/18 Tumor Immunology|下一章]]

## 教材与分析入口

- 本章教材：[[01_章节PDF/17 Transplantation Immunology.pdf|打开本章PDF]]
- 原始 PDF 第 405–430 页；拆分后共 26 页。
- 中文标题为学习用译名；英文标题依据本书书签。
- [[04_学习工具/Gemini逐章分析提示词|Gemini逐章分析提示词]]

## 本章原书结构

以下提纲来自原 PDF 书签，可用于核对 Gemini 是否覆盖本章内容。原书印刷页码与 PDF 文件页序不同。

- IMMUNE RESPONSES TO ALLOGRAFTS（原PDF第406页；本章PDF第2页）
  - The Nature of Alloantigens（原PDF第406页；本章PDF第2页）
  - Recognition of Alloantigens by T Cells（原PDF第409页；本章PDF第5页）
    - Direct Recognition of Major Histocompatibility Complex Alloantigens on Donor Cells（原PDF第409页；本章PDF第5页）
    - Indirect Recognition of Alloantigens（原PDF第411页；本章PDF第7页）
  - Activation and Effector Functions of Alloreactive T Lymphocytes（原PDF第412页；本章PDF第8页）
    - Activation of Alloreactive T Lymphocytes（原PDF第412页；本章PDF第8页）
    - Role of Costimulation in T-Cell Responses to Alloantigens（原PDF第413页；本章PDF第9页）
    - Effector Functions of Alloreactive T Cells（原PDF第413页；本章PDF第9页）
  - Activation of Alloreactive B Cells and Production and Functions of Alloantibodies（原PDF第413页；本章PDF第9页）
  - Innate Immune Responses to Allografts（原PDF第413页；本章PDF第9页）
- PATTERNS AND MECHANISMS OF ALLOGRAFT REJECTION（原PDF第414页；本章PDF第10页）
  - Hyperacute Rejection（原PDF第414页；本章PDF第10页）
  - Acute Rejection（原PDF第415页；本章PDF第11页）
    - Acute Cellular Rejection（原PDF第415页；本章PDF第11页）
    - Acute Antibody-Mediated (Humoral) Rejection（原PDF第416页；本章PDF第12页）
  - Chronic Rejection（原PDF第416页；本章PDF第12页）
- PREVENTION AND TREATMENT OF ALLOGRAFT REJECTION（原PDF第417页；本章PDF第13页）
  - Methods to Reduce the Immunogenicity of Allografts（原PDF第417页；本章PDF第13页）
  - Immunosuppression to Prevent or to Treat Allograft Rejection（原PDF第419页；本章PDF第15页）
    - Inhibitors of T-Cell Signaling Pathways（原PDF第419页；本章PDF第15页）
    - Antimetabolites（原PDF第421页；本章PDF第17页）
    - Function-Blocking or Depleting Antilymphocyte Antibodies（原PDF第421页；本章PDF第17页）
    - Costimulatory Blockade（原PDF第421页；本章PDF第17页）
    - Treatments to Reduce Alloantibodies and Alloreactive B Cells（原PDF第421页；本章PDF第17页）
    - Antiinflammatory Drugs（原PDF第422页；本章PDF第18页）
  - Methods to Induce Donor-Specific Tolerance（原PDF第422页；本章PDF第18页）
- XENOGENEIC TRANSPLANTATION（原PDF第423页；本章PDF第19页）
- BLOOD TRANSFUSION AND THE ABO AND Rh BLOOD GROUP ANTIGENS（原PDF第424页；本章PDF第20页）
  - ABO Blood Group Antigens（原PDF第424页；本章PDF第20页）
  - Other Blood Group Antigens（原PDF第425页；本章PDF第21页）
    - Lewis Antigen（原PDF第425页；本章PDF第21页）
    - Rhesus Antigen（原PDF第425页；本章PDF第21页）
- HEMATOPOIETIC STEM CELL TRANSPLANTATION（原PDF第426页；本章PDF第22页）
  - Indications, Methods, and Immune Barriers in Hematopoietic Stem Cell Transplantation（原PDF第426页；本章PDF第22页）
  - Immunologic Complication of Hematopoietic Stem Cell Transplantation（原PDF第427页；本章PDF第23页）
    - Graft-Versus-Host Disease（原PDF第427页；本章PDF第23页）
    - Immunodeficiency After Hematopoietic Stem Cell Transplantation（原PDF第428页；本章PDF第24页）
- SUMMARY（原PDF第428页；本章PDF第24页）
- SELECTED READINGS（原PDF第429页；本章PDF第25页）

## 章节学习笔记

> [!abstract] 🎯 本节核心脉络
> 同种异体移植（Allogeneic Transplantation）是现代医学挽救终末期器官衰竭的核心手段，但其最大障碍在于人类 **MHC（HLA）** 基因的极端多态性触发的剧烈同种异体排斥反应。本节从同种异体抗原识别的三大分子途径（直接、间接、半直接）出发，系统拆解超急性、急性与慢性排斥反应的免疫病理机制，深入解析器官移植的配型与免疫抑制药物（钙调磷酸酶抑制剂、mTOR 抑制剂、抗代谢药、生物制剂）及耐受诱导前沿，并专节剖析造血干细胞移植（HSCT）中的移植物抗宿主病（GVHD）与猪源基因编辑异种移植突破。

> [!info] 🧬 关键分子与细胞速查
> - **[[主要组织相容性复合体|MHC]]**（人类 **[[HLA]]**）：共显性表达的高多态性分子 / 移植排斥的主要靶抗原（HLA-A/B/C 与 HLA-DR/DQ/DP） / 决定 T 细胞直接与间接同种识别的强度
> - **[[同种异体抗原直接识别|直接识别]]**（Direct Allorecognition）：受者 T 细胞直接识别供者 APC 表面的完整异体 MHC-肽复合物 / 交叉反应机制激活高达 1%–10% 受者 T 细胞 / 主导**急性细胞排斥**
> - **[[同种异体抗原间接识别|间接识别]]**（Indirect Allorecognition）：受者 APC 摄取加工供者 MHC 蛋白后，由受者自身 MHC-II 呈递给受者 CD4+ T 细胞 / 提供 Tfh 辅助生成抗供者抗体（DSA） / 主导**抗体介导排斥与慢性排斥**
> - **[[供者特异性抗体|DSA]]**：受者 B 细胞针对供者异体 HLA 或 ABO 血型产生的抗体 / 结合移植物血管内皮 / 激活经典补体途径（C4d 沉积）与 NK/巨噬细胞引发超急性、急性体液及慢性血管排斥
> - **[[钙调磷酸酶|Calcineurin]]**：T 细胞胞内丝氨酸/苏氨酸磷酸酶 / 受 $\text{Ca}^{2+}$-钙调蛋白激活，去磷酸化 **NFAT** 使其入核启动 IL-2 转录 / 环孢素（CsA）与他克莫司（Tacrolimus）的核心作用靶点
> - **[[mTOR]]**：细胞代谢与增殖调控激酶 / 下游调控细胞周期从 $\text{G}_1$ 期向 S 期推进 / 西罗莫司（Sirolimus/Rapamycin）通过结合 FKBP12 抑制 mTOR，阻断 T 细胞增殖
> - **[[移植物抗宿主病|GVHD]]**：造血干细胞移植（HSCT）中最致命的并发症 / 移植物中成熟供者 T 细胞攻击免疫抑制状态的受者组织（皮肤、肝脏、肠道） / 与有益的**移植物抗白血病效应（GVL）**紧密伴随
> - **[[次要组织相容性抗原|mHAg]]**：由非 MHC 多态性基因编码、经 MHC 呈递的短肽（如男性 Y 染色体 H-Y 抗原） / 即使 HLA 完全匹配仍可引发较温和的排斥或 HSCT 中的 GVHD
> - **[[α-1,3-半乳糖苷酶|α-Gal]]**（Gal$\alpha$1-3Gal）：猪等非灵长类哺乳动物血管内皮表达的糖链表位 / 人类体内存在天然预存抗 $\alpha$-Gal 抗体 / 导致野生型猪器官异种移植发生闪电式超急性排斥，现已通过基因敲除（GGTA1-KO）攻克

## 1. 核心机制与过程拆解

### 1.1 移植类型、免疫学基础与三大同种异体识别途径
按供受者遗传关系分为：自体移植（Autograft，无排斥）、同基因移植（Syngeneic，同卵双生或近交系，无排斥）、**同种异体移植（Allograft，同种不同个体，临床主力）**与**异种移植（Xenograft，跨物种如猪→人）**。

⭐ 为什么未曾接触过异体器官的人类体内，竟有高达 ==1%–10% 的 T 细胞==能猛烈响应任意陌生供者的异体 MHC？（而针对某单一病毒的 T 细胞频率仅 $<0.01\%$）。核心原因在于**TCR 交叉反应假说**：受者 T 细胞在胸腺中经自身 MHC 阳性选择，其 TCR 天然具有识别 MHC 螺旋结构的构象偏好；一个异体 MHC 分子结合的异体肽，在三维立体构象上恰好模拟了“自身 MHC + 某种外来肽”的复合体，从而同时激活大量记忆与初始 T 细胞克隆！

同种异体抗原呈递分为三条关键路径：
1. **[[同种异体抗原直接识别|直接识别]]（Direct Pathway）**：供者器官内携带的“过客白细胞（Passenger Leukocytes，主要是供者 DC）”迁移至受者引流淋巴结，其表面完整的异体 MHC 分子直接激活受者 CD8+ 与 CD4+ T 细胞。因供者 DC 存活期有限，该途径主要驱动**早期急性 T 细胞介导排斥（TCMR）**。
2. **[[同种异体抗原间接识别|间接识别]]（Indirect Pathway）**：受者自身 APC 摄取脱落的供者 MHC 蛋白，经内体加工后以“自身 MHC-II + 供者异体 MHC 衍生肽”的形式激活受者 CD4+ T 细胞。⭐ 因为 B 细胞必须通过自身 MHC-II 接受同源 CD4+ Tfh 细胞辅助（Linked Recognition）才能产生高亲和力 IgG，所以==间接识别是产生抗供者 HLA 抗体（DSA）的唯一途径==，同时也是**慢性排斥**的主导引擎。
3. **半直接识别（Semidirect Pathway / Cross-dressing）**：受者 DC 通过细胞间接触或外泌体，将完整的供者 MHC-I/II 分子“原封不动”地捕获并镶嵌在自身细胞膜上，从而在同一受者 DC 表面同时利用完整异体 MHC 激活 CD8+ CTL，并用间接加工的自身 MHC-II 激活 CD4+ 辅助 T 细胞（完美解决了传统直接识别中“三细胞互动”的空间难题）。

![[Abbas11e_Fig_17.4.png|600]]
> **🖼️ Fig. 17.4 看图要点**：仔细区分上（直接：供者 APC 表面完整异体 MHC）、中（间接：受者 APC 加工呈递异体 MHC 肽段）、下（半直接：受者 APC 膜上“借穿”完整异体 MHC）三条通路的 APC 来源与 MHC 归属。

---

### 1.2 实体器官排斥反应的三大临床病理分型

1. **超急性排斥反应（Hyperacute Rejection）**：
   - **时间**：血管吻合开放后**数分钟至数小时**内暴发。
   - **机制**：受者体内已存在**预存抗体**（抗 ABO 血型天然 IgM 抗体，或因既往输血、妊娠、既往移植致敏产生的抗供者 HLA IgG 抗体）。抗体瞬间结合移植物血管内皮，剧烈激活补体系统，引发内皮脱落、血小板聚集、==广泛微血管血栓形成与移植物缺血坏死==。
   - **预防**：术前严格执行 ABO 血型相容与**交叉配型（Crossmatch）**，临床已基本杜绝。

![[Abbas11e_Fig_17.7.png|600]]
> **🖼️ Fig. 17.7 看图要点**：图 A 展示预存抗体与补体瞬间摧毁血管内皮并诱发腔内血栓的机制，图 B 病理切片可见肾小球毛细血管袢内充满红染纤维素样血栓与坏死。

2. **急性排斥反应（Acute Rejection）**：
   - **时间**：术后**数天至数周**（或停用免疫抑制剂后随时发生），分为两种可并存的亚型：
   - **急性细胞排斥（TCMR）**：主要由直接识别激活的 **CD8+ CTL** 直接杀伤移植物实质细胞（如肾小管上皮、心肌细胞）与血管内皮细胞（内皮炎），辅以 Th1/Th17 巨噬细胞炎症。组织学见大量淋巴细胞浸润；对大剂量糖皮质激素与抗 T 细胞抗体治疗通常敏感。
   - **急性抗体介导排斥（ABMR）**：由新生或回忆性 **[[供者特异性抗体|DSA]]** 结合移植物微血管内皮，激活补体（病理活检在管周毛细血管检测到==**C4d 线性沉积**==为诊断金标准！）并招募中性粒细胞、巨噬细胞与 NK 细胞（ADCC），引起坏死性血管炎与微血栓。治疗难度远高于细胞排斥，需血浆置换、IVIG、抗 CD20 或补体 C5 抑制剂（Eculizumab）。

3. **慢性排斥反应（Chronic Rejection）**：
   - **时间**：术后**数月至数年**缓慢进展，是目前导致移植器官远期失功的**头号杀手**，对常规免疫抑制剂几乎无效。
   - **特征病理**：==**移植物动脉硬化（Graft Arteriosclerosis / 慢性血管病变）**==伴实质纤维化。表现为同心圆状动脉内膜平滑肌细胞增生、细胞外基质沉积导致管腔渐进性闭塞，引发慢性缺血与器官萎缩。
   - **机制**：间接识别激活的 CD4+ T 细胞持续分泌细胞因子（IFN-$\gamma$ 等）与慢性 **DSA** 持续微损伤血管内皮，刺激血管平滑肌细胞增殖与成纤维细胞活化。

![[Abbas11e_Fig_17.10.png|600]]
> **🖼️ Fig. 17.10 看图要点**：对比正常动脉与慢性排斥动脉的管腔狭窄程度——内膜显著增厚并非传统动脉粥样硬化的脂质斑块，而是同心圆状平滑肌细胞增生与纤维化。

---

### 1.3 组织配型、免疫抑制药物与耐受诱导

#### 1.3.1 术前组织配型三步曲
1. **ABO 血型相容**：红细胞与血管内皮均表达 ABO 抗原，必须匹配。
2. **HLA 分型（DNA 测序）**：重点匹配 **HLA-A、HLA-B、HLA-DR**（共 6 个等位基因，其中 **HLA-DR** 匹配对肾移植长期存活影响最大）；心脏、肝脏因缺血时间窗极短，通常难以等待完美 HLA 匹配，主要依赖强效免疫抑制。
3. **群体反应性抗体（PRA）与交叉配型（Crossmatch）**：检测受者血清中是否存在针对特定供者淋巴细胞或单抗原微珠（Luminex）的预存 DSA。

#### 1.3.2 免疫抑制药物的分子作用靶点（⭐ 核心高频）
现代移植常规采用“**三联维持方案**”（钙调磷酸酶抑制剂 + 抗代谢药 + 短期低剂量激素），配合围手术期诱导生物制剂：

```mermaid
graph LR
    A["APC (MHC + B7)"] -->|"Signal 1 (TCR)"| B["Ca²⁺ ↑ → 钙调磷酸酶 (Calcineurin)"]
    B -->|"环孢素 / 他克莫司 ❌ 阻断"| C["NFAT 去磷酸化入核 → IL-2 转录"]
    A -->|"Signal 2 (B7-CD28)"| D["Belatacept (CTLA-4-Ig) ❌ 阻断"]
    C --> E["IL-2 结合 IL-2R (CD25)"]
    E -->|"Basiliximab (抗 CD25) ❌ 阻断"| F["mTOR 激酶活化"]
    F -->|"西罗莫司 (Rapamycin) ❌ 阻断"| G["细胞周期 G1→S 推进"]
    G -->|"吗替麦考酚酯 MMF ❌ 抑制 IMPDH 阻断鸟嘌呤合成"| H["同种反应性 T 细胞克隆扩增"]
```

![[Abbas11e_Fig_17.12.png|600]]
> **🖼️ Fig. 17.12 看图要点**：按 T 细胞激活信号流（TCR/钙调磷酸酶 → 共刺激 B7-CD28 → IL-2R/mTOR → 核苷酸合成）精确定位每一类免疫抑制剂的阻断关卡。

- **钙调磷酸酶抑制剂（CNIs）**：**环孢素（Cyclosporine A，结合 Cyclophilin）**与**他克莫司（Tacrolimus/FK506，结合 FKBP12）**。药物-免疫亲和素复合物抑制 **[[钙调磷酸酶|Calcineurin]]**，阻断 NFAT 入核与 IL-2 基因转录。*核心副作用*：肾毒性（入球小动脉收缩）、高血压、神经毒性。
- **mTOR 抑制剂**：**西罗莫司（Sirolimus/Rapamycin）**与依维莫司，同样结合 **FKBP12**（注意与他克莫司结合同一蛋白，但下游靶点完全不同！），抑制 **[[mTOR]]** 激酶，阻断 IL-2 驱动的 T 细胞增殖，且能相对保留 Treg 并抑制血管平滑肌增殖。
- **抗代谢药**：**吗替麦考酚酯（MMF）**抑制次黄嘌呤单核苷酸脱氢酶（**IMPDH**），阻断淋巴细胞高度依赖的鸟嘌呤**从头合成途径**（而其他体细胞可依赖补救途径，故选择性杀伤增殖淋巴细胞）；硫唑嘌呤（Azathioprine）阻断嘌呤合成。
- **糖皮质激素**：抑制 NF-$\kappa$B 与 AP-1，广泛下调炎症因子与黏附分子表达。
- **靶向生物制剂**：**Belatacept**（高亲和力 CTLA-4-Ig，阻断 CD28-B7 共刺激，无肾毒性）；**Basiliximab**（抗 CD25 单抗，阻断 IL-2R）；**ATG**（抗胸腺细胞球蛋白）或 **Alemtuzumab**（抗 CD52）用于强效清除 T 细胞诱导期。
- **终极目标——供者特异性免疫耐受（Mixed Chimerism）**：通过非清髓性预处理联合供者骨髓移植与肾移植，诱导受者体内建立稳定或一过性**混合造血嵌合体（Mixed Chimerism）**，从而使受者对供者器官产生中枢+外周耐受，彻底停用终身免疫抑制剂。

---

### 1.4 造血干细胞移植（HSCT）与异种移植前沿

#### 1.4.1 造血干细胞移植与 [[移植物抗宿主病|GVHD]]
HSCT 用于治疗白血病、淋巴瘤、再生障碍性贫血及 SCID 等。需比实体器官更严格的 **HLA 高度匹配**（包括 HLA-A/B/C/DRB1/DQB1）。
- **核心矛盾**：受者经清髓性放化疗预处理后，免疫系统被清空，若移植物中含成熟供者 T 细胞，即便 HLA 全相合，这些 T 细胞仍可识别受者的**[[次要组织相容性抗原|mHAg]]**，反向攻击受者全身组织，即 **GVHD**。
  - **急性 GVHD**（<100 天）：上皮凋亡与炎症，典型累及三大靶器官——**皮肤（斑丘疹）、肝脏（胆汁淤积性黄疸）、肠道（血性水样腹泻）**。
  - **慢性 GVHD**（>100 天）：酷似系统性自身免疫病，表现为广泛皮肤硬化、口腔/眼干燥、闭塞性细支气管炎与多器官纤维化。
- **GVHD 与 GVL 的精妙权衡**：彻底清除移植物中所有 T 细胞虽能消除 GVHD，但会同时丧失极具治疗价值的==**移植物抗白血病效应（GVL）**==，导致白血病复发率与移植排斥率飙升；现代临床广泛采用**移植后环磷酰胺（PTCy）**选择性清除快速增殖的异体反应性 T 细胞同时保留静止的记忆细胞与 Treg，极大改善了半相合移植预后。

#### 1.4.2 基因编辑猪源异种移植（Xenotransplantation）
- **历史障碍**：野生型猪血管内皮表达 **[[α-1,3-半乳糖苷酶|α-Gal]]**、Neu5Gc、Sda 等人类缺失的糖链抗原，触发人类预存天然抗体介导的闪电式超急性排斥；且猪补体调节蛋白（DAF、CD59）无法有效抑制人类补体，猪凝血调节蛋白（Thrombomodulin）与人凝血系统不兼容导致微血栓。
- **Abbas 11e 最新突破**：利用 **CRISPR/Cas9** 培育多基因编辑猪（敲除 *GGTA1* 等 3 个异种糖抗原基因 + 敲除生长激素受体防器官过度长大 + 转入人源补体调节蛋白 CD46/CD55/CD59 及人凝血调节蛋白 TBM/EPCR，并灭活猪内源性逆转录病毒 PERV），已在脑死亡人体模型与危重终末期患者中完成猪心、猪肾同情移植，突破了超急性排斥壁垒。

![[Custom_Ch17_Transplant_Rejection_Immunosuppression_GVHD.png|700]]
> **🖼️ 拓展机制全景图看图要点**：一图贯通三大同种识别通路、超急/急性/慢性排斥病理时间轴、核心免疫抑制剂分子位点及 HSCT 的 GVHD/GVL 双刃剑机制。

## 2. 核心概念与亚群对比

### 2.1 三大同种异体识别途径对比
| 特征维度 | 直接识别（Direct） | 间接识别（Indirect） | 半直接识别（Semidirect） |
| :--- | :--- | :--- | :--- |
| **呈递细胞（APC）来源** | 供者过客 APC（DC） | 受者自身 APC | 受者自身 APC（表面捕获完整供者 MHC） |
| **被识别的复合物** | 完整异体 MHC + 供者肽 | 受者自身 MHC + 供者 MHC 衍生肽 | 受者 APC 同时展示完整异体 MHC 与自身 MHC-异体肽 |
| **激活 T 细胞频率** | 极高（**1%–10%**，交叉反应） | 较低（常规抗原频率） | 高（同时高效协同激活 CD8+ 与 CD4+） |
| **主要介导的排斥类型** | **早期急性细胞排斥（TCMR）** | **急性/慢性抗体排斥（提供 Tfh 产 DSA）与慢性排斥** | 急性与慢性细胞/体液排斥的协同放大 |

### 2.2 三类排斥反应临床病理全维度对比
| 排斥类型 | 发病时间 | 核心免疫效应器 | 特征病理改变 | 预防与治疗策略 |
| :--- | :--- | :--- | :--- | :--- |
| **超急性排斥** | 数分钟–数小时 | **预存抗 ABO 或抗 HLA 抗体** + 补体 | 血管内皮坏死、广泛微血栓、出血梗死 | 术前 ABO 匹配 + 交叉配型（无法逆转，须立即切除） |
| **急性细胞排斥（TCMR）** | 数天–数周 | **CD8+ CTL** + Th1/Th17 巨噬细胞 | 间质淋巴细胞浸润、肾小管炎、血管内皮炎 | 激素冲击、ATG、调整 CNI 剂量（通常可逆） |
| **急性体液排斥（ABMR）** | 数天–数周 | 新生/回忆性 **DSA** + 补体 + NK/中性粒细胞 | 坏死性血管炎、微血栓、**管周毛细血管 C4d 沉积** | 血浆置换、IVIG、抗 CD20、抗 C5 单抗（较难治） |
| **慢性排斥** | 数月–数年 | 间接识别 CD4+ T 细胞 + 慢性 **DSA** | **移植物动脉硬化（同心圆内膜增生）**、实质纤维化 | 目前缺乏特效逆转药；依赖良好 HLA 匹配与控制 DSA |

> [!example]- 🏥 临床关联与经典实验（默认折叠）
> - **临床关联 1：妊娠——自然界最完美的半相合异体移植**：胎儿携带 50% 父源异体 HLA，却不被母体免疫系统排斥。其耐受依赖多重协同：① 滋养层细胞**不表达经典多态性 HLA-A/B**，仅表达低多态性的 **HLA-G** 与 **HLA-C**，既躲避 CTL 又抑制蜕膜 NK 细胞；② 胎盘高表达 **IDO**（吲哚胺 2,3-双加氧酶）耗竭色氨酸饿死局部效应 T 细胞；③ 蜕膜富集大量 **FOXP3+ Treg** 与抑制性配体 PD-L1。
> - **临床关联 2：为什么肝移植免疫耐受率最高？**：肝脏移植所需免疫抑制剂剂量显著低于心、肺、小肠，甚至部分患者可成功停药（操作性耐受）。原因包括：肝脏体积庞大可吸收大量预存抗体、肝窦内皮细胞与 Kupffer 细胞持续诱导 T 细胞耐受/凋亡，以及高再生能力。
> - **经典实验：Snell 与 Gorer 发现 MHC（H-2 基因座）**：通过近交系小鼠肿瘤与皮肤移植遗传杂交实验，锁定决定移植物存活的核心显性共表达基因簇——组织相容性复合体（MHC），奠定了整个移植免疫学与抗原呈递学科的基石。

> [!warning] ⚠️ 易错点、例外与边界条件
> - **易错点 1：他克莫司（Tacrolimus）与西罗莫司（Sirolimus）结合同一蛋白，但靶点截然不同！**：两者均结合胞内 **FKBP12**，但 FK506-FKBP12 抑制**钙调磷酸酶（阻断 IL-2 转录）**，而 Rapamycin-FKBP12 抑制 **mTOR（阻断 IL-2R 下游细胞周期推进）**；因此两者不能盲目竞争性合用而忽略剂量协同。
> - **易错点 2：ABO 血型不合并非绝对禁忌，但需特殊脱敏**：借助血浆置换、IVIG 与抗 CD20 清除预存抗 A/抗 B 抗体后，现已能开展跨 ABO 血型活体肾移植；一旦移植物渡过早期，血管内皮会发生**顺应现象（Accommodation）**——即便抗体回升也不再引发排斥。
> - **易错点 3：免疫抑制剂的远期“双刃剑”并发症**：长期强效免疫抑制显著增加机会性感染（尤其是 **CMV**、BK 多瘤病毒致移植肾病）以及**病毒相关恶性肿瘤**风险（如 EBV 驱动的移植后淋巴增殖性疾病 **PTLD**、HHV-8 致卡波西肉瘤、HPV 致鳞癌）。

---
**🔗 关联概念索引**：[[主要组织相容性复合体|MHC]] · [[同种异体抗原直接识别|直接识别]] · [[同种异体抗原间接识别|间接识别]] · [[供者特异性抗体|DSA]] · [[钙调磷酸酶|Calcineurin]] · [[mTOR]] · [[移植物抗宿主病|GVHD]] · [[次要组织相容性抗原|mHAg]] · [[α-1,3-半乳糖苷酶|α-Gal]]

## 待核对与追问

- [ ] 核对原书小节、关键图表与机制解释的覆盖情况。
- [ ] 区分教材原文、辅助解释和模型推断。
- [ ] 确认图表编号、原书页码与本章 PDF 页序。

## 复习记录

| 日期 | 复习内容 | 仍不理解的问题 |
| --- | --- | --- |
| | | |
