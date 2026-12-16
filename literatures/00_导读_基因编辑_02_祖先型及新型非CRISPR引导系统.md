---
title: 第 2 类专题横向演化全景导读：祖先型及新型非 CRISPR 引导系统
tags:
- MOC
- Literature/GeneEditing
- 导读
domain: 基因编辑
---

# 第 2 类专题横向演化全景导读：祖先型及新型非 CRISPR 引导系统

> [!info] 本专题精读笔记直达（[[00_基因编辑文献全景导航_MOC|返回基因编辑全景导航]]）
> - **已同步文献（10 篇）**：[[@ohDualmodeApplicationTranscriptional2026]] · [[@yangMolecularBasisDualspacerguided2026]] · [[@zhouMolecularBasisSinglemismatchinduced2026]] · [[@RNAguidedTranscriptionalRepression]] · [[@mortmanLargescaleMutationalAnalysis]] · [[@petersNovoEngineeredGuide]] · [[@skopintsevStructureEvolutionguidedDesign]] · [[@xiaoStructuralGeneticDissection]] · [[@yoonNoncontiguousCodeRNAGuided]] · [[@yoonTriplexFormationDrives]]

> [!abstract] 专题定位与知识版图
> 经典 [[成簇规律间隔短回文重复序列|CRISPR-Cas]] 体系虽奠定了可编程基因组编辑的现代基础，但其大分子量递送瓶颈、严格的 [[原间隔序列邻近基序|PAM]] 序列限制以及连续单链配对的免疫逃逸脆弱性，正驱动领域向**非 CRISPR 起源的祖先型与新型 RNA 引导核酸靶向系统**全面拓展。本专题收录的 **10 篇 2025–2026 年前沿文献**横跨三大独立演化谱系——**OMEGA/TnpB 及其衍生驯化体（IStron、TldR、ROUTE、SynTnpB）**、**双间隔无 PAM 识别的 TIGR-Tas 系统**，以及**采用“1 nt 跳跃”非连续识别密码与几何三链体机制的 VIPR 系统**——共同重绘了自然界 RNA 引导 DNA 识别的底层物理逻辑与下一代超紧凑基因工程工具箱。

## 1. 三大演化分支与 10 篇文献横向对比总表

