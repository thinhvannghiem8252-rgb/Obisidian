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

> [!abstract] 文献精要（Executive Summary）
> 本论文是**计算从头蛋白动态开关与变构调控领域的奠基里程碑（LOCKR 架构开山之作）**。此前几乎所有从头蛋白设计只追求将单条多肽稳定在单一深势阱基态结构，但真实的细胞生理调控迫切要求蛋白能在两个自由能相近的构象态间响应信号发生可控切换。Baker 与 El-Samad 团队打破“多态复杂全原子设计”畏途，巧妙利用**“分子内锁扣竞争 vs 分子间配体置换”热力学两态平衡机制**，将 Rosetta 从头设计的同源三聚体改造为一条稳定的单链五螺旋**“笼子（Cage）”**配合第六根可开启**“闩锁（Latch）”**螺旋，构建出模块化通用开关系统 **LOCKR（Latching Orthogonal Cage–Key pRotein）**。将功能性多肽基序隐藏缝合在闩锁末端，平时被包埋在静默锁死态；只有当同源多肽**“钥匙（Key）”**介入并以更优接口竞争取代闩锁位置时，功能基序才会弹出释放生物活性。团队利用埋藏氢键网络（HBNet）衍生出三组相互正交的 `LOCKR a/b/c` 开关元件，成功在体外实现了 **>40 倍的 Bcl2 结合激活（`BimLOCKR`）**，在活体出芽酵母及人源 HEK293T 细胞中分别实现了 **$24\text{ min}$ 快速靶向蛋白降解与 $11\times$ 动态荧光压制（`degronLOCKR`）**、驱动合成转录因子与 **`dCas9–VP64` 合成基因电路闭环反馈抑制**，并完成了细胞核–胞质受控转运开关（**`nesLOCKR`**），开创了全人工正交分子计算机与生物逻辑线路（后由 [[@guo2025Deep]] 在生成式扩散时代拓展为两态泛化动态设计）。

---

# 1. 研究背景：为什么“从静态折叠走向动态双态”如此艰难？

在自然界中，变构（allostery）构成了生命感知与信号运算的核心物理基础；但在 2019 年的计算蛋白设计领域，这一能力几乎仍是一片空白：
1. **单态极致稳定与双态灵敏的先天冲突**：以当时 Rosetta 核心工作流设计出的从头迷你蛋白普遍过度稳定（熔解温度往往 $>95^\circ\text{C}$、折叠自由能 $\Delta G \sim -10$ 至 $-15\text{ kcal/mol}$），构象锁死如同一块岩石，极难因微弱信号驱动翻开；若只是笼统地设计双构象态（multi-state design），不仅采样自由能面精确度受限，还会因局部去折叠导致细胞内大量聚集降解。
2. **生物开关过往受限于天然残骸拼接**：此前合成生物学常用的可控开关多依托直接截断并拼接天然调控结构域（如光敏 LOV2、FKBP–FRB 或天然酶原自抑制尾），不仅数目寥寥、存在大量非预期的宿主蛋白交叉干扰，更很难正交组合构建同一细胞内的多通道独立逻辑电路。
3. **LOCKR 的核心巧思——“热力学可调的一维竞争置换（Toehold Strand Displacement 类比）”**：受 DNA 链置换（toehold displacement）热力学启发，作者并不强求整个蛋白发生大尺度拓扑重构，而是创造出一个极其稳健且永远保持同一整体框架的“五螺旋静态底盘（Cage）”，只允许单一共享界面在“**分子内自束缚的第六螺旋（Latch）**”与“**分子间游离接入的多肽钥匙（Key）**”之间切换占用权。

---

# 2. LOCKR 热力学设计原理与单体化生物物理工程

![LOCKR开关两态竞争热力学模型、三聚体向单体五螺旋笼重塑及生物物理折叠稳定性实证](../attachments/Zotero/langan2019Novo/Fig1_LOCKR_Switch_Design.png)

