---
title: Metabolic regulation of gene expression by histone lactylation
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/非经典功能
- 表观遗传/组蛋白乳酸化
- 免疫代谢/巨噬细胞极化
- 代谢组学/同位素示踪
authors:
- Di Zhang
- Zhanyun Tang
- He Huang
- Guolin Zhou
- Chang Cui
- Yejing Weng
- Wenchao Liu
- Sunjoo Kim
- Sangkyu Lee
- Mathew Perez-Neut
- Jun Ding
- Daniel Czyz
- Rong Hu
- Zhen Ye
- Maomao He
- Y George Zheng
- Howard A Shuman
- Lunzhi Dai
- Bing Ren
- Robert G Roeder
- Lev Becker
- Yingming Zhao
journal: Nature
year: 2019
doi: 10.1038/s41586-019-1678-1
status: 精读完成
related: []
collections:
- 肿瘤代谢/6. 代谢物的非经典功能：致癌代谢物、乳酸化与新型细胞死亡
citekey: zhang2019Metabolic
zotero-key: CDACWU7R
zotero_uri: zotero://select/library/items/CDACWU7R
published: 2019-10
---

# Metabolic regulation of gene expression by histone lactylation

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/CDACWU7R)
> - **PDF 附件**：[Zhang et al. - 2019 - Metabolic regulation of gene expression by histone lactylation.pdf](zotero://open-pdf/library/items/52BZ3CMJ)
> - **Citekey**：`@zhang2019Metabolic`

---

> [!abstract] 核心文献速览与范式突破
> **论文全称**：*Metabolic regulation of gene expression by histone lactylation*（*Nature*, Vol. 574, pp. 575–580, 24 October 2019；芝加哥大学 Yingming Zhao 与 Lev Becker 课题组联合洛克菲勒大学 Robert G. Roeder、UCSD Bing Ren 等团队）。
> **核心突破**：首次在人类与小鼠细胞中发现并正交验证了一种由乳酸衍生的新型组蛋白翻译后修饰——⭐**赖氨酸乳酸化（[[赖氨酸乳酸化|Lysine Lactylation, Kla]]）**，其导致赖氨酸 $\varepsilon$-氨基产生 **$+72.021\text{ Da}$** 的精确质量偏移，并在核心组蛋白上鉴定出 **28 个 Kla 位点**。该研究打破了长达近一个世纪将乳酸视为糖酵解“代谢废物”或单纯能源底物的传统认知，证实内源性糖酵解产生的乳酸可通过 **L-乳酰-CoA（[[L-乳酰辅酶A|L-lactyl-CoA]]）** 经由乙酰转移酶 **[[p300]]** 直接催化组蛋白乳酸化并激活染色质转录；在细菌感染诱导的 M1 极化巨噬细胞中，糖酵解乳酸的渐进式累积构成一个内源性⭐**“乳酸时钟（[[乳酸时钟|Lactate Clock]]）”**，在极化晚期（16–24 h）特异性驱动 **H3K18la** 富集于 *Arg1* 等稳态修复基因启动子，促使巨噬细胞从促炎杀菌表型向组织修复/M2 样表型程序化转换。

---

## 一、研究背景与核心科学问题

自 1920 年代 Otto Warburg 发现肿瘤细胞在有氧条件下仍优先进行糖酵解并大量分泌乳酸（[[瓦博格效应|Warburg Effect]]）以来，有氧糖酵解已被证实广泛参与肿瘤发生、血管生成、低氧适应、巨噬细胞极化及 T 细胞活化等生理与病理过程，并与脓毒症和自身免疫病密切相关。然而，长期以来学界对乳酸功能的理解主要局限于两个维度：其一，作为糖酵解终产物被排出以维持胞内 $\text{NAD}^+/\text{NADH}$ 氧化还原稳态；其二，作为三羧酸循环（[[三羧酸循环|TCA Cycle]]）的碳源燃料或细胞外信号分子（例如在肿瘤微环境中诱导肿瘤相关巨噬细胞向 M2 样表型极化）。

与此同时，过去十年间 Yingming Zhao 等团队相继发现多种由胞内代谢中间物衍生的新型短链酰基化组蛋白修饰（如巴豆酰化 Kcr、2-羟基异丁酰化 Khib、$\beta$-羟基丁酰化 Kbhb 等），揭示了细胞代谢状态与表观遗传染色质重塑之间的直接化学偶联。由此引出本文试图回答的三大核心科学问题：
1. **化学存在性**：细胞内丰度极高的糖酵解终产物——乳酸，能否作为酰基供体前体，在核心组蛋白赖氨酸残基上形成全新的共价表观遗传修饰（Kla）？
2. **代谢因果链**：细胞内糖酵解通量与线粒体氧化磷酸化（[[氧化磷酸化|OXPHOS]]）的动态平衡，是否通过调控内源性乳酸池大小线性决定组蛋白 Kla 水平，且其动力学是否区别于经典的组蛋白乙酰化（[[赖氨酸乙酰化|Lysine Acetylation, Kac]]）？
3. **生物学与转录因果性**：在低氧、细菌感染（M1 巨噬细胞极化）及肿瘤微环境等高乳酸病理生理情境下，组蛋白 Kla 是单纯的代谢副现象，还是能够独立于 HIF1$\alpha$ 与 Kac、直接驱动特定基因转录程序的表观遗传“开关”？

---

## 二、赖氨酸乳酸化（Kla）的化学本质、四重正交鉴定与位点全景

### 2.1 化学结构与质量偏移计算

研究者首先在人乳腺癌 MCF-7 细胞酸提取核心组蛋白的胰蛋白酶酶解肽段中，通过高效液相色谱-串联质谱（[[液相色谱-串联质谱|HPLC-MS/MS]]，Q-Exactive Orbitrap，一级分辨率 $70{,}000$，二级分辨率 $17{,}500$）发现三个核心组蛋白肽段的赖氨酸残基上存在 **$+72.021\text{ Da}$** 的未归属质量偏移。从化学计量学角度看，这恰好对应一个乳酰基（$-\text{CO-CH(OH)-CH}_3$）脱水缩合共价连接至赖氨酸侧链 $\varepsilon$-氨基所引起的分子式净增量（$+\text{C}_3\text{H}_4\text{O}_2$）：

$$\text{Lys-NH}_3^+ + \text{L-Lactyl-CoA} \xrightarrow{\text{p300}} \text{Lys-NH-CO-CH(OH)-CH}_3\ (\text{Kla}) + \text{CoA-SH} + \text{H}^+$$

$$\Delta m_{\text{Kla}} = m(\text{C}_3\text{H}_4\text{O}_2) = 3 \times 12.00000 + 4 \times 1.007825 + 2 \times 15.994915 = +72.02113\text{ Da}$$

与经典的赖氨酸乙酰化（Kac，净增 $+\text{C}_2\text{H}_2\text{O}$，$\Delta m_{\text{Kac}} = +42.01056\text{ Da}$）相比，乳酸化不仅同样中和了赖氨酸侧链在生理 pH 下携带的 $+1$ 正电荷（削弱组蛋白与带负电 DNA 磷酸骨架之间的静电吸引），还在 $\alpha$-碳上多出一个手性羟基（$-\text{OH}$）与甲基（$-\text{CH}_3$），使其空间位阻更大且具备额外的氢键供体/受体潜能（质量差 $\Delta = +30.010\text{ Da}$）。

> [!info] 物理与生化直觉：为什么需要“四重正交验证”？
> 在质谱蛋白质组学中，单一的 $+72.021\text{ Da}$ 质量偏移可能与结构异构体（例如假想的甘油醛衍生物或丙酰基+羟基化等组合修饰）产生完全相同的精确分子量。因此，Zhao 团队沿用其 2011 年鉴定巴豆酰化（*Cell* 2011）建立的金标准，通过 **色谱保留时间共洗脱 + 二级碎片离子谱镜像匹配 + 特异性抗体免疫印迹/竞争实验 + 稳定同位素示踪** 四重独立证据链，彻底排除了异构体混淆与样本制备假象。

### 2.2 四重正交验证与 28 个核心组蛋白 Kla 位点

![zhang2019_fig1](../attachments/Zotero/zhang2019Metabolic/zhang2019_fig1.webp)

**Figure 1 逐 Panel 深度解析**：
- **Panel a（化学结构示意）**：对比未修饰赖氨酸（带正电 $-\text{NH}_3^+$）与乳酰赖氨酸（Lactyllysine，酰胺键连接 $\alpha$-羟基丙酰基）的侧链结构。
- **Panel b（H3K23la 合成肽段共洗脱与 MS/MS 镜像验证）**：针对 MCF-7 体内鉴定出的 `H3K23` 肽段 `QLATKlaAAR`（母离子 $z = 2$，$m/z = 465.7720$），化学合成其标准乳酸化肽段（$m/z = 465.7723$）并与体内肽段混合（Mix，$m/z = 465.7719$）。三组二级质谱的 N 端 $b$ 离子系列（$b_1, b_2\text{-H}_2\text{O}, b_3\text{-H}_2\text{O}, b_4\text{-H}_2\text{O}, b_5\text{-H}_2\text{O}$）与 C 端 $y$ 离子系列（$y_1 \to y_7$，特征峰 $y_6 = 689.39$、$[\text{M-H}_2\text{O}+2\text{H}]^{2+} = 456.77$）高度重合；同时，针对 `H2BK5`（`PELAKlaSAPAPK`）与 `H4K8`（`GGKlaGLGK`）也在 Extended Data Fig. 1a–e 中完成了同样的 HPLC 单峰共洗脱与 MS/MS 匹配验证。
- **免疫学与同位素示踪验证（Extended Data Fig. 1f–k）**：开发泛抗 Kla 抗体（PTM-1401），点杂交（Dot blot）与 2 倍/10 倍过量肽段库竞争实验证实其对 Kla 高度特异，与未修饰 K、Kac、Kpr、Kbu、Kbhb、Khib、Kcr、Kma 均无交叉反应。外源添加 L-乳酸钠（25 mM，相较于等摩尔 NaCl 或乙酸钠对照）在 MCF-7、HeLa 和 MDA-MB-231 细胞中呈剂量依赖性显著上调组蛋白 Kla。使用 $10\text{ mM}$ 稳定同位素标记的 $[^{13}\text{C}_3]$-L-乳酸钠培养 MCF-7 细胞 24 h 后，质谱直接捕获到带有 $+3\text{ Da}$ 重标偏移的 $^{13}\text{C}_3$-Kla 肽段，确证外源乳酸可直接作为 Kla 的碳骨架前体。
- **Panel c（核心组蛋白 Kla 位点图谱）**：借助泛抗 Kla 抗体富集结合质谱，在**人类 HeLa 细胞中鉴定出 26 个位点**，在**小鼠骨髓来源巨噬细胞（BMDMs）中鉴定出 16 个位点**，合并去重后共覆盖 **28 个核心组蛋白 Kla 位点**：
  - **H3（7 个位点）**：K9、K14、⭐**K18**、⭐**K23**、K27、K56、K79（其中 K18、K23、K27 在人鼠间高度保守）。
  - **H4（7 个位点）**：K5、K8、K12、K16、K31、K77、K91。
  - **H2A（3 个位点）**：K11、K13、K115。
  - **H2B（11 个位点）**：K5、K11、K15、K16、K20、K23、K43、K85、K108、K116、K120。

![zhang2019_illust1_kla_chemistry_ms](../attachments/Zotero/zhang2019Metabolic/zhang2019_illust1_kla_chemistry_ms.webp)

> [!tip] 原理插图导读：从质量偏移到全景位点图谱
> 上图整合了赖氨酸乳酸化的化学反应计量、四重正交验证流程以及 28 个核心组蛋白位点分布。阅读时可重点关注两点：（1）无论是 $[^{13}\text{C}_3]$-乳酸还是 $[\text{U-}^{13}\text{C}_6]$-葡萄糖，经过糖酵解裂解后进入组蛋白 Kla 修饰基团的均为 3 个重碳原子，因此同位素示踪在二级质谱上均表现为精确的 **$+3\text{ Da}$** 质量偏移；（2）H3K18la 与 H3K23la 位于组蛋白 H3 柔性 N 端尾部，既易于被写入酶接触，也与经典的转录激活乙酰化位点（如 H3K18ac）形成直接的位点竞争。

---

## 三、糖酵解通量与线粒体代谢平衡对组蛋白 Kla 的线性调控

在证实外源乳酸可以诱导 Kla 后，更核心的生理问题是：细胞内源性糖酵解代谢是否足以驱动并动态调控组蛋白 Kla？研究者通过**底物滴定、药物双向干预、稳定同位素动力学追踪、低氧应激以及基因双敲除**五个层面，建立了严密的代谢因果链。

![zhang2019_fig2](../attachments/Zotero/zhang2019Metabolic/zhang2019_fig2.webp)

**Figure 2 逐 Panel 深度解析**：
- **Panel a–d（葡萄糖与 2-DG 的剂量依赖性双向调控）**：在 MCF-7 细胞（以及 Extended Data Fig. 2a–c 中的 A549、HeLa、MEF 细胞，无丙酮酸培养基）中，梯度增加葡萄糖浓度（$0, 1, 5, 25\text{ mM}$，24 h）使胞内乳酸水平（$P = 0.0062, 3\times 10^{-7}, 2\times 10^{-8}$）与酸提取组蛋白 Pan Kla 呈显著剂量依赖性上升，而 Pan Kac 变化甚微；相反，在 $25\text{ mM}$ 葡萄糖背景下加入非代谢性葡萄糖类似物 **[[2-脱氧-D-葡萄糖|2-DG]]**（$0, 1, 5, 10\text{ mM}$，抑制己糖激酶/糖酵解），胞内乳酸（$P = 0.0013, 0.0005$）与组蛋白 Kla 同步大幅下降。
- **同位素示踪与 Kla vs Kac 动力学解偶联（Extended Data Fig. 2d–h）**：采用 $25\text{ mM}$ **$[\text{U-}^{13}\text{C}_6]$-D-葡萄糖**示踪结合定量质谱证实，内源性组蛋白 Kla 的碳骨架直接源自葡萄糖糖酵解。尤为关键的是，定量动力学追踪揭示了⭐**Kla 与 Kac 截然不同的时间尺度**：$^{13}\text{C}$ 标记的组蛋白 **Kac 在 6 h 即达到稳态**（与此前 HCT116 细胞中的报道一致），而 $^{13}\text{C}$ 标记的组蛋白 **Kla 在整个 24 h 周期内持续缓慢攀升**。加入 $10\text{ mM}$ **[[二氯乙酸钠|DCA]]** 选择性降低了 $^{13}\text{C}$ 向 Kla 的掺入，却不影响 Kac 的标记动力学。
- **Panel e–i（糖酵解-线粒体分流节点的药理学双向操控）**：丙酮酸位于线粒体氧化磷酸化（PDH $\to$ 乙酰-CoA）与胞质发酵产乳酸（LDH $\to$ 乳酸）的十字路口。
  - **抑制乳酸生成**：**DCA**（$0\text{–}20\text{ mM}$，抑制丙酮酸脱氢酶激酶 PDK，从而解除对 PDH 的抑制、将丙酮酸拉入线粒体）与**草氨酸盐（[[草氨酸盐|Oxamate]]**，$0\text{–}20\text{ mM}$，LDH 竞争性抑制剂）均降低胞内乳酸（DCA $P = 0.0338$；Oxamate $P = 0.0761$）并显著下调组蛋白 Pan Kla，而 Pan Kac 保持稳定。SILAC-MS/MS 定量（Extended Data Fig. 2m）进一步证实，$10\text{ mM}$ DCA 处理 24 h 使 Kla 蛋白丰度归一化比值降至 $0.6627 \pm 0.06376$（$n = 24$ 肽段），而 Kac 为 $1.038 \pm 0.03813$（$n = 49$）。
  - **强制推向糖酵解**：**鱼藤酮（[[鱼藤酮|Rotenone]]**，$0\text{–}50\text{ nM}$，线粒体呼吸链复合物 I 抑制剂）阻断 OXPHOS，迫使细胞依赖糖酵解供能，使胞内乳酸激增近 4.5 倍（$P = 0.0001$），组蛋白 Pan Kla 强烈诱导。SILAC-MS/MS（Extended Data Fig. 2l，$10\text{ nM}$ Rotenone 24 h）显示 Kla 比值升至 $1.599 \pm 0.139$（$n = 25$），而 Kac 仅为 $1.121 \pm 0.05084$（$n = 31$）。
- **Panel j–k（生理性低氧模型与 *LDHA/LDHB* 双敲除遗传验证）**：在低氧（$1\%\ \text{O}_2$，$0\text{–}48\text{ h}$）条件下，HIF1$\alpha$ 诱导 PDK1 与 LDHA 表达、抑制 OXPHOS 并增强糖酵解，导致 MCF-7 细胞内乳酸翻倍（$P = 0.0003$），Pan Kla、H3K18la 与 H4K5la 随时间显著上调，而 Pan Kac、H3K18ac 与 H4K5ac 均未上升（在 HeLa 与 RAW 264.7 细胞中同样复现，且经 SILAC 质谱确认）。在低氧条件下加入 $10\text{ mM}$ Oxamate 或 DCA 可有效逆转 Kla 的诱导（Extended Data Fig. 3i, j）。更具决定性的是遗传学证据（Extended Data Fig. 3k, l）：在 HepG2 细胞中同时敲除 ***LDHA* 与 *LDHB*（*LDHA*$^{-/-}$ *LDHB*$^{-/-}$）** 后，常氧下的胞内乳酸生成与组蛋白 Kla 被==完全消除==（注：双敲除细胞在低氧下存活率极差，原文注明未能测试低氧条件）。

```mermaid
flowchart LR
    G["葡萄糖 (Glucose)"] -->|"糖酵解 (2-DG 抑制)"| P["丙酮酸 (Pyruvate)"]
    P -->|"PDH (PDK 抑制 / DCA 激活)"| AC["乙酰-CoA (Acetyl-CoA)"]
    AC -->|"TCA 循环 & OXPHOS"| R["呼吸链复合物 I (鱼藤酮抑制)"]
    AC -->|"HATs (3-6 h 达稳态)"| KAC["组蛋白 Kac (快速响应)"]
    P -->|"LDHA / LDHB (Oxamate / GNE-140 / DKO 抑制)"| LAC["L-乳酸 (L-Lactate)"]
    H["低氧 1% O2 / 细菌感染"] -->|"HIF1α -> PDK1 & LDHA"| LAC
    LAC -->|"L-乳酰-CoA (合成酶原文未报告)"| KLA["组蛋白 Kla (16-24 h 累积)"]
```

![zhang2019_illust2_metabolic_regulation](../attachments/Zotero/zhang2019Metabolic/zhang2019_illust2_metabolic_regulation.webp)

> [!tip] 原理插图导读：代谢节点的线性映射机制
> 该图完整呈现了丙酮酸命运分叉点上的六种药理/遗传干预（2-DG、DCA、鱼藤酮、Oxamate、GNE-140 及 *LDHA/B* 双敲除）如何单向或双向重塑胞内乳酸池，进而像“变阻器”一样线性调控组蛋白 Kla 丰度。值得注意的是，阻断线粒体复合物 I（鱼藤酮）在大幅提升 Kla 的同时几乎不改变 Kac，证明核内乙酰-CoA 池与乳酰-CoA 池在代谢上游具有显著的独立性。

---

## 四、核心生物学功能：M1 巨噬细胞极化中的“乳酸时钟”与稳态转换

### 4.1 M1 巨噬细胞极化中 Kla 与 Kac 的反向时序动力学

免疫代谢研究已知，促炎型 M1 巨噬细胞（LPS + IFN$\gamma$ 或细菌刺激）会迅速重编程至有氧糖酵解并大量产乳酸，而抗炎修复型 M2 巨噬细胞（IL-4 刺激）则主要依赖脂肪酸氧化（[[脂肪酸氧化|FAO]]）与 OXPHOS。研究者以小鼠 BMDMs 为模型（$5\text{ ng mL}^{-1}$ LPS + $12\text{ ng mL}^{-1}$ IFN$\gamma$ 诱导 M1；$20\text{ ng mL}^{-1}$ IL-4 诱导 M2），系统追踪了 0–24 h 内代谢物、组蛋白修饰与转录组的演变。

![zhang2019_fig3](../attachments/Zotero/zhang2019Metabolic/zhang2019_fig3.webp)

**Figure 3 逐 Panel 深度解析**：
- **Panel a–d（延迟发生的胞内乳酸高峰与 Kla/Kac 反向动力学）**：LPS + IFN$\gamma$ 刺激后，胞内乳酸并非在早期立即飙升，而是在 **16–24 h** 显著升高（$P = 0.0004$ at 16 h，$P = 0.0002$ at 24 h）。同步地，Pan Kla 与 **H3K18la** 在 16–24 h 持续上升；与之形成鲜明对比的是，Pan Kac 持续下降，**H3K18ac** 在 4 h 短暂达峰后即迅速回落（Panel c）。$[\text{U-}^{13}\text{C}_6]$-葡萄糖示踪进一步确证：$^{13}\text{C}$-Kac 在 3 h 达峰后回落至稳态，而 $^{13}\text{C}$-Kla 呈 24 h 持续上升，且 LDHA/B 抑制剂 **GNE-140**（$10\ \mu\text{M}$）仅抑制 $^{13}\text{C}$ 掺入 Kla 而不影响 Kac（Extended Data Fig. 4a–f）。此外，每 4 h 更换新鲜培养基并不影响 Kla 升高，证实这是⭐**细胞内在（intrinsic）而非旁分泌（paracrine）效应**；且在 IL-4 诱导的 M2 巨噬细胞中，乳酸与组蛋白 Kla 均无升高（Panel d）。
- **Panel e–f（Spike-in 归一化 ChIP-seq 揭示 68% 的 H3K18la 特异性基因）**：为避免全局修饰丰度变化导致的常规 ChIP-seq 归一化偏差，作者采用 **Native ChIP + 果蝇（*Drosophila*）外参染色质 Spike-in 归一化**，在 M1 极化 24 h 检测 H3K18la 与 H3K18ac 的全基因组分布（抗体特异性经点杂交、肽段竞争 ChIP-qPCR 与全膜 WB 严格验证）。结果显示，两者均主要富集于转录起始位点周围 $\pm 2\text{ kb}$ 的启动子区，且信号强度与稳态 mRNA 丰度正相关。但在 M1/M0 差异比较中呈现惊人的不对称性：在 H3K18la 上调 $\ge 2$ 倍（$\log_2[\text{M1/M0}] \ge 1$）的 **1,787 个基因**中，高达 **68%（1,223 个基因）为 H3K18la 特异性富集**（$\text{H3K18ac }\log_2[\text{M1/M0}] \le 0.5$），564 个为共同上调（Shared），而 **H3K18ac 特异性上调基因数为 0**！
- **Panel g–h（时间序列 RNA-seq 揭示早期促炎 vs 晚期稳态修复的分工）**：在 0, 4, 8, 16, 24 h 的 RNA-seq 中，经典促炎基因（*Nos2*, *Il6*, *Tnf*, *Cxcl10*, *Ccl4*, *Ccr9*）在 **4 h** 迅速暴发并随时间衰减（Panel g）；相反，这 1,223 个 H3K18la 特异性基因显著富集于 **16–24 h 晚期激活或再激活**的基因簇（Fisher 精确检验高度显著，Extended Data Fig. 5a–c），代表基因包括 ***Arg1***、*Mmp9*、*Rtn4r*、*Tgm1*、*Spsb4*、*Hsd11b1*（Panel h）。GO 富集分析显示，这些基因富集于独立于炎症反应的稳态通路，尤其是⭐**伤口愈合（wound healing）**。
- **Panel i–k（活菌感染生理验证与精氨酸代谢开关）**：用活体或甲醛灭活的革兰氏阴性菌（大肠杆菌 *E. coli*、鲍曼不动杆菌 *A. baumannii*、铜绿假单胞菌 *P. aeruginosa*，MOI = 2 和 20）感染 BMDMs，同样强烈诱导胞内乳酸与组蛋白 Kla（不诱导 Kac），并完整重现“早期促炎因子暴发 $\to$ 晚期 *Arg1* 飙升（高出基线 $10^3\text{–}10^4$ 倍）”的时序特征（Panel i, j）。蛋白与酶活层面（Panel k 与 Extended Data Fig. 5k）精准对应了巨噬细胞的**精氨酸代谢分支切换**：**iNOS（NOS2）** 蛋白与酶活在 **12 h 达峰**并随后衰减（分解精氨酸生成一氧化氮 NO 杀灭病原体），而 **ARG1** 蛋白与酶活在 **24–48 h 急剧升高**（分解精氨酸生成鸟氨酸 ornithine 以促进胶原合成与组织修复）。
- **肿瘤微环境延伸验证（Extended Data Fig. 6a–e）**：在 B16F10 黑色素瘤与 LLC1 肺癌小鼠模型中，分选纯化（$\text{CD11b}^+\text{F4/80}^+$）的**肿瘤相关巨噬细胞（[[肿瘤相关巨噬细胞|TAMs]]）**相比正常腹腔巨噬细胞（PMs），其胞内乳酸、组蛋白 Kla（而非 Kac）以及 *Arg1*、*Vegfa* 表达水平均呈现显著正相关，为肿瘤高乳酸微环境（部分实体瘤组织乳酸浓度可达 **$40\text{ mM}$**）通过表观遗传重塑 TAMs 免疫抑制/促修复表型提供了全新机制注脚。

### 4.2 组蛋白 Kla 与组蛋白 Kac 核心特征系统对比

| 比较维度 | 赖氨酸乳酸化（[[赖氨酸乳酸化|Kla]]） | 赖氨酸乙酰化（[[赖氨酸乙酰化|Kac]]） |
| :--- | :--- | :--- |
| **直接酰基供体** | L-乳酰-CoA（L-lactyl-CoA，胞内合成酶原文未报告） | 乙酰-CoA（Acetyl-CoA，由 ACLY / ACSS2 / 核内 PDH 生成） |
| **上游核心碳源** | 糖酵解终产物 L-乳酸（依赖 LDHA/LDHB 催化） | 线粒体柠檬酸外运、乙酸或丙酮酸氧化 |
| **质量偏移（$\Delta m$）** | **$+72.021\text{ Da}$**（$+\text{C}_3\text{H}_4\text{O}_2$） | **$+42.011\text{ Da}$**（$+\text{C}_2\text{H}_2\text{O}$） |
| **侧链理化特征** | 中和 $+1$ 正电荷；体积更大，含手性 $\alpha$-羟基（可形成氢键） | 中和 $+1$ 正电荷；体积最小，仅含疏水甲基 |
| **同位素掺入动力学** | **慢速累积型**：$[\text{U-}^{13}\text{C}_6]$-葡萄糖标记在 **24 h** 持续上升 | **快速稳态型**：MCF-7 中 **6 h**、M1 BMDM 中 **3 h** 即达峰/稳态 |
| **对代谢药物响应** | 2-DG / DCA / Oxamate / GNE-140 强烈抑制；鱼藤酮 / 低氧强烈诱导 | 对上述糖酵解/乳酸调节剂高度不敏感（基本不变） |
| **M1 巨噬细胞极化时序** | **16–24 h 晚期显著上升**（M1 特异，M2 不升高） | **早期短暂达峰（4 h），16–24 h 整体下降** |
| **M1 极化 24 h 启动子特异基因** | **1,223 个 H3K18la 特异上调基因（占 68%）**，富集稳态/修复通路 | **0 个 H3K18ac 特异上调基因** |
| **典型靶基因与功能** | *Arg1*, *Vegfa*, *Mmp9*（晚期组织修复、稳态重建、TAM 极化） | *Nos2*, *Il6*, *Tnf* 等早期促炎/基础稳态转录程序 |
| **已知写入酶（Writer）** | **p300**（无细胞体系及细胞敲除证实；其余写入酶原文未报告） | p300/CBP、GCN5/PCAF、MYST 家族等经典 HATs |

![zhang2019_illust3_lactate_clock_macrophage](../attachments/Zotero/zhang2019Metabolic/zhang2019_illust3_lactate_clock_macrophage.webp)

> [!tip] 原理插图导读：内源性“乳酸时钟”的生理逻辑
> “乳酸时钟（Lactate Clock）”是本文最富洞察力的生物学概念：巨噬细胞遭遇细菌后必须立刻启动高强度的促炎风暴与有氧糖酵解以清除病原体，但如果促炎反应无休止持续，将对宿主组织造成严重的附带损伤（collateral damage）。有氧糖酵解在早期支持促炎杀菌的同时，其“副产物”乳酸在胞内像沙漏一样缓慢蓄积；当蓄积至 16–24 h 跨越阈值时，便自动触发组蛋白 H3K18la 沉积，开启 *Arg1* 等组织修复基因，完成从“战时杀伤”到“战后重建”的自限性表观遗传闭环。

---

## 五、因果链闭环验证与 p300 介导的直接转录激活机制

相关性并不等于因果性。在 M1 极化复杂的信号级联中，如何严格证明是**乳酸 $\to$ 组蛋白 Kla** 本身（而非上游 TLR4 信号、副产物酸化或 HIF1$\alpha$ 途径）直接驱动了 *Arg1* 等 M2 样基因的转录？作者在 Figure 4 与 Extended Data Fig. 7–9 中构建了三层递进的因果验证。

![zhang2019_fig4](../attachments/Zotero/zhang2019Metabolic/zhang2019_fig4.webp)

**Figure 4 逐 Panel 深度解析**：
- **Panel a–d（髓系特异性 *Ldha* 敲除的 Loss-of-Function 验证）**：构建 `LysM-Cre+/- Ldha^fl/fl`（`mLdha-/-`）条件性敲除小鼠。M1 极化 24 h 后，`mLdha-/-` BMDMs 胞内乳酸显著下降（$P = 0.0064$），全局 Pan Kla 与 H3K18la 明显减弱，而 Pan Kac 与 H3K18ac 不受影响（Panel a, b）。关键的是，*Ldha* 缺失**完全不改变早期促炎细胞因子（*Il6*, *Il1b*, *Tnfa*, *Ifnb1*）的表达**（Extended Data Fig. 7d–g），却显著削弱了 *Arg1* 表达（16 h $P = 0.0035$，24 h $P = 0.0954$）并大幅降低了 *Arg1* 启动子区的 H3K18la 富集（Panel c, d）。在 M1 极化 30 min 后加入 2-DG、DCA 或 GNE-140 同样重现了上述结果（Extended Data Fig. 7h–m）。
- **Panel e–h（外源乳酸回补的 Gain-of-Function 验证）**：在 M1 极化启动 4 h 后外源补充 **$25\text{ mM}$ L-乳酸（LA）**，胞内乳酸（8, 16, 24 h 分别 $P = 0.0004, 0.0048, 0.0177$）、Pan Kla 与 H3K18la 水平均显著提升（Panel e, f），同时强力放大 *Arg1*（24 h RPKM $P = 0.0105$）和 *Vegfa* 等 M2 样基因的转录以及启动子区 H3K18la 富集（Panel g, h），同样不影响早期促炎基因的表达（Extended Data Fig. 8a–h）。
- **排除 HIF1$\alpha$ 介导机制（Extended Data Fig. 8i–m）**：既往研究（Colegio et al., *Nature* 2014）报道肿瘤来源的外源乳酸可在静息（M0）巨噬细胞中通过稳定 HIF1$\alpha$ 诱导 *Arg1* 和 *Vegfa*。本文通过时间梯度 WB 与 ChIP-qPCR 精准排除了该通路在 M1 极化晚期的主导作用：在 M1 巨噬细胞中，HIF1$\alpha$ 蛋白主要在早期被诱导，且 ChIP-qPCR 显示 HIF1$\alpha$ 结合于糖酵解基因（*Eno1*, *Glut1*）启动子，但**并不结合于 *Arg1* 或 *Vegfa* 启动子的缺氧反应元件（HRE，`ACGTG`）**。
- **无细胞重组染色质体系证实 Kla 直接激活转录与 p300 写入酶功能（Extended Data Fig. 9）**：
  1. **L-乳酰-CoA 化学合成与质控**：经由 L-乳酸与 NHS/DCC 缩合生成 L-lactyl-NHS（收率 91%），再与 CoA 水合物反应并经 RP-HPLC 纯化获得高纯度 L-乳酰-CoA（收率 38%，MALDI-MS $[\text{M}+\text{H}]^+$ 理论值 $840.1$，实测值 $839.6$）。
  2. **无细胞染色质转录实验**：采用 Robert G. Roeder 实验室经典的重组染色质模板体外转录系统（p53 激活因子 + p300 + 核提取物 + $[\alpha\text{-}^{32}\text{P}]\text{CTP}$），用 **L-乳酰-CoA 替代乙酰-CoA**。结果显示，p300 能够以 p53 依赖的方式强效催化组蛋白 H3 和 H4 发生乳酸化，并==直接激活染色质模板的体外转录==，其转录激活效应与乙酰-CoA 介导的 Kac 平行。
  3. **组蛋白尾部 K$\to$R 突变排除非组蛋白修饰干扰**：为证明转录激活确实由组蛋白自身的乳酸化（而非核提取物中其他非组蛋白的乳酸化）直接介导，作者用尾部赖氨酸突变为精氨酸（KR，保留正电荷但不可被酰基化）的重组核心组蛋白组装染色质。结果发现，⭐**H3KR 或 H4KR 突变完全消除了 p53/p300 依赖的转录激活，而 H2AKR 或 H2BKR 突变无影响**，给出了组蛋白 H3/H4 乳酸化直接驱动转录的黄金因果证据。
  4. **细胞内 p300 扰动**：在 HEK293T 细胞中过表达 Flag-p300 可轻度提升组蛋白 Kla；而在 HCT116 和 HEK293T 细胞中基因敲除 p300 均显著降低组蛋白 Kla 水平。作者保持了极高的学术严谨度，指出在细胞内尚不能完全排除 p300 的间接效应，结合体外酶学实验确立 **p300 为潜在的组蛋白 Kla 写入酶（writer）**。

```mermaid
sequenceDiagram
    participant M as M1 巨噬细胞 (LPS+IFNγ / 细菌)
    participant G as 有氧糖酵解 & LDHA
    participant P as 核内 p300 + L-乳酰-CoA
    participant C as Arg1 / Vegfa 启动子染色质
    M->>G: 0-4 h: 快速启动促炎转录 (H3K18ac/iNOS) 与有氧糖酵解
    G->>G: 4-16 h: 胞内 L-乳酸持续蓄积 (非旁分泌)
    G->>P: 16-24 h: 乳酸池跨过阈值，转化为 L-乳酰-CoA ("乳酸时钟"触发)
    P->>C: p300 催化 H3K18la / H4 尾部乳酸化 (不依赖 HIF1α)
    C-->>M: 24-48 h: 染色质松弛并直接激活 Arg1/Vegfa，ARG1 产鸟氨酸促进组织修复
```

![zhang2019_illust4_p300_chromatin_transcription](../attachments/Zotero/zhang2019Metabolic/zhang2019_illust4_p300_chromatin_transcription.webp)

> [!tip] 原理插图导读：从“相关性”到“直接转录因果性”的跨越
> 理解 Figure 4 与 Extended Data Fig. 9 的逻辑关键在于区分“细胞内代谢干预”与“无细胞染色质重建”两层证据：前者（`mLdha-/-` 与外源 LA）证明了生理情境下乳酸是 *Arg1* 启动子 H3K18la 与表达的必要且充分条件；后者（L-乳酰-CoA + p300 + H3KR/H4KR 突变染色质）则剥离了所有细胞内复杂信号背景，以还原论方式直接证实组蛋白 H3/H4 尾部乳酸化本身即可作为转录激活标记驱动 RNA 聚合酶 II 启动转录。

---

## 六、关键方法学细节、局限性与领域后续演进

### 6.1 核心实验参数与质控亮点

- **定量 ChIP-seq 的 Spike-in 归一化**：由于 M1 极化伴随全局 H3K18la 上升与 H3K18ac 下降，若仅用总测序深度（RPM/RPKM）归一化会严重掩盖真实变化幅度。本文在 $25\ \mu\text{g}$ BMDM 染色质中严格掺入 $50\text{ ng}$ 果蝇 Spike-in 染色质（配 $2\ \mu\text{g}$ Spike-in 抗体 + $4\ \mu\text{g}$ 目标抗体），确保了 M1/M0 之间绝对修饰丰度比较的准确性。
- **抗体特异性验证矩阵**：针对 pan anti-Kla（PTM-1401）及位点特异性抗体（H3K18la PTM-1406、H4K5la PTM-1407、H4K8la PTM-1405），均通过 8–9 种结构相似酰基化修饰肽段库点杂交、10 倍肽段竞争 ChIP-qPCR 及全长蛋白免疫印迹三重把关。
- **公共数据归档**：ChIP-seq 与 RNA-seq 原始数据存放在 GEO（`GSE115354`），质谱蛋白质组学数据存放在 PRIDE（`PXD014870`）。

### 6.2 本文尚未回答的开放问题与 `[背景补充]`

> [!warning] 严格区分原文边界与领域后续进展
> 本文作为开创性奠基之作，在机制链条上仍留有若干关键空白（均属**原文未报告**）：
> 1. **L-乳酰-CoA 的体内合成酶与胞内浓度**：本文在体外直接化学合成了 L-乳酰-CoA，但哺乳动物细胞内将 L-乳酸转化为 L-乳酰-CoA 的特异性合成酶（Lactyl-CoA synthetase）及核内 L-乳酰-CoA 稳态浓度在本文中均**原文未报告**。`[背景补充]` 后续研究陆续报道细胞内 L-乳酰-CoA 浓度远低于乙酰-CoA，且线粒体/核内 **GTPSCS**（Liu et al., *Cell Metab.* 2025）与 **ACSS2**（Zhu et al., *Cell* 2025）可作为乳酰-CoA 合成酶发挥作用；同时，除酶促途径外，糖酵解副产物甲基乙二醛（MGO）经乳酰谷胱甘肽（LGSH）也可非酶促产生 D-乳酸化（Gaffney et al., *Cell Chem. Biol.* 2020），但本文聚焦的是 L-乳酸依赖的酶促 L-乳酸化。
> 2. **Kla 的去修饰酶（Erasers）与识别蛋白（Readers）**：本文**原文未报告**特异性去除 Kla 的去乳酸化酶或特异性识别 Kla 的染色质阅读器结构域。`[背景补充]` 2022 年起多项研究（Moreno-Yruela et al., *Sci. Adv.* 2022 等）证实 **HDAC1–3** 与 **SIRT1–3** 具有强效体外/体内组蛋白去乳酸化活性，且 AARS1/AARS2 也被鉴定为不依赖乳酰-CoA、直接以 L-乳酸和 ATP 为底物的新型乳酸化转移酶（Zong et al., *Cell* 2024）。
> 3. **为何 16–24 h 仅特异性激活特定基因簇？**：p300 既能催化 Kac 又能催化 Kla，那么在 M1 极化晚期，是什么转录因子或局部代谢微环境将 p300-Kla 精准招募至 *Arg1* 等 1,223 个特定基因启动子，而避开早期促炎基因？这一位点特异性靶向机制在本文中**原文未报告**，仍是当前表观代谢领域的核心研究前沿。

---

## 七、高阶学术自测题（含折叠参考答案）

**1. 质谱与同位素示踪辨析**：在验证赖氨酸乳酸化（Kla）的代谢来源时，作者分别使用了 $[^{13}\text{C}_3]$-L-乳酸钠和 $[\text{U-}^{13}\text{C}_6]$-D-葡萄糖进行稳定同位素示踪。为什么这两种不同碳原子数的同位素前体，在组蛋白 Kla 肽段的二级质谱上都会产生完全相同的 **$+3\text{ Da}$** 质量偏移？若用 $[\text{U-}^{13}\text{C}_6]$-D-葡萄糖追踪组蛋白 Kac，质量偏移应为多少？

> [!success]- 点击展开参考答案
> - **Kla 偏移为 $+3\text{ Da}$ 的原因**：1 分子 $[\text{U-}^{13}\text{C}_6]$-D-葡萄糖经糖酵解醛缩酶裂解为 2 分子 3 碳的丙酮酸（均含 3 个 $^{13}\text{C}$），再经 LDH 还原为 $[^{13}\text{C}_3]$-L-乳酸。因此无论直接供给 $[^{13}\text{C}_3]$-乳酸还是供给 $[\text{U-}^{13}\text{C}_6]$-葡萄糖，最终转移到赖氨酸 $\varepsilon$-氨基上的乳酰基（$-\text{CO-CH(OH)-CH}_3$）均含有 3 个 $^{13}\text{C}$ 原子，精确质量偏移均为 $+3.010\text{ Da}$（简记 $+3\text{ Da}$）。
> - **Kac 偏移为 $+2\text{ Da}$**：丙酮酸进入线粒体经 PDH 脱羧（脱去 1 分子 $^{13}\text{CO}_2$）生成含 2 个 $^{13}\text{C}$ 的乙酰-CoA，因此由 $[\text{U-}^{13}\text{C}_6]$-葡萄糖衍生的乙酰基（$-\text{CO-CH}_3$）产生 $+2\text{ Da}$ 的质量偏移。

**2. 代谢药理因果推理**：在 MCF-7 细胞中，用 **DCA**（PDK 抑制剂）处理会显著降低组蛋白 Kla，而用**鱼藤酮（Rotenone）**（复合物 I 抑制剂）处理会强烈诱导组蛋白 Kla，但两者对全局组蛋白 Kac 的影响却微乎其微（SILAC 比值均接近 $1.0\text{–}1.1$）。请从丙酮酸代谢分流与乙酰-CoA 来源冗余性角度解释这一现象。

> [!success]- 点击展开参考答案
> - **对 Kla 的强敏感性**：胞内 L-乳酸几乎完全由胞质丙酮酸经 LDH 还原产生。DCA 解除 PDK 对 PDH 的抑制，将丙酮酸强烈分流进入线粒体氧化，直接抽空了 LDH 的底物池，导致乳酸与 Kla 骤降；鱼藤酮阻断线粒体呼吸链复合物 I，抑制 NADH 氧化与 TCA 循环，迫使细胞代偿性上调有氧糖酵解并通过 LDH 再生 $\text{NAD}^+$，使乳酸暴增近 4.5 倍，从而线性推高 Kla。
> - **对 Kac 的低敏感性**：核内乙酰-CoA 池拥有多条冗余补给途径（包括线粒体柠檬酸外运经 ACLY 裂解、胞内游离乙酸经 ACSS2 活化、脂肪酸 $\beta$-氧化及氨基酸分解等），且 Kac 稳态转换速率极快（3–6 h 达稳态），因此在短期内对单一糖酵解/乳酸节点的药理扰动表现出较强的缓冲能力。

**3. 表观基因组学方法学批判**：在 Figure 3e–f 中，作者为何没有采用常规的测序总深度（RPM）归一化来比较 M1 与 M0 巨噬细胞的 H3K18la 和 H3K18ac ChIP-seq 数据，而是特意引入了果蝇（*Drosophila*）外参染色质 Spike-in？如果省略 Spike-in，结果可能会产生什么系统性偏差？

> [!success]- 点击展开参考答案
> - **引入 Spike-in 的必要性**：常规 ChIP-seq 归一化默认处理组与对照组的全基因组总修饰信号守恒。但在 M1 巨噬细胞极化 24 h，WB 已明确显示全局 H3K18la 显著升高而全局 H3K18ac 整体下降。
> - **省略 Spike-in 的后果**：若仅按总读长归一化，全局上升的 H3K18la 会被算法人为“压平”，导致大量真实上调的 H3K18la 靶基因（如 1,223 个特异基因中的中等上调基因）出现假阴性；反之，全局下降的 H3K18ac 会被人为“拔高”，在相对保留的位点制造出虚假的“H3K18ac 上调”信号。果蝇外参染色质提供了恒定的外源内标，还原了真实的绝对丰度变化。

**4. 因果链设计与对照逻辑**：为证实组蛋白 Kla 在 M1 巨噬细胞中直接激活 *Arg1* 转录而非单纯伴随现象，作者依次排除了哪三个关键的混淆假说（confounders）？分别用了什么核心实验？

> [!success]- 点击展开参考答案
> 1. **排除“细胞外旁分泌/微环境酸化效应”**：每 4 h 更换新鲜培养基清除胞外累积乳酸，证实 M1 极化中的 Kla 升高依然发生，属于细胞内在代谢驱动（Extended Data Fig. 4g）。
> 2. **排除“HIF1$\alpha$ 经典通路介导”**：虽然前人报道外源乳酸在静息 M0 巨噬细胞中通过 HIF1$\alpha$ 诱导 *Arg1*，但本文 ChIP-qPCR 证实在 M1 极化中 HIF1$\alpha$ 仅结合糖酵解基因（*Eno1*, *Glut1*）启动子，并不结合 *Arg1* 或 *Vegfa* 的 HRE 位点，且 HIF1$\alpha$ 诱导时间早于 *Arg1*（Extended Data Fig. 8i–m）。
> 3. **排除“非组蛋白乳酸化间接驱动转录”**：在无细胞重组染色质体外转录体系中，将核心组蛋白尾部赖氨酸突变为精氨酸（KR），证实仅当 **H3KR 或 H4KR** 突变时 p53/p300 依赖的 L-乳酰-CoA 转录激活完全丧失（而 H2AKR/H2BKR 无影响），直接锁定组蛋白 H3/H4 尾部乳酸化是转录激活的必要因果元件（Extended Data Fig. 9d）。

**5. 肿瘤免疫转化思考**：结合本文发现的“乳酸时钟”机制与 Extended Data Fig. 6 中 B16F10/LLC1 肿瘤相关巨噬细胞（TAMs）的数据，如何理解实体瘤中高达 $40\text{ mM}$ 的微环境乳酸对肿瘤免疫逃逸的表观遗传劫持作用？靶向该轴线开发抗肿瘤联合疗法时存在哪些潜在瓶颈？

> [!success]- 点击展开参考答案
> - **表观遗传劫持机制**：生理状态下，“乳酸时钟”是巨噬细胞在清除细菌后自我刹车、转向组织修复（ARG1 高表达、消耗微环境精氨酸生成鸟氨酸）的保护性稳态机制。而在实体瘤中，肿瘤细胞凭借强烈的 Warburg 效应在微环境中持续制造高浓度乳酸（可达 $40\text{ mM}$），相当于人为“拨快并锁死”了浸润巨噬细胞的乳酸时钟——通过驱动 TAMs 组蛋白 Kla（如 H3K18la）持续激活 *Arg1* 与 *Vegfa*，既促进肿瘤血管生成，又通过 ARG1 耗竭微环境精氨酸来抑制效应 T 细胞增殖，从而固化免疫抑制性肿瘤微环境。
> - **潜在治疗瓶颈**：直接全身性抑制 LDHA/LDHB 或 p300 面临严重的选择性与毒性挑战（例如本文已观察到 *LDHA/LDHB* 双敲除细胞在低氧下存活率极差，且 p300 广泛参与正常细胞的组蛋白乙酰化稳态；此外，抑制乳酸外排或生成还可能同时影响活化的效应 T 细胞的有氧糖酵解功能）。因此，未来更精准的干预策略需瞄准 TAM 特异性的乳酸转运体（如 MCT1/MCT4）或尚未完全阐明的特异 Kla 写入/阅读复合体。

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
