---
title: Slow TCA flux and ATP production in primary solid tumours but not metastases
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/体内通量组学
- 肿瘤代谢/线粒体氧化磷酸化
- 肿瘤代谢/Warburg效应
- 肿瘤代谢/能量预算重分配
- 文献精读/Nature
authors:
- Caroline R Bartman
- Daniel R Weilandt
- Yihui Shen
- Won Dong Lee
- Yujiao Han
- Tara TeSlaa
- Connor S R Jankowski
- Laith Samarah
- Noel R Park
- Victoria da Silva-Diz
- Maya Aleksandrova
- Yetis Gultekin
- Argit Marishta
- Lin Wang
- Lifeng Yang
- Asael Roichman
- Vrushank Bhatt
- Taijin Lan
- Zhixian Hu
- Xi Xing
- Wenyun Lu
- Shawn Davidson
- Martin Wühr
- Matthew G Vander Heiden
- Daniel Herranz
- Jessie Yanxiang Guo
- Yibin Kang
- Joshua D Rabinowitz
journal: Nature
year: 2023
doi: 10.1038/s41586-022-05661-6
status: 精读完成
related: []
collections:
- 肿瘤代谢/3. 线粒体功能重塑、氧化还原稳态与体内通量颠覆
citekey: bartman2023Slow
zotero-key: SJSQE3J3
zotero_uri: zotero://select/library/items/SJSQE3J3
published: 2023-02
---

