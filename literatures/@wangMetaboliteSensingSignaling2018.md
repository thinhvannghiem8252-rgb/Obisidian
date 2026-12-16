---
title: Metabolite sensing and signaling in cell metabolism
tags:
- Literature/TumorMetabolism
- metabolism/metabolite-sensing
- metabolism/cell-signaling
- pathway/ampk-mtorc1
- pathway/post-translational-modification
- literature/review
authors:
- Yi-Ping Wang
- Qun-Ying Lei
journal: Signal transduction and targeted therapy
year: 2018
doi: 10.1038/s41392-018-0024-7
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: wangMetaboliteSensingSignaling2018
zotero-key: YEKHK65J
zotero_uri: zotero://select/library/items/YEKHK65J
published: '2018'
---

# Metabolite sensing and signaling in cell metabolism

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YEKHK65J)
> - **PDF 附件**：[Wang and Lei - 2018 - Metabolite sensing and signaling in cell metabolism.pdf](zotero://open-pdf/library/items/GCWZDNQJ)
> - **Citekey**：`@wangMetaboliteSensingSignaling2018`

---

> [!abstract] 文献核心定位与顶层结论
> **Yi-Ping Wang & Qun-Ying Lei**（复旦大学雷群英团队，*Signal Transduction and Targeted Therapy*, 2018, 3:30）系统构建了细胞感知代谢物波动并将其转化为信号指令的统一理论框架。全文核心贡献在于：
> 1. 提出**“[[传感器|Sensor]]–[[换能器|Transducer]]–[[效应器|Effector]]”三元模型（Ternary Model）**，以 [[AMP激活蛋白激酶|AMPK]] 与 [[哺乳动物雷帕霉素靶蛋白复合物1|mTORC1]] 为双极范式，解构代谢信号流。
> 2. 界定真正意义上的**代谢物传感器（Metabolite Sensor）三大金标准**：**特异性（Specificity）**、**动态可逆性（Dynamicity，$K_d$ 落入生理浓度波动区间）**与**功能转化性（Functionality）**。
> 3. 将已知代谢物感知机制归类为三大作用模式：**模式 I 单分子传感器介导信号**、**模式 II 多组分感知模块**与**模式 III 共价偶联感知**，并前瞻性提出 RNA [[核糖开关|Riboswitch]]、代谢物–蛋白互作组筛选、亚细胞区室化及肿瘤/代谢病/衰老靶向干预路线。

## 1. 学术背景、历史演进与综述边界核对

早期的经典生物化学（20 世纪 60 年代达到顶峰）绘制了详尽的代谢途径图谱，却形成了一种偏见：营养物的摄取与利用被视为细胞自主的、稳态的“管路水流”，与基因转录和信号转导彼此割裂。Wang & Lei (2018) 通过三段关键历史脉络推翻了这一静态观点，证明**代谢物感知本质上是细胞的“决策过程（Decision-making process）”**：

1. **原核碳源感知的遗传范式（1950s）**：细菌[[乳糖操纵子|lac operon]]通过**乳糖阻遏蛋白（lac repressor）**直接结合乳糖，并通过**分解代谢物激活蛋白（[[CAP|catabolite activator protein]]）**结合葡萄糖匮乏指示物 **cAMP**，动态微调乳糖分解酶与转运体的转录，避免无谓的蛋白质合成浪费。
2. **营养状态调控蛋白磷酸化信号（1970s）**：高糖饮食可提升大鼠肝细胞 ATP 并重塑核仁结构（但不改变核蛋白整体磷酸化）；相反，急性营养饥饿会诱导四膜虫（*Tetrahymena pyriformis*）核糖体蛋白 S6 显著磷酸化，短期氨基酸饥饿则会提高 Landschutz 肿瘤细胞核酸性蛋白（而非组蛋白）的磷酸化水平——这首次提示营养物直接调控胞内磷酸化信号网络。
3. **代谢物共价修饰大分子（1960s–1970s）**：1960 年代发现 $\text{NAD}^+$ 基团可掺入蛋白，随后证实白喉毒素依赖的 $\text{NAD}^+$ 源性 **ADP-核糖基化**修饰延伸因子 **Ef-2** 可直接阻断蛋白质合成；1970 年发现 HeLa 细胞可摄取培养基中的**乙酸（Acetate）**并偶联至组蛋白（即[[组蛋白乙酰化|Histone acetylation]]）。雷群英团队前期工作（Gao et al., *Nat. Commun.*, 2016）进一步证实，缺氧条件下乙酸可作为表观遗传代谢物驱动从头脂质合成（*de novo* lipid synthesis）。

> [!warning] 文献覆盖边界核对（零幻觉声明）
> 本篇综述聚焦于**三元架构**与**三大作用模式**的精选代表性通路，并非百科全书式穷举。以下常见代谢感知通路在 Wang & Lei (2018) **原文中未涵盖或未展开**，本笔记中仅在必要处标注 `[背景补充]` 以保持知识体系连贯，绝不归因于原文：
> - **葡萄糖–ChREBP 轴**：原文未提及。`[背景补充]` 碳水化合物反应元件结合蛋白（ChREBP）感知糖酵解/PPP 中间体（如 G6P、Xu5P、F-2,6-BP）入核激活生脂基因转录。
> - **氨基酸–GCN2 轴**：原文未提及。`[背景补充]` 氨基酸匮乏导致未负载 tRNA 蓄积，激活 GCN2 激酶磷酸化 eIF2α，触发整合应激反应（ISR）。
> - **胆固醇–SCAP/SREBP 感知机制、脂肪酸–PPARs 及 GPR40/120**：原文仅提及 **SREBP1c** 作为 AMPK 的下游磷酸化底物（抑脂），**未讨论**内质网 SCAP–Insig–SREBP 固醇感知、核受体 PPARs 或游离脂肪酸受体 GPR40/GPR120。
> - **2-HG / 延胡索酸抑制 $\alpha$-KG 依赖性双加氧酶（TET/JmjC）**：原文仅在表观修饰中提及 OGT 糖基化修饰 **TET3** 及缺氧时 $\text{O}_2$ 依赖性 **PHD–HIF** 羟化，**未讨论** 2-HG 或延胡索酸竞争性抑制 $\alpha$-KG 双加氧酶的致癌代谢物机制。

---

## 2. 核心理论架构：三元模型与传感器三大判定法则

### 2.1 三元模型（Sensor–Transducer–Effector）与双极范式

Wang & Lei (2018) 将 [[AMPK]] 与 [[mTORC1]] 的信号拓扑抽象为一个普适的工程化三元信息流模型：**代谢物（M）$\rightarrow$ 传感器（Sensor）$\rightarrow$ 换能器（Transducer）$\rightarrow$ 效应器（Effector）**。

- **物理/工程直觉类比**：细胞好比一座高度自动化的化工厂。**传感器**相当于直接浸泡在反应釜里的化学浓度探头（环境翻译器）；**换能器**相当于汇总多路探头电信号并执行“与/或/非”逻辑运算的中央 PLC 控制器（可以是一个激酶亚基，也可以是一整套信号通路群）；**效应器**则是接到指令后开合阀门、启停产线的执行机构。

![wang2018_fig1](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_fig1.webp)

**原文献 Fig. 1 逐 Panel 精讲**：
- **Panel A（AMPK 介导的能量感知与信号转导）**：AMPK 为进化高度保守的异源三聚体，由催化亚基 **$\alpha$** 与两个调节亚基 **$\beta$、$\gamma$** 组成。**$\gamma$ 亚基**（橙色，传感器）含 **4 个[[胱硫醚-β-合酶结构域|CBS domains]]**，可结合 AMP/ADP/ATP 以感知细胞 **AMP:ATP 比值**。葡萄糖匮乏导致能量危机时，AMP 结合 $\gamma$ 亚基诱发三聚体大幅构象重排，暴露 **$\alpha$ 亚基**（蓝色，换能器）的激酶催化口袋。激活后的 AMPK 磷酸化下游效应器（绿色）：① 磷酸化 **ACC1**（乙酰辅酶 A 羧化酶 1）与 **SREBP1c**，抑制脂肪酸与胆固醇合成；② 磷酸化 **ULK1**，增强受损线粒体自噬（mitophagy）与线粒体生物发生；③ 磷酸化 Rab-GAP 蛋白 **TBC1D1**，促进 **GLUT4** 向质膜转位以加速葡萄糖摄取。总效应为**分解代谢 $\uparrow$、合成代谢 $\downarrow$**，防止能量货币 ATP 透支。
- **Panel B（mTORC1 介导的氨基酸感知与信号转导）**：⭐ ==mTOR 激酶本身并非氨基酸传感器==，而是依赖上游特异传感器蛋白读取氨基酸丰度，将 **Rag GTPase** 切换至活性构象，促进 **mTOR 与 Raptor** 结合从而激活 mTORC1。活化的 mTOR 磷酸化效应器 **p70-S6K1** 与 **4E-BP1**（eIF4E 结合蛋白 1），激活翻译起始复合物并大幅促进蛋白质合成，同时抑制自噬（Autophagy $\downarrow$）。因蛋白质合成极度耗能，AMPK 与 mTORC1 之间存在密切的信号交叉对话（如双向磷酸化 ULK1）。
- **Panel C（通用三元工作模型）**：橙色 Sensor（感知代谢物 M）$\rightarrow$ 蓝色 Transducer（整合决策）$\rightarrow$ 绿色 Effector（执行生物学输出）。

### 2.2 代谢物传感器的三大判定准则与 $K_d$ 动力学阈值匹配

并非所有能与代谢物结合的蛋白都是传感器。作者借用工程学定义，提出判定**真正代谢物传感器（Bona fide metabolite sensor）**的三项严格标准：

1. **特异性（Specificity）**：拥有结构可识别的保守代谢物结合结构域，能高度精准地识别目标代谢物。
2. **动态可逆性（Dynamicity）**：结合必须可逆，使信号得以自由“开/关”；⭐ ==最核心的定量条件是解离常数 $K_d$ 必须落在该代谢物的生理浓度波动范围内==。实验验证金标准为**竞争性代谢物结合实验（Competitive metabolite-binding assay）**——即利用游离的同位素标记代谢物与传感器已结合的代谢物进行竞争置换。
3. **功能转化性（Functionality）**：代谢物的结合与解离必须引起传感器构象重排或蛋白-蛋白相互作用（PPI）改变，从而将化学浓度信号“翻译”为细胞网络可识别的生物学信号。

从配体结合热力学看，单结合位点传感器的结合分数 $\theta$ 服从朗缪尔双曲线方程，其对代谢物对数浓度变化的灵敏度（响应斜率）为：

$$\theta = \frac{[M]}{[M] + K_d}, \qquad \frac{\mathrm{d}\theta}{\mathrm{d}\ln [M]} = \frac{K_d [M]}{([M] + K_d)^2} = \theta(1 - \theta)$$

由求导可知，当且仅当 $[M] = K_d$（即 $\theta = 0.5$）时，灵敏度 $\frac{\mathrm{d}\theta}{\mathrm{d}\ln[M]}$ 取得极大值 $0.25$。若 $K_d \ll [M]_{\text{phys}}$（亲和力过强），传感器在生理窗口内恒定饱和（$\theta \to 1$），丧失“关断”能力；若 $K_d \gg [M]_{\text{phys}}$（亲和力过弱），传感器始终空载（$\theta \to 0$），丧失“开启”能力。

![wang2018_illust1_ternary_sensor_criteria](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_illust1_ternary_sensor_criteria.webp)

> [!tip] 原理插图导读（自制图 1：三元架构与传感器动力学阈值）
> 本图将 Wang & Lei (2018) 第 2–3 页的理论核心可视化：左侧对比了“一体式 AMPK”与“分体式 mTORC1”在三元模型中的角色映射及传感器三大准则；右侧通过 $\theta$–$\log_{10}[M]$ 结合曲线直观演示为何 $K_d \approx [M]_{\text{phys}}$ 才能落入高斜率灵敏响应区，并汇总了原文报告的全部 6 组定量亲和力参数（SAMTOR $7\ \mu\text{M}$、Sestrin2 $20\ \mu\text{M}$、CASTOR1 $24.2\text{–}34.8\ \mu\text{M}$、GPR91 $25\text{–}56\ \mu\text{M}$、GPR99 $32\text{–}69\ \mu\text{M}$ 及高 $K_m$ 的 SLC38A9）。

---

## 3. 三大代谢物感知作用模式深度拆解

Wang & Lei (2018) 将纷繁复杂的细胞代谢物感知机制归纳为三大作用模式：**单分子传感器介导信号**、**多组分感知模块**与**共价偶联感知**。三者并非互斥，同一代谢物（如 $\text{NAD}^+$、亮氨酸、FBP）往往可并行调用多种模式。

```mermaid
flowchart TB
    M["细胞内/外代谢物波动 Δ[M]"] --> M1["模式 I：单分子传感器介导信号<br/>(有保守结合口袋，非共价可逆)"]
    M --> M2["模式 II：多组分感知模块<br/>(≥2分子协同，无单一保守口袋)"]
    M --> M3["模式 III：共价偶联感知<br/>(酶促载体转移或直接化学修饰)"]

    M1 --> A1["糖酵解/能量：FBP–Aldolase–AMPK; FBP–PKM2"]
    M1 --> A2["氨基酸：Leu–Sestrin2; Arg–CASTOR1/SLC38A9; SAM–SAMTOR"]
    M1 --> A3["TCA/氧化还原：Succinate–GPR91; α-KG–GPR99; NAD+–DBC1–PARP1"]

    M2 --> B1["缺氧乳酸：Lactate–NDRG3/VHL–c-Raf–ERK"]
    M2 --> B2["氧化PPP：Ru5P–LKB1/AMPK–生脂放行"]
    M2 --> B3["肿瘤免疫：PEP–SERCA/ER–Ca2+–NFAT"]

    M3 --> C1["糖/脂修饰：OGT–G6PD/TET3; GGPP–RHO–YAP/TAZ"]
    M3 --> C2["氨基酸修饰：微管Tyr/Glu/Gly; 20种ARS赖氨酸氨酰化(RagA/B)"]
    M3 --> C3["中间体修饰：1,3-BPG; 琥珀酰化; SAM/Ac-CoA; GSH; NAD+"]
```

![wang2018_illust3_three_modes_landscape](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_illust3_three_modes_landscape.webp)

> [!tip] 原理插图导读（自制图 3：三大感知模式全景对比）
> 本图横向并排对比了 Wang & Lei (2018) 提出的三类感知机制在结构特征、代表通路与生理输出上的本质差异：模式 I 依赖高精度口袋实现毫秒–分钟级快速变构开关；模式 II 突破“单结合域”限制，借助复合物界面协同整合缺氧、PPP 通量与免疫代谢信号；模式 III 则将代谢物直接“刻写”到蛋白侧链，赋予信号更持久的表观与代谢记忆。

### 3.1 模式 I：单分子传感器介导的信号转导（Metabolite Sensor-Mediated Signaling）

在该模式下，明确的单个传感器蛋白直接与代谢物发生非共价物理结合，并通过构象改变或复合物重组向下游传递信号。

![wang2018_fig2](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_fig2.webp)

**原文献 Fig. 2 逐 Panel 精讲**：
- **Panel A（FBP–Aldolase–AMPK 轴：不依赖 AMP/ATP 的葡萄糖感知）**：经典观点认为 AMPK 仅在能量耗竭（AMP:ATP 升高）时激活；但林圣彩团队突破性发现（Zhang et al., *Nature*, 2017，原文 Ref. 35），葡萄糖剥夺导致糖酵解中间体**[[果糖-1,6-二磷酸|FBP]]（Fructose-1,6-bisphosphate）**骤降时，糖酵解酶**[[醛缩酶|Aldolase]]**作为直接葡萄糖传感器，以**空载（FBP-unbound）状态**促进 **AMPK** 与溶酶体表面的 **V-ATPase、Ragulator、Axin 及 LKB1** 组装形成激活复合物。⭐ ==这使细胞在 ATP 尚未耗竭之前就能提前“嗅出”碳源断供并启动节能程序==。
- **Panel B（mTORC1 氨基酸感知网络）**：
  - **精氨酸双区室感知**：① 溶酶体跨膜精氨酸转运体 **[[SLC38A9]]** 对精氨酸转运具有**高 $K_m$**（原文未报告具体数值），在溶酶体腔精氨酸充足时以精氨酸依赖方式结合 **Rag GTPases** 与 **Ragulator**，促进活性 mTORC1 复合物组装；② 胞质传感器 **[[CASTOR1]]** 在精氨酸匮乏时结合并抑制 **GATOR2**，精氨酸直接结合 CASTOR1 的 **ACT 结构域**（$K_d = 24.2\text{–}34.8\ \mu\text{M}$），瓦解 CASTOR1–GATOR2 结合从而解除抑制、激活 mTORC1。
  - **亮氨酸感知（[[Sestrin2]]）**：亮氨酸结合 Sestrin2 的特异口袋（$K_d \approx 20\ \mu\text{M}$，口袋突变会改变亮氨酸亲和力），促使 Sestrin2 从 **GATOR2** 上释放，进而激活 mTORC1（注：Fig. 2b 标注为 `Sestrin1/2`，正文重点讨论 Sestrin2）。
  - **SAM / 甲硫氨酸感知（[[SAMTOR]]）**：胞内 **S-腺苷甲硫氨酸（SAM）** 水平与甲硫氨酸丰度紧密偶联。SAM 结合 SAMTOR（$K_d \approx 7\ \mu\text{M}$），破坏 SAMTOR 与 **GATOR1**（RagA/B 的 GTPase 激活蛋白 GAP）的结合；甲硫氨酸饥饿导致 SAM 下降，增强 SAMTOR–GATOR1 结合进而抑制 mTORC1。
- **Panel C（DBC1 依赖的 $\text{NAD}^+$ 感知与衰老 DNA 修复）**：衰老的重要标志之一是 DNA 损伤累积，补充 $\text{NAD}^+$ 对老年动物具有抗衰逆转效应。同源结构建模与生化实验证实（Li et al., *Science*, 2017，原文 Ref. 39），**$\text{NAD}^+$**（而非其他核糖核苷酸）特异性结合 **[[DBC1]]（Deleted in breast cancer 1）** 的 **[[Nudix同源结构域|NHD domain]]**，在生理浓度范围内剂量依赖性地阻断 DBC1 与 DNA 修复酶 **[[PARP1]]** 的结合，从而解除 DBC1 对 PARP1 的抑制。衰老动物胞内 $\text{NAD}^+$ 下降 $\rightarrow$ DBC1–PARP1 结合增强 $\rightarrow$ DNA 损伤应答受损。此外，$\text{NAD}^+$ 亦作为去乙酰化酶 **[[Sirtuins|SIRT]]** 的必需底物参与蛋白乙酰化感知。

![wang2018_illust2_lysosome_ampk_mtorc1_hub](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_illust2_lysosome_ampk_mtorc1_hub.webp)

> [!tip] 原理插图导读（自制图 2：溶酶体双极代谢决策中枢）
> 本图将原文 Fig. 1、Fig. 2a/b 与 Fig. 3b 整合至同一亚细胞空间——**溶酶体膜**。清晰展现了为何 **V-ATPase–Ragulator** 支架既是“碳源危机极（FBP–Aldolase–Axin–LKB1–AMPK）”的激活平台，又是“氨基酸充足极（Sestrin2/CASTOR1/SAMTOR/SLC38A9–GATOR–Rag–mTORC1）”的招募平台，并标注了 Ru5P 对 LKB1–AMPK 的反向制动及 AMPK–mTORC1 交叉对话的生理逻辑。

**模式 I 中的其他关键非经典机制（正文第 3–4 页）**：
- **GPCR 作为胞外 TCA 循环中间体传感器**：原先的孤儿受体 **[[GPR91]]（SUCNR1）** 为**琥珀酸（Succinate）**受体（体外 $\text{EC}_{50} = 25\text{–}56\ \mu\text{M}$），**[[GPR99]]（OXGR1）** 为 **$\alpha$-酮戊二酸（$\alpha$-KG）**受体（$\text{EC}_{50} \approx 32\text{–}69\ \mu\text{M}$）。三维模拟提示二者均利用**碱性中央空腔**结合配体的**二羧酸基团**。在小鼠肾皮质中二者呈严格组织区室化分布：GPR91 主表达于**近端小管**（通过激活肾素-血管紧张素系统介导升压效应），GPR99 主表达于**远端小管**。
- **代谢酶的变构自感知与非经典信号功能**：代谢酶本身即可充当传感器。除 **Aldolase** 感知 FBP 调控 AMPK 外，**[[丙酮酸激酶M2|PKM2]]** 感知糖酵解指示物 **FBP** 并发生**二聚体–四聚体构象转变**以加速糖酵解通量（原文同时引用 Ref. 43 提示 K433 乙酰化可驱动 PKM2 蛋白激酶活性与核定位）。
- **转运体的“转运-感知”双功能潜能（Transceptor）**：受溶酶体精氨酸转运体 **SLC38A9** 启发，作者指出 **SLC7A11**（胱氨酸/谷氨酸逆向转运体）、**ASCT2/SN2**（谷氨酰胺转运体）及 **MCT1/4**（乳酸转运体）均极有可能兼具物质跨膜转运与代谢物信号感知双重职能。

### 3.2 模式 II：多组分代谢物感知模块（Metabolite-Sensing Module）

当细胞需要感知某些缺乏经典保守结合口袋的代谢物时，往往演化出由**两个及以上分子协同组成**的“感知模块（Module）”，各组分必须协同工作才能完成信号读取。

![wang2018_fig3](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_fig3.webp)

**原文献 Fig. 3 逐 Panel 精讲（黄色虚线框代表多组分感知模块）**：
- **Panel A（NDRG3–VHL 模块：独立于 HIF 的缺氧乳酸感知）**：常规缺氧应答依赖 $\text{O}_2$ 敏感的 **PHD**（脯氨酰羟化酶）失活从而稳定 **HIF**。而 Wang & Lei 重点解析了 Lee et al. (*Cell*, 2015，Ref. 46) 发现的 **HIF 非依赖性乳酸感知通路**：缺氧时糖酵解增强导致乳酸蓄积，乳酸被 **[[NDRG3]]** 感知后破坏 **NDRG3–VHL** 复合物，阻断 VHL 介导的泛素化降解；稳定蓄积的 NDRG3 进一步激活 **c-Raf–ERK1/2** 信号通路，驱动**血管生成与细胞增殖**。
- **Panel B（LKB1–AMPK 模块：氧化型 PPP 中间体 Ru5P 感知）**：生物合成不仅需要能量（ATP），更需要碳骨架与还原力。氧化型[[磷酸戊糖途径|PPP]]同时供给核苷酸合成所需的核糖与脂质合成所需的 **NADPH**。**[[核酮糖-5-磷酸|Ru5P]]**（Ribulose-5-phosphate，氧化型 PPP 中间体）可特异性破坏 **LKB1 与 AMPK 的相互作用**（Lin et al., *Nat. Cell Biol.*, 2015，Ref. 49），从而下调 AMPK 活性并解除其对生脂的抑制。⭐ ==物理直觉上，Ru5P 是向 AMPK 发出的“核糖与 NADPH 原料已就绪、可以解除节能制动并启动脂质/核苷酸合成”的放行绿灯（Ready-to-go signal）==。
- **Panel C（SERCA–ER 模块：肿瘤浸润 T 细胞的 PEP 代谢检查点）**：肿瘤微环境（TME）中葡萄糖高度受限，导致肿瘤浸润 T 细胞有氧糖酵解水平低下。糖酵解中间体**[[磷酸烯醇式丙酮酸|PEP]]** 被内质网膜钙泵 **[[SERCA]]**（肌浆网/内质网 $\text{Ca}^{2+}$-ATPase）与内质网（ER）组成的模块（可能协同尚未鉴定的未知蛋白）感知，诱发 SERCA **半胱氨酸氧化及活性抑制**（Ho et al., *Cell*, 2015，Ref. 50），阻断胞质 $\text{Ca}^{2+}$ 向内质网腔回流，从而维持高水平**胞质 $\text{Ca}^{2+}$** 并激活 **[[活化T细胞核因子|NFAT]]** 信号通路（注：原文第 5 页正文将 NFAT 误拼为 `NAFT`，Fig. 3c 图注拼写正确），增强 T 细胞抗肿瘤免疫监视功能；TME 缺糖引起 PEP 枯竭时，该检查点失灵，导致抗肿瘤 T 细胞功能耗竭。

### 3.3 模式 III：共价偶联感知模式（Sensing by Conjugating）

代谢物可通过共价键直接修饰蛋白质或核苷酸。由于大多数共价修饰为**酶促反应**，其修饰水平在动力学上直接受限于代谢物底物（或其高能载体）的胞内丰度，因此**共价修饰本身即是一种兼具“感知”与“长效记忆”的信号转导机制**。

![wang2018_fig4](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_fig4.webp)

**原文献 Fig. 4 逐 Panel 精讲**：
- **Panel A（代谢物–载体共价修饰循环）**：共价转移常借助高能**代谢物载体（Metabolite-carrier）**降低反应能垒，包括 **Prenyl-PP**（异戊二烯二磷酸）、**Ac-CoA**（乙酰辅酶 A）、**GlcNAc-UDP**（UDP-N-乙酰葡糖胺）及 **Aminoacyl-tRNA**（氨酰-tRNA），将代谢物基团（M）可逆地写入蛋白或由去修饰酶擦除。
- **Panel B（四大类蛋白偶联代谢物谱系）**：糖类（Glucose, Fructose...）、脂类（Myristate, Palmitate, Cholesterol...）、氨基酸（Leucine, Arginine, Glycine, Glutamine...）及代谢中间体（1,3-BPG, Acetyl-CoA, SAM, Succinate, Glutathione...）。

**四大类共价偶联机制的原文核心细节**：
1. **糖修饰（Sugar modification）**：分为非酶促**糖化（Glycation，葡萄糖/果糖直接共价结合）**与 ATP 依赖性酶促**糖基化（Glycosylation，如 [[O-连接N-乙酰葡糖胺转移酶|OGT]] 介导的 O-GlcNAcylation）**。① 缺氧条件下，OGT 促进 PPP 限速酶 **[[G6PD]]** 的 O-GlcNAc 糖基化，提高其酶活以加速核苷酸与脂质合成，支持肿瘤增殖；② 低糖条件下，DNA 羟化酶 **[[TET3]]** 呈低糖基化状态并伴随**核定位增强**（其具体表观遗传下游效应原文注明尚待阐明）。
2. **脂修饰（Lipid modification）**：不可溶脂质（肉豆蔻酸、棕榈酸、胆固醇、异戊二烯基）通过共价锚定主要调控蛋白的**亚细胞膜定位**与活性。典型范例为[[甲羟戊酸途径|Mevalonate pathway]]关键中间体 **香叶基香叶酰焦磷酸（[[GGPP|Geranylgeranyl-PP]]）** 作为供体驱动 **RHO GTPase** 的香叶基香叶酰化，增强其细胞膜定位并激活下游 **YAP/TAZ** 转录共激活因子，从而将甲羟戊酸代谢通量直接耦联至细胞增殖。
3. **氨基酸修饰（Modification of protein by amino acids）**：包含**无载体游离修饰**与 **tRNA 载体依赖性氨酰化**两大分支：
   - *无载体微管蛋白修饰*：1974 年发现 **TTL**（微管蛋白酪氨酸连接酶）与 **TCP**（微管蛋白羧肽酶）可逆催化 $\alpha$-微管蛋白 C 端的**酪氨酸化/去酪氨酸化**；1990 年代发现 **TTLL** 家族（写入酶）与特定羧肽酶/金属肽酶（擦除酶）在微管蛋白谷氨酸残基的 $\gamma$-羧基上形成链状**多聚谷氨酰化**与**多聚甘氨酰化**，进而通过细胞骨架调控营养运输与细胞运动。
   - *tRNA 依赖性[[蛋白氨酰化|Protein aminoacylation]]*：1965 年首次在无蛋白合成的无细胞体系中发现 tRNA 依赖的放射性氨基酸掺入，早期认为真核生物仅限于精氨酸（2007 年质谱在细胞骨架与代谢蛋白中鉴定出 **43 个精氨酰化蛋白**，多修饰于内部 Lys/Ser/Thr 等侧链，或与 Glu 羧基/N 端氨基形成酰胺键）。⭐ ==2018 年重大突破（He et al., *Cell Metab.*, 2018，Ref. 74）证实：除精氨酸外，其余 19 种蛋白源氨基酸均可由各自对应的氨酰-tRNA 合成酶（ARS）转移至底物蛋白赖氨酸的 $\varepsilon$-氨基上！其中 **RagA/B 的亮氨酰化（Leucylation）** 可直接向 mTOR 激酶传递亮氨酸充足信号并调控氨基酸代谢==。
4. **代谢中间体与氧化还原修饰（Metabolic intermediates）**：
   - **[[1,3-二磷酸甘油酸|1,3-BPG]]**：高活性糖酵解中间体共价修饰糖酵解酶赖氨酸侧链，生成 **3-磷酸甘油酰赖氨酸（3-phosphoglyceryl-lysine）**，抑制糖酵解酶活性，在高糖状态下实现糖酵解的**直接代谢负反馈**。
   - **琥珀酰化（Succinylation）**：原文文本写作“Succination of lysine residues”但援引 SIRT5 去琥珀酰化经典文献（Ref. 76–78，靶向 IDH2、线粒体呼吸与过氧化物酶体 ACOX1/溶酶体功能），本质即赖氨酸琥珀酰化协调 TCA 循环、线粒体呼吸与细胞器稳态。
   - **小分子有机酸与组蛋白表观编码**：甲硫氨酸循环产物 **SAM** 驱动组蛋白赖氨酸/精氨酸甲基化（调控自噬与单碳代谢-基因表达耦联）；葡萄糖与乙酸来源的 **乙酰辅酶 A（Acetyl-CoA）** 驱动赖氨酸乙酰化，将碳源丰度传递至代谢、信号与表观遗传；此外组蛋白还存在多种小分子有机酸酰化修饰（如巴豆酰化，Ref. 51），其感知功能有待挖掘。
   - **谷胱甘肽（Glutathione）与 $\text{NAD}^+$**：氧化应激下谷胱甘肽共价修饰蛋白半胱氨酸残基（**S-谷胱甘肽化**），充当关键氧化还原信号开关；$\text{NAD}^+$ 既可直接共价偶联蛋白（ADP-核糖基化），又作为 **SIRT** 家族去酰化酶（去除乙酰化/氨酰化/琥珀酰化）的消耗性底物而充当能量传感器。

```mermaid
flowchart LR
    subgraph C1["载体依赖型共价偶联 (Metabolite-Carrier)"]
        U["UDP-GlcNAc"] -->|OGT| G6["G6PD活性↑ (缺氧PPP)<br/>TET3核定位调控 (低糖)"]
        P["GGPP (Prenyl-PP)"] -->|"异戊二烯化"| RH["RHO GTPase上膜<br/>→ YAP/TAZ激活"]
        AC["Acetyl-CoA / SAM"] -->|"乙酰化 / 甲基化"| HI["组蛋白表观重编程<br/>(脂合成 / 自噬 / 转录)"]
        TR["Aminoacyl-tRNA"] -->|"20种ARS修饰Lys ε-NH2"| RG["RagA/B亮氨酰化<br/>→ mTORC1激活"]
    end
    subgraph C2["无载体直接共价修饰"]
        BPG["1,3-BPG"] -->|"pgK修饰"| GE["糖酵解酶抑制<br/>(高糖负反馈)"]
        AA["游离 Tyr / Glu / Gly"] -->|"TTL / TTLL"| TB["微管蛋白修饰<br/>(运输与迁移)"]
        GS["GSH / 还原糖"] -->|"S-谷胱甘肽化 / 糖化"| OX["氧化应激信号 /<br/>蛋白功能改变"]
    end
```

---

## 4. 全文核心代谢物 × 传感器 × 下游效应全景总表

下表严格依据 Wang & Lei (2018) 原文内容与实测参数汇编（原文未给出的数值一律标注“原文未报告”）：

| 代谢物类别 | 具体代谢物 | 传感器 / 感知模块 / 修饰酶 | 感知模式 | 结合结构域与 $K_d$ / $\text{EC}_{50}$ | 亚细胞/组织定位 | 下游信号通路与生物学效应 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **能量/核苷酸** | AMP / ADP / ATP | AMPK $\gamma$ 亚基 | 模式 I | 4 个 CBS 结构域；原文未报告精确 $K_d$ | 胞质 / 溶酶体表面 | 暴露 $\alpha$ 激酶口袋；磷酸化 ACC1/SREBP1c（抑脂）、ULK1（促线粒体自噬）、TBC1D1（GLUT4 上膜） |
| **糖酵解中间体** | FBP（果糖-1,6-二磷酸） | **Aldolase**（醛缩酶） | 模式 I | 催化/FBP 结合口袋；原文未报告精确 $K_d$ | 胞质 $\leftrightarrow$ 溶酶体膜 | FBP 耗竭时招募 V-ATPase–Ragulator–Axin–LKB1–AMPK，不依赖 AMP/ATP 激活 AMPK |
| **糖酵解中间体** | FBP | **PKM2**（丙酮酸激酶 M2） | 模式 I（变构） | 变构激活位点；原文未报告精确 $K_d$ | 胞质 | 诱导二聚体向四聚体转变，促进糖酵解通量 |
| **糖酵解中间体** | PEP（磷酸烯醇式丙酮酸） | **SERCA–ER 模块**（含潜在未知蛋白） | 模式 II | 无单一保守口袋；原文未报告 $K_d$ | 肿瘤浸润 T 细胞 ER 膜 | 诱发 SERCA 半胱氨酸氧化失活 $\rightarrow$ 阻断 ER $\text{Ca}^{2+}$ 内流 $\rightarrow$ 胞质 $\text{Ca}^{2+}\uparrow \rightarrow$ 激活 NFAT 抗肿瘤效应 |
| **糖酵解中间体** | 1,3-BPG | 糖酵解酶赖氨酸侧链（直接共价） | 模式 III | 无载体；生成 3-磷酸甘油酰赖氨酸 | 胞质 | 抑制糖酵解酶活性，高糖状态下介导糖酵解负反馈 |
| **糖酵解终产物** | 乳酸（Lactate） | **NDRG3–VHL 模块** | 模式 II | 无单一保守口袋；原文未报告 $K_d$ | 胞质（缺氧细胞） | 破坏 NDRG3–VHL 结合、稳定 NDRG3 $\rightarrow$ 激活 c-Raf–ERK1/2 $\rightarrow$ 促血管生成与细胞增殖（HIF 非依赖） |
| **PPP 中间体** | Ru5P（核酮糖-5-磷酸） | **LKB1–AMPK 模块** | 模式 II | 无单一保守口袋；原文未报告 $K_d$ | 胞质 | 拆解 LKB1–AMPK 复合物 $\rightarrow$ 抑制 AMPK $\rightarrow$ 解除抑脂，启动脂质与核苷酸合成 |
| **己糖胺/糖类** | UDP-GlcNAc（葡萄糖指示） | **OGT**（O-GlcNAc 转移酶） | 模式 III | 载体依赖（UDP-GlcNAc） | 胞质 / 细胞核 | 缺氧修饰 G6PD 促 PPP 与肿瘤增殖；低糖使 TET3 低糖基化并增强核定位 |
| **氨基酸** | 亮氨酸（Leucine） | **Sestrin2**（Fig. 2b 标 Sestrin1/2） | 模式 I | 亮氨酸结合口袋；$K_d \approx 20\ \mu\text{M}$ | 胞质 | 解除 Sestrin2 对 GATOR2 的抑制 $\rightarrow$ 激活 mTORC1 $\rightarrow$ 磷酸化 S6K1/4E-BP1 促翻译 |
| **氨基酸** | 精氨酸（Arginine） | **CASTOR1** | 模式 I | ACT 结构域；$K_d = 24.2\text{–}34.8\ \mu\text{M}$ | 胞质 | 解除 CASTOR1 对 GATOR2 的抑制 $\rightarrow$ 激活 mTORC1 |
| **氨基酸** | 精氨酸（Arginine） | **SLC38A9** | 模式 I | 跨膜转运体（高 $K_m$，原文未报告精确值） | 溶酶体膜/腔 | 精氨酸依赖性结合 Ragulator 与 Rag GTPases $\rightarrow$ 激活 mTORC1 |
| **氨基酸/单碳** | SAM（甲硫氨酸指示） | **SAMTOR** | 模式 I | SAM 结合位点；$K_d \approx 7\ \mu\text{M}$ | 胞质 | 破坏 SAMTOR–GATOR1 结合（解除 RagA/B 的 GAP 抑制）$\rightarrow$ 激活 mTORC1 |
| **氨基酸（全谱）** | 20 种蛋白源氨基酸（如 Leu） | **对应 ARS（氨酰-tRNA 合成酶）** | 模式 III | tRNA 载体；修饰赖氨酸 $\varepsilon$-氨基 | 胞质 / 溶酶体表面 | 如 RagA/B 亮氨酰化直接向 mTOR 传递亮氨酸充足信号 |
| **氨基酸（游离）** | Tyr / Glu / Gly | **TTL / TCP & TTLL 家族** | 模式 III | 无载体；C 端肽键或 Glu $\gamma$-羧基 | 细胞骨架微管 | 调控微管酪氨酸化、多聚谷氨酰化/甘氨酰化，耦联营养运输与细胞运动 |
| **TCA 中间体** | 琥珀酸（Succinate） | **GPR91**（GPCR） | 模式 I | 碱性中央空腔（二羧酸）；$\text{EC}_{50} = 25\text{–}56\ \mu\text{M}$ | 质膜（肾近端小管） | 激活肾素-血管紧张素系统，介导升压效应 |
| **TCA 中间体** | $\alpha$-酮戊二酸（$\alpha$-KG） | **GPR99**（GPCR） | 模式 I | 碱性中央空腔（二羧酸）；$\text{EC}_{50} \approx 32\text{–}69\ \mu\text{M}$ | 质膜（肾远端小管） | 介导肾远端小管特异性代谢信号转导 |
| **脂质/甲羟戊酸** | GGPP（香叶基香叶酰焦磷酸） | 异戊二烯化修饰酶（靶向 RHO） | 模式 III | 载体依赖（Prenyl-PP） | 质膜锚定 | 促进 RHO GTPase 膜定位 $\rightarrow$ 激活 YAP/TAZ 促细胞生长 |
| **氧化还原/辅酶** | $\text{NAD}^+$ | **DBC1** / **PARPs** / **SIRTs** | 模式 I & III | DBC1 NHD 结构域；原文未报告精确 $K_d$ | 细胞核 / 线粒体 | 拆解 DBC1–PARP1 恢复 DNA 修复（抗衰老）；ADP-核糖基化；SIRT 去酰化 |
| **氧化还原/表观** | Acetyl-CoA / SAM / GSH / 琥珀酰辅酶 A | 乙酰/甲基转移酶、谷胱甘肽化、SIRT5 | 模式 III | Ac-CoA/SAM 载体或 Cys 直接修饰 | 细胞核 / 线粒体 / 胞质 | 组蛋白乙酰化（促缺氧脂合成）/甲基化（自噬）、S-谷胱甘肽化（氧化应激）、去琥珀酰化（呼吸稳态） |

---

## 5. 未来前沿展望与精准医学转化

在综述的最后部分，Wang & Lei (2018) 凝练出该领域亟待突破的四大战略方向，涵盖基础概念拓展、技术方法学创新与临床靶向治疗：

1. **拓展传感器边界：从蛋白质走向 RNA 与 DNA**：目前所有已鉴定的哺乳动物代谢物传感器均为蛋白质，但细菌中广泛存在的**[[核糖开关|Riboswitch]]**（RNA 功能区）能直接结合核苷酸衍生物、氨基酸、金属离子、嘌呤及 SAM/SAH。作者推测哺乳动物可能在进化中保留了 RNA 传感器，通过配体诱导的构象变化调控 RNA–RNA 或 RNA–蛋白互作。
2. **系统性筛选代谢物传感器与互作组绘制**：面对代谢物极高的化学多样性，互补策略是利用**蛋白质组学技术**（如 Piazza et al., *Cell*, 2018 的可溶性蛋白–代谢物互作图谱；Niphakis et al., *Cell*, 2015 的脂结合蛋白图谱）先大规模捕获候选结合蛋白，再于**代谢物饱和 vs 耗竭**条件下逐一验证其是否真正调控下游靶点活性。
3. **亚细胞区室化解析与单细胞功能代谢组学**：代谢行为高度依赖细胞类型、分化状态及恶性程度，且同一代谢物在不同细胞或不同细胞器中可能调用截然不同的传感器。发展**功能代谢组学（Functional metabolomics）**及**单细胞蛋白质组/代谢组学**，对于描绘跨细胞器代谢信号串扰至关重要。
4. **靶向代谢物感知的临床转化主战场**：
   - **mTORC1（肿瘤精准治疗）**：约 **70%** 的人类癌症存在 mTORC1 信号上调；目前已研发出两代 mTOR 抑制剂，在临床上成功用于治疗**晚期肾细胞癌（RCC）**、**神经内分泌肿瘤（NET）**及 **HER2 阳性乳腺癌**。
   - **AMPK（代谢性疾病）**：是干预**肥胖**、**胰岛素抵抗**及**非酒精性脂肪性肝病（NAFLD）**的核心药物靶点。
   - **$\text{NAD}^+$ / Sirtuins（衰老与退行性疾病）**：恢复胞内 $\text{NAD}^+$ 水平可改善患病动物健康并延长老年小鼠寿命；Sirtuin 激活剂/调控剂在**炎症性疾病**与**神经退行性疾病**中极具治疗潜力。

![wang2018_illust4_conjugation_and_translation](../attachments/Zotero/wangMetaboliteSensingSignaling2018/wang2018_illust4_conjugation_and_translation.webp)

> [!tip] 原理插图导读（自制图 4：共价偶联化学载体与未来转化路线）
> 本图上半部分将模式 III 细分为“高能载体酶促轨（UDP-GlcNAc、Prenyl-PP、Ac-CoA/SAM、Aminoacyl-tRNA）”与“无载体直接修饰轨（1,3-BPG、游离微管氨基酸、GSH/非酶糖化）”；下半部分结构化呈现了原文第 7 页提出的四大未来方向及临床已验证的适应症清单。

---

## 6. 高阶学术自测题（含折叠解析）

### 问题 1：为什么一种能以 $K_d = 50\ \text{nM}$ 紧密结合亮氨酸的蛋白，在胞内亮氨酸浓度为 $10\text{–}100\ \mu\text{M}$ 的哺乳动物细胞中几乎不可能充当生理性亮氨酸传感器？

> [!success]- 参考答案与机制解析
> 根据 Wang & Lei (2018) 提出的传感器三大准则中的**动态可逆性（Dynamicity）**，有效传感器的解离常数 $K_d$ 必须落入目标代谢物的生理浓度波动区间内。
> - 当 $[M] = 10\text{–}100\ \mu\text{M}$ 而 $K_d = 0.05\ \mu\text{M}$ 时，结合分数 $\theta = \frac{[M]}{[M]+K_d}$ 在整个生理波动区间内高达 $99.5\%\text{–}99.95\%$，响应斜率 $\theta(1-\theta) \approx 0$。
> - 这意味着即便细胞遭遇显著亮氨酸饥饿（降至 $10\ \mu\text{M}$），该蛋白仍处于恒定饱和状态，无法将“匮乏”转化为构象切换信号。相比之下，**Sestrin2** 对亮氨酸的实测 $K_d \approx 20\ \mu\text{M}$，恰好位于生理浓度窗口中央，因而能灵敏地实现 mTORC1 的动态开关。

### 问题 2：细胞已经拥有感知 AMP:ATP 比值的经典 AMPK $\gamma$ 亚基，为何还需要演化出 FBP–Aldolase–AMPK 轴与 Ru5P–LKB1–AMPK 模块？三者在生理逻辑上如何协同？

> [!success]- 参考答案与机制解析
> 三条通路在**时间维度**与**代谢分支维度**上形成互补，共同构成多层次的碳流-能荷决策网络：
> 1. **FBP–Aldolase 轴（碳流预警层）**：不依赖 AMP/ATP 变化。当外源葡萄糖刚刚撤除、ATP 尚未显著崩塌时，糖酵解中间体 FBP 率先骤降，空载 Aldolase 立即在溶酶体 V-ATPase–Ragulator 平台上招募 Axin–LKB1–AMPK 激活节能程序，起到“提前预警”作用。
> 2. **AMP:ATP–$\gamma$ 亚基 CBS 结构域（能荷底线层）**：直接监测最终能量货币的透支程度，构成能量危机的硬性底线防线。
> 3. **Ru5P–LKB1–AMPK 模块（合成原料放行层）**：氧化型 PPP 产生核苷酸所需的核糖与生脂所需的 NADPH；中间体 Ru5P 拆解 LKB1–AMPK 复合物抑制 AMPK，相当于向细胞下达“不仅能量够，而且还原力与碳骨架也已备齐，可以放行脂质合成”的反向解除指令。

### 问题 3：比较 mTORC1 感知精氨酸的两种传感器（CASTOR1 vs SLC38A9）以及亮氨酸的两套感知机制（Sestrin2 vs RagA/B 亮氨酰化）在空间定位与作用模式上的差异。

> [!success]- 参考答案与机制解析
> - **精氨酸双传感器对比**：**CASTOR1** 位于**胞质**，通过 ACT 结构域以 $K_d = 24.2\text{–}34.8\ \mu\text{M}$ 直接结合精氨酸，解除对 GATOR2 的抑制（负负得正激活 mTORC1）；**SLC38A9** 则是镶嵌于**溶酶体膜**上的高 $K_m$ 精氨酸转运体，负责感知**溶酶体腔内**精氨酸丰度，并直接结合 Ragulator–Rag GTPases 促进 mTORC1 组装。二者共同校验“胞质外源输入”与“溶酶体自噬降解回收”两套氨基酸池。
> - **亮氨酸双模式对比**：**Sestrin2** 属于**模式 I（非共价单分子传感器）**，以 $K_d \approx 20\ \mu\text{M}$ 可逆结合亮氨酸释放 GATOR2；而 **RagA/B 亮氨酰化**（He et al., 2018）属于**模式 III（共价偶联感知）**，借助亮氨酰-tRNA 合成酶将亮氨酸共价修饰到 RagA/B 的赖氨酸 $\varepsilon$-氨基上，直接向 mTOR 激酶传递亮氨酸充足信号。

### 问题 4：在肿瘤微环境（TME）中，高糖酵解肿瘤细胞与浸润性抗肿瘤 T 细胞如何通过本综述的“模式 II 感知模块”发生截然相反的命运分叉？

> [!success]- 参考答案与机制解析
> 原文 Fig. 3 揭示了 TME 中两条命运相反的**多组分感知模块**：
> - **肿瘤细胞端（缺氧乳酸 $\rightarrow$ NDRG3–VHL 模块）**：缺氧与高糖酵解使肿瘤微环境大量蓄积乳酸，乳酸通过 NDRG3–VHL 模块阻断 NDRG3 降解，激活 **c-Raf–ERK1/2** 信号，以不依赖 HIF 的方式促进肿瘤血管生成与恶性增殖。
> - **浸润 T 细胞端（缺糖 PEP 枯竭 $\rightarrow$ SERCA–ER 模块）**：肿瘤细胞疯狂抢夺葡萄糖导致 T 细胞糖酵解受阻、中间体 **PEP** 水平骤降；T 细胞失去 PEP 对内质网钙泵 **SERCA** 的半胱氨酸氧化抑制，导致胞质 $\text{Ca}^{2+}$ 被过度泵回内质网，无法激活 **NFAT** 抗肿瘤转录程序，从而陷入免疫失能。

### 问题 5：为什么作者强调“代谢物共价偶联（Sensing by conjugating）”不仅限于经典的乙酰化与甲基化，并特别强调载体分子与去修饰酶（如 SIRT）的协同意义？

> [!success]- 参考答案与机制解析
> 1. **代谢物谱系极大拓展**：除乙酰辅酶 A（乙酰化）与 SAM（甲基化）外，糖（UDP-GlcNAc/非酶糖化）、脂（GGPP 异戊二烯化）、全部 20 种蛋白源氨基酸（ARS 介导的赖氨酸氨酰化及微管蛋白无载体修饰）、1,3-BPG、琥珀酰基、谷胱甘肽及 $\text{NAD}^+$ 均能共价修饰蛋白，几乎覆盖中心碳代谢、脂代谢、氨基酸代谢与氧化还原的全部关键节点。
> 2. **动力学耦联与可逆擦除**：高能载体（Ac-CoA、UDP-GlcNAc、Prenyl-PP、Aminoacyl-tRNA）使酶促修饰速率直接反映对应代谢通路的通量；而擦除酶（如消耗 $\text{NAD}^+$ 的 **SIRT** 家族同时具备去乙酰化、去氨酰化、去琥珀酰化能力）则进一步将“碳/氮修饰状态”与“细胞能量/氧化还原状态（$\text{NAD}^+$）”整合，形成可逆的多维代谢信号编码。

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