> [!info] Figure 1 深度解图：两态热力学耦合方程与 `5L6HC3_1` 单链化改造
> - **Fig 1A（热力学开关控制环）**：系统存在三大核心平衡常数控制开关灵敏度与漏电本底：
>   1. **$K_{\text{open}}$（笼-闩自开启常数）**：闭锁基态（Closed）与局部解旋暴露态（Open）的配分平衡；如果笼-闩太紧（$K_{\text{open}} \ll 1$），虽无本底渗漏但“钥匙”再也打不开；太松（$K_{\text{open}}$ 过高）则会在缺省 Key 时自己漏水提前激活；
>   2. **$K_{\text{CK}}$（笼-钥匙分子间结合亲和力）**：钥匙（Key）抓住五螺旋笼壁释放功能端的能力；
>   3. **$K_{\text{LT}}$（游离闩锁与下游生物靶标 Target 的结合亲和力）**：暴露出的活性基序抓捕细胞内作用对象（如 Bcl2、26S 蛋白酶体或核输出受体 CRM1）的能力。
> - **Fig 1B（理论热力学调参预测曲线）**：数学模型（左侧/右侧调整参数梯度）展示如何通过调节 **“笼-闩结合稳定度微弱去稳点突变”与“趾环（toehold）长短”**，精确把目标结合曲线的半数有效浓度（$\text{EC}_{50}$）和动态激活范围（dynamic range）推到最优生理区间。
> - **Fig 1C（结构演进三步走：`Trimer` $\to$ `Monomer` $\to$ `Truncation` $\to$ `LOCKR`）**：
>   - 起点选用先前设计极稳的同源三聚体（`5L6HC3_1`），其中三个螺旋环形成紧密六螺旋柱；
>   - 通过工程化拼接连接环将三聚体串联重设计为**单条多肽单链单体（`Monomer`）**，其内部依然对称折叠为类似六螺旋捆束；
>   - **截短实验对照（`Truncation`）**：直接切去第六根螺旋得到稳定的“五螺旋笼”；
>   - **完整 `LOCKR` 构造**：在第六螺旋末端赋予极佳适配并引入埋藏极性氢键网络（HBNet，确立正交特异性识别密码）使“第六螺旋闩锁”或“外加可溶钥匙螺旋（Key）”竞争同一个槽道！
> - **Fig 1D–F（实验定性校验）**：Gdm 化学变性曲线（**D**）证明单链 Monomer 依然超强稳定，而在 `Truncation` 失去一根螺旋后稳定度下降刚好留出竞争余地；SAXS 散射曲线（**E**）验证三者整体三维包络极其吻合；**GFP-Key 下拉实验（F）** 显示完整未动刀单链 `Monomer` 彻底把槽占死拒绝 Key（~0.2 RFU），但切掉闩锁的 `Truncation` 和经去稳点突变微调过的 `LOCKR` 都可以高丰度捕获外源 Key（~2.7 RFU）。

![LOCKR单体、截断体与完整开关的FPLC单分散峰、CD化学变性折叠能及SAXS拟合校验](../attachments/Zotero/langan2019Novo/ExtFig1_LOCKR_Biophysical_SEC_SAXS_Xray.png)
![点突变矩阵筛选定位V223S_I238S双重去稳位点释放GFP-Key高亲和捕获](../attachments/Zotero/langan2019Novo/ExtFig2_GFP_Pulldown_Key_Mutations.png)

> [!info] Extended Data Fig 1 & 2 深度解图：精密量化“去稳能量窗”（$\Delta G: 13.4 \to 8.8 \to 7.8\text{ kcal/mol}$）
> - **ExtFig 1**：利用 FPLC、圆二色谱 CD 盐酸胍变性以及溶液 SAXS（$\chi = 1.12$–$1.50$），团队测出原 `Monomer` 折叠自由能高达 **$\Delta G_{\text{Monomer}} = 13.4\text{ kcal/mol}$**，失去第 6 螺旋的笼体 `Truncation` 为 **$\Delta G = 8.8\text{ kcal/mol}$**，而进一步优化平衡的 `LOCKR` 稳步处于 **$\Delta G = 7.8\text{ kcal/mol}$**——该微弱自由能差窗口恰好落在分子间 Key 配体能量足以撼动的“开关敏感区”。
> - **ExtFig 2**：对门闩接触界面的系统单/双点亲水突变扫描表明，绝大多数单点突变的漏孔依旧不足（`<0.6 RFU`），而双突变 **`V223S_I238S`** 精确打破闩锁内壁局部疏水锁扣，使得 `His-LOCKR / GFP-Key` 下拉效率一步拉齐 `Truncation` 阳性极值（`~2.7 RFU`）。

