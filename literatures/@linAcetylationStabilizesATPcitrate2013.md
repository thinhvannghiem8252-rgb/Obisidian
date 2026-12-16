---
title: Acetylation stabilizes ATP-citrate lyase to promote lipid biosynthesis and tumor growth
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/脂质合成
- 翻译后修饰/乙酰化
- 翻译后修饰/泛素化
- 肿瘤生物学/肺癌
- 文献精读/MolecularCell
authors:
- Ruiting Lin
- Ren Tao
- Xue Gao
- Tingting Li
- Xin Zhou
- Kun-Liang Guan
- Yue Xiong
- Qun-Ying Lei
journal: Molecular cell
year: 2013
doi: 10.1016/j.molcel.2013.07.002
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: linAcetylationStabilizesATPcitrate2013
zotero-key: XCMFSXNN
zotero_uri: zotero://select/library/items/XCMFSXNN
published: '2013'
---

# Acetylation stabilizes ATP-citrate lyase to promote lipid biosynthesis and tumor growth

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/XCMFSXNN)
> - **PDF 附件**：[Lin et al. - 2013 - Acetylation stabilizes ATP-citrate lyase to promote lipid biosynthesis and tumor growth.pdf](zotero://open-pdf/library/items/SWKLDR79)
> - **Citekey**：`@linAcetylationStabilizesATPcitrate2013`

---

## 1. 文献元数据与核心科学问题

| 维度 | 精确信息（核对自原文） |
| :--- | :--- |
| **标题** | *Acetylation Stabilizes ATP-Citrate Lyase to Promote Lipid Biosynthesis and Tumor Growth* |
| **作者与单位** | Ruiting Lin（共同一作）、Ren Tao（共同一作）、Xue Gao、Tingting Li、Xin Zhou、Kun-Liang Guan（管坤良）、Yue Xiong（熊跃）、**Qun-Ying Lei（雷群英，通讯作者）**；复旦大学上海医学院生物医学研究院 & 基础医学院；同济大学附属东方医院呼吸内科；UCSD；UNC Chapel Hill |
| **发表期刊与时间** | *Molecular Cell*, Vol. 51, pp. 1–13；收稿 2012-08-07，修回 2013-06-06，接收 2013-07-01，在线发表 2013-08-08，刊期 2013-08-22 |
| **核心发现（一句话）** | ⭐ ==高糖诱导乙酰转移酶 [[乙酰转移酶PCAF\|PCAF]] 催化 [[ATP-柠檬酸裂解酶\|ACLY]] 第 K540、K546、K554 位点（3K）乙酰化，通过与 [[E3泛素连接酶UBR4\|UBR4]] 介导的同位点泛素化直接竞争，阻断 ACLY 经 [[泛素-蛋白酶体系统\|蛋白酶体]] 降解，从而在翻译后层面迅速扩增胞质乙酰辅酶 A 池、驱动 [[从头脂肪酸合成\|从头脂质合成]] 并促进肺癌生长== |
| **逆向开关与临床意义** | 去乙酰化酶 [[去乙酰化酶SIRT2\|SIRT2]] 在低糖条件下结合并去乙酰化 ACLY，促使 UBR4 介导其降解；54 对人原发肺癌队列中 29/54（53.7%）总 ACLY 蛋白上调，其中 15/29（51.7%）标准化 Ac(3K)/ACLY 显著升高 |

> [!abstract] 科学背景与待解缺口
> 绝大多数处于静止期的正常体细胞主要从血液循环中摄取外源脂质，脂肪酸从头合成速率极低；相反，快速增殖的肿瘤细胞高度偏好 **[[从头脂肪酸合成|De novo lipogenesis]]** 以满足有丝分裂期细胞膜与细胞器膜扩张的结构需求，而**葡萄糖**是哺乳动物细胞从头合成脂肪酸的主要碳源。作为连接线粒体 [[三羧酸循环|TCA cycle]] 与胞质脂质合成的唯一关键桥梁，[[ATP-柠檬酸裂解酶|ATP-citrate lyase (ACLY)]] 催化线粒体输出的柠檬酸裂解为胞质乙酰辅酶 A（Acetyl-CoA），且该反应消耗 ATP。此前学界已知 ACLY 在转录层面受 [[甾醇调节元件结合蛋白1|SREBP-1]] 调控、在酶活层面受 [[PI3K-AKT通路|PI3K/AKT]] 磷酸化激活，但**细胞如何快速感知葡萄糖供给波动，在翻译后层面精准匹配 ACLY 蛋白总量与碳源丰度**，仍是悬而未决的核心机制问题。


## 2. 生化计量基础与物理直觉类比

### 2.1 ACLY 催化反应与从头脂肪酸合成化学计量

在快速增殖的肿瘤细胞中，由葡萄糖糖酵解或谷氨酰胺回补（Anaplerosis）生成的线粒体柠檬酸（Citrate）经线粒体内膜柠檬酸转运体（SLC25A1 `[背景补充]`）外排至胞质，随后由 ACLY 催化发生不可逆裂解：

$$\text{Citrate} + \text{CoA-SH} + \text{ATP} \xrightarrow{\text{ACLY, Mg}^{2+}} \text{Acetyl-CoA} + \text{Oxaloacetate} + \text{ADP} + \text{P}_i$$

生成的胞质 $\text{Acetyl-CoA}$ 随后经乙酰辅酶 A 羧化酶（ACC）与脂肪酸合酶（FASN）多步缩合还原生成棕榈酸（Palmitate, C16:0）`[背景补充]`：

$$8\,\text{Acetyl-CoA} + 7\,\text{ATP} + 14\,\text{NADPH} + 14\,\text{H}^+ \longrightarrow \text{Palmitate (C16:0)} + 8\,\text{CoA-SH} + 7\,\text{ADP} + 7\,\text{P}_i + 14\,\text{NADP}^+ + 6\,\text{H}_2\text{O}$$

将上述两步耦合计算可知，每从头合成 1 分子棕榈酸（C16:0），除了消耗 14 分子 $\text{NADPH}$ 与 7 分子丙二酸单酰 CoA 合成所需的 $\text{ATP}$ 外，还必须先由 ACLY 额外消耗 **8 分子 $\text{ATP}$**（总计 **15 分子 $\text{ATP}$** `[背景补充]`）。正因从头脂质合成是极高耗能的合成代谢程序，肿瘤细胞绝不能在葡萄糖匮乏时放任 ACLY 盲目运转；反之，在葡萄糖充沛时又必须迅速拉升 ACLY 蛋白池以消化碳流。

### 2.2 生理直觉类比：三级变频供能与“同一把锁孔的双钥匙竞争”

理解本研究在肿瘤代谢调控中的独特定位，可借助两个物理/工程直觉模型：

1. **三级变频供能模型（时间尺度互补）**：若把胞质 Acetyl-CoA 供应视作化工厂的产能调度，PI3K/AKT 介导的 **磷酸化**（分钟级）相当于“踩下油门”，瞬间提升现有产线的单机转速；SREBP-1 介导的 **转录激活**（3 小时以上）相当于“新建厂房”，耗时长但决定长期产能上限；而 Lin et al. 揭示的 **PCAF/SIRT2–3K 乙酰化稳态开关**（0.5–1 小时级）则相当于“==叫停旧设备报废拆解==”——当原料（葡萄糖）涌入时，立即给现有 ACLY 机器贴上免拆封条（乙酰化），使其免于被 UBR4 拖入废品厂（26S 蛋白酶体），在建新厂之前就以最低成本快速扩大有效产线规模。
2. **同一锁孔的双钥匙互斥模型（K540/K546/K554 竞争）**：赖氨酸侧链末端的 $\varepsilon$-氨基（$-\text{NH}_2$）就像一把只能插入一把钥匙的锁孔。PCAF 插入小体积的乙酰基（$-\text{COCH}_3$）将其“占锁”后，UBR4 就无法在同一原子上共价偶联泛素分子的 C 端甘氨酸（G76）形成异肽键，从而从根本上切断了泛素-蛋白酶体降解信号。


## 3. 核心原理图解与机制全景

![lin2013_illust1_glucose_acly_switch](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_illust1_glucose_acly_switch.webp)

> [!tip] 原理插图导读：葡萄糖感应双态开关（图 ①）
> - **左侧（低糖 2.5 mM）**：去乙酰化酶 SIRT2 紧密结合 ACLY 并维持 K540/K546/K554 处于去乙酰化裸露态，PCAF 解离；E3 泛素连接酶 UBR4 借其 E3 结构域 UBR4(D) 结合 ACLY 并催化 3K 多聚泛素化，引导其经 26S 蛋白酶体快速降解（低糖下 A549 中 $t_{1/2} \approx 6\text{ h}$）。胞质 Acetyl-CoA 下降，细胞被迫增加外源磷脂摄取以代偿。
> - **右侧（高糖 25 mM / 体内糖负荷）**：高糖同步增强 PCAF 与 ACLY 结合并促使其与 SIRT2、UBR4 解离；PCAF 催化 3K 乙酰化，物理屏蔽泛素化位点，显著延长 ACLY 半衰期（小鼠高糖腹腔注射后 0.5–1 h 即见显著累积，早于 *Acly* mRNA 3 h 上调）。胞质 Acetyl-CoA 池扩容，推动从头脂肪酸合成与肿瘤增殖。

```mermaid
flowchart LR
    G["葡萄糖浓度变化 (2.5 mM ↔ 25 mM)"] --> Low["低糖态 (2.5 mM)"]
    G --> High["高糖态 (25 mM / 肺癌微环境)"]

    Low --> S2["SIRT2 结合 ACLY 并去乙酰化"]
    S2 --> Exp["K540/K546/K554 ε-氨基裸露"]
    Exp --> U4["UBR4(D) 结合并催化多聚泛素化"]
    U4 --> Deg["26S 蛋白酶体降解 (t½ ≈ 6 h)"]
    Deg --> LipL["Acetyl-CoA ↓ · 依赖外源磷脂摄取"]

    High --> PC["PCAF 结合增强 · SIRT2 解离"]
    PC --> Ac["3K 位点乙酰化 (K540/K546/K554-Ac)"]
    Ac --> Blk["直接阻断同位点泛素化 · UBR4 解离"]
    Blk --> Stab["ACLY 蛋白池迅速稳定累积 (0.5–1 h)"]
    Stab --> LipH["Acetyl-CoA ↑↑ · 从头脂质合成 ↑ · 肿瘤生长 ↑"]
```


## 4. 逐图深度精讲与零幻觉参数核验

### 4.1 Figure 1：ACLY 在 K540/K546/K554 发生乙酰化，高糖通过抑制蛋白酶体降解稳定 ACLY

![lin2013_fig1](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig1.webp)

**逐 Panel 精讲与精确数据提取：**
- **Panel A（外源 ACLY 乙酰化）**：在过表达 Flag-ACLY 的细胞中，使用 Sirtuin 家族抑制剂烟酰胺（NAM）联合 HDAC I/II 类抑制剂曲古抑菌素 A（TSA）处理后，经抗泛乙酰化赖氨酸（Pan-Ac）抗体检测，ACLY 乙酰化/蛋白比值显著升高近 **3 倍**（柱状图均值约 2.9，$p = 0.02$，三重重复均值 $\pm$ SD；原文正文及 Methods 对 NAM/TSA 的具体工作浓度**原文未报告**）。
- **Panel B（内源 ACLY 乙酰化）**：在 HEK 293T 细胞中免疫沉淀（IP）内源 ACLY，NAM + TSA 处理同样显著提升内源 ACLY 乙酰化水平。
- **Panel C（3K 为主要乙酰化位点）**：质谱（MS）共鉴定出 10 个潜在乙酰化位点（Table S1），单点突变为 Q 或 R 均未显著降低总乙酰化（data not shown），提示多位点冗余乙酰化。其中 **K540、K546、K554（统称 3K）** 质谱得分最高且从秀丽隐杆线虫（*C. elegans*）至哺乳动物高度保守。构建三点突变体 `Flag-3KQ` 与 `Flag-3KR` 后，二者相对乙酰化信号分别降至 WT（`1.0`）的 **`0.40`** 与 **`0.41`**（降幅约 **60%**），证实 3K 是 ACLY 的核心乙酰化位点集群。
- **Panel D（自制 α-Ac(3K) 位点特异性抗体）**：作者免疫家兔（Shanghai Genomics, Inc.）制备了特异性识别 K540/K546/K554 乙酰化的多克隆抗体 `α-Ac(3K)`（经抗原肽封闭与单赖氨酸留存突变体验证特异性，Fig. S1B–F）。在 A549 肺癌细胞中，NAM + TSA 处理显著增强内源 ACLY 的 Ac(3K) 信号。
- **Panel E（A549 葡萄糖浓度梯度实验）**：在 `0, 3, 6, 12.5, 25 mM` 五个葡萄糖浓度梯度下培养 A549 细胞，随糖浓度升高，标准化至 $\beta$-actin 的总 ACLY 蛋白量（左上）与标准化至等量 ACLY 蛋白的 Ac(3K) 水平（右上）均呈剂量依赖性同步递增。
- **Panel F（BALB/c 小鼠肝脏体内糖负荷动力学）**：对雄性 BALB/c 小鼠腹腔注射（enterocoelia）PBS 或 **`200 mg/g`** 葡萄糖，于 `0, 0.5, 1, 2, 3, 4 hr` 监测血糖（ACCU-CHEK Active, Roche）及肝脏 Acly：
  - 血糖于 `0.5 hr` 达峰值（约 `7.9 mmol/L`），`1 hr` 仍维持高位（约 `7.6`），`2 hr` 降至 `5.3`，`3–4 hr` 回落基线（`~4.5`）；
  - ⭐ **关键时间差证据**：肝脏 Acly 的 Ac(3K) 乙酰化与总蛋白量在 **`0.5–1 hr`** 即迅速显著上升，而 qPCR 显示 *Acly* mRNA 在 `0.5–2 hr` 仅维持约 1.4 倍微幅波动，直至 **`3 hr`** 才出现显著转录跃升（约 2.5 倍）。这在体内直接证明**高糖诱导的早期 ACLY 累积由翻译后乙酰化稳定主导，显著领先于转录调控**。
- **Panel G（MG132 蛋白酶体抑制实验）**：低糖条件下使用蛋白酶体抑制剂 MG132 处理 HeLa 细胞（注：原文图注排印为 `10 mm MG132`，按常规实验剂量与后文语境应系 `10 μM` 之排版误植；具体处理时长图注标为“indicated times”，图中仅展示单时间点 `-/+`），内源 ACLY 蛋白明显累积，提示其受泛素-蛋白酶体途径降解。
- **Panel H（低糖 vs 高糖 CHX 半衰期追踪）**：在 A549 细胞中使用环己酰亚胺（CHX，浓度**原文未报告**）阻断新蛋白合成并追踪 `0, 2, 4, 6, 8 hr`：在 **`2.5 mM` 低糖**下内源 ACLY 迅速衰减（半衰期约 **6 hr**）；而在 **`25 mM` 高糖**下 ACLY 在 8 hr 内几乎保持恒定，半衰期大幅延长。
- **Panel I（3KR 突变体低糖稳态优势）**：在敲低内源 ACLY 并回补 shRNA 抗性 `Flag-ACLY^WT` 或 `Flag-ACLY^3KR` 的 A549 稳转细胞池中，低糖 CHX 追踪（`0–8 hr`）显示 `ACLY^WT` 在 6 hr 降至 ~0.5、8 hr 降至 ~0.28，而 `ACLY^3KR` 在 8 hr 仍维持在 ~1.1 左右（Fig. S1I 显示 3KQ 同样高度稳定）。


### 4.2 Figure 2：乙酰化通过与同位点泛素化直接竞争保护 ACLY 免于降解

![lin2013_fig2](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig2.webp)

**逐 Panel 精讲与机制辨析：**
- **Panel A（ACLY 体内泛素化）**：在 HEK 293T 细胞中共转染 `Flag-ACLY` 与 `HA-UB`，IP: Flag 后经抗 HA 免疫印迹检测到典型的高分子量多聚泛素化弥散条带（`ACLY-(Ub)n`）。
- **Panel B（3KR 显著消除泛素化）**：此前蛋白组学曾报道 ACLY K546 为泛素化位点（Wagner et al., 2011）。本研究双突变体（`540-546R`、`546-554R`，Fig. S2A）仅部分降低泛素化，而三突变体 **`Flag-3KR`** 几乎彻底消除了 ACLY 泛素化信号，表明 K540、K546、K554 三个位点同时也是主要的泛素化受体残基。
- **Panel C（去乙酰化酶抑制对 WT 有效、对 3KQ/3KR 无效）**：NAM/TSA（图中标注 `NAM`）处理大幅压低 `Flag-WT` 的多聚泛素化，但 `Flag-3KQ` 与 `Flag-3KR` 本底泛素化即极低且不再响应 NAM 处理。
- **Panel D（⭐ 区分“直接竞争”与“间接去泛素化”的决定性实验）**：乙酰化拮抗泛素化理论上存在两种可能：① 间接招募去泛素化酶（DUB）；② 直接共价占据同一赖氨酸 $\varepsilon$-氨基。作者设计了三种仅保留 1 个完整赖氨酸的双突变体 `Myc-ACLY^2KR`：**`540-546R`**（留 K554）、**`540-554R`**（留 K546）、**`546-554R`**（留 K540）（注：原文 Fig. 2D 图注将第二个写重为 K546/554R，而原图泳道清晰标为 `540-546R`、`540-554R`、`546-554R`），与 `Flag-UB` 共转染后用 α-Flag 珠子沉淀全部泛素化蛋白（IP 组分），并收集剩余上清（非泛素化组分）。结果显示：==三种 2KR 突变体的 `Ac(3K)` 信号**仅存在于非泛素化上清中，而在泛素化沉淀组分中完全为 0**==。这直接证实同一赖氨酸上的乙酰化与泛素化严格互斥。
- **Panel E（高糖与 NAM/TSA 协同压低泛素化）**：在 HEK 293T 中，高糖（`25 mM`）相比低糖（`2.5 mM`）显著降低 `Flag-ACLY` 泛素化，而 NAM/TSA 进一步削弱泛素化。
- **Panel F（高糖抑制泛素化完全依赖于 3K 位点）**：将葡萄糖从 `2.5 mM` 升至 `25 mM` 时，仅 `Flag-WT` 出现 Ac(3K) 上升伴随泛素化下降；`Flag-3KQ` 与 `Flag-3KR` 则无论高低糖均维持极低泛素化（注：原文 Fig. 2F 图注标题误写为 *“High glucose decreases acetylation of wild-type ACLY”*，核对正文 p.4 与原图泳道可知实为“高糖**降低泛素化**、**升高乙酰化**”，系原作者图注笔误）。

![lin2013_illust2_ptm_crosstalk_3kr_paradox](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_illust2_ptm_crosstalk_3kr_paradox.webp)

> [!tip] 原理插图导读：同位点竞争互斥与“3KQ ≈ 3KR 等效稳定悖论”（图 ②）
> 读懂 Fig. 1C、Fig. 2B–F 与 Fig. 6 的最大思维障碍在于：**常规点突变中 K→Q 模拟乙酰化、K→R 模拟去乙酰化，为何本研究中 3KQ 与 3KR 在蛋白稳定性、泛素化、Acetyl-CoA 水平及增殖表型上几乎完全一致？** 正如插图右侧矩阵所示：3K 乙酰化的核心功能并非通过中和正电荷来变构激活酶活，而是通过占据赖氨酸 $\varepsilon$-氨基来阻止 UBR4 连接泛素。精氨酸（R）虽然维持 +1 正电荷，但其侧链胍基在化学上同样无法作为泛素化受体，因此 **3KR 与 3KQ 均永久逃逸泛素-蛋白酶体降解，表现为同向的“组成型稳定（Gain-of-stability）”表型**。


### 4.3 Figure 3 & Figure 4：UBR4 介导 ACLY 泛素化降解，PCAF（KAT2B）催化 3K 乙酰化

![lin2013_fig3](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig3.webp)

**Figure 3 逐 Panel 精讲（E3 泛素连接酶 UBR4 鉴定）：**
- **Panel A（ACLY 与 UBR4(D) 结合受 MG132 增强）**：通过亲和纯化偶联质谱（AP-MS）筛选发现 UBR4 为 ACLY 互作蛋白。Co-IP 显示 `Myc-ACLY` 与 `Flag-UBR4(D)`（UBR4 的 E3 泛素连接酶结构域；注：原文图注写为 Flag-ACLY 与 Myc-UBR4(D)，而图 3A 泳道实际标签为 `Myc-ACLY` + `Flag-UBR4(D)` IP: Flag）直接互作，且 MG132 抑制蛋白酶体后复合物显著富集（符合 E3-底物瞬时结合规律）。
- **Panel B（高糖削弱 ACLY–UBR4(D) 结合）**：在 MG132 存在下，相比 `2.5 mM` 低糖，`25 mM` 高糖大幅减弱 `Myc-ACLY` 与 `Flag-UBR4(D)` 的结合；补充实验（Fig. S3）进一步证实高糖仅削弱 UBR4(D) 与 WT 的结合，而不影响其与 3KR 的结合。
- **Panel C（si*UBR4* 升高内源 ACLY 蛋白）**：在 A549 细胞中以两条有效 siRNA（`siUBR4-1/2`）敲低 *UBR4*（mRNA 残余约 0.37），内源 ACLY 稳态蛋白明显升高。
- **Panel D（si*UBR4* 延长 ACLY 半衰期）**：A549 细胞 CHX 追踪（`0, 2, 4, 8 hr`）显示敲低 *UBR4*（mRNA 残余约 0.61）显著延缓内源 ACLY 降解。
- **Panel E（si*UBR4* 降低 ACLY 泛素化）**：HEK 293T 中敲低 *UBR4*（mRNA 残余约 0.51）显著减少 `Flag-ACLY` 的多聚泛素化信号。

![lin2013_fig4](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig4.webp)

**Figure 4 逐 Panel 精讲（乙酰转移酶 PCAF 鉴定）：**
- **Panel A（HAT 过表达筛选）**：在 HEK 293T 中分别转染四种主要乙酰转移酶——`Flag-PCAF`（KAT2B）、`Flag-p300`、`Flag-CBP`、`Myc-GCN5`（KAT2A），仅 **PCAF** 显著提高内源 ACLY 的 `Ac(3K)` 水平。
- **Panel B（高糖增强 ACLY–PCAF 互作）**：Co-IP 证实 `25 mM` 高糖相比 `2.5 mM` 低糖明显增强 `Myc-ACLY` 与 `Flag-PCAF` 的结合。
- **Panel C（si*PCAF* 降低 3K 乙酰化与蛋白总量，不影响 mRNA）**：在 A549 中敲低 *PCAF* 后，内源 ACLY 的 `Ac(3K)` 与总蛋白均显著下降，而 qPCR 显示 *ACLY* mRNA 未下降（反微升至 ~1.2 vs Scramble ~0.85），排除转录层面干扰。
- **Panel D（si*PCAF* 加速 ACLY 降解）**：A549 CHX 追踪量化比值极具说服力——对照组在 `0, 2, 4, 8 hr` 的相对 ACLY 蛋白比值为 **`1 → 1.1 → 0.9 → 0.5`**，而 `siPCAF` 组骤降为 **`1 → 0.8 → 0.4 → 0.02`**，半衰期由 ~8 hr 缩短至 <4 hr。
- **Panel E（PCAF 过表达抑制 ACLY 泛素化）**：共转染 `Flag-PCAF` 大幅降低 `Flag-ACLY` 的多聚泛素化。
- **Panel F（PCAF 敲低促进 UBR4 结合 WT 而非 3KR）**：在 `25 mM` 高糖培养的 HEK 293T 中，敲低 *PCAF*（mRNA 残余约 0.24）显著增强 `Myc-UBR4(D)` 与 `Flag-WT` 的结合，但对 `Flag-3KR`（图中标 `Flag-3R`）与 UBR4(D) 的结合无明显变化，完整闭合了“高糖 → PCAF → 3K 乙酰化 ⊣ UBR4 结合”的因果链。


### 4.4 Figure 5：SIRT2 是 ACLY 的主要去乙酰化酶并在体内外去稳定 ACLY

![lin2013_fig5](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig5.webp)

**逐 Panel 精讲与关键对照：**
- **Panel A（NAM 有效而 TSA 无效）**：单独处理显示，Class III NAD$^+$ 依赖性去乙酰化酶抑制剂 **NAM** 显著提升 `Flag-ACLY` 乙酰化，而 Class I/II/IV HDAC 抑制剂 **TSA** 几乎无作用，直接将去乙酰化酶锁定于 Sirtuin 家族。
- **Panel B（SIRT2 特异性去乙酰化）**：在 HEK 293T 中共转染 `HA-SIRT1` 或 `HA-SIRT2`（及其他 SIRTs，data not shown），仅 **SIRT2** 显著降低 ACLY 乙酰化；Co-IP（Fig. S5B）亦证实 ACLY 结合 SIRT2 而非 SIRT1，且 SIRT2 仅降低 WT 而非 3KR 的乙酰化（Fig. S5C）。
- **Panel C & D（SIRT2 催化活性必需性验证）**：共转染野生型 `SIRT2` 可显著降低 ACLY 乙酰化（C）并大幅增强 ACLY 泛素化（D），而催化中心失活突变体 **`SIRT2(H187Y)`** 完全丧失去乙酰化与促泛素化能力。
- **Panel E（药理学抑制 SIRT2 稳定 ACLY）**：使用 Class III 抑制剂 **Salermide（`5 μM`）** 处理细胞（注：图 5E 泳道清晰标注为 **`A549`**，而图注文字误写为 HEK 293T），内源 ACLY 蛋白水平跃升约 **3.3 倍**，而 mRNA 仅微升至 ~1.25 倍，再次验证翻译后稳定效应。
- **Panel F（小鼠体内尾静脉高压注射 si*Sirt2*）**：采用流体动力学尾静脉注射法（10 秒内快速推注含 **`50 μM`** 化学修饰 `siSirt2` 的 1 mL PBS）处理 8–10 周龄雄性 BALB/c 小鼠，24 hr 后取肝脏分析：*Sirt2* mRNA 降至 ~0.35，肝脏内源 Acly 蛋白明显升高，而 *Acly* mRNA 未升反略降（~0.77）。
- **Panel G & H（高糖解除 SIRT2 结合与去乙酰化）**：`25 mM` 高糖相比 `2.5 mM` 低糖大幅削弱 `Flag-ACLY` 与 `HA-SIRT2` 的结合（G）；在 `siSIRT2` 敲低细胞中，低糖条件下 ACLY Ac(3K) 恢复至与高糖相近的高水平（H），说明低糖引发的 ACLY 去乙酰化高度依赖 SIRT2。
- **Panel I（*Sirt2* 敲除 MEF 回补遗传学验证）**：在 $Sirt2^{-/-}$ 小鼠胚胎成纤维细胞（MEF）中，CHX 追踪（`0–8 hr`）显示内源 ACLY 高度稳定；而稳定回补 *Sirt2*（`MEF Sirt2(putback)`）后，ACLY 蛋白重新出现明显的时间依赖性降解。

| 调控酶 | 类别与定位 | 对 ACLY 3K 的分子作用 | 高糖（25 mM）对互作的影响 | 敲低 / 抑制后的 ACLY 稳态效应 |
| :--- | :--- | :--- | :--- | :--- |
| **[[乙酰转移酶PCAF\|PCAF]] (KAT2B)** | 乙酰转移酶（Writer） | 催化 K540/K546/K554 乙酰化，拮抗泛素化 | **显著增强**结合（Fig. 4B） | si*PCAF* 使 CHX 8 h 残余由 0.5 降至 **0.02** |
| **[[去乙酰化酶SIRT2\|SIRT2]]** | NAD$^+$ 依赖性去乙酰化酶（Eraser） | 依赖 H187 活性去除 3K 乙酰化，暴露泛素化位点 | **显著减弱**结合（Fig. 5G） | 5 μM Salermide 使蛋白升 **~3.3×**；尾静脉 si*Sirt2* 升高鼠肝 Acly |
| **[[E3泛素连接酶UBR4\|UBR4]]** | E3 泛素连接酶（Degrader） | 借 UBR4(D) 结合裸露 3K 并催化多聚泛素化降解 | **显著减弱**结合（Fig. 3B） | si*UBR4* 降低泛素化、显著延长 ACLY 半衰期 |


### 4.5 Figure 6：ACLY 3K 稳定促进胞质 Acetyl-CoA 生成、从头脂质合成与体内成瘤

![lin2013_fig6](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig6.webp)

**逐 Panel 精讲与精确统计学指标：**
- **Panel A（敲低-回补稳转细胞系与低糖增殖）**：利用逆转录病毒（`pMKO-shACLY` + `pQC-XIH-WT/3KR/3KQ/H760A`）在 A549 中敲低内源 ACLY 并回补与内源水平相当的 shRNA 抗性突变体。在 6 孔板中每孔接种 **`5 × 10⁴`** 细胞，于低糖培养基（`6 mM` 葡萄糖，正文 p.8）连续培养 8 天、每 48 hr 计数：`ACLY^3KR`（及 3KQ，Fig. S6A）增殖显著快于 `ACLY^WT`（第 8 天约 **`7.9 × 10⁵` vs. `5.2 × 10⁵`**），且连续低糖培养 8 天后 3KR/3KQ 蛋白累积量高于 WT；催化失活对照 **`H760A`** 则增殖最慢。
- **Panel B（胞内 Acetyl-CoA 定量）**：在 Chang 肝细胞 `shACLY` 稳转株中转染 `Flag-WT` 或 `Flag-3KR`，于 `2.5 mM` 低糖培养后用 PicoProbe Acetyl-CoA Assay Kit（Abcam）检测：`ACLY^3KR` 组总胞内 Acetyl-CoA 水平高达 `ACLY^WT` 组的 **~2.3 倍**（**$p = 0.012$**）。
- **Panel C & D（外源荧光磷脂摄取“跷跷板”实验）**：使用 HCS LipidTOX 荧光标记磷脂（Invitrogen，酶标仪 OD594 定量，Hoechst 33342 染核）间接反映细胞内源从头脂质合成的充裕程度——当内源合成受阻（如 shACLY，Fig. S6C）时，细胞会代偿性大幅增强外源磷脂摄取。结果显示：
  - 在 **`2.5 mM` 低糖**下，`ACLY^WT` 因降解导致内源脂质合成不足、呈现强烈红色磷脂荧光（相对值 `1.0`），而稳定化的 `ACLY^3KR`（及 3KQ）荧光强度显著下降约 **40%**（相对值约 `0.60`，**$p = 0.002$**），证明其内源从头脂质合成显著增强；
  - 在 **`25 mM` 高糖**下，WT 已被高糖诱导乙酰化稳定，因此 WT（~`0.55`）与 3KR（~`0.57`）的外源磷脂摄取均降至同样低水平，两组无统计学差异（**$p = 0.233$**）。
- **Panel E & F（裸鼠皮下异种移植瘤实验）**：6–8 周龄雄性裸鼠（`nu/nu`，**$n = 8$ 对**），皮下接种 **`1.5 × 10⁵`** A549 稳转细胞，每 10 天测瘤径（曲线绘制至第 `10, 18, 27, 33, 38` 天），约 7 周剥离称重与拍照。结果：`ACLY^3KR` 移植瘤体积自第 18 天起即显著大于 `ACLY^WT`（$p$ 值依次为 `0.14`, `0.01`, `0.03`, `0.03`, **`0.011`**），第 38 天均体积达 **~`1240 mm³` vs. ~`580 mm³`**；催化失活 `H760A` 瘤体显著最小（Fig. S6F）；瘤体 WB 亦证实 3KR 蛋白在体内显著累积（Fig. S6E）。
- **Panel G（H&E 与 Ki-67 免疫组化）**：全部 8 对移植瘤切片分析显示，`ACLY^3KR` 肿瘤组织的 Ki-67 增殖阳性率均值高达 **~`80%`**，远高于 `ACLY^WT` 组的 **~`32%`**（**$p = 0.0003$**）。


### 4.6 Figure 7：人原发肺癌组织中 ACLY 蛋白与 3K 乙酰化同步上调

![lin2013_fig7](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_fig7.webp)

**逐 Panel 精讲与临床转化评估：**
- **Panel A（54 对人肺癌/癌旁配对标本总 ACLY 检测）**：收集自同济大学附属东方医院（经复旦大学 IBS 伦理委员会批准并获患者知情同意）的 **54 对** 原发人肺癌组织（T）及配对癌旁正常肺组织（A），以 $\beta$-actin 为内参行直接 WB 检测。结果显示，**29/54 对（53.7%）** 肿瘤组织总 ACLY 蛋白水平较配对癌旁显著升高（图 7A 展示代表性病例 C1–C15，余见 Fig. S7A）。
- **Panel B（ACLY 上调队列中标准化 3K 乙酰化检测）**：在前述 29 对总 ACLY 上调的配对标本中，进一步调整上样量使 T 与 A 的总 ACLY 蛋白等量，检测 `Ac(3K)/ACLY` 比值。结果显示，其中 **15/29 对（51.7%）** 肿瘤组织的 3K 乙酰化比例显著高于配对癌旁组织（图 7B 展示 C1–C15，余见 Fig. S7B 与 Table S2）。
- **Panel C（作者工作模型）**：汇总低糖/高糖条件下 PCAF、SIRT2、UBR4 对 ACLY 3K 的动态调控及其驱动从头脂质合成与肿瘤生长的全景。
- **临床队列局限性审视**：原文未在主文或表格中报告 54 例肺癌患者的具体病理亚型（如肺腺癌 LUAD vs. 肺鳞癌 LUSC）、TNM 临床分期、驱动基因突变谱（如 *EGFR*/*KRAS*）及总生存期（OS）相关性分析（均属**原文未报告**）。


## 5. 系统代谢整合与多层级调控全景

![lin2013_illust3_acly_multilayer_regulation](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_illust3_acly_multilayer_regulation.webp)

> [!tip] 原理插图导读：ACLY 三层级协同调控与下游双命运（图 ③）
> 本图将 Lin et al. (2013) 纳入肿瘤脂质代谢与表观遗传学的宏观框架：ACLY 处于线粒体 TCA 柠檬酸输出与胞质合成代谢的咽喉节点，受 **① 慢速转录层（PI3K/AKT→SREBP-1，3 h+）**、**② 快速磷酸化层（PI3K/AKT/PKA→Ser455 `[背景补充]`，分钟级）** 与 **③ 本研究揭示的中速乙酰化-泛素化稳态层（葡萄糖→PCAF/SIRT2/UBR4→3K，0.5–1 h）** 三重协同控制。下游产生的胞质/核质 Acetyl-CoA 一方面经 ACC/FASN 驱动从头脂肪酸与膜脂合成（提高膜脂饱和度以抵御 ROS 与化疗药物，Rysman et al., 2010），另一方面供给核内组蛋白乙酰化以耦合代谢状态与基因表达（Wellen et al., 2009）。

| 调控层级 | 分子机制与核心因子 | 响应时间尺度 | 对 ACLY 的直接效应 | 代表性文献 |
| :--- | :--- | :--- | :--- | :--- |
| **转录调控层** | PI3K/AKT 激活 [[甾醇调节元件结合蛋白1\|SREBP-1]] 结合启动子 | 小时至天级（小鼠高糖后 3 h 显著上升） | 增加 *ACLY* mRNA 合成，决定长期表达上限 | Kim et al., 2010；本研究 Fig. 1F |
| **磷酸化调控层** | PI3K/AKT（或 PKA）直接磷酸化 ACLY（Ser455 `[背景补充]`） | 分钟级 | 解除柠檬酸同促别构抑制，提高单分子催化比活 | Potapova et al., 2000; Berwick et al., 2002; Migita et al., 2008 |
| **乙酰化-泛素化稳态层** | 高糖促 [[乙酰转移酶PCAF\|PCAF]] 乙酰化 3K、解离 [[去乙酰化酶SIRT2\|SIRT2]] 与 [[E3泛素连接酶UBR4\|UBR4]] | 0.5–1 小时级 | 阻断同位点泛素化降解，快速扩增 ACLY 蛋白池总量 | **Lin et al., 2013（本研究）** |

```mermaid
flowchart TB
    subgraph L1["1. 慢速转录层 (3 h+)"]
        PI3K1["PI3K/AKT"] --> SREBP["SREBP-1 激活"] --> mRNA["ACLY mRNA ↑"]
    end
    subgraph L2["2. 快速磷酸化层 (分钟级)"]
        PI3K2["PI3K/AKT / PKA"] --> Phos["ACLY 磷酸化 (解除柠檬酸别构抑制)"]
    end
    subgraph L3["3. 中速稳态层 (0.5–1 h · 本研究)"]
        Glu["高葡萄糖信号"] --> Switch["PCAF ↑ / SIRT2 ↓"] --> Ac3K["3K 乙酰化阻断 UBR4 泛素化"]
    end

    mRNA --> Hub["胞质 ACLY 活性蛋白池 (His760 催化中心)"]
    Phos --> Hub
    Ac3K --> Hub

    Hub --> AcCoA["胞质/核质 Acetyl-CoA 池 ↑↑"]
    AcCoA --> DNL["从头脂肪酸与膜磷脂合成 (ACC/FASN) → 肿瘤增殖"]
    AcCoA --> Epi["核内组蛋白乙酰化 (Wellen 2009) → 生长基因转录"]
```


## 6. 证据闭环、关键实验参数总表与批判性评述

![lin2013_illust4_experimental_logic_clinical](../attachments/Zotero/linAcetylationStabilizesATPcitrate2013/lin2013_illust4_experimental_logic_clinical.webp)

> [!tip] 原理插图导读：四阶段证据闭环与肺癌临床队列（图 ④）
> 本图浓缩了全文自“质谱筛选与 3K 位点鉴定”→“UBR4/PCAF/SIRT2 三联酶轴解析”→“A549 敲低回补与裸鼠移植瘤表型验证”→“54 对原发肺癌临床样本相关性验证”的完整闭环，所有关键倍数变化与 $p$ 值均一一锚定自原文主图。

### 6.1 全文核心实验模型、试剂与序列参数全表（零幻觉核验）

| 类别 | 具体参数与精确数值（核对自正文、图注与 Experimental Procedures） |
| :--- | :--- |
| **细胞系** | 人非小细胞肺癌细胞 **A549**；人胚肾细胞 **HEK 293T**；人宫颈癌细胞 **HeLa**；**Chang** 肝细胞（Chang liver / Chang shACLY）；$Sirt2^{-/-}$ 与 $Sirt2$ 回补 **MEF** |
| **葡萄糖条件** | 梯度实验：`0, 3, 6, 12.5, 25 mM`（Fig. 1E）；低糖 vs 高糖对照：`2.5 mM` vs `25 mM`；低糖长程增殖培养：`6 mM`（8 天，Fig. 6A & S6A） |
| **小分子抑制剂** | **MG132**：`10 μM`（原文 Fig. 1G 图注排印为 `10 mm`）；**Salermide**（SIRT 抑制剂）：`5 μM`（Fig. 5E）；**NAM**、**TSA**、**CHX**：具体工作浓度**原文未报告** |
| **关键抗体** | Flag（Sigma）、HA & Myc（Santa Cruz）、$\beta$-actin（Sigma）、Ki-67 & PCAF（Epitomics）、ACLY（Abcam）、Pan-Ac（自制，Zhao et al., 2010）、**$\alpha$-Ac(3K)**（Shanghai Genomics 兔多抗定制） |
| **RNAi / shRNA 序列** | `siSIRT2-1`: `5'-GAGGCCAUCUUUGAGAUCAdTdT-3'`；`siSIRT2-2`: `5'-AUGACAACCUAGAGAAGUAdTdT-3'`；`siUBR4-1`: `5'-GCAAAGAGUUGUUGGAAUAdTdT-3'`；`siUBR4-2`: `5'-AAUGAUGAGCAGUCAUCUAdTdT-3'`；`siPCAF`（Invitrogen 商业试剂盒）；`shACLY`（`pMKO` 载体）：`5'-ATCAAACGTCGTGGAAAA-3'` 与 `5'-GAGGAAGCTGATGAATAT-3'` |
| **动物模型** | ① **高糖负荷模型**：雄性 BALB/c 小鼠腹腔注射 `200 mg/g` 葡萄糖，0–4 h 测血糖与肝 Acly；② **体内 Sirt2 敲低**：8–10 周龄雄性 BALB/c 鼠尾静脉 10 s 高压注射 `50 μM` 修饰 `siSirt2`（溶于 1 mL PBS），24 h 取肝；③ **裸鼠异种移植瘤**：6–8 周龄雄性 `nu/nu` 裸鼠（$n=8$ 对），皮下接种 `1.5 × 10⁵` A549 稳转细胞，每 10 天测瘤径、7 周解剖 |
| **临床样本** | 同济大学附属东方医院 **54 对** 原发人肺癌（T）与癌旁正常肺组织（A）；直接 WB 定量 |
| **原文未报告项** | NAM/TSA/CHX 具体工作浓度；3K 乙酰化对 ACLY 纯化酶单分子动力学常数（$k_{\text{cat}}$、$K_m$）的直接体外测定；54 例肺癌病理分型、TNM 分期、驱动突变谱与患者预后数据 |

### 6.2 学术价值与批判性局限（Reviewer 视角）

1. **⭐ 领域里程碑贡献**：本研究是复旦大学雷群英/管坤良/熊跃团队代谢酶乙酰化系列经典工作（继 Zhao et al., *Science* 2010；Jiang et al., *Mol. Cell* 2011 阐明 PEPCK1 乙酰化招募 UBR5 促降解之后）的又一力作。与 PEPCK1 中“乙酰化→招募 UBR5→**促进降解**”恰好形成鲜明镜像，本研究揭示了 ACLY 中“乙酰化→同位点占位阻断 UBR4→**抑制降解**”的竞争稳定范式，证明同一类赖氨酸乙酰化修饰在不同代谢酶上可按生理需求（糖异生抑制 vs. 脂质合成激活）演化出截然相反的稳态逻辑。
2. **尚待深挖的机制缺口**：
   - **上游“葡萄糖感应器”仍为黑箱**：高糖究竟是通过升高胞内 $\text{Acetyl-CoA}$ 浓度（PCAF 底物）、降低 $\text{NAD}^+/\text{NADH}$ 比值（抑制 SIRT2 催化活性），还是通过 AMPK/mTOR/O-GlcNAc 等上游信号直接磷酸化修饰 PCAF 或 SIRT2，从而同步触发“PCAF 结合增强 + SIRT2 解离”？原文尚未直接解析这一感应接口。
   - **脂质合成通量的直接同位素示踪缺失**：本研究采用 Acetyl-CoA 静态总量与 LipidTOX 外源荧光磷脂摄取作为从头脂质合成的间接读出，若补充 $^{13}\text{C}_6$-葡萄糖同位素示踪（GC-MS 测定棕榈酸 $^{13}\text{C}$ 标记比例）及纯化 ACLY 蛋白的体外酶活动力学测定，将进一步排除 3K 突变对单分子催化活性的潜在微调。
   - **3K 乙酰化与表观遗传（组蛋白乙酰化）的交叉**：既然 3KR 使低糖下胞内 Acetyl-CoA 提升 2.3 倍，这一变化是否同步重塑了癌细胞核内组蛋白乙酰化（H3K27ac 等）并激活促增殖转录程序，是极具价值的后续方向。


## 7. 高阶自测与深度思考题

**思考题 1（实验设计逻辑）**：在常规赖氨酸乙酰化功能研究中，K→Q（谷氨酰胺）模拟乙酰化状态，K→R（精氨酸）模拟去乙酰化状态，二者通常产生相反表型。但在 Lin et al. (2013) 中，`ACLY^3KQ` 与 `ACLY^3KR` 在泛素化水平、半衰期、Acetyl-CoA 生成及细胞增殖中均表现为一致的稳定/促癌表型。请从化学结构与机制本质解释原因，并说明若你在自己的课题中遇到“KQ 与 KR 表型同向”，应如何设计实验验证其底层机制？

> [!success]- 参考答案与解析
> 1. **化学本质**：赖氨酸乙酰化与泛素化均共价偶联于侧链末端的 $\varepsilon$-氨基（$-\text{NH}_2$）。虽然 Q（电中性）与 R（正电荷）静电性质相反，但**两者均丧失了可供 E3 泛素连接酶（UBR4）连接泛素 G76 形成异肽键的赖氨酸 $\varepsilon$-氨基**。当乙酰化的核心功能是通过竞争性占位阻断同位点泛素化（而非通过电荷中和变构激活酶活）时，3KQ 与 3KR 都会永久免于泛素-蛋白酶体降解，从而呈现同向的“组成型稳定”表型。
> 2. **实验验证策略**：① 检测 KQ/KR 的泛素化水平与蛋白酶体抑制剂（MG132）响应性；② 仿照 Fig. 2D 设计“单赖氨酸留存突变体 + Flag-Ub IP/上清分离”实验，检验泛素化组分与乙酰化组分是否严格互斥；③ 测定纯化 WT/KQ/KR 蛋白的体外比活力（$k_{\text{cat}}/K_m$），排除电荷改变直接影响催化效率的可能。

**思考题 2（体内动力学与多层级调控）**：在 Fig. 1F 的 BALB/c 小鼠腹腔高糖注射实验中，为什么作者必须同时测定血糖曲线、肝脏 Acly 蛋白、Ac(3K) 乙酰化以及 *Acly* mRNA 四个指标？其中 `0.5–1 hr` 与 `3 hr` 两个时间节点分别说明了什么生物学问题？

> [!success]- 参考答案与解析
> - 若仅测定单时间点（如 4 hr）的 Acly 蛋白升高，无法区分其究竟源自“高糖→胰岛素→PI3K/AKT→SREBP-1 转录激活”还是“翻译后蛋白稳定”。
> - 通过密集时间点动力学拆解，作者证明：**血糖在 0.5 hr 达峰后，Ac(3K) 乙酰化与总 Acly 蛋白在 0.5–1 hr 即迅速显著累积，而 *Acly* mRNA 直到 3 hr 才发生明显上调**。这一 2 小时以上的时间差有力确立了“翻译后乙酰化稳定是细胞应对急性高糖波动的快速前置缓冲机制，先于转录程序启动”。

**思考题 3（对照严谨性与因果闭环）**：在 Fig. 6 的 A549 稳转细胞与裸鼠成瘤实验中，作者为何除 `WT` 与 `3KR` 外，还特意构建了 `H760A` 突变体？此外，为何在 Fig. 6C–D 的外源磷脂摄取实验中，WT 与 3KR 的显著差异仅出现在 `2.5 mM` 低糖下，而在 `25 mM` 高糖下完全消失（$p = 0.233$）？

> [!success]- 参考答案与解析
> 1. **H760A 的对照价值**：His760 是 ACLY 形成磷酸化酶中间体的催化活性中心。`H760A` 催化失活后增殖与成瘤显著弱于 WT，一方面证明 A549 肺癌细胞的增殖严格依赖 ACLY 的催化活性而非非酶支架功能，另一方面说明 3KR 促癌优势的本质是“更多具有完整催化活性的 ACLY 蛋白分子累积”。
> 2. **低糖显现、高糖趋同的逻辑**：在 `2.5 mM` 低糖下，内源/回补 `WT` 被 SIRT2 去乙酰化并经 UBR4 降解，内源脂质合成不足，被迫高摄取外源磷脂；而 `3KR` 抵抗降解、维持高内源脂质合成，因此外源磷脂摄取显著下降 40%（$p=0.002$）。而在 `25 mM` 高糖下，`WT` 已被高糖诱导的 3K 乙酰化充分稳定，其蛋白池与内源脂质合成达到与 `3KR` 等效的饱和水平，故两者外源磷脂摄取均处于低位且无差异（$p=0.233$）——这恰恰反向证明了高糖是通过 3K 乙酰化发挥稳定效应的。

**思考题 4（对比迁移与转化医学）**：比较复旦同一团队先后报道的 **PEPCK1 乙酰化（Jiang et al., *Mol. Cell* 2011）** 与 **ACLY 乙酰化（Lin et al., *Mol. Cell* 2013）** 在高糖条件下的相反稳态命运，并据此评价“靶向 ACLY 3K 乙酰化轴治疗肺癌”的潜在可行策略与脱靶风险。

> [!success]- 参考答案与解析
> 1. **代谢生理的精妙对偶**：高糖意味着能量与碳源过剩，细胞需要**关闭糖异生、开启脂质合成**。因此，高糖诱导乙酰化对糖异生限速酶 PEPCK1 的效应是“招募 E3 连接酶 UBR5 促进降解”，而对脂质合成关口酶 ACLY 的效应是“同位点屏蔽 UBR4 抑制降解”——同一营养信号与同一类 PTM，通过不同的下游 E3 识别逻辑实现了方向完全相反的代谢重编程。
> 2. **转化策略与潜在风险**：直接靶向抑制 PCAF 乙酰转移酶活性或开发 SIRT2 变构激活剂虽可降低 ACLY 蛋白稳定性，但 PCAF 与 SIRT2 均拥有广泛的组蛋白及非组蛋白底物（如微管蛋白 $\alpha$-tubulin、p53 等），系统性给药存在显著表观遗传与细胞骨架毒性风险；更具选择性的前沿策略是开发 **阻断 ACLY–PCAF 蛋白互作界面的小分子/多肽抑制剂**，或利用 **PROTAC/分子胶** 直接招募 UBR4 等 E3 降解高表达 ACLY 的肺癌细胞。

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
