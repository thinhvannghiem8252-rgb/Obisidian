---
title: Acetylation targets the M2 isoform of pyruvate kinase for degradation through chaperone-mediated autophagy and promotes tumor growth
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/糖酵解
- 蛋白质修饰/赖氨酸乙酰化
- 蛋白降解/CMA
- 文献精读/MolecularCell
authors:
- Lei Lv
- Dong Li
- Di Zhao
- Ruiting Lin
- Yajing Chu
- Heng Zhang
- Zhengyu Zha
- Ying Liu
- Zi Li
- Yanping Xu
- Gang Wang
- Yiran Huang
- Yue Xiong
- Kun-Liang Guan
- Qun-Ying Lei
journal: Molecular cell
year: 2011
doi: 10.1016/j.molcel.2011.04.025
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: lvAcetylationTargetsM22011
zotero-key: VL42LRMR
zotero_uri: zotero://select/library/items/VL42LRMR
published: '2011'
---

# Acetylation targets the M2 isoform of pyruvate kinase for degradation through chaperone-mediated autophagy and promotes tumor growth

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/VL42LRMR)
> - **PDF 附件**：[Lv et al. - 2011 - Acetylation targets the M2 isoform of pyruvate kinase for degradation through chaperone-mediated aut.pdf](zotero://open-pdf/library/items/9TNL36GK)
> - **Citekey**：`@lvAcetylationTargetsM22011`

---

> [!abstract] 一句话核心结论（TL;DR）
> 在高糖（25 mM）营养充裕条件下，乙酰转移酶 [[p300/CBP相关因子|PCAF]]（KAT2B）催化 [[丙酮酸激酶M2型|PKM2]] 保守位点 **K305 乙酰化**，对 PKM2 施加⭐**“双重刹车”**：一方面直接降低其对底物 [[磷酸烯醇式丙酮酸|PEP]] 的亲和力使催化活性骤降（K305Q 模拟突变降活 **95%**），另一方面增强 PKM2 经由 `393QLFEE398` 基序与 [[热休克同源蛋白70|HSC70]] 的结合，驱动其通过 [[溶酶体相关膜蛋白2A|LAMP2A]] 发生 ==分子伴侣介导的自噬（CMA）溶酶体降解==；由此形成的糖酵解末端“水坝效应”蓄积上游代谢中间产物与 [[烟酰胺腺嘌呤二核苷酸磷酸|NADPH]]，显著促进肿瘤细胞增殖与裸鼠移植瘤生长。

---

## 一、研究背景、文献元数据与核心科学问题

### 1.1 文献基本信息与领域坐标

本论文由复旦大学生物医学研究院/基础医学院 **雷群英（Qun-Ying Lei）** 教授与 **熊跃（Yue Xiong）**、**管坤良（Kun-Liang Guan）** 团队合作发表于 *Molecular Cell*（2011 年 6 月 24 日，42 卷第 6 期，719–730 页，DOI: `10.1016/j.molcel.2011.04.025`）。该工作紧承同一团队 2010 年在 *Science* 揭示“几乎所有中心代谢酶均受赖氨酸乙酰化动态调控”（Zhao et al., 2010）的里程碑发现，首次将**赖氨酸乙酰化（Lysine Acetylation）**与**分子伴侣介导的自噬（[[分子伴侣介导的自噬|CMA]]）**直接偶联，补齐了肿瘤代谢重编程中“营养感知 → 翻译后修饰 → 选择性溶酶体降解 → 合成代谢分流”的关键拼图。

### 1.2 核心科学悖论：为什么高糖环境下肿瘤反而要“抑制并降解”糖酵解酶？

大多数肿瘤细胞即便在氧气充足时仍大量摄取葡萄糖并依赖有氧糖酵解（[[瓦博格效应|Warburg Effect]]），临床上正是利用这一特征开发了 $^{18}\text{F}$-FDG PET 肿瘤显像技术。哺乳动物丙酮酸激酶（E.C. 2.7.1.40）催化糖酵解最后一步不可逆反应：

$$\text{PEP} + \text{ADP} \xrightarrow{\text{PKM2 / Mg}^{2+}, \text{K}^+} \text{Pyruvate} + \text{ATP}$$

此前研究（Christofk et al., *Nature* 2008a, 2008b；David et al., *Nature* 2009）表明，肿瘤细胞在 c-Myc 等癌基因驱动下发生剪接转换，由成年组织高活性亚型 [[丙酮酸激酶M1型|PKM1]] 切换为胚胎型 [[丙酮酸激酶M2型|PKM2]]。但这里存在一个精妙的**生理悖论**：PKM2 的全活性依赖上游中间产物 [[果糖-1,6-二磷酸|F-1,6-BP]] 的变构激活；当胞外葡萄糖充足（高糖）时，上游通量增大必然推高 F-1,6-BP 水平，若无反向制动机制，F-1,6-BP 将把 PKM2 推向高活性状态，导致碳流快速倾泻为丙酮酸/乳酸而无法蓄积合成原料。

**Lv et al. (2011) 解答的核心问题**：高糖营养充足时，肿瘤细胞如何利用非核蛋白赖氨酸乙酰化对 PKM2 实施负调控，压制 F-1,6-BP 的变构激活并将碳流精准导流至生物大分子合成？

### 1.3 PKM1 与 PKM2 核心特性对比

| 对比维度 | [[丙酮酸激酶M1型\|PKM1]] | [[丙酮酸激酶M2型\|PKM2]] | 信息来源标注 |
| :--- | :--- | :--- | :--- |
| **组织与发育分布** | 绝大多数成年分化组织 | 胚胎发育期特异性表达；绝大多数肿瘤细胞重新高表达 | 原文 Introduction |
| **剪接调控因子** | 正常组织默认剪接 | 癌基因 c-Myc 调控 hnRNP 蛋白驱动 PKM1→PKM2 剪接转换 | 原文引述 David et al. (2009) |
| **基础酶活与变构调控** | 组成型高活性，无需 F-1,6-BP 激活 | 低基础活性，全活性依赖 **F-1,6-BP** 变构激活 | 原文 Introduction & Discussion |
| **酪氨酸磷酸化抑制** | 不结合磷酸酪氨酸肽段 | 可结合磷酸酪氨酸释放 F-1,6-BP，亦可被 FGFR1 磷酸化降活 | 原文引述 Christofk et al. (2008b)、Hitosugi et al. (2009) |
| **K305 乙酰化与 CMA** | 本文未直接检测 PKM1 的 K305 乙酰化与 CMA 敏感性 | **K305 被 PCAF 乙酰化**，直接降活并经 HSC70/LAMP2A 走 CMA 降解 | 原文核心发现 |
| **代谢流向与生理结局** | 逆转有氧糖酵解，利于氧化磷酸化与静息态供能 | 降低末端 PK 活性，蓄积上游中间产物与 NADPH，赋予体内外促瘤优势 | 原文 Introduction & Fig 5–6 |
| **分子结构差异** | 与 PKM2 仅由互斥外显子（Exon 9 vs Exon 10）编码的 22 个氨基酸不同，稳定呈四聚体 | 存在高活性四聚体与低活性二聚体动态平衡，二聚体/构象态更利于代谢分流 | `[背景补充]` |

---

## 二、全局机制架构与核心原理图解

### 2.1 高糖—PCAF—PKM2 K305 乙酰化“双重刹车”全景

![lv2011_illust1_dual_inhibition_axis](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_illust1_dual_inhibition_axis.webp)

> [!tip] 原理插图导读（图 1/4：双重刹车与 CMA 降解全景）
> 本图将 Lv et al. (2011) 的完整信号轴拆解为左右对比与中央分子通路。左侧对比**低糖饥饿（3.125 mM）**与**高糖充裕（25 mM）**两种营养稳态：低糖时肿瘤优先保障线粒体 OXPHOS 供能；高糖时 PCAF 结合 PKM2 并乙酰化 K305，同步启动**刹车 ①（即刻降低 PEP 亲和力，K305Q 活性 −95%）**与**刹车 ②（推测构象变化暴露 `393QLFEE398` 基序 → HSC70 结合 → LAMP2A 跨膜转运入溶酶体降解，10 h 蛋白降至 45%）**。底部 4 个 KPI 卡片汇总了全文最关键的定量里程碑数据。

为进一步理清低糖与高糖状态下的决策分叉逻辑，下方 Mermaid 流程图给出完整的代谢状态切换路径：

```mermaid
flowchart TD
    A["胞外葡萄糖营养状态感知"] --> B{"葡萄糖浓度水平"}
    B -->|"低糖饥饿 (3.125 mM)"| C["PCAF-PKM2 结合弱 / K305 低乙酰化"]
    C --> D["F-1,6-BP 变构激活 PKM2"]
    D --> E["PEP 高效转丙酮酸 -> TCA/OXPHOS 供能保活"]
    B -->|"高糖充裕 (25 mM, 0-10 h)"| F["胞质 PCAF (KAT2B) 结合 PKM2 增强"]
    F --> G["PKM2 K305 乙酰化上升至 2.28x"]
    G --> H["刹车1: PEP 亲和力剧降 (K305Q 活性 -95%)"]
    G --> I["刹车2: 暴露 393QLFEE398 基序 -> HSC70 结合增强"]
    I --> J["经溶酶体膜受体 LAMP2A 发生 CMA 降解 (蛋白降至 0.45x)"]
    H --> K["糖酵解末端节流 (水坝效应)"]
    J --> K
    K --> L["上游 G-6P/F-6P/F-1,6-BP/GAP 与 NADPH 蓄积"]
    L --> M["驱动生物大分子合成 -> 细胞增殖 >2x & 移植瘤增大"]
```

---

## 三、关键实验参数总览与严谨性核查（零幻觉档案）

在进入逐图精讲前，先将正文、Experimental Procedures 与 Figures 中提取的所有精确实验参数汇总建档。对于原文未报告的细节（如部分抑制剂摩尔浓度、未开展的氯喹/$\text{NH}_4\text{Cl}$ 实验）均严格标注**原文未报告**；对于手稿中正文与图注之间出现的细微出入亦如实记录。

| 实验模块 | 具体参数 / 试剂 / 模型 | 原文精确数值或描述 | 备注与核查 |
| :--- | :--- | :--- | :--- |
| **乙酰化质谱发现** | 细胞与组织样本 | 人前列腺癌细胞系 **LnCAP** 与原发前列腺癌组织胞质组分（LC-MS/MS 鉴定 113 个乙酰化蛋白） | 发现 PKM2 两个位点：K62（不保守）与 **K305**（线虫至哺乳动物高度保守） |
| **去乙酰化酶抑制剂** | TSA（HDAC I/II 抑制剂）+ NAM（SIRT 家族抑制剂） | 处理时间：Fig 1A 中 TSA **16 h** + NAM **8, 12, 16 h**；Fig 3B 中 **0, 4, 6, 8 h** | 精确工作浓度：**原文未报告**（正文及主图注未列出 $\mu\text{M}/\text{mM}$ 数值） |
| **高糖刺激条件** | 葡萄糖浓度与时间梯度 | 时间梯度：**25 mM**，**0, 2, 4, 6, 8, 10 h**（Fig 2A）；浓度梯度：**3.125, 6.25, 12.5, 25 mM**（Fig 3A/I 10 h，Fig 4F） | 细微出入：Fig 2A 正文写 293T，图注写 HeLa；Fig 2D 用 3 mM vs 25 mM |
| **乙酰转移酶筛选** | 候选 HATs | p300、CBP、**PCAF（KAT2B）**、GCN5（KAT2A） | 仅 PCAF 显著结合并乙酰化 PKM2 K305，且胞质亚组分存在 PCAF |
| **降解途径探针** | MG132（蛋白酶体抑制剂） | **0, 2, 4, 6 h**（293T），以 PEPCK 为阳性对照 | MG132 浓度：**原文未报告** |
| **溶酶体 / CMA 探针** | Leupeptin（溶酶体蛋白酶抑制剂） | **0.4 mM、0.8 mM**（293T，Fig 3D） | 氯喹（Chloroquine）、$\text{NH}_4\text{Cl}$：**原文主文及主图未报告** |
| **CMA 激活条件** | 6-氨基烟酰胺（6-AN）与血清剥夺 | 6-AN：**0, 12, 24, 36 h**（浓度：**原文未报告**）；血清剥夺：**12, 36, 72 h**（293T） | 离体溶酶体实验使用大鼠肝脏纯化溶酶体 ± 蛋白酶抑制剂 Cocktail |
| **稳转回补系统** | 逆转录病毒 pQCXIH + shPKM2 | 293T 包装（gag + vsvg，36 h 收毒）+ Polybrene **8 $\mu\text{g/ml}$** 感染 **H1299**，潮霉素 **350 $\mu\text{g/ml}$** 筛选 **2 周** | 含 2 个沉默突变的 shRNA 抗性 Flag-PKM2 WT / K305Q / K305R；Fig 2H 正文写 HEK293 而图中标 H1299 stable |
| **酶活与动力学测定** | LDH 偶联连续荧光分光光度法 | HITACHI F-4600 荧光分光光度计监测 NADH 氧化；大肠杆菌纯化重组 PKM2 测 ADP（0–4 mM）与 PEP（0–12 mM） | 生理 PEP 浓度引述 Liebermeister (2005)：**4–140 $\mu\text{M}$** |
| **代谢组与 NADPH** | LC-MS/MS 与 BioVision 试剂盒 | $2 \times 10^7$ H1299 细胞以 2 ml 冰冷 80% 乙醇（含 0.1% 甲酸）提取，10,000 rpm 4 °C 离心 20 min，200 $\mu\text{l}$ 20% 乙腈复溶，进样 20 $\mu\text{l}$ | 每组 $n = 3$ 独立重复，误差棒为 $\pm\text{SD}$；糖酵解速率用 $5\text{-}^3\text{H}$-葡萄糖转化 $^3\text{H}_2\text{O}$ 测定 |
| **增殖与裸鼠移植瘤** | 细胞计数与皮下成瘤（Xenograft） | 增殖：6 孔板每孔种 **$3 \times 10^4$** 细胞（$n = 3$），每 24 h 计数；移植瘤：**雄性 6–8 周龄 nu/nu 裸鼠**，左/右侧皮下分别注射 **$3 \times 10^6$** H1299/PKM2^K305Q 与 H1299/PKM2 细胞（$n = 10$ 瘤/组），监测约 **7 周**（至第 45 天） | 统计检验具体名称（如 Student's t-test）：**原文未明确写出检验方法名**，图 5 与图 6D 给出精确 $p$ 值，误差棒均为 $\pm\text{SD}$ |

---

## 四、逐图深度拆解与证据链剖析（Figures 1–6）

### 4.1 Figure 1：PKM2 在 K305 位点发生乙酰化并显著抑制其酶活性

![lv2011_fig1](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig1.webp)

#### 逐 Panel 精讲
- **Panel A（外源 PKM2 乙酰化验证）**：在 HEK293T 细胞中过表达 Flag-PKM2，联合使用 HDAC I/II 抑制剂 **TSA（16 h）** 与 SIRT 家族抑制剂 **NAM（8, 12, 16 h）** 后，泛乙酰赖氨酸抗体（$\alpha$-Ac）检测到 PKM2 乙酰化水平增强约 **3 倍**，证实 PKM2 是受细胞内去乙酰化酶动态调控的乙酰化底物。
- **Panel B（K305 为主要乙酰化位点）**：质谱在 LnCAP 细胞和前列腺癌组织中鉴定出 K62 和 K305 两个位点。定点突变后免疫沉淀检测 Pan-Ac 标准化比值：WT = `1.00`，K62R = `0.95`，K62Q = `0.99`，而 **K305R = `0.55`（下降 45%）**、**K305Q = `0.49`（下降 51%）**。双突变与 K305 单突变降幅相当（Fig S1B），证明 ⭐**K305 是外源表达 PKM2 的主要乙酰化位点**（残余乙酰化提示尚有其他次要位点）。
- **Panel C & D（K305Ac 位点特异性抗体验证与内源检测）**：自制兔多抗 anti-acetyl-PKM2(K305) 可强识别 WT Flag-PKM2，而对 K305R 完全无交叉信号（Panel C）；经点杂交、PKM2 敲低及乙酰化肽段竞争封闭验证特异性（Fig S2）。在 293T 细胞内源 PKM2 免疫沉淀中，TSA+NAM 处理使内源 K305Ac/PKM2 比值显著升高至约 **2.3 倍**（Panel D，$n = 3$）。此外，人前列腺癌组织免疫组化（IHC，上海仁济医院样本）亦检测到体内 K305 乙酰化信号（Fig S3B）。
- **Panel E & F（K305Q 模拟突变致酶活暴跌且丧失对去乙酰化酶抑制剂的响应）**：将各突变体活性归一化至蛋白量（Panel E，$n = 3$）：K62Q 降 28%、K62R 降 40%、K305R 降 29%，而模拟电中性乙酰化的 ==K305Q 使 PKM2 酶活暴跌 95%==（仅剩 0.05）。Panel F 进一步建立因果闭环：NAM+TSA 处理使 **WT 酶活从 ~6.7 骤降至 ~2.75（降幅约 59%）**，而对无法再被 K305 乙酰化的 K305Q（~0.35 vs ~0.27）和 K305R（~5.0 vs ~4.0）均几乎无抑制效应，证明 NAM+TSA 引起的酶活抑制主要通过 **K305 位点**实现。
- **Panel G（稳态酶动力学：底物 PEP 亲和力崩溃）**：大肠杆菌纯化重组蛋白动力学显示，WT 与 K305Q 对 **ADP（0–4 mM）** 的表观 $K_m$ 无明显差异（仅 $V_{\max}$ 略降，左图）；但对 **PEP（0–12 mM）** 的反应曲线发生剧烈右移并呈现 S 型协同特征（右图）。

#### 酶动力学数学解析与突变体全景

对于变构酶 PKM2，其对底物 PEP 的反应速率可由 Hill 变构方程刻画：

$$v = \frac{V_{\max} \cdot [\text{PEP}]^{n_H}}{S_{0.5}^{n_H} + [\text{PEP}]^{n_H}}$$

其中 $S_{0.5}$ 为半饱和底物浓度，$n_H$ 为 Hill 系数。如图 1G 右图所示，K305Q 突变使 $S_{0.5}^{\text{PEP}}$ 从约 $2\text{–}3\text{ mM}$ 大幅右移至约 $6.5\text{–}7\text{ mM}$。结合人及大鼠组织中生理 PEP 浓度仅为 **$4\text{–}140\ \mu\text{M}$**（$0.004\text{–}0.14\text{ mM}$，远低于 $S_{0.5}^{\text{PEP}}$），此时 $[\text{PEP}] \ll S_{0.5}$，方程退化为 $v \approx V_{\max} \left(\frac{[\text{PEP}]}{S_{0.5}}\right)^{n_H}$，因此 ==K305 乙酰化在生理底物浓度窗口下几乎将 PKM2 推入“催化静默”状态==。

![lv2011_illust4_kinetics_mutants_matrix](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_illust4_kinetics_mutants_matrix.webp)

> [!tip] 原理插图导读（图 4/4：酶动力学与三类基因型对照）
> 上半部分精准重构了 Fig 1G 的 ADP 与 PEP 饱和动力学曲线，并用琥珀色竖条直观标出 **4–140 $\mu\text{M}$ 生理 PEP 浓度窗口**——可以看到在该窗口内 K305Q 曲线紧贴横轴，直观解释了为何 K305 乙酰化能以极高杠杆率关闭催化活性。下半部分将 WT、K305Q、K305R 在理化性质、总乙酰化、酶活、HSC70 结合、代谢物与成瘤表型六个维度并排对照，体现出“双向遗传模拟”的严密闭环。

---

### 4.2 Figure 2：高糖通过乙酰转移酶 PCAF 驱动 K305 乙酰化并降低 PKM2 蛋白水平

![lv2011_fig2](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig2.webp)

#### 逐 Panel 精讲
- **Panel A（高糖时间梯度呈现“乙酰化升、蛋白降”严格负相关）**：细胞置于 **25 mM 高糖** 培养 0, 2, 4, 6, 8, 10 h 后，K305Ac/actin 比值由 `1` 持续攀升至 `1.27 → 1.83 → 1.88 → 2.2 → 2.28`；与此同时，内源总 PKM2/actin 比值单调下降：`1 → 0.82 → 0.80 → 0.68 → 0.55 → 0.45`（10 h 降解超过一半）。这一反比关系直接引出后文“乙酰化促降解”的核心假说。
- **Panel B & C（鉴定 PCAF 为 PKM2 K305 乙酰转移酶）**：在筛选 p300、CBP、PCAF、GCN5 四种常见 HAT 时，仅 **PCAF（KAT2B）** 在 293T 细胞中与 HA-PKM2 发生共免疫沉淀（Panel B）并强烈上调 K305Ac 信号（Panel C）。作者通过亚细胞组分分离证实胞质中确有相当比例的 PCAF 分布（Fig S4A/B），解决了经典核内 HAT 如何修饰胞质糖酵解酶的定位疑虑。
- **Panel D（高糖增强 PCAF–PKM2 物理结合）**：将葡萄糖浓度从 **3 mM** 提高至 **25 mM**，尽管 PCAF 总蛋白仅轻微变化（Fig S4C），但 Flag-PCAF 免疫沉淀拉下的 HA-PKM2 显著增多，说明高糖信号主要通过增强酶-底物招募驱动 K305 乙酰化。
- **Panel E, F & G（PCAF 敲低与过表达的双向功能验证）**：siRNA 敲低内源 PCAF 显著降低 K305Ac 并伴随总 PKM2 蛋白回升（Panel E）；酶活测定显示，过表达 PCAF 使归一化 PKM2 活性下降 **33%**，而敲低 PCAF 使活性上升 **30%**（Panel F，$n = 3$）；过表达 Flag-PCAF 直接拉低内源 PKM2 稳态蛋白水平（Panel G）。
- **Panel H（NAM+TSA 诱导的 PKM2 降解严格依赖 K305 位点）**：在稳定表达 Flag-PKM2 WT、K305R 和 K305Q 的细胞中（图注标 H1299 stable），NAM+TSA 处理使 **WT 蛋白降至 `0.40`**，而 **K305R（`0.89`）** 与 **K305Q（`0.92`）** 几乎不受影响，证明去乙酰化酶抑制引起的蛋白失稳高度特异地依赖于 K305 位点的可逆乙酰化修饰。

---

### 4.3 Figure 3：高糖诱导的 PKM2 降解不走转录与蛋白酶体，而严格依赖 CMA 溶酶体途径

![lv2011_fig3](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig3.webp)

#### 逐 Panel 精讲（严密的“四步排除法”证据链）
1. **排除转录下调（Panel A & B）**：qPCR（以 GAPDH 为内参，$n = 3$）显示，HeLa 细胞在 **3.125, 6.25, 12.5, 25 mM** 葡萄糖梯度下，*PKM2* mRNA 不仅未下降，反而轻度升高至 1.25–1.53 倍（Panel A）；25 mM 葡萄糖下 NAM+TSA 处理 0, 4, 6, 8 h 对 *PKM2* mRNA 亦无显著抑制（1.06–1.21 倍，Panel B）。由此排除转录调控。
2. **排除 26S 蛋白酶体途径（Panel C）**：蛋白酶体抑制剂 **MG132** 处理 293T 细胞 0, 2, 4, 6 h 后，已知受高糖乙酰化经泛素-蛋白酶体降解的糖异生关键酶 **PEPCK**（阳性对照）显著蓄积，而 **PKM2 蛋白纹丝不动**，干脆利落地排除了泛素-蛋白酶体系统（UPS）。
3. **锁定溶酶体与 CMA 药理/生理激活特征（Panel D, E & F）**：
   - 溶酶体蛋白酶抑制剂 **Leupeptin（0.4 mM, 0.8 mM）** 处理 293T 细胞后，总 PKM2 与 K305Ac 均呈剂量依赖性显著蓄积（Panel D）；
   - ATP 阻断剂兼溶酶体/CMA 激活剂 **6-氨基烟酰胺（6-AN，0, 12, 24, 36 h）** 处理显著降低 PKM2 蛋白（Panel E）；
   - 经典生理性 CMA 激活手段——**长时间血清剥夺（36 h, 72 h）**——明显下调 PKM2 蛋白水平（Panel F，图中 `+` 为含血清对照，`-` 为去血清组）。
4. **遗传学敲低 CMA 核心双元件（Panel G, H & I）**：
   - 反义质粒（Antisense-HSC70）敲低分子伴侣 **HSC70** 导致 PKM2 明显蓄积（Panel G）；
   - shRNA 稳转敲低溶酶体膜受体 **LAMP2A**（qPCR 验证敲低）导致基础 PKM2 蓄积（Panel H）；
   - ⭐**最关键的上位性验证（Panel I）**：在对照组 HeLa 细胞中，3.125 → 25 mM 葡萄糖（10 h）呈剂量依赖性降解 PKM2；而在 **shLAMP2A** 细胞中，高糖诱导的 PKM2 降解被**完全阻断**！

![lv2011_illust2_cma_vs_ups_pathway](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_illust2_cma_vs_ups_pathway.webp)

> [!tip] 原理插图导读（图 2/4：降解途径排除逻辑与实验探针拆解）
> 本图完整复现了 Figure 3 与 Figure 4 的“排除法 + 充分必要条件”逻辑树：上半部横向对比了转录/UPS 排除（利用 PEPCK 作为精妙阳性对照）、巨自噬与 CMA 的机制分界、以及 Figure 4I/J 离体溶酶体摄取实验的 `−Cocktail` vs `+Cocktail` 差值设计；下半部将全文所有药理与遗传探针的精确参数与结论汇总为速查矩阵，并特别注明正文未使用氯喹或 $\text{NH}_4\text{Cl}$。

---

### 4.4 Figure 4：K305 乙酰化增强 PKM2 经 `393QLFEE398` 与 HSC70 结合及溶酶体摄取

![lv2011_fig4](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig4.webp)

#### 逐 Panel 精讲
- **Panel A & B（K305 乙酰化显著增强 PKM2–HSC70 相互作用）**：Co-IP 显示乙酰化模拟突变体 **HA-PKM2^K305Q** 与 Flag-HSC70 的结合远强于 WT（Panel A）；在野生型中施加 **NAM+TSA** 同样显著增强 PKM2 与 HSC70 的结合（Panel B）。
- **Panel C & D（HSC70 优先结合并定向清除 K305Ac-PKM2）**：共表达 Flag-HSC70 使 NAM+TSA 诱导的 K305Ac-PKM2 信号大幅锐减（Panel C），且 HSC70 免疫沉淀富集到的 PKM2 具有明显高于 Input 的 K305Ac/总蛋白比例（Panel D），证明 HSC70 像“分子质检员”一样优先抓取乙酰化态 PKM2。
- **Panel E & F（内源互作与高糖剂量依赖性招募）**：H1299 细胞内源 PKM2 抗体成功共沉淀出内源 HSC70（Panel E）；在 293T 细胞中，葡萄糖从 **3.125 → 6.25 → 12.5 → 25 mM** 递增，PKM2 与 HSC70 的结合强度呈单调递增（Panel F，内源验证见 Fig S4E）。
- **Panel G（精确定位 KFERQ 样基序 `393QLFEE398`）**：CMA 底物通常含有由 1 个谷氨酰胺（Q）与邻近 4 个碱性/酸性/疏水残基组成的五肽 KFERQ 样基序。作者在 PKM2 序列中筛选出 3 个候选基序（`184QVKQK188`、`223EKDIQDLKF231`、`393QLFEE398`），并在高亲和力 **K305Q 骨架**上分别构建丙氨酸双突变体（Q184A/V185A、Q223A/D224A、Q393A/L394A）。结果显示仅 ==Q393A/L394A 显著削弱与 HSC70 的结合==，前两者无明显影响。作者在 Discussion 中推测：K305 乙酰化可能诱发局部构象变化，使原本包埋的 `393QLFEE398` 基序暴露出来供 HSC70 识别。
- **Panel H（凝胶过滤层析证实高分子量复合物迁移）**：分子筛（分子量标准 75–2000 kDa，Fractions 18–33）显示，单独表达 Flag-PKM2 主要洗脱于 24–32 号组分；而与 **PCAF 共表达**后，一部分 PKM2 向高分子量区移动，且 **K305Ac-PKM2 几乎独家富集在 20–24 号高分子量组分（约 440–669+ kDa）**，与形成包含 HSC70/辅伴侣的 CMA 转运复合物高度一致。
- **Panel I & J（离体大鼠肝脏溶酶体结合与跨膜摄取金标准实验）**：将从 293T 免疫纯化的 Flag-PKM2 与大鼠肝脏分离的完整溶酶体共孵育，再重纯化溶酶体测结合蛋白（以 LAMP2A 为内参）：
  - **无蛋白酶抑制剂（Cocktail −）**：进入腔内的蛋白会被降解，仅测得**膜表面结合量**；TSA+NAM 预处理组的膜结合明显增加（Panel I 左）。
  - **含蛋白酶抑制剂（Cocktail +）**：腔内水解被阻断，测得**膜结合 + 跨膜摄取总量**；TSA+NAM 预处理组信号显著强于对照组（Panel I 右）。
  - **基序突变验证（Panel J）**：在 `+Cocktail` 条件下，HSC70 结合缺陷型 **Flag-PKM2^Q393A/L394A** 的溶酶体结合与摄取几乎完全消失，从无细胞体系直接闭环了 `K305Ac → 393QLFEE398/HSC70 → 溶酶体摄取` 的完整分子链。

```mermaid
sequenceDiagram
    participant Glu as "高糖信号 (25 mM)"
    participant PCAF as "胞质 PCAF (KAT2B)"
    participant PKM2 as "PKM2 (含 K305 与 393QLFEE398)"
    participant HSC70 as "分子伴侣 HSC70"
    participant Lyso as "溶酶体 (LAMP2A 通道 + 蛋白酶)"

    Glu->>PCAF: "增强 PCAF 与 PKM2 物理结合"
    PCAF->>PKM2: "催化 K305 赖氨酸乙酰化 (+Ac)"
    Note over PKM2: "即时降活 (PEP亲和力↓) + 构象暴露 393QLFEE398"
    PKM2->>HSC70: "经 393QLFEE398 特异性结合 (440-669+ kDa 复合物)"
    HSC70->>Lyso: "招募并停靠至溶酶体膜受体 LAMP2A"
    Lyso->>Lyso: "跨膜摄取并在酸性腔水解 (Leupeptin 0.4/0.8 mM 可阻断)"
```

---

### 4.5 Figure 5：乙酰化模拟突变体 K305Q 蓄积上游糖酵解中间产物与 NADPH

![lv2011_fig5](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig5.webp)

#### 逐 Panel 精讲
- **Panel A（糖酵解代谢组定量与“水坝效应”实证）**：作者在非小细胞肺癌 **H1299** 细胞中用 shRNA 敲低内源 PKM2，并回补表达抗 shRNA 的 Flag-PKM2 WT（`H1299/PKM2`）或 K305Q（`H1299/PKM2^K305Q`，WB 证实内源敲低彻底且外源回补等量）。高糖培养下 LC-MS/MS 定量显示（$n = 3$，$\pm\text{SD}$，注意：原图 Y 轴与正文明确为 **Ratio K305Q/WT**，图注文字误写为 `H1299/PKM2 over H1299/PKM2K305Q`，此处以图表坐标与正文实测数据为准）：
  - **G-6P**：升高至 **~1.58×**（$p = 0.014$）
  - **F-6P**：升高至 **~2.85×**（$p = 0.001$）
  - **F-1,6-BP**：升高至 **~2.20×**（$p = 0.009$）
  - **GAP（3-磷酸甘油醛）**：升高至 **~1.13×**（$p = 0.033$）
  - **Pyruvate（丙酮酸）**：下降趋势至 **~0.58×**（$p = 0.102$，未达统计显著）
  - **Lactate（乳酸）**：显著下降至 **~0.60×**（$p = 0.0002$）
- **Panel B（戊糖磷酸途径还原力 NADPH 显著蓄积）**：`H1299/PKM2^K305Q` 细胞的 **NADPH** 水平较 WT 显著升高至 **~1.33×**（$p = 0.002$，$n = 3$）。与之形成镜像对照的是，去乙酰化模拟株 `H1299/PKM2^K305R` 表现为 G-6P、F-6P、NADPH 显著下降，而乳酸产出与 $5\text{-}^3\text{H}$-葡萄糖糖酵解通量速率显著升高（Fig S5A–C）。

#### 代谢通量分流守恒方程与水坝物理直觉

在高糖输入通量 $J_{\text{in}}$ 充裕的稳态条件下，胞内葡萄糖碳流在糖酵解各分支节点满足质量守恒：

$$J_{\text{in}} = J_{\text{PPP}}(\text{R-5P}, \text{NADPH}) + J_{\text{HBP/Ser/Lipid}}(\text{生物合成旁路}) + J_{\text{PKM2}}(\text{Pyruvate} \to \text{Lactate/TCA})$$

当末端通量 $J_{\text{PKM2}} \propto [\text{PKM2}]_{\text{active}} \cdot v(\text{PEP})$ 被 K305 乙酰化的**酶活骤降（$-95\%$）**与 **CMA 降解（$-55\%$）**双重压低时，在 $J_{\text{in}}$ 维持高位的前提下，上游池（G-6P、F-6P、F-1,6-BP、GAP）浓度必然抬升，依据质量作用定律强制推动碳流溢入 $J_{\text{PPP}}$ 与 $J_{\text{HBP/Ser/Lipid}}$。这正是作者在 Discussion 中点睛之笔的**“水坝原理”**：若抑制上游已糖激酶（HK），等于切断水源，全线干涸；唯有在糖酵解最末端 PKM2 处建坝，才能在不饿死细胞的前提下实现碳骨架与还原力的最大化蓄水。

![lv2011_illust3_metabolic_shunt_warburg](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_illust3_metabolic_shunt_warburg.webp)

> [!tip] 原理插图导读（图 3/4：糖酵解末端水坝效应与合成代谢分流）
> 左侧拓扑图将实测上升的 4 种上游中间产物封装于青色“上游蓄水池”，清晰展示其在 PKM2 K305Ac 红色水坝拦截下如何向右侧的戊糖磷酸途径（实测 NADPH 1.33×）以及己糖胺/磷脂/丝氨酸旁路（标注 `[背景补充]`）分流，同时下游丙酮酸/乳酸（0.60×）流量收窄；左侧橙色虚线还点明了 K305Ac 压制 F-1,6-BP 正反馈激活的关键机制。右侧条形图直观对比了 7 种实测代谢物的倍数变化与 $p$ 值。

---

### 4.6 Figure 6：PKM2 K305Q 显著加速体外细胞增殖与裸鼠皮下移植瘤生长

![lv2011_fig6](../attachments/Zotero/lvAcetylationTargetsM22011/lv2011_fig6.webp)

#### 逐 Panel 精讲
- **Panel A（体外稳转株与体内移植瘤持续等量表达验证）**：Western Blot 证实，无论是在体外稳定细胞池还是在接种约 7 周后剥离的裸鼠移植瘤组织中，内源 PKM2 均被有效敲低，且外源 Flag-PKM2 WT 与 Flag-PKM2^K305Q 维持稳定且可比的表达水平，排除了表达量飘移导致的假阳性。
- **Panel B（体外增殖速率翻倍）**：每孔接种 $3 \times 10^4$ 个 H1299 稳转细胞，连续计数 4 天（$n = 3$，$\pm\text{SD}$）。第 4 天时，**H1299/PKM2^K305Q 细胞数达 $\sim 7.0 \times 10^5$**，而 **H1299/PKM2 WT 仅为 $\sim 2.9 \times 10^5$**，K305Q 组增殖速度超过 WT 组 **2 倍以上**。
- **Panel C & D（配对裸鼠皮下移植瘤显著增大）**：每只雄性 6–8 周龄 nu/nu 裸鼠左侧皮下接种 $3 \times 10^6$ 个 `H1299/PKM2^K305Q` 细胞、右侧接种等量 `H1299/PKM2` WT 细胞（同体左右配对控制个体差异，$n = 10$ 瘤/组）。终点解剖照片（Panel C）显示 K305Q 组（下排）10/10 全部形成大体积实体瘤，而 WT 组（上排）瘤体显著偏小且部分几乎不可见。瘤宽动态追踪（Panel D）显示两组差异随时间迅速拉大：
  - 第 20 天：$P = 0.1919$（尚无显著差异）
  - 第 25 天：$P = 0.0432$（开始显著分离）
  - 第 32 天：$P = 0.0106$
  - 第 38 天：$P = 0.0009$
  - 第 45 天：==$P = 0.0000$==（K305Q 组平均瘤宽约 **14 mm**，WT 组仅约 **5 mm**）。

---

## 五、深度批判性评述、学术贡献与局限性反思

### 5.1 里程碑级学术贡献
1. **首次发现“赖氨酸乙酰化 → CMA 降解”分子桥梁**：此前泛素化是公认的蛋白酶体降解标签，而 CMA 降解的调控机制长期局限于营养剥夺诱导 LAMP2A 表达或底物磷酸化。Lv et al. (2011) 首次证明单个赖氨酸位点（K305）的乙酰化即可充当分子开关，大幅增强底物与 HSC70 的结合并触发 CMA 溶酶体清除，开拓了代谢物感知—乙酰化—选择性自噬交叉新方向。
2. **揭示肿瘤代谢调控的“时间尺度双保险”**：酶活抑制（秒–分钟级）与 CMA 蛋白降解（小时级，0–10 h）协同构成双保险，既能在高糖瞬间抵消 F-1,6-BP 的变构激活，又能在持续高糖下通过下调酶总量稳固合成代谢流向。
3. **转化医学启示**：小分子 PKM2 变构激活剂或靶向 PCAF/K305 乙酰化轴的干预策略，有望打开“水坝闸门”、消耗肿瘤上游合成中间产物与 NADPH，从而抑制肿瘤生长。

### 5.2 局限性与值得警惕的方法学细节
1. **K305Q 模拟突变体的双重性质张力**：在 Figure 5 和 Figure 6 的稳转回补体系中，K305Q 蛋白稳态水平与 WT 基本相当（Fig 5A、Fig 6A WB 示等量表达），因此 Fig 5–6 的代谢蓄积与促瘤表型主要反映的是 **K305Q 的催化失活（$-95\%$）**，而非稳态蛋白总量的持续耗竭——为何 K305Q 在高结合 HSC70（Fig 4A）的情况下在稳转株中仍维持较高稳态表达（且对 NAM+TSA 不敏感，Fig 2H），可能与逆转录病毒强启动子持续转录或 K305Q 仅部分模拟构象重排有关，原文未深入解析。
2. **去乙酰化酶（Eraser）身份未完全锁定**：原文联合使用 TSA（HDAC I/II 抑制剂）与 NAM（SIRT 抑制剂），虽在 Fig S1C 提及两者单独均可上调内源 K305Ac，但正文未鉴定出具体负责 PKM2 K305 去乙酰化的单一去乙酰化酶（如具体哪种 HDAC 或 SIRT）。
3. **K305 乙酰化暴露 `393QLFEE398` 仍属结构推测**：作者基于定点突变与凝胶过滤提出“K305 乙酰化引发构象变化暴露 `393QLFEE398`”，但本文未解析 K305Ac-PKM2 或 K305Q 的高分辨率晶体/冷冻电镜结构，未直接观测到 393–398 肽段溶剂可及表面积（SASA）的定量变化。
4. **细胞系标注与图注细微出入**：精读核查发现三处手稿细节不一致：① Fig 2A 正文记为 293T 而图注记为 HeLa；② Fig 2H 正文记为 HEK293 而图内标注为 H1299 stable；③ Fig 5A 图注文字将比值方向误写为 `PKM2/PKM2K305Q`，实际 Y 轴与正文均为 `K305Q/WT`。学术引用时应以图表坐标及原始实验结论为准。

### 5.3 与后续领域进展的纵向衔接 `[背景补充]`
- `[背景补充]` 同一团队（Lv et al., *Molecular Cell* 2013）后续进一步发现 **p300 催化 PKM2 K433 乙酰化**，该位点不同于 K305：K433 乙酰化阻止 F-1,6-BP 结合、促使 PKM2 由四聚体解离为二聚体并发生**核转位**，发挥蛋白激酶与转录共激活功能；这与本文 K305 乙酰化介导胞质 **CMA 降解**形成了鲜明的“位点特异性功能编码”对照！

---

## 六、高阶自测题（点击折叠区核对深度解析）

**Q1. 为什么作者在 Figure 3C 验证 PKM2 是否经 26S 蛋白酶体降解时，特意引入糖异生酶 PEPCK 作为阳性对照？这对实验结论有何决定性意义？**

<details>
<summary>点击展开参考解析</summary>

1. **排除试剂失效假阴性**：单独使用 MG132 若观测到 PKM2 无变化，可能面临“MG132 浓度不足、处理时间过短或药物失活”的质疑。PEPCK 在 0–6 h 内随 MG132 处理显著蓄积，直接证明细胞内 26S 蛋白酶体已被有效阻断。
2. **揭示乙酰化降解编码的多样性**：同一团队在 *Science* (2010) 报道高糖诱导 PEPCK 乙酰化后招募泛素连接酶走 UPS 降解；而本实验在同一块膜上证明同样受高糖乙酰化调控的 PKM2 完全不依赖 UPS，凸显了“赖氨酸乙酰化可依据底物特征分别偶联 UPS 或 CMA 两条独立降解通道”的重要生物学规律。

</details>

**Q2. 在 Figure 4I 的离体大鼠肝脏溶酶体实验中，为什么必须同时设置“无蛋白酶抑制剂（Cocktail −）”与“含蛋白酶抑制剂（Cocktail +）”两组条件？**

<details>
<summary>点击展开参考解析</summary>

- **Cocktail −（仅测膜结合）**：在没有蛋白酶抑制剂时，凡是成功跨过 LAMP2A 通道进入溶酶体酸性腔的 PKM2 都会被腔内蛋白酶迅速降解，因此 Western Blot 检出的仅是停靠在溶酶体**外膜表面**的 PKM2。
- **Cocktail +（测膜结合 + 跨膜摄取总量）**：加入蛋白酶抑制剂 Cocktail 后，进入溶酶体腔内的 PKM2 得以完整保留不被水解，此时检出的是“膜结合 + 已转运入腔”的总和。
- **逻辑闭环**：将两组对比（特别是 TSA+NAM 组在 `+Cocktail` 下信号显著增强，而 Q393A/L394A 突变体几乎完全消失），才能严格区分“表面非特异性吸附”与“真正的 CMA 跨膜摄取”。

</details>

**Q3. 从酶动力学角度（Figure 1G），解释为什么 PKM2 K305Q 在饱和 PEP（12 mM）下仍有约 60% 的相对活性，但在细胞内生理条件下却表现为近乎失活（活性下降 95%）？**

<details>
<summary>点击展开参考解析</summary>

1. **机制在于 $S_{0.5}^{\text{PEP}}$ 剧烈右移而非纯 $V_{\max}$ 丧失**：Fig 1G 显示 K305Q 对 ADP 的 $K_m$ 未明显改变，但对 PEP 的饱和曲线大幅右移且呈明显 S 型（$S_{0.5}^{\text{PEP}}$ 升至 ~6.5–7 mM），只有在远超生理极限的 12 mM PEP 下才逼近其最大速率。
2. **生理底物窗口卡死活性**：哺乳动物组织内生理 PEP 浓度仅为 **4–140 $\mu\text{M}$**（0.004–0.14 mM），远低于 K305Q 的 $S_{0.5}^{\text{PEP}}$。在该极低底物区间内，WT 仍保持可观的催化斜率，而 K305Q 处于 S 型曲线最平坦的底部，因而呈现约 95% 的活性骤降。

</details>

**Q4. 在肿瘤生物学中，既然癌细胞需要高速糖酵解，为什么抑制糖酵解最末端的 PKM2 反而促进肿瘤生长，而抑制上游己糖激酶（HK）却会扼杀肿瘤？**

<details>
<summary>点击展开参考解析</summary>

- **末端节流的“水坝效应”**：糖酵解不仅是产 ATP 的通道，更是为增殖细胞提供碳骨架（核糖-5-磷酸、丝氨酸/甘氨酸、甘油-3-磷酸）与抗氧化/脂质合成还原力（NADPH）的供应干线。PKM2 位于糖酵解最末端，在高糖充足时通过 K305 乙酰化降活与 CMA 降解收窄出口，可将上游 G-6P（1.58×）、F-6P（2.85×）、F-1,6-BP（2.20×）与 GAP（1.13×）抬高水位并溢流至 PPP（NADPH 1.33×）等合成代谢旁路。
- **上游拦截的“断源效应”**：若抑制第一步的己糖激酶（HK），葡萄糖无法磷酸化滞留胞内，下游所有中间产物全面枯竭，既无法供给生物合成原料也丧失 ATP 来源，因此会严重抑制增殖。

</details>

**Q5. 为什么说 Figure 5 与 Figure 6 中使用的 `H1299/PKM2^K305Q` 与 `H1299/PKM2^K305R` 稳转回补模型构成“双向验证”，同时这一模型在区分“降活”与“CMA 降解”各自贡献时存在什么局限？**

<details>
<summary>点击展开参考解析</summary>

1. **双向验证的严谨性**：K305Q（电中性，模拟乙酰化）导致 G-6P、F-6P、F-1,6-BP、GAP 与 NADPH 全面蓄积而乳酸下降（0.60×），并加速体外增殖（>2×）和体内成瘤（第 45 天 $P = 0.0000$）；相反，K305R（保留正电荷，模拟不可乙酰化）则导致 G-6P、F-6P、NADPH 下降而乳酸和糖酵解通量上升（Fig S5），排除了“任意点突变破坏蛋白折叠”的非特异性假象。
2. **模型局限性**：在 Fig 5A 与 Fig 6A 的稳转回补细胞及移植瘤中，Flag-PKM2^K305Q 与 Flag-PKM2 WT 的稳态蛋白丰度基本持平。这意味着该稳转模型主要隔离并放大了 K305 乙酰化**“直接降低酶活（−95%）”**的效应，而未能独立量化体内内源性 **CMA 降解（蛋白量下降 55%）** 对促瘤表型的净增量贡献（如需拆分，需结合不改变酶活仅阻断 CMA 的 `Q393A/L394A` 突变体在野生型 PKM2 骨架上进行体内成瘤对照）。

</details>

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