---

# 3. 体外概念验证：`BimLOCKR`（>40倍激活、toehold 调控与三正交体系）

![BimLOCKR体外对Bcl2蛋白超过40倍开关激活、BLI动力学、Key长度调节及ABC正交热图](../attachments/Zotero/langan2019Novo/Fig2_BimLOCKR_InVitro_Activation.png)
![BimLOCKR三代序列嫁接设计细节以及各点突变、长度组合对漏水与开关比的全面扫描](../attachments/Zotero/langan2019Novo/ExtFig3_Caging_Bim_Variants.png)
![Bim:Bak对照BLI亲和力拟合以及BimLOCKR对不同Bcl2同源家族成员和Key浓度滴定曲线](../attachments/Zotero/langan2019Novo/ExtFig4_Thermodynamic_Model_Validation.png)

> [!info] Figure 2 + Extended Data Fig 3 & 4 深度解图：把“自杀配体 Bim”关进分子笼子
> - **ExtFig 3A–D（如何在不撑破笼子的前提下隐匿生物活性基序）**：作者经历了三代迭代（`Gen 1 aBcl2` $\to$ `Gen 2 pBim` $\to$ `Gen 3 Bim`，最终锁定将仅依赖单面保守核心界面的 **`Bim (BH3)` 20 残基序列**精确穿线嫁接进 Latch 第六螺旋内侧，把关键结合苯环/胍基面严密埋向五螺旋笼疏水腔，只把无关紧要的非结合面暴露朝水相！同时对比展示 Good Graft 绿框与 Bad Graft 红框导致的死锁/漏电灾难，并穷举测试了多种截短与外延（`e18t9` 表现最优）。
> - **Fig 2A–B（超过 40 倍开关响应与 BLI 动力学实测）**：左半图缺乏最优调谐接口的错误组合无反应；经完整界面微调且保留长效暴露段后（右图），无 Key 状态下的漏电 `Bcl2` 结合压制到近乎基线零点，加入 **Key** 后触发强烈 BLI 传感器缔合曲线，激活倍率高达 **$>40\times$**（**Fig 2B** 全浓度梯度的紧密实时缔合与解离曲线验证可控化学定量响应）。
> - **Fig 2C–D（“Toehold 趾环”长度与热力学调参）**：保留足额结合驱动力的 **58-aa 完整 Key** 展现出极致灵敏度（**$\text{EC}_{50} = 27\text{ nM}$**），截短至 **45-aa Key** 则温和弱化至 **$\text{EC}_{50} = 230\text{ nM}$**，过短的碎片则丧失竞争置换力，完全符合计算热力学预测曲线（**Fig 1B** & **Fig 2D**）。同理在 **ExtFig 4** 中还定量校准了针对其他 `Bcl2` 同源物（及对比 `Bim:Bak` $K_d = 4.2 \pm 2.0\text{ }\mu\text{M}$）的一致热力学响应规律。
> - **Fig 2E（从头制造三套互不干扰正交逻辑元件 `LOCKR a / b / c`）**：依托 Baker 组自研核心技术 **HBNet（埋藏极性氢键网络配位代码）**，在第六螺旋槽底布置了 3 套迥异的极性氢键匹配密码，生成 `Switch a / b / c` 及其独占密钥 `Key a / b / c`。交叉矩阵（**Fig 2E**）对角线大放异彩：在无跨通道泄露的基准下实现主配对与次高非配对组高达 **`22×` 与 `8×`** 的正交激活专一性！

