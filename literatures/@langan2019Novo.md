---
title: "De novo design of bioactive protein switches"
tags:
  - Literature/ProteinDesign
authors:
  - "Robert A Langan"
  - "Scott E Boyken"
  - "Andrew H Ng"
  - "Jennifer A Samson"
  - "Galen Dods"
  - "Alexandra M Westbrook"
  - "Taylor H Nguyen"
  - "Marc J Lajoie"
  - "Zibo Chen"
  - "Stephanie Berger"
  - "Vikram Khipple Mulligan"
  - "John E Dueber"
  - "Walter R P Novak"
  - "Hana El-Samad"
  - "David Baker"
journal: "Nature"
year: 2019
published: 2019-07-24
doi: "10.1038/s41586-019-1432-8"
status: "精读完成"
related:
  - "[[@guo2025Deep]]"
  - "[[@bale2016Accurate]]"
  - "[[@kortemme2024Novo]]"
  - "[[@huettemann2026Programming]]"
collections:
  - "从头蛋白设计/6. 五大核心功能应用赛道（2023–2026 前沿）/6.4 动态构象与可编程开关"
citekey: langan2019Novo
zotero-key: U763QLJL
zotero_uri: zotero://select/library/items/U763QLJL
---

# De novo design of bioactive protein switches

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/U763QLJL)
> - **PDF 附件**：[s41586-019-1432-8.pdf](file:///C:/Users/yang/Zotero/storage/NPMB5A5M/s41586-019-1432-8.pdf)
> - **Citekey**：`@langan2019Novo`
> - **发表期刊与年份**：*Nature* 572, 205–209 (2019-07-24；纸质刊期 2019-08-08)；DOI `10.1038/s41586-019-1432-8`

---

> [!abstract] 文献核心速览（TL;DR）
> 长期以来，从头蛋白质设计（*de novo* protein design）遵循“全局最低自由能漏斗”原则，致力于打造极致稳定的**静态**蛋白质结构；而生命活动中至关重要的**构象开关与别构调控**，要求同一序列在多个自由能相近的构象态之间可逆切换，一直是该领域的圣杯级难题。
>
> **Langan、Boyken、Ng 等（David Baker 与 Hana El-Samad 团队，*Nature* 2019）**首次实现了模块化、可调谐、正交的从头设计生物活性蛋白开关系统——**LOCKR（Latching Orthogonal Cage–Key pRoteins，门栓式正交笼-钥蛋白）**。研究团队将一个由埋藏氢键网络（buried H-bond networks）介导的从头设计同源三聚体螺旋发夹（`5L6HC3_1`）环化为单体五螺旋“**笼子（Cage）**”与第六根末端“**门栓（Latch）**”螺旋。通过**定点弱化门栓亲和力（`V223S/I238S`）+ 延长螺旋界面（+18 aa）+ 截短门栓制造“立足点（Toehold，9–12 aa）”**，系统在关闭态严密隐藏嫁接在门栓上的功能短肽，而在反式（*in trans*）加入更高亲和力的“**钥匙（Key）**”多肽后，钥匙通过竞争性结合置换门栓、释放功能短肽。团队在同一通用骨架上模块化实现了 **Bim–Bcl2 结合（体外 >40 倍激活，三套正交系统 a/b/c）**、**cODC 蛋白酶体降解（酵母半衰期约 24 min、两套胞内正交系统 a/c、调控 synTF 与 dCas9–VP64 转录、HEK293T 哺乳动物细胞 11 倍降幅）**以及 **NES 核输出定位调控（调控 synTF 出核使报告基因下降 33%）**，将 DNA 链置换（toehold strand displacement）级别的可编程性首次引入蛋白质世界。

## 1. 研究背景与核心科学问题

### 1.1 从“静态最优”到“多态平衡”的范式跃迁
在 LOCKR 之前，从头蛋白设计已经能够精准构造各种超稳定折叠（如参数化螺旋束、重复蛋白、荧光激活 $\beta$-桶等），其底层物理逻辑是**最大化目标折叠态与所有其他构象态之间的自由能隙（$\Delta G_{\text{gap}}$）**，使蛋白近乎 100% 锁定在单一基态。

然而，设计可切换的**构象开关（conformational switch）**面临截然相反的物理约束：
1. **多态低能性**：至少两个功能不同的构象态（关闭态 OFF 与开放态 ON）都必须相对于去折叠态具有足够低的自由能，防止蛋白聚集或降解。
2. **微小的态间能隙**：OFF 态与 ON 态之间的自由能差必须足够小且精确可控，使得一个外源输入信号（如配体或多肽）的结合自由能足以翻转系统的平衡分布。
3. **高信噪比与可编程性**：天然界虽有 N-WASP、Bak/Bax 等自抑制（autoinhibition）开关，但改造天然蛋白受限于其进化历史与固有配体，难以像工程元件一样独立调节开关阈值、动态范围和正交性。

### 1.2 两条核心工程直觉（Design Principles）
面对传统远端别构（distant allostery，通过长程构象波传递能量）极难定量编程的困境，作者提出了两条极其聪明的架构直觉：
- **直觉一：同位竞争（Same-Site Competition）优于远端别构**。让分子内相互作用（Cage–Latch）与分子间相互作用（Cage–Key）竞争**同一个结合界面**。由于竞争双方的残基级接触高度相似甚至相同，两个状态之间的自由能差（$\Delta \Delta G$）变得极易定量预测和精细调节，彻底绕开了复杂的长程构象偶联难题。
- **直觉二：刚性预组织骨架（Static Pre-organized Cage）+ 埋藏氢键网络（Buried H-Bond Networks）**。相比结合时才折叠的固有无序蛋白，一个高度刚性、预组织出完整结合槽的五螺旋笼子不仅抗非特异性脱靶结合，而且 $\alpha$-螺旋界面主要由**侧链-侧链相互作用**主导（比 $\beta$-折叠的主链氢键更容易定向调谐亲和力）。进一步在界面中嵌入**埋藏氢键网络**，就像 DNA 碱基互补配对一样，只要微调氢键供体/受体的空间排布即可构建互不串扰的**正交开关组**。

```mermaid
flowchart LR
    A["传统从头设计: 单一全局最低能态"] -->|"挑战: 需设计能量相近的多构象态"| B["LOCKR 核心策略: 同位竞争 + 刚性预组织笼"]
    B --> C["骨架改造: 5L6HC3_1 同源三聚体环化为单体"]
    C --> D["热力学调谐: V223S/I238S + 螺旋延长 + Toehold 截短"]
    D --> E["正交特异性: Rosetta 设计埋藏氢键网络 (Switch a/b/c)"]
    E --> F["模块化功能移植: Bim / cODC Degron / NES"]
```

## 2. 核心原理：LOCKR 的热力学与结构设计深度解析

### 2.1 四态耦合热力学模型与自由能平衡
先建立物理直觉：把 **Switch（笼子 Cage + 门栓 Latch）** 想象成一个带磁吸暗扣的保险箱，功能短肽（橙色）被藏在暗扣内侧。门栓靠“磁力”（分子内亲和力）贴在笼子上，但因为热涨落，暗扣偶尔会短暂弹开一小会儿（平衡常数 $K_{\text{open}}$）。
- 如果不加钥匙（Key），门栓绝大多数时间紧贴笼子，靶蛋白（Target）抓不到藏在里面的功能短肽；
- 如果加入一根磁力更强、且多出一截“抓手”（Toehold）的外部磁条——**钥匙（Key）**，它就会趁门栓松动或直接通过抓手把笼子界面占领（结合常数 $K_{\text{CK}}$），把门栓彻底挤到外面，此时功能短肽完全暴露，立即与靶蛋白结合（结合常数 $K_{\text{LT}}$）。

整个系统由三个核心微平衡常数构成的**四态热力学循环**（见 Fig. 1a）严格支配：
1. **门栓分子内解离平衡（无量纲）**：
   $$K_{\text{open}} = \frac{[\text{Switch}_{\text{open}}]}{[\text{Switch}_{\text{closed}}]} = \exp\left(-\frac{\Delta G_{\text{open}}}{RT}\right)$$
   其中 $\Delta G_{\text{open}} = G_{\text{open}} - G_{\text{closed}} > 0$ 代表强行掰开门栓所需付出的自由能代价。
2. **笼子-钥匙分子间结合平衡**：
   $$K_{\text{CK}} = \frac{[\text{Switch}_{\text{open}}][\text{Key}]}{[\text{Switch}_{\text{open}}\cdot\text{Key}]} \quad (\text{或以结合常数表示为 } K_{a,\text{CK}} = K_{\text{CK}}^{-1})$$
3. **门栓-靶蛋白分子间结合平衡**：
   $$K_{\text{LT}} = \frac{[\text{Switch}_{\text{open}}][\text{Target}]}{[\text{Switch}_{\text{open}}\cdot\text{Target}]}$$

`[背景补充]` 根据上述四态耦合平衡（假设 Key 结合 Cage 与 Target 结合开放态 Latch 相互独立，即形成三元复合物 $\text{Switch}_{\text{open}}\cdot\text{Key}\cdot\text{Target}$），在稳态下处于“开放且可结合态”的比例被 Key 的浓度放大了 $(1 + [\text{Key}]/K_{\text{CK}})$ 倍，从而导出表观门栓-靶蛋白解离常数：
$$K_{\text{LT}}^{\text{app}}([\text{Key}]) = K_{\text{LT}} \left(1 + \frac{1}{K_{\text{open}}\left(1 + \frac{[\text{Key}]}{K_{\text{CK}}}\right)}\right)$$
从热力学自由能角度看，钥匙成功撬开门栓的净驱动力判据为：
$$\Delta G_{\text{net}} = \Delta G_{\text{open}} + \Delta G_{\text{CK}}^{\text{eff}} = \Delta G_{\text{open}} + \Delta G_{\text{CK}}^{\circ} + RT\ln\frac{1}{[\text{Key}]} < 0$$
同时，该循环必然满足**热力学互易性（thermodynamic reciprocity）**：不仅 Key 的存在会促进 Target 结合，**Target 的存在也会反向拉动平衡走向开放态，从而增强 Switch 对 Key 的表观亲和力**（这一预言在 Extended Data Fig. 4c 中被 BLI 实验完美证实：加入 500 nM Bcl2 后，BimLOCKR$_a$ 与固定化 Key$_a$ 的结合信号显著跃升）。

![LOCKR 笼-栓-钥热力学开关机制原理图](../attachments/Zotero/langan2019Novo/mech1_cage_latch_key_thermodynamics.webp)

> [!tip] 原理插图导读：LOCKR“笼-栓-钥”热力学开关机制
> 本图完整呈现了 LOCKR 从关闭态（OFF）到激活态（ON）的构象切换与能量景观：
> - **左侧（Closed State / OFF）**：静态五螺旋笼子（青色）与第六根门栓螺旋（深蓝）通过埋藏氢键网络（虚线）和短环相连，将橙色功能短肽（Bim / cODC / NES）的结合界面面朝内侧严密锁死，黄色靶蛋白因空间位阻无法接近。
> - **右侧（Activated State / ON）**：反式加入的绿色钥匙螺旋利用互补的埋藏氢键网络与 9–12 aa 暴露的 **Toehold（立足点）**，以更高的结合自由能（$K_{\text{CK}}$）竞争性占领笼子界面，将门栓置换弹出，功能短肽完全暴露并捕获靶蛋白（$K_{\text{LT}}$）。
> - **底部能量景观**：清晰展示了“先付出 $\Delta G_{\text{open}} > 0$ 的解离代价，再由更负的钥匙结合能 $\Delta G_{\text{CK}}$ 补偿并实现 $\Delta G_{\text{open}} + \Delta G_{\text{CK}} < 0$ 净驱动”的自由能权衡，最终与靶蛋白结合进一步拉低体系自由能。

### 2.2 “金发姑娘热力学窗口（Goldilocks Window）”与门栓粘附力精调
为什么不能直接把原来的第六根螺旋原封不动拿来做门栓和钥匙？
作者在 Fig. 1f 中给出了极具教学价值的对照实验：**原始六螺旋单体（Monomer）根本无法结合游离的 Key–GFP，而切掉第六根螺旋的五螺旋截短体（Truncation）则强烈结合 Key–GFP**。

背后的物理本质是**分子内相互作用的熵优势（effective molarity, $C_{\text{eff}}$）** `[背景补充]`：当门栓和钥匙的结合界面完全相同时，门栓被共价环拴在笼子旁边，局部有效浓度极高（平动与转动熵损失远小于游离分子），因此分子内结合永远完胜分子间结合，开关被“焊死”在关闭态。

为了把开关精准推入既不泄漏、又能被钥匙高效打开的**金发姑娘热力学窗口（Goldilocks Window）**，研究团队组合使用了三大结构微调杠杆：
1. **界面去稳定化点突变（Destabilizing Mutations）**：在原始六螺旋单体第六根螺旋（门栓）的疏水核心界面上扫描单/双突变（Extended Data Fig. 2，筛选了 `I220S`、`V223S`、`A234S`、`A234V`、`I238S`、`A241S`、`A241V`、`V223S/I238S`、`V223S/A241S`），最终锁定双丝氨酸突变 **`V223S/I238S`**。这两个极性丝氨酸既降低了门栓的 $\alpha$-螺旋倾向性（helical propensity），又增加了门栓埋入疏水界面时的去溶剂化代价（desolvation cost），将整体折叠稳定性从单体的 $\Delta G_{\text{Monomer}} = 13.4\text{ kcal/mol}$ 精准拉低至 $\Delta G_{\text{LOCKR}} = 7.8\text{ kcal/mol}$（接近五螺旋截短体的 $8.8\text{ kcal/mol}$，Extended Data Fig. 1b），同时 SAXS 证明在无钥匙时门栓依然保持闭合构象（$\chi = 1.4846$）。
2. **螺旋参数化延长（Helix Extension）**：当把异源功能短肽（如 Bim）嫁接到门栓上时，初始版本（`aBcl2`、`pBim`）关闭不严导致高本底泄漏。团队利用参数化螺旋束的模块化特性，将笼子、门栓和钥匙同时延长 **5、9 或 18 个氨基酸**（Extended Data Fig. 3d），大幅扩增了疏水与氢键接触面积，把无钥匙本底压到近乎为零（降低 $K_{\text{open}}$）。
3. **门栓截短制造“立足点（Toehold）”**：延长 18 aa 后的完整 BimSwitch（`BimLOCKR_e18`）虽然本底为零，但关得太死导致钥匙也打不开（Fig. 2a 左）。此时将**门栓末端截短 9 aa（BimLOCKR 为 `e18t9`）或 12 aa（degronLOCKR 酵母版为 `t12`）或 8 aa（HEK293T 不对称版为 `Asym t8`）**，而保持钥匙为全长！这样笼子上就裸露出一段专门留给钥匙率先结合的空位——**Toehold**。钥匙比门栓埋藏了更多的表面积，因此能够像 DNA 链置换（toehold-mediated strand displacement）一样以绝对热力学优势掀翻门栓，将 BimLOCKR 激活倍数一举推高至 **>40 倍**（Fig. 2a 右、2b）。

![门栓粘附力金发姑娘热力学窗口原理图](../attachments/Zotero/langan2019Novo/mech2_goldilocks_tuning_window.webp)

> [!tip] 原理插图导读：门栓粘附力的“金发姑娘热力学窗口”
> 本图将 Fig. 1b 的数值模拟与结构工程手段一一对应：
> - **左侧（Too Weak / 高 $K_{\text{open}}$，如 $0.1$ 或 $10^{-3}$）**：门栓粘附太松（如 `BimLOCKR_e18t15` 或野生型含 Pro 的 cODC 截短过长），无钥匙时门栓自发弹开，功能肽严重泄漏，剂量-响应曲线在高位拉平（High Background），折叠激活倍数趋近于 1。
> - **中间（Optimal Goldilocks Window，$K_{\text{open}} \approx 10^{-7}\text{–}10^{-5}$）**：通过 `V223S/I238S` 弱化突变、+18 aa 界面延长与 9–12 aa Toehold 截短的协同平衡，实现无钥匙时严密关闭、加钥匙后陡峭 S 型跃迁（高达 >40 倍激活）。注意：最优 $K_{\text{open}}$ 并非固定值，而是**随靶蛋白亲和力 $K_{\text{LT}}$ 动态平移**（靶蛋白结合越紧，如 Bcl2 $K_d = 0.17\text{ nM}$，所需 $K_{\text{open}}$ 就必须越小，即关得越紧以防靶蛋白把门栓硬拽出来）。
> - **右侧（Too Tight / 低 $K_{\text{open}}$，如 $10^{-9}$）**：无 Toehold 且界面相同（如原始 `Monomer` 或 `BimLOCKR_e18`），分子内熵优势锁死闭合态，即使高浓度钥匙也无法撬动（No Activation）。

### 2.3 模块化功能短肽嫁接与正交氢键网络设计
LOCKR 最具革命性的工程价值在于其**“通用底盘 + 可插拔弹头”**的模块化架构：
- **功能短肽的螺旋相位嫁接（Helical Register Threading）**：作者将不同的功能短肽以 $\alpha$-螺旋构象穿线（threading）到第六根门栓螺旋的不同相位（register）上，优化原则极为明确——**将参与靶标识别的关键疏水残基（或催化/降解必需残基，如 cODC 的关键半胱氨酸 Cys、NES 的疏水亮氨酸/异亮氨酸簇、Bim 的 BH3 结合面）全部朝向笼子内侧埋藏，而将极性残基暴露于溶剂表面**（Extended Data Fig. 3c, 5b, 10b）。同时，为了避免破坏门栓自身的 $\alpha$-螺旋二级结构（否则会导致关不严），在嫁接 cODC 降解信号时专门**删除了破坏螺旋的脯氨酸（Pro → Ile，即 `noPro` 变体）**（Extended Data Fig. 5a, b）。
- **正交开关组构建（Orthogonal Switch–Key Pairs）**：利用 Rosetta 在笼子-门栓/钥匙界面从头重新设计**互不兼容的埋藏氢键网络**，成功构建出 `LOCKRa`、`LOCKRb`、`LOCKRc` 三套骨架。在体外 `BimLOCKRa/b/c` 实现完美的三元正交（直至 $5\ \mu\text{M}$ 钥匙浓度下几乎无串扰，Fig. 2e）；在酵母胞内，`degronLOCKRa` 与 `degronLOCKRc` 实现双通道正交降解（Fig. 3d，Extended Data Fig. 7）。

![LOCKR 模块化功能肽移植平台原理图](../attachments/Zotero/langan2019Novo/mech3_modular_plug_and_play.webp)

> [!tip] 原理插图导读：通用 LOCKR 骨架上的模块化可插拔移植策略
> 本图总结了本文三大跨尺度生物学功能的模块化落地：
> - **左侧通用底盘**：同一套五螺旋笼子 + 门栓框架，通过替换界面埋藏氢键网络衍生出正交的 Switch a/b/c。
> - **Card 1（BimLOCKR，体外蛋白互作）**：嫁接 20 aa 的 Bim BH3 肽（`EIWIAQELRRIGDEFNAYYA`），钥匙解笼后结合抗凋亡蛋白 Bcl2，激活倍数 >40×，且可通过改变钥匙长度（40/45/58 aa）精准调节 $\text{EC}_{50}$。
> - **Card 2（degronLOCKR，胞内蛋白降解）**：嫁接去脯氨酸的 cODC 降解信号（`L-MSCAQES`），钥匙解笼后被 26S 蛋白酶体以泛素非依赖途径降解（酵母半衰期 $t_{1/2} \approx 24\text{ min}$），直接调控 YFP/RFP、人工转录因子 synTF 与 CRISPRa 工具 dCas9–VP64，并在重构不对称笼子（`Asym t8`）后于人类 HEK293T 细胞中实现 **11 倍**荧光下调。
> - **Card 3（nesLOCKR，亚细胞定位控制）**：嫁接 11 aa 的 PKI 型核输出信号（`LALKLAGLDIN`），钥匙解笼后招募输出蛋白 CRM1 将 NLS–YFP 或 synTF 从细胞核泵出至胞质，实现非破坏性的转录活性调控。

## 3. 全文图表索引与逐图逐 Panel 深度解剖

### 3.1 全文图表总索引（Main Figures + Extended Data Figures）

| 图表编号 | 标题 / 主题 | 核心内容与关键定量结果 |
| :--- | :--- | :--- |
| **Fig. 1** | Design of the LOCKR system | 四态热力学模型与 $K_{\text{open}}$ 数值解；`5L6HC3_1` 三聚体→单体→五螺旋截短→LOCKR（`V223S/I238S`）改造；GdmCl 变性、SAXS Kratky 图与 Key–GFP pull-down 验证 |
| **Fig. 2** | BimLOCKR design and activation | `BimLOCKR_e18` vs `e18t9`（>40× 激活）；BLI 动力学滴定；钥匙长度（40/45/58 aa）调控 $\text{EC}_{50}$（无激活 / $230 \pm 58\text{ nM}$ / $27.0 \pm 2.8\text{ nM}$）；a/b/c 三套正交开关（40× / 22× / 8×） |
| **Fig. 3** | Testing functionality of degronLOCKR in live cells | 酵母双诱导系统（E2/Pg）；全长（55 aa）vs 截短（43 aa）钥匙胞内滴定；自动流式测得激活半衰期 **24 min**（约 3 h 达新稳态）；`degronSwitcha/c` 胞内正交降解；HEK293T 不对称开关 **11×** 降幅 |
| **Fig. 4** | Controlling gene expression using degronLOCKR in yeast | 融合 `synTF–RFP–degronSwitcha`（RFP 降 **61%**，下游 YFP 降 **82%**）与 `dCas9–VP64–RFP–degronSwitcha`（RFP 降 **78%**，下游 YFP 降 **41%**） |
| **Fig. 5** | Controlling protein localization using nesLOCKR in yeast | 荧光显微镜展示 `NLS–YFP–nesSwitcha` 与核标记 `HTA2–RFP` 分离出核；调控 `synTF–RFP–nesSwitcha` 出核使下游 YFP 下降 **33%** |
| **Extended Data Fig. 1** | Biophysical data from LOCKR design | Superdex 75 SEC 单体峰；CD 变温（25–95°C 仍保持螺旋）；GdmCl 拟合 $\Delta G_{\text{folding}}$（Monomer **13.4**、Truncation **8.8**、LOCKR **7.8 kcal/mol**）；SAXS FoXS 拟合（$\chi = 1.50 / 1.12 / 1.48$） |
| **Extended Data Fig. 2** | GFP pulldown assay finds mutations for LOCKR | 9 个门栓单/双点突变筛选：`V223S/I238S` 结合 Key–GFP 信号达 ~2.7 RFU，与五螺旋正对照持平 |
| **Extended Data Fig. 3** | Caging Bim-related sequences | 三代序列（`aBcl2`、`pBim`、`Bim`）；好/坏相位嫁接结构对比；16 种延伸/截短/突变变体 BLI 调谐筛选（确定 `BimLOCKR_e18t9` 为最优） |
| **Extended Data Fig. 4** | Validation of model | BLI 测 Bim–Bak $K_d = 4.2 \pm 2.0\ \mu\text{M}$；同源靶标 Bcl2 ($0.17\text{ nM}$) / BclB ($20\text{ nM}$) / Bak ($4.2\ \mu\text{M}$) 梯级响应；500 nM Bcl2 反向增强 Key 结合，验证热力学循环互易性 |
| **Extended Data Fig. 5** | Caging cODC sequences | 三种 cODC 变体（`LPMSCAQES` / `L-MSCAQES` / `----CA---`）；Cys 埋藏模型；空开关与 BimSwitch 阴性对照；`noPro` 截短长度（t9/t12/t16）优化确认 `t12` 动态范围最大 |
| **Extended Data Fig. 6** | YFP and BFP expression | 对应 Fig. 3b 的 E2 (0–50 nM) × Pg (0–200 nM) 二维荧光热图；证明 Key–BFP 水平不依赖 Switch 浓度，**钥匙不随开关共降解（可催化/循环复用）** |
| **Extended Data Fig. 7** | degronLOCKR a–d orthogonality | `SwitchA/B/C` × `KeyA/B/C` 酵母降解百分比矩阵：KeyA→SwitchA (**75%**)、KeyC→SwitchC (**40%**)，互串扰 ≤0%；SwitchB 未激活（4%） |
| **Extended Data Fig. 8** | Comparison of variants of degronSwitch in HEK293T cells | 对称笼子（`Sym t12`: 1.8×、`Sym t9`: 1.7×）vs 不对称笼子（**`Asym t8`: 11×**、`Asym t5`: 6×）流式直方图与均值对比 |
| **Extended Data Fig. 9** | YFP and RFP expression for synTF and dCas9–VP64 | 对应 Fig. 4 的 E2 (0–125 nM) × Pg (0–100 nM) 二维荧光热图（标注 31.25 nM E2 切片） |
| **Extended Data Fig. 10** | Design and characterization of nesLOCKR | NES 序列 `LALKLAGLDIN` 与疏水残基埋藏模型；胞质无 NLS 与 Key 带 NLS 对照显微镜图（观察到 Key 与 Switch 共定位的胞质荧光斑点 punctae）；synTF 二维热图 |

### 3.2 Fig. 1 逐 Panel 解剖：LOCKR 热力学框架与核心骨架诞生

![Fig. 1 | Design of the LOCKR system](../attachments/Zotero/langan2019Novo/fig1_lockr_design.webp)

- **Panel a（四态热力学平衡示意图）**：青色笼子（Cage）+ 深蓝门栓（Latch，含橙色功能肽）在闭合态与开放态之间以 $K_{\text{open}}$ 平衡；开放态可分别结合绿色钥匙（$K_{\text{CK}}$）与黄色靶蛋白（$K_{\text{LT}}$），最终形成三元复合物。
- **Panel b（数值模拟：金发姑娘窗口）**：固定 $K_{\text{CK}} = 1\text{ nM}$，比较高亲和力靶标（左，$K_{\text{LT}} = 1\text{ nM}$）与中等亲和力靶标（右，$K_{\text{LT}} = 50\text{ nM}$）在不同 $K_{\text{open}}$（红 $0.1$、橙 $10^{-3}$、绿 $10^{-5}$、蓝 $10^{-7}$、紫 $10^{-9}$）下靶标结合分数随 $[\text{Key}]$ 的变化。核心洞见：**最优 $K_{\text{open}}$ 随 $K_{\text{LT}}$ 变化**——当 $K_{\text{LT}} = 1\text{ nM}$ 时蓝线（$10^{-7}$）最优，而 $K_{\text{LT}} = 50\text{ nM}$ 时绿线（$10^{-5}$）最优。
- **Panel c（骨架拓扑演化）**：从先前设计的埋藏氢键网络同源三聚体 `5L6HC3_1`（三对 $\alpha$-螺旋发夹）出发，通过设计短无规环（loop closure）连成单链六螺旋单体（Monomer）；删除第六根螺旋得到五螺旋截短体（Truncation，留出反式结合槽）；在六螺旋单体门栓上引入 `V223S/I238S` 双突变得到可被钥匙置换的 LOCKR 开关。
- **Panel d（GdmCl 化学变性曲线，CD 222 nm）**：单体（青）、截短体（红）和 LOCKR（绿）均能耐受高达 **5 M 盐酸胍**（远超起始三聚体深蓝曲线的 ~2 M 变性中点），展现出从头设计蛋白的超高热力学稳定性。LOCKR 的变性中点向左偏移至与五螺旋截短体几乎重合，结合 Extended Data Fig. 1b 的线性外推（$\Delta G_{\text{Monomer}} = 13.4$ vs $\Delta G_{\text{LOCKR}} = 7.8\text{ kcal/mol}$），定量证实 `V223S/I238S` 成功削弱了门栓的结合能（约 $5.6\text{ kcal/mol}$）。
- **Panel e（SAXS Kratky 曲线）**：单体与 LOCKR 的溶液小角 X 射线散射曲线几乎完全重叠（FoXS 拟合 $\chi = 1.50$ 与 $1.48$），证明在无钥匙时 LOCKR 门栓并未松散漂浮，而是紧密折叠在笼子表面；五螺旋截短体因缺失一根螺旋偏离最大。
- **Panel f（Key–GFP 镍板 Pull-Down 实验）**：将带 6×His 标签的开关固定在镍板上加入 Key–GFP 裂解液。原始 Monomer 几乎不结合 Key（~0.2 RFU），而引入 `V223S/I238S` 的 LOCKR 结合强度（~2.7 RFU）与完全敞口的五螺旋 Truncation 几乎完全一致（$n = 3$ 技术重复）。

### 3.3 Fig. 2 逐 Panel 解剖：BimLOCKR 的体外精细调谐与正交验证

![Fig. 2 | BimLOCKR design and activation](../attachments/Zotero/langan2019Novo/fig2_bimlockr.webp)

- **Panel a（Toehold 截短的关键突破）**：利用生物膜干涉（BLI）检测 250 nM BimSwitch 与传感头固定化 Bcl2 的结合（$\pm 5\ \mu\text{M}$ Key）。左侧延长 18 aa 但未截短的 `BimLOCKR_e18` 无论加不加钥匙均无结合（关得太死）；右侧将门栓截短 9 aa（`BimLOCKR_e18t9`）引入 Toehold 后，无钥匙本底依然近零，加钥匙后 Bcl2 结合信号飙升超过 **40 倍**。
- **Panel b（BLI 实时结合-解离动力学）**：250 nM `BimSwitcha` 在 $3\ \mu\text{M}$ 起始、连续 3 倍梯度稀释的钥匙（紫→蓝→青→绿→黄→橙）及无钥匙对照（红）下的 Bcl2 结合曲线（0–500 s 结合，500–1750 s 解离），呈现干净的剂量依赖性。
- **Panel c（通过钥匙长度编程激活阈值 $\text{EC}_{50}$）**：将不同长度钥匙的 BLI 平衡响应 $R_{\text{eq}}$ 对 $[\text{Key}]$ 作图：
  - **40 aa 短钥匙**（浅绿）：完全无法激活；
  - **45 aa 中等钥匙**（中绿）：$\text{EC}_{50} = 230 \pm 58\text{ nM}$；
  - **58 aa 全长钥匙**（深绿）：$\text{EC}_{50} = 27.0 \pm 2.8\text{ nM}$（亲和力提升近 10 倍）。
  这证明仅需修剪钥匙长度改变 $K_{\text{CK}}$，即可在数量级跨度内连续设定开关的触发浓度。
- **Panel d（三套正交 BimLOCKR 剂量-响应曲线）**：通过 Rosetta 重构埋藏氢键网络得到 `BimSwitcha`（深蓝，>40× 激活）、`BimSwitchb`（中蓝，**22×** 激活）和 `BimSwitchc`（浅蓝，**8×** 激活），均能被各自同源钥匙高效激活。
- **Panel e（3×3 正交热图矩阵）**：在 250 nM Switch + $5\ \mu\text{M}$ Key 的严苛高浓度条件下，仅对角线（a–a、b–b、c–c）呈现强 Bcl2 结合，非对角线串扰几乎为零，充分验证了埋藏氢键网络赋予的 DNA 级正交特异性。

### 3.4 Fig. 3 逐 Panel 解剖：degronLOCKR 在酵母与哺乳动物活细胞中的定量表征

![Fig. 3 | Testing functionality of degronLOCKR in live cells](../attachments/Zotero/langan2019Novo/fig3_degronlockr.webp)

- **Panel a（酵母双诱导基因线路）**：在酿酒酵母（*S. cerevisiae* BY4741）中，雌二醇（Oestradiol）经 `pGAL1` 诱导 `YFP–degronSwitcha` 表达，孕酮（Progesterone）经 `pZ3` 独立诱导 `Keya–BFP` 表达；Key 结合后暴露去脯氨酸的 cODC 降解信号（`L-MSCAQES`），介导整个开关-货物融合蛋白被蛋白酶体降解，而 Key–BFP 不受影响。
- **Panel b（全长 vs 截短钥匙的胞内剂量响应）**：固定 50 nM 雌二醇、滴定孕酮浓度。全长钥匙（55 aa，实线）与截短钥匙（43 aa，虚线）达到相似的最大降解动态范围，但截短钥匙需要更高浓度的孕酮（即更高 Key 浓度）才能触发同等降解——说明体外建立的四态热力学模型（Fig. 1a）在复杂活细胞环境中依然严格成立！结合 Extended Data Fig. 6b，Key–BFP 荧光完全不随 Switch 浓度变化，说明 **Key 不会被共降解**。
- **Panel c（自动流式连续培养动力学）**：细胞在 50 nM 雌二醇下达到稳态后，于 $t = 0\text{ h}$ 注入孕酮诱导 Key（每 24 min 自动取样稀释）。YFP–degronSwitcha 迅速下降，在约 **3 小时**达到新稳态；扣除蛋白合成速率后，估算激活态 degronSwitcha 的半衰期为 **24 min**，与天然游离 cODC 的文献半衰期（11–30 min）高度吻合。
- **Panel d（单细胞内双通道正交降解）**：在同一酵母细胞中组成型共表达 `YFP–degronSwitcha` 与 `RFP–degronSwitchc`，分别滴定 `Keya–BFP`（左）或 `Keyc–BFP`（右）。诱导 `Keya` 仅降解 YFP 而不影响 RFP；诱导 `Keyc` 仅降解 RFP 而不影响 YFP（与 Extended Data Fig. 7 矩阵一致：KeyA 降 SwitchA 75%、KeyC 降 SwitchC 40%，交叉激活 $\le 0\%$）。
- **Panel e（人类 HEK293T 细胞中的跨物种验证）**：作者发现原始对称笼子在 HEK293T 中动态范围仅 1.7–1.8×（Extended Data Fig. 8），遂通过重新设计**不对称笼子（asymmetric cage）+ 8 aa Toehold（`Asym t8`）**并融合 mCherry RFP，借助慢病毒转导在 HEK293T 中实现高达 **11 倍**的几何平均 RFP 荧光降幅（+Key 分布几乎贴合未转导背景 UnT）。

### 3.5 Fig. 4 逐 Panel 解剖：degronLOCKR 精准编程内源/人工基因表达

![Fig. 4 | Controlling gene expression using degronLOCKR in yeast](../attachments/Zotero/langan2019Novo/fig4_gene_expression.webp)

- **Panel a（调控锌指人工转录因子 synTF）**：将 `synTF` 融合 `RFP–degronSwitcha`（由雌二醇诱导），同时表达带核定位信号（NLS）的 `Keya–BFP–NLS`（由孕酮诱导），以 `pSynTF` 驱动的 YFP 作为转录输出报告基因（固定 31.25 nM 雌二醇，孵育 12 h 以容纳转录延迟）。诱导 Key 后，转录因子本体 RFP 下降 **61%**，下游报告基因 YFP 下降 **82%**（呈现信号放大效应）。
- **Panel b（调控 CRISPRa 工具 dCas9–VP64）**：将 `dCas9–VP64` 融合 `RFP–degronSwitcha` 并由组成型 sgRNA 靶向 `pTET` 启动子激活 YFP。诱导 Key 后，dCas9–VP64 本体 RFP 下降 **78%**，下游 YFP 下降 **41%**。这一实验证明 degronLOCKR 可直接嫁接到大分子量、多结构域的复杂功能蛋白（如 >160 kDa 的 dCas9 融合体）上而无需针对货物重新设计开关。

### 3.6 Fig. 5 逐 Panel 解剖：nesLOCKR 实现可逆亚细胞定位与非降解型转录控制

![Fig. 5 | Controlling protein localization using nesLOCKR in yeast](../attachments/Zotero/langan2019Novo/fig5_neslockr.webp)

- **Panel a（核输出开关设计原理）**：将 PKI 型核输出序列（`LALKLAGLDIN`）埋藏于 `switcha` 门栓中形成 `nesSwitcha`，并与 `NLS–YFP` 融合；细胞核由组成型表达的组蛋白融合体 `HTA2–RFP` 标记。无钥匙时，强 SV40 NLS 将融合蛋白锚定在细胞核内；加入 `Keya–BFP` 解笼暴露 NES 后，融合蛋白被核输出受体 CRM1 主动转运至胞质。
- **Panel b（双色荧光显微镜实拍验证）**：上方（`-Key`）绿色 YFP 与红色核标记 HTA2–RFP 高度共定位（呈亮黄色圆点）；下方（`+Key`）绿色 YFP 明显弥散至整个胞质（部分形成与 Key–BFP 共定位的胞质荧光斑点 punctae，Extended Data Fig. 10c, d 推测系解笼后疏水 NES 暴露导致的部分聚集）。
- **Panel c（通过核输出而非降解调控 synTF 转录）**：将 `synTF–RFP–nesSwitcha` 与 `Keya–BFP` 共表达。诱导 Key 后，**转录因子总量（红线 RFP）不仅没有减少，反而略有上升**（证明蛋白未被降解），但下游报告基因 **YFP 荧光下降了 33%**，明确证实活性下调纯粹源于 synTF 被驱逐出细胞核、无法接触 DNA 启动子。

## 4. Methods 与实验工程细节深挖

> [!info] 关键方法学与可复现性档案（提取自 Methods & Reporting Summary）
> 本研究横跨计算蛋白质设计、生物物理表征、酵母合成生物学与哺乳动物细胞工程四大技术栈，以下核心参数对后续复现与二次开发极具参考价值：

1. **计算设计与代码/质粒资源**：
   - 起始骨架：`5L6HC3_1`（Boyken et al., *Science* 2016，埋藏氢键网络同源三聚体）。
   - 核心软件：Rosetta Design（用于循环闭合、氢键网络正交接口重设计、功能肽相位穿线与 N 端标签 Rosetta Remodel 建模，100 个独立模型聚类取最大簇中心用于 SAXS 拟合）。
   - **开源代码与质粒**：Python/Bash 脚本与 Rosetta XML 公开于 GitHub（`https://github.com/BobbyLangan/DeNovoDesignofBioactiveProteinSwitches`）；LOCKR 骨架、BimLOCKR、degronLOCKR 与 nesLOCKR 质粒保藏于 **Addgene（编号 127416–127424、127200–127206、127246）**。
   - **原文未报告项声明**：各开关/钥匙的完整氨基酸序列、热力学模型具体解析推导过程、以及 HEK293T 不对称笼子的具体设计突变清单标注于 *Supplementary Information*，**本 PDF 文件未附 Supplementary Information，故不作臆测**。

2. **蛋白表达纯化与体外生物物理表征**：
   - **表达体系**：`pET21b+`（无标签，50 μg/ml carbenicillin）、`pET28b+`（N 端 6×His + 凝血酶位点）或 `pET29b+`（C 端 6×His，30–60 μg/ml kanamycin）；宿主为 *E. coli* `BL21(DE3)Star`、`BL21(DE3)Star-pLysS` 或 `Lemo21(DE3)`；在 500 ml Studier `TBM-5052` 自诱导培养基中 37 °C 培养 24 h。
   - **纯化工艺**：微射流（microfluidization，含 1 mM PMSF）裂解 → Ni-NTA 亲和层析（含 1 M NaCl 高盐洗杂去除非特异性核酸/蛋白）→ `Superdex 75 Increase 10/300 GL` 分子筛收集单体峰。
   - **SEC-MALS**：Wyatt `miniDAWN TREOS` + `Optilab T-rEX`，3–5 mg/ml in TBS (pH 8.0)，`ASTRA` 分析分子量与单分散性（PDI）。
   - **圆二色谱（CD）与 GdmCl 滴定**：`AVIV model 420`；热变性 25→95 °C（4 °C/min，0.3 mg/ml in PBS pH 7.4）；化学变性自动滴定（0.03 mg/ml，25 °C，≥40 个浓度点，每步混匀 1 min，折射率标定 GdmCl 浓度，222 nm 监测）。
   - **SAXS**：劳伦斯伯克利国家实验室 ALS `SIBYLS 12.3.1` 线站（$\lambda = 1.27\text{ Å}$，$q \in [0.01, 0.59]\text{ Å}^{-1}$，3 和 6 mg/ml 验证无浓度依赖聚集），`ScÅtter` 处理数据、`FoXS` 计算理论与实验拟合 $\chi$ 值。
   - **BLI 亲和力与动力学**：`ForteBio Octet RED96`，链霉亲和素（SA）传感头固定生物素化 Bcl2 至阈值 0.5 nm；缓冲液为 `HBS-EP+`（10 mM HEPES, 150 mM NaCl, 3 mM EDTA, 0.05% P20, **0.5% 脱脂奶粉**防非特异性吸附，pH 7.4），1:1 模型拟合。

3. **酵母与哺乳动物细胞工程细节**：
   - **酵母平台**：底盘菌株 `BY4741`，采用层级 Golden Gate 组装（Lee et al. 2015 Yeast Toolkit）整合至基因组。稳态测定在 96 孔深孔板中进行，30 °C 900 rpm 摇床诱导 **6 h**（含 `synTF` 或 `dCas9` 转录级联的实验延长至 **12 h**）。
   - **自动化连续培养流式平台（Fig. 3c）**：8 通道温控磁力搅拌生物反应器（50 ml 离心管），`LabVIEW 2013` 控制 BD HTS 每 **24 min** 自动取样送入 `BD LSRII` 流式细胞仪并抽取 3 ml 废液、补入 3 ml 含相应激素（30 nM 雌二醇 / 50 nM 孕酮）新鲜 SDC 培养基；先诱导雌二醇 6 h 达稳态后于 $t = 0$ 切换至孕酮维持液。
   - **荧光通道与数据处理**：酵母采用 YFP（Venus, FITC）、RFP（mScarlet, PE–Texas Red）、BFP（mTagBFP2, DAPI），荧光高度除以侧向散射 `SSC-H` 校正细胞体积，Python 2.7 `FlowCytometryTools v0.5.0` 分析。HEK293T（ATCC CRL-3216）通过 VSV-G 假型慢病毒（`pHR'SIN:CSW` + `pCMVdR8.91` + `pMD2.G`）转导 24 h，在 `BD Fortessa` 上采集 50,000 个事件（mCherry: PE–CF594，tagBFP: BV 421），`FlowJo v10` 设门分析。

## 5. 横向对比与领域定位

### 5.1 LOCKR 三大功能模块核心指标全景对比

| 开关名称 | 嫁接功能短肽与序列 | 门栓优化策略 | 实验体系 | 关键性能指标 | 正交扩展性 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BimLOCKR** | Bim BH3 肽 (`EIWIAQELRRIGDEFNAYYA`) | 延长 18 aa + 截短 9 aa Toehold (`e18t9`) | 体外 BLI（靶标 Bcl2 / BclB / Bak） | **>40×** 激活；58 aa Key $\text{EC}_{50} = 27.0 \pm 2.8\text{ nM}$，45 aa Key $230 \pm 58\text{ nM}$ | **3 套正交**（a: 40×, b: 22×, c: 8×，至 $5\ \mu\text{M}$ 无串扰） |
| **degronLOCKR**（酵母版） | 去脯氨酸 cODC (`L-MSCAQES`，Pro→Ile) | `switcha` + 12 aa Toehold (`t12`) | 酿酒酵母（YFP/RFP、synTF、dCas9–VP64） | 激活半衰期 **$t_{1/2} \approx 24\text{ min}$**；synTF 降 61%（下游 YFP 降 **82%**）；dCas9 降 78%（下游降 **41%**） | **2 套正交**（a 降 75%, c 降 40%；b 胞内未激活） |
| **degronLOCKR**（哺乳动物版） | 去脯氨酸 cODC (`L-MSCAQES`) | **不对称笼子** + 8 aa Toehold (`Asym t8`) | 人类 HEK293T 细胞（mCherry RFP） | 几何平均荧光下降 **11×**（对称版仅 1.7–1.8×） | 原文未报告哺乳动物正交组 |
| **nesLOCKR** | PKI 型 NES (`LALKLAGLDIN`) | 疏水残基面朝笼子内侧埋藏 | 酿酒酵母（NLS–YFP、synTF） | 核定位转胞质分布；调控 synTF 出核使下游 YFP 下降 **33%**（蛋白总量不降） | 原文未报告 nesLOCKR 正交组 |

### 5.2 LOCKR vs. 天然自抑制蛋白改造 vs. 核酸开关（DNA/RNA）

| 比较维度 | LOCKR（从头设计蛋白开关） | 改造天然自抑制蛋白（如 N-WASP、LOV2） | 核酸开关（DNA 链置换 / 核糖开关） |
| :--- | :--- | :--- | :--- |
| **设计自由度与可调谐性** | **极高**：通过点突变、螺旋延长与 Toehold 长度按统一热力学原理连续调谐 $K_{\text{open}}$ 与 $K_{\text{CK}}$ | **受限**：受进化遗留结构、固有配体与复杂别构路径制约，常需大量定向进化 | **极高**：遵循 Watson–Crick 碱基配对热力学，最邻近模型精准预测 |
| **正交性来源** | 界面**埋藏氢键网络**（类似蛋白质版“碱基配对”） | 依赖寻找天然同源直系蛋白，难以大规模扩展 | 序列正交性极易扩展 |
| **胞内功能接口广度** | **极广**：直接控制蛋白-蛋白互作、蛋白酶体降解、亚细胞定位、激酶与转录因子 | **较广**：可直接偶联胞内信号通路，但模块化迁移成本高 | **较窄**：主要局限于转录/翻译层面的核酸调控，难直接操控蛋白质机器 |
| **物理稳定性** | 超稳定（耐受 5 M GdmCl 与 95 °C 热冲击） | 中等，改造后易失稳聚集 | RNA 在胞内易被核酸酶降解，DNA 纳米结构难在活细胞内遗传编码 |

## 6. 批判性评价、局限性与后续影响

> [!warning] 局限性与值得警惕的工程细节（Red-Team 视角）
> 1. **正交性从体外到胞内的衰减**：`BimLOCKRa/b/c` 在体外完美正交，但移植为 `degronLOCKR` 进入酵母后，`degronSwitchb` 几乎失活（仅 4% 降解，Extended Data Fig. 7），而 `KeyB` 反而对 `SwitchA`（23%）和 `SwitchC`（25%）产生了一定交叉激活。这提示**埋藏氢键网络在胞内拥挤环境或嫁接不同短肽后，其热力学平衡窗口可能发生漂移**，仍需针对具体弹头微调。
> 2. **对称骨架在哺乳动物细胞中的失效**：原始对称设计的 `degronSwitch` 在酵母中工作良好，但在 HEK293T 中仅有 1.7–1.8 倍降幅，直到重新设计为**不对称笼子（Asymmetric Cage）**才跃升至 11 倍（Extended Data Fig. 8）。原文未在正文展开对称版失效的具体细胞生物学机制（可能与哺乳动物蛋白酶体识别构象、折叠效率或分子伴侣互作有关）。
> 3. **nesLOCKR 的胞质聚集现象与动态范围偏低**：Extended Data Fig. 10c, d 诚实披露，当 `nesSwitcha` 被 Key 打开后，细胞质中出现明显的 YFP/Key–BFP 共定位荧光斑点（punctae），作者推测系暴露的疏水 NES 引起开关聚集所致；此外，nesLOCKR 调控 synTF 下游 YFP 仅下降 33%，动态范围显著弱于 degronLOCKR 的 82%。
> 4. **仅限 $\alpha$-螺旋兼容的功能短肽**：当前 LOCKR 架构要求被隐藏的生物活性基序必须能够以 $\alpha$-螺旋构象稳定贴合在笼子界面上（甚至不得不删去 cODC 中的脯氨酸）。对于必须以 $\beta$-发夹、环区（loop）或非螺旋构象发挥功能的活性肽，原始 LOCKR 骨架难以直接兼容。

`[背景补充]` **历史意义与后续生态**：本文与同期背靠背发表的姊妹篇（**Ng et al., *Nature* 2019**, Ref. 39，利用 `degronLOCKR` 在酵母中构建模块化生物负反馈控制器控制信号通路与激酶）共同奠定了“**从头设计动态蛋白质计算**”的里程碑。此后，David Baker 团队在 LOCKR 基础上进一步发展出了：
- **Co-LOCKR**（Lajoie et al., *Science* 2020）：将笼子与钥匙分别锚定在不同的细胞表面抗原识别结构域上，实现肿瘤细胞表面 **AND / OR / NOT 布尔逻辑门**的精准 CAR-T 靶向杀伤；
- **LucCage**（Quijano-Rubio et al., *Nature* 2021）：将裂解荧光素酶片段（SmBiT）藏入 LOCKR 门栓，构建无需洗涤、一步发光的超灵敏生物传感器（用于新冠刺突蛋白、肌钙蛋白、抗体等即时检测）。

## 7. 自我检验：5 道深度思考自测题

> [!question] Q1（热力学直觉）：为什么原始的六螺旋单体（Monomer）与游离的第六根螺旋（Key）拥有完全相同的结合界面，却完全无法被 Key 置换打开？
> [!success]- 点击展开参考答案与解析
> 核心原因在于**分子内结合的巨大熵优势（高有效摩尔浓度 $C_{\text{eff}}$）**。门栓通过短共价环（linker）与五螺旋笼子拴在一起，结合时无需付出游离分子失去平动和转动自由度的熵代价；而游离的 Key 必须从溶液中克服熵垒结合笼子。当两者的焓变（界面相互作用）相同时，分子内结合在自由能上具有压倒性优势（$\Delta G_{\text{intra}} \ll \Delta G_{\text{inter}}$），导致 $K_{\text{open}}$ 极小，开关被锁死在关闭态。因此必须通过**弱化门栓（`V223S/I238S`）或截短门栓制造 Toehold** 来人为降低门栓的焓优势，使 Key 得以胜出。

> [!question] Q2（参数耦合）：在 Fig. 1b 的热力学模型中，如果把嫁接的功能短肽的靶标从中等亲和力的 BclB（$K_d = 20\text{ nM}$）换成超高亲和力的 Bcl2（$K_d = 0.17\text{ nM}$），为了保持开关的低本底泄漏和高激活倍数，$K_{\text{open}}$ 应该调大还是调小？为什么？
> [!success]- 点击展开参考答案与解析
> **$K_{\text{open}}$ 应该调小（即把门栓关得更紧）**。根据四态耦合热力学循环，靶蛋白本身也会通过结合开放态门栓来“拉动”开关打开（热力学互易性）。靶蛋白亲和力 $K_{\text{LT}}$ 越强（$K_d$ 越小），它在无钥匙条件下硬把门栓从笼子上“拽”出来的驱动力就越强，越容易造成高本底泄漏。从 Fig. 1b 可以直观看到：当 $K_{\text{LT}} = 50\text{ nM}$ 时，$K_{\text{open}} = 10^{-5}$（绿线）最优；而当 $K_{\text{LT}}$ 增强到 $1\text{ nM}$ 时，绿线在无钥匙时已经出现明显泄漏，必须将 $K_{\text{open}}$ 进一步压低两个数量级至 $10^{-7}$（蓝线）才能恢复严密的关闭态。

> [!question] Q3（结构工程细节）：在构建 `degronLOCKR` 时，作者对野生型 cODC 序列（`LPMSCAQES`）做了一个关键的残基改造才获得最大动态范围，这一改造是什么？其结构生物学逻辑是什么？
> [!success]- 点击展开参考答案与解析
> 作者**移除了野生型 cODC 中的脯氨酸（Pro → Ile，变为 `L-MSCAQES` 的 `noPro` 变体）**，并配合 12 aa 的 Toehold 截短（`t12`）。因为脯氨酸是典型的 **$\alpha$-螺旋破坏者（helix breaker）**，直接将其嵌入门栓螺旋会严重削弱门栓的螺旋稳定性和笼子-门栓亲和力，导致在无钥匙时本底泄漏（Extended Data Fig. 5c 显示野生型 `Full cODC` 无钥匙时 YFP 本底已明显偏低）。将 Pro 突变为促进螺旋的 Ile 后，门栓在关闭态紧密锁死，再通过截短 12 aa 精准打开 Toehold，从而实现了最宽的开关动态范围。

> [!question] Q4（实验验证逻辑）：作者在酵母中用什么实验证据证明 `Key–BFP` 仅仅是“开锁触发器”，而不会随着被激活的 `YFP–degronSwitcha` 一起被蛋白酶体降解？
> [!success]- 点击展开参考答案与解析
> 见 **Extended Data Fig. 6b**：作者在雌二醇（0–50 nM，控制 Switch 表达量）与孕酮（0–200 nM，控制 Key–BFP 表达量）的二维浓度矩阵中同步测定了 YFP 和 BFP 荧光。结果显示，在任意固定孕酮浓度下，**无论雌二醇浓度如何升高（即无论胞内 degronSwitcha 浓度高出多少倍），Key–BFP 的稳态荧光强度完全保持恒定**。这说明蛋白酶体在降解暴露出 cODC 的 degronSwitcha 时并不会将结合在笼子上的 Key–BFP 一并拖入降解，Key 可以保持稳定并在细胞内持续发挥开关激活作用。

> [!question] Q5（机制辨析）：对比 Fig. 4a（`degronLOCKR` 控制 synTF）与 Fig. 5c（`nesLOCKR` 控制 synTF），从数据曲线本身如何一眼区分这两种开关抑制下游报告基因 YFP 的底层生物学机制截然不同？
> [!success]- 点击展开参考答案与解析
> 看代表转录因子本体的 **红线（`SynTF–RFP–Switch`）** 随孕酮（Key）浓度升高的走势：
> - 在 **Fig. 4a（`degronLOCKR`）** 中，随着 Key 表达上升，**红线（RFP）骤降 61%**，带动下游黄线（YFP）下降 82%——表明转录抑制是由**转录因子蛋白被物理降解、总量减少**引起的；
> - 在 **Fig. 5c（`nesLOCKR`）** 中，随着 Key 表达上升，**红线（RFP）不仅没有下降，反而维持高位并略有上升**，而黄线（YFP）下降了 33%——表明转录因子蛋白依然完整存在于细胞内，只是被暴露的 NES 信号**泵出了细胞核**，因空间隔离无法结合核内 DNA 启动子而失去转录激活能力。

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
