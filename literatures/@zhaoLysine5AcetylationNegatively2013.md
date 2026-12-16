---
title: Lysine-5 acetylation negatively regulates lactate dehydrogenase A and is decreased in pancreatic cancer
tags:
- Literature/TumorMetabolism
- tumor-metabolism/glycolysis
- ptm/acetylation
- autophagy/cma
- cancer/pdac
- enzyme/ldha
- deacetylase/sirt2
- reading-note/deep-dive
authors:
- Di Zhao
- Shao-Wu Zou
- Ying Liu
- Xin Zhou
- Yan Mo
- Ping Wang
- Yan-Hui Xu
- Bo Dong
- Yue Xiong
- Qun-Ying Lei
- Kun-Liang Guan
journal: Cancer cell
year: 2013
doi: 10.1016/j.ccr.2013.02.005
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: zhaoLysine5AcetylationNegatively2013
zotero-key: 6YV78XMN
zotero_uri: zotero://select/library/items/6YV78XMN
published: '2013'
---

# Lysine-5 acetylation negatively regulates lactate dehydrogenase A and is decreased in pancreatic cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/6YV78XMN)
> - **PDF 附件**：[Zhao et al. - 2013 - Lysine-5 acetylation negatively regulates lactate dehydrogenase A and is decreased in pancreatic can.pdf](zotero://open-pdf/library/items/YM2AYBEJ)
> - **Citekey**：`@zhaoLysine5AcetylationNegatively2013`

---

## 1. 文献全景速览与核心科学贡献

本文由复旦大学雷群英（Qun-Ying Lei）、北卡罗来纳大学熊跃（Yue Xiong）与加州大学圣地亚哥分校管坤良（Kun-Liang Guan）团队联合发表于 *Cancer Cell*（2013 年 4 月 15 日，Vol. 23, Issue 4；共同第一作者为赵迪与邹绍武）。研究聚焦于肿瘤糖酵解末端关键限速/节点酶——[[乳酸脱氢酶A|LDH-A]]（又称 LDHM、LDH1、GSD11、PIG19），在传统 [[c-Myc|c-Myc]] 与 [[低氧诱导因子1α|HIF-1α]] 转录激活之外，首次揭示了一套精细的==翻译后修饰（PTM）双重负调控机制==，并将其完整落地到人[[胰腺导管腺癌|PDAC]]临床组织样本中。

> [!abstract] 一句话核心结论 ⭐
> [[乳酸脱氢酶A|LDH-A]] 在进化高度保守的 N 端第 5 位赖氨酸（**K5**）发生可逆乙酰化修饰，对酶体施加**“双重刹车”**：一是直接抑制其催化活性（下降 82%–85%），二是增强与分子伴侣 [[热休克同源蛋白70|HSC70]] 的结合并通过溶酶体受体 [[溶酶体相关膜蛋白2A|LAMP2A]] 介导[[分子伴侣介导的自噬|Chaperone-Mediated Autophagy (CMA)]]降解；在人胰腺癌中，去乙酰化酶 [[去乙酰化酶SIRT2|SIRT2]] 表达上调、解除 K5 乙酰化刹车，从而同步推高 LDH-A 蛋白丰度与比活力，驱动[[瓦博格效应|Warburg Effect]]及肿瘤早期起始。

**直觉类比（物理/工程视角）**：如果将肿瘤糖酵解比作一条高速运转的代谢流水线，[[乳酸脱氢酶A|LDH-A]] 就是流水线末端的“废料泄洪闸兼 $\text{NAD}^+$ 回收泵”。K5 乙酰化相当于同时给这台水泵装上了**“机械限速器（直接降活）”**与**“报废回收标签（招来 HSC70 拖进溶酶体销毁）”**；而在胰腺癌早期，高表达的 [[去乙酰化酶SIRT2|SIRT2]] 就像一把高频运转的“卸锁扳手”，不断拆掉这两个刹车，让水泵全速空转且永不报废，持续为癌细胞再生 $\text{NAD}^+$ 并向外倾倒乳酸。

### 1.1 LDH-A 催化反应与 SIRT2 去乙酰化的生化反应式

LDH 是由 M 亚基（*LDH-A* 编码）和 H 亚基（*LDH-B* 编码）组装而成的同源或异源四聚体，形成 5 种同工酶（$\text{M}_4, \text{M}_3\text{H}_1, \text{M}_2\text{H}_2, \text{M}_1\text{H}_3, \text{H}_4$）。其中 LDH-A（$\text{M}_4$）在动力学上优先催化丙酮酸向乳酸的正向还原，同时将糖酵解上游（GAPDH 步骤）消耗的 $\text{NADH}$ 重新氧化为 $\text{NAD}^+$，是维持高糖酵解通量的刚性瓶颈：

$$\text{Pyruvate} + \text{NADH} + \text{H}^+ \xrightleftharpoons[\text{LDH-B 优先}]{\text{LDH-A 优先}} \text{L-Lactate} + \text{NAD}^+$$

与之偶联，[[去乙酰化酶SIRT2|SIRT2]] 属于 III 类 $\text{NAD}^+$ 依赖性去乙酰化酶（Sirtuin 家族），其催化 LDH-A K5 去乙酰化的化学计量反应为 `[背景补充]`：

$$\text{LDH-A}^{\text{K5-Ac}} + \text{NAD}^+ \xrightarrow[\text{H187 催化核心}]{\text{SIRT2}} \text{LDH-A}^{\text{K5}} + \text{Nicotinamide (NAM)} + 2'\text{-}O\text{-Acetyl-ADP-ribose}$$

值得注意的是，反应产物之一正是烟酰胺（NAM），因此外源添加 NAM 可通过产物反馈/竞争机制强效抑制 SIRT 家族去乙酰化酶（Avalos et al., *Mol. Cell* 2005）。

### 1.2 全文因果证据链总览

```mermaid
flowchart LR
    A["正常/癌旁胰管细胞<br/>(低 SIRT2 表达)"] --> B["LDH-A K5 高乙酰化<br/>(~20% 内源稳态)"]
    B --> C1["刹车①: 催化活性抑制<br/>(K5Q 余 18% / 重组 K5Ac 余 ~15%)"]
    B --> C2["刹车②: N端疏水性增强<br/>(HSC70 395-533 aa 识别)"]
    C2 --> D["LAMP2A 受体转运<br/>(CMA 溶酶体降解)"]
    C1 --> E["低乳酸/丙酮酸比<br/>抑制增殖与迁移"]
    D --> E

    F["胰腺癌细胞 PDAC<br/>(高 SIRT2 / 非 c-Myc 驱动)"] --> G["SIRT2 去乙酰化 K5<br/>(H187 活性必需)"]
    G --> H["解除双重刹车<br/>(蛋白 ↑1.73× · 比活 ↑63%)"]
    H --> I["糖酵解加速 + NAD+ 再生<br/>(Lac/Pyr 比值翻倍)"]
    I --> J["驱动增殖、迁移、成瘤<br/>与胰腺癌早期起始"]
```

![zhao2013_illust1_dual_brake_mechanism](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_illust1_dual_brake_mechanism.webp)

> [!tip] 原理插图导读：双重刹车与 SIRT2 激活总览
> 该图左右对照呈现了正常/癌旁胰腺细胞（左侧）与人胰腺导管腺癌细胞（右侧）中 LDH-A K5 乙酰化稳态的截然反转。阅读时重点抓住两个数量级落差：第一，K5 乙酰化使单个酶分子的催化效率直降 82%–85%，同时通过 HSC70–LAMP2A 缩短其胞内驻留量，形成**“比活 × 丰度”的乘数级压制**；第二，胰腺癌中 SIRT2 上调将这两个乘数同时翻正，无需依赖经典 c-Myc 转录上调即可实现 LDH-A 功能爆发。

---

## 2. 实验体系与关键方法学参数精要（零幻觉核验）

| 实验模块 | 原文精确实验参数与体系 | 关键质控与方法学意义 |
| :--- | :--- | :--- |
| **LDH-A 体外酶活测定** | Flag-LDH-A 免疫沉淀后以 **250 µg/mL Flag 肽**洗脱；反应缓冲液：**0.2 M Tris-HCl (pH 7.3)**、**30 mM 丙酮酸**、**6.6 mM NADH**；用 **HITACHI F-4600** 荧光分光光度计监测 **340 nm** 吸光度变化（NADH 氧化速率），并按蛋白量归一化。 | 直接量化“单位蛋白比活力”，将催化活性变化与蛋白丰度变化严格解耦。 |
| **去乙酰化酶抑制剂处理** | **TSA**（HDAC I/II 抑制剂，Fig 1A 为 16 h）+ **NAM**（SIRT 家族抑制剂，Fig 1A 为 4/6/8 h）；细胞系含 HEK293T、HeLa。具体药物摩尔浓度主文未写明（*原文未报告，见补充材料*）。 | 单独 NAM（非 TSA）即可升高 K5Ac（Fig S2），将去乙酰化酶精准锁定至 SIRT 家族。 |
| **遗传密码子扩展制备 100% K5Ac-LDHA** | *E. coli* 三质粒系统（Neumann et al., 2008/2009）：*Methanosarcina barkeri* $\text{AcKRS/tRNA}_{\text{CUA}}$ 正交对 + **pTEV-8**（pET-21b 骨架，C 端 $\text{His}_6$，K5 由 **AAG 突变为 TAG**）；LB 含三抗（Spec **50 µg/mL**、Kan **50 µg/mL**、Amp **150 µg/mL**）；$\text{OD}_{600}=0.6$ 时以 **0.5 mM IPTG** + **2 mM $N^\varepsilon$-acetyllysine** + **20 mM NAM** 诱导。 | ⭐ 规避 K→Q/R 点突变的结构伪影，获得化学计量比近 100% 的真实 K5Ac 重组蛋白，是酶活抑制与 HSC70 直接结合的生化金标准。 |
| **等电聚焦（IEF）定量** | HEK293T 裂解液在 **pH 10 → 3** 梯度下等电聚焦，以 $\alpha$-LDH-A、$\alpha$-K5Ac、$\alpha$-$\beta$-actin（pI ~5.3）显影；LDH-A 主斑点 Spot 0 的 pI 约 **8.78**。 | 利用赖氨酸乙酰化消除 +1 正电荷导致的等电点酸移，半定量估算内源 K5 乙酰化比例约为 **20%**。 |
| **裸鼠异种移植瘤模型** | 稳定敲低内源 LDH-A 并回补 shRNA 抗性 WT 或 K5Q 的 **BxPC-3** 胰腺癌细胞；每侧皮下注射 **$7.5 \times 10^6$ 细胞**（PBS 重悬），共 **14 只裸鼠**（上海斯莱克 SLAC），自身左右对照（**左侧 WT，右侧 K5Q**），**7 周**后处死称瘤重，配对 *t* 检验。 | 同鼠左右腋窝自身配对设计极大消除个体间代谢与免疫微环境波动，统计效能极高（$p = 0.0013$）。 |
| **人 PDAC 临床样本与 IHC 定量** | 上海市第十人民医院（同济大学附属）收集原发胰腺癌总计 **127 例**（含 **65 对**癌/癌旁）；其中 **19 对**行 WB，**108 例肿瘤 vs 51 例正常胰管**（含 **46 对**配对及 **39 对**三指标全检）行石蜡 IHC；病理医师盲法选取每例 **5 个胰管区域（173 µm²）**，用 **Motic Images Advanced v3.2** 计算阳性面积/总面积评分。 | 样本量扎实，且明确区分了“绝对 K5Ac 信号”与“K5Ac/Total LDH-A 相对乙酰化比例”，避免因总蛋白升高造成的信号假象。 |
| **未报告关键参数清单** | ① 催化 K5 乙酰化的上游乙酰转移酶（KAT/HAT）：**原文未报告**；② K5Ac 对 LDH-A 的米氏动力学常数 $K_m$（丙酮酸/NADH）与 $k_{\text{cat}}$：**原文未报告**；③ K5R 突变体在 BxPC-3 增殖、迁移及裸鼠成瘤中的表型：**原文未报告**；④ 胰腺上皮内瘤变（PanIN-1/2/3）癌前病变分级数据：**原文未报告**（原文采用临床 TNM Stage 0/IA/IB/IIA/IIB/III/IV 分期）。 | 严守“原文未报告”边界，杜绝任何跨文献臆测与外推。 |

---

## 3. 逐图逐 Panel 深度精讲

### 3.1 Figure 1：K5 是 LDH-A 的主要乙酰化位点且直接抑制其酶活性

![zhao2013_fig1](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig1.webp)

1. **Panel A（泛乙酰化确认与动态累积）**：在 HEK293T 细胞中过表达 Flag-LDH-A，联用 TSA（16 h）与 NAM（4、6、8 h）处理后，IP 免疫印迹显示泛乙酰化（$\alpha$-Ac）相对强度呈时间依赖性递增（**1.0 → 2.5 → 3.2 → 3.5 倍**），证明 LDH-A 在哺乳动物细胞中受去乙酰化酶动态调控。
2. **Panel B（8 个候选位点筛选与 K5 主位点锁定）**：基于质谱鉴定的 8 个候选乙酰化赖氨酸位点（Choudhary et al., *Science* 2009；Fig S1A），逐一突变为 Q 后发现仅 **K5** 与 **K318** 显著降低总乙酰化（Fig S1B）。进一步将 K5 突变为 R（K5R）或 Q（K5Q），使 LDH-A 总乙酰化分别骤降至 **0.31** 和 **0.28**（==降幅约 70%==），而 K318R 无此效应（data not shown），确立进化高度保守（从秀丽隐杆线虫 *C. elegans* 至哺乳动物，Fig S1C）的 **K5** 为主导乙酰化位点。
3. **Panel C–E（位点特异性 $\alpha$-K5Ac 抗体构建与内源验证）**：自制抗 K5 乙酰化多克隆抗体 $\alpha$-K5Ac 仅识别乙酰化 K5 多肽（Fig S1D）、强识别 WT 而极弱识别 K5R（Panel C）；内源信号可被 sh*LDH-A* 敲低削弱并被抗原肽完全封闭（Panel D）；NAM+TSA 处理使内源 K5Ac/LDH-A 比值飙升至约 **4.5 倍**（Panel E）。
4. **Panel F（IEF 定量内源 K5Ac 比例） ⭐**：利用等电聚焦（pH 10→3）按电荷分离内源 LDH-A，得到 5 个斑点（Spot 0–4，主斑点 Spot 0 的 $\text{pI} \approx 8.78$，内参 $\beta$-actin $\text{pI} \approx 5.3$）。定量表显示：
   - 总 LDH-A 分布：Spot 0 占 **66%**，Spot 1–4 合计占 **34%**（分别为 13%、6%、1%、14%）；
   - K5Ac 信号分布：Spot 0 仅占 **6%**，Spot 4 占 **69%**，Spot 1–4 合计占 **94%**；
   - 据此作者保守估算**约 20% 的内源 LDH-A 处于 K5 乙酰化状态**，证明该修饰并非微量背景噪声，而是具有生理意义的显著组分。
5. **Panel G–H（突变体活性与药物脱敏实验）**：乙酰化模拟突变体 **$\text{LDH-A}^{\text{K5Q}}$ 仅保留 18% 的野生型活性**（骤降 82%），而去乙酰化模拟体 **$\text{LDH-A}^{\text{K5R}}$** 活性基本不变甚至略升（~1.08，Panel G）。NAM+TSA 处理使 WT 酶活下降 **>60%**（1.0 → ~0.38），却对 K5R（~0.83 vs ~0.92）和 K5Q（~0.13 vs ~0.10）均无显著影响（Panel H），证明去乙酰化酶抑制剂对 LDH-A 活性的压制==完全经由 K5 位点介导==。
6. **Panel I（遗传密码子扩展金标准验证） ⭐**：在 *E. coli* 中利用琥珀密码子抑制系统制备 100% 均一 K5 乙酰化重组蛋白（K5Ac-LDH-A）与未乙酰化对照（UnAc-LDH-A）。$\alpha$-K5Ac 仅识别 K5Ac-LDH-A，且其相对比活力从 1.0 骤降至约 **0.15（降幅 ~85%）**，与 K5Q 高度吻合，彻底排除点突变伪影。

![zhao2013_illust3_genetic_code_expansion_and_mutants](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_illust3_genetic_code_expansion_and_mutants.webp)

> [!tip] 原理插图导读：遗传密码子扩展与 K5Q/K5R 逻辑矩阵
> 本图将全篇最硬核的生化验证工具——*E. coli* 三质粒琥珀密码子抑制系统（左侧）与 WT/K5R/K5Q 三态突变体对照矩阵（右侧）并置。注意右下方“审稿级批判性洞察”：由于 Fig 5 人为拉齐了 WT 与 K5Q 的蛋白表达量，体内外肿瘤表型反映的是 K5Ac 催化抑制的**下限效应**，真实生理状态下叠加 CMA 降解后抑瘤幅度将更显著。

---

### 3.2 Figure 2：SIRT2 是特异性催化 LDH-A K5 去乙酰化并激活其活性的关键酶

![zhao2013_fig2](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig2.webp)

1. **Panel A（胞质 Sirtuin 筛选）**：由于单独 NAM（而非 TSA）即可显著升高 K5Ac（Fig S2），作者在 HEK293T 中分别共表达两种主要胞质定位的 Sirtuin——SIRT1 与 SIRT2。结果显示**仅 SIRT2（而非 SIRT1）**显著降低 Flag-LDH-A 乙酰化水平。
2. **Panel B–C（SIRT2 双向增益/缺失功能验证）**：
   - 过表达 HA-SIRT2 显著降低 K5Ac 并使 LDH-A 催化活性提升 **63%**（1.0 → 1.63，Panel B）；
   - si*SIRT2* 敲低内源 SIRT2 则显著升高 K5Ac 并使 LDH-A 活性下降 **38%**（1.0 → 0.62，Panel C）。
3. **Panel D（K5 位点依赖性验证）**：共表达 HA-SIRT2 可使 $\text{LDH-A}^{\text{WT}}$ 活性显著上升（1.0 → ~1.35），但对 $\text{LDH-A}^{\text{K5R}}$（~1.05 vs ~0.97）和 $\text{LDH-A}^{\text{K5Q}}$（~0.25 vs ~0.25）均无显著激活作用，证明 SIRT2 激活 LDH-A 的靶点专一为 K5。
4. **Panel E（SIRT2 催化活性必需性验证） ⭐**：在 *Sirt2* 基因敲除小鼠胚胎成纤维细胞（*Sirt2* KO MEFs）中回补野生型 SIRT2，可大幅降低 Flag-LDH-A K5Ac 并将酶活由 ~0.40 提升至 ~0.84（翻倍以上）；而回补去乙酰化酶失活突变体 **$\text{SIRT2}^{\text{H187Y}}$** 则几乎无法降低 K5Ac 且激活效应大为削弱（~0.59），证明 SIRT2 必须依赖其催化活性而非支架结合来激活 LDH-A。

---

### 3.3 Figure 3：K5 乙酰化在转录后水平下调 LDH-A 蛋白丰度（含小鼠肝脏体内验证）

![zhao2013_fig3](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig3.webp)

1. **Panel A（抑制去乙酰化诱导内源蛋白时间依赖性下降）**：在 HEK293T 与 HeLa 细胞中，TSA+NAM 处理 2、4、6、8 h 后内源 LDH-A 蛋白持续下降（Fig S3A）；而 qRT-PCR 证实 *LDH-A* mRNA 水平几乎不受影响（Fig S3B），锁定调控发生在==转录后蛋白稳定性层面==。
2. **Panel B–C（SIRT2 双向调控内源 LDH-A 蛋白稳态）**：在 HEK293T（及胰腺癌细胞系，Fig S3C）中过表达 HA-SIRT2 使相对乙酰化比值（K5Ac/LDH-A）由 1.0 降至 **0.38**，同时总 LDH-A/$\beta$-actin 比值上升至 **1.73 倍**（Panel B）；反之，si*SIRT2* 敲低升高 K5Ac 并明显压低内源 LDH-A 蛋白水平（Panel C）。
3. **Panel D（K5R 抵抗乙酰化诱导的降解）**：在稳转 HEK293T 细胞系中，NAM+TSA 显著降低 Flag-$\text{LDH-A}^{\text{WT}}$ 蛋白量，但对无法乙酰化的 **Flag-$\text{LDH-A}^{\text{K5R}}$** 毫无影响，确立 K5 乙酰化是触发蛋白失稳的直接信号。
4. **Panel E（*Sirt2* KO MEFs 内源 Ldh-A 挽救）**：仅回补 WT SIRT2（而非 H187Y 失活突变体）可降低相对 K5Ac 并显著恢复内源 Ldh-A 蛋白丰度。
5. **Panel F（小鼠肝脏体内功能验证） ⭐**：经尾静脉向小鼠注射靶向小鼠 *Sirt2* 的 siRNA 寡核苷酸，高效敲低肝脏 Sirt2 后，小鼠肝脏总 Ldh 酶活骤降约 **66%**（1.0 → ~0.34），同步伴随内源 Ldh-A 蛋白显著减少与相对 K5Ac 升高，在整体动物水平坐实 SIRT2–K5Ac–LDH-A 调控轴。

---

### 3.4 Figure 4：K5 乙酰化通过 HSC70–LAMP2A 轴驱动分子伴侣介导的自噬（CMA）降解

![zhao2013_fig4](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig4.webp)

本图是全文机制最精妙的“破案”章节。首先，放线菌酮（CHX）追迹证实 HeLa 细胞中 LDH-A 半衰期 **> 8 h**（Fig S4A），属于典型的长寿命胞质蛋白。

```mermaid
flowchart TD
    Q["LDH-A 蛋白半衰期 > 8 h<br/>NAM+TSA 诱导转录后降解"] --> T1{"检验①: UPS 途径?<br/>MG132 (4-10 h)"}
    T1 -- "LDH-A 无变化<br/>(阳性对照 PEPCK 蓄积)" --> X1["排除泛素-蛋白酶体"]
    T1 --> T2{"检验②: 巨自噬途径?<br/>GFP-LC3 & Atg5 KO MEF"}
    T2 -- "与 LC3 不共定位<br/>Atg5 KO 蛋白不变" --> X2["排除巨自噬"]
    T2 --> T3{"检验③: 溶酶体 & CMA?<br/>Leupeptin / 血清饥饿 / shLAMP2A"}
    T3 -- "Leupeptin 48 h 蓄积 2.1x<br/>饥饿降解被 shLAMP2A 阻断" --> V1["确证 CMA 溶酶体降解"]
    V1 --> V2["分子机制实锤:<br/>K5Ac-LDHA 结合 HSC70(395-533)<br/>体外纯化大鼠肝溶酶体直接摄取"]
```

| 降解途径 | 代表性药物 / 遗传扰动 | 本研究观测结果 | 结论 |
| :--- | :--- | :--- | :--- |
| **[[泛素-蛋白酶体系统|UPS]]** | MG132（4、6、8、10 h，HeLa） | LDH-A 水平无变化；阳性对照 **PEPCK**（UBR5 底物）显著蓄积（Fig 4A） | **排除** |
| **巨自噬（Macroautophagy）** | GFP-LC3 共定位；*Atg5* KO MEF | LDH-A 与 GFP-LC3 定位截然不同（Fig S4D）；*Atg5* WT 与 KO MEF 中 LDH-A 水平相当（Fig S4E） | **排除** |
| **[[分子伴侣介导的自噬|CMA]]** | Leupeptin（48 h）；血清饥饿（12–48 h）；sh*LAMP2A*；体外大鼠肝溶酶体摄取 | Leupeptin 使总 LDH-A 蓄积 **~2.1 倍**且富集 K5Ac（Fig 4B），并与 LAMP1 共定位（Fig S4C）；饥饿致进行性降解（Fig 4C）；**sh*LAMP2A*** 使基础 LDH-A 蓄积（Fig 4D）并完全阻断饥饿（Fig 4E）及 NAM+TSA（Fig 4F）诱导的降解 | **⭐ 确证主通路** |

逐 Panel 拆解关键分子证据（Panel G–J）：
- **Panel G（体外直接互作铁证） ⭐**：使用 *E. coli* 纯化的 100% K5Ac-LDH-A-His 与 UnAc-LDH-A-His，与重组 **GST-HSC70 C 端底物结合域（395–533 aa）**行 GST Pull-down。结果显示 HSC70(395–533) **专一性地拉下 K5Ac-LDH-A**，几乎不结合未乙酰化 LDH-A（全长内源 HSC70 亦然，Fig S4F；K5Q 同样显著强于 WT，Fig S4G）。
- **Panel H–I（细胞内源/外源互作验证）**：在 HEK293T 中，TSA+NAM 处理显著增强外源 Flag-LDH-A 与 HA-HSC70（Panel H）以及**内源 LDH-A 与内源 HSC70**（Panel I）的共免疫沉淀结合。
- **Panel J（体外纯化大鼠肝溶酶体摄取实验） ⭐**：将未处理或 TSA+NAM 处理的 293T 细胞中免疫纯化的 Flag-LDH-A 与大鼠肝脏分离的完整溶酶体体外共孵育。未加蛋白酶抑制剂时仅见少量表面结合态；加入溶酶体蛋白酶抑制剂后腔内降解受阻、LDH-A 信号显著增强（证明其真正发生了**跨膜摄取**）；而 **TSA+NAM 高乙酰化组**的溶酶体结合与摄取量达到峰值，完成 CMA 降解闭环的终极实锤。

**结构生物化学洞见（Discussion 亮点）**：根据人 LDH 晶体结构（Read et al., *Proteins* 2001），K5 位于与催化活性口袋空间分离的 **N 端 $\alpha$-螺旋**表面。分子伴侣通常识别暴露疏水表面的未折叠/部分去折叠肽段；赖氨酸乙酰化中和了 $\varepsilon$-氨基的正电荷，==提高了 N 端 K5 螺旋的表面疏水性==，从而如同“伪装成未折叠疏水斑块”一样高效招募 HSC70 底物结合域。

![zhao2013_illust2_cma_vs_ups_macroautophagy](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_illust2_cma_vs_ups_macroautophagy.webp)

> [!tip] 原理插图导读：降解通路三重排除与 CMA 五步闭环
> 左侧以排除法卡片呈现为何必须同时检验 MG132（加 PEPCK 阳性对照）与 *Atg5* KO（排除巨自噬），右侧按时间顺序拆解 K5Ac 触发 CMA 的 5 个分子步骤。特别留意步骤 5 中“无蛋白酶抑制剂 vs 加蛋白酶抑制剂”的精妙对照设计——这是区分“蛋白仅黏附在溶酶体表面”还是“真正跨过 LAMP2A 通道进入溶酶体腔被降解”的经典 CMA 鉴定准则。

---

### 3.5 Figure 5：K5 乙酰化模拟体（K5Q）削弱乳酸生成、肿瘤细胞增殖迁移及体内成瘤

![zhao2013_fig5](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig5.webp)

1. **Panel A（BxPC-3 等量回补模型构建）**：在人胰腺癌细胞系 BxPC-3 中稳定敲低内源 *LDH-A*，并回补 shRNA 抗性的 $\text{LDH-A}^{\text{WT}}$ 或 $\text{LDH-A}^{\text{K5Q}}$，通过 Western blot 确认二者回补蛋白丰度与内源水平相当（PMKO 为空载体对照）。
2. **Panel B（细胞增殖曲线）**：每 48 h 计数至 Day 10：敲低内源 *LDH-A* 使细胞数由 PMKO 组的 ~8.6×10⁵ 暴跌至 ~1.5×10⁵；回补 WT 可大幅挽救增殖（Day 10 达 ~5.4×10⁵），而 **K5Q 回补组挽救能力严重受损**（Day 10 仅 ~2.8×10⁵；293 细胞中趋势一致，Fig S5A）。
3. **Panel C（划痕愈合迁移实验）**：在 0 h、16 h、24 h 监测划痕宽度（图内标尺为 200 µm；注：原文图注误印为 “200 mm”，以图内实际标尺 200 µm 为准）。sh*LDH-A* 显著抑制 BxPC-3（及 293/293T，Fig S5B–C）迁移；WT 恢复迁移而 **K5Q 无法恢复**。进一步补充外源乳酸可直接促进 BxPC-3 迁移（Fig S5D），证实 K5Ac 通过削减乳酸产出抑制肿瘤迁移。
4. **Panel D（胞内外乳酸/丙酮酸比值） ⭐**：BioVision 试剂盒定量显示，与 WT 回补组（1.0）相比，K5Q 组**胞内乳酸/丙酮酸比值降至 ~0.47，胞外比值降至 ~0.56**（==近乎减半==），直接将酶学活性受损与细胞代谢表型挂钩。
5. **Panel E–F（裸鼠皮下异种移植瘤实验） ⭐**：14 只裸鼠自身左右对照接种（左 WT，右 K5Q，每侧 $7.5 \times 10^6$ 细胞），7 周后剥离称重：WT 组平均瘤重约 **10.6 mg**，而 K5Q 组显著缩减至约 **3.6 mg**（配对 *t* 检验 **$p = 0.0013^{**}$**），在体证实 K5 乙酰化显著遏制胰腺癌生长。

---

### 3.6 Figure 6：人胰腺癌（PDAC）临床组织中 K5Ac 显著下调且与 SIRT2 呈镜像负相关

![zhao2013_fig6](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig6.webp)

胰腺导管腺癌（PDAC）是全球第四大癌症致死原因，确诊后 5 年生存率不足 5%。作者对 127 例原发胰腺癌临床标本开展了 WB 与石蜡 IHC 双重定量：

| 临床检测队列与指标 | 肿瘤组（Tumor） | 正常/癌旁组（Normal/Adj） | 变化倍数与方向 | 统计学显著性 |
| :--- | :--- | :--- | :--- | :--- |
| **19 对冰冻组织 WB（Fig 6A & S6A–B）** | 8/19 对显著高 LDH-A + 低 K5Ac/Total + 高 SIRT2（6 对定量） | 自身配对癌旁组织 | Total LDH-A 显著↑；K5Ac/Total 显著↓；**c-Myc 无上调且无正相关** | Total $p < 0.0001$；K5Ac/Total $p = 0.0031$ |
| **大样本 IHC：总 LDH-A（Fig 6C）** | $10.00 \pm 0.46$（$n=108$） | $3.85 \pm 0.47$（$n=51$） | **↑ 2.60 倍** | $t$ 检验 $p < 0.0001$ |
| **大样本 IHC：绝对 K5Ac（Fig 6C）** | $12.11 \pm 0.49$（$n=108$） | $16.99 \pm 0.72$（$n=51$） | **↓ 28.7%** | $t$ 检验 $p < 0.0001$ |
| **大样本 IHC：K5Ac / 总 LDH-A（Fig 6C） ⭐** | $1.98 \pm 0.34$（$n=108$） | $9.54 \pm 1.43$（$n=51$） | **↓ 4.82 倍** | $t$ 检验 $p < 0.0001$ |
| **大样本 IHC：SIRT2（Fig 6D）** | $14.85 \pm 0.78$（$n=99$） | $10.09 \pm 0.78$（$n=59$） | **↑ 1.47 倍** | $t$ 检验 $p < 0.0001$ |
| **三指标同步配对 IHC（Fig 6E，37/39 高 LDH-A 对） ⭐** | Total $10.52 \pm 0.64$ / K5Ac $12.96 \pm 0.70$ / 比值 $1.64 \pm 0.28$ / SIRT2 $13.75 \pm 1.04$ | Total $4.09 \pm 0.40$ / K5Ac $16.30 \pm 0.52$ / 比值 $7.23 \pm 1.32$ / SIRT2 $8.42 \pm 0.84$ | Total **↑2.57×**；比值 **↓4.41×**；SIRT2 **↑1.63×** | 配对 $t$ 检验全部 **$p < 0.0001$** |

**临床分期动态演化与“胰腺癌起始标志物”假说（Fig S6F–H）**：
按 TNM 分期（Stage 0/IA/IB/IIA/IIB/III/IV）对 108 例肿瘤分层分析显示：总 LDH-A 在全部分期均显著高于正常胰管，但各期别之间无显著差异（Fig S6F–G）；而 **K5Ac-LDH-A** 在所有分期均显著低于正常组织，且在早期呈现明显的阶梯式递减——**Stage IA → Stage IB（$p = 0.009$）→ Stage IIA（与 IA 相比 $p = 0.0068$）**，而在 **Stage IIA、IIB、III、IV 之间不再进一步下降**（Fig S6H）。需要严谨指出，**原文未报告 PanIN（胰腺上皮内瘤变）癌前病变分级样本**，上述分期曲线提示 K5 去乙酰化是==胰腺癌早期起始（Initiation）的驱动事件与潜在生物标志物==，而非晚期侵袭转移的推手。

```mermaid
flowchart LR
    N["正常胰管<br/>高 K5Ac · 低 LDH-A"] --> IA["Stage IA (<2 cm)<br/>LDH-A 跃升 · K5Ac 骤降"]
    IA -- "进行性下降<br/>p = 0.009" --> IB["Stage IB (>2 cm)<br/>K5Ac 进一步降低"]
    IB -- "较 IA 显著下降<br/>p = 0.0068" --> IIA["Stage IIA (无淋巴结转移)<br/>K5Ac 触底"]
    IIA -- "进入平台期<br/>无显著差异" --> ADV["Stage IIB / III / IV<br/>(淋巴结/大血管/远处转移)"]
```

![zhao2013_illust4_pdac_clinical_translation](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_illust4_pdac_clinical_translation.webp)

> [!tip] 原理插图导读：PDAC 临床组织芯片定量图谱与分期演化
> 左侧以大样本卡片与 37/39 配对柱状图同步展示总 LDH-A、绝对 K5Ac、K5Ac/Total 比值与 SIRT2 的镜像联动（均 $p<0.0001$）；右侧清晰勾勒出“早期窗口进行性去乙酰化 → 中晚期进入平台期”的分期动力学特征，并在底部明确辨析了 SIRT2 在人胰腺癌（促癌）与 *Sirt2* KO 小鼠肝癌（抑癌）中的语境依赖性双重身份。

---

### 3.7 Figure 7：作者原始工作模型

![zhao2013_fig7](../attachments/Zotero/zhaoLysine5AcetylationNegatively2013/zhao2013_fig7.webp)

作者在 Figure 7 中将全文高度凝练为左右双细胞模型：左侧癌旁细胞中丙酮酸主要进入线粒体氧化磷酸化，LDH-A 保持 K5 乙酰化低活性态并经 HSC70–LAMP2A 进入溶酶体降解；右侧胰腺癌细胞中 SIRT2 上调解除 K5 乙酰化，使高活 LDH-A 大量蓄积、加速丙酮酸→乳酸转化与 $\text{NAD}^+$ 再生，驱动细胞增殖与迁移。

---

## 4. 学术深度评析、局限性与延伸思考

1. **打破“转录中心论”的代谢调控范式**：长期以来，肿瘤 LDH-A 上调被默认归因于 [[c-Myc|c-Myc]] 或 [[低氧诱导因子1α|HIF-1α]] 的转录激活。本文在 19 对临床 PDAC 组织中发现 **c-Myc 蛋白既未升高也与 LDH-A 丰度无正相关**（Fig 6A, S6B），以实证说明翻译后乙酰化–CMA 降解逃逸是胰腺癌高表达 LDH-A 的核心独立驱动力。
2. **PTM 精准分流蛋白降解途径的里程碑**：同为复旦/UCSD 团队，此前在 *Mol. Cell*（Jiang et al., 2011）发现乙酰化招募 E3 连接酶 UBR5 经 **UPS** 降解糖异生酶 PEPCK1；而本文在 *Cancer Cell* 证明乙酰化招募 HSC70 经 **CMA 溶酶体**降解长寿命糖酵解酶 LDH-A。两篇姊妹篇共同确立了“赖氨酸乙酰化是代谢酶降解分流的万能分子开关”这一领域基石。
3. **SIRT2 的语境依赖性（Context-dependent）悖论**：Kim et al.（*Cancer Cell* 2011）报道 *Sirt2* 敲除小鼠因 APC/C 失调和基因组不稳定自发形成肝癌等肿瘤（抑癌角色），而本研究在人 PDAC 中观察到 SIRT2 上调并与 LDH-A 强正相关（促癌角色）。作者在 Discussion 中精准指出关键差异在于**遗传干预时间窗与组织语境**：胚胎期全身敲除诱发基因组不稳致癌，而体细胞肿瘤起始阶段过表达 SIRT2 则通过激活糖酵解赋能生长。这提示未来靶向 SIRT2 抑制剂治疗 PDAC 必须严格限定肿瘤类型与分子分型（高 SIRT2 / 低 K5Ac / 高 LDH-A 亚群）。
4. **本研究遗留的关键科学问题（可供后续课题切入）**：
   - **上游“书写器（Writer）”缺失**：催化 LDH-A K5 乙酰化的乙酰转移酶（KAT）在本文中尚未鉴定（*原文未报告*），后续研究若能找到特异性 KAT 激活剂，有望与 SIRT2 抑制剂联用实现双重增敏；
   - **结构机制待解析**：K5 位于 N 端 $\alpha$-螺旋，远离催化中心，其乙酰化究竟是通过扰动四聚体亚基间 N 端臂（N-terminal arm）的构象协同性抑制催化活性，还是改变了底物/辅酶结合亲和力，仍需 K5Ac-LDHA 晶体/电镜结构及稳态动力学测定进一步揭示；
   - **治疗窗口与临床转化**：在缺乏 PanIN 癌前病变队列及生存预后（OS/PFS）随访数据的前提下，K5Ac/Total LDH-A 比值能否真正用于胰腺癌早筛或伴随诊断，尚待多中心前瞻性队列验证。

---

## 5. 高阶自测题（点击折叠展开深度解析）

### Q1. 为什么作者在已经完成 K5Q/K5R 点突变实验（Fig 1G–H）后，仍坚持花费极大精力在 *E. coli* 中构建三质粒遗传密码子扩展系统（Fig 1I, 4G）？且诱导时为何必须额外加入 20 mM NAM？

> [!success]- 点击展开参考答案与深度解析
> 1. **规避点突变结构伪影**：将赖氨酸（K）突变为谷氨酰胺（Q）仅在“中和正电荷”层面粗略模拟乙酰赖氨酸，但 Q 的侧链长度比 $N^\varepsilon$-乙酰赖氨酸短得多，且空间构象与氢键几何结构迥异。若仅靠 K5Q 活性下降 82% 或结合 HSC70 增强，审稿人完全可以质疑这是“氨基酸替换破坏 N 端螺旋折叠”导致的非特异性失活或暴露疏水核。通过 *M. barkeri* $\text{AcKRS/tRNA}_{\text{CUA}}$ 系统直接共翻译掺入真实 $N^\varepsilon$-acetyllysine，制备 100% 均一 K5Ac-LDH-A，同时证实其酶活骤降 ~85%（Fig 1I）且专一结合 GST-HSC70(395–533)（Fig 4G），构成了不可辩驳的化学因果金标准。
> 2. **20 mM NAM 的作用**：大肠杆菌内源表达细菌 Sirtuin 同源去乙酰化酶（CobB）`[背景补充]`，会擦除重组蛋白上新掺入的乙酰基；在 IPTG 诱导时同步加入 20 mM NAM 可抑制细菌内源去乙酰化活性，保证纯化产物的 K5 乙酰化化学计量比接近 100%。

### Q2. 在 Fig 4J 的体外纯化大鼠肝溶酶体实验中，为何必须设置“加/不加溶酶体蛋白酶抑制剂”的对照？如果只看“不加抑制剂”的泳道，会漏掉什么关键信息？

> [!success]- 点击展开参考答案与深度解析
> 在 CMA 体外溶酶体重构实验中，洗脱后与溶酶体共沉淀的底物信号包含两部分：**① 黏附于溶酶体膜外表面（与 LAMP2A 结合但尚未转运）的蛋白**；**② 已经跨膜转运入溶酶体腔内的蛋白**。
> - 当**不加蛋白酶抑制剂**时，凡是成功跨膜进入溶酶体腔内的 LDH-A 都会被腔内酸性蛋白酶迅速水解，因此 WB 只能检测到“表面结合态”（Fig 4J Lane 2，信号较弱）。
> - 当**加入溶酶体蛋白酶抑制剂**时，腔内水解被阻断，所有跨膜摄取进入腔内的 LDH-A 均得以保留，WB 信号显著增强（Lane 3 vs Lane 2），而 TSA+NAM 预处理的高乙酰化组信号最强（Lane 4）。两者的差值直接定量证明了 K5 乙酰化不仅促进结合，更真正驱动了**跨膜摄取（Uptake）与腔内降解**。

### Q3. 在 Fig 5 的 BxPC-3 细胞回补与裸鼠异种移植瘤实验中，作者刻意将 $\text{LDH-A}^{\text{WT}}$ 与 $\text{LDH-A}^{\text{K5Q}}$ 的蛋白表达量调至一致（Fig 5A）。这一设计在机制解析上意味着什么？

> [!success]- 点击展开参考答案与深度解析
> 本文揭示 K5 乙酰化具有“双重刹车”：一是降低比活力（刹车①），二是促进 CMA 降解降低蛋白丰度（刹车②）。在 Fig 5A 中，作者通过筛选使 K5Q 与 WT 在 BxPC-3 中达到与内源相当的**等量稳态表达**，相当于人为“关掉”了蛋白丰度差异的贡献。因此，Fig 5B–F 中 K5Q 导致的细胞增殖受抑、划痕迁移减慢、胞内外乳酸/丙酮酸比近乎减半（0.47/0.56）以及裸鼠瘤重暴跌（~10.6 mg vs ~3.6 mg, $p=0.0013$），**纯粹量化了“刹车①（催化活性抑制）”的独立表型效应**。在真实生理/病理环境中，K5 乙酰化还会叠加 CMA 降解使总酶量大幅缩水，其综合抑瘤效力只会比 Fig 5 所测得的更强。

### Q4. 为什么作者依据 Fig 6 与 Fig S6 的临床组织芯片数据，主张 LDH-A K5 乙酰化下调是“胰腺癌起始（Initiation）标志物”而非“晚期进展标志物”？原文是否提供了 PanIN 癌前病变数据？

> [!success]- 点击展开参考答案与深度解析
> 1. **分期动力学依据**：在 108 例按临床 TNM 五分期分层的 PDAC 样本中，总 LDH-A 在所有分期均显著升高但期别间无差异；而 K5Ac-LDH-A 在早期阶段呈现显著的**进行性递减**——从正常胰管骤降至 Stage IA，继而从 **IA → IB（$p=0.009$）**、**IA → IIA（$p=0.0068$）** 持续下降，但在 **Stage IIA、IIB、III、IV 之间完全进入平台期，无进一步下降**。这说明 K5 去乙酰化在肿瘤发生与早期扩张阶段即已完成“开关切换”，而非驱动晚期大血管侵犯或远处转移。
> 2. **严谨核验**：**原文未报告 PanIN（胰腺上皮内瘤变）癌前病变分级数据**，其“早期起始”推论严格建立在临床 TNM 分期（Stage IA→IB→IIA 对比 IIA–IV）的统计特征之上。

### Q5. 如何调和“本研究发现 SIRT2 在人 PDAC 中高表达并发挥促癌作用”与“Kim et al. (2011) 报道 *Sirt2* KO 小鼠自发肝癌提示 SIRT2 为抑癌基因”之间的表面矛盾？

> [!success]- 点击展开参考答案与深度解析
> 这体现了代谢表观遗传调控酶（如 SIRT1、SIRT2）典型的**语境依赖性（Context-dependent）双重极性**：
> - 在 *Sirt2* 全身基因敲除小鼠模型中，SIRT2 自胚胎发育伊始即完全缺失，导致有丝分裂期 APC/C 复合体失调与严重基因组不稳定，从而在肝脏等组织诱发肿瘤（抑癌表型）；
> - 而在人胰腺导管腺癌中，SIRT2 并非缺失，而是在肿瘤起始阶段显著上调（IHC 14.85 vs 10.09, $p<0.0001$），通过去乙酰化激活并稳定 LDH-A 满足癌细胞对高糖酵解与 $\text{NAD}^+$ 再生的渴求（促癌表型）。
> 因此，SIRT2 究竟是“刹车”还是“油门”，取决于**组织微环境、主导底物谱（APC/C vs LDH-A）以及肿瘤演进的时间窗口**。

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