---

# 4. 细胞内实战 I：活体酵母与人细胞快速降解开关（`degronLOCKR`）与合成基因电路

把多肽开关放进真实的真核活细胞内比试管内艰难百倍：既要经受内源蛋白酶体泛素通路，又必须适应极度微弱的瞬时分子浓度调节。作者构筑了**光/化学小分子诱导调控的靶向降解器 `degronLOCKR`**：

![degronLOCKR双启动子胞内开关设计、酵母24分钟快降解、正交a/c双色降解及HEK293T人源细胞11倍压制](../attachments/Zotero/langan2019Novo/Fig3_degronLOCKR_LiveCell_Feedback.png)
![cODC去脯氨酸修饰工程（noPro）以及-12/-9/-16不同Latch长度与对称性调校曲线](../attachments/Zotero/langan2019Novo/ExtFig5_Caging_cODC_Variants.png)
![YFP-degronSwitch与Key-BFP二维孕酮/雌激素梯度调控热图与流式单细胞分布验证](../attachments/Zotero/langan2019Novo/ExtFig6_YFP_BFP_FlowCytometry.png)
![degronLOCKR在酵母中的3x3正交验证及哺乳动物HEK293T内非对称t8开关实现11倍RFP消减](../attachments/Zotero/langan2019Novo/ExtFig7_degronLOCKR_Orthogonality.png)
![HEK293T对称开关t12/t9与非对称开关t8/t5对比柱状图与流式直方图](../attachments/Zotero/langan2019Novo/ExtFig8_degronSwitch_HEK293T.png)

> [!info] Figure 3 + Extended Data Fig 5–8 深度解图：细胞降解器工程细节与哺乳动物优化破壁
> - **ExtFig 5（把原本带弯曲脯氨酸的天然 cODC 降解肽塞进螺旋开关）**：哺乳动物鸟氨酸脱羧酶 C 端降解肽（cODC，无需泛素化即可直接招致 26S 蛋白酶体降解）原本含有关键但破坏 $\alpha$-螺旋刚性的 **脯氨酸（`Pro`）**！作者大刀阔斧对比了 `Full cODC`、`noPro`（删去弯折脯氨酸恢复规整螺旋但维持强 `CA` 降解信号）与控制对比基序；配合对闩锁截短的精巧微调，证明 **`noPro + 12 残基截短 (-12 / t12)`** 能够在关闭态近乎 100% 保护 YFP 免遭降解、而在孕酮诱导开启 `Key` 表达后几乎跌落至无锁止极值裸降解水平（**ExtFig 5d** 紫线）！
> - **Fig 3A–C（双信号诱导与 $24\text{ min}$ 敏捷降解响应）**：将融合 `YFP` 的 `degronSwitch` 置于雌激素（Oestradiol）诱导启动子 `pGAL1` 下，而把带蓝荧光蛋白指示标签 `BFP` 的 `Key` 置于孕酮（Progesterone）调控启动子 `pZ3` 下（**Fig 3A**，全矩阵二维剂量调控热图见 **ExtFig 6**）。一旦加孕酮启动 `Key` 合成，`YFP` 荧光便遵循精确单指数衰变曲线在 **仅 $24\text{ min}$ 半衰期内快速降解归零**（**Fig 3C**）。且完整 Key 曲线比截短 Key 表现更强的低浓度开关灵敏度（**Fig 3B**）。
> - **Fig 3D & ExtFig 7（真核活体内 `a / c` 通道独立正交执行降解指令）**：尽管 `Switch B` 在胞内表现弱与串扰高（`ExtFig 7` 实测 `0.04` 降解且交叉达 `0.23–0.25`），**`Switch a / Key a`（0.75 vs -0.02）** 与 **`Switch c / Key c`（0.40 vs -0.00）** 实现同一细胞里各自精准消融 `YFP` 或 `RFP`，彼此互不打扰（**Fig 3D**）。
> - **Fig 3E & ExtFig 8（从对称笼向“非对称笼 Asymmetric Cage”跨物种进化的 $11\times$ 奇迹）**：最初将完全一样的对称笼锁直接转入人源 **HEK293T** 细胞后遭遇水土不服——无论 `t12`（1.8 倍）还是 `t9`（1.7 倍）荧光下调倍比都很惨淡！团队遂专门针对“不致产生自我聚集且对哺乳动物蛋白酶体动力学精确适配”的需求重新设计 **非对称五螺旋笼（Asymmetric Cage `t8` / `t5`）**，通过调低背景自我降解并加强 Key 置换优势，**一举在人体细胞实现高达 $11\times$ 的强力 `RFP` 荧光抑制（`+Key` 曲线几乎无缝重合未转染本底 `UnT`！）**。