| 编号 | 文献精读笔记 | 所属谱系与核心系统 | 效应蛋白尺寸 / 单 AAV 适配 | 靶向基序与 RNA 配对逻辑 | 功能模式与核心量化指标 | 关键机制 / 工程突破 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [[01_Oh2026_双模式转录调控与DNA编辑_精读笔记\|Oh et al. (2026) NAR]] | **OMEGA / TnpB**（ISDge10 TnpB） | 1173 bp（~390 aa）；**单 AAV 适配** | 4-bp `TTAT` TAM；ωRNA 长度切换（10 nt vs 20 nt） | 10 nt 无切割转录调控 / 20 nt DNA 切割、HDR 与碱基编辑；体内小鼠 *Pcsk9* 持续编辑 | 极简骨架 `ΔD1238` + N 端 Sso7d 融合，实现单载体双模式基因工程 |
| **02** | [[02_Yang2026_TIGR_TasH双间隔切割分子基础_精读笔记\|Yang et al. (2026) Mol Cell]] | **TIGR-Tas**（SpTasH） | 308 aa（927 bp，同源二聚体）；**单 AAV 适配** | **无 PAM**；36 nt tigRNA 双间隔（Spacer A/B）反平行配对双链 | 2.33 Å Cryo-EM 六态解析；RNA 编码型单链切口酶 | 揭示 Nop 自加工、α4 螺旋解旋及 Box C（5A/23A）–R238 切口开关 |
| **03** | [[03_Zhou2026_单错配诱导核酸酶转切口酶机制_精读笔记\|Zhou et al. (2026) NAR]] | **TIGR-Tas**（SpTasH） | 308 aa（927 bp，同源二聚体）；**单 AAV 适配** | **无 PAM**；Spacer A 中心单错配（MM5）触发构象锁止 | 3.04 Å / 3.02 Å Cryo-EM；DSB 核酸酶精准转为单链切口酶 | 阐明 Nop 域“加工+错配监视”双重功能与非对称中间态门控 |
| **04** | [[04_TIGR_Tas_RNA引导转录抑制_精读笔记\|Xu et al. (2026) bioRxiv]] | **TIGR-Tas**（CsTasR / MbTasA） | PateTasR 329 aa / CsTasR 547 aa；**单 AAV 适配** | **无 PAM**；TIGRFinder 挖掘 6,685 阵列（双重复 vs 茎环） | 报告基因 mRNA 抑制 97.6%–98.7%；大肠杆菌内源 `cysG` >91% | 揭示茎环型 Tas 插入域协同演化与天然无切割转录抑制（TIGRi） |
| **05** | [[05_Mortman_大规模突变解析双模式机制_精读笔记\|Mortman & Sternberg (2026) bioRxiv]] | **OMEGA / IStron**（CboIStron / CseIStron-1） | TnpB + I 型自我剪接内含子嵌合元件 | 3' 端 `5'-CGG-3'` 三通路汇聚点；SL5 茎环热力学开关 | 5,700+ 突变体文库；野生型剪接精度 98.14%；SL5 GC ≥26% 废除剪接 | 阐明 ωRNA 成熟与内含子剪接单分子互斥及空间位阻屏蔽隐蔽位点 |
| **06** | [[06_Peters_从头设计向导RNA引导TnpB转座_精读笔记\|Schargel & Peters (2025) bioRxiv]] | **OMEGA 衍生转座**（ROUTE: TldR–TniQ） | TldR ~300–350 aa + TniQ 融合；不依赖宿主 S15 | TAM 依赖；去 CRISPR 化向导 RNA 引导单向转座 | 质粒在靶 86%–99%，染色体 58%–83%；nAniI 融合将共整合体由 ~40% 降至 <4% | 从头构建 TldR 驱动转座系统，并揭示 TniQ–TnsC 界面门控减脱靶 |
| **07** | [[07_Skopintsev_极简RNA引导核酸酶设计_精读笔记\|Skopintsev & Doudna (2026) Science]] | **AI 合成 OMEGA**（SynTnpB） | ~46 kDa 极简合成核酸酶；**单 AAV 适配** | 与天然序列一致性低至 77%；保留/优化 TAM 与 R-loop 动态 | EMX1 活性提升 3.8 倍，RUNX1 达 44%；2.8 Å Cryo-EM 捕获 TAM 中间态 | ESM-IF1 逆向折叠耦合进化保守度与共进化掩码 + REC/NUC 双叶重组 |
| **08** | [[08_Xiao_TnpB衍生系统基因抑制结构遗传解析_精读笔记\|Xiao, Chang & Sternberg (2026) bioRxiv]] | **OMEGA 驯化阻遏子**（*E. faecalis* TldR） | 356 aa；**单 AAV 适配** | TAM 依赖；极短 9 nt 引导区；无外源抑制域 | 3.1 Å / 3.37 Å Cryo-EM；原生致病菌内精准抑制 `oppA` 重塑转运谱 | 揭示 TnpB 驯化为天然转录因子的“四重结构安全锁”演化机制 |
| **09** | [[09_Yoon_非连续RNA引导DNA识别密码_精读笔记\|Yoon & Doudna (2026a) bioRxiv]] | **前 CRISPR / VIPR**（Vipr–vrRNA） | 单亚基 ~20 kDa RAMP 同源蛋白（寡聚丝状体） | **无 PAM**；`GGY`+`NN` 交替，执行 **1 nt 跳跃**非连续密码 | 双链无偏好结合与转录抑制；跳跃位点对齐 CDS 密码子第 3 位摆动碱基 | 发现前 CRISPR 非连续 RNA 引导 DNA 识别密码，天然抗同义突变逃逸 |
| **10** | [[10_Yoon_三链体驱动VIPR非连续RNA识别_精读笔记\|Yoon, Brohawn & Doudna (2026b) bioRxiv]] | **前 CRISPR / VIPR**（SUSP1 / *P. fulva* Vipr） | 单亚基 ~20 kDa（6→5 亚基/圈右手螺旋丝） | **无 PAM**；`NN-x-NN` 非连续配对；无 Hoogsteen 氢键几何三链体 | 21 套 2.30–3.53 Å Cryo-EM 结构，解析组装至成熟 R-loop 全轨迹 | 揭示 72 Å→66 Å 螺旋收缩与靶标链局部旋转交接（handoff）解旋机制 |

