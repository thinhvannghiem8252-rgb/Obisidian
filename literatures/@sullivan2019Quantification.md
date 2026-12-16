---
title: Quantification of microenvironmental metabolites in murine cancers reveals determinants of tumor nutrient availability
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/微环境代谢
- 肿瘤代谢/代谢组学技术
- 肿瘤代谢/胰腺癌PDAC
- 肿瘤代谢/肺癌LUAD
- 肿瘤免疫/免疫代谢屏障
- 文献精读/eLife
authors:
- Mark R Sullivan
- Laura V Danai
- Caroline A Lewis
- Sze Ham Chan
- Dan Y Gui
- Tenzin Kunchok
- Emily A Dennstedt
- Matthew G Vander Heiden
- Alexander Muir
journal: ELife
year: 2019
doi: 10.7554/eLife.44235
status: 精读完成
related: []
collections:
- 肿瘤代谢/3. 线粒体功能重塑、氧化还原稳态与体内通量颠覆
citekey: sullivan2019Quantification
zotero-key: 23WVI734
zotero_uri: zotero://select/library/items/23WVI734
published: '2019-04-16'
---

# Quantification of microenvironmental metabolites in murine cancers reveals determinants of tumor nutrient availability

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/23WVI734)
> - **PDF 附件**：[Sullivan et al. - 2019 - Quantification of microenvironmental metabolites in murine cancers reveals determinants of tumor nut.pdf](zotero://open-pdf/library/items/SIGN6M2J)
> - **Citekey**：`@sullivan2019Quantification`

---

> [!abstract] 核心导览与学术坐标
> **一句话核心贡献**：Vander Heiden 与 Muir 团队建立了基于**温和低速离心（$106 \times g$）+ 全 $^{13}\text{C}$ 标记酵母内标稳定同位素稀释 LC-MS** 的定量代谢组学平台，首次系统测定了小鼠实体瘤[[肿瘤间质液|Tumor Interstitial Fluid, TIF]]与配对血浆中 $>118$ 种极性代谢物的绝对浓度。研究打破了“实体瘤普遍处于全营养枯竭”及“体外高消耗营养必在体内耗竭”的两大教条，确立了**解剖位置、组织起源与宿主饮食**是决定 TIF 代谢组成的三大主导因素，而**终末期肿瘤体积与单一癌细胞基因型（如 *Keap1* 缺失）**对全局 TIF 稳态影响有限。

**文献版本说明**：本精读严格依据所附 PDF 原文——即 Sullivan et al. 于 2019 年 1 月 3 日发布于 bioRxiv 的预印本（`doi: 10.1101/492652`，后经同行评审正式发表于 *eLife* 2019;8:e44235）。所有实验数据、样本量与统计显著性均 100% 锚定本 PDF 原文；原文未报告之对照参数（如传统 RPMI-1640/DMEM 配方、*Lkb1* 突变、高脂/低蛋白饮食等）均明确注明“本预印本原文未报告”或标注 `[背景补充]`，确保零幻觉。


## 一、研究背景与核心范式危机：为何体外筛选的代谢靶向药屡屡在体内折戟？

自 1925 年 Cori 夫妇发现致癌病毒转化的动物肢体呈现葡萄糖摄取增加与乳酸分泌升高以来，肿瘤代谢研究长期聚焦于**细胞固有因素（Cell-intrinsic factors）**，例如癌基因激活（如 *Kras*）或抑癌基因失活（如 *Trp53*）驱动的有氧糖酵解。然而，过去十年的体内同位素示踪与功能基因组学研究暴露出一个尖锐的转化断层：==癌细胞在体外标准培养基中的代谢依赖性与药敏谱，往往无法在体内实体瘤中复现==。例如，谷氨酰胺酶（GLS）抑制剂在体外可强效杀伤多种癌细胞，但在同源小鼠实体瘤模型中却常告失败（Davidson et al., 2016; Biancur et al., 2017）。

导致这一断层的核心**细胞外源因素（Cell-extrinsic factors）**之一，正是微环境的营养可及性。在生理稳态下，循环血浆经毛细血管滤过进入组织间隙形成间质液（Interstitial Fluid, IF），细胞并非直接浸泡于血浆中，而是直接与间质液进行底物与废物的交换。在灌注充分的健康组织（如正常皮肤）中，间质液与血浆交换极快，两者葡萄糖等营养物浓度几乎一致。然而，以[[胰腺导管腺癌|Pancreatic Ductal Adenocarcinoma, PDAC]]为代表的实体瘤具有高度畸形、渗漏且受压塌陷的脉管系统——==PDAC 中仅约 30% 的血管具有正常血流灌注功能==（Olive et al., 2009），叠加透明质酸与致密纤维基质产生的**高实体应力（Solid Stress）**与**高间质流体压（Interstitial Fluid Pressure, IFP）**，使肿瘤间质液与体循环之间的跨膜滤过与淋巴回流严重受阻。

从物理输运视角来看，**正常组织的间质液如同“水流湍急的活水河湾”**，河湾水质（IF）随时与主干道（血浆）保持动态一致；而**实体瘤的 TIF 则如同“闸门半闭的独立蓄水池”**，池内水位（代谢物稳态浓度）既受上游进水（血浆灌注）制约，又受池内所有居民（癌细胞、成纤维细胞、髓系免疫细胞）共同消耗与排泄的深度重塑。在 Sullivan et al. (2019) 之前，学界仅零星测得 TIF 中的葡萄糖与乳酸，而对氨基酸、有机酸、核苷酸前体等百余种极性代谢物的绝对浓度谱及其决定规律近乎空白。


## 二、核心技术突破：TIF 低速离心防裂解分离与 $^{13}\text{C}$ 稳定同位素稀释定量

![sullivan2019_illust1_tif_workflow_isotopedilution](../attachments/Zotero/sullivan2019Quantification/sullivan2019_illust1_tif_workflow_isotopedilution.webp)

> [!tip] 原理插图导读
> 本图从“样本前处理防污染”与“质谱绝对定量抗基质干扰”两条技术主线，拆解了 Sullivan et al. 建立的 TIF 定量代谢组学方法。**左半部分**强调了 $106 \times g$、$4\,^\circ\text{C}$、$10\text{ min}$ 结合 $20\,\mu\text{m}$ 尼龙滤网的温和离心条件，以及以胞内酶 LDH 活性 $<1\%$ 作为无细胞裂解污染的金标准质控；**右半部分**直观展示了纯水、血浆与 TIF 三种基质在 ESI 电离源中的离子抑制差异，说明为何必须引入全 $^{13}\text{C}$ 标记酵母提取物与 13 种纯品稳定同位素内标，通过计算 $^{12}\text{C}/^{13}\text{C}$ 峰面积比实现跨样本无偏绝对定量。

### 2.1 TIF 低速离心分离方案与防细胞裂解质控（Figure 1A–B）

为了从致密实体瘤中提取真实、未被胞内液污染的细胞外间质液，作者改进并标准化了基于低速离心的 TIF 分离流程（引自 Wiig et al., 2003; Haslene-Hox et al., 2011; Ho et al., 2015）：

1. **无麻醉快速处死与同步配对采血**：鉴于麻醉剂会显著扰动小鼠循环代谢谱（Figure 2 – figure supplement 1 对比了麻醉眼眶后采血与脱颈后心脏穿刺采血，PCA 显示两组血浆代谢谱明显分离），所有小鼠均采用**颈椎脱臼法（Cervical dislocation）**安乐死，随后在 $<1\text{ min}$ 内迅速解剖取出肿瘤，并立即经**心脏穿刺（Cardiac puncture）**采集配对血液至 EDTA 抗凝管，以 $845 \times g$、$4\,^\circ\text{C}$ 离心 $10\text{ min}$ 分离血浆并液氮速冻。
2. **表面血渍清除与温和离心**：肿瘤称重后，迅速置于室温生理盐水（$150\text{ mM NaCl}$）中漂洗（$<30\text{ s}$），用滤纸（VWR, 28298-020）轻拭吸干表面残液（整个离心前准备时间控制在 $\sim 2\text{ min}$ 以内，最大限度抑制离体缺血代谢漂移）。随后将完整肿瘤置于固定在 $50\text{ mL}$ 离心管顶部的 **$20\,\mu\text{m}$ 尼龙滤网**（Spectrum Labs, 148134）上，在 **$4\,^\circ\text{C}$ 下以 $106 \times g$ 低速离心 $10\text{ min}$**。滤网截留完整细胞，允许 TIF 在温和离心力下渗出并滴落至管底，随即液氮速冻保存于 $-80\,^\circ\text{C}$。
3. **得率与 LDH 防细胞裂解验证 ⭐**：在终末期自发 $Kras^{G12D/+}; Trp53^{fl/fl}; Pdx\text{-}1\text{-}Cre$（$KP^{-/-}C$）PDAC 模型中，约 **75%（13/17 例）** 的肿瘤可成功收集到 **$5\text{–}30\,\mu\text{L}$** TIF（其余 25% 未能渗出液体）。为了排除离心剪切力导致细胞破裂、高浓度胞内代谢物外泄的假象，作者通过测定胞内标志酶**乳酸脱氢酶（LDH）**在 $340\text{ nm}$ 处消耗 NADH 的动力学活性（反应体系：$50\text{ mM}$ Tris base、$100\text{ mM}$ DTT、$180\,\mu\text{M}$ NADH、$500\,\mu\text{M}$ 丙酮酸），对比了整管收集 TIF 的总 LDH 活性与全瘤液氮研磨裂解液的总 LDH 活性。结果显示，==整份 TIF 中的 LDH 总活性不足全瘤裂解液的 $1\%$（Figure 1B）==；尽管 TIF 中 LDH 活性约为等体积血浆的 $\sim 20$ 倍，但仍低于文献中采用微透析/毛细管等正交方法采集的实体瘤 TIF 水平（血浆的 $60\text{–}80$ 倍，Burgess & Sylven, 1962），充分证实 $106 \times g$ 低速离心不会引起显著的机械性细胞裂解。

### 2.2 克服 LC-MS 基质效应：$^{13}\text{C}$ 稳定同位素稀释定量体系（Figure 1C–D）

电喷雾电离质谱（ESI-MS）对生物流体进行绝对定量时面临的最大系统误差源自[[基质效应|Matrix Effect]]——不同生物流体（纯水 vs 血浆 vs TIF）中盐分、脂质与共洗脱小分子的差异，会剧烈改变目标分析物的离子化效率（离子抑制或增强）。作者将等量 70 种 $^{13}\text{C}$ 标记标准品分别加入纯水与小鼠血浆中，发现同一代谢物在两种基质中的 LC-MS 峰面积差异可达数倍甚至数十倍（Figure 1C，$\log_2(\text{水/血浆})$ 分布跨越 $-1$ 至 $+5.5$ 以上）；更严峻的是，血浆与 PDAC TIF 之间同样存在显著的基质效应差异（Figure 2 – figure supplement 2）。这意味着**直接套用纯水配制的外标曲线来比较 TIF 与血浆浓度，必然引入难以估量的系统偏差**。

为此，研究构建了以[[稳定同位素稀释法|Stable Isotope Dilution, SID]]为核心的混合绝对定量平台：
- **内标库组成**：取 $5\,\mu\text{L}$ 生物样品（TIF、血浆或外标混合池），加入 $45\,\mu\text{L}$ 乙腈:甲醇:甲酸（$75:25:0.1$）提取液，其中预混有**全 $^{13}\text{C}$ 标记酵母提取物**（Cambridge Isotope Laboratory, ISO1）以及额外补加的 **13 种纯品稳定同位素内标**（$^{13}\text{C}_3$ 乳酸、$^{13}\text{C}_3$ 甘油、$^{13}\text{C}_6{}^{15}\text{N}_2$ 胱氨酸、$^2\text{H}_9$ 胆碱、$^{13}\text{C}_4$ 3-羟基丁酸、$^{13}\text{C}_6$ 葡萄糖、$^{13}\text{C}_2{}^{15}\text{N}$ 牛磺酸、$^2\text{H}_3$ 肌酐、$8\text{-}^{13}\text{C}$ 腺嘌呤、$^{13}\text{C}_5$ 次黄嘌呤、$8\text{-}^{13}\text{C}$ 鸟嘌呤、$^{13}\text{C}_3$ 丝氨酸、$^{13}\text{C}_2$ 甘氨酸）。
- **两步标定与消除基质效应的数学原理**：由于同位素标记分子（$^{13}\text{C}$）与天然目标分子（$^{12}\text{C}$）在 ZIC-pHILIC 色谱柱上具有完全相同的保留时间（RT），二者在进入 ESI 离子源的同一瞬间经历完全相同的基质离子抑制因子 $\alpha_m(\text{matrix})$：

$$I_{^{12}\text{C}, m} = \alpha_m(\text{matrix}) \cdot k_m \cdot C_{^{12}\text{C}, m}, \qquad I_{^{13}\text{C}, m} = \alpha_m(\text{matrix}) \cdot k_m \cdot C_{^{13}\text{C}, m}^{\text{IS}}$$

两式相除，未知的基质响应因子 $\alpha_m(\text{matrix})$ 与仪器灵敏度系数 $k_m$ 精确约去，直接给出样品中目标代谢物的绝对浓度：

$$C_{^{12}\text{C}, m} = \frac{I_{^{12}\text{C}, m}}{I_{^{13}\text{C}, m}} \cdot C_{^{13}\text{C}, m}^{\text{IS}}$$

其中内标提取液中的精确浓度 $C_{^{13}\text{C}, m}^{\text{IS}}$ 预先通过 **149 种极性代谢物外标库**（分 7 个标准池，8 个浓度梯度：$1\,\mu\text{M}$ 至 $5\text{ mM}$）完成标定。

- **双轨覆盖与复现性验证**：在 149 种目标代谢物中，**70 种**通过稳定同位素稀释实现**严格绝对定量**（检测下限 LOD 为 $100\text{ nM}\text{–}3\,\mu\text{M}$）；其余在酵母提取物中未检出的代谢物（正文述 79 种，Methods 过滤线性 $r^2 \ge 0.95$ 后保留 **74 种**）则以保留时间相近的同位素标记氨基酸归一化峰面积，结合外标曲线进行**半定量**。各独立实验批次最终稳定定量 **$104\text{–}136$ 种**代谢物（其中核心比较覆盖 $>118$ 种）。在 6 例 PDAC TIF 的日间重复检测中（Figure 1 – figure supplement 1），两种方法跨越 5 个数量级均表现出极高相关性（稳定同位素稀释 Pearson $r = 0.9536$；外标法 $r = 0.9516$），且在低丰度区间（$<10\,\mu\text{M}$），同位素稀释法的日间精密度显著优于外标法。

```mermaid
flowchart LR
    A["安乐死与快速解剖<br/>(<1 min 解剖肿瘤 + 心脏穿刺采血)"] --> B["前处理防污染<br/>(150 mM NaCl 漂洗 <30 s + 滤纸吸干)"]
    B --> C["温和低速离心<br/>(20 μm 尼龙滤网, 106 × g, 4 °C, 10 min)"]
    C --> D["收集 5–30 μL TIF<br/>(LDH 质控: 总活性 < 1% 全瘤裂解液)"]
    D --> E["代谢物提取与内标混合<br/>(5 μL 样本 + 45 μL 75:25:0.1 提取液<br/>含 13C 酵母提取物 + 13 种纯品内标)"]
    E --> F["LC-MS 分离检测<br/>(ZIC-pHILIC 柱 + QExactive Orbitrap<br/>70–1000 m/z, 70,000 分辨率)"]
    F --> G1["70 种绝对定量<br/>(12C/13C 峰面积比, 消除基质效应)"]
    F --> G2["74 种外标半定量<br/>(邻近 RT 内标归一化, r² ≥ 0.95)"]
```

| 方法学模块 | 关键实验参数（严格提取自原文 Methods） | 质控标准 / 技术意义 |
| :--- | :--- | :--- |
| **动物处死与采血** | 颈椎脱臼安乐死；心脏穿刺采血入 EDTA 管；$845 \times g$、$4\,^\circ\text{C}$ 离心 $10\text{ min}$ | 避免麻醉剂引起的循环代谢谱漂移（Fig. 2-S1） |
| **TIF 离心分离** | $<1\text{ min}$ 解剖；$150\text{ mM NaCl}$ 漂洗 $<30\text{ s}$；$20\,\mu\text{m}$ 尼龙滤网；**$106 \times g$、$4\,^\circ\text{C}$、$10\text{ min}$** | 得率 $5\text{–}30\,\mu\text{L}$（75% PDAC 肿瘤成功）；准备全程 $\sim 2\text{ min}$ |
| **防裂解验证** | $340\text{ nm}$ NADH 吸光度法测 LDH 酶活（TIF 1:10 稀释，血浆原液，全瘤 $10\text{ mg/mL}$ 匀浆） | 整管 TIF 总 LDH 活性 **$<1\%$ 全瘤裂解液**（无明显胞内污染） |
| **极性代谢物提取** | $5\,\mu\text{L}$ 样品 + $45\,\mu\text{L}$ 乙腈:甲醇:甲酸（$75:25:0.1$）含内标；$4\,^\circ\text{C}$ 涡旋 $10\text{ min}$；$15,000 \times g$ 离心 $10\text{ min}$ | 沉淀蛋白与不溶物，取 $20\,\mu\text{L}$ 上清，进样 $2\,\mu\text{L}$ |
| **液相色谱条件** | Dionex Ultimate 3000 UPLC；ZIC-pHILIC 柱（$2.1 \times 150\text{ mm}, 5\,\mu\text{m}$）+ 保护柱；流速 $0.150\text{ mL/min}$ | 流动相 A：$20\text{ mM}$ 碳酸铵 + $0.1\%$ 氨水；B：乙腈；$28\text{ min}$ 梯度 |
| **高分辨质谱条件** | QExactive Orbitrap；HESI 极性切换全扫描；$70\text{–}1000\text{ }m/z$；分辨率 $70,000$；AGC $1\times 10^6$；max IT $20\text{ ms}$ | XCalibur 2.2 鉴定（$5\text{ ppm}$ 质量精度，$0.5\text{ min}$ RT 窗口） |
| **定量覆盖与精密度** | 149 种标准库（7 池，$1\,\mu\text{M}\text{–}5\text{ mM}$）；70 种同位素稀释绝对定量 + 74 种外标半定量 | LOD $100\text{ nM}\text{–}3\,\mu\text{M}$；日间 Pearson $r = 0.9536$（SID） |

![sullivan2019_fig1](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig1.webp)

**Figure 1 逐 Panel 精讲**：
- **Panel A（TIF 分离流程示意图）**：呈现了从肿瘤快速解剖称重（$<2\text{ min}$）、生理盐水漂洗（$<30\text{ s}$）到 $20\,\mu\text{m}$ 滤网 $106 \times g$、$4\,^\circ\text{C}$ 离心 $10\text{ min}$ 收集 TIF，以及同步采集配对血浆的标准化操作。
- **Panel B（LDH 防细胞裂解质控，n = 3）**：纵轴为相对于全瘤裂解液（设为 1.0）的 LDH 活性分数。可见全管 TIF 的总 LDH 活性平均值仅约 $0.005$（$<0.01$，即 $<1\%$），虽高于等体积血浆（约 $0.0002\text{–}0.0003$），但远低于机械破膜阈值。
- **Panel C（基质效应实证，n = 19 血浆, n = 6 纯水）**：展示了 70 种 $^{13}\text{C}$ 内标在纯水与血浆中峰面积比值的 $\log_2$ 分布。绝大多数点显著偏离 $y = 0$（多数位于 $+0.5$ 至 $+5.5$ 之间，即血浆存在严重离子抑制），直接宣告“纯水外标曲线定量复杂体液”的不可靠性。
- **Panel D（稳定同位素稀释定量原理图）**：以全 $^{13}\text{C}$ 碳源培养酵母获得未知浓度的 $^{13}\text{C}$ 代谢物库，先经 149 种 $^{12}\text{C}$ 化学标准品标定其绝对浓度，再定量掺入 TIF/血浆样本中，经 LC-MS 同步检测共洗脱的 $^{12}\text{C}$（黑峰）与 $^{13}\text{C}$（红峰）离子流面积比。


## 三、PDAC 肿瘤间质液 vs 循环血浆：打破“全面饥饿”教条的营养景观

![sullivan2019_illust2_pdac_tif_vs_plasma_culture](../attachments/Zotero/sullivan2019Quantification/sullivan2019_illust2_pdac_tif_vs_plasma_culture.webp)

> [!tip] 原理插图导读
> 本图浓缩了 Figure 2 的核心颠覆性发现：**上方**从微循环物理屏障切入，解释了为何 PDAC 仅约 30% 功能性血管与高实体应力会将其 TIF 塑造成独立于血浆的代谢隔室；**下方三栏**将 PDAC TIF 代谢物划分为“显著耗竭组（精氨酸最剧烈，次为色氨酸、胱氨酸、葡萄糖与丙酮酸）”、“维持稳定组（谷氨酰胺与丙氨酸并未耗竭，直接推翻体外推演假设）”与“显著富集组（谷氨酸、天冬氨酸、甘氨酸、鸟氨酸）”；**底部警示条**则将体内实测浓度与传统 RPMI-1640/DMEM 培养基的超高浓度配方并置对比，揭示了体外药敏伪像的根源。

### 3.1 全局代谢谱分离与代谢物三极分化（Figure 2）

对 7 例自发 $KP^{-/-}C$ PDAC 小鼠的 TIF 与 18 例血浆样本的 136 种代谢物进行无监督层级聚类（Euclidean 距离 + Ward 算法，数据经 auto-scaling 标准化）与主成分分析（PCA）后，**PDAC TIF 与血浆沿 PC1（解释 33.4% 方差）实现完全无重叠分离**（Figure 2A–B）。为排除 TIF 与血浆间基质效应（Figure 2-S2）对 74 种外标半定量代谢物的干扰，作者仅保留 **62 种稳定同位素稀释绝对定量代谢物**重新聚类，二者依然彻底分离（Figure 2 – figure supplement 3），确证肿瘤间质液的化学微环境与循环系统存在本质鸿沟。

进一步通过火山图（Figure 2C，筛选阈值：$\text{FC} > 1.5$ 且 $p < 0.01$）与单代谢物散点定量（Figure 2D–J），PDAC TIF 呈现出高度选择性而非“一刀切”的营养重塑格局：

1. **显著耗竭组（TIF 显著低于血浆）⭐**：
   - **精氨酸（Arginine）**：==PDAC TIF 中耗竭最极端的代谢物==（Figure 2C 左上角最高点，$-\log_{10}p > 8$）。血浆均值约 $131\,\mu\text{M}$，而在 PDAC TIF 中骤降至**几乎完全耗竭（接近 $0\text{–}3\,\mu\text{M}$，$p < 0.0001$，Figure 2H）**。
   - **色氨酸（Tryptophan）与胱氨酸（Cystine）**：二者均为维持抗肿瘤 T 细胞活化与抗氧化防御的关键氨基酸。色氨酸由血浆约 $82\,\mu\text{M}$ 降至 TIF 约 $31\,\mu\text{M}$（降幅 $>60\%$，$p = 0.0001$，Figure 2G）；胱氨酸由血浆约 $96\,\mu\text{M}$ 降至 TIF 约 $51\,\mu\text{M}$（降幅近半，$p = 0.0095$，Figure 2I）。
   - **葡萄糖（Glucose）与丙酮酸（Pyruvate）**：与肿瘤高糖酵解特征一致，葡萄糖由血浆约 $8.2\text{ mM}$（$8200\,\mu\text{M}$）显著下降至 PDAC TIF 约 $4.3\text{ mM}$（$4300\,\mu\text{M}$，$p = 0.0120$，Figure 2D），但==仍维持在毫摩尔（mM）级别，远非绝对耗竭==；丙酮酸在火山图中亦呈现显著耗竭（Figure 2C）。
2. **维持稳定/未耗竭组（颠覆体外推演的核心发现）⭐**：
   - **谷氨酰胺（Glutamine）**：尽管体外培养的 PDAC 细胞以极高速率消耗谷氨酰胺，学界长期假设肿瘤微环境处于谷氨酰胺饥饿状态，但实测显示 **PDAC TIF 中谷氨酰胺浓度（约 $810\,\mu\text{M}$）与循环血浆（约 $850\,\mu\text{M}$）无统计学差异（$p = 0.8239$，Figure 2E）**！
   - **丙氨酸（Alanine）与支链氨基酸（BCAAs）**：前期研究认为胰腺星状细胞需通过自噬分泌丙氨酸以拯救匮乏的 PDAC 细胞（Sousa et al., 2016），然而实测表明丙氨酸在血浆（约 $850\,\mu\text{M}$）与 PDAC TIF（约 $1120\,\mu\text{M}$，$p = 0.0740$，Figure 2F）中均高度充沛；讨论部分同时明确指出，**无论原位还是皮下 PDAC，谷氨酰胺、丙氨酸与支链氨基酸均未出现显著耗竭**。
3. **显著富集组（TIF 显著高于血浆）**：
   - **鸟氨酸（Ornithine）**：由血浆约 $195\,\mu\text{M}$ 显著升至 PDAC TIF 约 $310\,\mu\text{M}$（$p = 0.0452$，Figure 2J）。==精氨酸的近乎归零与鸟氨酸的同步飙升形成严格的底物-产物镜像==，强有力指向微环境中高活性的局部**精氨酸酶（Arginase）**水解反应（$\text{L-Arginine} + \text{H}_2\text{O} \xrightarrow{\text{ARG1/2}} \text{L-Ornithine} + \text{Urea}$）。
   - **谷氨酸（Glutamate）、天冬氨酸（Aspartate）与甘氨酸（Glycine）**：三者在火山图右侧高度富集（Figure 2C，$\log_2\text{FC} \approx +2\text{ 至 }+4$），与癌细胞活跃分泌谷氨酸（经 xCT 转运体换入胱氨酸）及甘氨酸外排（Jain et al., 2012; Hosios et al., 2016）的代谢特征吻合。
   - **乳酸（Lactate）**：本预印本 Figure 2 未单独列出原位 PDAC TIF 与血浆的乳酸散点图，但在 Figure 6E 中实测皮下 LUAD TIF 的乳酸高达 **$8.5\text{–}9.8\text{ mM}$（$8500\text{–}9800\,\mu\text{M}$）**，显著高于小鼠生理血浆乳酸水平（通常 $\sim 1\text{–}3\text{ mM}$ `[背景补充]`）。

### 3.2 核心定量对比表：PDAC TIF vs 循环血浆 vs 传统标准培养基

> [!warning] 单位与数据来源严谨性提示
> 下表中 PDAC TIF 与小鼠血浆的浓度均值系依据原文 Figure 2D–J（原位 $KP^{-/-}C$ PDAC, $n=7$ TIF, $n=18$ Plasma）及 Figure 6D–H（皮下 LUAD）散点图刻度精密读出，精确 $p$ 值直接摘自原文图示；因本预印本正文未附 Supplementary Source Data 表格且未直接测定标准培养基，**RPMI-1640 与 DMEM 浓度标注为 `[背景补充]` 标准商业配方数值**，供读者直观审视体外培养体系的严重非生理偏差。

| 代谢物 | 类别与变化方向（PDAC TIF vs 血浆） | 小鼠血浆浓度（原文 Fig. 2） | 原位 PDAC TIF 浓度（原文 Fig. 2） | 原文 $p$ 值 | RPMI-1640 配方 `[背景补充]` | DMEM (高糖) 配方 `[背景补充]` | 体外培养偏差倍数与生物学警示 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **精氨酸 (Arg)** | ⭐⭐ 极端耗竭（$\downarrow\downarrow\downarrow$） | $\sim 131\,\mu\text{M}$ | **接近 $0\text{–}3\,\mu\text{M}$** | $p < 0.0001$ | $1150\,\mu\text{M}$ | $400\,\mu\text{M}$ | 培养基高出体内 PDAC TIF **$>100\text{–}300$ 倍**，完全掩盖尿素循环与巨胞饮需求 |
| **色氨酸 (Trp)** | ⭐ 显著耗竭（$\downarrow\downarrow$） | $\sim 82\,\mu\text{M}$ | **$\sim 31\,\mu\text{M}$** | $p = 0.0001$ | $25\,\mu\text{M}$ | $78\,\mu\text{M}$ | DMEM 掩盖微环境色氨酸剥夺对 T 细胞的抑制效应 |
| **胱氨酸 (Cystine)** | ⭐ 显著耗竭（$\downarrow$） | $\sim 96\,\mu\text{M}$ | **$\sim 51\,\mu\text{M}$** | $p = 0.0095$ | $208\,\mu\text{M}$ | $200\,\mu\text{M}$ | 培养基高出 TIF **$\sim 4$ 倍**，人为放大 xCT 谷氨酸外排与谷氨酰胺依赖（Muir et al., 2017） |
| **葡萄糖 (Glc)** | 显著下降但仍处 mM 级（$\downarrow$） | $\sim 8.2\text{ mM}$ | **$\sim 4.3\text{ mM}$** | $p = 0.0120$ | $11.1\text{ mM}$ | $25.0\text{ mM}$ | 高糖 DMEM 高出 TIF 近 **6 倍**，但体内并未完全无糖 |
| **谷氨酰胺 (Gln)** | ⭐⭐ 维持稳定（$\approx$） | $\sim 850\,\mu\text{M}$ | **$\sim 810\,\mu\text{M}$** | $p = 0.8239$ | $2.05\text{ mM}$ | $4.0\text{ mM}$ | 培养基高出体内 $2.5\text{–}5$ 倍；体内**未耗竭**，打破体外假设 |
| **丙氨酸 (Ala)** | 维持充沛/略升（$\approx / \uparrow$） | $\sim 850\,\mu\text{M}$ | **$\sim 1120\,\mu\text{M}$** | $p = 0.0740$ | $0\,\mu\text{M}$ | $0\,\mu\text{M}$ | 传统培养基完全缺失丙氨酸，而体内 TIF 超过 $1\text{ mM}$ |
| **鸟氨酸 (Orn)** | ⭐ 显著富集（$\uparrow$） | $\sim 195\,\mu\text{M}$ | **$\sim 310\,\mu\text{M}$** | $p = 0.0452$ | $0\,\mu\text{M}$ | $0\,\mu\text{M}$ | 精氨酸酶活性的直接化学指纹，培养基中缺失 |
| **谷氨酸 (Glu)** | ⭐ 显著富集（$\uparrow\uparrow$） | 本预印本未单列散点图 | 火山图 $\log_2\text{FC} \approx +3.5$（皮下 LUAD $\sim 0.9\text{–}1.25\text{ mM}$） | $p < 10^{-5}$（Fig. 2C） | $136\,\mu\text{M}$ | $0\,\mu\text{M}$ | TIF 谷氨酸可达毫摩尔级，显著高于常规培养基 |
| **天冬氨酸 / 甘氨酸** | 显著富集（$\uparrow\uparrow$） | 本预印本未单列散点图 | 火山图 $\log_2\text{FC} \approx +2.5\text{–}3.5$ | $p < 10^{-4}$（Fig. 2C） | Asp $150\,\mu\text{M}$ / Gly $133\,\mu\text{M}$ | Asp $0$ / Gly $400\,\mu\text{M}$ | 肿瘤微环境中非必需氨基酸局部蓄积 |
| **乳酸 (Lactate)** | 富集（皮下 LUAD Fig. 6E） | 本预印本未单列（生理 $\sim 1\text{–}3\text{ mM}$ `[背景补充]`） | 原位 PDAC 未单列；皮下 LUAD **$\sim 8.5\text{–}9.8\text{ mM}$** | — | $0\text{ mM}$ | $0\text{ mM}$ | 体内实体瘤长期处于高乳酸微环境 |

![sullivan2019_fig2](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig2.webp)

**Figure 2 逐 Panel 精讲**：
- **Panel A–B（全局聚类与 PCA，136 种代谢物）**：热图（row z-score）与 PCA 得分图（PC1 = 33.4%，PC2 = 12.4%）清晰显示 7 例原位 PDAC TIF（红）与 18 例配对血浆（绿）彻底分群；且热图上半部大片红色条带直指大量代谢物在 TIF 中反而是**富集**而非耗竭的。
- **Panel C（火山图）**：横轴为 $\log_2(\text{TIF/Plasma})$，纵轴为 $-\log_{10}(p)$，虚线界定 $\text{FC}=1.5$ 与 $p=0.01$。左侧显著耗竭代表为 `arginine`、`pyruvate`、`tryptophan`、`glucose`；右侧显著富集代表为 `glutamate`、`aspartate`、`glycine`；而 `glutamine` 紧贴原点附近（无差异）。
- **Panel D–J（7 种关键代谢物绝对浓度散点图）**：分别定量呈现葡萄糖（$p=0.0120$）、谷氨酰胺（$p=0.8239$）、丙氨酸（$p=0.0740$）、色氨酸（$p=0.0001$）、精氨酸（$p<0.0001$）、胱氨酸（$p=0.0095$）与鸟氨酸（$p=0.0452$）。需留意原预印本 Figure 2 Legend 第 530–531 行对子图字母标号存在微小笔误（将 Panel F/G/H/J 顺序写错），图中实际标注为：**D=Glucose, E=Glutamine, F=Alanine, G=Tryptophan, H=Arginine, I=Cystine, J=Ornithine**，本笔记已按原图严格勘误。


## 四、解构 TIF 营养组成的五大候选因素：三强两弱调控层级

建立定量图谱后，作者在同基因背景（C57BL/6J）小鼠模型中，系统检验了**肿瘤体积、解剖位置、宿主饮食、组织起源与癌细胞基因型**五大变量对 TIF 代谢组成的权重。

![sullivan2019_illust3_tif_determinants_matrix](../attachments/Zotero/sullivan2019Quantification/sullivan2019_illust3_tif_determinants_matrix.webp)

> [!tip] 原理插图导读
> 本图将 Sullivan et al. 测试的五个变量归纳为**“三强两弱”调控层级**。上排三张彩色卡片代表能够驱动全局 TIF 代谢谱发生显著聚类分离的三大主导因素（解剖微环境、组织起源、宿主饮食）；下排两张灰蓝卡片代表未引起全局 TIF 分离的两大非主导因素（终末期肿瘤体积、单一 *Keap1* 基因缺失）。注：卡片 3 右侧的回归方程 $\text{slope} = 0.9511,\; R^2 = 0.7969$ 在原文 Figure 4D 中对应**两种饮食条件下“TIF/血浆浓度比值”之间的线性回归**（而非单次 TIF 对血浆的直接回归），其物理含义是饮食改变血浆浓度后，以近乎恒定的缩放系数等比例传导至 TIF。

```mermaid
flowchart TD
    Root["实体瘤间质液 (TIF) 稳态代谢谱<br/>(由血浆灌注输入 + 微环境全细胞消耗/分泌共同决定)"]
    
    Root --> Strong["强决定因素 (全局 PCA & 聚类显著分离)"]
    Root --> Weak["弱/非主导因素 (全局 PCA & 聚类无显著分离)"]
    
    Strong --> F1["1. 解剖位置 / 微环境<br/>(原位 KP-/-C PDAC vs 皮下 PDAC)"]
    F1 --> F1D["原位富含髓系抑制细胞 & 致密基质<br/>→ Arg / Trp / Cystine 深度耗竭<br/>皮下模型三者显著回升"]
    
    Strong --> F2["2. 肿瘤组织起源<br/>(相同 Kras/p53 & 皮下部位: PDAC vs LUAD)"]
    F2 --> F2D["表观遗传记忆与谱系代谢差异<br/>→ BCAA (Leu/Val/BCKAs) 与硫醇代谢<br/>(GSH, 2-HB, MTA) 显著分化"]
    
    Strong --> F3["3. 宿主饮食干预<br/>(标准天然饲料 vs 纯化氨基酸配方饲料)"]
    F3 --> F3D["改变体循环血浆营养浓度<br/>→ 按恒定缩放因子传导至 TIF<br/>(TIF/Plasma 比值回归斜率 = 0.9511)"]
    
    Weak --> F4["4. 终末期肿瘤体积<br/>(0.78–1.22 g 小瘤 vs 1.24–1.71 g 大瘤)"]
    F4 --> F4D["终末期体积范围内无显著差异<br/>(注: 早期小病灶仍待探索)"]
    
    Weak --> F5["5. 单一癌细胞基因型<br/>(皮下 LUAD: sgKeap1 vs sgControl)"]
    F5 --> F5D["Keap1 缺失虽重塑胞内代谢<br/>但皮下 TIF 全局重叠且 Glu 反降<br/>→ 稳态浓度 ≠ 消耗/分泌通量"]
```

### 4.1 强决定因素一：解剖微环境/位置（原位 PDAC vs 皮下 PDAC，Figure 3）

作者将源自 $KP^{-/-}C$ 小鼠的同基因 PDAC 细胞系（AL1376，接种 $1\times 10^5$ 细胞于 $100\,\mu\text{L}$ Matrigel）皮下移植至 C57BL/6J 小鼠侧腹，待瘤体长至 $\sim 1\text{ cm}^3$（约 4 周）收集 TIF，与原位自发 $KP^{-/-}C$ PDAC TIF（$n=7$ vs $n=5$，共定量 123 种代谢物）对比。

- **全局显著分化**：PCA（PC1 = 33.3%，PC2 = 27.9%）与层级聚类将原位 PDAC 与皮下 PDAC 彻底分开（Figure 3B–C）。
- **免疫关键氨基酸在皮下模型中“失真回升” ⭐**：原位 PDAC 中深度耗竭的三大免疫代谢限制性氨基酸，在同基因皮下移植瘤中均显著升高——**色氨酸**由原位 $\sim 31\,\mu\text{M}$ 升至皮下 $\sim 102\,\mu\text{M}$（$p = 0.0001$，Figure 3D）；**精氨酸**由原位近乎 $0\,\mu\text{M}$ 升至皮下 $\sim 104\,\mu\text{M}$（$p = 0.0386$，Figure 3E）；**胱氨酸**由原位 $\sim 52\,\mu\text{M}$ 升至皮下 $\sim 111\,\mu\text{M}$（$p = 0.0479$，Figure 3F）。
- **机制解读与实验警示**：作者审慎指出，该对比虽存在“自发瘤 vs 移植瘤”的潜在混杂，但原位胰腺肿瘤富含髓系抑制细胞（MDSCs）与致密基质，而皮下移植瘤基质浸润稀疏且血管化更佳。这一发现对临床前研究发出严厉警示：==皮下异位移植 PDAC 模型无法复现原位胰腺癌的免疫抑制性代谢微环境==，在皮下瘤中评估精氨酸/色氨酸相关靶向药或免疫疗法极易产生假阳性或假阴性。

![sullivan2019_fig3](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig3.webp)

**Figure 3 逐 Panel 精讲**：Panel A 展示原位 $KP^{-/-}C$ PDAC 与同基因皮下移植 PDAC 对照设计；Panel B–C 经 123 种代谢物 PCA 与聚类证实解剖位置强烈重塑 TIF；Panel D–F 定量揭示色氨酸、精氨酸与胱氨酸在皮下 PDAC TIF 中显著高于原位 PDAC TIF。

### 4.2 强决定因素二：宿主饮食干预（标准天然饲料 vs 纯化氨基酸饲料，Figure 4）

既然 TIF 如同半封闭蓄水池，上游体循环的营养波动能否穿透血管屏障传导至肿瘤内部？作者将皮下移植相同 PDAC 细胞的小鼠分为两组，分别自由采食**标准鼠粮（Standard mouse chow，源自天然动植物蛋白）**与**纯化氨基酸配方饲料（Defined amino acid diet，以纯化游离氨基酸替代整蛋白）**（$n=5$ vs $n=3$，定量 123 种代谢物；注：本预印本未进行高脂或低蛋白饮食实验，相关内容属原文未报告）。

- **饮食显著重塑 TIF**：PCA（PC1 = 47.7%，PC2 = 20.2%）与层级聚类清晰区分两种饮食组的皮下 PDAC TIF（Figure 4B–C）。
- **恒定缩放定律（Scaling Law）⭐**：为了检验饮食究竟是通过改变循环血浆供给，还是通过间接改变肿瘤局部耗能来重塑 TIF，作者计算了每种代谢物在两种饮食下的 $\text{TIF/Plasma}$ 浓度比值并做线性回归（Figure 4D）：

$$\left(\frac{C_{\text{TIF}}}{C_{\text{Plasma}}}\right)_{\text{chow}} \approx 0.9511 \times \left(\frac{C_{\text{TIF}}}{C_{\text{Plasma}}}\right)_{\text{defined}}, \qquad r = 0.8927,\quad R^2 = 0.7969$$

回归斜率极其接近 $1.0$（$0.9511$）！这表明==虽然每种代谢物在跨血管进入 TIF 时都有其特有的固定缩放系数（由该分子的局部消耗与渗透率决定），但饮食干预并不会大幅改写这一缩放系数，而是直接通过改变体循环血浆水平，将营养变化等比例“映射”进入肿瘤间质液==。这为“通过精准饮食干预（Dietary intervention）调控特定氨基酸水平以增敏放化疗或靶向治疗”提供了直接的定量药代动力学依据。

![sullivan2019_fig4](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig4.webp)

**Figure 4 逐 Panel 精讲**：Panel A 展示同一皮下 PDAC 模型接受标准鼠粮 vs 纯化氨基酸配方饲料的对照设计；Panel B–C 显示 123 种代谢物在两组 TIF 中显著分群（PC1 高达 47.7%）；Panel D 在双对数坐标下绘制两组 $\text{TIF/Plasma}$ 比值的相关性，斜率 $0.9511$、$R^2=0.7969$ 证明了饮食通过循环浓度传导至 TIF 的线性缩放机制。

### 4.3 强决定因素三：肿瘤组织起源（皮下 PDAC vs 皮下 LUAD，Figure 5）

为剥离基因型与解剖部位的混杂，作者将**驱动突变完全相同（$Kras^{G12D/+}; Trp53^{-/-}$）**但起源组织不同的两种小鼠癌细胞——胰腺导管腺癌（PDAC）与[[肺腺癌|Lung Adenocarcinoma, LUAD]]——同样移植至 C57BL/6J 小鼠皮下（$n=5$ PDAC vs $n=10$ LUAD，定量 104 种代谢物）。

- **谱系印记重塑微环境**：尽管基因型与生长部位完全一致，PDAC 与 LUAD 皮下瘤的 TIF 在 PCA（PC1 = 39.4%，PC2 = 20.4%）与层级聚类中截然分离（Figure 5B–C）；仅使用 66/67 种稳定同位素稀释定量代谢物时分群依然稳健（Figure 5 – figure supplement 1）。
- **两大核心分化通路（Figure 5D 火山图）⭐**：
  1. **[[支链氨基酸|Branched-Chain Amino Acids, BCAAs]]及其酮酸代谢物**：**缬氨酸（Valine）**、**3-甲基-2-氧代丁酸（3-methyl-2-oxobutyrate，缬氨酸酮酸）**与**3-甲基-2-氧代戊酸（3-methyl-2-oxopentanoate，异亮氨酸酮酸）**在 **LUAD TIF 中显著富集**，而**亮氨酸（Leucine）**在 PDAC TIF 中相对偏高。这与 Vander Heiden 团队此前在 *Science*（Mayers et al., 2016）的发现高度呼应——即 $Kras$ 驱动的肺癌与胰腺癌因组织起源的表观遗传记忆不同，对 BCAA 氮源的摄取与转氨利用存在本质分化。
  2. **硫醇与含硫代谢网络（Thiol/Sulfur metabolism）**：**还原型谷胱甘肽（GSH）**与**甲硫腺苷（Methylthioadenosine, MTA）**在 LUAD TIF 中显著富集，而**2-羟基丁酸（2-hydroxybutyrate，转硫途径与谷胱甘肽合成压力的经典标志物）**及**胱氨酸（Cystine）**在 PDAC TIF 中显著升高。

![sullivan2019_fig5](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig5.webp)

**Figure 5 逐 Panel 精讲**：Panel A 为严格控制基因型（$Kras/p53$）与解剖位置（皮下）的 PDAC vs LUAD 组织起源对比设计；Panel B–C 显示 104 种代谢物驱动两组完全分群；Panel D 仅基于同位素稀释绝对定量数据绘制火山图，左侧富集于 LUAD TIF（GSH、MTA、3-methyl-2-oxopentanoate、3-methyl-2-oxobutyrate、valine），右侧富集于 PDAC TIF（2-hydroxybutyrate、leucine、cystine）。

### 4.4 弱/非主导决定因素：终末期肿瘤体积与单一癌细胞基因型（Figure 2-S4 & Figure 6）

1. **终末期肿瘤体积（Figure 2 – figure supplement 4）**：将终末期原位 PDAC（总质量范围 $0.31\text{–}2.81\text{ g}$）按重量分为大瘤组（$1.24\text{–}1.71\text{ g}, n=4$）与小瘤组（$0.78\text{–}1.22\text{ g}, n=3$），基于 136 种代谢物的 PCA 显示两组高度重叠，说明至少在终末期 PDAC 体积区间内，肿瘤大小并非决定 TIF 代谢组成的主导因子（早期微小病灶是否不同仍需后续研究）。
2. **单一肿瘤基因型——*Keap1* 缺失（Figure 6）⭐**：*Keap1* 失活突变在人类肺癌中高频发生，可解除对转录因子 NRF2 的泛素化降解，强力上调胱氨酸/谷氨酸逆向转运体 xCT（SLC7A11）及抗氧化程序，使癌细胞在体外表现出剧烈的谷氨酸外排、胱氨酸高摄取及高度依赖谷氨酰胺分解代谢（Romero et al., 2017; Sayin et al., 2017；注：本预印本仅测试了 *Keap1* 缺失，未涉及 *Lkb1* 突变，属原文未报告）。作者将同基因 *Keap1* 野生型（`sgControl`, $n=10$）与敲除型（`sgKeap1`, $n=8$）LUAD 细胞移植至小鼠皮下，测定 131 种 TIF 代谢物：
   - **令人意外的阴性全局结果**：PCA（PC1 = 31.5%，PC2 = 15.2%）与层级聚类显示 `sgControl` 与 `sgKeap1` 的 TIF 完全混杂，无显著全局分离（Figure 6B–C）。
   - **违背体外预期的单代谢物精细读数**：体外预测 `sgKeap1` 应导致 TIF 中谷氨酸与乳酸升高、葡萄糖/谷氨酰胺/胱氨酸下降；然而实测结果却大相径庭——**乳酸（$p = 0.1823$）、谷氨酰胺（$p = 0.1228$）与胱氨酸（$p = 0.7943$）均无显著差异**；**葡萄糖在 `sgKeap1` TIF 中反而略高**（$\sim 5.4\text{ mM}$ vs $\sim 3.4\text{ mM}$，$p = 0.0296$，Figure 6D）；最反直觉的是，**谷氨酸在 `sgKeap1` TIF 中反而显著低于对照组**（$\sim 890\,\mu\text{M}$ vs $\sim 1250\,\mu\text{M}$，$p = 0.0059$，Figure 6G）！

> [!warning] 核心动力学警示：为何 TIF 稳态浓度绝对不能直接等同于肿瘤代谢通量？
> 这一反直觉现象的根源在于单隔室质量平衡方程。设肿瘤间质液中某代谢物 $m$ 的稳态浓度为 $C_{\text{TIF}}$，血浆输入浓度为 $C_{\text{Plasma}}$，血管跨壁交换速率常数为 $k_{\text{ex}}$，微环境中所有细胞（癌细胞 + 基质/免疫细胞）的净消耗速率之和为 $J_{\text{net}}$，则稳态时满足：
> $$\frac{dC_{\text{TIF}}}{dt} = k_{\text{ex}}\left(C_{\text{Plasma}} - C_{\text{TIF}}\right) - \sum_{i \in \{\text{cancer, stroma, immune}\}} J_{\text{net}, i} = 0 \implies C_{\text{TIF}} = C_{\text{Plasma}} - \frac{\sum J_{\text{net}, i}}{k_{\text{ex}}}$$
> 由此可见，**静态的 $(C_{\text{Plasma}} - C_{\text{TIF}})$ 浓度差不仅取决于癌细胞的净通量，还同时受非癌细胞代谢贡献与未知的局部血管交换速率 $k_{\text{ex}}$ 调制**。因此，Sullivan et al. 明确警示：绝不能仅凭 TIF 相对血浆的升降去反推肿瘤的消耗或分泌速率；要测定真实的体内净消耗/释放通量，必须依赖**动静脉浓度差（Arteriovenous difference）结合血流量测定**。

![sullivan2019_fig6](../attachments/Zotero/sullivan2019Quantification/sullivan2019_fig6.webp)

**Figure 6 逐 Panel 精讲**：Panel A 展示 `sgControl` 与 `sgKeap1` 同基因皮下 LUAD 移植设计；Panel B–C 显示 131 种代谢物在两组间完全重叠、无法按基因型聚类；Panel D–H 展示 5 种核心预期受 Keap1/NRF2 调控代谢物的绝对浓度（D=Glucose $p=0.0296$，E=Lactate $p=0.1823$，F=Glutamine $p=0.1228$，G=Glutamate $p=0.0059$，H=Cystine $p=0.7943$），彻底推翻了“癌细胞固有突变必然直接改写整体 TIF 稳态”的简单线性假设。

### 4.5 五大决定因素系统对照总表

| 评估维度 | 对照实验设计（均为 C57BL/6J 背景） | 样本量 ($n$) | 定量代谢物数 | 全局 PCA / 聚类效应 | 代表性差异代谢物与核心结论 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **解剖位置 / 微环境** | 原位自发 $KP^{-/-}C$ PDAC vs 同基因皮下 PDAC (AL1376) | 原位 7 vs 皮下 5 | 123 | **⭐⭐ 强分离** (PC1 33.3%, PC2 27.9%) | 原位 Arg、Trp、Cystine 深度耗竭；皮下显著回升，提示皮下模型失真 |
| **宿主饮食干预** | 皮下 PDAC：标准天然鼠粮 vs 纯化氨基酸配方饲料 | 标准 5 vs 配方 3 | 123 | **⭐⭐ 强分离** (PC1 47.7%, PC2 20.2%) | $\text{TIF/Plasma}$ 比值跨饮食呈强线性（斜率 $0.9511$，$R^2=0.7969$），饮食经循环传导 |
| **肿瘤组织起源** | 同为皮下 & $Kras/p53$ 突变：PDAC vs LUAD | PDAC 5 vs LUAD 10 | 104（SID 66/67） | **⭐⭐ 强分离** (PC1 39.4%, PC2 20.4%) | BCAA 及其酮酸（Val、Leu、BCKAs）与硫醇代谢（GSH、2-HB、MTA、Cystine）分化 |
| **终末期肿瘤体积** | 原位 $KP^{-/-}C$ PDAC：大瘤 ($1.24\text{–}1.71\text{ g}$) vs 小瘤 ($0.78\text{–}1.22\text{ g}$) | 大瘤 4 vs 小瘤 3 | 136 | **无显著分离** (PC1 34.2%, PC2 24.9%) | 终末期体积跨度内 TIF 代谢稳态保持相对稳定 |
| **单一肿瘤基因型** | 同为皮下 LUAD：`sgControl` vs `sgKeap1` | 对照 10 vs 敲除 8 | 131 | **无显著分离** (PC1 31.5%, PC2 15.2%) | 预期变化的 Lac/Gln/Cystine 无差异，Glu 反降（$p=0.0059$），证明稳态浓度 $\neq$ 通量 |


## 五、深层生物学启示：微环境营养耗竭的“双刃剑”与生理拟态培养基革命

![sullivan2019_illust4_immunometabolism_adaptation](../attachments/Zotero/sullivan2019Quantification/sullivan2019_illust4_immunometabolism_adaptation.webp)

> [!tip] 原理插图导读
> 本图从“肿瘤进化适应”与“免疫微环境逃逸”双重视角，阐明了原位 PDAC TIF 中精氨酸、色氨酸与胱氨酸深度耗竭的深层生理意义。**左侧**解析了 PDAC 癌细胞在精氨酸近乎归零的绝境下，如何通过保留功能性尿素循环（ASS1/ASL 催化瓜氨酸+天冬氨酸从头合成精氨酸）与激活巨胞饮作用（吞噬降解胞外蛋白）实现双重自救；**右侧**则揭示了大量浸润的髓系抑制细胞（MDSC/TAM）如何通过高表达 ARG1（水解精氨酸生成高达 $\sim 310\,\mu\text{M}$ 的鸟氨酸）、IDO1（消耗色氨酸）及掠夺胱氨酸，筑起一道令浸润 T 细胞耗竭失能的代谢免疫抑制屏障。

### 5.1 PDAC 应对“极低精氨酸”的进化代谢策略：为何不沉默尿素循环？

在人类多数实体瘤中，癌细胞会主动表观沉默[[尿素循环|Urea Cycle]]关键酶（如精氨琥珀酸合成酶 1, ASS1），目的是将本应进入尿素循环的天冬氨酸截留并分流至**嘧啶从头合成**，以加速增殖（Rabinovich et al., 2015）。然而，人类与小鼠 PDAC 却呈现截然相反的特征——**PDAC 普遍保留完整的尿素循环酶表达与活性**（Lee et al., 2018; Zaytouni et al., 2017）。

Sullivan et al. 的实测数据为这一长期悬而未决的谜题提供了极具说服力的生态位解释：==由于原位 PDAC TIF 中的精氨酸几乎被彻底抽干（接近 $0\text{–}3\,\mu\text{M}$），任何沉默 ASS1 的克隆都会因精氨酸营养缺陷而在胰腺微环境中被淘汰==；保留功能性尿素循环使 PDAC 能够利用瓜氨酸与天冬氨酸内源性合成精氨酸，再叠加 $Kras$ 驱动的**[[巨胞饮作用|Macropinocytosis]]**非特异性吞噬降解胞外蛋白质释放游离精氨酸（Commisso et al., 2013; Kamphorst et al., 2015），共同构筑了 PDAC 在极端低精氨酸微环境中的生存壁垒。

### 5.2 髓系细胞构筑的“代谢免疫抑制屏障”与免疫治疗耐药

PDAC 是典型的免疫“冷肿瘤”，对 PD-1/PD-L1 等免疫检查点抑制剂高度耐药。原位 PDAC TIF 中**精氨酸、色氨酸与胱氨酸的同步深度耗竭**，恰好精准命中了效应 T 细胞激活、代谢重塑与增殖所需的三大命门（Geiger et al., 2016; Moffett & Namboodiri, 2003; Srivastava et al., 2010）。结合精氨酸耗竭伴随鸟氨酸显著升高的生化证据，以及原位 PDAC 富含[[髓系来源抑制细胞|Myeloid-Derived Suppressor Cells, MDSCs]]而皮下 PDAC 缺乏髓系浸润且三者回升的对照结果，作者指出：**并非癌细胞本身，而是微环境中大量浸润的髓系细胞通过精氨酸酶（Arginase）、IDO1 及胱氨酸摄取，在原位 PDAC 中制造了剥夺 T 细胞营养的“代谢荒漠”**。这也合理解释了为何在小鼠模型中靶向清除髓系细胞即可显著恢复瘤内 T 细胞浸润与杀伤活性（Bayne et al., 2012; Stromnes et al., 2014）。

```mermaid
flowchart LR
    MDSC["PDAC 浸润髓系细胞<br/>(MDSCs / TAMs)"] -->|"高表达 Arginase (Arg1)"| ArgDep["TIF 精氨酸极度耗竭 (~0–3 μM)<br/>+ 鸟氨酸显著堆积 (~310 μM)"]
    MDSC -->|"表达 IDO1 / 掠夺胱氨酸"| TrpCys["TIF 色氨酸 (~31 μM) &<br/>胱氨酸 (~51 μM) 显著下降"]
    
    ArgDep -->|"阻断 T 细胞增殖与 TCR 信号"| TCell["肿瘤浸润 T 细胞耗竭失能<br/>(免疫检查点抑制剂耐药)"]
    TrpCys -->|"限制谷胱甘肽合成与活化"| TCell
    
    ArgDep -->|"自然选择压力"| PDAC["PDAC 癌细胞双重适应"]
    PDAC --> UC["1. 保留功能性尿素循环 (ASS1/ASL)<br/>内源从头合成精氨酸"]
    PDAC --> MP["2. Kras 驱动巨胞饮作用<br/>吞噬降解胞外蛋白补充氨基酸"]
```

### 5.3 局限性与转化展望：迈向生理拟态培养基（TIFM）与空间微区解析

1. **体相平均 vs 瘤内空间异质性**：本研究将整块肿瘤视为单一隔室提取体相（Bulk）TIF。然而实体瘤内部存在灌注梯度，边缘富血供区与核心坏死缺血区可能构成截然不同的亚隔室（Hensley et al., 2016; Pan et al., 2016）。未来结合空间代谢组学（如 MALDI-MSI）与区域显微取样将进一步揭示微区营养梯度。
2. **仅覆盖极性小分子**：本平台聚焦于 149 种极性水溶性代谢物，尚未纳入游离脂肪酸、脂蛋白、胆固醇等非极性脂质微环境组分。
3. **重塑体外药物筛选范式**：既然传统 RPMI-1640/DMEM 在糖、谷氨酰胺、胱氨酸、精氨酸与丙氨酸上与真实 TIF 相差数倍乃至百倍，基于本研究精确测定的 TIF 绝对浓度谱配制**肿瘤间质液拟态培养基（Tumor Interstitial Fluid Medium, TIFM `[背景补充：Muir 团队后续基于本数据正式开发了 TIFM 体系]`）**，将使体外 CRISPR 基因必需性筛选与代谢药物评估真正逼近体内生理约束。


## 六、高阶自测题（含深度解析）

**1. 【方法学与质谱物理】为什么 Sullivan et al. 认为使用纯水配制的外部标准曲线直接定量并比较血浆与 PDAC TIF 中的代谢物浓度会产生系统误差？作者采用的 $^{13}\text{C}$ 稳定同位素稀释法从数学上是如何消除这一误差的？对于未在酵母提取物中检出的 74 种代谢物，作者如何折中处理并如何界定其定量等级？**

> [!success]- 解析与参考答案
> - **系统误差来源（基质效应）**：在 ESI-LC/MS 中，样品中的盐类、脂质和共洗脱组分会改变目标分子的电离效率（离子抑制或增强）。Figure 1C 与 Figure 2 – figure supplement 2 实证了同一批 70 种 $^{13}\text{C}$ 标准品在纯水、血浆与 PDAC TIF 三种基质中的峰面积响应存在高达数倍至数十倍的差异。因此用纯水外标曲线换算 TIF 与血浆浓度，必然混入基质响应偏差。
> - **同位素稀释的数学消除机制**：$^{13}\text{C}$ 内标与天然 $^{12}\text{C}$ 分析物具有完全相同的色谱保留时间，进入离子源时承受完全相同的基质抑制因子 $\alpha_m(\text{matrix})$。通过计算二者的峰面积比 $I_{^{12}\text{C}}/I_{^{13}\text{C}}$，未知的 $\alpha_m(\text{matrix})$ 与仪器响应因子在分子分母中精确约去，仅保留真实浓度比，从而实现跨基质绝对定量（覆盖 70 种代谢物）。
> - **折中方案与定量界定**：对 74 种无直接同位素内标的代谢物，作者以**保留时间相近的同位素标记氨基酸**对峰面积进行归一化（校正提取回收率差异），再代入纯水外标线性曲线（要求 $r^2 \ge 0.95$）换算浓度。由于无法完全消除局部基质效应且低丰度（$<10\,\mu\text{M}$）日间精密度较低，作者严谨地将其界定为**半定量（Semi-quantitative）**，并在核心结论（如 PDAC TIF vs 血浆、PDAC vs LUAD）中均单独用 62–67 种绝对定量子集进行了稳健性复核。

**2. 【实验质控与假象排除】在 TIF 低速离心（$106 \times g, 4\,^\circ\text{C}, 10\text{ min}$）分离过程中，最大的实验伪像风险是什么？作者选择了什么定量指标来排除该风险，其判断阈值与正交文献对照如何支撑这一结论？**

> [!success]- 解析与参考答案
> - **最大伪像风险**：离心机械剪切力导致肿瘤细胞裂解破裂，使高浓度的胞内代谢物（如谷氨酸、谷胱甘肽、ATP/AMP 及某些氨基酸）外泄混入间质液，彻底扭曲真实的细胞外微环境浓度谱。
> - **定量质控指标**：测定纯胞内酶**乳酸脱氢酶（LDH）**的酶学活性（监测 $340\text{ nm}$ 处 NADH 消耗速率）。
> - **阈值与正交对照支撑**：整管收集的 PDAC TIF 中总 LDH 活性 **$<1\%$ 全瘤裂解液的总 LDH 活性**（Figure 1B，均值约 $0.5\%$），表明胞内液污染微乎其微。虽然 TIF 的 LDH 活性约为等体积血浆的 $\sim 20$ 倍，但与此前采用非离心正交方法采集实体瘤 TIF 测得的水平（血浆的 $60\text{–}80$ 倍，Burgess & Sylven, 1962）相比反而更低，排除了离心过程人为诱发大规模细胞裂解的可能。

**3. 【范式颠覆与转化医学】结合 Figure 2 与 Figure 3 的定量数据，阐述为何传统体外培养模型和皮下移植 PDAC 模型在研究胰腺癌谷氨酰胺依赖性及免疫治疗耐药时都可能产生严重误导？**

> [!success]- 解析与参考答案
> - **传统体外培养模型的双重误导**：(1) 体外高消耗不等于体内耗竭——PDAC 细胞在培养皿中剧烈消耗谷氨酰胺，但原位 PDAC TIF 中谷氨酰胺浓度（$\sim 810\,\mu\text{M}$）与血浆（$\sim 850\,\mu\text{M}$）几乎完全一致（$p = 0.8239$），且丙氨酸高达 $\sim 1.1\text{ mM}$；(2) 传统培养基（RPMI/DMEM）含有超生理浓度的胱氨酸（$\sim 200\,\mu\text{M}$，约为 PDAC TIF $\sim 51\,\mu\text{M}$ 的 4 倍）和精氨酸（$400\text{–}1150\,\mu\text{M}$，高出 PDAC TIF $>100$ 倍），高胱氨酸会人为驱动 xCT 过度外排谷氨酸，制造出体内并不存在的“谷氨酰胺酶（GLS）抑制剂超敏假象”（Muir et al., 2017），而超高精氨酸则完全掩盖了 PDAC 体内依赖尿素循环与巨胞饮的脆弱性。
> - **皮下移植 PDAC 模型的微环境失真**：Figure 3 显示，与原位自发 $KP^{-/-}C$ PDAC 相比，同基因皮下移植 PDAC 缺乏大量浸润的髓系抑制细胞与致密纤维基质，导致原位深度耗竭的三大免疫限制性氨基酸——**精氨酸（$\sim 0\text{–}3 \to \sim 104\,\mu\text{M}$）、色氨酸（$\sim 31 \to \sim 102\,\mu\text{M}$）与胱氨酸（$\sim 52 \to \sim 111\,\mu\text{M}$）**——在皮下瘤中全部显著回升。因此，皮下模型无法真实复现原位 PDAC 的代谢免疫抑制屏障，极易高估免疫疗法的体内疗效。

**4. 【动力学与逻辑陷阱】*Keap1* 缺失的 LUAD 细胞在体外强烈激活 NRF2-xCT 轴，大量摄取胱氨酸并外排谷氨酸，同时依赖谷氨酰胺分解。然而 Figure 6 显示 `sgKeap1` 皮下 LUAD 肿瘤的 TIF 与对照组无全局分离，且 TIF 谷氨酸浓度反而显著低于对照组（$p = 0.0059$）。请从单隔室稳态质量平衡方程出发，解释为何不能用 TIF 静态浓度变化直接推断癌细胞的代谢消耗/分泌通量？**

> [!success]- 解析与参考答案
> - **质量平衡机制**：在肿瘤间质液稳态下，$C_{\text{TIF}} = C_{\text{Plasma}} - \frac{\sum J_{\text{net}, i}}{k_{\text{ex}}}$。可见 TIF 中的某代谢物浓度并非癌细胞净消耗/分泌速率 $J_{\text{cancer}}$ 的单变量函数，而是受到三大耦合项的共同控制：(1) **非癌细胞（基质成纤维细胞、免疫细胞、内皮细胞）的代谢缓冲或反向消耗**；(2) **局部血管灌注与跨毛细血管交换速率常数 $k_{\text{ex}}$**（若基因型改变影响了血管密度或通透性，$k_{\text{ex}}$ 增大可直接缩小 $|C_{\text{Plasma}} - C_{\text{TIF}}|$）；(3) **微环境内营养再分配与代偿**。
> - **核心推论**：`sgKeap1` 肿瘤中谷氨酸反降、葡萄糖反升而谷氨酰胺/胱氨酸不变，雄辩证明了癌细胞固有代谢重编程未必直接线性映射为体相 TIF 的静态浓度变化。要精确测量实体瘤的净营养摄取与产物分泌速率，不能依赖 TIF 静态浓度差，而必须采用**肿瘤流入动脉与流出静脉的动静脉浓度差（AV difference）联合局部血流量测定**。

**5. 【饮食调控的定量规律】在 Figure 4D 中，作者将“标准鼠粮组 TIF/血浆比值”对“纯化氨基酸配方饲料组 TIF/血浆比值”进行线性回归，得到斜率 $0.9511$、$R^2 = 0.7969$。这一数学结果具有什么生理学意义？它对设计临床肿瘤代谢饮食干预方案有何指导价值？**

> [!success]- 解析与参考答案
> - **生理学意义**：斜率接近 $1.0$ 且决定系数高，意味着对于绝大多数极性代谢物而言，其 **$\text{TIF/Plasma}$ 分配缩放因子在剧烈的饮食结构切换下几乎保持不变**（即每种代谢物在跨越肿瘤血管屏障并经局部稳态耗散后，维持一个相对固定的相对血浆比例）。换言之，饮食改变 TIF 营养组成的主要机制并非重塑肿瘤血管通透性或全局改写肿瘤自身代谢程序，而是**直接通过改变体循环血浆浓度，按固定比例传导进入肿瘤间质液**。
> - **临床转化指导**：这一线性缩放定律说明，只要某种精准饮食干预（如特定非必需氨基酸限制或补充）能够有效拉低或抬高患者循环血浆中的目标代谢物浓度，这种改变就能高度可预测地传递至血供受限的实体瘤微环境中，从而为“饮食干预联合代谢靶向药物（如剥夺丝氨酸/甘氨酸或调节精氨酸前体）”提供了定量的药代动力学理论基石。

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