![degronLOCKR精准受控降解合成转录因子synTF和dCas9-VP64重构复杂细胞下游输出响应](../attachments/Zotero/langan2019Novo/Fig4_degronLOCKR_Gene_Expression.png)
![synTF与dCas9-VP64二维调控梯度及多维热图验证](../attachments/Zotero/langan2019Novo/ExtFig9_synTF_dCas9_GeneCircuit.png)

> [!info] Figure 4 & Extended Data Fig 9 深度解图：介入复杂细胞基因回路与 CRISPRa 调控
> - 为了检验 `degronSwitch` 是否可如同一颗标准化通用晶体管芯片般直接焊接到不同内源或合成效应蛋白尾部：
>   - **Fig 4A & ExtFig 9A（控制合成锌指转录因子 `SynTF`）**：将 `degronSwitch_a` 融合到 `SynTF–RFP` 末端使其激活下游 `pSynTF -> YFP`。随孕酮上调 `Key_a`，细胞不仅成功清除了 `SynTF–RFP` 蛋白本体（**下降 $61\%$**），更直接中断下游转录令 `YFP` 表达大幅下跌 **$82\%$**！
>   - **Fig 4B & ExtFig 9B（直接支配大分子靶向编辑工具 `dCas9–VP64`）**：甚至融合进分子巨无霸 `dCas9–VP64`（调控 `pTET -> YFP`）后依然丝滑运作，开启 Key 后 `dCas9` 融合量压降 **$78\%$**，下游 `YFP` 随之下调 **$41\%$**。正是这套强大的定量调控能力为同一期姊妹背靠背论文（Ng et al., *Nature* 2019）用它直接构建**活细胞蛋白稳态闭环积分负反馈控制器**奠定了物理硬件核心。

---

# 5. 细胞内实战 II：亚细胞器定域门控运输开关（`nesLOCKR`）

除了蛋白互作结合与直接降解销毁外，真核生物的信号指令往往由蛋白“在细胞核与胞浆之间的往返物理位移”完成编码：

![nesLOCKR设计原理及显微镜图像验证由Key激活核输出信号实现细胞核向胞浆动态迁出并闭环抑制转录](../attachments/Zotero/langan2019Novo/Fig5_nesLOCKR_Subcellular_Localization.png)
![nesLOCKR序列设计口袋叠加与含或不含额外NLS协同双色定位开关效果及热图校验](../attachments/Zotero/langan2019Novo/ExtFig10_nesLOCKR_Design_Yeast.png)