## 2. 认知演化链条与系统关系图谱

```mermaid
flowchart TB
    A["经典 CRISPR-Cas 痛点<br/>(大分子量 / 严格 PAM / 单链连续配对)"] --> B["分支一：OMEGA / TnpB 祖先型转座体系"]
    A --> C["分支二：TIGR-Tas 双间隔无 PAM 体系"]
    A --> D["分支三：VIPR 前 CRISPR 非连续密码体系"]

    B --> B1["天然双功能与演化驯化<br/>(05 IStron 热力学互斥 / 08 TldR 四重安全锁)"]
    B --> B2["工程化与从头重塑<br/>(01 ISDge10 双模式 / 06 ROUTE 转座 / 07 SynTnpB AI 设计)"]

    C --> C1["双间隔切割与切口开关<br/>(02 SpTasH 全周期结构 / 03 单错配 MM5 锁止切口酶)"]
    C --> C2["生态拓展与无切割抑制<br/>(04 TIGRFinder 茎环协同演化 / CsTasR & MbTasA 转录抑制)"]

    D --> D1["识别范式颠覆<br/>(09 1 nt 跳跃密码对齐摆动碱基 / 抗同义突变逃逸)"]
    D --> D2["三链体物理机制<br/>(10 21 套 Cryo-EM 揭示螺旋收缩与靶标链局部交接)"]
```

本专题 10 篇文献在分子认知上构成四层递进突破：
1. **从“庞大免疫复合体”回溯至“超紧凑转座子祖先”并突破天然序列边界**：[[01_Oh2026_双模式转录调控与DNA编辑_精读笔记|Oh2026]] 以 1173 bp 的 ISDge10 TnpB 解决单 AAV 递送并借由 10 nt/20 nt ωRNA 长度实现“切割-调控”无缝切换；[[05_Mortman_大规模突变解析双模式机制_精读笔记|Mortman2026]] 与 [[08_Xiao_TnpB衍生系统基因抑制结构遗传解析_精读笔记|Xiao2026]] 从天然 IStron 与 TldR 中揭示了 RNA 热力学开关与结构安全锁；[[06_Peters_从头设计向导RNA引导TnpB转座_精读笔记|Peters2025]] 与 [[07_Skopintsev_极简RNA引导核酸酶设计_精读笔记|Skopintsev2026]] 则进一步跳出自然进化模板，分别实现 TldR 驱动的去 CRISPR 化大片段转座（ROUTE）与低至 77% 序列一致性的 AI 合成核酸酶（SynTnpB）。
2. **从“单链 PAM 依赖”跨越至“双间隔反平行无 PAM 识别”**：[[02_Yang2026_TIGR_TasH双间隔切割分子基础_精读笔记|Yang2026]] 与 [[03_Zhou2026_单错配诱导核酸酶转切口酶机制_精读笔记|Zhou2026]] 围绕同源二聚体 SpTasH 构建了原子级机制闭环——既无需 PAM，又能通过 Box C 碱基开关或中心单错配（MM5）将双链核酸酶精准锁定为单链切口酶；[[04_TIGR_Tas_RNA引导转录抑制_精读笔记|Xu2026]] 则证明该家族在自然界同样分化出无核酸酶切割的茎环型转录抑制分支（CsTasR / MbTasA）。
3. **从“连续碱基配对”颠覆为“1 nt 跳跃非连续密码 + 几何三链体”**：[[09_Yoon_非连续RNA引导DNA识别密码_精读笔记|Yoon2026a]] 与 [[10_Yoon_三链体驱动VIPR非连续RNA识别_精读笔记|Yoon2026b]] 姊妹篇发现的 VIPR 系统，打破了数十年来“RNA 引导识别必须连续配对”的分子生物学教条，展示了原核与噬菌体在 CRISPR 出现之前如何借由 RAMP 螺旋丝状体与几何三链体克服热力学劣势并抵御同义突变逃逸。

## 3. 四组核心易混概念辨析

