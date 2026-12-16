---
title: A tRNA-derived second messenger mediates antiviral defense
tags:
- Literature/GeneEditing
- prokaryotic-immunity/crispr-cask
- second-messenger/trna-cca
- protein-kinase/csx33
- structural-biology/cryo-em
- synthetic-biology/rna-sensing
authors:
- Jonathan Strecker
journal: ''
year: 2026
published: '2026'
doi: ''
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: streckerTRNAderivedSecondMessenger
zotero-key: 98HHU9HK
zotero_uri: zotero://select/library/items/98HHU9HK
---

# A tRNA-derived second messenger mediates antiviral defense

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/98HHU9HK)
> - **PDF 附件**：[Strecker - A tRNA-derived second messenger mediates antiviral defense.pdf](file:///C:/Users/yang/Zotero/storage/LUNKTP27/Strecker%20-%20A%20tRNA-derived%20second%20messenger%20mediates%20antiviral%20defense.pdf)
> - **Citekey**：`@streckerTRNAderivedSecondMessenger`

---

> [!abstract] 核心科学突破与范式定位
> 本研究由哈佛医学院 / 麻省总医院（MGH）Jonathan Strecker 团队于 2026 年 8 月发布，在瘤胃球菌属细菌（*Ruminococcus* sp. AM40-10AC）中首次鉴定并完整重构了**[[CRISPR 关联蛋白激酶|CRISPR-associated kinase, CASK]]**系统（由 `csx34`、`csx33`、`csx32` 与 Type VI-A `cas13` 组成）。该研究颠覆了原核抗噬菌体免疫中关于“第二信使必为环状核苷酸”以及“Cas13 旁切（collateral cleavage）产物仅为代谢废料”的两大传统认知：当 RsCas13 识别外源噬菌体靶标 RNA 后，其激活的 [[HEPN 结构域|HEPN domain]] 旁切宿主成熟 tRNA 的 3′ 端 CCA 尾，释放带有 **5′-OH** 游离羟基末端的线性三核苷酸 **5′-OH-CCA-3′-OH**。该线性第二信使被激酶 Csx33 直接感应，触发 Mg²⁺ 依赖的专一性磷酸化反应，将下游转录因子 Csx34 的唯一位点 **Thr269** 磷酸化；磷酸化通过重塑疏水芳香核心诱发 Csx34 第二个 [[螺旋-转角-螺旋结构域|helix–turn–helix (HTH) domain]]（HTH2）发生显著变构重排，使其以高亲和力双齿咬合自身操纵子上游的双向对称 DNA 基序（`GCACAAAATGTGC`），并与 Csx33 协同招募宿主 RNA 聚合酶，形成**正反馈自调控回路**放大 Cas13 表达与抗 T7 噬菌体免疫，同时展示了低毒性、可编程的活细胞 RNA 传感与合成转录工程化潜力。

## 1. 文献元数据与工程参数全景速查表

> [!info] 论文溯源与数据登录核查说明
> 经逐页核查 PDF 原文（共 41 页，含 5 张正文 Figure、15 张 Extended Data Figure 与完整 Methods），本稿件系 2026 年 8 月 26 日发表于 bioRxiv 的预印本（DOI: `10.64898/2026.08.25.746378`）。需特别留意：原文 Data Availability 部分将冷冻电镜复合物名称误拼为 `Csx34 T279E–DNA`，而全文正文、图注（Fig. 1f, Fig. 4, Extended Data Fig. 10–11）与磷酸化质谱均明确证实该唯一磷酸化位点为 **Thr269**（突变体为 **T269A / T269E**），本笔记以正文及图注实测位点 `Thr269` 为准。

| 参数维度 | 关键参数 / 实测数值 | 来源与补充说明 |
| :--- | :--- | :--- |
| **模式系统来源** | *Ruminococcus* sp. AM40-10AC（RsCASK）；另筛选 4 个同源操纵子（*Lachnospiraceae* sp. NK4A144/MA2020/NE2001、*Clostridium aminophilum* DSM 10710） | Fig. 1a、ED Fig. 1；聚焦 RsCASK（位于 37 kb contig） |
| **核心蛋白尺寸与结构域** | **RsCas13**：1,387 aa（Type VI-A，HEPN1 R675 / HEPN2 R1272）<br>**RsCsx33**：719 aa（N-端 Kinase 1–300 aa，类 *M. tuberculosis* PknG，催化环 D154、激活环 D179/E181；C-端 [[四肽重复结构域|TPR domain]] 300–719 aa）<br>**RsCsx34**：589 aa（HTH1 76–171 aa；磷酸化桥 **Thr269**；HTH2 348–457 aa；CTD R551）<br>**RsCsx32**：699 aa（N-端 DUF3800 1–260 aa，非 Csx33 底物） | Fig. 1c、Fig. 4g、ED Fig. 1–2 |
| **第二信使化学结构与质谱参数** | **5′-OH-CCA-3′-OH**（线性三核苷酸），分子式 $\mathrm{C_{28}H_{37}N_{11}O_{18}P_2}$；Waters BEH Z-HILIC + Exploris Orbitrap 正离子 ESI-MS：保留时间 $t_R = 6.33\ \mathrm{min}$，理论 $[M+\mathrm{H}]^+\ m/z = 878.1866$，实测 $m/z = 878.1850$（偏差 $-1.8\ \mathrm{ppm}$）；热稳定（85–95 °C），$< 10\ \mathrm{kDa}$ 可滤过 | Fig. 2i、Fig. 3、ED Fig. 6a–b、Methods；**核磁共振（NMR）参数：原文未报告** |
| **信使末端、序列与离子门控** | 绝对依赖 **5′-OH**（5′-p 与 5′-ppp 均失活）；序列容忍 `CCA`、`UCA`、`CCG`，中心 C2 绝对保守，颠换/二核苷酸失活，四核苷酸大幅衰减；二价阳离子仅 **Mg²⁺**（5 mM）强效，Mn²⁺/Ca²⁺ 极弱，Zn²⁺ 失活 | Fig. 3b–d、ED Fig. 6c–d |
| **体外反应关键缓冲条件** | 25 mM HEPES (pH 6.8), 5 mM MgCl₂, 5% 甘油, **52 mM NaCl**（**NaCl > 60 mM 显著抑制 RsCas13 切割**）, 180 nM Cas13, 100 nM Csx33, 600 nM Csx34, 2 mM ATP + $[\gamma\text{-}^{32}\mathrm{P}]\mathrm{ATP}$, 37 °C 1 h | Methods（In vitro kinase reactions） |
| **DNA 结合基序与亲和力** | SELEX（5 轮，占总读长 **42.20%** vs WT 0.029%）：14 bp 双向对称基序 `ACACAAAANGTGG`；内源匹配 `GCACAAAATGTGC`（位于 P1 启动子上游 153 bp）。荧光各向异性（5 nM 15-bp FAM-dsDNA）：Csx34 T269E 结合曲线半饱和浓度约 **15–30 nM**（**精确拟合 $K_d$ 数值：原文未报告**）；WT 在 500 nM 下无明显结合 | Fig. 4b–e、Fig. 5a、ED Fig. 8；质量光度法（Refeyn TwoMP）证实天然磷酸化 Csx34 与 300-bp 基序 DNA 形成约 170–180 kDa 复合物（Fig. 4f） |
| **Cryo-EM 结构解析参数** | 复合物：Csx34 T269E + 15-bp DNA（总质量 **< 80 kDa**）；设备：Titan Krios 300 kV + K3/Falcon 4（0.649 Å/px，总剂量 57.04 $\mathrm{e^-/\AA^2}$）；处理：crYOLO 拾取 1,793,974 颗粒 → **HR-FAIR** 高分辨对齐精选 **73,024 颗粒**；最终全局分辨率 **3.12 Å**（GSFSC 0.143）；登录号：**EMD-76409 / PDB: 12FR** | Fig. 4g–l、ED Fig. 10–11、Methods |
| **下游转录激活与抗噬菌体效应** | 1）内源 435 bp 调控区 + `luxCDABE`：Csx33–Csx34 T269E 激活约 **~20 倍**（$n=12$）；P1 启动子弱化突变体激活可达 **~60–80 倍**<br>2）全 RsCASK 活细胞靶标 RNA 感应：**34.5 倍**（$n=6$，低诱导无旁切毒性）<br>3）SoxS–Csx34 T269E 嵌合体 + `J23112` 合成启动子：**~150–200 倍**<br>4）抗 T7 噬菌体滴斑实验（*E. coli* Strain C，LbuCas13 替代报告基因，5 倍梯度稀释）：Csx34 WT 仅部分保护，Csx34 T269E 几乎完全清除噬菌斑（图面等效保护增强 **> 10⁴–10⁵ 倍**；**精确 EOP 定量比值：原文未报告**） | Fig. 5b–e、ED Fig. 12–14 |
| **关键突变与消融对照** | `dRsCas13` (R675A/R1272A) 失活；`dCsx33` (D154A) 及激活环 D179A/E181A 失活；`Csx34 T269A` 完全消除磷酸化与 RNA 感应；`tRNA ΔCCA` 完全消除激酶激活；`LwaCas13a / LbuCas13a / RfxCas13d` 均无法替代 RsCas13 激活 Csx33；T7 RNAP 对 Csx33–Csx34 完全无响应 | Fig. 1e–f、Fig. 2h、ED Fig. 3、ED Fig. 13–14 |

## 2. 研究背景与核心科学问题：超越核酸切割的 CRISPR 信号偶联

在原核生物与噬菌体的长期军备竞赛中，[[CRISPR-Cas 系统|CRISPR-Cas systems]] 远不止于“RNA 引导的核酸剪刀”。近年的基因邻域挖掘（gene neighborhood analysis）先后揭示了将核酸识别偶联至非核酸酶功能的两类代表性模块：其一是 [[CRISPR 关联转座酶|CRISPR-associated transposases, CAST]]，将 RNA 引导的 DNA 结合偶联至 Tn7 样转座酶实现位点特异性基因整合；其二是 [[CRISPR 关联蛋白酶|CRISPR-associated proteases]]（如 Cas7-11 偶联的 Craspase/Csx29 与 Type III-B 偶联的 CalpL），通过靶标 RNA 触发的蛋白水解切割 $\sigma$ 因子抑制蛋白，将感染信号转化为转录应答。

然而，在真核与原核信号转导中占据核心地位的**可逆蛋白质磷酸化（protein phosphorylation）**，此前从未被证实与 CRISPR-Cas 免疫系统直接偶联。与此同时，细菌 Type VI-A 效应蛋白 Cas13 具有一个显著的适应度悖论（fitness trade-off）：持续高表达 Cas13 会带来沉重的代谢负担和潜在的自身靶向风险，而低本底表达又难以在烈性噬菌体爆发期快速建立防线。Strecker 团队通过 MMseqs2 聚类挖掘 Cas13 邻近基因，锁定了此前归类为“关联不明”的真核样丝/苏氨酸激酶家族 **Csx33**，由此揭开了 **CASK（CRISPR-associated kinase）** 系统的分子面纱。

![c4p24_strecker_mech1](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech1.webp)

> [!tip] 原理插图导读（图 1/6：CASK 系统全景）
> 该全景图汇总了 *Ruminococcus* sp. AM40-10AC 的 CASK 基因座排布（Panel a）、四大蛋白的结构域与关键催化/磷酸化残基坐标（Panel b），以及从噬菌体 RNA 识别到正反馈转录放大的四步信号级联（Panel c）。请重点关注“RsCas13 与 Csx33 之间并无直接物理结合，而是通过游离的 **5′-OH-CCA** 线性三核苷酸实现跨空间信使接力”这一核心机制特征。

```mermaid
flowchart LR
    A["外源/噬菌体靶标 RNA"] --> B["RsCas13-crRNA 复合物<br/>(HEPN1 R675 / HEPN2 R1272 激活)"]
    B -->|"金属非依赖性旁切<br/>宿主 tRNA 3'-CCA 尾"| C["线性第二信使<br/>5'-OH-CCA-3'-OH (m/z 878.1850)"]
    B -->|"旁切反密码子/其他环区"| D["翻译阻断与细胞休眠<br/>(Cell Dormancy)"]
    C -->|"直接结合 (Mg2+ 依赖)<br/>无 5'-p 严格门控"| E["Csx33 蛋白激酶<br/>(Kinase D154 + TPR)"]
    E -->|"专一性磷酸化<br/>唯一位点 Thr269"| F["pCsx34 变构激活<br/>(疏水核重塑 -> HTH2 重排)"]
    F -->|"与 Csx33 形成稳定复合物<br/>双 HTH 钳夹 GTG 对称基序"| G["P1 (sigma70) 启动子上游<br/>Class-I 招募宿主 RNAP"]
    G -->|"正反馈自调控扩增 (34.5x)"| B
    G -.->|"潜在全局调控?"| H["其他宿主防御基因"]
```

## 3. 发现与体外重构：Csx33 响应 RsCas13 激活并专一磷酸化 Csx34 Thr269

> [!tip] 机制直觉类比：声控继电器与单点解锁开关
> 可以将 CASK 系统的上游感知与激酶激活模块类比为一套**“声控安全继电器”**：RsCas13 是装有声纹密码锁（crRNA）的前端麦克风，只有在听到特定频率的入侵声波（互补靶标 RNA）时才会闭合电路；激酶 Csx33 则是下游高压继电器，它并不随意向周围元件乱放电荷（无自磷酸化、不修饰 RsCas13 与 Csx32），而是精准地将唯一一发磷酸脉冲打在下游执行器 Csx34 的 **Thr269** 锁芯上。

研究团队首先通过生物信息学检索，在多株厌氧革兰氏阳性厚壁菌门细菌（如 *Lachnospiraceae* 与 *Ruminococcus* 属）的 Type VI-A `cas13` 基因座旁，鉴定出高度保守的三基因操纵子 `csx32–csx33–csx34`。系统发育树显示，CASK 关联的 Cas13 落在 Type VI-A 家族内部，但并未形成严格的单系分支（monophyletic clade），暗示 CASK 模块可能在进化中发生了多次水平基因转移或独立招募。

![c4p24_strecker_fig1](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_fig1.png)

### Figure 1 逐 Panel 深度拆解

- **Panel a（CASK 基因座保守架构）**：展示了 5 个代表性细菌基因座（跨度约 15 kb），均包含 CRISPR 阵列、`cas13` 及保守伴随基因 `csx34`、`csx33`、`csx32`（*Lachnospiraceae bacterium* MA2020 缺失 `csx32`）。作者在重组表达筛选了全部 5 套系统后，选定催化残基完整、生化性质最稳定的 *Ruminococcus* sp. AM40-10AC（RsCASK）作为模式体系。
- **Panel b（Cas13 系统发育定位）**：红色高亮区显示 CASK 关联的 Cas13 集中分布于 Cas13a 分支内，与 Cas13b/c/d/e/f 明显区分。
- **Panel c（核心蛋白结构域拓扑）**：RsCas13（1,387 aa）含双 HEPN 结构域（690、1317 附近）；RsCsx32（699 aa）含 N-端 DUF3800（1–260 aa）；RsCsx33（719 aa）由 N-端真核样激酶域（1–300 aa，同源于结核分枝杆菌营养感应激酶 PknG）与 C-端 TPR 域（300–719 aa）组成；RsCsx34（589 aa）最初仅通过结构预测识别出一个 N-端 HTH 域（76–171 aa，后续电镜揭示了第二个 HTH2 域）。
- **Panel d（靶标 RNA 依赖的专一性底物磷酸化）**：在含 RsCas13、crRNA、Csx33 与 $[\gamma\text{-}^{32}\mathrm{P}]\mathrm{ATP}$ 的体外放射自显影激酶实验中，仅当加入互补靶标 RNA 且存在 **Csx34** 时，在约 65–70 kDa 处出现强烈磷酸化条带；同操纵子的 Csx32 未被磷酸化，亦未检测到 Csx33 自磷酸化或 RsCas13 磷酸化。
- **Panel e（双酶催化活性绝对必需）**：将 RsCas13 的 HEPN 催化精氨酸突变为丙氨酸（`dRsCas13`: R675A/R1272A）或将 Csx33 催化环天冬氨酸突变（`dCsx33`: D154A），磷酸化信号均彻底消失。Extended Data Fig. 3a 进一步证实，突变 Csx33 激活环中负责 ATP 结合的 D179A 或 E181A 同样消除活性。
- **Panel f（唯一磷酸化位点 Thr269 确证）**：磷酸化蛋白质组学质谱分析在 Csx34 上仅检出 **Thr269** 单一位点修饰；将 Thr269 突变为不可磷酸化的丙氨酸（`Csx34 T269A`）后，放射自显影条带完全归零，铁证 Thr269 为唯一催化受点。

## 4. 破案 tRNA 衍生第二信使：RsCas13 旁切 3′-CCA 尾释放 5′-OH-CCA

> [!tip] 机制直觉类比：剪下通用票根作为防伪暗号
> 此前所有 CRISPR 关联蛋白酶（如 Craspase 中的 Csx29）均利用自身的 TPR 结构域与 Cas 效应蛋白直接“手拉手”传递构象变化。然而，RsCsx33 尽管同样拥有 TPR 域，却与 RsCas13 “互不相识”（无物理结合）。相反，它们采用了一种极其巧妙的**“票根剪断加密传递”**机制：细胞内所有成熟 tRNA 的 3′ 端都统一挂着一段 `CCA` 尾（就像每张车票的通用副券）。平时宿主看家酶绝不会以产生 5′-OH 末端的方式剪下它；一旦噬菌体入侵激活 RsCas13，它便迅速剪下高丰度 tRNA 的 `CCA` 副券，且剪口自带特殊的 **5′-OH 防伪锯齿**——Csx33 一旦收到这种带 5′-OH 锯齿的三核苷酸票根，立即启动激酶开关。

### 4.1 从大肠杆菌裂解液到两步解耦实验锁定 tRNA 旁切产物

在体外重构 CASK 激酶反应时，作者遭遇了一个极具启发性的“意外”：纯化的 RsCas13、crRNA、靶标 RNA、Csx33、Csx34 与 ATP 混在一起居然**毫无活性**，必须额外添加 **Mg²⁺** 和 **大肠杆菌细胞裂解液**（Fig. 2a）。通过系统性的物理截留与酶学耗竭排查（3 kDa 超滤滤液无效，蛋白酶 K 与 DNase I 处理无影响，固定化 RNase A 消化彻底消除活性），作者迅速将未知辅助因子锁定为分子量大于 3 kDa 的**细胞 RNA**，并进一步通过纯化总 RNA、rRNA 与 tRNA 的对照实验，明确锁定为 **tRNA**（Fig. 2b–c）。

![c4p24_strecker_fig2](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_fig2.png)

### Figure 2 逐 Panel 深度拆解

- **Panel a–c（关键辅助因子排查链）**：证明 CASK 活性同时绝对依赖 Mg²⁺ 与大肠杆菌 tRNA；rRNA 不能替代 tRNA。
- **Panel d–e（两步反应 Two-pot 解耦）**：将 RsCas13 + 靶标 RNA + tRNA 置于“反应池 1”孵育 1 h 后，分别经 **10 kDa 超滤膜过滤**、**热失活**或 **RNase A 消化**，再将产物转入仅含 Csx33 + Csx34 + $[\gamma\text{-}^{32}\mathrm{P}]\mathrm{ATP}$ 的“反应池 2”。结果显示：10 kDa 滤液与热失活上清依然完美激活 Csx33，而 RNase A 处理彻底废除活性。这直接否定了 RsCas13–Csx33 蛋白互作模型，证明激活信号是一个**小分子（< 10 kDa）、热稳定、对 RNase 敏感的 tRNA 切割产物**。
- **Panel f–g（47 种 tRNA 旁切测序图谱与单体活性映射）**：对 47 种体外转录大肠杆菌 tRNA 池进行 RsCas13 旁切后的小 RNA 测序（NextSeq 2000，约 500 万读长/样本，计算新生 3′ 端 $\Delta Z\text{-score}$），发现 RsCas13 会在 D-loop、反密码子环、T-loop 及 **3′-CCA 尾**产生切割（Extended Data Fig. 4）。逐一测试代表性单个 tRNA 发现，激酶激活强度与 **3′-CCA 尾切割强度高度正相关**：`tRNA^Gly(CCC)` 与 `tRNA^Val(GAC)` 激活最强，`tRNA^Arg(CCU)` 中等，而仅切环区的 `Ala/Ile/Cys/His/Leu` 几乎无效。
- **Panel h（ΔCCA 必要性验证）**：将 `tRNA^Gly(CCC)`、`tRNA^Val(GAC)` 与 `tRNA^Arg(CCU)` 的 3′ 端 CCA 截短（$\Delta\text{CCA}$）后，三者的 Csx33 激活能力全部归零。Extended Data Fig. 5b–d 进一步界定最小充分底物：仅需 tRNA 3′ 端 10 nt 短链（如 `GCCCGCUCCA`）即可支持 RsCas13 切割并激活 Csx33，且 CCA 切割位点上游 −1 位点无明显碱基偏好。
- **Panel i（LC-MS 直接捕获 CCA 三核苷酸）**：因硅胶柱纯化建库会丢失 3 nt 极短片段，作者改用 HILIC 液相色谱-高分辨 Orbitrap 质谱直接分析 `tRNA^Gly(CCC)` 旁切产物，在靶标 RNA 存在时精准检出与合成 CCA 阳标保留时间（6.33 min）及荷质比完全重合的色谱峰。

![c4p24_strecker_mech3](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech3.webp)

> [!tip] 原理插图导读（图 3/6：RsCas13 旁切特异性与同源体分化）
> 该图梳理了 Two-pot 解耦实验逻辑、单个 tRNA 激活梯度、Waters BEH Z-HILIC + Exploris Orbitrap LC-MS 的 6.33 min / $m/z = 878.1850$ 质谱闭环，以及四款 Cas13 同源体的横向对比。值得注意的是，LwaCas13a、LbuCas13a 与 RfxCas13d 虽均具备强劲的靶标 RNA 切割活性（Extended Data Fig. 3b），却几乎不产生足够激活 Csx33 的 3′-CCA 切割产物（Extended Data Fig. 15），揭示了 Cas13 家族内部鲜为人知的**旁切底物进化专化（collateral specialization）**。

### 4.2 5′-OH 化学末端指纹与细菌免疫第二信使家族横向比较

令人拍案叫绝的转折出现在 Figure 3a：当作者用 T7 RNA 聚合酶体外转录出 3 nt 的 `CCA` RNA 直接加入激酶体系时，竟完全无法激活 Csx33！作者敏锐地意识到化学末端的差异：T7 转录产物带有 **5′-三磷酸（5′-ppp）**，而 Cas13 等金属非依赖性核糖核酸酶通过 2′-OH 亲核攻击磷酸二酯键的催化机理（`[背景补充]`），切割下游产物天然携带 **5′-羟基（5′-OH）** 末端（上游产物带 2′,3′-环磷酸）。

![c4p24_strecker_fig3](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_fig3.png)

### Figure 3 逐 Panel 深度拆解

- **Panel a（T7 转录 5′-ppp-CCA 无效）**：对比 `tRNA^Gly(CCC)` 65–74 位（需 Cas13 切割）、$\Delta\text{CCA}$ 65–71 位与 T7 直接转录的 72–74 位 `5'-ppp-CCA`，仅前者在靶标 RNA 存在时激活 Csx33。
- **Panel b–c（双路径正交酶学改造铁证 5′-OH 门控）**：
  1. **路径 1（脱磷酸路径）**：用 RppH 将 `5'-ppp-CCA` 转为 `5'-p-CCA` 仍无活性；用碱性磷酸酶（CIP）彻底去除所有 5′ 磷酸生成 `5'-OH-CCA-3'-OH` 后，**无需 RsCas13 即可直接强烈激活 Csx33**。
  2. **路径 2（RNase T1 切割与 T4 PNK 逆转路径）**：给 `CCA` 加上 5′ 多聚 G 尾巴（`5'-ppp-G_nCCA`），用特异切在 G 后的 RNase T1 酶切生成 `5'-OH-CCA`，同样强力激活 Csx33；随后若用 T4 多聚核苷酸激酶（T4 PNK）重新补上 5′-磷酸，活性瞬间归零！
- **Panel d（三核苷酸序列与长度严格筛选）**：系统测试突变体显示，Csx33 仅容忍第 1 位或第 3 位的单碱基转换（`UCA`、`CCG` 有效），而所有颠换突变（`ACA`、`CAA`、`CCC`）及中心胞嘧啶 C2 突变（`CUA`）均彻底失活；二核苷酸（`CC`、`CA`）完全无效，四核苷酸（`ACCA`、`UCCA`、`CCCA`，Extended Data Fig. 6c）活性大幅衰减。
- **Panel e–f（固定化 Pull-down + LC-MS 证实直接感应器）**：将 Ni-NTA 固定化的 Csx33 或 Csx34 与 `5'-OH-CCA` 孵育洗涤后做 LC-MS 检测，仅在 **Csx33** 洗脱液中检出强 CCA 峰，Csx34 完全不结合 CCA，证实 **Csx33 本身即是 CCA 线性第二信使的直接受体与激酶效应器**。

![c4p24_strecker_edfig6](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_edfig6.png)

> [!info] Extended Data Figure 6 关键生化补充（化学结构、质谱与金属离子）
> - **Panel a–b**：给出 `5'-OH-CCA-3'-OH` 的完整化学结构式（$\mathrm{C_{28}H_{37}N_{11}O_{18}P_2}$）与 6.33 min 处的高分辨同位素峰簇（主峰实测 $m/z = 878.1850$，理论 $[M+\mathrm{H}]^+ = 878.1866$，误差仅 $-1.8\ \mathrm{ppm}$）。
> - **Panel c–d**：定量证实四核苷酸（ACCA/UCCA/CCCA）激活效率远低于三核苷酸 CCA；且不依赖 Cas13 的 Csx33 激酶反应本身严格依赖 **Mg²⁺**（Mn²⁺ 与 Ca²⁺ 仅有微弱残留活性，Zn²⁺ 完全无活性）。

![c4p24_strecker_mech2](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech2.webp)

> [!tip] 原理插图导读（图 2/6：5′-OH-CCA 化学指纹与细菌免疫信使全景对比）
> 左栏清晰呈现了“5′-ppp → 5′-p → 5′-OH ↔ 5′-p”的双路径酶学闭环及序列/金属离子门控规则；右栏将本研究发现的线性 `5'-OH-CCA` 与原核免疫中另外两大经典第二信使家族——Type III CRISPR 的环状寡腺苷酸（[[环状寡腺苷酸|cOA]]）及 [[CBASS 系统|CBASS]] 的环状二核苷酸（CDN）——进行了七维度横向对比。请重点体会线性信使的“抗噪逻辑”与“周转逻辑”：宿主常规看家 RNase（RNase E/III/PH/D）均产生 5′-p 片段，从而被 Csx33 彻底屏蔽；而线性 CCA 虽不如环状核苷酸耐降解，但细胞内极高丰度的 tRNA 池配合宿主 [[CCA 添加酶|CCA-adding enzyme]] 的持续末端修复，可源源不断地供应信使，同时使信号在感染消除后更易自然回落。

## 5. 磷酸化驱动的变构开关：3.12 Å Cryo-EM 解析 Csx34–DNA 识别机制

> [!tip] 机制直觉类比：带液压锁栓的双钳夹具
> 未磷酸化的 Apo-Csx34 就像一把**双头精密虎钳**，其中一只钳口（HTH1）早已固定在标准角度，但另一只钳口（HTH2）在静息状态下处于歪斜脱扣位置，导致整个虎钳无法咬住双链 DNA 的两个相邻凹槽。当 Csx33 将磷酸基团注入两只钳口之间的枢纽轴（Thr269）时，负电荷如同推入一根楔形液压销，迫使枢纽下方的 7 枚芳香族疏水齿轮（Phe/Tyr 核心）咬合锁紧，瞬间把歪斜的 HTH2 钳口扳正到位，让两只钳口同时卡入 DNA 双向对称的 `GTG` 大沟，实现纳摩尔级高亲和力锁定。

为了揭示 Thr269 磷酸化如何调控 Csx34 功能，作者首先排除了 Csx33–Csx34 直接增强 RsCas13 质粒靶向清除的可能（Extended Data Fig. 7：在针对大观霉素抗性基因转录本的质粒干扰实验中，共表达 Csx33/Csx34 对 RsCas13 干扰效率无显著影响）。基于 Csx34 含预测 HTH 结构域的线索，团队构建了磷酸化模拟突变体 **Csx34 T269E**，依次开展了 SELEX、荧光各向异性、质量光度法与冷冻电镜结构解析。

![c4p24_strecker_fig4](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_fig4.webp)

### Figure 4 逐 Panel 深度拆解

- **Panel a–c（5 轮 SELEX 精准锁定双向对称基序）**：以 24N 随机 dsDNA 文库经 5 轮磁珠筛选与 MiSeq 测序（Extended Data Fig. 8），Csx34 T269E 将单一双向对称基序 `5'-ACACAAAANGTGG-3'`（核心含一对反向对称的 `CAC···GTG` / 互补链 `GTG···CAC`）富集至总读长的 **42.20%**（与阳性对照转录因子 PhoB 的 44.42% 相当），而野生型未磷酸化 Csx34 WT 在第 5 轮仅有 0.029% 的本底读长。
- **Panel d–e（荧光各向异性证实磷酸化门控的序列特异性结合）**：使用 5 nM 5′-FAM 标记的 15-bp dsDNA 滴定（最高 500 nM），Csx34 WT 对基序 DNA 和随机对照 DNA 均几乎不结合（Panel d）；而 Csx34 T269E 仅对基序 DNA 呈现典型 S 型高亲和结合曲线（半饱和浓度约 **15–30 nM**，饱和各向异性 $r \approx 80$），对随机对照 DNA 完全不结合（Panel e）。
- **Panel f（单分子质量光度法验证天然磷酸化产物）**：采用 Refeyn TwoMP 质量光度计在 10 nM 稀释液中检测完整体外 CASK 反应（RsCas13 + tRNA + Csx33 + WT Csx34）与 300-bp DNA 的结合。仅在“基序 DNA + 靶标 RNA”组中出现约 **170–180 kDa** 的大分子蛋白-DNA 复合峰（与纯化 Csx34 T269E–DNA 复合物峰一致，Extended Data Fig. 9），非靶标 RNA 或对照 DNA 组均停留在低分子量未结合峰，完美证实天然磷酸化而非仅仅 T269E 突变即可开启 DNA 结合。
- **Panel g–k（3.12 Å Cryo-EM 原子级双 HTH 识别网络）**：由于 Csx34 T269E–15 bp DNA 复合物总分子量 **< 80 kDa**，远低于常规冷冻电镜解析阈值，作者创造性地采用了仅利用高分辨率信号对齐的 **HR-FAIR** 算法（Extended Data Fig. 10：从 3,462 套电影中拾取 1,793,974 颗粒，经 2D 分类与 3 类 Ab-initio 精选 **73,024 颗粒**，局域精修至 **3.12 Å**，EMReady2 后处理，ModelAngelo + Coot 手工搭建并 Phenix 精修，登录号 **PDB: 12FR / EMD-76409**）。结构出人意料地揭示出 Csx34 拥有**两个 HTH 结构域**：**HTH1（76–171 aa）**与新发现的 **HTH2（348–457 aa）**，二者分别识别 DNA 双向对称基序中的一对 `GTG` 半位点：
  - **HTH1 碱基特异接触（Panel i）**：**Arg141** 与 **Lys129** 伸入大沟，分别与正义链鸟嘌呤 **G10** 和 **G12** 形成碱基特异性氢键；
  - **HTH2 碱基特异接触（Panel j）**：**Phe397** 与 **Arg407** 精准识别反义链鸟嘌呤 **G2′** 和 **G4′**；
  - **磷酸骨架锚定网络（Panel h, k）**：HTH1 的 **Lys106、Thr108、Ser127、Trp134** 以及 HTH2/CTD 的 **Trp376、Lys399、Arg551** 与双链 DNA 磷酸骨架形成密集静电与氢键锚定。
- **Panel l（Thr269/Glu269 变构枢纽特写）**：磷酸化模拟残基 **Glu269** 坐落于桥接 HTH1 与 HTH2 的 $\alpha$-螺旋束上方，直接稳定由 **Phe186、Phe190、Tyr272、Phe285、Phe288、Phe292、Phe294** 组成的 7 残基堆叠芳香疏水核心。

![c4p24_strecker_edfig11](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_edfig11.webp)

> [!info] Extended Data Figure 11 构象对比剖析（AlphaFold 3 Apo 态 vs Cryo-EM 激活态）
> 高置信度 AlphaFold 3 预测的 Apo-Csx34 模型（$\text{pTM} = 0.81$，Panel a–b）与 3.12 Å Cryo-EM 实测复合物叠合显示：**HTH1**（含 K129、R141）及主体骨架在磷酸化前后几乎保持刚性不变（Panel c）；而 **HTH2** 发生了剧烈的局部螺旋重排与位移，直接将 **Phe397** 和 **Arg407** 旋转定位至 DNA 结合朝向（Panel d）。作者特别在 Methods 中提到，目前所有结构预测模型均无法准确预测 Csx34 T269E–DNA 的结合构象，凸显了高分辨实验结构解析的不可替代性。

![c4p24_strecker_mech4](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech4.webp)

> [!tip] 原理插图导读（图 4/6：Csx34 磷酸化变构与 DNA 原子识别网络）
> 左栏直观对比了静息态 Apo-Csx34 与激活态 Csx34 T269E–DNA 的构象跃迁，标明了 Glu269/pThr269 稳定 7 残基芳香疏水核心进而扳正 HTH2 的力学传导路径；右栏将 13 bp 核心碱基对与双 HTH 碱基/骨架接触残基一一对应，并汇总了 SELEX、荧光各向异性、质量光度法与 HR-FAIR Cryo-EM 四大生物物理证据链。

## 6. 正反馈抗噬菌体防御回路与合成生物学 RNA 传感工程化

> [!tip] 机制直觉类比：待机省电与战时涡轮增压
> 持续满负荷运转免疫武器会拖垮细菌自身的生长速率，甚至引发“擦枪走火”误伤自身转录本。CASK 系统相当于给细菌装上了一套**“战时涡轮增压（Turbocharger）自反馈引擎”**：平时 CASK 操纵子处于低功耗待机巡航状态，仅维持少量 RsCas13 哨兵；一旦噬菌体入侵，哨兵识别病毒 RNA 并通过 5′-OH-CCA → Csx33 → pCsx34 级联迅速踩下油门，把整条 CASK 操纵子的表达量瞬间拉升数十倍，从而在几分钟内建立压倒性的抗噬菌体防线，同时可根据感染严重程度动态微调细胞休眠。

### 6.1 顺式元件定位、Csx33 协同共复合与抗 T7 噬菌体防御

将 SELEX 获得的 Csx34 结合基序回搜 *Ruminococcus* sp. AM40-10AC 的 37 kb 基因组片段后，作者在 **CRISPR 阵列与 `csx34` 起始密码子之间**发现了一个高度匹配的天然位点（`GCACAAAATGTGC`，位于 `csx34` 上游约 350–400 bp 处）。

![c4p24_strecker_fig5](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_fig5.png)

### Figure 5 逐 Panel 深度拆解

- **Panel a–c（内源调控区验证与磷酸化依赖性转录激活）**：将 `csx34` 上游 435 bp 的天然 *Ruminococcus* 调控序列克隆至 `luxCDABE` 荧光素酶操纵子上游（*E. coli* 5α 报告体系）。共表达 Csx33 与 **Csx34 T269E** 触发了约 **~20 倍** 的荧光素酶表达上调（$n=12$），而 WT、T269A 以及基序突变对照组均保持在 1× 本底水平。
  - **关键机制细节（Extended Data Fig. 12–13）**：出人意料的是，即使在磷酸化模拟突变体 T269E 存在下，**缺失 Csx33 也会导致转录激活大幅丧失**；双亲和纯化（Ni-NTA + Strep-Tactin）联合 Superose 6 凝胶过滤证实，**Csx33 与 Csx34 T269E 在细胞内形成稳定的异源蛋白复合物**，提示 Csx33 在完成磷酸化催化后仍继续作为转录激活复合物的结构辅因子发挥作用。通过 8 段 39-bp 扫描突变（R1–R8），作者在基序下游 153 bp 处定位到核心 $\sigma^{70}$ 启动子 **P1**（−35: `TTGACT`，−10: `TAAAAT`）；用正交噬菌体 T7 启动子替换 P1 后，T7 RNAP 可使自身本底上升 100 倍，但对 Csx33–Csx34 T269E **完全无响应**，铁证 Csx33–pCsx34 作为 **[[类 I 型转录激活子|Class-I transcriptional activator]]** 专一招募宿主细菌 RNA 聚合酶。
- **Panel d（抗 T7 噬菌体防御显著放大）**：将报告基因替换为抗噬菌体效应器 `LbuCas13`（受同一 435 bp 天然 *Ruminococcus* 调控区驱动），在 *E. coli* Strain C 中进行 T7 噬菌体 5 倍梯度稀释滴斑实验。携带 T7 靶向 crRNA 时，空载对照完全裂解，Csx34 WT 组仅提供微弱的部分保护（高滴度下仍有大量噬菌斑），而 **Csx34 T269E 组几乎完全清除了所有稀释梯度的 T7 噬菌斑**，直观证实 CASK 正反馈通路能将抗噬菌体防御推升数个数量级。
- **Panel e（全 RsCASK 活细胞可编程 RNA 传感）**：利用 P1 弱化启动子压低本底泄漏并放大动态范围的特性（Extended Data Fig. 13e），作者在 *E. coli* 中采用**低诱导条件**共表达完整 RsCASK 三组分（RsCas13 + Csx33 + Csx34）与靶标 RNA，成功规避了 Cas13 旁切细胞毒性（Extended Data Fig. 14b 梯度点板证实菌体存活率无明显下降）。加入靶向 crRNA 后，荧光素酶信号较非靶向对照飙升 **34.5 倍**（$n=6$），且完全依赖 Thr269（T269A 归零，与组成型激活的 T269E 信号持平，Extended Data Fig. 14c）。
- **Panel f（CASK 生理功能全景模型）**：整合了噬菌体 RNA 识别 → 旁切 tRNA 释放 5′-OH-CCA（同步诱导部分细胞休眠）→ Csx33 感应并磷酸化 Csx34 → Csx33–pCsx34 结合 DNA 实施 CASK 操纵子正反馈自调控（及潜在宿主全局防御基因调控），同时指出宿主 CCA 添加酶可能负责持续修复被切 tRNA 尾以维持信使供给。

![c4p24_strecker_edfig14](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_edfig14.png)

> [!info] Extended Data Figure 14 工程化亮点（低毒 RNA 传感与 SoxS 嵌合放大）
> - **Panel a–c**：证实低诱导条件下全 RsCASK 感应外源靶标 RNA 不损害宿主菌株存活率（Panel b），且激活严格依赖 Thr269 磷酸化（Panel c）。
> - **Panel d–e**：将 Csx34 改造为模块化 DNA 招募支架，在其 N/C 端融合大肠杆菌超氧应激转录激活域 **SoxS**（`SoxS–Csx34`），作用于合成启动子 `J23112` 上游 63 bp 处的 Csx34 SELEX 基序，结果将荧光素酶信噪比从 ~20 倍一举放大至 **~150–200 倍**，且仅在 T269E 与完整基序同时存在时触发，充分验证了 Csx34 作为可编程合成生物学支架的通用性。

![c4p24_strecker_mech5](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech5.webp)

> [!tip] 原理插图导读（图 5/6：Class-I 转录激活与抗噬菌体定量对比）
> 左栏拆解了 435 bp 内源调控区的精确距离排布（基序距 P1 启动子上游 153 bp）、Csx33–pCsx34 异源共复合机制及 T7 RNAP 阴性对照；右栏横向定量对比了四个层级的荧光素酶激活倍数（1× → ~20× → 34.5× → ~150–200×）与抗 T7 噬菌体 5 倍梯度滴斑的清除飞跃。

## 7. 批判性评述、演化格局与合成生物学前沿展望

![c4p24_strecker_mech6](../attachments/Zotero/streckerTRNAderivedSecondMessenger/c4p24_strecker_mech6.webp)

> [!tip] 原理插图导读（图 6/6：CRISPR 关联非核酸酶谱系与工程化蓝图）
> 该图将 Strecker 课题组近年来连续开辟的三大“超越核酸切割”的 CRISPR 关联效应模块——**CAST（转座酶）**、**Craspase（蛋白酶）**与 **CASK（蛋白激酶）**——置于同一坐标系下横向比较，并勾勒出基于低诱导 RsCASK 与 `SoxS–Csx34` 嵌合体的合成生物学架构以及待攻克的三大前沿科学问题。

> [!warning] 客观局限性与待解关键科学问题
> 1. **Csx33 感应 5′-OH-CCA 的结构黑箱**：本研究解析了下游 Csx34 T269E–DNA 的 3.12 Å 电镜结构，但尚未解析 **Csx33–5′-OH-CCA** 复合物结构。Csx33 究竟是通过 C-端 TPR 域还是 Kinase 域的变构口袋识别 5′-OH 游离羟基、排斥 5′-p 磷酸基团，并解除激酶自抑制，仍需后续冷冻电镜或晶体学确证。
> 2. **保守伴随蛋白 Csx32（DUF3800）的功能之谜**：4/5 的 CASK 操纵子中均保守编码 `csx32`，但体外实验证实它既不被 Csx33 磷酸化，也不影响基础重组活性。在天然厌氧宿主 *Ruminococcus* 中，Csx32 是否参与 tRNA 保护/修复、CCA 降解限幅或拮抗噬菌体抗防御蛋白，仍是悬而未决的谜题。
> 3. **天然宿主与真核移植的生理瓶颈**：由于缺乏 *Ruminococcus* sp. AM40-10AC 的完整基因组与遗传操作体系，目前的所有转录与噬菌体防御验证均在异源大肠杆菌中完成（且抗 T7 实验使用了 `LbuCas13` 替代 `RsCas13`）。未来向哺乳动物细胞移植时，必须克服 **RsCas13 在 NaCl > 60 mM 下切割活性受抑**的生化限制（哺乳动物胞内生理离子强度约 140–150 mM K⁺/Na⁺，`[背景补充]`），并严格评估胞质 tRNA 3′-CCA 旁切对真核翻译机器的长期毒性，同时探索定向进化 Csx33 底物特异性以实现“转录组特征驱动的内源蛋白磷酸化精准调控”。

## 8. 高阶自测与深度思辨题

### 问题 1（化学逻辑与抗噪机制）
在细菌细胞内，tRNA 代谢和常规 RNA 降解时刻都在发生，为何 Csx33 激酶不会在无噬菌体感染时被日常产生的短链 RNA 碎片误激活？作者用了哪两条正交酶学路径来严格证明这一机制？

> [!success]- 点击展开深度解析
> 1. **抗噪化学指纹**：细菌常规看家及 tRNA 加工核糖核酸酶（如 RNase E、RNase III、RNase PH、RNase D）切割 RNA 产生的下游碎片均带有 **5′-磷酸（5′-p）** 末端；而 RsCas13 的 HEPN 结构域属于金属非依赖性核糖核酸酶，切割产物天然带有 **5′-羟基（5′-OH）** 末端。Csx33 仅感应 `5'-OH-CCA-3'-OH`，对 `5'-p-CCA` 和 `5'-ppp-CCA` 完全不响应，从而以化学末端作为高保真“感染指纹”屏蔽细胞本底噪音。此外，Csx33 还叠加了三核苷酸长度限制与中心胞嘧啶（C2）绝对保守的双重过滤。
> 2. **两条正交酶学验证路径（Fig. 3b–c）**：
>    - **去磷酸化路径**：T7 体外转录的 `5'-ppp-CCA` 无效；经 RppH 焦磷酸水解为 `5'-p-CCA` 仍无效；唯有经碱性磷酸酶（CIP）彻底脱去所有 5′ 磷酸生成 `5'-OH-CCA` 后，即可在无 Cas13 条件下直接激活 Csx33。
>    - **RNase T1 切割 + T4 PNK 逆转路径**：合成 5′ 带多聚 G 尾巴的 `5'-ppp-G_nCCA`，用 RNase T1 在 G 后切割正交生成 `5'-OH-CCA` 可强效激活 Csx33；随后加入 T4 PNK 重新加上 5′-磷酸基团，激酶激活能力立即彻底消失。

### 问题 2（结构生物学与变构力学）
根据 3.12 Å Cryo-EM 结构（PDB: 12FR）与 AlphaFold 3 Apo 态对比，Csx34 的 Thr269 磷酸化究竟是如何把单一化学修饰转化为纳摩尔级序列特异性 DNA 结合的？它为何不需要像许多经典原核响应调节子那样依赖“磷酸化诱导二聚化”来识别双向对称基序？

> [!success]- 点击展开深度解析
> 1. **分子内单链双 HTH 架构**：不同于经典的细菌双组分响应调节子（如 PhoB/OmpR 常以单体含单个 HTH，需磷酸化诱导同源二聚化来识别重复/对称基序，`[背景补充]`），单个 589 aa 的 Csx34 多肽链内部就串联了两个独立的 HTH 结构域——**HTH1（76–171 aa）**与 **HTH2（348–457 aa）**，以单分子形态即可同时钳夹 14 bp 双向对称基序中的一对反向 `GTG` 半位点（HTH1 的 R141/K129 结合正义链 G10/G12；HTH2 的 F397/R407 结合反义链 G2′/G4′）。
> 2. **疏水核心桥接驱动的非对称变构**：Thr269（结构中为模拟突变体 Glu269）位于连接 HTH1 与 HTH2 的 $\alpha$-螺旋束上方。磷酸化引入的负电基团稳定了由 **Phe186、Phe190、Tyr272、Phe285、Phe288、Phe292、Phe294** 构成的 7 残基堆叠芳香疏水核心。结构叠合表明，**HTH1 在 Apo 与 DNA 结合态之间几乎刚性不动**，而 **HTH2 发生显著构象重排**，将 DNA 识别残基 **Phe397 与 Arg407** 精准旋入大沟与 G2′/G4′ 形成特异相互作用，从而完成从“单点弱接触无法稳定结合”到“双齿高亲和钳夹（~15–30 nM）”的开关跃迁。

### 问题 3（系统生物学与工程化设计权衡）
在大肠杆菌中重构全 RsCASK 活细胞 RNA 传感器时，作者是如何解决“RsCas13 旁切细胞毒性”与“高信噪比转录输出”之间固有矛盾的？如果未来要将 CASK 改造为哺乳动物细胞内的精准 RNA 传感磷酸化回路，你认为必须跨越哪三道核心工程瓶颈？

> [!success]- 点击展开深度解析
> 1. **本研究解决毒性与信噪比矛盾的三重组合策略**：
>    - **低诱导限流**：在低诱导剂浓度下表达 RsCas13/Csx33/Csx34，仅需微量靶标依赖的 `5'-OH-CCA` 即可经 Csx33 催化级联放大，远低于引发致死性全局翻译停滞的 Cas13 旁切阈值（Extended Data Fig. 14b 证实细胞活力无损）；
>    - **启动子弱化压低本底**：利用 P1 启动子 −35/−10 元件突变大幅降低基础泄漏表达，而 Csx33–pCsx34 能够高效补偿弱启动子，将动态激活倍数推升至 34.5 倍（全系统）乃至 ~60–80 倍（T269E）；
>    - **模块化效应域融合**：将 Csx34 与异源转录激活域 **SoxS** 融合并配对合成启动子 `J23112`，使信噪比进一步跃升至 ~150–200 倍。
> 2. **向哺乳动物细胞移植的三大工程瓶颈**：
>    - **生理耐盐性改造**：野生型 RsCas13 在 NaCl > 60 mM 时切割活性即明显下降，需通过定向进化或同源挖掘获得在真核胞内生理离子强度（~150 mM）下仍高效旁切 tRNA 3′-CCA 尾的变体；
>    - **真核 tRNA 安全性与核质定位**：需控制 tRNA 3′-CCA 尾切割在极低瞬时阈值内，避免诱发哺乳动物细胞整合应激反应（ISR）或凋亡；
>    - **下游转录/磷酸化接口重构**：Csx33–pCsx34 仅招募细菌 $\sigma^{70}$-RNAP，在真核细胞中必须将 pCsx34 融合真核激活域（如 VP64/VPR/p65-HSF1）构建磷酸化门控的合成转录因子，或定向改造 Csx33 激酶的底物口袋使其直接磷酸化特定真核信号蛋白。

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