> [!info] Figure 5 & Extended Data Fig 10 深度解图：锁在细胞核内的可编程核输出开关 `nesLOCKR`
> - **Fig 5A–B & ExtFig 10A–D（可编程核定位与胞质弹出机制）**：将核输出信号（NES，`LALKLAGLDIN`）如法炮制埋藏于 `LOCKR` 的闩锁内层疏水沟（**ExtFig 10B**），平时融合进 `NLS–YFP–nesSwitch` 中让绿色荧光高悬停留在酵母细胞核内，与红荧光核组蛋白标记 `HTA2–RFP` 高度重合（**Fig 5B 上图 `-Key` 纯亮黄橙核区**）。一旦引入 `Key–BFP`（或带 `NLS` 的 `Key–BFP–NLS` 以加强胞核局部碰撞概率，见 **ExtFig 10D**），闩锁被顶开露出 `NES` 结合细胞转运蛋白 `CRM1`，实时将整个报告融合蛋白大规模泵出细胞核弥散充斥全细胞质（**Fig 5B 下图 `+Key` 红核周围现出明亮绿环胞浆**）。
> - **Fig 5C & ExtFig 10E（基于纯粹空间迁出的无破坏转录调控）**：将同一套 `nesSwitch_a` 装在 `SynTF–RFP` 上（完全不再需要把它送进蛋白酶体毁掉——**注意红线 `SynTF–RFP–nesSwitch` 总蛋白水平甚至在 `+Key` 后并未下降反微增！**），仅依靠把转录因子请出细胞核远离核内基因启动子的空间隔绝效应，就以纯净可逆的方式把下游 `YFP` 荧光表达下调了 **$33\%$**。

---

# 6. 学术评价：开山之功与时代限制

## 核心学术贡献（Strengths）
1. **提出“从零构建模块化变构开关（LOCKR）”的颠覆性范式**：相比传统基于全原子物理能量方程盲推“全蛋白重折叠变构”，本文设计出**稳定且永久保形的五螺旋支架底盘（Cage）+ 一维可控可置换短杆闩锁（Latch–Key）**。只要设计好了“如何换插进闩锁的这 10 多个氨基酸”，这套框架便几乎无障碍地通吃蛋白结合开关、降解酶开关和核定位开关三大跨界生物功能，树立了蛋白纳米机器“插拔即用模块化工程（plug-and-play protein circuitry）”典范。
2. **确立严格的物理热力学设计与正向调参机制**：本文并非碰运气筛选，而是从 $\Delta G_{\text{folding}} / K_{\text{open}} / K_{\text{CK}} / K_{\text{LT}}$ 两态自由能解耦模型出发，精准预测并利用 `V223S_I238S` 去稳位点和 Key 趾环长度调整将切换阈值拉进生理可用的低纳摩尔窗口。
3. **HBNet 埋藏氢键带来真实的多正交计算工程能力**：依靠埋藏极性残基互作而非疏水纯结合力构建 `a/b/c` 开关序列，直接在全真核活体基因网络和 CRISPRa 大复合物上游展现出极低串扰的并行控制力。

## 局限性与未解挑战（Limitations）
1. **热力学两态窗口极端脆弱，调参几乎全靠“单点穷举试错”**：正因为 Cage 架构本身完全依赖于精确的去稳能隙，一旦遇到像 cODC 原生弯曲脯氨酸或人源 HEK293T 异源表达环境变化，对称 LOCKR 立刻遭遇 `1.8×` 惨淡失败或漏电失灵，需要重新耗费巨大人力排查几十套 `e18/t8/t12/asymmetric` 截短变体（见 **ExtFig 3、5、8**），远非真正一键通用。
2. **几何尺寸与单螺旋承载极限**：LOCKR 只能够“藏匿”本身恰好符合或勉强可改成单根规整 $\alpha$-螺旋拓扑（约 10–25 个氨基酸）的功能基序（Bim、cODC、NES）。对于构象跨越多个 $\beta$-折叠或大块三维触媒口袋的酶或受体配体（例如抗体环或复杂催化空腔），单螺旋闩锁根本无能为力。
3. **非对称设计与部分正交对可靠性问题**：正如 **ExtFig 7** 所暴露，理论上同样精心设计出来的 `LOCKR_b` 通道在酵母胞内竟然完全无法引出可靠降解信号（仅 4%）甚至反过来和 `Switch A/C` 产生超过 $23\%$ 的串扰；此外 `degronLOCKR` 等必须维持高浓度的转运载体和较长多肽尾巴才免被错误误降解，距离临床小尺寸低免疫原药物化控制尚存差距。

---

# 7. 谱系演化定位与关键术语表