> [!warning] 科研与阅读高频易混点对比
> 1. **TnpB vs TldR vs SynTnpB（同源谱系的功能与设计分化）**：**TnpB** 是 IS200/IS605 转座子编码的天然活性 RuvC 核酸酶（约 390–410 aa，依赖 TAM 与 ωRNA 切割 dsDNA）；**TldR** 是自然界经由催化三联体退化、ZnF 丢失等“四重安全锁”驯化而来的天然失活转录阻遏子（约 300–356 aa，可被进一步改造为 ROUTE 转座系统的定位模块）；**SynTnpB** 则是通过 ESM-IF1 逆向折叠叠加共进化掩码与双叶重组创造的人工合成活性核酸酶，突破了天然同源序列空间（一致性低至 77%）。
> 2. **TIGR-Tas 双间隔反平行配对 vs CRISPR 单间隔 R-loop**：经典 CRISPR-Cas 利用单一连续间隔区配对靶标 DNA 的一条链（TS），释放另一条单链（NTS）形成不对称 R-loop，且高度依赖 PAM 启动双链解旋；而 TIGR-Tas 的 36 nt 成熟 tigRNA 在单个单元内串联 **Spacer A 与 Spacer B**，在同源二聚体界面同步反平行配对靶标 dsDNA 的两条互补链，凭借 $\alpha 4$ 螺旋残基（K211/W203）直接触发**无 PAM 解旋**。
> 3. **VIPR 几何三链体（Geometric Triplex）vs 经典 Hoogsteen 氢键三链体**：传统核酸化学中的 DNA–RNA 三链体依赖第三条链插入双螺旋大沟形成非典型 [[霍格斯汀氢键|Hoogsteen 氢键]]（受限于多聚嘌呤/嘧啶序列）；而 VIPR 复合物中并不存在链间 Hoogsteen 氢键，而是依靠 20 kDa Vipr 单体寡聚形成的右手螺旋蛋白脚手架（由 72 Å 收缩至 66 Å）同时刚性钳制 NTS 与 vrRNA，在空间几何上维持三链共螺距，驱使张力失稳的 TS 碱基局部翻转完成非连续配对。
> 4. **IStron 自我剪接 vs ωRNA 成熟的竞争本质**：IStron 同时编码 I 型自我剪接内含子与 TnpB 的 ωRNA，但单条转录本无法同时完成两种加工——两者并非依赖 TnpB 蛋白竞争结合或转录速度调控，而是由重叠区 **SL5 茎环的固有 RNA 热力学稳定性**直接裁决（提高 SL5 GC 含量即可彻底关闭剪接并保留 DNA 切割），且折叠的 ωRNA 支架会以空间位阻封锁隐蔽 3' 剪接位点以维持 98.14% 的剪接保真度。

## 4. 推荐阅读路径

- **路径 A｜蛋白工程与下一代编辑工具开发者（工程优先）**：[[01_Oh2026_双模式转录调控与DNA编辑_精读笔记|01 Oh2026（单 AAV 双模式 TnpB）]] → [[07_Skopintsev_极简RNA引导核酸酶设计_精读笔记|07 Skopintsev2026（AI 逆向折叠 SynTnpB）]] → [[06_Peters_从头设计向导RNA引导TnpB转座_精读笔记|06 Peters2025（去 CRISPR 转座 ROUTE）]] → [[02_Yang2026_TIGR_TasH双间隔切割分子基础_精读笔记|02 Yang2026（无 PAM 切口开关）]]。
- **路径 B｜结构生物学与 RNA 引导催化机制研究者（机制优先）**：[[02_Yang2026_TIGR_TasH双间隔切割分子基础_精读笔记|02 Yang2026]] → [[03_Zhou2026_单错配诱导核酸酶转切口酶机制_精读笔记|03 Zhou2026]] → [[08_Xiao_TnpB衍生系统基因抑制结构遗传解析_精读笔记|08 Xiao2026]] → [[10_Yoon_三链体驱动VIPR非连续RNA识别_精读笔记|10 Yoon2026b（21 套 Cryo-EM）]]。
- **路径 C｜演化生物学与新型分子系统挖掘者（演化优先）**：[[05_Mortman_大规模突变解析双模式机制_精读笔记|05 Mortman2026（IStron 演化权衡）]] → [[04_TIGR_Tas_RNA引导转录抑制_精读笔记|04 Xu2026（TIGRFinder 协同演化）]] → [[09_Yoon_非连续RNA引导DNA识别密码_精读笔记|09 Yoon2026a（VIPR 前 CRISPR 起源）]]。

