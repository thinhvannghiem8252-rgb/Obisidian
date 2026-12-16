---
title: 'Greasing the Wheels of the Cancer Machine: The Role of Lipid Metabolism in Cancer'
tags:
- Literature/TumorMetabolism
- tumor-metabolism/lipid-reprogramming
- tumor-metabolism/ferroptosis
- literature-notes/cell-metabolism
- therapeutic-targets/lipid-metabolism
authors:
- Marteinn Thor Snaebjornsson
- Sudha Janaki-Raman
- Almut Schulze
journal: Cell Metabolism
year: 2020
doi: 10.1016/j.cmet.2019.11.010
status: 精读完成
related: []
collections:
- 肿瘤代谢/2. 核心代谢通路重构：营养摄取、氨基酸、脂质与核苷酸
citekey: snaebjornsson2020Greasing
zotero-key: WVPFN54M
zotero_uri: zotero://select/library/items/WVPFN54M
published: '2020-01-07'
---

# Greasing the Wheels of the Cancer Machine: The Role of Lipid Metabolism in Cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/WVPFN54M)
> - **PDF 附件**：[Snaebjornsson et al. - 2020 - Greasing the Wheels of the Cancer Machine The Role of Lipid Metabolism in Cancer.pdf](zotero://open-pdf/library/items/L4CWYL69)
> - **Citekey**：`@snaebjornsson2020Greasing`

---

> [!abstract] 文献核心定位与学术贡献
> 本文发表于 *Cell Metabolism*（2020 年 1 月，第 31 卷，pp. 62–76），由德国维尔茨堡大学与德国癌症研究中心（DKFZ）的 **Almut Schulze** 团队撰写。综述系统整合了肿瘤细胞中脂质代谢重构的四大支柱——**脂质供给（从头合成与外源摄取）**、**甲羟戊酸通路与胆固醇稳态**、**脂肪酸氧化与膜磷脂饱和度平衡（内质网应激凋亡 vs. 铁死亡）**，以及**转移、肿瘤干细胞干性与微环境异型共生**——并深刻剖析了靶向脂质代谢的临床转化瓶颈与克服代偿耐药的联合治疗逻辑。

## 1. 脂质化学多样性与肿瘤代谢中的多维功能

> [!info] 物理/生理直觉类比
> 若将高速运转的肿瘤细胞视作一台精密工业引擎，脂质绝非单纯的“结构钢板”（生物膜骨架），而是同时承担**燃料储备（三酰甘油与 $\beta$-氧化）**、**润滑与相变调节剂（胆固醇与不饱和脂肪酸对膜流动性及脂筏的调控）**以及**高频无线电信号（LPA、$\text{PGE}_2$ 等脂质介质）**的三位一体核心组件——这正是标题“*Greasing the Wheels of the Cancer Machine*”的生化本质。

脂质是一类高度异质的疏水性生物大分子，涵盖固醇、单/二/三酰甘油（MAG/DAG/TAG）、磷脂及糖脂。大量脂质衍生自[[脂肪酸|Fatty Acids (FAs)]]，其理化与生物学特性由**碳链长度**与**不饱和度（双键数目及位置）**共同决定：

1. **哺乳动物去饱和酶的化学局限**：哺乳动物仅能合成在烃链 $\Delta 9$ 位点及以内含双键的脂肪酸；[[多不饱和脂肪酸|Polyunsaturated Fatty Acids (PUFAs)]] 属于必需脂肪酸，必须经膳食或细胞外微环境摄取。
2. **碳链分类界定**：短链脂肪酸（$<6$ 个碳原子）主要由肠道共生菌产生并参与表观遗传酰化调控，本文聚焦中长链脂肪酸。
3. **三大核心细胞学功能**：
   - **能量储存与动员**：酯化为[[三酰甘油|Triacylglycerol (TAG)]] 储存于脂滴，经[[脂肪酸β-氧化|Fatty Acid Oxidation (FAO)]] 释放 ATP 并偶联再生胞质 NADPH。
   - **膜双分子层构建**：包括两类[[磷脂|Phospholipids]]——**磷酸甘油酯**（甘油骨架酯化两条 FA，头部为丝氨酸 PS、乙醇胺 PE、胆碱 PC、甘油 PG 或肌醇 PI，线粒体内膜特异富含[[心磷脂|Cardiolipins (CL)]]）与**鞘脂**（一条 FA 连接鞘氨醇氨基醇）——以及**糖脂**（鞘氨醇+FA+面向膜外侧的葡萄糖/半乳糖头基，参与细胞识别、炎症与免疫）和**胆固醇**（四环烃结构，调控膜流动性、脂筏微结构域形成及类固醇激素合成）。
   - **脂质信号介质（Lipid Mediators）**：主要源自必需 PUFA，亦可通过[[磷脂酶A|Phospholipase A (PLA)]] 切割膜磷脂 *sn*-1 或 *sn*-2 位酯键释放。例如，$\omega$-6 PUFA [[花生四烯酸|Arachidonic Acid (AA)]] 经[[环氧合酶|Cyclooxygenase (COX)]] 生成前列腺素（如 $\text{PGE}_2$）与血栓素，经脂氧合酶（LOX）生成白三烯；而 $\omega$-3 PUFA 如二十碳五烯酸（EPA）与二十二碳六烯酸（DHA）总体发挥抗炎与降低乳腺癌等肿瘤风险的作用。

## 2. 肿瘤脂质供给双轨制：从头合成、替代去饱和旁路与外源摄取

> [!info] 物理/生理直觉类比
> 正常体细胞如同依赖“市政管网”供货的居民（主要依赖膳食脂质与肝脏合成），而肿瘤细胞则同时建起了**自备化工厂（从头合成 DNL）**与**高压截流泵（外源摄取）**，并在主合成产线（SCD1）被封锁时自动切换至**应急备用产线（FADS2-Sapienate 旁路）**，以确保膜脂供应永不断链。

### 2.1 脂肪酸从头合成（DNL）核心生化链条与计量式

多数正常体细胞依赖膳食或肝脏合成的脂质，而多种恶性肿瘤重新激活[[脂质从头合成|De Novo Lipogenesis (DNL)]]，从而降低对外源脂质的依赖。其核心碳源为胞质[[乙酰辅酶A|Acetyl-CoA]]，由三种底物经不同酶系供给：
- **葡萄糖**：经糖酵解生成丙酮酸，入线粒体经[[丙酮酸脱氢酶|Pyruvate Dehydrogenase (PDH)]] 生成柠檬酸，转运至胞质后由[[ATP-柠檬酸裂解酶|ATP-Citrate Lyase (ACLY)]] 裂解产生胞质乙酰辅酶 A；PI3K/AKT 信号可直接磷酸化并激活 ACLY。
- **谷氨酰胺**：经线粒体/胞质[[异柠檬酸脱氢酶|Isocitrate Dehydrogenase (IDH)]] 还原羧化生成柠檬酸，再经 ACLY 裂解供碳（见 Figure 1）。
- **乙酸**：由[[乙酰辅酶A合成酶2|Acetyl-CoA Synthetase 2 (ACSS2)]] 直接活化为胞质乙酰辅酶 A（示于 Figure 1；原文正文未展开 ACSS2 表达调控与动力学参数，标为原文未报告）。

随后的限速与缩合步骤由[[乙酰辅酶A羧化酶|Acetyl-CoA Carboxylase (ACC1/2, ACACA/B)]] 将乙酰辅酶 A 羧化为[[丙二酰辅酶A|Malonyl-CoA]]，再经[[脂肪酸合酶|Fatty Acid Synthase (FASN)]] 连续缩合生成 16 碳饱和脂肪酸——**棕榈酸（Palmitate, C16:0）**。抑癌通路 LKB1/STK11 下游的[[AMP活化蛋白激酶|AMP-Activated Protein Kinase (AMPK)]] 通过磷酸化直接失活 ACC，构成 DNL 的核心能量刹车。

`[背景补充]` 棕榈酸（C16:0）胞质从头合成的标准生化总计量式如下，直观揭示了 DNL 对胞质 NADPH 还原当量的巨额消耗（每合成 1 分子棕榈酸需消耗 14 分子 NADPH 与 7 分子 ATP）：

$$
8\ \text{Acetyl-CoA} + 7\ \text{ATP} + 14\ \text{NADPH} + 14\ \text{H}^+ \xrightarrow{\text{ACC1, FASN}} \text{Palmitate (C16:0)} + 8\ \text{CoA-SH} + 7\ \text{ADP} + 7\ \text{P}_i + 14\ \text{NADP}^+ + 6\ \text{H}_2\text{O}
$$

### 2.2 碳链延伸与双轨去饱和：经典 SCD1 通路 vs. FADS2 替代旁路 ⭐

棕榈酸（C16:0）需进一步经[[脂肪酸延长酶|Fatty Acid Elongases (ELOVL1–7)]]（如 ELOVL6 将 C16:0 延伸为硬脂酸 C18:0；ELOVL2/5 参与长链 PUFA 延伸）和去饱和酶加工，形成非必需脂肪酸池：

- **经典 $\Delta 9$ 去饱和通路（SCD / SCD5）**：[[硬脂酰辅酶A去饱和酶|Stearoyl-CoA Desaturase (SCD, 人类含 SCD 与 SCD5)]] 在硬脂酸（C18:0）及棕榈酸（C16:0）的 $\Delta 9$ 位点引入顺式双键，分别生成细胞内最丰富的单不饱和脂肪酸**油酸（Oleate, C18:1）**与**棕榈油酸（Palmitoleate, C16:1）**。==该反应严格依赖分子氧（$\text{O}_2$）与 NADPH==，因此缺氧微环境中 SCD 催化效率受限，胶质母细胞瘤等肿瘤必须依赖 SREBP1 维持 SCD 表达以应对缺氧与缺脂双重胁迫。
- **替代 $\Delta 6$ 去饱和耐药旁路（FADS2 → Sapienate）⭐**：部分肿瘤细胞即便在无脂培养基中亦对 SCD 抑制高度耐药。Vriens 等人（2019）揭示，这类细胞利用[[脂肪酸去饱和酶2|Fatty Acid Desaturase 2 (FADS2)]] 的底物混杂性：FADS2 正常生理功能是催化必需 PUFA（亚油酸 $\omega$-6、$\alpha$-亚麻酸 $\omega$-3）向花生四烯酸等长链 PUFA 转化；但当 SCD 受抑或缺失导致**棕榈酸大量蓄积**时，棕榈酸竞争性结合 FADS2，在 $\Delta 6$ 位点去饱和生成非常规单不饱和脂肪酸 **Sapienate（C16:1n-10，十六碳-6-烯酸）**，随后可进一步延伸为 8Z-十八碳烯酸（8Z-octadecenoate，见 Figure 1）。人肝癌与肺癌组织中 FADS2 表达及 Sapienate 水平显著高于正常组织，**联合抑制 FADS2 与 SCD** 可有效遏制小鼠肝细胞癌生长。值得注意的是，该底物切换会同步削减 $\gamma$-亚麻酸、类二十烷酸及 DHA 等信号脂质的合成。

### 2.3 外源脂质摄取、选择性溶血磷脂清除与致癌基因偏好

早在 1953 年（Medes et al.），学者即指出肿瘤细胞在激活 DNL 的同时仍必须从胞外获取部分脂质。外源摄取途径涵盖：
1. **脂蛋白内吞**：经[[低密度脂蛋白受体|Low-Density Lipoprotein Receptor (LDLR)]] 介导的 LDL 颗粒受体依赖性内吞（Brown & Goldstein, 1986）。（注：关于脂蛋白脂肪酶 LPL 介导的胞外脂蛋白脂解机制，原文未报告；`[背景补充]` 肿瘤微环境中 LPL 与内皮/基质细胞可水解富含 TAG 的脂蛋白释放游离脂肪酸供癌细胞摄取。）
2. **游离脂肪酸跨膜转运**：由[[脂肪酸转位酶CD36|CD36 Fatty Acid Translocase]]、[[脂肪酸转运蛋白|Fatty Acid Transport Proteins (FATPs, SLC27A 家族)]] 介导跨膜导入，并由胞内[[脂肪酸结合蛋白|Fatty Acid-Binding Proteins (FABPs)]] 辅助转运。
3. **致癌基因决定的“合成 vs. 摄取”分工与溶血磷脂清除**：Kamphorst 等人（2013）利用同基因细胞系证实，==**AKT/mTOR 驱动型**细胞高度依赖 DNL 与 SCD（在含脂培养基中亦对 SCD 抑制敏感），而 **$\text{H-Ras}^{\text{V12G}}$ 或 $\text{K-Ras}^{\text{G12D}}$ 驱动型**细胞主要依赖外源脂质摄取绕过 SCD 需求==。脂质组学进一步揭示，缺氧与 Ras 转化细胞优先清除培养基中的**溶血磷脂（仅含一条酰基链）**而非双酰基磷脂，且强烈偏好**含 MUFA 或 PUFA 的不饱和溶血磷脂**（具体选择性摄取机制原文指出尚未阐明）。

![snaebjornsson2020_fig1](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_fig1.webp)

> [!note] 原图逐模块精讲：Figure 1（肿瘤细胞脂质供给、重塑与脂毒性防御全景）
> - **左侧（从头合成与双轨去饱和）**：葡萄糖（经 PDH）、谷氨酰胺（经 IDH）通过柠檬酸→ACLY，乙酸通过 ACSS2 汇聚至胞质乙酰辅酶 A，经 ACACA→丙二酰辅酶 A→FASN 生成棕榈酸。棕榈酸既可经 SCD 生成棕榈油酸、经 ELOVL6 延伸为硬脂酸再经 SCD 生成油酸，亦可经 **FADS2 旁路** 生成 sapienate 并延伸为 8Z-octadecenoate，汇入细胞脂肪酸池。
> - **右上（外源摄取与必需 PUFA 加工）**：LDLR、CD36 与 FABPs 介导外源必需脂肪酸、SFA 及 MUFA 摄取；必需 PUFA 经 FADS1/2 与 ELOVL2/5 加工生成花生四烯酸（AA）、DHA 与 EPA。
> - **中下（磷酸甘油酯合成与脂滴缓冲）**：脂肪酸经 ACSL 活化为脂酰辅酶 A，沿甘油-3-磷酸（G3P）→ GPAT → LPA → AGPAT → PA → LPIN → DAG 路径，分支生成膜磷脂（PC、PS、PE、PI、CL）或经 **DGAT** 合成 TAG 存入**脂滴**；脂滴可经 **HSL** 水解重新释放 MUFA/FA。
> - **右侧与左下（脂质重塑、信号与凋亡防线）**：Lands 循环中 **PLA2** 切割 PC 产生 LPC 与游离 AA（经 COX 生成类二十烷酸），**LPCAT** 将酰基链重新酯化回 PC，而 LPC 经 **ATX（ENPP2）** 转化为 LPA 驱动迁移与信号；膜磷脂中充足的 MUFA 比例直接阻断**内质网应激（ER stress）**与线粒体**细胞色素 c（cytoC）释放介导的凋亡**。

![snaebjornsson2020_illust1_dnl_uptake_ld](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_illust1_dnl_uptake_ld.webp)

> [!tip] 原理插图导读（图 1）：脂质供给双轨制与脂滴动态缓冲网络
> 本图将原文 Figure 1 中的三大子系统解耦重组为“合成与双轨去饱和—外源摄取—脂滴动态缓冲”三联模块。阅读时需特别注意两点机制细节：（1）左侧耐药旁路 FADS2 的直接底物为棕榈酸（C16:0，在 SCD1 受抑或缺失导致 C16:0 蓄积时竞争性发生 $\Delta 6$ 去饱和生成 C16:1n-10 Sapienate，图中以耐药旁路红框高亮）；（2）右下脂滴模块清晰呈现了透明细胞肾癌（ccRCC）等肿瘤依赖 DGAT1/2“富余期囤积 MUFA、匮乏期动员释放”的时间缓冲策略。

### 2.4 脂滴（LD）动态缓冲与脂毒性防御

当微环境氧分压或外源脂质发生剧烈波动时，[[脂滴|Lipid Droplets (LDs)]] 充当肿瘤细胞的“不饱和脂肪酸蓄水池”。在透明细胞肾细胞癌（ccRCC）中，细胞在富氧/富脂期依赖[[二酰甘油酰基转移酶|Diacylglycerol O-Acyltransferase 1/2 (DGAT1/2)]] 将脂酰辅酶 A（尤其是油酸等 MUFA）与 DAG 缩合为 TAG 并封存于脂滴；当微环境转入缺氧或脂质剥夺时，脂滴动员释放油酸并掺入膜磷脂，从而维持膜饱和度稳态（Ackerman et al., 2018）。敲低 DGAT1/2 会导致 TAG 中饱和脂肪酸比例升高、消除油酸预处理赋予的 SCD 抑制抵抗，并显著抑制 ccRCC 异种移植瘤生长。

## 3. 胆固醇/甲羟戊酸通路多维输出与 SREBP/LXR 转录中枢

> [!info] 物理/生理直觉类比
> 甲羟戊酸通路并非一条只生产“胆固醇砖块”的单行道，而是一座以乙酰辅酶 A 为原料的**多联产精细化工厂**：它同时向细胞膜供应胆固醇、向致癌小 G 蛋白供应膜锚定“挂钩”（异戊二烯基团）、向线粒体呼吸链供应电子摆渡车（泛醌），并在特定代谢缺陷下释放强效抗氧化剂（角鲨烯）。

### 3.1 甲羟戊酸通路的五大关键代谢输出 ⭐

[[甲羟戊酸通路|Mevalonate Pathway]] 起始于两分子乙酰辅酶 A 经 ACAT2、HMGCS1 缩合生成 HMG-CoA，随后由限速酶[[HMG-CoA还原酶|HMG-CoA Reductase (HMGCR)]] 还原为甲羟戊酸，经 MVK、PMVK、MVD 与 FDPS 连续催化生成 15 碳异戊二烯前体——[[法尼基焦磷酸|Farnesyl Pyrophosphate (FPP)]]，再经 FDFT1 与[[角鲨烯环氧化酶|Squalene Epoxidase (SQLE)]] 最终合成胆固醇（见 Figure 2A）。除胆固醇外，该通路对肿瘤存活具有五维核心输出：

1. **胆固醇（Cholesterol）**：维持生物膜流动性与脂筏（lipid raft）结构域；作为类固醇激素合成底物；分泌至肿瘤微环境后可诱导 $\text{CD8}^+$ T 细胞耗竭。
2. **蛋白异戊二烯化（Prenylation）**：FPP 及其下游产物修饰 RAS、RHO 等小 G 蛋白，直接支撑致癌信号传导、细胞迁移与侵袭（如突变型 p53 激活甲羟戊酸通路破坏乳腺组织极性，Freed-Pastor et al., 2012）。
3. **泛醌（Ubiquinone / CoQ10）**：线粒体呼吸链核心电子载体，支持低糖微环境下的线粒体氧化磷酸化存活、调控呼吸链 ROS 生成，并在结直肠癌与胰腺癌中维持**嘧啶从头合成**（依赖线粒体二氢乳清酸脱氢酶 DHODH 与泛醌偶联）及氧化还原稳态（Kaymak et al., 2019; McGregor et al., 2019）。
4. **角鲨烯（Squalene）**：在胆固醇营养缺陷型淋巴瘤中，SQLE 缺失引发角鲨烯蓄积，其自身发挥强效**抗氧化剂**功能，阻止脂质过氧化介导的氧化应激细胞死亡（Garcia-Bermudez et al., 2019）。
5. **多萜醇（Dolichol）与血红素 A（Heme A）**：分别支撑蛋白 N-糖基化修饰与线粒体呼吸链复合物 IV 功能。

此外，细胞内游离胆固醇稳态还受**酯化储存**与**转运外排**双重调控：[[固醇O-酰基转移酶1|Sterol O-Acyltransferase 1 (SOAT1 / ACAT1)]] 将过量游离胆固醇酯化为胆固醇酯存入脂滴，解除胆固醇对 SREBP 的负反馈抑制，从而维持前列腺癌（$\text{PTEN}^{-/-}$）与胶质母细胞瘤中的 SREBP 活性、LDLR 持续表达及转移潜能（Yue et al., 2014; Geng et al., 2016）。

### 3.2 SREBP1/2 与 LXR 的致癌信号整合与双向药理悖论

[[固醇调节元件结合蛋白|Sterol Regulatory Element-Binding Proteins (SREBPs)]] 为螺旋-环-螺旋亮氨酸拉链（HLH-LZ）转录因子家族，包括 *SREBF1* 编码的 SREBP1a/1c（主控 FA 合成基因：*ACACA*、*FASN*、*SCD* 等）及 *SREBF2* 编码的 SREBP2（主控胆固醇合成基因：*ACAT2*、*HMGCS1*、*HMGCR* 等，且可反向诱导 SREBP1a/1c 表达）。前体 SREBP 锚定于内质网膜并与固醇感应伴侣蛋白 [[SCAP|SREBP Cleavage Activating Protein (SCAP)]] 结合；低固醇时转运至高尔基体经两步蛋白水解（S1P/S2P）释放成熟 N 端入核，形成同源二聚体结合启动子 SRE 或 E-box。

致癌与抑癌网络在**加工成熟**与**蛋白稳定性**两个层面精密操控 SREBP：
- **PI3K/AKT/mTORC1 三重促活机制**：
  1. mTORC1 磷酸化并失活 **CRTC2**，促进 SREBP/SCAP 复合物由内质网向高尔基体转运（Han et al., 2015）；
  2. mTORC1 磷酸化磷脂酸磷酸酶 **LPIN1** 并将其滞留于胞质，解除未磷酸化 LPIN1 对核内成熟 SREBP1 的核周隔离抑制（Peterson et al., 2011）；
  3. AKT 与 mTORC2 抑制 **GSK3$\beta$**，阻断 GSK3 对 SREBP 保守磷酸化降解子（CPD）的磷酸化，从而逃避 **FBXW7/SCF** 泛素连接酶复合物介导的泛素化降解（Sundqvist et al., 2005; Li et al., 2016）。
- **表观与协同转录激活**：**PRMT5** 催化 SREBP1a 第 321 位精氨酸（R321）二甲基化，阻止 GSK3$\beta$ 磷酸化降解，与肝癌不良预后相关；**MYC** 与超家族成员 **MondoA (MLXIP)** 协同 SREBP1 驱动恶性转化期脂质合成；黑色素瘤中持续 SREBP1 活性介导 BRAF 靶向治疗耐药。
- **野生型 vs. 突变型 p53 的截然对抗**：==野生型 p53 诱导 [[ABCA1|ATP-Binding Cassette Transporter A1 (ABCA1)]] 表达，驱动质膜胆固醇向内质网逆向转运，从而将 SREBP2 锁死于内质网膜抑制其成熟==（Moon et al., 2019；而 *SREBF2* 内含子编码的 **miR-33** 则负向抑制 ABCA1）；相反，**突变型 p53** 直接结合并共激活 SREBP2，强力拉升甲羟戊酸通路。
- **LXR/RXR 靶向的双向药理悖论**：[[肝X受体|Liver X Receptors (LXR$\alpha$/LXR$\beta$)]] 以氧化固醇（oxysterols）为配体，与 RXR 形成异源二聚体结合 LXRE，既驱动 *SREBF1a/1c* 表达，又诱导 *ABCA1* 介导胆固醇外排（Figure 2B）。因此呈现出独特的**双向致死效应**：LXR 逆向激动剂 **SR9243** 通过下调 SREBP1c 同时抑制糖酵解与脂质合成从而抑瘤（Flaveny et al., 2015）；而 LXR 激动剂 **LXR-623** 则通过强力诱导 ABCA1 促胆固醇外排（并抑制 EGFR/AKT/SREBP1/LDLR 轴），在高度依赖外源胆固醇的胶质母细胞瘤中诱发细胞死亡（Villa et al., 2016; Guo et al., 2011）。

![snaebjornsson2020_fig2](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_fig2.webp)

> [!note] 原图逐 Panel 精讲：Figure 2（甲羟戊酸通路代谢输出与 SREBP/LXR 转录调控）
> - **Panel A（甲羟戊酸通路主干与五维分支）**：纵轴清晰列出从 Acetyl-CoA → ACAT2 → Acetoacetyl-CoA → HMGCS1 → HMG-CoA → HMGCR → Mevalonate → MVK/PMVK/MVD → IPP → FDPS → **FPP** → FDFT1 → **Squalene** → SQLE → **Cholesterol** 的完整酶学链条。右侧分支揭示 FPP 不仅流向胆固醇（膜合成与类固醇激素），还分流至 Dolichol（糖基化）、Heme A 与 Ubiquinone（电子传递与呼吸）、RAS/RHO 异戊二烯化（信号、迁移与存活），且 Squalene 本身标注为抗氧化（Anti-oxidant）节点。
> - **Panel B（转录双引擎与 LXR 耦合）**：SREBP2 同源二聚体结合 SRE 启动胆固醇合成基因（*ACAT2*、*HMGCS1*、*HMGCR* 等）；SREBP1 同源二聚体结合 SRE 启动 FA 合成基因（*ACACA*、*FASN*、*SCD* 等）；LXR$\beta$/RXR 异源二聚体结合氧化固醇后作用于 LXRE，同时调控 *SREBF1a*（促脂合成）与 *ABCA1*（促胆固醇转运），直观解释了 LXR 激动与抑制均具抗肿瘤潜力的分子根源。

![snaebjornsson2020_illust2_mevalonate_srebp_lxr](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_illust2_mevalonate_srebp_lxr.webp)

> [!tip] 原理插图导读（图 2）：甲羟戊酸通路输出与 SREBP/LXR 调控中枢
> 本图将 Figure 2 与正文第 4–5 页的致癌/抑癌上游调控网络融为一体：上半区整合了 PI3K/AKT/mTORC1（CRTC2/LPIN1/GSK3$\beta$）、PRMT5、MYC/MondoA、突变型 p53 与野生型 p53/LKB1-AMPK 的对抗博弈；下半区左侧对比 SREBP1/2 与 LXR 双向药理悖论（SR9243 vs. LXR-623），右侧用五维功能徽章系统拆解甲羟戊酸通路超越胆固醇之外的肿瘤生存支撑。

```mermaid
flowchart LR
    subgraph Upstream["上游致癌与抑癌信号网络"]
        PI3K["PI3K / AKT / mTORC1"]
        PRMT5["PRMT5 (R321二甲基化)"]
        MYC["MYC / MondoA"]
        mutP53["突变型 p53 (Mutant p53)"]
        wtP53["野生型 p53 (WT p53)"]
        LKB1["LKB1 / AMPK"]
    end

    subgraph Regulation["SREBP 成熟与稳定性节点"]
        CRTC2["抑制 CRTC2 / LPIN1"]
        GSK3["抑制 GSK3β (阻断 FBXW7 降解)"]
        ABCA1_ret["诱导 ABCA1 (质膜→ER 逆向转运胆固醇)"]
        SREBP1["成熟核内 SREBP1"]
        SREBP2["成熟核内 SREBP2"]
    end

    subgraph Output["脂质代谢转录与药理输出"]
        DNL["ACACA / FASN / SCD (脂肪酸合成)"]
        MVA["HMGCS1 / HMGCR / SQLE (甲羟戊酸通路)"]
        LXR["LXR / RXR (SR9243 抑制 vs. LXR-623 激动)"]
    end

    PI3K --> CRTC2 --> SREBP1
    PI3K --> GSK3 --> SREBP1
    PRMT5 --> SREBP1
    MYC --> SREBP1
    mutP53 --> SREBP2
    wtP53 --> ABCA1_ret -.->|"锁死于 ER 膜"| SREBP2
    LKB1 -.->|"磷酸化失活 ACC"| DNL
    SREBP1 --> DNL
    SREBP2 --> MVA
    LXR -->|"上调 SREBF1"| SREBP1
    LXR -->|"上调 ABCA1 促外排"| MVA
```

## 4. 脂肪酸 $\beta$-氧化（FAO）：能量供给与应激期 NADPH 再生

> [!info] 物理/生理直觉类比
> 传统肿瘤代谢观常将 DNL 与 FAO 视为水火不容的“死对头”，但在真实肿瘤微环境中，FAO 更像是一套**应急备用发电机与抗氧化稳压器**：在营养充足时关闭以防空转，一旦遭遇葡萄糖剥夺或失巢应激（PPP 断电），AMPK 立即切闸关闭耗能的 DNL 并拉满 FAO，通过“柠檬酸穿梭-IDH1”持续泵出胞质 NADPH 挽救细胞免于氧化崩溃。

### 4.1 FAO 关键限速酶与肿瘤依赖性

多种恶性肿瘤高表达 FAO 关键酶，阻断 FAO 可显著遏制肿瘤进展：
- **[[肉碱棕榈酰转移酶1|Carnitine Palmitoyltransferase 1 (CPT1)]]**：线粒体长链脂肪酸 $\beta$-氧化的限速酶。抑制 CPT1 在原位患者来源异种移植（PDX）三阴性乳腺癌（TNBC，c-Myc 驱动）模型（Camarda et al., 2016）及原位胶质母细胞瘤（GBM）模型（Lin et al., 2017）中均延缓肿瘤生长并延长生存期。（注：原文在乳腺癌干细胞部分明确报道了 **CPT1B** 受 STAT3 直接转录激活，而前文泛指 CPT1 抑制，未单独细分 CPT1A 的亚型动力学参数，标为原文未报告。）
- **上游脂酰辅酶 A 活化与载体**：[[长链脂酰辅酶A合成酶3|Acyl-CoA Synthetase Long-Chain Family Member 3 (ACSL3)]] 将游离脂肪酸活化为脂酰辅酶 A，在 $\text{Kras}^{\text{G12D}}$ 驱动肺癌中高表达，敲除后同步削减 FA 摄取、FAO 及肿瘤负荷（Padanad et al., 2016）；[[脂酰辅酶A结合蛋白|Acyl-CoA-Binding Protein (ACBP)]] 在人胶质母细胞瘤中强力上调，敲低 ACBP 抑制 FAO 并诱发细胞衰老（Duman et al., 2019）。

### 4.2 AMPK–ACC–CPT1–FAO–IDH1 氧化还原偶联机制 ⭐

在**葡萄糖剥夺**或**失巢（anchorage-independent）生长**等能量应激下，磷酸戊糖途径（PPP）生成胞质 NADPH 受阻，肿瘤细胞面临致命的活性氧（ROS）危机。此时 **AMPK** 充当双向总开关（Jeon et al., 2012; Carracedo et al., 2013）：
1. **节流**：AMPK 磷酸化失活 ACC，关闭极其消耗胞质 NADPH 的脂肪酸从头合成（DNL）。
2. **开源**：ACC 失活使胞质丙二酰辅酶 A 水平骤降，==解除丙二酰辅酶 A 对线粒体 CPT1 的别构抑制==，从而强力激活 FAO。
3. **跨膜还原当量转换**：FAO 在线粒体内产生大量乙酰辅酶 A，经三羧酸循环缩合为柠檬酸并输出至胞质，随后由胞质 **IDH1** 氧化为 $\alpha$-酮戊二酸（$\alpha$-KG）同时再生胞质 **NADPH**。

`[背景补充]` 棕榈酰辅酶 A 完全 $\beta$-氧化与柠檬酸-IDH1 再生 NADPH 的核心化学计量关系如下：

$$
\text{Palmitoyl-CoA} + 7\ \text{FAD} + 7\ \text{NAD}^+ + 7\ \text{CoA-SH} + 7\ \text{H}_2\text{O} \xrightarrow{\text{FAO}} 8\ \text{Acetyl-CoA} + 7\ \text{FADH}_2 + 7\ \text{NADH} + 7\ \text{H}^+
$$

$$
\text{Citrate}_{\text{cytosol}} + \text{NADP}^+ \xrightarrow{\text{IDH1}} \alpha\text{-Ketoglutarate} + \text{CO}_2 + \text{NADPH} + \text{H}^+
$$

## 5. 膜磷脂饱和度“走钢丝”：脂毒性凋亡 vs. 铁死亡敏感性 ⭐

> [!info] 物理/生理直觉类比
> 肿瘤细胞膜磷脂的脂肪酸配比犹如走在高空钢丝之上：**向左倾斜（SFA 过载）**会导致细胞膜如“凝固的猪油”般僵硬，引发内质网应激与线粒体崩溃凋亡；**向右倾斜（PUFA 过载）**则会让细胞膜布满“易燃火药”（双烯丙基氢），在 $\text{Fe}^{2+}$ 火星下触发失控的脂质过氧化链式火灾——**铁死亡**。唯有精确维持高比例的 **MUFA（油酸）**，方能兼顾膜流动性与抗氧化惰性。

### 5.1 SFA 过载、内质网应激（UPR）与线粒体心磷脂凋亡轴

抑制 SCD1 阻断内源 MUFA 生成（尤其在无脂培养或前列腺癌等外源脂质无法代偿的原位微环境中），会引发双重致死级联：
1. **内质网膜刚性升高与未折叠蛋白反应（UPR）**：SFA 在内质网膜磷脂中蓄积引发脂毒性，激活 UPR 与内质网应激凋亡；添加外源油酸（C18:1）或亚油酸（C18:2）、花生四烯酸（C20:4）可完全逆转。
2. **线粒体呼吸受损与心磷脂-细胞色素 c 轴**：SCD 抑制（包括植物源小分子**桦木酸 Betulinic Acid** 抑制 SCD）一方面损伤线粒体呼吸链并诱发氧化应激（抗氧化剂亦可部分阻断随后的 ER 应激），另一方面显著减少线粒体内膜特异磷脂——**心磷脂（Cardiolipin）**中的 MUFA 掺入（Peck et al., 2016; Potze et al., 2016）。心磷脂负责将[[细胞色素c|Cytochrome c]] 锚定于线粒体内膜，其合成或结构受损直接导致细胞色素 c 释放，触发内源性凋亡。

### 5.2 Lands 循环（LPCAT3）、ACSL3/4 分工与铁死亡调控

细胞膜磷脂的脂肪酸组成除依赖从头合成（GPAT → AGPAT → LPIN 途径）外，还高度依赖[[兰兹循环|Lands' Cycle]] 的动态重塑：[[磷脂酶A2|Phospholipase A2 (PLA2)]] 水解甘油磷脂 *sn*-2 位酰基链生成 1-酰基溶血磷脂，再由[[溶血磷脂酰基转移酶|Lysophospholipid Acyltransferases (LPLATs)]] 重新酯化接入特定酰基链。

- **LPCAT3（MBOAT5）的双刃剑角色**：LPCAT3 偏好将 PUFA（主要为花生四烯酸与亚油酸，亦可利用油酸）掺入磷脂酰胆碱（PC）。一方面，SCD 缺失时细胞特异性上调 LPCAT3 以缓冲 ER 应激（敲低 LPCAT3 会加剧 SCD1 缺失或棕榈酸诱导的 ER 应激），且在肝细胞中 LXR 下游的 LPCAT3 通过增加 PUFA-PC 调节内质网膜动力学，SCAP 依赖性地促进 SREBP1 成熟（Rong et al., 2017）；另一方面，高比例 PUFA 磷脂使肿瘤细胞对[[铁死亡|Ferroptosis]] 高度敏感。
- **铁死亡的化学本质与关键基因**：PUFA 分子内的双烯丙基位点极易被游离铁池（$\text{Fe}^{2+}$）经**芬顿反应（Fenton Reaction）**产生的羟基自由基（$\cdot\text{OH}$）及过氧自由基攻击，引发邻近 PUFA 连锁过氧化，最终在[[谷胱甘肽过氧化物酶4|Glutathione Peroxidase 4 (GPX4)]] 失活或谷胱甘肽（GSH）耗竭时导致铁死亡：

$$
\text{Fe}^{2+} + \text{H}_2\text{O}_2 \longrightarrow \text{Fe}^{3+} + \cdot\text{OH} + \text{OH}^- \quad ; \quad \text{LH (PUFA-PL)} \xrightarrow{\cdot\text{OH},\ \text{O}_2} \text{LOO}\cdot \xrightarrow{\text{链式传播}} \text{LOOH} \xrightarrow{\text{GPX4 失活}} \text{铁死亡}
$$

- **AGPAT3、ACSL4 与 ACSL3 的精密分子分工 ⭐**：
  - **促铁死亡三联酶**：**ACSL4**（强偏好活化 PUFA）、**AGPAT3/LPAAT3**（从头合成途径将 PUFA 接入 LPA 生成 PA）及 **LPCAT3**（Lands 循环将 PUFA 接入 PC）共同提高膜磷脂 PUFA 含量，决定了乳腺癌等肿瘤对 GPX4 抑制的铁死亡敏感性（Dixon et al., 2015; Doll et al., 2017）。$\text{ACSL4}^{-/-}$ 细胞对 GPX4 抑制耐药，但补充外源 PUFA 可经 ACSL3 重新致敏。
  - **ACSL3 介导的 MUFA 铁死亡抵抗（与脂毒性防御解耦）**：外源 MUFA（如油酸）可通过**置换膜磷脂中的 PUFA** 使细胞进入铁死亡抵抗态，==该保护机制严格依赖 **ACSL3**==（因 ACSL3 可同时高效活化 MUFA 与 PUFA，缺失 ACSL3 后细胞只能依赖偏好 PUFA 的 ACSL4，膜磷脂向 PUFA 倾斜）；然而令人意外的是，油酸缓解棕榈酸诱导的**脂毒性凋亡并不依赖 ACSL3**（Magtanong et al., 2019），表明其他酰基转移/活化酶可在不置换 PUFA 的前提下引入 MUFA 以降低膜整体饱和度。

| 脂肪酸类别 | 代表分子 | 主要来源与关键加工酶 | 膜物理与信号功能 | 失衡/过载导致的死亡命运 | 关键调控与解救因子 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **饱和脂肪酸 (SFA)** | 棕榈酸 (C16:0)、硬脂酸 (C18:0) | DNL (ACC/FASN/ELOVL6)；外源 CD36 摄取 | 维持膜刚性与致密排列；降低脂质过氧化风险 | **脂毒性内质网应激 (UPR) 与线粒体凋亡**（心磷脂缺失致细胞色素 c 释放） | SCD1、FADS2 (Sapienate)、外源油酸、DGAT1/2 脂滴缓冲 |
| **单不饱和脂肪酸 (MUFA)** | 油酸 (C18:1)、棕榈油酸 (C16:1)、Sapienate (C16:1n-10) | SCD1 ($\Delta 9$) / FADS2 ($\Delta 6$)；外源溶血磷脂摄取 | 兼顾膜流动性与抗氧化稳定性；棕榈油酸用于 Wnt-3a 酰基化 | **最佳保护态**：同时防御 SFA 脂毒性与 PUFA 铁死亡 | **ACSL3**（介导置换 PUFA 阻断铁死亡）、脂滴 TAG 储备 |
| **多不饱和脂肪酸 (PUFA)** | 亚油酸 (C18:2)、花生四烯酸 (C20:4)、EPA/DHA | 必需脂肪酸摄取 + ELOVL2/5、FADS1/2 加工 | 高度维持膜流动性（如 GSC 中支持 EGFR）；类二十烷酸（$\text{PGE}_2$）前体 | **铁死亡（Ferroptosis）**（$\text{Fe}^{2+}$ 芬顿反应引发脂质过氧化链式崩解） | **ACSL4 / AGPAT3 / LPCAT3**（致敏）、**GPX4 / GSH / 泛醌 / 角鲨烯**（防御） |

![snaebjornsson2020_illust3_saturation_ferroptosis_fao](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_illust3_saturation_ferroptosis_fao.webp)

> [!tip] 原理插图导读（图 3）：膜磷脂饱和度平衡与 FAO 氧化还原耦合
> 本图以中央天平可视化肿瘤膜脂稳态的双向悬崖：左侧展示 SCD1 抑制或棕榈酸过载触发的内质网 UPR 与线粒体心磷脂-细胞色素 c 凋亡双路径；右侧展示 ACSL4/AGPAT3/LPCAT3 驱动的 PUFA 掺入与铁死亡级联；中下绿色护盾精炼区分了油酸抗铁死亡（ACSL3 依赖）与抗棕榈酸脂毒性（非 ACSL3 依赖）的机制分流；底部横条则完整呈现能量应激下 AMPK–ACC–CPT1–FAO–IDH1 再生胞质 NADPH 的抗氧化闭环。

## 6. 脂质信号分子、肿瘤转移、干性维持与微环境异型共生

> [!info] 物理/生理直觉类比
> 实体瘤并非孤立生长的细胞团，而是一个高度依赖脂质进行“跨细胞外交与后勤补给”的生态群落：肿瘤一方面用 $\text{PGE}_2$ 和高胆固醇向免疫细胞释放“催眠毒气”，另一方面向邻近脂肪细胞和间质星状细胞派出“催收信号”（FABP4 脂解与 ATX-LPA 轴），源源不断抽调燃料以驱动转移与干性自我更新。

### 6.1 脂质信号分子：LPA、$\text{PGE}_2$ 与鞘脂（S1P 说明）

- **[[溶血磷脂酸|Lysophosphatidic Acid (LPA)]] 旁分泌/自分泌轴**：胞内及分泌型 PLA2 水解膜磷脂生成溶血磷脂，经胞外溶血磷脂酶 D——[[自分泌运动因子|Autotaxin (ATX / ENPP2)]] 转化为 LPA。LPA 结合至少 6 种 GPCR 受体，激活 RAS、PI3K、RAC 与 RHO 信号促进细胞迁移与存活，且不同 LPA 受体对酰基链长度和饱和度存在选择性偏好（Taniguchi et al., 2017）。黑色素瘤细胞通过该轴自建趋化梯度驱动播散；胰腺星状细胞释放溶血磷脂经 ATX 转化为 LPA 显著促进胰腺癌进展（Auciello et al., 2019）。此外，癌细胞还可将外源棕榈酸选择性掺入 LPA 分子重塑自身脂质分泌组。
- **[[前列腺素E2|Prostaglandin E2 ($\text{PGE}_2$)]] 免疫逃逸轴**：PLA2 释放 *sn*-2 位花生四烯酸，经 **PTGS1/COX1** 与 **PTGS2/COX2** 合成 $\text{PGE}_2$。$\text{PGE}_2$ 不仅直接促进增殖、迁移与血管生成，更通过诱导髓系细胞分泌 IL-6、CXCL1、G-CSF 并**阻断 I 型干扰素（IFN-I）产生**，彻底抑制 T 细胞依赖性肿瘤免疫清除（Zelenay et al., 2015）。由于 *FADS1/2* 本身为 SREBP 靶基因，致癌脂合成程序亦可间接放大类二十烷酸信号。
- **鞘脂与 1-磷酸鞘氨醇（S1P）**：原文在总论（p. 62）与“驱动肿瘤表型”（p. 66）简明指出鞘脂（sphingolipids）是重要的细胞信号与存活介质（引述 Ogretmen, 2018），但**原文未报告 S1P 的具体受体亚型与肿瘤调控机制**；`[背景补充]` S1P 由鞘氨醇激酶（SPHK1/2）生成，经 S1PR1–5 调控肿瘤血管生成、淋巴管转移及淋巴细胞迁移。

### 6.2 肿瘤播散与转移（Metastasis）的脂质驱动力

1. **DNL 与 SREBP1 的双面作用**：FASN 抑制可阻断抗血管生成治疗停药后的肿瘤转移反弹（Sounni et al., 2014）；乳腺癌中 SREBP1 除代谢功能外，还直接结合 E-cadherin 启动子并招募 **SNAIL/HDAC1/2** 抑制复合物驱动上皮-间质转化（EMT）（Zhang et al., 2019）。
2. **脂解与外源 CD36 摄取驱动转移起始细胞（MICs）⭐**：高侵袭癌细胞高表达[[单酰甘油脂肪酶|Monoacylglycerol Lipase (MAGL)]] 释放游离脂肪酸构建侵袭性脂质谱（其缺失可被高脂饮食 HFD 挽救，Nomura et al., 2010）。更具转化意义的是，口腔鳞状细胞癌中的**转移起始细胞（MICs）**高表达 **CD36**；敲除或阻断 CD36 对原发瘤影响甚微，却几乎完全消除远端转移，而棕榈酸暴露或 HFD 呈 CD36 依赖性地大幅促进转移——**抗 CD36 中和抗体**在原位模型中成功废除转移（Pascual et al., 2017）。类似地，肝癌中 CD36 摄取棕榈酸/油酸促 EMT，$\text{PTEN}/\text{PML}$ 双缺失前列腺癌中 SREBP 激活联合 HFD 即可将非转移瘤转化为转移瘤。
3. **临床患者直接证据**：无标记相干反斯托克斯拉曼散射（CARS）显微成像证实前列腺癌患者循环肿瘤细胞（CTCs）呈高脂质摄取与蓄积状态；TCGA 泛癌生物信息学分析显示浸润性肿瘤中 FA 摄取与 DNL 基因高频扩增，且与 EMT 评分显著正相关。

### 6.3 肿瘤干细胞（CSCs）的特异脂质脆弱性

肿瘤干细胞（CSCs / TICs）具有区别于主体肿瘤细胞的独特脂质依赖：
- **SCD1–棕榈油酸–PORCN–Wnt/$\beta$-catenin 轴 ⭐**：Wnt 蛋白的分泌与受体结合严格依赖[[豪猪O-酰基转移酶|Porcupine O-Acyltransferase (PORCN)]] 将单不饱和脂肪酸**棕榈油酸（C16:1）**共价修饰于 Wnt-3a 的保守 **Ser209** 位点（顺式双键弯曲构象有助于插入 Frizzled 受体疏水沟槽），因此 SCD 活性直接决定 Wnt/$\beta$-catenin 信号强度（Rios-Esteves & Resh, 2013）。此外，不饱和脂肪酸还可通过结合 **FAF1** 破坏 FAF1 与 $\beta$-catenin 的结合，阻止 $\beta$-catenin 降解（Kim et al., 2015）。
- **多癌种 CSC 特异脂质节点**：胶质母细胞瘤（GBM）CSCs 中 FASN 与 SCD 维持干性（抑制 SCD 诱发 ER 应激并增敏替莫唑胺），且 GSC 特异**超增强子**驱动 **ELOVL2** 合成 PUFA 磷脂，提高膜流动性以支撑 **EGFR** 信号（Gimple et al., 2019）；卵巢癌 CSCs 经拉曼光谱证实富含 $\Delta 9$ 不饱和脂肪酸并与 NF-$\kappa$B 构成干性正反馈环；肠干细胞（ISCs）中敲除 **LPCAT3** 意外激活成熟核内 SREBP2 并拉升胆固醇合成，在 $APC^{\min}$ 小鼠中剧烈加速成瘤，且可被他汀或羊毛甾醇合酶（LSS）抑制剂阻断（Wang et al., 2018a）；MYC 则通过诱导甲羟戊酸通路维持脑肿瘤起始细胞自我更新。

### 6.4 肿瘤微环境（TME）脂肪细胞共生与免疫抑制

- **癌细胞–脂肪细胞代谢共生**：见于卵巢癌（向大网膜脂肪垫转移）、乳腺癌、结直肠癌、黑色素瘤及白血病。癌细胞诱导脂肪细胞依赖 **FABP4** 发生脂解并分泌游离脂肪酸（FABP4 敲除显著阻断卵巢癌大网膜转移，Nieman et al., 2011）；脂肪细胞分泌的 FFA 经 **$\text{Ca}^{2+}$/钙调蛋白依赖性蛋白激酶激酶 2（CaMKK2）** 激活癌细胞 AMPK 与 FAO（Wen et al., 2017）。而在乳腺癌干细胞（BCSCs）中，脂肪细胞分泌的**瘦素（Leptin）**激活 **JAK/STAT3** 通路，STAT3 直接结合 ***CPT1B*** 启动子驱动 FAO，维持 BCSC 肿瘤球形成与化疗耐药（Wang et al., 2018b）。
- **胆固醇与氧化固醇的免疫耗竭效应**：高脂饮食衍生的氧化固醇 **27-羟基胆固醇（27-HC）** 通过增加促转移髓系免疫细胞并抑制细胞毒性 T 细胞功能推动乳腺癌转移（Baek et al., 2017）；肿瘤微环境中过高的**胆固醇**直接诱导 $\text{CD8}^+$ T 细胞耗竭（Ma et al., 2019）。

```mermaid
flowchart TB
    subgraph TME["肿瘤微环境 (TME) 异型脂质互作"]
        Adipocyte["脂肪细胞 (FABP4 介导脂解)"]
        Stellate["胰腺星状细胞 / 间质细胞"]
        Tumor["肿瘤细胞 / 肿瘤干细胞 (CSC)"]
        Immune["CD8+ T 细胞与髓系细胞"]
    end

    Adipocyte -->|"分泌 FFA"| Tumor
    Tumor -->|"CaMKK2 → AMPK → FAO"| Tumor
    Adipocyte -->|"分泌瘦素 (Leptin)"| BCSC["乳腺癌干细胞 (BCSC)"]
    BCSC -->|"JAK/STAT3 → CPT1B → FAO 维持干性"| BCSC
    Stellate -->|"分泌溶血磷脂"| ATX["胞外 ATX / ENPP2"]
    ATX -->|"生成 LPA"| Tumor
    Tumor -->|"PLA2/COX2 产生 PGE2"| Immune
    Tumor -->|"分泌胆固醇 / 27-HC"| Immune
    Immune -->|"阻断 IFN-I / 诱导 CD8+ T 细胞耗竭"| Escape["肿瘤免疫逃逸与转移"]
```

## 7. 临床靶向药物进展、转化瓶颈与联合策略

> [!info] 物理/生理直觉类比
> 单纯用小分子堵死肿瘤的“内部合成管线”（DNL/胆固醇合成），肿瘤立刻会通过“外源进口管线”（膳食脂质与微环境摄取）或“备用旁路”（FADS2）轻松绕行。真正的临床破局点在于**“断源+堵漏”双轨封锁**、**打击内外汇聚的咽喉要道（ACSL/LPLAT）**，或**顺势放大脂质重构本身制造的代谢软肋（NADPH 饥渴与铁死亡敏感）**。

### 7.1 核心靶向药物与临床/临床前转化全景表

| 靶点通路与酶 | 代表药物/干预手段 | 研发阶段与临床试验号（原文报告） | 核心适应证与临床前/临床机制 | 主要转化瓶颈与耐药/代偿机制 |
| :--- | :--- | :--- | :--- | :--- |
| **FASN**（脂肪酸从头合成） | **TVB-2640** | **II 期临床**：NCT03808558（单药）；NCT03179904（联用紫杉醇+曲妥珠单抗）；NCT03032484（联用贝伐珠单抗） | KRAS 突变 NSCLC；三阴性乳腺癌（原文表述）；高级别星形细胞瘤 | 外源膳食/微环境脂质摄取代偿；故探索联用抗血管生成药物（贝伐珠单抗）断供外源脂质 |
| **ACC1/2**（乙酰辅酶 A 羧化） | **ND-630**（原研用于 NASH）；**ND-646**（别构抑制剂） | ND-630：**I 期临床**（NCT02876796）；ND-646：临床前 | ND-646 在 $\text{Kras}/\text{p53}^{-/-}$ 与 $\text{Kras}/\text{Stk11}^{-/-}$ NSCLC 单药或联用卡铂抑瘤 | 外源脂质摄取代偿；抑制 ACC 降低丙二酰辅酶 A 可能反向激活 CPT1/FAO（需结合具体代谢背景评估） |
| **HMGCR**（甲羟戊酸通路） | **他汀类（Statins，如辛伐他汀）** | 多项流行病学与临床试验（辅助/预防结果不一致） | 阻断胆固醇、FPP 异戊二烯化、泛醌与角鲨烯生成；阻断 $APC^{\min}$/LPCAT3 缺失促瘤 | **显著剂量鸿沟**：临床降脂剂量仅 20–40 mg/人/天，而小鼠显效剂量达 60 mg/kg/天；高剂量临床试验尚待开展 |
| **SCD1**（$\Delta 9$ 去饱和） | **CVT-12012**（原文印为 CVT-12 and 012）；桦木酸 | 临床前（高生物利用度小分子已问世，待免疫健全模型评估） | 耗竭 MUFA 并使 SFA 蓄积，诱发 ER 应激与心磷脂减少致凋亡；增敏 GBM 替莫唑胺 | **双重逃逸**：(1) 外源不饱和脂质/溶血磷脂摄取代偿；(2) **FADS2 → Sapienate** 替代去饱和旁路耐药 |
| **CD36**（外源 FA 摄取） | 抗 CD36 中和抗体 | 临床前（口腔鳞癌、前列腺癌模型） | 阻断棕榈酸等外源 FA 摄取，几乎完全废除转移起始细胞（MICs）转移 | 对原发瘤抑制作用较弱，需与合成抑制剂或常规疗法联合 |
| **CPT1**（脂肪酸 $\beta$-氧化） | CPT1 抑制剂（引用文献含 etomoxir） | 临床前（TNBC PDX、原位 GBM）；**临床试验号原文未报告** | 阻断 FAO 供能与应激期 NADPH 再生，延缓肿瘤生长 | 代谢可塑性与正常高 FAO 器官（心、肝、肌）毒性窗口（`[背景补充]`） |
| **ACLY**（胞质乙酰辅酶 A 生成） | ACLY 抑制剂 | **原文未报告具体 ACLY 小分子药物及临床试验参数** | 阻断柠檬酸来源的胞质乙酰辅酶 A 供给 | **ACSS2 乙酸旁路**可在低糖/缺氧下绕过 ACLY 供给乙酰辅酶 A |
| **PORCN**（Wnt 酰基化） | **CGX1321** | **I 期临床**：NCT02675946、NCT03507998 | 胃肠道肿瘤；阻断依赖棕榈油酸的 Wnt 酰基化与分泌 | 拟与 SCD 抑制剂联用增效，但可能放大 Wnt 抑制相关的胃肠/骨骼毒性 |
| **LXR$\alpha$/$\beta$**（脂质核受体） | 逆向激动剂 **SR9243**；激动剂 **LXR-623** | 临床前 | SR9243 抑 SREBP1c/糖酵解；LXR-623 促 ABCA1 胆固醇外排杀伤 GBM | 高度依赖肿瘤组织背景（合成依赖型 vs. 胆固醇外排敏感型） |
| **G6PD / GSH 系统**（氧化还原脆弱性） | **Polydatin（虎杖苷，G6PD 抑制剂）**；GSH 合成抑制剂 | 临床前（转移性舌癌；VHL 缺失型 ccRCC） | 高 DNL 肿瘤极度渴求 NADPH，阻断 PPP/苹果酸酶诱发氧化崩溃；ccRCC 脂质蓄积增敏铁死亡 | 需精准筛选高 DNL 或 VHL 缺失型等生物标志物亚群 |

### 7.2 突破转化瓶颈的四大理性联合范式

作者在 *The Road Ahead* 中提出，未来靶向肿瘤脂质代谢必须超越“单一酶阻断”思维，转向四大系统级策略：
1. **阻断外源代偿（合成抑制 + 断供）**：将 FASN/ACC 抑制剂与**抗血管生成治疗**（如 TVB-2640 + 贝伐珠单抗）、**抗 CD36 抗体**或**精准膳食脂质限制**联用，封堵外源脂质逃逸窗口。
2. **靶向内外汇聚的共同下游**：直接抑制脂肪酸活化酶（**ACSL 家族**）或甘油骨架酯化酶（**LPLAT / GPAT / AGPAT**），同步切断内源 DNL 与外源摄取两条支流的下游利用。
3. **利用脂质重构衍生的代谢脆弱性（合成致死）**：针对高 DNL 肿瘤的巨额 NADPH 需求，联用 **PPP（G6PD 抑制剂 Polydatin）** 或苹果酸酶抑制剂诱发致命氧化应激；针对 FAO 受损伴脂质过载的 VHL 缺失型 ccRCC，靶向 **GSH/GPX4** 诱发铁死亡；针对 Wnt 驱动型肿瘤，探索 **PORCN 抑制剂（CGX1321）+ SCD 抑制剂** 协同阻断 Wnt 酰基化。
4. **联合免疫检查点抑制剂（ICB）**：鉴于 $\text{PGE}_2$、胆固醇与 27-HC 在微环境中强力压制 $\text{CD8}^+$ T 细胞与 IFN-I 信号，在免疫健全模型中将脂质代谢干预与抗 PD-1/PD-L1 等免疫治疗联用有望逆转免疫荒漠/耗竭微环境。

![snaebjornsson2020_illust4_tme_csc_therapy](../attachments/Zotero/snaebjornsson2020Greasing/snaebjornsson2020_illust4_tme_csc_therapy.webp)

> [!tip] 原理插图导读（图 4）：微环境脂质共生、干性维持与临床靶向转化策略
> 本图将综述后半段（pp. 69–72）浓缩为“微环境互作—干性脆弱性—临床破局”三层逻辑：左上聚焦脂肪细胞（FABP4/瘦素）、间质细胞（ATX-LPA）与免疫抑制轴（$\text{PGE}_2$、胆固醇/27-HC）；右上汇总 Wnt 棕榈油酰化、FAF1-$\beta$-catenin、CD36-MIC、ELOVL2-EGFR 与 LPCAT3-SREBP2 五大干性/转移核心节点；底部四张策略卡片直接对应作者提出的四大临床转化路径。

```mermaid
flowchart LR
    Target["肿瘤脂质代谢单药靶向困境: 外源摄取与旁路代偿"]
    Target --> S1["策略1: 合成+断供联用 (TVB-2640 + 贝伐珠单抗 / 抗CD36 / 膳食控制)"]
    Target --> S2["策略2: 打击共同下游 (抑制 ACSL 家族或 LPLAT 同步切断内外源)"]
    Target --> S3["策略3: 利用代谢脆弱性 (Polydatin 耗竭 NADPH / VHL缺失 ccRCC 诱发铁死亡)"]
    Target --> S4["策略4: 信号与免疫协同 (CGX1321+SCD抑制阻断Wnt / 清除PGE2与胆固醇增敏ICB)"]
```

## 8. 高阶自测题（科研级机制思辨）

**Q1. 为什么在临床试验中，常规降脂剂量的他汀类药物（如辛伐他汀 20–40 mg/天）未能展现出与小鼠临床前模型一致的显著抗肿瘤疗效？若从甲羟戊酸通路的“非胆固醇输出”角度设计联合方案，应重点关注哪两条分支？**

> [!success]- 点击展开参考答案与机制解析
> 1. **剂量鸿沟**：小鼠模型中产生明确抗肿瘤效应的辛伐他汀剂量高达 **60 mg/kg/天**，远超人类常规降脂剂量（20–40 mg/人/天），且临床前高剂量在小鼠中耐受良好；因此临床上高剂量他汀单药或联合试验仍属空白。
> 2. **核心非胆固醇输出分支**：
>    - **泛醌（CoQ10）分支**：维持线粒体呼吸链电子传递（低糖存活）、调控 ROS 并支撑嘧啶从头合成（结直肠癌与胰腺癌）；他汀耗竭泛醌可与氧化应激诱导剂或抗代谢药协同。
>    - **FPP 异戊二烯化与角鲨烯分支**：FPP 支撑 RAS/RHO 致癌信号与迁移（尤其在突变型 p53 肿瘤中）；而若肿瘤存在 SQLE 缺失（胆固醇营养缺陷型淋巴瘤），角鲨烯蓄积反而起抗氧化保护作用，提示上游抑制 HMGCR 比下游抑制 SQLE 更能瓦解该抗氧化防线。

**Q2. 为什么部分肿瘤细胞即使在完全无脂培养基中依然对 SCD1 抑制剂高度耐药？从酶动力学竞争角度阐明其分子机制，并指出该耐药切换带来的代谢代价。**

> [!success]- 点击展开参考答案与机制解析
> 1. **FADS2–Sapienate 替代去饱和旁路**：当 SCD1 受抑或缺失时，胞内棕榈酸（C16:0）大量蓄积，竞争性取代 FADS2 的天然底物（亚油酸与 $\alpha$-亚麻酸），被 FADS2 在 $\Delta 6$ 位点去饱和生成非常规单不饱和脂肪酸 **Sapienate（C16:1n-10）**（并可延伸为 8Z-十八碳烯酸），从而维持膜磷脂不饱和度、逃避内质网应激与凋亡（Vriens et al., 2019）。
> 2. **代谢代价**：棕榈酸竞争占据 FADS2 活性位点会抑制必需 PUFA 的转化，降低 $\gamma$-亚麻酸、类二十烷酸（如 $\text{PGE}_2$）及 DHA 等脂质信号介质的生成；同时提示在肝癌、肺癌等 FADS2 高表达肿瘤中需**联合抑制 SCD1 与 FADS2**。

**Q3. 比较 ACSL3 与 ACSL4 在调控膜磷脂脂肪酸组成中的底物偏好差异，并解释为何外源油酸（MUFA）抑制铁死亡严格依赖 ACSL3，而缓解棕榈酸诱导的脂毒性凋亡却不依赖 ACSL3？**

> [!success]- 点击展开参考答案与机制解析
> 1. **底物偏好差异**：**ACSL4** 强烈偏好活化 **PUFA**，是决定乳腺癌等细胞对 GPX4 抑制敏感性的关键促铁死亡酶；**ACSL3** 则同时高效活化 **MUFA 与 PUFA**。
> 2. **机制解耦**：
>    - **抗铁死亡（ACSL3 依赖）**：铁死亡的触发阈值取决于膜磷脂中易过氧化的 **PUFA 绝对/相对占比**。外源 MUFA 必须经 ACSL3 活化后才能竞争性**置换**膜磷脂中的 PUFA；敲除 ACSL3 后，细胞仅剩偏好 PUFA 的 ACSL4 主导活化，导致膜磷脂向 PUFA 倾斜，MUFA 无法建立铁死亡抵抗态。
>    - **抗棕榈酸脂毒性（非 ACSL3 依赖）**：脂毒性源于膜整体饱和度过高引发的刚性增加与 UPR。即使缺乏 ACSL3，其他酰基活化/转移酶仍可将油酸掺入磷脂中以稀释 SFA、降低整体饱和度，而无需特异性置换掉原有的 PUFA 磷脂（Magtanong et al., 2019）。

**Q4. 在葡萄糖剥夺或失巢应激下，肿瘤细胞为何反而激活脂肪酸 $\beta$-氧化（FAO）来抵抗氧化应激？请完整写出从能量感受器到胞质 NADPH 再生的分子级联。**

> [!success]- 点击展开参考答案与机制解析
> 葡萄糖剥夺或失巢应激会削弱磷酸戊糖途径（PPP）的胞质 NADPH 供给，导致 ROS 飙升。此时能量感受器 **LKB1/AMPK** 激活，产生双向协同效应：
> 1. **磷酸化失活 ACC1/2** → 直接关闭极度消耗胞质 NADPH 的脂肪酸从头合成（DNL），实现“节流”；
> 2. **丙二酰辅酶 A 水平下降** → 解除其对线粒体 **CPT1** 的别构抑制，强力开启 **FAO**；
> 3. **跨膜 NADPH 再生**：FAO 产生的线粒体乙酰辅酶 A 缩合为柠檬酸并输出至胞质，经胞质 **IDH1** 氧化为 $\alpha$-酮戊二酸同时将 $\text{NADP}^+$ 还原为 **NADPH**，维持谷胱甘肽抗氧化系统与细胞存活（Jeon et al., 2012; Carracedo et al., 2013）。

**Q5. 为什么针对同一核受体家族 LXR，逆向激动剂（SR9243）与激动剂（LXR-623）在不同肿瘤模型中都能产生显著的抗肿瘤效应？**

> [!success]- 点击展开参考答案与机制解析
> LXR/RXR 异源二聚体结合 LXRE 后同时正向转录调控两套功能方向迥异的靶基因：**促脂合成轴（*SREBF1a/1c*）**与**促胆固醇外排轴（*ABCA1*）**（见 Figure 2B）：
> - 在高度依赖糖酵解与从头脂质合成的肿瘤中，逆向激动剂 **SR9243** 压制 LXR 活性，下调 SREBP1c 及糖酵解/脂合成基因，通过“断合成”抑瘤；
> - 在高度依赖外源胆固醇供给（自身合成能力弱或胆固醇需求极高）的胶质母细胞瘤（GBM）中，激动剂 **LXR-623** 强力诱导 **ABCA1** 介导胆固醇外排（并抑制 LDLR 摄取），通过“抽空胆固醇池”诱发细胞死亡。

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