## 动态变构与可编程开关谱系定位
```text
[Boyken 2016 HBNet 同源多聚体] ──> [本文 (2019): 5L6HC3_1 -> LOCKR] ──> [2020–2024 衍生器件] ──> [Guo et al. 2025 深度扩散两态动态开关]
  静态精确定向极性编码                  五螺旋静态底盘 + 第六螺旋锁扣置换          CAR-T门控/Co-LOCKR/SARS传感器    ([[ @guo2025Deep ]]) 摆脱单螺旋限制的广义全拓扑构象翻新
```

## 核心术语表（Bilingual Glossary）
- **LOCKR (Latching Orthogonal Cage–Key pRotein，锁存正交笼–钥匙蛋白)**：由一个静态五螺旋“笼”与一条共用接触面可松开的第六“闩锁”螺旋组成的可控全从头设计开关蛋白底盘，需要特定外源蛋白配体“钥匙”结合方可暴露隐藏的功能序列。
- **Toehold / Latch Truncation（趾环机制与闩锁截短微调）**：从核酸链置换借鉴的策略：通过延长 `Key` 可率先咬合五螺旋裸露凹槽的尾部（toehold），或截短（`t8, t9, t12`）与轻度破坏（`V223S_I238S`）闩锁末端亲和力，精细把 $K_{\text{open}}$ 调整在无泄露而易开启平衡区间。
- **cODC (C-terminal ornithine decarboxylase degron)**：源于哺乳动物鸟氨酸脱羧酶 C 端的短肽信号，可不经泛素链接酶通路直接引导蛋白进入 26S 蛋白酶体降解（本文中为兼容骨架改造成去脯氨酸 `noPro` 螺旋变体）。
- **HBNet (Hydrogen-Bond Network，埋藏氢键网络)**：在全疏水核心表面深处精确匹配氢键供体与受体对以强制达成“同源唯一识别配对、交叉排斥（negative design）”的计算密码。

---

# 8. 自测与思考题（Active Recall）

> [!question] Q1：为什么同样脱胎于超稳固的同源三聚体 `5L6HC3_1`，作者不能直接拿原始对称单体去接入 `Key`，而必须经历“串联单链化 $\to$ 截断做笼子 $\to$ 加 `V223S_I238S` 或截短闩锁”这一连串“自我削弱（de-stabilize）”手术？
> > [!success]- 查看解析
> > 1. 根据核心热力学方程（**Fig 1A** & **ExtFig 1**），原始单链单体折叠太稳（$\Delta G = 13.4\text{ kcal/mol}$），如果第六螺旋几乎不曾自行松动张开（$K_{\text{open}} \approx 0$），在没有任何分子间亲和驱动力的竞争起点下，外加的 `Key` 根本抢不到结合表位（**Fig 1F** 左柱直接降到背景值）；
> > 2. 适度把“笼–闩”联系削弱到刚够遮盖（使 `Truncation` 自身稳在 $\sim 8.8\text{ kcal/mol}$、全锁状态微降到 $\sim 7.8\text{ kcal/mol}$ 并靠 `V223S_I238S` 疏水变亲水或 `t9/t12` 尾端截断来打破过度紧密结合），才能建立“既在平时足够遮掩住活性基团防止漏电、又能让高浓度/高亲和 `Key` 高效翻开锁扣”的狭窄平衡窗口。

> [!question] Q2：在 `degronLOCKR` 设计中，为什么野生型 cODC 降解肽内部的原生脯氨酸（`Pro`）需要被特意删除（`noPro` 变体），而在后续进入人类 HEK293T 细胞后为何又必须摒弃在酵母好用的对称支架改用非对称支架（`Asymmetric Cage t8`）？
> > [!success]- 查看解析
> > 1. **`noPro` 改造的原因（ExtFig 5a–b）**：脯氨酸缺乏酰胺氢且侧链形成刚性五元环，会强烈在 $\alpha$-螺旋中段产生扭折弯转（kink）并打断核心规则周期性氢键，使带脯氨酸的野生序列根本无法规整并严实合缝地埋藏在 LOCKR 第六螺旋凹槽内（导致严重新漏电破坏）；所幸验证发现删除该 proline 不影响核心 `CA` 信号招致蛋白酶体降解效力，反令开关密闭性大增；
> > 2. **人类 HEK293T 换用非对称笼的原因（Fig 3e & ExtFig 8）**：哺乳动物胞质蛋白稳态阈值与蛋白酶体识别动力学截然不同于酵母，原先高度重复、螺旋全同的对称五螺旋在人细胞内出现严重基线泄露或抗降解不足（导致对称 `t12 / t9` 倍比仅约 `1.7–1.8×`）；作者换用非对称重新设计螺旋序列界面以重调热力学表面兼降低异常蛋白聚集倾向，使开关控制比瞬间飙升至 **`11×`**。