# Slow TCA flux and ATP production in primary solid tumours but not metastases

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/SJSQE3J3)
> - **PDF 附件**：[Bartman et al. - 2023 - Slow TCA flux and ATP production in primary solid tumours but not metastases.pdf](zotero://open-pdf/library/items/DZ3Y22UC)
> - **Citekey**：`@bartman2023Slow`

---

> [!abstract] 核心颠覆性结论（一句话总览）
> 百年来学界普遍默认肿瘤处于“高代谢（hypermetabolic）”状态，但 Joshua D. Rabinowitz 团队通过建立**预充式体内动态 $^{13}\text{C}$ 示踪质谱法**与**动态 $[1\text{-}^{13}\text{C}]$ 2-脱氧葡萄糖输注法**，首次在活体小鼠中定量了主要健康器官与 5 种原发实体瘤模型的绝对 [[三羧酸循环|TCA cycle]] 通量（$J_{\text{TCA}}$）与 [[糖酵解|glycolysis]] 通量，证明：**原发实体瘤的 TCA 循环转速较对应正常宿主组织暴跌 3.3–25 倍，尽管糖酵解上调 1.5–3.6 倍，其总 ATP 生成速率仍显著低于正常组织（均值约 0.8 vs 10.6 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$），且超过 70% 的 ATP 仍由线粒体氧化磷酸化提供**；原发瘤之所以能以“低能耗模式”增殖，源于癌基因驱动去分化关闭了正常器官耗能巨大的特化生理功能（如胰腺外分泌消化酶合成下降约 4 倍）。⭐

在深入全文技术细节之前，必须首先严格厘清本语料库 PDF 文件的版本边界，确保每一项定量参数均实现“零幻觉”溯源。

> [!warning] 语料库版本溯源与零幻觉边界说明
> 本次精读所依据的本地 PDF（`/tmp/corpus/3. 线粒体功能重塑、氧化还原稳态与体内通量颠覆/2023_bartman2023Slow_Slow TCA flux and ATP production in primary solid tumours but not metastase.pdf`）实为该研究发表于 *Nature*（2023, 614: 349–357, *Slow TCA flux and ATP production in primary solid tumours but not metastases*）前的 **bioRxiv 预印本版本**（标题：*Slow TCA flux implies low ATP production in tumors*，发布日期 2021-10-04，DOI: `10.1101/2021.10.04.463108`，正文共 29 页，含主图 Fig. 1–5，未附 Extended Data 图表）。
> - **严格原文提取**：本文所有主图裁剪、公式推导、5 种原发实体瘤（GEMM PDAC、flank PDAC、GEMM NSCLC、flank NSCLC、CRC xeno）与 15 种健康组织的动力学参数及实验方案，均 100% 忠实提取自该 PDF 原文。
> - **2023 *Nature* 正式版增补边界**：正式发表版中新增的**乳腺癌肺转移灶（lung metastases）与白血病（leukemia）高 TCA 通量翻转**及**氧化磷酸化抑制剂差异敏感性**内容，在本文中一律以 `[背景补充｜2023 Nature 正式发表版]` 显式标注，未在预印本 PDF 中报告的具体数值均注明“原文未报告”。
> - **预印本正文单位勘误**：该预印本第 8 页正文第 267–268 行将肿瘤与健康组织的平均 ATP 生成速率误印为 `800 µmol/min/g` 与 `10600 µmol/min/g`，而对照同页第 266 行（膈肌 `28 µmol/min/g`）及 Fig. 5F–H 纵轴刻度（正常胰腺 ~6.3、flank PDAC ~0.9、正常肺 ~3.5、GEMM NSCLC ~1.3 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）可知，正文此处实为 `nmol` 误写为 `µmol`（即真实均值为 **0.8 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$** 与 **10.6 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$**）。

---

## 一、科学问题与范式冲突：燃料选择 $\neq$ 熔炉转速

自 1920 年代 Otto Warburg 发现肿瘤在富氧条件下依然大量将葡萄糖发酵为乳酸（即 [[瓦博格效应|Warburg effect]] / [[有氧糖酵解|aerobic glycolysis]]）以来，肿瘤能量代谢领域长期存在三大悬而未决的核心悖论：

1. **线粒体到底“坏没坏”？** Warburg 最初假定肿瘤存在不可逆的线粒体呼吸缺陷；但近十余年的遗传学证据（如 Birsoy 2015、Sullivan 2015 证明电子传递链支持天冬氨酸合成，以及人类肿瘤对致病性 mtDNA 突变的负向选择）反驳了“线粒体报废论”，证明完整的 [[电子传递链|electron transport chain, ETC]] 对肿瘤生长至关重要。
2. **“烧什么燃料”不等于“烧得多快”**：先前的稳态同位素示踪（steady-state isotope tracing，如 Hui et al. 2017 *Nature*、Hensley et al. 2016 *Cell*）回答了肿瘤 TCA 循环的**碳源构成**（substrate selection，例如循环乳酸和葡萄糖分别贡献了多少碳），却无法回答**绝对通量**（absolute flux，即 TCA 循环每分钟转多少圈）。⭐
3. **体内实体瘤通量测定的技术真空**：传统器官通量测定依赖动静脉插管采样（arterio-venous sampling）或体内 $^{13}\text{C}$-NMR 波谱；前者因实体瘤缺乏解剖学明确的单支引流静脉而失效，后者受限于空间分辨率与灵敏度且难以覆盖深部微小肿瘤。

> **物理直觉类比（熔炉燃料 vs 熔炉功率）**：稳态同位素标记只能告诉你一座锅炉里“70% 烧的是煤（乳酸）、30% 烧的是油（谷氨酰胺）”，却完全无法判断这座锅炉是**全速满载发电**还是**处于低功率待机状态**。要测定锅炉的实际热功率（绝对通量），必须监测更换同位素标记燃料后炉膛内产物的**瞬态上升斜率（动力学示踪）**，并乘以炉膛的**总储量（代谢物池大小）**。

---

## 二、方法学核心突破：活体动态通量定量体系

为同时攻克 TCA 氧化通量与糖酵解通量的活体绝对定量，Bartman 等人构建了“双轨动态同位素示踪 + 高分辨质谱”方法学框架，彻底绕开了传统稳态示踪与动静脉采样的局限。

![bartman2023_illust1_kinetic_tracing_principle](../attachments/Zotero/bartman2023Slow/bartman2023_illust1_kinetic_tracing_principle.webp)

> [!tip] 原理插图导读
> 上图将本文两大核心动力学工具并置拆解：**左侧（A）**展示预充式 $[\text{U-}^{13}\text{C}]$ 乳酸输注如何在 60 秒内将动脉血 $m+3$ 乳酸拉至稳态平台，使组织 TCA 中间体 $m+2$ 标记速率常数 $k$ 纯粹受限于线粒体 TCA 自身转速，再乘以 LC-MS 内标定量的 TCA 代谢物总池浓度 $P$ 得到绝对通量 $J_{\text{TCA}} = k \cdot P$；**右侧（B）**展示微量 $[1\text{-}^{13}\text{C}]$ 2-脱氧葡萄糖（2-DG）经 [[己糖激酶|hexokinase, HK]] 磷酸化后滞留胞内形成 $[1\text{-}^{13}\text{C}]$ 2-DG-6-P，其组织积累量对血浆 2-DG 时间积分的斜率乘以血糖浓度即给出绝对葡萄糖利用通量 $J_{\text{glucose}}$，进而通过化学计量换算得到糖酵解与 OXPHOS 的总 ATP 生成速率。

### 2.1 预充式 $[\text{U-}^{13}\text{C}]$ 乳酸动态示踪与 $J_{\text{TCA}} = kP$ 动力学模型

传统恒速静脉输注示踪剂时，血液前体富集度需要 20–30 分钟才能缓慢爬升至稳态，导致组织下游代谢物的标记延迟混杂了“血液灌注/前体上升动力学”与“真实酶促周转速率”。为此，作者设计了**预充式输注（primed infusion）**策略：

- **输注方案（Methods 精提）**：颈静脉插管（jugular vein catheterization，术后恢复 $\ge 5$ 天，上午 9:00 禁食，下午 1:00 连接输注管路静置 1 小时减压，2:30–3:30 开始输注）；使用 1.67%（w/w，约 145 mM，无菌水配制以匹配血浆渗透压）的 $[\text{U-}^{13}\text{C}]$ 乳酸（98% $^{13}\text{C}$），先在 **30 秒内**推注预充剂量 $13\,\mu\text{L} + 0.48\,\mu\text{L} \times \text{体重(g)}$（其中 $13\,\mu\text{L}$ 用于排空导管死腔），随后切换为 $0.3\,\mu\text{L}\cdot\text{g}^{-1}\cdot\text{min}^{-1}$ 恒速维持输注。
- **瞬间阶跃前体稳态**：借助颈动脉-颈静脉双插管小鼠连续采血验证，预充输注可在 **$< 60$ 秒**内使动脉血 $m+3$ 乳酸富集度稳定在约 **0.22**，且不显著扰动内源性血乳酸浓度（区别于早期 $^{13}\text{C}$-乙酸或乙醇 NMR 方案的高剂量代谢扰动）。
- **单指数动力学拟合与代谢物池定义**：
  $$L_t = L_{ss}\left(1 - e^{-kt}\right) \qquad [1]$$
  $$J_{\text{TCA}} = k \cdot P \qquad [2]$$
  其中 $L_t$ 为 $t$ 时刻组织 TCA 代谢物 $m+2$ 标记分数，$L_{ss}$ 为稳态标记分数，$k$ 为表观标记速率常数（$\text{min}^{-1}$，由 R 语言 `nls()` 非线性单指数拟合求得；半衰期 $t_{1/2} = \frac{\ln 2}{k}$），$P$ 为组织 TCA 碳池总浓度（$\mu\text{M}$ 或 $\text{nmol}\cdot\text{g}^{-1}$ 组织），$J_{\text{TCA}}$ 为绝对 TCA 通量（单位：$\text{nmol}$ 二碳乙酰-CoA 单元 $\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ 组织）。
- **为什么必须将谷氨酸与天冬氨酸纳入 $P$？** ⭐ 因为胞内/线粒体转氨酶（transaminase）催化 $\alpha$-酮戊二酸（$\alpha$-KG）$\leftrightarrow$ 谷氨酸（Glu）以及草酰乙酸（OAA）$\leftrightarrow$ 天冬氨酸（Asp）的交换通量远高于 TCA 循环自身转速，二者与 TCA 中间体处于**快速同位素平衡（labeling equilibrium）**；在碳通量动力学上，谷氨酸和天冬氨酸构成 TCA 碳池的主体储库。作者使用 $^{13}\text{C}$ / $^{15}\text{N}$ 稳定同位素内标定量了 6 种核心代谢物总和：
  $$P = [\text{Glu}] + [\text{Asp}] + [\text{Citrate/Isocitrate}] + [\alpha\text{-KG}] + [\text{Succinate}] + [\text{Malate}]$$
  （草酰乙酸、琥珀酰-CoA 和延胡索酸因 LC-MS 检出限及丰度远低于谷氨酸与天冬氨酸，对总池 $P$ 贡献可忽略）。在计算 $k$ 时，作者取检测信噪比最高的三种代谢物（苹果酸、琥珀酸、谷氨酸）的 $m+2$ 标记均值（$[\text{U-}^{13}\text{C}]$ 谷氨酰胺输注时则取 $m+5$ 谷氨酸、$m+4$ 琥珀酸与 $m+4$ 苹果酸均值）。
- **混合 $^{13}\text{C}/^{15}\text{N}$ 自然丰度校正**：由于内标同时含 $^{13}\text{C}$ 与 $^{15}\text{N}$，作者专门开发了 MATLAB 算法 `MIDview_isocorrCN`，在 Q Exactive Plus Orbitrap（分辨率 140,000 @ $m/z=200$）完全分辨所有 $n = (x+1)(y+1)$ 个同位素峰的基础上，通过非负最小二乘（`lsqnonneg`）求解：
  $$L_C = A \times B \times L \qquad [6]$$
  其中 $A$ 为 $n\times n$ 自然同位素丰度贡献矩阵，$B$ 为示踪剂纯度（99%）杂质校正矩阵。

### 2.2 动态 $[1\text{-}^{13}\text{C}]$ 2-脱氧葡萄糖（2-DG）输注与绝对糖酵解通量

临床 $^{18}\text{F}$-FDG-PET 通常仅给出半定量摄取值（$\text{SUV}_{\max}$）。作者受 Sokoloff (1977) 经典 $[^{14}\text{C}]$ 2-DG 方程启发，改用稳定同位素 $[1\text{-}^{13}\text{C}]$ 2-DG（规避组织内源性 $^{12}\text{C}$ 在 2-DG-P 质荷比处的高背景干扰，并辅以 11–15 min 窗口 $m/z\,240\text{--}255$ SIM 扫描提升信噪比）：

- **微量非饱和输注**：以 $8.3\,\text{mM}$ $[1\text{-}^{13}\text{C}]$ 2-DG（$0.3\,\mu\text{L}\cdot\text{g}^{-1}\cdot\text{min}^{-1}$，即 $2.5\,\text{nmol}\cdot\text{g}^{-1}\cdot\text{min}^{-1}$）输注 0–15 min，血中 2-DG 峰值仅约 **$90\,\mu\text{M}$**，较禁食小鼠动脉血糖（**$7.7\,\text{mM}$**）低约 **86 倍**，完全不抑制内源糖酵解。
- **绝对葡萄糖利用通量方程**：
  $$J_{\text{glucose}} = \frac{C_P \cdot C_M^*(t)}{\displaystyle\int_0^t C_P^*(\tau)\,d\tau} \qquad [4]$$
  其中 $C_P$ 为动脉血糖浓度（$7.7\,\text{mM}$），$C_M^*(t)$ 为组织中 $[1\text{-}^{13}\text{C}]$ 2-DG-6-P 浓度（由体外己糖激酶酶促合成的 $[\text{U-}^{13}\text{C}]$ 2-DG-6-P 内标定量），分母为动脉血 $[1\text{-}^{13}\text{C}]$ 2-DG 浓度对时间的积分。在 0–15 min 线性窗口内，$C_M^*$ 对 $\int C_P^* d\tau$ 呈严格线性，其斜率乘以 $C_P$ 即为 $J_{\text{glucose}}$（注：棕色脂肪在 10 min 后出现饱和，仅拟合 $\le 10$ min；结肠因 2-DG-P 信噪比问题未计入）。

> [!info] 方法学边界与“肝脏丙酮酸循环伪影”排除
> 作者用**正交示踪剂**（预充式 $100\,\text{mM}$ $[\text{U-}^{13}\text{C}]$ 谷氨酰胺，60 s 预充 $13 + 1.6 \times \text{体重(g)}\,\mu\text{L}$，维持 $0.1\,\mu\text{L}\cdot\text{g}^{-1}\cdot\text{min}^{-1}$）交叉验证 TCA 速率常数 $k$。除肝脏外，所有可测组织中谷氨酰胺法与乳酸法测得的 $k$ 高度一致（$R^2 = 0.90$）。**肝脏是唯一例外**：乳酸法测得的肝脏 $k$ 显著高于谷氨酰胺法，原因是肝脏存在活跃的**丙酮酸循环（pyruvate cycling：丙酮酸 $\xrightarrow{\text{PC}}$ OAA $\leftrightarrow$ 苹果酸 $\xrightarrow{\text{ME}}$ 丙酮酸）与糖异生交换**，使得乳酸碳无需经历完整 TCA 氧化即可快速标记四碳二羧酸池，从而高估真实 TCA 氧化转速。这一严谨对照排除了“同位素交换伪影”对结论的误导。⭐

### 2.3 ATP 生产化学计量与误差传递方程

在禁食稳态下，糖原净合成极低，葡萄糖利用通量 $J_{\text{glucose}}$ 近似等于糖酵解通量。作者构建了严格的氧化-糖酵解 ATP 预算方程：

- **耗氧化学计量**：无论底物是乳酸（氧化产 5 NADH + 1 $\text{FADH}_2$）还是脂肪酸二碳单元（$\beta$-氧化+TCA 产 4 NADH + 2 $\text{FADH}_2$），每消耗 1 分子二碳单元（每转 1 圈 TCA）均产生 **6 个还原当量**，经 ETC 消耗 $6 \times \frac{1}{2} = 3$ 分子 $\text{O}_2$：
  $$J_{\text{O}_2} = 3 \times J_{\text{TCA}} \qquad [3]$$
- **ATP 产率化学计量**：糖酵解每消耗 1 分子葡萄糖净产 **2 ATP**（GAPDH 产生的胞质 NADH 通常被 LDH 还原丙酮酸消耗，不计入线粒体产能）；TCA 耦联 OXPHOS 按 $1\,\text{NADH} \approx 2.5\,\text{ATP}$、$1\,\text{FADH}_2 \approx 1.5\,\text{ATP}$ 加 1 分子底物水平磷酸化（琥珀酰-CoA 合成酶），乳酸每圈产 $1 + 5\times 2.5 + 1\times 1.5 = 15\,\text{ATP}$，脂肪酸二碳单元产 $1 + 4\times 2.5 + 2\times 1.5 = 14\,\text{ATP}$，取折中系数 **14.5 ATP / TCA 圈**：
  $$J_{\text{ATP, total}} = 2 \cdot J_{\text{glucose}} + 14.5 \cdot J_{\text{TCA}}$$
  $$\text{Glycolytic ATP Fraction} = \frac{2 \cdot J_{\text{glucose}}}{2 \cdot J_{\text{glucose}} + 14.5 \cdot J_{\text{TCA}}}$$
- **组织间净乳酸收支方程**：
  $$J_{\text{lactate, prod}} = 2 \cdot J_{\text{glucose}}, \qquad J_{\text{lactate, cons}} = J_{\text{TCA}} \times f_{\text{lactate}\to\text{TCA}}$$
  其中 $f_{\text{lactate}\to\text{TCA}}$ 为 90 min 稳态时组织 TCA $m+2$ 均值除以动脉血 $m+3$ 乳酸均值（~0.22）。统计检验方面，作者采用标准差相对误差合成法并通过 **Welch–Satterthwaite 双尾 $t$ 检验**（不假设方差齐性）评估组间差异。

---

## 三、逐图深度精讲与核心定量拆解

### 3.1 Figure 1：活体预充式 $^{13}\text{C}$-乳酸示踪绘制健康小鼠全器官 TCA 通量图谱

![bartman2023_fig1](../attachments/Zotero/bartman2023Slow/bartman2023_fig1.webp)

- **Panel A–B（示踪路径与阶跃动力学原理）**：血液 $[\text{U-}^{13}\text{C}]$ 乳酸（$m+3$，三个实心黑圆）经 MCT 快速进入组织并与丙酮酸平衡，经 PDH 脱羧生成 $m+2$ 乙酰-CoA 进入 TCA 循环，依次标记柠檬酸、$\alpha$-KG/谷氨酸、琥珀酸、苹果酸与天冬氨酸的 $m+2$ 异构体。预充 30 秒后血乳酸迅速平台化，使高速 TCA 组织（红线）与低速 TCA 组织（蓝线）的动力学曲线清晰分离。
- **Panel C（预充 vs 非预充血液动力学对比）**：非预充恒速输注（灰线）需超过 20–30 min 才趋近 0.22 稳态；而预充输注（黑线）在 **$< 1$ min** 即刻达到 0.22 稳态并持续至 60 min，彻底消除了前体延迟混杂。
- **Panel D（膈肌 vs 股四头肌动力学反差）**：持续收缩的红肌——**膈肌（diaphragm，红点）**在 10 min 内几乎完全达到稳态标记；而静息白肌——**股四头肌（quad，蓝点）**需 60–90 min 才趋近稳态。
- **Panel E–G（15 种健康器官的 $k$、$P$ 与 $J_{\text{TCA}}$ 全景分解）**：⭐ 这一组并列柱状图揭示了**“只看 $k$ 不看 $P$ 会产生严重误判”**的动力学本质——例如**白色脂肪（white adipose）**的标记速率常数 $k$ 颇高（Panel E，约 0.24 $\text{min}^{-1}$），但因为其 TCA 代谢物池 $P$ 极小（Panel F，仅几百 $\mu\text{M}$），二者相乘后的绝对通量 $J_{\text{TCA}}$ 依然极低（Panel G）！相反，**心脏**（$J_{\text{TCA}} \approx 3400\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）、**膈肌**（~1900）、**肾脏**（~1700）高居前三，而**皮肤**最低。注：脑组织因几乎不利用循环乳酸或谷氨酰胺，无法用本法测得 TCA 通量。

---

### 3.2 Figure 2：正交验证、全身耗氧核算与肾脏空间 TCA 通量成像

![bartman2023_fig2](../attachments/Zotero/bartman2023Slow/bartman2023_fig2.webp)

- **Panel A–B（$[\text{U-}^{13}\text{C}]$ 谷氨酰胺正交验证）**：小肠（intestine）的谷氨酰胺标记速率显著快于脾脏（spleen）；跨组织散点图显示，除受丙酮酸循环干扰的**肝脏**偏离对角线（slope = 1）外，其余组织（肾、胰腺、小肠、肺、股四头肌、脾脏）的谷氨酰胺法 $k$ 与乳酸法 $k$ 高度一致（$R^2 = 0.90$）。
- **Panel C（活体 TCA 推算耗氧量 vs 离体组织切片耗氧量）**：按 $J_{\text{O}_2} = 3 J_{\text{TCA}}$ 换算后，多数器官与经典离体组织切片耗氧数据高度吻合（排除心脏与膈肌后 $R^2 = 0.85$）。唯独**心脏与膈肌**在活体中的耗氧量远超离体切片，原因极具生理说服力——**离体切片不再跳动/收缩**！文献中离体灌流跳动小鼠心脏的耗氧量较静止切片高 20 倍，与本文活体测定值仅差 2 倍。
- **Panel D–E（全身器官质量占比 vs 耗氧贡献核算）**：将小鼠肌肉按肌纤维类型（I、IIA、IIB 型）经最小二乘法分解为红肌（占肌肉 41%、占体重 **16%**）与白肌（占肌肉 59%、占体重 **23%**）。汇总全部采样器官（约占体重 70%）得全身耗氧估算值 **$1026\,\text{nmol O}_2\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ 体重**，与代谢笼实测全身耗氧量（**$1930\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$**）处于同一量级（差额源于未采样的骨骼等占体重 30% 组织、非 TCA 耗氧反应如脂肪酸去饱和/过氧化物酶体氧化，以及心/膈肌/肾等超高通量器官因组织内乳酸标记速率接近 TCA 速率导致的轻微低估）。**最惊人的生理发现是：仅占体重 16% 的工作红肌（膈肌/比目鱼肌）贡献了全身耗氧的绝对主力！**
- **Panel F–I（肾脏 20 $\mu\text{m}$ 空间分辨率 MALDI-FTICR 成像）**：预充 $[\text{U-}^{13}\text{C}]$ 乳酸仅 **90 秒**后速冻切片，以 LTL（*Lotus tetragonolobus* lectin）免疫荧光定位近端小管富集的肾皮质（Panel G），同步用 9.4T MALDI-FTICR 质谱成像（20 $\mu\text{m}$ 步长）捕捉谷氨酸 $m+2$ 瞬态标记（Panel H）。结果显示：**肾皮质**归一化 $m+2$ 标记高达 ~0.40，且呈**由表层皮质向深层递减的梯度**，而**肾髓质**不足 0.10（$p < 0.0001$，Panel I），直接将微观解剖功能（近端小管 $\text{Na}^+/\text{K}^+$-ATP 酶重吸收滤液）映射为空间能量通量图像。

---

### 3.3 Figure 3：动态 2-DG 葡萄糖利用图谱与组织间乳酸穿梭净收支

![bartman2023_fig3](../attachments/Zotero/bartman2023Slow/bartman2023_fig3.webp)

- **Panel A–C（动力学线性验证）**：输注 $[1\text{-}^{13}\text{C}]$ 2-DG 后血浆浓度在 30–50 min 趋近 ~$90\,\mu\text{M}$；在 0–15 min 窗口内，膈肌与股四头肌的组织 2-DG-6-P 浓度与 $\int[\text{blood 2-DG}]\,dt$ 严格成正比，膈肌斜率远高于股四头肌。
- **Panel D–E（全器官葡萄糖利用通量与 FDG-PET 验证）**：单位质量葡萄糖利用通量最高的是**棕色脂肪（brown adipose，~650 $\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）**、**脑（~330）**、**膈肌（~190）**和**比目鱼肌（~100）**，皮肤与白色脂肪最低；与文献小鼠 $^{18}\text{F}$-FDG-PET $\text{SUV}_{\max}$ 的线性相关性高达 **$R^2 = 0.93$**（Panel E）。
- **Panel F（全身葡萄糖周转核算）**：采样器官合计葡萄糖通量为 **$41\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ 体重**（对比 $[\text{U-}^{13}\text{C}]$ 葡萄糖恒速输注测得的全身总周转率 **$80\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ 体重**），其中**红肌**同样占据最大份额。
- **Panel G（全器官乳酸净产生 vs 净消耗平衡图）**：将“糖酵解产乳酸（$2 J_{\text{glucose}}$）”对“TCA 消耗乳酸（$J_{\text{TCA}} \times f_{\text{lac}}$）”作图，斜率为 1 的虚线即乳酸收支平衡线。**棕色脂肪、比目鱼肌、小肠、脾脏、肺、白肌**位于对角线上方（净释放乳酸）；而**肾脏、肝脏、心脏**显著位于对角线下方（净消耗循环乳酸），与经典动静脉采样研究高度吻合。

![bartman2023_illust4_spatial_kidney_and_lactate_shuttle](../attachments/Zotero/bartman2023Slow/bartman2023_illust4_spatial_kidney_and_lactate_shuttle.webp)

> [!tip] 原理插图导读
> 上图整合了 Figure 2 与 Figure 3 的全身生理学与空间代谢学核心洞察：**左侧（A）**揭示了哺乳动物全身能量分配的真实主宰（仅占体重 ~16% 的工作红肌主导全身耗氧与糖消耗）以及组织间[[乳酸穿梭|lactate shuttle]]的净收支边界（对角线上方为棕色脂肪、比目鱼肌与原发实体瘤等净产乳酸组织，下方为肾脏、肝脏、心脏等净耗乳酸器官）；**右侧（B）**展示 90 秒预充示踪联合 20 $\mu\text{m}$ MALDI-FTICR 成像所捕捉的肾脏皮质-髓质氧化通量悬崖，直观证明“功能耗能决定局部 TCA 转速”。

---

### 3.4 Figure 4：核心颠覆——五种原发实体瘤 TCA 通量全面暴跌 3.3–25 倍

![bartman2023_fig4](../attachments/Zotero/bartman2023Slow/bartman2023_fig4.webp)

这是全文最具冲击力的一组数据：无论基因工程自发成瘤（GEMM）、同源皮下移植瘤（flank allograft）还是人源异种移植瘤（xenograft），也不论采用乳酸还是谷氨酰胺示踪，**全部 5 种原发实体瘤模型的绝对 TCA 通量均较其起源正常组织出现断崖式下跌（3.3–25 倍）**！⭐

- **Panel A–D（正常胰腺 vs flank PDAC，乳酸示踪）**：正常胰腺 TCA 标记半衰期 $t_{1/2} = 8\,\text{min}$，而 flank PDAC（`Pdx1-cre; LSL-KrasG12D/+; LSL-Trp53-R172H/+`）暴慢至 **$t_{1/2} = 39\,\text{min}$**（Panel A）；速率常数 $k$ 骤降（Panel B）、池大小 $P$ 亦轻度下降（Panel C），导致绝对 $J_{\text{TCA}}$ 从约 $430$ 跌至约 $55\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$（$p < 0.001$，下降近 8 倍，Panel D）。
- **Panel E–H（正常肺 vs GEMM NSCLC & flank NSCLC，乳酸示踪）**：正常肺 $t_{1/2} = 11\,\text{min}$；自发肺腺癌 **GEMM NSCLC**（`LSL-KrasG12D/+; Trp53fl/fl; Stk11(LKB1)fl/fl`）延缓至 **$t_{1/2} = 40\,\text{min}$**，皮下移植 **flank NSCLC**（`LSL-KrasG12D/+; Trp53fl/fl`）延缓至 **$t_{1/2} = 61\,\text{min}$**（Panel E）。尽管肿瘤 TCA 池大小 $P$ 与正常肺相近（Panel G），但 $k$ 暴跌使 $J_{\text{TCA}}$ 较正常肺（~$230\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）显著下调（GEMM NSCLC ~$70$，下降约 3.3 倍；flank NSCLC ~$35$，下降约 6.5 倍；均 $p < 0.001$，Panel H）。
- **Panel I–L（正常结肠 vs 人源 HCT116 CRC xenograft，乳酸示踪）**：正常结肠 $t_{1/2} = 7\,\text{min}$，HCT116 移植瘤延缓至 **$t_{1/2} = 76\,\text{min}$**（Panel I）；叠加 $P$ 从 ~$6300\,\mu\text{M}$ 降至 ~$2400\,\mu\text{M}$（Panel K），绝对 $J_{\text{TCA}}$ 从 ~$600$ 暴跌至 ~$24\,\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$（下降约 **25 倍**，$p < 0.001$，Panel L）。
- **Panel M–P（正常胰腺 vs GEMM PDAC & flank PDAC，谷氨酰胺正交验证）**：以 $[\text{U-}^{13}\text{C}]$ 谷氨酰胺重复测定，正常胰腺 $t_{1/2} = 3\,\text{min}$，flank PDAC 延缓至 $t_{1/2} = 29\,\text{min}$；自发 **GEMM PDAC**（`Pdx1-cre; LSL-KrasG12D/+; Trp53fl/fl`）与 flank PDAC 的绝对 $J_{\text{TCA}}$ 均较正常胰腺显著暴跌（均 $p = 0.04$，Panel P）。此外，原文明确指出（Extended Data Fig. 4A–B，本预印本未附图），肿瘤内 $^{13}\text{C}$ 标记速率受控于 TCA 循环自身转速，而非血液灌注不足或乳酸转运受限。

---

### 3.5 Figure 5：原发瘤总 ATP 生成更慢，且以关停宿主特化蛋白合成为代价

![bartman2023_fig5](../attachments/Zotero/bartman2023Slow/bartman2023_fig5.webp)

- **Panel A–D（肿瘤糖酵解上调 1.5–3.6 倍并净释放乳酸）**：动力学 2-DG 输注显示，flank PDAC 斜率（$0.0065$）较正常胰腺（$0.0018$）升高约 3.6 倍（$p < 0.001$）；GEMM NSCLC 斜率（$0.0189$）较正常肺（$0.0056$）升高约 3.4–3.6 倍（$p = 0.007$）；flank NSCLC（$0.0083$）较正常肺升高约 1.5 倍（$p = 0.20$，ns）；CRC xeno 斜率为 $0.0088$。净乳酸收支计算（Extended Data Fig. 4C）证实：**原发瘤虽可氧化部分循环乳酸，但其糖酵解产乳酸速率是 TCA 耗乳酸速率的 7–53 倍，表现为典型的净乳酸外排（Warburg 表型）**。
- **Panel E（ATP 来源占比拆解）**：健康组织绝大多数 ATP 来自 OXPHOS（糖酵解占比中位数仅 **1.8%**，至少 **$>90\%$** 来自 TCA-OXPHOS，棕色脂肪因 UCP1 解偶联/高糖摄取略高）。原发实体瘤的糖酵解 ATP 占比大幅抬升至 **11%–30%**，但请注意：**超过 70%–89% 的肿瘤 ATP 依然依赖线粒体氧化磷酸化生成！** ⭐
- **Panel F–H（总 ATP 生成速率全面低于正常组织）**：将糖酵解与 TCA-OXPHOS 合并后，原发瘤上调的糖酵解远远无法弥补 TCA 暴跌造成的产能缺口！**原发瘤平均总 ATP 生成速率仅约 $0.8\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$，而健康组织均值高达 $10.6\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$**（相差约 13 倍）：
  - 正常胰腺（~$6.3\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$） vs flank PDAC（~$0.9\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$），$p < 0.001$（Panel G）；
  - 正常肺（~$3.5\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$） vs GEMM NSCLC（~$1.3\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）与 flank NSCLC（~$0.65\,\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$），均 $p < 0.001$（Panel H）。
- **Panel I（机制实证：$[\text{U-}^{13}\text{C}]$ 缬氨酸示踪蛋白合成通量）**：既然总 ATP 产量低这么多，肿瘤凭什么还能不断增殖？作者在小鼠体内恒速输注 $20\,\text{mM}$ $[\text{U-}^{13}\text{C}]$ 缬氨酸 3–4 小时，经甲醇-氯仿沉淀去除游离氨基酸并酸水解（$6\,\text{M}$ HCl，$98\,^\circ\text{C}$ 过夜）测定总蛋白中标记缬氨酸占比。结果显示：**正常外分泌胰腺每小时合成约 6.8% 的总蛋白（用于海量消化酶分泌），而 flank PDAC 的蛋白合成速率骤降至约 1.6%/h，下降约 4 倍（$p < 0.001$）**！这直接实证了“去分化关停特化耗能功能 $\to$ 节省 ATP 预算”的核心假说。

---

## 四、机制升维：去分化节能假说、线粒体膜电位悖论与转移灶通量翻转

### 4.1 “正常组织特化耗能 vs 肿瘤去分化节能”的能量重分配逻辑

传统肿瘤代谢直觉多源自**静息淋巴细胞活化模型**（如 T 细胞从休眠 G0 期受抗原刺激进入高速增殖期，需全面上调糖酵解与线粒体呼吸）。Bartman 等人尖锐指出，**绝大多数实体瘤并非起源于代谢休眠细胞，而是起源于高耗能的特化上皮细胞**（如肾小管上皮持续泵 $\text{Na}^+/\text{K}^+$、外分泌胰腺腺泡细胞高通量合成消化酶）。

![bartman2023_illust2_atp_budget_reallocation](../attachments/Zotero/bartman2023Slow/bartman2023_illust2_atp_budget_reallocation.webp)

> [!tip] 原理插图导读
> 上图直观对比了正常分化器官与原发实体瘤的 ATP 收支结构：正常组织（左）为维持分泌、离子泵转运、机械收缩等“公用事业级”生理功能，被迫保持极高的 TCA 通量与 ATP 产率（均值 ~10.6 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）；而原发实体瘤（右）在癌基因驱动去分化后，彻底剥离了这些昂贵的组织特化任务（如 PDAC 蛋白合成骤降 ~4 倍），仅需将微薄的 ATP 预算（均值 ~0.8 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）集中用于自身增殖与生物合成。底栏揭示了由此引发的**生物物理级联反应**：低 ATP 消耗 $\to$ ATP 合酶（复合物 V）质子回流受阻 $\to$ 线粒体膜间隙质子堆积 $\to$ 线粒体膜电位 $\Delta\Psi_m$ 反而升高！

这一发现巧妙化解了肿瘤线粒体领域一个著名悖论——Momcilovic et al. (2019 *Nature*) 曾用 $^{18}\text{F}$-BnTP PET 观察到部分非小细胞肺癌的**线粒体膜电位（$\Delta\Psi_m$）高于正常组织**。Bartman 等人指出，这并不代表线粒体呼吸通量高，恰恰相反，**很可能是下游 ATP 消耗不足导致 ATP 合酶（Complex V）出现“背压瓶颈（bottleneck）”，质子梯度无法泄放，使肿瘤线粒体处于“满电却无处输出（supercharged mitochondria with nowhere to put the available energy）”的状态**。⭐ 同时，低 ATP 需求与低 TCA 耗氧赋予了原发实体瘤在缺氧、贫营养且免疫竞争激烈的肿瘤微环境（TME）中极强的生存韧性。

```mermaid
flowchart LR
    A["正常特化上皮细胞<br/>(胰腺腺泡 / 肾小管上皮)"] -->|"高强度特化生理任务<br/>(消化酶合成 / Na+-K+泵)"| B["高 ATP 消耗需求"]
    B -->|"ADP 充足驱动复合物 V"| C["高 TCA 通量 & 高 OXPHOS<br/>(总 ATP ~10.6 μmol/min/g)"]
    A -->|"癌基因驱动去分化<br/>(Kras / Trp53 / Stk11)"| D["原发实体瘤<br/>(PDAC / NSCLC / CRC)"]
    D -->|"关停特化生理任务<br/>(PDAC 蛋白合成 ↓ ~4倍)"| E["低 ATP 消耗需求"]
    E -->|"ATP 合酶背压受阻"| F["ΔΨm 升高 (满电待机)<br/>TCA 通量 ↓ 3.3–25倍"]
    D -->|"PI3K/癌基因信号 + 供能补偿"| G["Warburg 糖酵解 ↑ 1.5–3.6倍<br/>(净乳酸外排 7–53倍)"]
    F --> H["总 ATP 产量显著降低 (~0.8 μmol/min/g)<br/>但 >70% 仍来自 OXPHOS"]
    G --> H
    H --> I["贫营养/缺氧 TME 中获得生存优势"]
```

### 4.2 `[背景补充｜2023 Nature 正式发表版]` 从原发灶到转移灶与白血病的通量翻转

> [!info] 2023 *Nature* 正式发表版对本预印本的核心拓展 `[背景补充]`
> 在 2021 年 bioRxiv 预印本基础上，Bartman et al. 于 2023 年正式发表在 *Nature*（614: 349–357）的完整论文将标题更新为 ***Slow TCA flux and ATP production in primary solid tumours but not metastases***，新增了三大具有直接临床转化意义的维度（*注：下列 2023 正式版新增实验的具体实测数值在本语料库 2021 预印本 PDF 中未包含，故标注“本预印本原文未报告”*）：
> 1. **原发瘤 vs 肺转移灶的通量翻转**：在小鼠乳腺癌（如 MMTV-PyMT / 4T1 等转移模型）中，**原发乳腺实体瘤**同样呈现极低的 TCA 通量与 ATP 生成速率；然而，当肿瘤细胞播散定植形成**肺转移灶（lung metastases）**时，其 TCA 循环通量与总 ATP 生成速率**显著高于原发实体瘤**（具体倍数本预印本原文未报告），重新激活线粒体氧化产能。
> 2. **血液肿瘤（白血病）的高 TCA 表型**：与实体瘤相反，**白血病模型**（如 T-ALL 等，起源于静息淋巴细胞且处于富氧血循环微环境）在恶性增殖时显著上调 TCA 通量与 OXPHOS 产能（具体数值本预印本原文未报告），印证了本预印本 Discussion 中“静息淋巴细胞活化需全面上调代谢，而实体瘤起源于高代谢上皮则通过去分化节能”的前瞻预言。
> 3. **OXPHOS 抑制剂（如复合物 I 抑制剂 IACS-010759）的精准治疗窗口**：原发实体瘤因本就处于低 TCA/低 ATP 状态，对电子传递链复合物 I 抑制剂的抗肿瘤敏感性受限；而**高 TCA 通量的肺转移灶与白血病**对 OXPHOS 抑制高度敏感（可显著抑制转移负荷或白血病进展），这为临床上 OXPHOS 抑制剂在实体瘤Ⅰ期试验中疗效不佳、却在特定转移/血液肿瘤亚群具备潜力的现象提供了直接的体内通量学解释。⭐

![bartman2023_illust3_primary_vs_metastasis_paradigm](../attachments/Zotero/bartman2023Slow/bartman2023_illust3_primary_vs_metastasis_paradigm.webp)

> [!tip] 原理插图导读
> 上图将本预印本与 2023 *Nature* 正式版整合为完整的“肿瘤演进三阶段线粒体通量光谱”：**正常宿主器官（左）**因特化生理功保持高 TCA/高 ATP；**原发实体瘤（中）**因去分化节能使 TCA 骤降 3.3–25 倍并呈现低 OXPHOS 抑制敏感性；**肺转移灶与白血病（右，2023 *Nature* 正式版增补）**则发生通量翻转，重新高度依赖线粒体氧化磷酸化，从而暴露出靶向复合物 I（如 IACS-010759）的治疗脆弱窗口。

---

## 五、核心定量对比表与实验方法参数汇总

### 5.1 正常宿主组织 vs 原发实体瘤 vs 转移灶/白血病 核心能量代谢对比表

| 比较维度 | 正常宿主组织（15 种器官） | 原发实体瘤（5 种模型，本预印本实测） | 肺转移灶与白血病 `[背景补充｜2023 Nature 正式版]` |
| :--- | :--- | :--- | :--- |
| **代表模型 / 器官** | 心、膈肌、肾、肝、胰腺、肺、结肠、骨骼肌等 | GEMM/flank PDAC、GEMM/flank NSCLC、HCT116 CRC xeno | 乳腺癌肺转移灶、白血病模型（本预印本原文未报告模型细节） |
| **TCA 标记半衰期 $t_{1/2}$** | 胰腺 8 min / 肺 11 min / 结肠 7 min（乳酸）；胰腺 3 min（谷氨酰胺） | flank PDAC 39 min / GEMM NSCLC 40 min / flank NSCLC 61 min / CRC 76 min | 显著短于对应原发实体瘤（具体 $t_{1/2}$ 本预印本原文未报告） |
| **绝对 TCA 通量 $J_{\text{TCA}}$** | 心 ~3400、膈肌 ~1900、肾 ~1700、结肠 ~600、胰腺 ~430、肺 ~230 $\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ | 较对应正常组织**下降 3.3–25 倍**（$p < 0.001$ 或 $p = 0.04$） | **显著高于原发实体瘤**（具体数值本预印本原文未报告） |
| **糖酵解通量 $J_{\text{glucose}}$** | 棕脂 ~650、脑 ~330、膈肌 ~190、肺 ~43、胰腺 ~14 $\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$ | 较对应正常组织**上调 1.5–3.6 倍**（GEMM NSCLC $p=0.007$；flank PDAC $p<0.001$） | 保持活跃糖酵解同时伴随高氧化代谢（具体数值原文未报告） |
| **净乳酸收支** | 肾、肝、心为净耗乳酸器官；棕脂、比目鱼肌为净产器官 | **净外排乳酸**（产/耗比高达 **7–53 倍**） | 具体净乳酸收支比本预印本原文未报告 |
| **糖酵解 ATP 占比** | 中位数 **1.8%**（$>90\%$ 来自 OXPHOS） | **11%–30%**（仍 **$>70\%$ 来自 OXPHOS**） | OXPHOS 产能占比与绝对量回升（具体比例原文未报告） |
| **总 ATP 生成速率 $J_{\text{ATP}}$** | 均值 **~10.6 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$**（胰腺 ~6.3、肺 ~3.5、膈肌 28） | 均值 **~0.8 $\mu\text{mol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$**（flank PDAC ~0.9、GEMM NSCLC ~1.3、flank NSCLC ~0.65） | **显著高于原发实体瘤**（具体数值本预印本原文未报告） |
| **生理耗能驱动机制** | 维持特化生理功能（胰腺蛋白合成 ~6.8%/h、肾皮质泵离子、心肌收缩） | 癌基因驱动去分化关停特化任务（PDAC 蛋白合成降至 ~1.6%/h，下降 ~4 倍） | 转移定植/循环增殖高能量需求（机制细节见 2023 正式版） |
| **OXPHOS 抑制敏感性** | 高代谢器官（心/肾/神经）易受系统毒性限制 | 敏感性较低（本预印本未直接给药测试） | **高敏感治疗窗口**（如复合物 I 抑制剂 IACS-010759） |

### 5.2 五种原发实体瘤模型基因型与动力学参数精确汇总（提取自本 PDF 原文）

| 肿瘤模型简称 | 遗传背景 / 细胞系与宿主 | 示踪剂 | 肿瘤 $t_{1/2}$ vs 正常组织 $t_{1/2}$ | TCA 通量变化与统计显著性 | 2-DG 糖酵解斜率与通量变化 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **flank PDAC** | `Pdx1-cre; LSL-KrasG12D/+; LSL-Trp53-R172H/+` 同源皮下移植（C57Bl/6） | $[\text{U-}^{13}\text{C}]$ 乳酸 / 谷氨酰胺 | 39 min vs 8 min（乳酸）；29 min vs 3 min（谷氨酰胺） | 显著降低（乳酸 $p<0.001$；谷氨酰胺 $p=0.04$） | 斜率 0.0065 vs 0.0018（升高 ~3.6 倍，$p<0.001$） |
| **GEMM PDAC** | `Pdx1-cre; LSL-KrasG12D/+; Trp53fl/fl` 自发成瘤（5–8 周龄） | $[\text{U-}^{13}\text{C}]$ 谷氨酰胺 | 原文图 4M 未标具体 $t_{1/2}$ 数值（曲线显著变缓） | 显著降低（$p=0.04$） | 本预印本原文未报告 2-DG 数据 |
| **GEMM NSCLC** | `LSL-KrasG12D/+; Trp53fl/fl; LKB1(Stk11)fl/fl` + Ad-Cre 鼻腔滴注 | $[\text{U-}^{13}\text{C}]$ 乳酸 | 40 min vs 11 min | 显著降低约 3.3 倍（$p<0.001$） | 斜率 0.0189 vs 0.0056（升高 ~3.6 倍，$p=0.007$） |
| **flank NSCLC** | `LSL-KrasG12D/+; Trp53fl/fl` 细胞系皮下移植（C57Bl/6） | $[\text{U-}^{13}\text{C}]$ 乳酸 | 61 min vs 11 min | 显著降低（$p<0.001$） | 斜率 0.0083 vs 0.0056（升高 ~1.5 倍，$p=0.20$, ns） |
| **CRC xeno** | 人源 HCT116 结肠癌细胞皮下移植（CD1 裸鼠） | $[\text{U-}^{13}\text{C}]$ 乳酸 | 76 min vs 7 min | 显著降低约 25 倍（$p<0.001$） | 斜率 0.0088（正常结肠因信噪比问题未计入对比） |

### 5.3 体内动态示踪实验与质谱分析流程总览

```mermaid
flowchart TD
    S1["动物准备与颈静脉插管<br/>(术后恢复 >=5 天；9:00 禁食；13:00 连接静置 1 h)"] --> S2{"选择动力学示踪轨"}
    S2 -->|"TCA 通量主轨"| T1["预充式 [U-13C] 乳酸<br/>(1.67% 水溶液, 30s 预充 + 0.3 uL/g/min)"]
    S2 -->|"TCA 正交验证轨"| T2["预充式 [U-13C] 谷氨酰胺<br/>(100 mM 生理盐水, 60s 预充 + 0.1 uL/g/min)"]
    S2 -->|"糖酵解通量轨"| T3["动态 [1-13C] 2-DG 输注<br/>(8.3 mM, 0-15 min, 2.5 nmol/g/min)"]
    S2 -->|"蛋白合成耗能轨"| T4["恒速 [U-13C] 缬氨酸输注<br/>(20 mM, 3-4 h, 无预充)"]
    T1 --> E1["液氮冷却 Wollenberger 钳瞬间速冻<br/>(-80°C 保存)"]
    T2 --> E1
    T3 --> E1
    T4 --> E1
    E1 --> M1["CryoMill 低温研磨 + 40:40:20 ACN/MeOH/H2O 提取<br/>(内标绝对定量 + HILIC Q Exactive Plus Orbitrap)"]
    E1 -->|"90s 肾脏空间成像"| M2["10 um 冰冻切片 + NEDC 基质喷涂<br/>(9.4T MALDI-FTICR, 20 um 分辨率)"]
    M1 --> C1["El-MAVEN + accucor / MIDview_isocorrCN 校正<br/>R nls()/lm() 拟合 + Welch-Satterthwaite 检验"]
```

---

## 六、批判性评述与领域局限（学者视角）

1. **通量测定的三大数学假设边界**：作者在 Methods 中坦承 $J_{\text{TCA}} = kP$ 依赖两项强假设——其一，**组织内 TCA 代谢物充分混合且无严重亚细胞/细胞类型区室化**（但肿瘤内部高度异质，包含癌细胞、CAFs 与浸润免疫细胞，整体组织均值可能掩盖局部高通量肿瘤干细胞的信号）；其二，**前体（血乳酸与组织内乳酸）标记速度必须远快于 TCA 标记速度**。在心脏、膈肌与肾脏等超高通量器官中，组织内乳酸标记速率未能大幅领先 TCA，导致其绝对通量被轻微低估（这也解释了为何全器官加和耗氧 1026 低于代谢笼实测 1930 $\text{nmol}\cdot\text{min}^{-1}\cdot\text{g}^{-1}$）。
2. **P/O 比恒定假设与质子漏（Proton Leak）**：总 ATP 生成计算假设所有健康组织与肿瘤具有相同的氧化磷酸化偶联效率（14.5 ATP / 二碳单元）。实际上，棕色脂肪高表达 UCP1 发生剧烈质子漏解偶联，而部分肿瘤亦可能存在解偶联蛋白变化或 ROS 漏泄，因此 $J_{\text{ATP}}$ 属于“基于完整偶联效率推算的理论上限（implied ATP production）”。
3. **禁食状态与糖原周转**：所有输注均在禁食 5.5–6.5 小时后进行，以最小化糖原净合成对 $J_{\text{glucose}}$ 的干扰；在进食（高胰岛素）状态下，肝脏与肌肉的糖酵解/糖原分流及肿瘤营养竞争格局可能发生动态偏移。
4. **“低 TCA 通量”绝不等于“线粒体无用”**：⭐ 这是初学者最易犯的误读！原发实体瘤虽然 TCA 绝对转速慢了 3.3–25 倍，但 **70%–89% 的 ATP 依然来自线粒体**，且 TCA 循环与 ETC 仍是合成**天冬氨酸（支持嘌呤/嘧啶核酸合成）、柠檬酸（支持脂质合成）以及维持胞内 $\text{NAD}^+/\text{NADH}$ 氧化还原稳态**的不可替代枢纽。

```mermaid
mindmap
  root(("Bartman 2023 核心认知升级"))
    ("方法学革命")
      ("预充式 [U-13C] 乳酸: <60s 血稳态")
      ("J_TCA = k × P: 速率常数 × 代谢物池")
      ("动态 [1-13C] 2-DG: 绝对糖酵解定量")
      ("90s MALDI-FTICR: 20 um 空间通量成像")
    ("原发瘤颠覆发现")
      ("5 种实体瘤 TCA 通量 ↓ 3.3–25 倍")
      ("糖酵解 ↑ 1.5–3.6 倍, 净排乳酸 7–53 倍")
      ("总 ATP 均值 ~0.8 vs 10.6 umol/min/g")
      (">70% 肿瘤 ATP 仍源自 OXPHOS")
    ("生理与生物物理机制")
      ("去分化关停特化功能: PDAC 蛋白合成 ↓ 4 倍")
      ("ATP 需求低 → 复合物 V 背压 → ΔΨm 升高")
      ("贫营养/缺氧 TME 生存优势")
    ("2023 Nature 转化延伸")
      ("肺转移灶与白血病 TCA 通量显著回升")
      ("OXPHOS 抑制剂精准窗口: 转移灶/白血病")
```

---

## 七、高阶自测题（含折叠解析）

### 题目 1（方法学动力学陷阱）
在 Figure 1E–G 中，白色脂肪（white adipose）经预充式 $[\text{U-}^{13}\text{C}]$ 乳酸输注测得的 TCA 标记速率常数 $k$（约 $0.24\,\text{min}^{-1}$）显著高于胰腺（约 $0.09\,\text{min}^{-1}$）和肺（约 $0.06\,\text{min}^{-1}$），但最终算得的绝对 TCA 通量 $J_{\text{TCA}}$ 却几乎垫底。请用动力学方程解释其物理本质，并说明为何计算 $P$ 时必须把谷氨酸和天冬氨酸纳入总池。

> [!success]- 参考答案与深度解析
> 1. **池大小效应（Pool Size Effect）**：根据 $J_{\text{TCA}} = k \cdot P$，标记速率常数 $k = J_{\text{TCA}} / P$ 反映的是“单位时间内整个池子被置换的比例（周转分数）”。白色脂肪细胞体积几乎全被脂滴占据，线粒体与水溶性代谢物含量极低，其 TCA 代谢物总池 $P$ 极小（仅数百 $\mu\text{M}$，远低于胰腺的 ~$4600\,\mu\text{M}$）。就像往一个顶针里滴水只需几秒就满（高 $k$），而往浴缸里注水更慢（低 $k$），但浴缸的水龙头绝对流速（$J_{\text{TCA}}$）远大于顶针。
> 2. **谷氨酸与天冬氨酸的快速同位素平衡**：在活体组织中，转氨酶催化 $\alpha$-KG $\leftrightarrow$ 谷氨酸及 OAA $\leftrightarrow$ 天冬氨酸的双向交换速率远高于 TCA 循环本身转速。因此，进入 TCA 的 $^{13}\text{C}$ 碳原子不仅要填满经典有机酸，还必须同步稀释并填满高浓度的谷氨酸和天冬氨酸碳池（二者往往占总 $P$ 的绝大部分）。若遗漏这两种氨基酸，将严重低估真实碳池 $P$，导致算出的绝对 $J_{\text{TCA}}$ 偏低数倍。

### 题目 2（同位素交换伪影识别）
在 Figure 2B 的正交验证中，几乎所有器官使用 $[\text{U-}^{13}\text{C}]$ 谷氨酰胺与 $[\text{U-}^{13}\text{C}]$ 乳酸测得的速率常数 $k$ 均落于斜率为 1 的直线附近（$R^2 = 0.90$），唯有**肝脏**显著偏离（乳酸法 $k$ 远高于谷氨酰胺法）。请从肝脏特有的代谢通路出发解释该偏差的生化来源。

> [!success]- 参考答案与深度解析
> 肝脏是哺乳动物核心的**糖异生器官**，高表达丙酮酸羧化酶（PC）与磷酸烯醇式丙酮酸羧激酶（PEPCK）/苹果酸酶（ME），存在高速的**丙酮酸循环（pyruvate cycling）**：$[\text{U-}^{13}\text{C}]$ 乳酸生成的 $m+3$ 丙酮酸可直接经 PC 羧化进入 OAA/苹果酸/琥珀酸四碳池，并与丙酮酸快速往返交换。这种**非氧化性回补与碳交换（anaplerotic exchange）**无需经过柠檬酸合酶与完整的 TCA 氧化脱羧循环即可快速抬高 TCA 中间体的同位素标记速率，从而造成乳酸法对肝脏真实氧化 TCA 通量的系统性高估；而谷氨酰胺经 $\alpha$-KG 进入则避开了丙酮酸羧化交换伪影。

### 题目 3（Warburg 效应与膜电位悖论）
既然 Bartman 等人发现原发实体瘤的绝对 TCA 通量较正常组织暴跌 3.3–25 倍，如何合理解释以下两个看似矛盾的经典实验事实：（1）原发实体瘤依然净外排大量乳酸（7–53 倍于其 TCA 乳酸消耗）；（2）Momcilovic et al. (2019 *Nature*) 发现部分非小细胞肺癌在活体中反而呈现**高于正常组织的线粒体膜电位（$\Delta\Psi_m$）**？

> [!success]- 参考答案与深度解析
> 1. **净乳酸外排的成因**：原发瘤虽然氧化消耗少量循环乳酸，但癌基因（如 PI3K/AKT/KRAS）强力驱动葡萄糖转运体与糖酵解酶上调，使葡萄糖摄取与糖酵解产乳酸速率上升 1.5–3.6 倍；与此同时，TCA 循环转速却被压低了 3.3–25 倍。分子（产乳酸）上升而分母（TCA 耗乳酸）骤降，二者叠加自然导致产/耗比高达 7–53 倍，呈现剧烈的净乳酸外排。
> 2. **高 $\Delta\Psi_m$ 的生物物理机制（ATP 合酶背压瓶颈）**：线粒体呼吸链将质子泵至膜间隙建立 $\Delta\Psi_m$，而 **ATP 合酶（复合物 V）**则依赖胞内 ADP 供应放行质子回流以合成 ATP。当肿瘤细胞通过去分化关闭了特化生理耗能任务后，胞内 ATP 消耗需求骤降、ADP 再生受限，导致 ATP 合酶催化受阻（类似水电站下游闸门关闭），质子梯度在膜间隙蓄积反而推高 $\Delta\Psi_m$，同时通过热力学背压反馈抑制 ETC 与 TCA 循环转速。这证明原发瘤并非“线粒体损坏”，而是处于“满电待机”状态。

### 题目 4（离体 vs 活体代谢测定的认知陷阱）
在 Figure 2C 中，大多数正常器官由活体 TCA 通量推算的耗氧量（$J_{\text{O}_2} = 3 J_{\text{TCA}}$）与经典离体组织切片实测耗氧量高度吻合（$R^2 = 0.85$），唯独**心脏**和**膈肌**的活体值高出离体切片数倍至十余倍。这一差异对肿瘤代谢研究（尤其是体外细胞培养 vs 活体肿瘤）有何深层方法学警示？

> [!success]- 参考答案与深度解析
> 心脏与膈肌在活体内的核心能耗用于**不间断的机械收缩做功**；一旦被切成离体组织切片，肌肉失去神经-电生理搏动与机械负荷，ATP 需求瞬间崩塌，耗氧量随之暴跌（灌流跳动心脏的耗氧量较静止切片高约 20 倍）。这一现象对肿瘤代谢研究的深刻警示在于：**能量通量（$J_{\text{TCA}}$、$J_{\text{ATP}}$）不是细胞固有的静态属性，而是由其所处的生理功能负荷与微环境需求动态门控（demand-driven）的**。体外 2D 培养基中处于超生理氧分压与过量营养下的癌细胞系，其代谢通量无法反映活体原发瘤（低灌注、低特化负荷）或转移灶（脱离原发微环境、高氧化应激与定植负荷）的真实能量状态。

### 题目 5（临床转化与精准靶向策略）
结合本预印本的核心发现与 2023 *Nature* 正式发表版对转移灶/白血病的拓展，请分析为何靶向线粒体复合物 I 的小分子抑制剂（如 IACS-010759）在晚期原发实体瘤临床试验中往往面临“治疗窗狭窄（毒性大而原发灶缩瘤有限）”的困境，并提出基于体内通量分层的合理临床转化策略。

> [!success]- 参考答案与深度解析
> 1. **治疗窗狭窄的双重通量学根源**：
>    - **高毒性端（正常器官）**：Figure 1G 与 Figure 5F 清晰表明，心脏、膈肌、肾皮质、红肌等正常生命器官的 TCA 通量与 ATP 产率高达原发实体瘤的 10–50 倍以上，且 $>90\%$ 依赖 OXPHOS；系统性给予强效 OXPHOS 抑制剂极易首先击穿高耗能正常器官（引发乳酸性酸中毒、神经/心肌毒性）。
>    - **低响应端（原发实体瘤）**：原发实体瘤本就已通过去分化将 TCA 通量压至极低水平，并具备 11%–30% 的糖酵解产能缓冲，因此对复合物 I 抑制的急性杀伤耐受度远高于预期。
> 2. **基于通量分层的转化策略**：应避免在低 TCA 通量的原发实体瘤中单药盲目使用强效 OXPHOS 抑制剂，而是（a）精准锁定 **2023 *Nature* 揭示的高 TCA/高 OXPHOS 依赖亚群——即远端转移灶（如预防/清除肺转移）及白血病**；（b）探索将 OXPHOS 抑制剂与**抑制糖酵解补偿或阻断天冬氨酸代偿摄取**的方案联合，并利用无创动态代谢成像（如超极化 $^{13}\text{C}$-MRI 或新型线粒体 PET 探针）在治疗前筛选高氧化通量患者。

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
