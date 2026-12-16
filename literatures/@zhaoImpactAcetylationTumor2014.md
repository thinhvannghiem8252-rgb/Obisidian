---
title: Impact of acetylation on tumor metabolism
tags:
- Literature/TumorMetabolism
- tumor-metabolism/acetylation
- tumor-metabolism/reprogramming
- epigenetics/ptm
- epigenetics/acetyl-coa
- pharmacology/hdac-inhibitors
- literature-review/zhao-2014
authors:
- Di Zhao
- Fu-Long Li
- Zhou-Li Cheng
- Qun-Ying Lei
journal: Molecular & cellular oncology
year: 2014
doi: 10.4161/23723548.2014.963452
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: zhaoImpactAcetylationTumor2014
zotero-key: 4FTJQXWM
zotero_uri: zotero://select/library/items/4FTJQXWM
published: '2014'
---

# Impact of acetylation on tumor metabolism

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/4FTJQXWM)
> - **PDF 附件**：[Zhao et al. - 2014 - Impact of acetylation on tumor metabolism.pdf](zotero://open-pdf/library/items/ULNC2FP5)
> - **Citekey**：`@zhaoImpactAcetylationTumor2014`

---

> [!abstract] 核心综述定位与理论贡献
> 本文由复旦大学雷群英（Qun-Ying Lei）团队发表于 *Molecular & Cellular Oncology*（2014），是蛋白赖氨酸乙酰化与肿瘤代谢交叉领域的经典系统综述。文章突破了“乙酰化仅属于细胞核组蛋白表观遗传修饰”的传统视野，围绕 **“代谢物（[[乙酰辅酶A|Acetyl-CoA]]）传感 → 组蛋白与癌/抑癌基因转录调控 → 代谢酶直接翻译后修饰 → 非代谢兼职功能与信号交叉对话”** 四大递进层次，系统整合了超过 4,000 种潜在乙酰化蛋白背景下的肿瘤代谢核心节点，重点阐明了赖氨酸乙酰化通过 **催化活性改变、[[泛素-蛋白酶体途径|UPS]] 双向稳定调控、[[分子伴侣介导的自噬|CMA]] 溶酶体降解及亚细胞核转位** 塑造肿瘤生物合成优势的分子机制，并评估了靶向 [[赖氨酸乙酰转移酶|KATs]] / [[赖氨酸去乙酰化酶|KDACs]] 的临床转化前景与局限。


## 1. 蛋白质赖氨酸乙酰化系统：书写器与擦除器的分子架构

蛋白质赖氨酸残基的 $\varepsilon$-氨基乙酰化是一种高度保守、动态可逆的翻译后修饰（PTM），由 **[[赖氨酸乙酰转移酶|KATs]]**（早期称 [[组蛋白乙酰转移酶|HATs]]）催化“书写”，由 **[[赖氨酸去乙酰化酶|KDACs]]**（早期称 [[组蛋白去乙酰化酶|HDACs]] 与 [[Sirtuins|SIRTs]]）催化“擦除”。从物理化学本质来看，乙酰基转移使原本在生理 pH 下带正电荷的赖氨酸侧链（$-\text{NH}_3^+$）转变为电中性的乙酰胺基团（$-\text{NHCOCH}_3$），同时显著增大空间位阻。这一微小的静电与构象翻转，既能松弛组蛋白与带负电 DNA 磷酸骨架的静电吸引，也能直接重塑非组蛋白的活性口袋、寡聚界面或蛋白互作表面。

### 1.1 乙酰化与去乙酰化的核心生化反应式

KATs 以 [[乙酰辅酶A|Acetyl-CoA]] 作为唯一乙酰基供体，将乙酰基共价转移至底物蛋白的赖氨酸 $\varepsilon$-氨基上：

$$\text{Protein-Lys-NH}_3^+ + \text{Acetyl-CoA} \xrightarrow{\text{KATs (HATs)}} \text{Protein-Lys-NH-COCH}_3 + \text{CoA-SH} + \text{H}^+$$

而两类 KDACs 采用了截然不同的热力学与辅因子机制：经典 Class I/II/IV HDACs 为 $\text{Zn}^{2+}$ 依赖性水解酶（`[背景补充]` 其催化核心含 $\text{Zn}^{2+}$ 离子），直接水解乙酰胺键释放乙酸；而 Class III Sirtuins（SIRTs）严格依赖氧化型烟酰胺腺嘌呤二核苷酸（$\text{NAD}^+$）作为共底物（`[背景补充]` 每去乙酰化 1 分子底物消耗 1 分子 $\text{NAD}^+$，生成烟酰胺 NAM 与 $2'\text{-O-acetyl-ADP-ribose}$），从而将蛋白质去乙酰化速率直接偶联至细胞能量与氧化还原状态（$\text{NAD}^+/\text{NADH}$ 比值）：

$$\text{Protein-Lys-NH-COCH}_3 + \text{H}_2\text{O} \xrightarrow{\text{Class I/II/IV HDACs (TSA 敏感)}} \text{Protein-Lys-NH}_3^+ + \text{CH}_3\text{COO}^-$$

$$\text{Protein-Lys-NH-COCH}_3 + \text{NAD}^+ \xrightarrow{\text{Class III SIRTs (NAM 敏感)}} \text{Protein-Lys-NH}_3^+ + \text{NAM} + 2'\text{-O-acetyl-ADP-ribose}\;\text{[背景补充]}$$

### 1.2 KATs 与 KDACs 家族分类、定位及肿瘤相关性全景对比

原文指出，自首个酵母组蛋白乙酰转移酶 HAT1 被报道以来，哺乳动物中已发现约 **19 个 HAT 家族成员**；而 HDACs 依据序列同源性与功能划分为 **4 大类（Class I–IV）**。以下基于原文正文严格整理两类修饰酶系统的核心特征：

| 酶系类别 | 家族 / 亚类 | 代表性成员 | 亚细胞定位 | 抑制剂敏感性 / 辅因子 | 核心功能特征与肿瘤关联（原文依据） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **KATs (HATs)** | **p300/CBP 亚家族** | p300、CBP (CREBBP) | 细胞核（为主，可调控胞质/核底物） | 依赖 Acetyl-CoA | ⭐ 研究最深入；通过松弛染色质及招募 RNA Pol II 激活转录；敲除致小鼠早期胚胎致死；p300 失活突变见于 **AML、前列腺癌、乳腺癌**；结合 c-Jun 及腺病毒癌蛋白 E1A |
| **KATs (HATs)** | **GNAT 家族** | GCN5、PCAF、Hat1、Elp3 (KAT9)、Hpa2/3、ATF-2、Nut1 | 核/质（PCAF 可与 p300/CBP 协同） | 依赖 Acetyl-CoA | 共享保守 HAT 催化结构域；乙酰化组蛋白 H2B/H3/H4 及 Fli1、p53、HIF-1α、PKM2 (K305)、ACLY、GAPDH、PTEN 等非组蛋白 |
| **KATs (HATs)** | **MYST 家族** | Tip60、MOZ、Ybf2 (Sas3)、Sas2、Esa1、MOF、MORF、HBO1 | 细胞核为主 | 依赖 Acetyl-CoA | 乙酰化组蛋白 H2A/H3/H4；**Tip60** 是首个被报道在人类中具有 HAT 活性的 MYST 成员，亦可乙酰化 Myc |
| **KATs (HATs)** | **核受体共激活因子及其他** | SRC-1、ACTR、TIF-2；TAFII250、TFIIIC、Rtt109、CLOCK；**ACAT1** | 核内（ACAT1 位于线粒体） | 依赖 Acetyl-CoA | SRC-1/ACTR/TIF-2 均与 p300/CBP 及 PCAF 互作；线粒体 **ACAT1** 在肿瘤中乙酰化 PDHA1 与 PDP1 |
| **KDACs (HDACs)** | **Class I（经典）** | HDAC1、HDAC2、HDAC3、HDAC8 | 均定位于细胞核（HDAC8 部分定位于胞质） | **TSA 敏感**，NAM 不敏感 | 酵母 Rpd3 同源，组织广泛表达；HDAC1 结合 pRb 并去乙酰化 p53；HDAC3 去乙酰化 NF-κB p65 与 STAT3 |
| **KDACs (HDACs)** | **Class II（经典）** | HDAC4、HDAC5、HDAC6、HDAC7、HDAC9、HDAC10 | 响应信号**核质穿梭** | **TSA 敏感**，NAM 不敏感 | 酵母 Hda1 同源；自身催化活性较弱，主要作为支架在大复合物中招募 Class I HDACs；**HDAC6** 突变关联阿尔茨海默病，过表达与肿瘤发生转移相关并去乙酰化 KRAS |
| **KDACs (HDACs)** | **Class III (Sirtuins)** | SIRT1–SIRT7 | **核**：SIRT1/2/6/7；**质**：SIRT1/2；**线粒体**：SIRT3/4/5 | **$\text{NAD}^+$ 依赖**；**NAM 敏感**，TSA 不敏感 | 进化保守且结构独立；调控代谢、衰老、凋亡、昼夜节律与线粒体生成；**SIRT4/5/6 兼具去乙酰化以外的催化活性**（如 SIRT4 具 ADP-核糖基转移酶活性，SIRT5 去丙二酰化/去琥珀酰化） |
| **KDACs (HDACs)** | **Class IV** | HDAC11 | 原文未报告 | 原文未报告（`[背景补充]` $\text{Zn}^{2+}$ 依赖） | 仅含 1 个典型成员，与其他 HDACs 仅存在 DNA 序列相似性 |


## 2. 肿瘤代谢重编程全景与原文献 Figure 1 深度解析

Otto Warburg 最早提出肿瘤代谢失调是癌症的核心特征之一：即使在常氧条件下，肿瘤细胞仍维持极高的糖酵解速率并将大量葡萄糖转化为乳酸，即著名的 **[[瓦伯格效应|Warburg effect]]**（有氧糖酵解）。原文首先纠正了 Warburg 早期的历史假设——==Warburg 曾推测氧化代谢的永久性损伤导致肿瘤转向糖酵解，但后续研究证明大多数肿瘤细胞并不存在氧化磷酸化（OXPHOS）缺陷==。肿瘤细胞之所以偏好低效产 ATP 的糖酵解，核心原因有二：其一，通过极高通量的葡萄糖摄取弥补单分子 ATP 产率不足；其二，更关键的是**将糖酵解与三羧酸循环（TCA）的中间产物分流至生物大分子从头合成**，以满足快速增殖对核酸、脂质与非必需氨基酸的巨大需求。

### 2.1 原文献 Figure 1 裁剪图与出版排版勘误精讲

![zhao2014a_fig1](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_fig1.webp)

> [!warning] 严谨学术勘误：原文献 Figure 1 与 Figure 2 图注排版互换
> 经逐页核对原 PDF（第 2 页与第 7 页）及正文引用位置（第 3 页与第 6 页），原文献出版排版时发生了**图注错位（Publisher Typesetting Erratum）**：
> - 第 2 页展示的图像（即上方 `zhao2014a_fig1.webp`）实际描绘的是 **“肿瘤代谢为生物大分子合成提供前体（红=核苷酸、绿=脂肪酸、蓝=氨基酸）”**，与正文第 3 页 `(Fig. 1)` 的全部引用完全吻合，但其下方印刷的却是代谢酶乙酰化的图注（原本应属于第 7 页的图）。
> - 第 7 页展示的图像（见下文 `zhao2014a_fig2.webp`）实际描绘的是 **“乙酰化调控肿瘤代谢核心酶（红圈=激活/稳定、蓝圈=抑制/降解）”**，与正文第 6 页末 `(Fig. 2)` 的引用吻合，但其下方印刷的却是大分子前体合成的图注。本笔记严格保留原图原貌，并在精讲中按正文真实科学逻辑予以校正。

**Figure 1 逐通路代谢分流精讲（对应正文 Tumor Metabolism 第 3 页）：**

1. **红色通路（核苷酸与一碳/氧化还原耦合）**：糖酵解上游的 6-磷酸葡萄糖（G6P）、6-磷酸果糖（F6P）和 3-磷酸甘油醛（G3P）进入 **[[磷酸戊糖途径|PPP]]**，一方面生成 **核糖-5-磷酸（Ribose 5-phosphate）** 直接供给 DNA/RNA 合成（同时可衍生组氨酸 Histidine），另一方面生成大量 **[[还原型烟酰胺腺嘌呤二核苷酸磷酸|NADPH]]**，既用于清除胞内 [[活性氧|ROS]] 防止细胞凋亡，又为新分裂细胞膜脂质合成提供还原力。
2. **绿色通路（脂质与三酰甘油骨架合成）**：糖酵解中间产物磷酸二羟丙酮（DHAP）转化为 **3-磷酸甘油（Glycerol-3-phosphate）**，经磷脂酸（Phosphatidic acid）途径提供三酰甘油骨架；同时，线粒体 TCA 循环中的 **柠檬酸（Citrate）** 转运至胞质裂解产生 **Acetyl-CoA**，在 PPP 提供的 NADPH 配合下驱动脂肪酸从头合成。
3. **蓝色通路（非必需氨基酸与叶酸循环）**：3-磷酸甘油酸（3-PGA）进入从头 **丝氨酸（Serine）** 生物合成，进一步生成甘氨酸/半胱氨酸并向 **叶酸循环（Folate cycle）** 输送葡萄糖来源碳单位，既供给嘌呤合成又通过谷胱甘肽维持 $\text{NADPH}/\text{NADP}^+$ 稳态；此外，PEP 衍生芳香族氨基酸（Trp/Phe/Tyr），丙酮酸衍生 Ala/Val/Leu，草酰乙酸（OAA）经天冬氨酸（Aspartate）衍生 Asn/Met/Thr/Lys/Ile，α-酮戊二酸（α-KG）经谷氨酸（Glutamic acid）衍生 Gln/Pro/Arg。其中谷氨酰胺、甘氨酸和天冬氨酸又是核苷酸合成的必需氮/碳供体。
4. **[[回补反应|Anaplerosis]] 与 [[谷氨酰胺成瘾|Glutamine addiction]]**：生物合成对 TCA 中间产物的持续抽离（Cataplerosis）必须依靠 5 条经典回补反应补充：① 丙酮酸羧化酶催化丙酮酸生成草酰乙酸；② 天冬氨酸转氨酶可逆转化天冬氨酸为草酰乙酸；③ 谷氨酸脱氢酶（GDH）催化谷氨酸生成 α-KG；④ 奇数链脂肪酸氧化生成琥珀酰辅酶 A；⑤ 腺苷酸琥珀酸裂解生成延胡索酸。在胰腺癌、胶质母细胞瘤（GBM）、急性髓系白血病（AML）和小细胞肺癌（SCLC）中，肿瘤表现出强烈的**谷氨酰胺成瘾**，利用谷氨酰胺分解（Glutaminolysis）生成谷氨酸及 α-KG 维持从 α-KG 到柠檬酸的截断 TCA 运转。

### 2.2 代谢失调的“起始致癌作用”与致癌代谢物（Oncometabolites）

原文特别强调了肿瘤代谢研究范式的演进——**代谢失调不仅是肿瘤发生的被动结果，更是早于肿瘤形成的起始驱动力**：
- **缺糖诱发驱动基因突变**：Yun et al. (2009) 首次证明，葡萄糖匮乏选择压力可促使野生型 *KRAS* 细胞获得 *KRAS* 和 *BRAF* 激活突变。
- **活体分子影像先兆**：$^{13}\text{C}$ 标记丙酮酸分子影像证实，糖酵解通量改变发生于 c-Myc 诱导肿瘤形成与消退之前。
- **[[致癌代谢物|Oncometabolites]] 的表观劫持**：TCA 循环酶 [[延胡索酸水合酶|FH]]、[[琥珀酸脱氢酶|SDH]] 和 [[异柠檬酸脱氢酶|IDH]] 发生功能失活（或 IDH 新功能获得）突变后，分别导致 **延胡索酸（Fumarate）、琥珀酸（Succinate）和 2-羟基戊二酸（2-HG）** 异常蓄积，竞争性抑制 **α-KG 依赖性双加氧酶**（如 DNA/组蛋白去甲基化酶），直接重塑表观遗传并驱动成瘤。


## 3. 乙酰辅酶 A 代谢传感与组蛋白乙酰化调控轴

细胞如何将胞外营养丰度与致癌信号实时翻译为染色质开放度？原文指出，==**核质 [[乙酰辅酶A|Acetyl-CoA]] 池的动态水平充当了连接细胞代谢状态与组蛋白乙酰化的核心“代谢传感器”**==。这一直觉类似于液压伺服系统：KATs（尤其是 p300 等）对底物 Acetyl-CoA 的生理浓度波动高度敏感，当致癌信号打开核内 Acetyl-CoA 的供给阀门时，组蛋白乙酰化随之水涨船高，直接推动增殖与糖酵解基因程序开启；反之，Acetyl-CoA 耗竭则迅速抑制 p300 活性，解除其对细胞自噬的抑制以应对营养危机。

![zhao2014a_illust1_acetyl_coa_epigenetic_axis](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_illust1_acetyl_coa_epigenetic_axis.webp)

> [!tip] 原理插图导读
> 上图系统拆解了 Zhao et al. (2014) 综述的底层控制论架构：左侧汇总了驱动核质 Acetyl-CoA 供应的三大引擎（**ACLY 核转位、PDC 细胞周期依赖性核转位、AceS1/2 乙酸挽救途径**）；中间对照了约 19 个 KATs 与 4 大类 KDACs 的亚细胞分区及抑制剂谱（TSA vs NAM）；右侧映射了乙酰化信号经由组蛋白、癌/抑癌基因到代谢酶的三层级联输出。

### 3.1 核内 Acetyl-CoA 供应双引擎与表观先兆

原文重点引述了三项奠基性研究，勾勒出肿瘤细胞维持高水平核内 Acetyl-CoA 的双引擎机制：

1. **致癌 KRAS/AKT → 核转位 [[ATP-柠檬酸裂解酶|ACLY]] 轴**：
   - Wellen et al. (2009) 发现，ACLY 催化葡萄糖来源的柠檬酸裂解生成 Acetyl-CoA，是生长因子刺激和细胞分化过程中组蛋白乙酰化升高的必需条件；**ACLY 可转位进入细胞核**，原位生成 Acetyl-CoA 诱导组蛋白乙酰化，进而上调肿瘤糖酵解基因表达：
     $$\text{Citrate} + \text{ATP} + \text{CoA-SH} \xrightarrow{\text{ACLY}} \text{Acetyl-CoA} + \text{Oxaloacetate} + \text{ADP} + \text{P}_i$$
   - Lee et al. (2014) 进一步证明，致癌突变 **KRAS** 或 **AKT** 激活通过 ACLY 刺激核内 Acetyl-CoA 水平升高，==在胶质瘤和前列腺癌中，AKT 依赖的全局组蛋白乙酰化重塑甚至早于肿瘤组织学发生==。
2. **细胞周期依赖性核转位 [[丙酮酸脱氢酶复合物|PDC]] 轴**：
   - Sutendra et al. (2014) 揭示了独立于 ACLY 的第二条核内供应途径：线粒体 PDC 可在细胞周期调控下整体转位至细胞核，原位将丙酮酸氧化脱羧生成 Acetyl-CoA；敲低核内 PDC 会显著降低核内 Acetyl-CoA 合成及核心组蛋白乙酰化水平：
     $$\text{Pyruvate} + \text{CoA-SH} + \text{NAD}^+ \xrightarrow{\text{Nuclear PDC}} \text{Acetyl-CoA} + \text{CO}_2 + \text{NADH} + \text{H}^+$$
3. **代谢中间体对 HDAC 与自噬的调控**：
   - 早在 1977 年之前即发现短链脂肪酸 **正丁酸（n-butyrate）** 可在神经母细胞瘤、HeLa 等肿瘤细胞中提高组蛋白乙酰化水平，进而抑制增殖并改变 DNA 含量与细胞形态。
   - Mariño et al. (2014) 证实，胞质 Acetyl-CoA 耗竭会直接削弱 **p300** 的乙酰转移酶活性，从而解除 p300 对细胞自噬（Autophagy）的抑制效应。

```mermaid
flowchart LR
    S["营养与致癌信号<br/>(高糖 / 生长因子 / KRAS / AKT)"] --> A1["线粒体柠檬酸外排<br/>Citrate 穿梭"]
    S --> A2["细胞周期信号驱动<br/>线粒体 PDC 核转位"]
    S --> A3["外源乙酸摄取<br/>(AceS1 / AceS2)"]
    A1 --> N1["核内 ACLY 裂解<br/>(原位生成核 Acetyl-CoA)"]
    A2 --> N2["核内 PDC 脱羧<br/>(原位生成核 Acetyl-CoA)"]
    A3 --> C1["胞质/线粒体 Acetyl-CoA 池"]
    N1 --> Pool["核内 Acetyl-CoA 传感器<br/>(决定 KATs/p300 活性阈值)"]
    N2 --> Pool
    Pool --> H["组蛋白 Lys 乙酰化<br/>(正电荷中和 -> 染色质松弛)"]
    Pool --> Auto["Acetyl-CoA 耗竭 -> p300 失活<br/>-> 解除对细胞自噬的抑制"]
    H --> Tx["激活糖酵解与增殖基因转录<br/>(早于胶质瘤/前列腺癌发生)"]
```


## 4. 癌基因与抑癌基因的乙酰化调控（原文献 Table 1 深度解析）

肿瘤代谢重编程的转录蓝图由上游癌基因与抑癌基因共同执笔。原文通过 Table 1 及第五节系统总结了 **3 个核心癌基因（HIF-1α、Myc、KRAS）** 与 **3 个经典抑癌基因（p53、pRb、PTEN）** 如何被赖氨酸乙酰化精密修饰，进而重塑肿瘤碳氮流。

| 基因 / 蛋白 | 类别 | 关联肿瘤（原文 Table 1） | 乙酰化位点 | 乙酰转移酶 (KATs/HATs) | 去乙酰化酶 (KDACs/HDACs) | 乙酰化分子机制与肿瘤代谢效应 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[[缺氧诱导因子-1|HIF-1α]]** | 癌基因 | 肾细胞癌、乳腺癌 | **K674** | PCAF | **SIRT1** | 调控 >80 个基因（GLUT1、HK、MCT4、LDH-A、PDK1）；PCAF 乙酰化延迟 HIF-1α 降解；**缺氧下 SIRT1 下调**，解除其对 p300 招募的阻断，强效激活无氧糖酵解 |
| **[[Myc]]** | 癌基因 | 淋巴瘤、乳腺癌 | **K323、K417** | p300、CBP、GCN5、PCAF、TIP60 | 原文未报告（Table 1 标 `—`） | 结合 10–15% 启动子，激活 GLUT1/MCT1/LDH-A/PDK、线粒体/核糖体/核酸/脂质合成及谷氨酰胺转运体；乙酰化可阻断泛素降解稳定 Myc，但 p300/CBP 存在“共激活稳定 vs 乙酰化促失稳”双重效应 |
| **[[KRAS]]** | 癌基因 | 肺癌、胰腺癌、结肠癌 | **K104** | 原文未报告（Table 1 标 `—`） | **HDAC6、SIRT2** | ⭐ **抑癌性乙酰化**：K104 乙酰化干扰 GEF 介导的核苷酸交换，削弱 KRAS 转化活性并抑制肿瘤生长；抑制 HDAC6/SIRT2 可遏制 KRAS 激活突变肿瘤（如促 PPP/己糖胺途径的 KRAS G12D） |
| **[[p53]]** | 抑癌基因 | 胰腺癌、乳腺癌、肺癌 | **K305、K320、K370、K372、K373、K381、K382** | p300/CBP（K305/370/372/373/381/382）；PCAF（K320） | **SIRT1**（K382）；正文第 2 页另提 **HDAC1** | 经 TIGAR、SCO2、PGM 调控糖酵解/OXPHOS/PPP/脂质代谢；乙酰化增强 DNA 结合力并竞争性阻断泛素-蛋白酶体降解；小鼠 K320 同源位点去乙酰化反而增强 DNA 损伤后凋亡 |
| **[[视网膜母细胞瘤蛋白|pRb]]** | 抑癌基因 | 乳腺癌、前列腺癌 | **K873、K874** | p300/CBP（腺病毒 E1A 刺激） | **HDAC1** | 调控糖耐量、谷胱甘肽及中心碳/脂质/核苷酸代谢基因；K873/K874 乙酰化**阻断 CDK 磷酸化**，将 pRb 锁定于活性抑癌状态，并参与 DNA 损伤信号通路 |
| **[[PTEN]]** | 抑癌基因 | 胶质母细胞瘤、乳腺癌、肺癌、前列腺癌 | **K125、K128、K402** | CBP（K402）；PCAF（K125、K128） | **SIRT1**（K402） | 促进 OXPHOS 并抑制糖酵解（前列腺癌诊断时高达 70% 缺失单等位基因；新发现通路成员 ENTPD5 促 Warburg 效应）；K402 调控与 PDZ 结构域蛋白互作；**K125/K128 乙酰化干扰对 PIP3 的催化特异性，降低 PTEN 抑癌活性** |

> [!info] 细读纠偏：Myc 调控 GLS1 的原文文本提示
> 在正文第 5 页讨论 Myc 代谢功能时，原文表述为 *"Myc stimulates glutamine transporters but inhibits glutaminase (GLS1) to support the glutamine addiction of cancer cells"*。`[背景补充]` 根据肿瘤代谢经典文献（如 Gao et al., *Nature* 2009），Myc 实际上是通过**抑制 miR-23a/b 来上调（激活）GLS1 表达**以驱动谷氨酰胺分解，原文此处的 *"inhibits"* 极可能为撰写笔误（错把抑制 miR-23a/b 简写为抑制 GLS1），学习时应以真实分子机制为准。


## 5. 代谢酶赖氨酸乙酰化的四大分子机制与核心通路全景

截至 2014 年，四项标志性的乙酰化蛋白质组学研究（包括复旦赵世民/管坤良/雷群英团队及 Choudhary 等的工作）已在不同细胞系和器官组织中鉴定出 **超过 4,000 种潜在乙酰化蛋白**，其中绝大多数为非组蛋白。令人震撼的是，==糖酵解、糖异生、TCA 循环、脂肪酸 β-氧化、尿素循环、氮代谢及糖原代谢中的几乎所有关键酶均存在赖氨酸乙酰化修饰==。

### 5.1 赖氨酸乙酰化调控代谢酶的四大分子模式

原文在 *Control of Metabolic Enzymes by Acetylation* 与 *Future Prospects* 两节中，将乙酰化对代谢酶的调控高度提炼为四大分子模式，我们用以下插图与 Mermaid 决策树进行机制拆解：

![zhao2014a_illust3_three_ptm_mechanisms](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_illust3_three_ptm_mechanisms.webp)

> [!tip] 原理插图导读
> 上图将乙酰化调控代谢酶的机制按时间尺度与空间维度拆解为四象限：**模式 I（催化活性直接调控）**通过中和电荷直接改变底物结合、二聚化或变构激活；**模式 II（UPS 双向调控）**揭示乙酰化既可“占位防泛素化（稳定）”亦可“招募 E3 促泛素化（降解）”；**模式 III（CMA 溶酶体降解）**展示雷群英团队在 PKM2 与 LDH-A 上发现的 HSC70 依赖性溶酶体清除机制；**模式 IV（核转位非代谢功能）**则揭示了 PKM2 (K433) 与 GAPDH 从胞质代谢酶向核内激酶/转录辅因子的跨界跃迁。

```mermaid
flowchart TD
    Root["代谢酶赖氨酸 ε-氨基乙酰化<br/>(正电荷中和 + 空间位阻增加)"] --> M1["模式 I: 催化活性直接改变"]
    Root --> M2["模式 II: UPS 泛素-蛋白酶体双向调控"]
    Root --> M3["模式 III: CMA 伴侣介导自噬降解"]
    Root --> M4["模式 IV: 亚细胞重定位与非代谢功能"]

    M1 --> M1a["阻断底物进入/活性位点中和<br/>(OTC K88 / PGAM2 K100 / SDHA)"]
    M1 --> M1b["破坏活性寡聚体组装<br/>(G6PD K403 阻断二聚化)"]
    M1 --> M1c["拮抗变构激活剂或招募激酶<br/>(PKM2 K433 阻 FBP / PDHA1 K321 招 PDK1)"]

    M2 --> M2a["竞争同一 Lys 阻断泛素化 -> 蛋白稳定<br/>(ACLY K540/546/554 / SPHK1 / p53)"]
    M2 --> M2b["作为信号招募 E3 连接酶 UBR5 -> 蛋白降解<br/>(PEPCK1)"]

    M3 --> M3a["增强与伴侣蛋白 HSC70 结合 -> 溶酶体降解<br/>(PKM2 K305 促增殖 / LDH-A K5 抑迁移)"]

    M4 --> M4a["入核转变为蛋白激酶与转录辅因子<br/>(PKM2 K433 促 H3/STAT3 磷酸化 / GAPDH 入核)"]
```

### 5.2 原文献 Figure 2 裁剪图与暗底色印刷瑕疵还原

![zhao2014a_fig2](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_fig2.webp)

**Figure 2 逐区域精讲与原图印刷勘误说明（对应正文第 6–9 页）：**

1. **视觉与印刷勘误说明**：
   - 如前所述，此图下方图注实际与 Figure 1 对调，其真实科学含义为 **“乙酰化调控肿瘤核心代谢关键酶（红圈 = 乙酰化激活酶活或增强蛋白稳定性；蓝圈 = 乙酰化抑制酶活或促进蛋白降解）”**。
   - 原 PDF 出版文件右侧附带了一张 **8 行关键酶催化反应式对照表**，但因出版社透明图层/暗底色叠加瑕疵导致文字极暗几乎难以肉眼辨识。经高倍放大核对，右侧表格由上至下依次列出了 **GAPDH、PKM2、G6PD、MDH、SDHA、SOD2、AceS、SPHK1** 的核心催化反应式（我们在下文的原理拆解图 2 及表 3 中予以清晰重构）。
2. **左侧代谢通路图谱的核心对比逻辑**：
   - **红圈家族（6 个酶，乙酰化激活或稳定）**：`GAPDH`、`PGAM1`、`MDH`、`ACLY`、`EHHADH`、`SPHK1`。它们在高营养（高糖或高脂肪酸）条件下受乙酰化激活或稳定，维持糖酵解中段通量、TCA 苹果酸-草酰乙酸流、从头脂质合成、β-氧化及 S1P 促生存信号。
   - **蓝圈家族（10 个酶，乙酰化抑制或降解）**：`G6PD`、`PGAM2`、`PKM2`、`LDH-A`、`PDHA1`、`IDH2`、`SDHA`、`GDH`、`AceS`、`SOD2`。其中值得深度玩味的是 **“抑制酶活却促进肿瘤生长”的反向代谢逻辑**：==在高糖条件下，PKM2 (K305) 和 PDHA1 (K321) 被乙酰化抑制，恰如在糖酵解下游筑起两道“节流堤坝”==，强行阻断丙酮酸进入 TCA 彻底氧化，迫使上游糖酵解中间产物蓄积并溢流至 PPP、丝氨酸/叶酸循环及脂质合成旁路；相反，**LDH-A (K5)**、**G6PD (K403)** 与 **SOD2** 的乙酰化抑制则会削弱 $\text{NAD}^+$ 再生或抗氧化防线，因此肿瘤细胞在进展过程中（如胰腺癌早期）往往通过**降低 LDH-A K5 乙酰化**或依赖 **SIRT2/SIRT3 去乙酰化** 来解除抑制。

![zhao2014a_illust2_metabolic_enzyme_acetylation_map](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_illust2_metabolic_enzyme_acetylation_map.webp)

> [!tip] 原理插图导读
> 上图为原文献 Figure 2 的**高清晰度修正与补全版**。三列分别对应“糖酵解与 PPP”、“PDC 门控、TCA 与谷氨酰胺”及“脂质、乙酸、ROS 与尿素循环”，将原文散落于第 6–9 页的所有乙酰化位点、KAT/KDAC 配对、诱导信号（高糖、ROS、热量限制、EGF、脂肪酸）及临床肿瘤表型（肺癌 ACLY↑、结直肠癌 EHHADH↑、胰腺癌早期 LDH-A K5 乙酰化↓）整合于同一视野。

### 5.3 肿瘤核心代谢酶乙酰化全参数对照表（零幻觉精确提取）

下表严格核对自原文第 6–9 页正文，凡原文未交代的具体位点或调控酶均标注“原文未报告”：

| 代谢通路 | 关键代谢酶 | 乙酰化位点 | 乙酰转移酶 (KAT) | 去乙酰化酶 (KDAC) | 诱导/调控信号 | 乙酰化分子机制与肿瘤代谢效应 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **糖酵解** | **GAPDH** | **K254**（核转位位点原文未报告） | **PCAF**（介导核转位；K254 的 KAT 原文未报告） | 原文未报告（TSA 促核蓄积） | **高糖浓度**；沙门氏菌中响应葡萄糖/乙酸 | K254 乙酰化**增强催化活性**，加速肿瘤生长；PCAF 乙酰化驱动其入核执行凋亡、转录、核膜融合与端粒维持功能 |
| **糖酵解** | **PGAM1** | 原文未报告 | 原文未报告 | **SIRT1** | 葡萄糖限制升高 SIRT1 致去乙酰化 | 乙酰化**增强催化活性**，刺激糖酵解通量；葡萄糖限制时被 SIRT1 去乙酰化而减活 |
| **糖酵解** | **PGAM2** | **K100**（细菌至哺乳动物严格保守活性位点） | 原文未报告 | **SIRT2** | **ROS** 促进 PGAM2 与 SIRT2 结合 | K100 乙酰化**抑制活性**，降低胞内 NADPH 生成，抑制细胞增殖与肿瘤生长；ROS 促 SIRT2 去乙酰化激活之 |
| **糖酵解** | **PKM2** | **K305**；**K433**（PKM2 特异，接触 FBP） | K305: **PCAF**；K433: **p300** | 原文未报告 | K305 受**高糖**刺激增强与 PCAF 结合 | ⭐ **双位点差异调控**：K305 降活并促 **HSC70-CMA 溶酶体降解**，蓄积上游中间产物促肿瘤生长；K433 阻断变构激活剂 **FBP** 结合，促核蓄积与**蛋白激酶活性**（促增殖成瘤） |
| **糖酵解** | **LDH-A** | **K5** | 原文未报告 | 原文未报告 | **人胰腺癌发生早期 K5 乙酰化显著降低** | K5 乙酰化**抑制酶活**并靶向 **HSC70-CMA 溶酶体降解**，抑制肿瘤迁移与生长；胰腺癌早期 K5 低乙酰化导致 LDH-A 蓄积与酸化微环境 |
| **糖异生** | **PEPCK1** | 原文未报告 | 原文未报告 | 原文未报告 | 原文未报告 | 乙酰化刺激其与 E3 泛素连接酶 **UBR5** 结合，促进泛素化与**蛋白酶体降解** |
| **PPP** | **G6PD** | **K403** | **KAT9 / ELP3**（潜在） | **SIRT2** | 氧化应激 | K403 乙酰化**阻止活性二聚体形成致催化活性完全丧失**；SIRT2 去乙酰化激活 PPP 供应 NADPH 抵御氧化损伤（在多发性骨髓瘤、CLL、胃癌中常过表达） |
| **PDC 门控** | **PDHA1 & PDP1** | PDHA1: **K321**；PDP1: **K202** | **ACAT1** | **SIRT3** | **EGF 刺激**及多种人肿瘤细胞 | ⭐ **双重锁死丙酮酸入 TCA**：PDHA1 K321 乙酰化招募 **PDK1** 磷酸化失活；PDP1 K202 乙酰化削弱其与 PDHA1 结合，共同强化糖酵解与肿瘤生长 |
| **TCA 循环** | **IDH2** | 原文未报告 | 原文未报告 | **SIRT3** | **热量限制**（Caloric restriction） | 乙酰化抑制异柠檬酸脱羧为 α-KG；热量限制下 SIRT3 去乙酰化激活 IDH2，升高 NADPH 抵御氧化损伤 |
| **TCA 循环** | **MDH** | **K185、K301、K307、K314** | 原文未报告 | 原文未报告 | **高糖浓度** | 高糖诱导 4 个位点乙酰化（原图 2 标为红圈激活/稳定），维持 TCA 通量 |
| **TCA/OXPHOS** | **SDHA** | 4 个位于亲水表面的 Lys（具体编号原文未报告） | 原文未报告 | **SIRT3** | 原文未报告 | 亲水表面 4 个 Lys 乙酰化**阻碍底物进入活性中心**；SIRT3 去乙酰化激活复合物 II 活性；产物琥珀酸具表观调控潜能 |
| **脂质合成** | **ACLY** | **K540、K546、K554** | **PCAF** | **SIRT2** | **高糖刺激**；**人肺癌中乙酰化升高** | 乙酰化竞争性阻断同一位点的泛素化降解，**稳定 ACLY 蛋白**，促进从头脂质合成、细胞增殖与肿瘤生长 |
| **脂肪酸 β-氧化** | **EHHADH** | **K165、K171、K346、K584** | 原文未报告 | 原文未报告 | **培养基中的脂肪酸**刺激；结直肠癌过表达 | 4 个位点乙酰化使双功能酶活性**最高提升 80%**，响应外源脂肪酸供应动态增强 β-氧化 |
| **鞘脂代谢** | **SPHK1** | 原文未报告 | **p300 / CBP** | 原文未报告 | 原文未报告 | 乙酰化与泛素化竞争相同 Lys，阻断泛素化降解而**稳定 SPHK1**，促进促癌信号分子 **S1P**（Sphingosine 1-phosphate）蓄积 |
| **谷氨酰胺代谢** | **GDH** | 原文未报告 | 原文未报告 | **SIRT3**（去乙酰激活）；**SIRT4**（ADP-核糖基化抑制） | 热量限制调节乙酰化 | 催化谷氨酸可逆生成 α-KG 回补截断 TCA；SIRT3 去乙酰化激活，SIRT4 经 $\text{NAD}^+$ 依赖 ADP-核糖基化抑制；抑制 GDH 使胶质瘤对缺糖敏感 |
| **乙酸代谢** | **AceS1 (质) / AceS2 (线粒体)** | 细菌 K609；哺乳动物 AceS1 **K661**（AceS2 位点原文未报告） | 细菌 **PAT**（体外）；哺乳动物 KAT 原文未报告 | AceS1: **SIRT1**；AceS2: **SIRT3**（细菌为 CobB） | 肿瘤利用乙酸作为碳源 | 首个被发现受乙酰化调控的代谢酶；乙酰化强效**抑制催化活性**；SIRT1/SIRT3 去乙酰化分别激活胞质脂质合成与线粒体 TCA 供能 |
| **ROS 清除** | **SOD2** | 3 项研究报道了不同 Lys 位点（原文未列具体编号） | 原文未报告 | **SIRT3** | **氧化应激** | 催化超氧阴离子（$\text{O}_2^-$）歧化为 $\text{O}_2$ 与 $\text{H}_2\text{O}_2$；乙酰化抑活，氧化应激下 SIRT3 去乙酰化激活 SOD2 清除 ROS，体现 SIRT3 的抑癌机制 |
| **尿素循环** | **OTC** | **K88**（位于底物结合活性中心） | 原文未报告 | 原文未报告 | 原文未报告 | 乙酰化中和 K88 正电荷，**降低底物结合亲和力**，抑制催化活性 |

> [!warning] 细读纠偏：正文两处酶学表型描述笔误提示
> 1. **PGAM 抑制表型（第 6 页）**：原文写 *"Inhibition of PGAM by RNA interference or small molecules induces cell proliferation and tumor growth"*，结合紧随其后的 *"PGAM activity is commonly upregulated in tumor cells"* 以及 PGAM2 K100 乙酰化抑活后 *"inhibited cell proliferation and tumor growth"*，此处 *"induces"* 明显为 **"inhibits"** 之笔误。
> 2. **SIRT4 缺失细胞中 GDH 活性（第 8 页）**：原文前句指出 SIRT4 介导的 ADP-核糖基化 *"appears to inhibit GDH activity"*，但后句写成 *"GDH activity is significantly decreased in Sirt4-deficient cells"*。`[背景补充]` 根据 Haigis et al. (*Cell* 2006) 原文，SIRT4 缺失解除对 GDH 的抑制，GDH 活性应**显著升高（increased）**，原文此处亦属笔误。

### 5.4 核心代谢酶催化反应式精选

为弥补原文献 Figure 2 右侧暗底色表格的可读性缺陷，以下列出涉及肿瘤核心碳流、还原力与 ROS 稳态的代表性催化反应式：

$$\text{G6P} + \text{NADP}^+ \xrightarrow{\text{G6PD (K403 乙酰化抑制)}} \text{6-Phospho-D-glucono-1,5-lactone} + \text{NADPH} + \text{H}^+$$

$$\text{Pyruvate} + \text{NADH} + \text{H}^+ \xrightarrow{\text{LDH-A (K5 乙酰化抑活/CMA降解)}} \text{Lactate} + \text{NAD}^+$$

$$\text{Acetate} + \text{CoA-SH} + \text{ATP} \xrightarrow{\text{AceS1 (K661) / AceS2}} \text{Acetyl-CoA} + \text{AMP} + \text{PP}_i$$

$$2\,\text{O}_2^{\cdot-} + 2\,\text{H}^+ \xrightarrow{\text{SOD2 (SIRT3 去乙酰化激活)}} \text{O}_2 + \text{H}_2\text{O}_2$$


## 6. 前沿拓展：代谢酶“非代谢功能”、致癌信号网络与临床转化评估

原文在 *Future Prospects* 章节将视角从纯代谢通量拓展至更广阔的肿瘤细胞生物学网络，系统剖析了 **代谢酶的核内兼职功能（Non-metabolic / Moonlighting functions）**、**四大致癌信号通路的乙酰化调控** 以及 **靶向 KAT/KDAC 的临床前景与瓶颈**。

![zhao2014a_illust4_oncogene_tsg_therapy_landscape](../attachments/Zotero/zhaoImpactAcetylationTumor2014/zhao2014a_illust4_oncogene_tsg_therapy_landscape.webp)

> [!tip] 原理插图导读
> 上图将原文献的上游转录节点（Table 1 癌基因/抑癌基因）、中游四大信号通路（NF-κB、STAT、Wnt/β-catenin、EGFR）与下游临床转化策略（HDACi 如 SAHA、HDACi + EGFRi 联合克服耐药、代谢合成致死靶点及 Sirtuins 双刃剑局限）串联为完整的转化医学全景视图。

### 6.1 代谢酶的“非代谢兼职功能”（Non-Metabolic Functions）

1. **PKM2 的核内蛋白激酶与转录辅因子角色（乙酰化驱动的功能跃迁）**：
   - 雷群英团队发现 **p300 乙酰化 PKM2 特异性位点 K433**（直接接触变构激活剂 FBP），阻断 FBP 结合使 PKM2 脱离高活性的四聚体代谢态，转而**蓄积于细胞核并发挥蛋白激酶活性**，驱动细胞增殖与成瘤。
   - 核内 PKM2 的四大非代谢下游：① 与 **HIF-1α** 互作反式激活糖酵解重编程基因（Luo et al.）；② 在 **EGFR** 激活下入核结合 **β-catenin** 激活 *Cyclin D1* 表达（Yang et al.）；③ 以同源二聚体形式直接磷酸化 **STAT3**（Gao et al.）；④ 在 EGFR 激活下直接磷酸化 **组蛋白 H3** 激活癌基因转录。
2. **GAPDH 核转位**：受 **PCAF** 乙酰化及 HDAC 抑制剂 **TSA** 诱导在细胞核蓄积，广泛参与细胞凋亡、转录调控、核膜融合及端粒结构维持。
3. **TPI（磷酸丙糖异构酶）非催化功能启示**：果蝇 TPI *sugarkill* 突变体（模拟人 TPI 缺陷神经症状）可被**催化完全失活的 TPI 突变体遗传互补**，证明经典代谢酶演化出了独立于催化活性的结构或信号功能。

### 6.2 致癌信号通路的乙酰化交叉对话

| 信号通路 | 核心底物与乙酰化位点 | KATs / KDACs | 分子机制与肿瘤生物学/耐药意义 |
| :--- | :--- | :--- | :--- |
| **[[NF-κB]] 通路** | RelA / **p65**（**K218、K221、K310**） | KAT: p300/CBP、PCAF；KDAC: **HDAC3** | 乙酰化增强 p65 与 DNA 结合及转录激活；HDAC3 去乙酰化促其与抑制蛋白重新结合并核输出；**HDACi 的抗肿瘤效应部分依赖调控 NF-κB 凋亡靶基因转录** |
| **[[STAT信号通路|STAT 家族]]** | **STAT3 (K685)**；**STAT1 (K410、K413)** | KAT: CBP/p300；KDAC: **HDAC3**（针对 STAT3） | STAT3 K685 乙酰化促进二聚化、DNA 结合及 *Cyclin D1* / *Bcl-xL* 转录；黑色素瘤中 CBP 乙酰化 STAT1 诱导凋亡，且乙酰化 STAT1 优先结合 p65 增强 NF-κB 靶基因转录 |
| **[[Wnt/β-catenin通路|Wnt 通路]]** | **β-catenin (K49)**；线虫 LEF/TCF 同源蛋白 **POP-1** | KAT: **CBP**（β-catenin K49） | 乙酰化增强 POP-1 核滞留；β-catenin K49 位于肿瘤高频突变区，K49 突变增强其激活 *c-Myc* 的能力，耦联 Wnt 驱动的糖酵解代谢重编程 |
| **[[EGFR]] 信号** | **EGFR**（具体位点原文未报告） | KAT: **CBP** | ⭐ **临床耐药关键机制**：CBP 乙酰化 EGFR 并调控其酪氨酸磷酸化水平，==该交叉对话直接介导肿瘤细胞对 HDAC 抑制剂产生耐药；**HDACi 与 EGFR 抑制剂联用**可显著增强治疗效果== |

### 6.3 靶向 KAT/KDAC 与肿瘤代谢的治疗前景与核心局限

综合原文第 4 页（Tumor Metabolism 靶向策略）与第 10 页（Future Prospects 总结），靶向乙酰化与肿瘤代谢的临床转化呈现 **“多维机会与深层瓶颈并存”** 的格局：

```mermaid
flowchart LR
    T["肿瘤乙酰化与代谢靶向策略"] --> S1["表观/KDAC 靶向药物"]
    T --> S2["直接靶向代谢脆弱性"]
    T --> L["核心临床转化局限"]

    S1 --> S1a["FDA 已批准 HDACi<br/>(如 SAHA 逆转转化表型)"]
    S1 --> S1b["联合用药克服耐药<br/>(HDACi + EGFRi 阻断 EGFR 磷酸化代偿)"]
    S1 --> S1c["精准亚型抑制<br/>(抑 HDAC6/SIRT2 锁死 KRAS K104 失活)"]

    S2 --> S2a["旁观者缺失合成致死<br/>(ENO1 缺失 GBM 靶向 ENO2)"]
    S2 --> S2b["关键酶小分子抑制<br/>(3-BP 抑 HK2 / 抑 PDK1 / 抑 LDH-A / 突变 IDH1i)"]
    S2 --> S2c["营养剥夺策略<br/>(谷氨酰胺成瘾肿瘤剥夺靶向)"]

    L --> L1["Sirtuins 背景依赖性双刃剑<br/>(同一 SIRT 可在不同语境充当癌基因或抑癌基因)"]
    L --> L2["修饰网络极度复杂<br/>(>4,000 底物 + 与磷酸化/泛素化多维耦合)"]
    L --> L3["机制因果链待补全<br/>(Myc 双重效应 / KRAS K104 下游代谢 / TCA 酶成瘤证据)"]
```

1. **已验证的临床与转化亮点**：
   - **FDA 批准药物**：以 **SAHA（伏立诺他）** 为代表的 HDAC 抑制剂已获 FDA 批准进入临床抗癌实践。
   - **精准联合增效**：针对 HDACi 诱导 EGFR 乙酰化/酪氨酸磷酸化所致的耐药，**HDACi + EGFR 抑制剂联合疗法** 提供了清晰的机制导向破解方案。
   - **代谢合成致死与亚型靶向**：包括 ENO1 缺失型 GBM 选择性沉默 **ENO2**（Muller et al., 2012）、3-溴丙酮酸（3-BP）抑制 **HK2** 诱导肝癌凋亡、抑制 **PDK1** 恢复 PDH 活性触发凋亡、抑制 **LDH-A** 诱发氧化应激，以及靶向突变 **IDH1** 延缓胶质瘤生长。
2. **核心局限与未解前沿**：
   - **Sirtuins 的细胞背景依赖性（Cell context-dependent dual roles）**：多个 SIRT 成员在不同肿瘤类型或微环境中同时扮演癌基因与抑癌基因的双重角色（例如 SIRT3 在氧化应激下激活 SOD2/IDH2 抑癌，但 SIRT1/SIRT2 去乙酰化 G6PD/ACLY/HIF-1α 的净效应高度依赖细胞背景），导致广谱抑制或激活均伴随脱靶与促瘤风险。
   - **全局协同调控机制尚未明晰**：面对超过 4,000 种底物及乙酰化与磷酸化（如 PDHA1-PDK1、pRb-CDK、EGFR）、泛素化（如 ACLY、PEPCK1-UBR5、p53）的密集交叉对话，如何从单酶现象跃升为全局代谢网络协同调控的定量模型，仍是领域亟待攻克的难题。


## 7. 高阶自测题（含折叠解析）

### 题目 1：核内 Acetyl-CoA 传感机制与肿瘤发生时序
在肿瘤细胞中，葡萄糖代谢如何绕过线粒体膜屏障为细胞核内的组蛋白乙酰化提供底物 Acetyl-CoA？Lee et al. (2014) 与 Sutendra et al. (2014) 分别揭示了哪两条关键通路，其时间顺序对理解“代谢重编程与肿瘤发生的因果关系”有何重要启示？

> [!success]- 参考答案与机制解析
> 1. **双引擎核内 Acetyl-CoA 供应机制**：
>    - **引擎一（柠檬酸穿梭 + 核转位 ACLY）**：线粒体生成的柠檬酸外排至胞质/核内，经响应生长因子或致癌信号（KRAS/AKT）而核转位的 **ACLY** 裂解为核内 Acetyl-CoA（Wellen et al., 2009; Lee et al., 2014），直接驱动组蛋白乙酰化与糖酵解基因转录。
>    - **引擎二（线粒体 PDC 核转位）**：**丙酮酸脱氢酶复合物（PDC）** 以细胞周期依赖的方式从线粒体整体转位至细胞核，原位将丙酮酸氧化脱羧生成核内 Acetyl-CoA（Sutendra et al., 2014），敲低核内 PDC 会显著降低核心组蛋白乙酰化。
> 2. **因果时序启示**：Lee et al. (2014) 证实，在胶质瘤与前列腺癌中，AKT 驱动的核内 Acetyl-CoA 变化与全局组蛋白乙酰化重塑**早于肿瘤形成**；结合缺糖诱发 *KRAS/BRAF* 突变（Yun et al., 2009）及 $^{13}\text{C}$-丙酮酸影像先于 c-Myc 诱导成瘤的证据，说明代谢与乙酰化表观失调并非肿瘤的被动副产物，而是驱动恶性转化的**起始事件**。

### 题目 2：PKM2 双位点乙酰化（K305 vs K433）的命运分叉
同为糖酵解终末限速酶 **PKM2**，为何 **K305** 与 **K433** 两个赖氨酸位点的乙酰化都会降低其丙酮酸激酶催化活性，却最终走向截然不同的分子命运，但二者又殊途同归地促进肿瘤生长？

> [!success]- 参考答案与机制解析
> 1. **K305 乙酰化（高糖 + PCAF → CMA 溶酶体降解 → 代谢蓄水池效应）**：高糖浓度促进 PKM2 与 **PCAF** 结合并乙酰化 K305，降低其丙酮酸激酶活性，同时增强与分子伴侣 **HSC70** 的结合，经 **CMA 途径**送入溶酶体降解。PKM2 蛋白水平与活性的双降在糖酵解末端制造“节流阀”，迫使上游糖酵解中间产物蓄积，分流至 PPP、丝氨酸/叶酸循环及脂质合成，从而支持肿瘤快速增殖。
> 2. **K433 乙酰化（p300 → 阻断 FBP 结合 → 核内非代谢蛋白激酶）**：K433 是 PKM2 特异且直接接触变构激活剂 **FBP** 的残基。**p300** 乙酰化 K433 阻断 FBP 结合，使 PKM2 脱离四聚体代谢态并向细胞核蓄积，转而作为**蛋白激酶与转录辅因子**（协同 HIF-1α/β-catenin、磷酸化 STAT3 与组蛋白 H3），直接激活癌基因与细胞周期基因转录，驱动肿瘤发生。

### 题目 3：乙酰化调控蛋白稳定性的“UPS 双向博弈”与“CMA 途径”对比
请结合 **ACLY、SPHK1、PEPCK1、LDH-A** 四个具体酶例，区分赖氨酸乙酰化在调控蛋白质半衰期时的三种不同分子机制，并解释为何人胰腺癌早期会出现 LDH-A K5 乙酰化水平下降？

> [!success]- 参考答案与机制解析
> 1. **UPS 竞争性稳定（ACLY、SPHK1）**：乙酰基与泛素竞争相同的赖氨酸残基（如 ACLY 的 K540/K546/K554 受 PCAF 乙酰化；SPHK1 受 p300/CBP 乙酰化），从而屏蔽泛素化标记、阻止 26S 蛋白酶体降解，稳定蛋白以促进从头脂质合成（肺癌）或 S1P 蓄积。
> 2. **UPS 招募 E3 促降解（PEPCK1）**：乙酰化并非只起保护作用，PEPCK1 乙酰化后反而增强与 E3 泛素连接酶 **UBR5** 的结合，促进其泛素化与蛋白酶体降解。
> 3. **CMA 溶酶体降解（LDH-A K5）**：LDH-A K5 乙酰化既抑制酶活，又促进其与 **HSC70** 结合进入溶酶体经 CMA 降解，从而抑制肿瘤细胞迁移与生长。因此，在**人胰腺癌发生早期**，肿瘤通过**下调 LDH-A K5 乙酰化**来逃避 CMA 降解，导致 LDH-A 蛋白异常蓄积，进而高效再生 $\text{NAD}^+$ 维持高通量糖酵解，并分泌乳酸营造促转移的酸性微环境。

### 题目 4：线粒体乙酰化门控（PDC 与 SIRT3）如何协同塑造 Warburg 效应？
在 EGF 刺激及多种人类肿瘤中，**ACAT1** 与 **SIRT3** 如何分别通过修饰 **PDHA1 (K321)** 与 **PDP1 (K202)** 锁死线粒体丙酮酸氧化入口？这与 HIF-1α 介导的转录调控有何异同？

> [!success]- 参考答案与机制解析
> 1. **翻译后修饰双重门控（ACAT1 vs SIRT3）**：在 EGF 刺激与肿瘤细胞中，线粒体乙酰转移酶 **ACAT1** 同时乙酰化 **PDHA1 (K321)** 和 **PDP1 (K202)**（去乙酰化酶均为 **SIRT3**）。PDHA1 K321 乙酰化通过**招募 PDK1** 促进 PDHA1 磷酸化失活；而 PDP1 K202 乙酰化则**削弱磷酸酶 PDP1 与 PDHA1 的结合**，阻断其去磷酸化重新激活。这一“促磷酸化 + 阻去磷酸化”的双重锁死机制迅速关闭 PDC，推动肿瘤糖酵解与生长。
> 2. **与 HIF-1α 调控的异同**：HIF-1α（本身受 PCAF K674 乙酰化稳定、SIRT1 去乙酰化抑制）主要通过**转录水平上调 PDK1 表达**来抑制 PDH，响应速度相对较慢（小时级）；而 ACAT1/SIRT3 对 PDHA1/PDP1 的直接乙酰化修饰属于**瞬时翻译后门控**，无需等待新蛋白合成即可快速重分配丙酮酸流向，二者在时空尺度上形成互补。

### 题目 5：HDAC 抑制剂（HDACi）的耐药机制与精准联合策略设计
尽管 SAHA 等 HDAC 抑制剂已获 FDA 批准用于肿瘤治疗，但单药临床疗效常受限于耐药性与脱靶毒性。基于本文证据，请解释 **(1) EGFR 乙酰化如何导致 HDACi 耐药？(2) 针对 KRAS 激活突变肿瘤，为何选择性靶向 HDAC6/SIRT2 具有独特机制优势？**

> [!success]- 参考答案与机制解析
> 1. **EGFR 乙酰化介导的 HDACi 耐药与破解**：**CBP** 可直接乙酰化 EGFR，该乙酰化修饰会进一步调控 EGFR 的**酪氨酸磷酸化**激活水平。使用 HDAC 抑制剂时，EGFR 乙酰化升高可能诱发促生存酪氨酸激酶信号代偿，从而导致肿瘤细胞对 HDACi 耐药。因此，将 **HDAC 抑制剂与 EGFR 抑制剂联合使用**可切断该代偿通路，显著提升抗肿瘤疗效。
> 2. **KRAS 突变肿瘤靶向 HDAC6/SIRT2 的机制优势**：KRAS（如驱动胰腺癌 PPP 与己糖胺合成的 G12D 突变体）在 **K104** 位点发生乙酰化后会干扰 GEF 介导的核苷酸交换，**削弱其致癌转化活性**。而 **HDAC6** 和 **SIRT2** 正是负责擦除 KRAS K104 乙酰化的关键去乙酰化酶；因此，特异性抑制 HDAC6/SIRT2 可将突变型 KRAS 锁定于高乙酰化失活态，有效抑制 KRAS 突变肿瘤细胞生长，同时有望规避广谱 HDACi 或靶向其他双刃剑 Sirtuins 带来的系统性副作用。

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
