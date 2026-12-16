---
title: Acetylation promotes BCAT2 degradation to suppress BCAA catabolism and pancreatic cancer growth
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/支链氨基酸
- 蛋白质修饰/乙酰化与泛素化
- 消化道肿瘤/胰腺癌
- 营养感知/饮食干预
- 文献精读/STTT
authors:
- Ming-Zhu Lei
- Xu-Xu Li
- Ye Zhang
- Jin-Tao Li
- Fan Zhang
- Yi-Ping Wang
- Miao Yin
- Jia Qu
- Qun-Ying Lei
journal: Signal transduction and targeted therapy
year: 2020
doi: 10.1038/s41392-020-0168-0
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: leiAcetylationPromotesBCAT22020
zotero-key: HS9E5DBB
zotero_uri: zotero://select/library/items/HS9E5DBB
published: '2020'
---

# Acetylation promotes BCAT2 degradation to suppress BCAA catabolism and pancreatic cancer growth

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/HS9E5DBB)
> - **PDF 附件**：[Lei et al. - 2020 - Acetylation promotes BCAT2 degradation to suppress BCAA catabolism and pancreatic cancer growth.pdf](zotero://open-pdf/library/items/C83IND74)
> - **Citekey**：`@leiAcetylationPromotesBCAT22020`

---

## 一、文献元数据与核心学术定位

本研究由复旦大学基础医学院、生物医学研究院及复旦大学附属肿瘤医院**雷群英（Qun-Ying Lei）**与**曲佳（Jia Qu）**团队发表于 *Signal Transduction and Targeted Therapy*（2020; 5:70，收稿 2019-10-31，修回 2020-03-03，接收 2020-03-10）。文章聚焦于预后极差、预计至 2030 年将成为第二大癌症致死原因的[[胰腺导管腺癌|Pancreatic Ductal Adenocarcinoma, PDAC]]，围绕[[支链氨基酸|Branched-Chain Amino Acids, BCAAs]]（亮氨酸 Leu、异亮氨酸 Ile、缬氨酸 Val）分解代谢的起始限速酶——线粒体[[支链氨基酸转氨酶2|Branched-Chain Amino Acid Transaminase 2, BCAT2]]，首次系统揭示了**营养剥夺诱导的翻译后乙酰化—泛素化降解开关**。

⭐ **一句话核心结论**：==在 BCAA 营养剥夺条件下，乙酰转移酶 [[CREB结合蛋白|CBP]] 与线粒体去乙酰化酶 [[去乙酰化酶4|SIRT4]] 动态拮抗调控 BCAT2 N 端保守赖氨酸 **K44** 的乙酰化水平；K44 乙酰化不改变 BCAT2 催化比酶活，而是通过[[泛素-蛋白酶体系统|Ubiquitin–Proteasome System, UPS]]加速 BCAT2 蛋白降解，从而抑制 BCAA 分解代谢与 PDAC 肿瘤生长。==

![lei2020_illust1_k44_acetylation_switch](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_illust1_k44_acetylation_switch.webp)

> [!tip] 原理插图导读
> 上图全景展示了本文的“双态分子开关”模型：左侧（状态 A）为 BCAA 充裕时的 SIRT4 去乙酰化稳态，BCAT2 保持高蛋白丰度并持续驱动 BCAA 碳氮分解以支持 PDAC 增殖；右侧（状态 B）为 BCAA 剥夺时的 CBP 乙酰化降解态，K44Ac 升高触发多聚泛素化与 26S 蛋白酶体降解（可被 MG132 阻断），使酶总量骤降并阻滞肿瘤生长。底栏特别标注了 K44 在多物种 N 端的高度保守性及“调丰度而非调酶活”的独特调控逻辑。

在肿瘤代谢领域，既往大量研究集中于胞质同工酶 BCAT1（如野生型 IDH1 胶质瘤、急性髓系白血病 AML 及肝癌），对广泛表达于几乎所有非肝实质器官的线粒体 BCAT2 在 PDAC 中的翻译后调控（PTM）机制知之甚少。此前研究仅知 BCAT2 转录水平受 KLF15 与 SREBP1 调控，而本文补上了**“营养可用性 → 乙酰化修饰 → 蛋白半衰期控制 → 代谢通量重编程”**这一关键翻译后调控拼图。

---

## 二、生化基础：BCAT2 催化化学计量与通路定位

### 2.1 BCAT2 催化的可逆转氨反应化学计量

BCAA（Leu、Ile、Val）是疏水性最强的必需氨基酸，既是蛋白质合成的直接原料，也是肿瘤细胞重要的碳源、氮源与信号分子。BCAA 分解代谢的第一步由 BCAT1（胞质，主要表达于脑组织）或 BCAT2（线粒体，除肝细胞外几乎广泛表达于所有器官）催化，属于依赖辅酶[[磷酸吡哆醛|Pyridoxal 5'-Phosphate, PLP]]的**可逆转氨反应**（Fig. 1a）：

$$
\text{BCAA (Leu / Ile / Val)} + \alpha\text{-KG} \xrightleftharpoons[\text{PLP}]{\text{BCAT1 / BCAT2}} \text{BCKA (KIC / KMV / KIV)} + \text{L-Glutamate (Glu)}
$$

其中三种支链氨基酸对应的支链 $\alpha$-酮酸（[[支链α-酮酸|Branched-Chain α-Keto Acid, BCKA]]）分别为 `[背景补充]`：
- **亮氨酸（Leu）** $\rightleftharpoons$ $\alpha$-酮异己酸（$\alpha$-ketoisocaproate, KIC），后续生成乙酰辅酶 A（Acetyl-CoA）与乙酰乙酸（生酮氨基酸）；
- **异亮氨酸（Ile）** $\rightleftharpoons$ $\alpha$-酮-$\beta$-甲基戊酸（$\alpha$-keto-$\beta$-methylvalerate, KMV），后续生成 Acetyl-CoA 与琥珀酰辅酶 A（Succinyl-CoA，兼生糖生酮）；
- **缬氨酸（Val）** $\rightleftharpoons$ $\alpha$-酮异戊酸（$\alpha$-ketoisovalerate, KIV），后续生成 Succinyl-CoA（生糖氨基酸）。

紧随 BCAT2 之后，BCKA 在线粒体基质中经[[支链α-酮酸脱氢酶复合体|Branched-Chain Keto-Acid Dehydrogenase Complex, BCKDH]]发生**不可逆的氧化脱羧**，生成相应的支链酰基辅酶 A（Branched-chain acyl-CoA），经多步分解最终汇入三羧酸循环（TCA Cycle）产生 ATP 与碳骨架；同时，转氨产物**谷氨酸（Glu）**可进一步转化为谷氨酰胺（Gln）或作为氨基供体参与非必需氨基酸及核苷酸合成。

### 2.2 体外 BCAT2 比酶活测定的偶联化学计量（Methods 精析）

本文在 Fig. 2g 中测定 WT、K44R 与 K44Q 的体外酶活时，采用了经典的 96 孔板连续分光光度法（Cooper et al., 2002），将 BCAT2 催化反应与**亮氨酸脱氢酶（LeuDH）**偶联，在 $37\,^\circ\text{C}$、200 μL 反应体系（100 mM 磷酸钾缓冲液 pH 7.4、5 μM PLP、50 mM $(\text{NH}_4)_2\text{SO}_4$ 即 100 mM $\text{NH}_4^+$、0.05 mM NADH、5 mM DTT、5 mM $\alpha$-KG、10 mM L-亮氨酸、25 μg / 0.95 U LeuDH）中监测 340 nm 处 NADH 吸光度的连续衰减 `[背景补充：偶联反应原理]`：

$$
\text{L-Leu} + \alpha\text{-KG} \xrightarrow{\text{BCAT2 (PLP)}} \text{KIC} + \text{L-Glu}
$$

$$
\text{KIC} + \text{NH}_4^+ + \text{NADH} + \text{H}^+ \xrightarrow{\text{LeuDH}} \text{L-Leu} + \text{NAD}^+ + \text{H}_2\text{O}
$$

该设计的精妙之处在于：每生成 1 分子 KIC 便被过量 LeuDH 等摩尔消耗 1 分子 NADH（同时再生 L-Leu 维持底物饱和），因此 $-\mathrm{d}[\text{NADH}]/\mathrm{d}t$ 线性精确反映免疫纯化 Flag-BCAT2 的真实催化初速度。

> [!info] 通俗类比：把代谢酶想象成工厂的“数控机床”
> 细胞调节一条代谢流水线的产能通常有两种策略：一是给机床换档变速（改变**比酶活**，如变构激活或活性中心修饰），二是直接调整开机运行的**机床台数**（改变**蛋白丰度**）。雷群英团队发现，BCAT2 的 K44 乙酰化并不碰机床的加工转速，而是像贴上一张“报废回收条码”，直接把多余的机床送进 26S 蛋白酶体拆解炉。

---

## 三、逐图深度精读与全量数据解构（Results）

### 3.1 BCAT2 主要在进化保守的 N 端 K44 位点发生乙酰化（Fig. 1）

基于既往质谱乙酰化组学线索（Weinert 2013；Choudhary 2009），作者首先验证了 BCAT2 的赖氨酸乙酰化修饰及其主要修饰位点：

1. **去乙酰化酶抑制剂筛选（Fig. 1b–c）**：在 HEK293T 细胞中过表达 Flag-BCAT2，联合使用 SIRT 家族抑制剂烟酰胺（**NAM, 5 mM, 6 h**）与 HDAC I/II/IV 抑制剂曲古抑菌素 A（**TSA, 10 μM, 16 h**）后，泛乙酰赖氨酸抗体（Pan-Ac）检测显示 BCAT2 乙酰化水平升高 **2.1 倍**（Ratio: 1.0 → 2.1）。进一步单药梯度实验证实，BCAT2 乙酰化主要响应 **NAM** 而非 TSA（Supplementary Fig. S1a–b）：在 6 h 处理下，NAM 浓度为 **0、5、10、20 mM** 时，相对乙酰化水平分别为 **1.0、1.9、3.0、2.7**（呈显著剂量与时间依赖性）。
2. **候选位点筛选与 K44 确立（Fig. 1d–e）**：质谱提示 BCAT2 存在 3 个潜在乙酰化赖氨酸位点：**K44、K321、K374**（Supplementary Fig. S1c）。将三者分别突变为带正电荷的精氨酸（R，传统去乙酰化模拟突变体）后，唯独 **K44R** 使 BCAT2 总体乙酰化水平大幅下降 **60%**（Ratio: 1.0 → 0.4，Fig. 1d），而 K321R 与 K374R 无显著影响（Supplementary Fig. S1d）。序列比对显示，K44 位于 BCAT2 N 端，在灵长类与哺乳动物中高度保守（Fig. 1e）：
   - *Homo sapiens* / *Pan paniscus* / *Microcebus murinus* / *Castor canadensis*：`MTQ`**`K`**`PHKKPG`
   - *Loxodonta africana*：`EMT`**`K`**`EPHKKP`
   - *Marmota marmota marmota*：`QIT`**`K`**`EPRKKP`
3. **K44 位点特异性抗体（K44Ac）制备与内源验证（Fig. 1f–h）**：作者以合成乙酰化多肽 `LEMTQK(Ac)PHKKPGP` 免疫家兔 5 剂制备兔多抗。斑点杂交（Dot blot，500/200/100/50/25/0 ng 多肽，Fig. 1f）证实该抗体高度优先识别 K44Ac 修饰肽而非未修饰肽；竞争性多肽封闭实验（4 °C 孵育 3 h，Fig. 1g）显示仅 K44Ac 多肽可几乎完全消除 Western blot 信号。利用该抗体免疫沉淀内源 BCAT2，证实 NAM 处理使两株人 PDAC 细胞系内源 K44Ac 水平显著上调：**SW1990 为 1.0 → 2.2**，**PANC-1 为 1.0 → 1.9**（Fig. 1h）。

![lei2020_fig1](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig1.webp)

### 3.2 乙酰化经泛素-蛋白酶体途径促 BCAT2 降解，但不影响比酶活（Fig. 2）

确立 K44 为主乙酰化位点后，作者系统评估了乙酰化对 BCAT2 蛋白丰度、降解路径及催化活性的影响：

1. **转录后蛋白水平下调（Fig. 2a–c）**：在 HEK293T 细胞中，单独 NAM（6 h）使内源 BCAT2 蛋白降至 **0.4**，单独 TSA（Fig. 2a 图注标为 18 h，与 Fig. 1b 的 16 h 略有时间差异）降至 **0.7**，NAM+TSA 联用降至 **0.3**（Fig. 2a）。在多种细胞系中，NAM 处理均稳定下调内源 BCAT2 蛋白：**HEK293T（1.0 → 0.6）、BxPC-3（1.0 → 0.7）、PANC-1（1.0 → 0.5）、SW1990（1.0 → 0.7）**（Fig. 2b）。关键对照 qRT-PCR（以 *ACTB* 为内参）显示，上述 4 株细胞经 NAM 处理后 *BCAT2* mRNA 均无统计学差异（n.s.，Fig. 2c），直接排除了转录抑制机制。
2. **泛素-蛋白酶体途径（UPS）降解证实（Fig. 2d–f）**：在 HEK293T 细胞中，蛋白酶体抑制剂 **MG132（10 μM, 6 h）**显著逆转了 NAM/TSA 诱导的 BCAT2 蛋白骤降（Ratio: 对照 1.0 → NAM/TSA 0.1 → 单加 MG132 1.3 → NAM/TSA+MG132 **0.8**，Fig. 2d）。进一步利用 1% SDS 煮沸变性裂解的泛素梯实验（Ubiquitin ladder assay，排除非共价结合蛋白干扰）发现：共表达 HA-UB 时，**K44R 突变体多聚泛素化水平远低于 WT**（Fig. 2e）；且 NAM 处理强烈增强 Flag-WT 的多聚泛素化（72–180 kDa 弥散条带），而对 Flag-K44R 几乎无效（Fig. 2f）。
3. **乙酰化不影响催化活性（Fig. 2g）**：利用前述 LeuDH 偶联法测定免疫纯化的 Flag-BCAT2 WT、K44R 与 K44Q 酶活（4 次独立重复），三者间均无显著差异（n.s.，WT ≈ 1.00、K44R ≈ 1.17、K44Q ≈ 1.04）。作者在 Discussion 中给出结构解释：K44 位于 N 端区域，空间上远离 BCAT2 的催化活性中心。

![lei2020_fig2](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig2.webp)

### 3.3 BCAA 营养剥夺作为上游生理信号驱动 K44 乙酰化与降解（Fig. 3）

为了探索 BCAT2 K44 乙酰化的生理代谢诱因，作者在培养基中分别剥夺 BCAA 或谷氨酰胺（Gln）进行 24 h 营养应激实验：

1. **营养剥夺触发蛋白酶体降解（Fig. 3a–b）**：在 SW1990 细胞中，24 h BCAA 剥夺使内源 BCAT2 降至 **0.3**，Gln 剥夺降至 **0.4**（Fig. 3a，PANC-1 亦见类似趋势，Supplementary Fig. S3）。加入 **MG132（10 μM, 6 h）**后，BCAA 剥夺所致的 BCAT2 下降（1.0 → 0.5）被完全阻断并维持于 **1.2**（Fig. 3b）。
2. **BCAA 剥夺特异性升高 K44Ac 与泛素化（Fig. 3c–e）**：在 MG132（6 h）保护下，24 h BCAA 剥夺使内源 K44Ac 在 SW1990 中升高至 **1.8×**，在 PANC-1 中升高至 **1.5×**（Fig. 3c）。在 HEK293T 中，BCAA 剥夺使 Flag-WT 的 K44Ac 升至 **2.3×**，但 Flag-K44R 保持在低位（0.7 → 0.6，Fig. 3d；注：Fig. 3d 图注文字误写为 "treated with NAM"，但图像泳道明确标注为 `BCAA + / -`）。相应地，BCAA 剥夺强烈促进 WT 而非 K44R 的多聚泛素化（Fig. 3e）。
3. **CHX 半衰期追踪（Fig. 3f）**：经 24 h 无 BCAA 预处理后，使用放线菌酮（**CHX, 10 μg/mL**）阻断新蛋白合成并追踪 0、2、4、6、8 h。在 **SW1990** 细胞中，WT 蛋白半衰期（$t_{1/2}$）迅速缩短至 **~3.8–4 h**，而 K44R 在 8 h 仍维持在 ~1.0（2 h、6 h、8 h 均 `**P < 0.01`，4 h `*P < 0.05`）；在 **PANC-1** 细胞中，WT $t_{1/2}$ 约为 **7–8 h**，而 K44R 在 8 h 仍保持在 ~0.88（8 h `*P < 0.05`）。这从动力学上确凿证明了 ==K44 是 BCAA 剥夺触发 BCAT2 快速降解的必需位点==。

![lei2020_fig3](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig3.webp)

### 3.4 修饰酶鉴定：CBP 写入乙酰化、SIRT4 擦除乙酰化（Fig. 4 & Fig. 5）

```mermaid
flowchart LR
    A["营养信号: BCAA 剥夺 (体外无BCAA / 体内1/5 BCAA)"] --> B["CBP 乙酰转移酶 (Writer)"]
    B -->|"催化 K44 乙酰化 (Pan-Ac 2.6x)"| C["BCAT2-K44Ac (高乙酰化态)"]
    D["SIRT4 去乙酰化酶 (Eraser, H161 活性位点)"] -->|"擦除 K44Ac (降至 0.5x)"| E["BCAT2-K44 (稳态蛋白)"]
    C -->|"招募未知 E3 连接酶 (原文未报告)"| F["Poly-Ub 多聚泛素化"]
    F -->|"26S 蛋白酶体 (MG132 10 uM 阻断)"| G["BCAT2 降解 (蛋白降至 0.2-0.5x)"]
    E -->|"催化 BCAA + a-KG <-> BCKA + Glu"| H["供给碳氮代谢 -> PDAC 增殖"]
    G -->|"BCAA 分解通量受抑"| I["抑制 PDAC 肿瘤生长"]
```

#### （1）乙酰转移酶筛选与验证：CBP（Fig. 4）
作者在 HEK293T 中分别共转染 4 种经典乙酰转移酶（Flag-p300、Flag-CBP、Flag-PCAF/KAT2B、Myc-GCN5/KAT2A）：
- **乙酰化催化特异性（Fig. 4a）**：仅 **CBP** 过表达将 Flag-BCAT2 乙酰化推升至 **2.6×**（p300 为 1.3×、PCAF 为 1.2×、GCN5 为 1.1×）。
- **内源蛋白降解效应（Fig. 4b）**：相应地，仅 CBP 过表达使内源 BCAT2 蛋白骤降至 **0.2×**（GCN5 1.0×、p300 0.9×、PCAF 0.7×）。
- **基因敲低反向验证（Fig. 4c）**：使用 si*CBP* 敲低内源 CBP 后，SW1990 与 PANC-1 中内源 BCAT2 K44Ac 分别降至 **0.3×** 与 **0.4×**，同时 Input 中内源 BCAT2 蛋白水平明显回升。
- **泛素化与直接互作（Fig. 4d–e）**：过表达 CBP 显著增加 BCAT2 多聚泛素化（Fig. 4d）；原核 BL21 诱导纯化（0.1 mM IPTG, 16 °C, 12 h）的 His-BCAT2 经 Ni-NTA 磁珠可体外 Pull-down 内源 CBP（~300 kDa，Fig. 4e；注：Fig. 4e 图注写孵育 SW1990 裂解液，Methods 中写 HEK293T 裂解液）。

![lei2020_fig4](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig4.webp)

#### （2）去乙酰化酶筛选与验证：SIRT4（Fig. 5）
鉴于 NAM（而非 TSA）强效诱导 BCAT2 乙酰化，作者逐一过表达 HA-SIRT1 至 HA-SIRT7 进行系统筛选：
- **结合与稳蛋白筛选（Fig. 5a & Supplementary Fig. S4）**：虽然线粒体 SIRT3 与 SIRT4 均能结合 BCAT2，但唯有 **SIRT4** 显著提升内源 BCAT2 蛋白水平至 **2.0×**（SIRT1 1.2×、SIRT2 1.1×、SIRT3 1.0×、SIRT5 1.5×、SIRT6 1.5×、SIRT7 1.4×）。
- **催化活性依赖性（Fig. 5b）**：过表达 **SIRT4 WT** 使 K44Ac 降至 **0.5×**，而催化失活突变体 **SIRT4 H161Y** 几乎丧失作用（0.8×），证明去乙酰化依赖于 SIRT4 的酶活。
- **遗传敲除模型验证（Fig. 5c, e）**：在 *Sirt4* 基因敲除小鼠胚胎成纤维细胞（*Sirt4*⁻/⁻ MEFs）中，内源 Bcat2 蛋白降至野生型（*Sirt4*⁺/⁺）的 **0.3×**（Fig. 5c）。CHX（10 μg/mL）追踪显示，*Sirt4*⁻/⁻ MEFs 中 Bcat2 半衰期骤降至 **~4 h**，而野生型在 8 h 仍维持在 ~0.77（2 h `*P < 0.05`，4 h 与 8 h `**P < 0.01`，Fig. 5e；注：Fig. 5e 图注存在一处笔误写成 `**P < 0.05`，实应为 `0.01`）。
- **泛素化与直接互作（Fig. 5d, f）**：SIRT4 过表达显著降低 BCAT2 多聚泛素化（Fig. 5d），His-BCAT2 Pull-down 证实二者直接结合（SIRT4 ~34 kDa，Fig. 5f）。

![lei2020_fig5](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig5.webp)

![lei2020_illust2_cbp_sirt4_ups_axis](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_illust2_cbp_sirt4_ups_axis.webp)

> [!tip] 原理插图导读
> 上图将 Fig. 2、4、5 及 Fig. 6b 的核心机制高度浓缩为三栏：① 左栏量化展示了 HAT 与 SIRT 筛选中 CBP（2.6×）与 SIRT4（2.0×）的压倒性特异性；② 中栏按实验逻辑串联了 UPS 降解四步证据链，并显式标出“E3 泛素连接酶原文未报告”的机制黑箱；③ 右栏聚焦本文最易被忽略的审稿级细节——**K44R 与 K44Q 突变体悖论**。

### 3.5 深度解析：K44R 与 K44Q 突变体“同向促增殖”的生化悖论

在经典的赖氨酸乙酰化研究中，通常用精氨酸（**K→R**，保持正电荷、不可乙酰化）模拟去乙酰化态，用谷氨酰胺（**K→Q**，电中性、酰胺侧链）模拟乙酰化态。若按教科书预期，既然 K44 乙酰化促进 BCAT2 降解，那么 K44Q 应当表现得比 WT 更不稳定、更能抑制细胞增殖。

然而，仔细研读原文 **Fig. 6a–b** 与正文第 5 页会发现一个极具价值的反常现象：
- 原文明确指出：*"Stable SW1990 cells expressing either the K44R or K44Q mutant proliferated significantly faster than did the cells expressing WT under BCAA-deprived conditions (Fig. 6b)."* 且在段末总结为 *"K44 mutants stabilize BCAT2"*。
- 在 Fig. 6b 的 8 天细胞计数曲线中，**KR（K44R）与 KQ（K44Q）两条曲线几乎完全重合**（第 8 天均达 ~37×10⁴，显著高于 WT 的 ~27×10⁴）。

⭐ **机制拆解**：为何 K44Q 未模拟乙酰化促降解，反而与 K44R 一样稳定了 BCAT2？存在两种高度合理的分子解释：
1. **乙酰化降解子（Acetyl-degron）的立体识别严苛性**：若下游未知 E3 连接酶（或其适配亚基）通过类似溴结构域（Bromodomain）的疏水口袋特异性识别 $\varepsilon$-N-乙酰赖氨酸的完整碳链长度与乙酰羰基氢键网络，谷氨酰胺（Q）侧链比乙酰赖氨酸短了两个亚甲基（$-\text{CH}_2-$），无法被该 E3 识别，因而反而**阻断了乙酰化依赖的泛素化降解**。
2. **修饰位点直接阻断假说**：尽管 K44 乙酰化触发了多聚泛素化，但原文未通过质谱鉴定泛素化发生的确切赖氨酸位点。若 K44 附近结构域的构象变化或赖氨酸侧链本身参与降解信号传递，将 K44 替换为任何非赖氨酸残基（无论 R 还是 Q）都会使该降解开关失灵。

这也解释了为何作者在后续的克隆形成（Fig. 6c）、BCAA 摄取（Fig. 6d）与裸鼠成瘤实验（Fig. 6e–f）中仅聚焦于对比 WT 与 K44R，而未进一步展示 K44Q 的体内稳定性与泛素化数据。

---

### 3.6 K44 去乙酰化稳态在体外与 1/5 BCAA 饮食裸鼠模型中驱动 PDAC 生长（Fig. 6）

为验证 BCAT2 K44 乙酰化在胰腺癌中的功能必要性，作者在 SW1990 细胞中采用 **3'-UTR 靶向 shRNA（`pMKO-shBCAT2`，嘌呤霉素筛选 2 周）**敲低内源 BCAT2，同时经逆转录病毒（`pQCXIH`，潮霉素筛选 ≥2 周）回补 shRNA 抗性的 Flag-BCAT2 WT、K44R 或 K44Q（Fig. 6a）：

1. **体外增殖与克隆形成（Fig. 6b–c）**：
   - 细胞计数（12 孔板，8×10³ 细胞/孔，每 48 h 计数至第 8 天，无 BCAA 培养基）：敲低内源 BCAT2（PQ-sh，~12×10⁴）显著抑制生长；回补 WT 恢复至 ~27×10⁴，而回补 K44R 或 K44Q 进一步跃升至 **~37×10⁴**（`*P < 0.05`，单因素方差分析 one-way ANOVA）。但在正常培养基中，WT 与突变体增殖无显著差异（data not shown）。
   - 克隆形成（6 孔板，Fig. 6c）：正常培养基下 WT（~1.10）与 K44R（~1.22）无差异（n.s.）；在 BCAA 剥夺条件下，WT 克隆数骤降至 ~0.38，而 **K44R 维持在 ~0.73（约为 WT 的 1.9 倍，`**P < 0.01`）**。
2. **BCAA 消耗与代谢通量评估（Fig. 6d & Supplementary Fig. S5a）**：
   - 使用 Sigma-Aldrich MAK003 试剂盒（450 nm 吸光度）检测培养基中 BCAA 消耗量（先经正常或无 BCAA 预处理 24 h，再培养 24 h）。正常预处理组 WT（~1.00）与 K44R（~1.01）无差异；而无 BCAA 预处理组中，**K44R 细胞的 BCAA 相对消耗量显著高于 WT（~0.71 vs. ~0.60，`**P < 0.01`）**，且 WT 细胞内 BCAA 水平显著下降而 K44R 维持稳定（Supplementary Fig. S5a）。
   - ⚠️ **方法学标注**：==本文未开展 $^{13}\text{C}$ 或 $^{15}\text{N}$ 稳定同位素示踪实验（原文未报告）==，BCAA 分解通量的增强主要通过细胞外消耗与胞内稳态浓度间接推断。
3. **体内裸鼠移植瘤与 1/5 BCAA 饮食干预（Fig. 6e–f）**：
   - 动物模型：6 周龄雄性 BALB/c 裸鼠（上海斯莱克 SIPPR-BK），皮下接种 **1×10⁷** 稳转 SW1990 细胞（50% PBS + 50% Corning Matrigel），随机给予**正常 BCAA 饮食**或 **1/5 BCAA 限制饮食**，8 周后取材（每组 **n = 6**）。
   - 核心表型：在 **1/5 BCAA 饮食**下，K44R 组肿瘤重量（**~20 mg vs. ~4 mg，约 5 倍，`**P < 0.01`**）和肿瘤体积（**~22 mm³ vs. ~4 mm³，约 5.5 倍，`**P < 0.01`**）均显著大于 WT 组（Fig. 6e）；在正常饮食下差异幅度缩小但仍具统计学显著性（Supplementary Fig. S5b）。同时，与正常饮食相比，1/5 BCAA 饮食整体显著缩小了移植瘤体积，但也导致裸鼠体重下降。
   - 病理增殖指标（Fig. 6f）：FFPE 切片免疫组化 Ki67 染色（1:200 稀释，3 个视野计数，标尺 50 μm）显示，K44R 移植瘤 Ki67 阳性细胞率显著高于 WT（**~86% vs. ~56%，`*P < 0.05`**）。

![lei2020_fig6](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_fig6.webp)

![lei2020_illust3_bcaa_flux_pdac_validation](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_illust3_bcaa_flux_pdac_validation.webp)

> [!tip] 原理插图导读
> 上图上半区完整描绘了 BCAA 经线粒体 BCAT2 转氨与 BCKDH 脱羧流向 TCA 循环及 Glu/Gln 氮源库的化学计量网络（并标出胞内 Leu 激活 mTORC1 的信号分支）；下半区以精准定量柱状图对照呈现了 SW1990 体外（克隆形成与 MAK003 BCAA 消耗）及 BALB/c 裸鼠 1/5 BCAA 饮食体内（瘤重、瘤体、Ki67 阳性率）的关键实证数据。

---

## 四、关键实验参数与分子调控全景汇总表

### 表 1：全文核心实验体系、试剂浓度与统计学参数清单（零幻觉核验）

| 实验模块 | 模型 / 细胞系 / 队列 | 关键处理浓度与时间 / 建模参数 | 关键结果与统计学方法 |
| :--- | :--- | :--- | :--- |
| **乙酰化诱导与抑制剂筛选** | HEK293T, SW1990, PANC-1, BxPC-3 | NAM：5/10/20 mM（6 h）；TSA：10 μM（16 h / Fig. 2a 18 h）；裂解液含 30 μM TSA + 15 mM NAM | Pan-Ac ↑ 2.1–3.0×；内源 K44Ac ↑ 1.9–2.2×；蛋白 ↓ 30–70%，mRNA n.s.（*t* test） |
| **K44Ac 特异性抗体** | 家兔多抗（免疫 5 剂） | 抗原肽：`LEMTQK(Ac)PHKKPGP`；Dot blot 0–500 ng；封闭 4 °C 3 h | 特异性识别 K44Ac，未修饰肽无交叉反应 |
| **UPS 降解与半衰期** | HEK293T, SW1990, PANC-1, *Sirt4*⁺/⁺ & *Sirt4*⁻/⁻ MEFs | MG132：10 μM（6 h）；CHX：10 μg/mL（0/2/4/6/8 h）；Ub ladder 用 1% SDS 煮沸 10 min | MG132 完全挽救降解；SW1990 WT $t_{1/2} \approx 4\text{ h}$ vs K44R $> 8\text{ h}$；*Sirt4* KO $t_{1/2} \approx 4\text{ h}$（*t* test） |
| **E3 泛素连接酶 / 泛素链** | — | **原文未报告** | **原文未鉴定具体 E3 连接酶及 K48/K63 泛素链类型** |
| **His Pull-down 互作** | BL21 *E. coli* (`pGEX-His-BCAT2`) | IPTG 0.1 mM，16 °C 诱导 12 h；Ni-NTA 磁珠 4 °C 过夜孵育细胞裂解液 | 证实 BCAT2 与 CBP（~300 kDa）及 SIRT4（~34 kDa）直接结合 |
| **体外比酶活测定** | HEK293T 免疫纯化 Flag-BCAT2 (WT/K44R/K44Q) | 5 μM PLP, 50 mM $(\text{NH}_4)_2\text{SO}_4$, 0.05 mM NADH, 5 mM α-KG, 10 mM L-Leu, 0.95 U LeuDH, 37 °C, 340 nm | WT、K44R、K44Q 比酶活无显著差异（n=4，n.s.，*t* test） |
| **BCAA 代谢与示踪** | SW1990 稳转回补池（`pMKO-shBCAT2` + `pQCXIH`） | BCAA 检测试剂盒 MAK003（450 nm）；**同位素示踪：原文未报告** | 无 BCAA 预处理后 K44R BCAA 消耗高于 WT（~0.71 vs ~0.60，`**P<0.01`） |
| **体内皮下移植瘤** | 雄性 BALB/c 裸鼠（6 周龄，n=6/组） | 皮下接种 1×10⁷ SW1990 细胞（50% Matrigel）；正常饮食 vs **1/5 BCAA 饮食**；8 周取材 | 1/5 BCAA 饮食下 K44R 瘤重 ~20 vs ~4 mg，瘤体 ~22 vs ~4 mm³（`**P<0.01`），Ki67 ~86% vs ~56%（`*P<0.05`） |
| **临床样本队列** | TCGA PDAC 队列（**具体例数 n 原文未报告**） | 转录组 mRNA 相关性分析（Supplementary Fig. S6a–b）；**无独立临床蛋白 IHC/WB 队列** | *BCAT2* 与 *CBP* 弱负相关，与 *SIRT4* 弱正相关（mRNA 层面弱相关） |

### 表 2：基因扰动与点突变对 BCAT2 修饰、稳定性及表型的定量影响矩阵

| 扰动条件 | K44Ac / Pan-Ac 变化 | 多聚泛素化（Poly-Ub） | BCAT2 蛋白水平 / 半衰期 | 催化比酶活 | 生物学表型（BCAA 剥夺下） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NAM 处理（5–20 mM）** | ↑ 1.9–3.0× | 显著增强（WT） | ↓ 至 0.4–0.7×（mRNA n.s.） | 未测 | 模拟去乙酰化受阻，加速降解 |
| **BCAA 剥夺（24 h）** | ↑ 1.5–2.3× | 显著增强（WT） | ↓ 至 0.3–0.5×（WT $t_{1/2}\approx 4\text{ h}$） | 未测 | 抑制 WT 增殖与克隆形成 |
| **CBP 过表达 / si*CBP*** | ↑ 2.6× / ↓ 至 0.3–0.4× | ↑（过表达） | ↓ 至 0.2× / 显著回升 | 未测 | 负向调控 BCAT2 蛋白稳态 |
| **SIRT4 WT / H161Y** | ↓ 至 0.5× / 0.8×（无效） | ↓（WT 过表达） | ↑ 至 2.0×（WT） | 未测 | 依赖酶活稳定 BCAT2 |
| ***Sirt4*⁻/⁻ MEF** | 未直接定量 | 推测升高 | ↓ 至 0.3×（$t_{1/2}\approx 4\text{ h}$） | 未测 | 内源 Bcat2 快速失稳 |
| **BCAT2 K44R** | ↓ 至 0.4×（抗 NAM/剥夺） | 显著降低 | 高度稳定（$t_{1/2} > 8\text{ h}$） | n.s. (~1.17) | 克隆 ↑、BCAA 消耗 ↑、裸鼠成瘤 ↑↑ |
| **BCAT2 K44Q** | 无法被 K44Ac 修饰 | 原文未报告 | 稳态（原文称稳定） | n.s. (~1.04) | 体外增殖显著快于 WT（与 K44R 重合） |

---

## 五、临床相关性、跨癌种异质性与批判性评述（Discussion 升华）

### 5.1 组织起源与驱动突变如何决定 BCAA 代谢命运（PDAC vs. HCC）

本文 Discussion 中极具洞察力的一点，是将 PDAC 与[[肝细胞癌|Hepatocellular Carcinoma, HCC]]（Ericksen et al., *Cell Metab.* 2019）中的 BCAA 代谢进行了横向对照：

- **PDAC（约 90% 携带 *KRAS* 驱动突变）**：肿瘤细胞通过保留/上调 BCAT2，积极分解 BCAA 获取 TCA 碳源与 Glu/Gln 氮源；当微环境或膳食中 BCAA 匮乏时，细胞启动 CBP–K44Ac–UPS 负反馈降解 BCAT2，从而下调分解通量并抑制肿瘤增殖。
- **HCC（*KRAS* 突变率极低，且正常肝细胞本底不表达 BCAT2）**：肝癌发生发展过程中 BCAA 分解通路**发生系统性丧失**，导致胞内 BCAA 蓄积，蓄积的 BCAA（尤其是 Leu）作为信号分子持续激活[[雷帕霉素靶蛋白复合体1|mTORC1]]通路以驱动肝癌进展。

这一对比深刻印证了肿瘤代谢的核心法则：**相同的代谢物在不同组织起源与癌基因背景下，既可充当“燃料底物（Fuel）”，也可充当“信号开关（Signal）”**（Mayers et al., *Science* 2016）。

```mermaid
flowchart TD
    Root["循环与微环境 BCAA 水平升高"] --> Branch1["PDAC (约 90% KRAS 突变)"]
    Root --> Branch2["HCC (KRAS 突变率极低, 肝细胞本底无 BCAT2)"]
    Branch1 --> P1["保留线粒体 BCAT2 活性 -> 旺盛分解 BCAA"]
    P1 --> P2["提供 TCA 碳骨架与 Glu/Gln 氮源 -> 促 PDAC 生长"]
    P2 --> P3["1/5 BCAA 低脂/低BCAA 饮食 -> 诱导 K44Ac 降解 BCAT2 -> 抑瘤"]
    Branch2 --> H1["BCAA 分解通路丧失 -> 胞内 BCAA 显著蓄积"]
    H1 --> H2["Leu 作为信号分子持续激活 mTORC1 -> 促 HCC 进展"]
```

![lei2020_illust4_cancer_context_limitations](../attachments/Zotero/leiAcetylationPromotesBCAT22020/lei2020_illust4_cancer_context_limitations.webp)

> [!tip] 原理插图导读
> 上图左半部对比了 PDAC 与 HCC 在驱动突变、BCAA 分解状态、促癌机制及膳食干预上的根本分歧，并提炼出“精准饮食限制”与“SIRT4 抑制剂 / BCAT2 PROTAC”两条转化路径；右半部汇总了 TCGA mRNA 弱相关性现状与本研究必须正视的四大方法学局限。

### 5.2 审稿级批判性评估：四大核心局限与后续突破方向

尽管本研究逻辑清晰、实验扎实，但站在顶级期刊审稿人视角，仍有 4 处值得高度关注的机制空白与转化瓶颈：

1. **机制“黑箱”与亚细胞区室悖论**：
   - 本文未鉴定出负责识别 K44Ac 并催化 BCAT2 多聚泛素化的 **E3 泛素连接酶**（原文未报告），也未测定泛素链连接类型（K48 vs. K63）。
   - **空间定位矛盾**：BCAT2 与 SIRT4 均定位于**线粒体基质**，而 **CBP** 传统上主要定位于细胞核与胞质，26S 蛋白酶体亦位于胞质/核内。CBP 是在 BCAT2 经线粒体前体肽（MTS）转运入线粒体**之前**于胞质中将其乙酰化并拦截降解，还是存在线粒体定位的 CBP 亚群以及线粒体相关降解（MAD）逆向转运机制？原文未进行线粒体/胞质亚组分分离（Subcellular fractionation）或免疫荧光共定位追踪。
2. **营养感知的“上游传感器”缺失**：
   - BCAA 剥夺究竟是通过**增强 CBP 与 BCAT2 结合 / 激活 CBP 酶活**，还是通过**削弱 SIRT4 与 BCAT2 结合 / 降低线粒体 $\text{NAD}^+$ 水平抑制 SIRT4** 来升高 K44Ac？文中缺乏无 BCAA 条件下 CBP–BCAT2 与 SIRT4–BCAT2 互作强度的动态 Co-IP 验证。
3. **代谢通量与临床蛋白队列证据单薄**：
   - 缺乏 $[\text{U-}^{13}\text{C}_6]$-Leu 或 $[^{15}\text{N}]$-Leu 稳定同位素示踪实验，难以确证 K44R 稳定 BCAT2 后增加的 BCAA 摄取究竟有多少比例进入了 TCA 循环、谷氨酸/谷氨酰胺池或蛋白质合成。
   - 临床证据仅停留在 TCGA 转录组 mRNA 弱相关性（Supplementary Fig. S6，且未给出例数 n 与相关系数 $r$/$P$ 值于正文中），缺乏独立 PDAC 患者手术队列（癌 vs. 癌旁）的 **BCAT2-K44Ac、总 BCAT2、CBP、SIRT4** 蛋白免疫组化联合评分及总生存期（OS）分析。
4. **动物模型与营养不良混杂因素**：
   - 仅在免疫缺陷 BALB/c 裸鼠皮下移植瘤中验证，缺乏模拟 PDAC 致密促纤维增生间质（Desmoplasia）与免疫抑制微环境的原位模型或 *Kras*<sup>LSL-G12D/+</sup>; *Trp53*<sup>LSL-R172H/+</sup>; *Pdx1-Cre*（KPC）基因工程小鼠模型。
   - 作者坦承 1/5 BCAA 饮食导致裸鼠体重下降——在临床 PDAC 患者本就高发**恶病质（Cachexia）**的背景下，长期严格限制必需氨基酸摄入存在明显安全性风险，因此==开发选择性 SIRT4 小分子抑制剂或靶向 BCAT2 的 PROTAC 降解剂，比单纯膳食剥夺更具临床转化前景==。

> [!info] 学术视野延伸：与后续代谢研究的衔接
> 值得留意的是，就在本文发表同年（2020 年），雷群英团队及同行围绕 PDAC 早期 BCAT2 调控还探讨了 KRAS 信号对 BCAT2 稳定性的调控网络；若将本文的 **CBP/SIRT4–K44Ac 降解轴** 置于整个 PDAC 演进时间轴中（PanIN 早期 vs. 进展期营养匮乏肿瘤核心），便能构建出“营养微环境动态塑形 BCAT2 蛋白库”的完整理论框架。

---

## 六、高阶科研自测题（Self-Assessment）

### 问题 1：机制辨析与实验设计
在本研究中，作者发现 NAM 显著降低 PDAC 细胞内源 BCAT2 蛋白水平，但 *BCAT2* mRNA 无明显变化，且 MG132 可挽救该下降。若要进一步确认 BCAT2 是通过经典的 **K48 连接多聚泛素链** 经 26S 蛋白酶体降解（而非溶酶体/自噬途径），你会补充哪两项最关键的对照实验？

> [!success]- 参考答案与解析
> 1. **降解通路排他性对照**：在 NAM 处理或 BCAA 剥夺条件下，平行设置自噬/溶酶体抑制剂（如氯喹 **CQ** 或巴弗洛霉素 **BafA1**）与蛋白酶体抑制剂 **MG132**，验证仅 MG132（而非 CQ/BafA1）可挽救 BCAT2 蛋白下降。
> 2. **泛素链连接类型鉴定**：在 HEK293T 中将 Flag-BCAT2 分别与 HA-Ub-WT、仅保留 K48 的 **HA-Ub-K48O**（或 K48 突变的 **HA-Ub-K48R**）以及 **HA-Ub-K63O/K63R** 共转染，行变性裂解（1% SDS 煮沸）Ubiquitin ladder 实验；若 NAM/BCAA 剥夺仅促进 K48O（而非 K48R）介导的多聚泛素化，即可确证为 K48 连接的蛋白酶体降解信号。

### 问题 2：突变体悖论的深度思考
原文 Fig. 6b 显示，在 BCAA 剥夺条件下，不仅去乙酰化模拟突变体 **K44R**，连传统上被视为乙酰化模拟突变体的 **K44Q** 也显著促进了 SW1990 细胞增殖（曲线几乎与 K44R 重合）。请从蛋白质结构识别与翻译后修饰竞争两个角度分析可能原因，并指出验证该假说的直接实验。

> [!success]- 参考答案与解析
> - **可能原因**：
>   1. **乙酰化降解子（Acetyl-degron）识别严苛性**：下游未知 E3 连接酶对 $\varepsilon$-N-乙酰赖氨酸的立体构象与侧链长度要求严格，谷氨酰胺（Q）侧链较短且缺乏乙酰基疏水甲基，无法被 E3 有效识别，因而未能触发泛素化降解，反而因阻止了内源 K44 发生真性乙酰化而稳定了蛋白。
>   2. **K44 位点修饰阻断/泛素化竞争**：突变 K44 为 R 或 Q 均去除了赖氨酸 $\varepsilon$-氨基，可能直接破坏了该位点或其邻近区域的泛素化修饰或降解信号传递。
> - **直接验证实验**：在无 BCAA 条件下对 **Flag-BCAT2 WT、K44R、K44Q** 平行开展 **CHX 半衰期追踪**与 **Ubiquitin ladder 泛素化检测**；若 K44Q 的半衰期与 K44R 一样显著长于 WT 且泛素化水平显著低于 WT，即可直接证实 K44Q 在细胞内表现为“抗降解的功能缺失型突变”而非真性乙酰化模拟物。

### 问题 3：亚细胞区室化矛盾解析
BCAT2 与 SIRT4 均定位于线粒体基质，而 CBP 经典定位于细胞核与胞质，26S 蛋白酶体亦位于胞质。请提出一个可检验的生物学模型来解释“CBP 如何乙酰化 BCAT2 并将其送往蛋白酶体降解”，并设计验证方案。

> [!success]- 参考答案与解析
> - **核心假说模型**：存在两条非互斥途径：
>   1. **线粒体导入前拦截模型（Pre-import cytosolic acetylation）**：核基因编码的 BCAT2 前体蛋白在胞质核糖体合成后、经 TOM/TIM 复合体导入线粒体前，在 BCAA 剥夺应激下于胞质被 CBP 乙酰化于 K44，随后直接被胞质 E3 连接酶泛素化并由 26S 蛋白酶体降解。
>   2. **线粒体相关降解逆转运模型（MAD, Mitochondria-Associated Degradation）**：部分 CBP 或乙酰化信号作用于线粒体基质内成熟的 BCAT2，促使其经 p97/VCP 复合物抽提至线粒体外膜并交由胞质蛋白酶体降解。
> - **验证方案**：进行胞质（Cytosol）与线粒体（Mitochondria）亚组分分离，检测 BCAA 剥夺 + MG132 处理后 K44Ac-BCAT2（带或不带 N 端 MTS 前导肽的分子量差异）以及 CBP 的亚细胞分布；同时检测 p97/VCP 抑制剂（如 CB-5083）能否阻断 BCAA 剥夺诱导的成熟态 BCAT2 降解。

### 问题 4：同位素示踪实验设计
原文仅使用 MAK003 试剂盒检测了培养基 BCAA 消耗，未进行同位素示踪。若你要精确证明 K44R 稳态 BCAT2 确实提高了 PDAC 细胞中 BCAA 的**碳源入 TCA 通量**与**氮源转氨通量**，请设计一套完整的稳定同位素示踪方案（注明标记物、关键下游质量同位素体及预期变化）。

> [!success]- 参考答案与解析
> - **碳通量示踪**：在低 BCAA 条件下培养 SW1990（WT vs. K44R），换用含 **$[\text{U-}^{13}\text{C}_6]$-L-亮氨酸**（或 $[\text{U-}^{13}\text{C}_5]$-L-缬氨酸）的培养基，LC-MS/MS 检测：
>   - 亮氨酸分解生成 $[\text{M+2}]$-Acetyl-CoA，进入 TCA 循环产生 **Citrate $m+2$、$\alpha$-KG $m+2$、Malate $m+2$**；缬氨酸生成 Succinyl-CoA $m+3$，产生 **Succinate/Malate $m+3$**。预期 K44R 组上述 TCA 中间体标记比例显著高于 WT 组。
> - **氮通量示踪**：使用 **$[^{15}\text{N}]$-L-亮氨酸**（氨基标记），LC-MS/MS 检测转氨直接产物 **$[^{15}\text{N}]$-谷氨酸（Glu $m+1$）** 及其下游 **$[^{15}\text{N}]$-谷氨酰胺（Gln $m+1$）、$[^{15}\text{N}]$-天冬氨酸（Asp $m+1$）、$[^{15}\text{N}]$-丙氨酸（Ala $m+1$）** 以及核苷酸从头合成标记率。预期 K44R 组上述含氮代谢物标记丰度显著高于 WT 组。

### 问题 5：临床转化权衡与跨癌种精准分层
鉴于 1/5 BCAA 饮食虽显著缩小了 PDAC 裸鼠移植瘤，但也导致裸鼠体重下降；同时 HCC 与 PDAC 对 BCAA 分解的依赖方向截然相反。在设计靶向 BCAA 代谢的临床转化策略时，应如何规避宿主恶病质风险并实现跨癌种精准分层？

> [!success]- 参考答案与解析
> 1. **规避全身营养不良/恶病质**：PDAC 患者常伴发严重肌少症与恶病质，长期极低 BCAA 饮食（如 1/5 BCAA）不可行。更优策略是**药理学模拟营养剥夺的局部效应**——例如开发高选择性 **SIRT4 抑制剂**（人为拉高肿瘤内 BCAT2 K44Ac 水平促降解）或直接靶向 BCAT2 的 **PROTAC 降解剂**，或者采用**短期/间歇性低 BCAA 饮食联合化疗**，在抑制肿瘤的同时保留宿主骨骼肌蛋白合成窗口。
> 2. **跨癌种精准分层**：须以组织起源、*KRAS* 突变状态及肿瘤组织 BCAT2/BCKDH 蛋白表达谱作为生物标志物进行分层：
>    - **高 BCAT2 依赖型（如 *KRAS* 突变 PDAC）**：适用靶向降解 BCAT2 或抑制 SIRT4 策略，阻断碳氮分解供给；
>    - **BCAA 分解缺失型（如高 mTORC1 活性的 HCC）**：降解 BCAT2 无效甚至适得其反（加剧胞内 BCAA 蓄积激活 mTORC1），应转而采取限制外源 BCAA 摄取（降低信号激活）或直接联用 mTORC1 抑制剂。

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
