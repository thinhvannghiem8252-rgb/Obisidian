---
title: Acetylation of MAT IIα represses tumour cell growth and is decreased in human hepatocellular cancer
tags:
- Literature/TumorMetabolism
- tumor-metabolism/one-carbon
- tumor-metabolism/methionine-cycle
- ptm/lysine-acetylation
- ptm/ubiquitylation
- cancer/hepatocellular-carcinoma
- literature-note/deep-read
authors:
- Hong-Bin Yang
- Ying-Ying Xu
- Xiang-Ning Zhao
- Shao-Wu Zou
- Ye Zhang
- Min Zhang
- Jin-Tao Li
- Feng Ren
- Li-Ying Wang
- Qun-Ying Lei
journal: Nature communications
year: 2015
doi: 10.1038/ncomms7973
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: yangAcetylationMATIIa2015
zotero-key: G3A9PSNW
zotero_uri: zotero://select/library/items/G3A9PSNW
published: '2015'
---

# Acetylation of MAT IIα represses tumour cell growth and is decreased in human hepatocellular cancer

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/G3A9PSNW)
> - **PDF 附件**：[Yang et al. - 2015 - Acetylation of MAT IIα represses tumour cell growth and is decreased in human hepatocellular cancer.pdf](zotero://open-pdf/library/items/5C2SZEPG)
> - **Citekey**：`@yangAcetylationMATIIa2015`

---

> [!abstract] 核心速览（One-Sentence Takeaway）
> 复旦大学雷群英团队在 *Nature Communications*（2015）首次揭示了甲硫氨酸循环限速酶 [[甲硫氨酸腺苷转移酶 IIα|MAT IIα]]（由 *MAT2A* 编码）的翻译后修饰调控机制：⭐ ==在叶酸剥夺条件下，乙酰转移酶 [[组蛋白乙酰转移酶 P300|P300]] 催化 MAT IIα 第 81 位赖氨酸（K81）乙酰化，进而招募锌指 E3 泛素连接酶 [[E3 泛素连接酶 UBR4|UBR4]] 介导其多聚泛素化与 26S 蛋白酶体降解==；相反，叶酸充足时 [[组蛋白去乙酰化酶 3|HDAC3]] 结合并去乙酰化 K81 以稳定 MAT IIα，维持 [[S-腺苷甲硫氨酸|SAM]] 供给与肿瘤快速增殖。在人原发性 [[肝细胞癌|HCC]] 中，MAT IIα K81 乙酰化水平显著下调并与总蛋白高表达呈显著负相关。

---

## 一、研究背景、代谢语境与核心科学问题

### 1.1 一碳代谢、甲硫氨酸循环与 MAT 催化反应

快速增殖的肿瘤细胞高度依赖 [[一碳代谢|One-Carbon Metabolism]]。胞外 [[叶酸|Folate]] 进入细胞后还原为 [[四氢叶酸|FH4 / Tetrahydrofolate]]，作为一碳单位载体驱动两类核心生物合成：其一为嘌呤与胸苷酸（dTMP）从头合成，服务于 DNA 复制；其二为通过甲基转移将 [[同型半胱氨酸|Homocysteine]] 再甲基化为 [[甲硫氨酸|Methionine]]，从而与 [[甲硫氨酸循环|Methionine Cycle]] 紧密偶联。

在甲硫氨酸循环中，[[甲硫氨酸腺苷转移酶|MAT]] 催化细胞内最主要甲基供体 [[S-腺苷甲硫氨酸|S-Adenosylmethionine (SAM)]] 的生物合成。其核心化学计量反应式如下（`[背景补充]`：经典酶学表明该两步反应需 $\text{Mg}^{2+}$ 与 $\text{K}^+$ 作为辅因子，先形成酶结合态三聚磷酸中间体再水解为焦磷酸与无机磷酸，原文未详述辅离子细节）：

$$\text{L-Methionine} + \text{ATP} + \text{H}_2\text{O} \xrightarrow[\text{Mg}^{2+},\,\text{K}^+]{\text{MAT II}\alpha} \text{S-Adenosylmethionine (SAM)} + \text{PP}_i + \text{P}_i$$

生成的 SAM 经各类甲基转移酶（DNMTs、HMTs 等）将甲基转移至 DNA、组蛋白、RNA 及蛋白质，自身转化为 [[S-腺苷同型半胱氨酸|S-Adenosylhomocysteine (SAH)]]。因此，胞内 $\text{SAM}/\text{SAH}$ 比值直接决定大分子全局甲基化潜能。

### 1.2 肝脏发育与癌变中的 *MAT1A* → *MAT2A* 同工酶转换

哺乳动物中两个独立基因编码同源催化亚基，且在肝脏生理与肝癌病理状态下存在经典的「同工酶转换（Isozyme Switch）」：

| 对比维度 | *MAT1A* 编码体系（生理成人肝） | *MAT2A* 编码体系（胎儿肝 / 肿瘤） |
| :--- | :--- | :--- |
| **催化亚基与寡聚态** | $\alpha 1$ 亚基；组装为 **MAT III**（二聚体）与 **MAT I**（四聚体） | $\alpha 2$ 亚基；组装为 **MAT IIα**（二聚体，由 $\alpha 2$ 亚基组成） |
| **组织与发育分布** | 主要高表达于健康成人肝细胞（肝脏是全身「SAM 工厂」） | 胎儿肝高表达；正常肝外组织维持低水平基础表达 |
| **肿瘤表达特征** | 肝细胞恶变过程中显著下调 | 在肝癌、胃癌、结肠癌等多种人类上皮性肿瘤中显著过表达 |
| **功能缺失表型** | 维持成人肝分化与代谢稳态 | 敲降 *MAT2A* 立即抑制肿瘤增殖，诱导细胞周期阻滞与凋亡 |
| **调控层级现状** | — | 既往集中于转录（Sp1、c-Myb、NF-κB、AP-1、启动子甲基化/组蛋白乙酰化）与 mRNA 稳定性；**翻译后修饰（PTM）此前几乎空白** |

### 1.3 物理/生理直觉类比：营养感知的「双态分子变阻器」

如果把 [[甲硫氨酸循环|Methionine Cycle]] 比作驱动肿瘤表观遗传与增殖的「高速涡轮引擎」，那么叶酸循环就是上游「燃料管线」。当燃料管线断供（叶酸剥夺）时，若细胞仅依靠关闭转录（下调 *MAT2A* mRNA）来减速，由于存量 mRNA 与长半衰期蛋白的惯性，反应往往迟滞数小时乃至一天以上。⭐ ==Yang et al. (2015) 发现的 K81 乙酰化–UBR4 泛素化轴，本质上是一套直接装在引擎叶片上的「实时代谢刹车」==：无需改变基因转录，只要胞外叶酸耗竭，P300 即刻给 MAT IIα 贴上 K81Ac 销毁标签，交由 UBR4 迅速清零存量蛋白，使 SAM 产出与增殖速率同步回落。

![yang2015_illust3_onecarbon_methionine_coupling](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_illust3_onecarbon_methionine_coupling.webp)

> [!tip] 原理插图导读（图 3：一碳代谢与甲硫氨酸循环偶联及同工酶转换）
> 本图左侧梳理了外源叶酸经 FH₄、5,10-CH₂-THF、5-CH₃-THF 向甲硫氨酸循环输送甲基的偶联路径，并特别标出原文的关键阴性对照——尽管丝氨酸羟甲基转移与甘氨酸裂解是一碳单位的主要来源，但二者均**不调控** MAT IIα K81 乙酰化；右侧对比了正常成人肝（*MAT1A*）与肝癌（*MAT2A*）的同工酶转换，并定位了本研究在「转录–转录后–翻译后」三层级联调控中填补的最后一块拼图。

---

## 二、全文因果证据链与核心机制全景

在进入逐 Figure 精讲前，先通过全景架构图与 Mermaid 逻辑流锁定全文五层递进式因果论证。

![yang2015_illust4_evidence_chain_hcc](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_illust4_evidence_chain_hcc.webp)

> [!tip] 原理插图导读（图 4：五层因果证据链与 HCC 临床队列全景）
> 本图浓缩了 Yang et al. (2015) 从 Figure 1 到 Figure 6 的全部定量节点与临床统计：位点鉴定（Fig. 1）→ 营养调控与蛋白酶体降解（Fig. 2）→ E3 连接酶 UBR4 鉴定（Fig. 3）→ P300/HDAC3 可逆酶对（Fig. 4–5）→ HepG2 敲降回补、无叶酸裸鼠成瘤及 80 对人 HCC 临床队列验证（Fig. 6）。底部特别标注了原文第 8 页关于 32 对临床样本的著名文字笔误勘误。

```mermaid
flowchart TD
    A["胞外营养状态: 叶酸 (Folate) 浓度变化"] --> B{"叶酸是否充足?"}
    B -->|"叶酸剥夺 (0 mg/L)"| C["MAT IIα–P300 结合增强 (2.1×)<br/>MAT IIα–HDAC3 解离"]
    B -->|"叶酸充足 (1 mg/L) 或 HCC 中 HDAC3 ↑"| D["MAT IIα–HDAC3 结合增强 (2.3×)<br/>P300 / UBR4 复合物解离"]
    C --> E["P300 利用 Acetyl-CoA<br/>催化 MAT IIα K81 乙酰化 (↑ 3.6×)"]
    E --> F["招募锌指 E3 连接酶 UBR4<br/>触发高分子量 Poly-Ub"]
    F --> G["26S 蛋白酶体降解 (MG132 可逆转)<br/>MAT IIα 蛋白 ↓ 至 0.2× (mRNA NS)"]
    G --> H["胞内 SAM/SAH ↓ & 全局 DNA 甲基化 ↓<br/>平衡 / 抑制肿瘤细胞增殖"]
    D --> I["HDAC3 催化 K81 去乙酰化 (↓ 至 0.2×)<br/>阻断 UBR4 介导的泛素化"]
    I --> J["MAT IIα 蛋白稳定积累<br/>半衰期显著延长"]
    J --> K["维持高 SAM/SAH 与全局甲基化<br/>驱动肝癌细胞快速增殖与成瘤"]
```

---

## 三、逐 Figure 深度精讲与零幻觉实验参数提取

### 3.1 Figure 1：MAT IIα K81 位点鉴定与特异性抗体工具构建

![yang2015_fig1](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig1.webp)

- **Panel a（外源乙酰化与 HDAC 抑制剂响应）**：在 HEK293T 与 Chang's 细胞中转染 Flag-MAT IIα，以泛乙酰化赖氨酸抗体（Pan-Ac）检测。经 **10 μM [[曲古抑菌素 A|TSA]]**（HDAC I、II、IV 类抑制剂）处理 **18 h** 后，Flag-MAT IIα 的 Pan-Ac/Flag 比值在 HEK293T 中由 `1.0` 升至 **`2.8`**，在 Chang's 细胞中由 `1.0` 升至 **`3.5`**（约 2–3 倍上调）。
- **Panel b（进化保守性比对）**：前期质谱（MS，Supplementary Fig. 1a）在 MAT IIα 上仅鉴定出 **K81** 为唯一候选乙酰化位点。序列比对显示，K81 及其侧翼十肽 **`AAVDYQKVVR`** 从果蝇（*D. melanogaster*）到大鼠、小鼠、牛、犬、黑猩猩及人类呈 **100% 绝对保守**，强烈提示其承担核心进化调控功能。
- **Panel c（K81 突变验证主位点）**：将 K81 分别突变为精氨酸（K81R）或谷氨酰胺（K81Q）。未处理时，WT 乙酰化基线为 `1.0`，而 K81R 与 K81Q 均骤降至 **`0.4`**；加入 TSA 后，WT 显著升至 **`2.6`**，而 K81R（`0.3`）与 K81Q（`0.4`）完全丧失对 TSA 的响应。⭐ ==这直接证明 K81 是测试条件下 MAT IIα 的主要乙酰化位点==。
- **Panel d–f（K81Ac 位点特异性抗体的三重质控）**：
  - **点杂交（d）**：自制兔多抗（K81Ac antibody，Shanghai Genomic Inc. 制备）在 500、200、100、50 ng 梯度下特异性识别 K81Ac 修饰肽段，几乎不识别未修饰肽段。
  - **敲降验证（e）**：在 HEK293T 中转染 `siMAT2A`，MAT IIα/β-actin 与 K81Ac/β-actin 信号同步由 `1.0` 降至 **`0.1`**。
  - **肽段竞争阻断（f）**：将稀释至 1:200 的 K81Ac 抗体与 **300 μg/mL** 的 K81Ac 抗原肽或非乙酰化 K81 肽于 37 °C 预孵育 1 h。结果显示 K81Ac 肽段几乎完全抹除信号（相对强度由 `0.8` 降至 **`0.1`**），而非乙酰化肽段无阻断作用（`1.2`）。
- **Panel g（多细胞系内源验证）**：利用上述 K81Ac 抗体，在 **HEK293T、HeLa、HepG2** 三种细胞系中均检测到 TSA 处理显著上调内源 MAT IIα 的 K81Ac/MAT IIα 比值（分别由 `1.0` 升至 **`2.7`**、**`2.0`** 与 **`2.7`**）。

---

### 3.2 Figure 2：叶酸剥夺上调 K81 乙酰化并经泛素-蛋白酶体途径降解 MAT IIα

![yang2015_fig2](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig2.webp)

- **Panel a（叶酸浓度梯度与双向反向变化）**：由于叶酸循环与丝氨酸/甘氨酸代谢共同向甲硫氨酸循环提供一碳单位，作者分别测试三者对 K81Ac 的影响。结果显示：**丝氨酸与甘氨酸均无效应（data not shown）**；而将 HEK293T 培养于不同叶酸浓度培养基（`1`、`0.25`、`0.06`、`0 mg/L`）**48 h** 后，随着叶酸递减：
  - 按 MAT IIα 归一化：K81Ac/MAT IIα 比值依次攀升为 `1.0 → 1.6 → 2.4 → 3.6`；
  - 按 β-actin 归一化：MAT IIα 稳态总蛋白水平依次跌落为 `1.0 → 0.8 → 0.5 → 0.2`。
  - 肝癌细胞系 Huh7 中重复得到一致结果（Supplementary Fig. 2a）。
- **Panel b（排除转录水平调控）**：qPCR 检测显示，1 mg/L 与 0 mg/L 叶酸处理下 *MAT2A* 相对 mRNA 水平无统计学差异（**NS**），锁定调控发生在**转录后/翻译后水平**。
- **Panel c & g（MG132 证实 26S 蛋白酶体依赖）**：
  - 在 Panel c 中，无叶酸使内源 MAT IIα/β-actin 降至 `0.3`，而加入蛋白酶体抑制剂 **10 μM [[MG132]] 处理 6 h** 可将其完全挽救至 **`1.2`**（正常叶酸 + MG132 为 `1.1`）。在 HEK293T、H1299、U937 中单用 MG132 均导致 MAT IIα 积累（Supplementary Fig. 2c）。
  - 在 Panel g 的 [[放线菌酮|CHX]] 追逐实验（0–8 h）中，叶酸充足（1 mg/L）组 MAT IIα 高度稳定；叶酸剥夺（0 mg/L）组在 4、6、8 h 出现显著衰减（$P<0.01$ 至 $P<0.001$，8 h 跌至 `<0.2`）；而同时加入 MG132 完全恢复了蛋白半衰期。
- **Panel d（K81R 与 K81Q 均抵抗无叶酸诱导的半衰期缩短）**：在表达 Flag-MAT IIα WT、K81R 或 K81Q 的 HEK293 稳转细胞株中，无叶酸培养 48 h 后加入 **10 μg/mL CHX** 追踪 0–8 h。⭐ ==仅野生型 WT 半衰期急剧缩短（2 h 即 $P<0.01$，6–8 h $P<0.001$，8 h 降至 ~0.2）；而 K81R 与 K81Q 突变体在 8 h 内均保持 ~1.0 的稳定水平==。
- **Panel e & f（泛素梯带实验：K81 是泛素化触发开关）**：采用 1% SDS 变性裂解煮沸 10 min 再稀释 10 倍免疫沉淀（排除非共价互作蛋白干扰）。结果显示，TSA（e）或无叶酸（f）均强烈诱导 Flag-MAT IIα WT 的高分子量多聚泛素化（70–300 kDa 弥散条带）；而 **K81R 突变几乎完全阻断泛素化信号**，且对 TSA 和无叶酸彻底失敏。

> [!note] 精确参数核查与「原文未报告」清单（Figure 2）
> - 原文未报告具体被连接多聚泛素链的**受体赖氨酸位点**（即泛素链究竟直接连在 K81 之外的邻近赖氨酸上，还是存在其他空间位点），也未报告泛素链的连接拓扑类型（如 K48 vs K63 链，原文未报告，但结合 MG132 完全挽救可推断以蛋白酶体靶向型多聚泛素链为主 `[背景补充]`）。
> - 原文在 Fig. 2e–f 仅展示了 K81R（未在主图展示 K81Q）的泛素化梯带。

---

### 3.3 核心难点深度剖析：为何 K81R 与 K81Q 表现完全一致？

这是精读 Yang et al. (2015) 时最容易陷入教科书思维定式的核心考点！在传统乙酰化研究中，研究者习惯将 `K→R` 视为「去乙酰化模拟子」，将 `K→Q` 视为「乙酰化模拟子」。如果套用这一模板，K81Q 应当「模拟高乙酰化而加速降解、抑制增殖」——**但原文的实证结果恰恰相反**：无论是在 CHX 半衰期（Fig. 2d）、无叶酸体外增殖（Fig. 6b）还是裸鼠移植瘤体积与瘤重（Fig. 6c,d）中，==K81Q 与 K81R 均显著稳定 MAT IIα、促进肿瘤生长，且 K81R 与 K81Q 之间全程无统计学差异（NS）==。

![yang2015_illust2_ptm_crosstalk_k81_mutants](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_illust2_ptm_crosstalk_k81_mutants.webp)

> [!tip] 原理插图导读（图 2：K81R 与 K81Q 表型一致的生化逻辑拆解）
> 本图并列对比了 WT、K81R 与 K81Q 的侧链电荷、空间构型与下游降解结局，明确区分了「原文实证现象（Fig. 1c, 2d–f, 6b–e）」与「`[背景补充]` 机理推演」：K→Q 仅模拟了电荷中和，但谷氨酰胺侧链比真实乙酰化赖氨酸短约 2.5 Å 且缺少末端疏水甲基，无法构成能被 E3 连接酶 UBR4 精准识别的功能性乙酰化降解标签（Ac-degron）；同时由于 81 位不再是赖氨酸，它也彻底丧失了被 P300 动态乙酰化的可能，因此在功能上退化为与 K81R 等价的「不可乙酰化稳定突变体」。

---

### 3.4 Figure 3：串联亲和纯化鉴定锌指 E3 连接酶 UBR4

![yang2015_fig3](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig3.webp)

为寻找识别 K81Ac 并催化 MAT IIα 泛素化的特异性 E3 连接酶，作者构建了稳定表达 **SBP-Flag-MAT IIα**（链霉亲和素结合肽 + Flag 双标签）的 HEK293 稳转细胞株，在**叶酸剥夺**条件下行串联亲和纯化-质谱（TAP-MS），稳定捕获到锌指家族 E3 泛素连接酶 **[[E3 泛素连接酶 UBR4|UBR4]]**（ubiquitin protein ligase E3 component n-recognin 4）。

- **Panel a（UBR4 催化截短体过表达促降解）**：由于全长 UBR4 分子量极大（>570 kDa `[背景补充]`），作者过表达仅保留底物结合域与催化域的截短体 **`Flag-UBR4(D)`**（约 70 kDa）。在 HEK293T 中过表达 Flag-UBR4(D) 使内源 MAT IIα/β-actin 由 `1.0` 骤降至 **`0.3`**，而加入 MG132 将其完全逆转至 **`1.2`**（单用 MG132 对照为 `1.8`）。
- **Panel b（三组独立 siRNA 敲降挽救）**：设计 3 条独立 siRNA（`siUBR4-1/2/3`）及混合池（`siUBR4-T`），qPCR 验证敲降效率（单条降至 ~0.45–0.55，$P<0.01$；混合池降至 ~0.12，$P<0.001$）。无叶酸使对照 MAT IIα 蛋白降至 `0.3`，而 `siUBR4-1/2/3` 及 `siUBR4-T` 分别将其挽救至 **`0.9`、`0.9`、`1.1` 与 `1.5`**。
- **Panel c（半衰期完全挽救）**：在无叶酸 + CHX 追逐（0–8 h）中，Scramble 组 MAT IIα 稳步降解（4 h、6 h $P<0.01$，8 h $P<0.001$ 跌至 ~0.15），而敲降 *UBR4* 完全阻断了半衰期缩短（8 h 维持 ~0.9）。此外 Supplementary Fig. 3 显示敲降 *UBR4* 同时积累了总蛋白与 K81Ac 信号，进一步印证 UBR4 作用于乙酰化下游。
- **Panel d（阻断叶酸剥夺诱导的多聚泛素化）**：在 MG132 存在下，无叶酸强烈诱发 Flag-MAT IIα 的高分子量 HA-Ub 梯带（130–300 kDa）；而转染 `siUBR4`（qPCR 验证 mRNA 降至 ~0.18，$P<0.001$）彻底消除了这一泛素化梯带。

---

### 3.5 Figure 4 & Figure 5：可逆修饰酶对 P300 与 HDAC3 的筛选与营养切换

![yang2015_fig4](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig4.webp)

#### Figure 4：P300 是催化 MAT IIα K81 乙酰化的特异性乙酰转移酶
- **Panel a（HAT 家族筛选）**：将 **P300**（E1A binding protein）、**PCAF**（KAT2B）、**CBP**（CREB-binding protein）与 **GCN5**（KAT2A）分别与 Flag-MAT IIα 共转染 HEK293T。仅有 **P300** 将 Pan-Ac/Flag-MAT IIα 比值由 `1.0` 提升至 **`2.6`**（PCAF `0.9`、CBP `1.0`、GCN5 `1.1`）。值得注意，即便与 P300 高度同源的 CBP 也未显现催化效应，体现出极高的底物特异性。
- **Panel b & c（内源双向验证）**：过表达 Flag-P300（在 MG132 存在下防止降解干扰定量）使内源 K81Ac/MAT IIα 比值升至 **`3.1`**（b）；反之，`siP300` 敲降使内源 K81Ac/MAT IIα 骤降至 **`0.2`**（c）。Supplementary Fig. 4 证实 P300 仅乙酰化 WT，不乙酰化 K81R/Q。
- **Panel d & e（剂量依赖性降蛋白与半衰期挽救）**：转染递减剂量的 Flag-P300，内源 MAT IIα/β-actin 呈明显剂量依赖性降低（由高剂量到低剂量依次为 `0.3 → 0.5 → 0.6`，对照为 `1.0`）（d）。在无叶酸 CHX 追逐中，`siP300` 完全阻断 MAT IIα 的快速降解（Scramble 组 2–8 h 显著下降，8 h 跌至 ~0.2；`siP300` 组 8 h 维持 ~1.1）（e）。
- **Panel f（叶酸剥夺增强 MAT IIα–P300 互作）**：在 MG132 存在下，无叶酸（0 mg/L）使 Flag-MAT IIα 免疫共沉淀拉下的内源 P300/Flag 比值由 `1.0` 翻倍至 **`2.1`**（无 MG132 时因蛋白降解导致比值表观为 `0.9`，说明加入 MG132 固定蛋白丰度是捕获瞬时降解前复合物的关键技巧）。
- **Panel g（体外直接乙酰化验证）**：将大肠杆菌 BL21 诱导纯化的重组 **GST-MAT IIα** 与免疫沉淀洗脱纯化的 P300 在含 **10 μM Acetyl-CoA** 的 HAT 缓冲液中于 30 °C 孵育 1 h，K81Ac/GST 比值飙升至 **`4.8`**，排除了细胞内间接效应。

![yang2015_fig5](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig5.webp)

#### Figure 5：HDAC3 是逆转 K81 乙酰化并稳定 MAT IIα 的特异性去乙酰化酶
- **Panel a（HDAC1–7 筛选）**：因 TSA 抑制 I、II、IV 类 HDAC，作者将 HA-HDAC1 至 HA-HDAC7 逐一与 Flag-MAT IIα 共转染。唯有 **HDAC3** 使 Pan-Ac/Flag 比值骤降至 **`0.2`**（其余 HDAC1/2/4/5/6/7 分别为 `1.0`、`1.1`、`0.8`、`1.1`、`1.2`、`1.1`，空载体 `1.2`）。
- **Panel b–d（内源去乙酰化与稳态维持）**：过表达 HA-HDAC3 使内源 K81Ac/MAT IIα 降至 **`0.2`**（b）；反之，转染 `siHDAC3` 48 h 使内源 MAT IIα/β-actin 降至 **`0.4`**（c），并在 CHX 追逐（0–8 h）中显著缩短内源 MAT IIα 半衰期（4 h、6 h $P<0.01$，8 h $P<0.001$ 跌至 ~0.2）（d）。
- **Panel e & f（叶酸充足增强 HDAC3 结合与体外 Pull-down）**：结合既往 Katoh et al. (2011) 的质谱线索，作者行内源 Co-IP（MG132 处理 6 h）证实：相较于无叶酸（`1.0`），叶酸充足（1 mg/L）使与 MAT IIα 结合的 **HDAC3/MAT IIα 比值提升至 `2.3`**（e）。此外，重组 GST-MAT IIα 的体外 GST pull-down 同时高效拉下 HEK293T 裂解液中的 P300 与 HDAC3（f），证实了直接/紧密物理互作。

![yang2015_illust1_folate_mat2a_switch](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_illust1_folate_mat2a_switch.webp)

> [!tip] 原理插图导读（图 1：叶酸营养感知与 MAT IIα K81 双态开关）
> 本图将 Fig. 2–5 的全部酶学与动力学数据整合为「代谢刹车（左，叶酸剥夺）」与「油门全开（右，叶酸充足或 HCC 病理态）」双态模型。可以直观看到 P300（结合 ↑ 2.1×）与 HDAC3（结合 ↑ 2.3×）如何随叶酸丰度形成互作跷跷板，并通过 UBR4 将代谢信号翻译为蛋白半衰期控制。

---

### 3.6 Figure 6：K81 突变体促进体外/体内肝癌生长与 80 对人 HCC 临床队列验证

![yang2015_fig6](../attachments/Zotero/yangAcetylationMATIIa2015/yang2015_fig6.webp)

- **Panel a（HepG2 敲降回补稳转细胞株构建）**：以靶向 *MAT2A* 3'-UTR 的逆转录病毒 `pMKO-shMAT2A` 敲降内源 MAT IIα（蛋白由 `1.0` 降至 `0.1`），同时以仅含 CDS 区的 `pQCXIH` 载体回补 shRNA 抗性的 Flag-MAT IIα WT、K81R 或 K81Q。WB 证实三组回补水平与内源生理丰度高度一致（MAT IIα/β-actin 分别为 `0.9`、`1.0`、`1.1`），排除了过表达假象。
- **Panel b（条件依赖性增殖表型与 SAM/甲基化偶联）**：
  - 敲降 *MAT2A* 本身立即导致 HepG2 生长停滞（Supplementary Fig. 6a）。
  - 在**正常叶酸培养基**下，WT、K81R、K81Q 三组 5 天直接细胞计数（每孔起始 $5\times 10^4$ 个细胞）无显著差异（Day 5 均达约 $3\text{–}3.6\times 10^6$）。
  - 在**无叶酸培养基**下，WT 组增殖严重受抑（Day 5 仅约 $1.0\times 10^6$），而 **K81R 与 K81Q 组完全逆转了增殖劣势**（Day 4 均 $P<0.01$，Day 5 达约 $2.8\text{–}3.1\times 10^6$，均 $P<0.001$ vs WT）；MTT assay 趋势一致（Supplementary Fig. 6b）。
  - 机制验证：LC-MS/MS 定量显示，无叶酸显著降低 WT 细胞的 **SAM/SAH 比值**与**基因组全局 DNA 甲基化**，但在 K81R/Q 细胞中得以维持（Supplementary Fig. 6c–d；精确比值数值正文未报告）。
- **Panel c–e（无叶酸饮食裸鼠皮下移植瘤，$n=13$/组）**：
  - 6 周龄雄性 `nu/nu` 裸鼠预先喂食无叶酸饲料 1 周，随后皮下接种 $5\times 10^6$ 个 HepG2 稳转细胞（WT、K81R、K81Q 各 **$n=13$**），继续喂食无叶酸饲料并每 2 天测瘤径，第 25 天处死称重。
  - **肿瘤体积（c）**：自第 12 天起，K81R 与 K81Q 组即显著大于 WT 组（Day 12 $P<0.05$；Day 14–17 $P<0.01/0.001$；Day 19–25 均 $P<0.001$），第 25 天 WT 均数约 ~400 $\text{mm}^3$，而 K81R 与 K81Q 均数达 ~950–1,050 $\text{mm}^3$（约 2.5 倍）；**K81R 与 K81Q 之间全程 NS**。
  - **肿瘤质量（d）**：第 25 天剖取瘤体称重，WT 均数约 ~0.37 g，K81R 与 K81Q 均数约 ~0.88–0.90 g（均 $P<0.01$ vs WT，K81R vs K81Q **NS**）。
  - **瘤内蛋白稳定性验证（e）**：对比接种前稳转细胞与剖取移植瘤裂解液，Flag/β-actin 比值在移植瘤中 WT 由 `1.0` 降至 **`0.7`**，而 K81R（`1.1`）与 K81Q（`1.2`）显著高于 WT，在体内直接验证了 K81 突变抗降解的稳定性优势。
- **Panel f（80 对人原发性 HCC 临床配对样本）**：
  - 收集自上海第十人民医院（同济大学附属）的 **80 对**原发性肝细胞癌（C）与配对癌旁正常肝组织（N），行直接免疫印迹分析。
  - **总 MAT IIα 升高**：**40 / 80 对（50%）** 癌组织总 MAT IIα 蛋白显著高于配对癌旁（Fig. 6f 展示的 8 对代表性样本中，MAT IIα/β-actin 在 C 组升高至 **`1.8–5.2×`**）。
  - **K81 乙酰化显著下降且负相关**：在这 40 对 MAT IIα 升高的样本中，**32 / 40 对（80%）** 的癌组织 K81Ac 水平显著低于配对癌旁组织（Fig. 6f 中 8 对代表样本 `#H50, #H53, #H60, #H153023, #H153107, #153255, #153288, #153471` 的 K81Ac/β-actin 在 C 组均降至 **`0.1–0.5×`**）。
  - **HDAC3 伴随上调**：在这 32 对 K81Ac 下降的 HCC 样本中，**19 / 32（59.4%）** 伴随 HDAC3 蛋白表达升高（Supplementary Fig. 6f），提示 HDAC3 过表达是临床肝癌中 MAT IIα 去乙酰化稳态化的重要上游驱动力之一（但并非唯一机制，其余 13 例可能涉及 P300/UBR4 下调或微环境叶酸富集 `[背景补充]`）。
- **Panel g（全文工作模型）**：以左右双腔室总结叶酸缺乏（P300 + UBR4 → K81Ac + Poly-Ub → 蛋白酶体降解 → 平衡增殖）与叶酸充足（HDAC3 结合 → K81 去乙酰化 → MAT IIα 二聚体稳定积累 → 促增殖）的核心通路。

> [!warning] 学术勘误提醒：原文第 8 页关于 32 对 HCC 样本的一处文字笔误
> 在精读原文第 8 页右栏第 3–5 行时，作者写到：*"...found that 32 pairs of samples showed relatively **higher** levels of K81 acetylation in the tumour tissues than that of the matched normal tissues (Fig. 6f and Supplementary Fig. 6g)."*
> **此处 `"higher"` 确凿无疑是印刷/写作笔误（应为 `"lower"`）**。四重内部铁证交叉印证：① 论文标题明确指出 *"is **decreased** in human hepatocellular cancer"*；② 小节标题为 *"K81 acetylation is **decreased** and inversely correlated with MAT IIα"*；③ Fig. 6f 全部 8 对展示样本的癌组织（C）K81Ac/β-actin 均为 `0.1–0.5`（癌旁 N 为 `1.0`）；④ 紧随其后的总结句再次重申 K81Ac 与升高的 MAT IIα 呈负相关。引用该数据时切勿误读！

---

## 四、关键实验参数、调控因子与方法学汇总表

### 4.1 MAT IIα K81 修饰调控核心酶系对照表

| 调控因子 | 生化角色 | 筛选范围与特异性 | 叶酸调控互作方向 | 过表达表型 | 敲降表型 | 关键定量证据 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[[组蛋白乙酰转移酶 P300\|P300]]** | 赖氨酸乙酰转移酶（Writer） | 筛选 P300、PCAF、CBP、GCN5；**仅 P300 有效** | 叶酸剥夺（0 mg/L）增强结合 **2.1×** | 体内 K81Ac ↑ **3.1×**；剂量依赖降 MAT IIα 至 `0.3–0.6×` | K81Ac ↓ 至 **0.2×**；完全阻断无叶酸 CHX 降解 | 体外重组乙酰化（10 μM Acetyl-CoA）↑ **4.8×**（Fig. 4g） |
| **[[组蛋白去乙酰化酶 3\|HDAC3]]** | 赖氨酸去乙酰化酶（Eraser） | 筛选 HDAC1–7；**仅 HDAC3 有效** | 叶酸充足（1 mg/L）增强结合 **2.3×** | 内源 K81Ac ↓ 至 **0.2×** | MAT IIα 稳态蛋白 ↓ 至 **0.4×**；显著缩短半衰期 | GST pull-down 证实与 MAT IIα 直接/紧密结合（Fig. 5f） |
| **[[E3 泛素连接酶 UBR4\|UBR4]]** | 锌指 E3 泛素连接酶（Degradation Executor） | 无叶酸条件下 SBP-Flag TAP-MS 捕获 | 随 K81Ac 升高被招募至 MAT IIα（精确结合域原文未报告） | 截短体 Flag-UBR4(D) 降 MAT IIα 至 **0.3×**（MG132 逆转至 `1.2×`） | 3 条独立 siRNA 及混合池挽救蛋白至 **0.9–1.5×**，阻断 Poly-Ub | `siUBR4` 敲降后 CHX 8 h 仍维持 ~0.9×（Fig. 3c） |

### 4.2 关键试剂浓度、序列与动物/临床实验参数速查表

| 实验模块 | 核心参数与精确条件（严格核对原文渲染版） |
| :--- | :--- |
| **细胞药理处理** | TSA（细胞处理）：**10 μM，18 h**；MG132：**10 μM，6 h**；CHX：**10 μg/mL**（0–8 h）；无叶酸 RPMI-1640（GIBCO）处理 **48 h** |
| **裂解与去乙酰抑制** | 0.3% NP-40 buffer（150 mM NaCl, 50 mM Tris-HCl pH 7.5），含 1 mM PMSF、1 μg/mL aprotinin/leupeptin/pepstatin、1 mM Na₃VO₄、1 mM NaF、**30 μM TSA**、**15 mM NAM** |
| **变性泛素梯带** | 1% SDS 缓冲液（50 mM Tris-HCl pH 7.5, 0.5 mM EDTA, 1 mM DTT）煮沸 **10 min**，再以 0.3% NP-40 稀释 10 倍后行 Flag IP |
| **体外乙酰化体系** | BL21 纯化 GST-MAT IIα（0.1 mM IPTG, 20 °C, 12 h）+ IP 洗脱 P300 + Millipore HAT buffer + **10 μM Acetyl-CoA**，30 °C 摇床 1 h |
| **HepG2 稳转筛选** | `pQCXIH`（Flag-MAT2A WT/K81R/K81Q，polybrene 8 μg/mL，**hygromycin 350 μg/mL** ≥2 周）+ `pMKO-shMAT2A`（靶向 3'-UTR，**puromycin 5 μg/mL** 2 周） |
| **体外增殖与代谢** | 细胞计数：6 孔板 $5\times 10^4$/孔（三复孔，连测 5 天）；MTT：96 孔板 $2\times 10^3$/孔（五复孔）；SAM/SAH：0.4 M 高氯酸提取 + 2.5 M K₂HPO₄ 中和 + **LC-MS/MS**；DNA 甲基化：Abnova 比色试剂盒 |
| **裸鼠皮下成瘤** | `nu/nu` 6 周龄雄性裸鼠，Research Diets 无叶酸饲料预喂 1 周 → 皮下接种 **$5\times 10^6$** HepG2 稳转细胞（**$n=13$/组**）→ 持续无叶酸饮食，每 2 天测瘤径，**第 25 天**取材 |
| **临床 HCC 队列** | 上海第十人民医院 80 对原发 HCC 癌/癌旁配对样本；40/80 MAT IIα ↑；32/40 K81Ac ↓（与 MAT IIα 负相关）；19/32 HDAC3 ↑ |
| **原文未报告参数** | 泛素化具体受体赖氨酸位点与泛素链拓扑型；K81Ac 是否直接改变 MAT IIα 自身比活力（$k_{\text{cat}}/K_m$）；叶酸直接被细胞感知并切换 P300/HDAC3 亲和力的上游分子传感器；HCC 患者临床生存预后（OS/DFS）相关性与癌组织叶酸实测浓度 |

---

## 五、方法学亮点、局限性与领域延伸思考

```mermaid
flowchart LR
    Q1["上游未解之谜:<br/>细胞如何感知叶酸浓度?"] --> M1["可能机制 [背景补充]:<br/>叶酸/THF 代谢物或下游 SAM/SAH<br/>改变 P300/HDAC3 亚细胞定位或构象"]
    Q2["酶学机制延伸:<br/>K81Ac 是否影响催化活性?"] --> M2["原文聚焦半衰期调控<br/>未测 K81R/Q 体外比活力 (kcat/Km)"]
    Q3["转化医学潜力:<br/>靶向 MAT IIα 乙酰化轴"] --> M3["HDAC3 选择性抑制剂 / 抗叶酸药物<br/>联合提升 K81Ac 促 MAT IIα 降解"]
```

### 5.1 本研究的三大实验设计亮点
1. **严格的「敲降回补（Knockdown + Put-back）」生理剂量控制**：在 HepG2 中先以靶向 3'-UTR 的 shRNA 消除内源 MAT IIα，再以接近内源的生理丰度（`0.9–1.1×`）回补 WT、K81R 与 K81Q，完美避免了常规过表达引起的化学计量失衡假象。
2. **「正常叶酸 vs 无叶酸」双条件对照精准锚定营养依赖性**：Fig. 6b 证明在叶酸充足时 K81 突变并不额外加速增殖，只有在叶酸受限时其「抗降解」优势才转化为压倒性的增殖与成瘤优势——这为后续肿瘤微环境营养胁迫研究树立了范式。
3. **变性泛素化实验与 MG132 固定蛋白丰度的规范操作**：在检测 P300–MAT IIα 互作（Fig. 4f）和内源 K81Ac 诱导（Fig. 4b）时主动加入 MG132，防止「乙酰化即刻触发降解」掩盖真实互作与修饰信号的假阴性。

### 5.2 值得深究的科学局限与后续方向
- **叶酸感知的「第一传感器」尚未阐明**：叶酸剥夺如何具体提高 P300 与 MAT IIα 的结合（2.1×）并削弱 HDAC3 结合（降为 1/2.3）？是叶酸/FH₄ 直接变构结合 MAT IIα，还是通过 AMPK/mTOR 等能量与一碳感知通路磷酸化修饰 P300/HDAC3？原文未报告，这是极具潜力的机制延伸点。
- **与 MAT IIβ（*MAT2B*）调节亚基的交互缺失 `[背景补充]`**：在体内 MAT II 复合物通常由催化亚基 MAT IIα 与调节亚基 MAT IIβ 组成（MAT IIβ 可降低 MAT IIα 对甲硫氨酸的 $K_m$ 并使其对 SAM 反馈抑制更敏感）。K81 位于催化亚基上，其乙酰化是否干扰 α2–β 亚基组装，原文未涉及。
- **临床转化启示**：抗叶酸药物（如甲氨蝶呤）早已用于肿瘤化疗，本文揭示了抗叶酸疗法的全新代谢下游机制——不仅阻断核苷酸合成，还通过激活 P300/UBR4 降解 MAT IIα 耗竭 SAM。反之，在 HDAC3 高表达的 HCC 亚群中，联用选择性 HDAC3 抑制剂或可恢复 K81Ac「代谢刹车」，增敏抗叶酸治疗。

---

## 六、高阶自测题（点击折叠查看解析）

### 题目 1：营养调控的特异性与转录排除
在 Yang et al. (2015) 中，作者测试了叶酸、丝氨酸与甘氨酸三种一碳代谢相关营养素对 MAT IIα K81 乙酰化的影响，发现只有叶酸剥夺有效。请说明作者通过哪三组核心实验逻辑排除了「转录下调」与「自噬-溶酶体途径」，从而确立了「K81 乙酰化促泛素-蛋白酶体降解」？

> [!success]- 点击展开参考解析
> 1. **排除转录调控（Fig. 2b）**：qPCR 检测 1 mg/L 与 0 mg/L 叶酸培养 48 h 后的 *MAT2A* mRNA 水平，结果为无统计学差异（NS），证明蛋白下降（降至 0.2×）发生在转录后/翻译后水平。
> 2. **确立蛋白酶体依赖（Fig. 2c, g）**：使用 10 μM 蛋白酶体抑制剂 MG132 处理 6 h，完全逆转了无叶酸（或 TSA）引起的 MAT IIα 稳态蛋白下降（由 0.3× 恢复至 1.2×），并在 CHX 追逐实验（0–8 h）中彻底阻止了蛋白半衰期缩短。
> 3. **确立 K81 乙酰化与泛素化的因果依赖（Fig. 2d–f, Fig. 3）**：CHX 追逐证实仅 WT 而非 K81R/Q 在无叶酸下加速降解；变性泛素梯带实验证实 TSA 或无叶酸均诱导 WT 发生高分子量 Poly-Ub，而 K81R 突变或敲降 E3 连接酶 *UBR4* 均彻底阻断该泛素化信号。

### 题目 2：K81R 与 K81Q 的「反直觉」等价表型
通常文献将 K→R 视为去乙酰化模拟突变、K→Q 视为乙酰化模拟突变。但在本文中，K81R 与 K81Q 在 CHX 半衰期、无叶酸细胞增殖和裸鼠成瘤中表现完全一致（全程 NS）。请从生物化学与分子识别角度解释这一现象。

> [!success]- 点击展开参考解析
> 1. **实证事实**：Fig. 1c 证实 K81R 与 K81Q 均使 MAT IIα 乙酰化降至 0.4× 且对 TSA 失敏；Fig. 2d、6b–e 证实两者在叶酸剥夺下均维持蛋白稳定、维持 SAM/SAH 比值与全局甲基化，并在无叶酸裸鼠中形成同等大小的较大肿瘤（K81R vs K81Q 全程 NS）。
> 2. **生化机制解释 `[背景补充]`**：当下游效应器（此处为 E3 连接酶 UBR4 及其识别复合物）需要通过精密立体化学口袋识别**真实乙酰化赖氨酸（Ac-Lys）**所构成的乙酰化降解标签（Ac-degron）时，谷氨酰胺（Q）虽然中和了正电荷，但侧链长度比 Ac-Lys 短约 2.5 Å 且缺少末端疏水甲基（-CH₃），不足以触发 UBR4 结合；同时，K81 突变为 Q 或 R 均移除了可被 P300 修饰的 ε-氨基，使两者共同退化为「不可乙酰化、无法触发降解的稳定型突变体」。

### 题目 3：实验细节中的「假阴性陷阱」（MG132 的妙用）
在 Figure 4f 中，作者检测叶酸剥夺对 Flag-MAT IIα 与内源 P300 结合的影响时，为什么在不加 MG132 的组别中 P300/Flag 比值反而是 `0.9`（无升高），而在加入 MG132 后才显现出 **`2.1`** 的显著增强？

> [!success]- 点击展开参考解析
> 因为 MAT IIα 一旦在无叶酸条件下与 P300 结合并发生 K81 乙酰化，就会迅速被 UBR4 泛素化并送入 26S 蛋白酶体降解。若不加入 MG132 阻断下游降解，处于「P300 结合态 / 乙酰化态」的 MAT IIα 亚群会被持续清除，导致 Co-IP 捕获到的稳态复合物比例被严重低估（假阴性 `0.9`）。加入 MG132 相当于给降解出口按下暂停键，使「即将被降解的 MAT IIα–P300 复合物」得以积累并被定量检出（`2.1×`）。同理，Fig. 4b（过表达 P300 测内源 K81Ac）和 Fig. 5e（内源 HDAC3 Co-IP）均使用了 MG132 控制底物稳态。

### 题目 4：肝脏代谢与 HCC 临床样本的深度批判
在 80 对人原发性 HCC 临床配对样本中，有 40 对表现为癌组织 MAT IIα 升高，其中 32 对伴随 K81Ac 下降，而这 32 对中又有 19 例伴随 HDAC3 上调。请分析：（1）其余 13 例 K81Ac 下降但 HDAC3 未上调的 HCC 样本可能存在哪些机制？（2）另外 40 对总 MAT IIα 未升高的 HCC 样本说明了什么？

> [!success]- 点击展开参考解析
> 1. **13/32 例 HDAC3 未升高但 K81Ac 下降的可能机制 `[背景补充]`**：① 乙酰转移酶 **P300** 表达下调、失活突变或核质定位改变；② 肿瘤局部**叶酸摄取增强**（如叶酸受体高表达），即使 HDAC3 总蛋白未增加，也可通过增强 HDAC3–MAT IIα 结合并解离 P300 来压低 K81Ac；③ 胞内 **Acetyl-CoA** 局部池耗竭限制了 P300 催化效率。
> 2. **另外 40/80 对 MAT IIα 未升高说明的临床异质性**：HCC 具有高度代谢异质性，MAT IIα 上调（及其 K81Ac 下调驱动机制）代表了约半数原发性肝癌的核心代谢表型，而非所有肝癌的唯一驱动路径；这也提示未来若以「MAT IIα 高表达 + K81Ac 低水平 + HDAC3 高表达」作为伴随诊断生物标志物，对患者进行精准分层将至关重要。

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