> [!question] Q3：对比 **Fig 4（`SynTF`/`dCas9-degronSwitch`）** 与 **Fig 5（`SynTF-nesSwitch`）** 两类不同模态调节对下游同一报告基因 `YFP` 的抑制逻辑，各自在时间动力学和系统设计哲学上有何本质区别？
> > [!success]- 查看解析
> > - **`degronLOCKR`（不可逆销毁型，Fig 4）**：直接诱导包含激活域在内的整个融合效应蛋白被 26S 蛋白酶体物理粉碎（实测宿主融合量下降 61%–78%），开关动作不可逆；一旦撤去 Key，系统必须等待转录和核糖体从零重新合成本体蛋白方可重启功能，适合需要彻底归零与长效负反馈环（时间尺度十几至数十分钟）；
> > - **`nesLOCKR`（可逆空间隔离型，Fig 5）**：完全不损坏 `SynTF–RFP` 本尊（红色总荧光不降反平），只是靠暴露 `NES` 驱动 `CRM1` 把它转移到细胞核外隔绝 DNA 结合位点，一旦解离 Key 且内置 `NLS` 胜出，现成的核蛋白存货立刻回核瞬间拉高转录信号（虽抑制幅度较温和仅 $-33\%$），适合快速可逆瞬态脉冲调控。

> [!question] Q4：横向连接 [[@bale2016Accurate]]（2016 静态纳米笼）、本文（2019 LOCKR）与 [[@guo2025Deep]]（2025 深度扩散构象双态设计），计算蛋白设计的“构象动态控制范式”经历了怎样的演化跃迁？
> > [!success]- 查看解析
> > 1. **第一代（[[@bale2016Accurate]]）**：全对称静默基态封装工程——只在空间极高能量深阱设计唯一静态纳米多面体，完全不考虑动态结构切换；
> > 2. **第二代（本文 `LOCKR` 2019）**：人工搭建的“静态底盘 + 螺旋单杆替换平衡”——通过精算和定点消融在局部打破一点稳定性来制造双态竞争开关，证明从头设计变构机能可行，但受制于只能隐藏单螺旋且极为脆弱；
> > 3. **第三代（[[@guo2025Deep]] 2025）**：借助深度扩散协同引导生成双构象整体骨架与共适应序列——无需事先限制“必须保住前 5 根螺旋不能动，第 6 根必须是短肽”，直接面向真实大尺度全局构象开关变构与大分子双态设计开放计算边界。

---

# 个人思考与研究关联
- 如果要对本篇及姐妹篇进一步延伸阅读，推荐精读作者团队紧随其后发表的 **`Co-LOCKR`**（Lajoie et al., *Science* 2020，将 LOCKR 升级成能直接在癌细胞膜表面执行 `AND / OR / NOT` 逻辑计算并精准导引 CAR-T 杀伤的多抗原识别计算器件），其本质正是直接复用本篇构建的 `Cage / Latch / Key` 正交机械机制。
- 此外从代码与工程实践而言，当下一代结合扩散模型（如 [[@watson2023Novo]]、[[@guo2025Deep]]）要重头再建蛋白变构系统时，**本篇建立的 `K_open / K_CK / K_LT` 三维热力学解耦评估框架** 仍是最具指导价值的定量物理定海神针。

## 4. PDF 高亮批注同步区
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
