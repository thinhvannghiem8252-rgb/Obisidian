---
title: Cas12m nuclease activation governed by intact RuvC active site and bipartite
  ssDNA kink
tags:
- Literature/GeneEditing
- 基因编辑/Cas12m
- 结构生物学/RuvC激活机制
- 蛋白质工程/嵌合体设计
- 冷冻电镜/变构门控
authors:
- Hayato Morinaga
- Satoshi N. Omura
- Lauren E. Alfonse
- Alexa Ornstein
- Takaaki A. Kobayashi
- Kosuke Onishi
- Kira S. Makarova
- Sergey A. Shmakov
- Gabrielle Munoz
- Anthony J. Garrity
- Tia DiTommaso
- Eugene V. Koonin
- Zachary Maben
- Osamu Nureki
journal: Nature Chemical Biology
year: 2026
published: '2026-11-26'
doi: 10.1038/s41589-026-02377-w
status: 精读完成
related: []
collections:
- 基因编辑/cas12m--课题相关
citekey: morinaga2026Cas12m
zotero-key: K7MPY6J3
zotero_uri: zotero://select/library/items/K7MPY6J3
---

# Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/K7MPY6J3)
> - **PDF 附件**：[Morinaga et al. - 2026 - Cas12m nuclease activation governed by intact RuvC active site and bipartite ssDNA kink.pdf](file:///C:/Users/yang/Zotero/storage/6C28YASM/Morinaga%20et%20al.%20-%202026%20-%20Cas12m%20nuclease%20activation%20governed%20by%20intact%20RuvC%20active%20site%20and%20bipartite%20ssDNA%20kink.pdf)
> - **Citekey**：`@morinaga2026Cas12m`
> - **所属专题导读**：[[00_导读_基因编辑_07_Cas12m课题相关|cas12m--课题相关]]

---

> [!abstract] 一句话核心突破
> 过去学界普遍认为 [[V-M 型 CRISPR–Cas12m|Type V-M CRISPR–Cas12m]] 家族天生丧失核酸酶活性、只能通过紧密结合 DNA 实现转录沉默；本研究通过大肠杆菌负向筛选首次发现两个具备真实 dsDNA 切割活性的单体效应器 **UnCas12m3**（Clade 3）与 **UnCas12m4a**（Clade 4a），并经由 3 套高分辨 [[冷冻电子显微镜|cryo-EM]] 结构揭示：Cas12m 的切割激活遵循**“双钥匙联锁”机制**——除经典的 [[RuvC 催化三联体|RuvC catalytic triad]]（DED + 双 Mg²⁺）外，还必须依赖 [[盖环|lid loop]] 中两大疏水核心（**HC-I** 与 **HC-II**）在断裂磷酸酯键两侧诱发独特的**[[双分型单链 DNA 扭折|bipartite ssDNA kink]]**，且该过程受 REC2 结构域远程变构门控。基于此，作者将催化激活模块与 PAM 识别模块解耦为“可互换分子盒”，成功复活了失活的 TfCas12m3 与 MmCas12m2，并首次利用 UnCas12m3 在人类 HEK293T 细胞中实现最高约 20% 的内源基因编辑。

## 1. 核心工程参数速查表

下表完整汇总本研究表征的天然活性核酸酶、失活对照同源体及理性改造嵌合体的关键分子参数与结构数据（原文未测试或未披露的条目严格标注 `原文未报告`）：

| 效应器 / 嵌合体 | 分支与来源 | 长度（基因大小） | PAM 偏好 | RuvC 三联体 | HC-I / HC-II 残基 | 切割底物与位点（PAM 下游） | 关键结构与体外/细胞活性 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UnCas12m4a** | Clade 4a（未知物种） | 604 aa（1.8 kb） | 5′-CCN-3′ | DED（D323/E492/D580） | HC-I: F494, I499；HC-II: L509 | dsDNA 顺式顺序切割（先 NTS 15–17 nt，后 TS 22 nt；5–7 nt 5′ 突出）；反式切割：`原文未报告` | **PDB 23VV**（NTS 态, 2.84 Å, EMD-69298）；**PDB 23VU**（TS 态, 2.69 Å, EMD-69297）；最适 55–65°C / 50 mM KCl；HEK293T 未检出 Indel |
| **UnCas12m3** | Clade 3（未知物种） | 654 aa（1.9 kb） | 5′-YTN-3′ | DED（保守） | 推测 HC-I: F509, V514；HC-II: Y527 | 大肠杆菌内源切割 + 人类细胞 DSB；体外切割位点与反式切割：`原文未报告`（体外溶解度差） | 结构：`原文未报告`；**HEK293T 5 个 YTN 位点均有效**，VEGFA 达 ~20% Indel（首次真核验证） |
| **TfCas12m3** | Clade 3（*T. fracticalcis*） | 567 aa | 5′-YCN-3′ | DED（D306/E459/D550） | HC-I: F461, T466；**缺 HC-II（G478）** | 无可检测 dsDNA 切割活性（仅结合沉默） | **PDB 23VW**（2.39 Å, EMD-69299）；双 Mg²⁺ 间距 3.97 Å 且亲核水在线，但 NTS 完整未断 |
| **MmCas12m2** | Clade 2（*M. mucogenicum*） | 596 aa | 5′-TTN-3′ | **HDD**（H317/D485/D579） | 缺失完整双疏水核 | 无切割活性（仅配位单 Mg²⁺，作转录沉默子） | 既往结构 PDB 8HHL；单纯修复为 DED 仍无活性 |
| **Tf3Lid4a** | 嵌合体（Tf 1–461 + Un4a 495–604） | 571 aa（推算） | **5′-YCN-3′**（随 Tf 骨架） | DED（D306/E459 + D580） | 嵌合 HC-I（F461+I499）+ HC-II（L509） | dsDNA 顺式切割：NTS 15–17 nt，TS 22 nt（与 Un4a 一致） | 体外显著复活 YCN PAM 切割；活性略低于 Un4a（受限于 Tf REC2 柔性）；细胞活性：`原文未报告` |
| **Mm2NUC4a** | 嵌合体（Mm 1–301 + Un4a 307–604） | 599 aa（推算） | **5′-TTN-3′**（随 Mm 骨架） | DED（D323/E492/D580） | 完整移植 Un4a HC-I + HC-II | dsDNA 顺式切割（TTN PAM 靶标）；精确切点与细胞活性：`原文未报告` | 通过柔性 Linker 整叶片置换绕开 RuvC 界面冲突，成功赋予远缘 Clade 2 切割活性 |

> [!info] 通用体系参数与开放数据索引
> - **向导 RNA 与寡聚态**：UnCas12m3 与 UnCas12m4a 均为**单体 [[核糖核蛋白|ribonucleoprotein (RNP)]]** 复合物，完全不依赖 [[反式激活 CRISPR RNA|trans-activating crRNA (tracrRNA)]]。UnCas12m4a 结构所用 crRNA 长 54 nt（含 34-nt 假结支架 + 20-nt 间隔区；Methods 中体外重构标注 56 nt，TfCas12m3 为 57/59 nt），高效切割所需最小 [[间隔区|spacer]] 长度为 **14 nt**（12 nt 无活性，16–24 nt 达峰值 ~81–89%）。
> - **生化反应条件（UnCas12m4a）**：工作温度 37–65°C（最适 55°C 切割率 ~87%，65°C ~77%，37°C 仅 ~9%）；KCl 最适 50–150 mM（50 mM 最高 ~87%，200 mM 骤降至 ~20%）；缓冲液含 10 mM MgCl₂、10 μM ZnCl₂、1 mM DTT。
> - **结构与模拟数据**：PDB `23VV` / `23VU` / `23VW`；EMDB `EMD-69298` / `EMD-69297` / `EMD-69299`；分子动力学模拟（GROMACS 2020.3, AMBER FF19SB, 3×100 ns）输出文件公开于 Zenodo（`https://doi.org/10.5281/zenodo.22108854`）。全基因组脱靶谱、单链反式（collateral）切割活性：`原文未报告`。

## 2. 物理/工程级直觉类比：为何“催化三联体完整”却依然切不断 DNA？

在深入原子分辨率结构与动力学数据之前，必须先建立对本研究最反直觉发现的物理认知：在无活性的 TfCas12m3 中，RuvC 催化中心不仅拥有完美的 DED 三联体、间距 3.97 Å 的双镁离子，甚至连负责亲核进攻的水分子都已精准对准断裂磷酸键——它为何依然纹丝不动？

> [!tip] 机制直觉类比：精密剪断机中的“双钥匙安全联锁”与“双支点预应力加载”
> 可以将 Cas12m 的 RuvC 活性中心类比为一台受**双钥匙安全联锁（Dual-Key Interlock）**控制的工业高强钢丝剪断机：
> 1. **第一把钥匙（化学刀刃与液压源 = RuvC DED 三联体 + 双 Mg²⁺）**：提供切断磷酸二酯键的化学催化机器。Clade 2 的 MmCas12m2（HDD 型）连刀刃都是残缺的（只配位单 Mg²⁺），自然无法切割。
> 2. **第二把钥匙（双支点预应力弯折钳 = Lid Loop 的 HC-I 与 HC-II 疏水核心）**：即便刀刃锋利（如 TfCas12m3 具备完整的 DED、双 Mg²⁺ 与在线亲核水），如果高强钢丝（ssDNA 骨架）处于松弛、自然堆叠的低能直态，刀刃压下去的能量不足以克服材料的屈服极限（过渡态能垒 $\Delta G^\ddagger$ 过高）。UnCas12m4a 的 HC-I（F494/I499）与 HC-II（L509）如同分别顶在切口（+0 位核苷酸）左右两侧（−1/+0 与 +0/+1 之间）的**双刚性支点（Dual-Fulcrum Clamp）**，强行将钢丝弯折成剧烈受力的“Z/W 形双折角（Bipartite Kink）”，将巨大的机械弹性势能预加载到待断裂的磷酸键上，大幅抬高基态自由能、压低断裂能垒，使亲核水分子的进攻瞬间完成剪断。
> 3. **远程行程开关（变构闭锁连杆 = REC2–Lid Loop 静电界面）**：双支点钳子平时处于松弛浮动状态；只有当靶标 DNA 与 crRNA 形成足够长度（≥14 nt）的异源双链时，PAM 远端双链触发 REC2 loop（R97）压下闭合，通过 K87/R88/R91 等静电卡扣将 Lid loop 牢牢锁死成刚性支架，双支点钳才真正具备施加机械张力的刚度。TfCas12m3 既缺少右支点（L509→G478），连杆又松脱无序（REC2 loop 86–92 与 Lid loop 475–477 高度柔性），因而虽有“满配刀刃”，却彻底锁死在结合态。

## 3. 演化谱系重塑与大肠杆菌负向筛选：打破“Cas12m 固有失活”定论

### 3.1 历史背景与筛选逻辑的精妙之处

V-M 型 CRISPR–Cas12m 效应器体积极为紧凑（约 500–600 aa），无需 tracrRNA，在单 [[腺相关病毒|adeno-associated virus (AAV)]] 递送领域极具吸引力 `[背景补充]`。然而，自 2022 年首次报道 Cas12m2（HDD 型 RuvC）以来，包括 2024 年对 Clade 3/4 同源体（含经典 DED 型 RuvC）的系统评估在内，所有已表征的 Cas12m 均未检测到 DNA 切割活性，只能作为高亲和力 RNA 引导转录沉默子抵御 [[可移动遗传元件|mobile genetic elements (MGEs)]]。

为寻找潜藏在宏基因组中的活性 Cas12m 核酸酶，研究团队采用了基于微液滴培养的**大肠杆菌负向筛选（*E. coli* negative selection screen）**：
- 针对每个候选效应器，构建含 **8,900 条靶向 spacer** 的双向 CRISPR 阵列文库（Direct Repeat–Spacer–Direct Repeat），靶向大肠杆菌必需基因及多拷贝抗性质粒 pACYC184。
- **核心区分度**：单纯的 DNA 结合（转录沉默子）无法在抗生素选择压力下有效驱逐抗性质粒，菌株得以存活；只有具备真实 dsDNA 切割活性的核酸酶才能引起质粒降解或必需基因断裂，导致对应 spacer 的菌群在 16 小时培养后强烈耗竭（高 Depletion Score）。
- 同时设置 `NC(+)` 与 `NC(−)`（敲除天然基因座周围串联非编码区）对照，同步检验系统是否依赖 tracrRNA。

![c7p02_mech1](../attachments/Zotero/morinaga2026Cas12m/c7p02_mech1.webp)

> [!tip] 原理插图导读
> 上图（`c7p02_mech1.webp`）全景对比了 Cas12m 更新后的五大演化分支（左）与微液滴负向筛选逻辑（右）。特别注意 **Clade 4 被细分为 4a 与 4b**：Clade 4a 普遍保守完整的 DED 三联体与 HC-I/HC-II 双疏水核，预示该亚支可能普遍具备切割活性；而 Clade 3 中绝大多数成员（如 TfCas12m3）丢失了 HC-II，唯独 UnCas12m3 例外地保留了 F509/V514（HC-I）与 Y527（HC-II）。

### 3.2 双活性候选的发现与体外生化表征

筛选从宏基因组候选库中锁定了两个强耗竭信号效应器：
1. **UnCas12m3**（Candidate 1，Clade 3，654 aa / 1.9 kb）：依赖 **5′-YTN-3′ PAM**（Y = C/T），`NC(−)` 条件下活性无损，Small RNA-seq 检出成熟单条 crRNA，证实不依赖 tracrRNA。但其在重组表达纯化时溶解度极差，无法开展体外生化与结构解析。
2. **UnCas12m4a**（Candidate 2，Clade 4a，604 aa / 1.8 kb）：依赖 **5′-CCN-3′ PAM**，同样不依赖 tracrRNA，且重组蛋白表达纯化性能优良，成为后续生化与冷冻电镜机制解析的核心模型。

![c7p02_fig1](../attachments/Zotero/morinaga2026Cas12m/c7p02_fig1.png)

针对 UnCas12m4a 的系统体外生化表征（Extended Data Fig. 1）揭示了以下关键工程特性：
- **嗜热倾向与离子强度敏感性**：在 **37–65°C** 范围内具切割活性，峰值位于 **55°C**（30 min 切割率约 87%）和 **65°C**（约 77%），而在生理温度 **37°C** 下 30 min 切割率仅约 9%，25°C 与 75°C 几乎失活；最适 KCl 浓度为 **50–150 mM**（50 mM 最优，200 mM 显著受抑）。
- **Spacer 长度阈值**：12 nt spacer 完全无切割活性，**≥14 nt** 触发显著切割（30 min 约 49%），16–24 nt 维持在 81–89% 高平台。
- **顺式顺序切割与交错末端**：Sanger 测序表明 UnCas12m4a 在 PAM 下游 **15–17 nt** 切割 [[非靶标链|nontarget strand (NTS)]]，在 PAM 下游 **22 nt** 切割 [[靶标链|target strand (TS)]]，产生 **5–7 nt 的 5′ 突出黏性末端**。Cy5（NTS）/ Cy3（TS）双荧光标记时间动力学实验（5 s–3600 s）清晰显示：**5 秒时即出现强 NTS 切割带（25–27 nt），而 TS 切割带（7 nt）滞后至 15–30 秒后方才逐步显现**，确证“先 NTS、后 TS”的顺序切割模式。

![c7p02_edfig1](../attachments/Zotero/morinaga2026Cas12m/c7p02_edfig1.png)

## 4. 冷冻电镜解析：双分型 ssDNA 扭折与“假性完整”RuvC 之谜

### 4.1 UnCas12m4a 的双叶架构与 NTS 切割态（PDB 23VV, 2.84 Å）

为捕获切割前复合物，作者在靶 DNA 断裂磷酸键周边引入 [[硫代磷酸酯修饰|phosphorothioate modification]] 阻断水解，并在 NTS 间隔区设计 poly(T) 促进解链，解析了 UnCas12m4a–crRNA–target DNA 三元复合物 **2.84 Å** 冷冻电镜结构（Fig. 2）：
- **高度保守的双叶骨架**：整体折叠与 Clade 2 沉默子 MmCas12m2（PDB 8HHL）高度相似，分为 **REC 叶片**（WED、REC1、REC2）和 **NUC 叶片**（RuvC、TNB），两叶片经柔性 Linker 连接，共同围成带正电的中央通道容纳 20-bp RNA–DNA 异源双链；crRNA 34-nt 支架折叠为假结（PK）+ 茎环结构，锚定于 WED–RuvC 沟槽。
- **PAM 识别与 NTS 引导**：WED 结构域的 **R199 与 R201** 从小沟侧与 PAM 互补链（TS）的第 2、3 位鸟嘌呤（dG22、dG23）形成双齿氢键，精确决定 5′-CCN-3′ PAM 特异性（Fig. 2f）。解链后的 NTS 被 REC1–REC2 间的“屋顶”结构（F55、R59、Y122、R129、F179）通过静电与疏水作用捕获并导向 RuvC 催化槽（Fig. 2g）。
- **RuvC 催化中心与双分型扭折（核心发现）**：在 RuvC 活性中心内，经典 **DED 三联体（D323、E492、D580）** 精准配位 **MgA²⁺ 与 MgB²⁺** 两个镁离子，结合 NTS 断裂磷酸键（+0 位）。更为关键的是，插入于 RuvC RNaseH 折叠 β4–α2 之间的 **Lid loop** 形成两大庞大疏水核心：**HC-I（F494 与 I499）** 与 **HC-II（L509）**。它们分别楔入 **−1/+0** 与 **+0/+1** 核苷酸碱基之间，双向夹持 +0 位核苷酸，迫使底物 ssDNA 在两个相邻位点同时产生剧烈弯折（**Bipartite ssDNA kink**，Fig. 2h）。
- **丙氨酸扫描功能验证（Fig. 2i）**：WT 切割效率约 77%；破坏 HC-I（F494A 降至 ~10%，I499A ~28%，F494A/I499A ~1–2%）、破坏 HC-II（L509A 降至 ~8%）或三联突变（F494A/I499A/L509A 降至 ~0–1%）均导致核酸酶活性崩溃。

![c7p02_fig2](../attachments/Zotero/morinaga2026Cas12m/c7p02_fig2.webp)

### 4.2 跨 Cas12 家族对比：双分型扭折的独特性（Extended Data Fig. 4）

将 UnCas12m4a 的 RuvC–ssDNA 复合物与五大经典 Cas12 家族成员横向比对（Cas12a PDB 8SFO、Cas12b PDB 5U31、Cas12i2 PDB 6LTU、Cas12j PDB 7LYT、Cas12n PDB 9IZR），揭示了 Cas12m 催化机制的独一无二性：
- Cas12a（F999）、Cas12b（Y853）、Cas12j（F613）、Cas12n（F533）仅通过单个疏水/芳香残基在 **−1/+0** 处诱发单点扭折，+0/+1 保持正常碱基堆叠（Stack）。
- Cas12i2（F392）仅在 **+0/+1** 处诱发单点扭折，−1/+0 保持堆叠。
- **唯有 UnCas12m4a 依赖 HC-I 与 HC-II 协同在 −1/+0 与 +0/+1 两侧施加双分型扭折**，说明其 RuvC 催化微环境必须借助更强的底物形变张力才能驱动水解。

![c7p02_edfig4](../attachments/Zotero/morinaga2026Cas12m/c7p02_edfig4.webp)

### 4.3 失活 TfCas12m3 的 2.39 Å 结构（PDB 23VW）：揭开“满配却锁死”的终极谜底

为了解释为何绝大多数拥有完整 DED 的 Clade 3 成员（如 TfCas12m3）毫无切割活性，作者解析了 TfCas12m3–crRNA–target DNA 复合物 **2.39 Å** 冷冻电镜结构（Fig. 3）：
- **YCN PAM 识别机制**：NTS 的 dC(−1*) 与 E155 形成氢键，TS 的 dG22 与 R189 形成氢键，而 TS 的 dG23（O6）与 **Q191** 形成氢键；当 dG23 替换为 dA 时，Q191 可通过侧链旋转异构体翻转与 dA（N6）形成氢键，从而兼容 5′-YCN-3′ PAM（Fig. 3d）。
- **令人震惊的“假性完整”催化位点（Fig. 3f）**：TfCas12m3 的 RuvC 槽内清晰可见经典 DED（D306、E459、D550）、间距 **3.97 Å 的双镁离子（MgA²⁺/MgB²⁺）**，以及一个由 MgA²⁺ 配位、与断裂磷酸键及离去氧原子完美共线的**亲核水分子**！然而，电子密度明确显示 NTS 磷酸骨架**完整无缺、未被切断**。

![c7p02_fig3](../attachments/Zotero/morinaga2026Cas12m/c7p02_fig3.webp)

将 UnCas12m4a 与 TfCas12m3 原子级叠合（Fig. 4a–f）彻底解开了谜团：
- TfCas12m3 虽保留了 HC-I（F461/T466）并能诱发 −1/+0 处的第一道扭折，但 UnCas12m4a 中构成 HC-II 的庞大疏水残基 **L509 在 TfCas12m3 中被极小的甘氨酸 G478 取代**，且邻近 Lid loop（残基 475–477）完全无序。
- 叠合分析（Fig. 4f）表明，若底物在 +0/+1 处不发生弯折，其碱基会与 UnCas12m4a 的 L509 产生严重空间位阻（Steric clash）；正是 L509 强行逼迫 +0/+1 断裂堆叠发生第二道扭折。而 TfCas12m3 因缺失 HC-II，+0/+1 碱基舒适地保持低能堆叠态，底物张力不足、过渡态能垒过高，导致即便催化化学环境已“万事俱备”，依然无法跨过水解门槛。

![c7p02_mech2](../attachments/Zotero/morinaga2026Cas12m/c7p02_mech2.webp)

> [!tip] 原理插图导读
> 上图（`c7p02_mech2.webp`）直观对比了激活态 UnCas12m4a（A）与锁死态 TfCas12m3（B）的 RuvC 催化微环境差异，并在右侧（C）用自由能反应坐标展示了双分型扭折如何通过“机械张力抬高底物基态能”大幅压低表观活化能垒（$\Delta\Delta G^\ddagger$），同时总结了 Cas12m 在整个 Cas12 家族中独有的双扭折特征。

## 5. 远程变构门控（REC2–Lid Loop）与单一 RuvC 顺序双链切割循环

### 5.1 REC2–Lid Loop 静电耦合：将靶标识别转化为 Lid 刚性

除 RuvC 局部差异外，结构叠合与分子动力学模拟揭示了另一层关键的**远程变构调控（Allosteric regulation）**（Fig. 4g–i & Extended Data Fig. 8）：
- 在 UnCas12m4a 中，连接 REC2 两个螺旋的 **REC2 loop** 上的精氨酸 **R97** 伸向 PAM 远端的 RNA–DNA 异源双链（dA4/dA5 附近），将 REC2 锁定在紧凑闭合态；闭合后的 REC2 通过 **K87、R88、R91**（及 N108 等）与 Lid loop（D504 等）建立多组静电交互网络，将 Lid loop 锚定为刚性支架以稳定 HC-I 与 HC-II。
- 破坏该静电界面会呈梯度削弱 UnCas12m4a 切割活性（Fig. 4i）：WT ~83% → K87A ~53%、R88A ~67%、R91A ~63% → 双突 R88A/R91A ~46% → **三突 K87A/R88A/R91A 骤降至 ~8%**。
- 反观 TfCas12m3，其 REC2 loop（残基 86–92）高度无序且不与异源双链互作，REC2 局部电镜分辨率显著偏低。3 组 100 ns 无约束 GROMACS 分子动力学模拟证实，TfCas12m3 的 REC2 loop 与 Lid loop 的均方根涨落（RMSF）远高于 UnCas12m4a。这说明**柔性失稳沿着 REC2 → Lid loop 向上传导**，共同锁定了 TfCas12m3 的失活状态。

![c7p02_fig4](../attachments/Zotero/morinaga2026Cas12m/c7p02_fig4.webp)

### 5.2 TS 切割态结构（PDB 23VU, 2.69 Å）与单槽双切循环

通过仅在 TS 断裂键周围引入硫代磷酸酯修饰，作者进一步捕获了 UnCas12m4a 的 **TS 切割态**（2.69 Å，Fig. 2j–k & Extended Data Fig. 6）：
- 当 NTS 率先被切开释放后，TS 靠近 PAM 远端的两个核苷酸 **dG1 与 dT2** 从 crRNA 上解离，使 RNA–DNA 异源双链由 20 bp 缩短为 **18 bp**。
- 下游延伸的 TS（dT(−1) 至 dT(−5)）发生急剧弯折并穿入同一 RuvC 催化槽；尽管 **N510 与 N511** 分别与 dG1 和 dA4 的磷酸骨架形成氢键稳定该弯折态，但 N510A/N511A 单/双突变并未降低 TS 切割活性（Extended Data Fig. 6d），说明 TS 进入催化槽的主要驱动力源自 Lid loop 与 REC2 的协同构象重排。
- 进入槽内的 TS 断裂磷酸键 **dG(−3)** 与 NTS 采用**完全一致的催化几何**：由 DED + 双 Mg²⁺ 螯合，并同样受 HC-I（F494/I499）与 HC-II（L509）双向夹持诱发双分型扭折完成切断。

```mermaid
flowchart LR
    A["1. PAM识别与R-loop形成<br>(WED R199/R201 识别 5'-CCN-3')"] --> B["2. 20-bp 异源双链闭合 REC2<br>(R97 锚定双链 → K87/R88/R91 刚性化 Lid loop)"]
    B --> C["3. NTS 顺式快速切割态<br>(PDB 23VV, 2.84 Å; HC-I/II 双扭折, 5s 显带)"]
    C --> D["4. NTS 断裂释放与末端 2 bp 解链<br>(dG1/dT2 解离 → 18-bp 双链, TS 急剧弯折)"]
    D --> E["5. TS 顺式切割态<br>(PDB 23VU, 2.69 Å; dG-3 同机制双扭折切割)"]
    E --> F["6. 双链断裂产物释放<br>(NTS 15-17 nt / TS 22 nt; 5-7 nt 5' 黏性末端)"]
```

![c7p02_mech3](../attachments/Zotero/morinaga2026Cas12m/c7p02_mech3.webp)

> [!tip] 原理插图导读
> 上图（`c7p02_mech3.webp`）将 REC2–Lid loop 远程变构门控链（左，A）与单 RuvC 结构域的“先 NTS、后 TS”四步催化循环（右，B）整合呈现。读者可重点对照 Step 2 与 Step 3 的构象衔接：正因为 NTS 切割解除了下游双链的拓扑束缚，18-bp 缩短态下的 TS 才能折返进入同一双扭折催化槽。

## 6. 结构导向工程复活：催化盒与 PAM 识别盒的模块化互换

基于“完整 DED + HC-I/HC-II 双分型扭折 + 刚性 Lid 支架”的激活原理，研究团队系统验证了复活天然沉默子（TfCas12m3 与 MmCas12m2）的四步递进工程策略（Fig. 5a–e）：

1. **失败尝试 1（`TfCas12m3 G478L` 单点突变）**：仅将 TfCas12m3 缺失 HC-II 的 G478 突变为亮氨酸，未能恢复任何切割活性——印证了 MD 模拟预测，由于 TfCas12m3 原生 Lid loop 柔性过高，单点引入无法稳定折叠出疏水楔。
2. **成功复活 1（近缘嵌合体 `Tf3Lid4a`）**：将 TfCas12m3 的残基 T462 及之后 C 端区域（含 Lid loop 与 TNB）整体替换为 UnCas12m4a 的 N495–604。该嵌合体巧妙拼合了来自 TfCas12m3 的 D306/E459/F461（半个 HC-I）与来自 UnCas12m4a 的 I499（补全 HC-I）/L509（HC-II）/D580。**结果**：`Tf3Lid4a` 对 **5′-YCN-3′ PAM** 靶标恢复显著切割活性，且 Sanger 测序（Extended Data Fig. 9）证实其切割位点与 UnCas12m4a 完全一致（NTS 15–17 nt / TS 22 nt）！其活性低于 UnCas12m4a 的原因正是 TfCas12m3 原生 REC2 仍具较高柔性、削弱了 REC2–Lid 界面锚定。
3. **失败尝试 2（远缘局部替换 `Mm2Lid4a-DED`）**：面对进化距离更远的 Clade 2 沉默子 MmCas12m2（HDD 型，TTN PAM），同时将 HDD 突变为 DED（H317D/D485E）并移植 UnCas12m4a 的 Lid+C 端（495–604），结果毫无活性——在远缘同源体的 RuvC 内部强行切开拼接会破坏二级结构堆积界面。
4. **成功复活 2（远缘整叶片置换 `Mm2NUC4a`）**：由于 REC 叶片与 NUC 叶片之间仅靠一段柔性 Linker 相连，作者直接将 MmCas12m2 的整个 NUC 叶片（302–597）替换为 UnCas12m4a 的完整 NUC 叶片（307–604）。**结果**：`Mm2NUC4a` 成功对 **5′-TTN-3′ PAM** 产生可检测的 dsDNA 切割活性，且不切割 UnCas12m4a 原本偏好的 CCN PAM！

```mermaid
flowchart TD
    S["目标：复活天然无活性 Cas12m 沉默子"] --> Q{"与活性供体 UnCas12m4a 的进化距离"}
    Q -->|"近缘（如 Clade 3 TfCas12m3, 已具 DED）"| A1["单点补 HC-II (G478L)"]
    A1 -->|"失败：Lid loop 固有柔性过高"| A2["策略 A：Lid loop + C 端模块置换 (Tf3Lid4a)<br>保留 Tf REC/WED (5'-YCN-3' PAM) + 移植 Un4a 495-604"]
    A2 --> R1["成功复活！切点完全一致 (NTS 15-17 / TS 22 nt)"]
    Q -->|"远缘（如 Clade 2 MmCas12m2, HDD 失活）"| B1["点突修复 DED + 局部换 Lid (Mm2Lid4a-DED)"]
    B1 -->|"失败：RuvC 内部二级结构界面失配"| B2["策略 B：沿柔性 Linker 整叶片置换 NUC (Mm2NUC4a)<br>保留 Mm REC (5'-TTN-3' PAM) + 移植 Un4a 307-604"]
    B2 --> R2["成功复活！保留 5'-TTN-3' PAM 特异性"]
```

![c7p02_mech4](../attachments/Zotero/morinaga2026Cas12m/c7p02_mech4.webp)

> [!tip] 原理插图导读
> 上图（`c7p02_mech4.webp`）完整对比了两次失败尝试与两次成功嵌合改造的边界选择逻辑。核心工程洞察在于**“可互换分子盒（Exchangeable Molecular Cassettes）”范式**：PAM 识别完全归属 REC/WED 叶片，催化激活完全归属 Lid/NUC 叶片；工程化时只需按进化距离在“RuvC/Lid 交界”或“REC–NUC 柔性 Linker”处选定拼接点，即可批量组合出自定义 PAM 的紧凑型核酸酶。

## 7. 人类细胞基因编辑首次突破与转化潜力评估

将结构生物学发现推向真核基因编辑应用时，UnCas12m4a 与 UnCas12m3 展现出耐人寻味的表型分化（Fig. 5f）：
- **UnCas12m4a（1.8 kb）**：在 HEK293T 细胞中通过质粒共转染未检测到显著 Indel。结合作者讨论及体外热稳定性数据（Extended Data Fig. 1a），除真核细胞内蛋白/crRNA 表达稳定性受限外，其 **55–65°C 的嗜热最适温度**（37°C 体外活性仅约 9%）极可能是限制其在哺乳动物体温下发挥活性的关键瓶颈。
- **UnCas12m3（1.9 kb，654 aa）**：虽然体外纯化溶解度差，但在 HEK293T 细胞中表现出色——针对 5 个含 5′-YTN-3′ PAM 的内源基因位点（AAVS1、EMX1、VEGFA-1、VEGFA-2、VEGFA-3），**全部 5 个位点均检测到清晰 Indel**（2 次独立生物实验 × 4 技术重复，n = 8），其中 VEGFA-2 位点平均效率接近 18%、最高单孔超过 20%（正文表述为 `reaching approximately 20% editing efficiency at the VEGFA locus`）。这是 **Cas12m 家族首次在人类细胞中实现核酸酶介导的基因组编辑**。

![c7p02_fig5](../attachments/Zotero/morinaga2026Cas12m/c7p02_fig5.png)

![c7p02_mech5](../attachments/Zotero/morinaga2026Cas12m/c7p02_mech5.webp)

> [!tip] 原理插图导读
> 上图（`c7p02_mech5.webp`）将 Cas12m 与主流基因编辑器的尺寸/递送特性（左，A）和 UnCas12m3 在 HEK293T 细胞中的 5 位点编辑表现（右，B）并置呈现。相较需要同源二聚化与长 sgRNA 的 Cas12f，Cas12m 以**单体蛋白 + 单条 ~54–57 nt 短 crRNA** 实现独立切割，在单 AAV 包装（4.7 kb 红线内留出 >2.5 kb 调控元件空间）与 LNP-RNP 递送上具备显著架构优势。

### 7.1 现阶段转化瓶颈与审慎评估

尽管 UnCas12m3 实现了 Cas12m 家族在人类细胞中基因编辑的“从 0 到 1”，但将该体系推进至高效体内治疗应用仍需跨越若干关键生化与安全性障碍：

> [!warning] 现阶段局限性与未披露风险点（审慎评估）
> 1. **编辑效率与脱靶谱尚待系统表征**：UnCas12m3 当前最高编辑效率约 ~20%（其余位点 2.5%–10%），尚未达到临床级高效编辑器水平；此外，论文未评估其全基因组脱靶效应（如 GUIDE-seq/CHANGE-seq，`原文未报告`），也未测试是否存在类似 Cas12a 的反式单链 DNA 侧支切割活性（`原文未报告`）。
> 2. **体温活性与溶解度错配**：结构最清晰的 UnCas12m4a 与嵌合体 Tf3Lid4a 偏向中高温（55°C）且未在人源细胞中见效；而在人源细胞中活跃的 UnCas12m3 又因体外不溶而缺乏实验解析结构，二者的优势亟待通过蛋白质工程（如对 UnCas12m4a 低温定向进化或对 UnCas12m3 表面亲水改造）加以融合。
> 3. **嵌合体界面效率损耗**：Tf3Lid4a 与 Mm2NUC4a 均仅验证了体外质粒切割，且活性低于野生型 UnCas12m4a，尚未在哺乳动物细胞中开展测试（`原文未报告`）。

## 8. 课题启发与深度自测题

> [!example]- 关键实验方法与技术细节备忘（点击展开）
> - **系统发育建树**：合并既往 V-M 序列与 NCBI clustered NR 同源体（PSI-BLAST $E = 1\times 10^{-50}$），以 11 条 IS1341 TnpB 为外群，共 129 条序列经 Muscle5 比对、过滤保留 585 个有效位点，IQ-Tree v2.1.3（`Q.pfam+F+R6` 模型 + aBayes 支持率）重建最大似然树。
> - **电镜样品稳定化**：蛋白:crRNA:TS:NTS = 1:1.2:1.25:1.25 摩尔比组装，Superdex 200 Increase 10/300 纯化后加入 0.25% CHAPSO 防止气液界面取向偏好，Titan Krios G3i (300 kV) + K3 探测器采数，cryoSPARC v4.4.0 处理，AlphaFold2 初模 + Coot 手动搭建 + Servalcat/ProSmart/AceDRG 精修。
> - **细胞编辑定量**：HEK293T（96 孔板 25,000 细胞/孔），CMV 启动子表达人源密码子优化效应器（126 ng）+ U6 启动子表达 crRNA（74 ng），Lipofectamine 2000 转染 72 h 后 QuickExtract 提取基因组 DNA，两步 PCR 建库，NovaSeq6000（2×150 bp）测序，CRISPresso2 分析 Indel。

### 自测题 1：机制判别与假性催化位点
在 TfCas12m3 的 2.39 Å 冷冻电镜结构（PDB 23VW）中，已经同时观测到完整的 DED 催化三联体、间距 3.97 Å 的双 Mg²⁺ 以及与断裂磷酸键共线的亲核水分子。请从**结构与热力学**两个层面解释为何它依然无法切割 DNA，并说明为何仅引入 `G478L` 单点突变依然不能将其复活？

> [!success]- 参考解析
> 1. **结构层面**：UnCas12m4a 切割要求 Lid loop 的 **HC-I（F494/I499）** 与 **HC-II（L509）** 分别插入 −1/+0 与 +0/+1 碱基间，形成双向夹持的**双分型 ssDNA 扭折（bipartite kink）**。TfCas12m3 虽然保留了 HC-I（F461/T466）形成第一道扭折，但 L509 被极小的 **G478** 取代且 Lid loop 475–477 无序，导致 HC-II 缺失，+0/+1 碱基维持平顺的碱基堆叠（Stack），缺乏空间位阻迫使其弯折。
> 2. **热力学层面**：缺少双分型扭折导致底物 ssDNA 在 RuvC 槽内处于低能稳定构象，断裂磷酸酯键未承受足够的机械张力预加载，过渡态活化能垒（$\Delta G^\ddagger$）过高，即便双 Mg²⁺ 与亲核水几何到位也无法跨越水解能垒。
> 3. **为何 `G478L` 失败**：MD 模拟（Extended Data Fig. 8）与电镜局部密度表明，TfCas12m3 的 REC2 loop（86–92）高度无序且不结合异源双链，REC2–Lid loop 静电锚定网络缺失，导致 Lid loop 本身构象流动性极大；仅做单点 `G478L` 缺乏刚性骨架支撑，无法维持稳定疏水楔，必须连同 UnCas12m4a 的 Lid loop 及下游区段整体置换（即 `Tf3Lid4a`）才能恢复活性。

### 自测题 2：嵌合体边界设计的结构生物学依据
本研究在复活近缘的 TfCas12m3（Clade 3）时采用 Lid loop + C 端置换（`Tf3Lid4a`）取得了成功，但将同样思路叠加 DED 修复应用于远缘的 MmCas12m2（Clade 2，`Mm2Lid4a-DED`）却彻底失败，最终通过整叶片置换（`Mm2NUC4a`）才得以成功。请分析两次设计成败的结构学根源，并说明这一结果如何指导我们构建“定制 PAM 的 Cas12m 工具箱”？

> [!success]- 参考解析
> 1. **成败根源**：`Mm2Lid4a-DED` 的拼接点切在 RuvC 催化结构域内部。MmCas12m2 与 UnCas12m4a 进化分歧较大，强行在 RuvC 内部拼接不同来源的二级结构单元，会破坏催化域内部的疏水堆积与界面互补性，导致折叠微环境失稳而失活。相反，Cas12m 的 **REC 叶片（WED/REC1/REC2）** 与 **NUC 叶片（RuvC/TNB）** 之间仅通过一段**柔性 Linker** 连接，结构高度独立；`Mm2NUC4a` 将拼接点移至柔性 Linker 处，完整保留了 UnCas12m4a 的 RuvC 二级结构、DED 催化位点及 HC-I/HC-II 双疏水核，从而绕开了域内界面冲突。
> 2. **工具箱设计准则**：实验证实 PAM 识别（REC/WED）与催化激活（Lid/NUC）是高度解耦的**可互换分子盒**——`Tf3Lid4a` 保留了 5′-YCN-3′ PAM，`Mm2NUC4a` 保留了 5′-TTN-3′ PAM。未来改造其他沉默型 Cas12m 时，应按序列同源度分层选点（近缘切 Lid+C 端，远缘切柔性 Linker 整换 NUC），并进一步对 REC2–Lid loop 静电接触面进行协同优化以补足嵌合体活性损耗。

### 自测题 3：面向哺乳动物基因治疗的工程优化方案设计
假如你要基于本论文的发现，开发一款适用于单 AAV 递送、在人类细胞中具高效编辑能力且可识别 **5′-CCN-3′** 或 **5′-YCN-3′** PAM 的迷你 Cas12m 编辑器，请指出直接应用 UnCas12m4a 或 Tf3Lid4a 的核心瓶颈，并提出至少 3 条具备结构依据的理性改造或筛选策略。

> [!success]- 参考解析
> 1. **核心瓶颈**：（1）**热适应错配**：UnCas12m4a 最适工作温度为 55–65°C，在 37°C 下体外活性仅 ~9%；（2）**细胞内表达与 RNA 稳定性不足**：UnCas12m4a 在 HEK293T 中未检出 Indel；（3）**嵌合体变构刚性不足**：Tf3Lid4a 虽具 YCN PAM，但受限于 TfCas12m3 原生 REC2 柔性，切割活性低于野生型 UnCas12m4a。
> 2. **三条结构导向优化策略**：
>    - **37°C 低温活性进化与正电荷增强**：在 UnCas12m4a 的中央通道与 REC1–REC2 NTS 捕获“屋顶”附近引入精氨酸等正电突变（类似 Cas12a/Cas12i 的高活性改造 `[背景补充]`），增强 37°C 与 150 mM KCl 生理盐度下的 R-loop 形成速率与 DNA 亲和力，并结合 37°C 条件下大肠杆菌负向筛选定向进化。
>    - **REC2–Lid Loop 变构界面移植/加固**：针对 `Tf3Lid4a` 或 `Mm2NUC4a`，不仅替换 Lid/NUC，还同步将 UnCas12m4a 的 **REC2 loop（含 R97）及 K87/R88/R91 静电锚定簇**移植或通过理性点突变在宿主 REC2 上重建，刚性化 Lid loop 以放大双分型扭折效率。
>    - **以 UnCas12m3 为真核活跃底盘进行反向 PAM 盒移植**：既然 UnCas12m3 已验证在人类细胞中稳定表达且活跃（~20% Indel），可尝试保留 UnCas12m3 的 NUC 叶片（或改造其表面疏水残基提升溶解度），将 UnCas12m4a 的 CCN-PAM 识别 WED/REC 模块（含 R199/R201）拼接至 UnCas12m3 骨架，同时对 crRNA 末端引入化学修饰或 3′ 发夹稳定结构提升胞内半衰期。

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
