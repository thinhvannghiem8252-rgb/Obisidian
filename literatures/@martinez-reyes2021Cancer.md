---
title: "Cancer metabolism: looking forward"
tags:
  - Literature/TumorMetabolism
  - Topic/ConceptualFramework
authors:
  - "Inmaculada Martínez-Reyes"
  - "Navdeep S Chandel"
journal: "Nature Reviews. Cancer"
year: 2021
published: "2021-10"
doi: "10.1038/s41568-021-00378-6"
status: "精读完成"
related:
  - "[[@deberardinis2016Fundamentals]]"
  - "[[@pavlova2016Emerging]]"
  - "[[@faubert2020Metabolic]]"
  - "[[@pavlova2022Hallmarks]]"
  - "[[@fendt2024100]]"
  - "[[@vasan2020Mitochondrial]]"
  - "[[@bergers2021Metabolism]]"
  - "[[@piskounova2015Oxidative]]"
collections:
  - "肿瘤代谢/1. 顶层综述与学科概念框架"
citekey: martinez-reyes2021Cancer
zotero-key: Y5V3U2NW
zotero_uri: zotero://select/library/items/Y5V3U2NW
---

# Cancer metabolism: looking forward

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/Y5V3U2NW)
> - **PDF 附件**：[Martínez-Reyes and Chandel - 2021 - Cancer metabolism looking forward.pdf](file:///C:/Users/yang/Zotero/storage/N475J5E3/Mart%C3%ADnez-Reyes%20and%20Chandel%20-%202021%20-%20Cancer%20metabolism%20looking%20forward.pdf)
> - **Citekey**：`@martinez-reyes2021Cancer`｜**DOI**：[10.1038/s41568-021-00378-6](https://doi.org/10.1038/s41568-021-00378-6)｜**期刊**：*Nature Reviews Cancer* (2021-10)

## 1. 核心精要与 TL;DR

> [!abstract] 核心命题（One-Sentence Takeaway）
> 2021 年肿瘤代谢研究的中心焦点已从“癌细胞为何行有氧糖酵解”正式转移到**活体肿瘤的时空异质性、非经典信号与表观机制、ROS 化学物种精准分型与铁死亡防御、TME 免疫代谢耦合及转移全级联适应**，并呼吁以“患者突变/影像/微环境分层 + 代谢药物/饮食干预联合标准疗法”重写临床转化范式。

- **从体外走向活体（In vivo precision）**：指出体内 CRISPR 文库筛选（发现血红素与核苷酸在体内比细胞系中更具限速性）、人体/GEMM 同位素示踪共同证明**线粒体复合物 III（泛醇氧化，Ubiquinol oxidation）与天冬氨酸（Aspartate）合成**才是体内实体瘤增殖的真正线粒体限速核心。
- **非经典代谢酶“兼职”功能（Moonlighting）与 LKB1/AMPK 悖论**：揭示糖异生酶 `FBP1`/`FBP2` 可直接入核分别抑制作用于 `HIF` 与 `c-Myc`；同时揭示在 `KRAS` 驱动肺腺癌中，`LKB1` 是强抑癌因子，但传统以为在其下游受控的 `AMPK` 在部分背景下却反而起到**促瘤生存**的反向角色。
- **ROS 的精细化学分流（H2O2 促瘤 vs OH•-PUFA 铁死亡）**：打破“抗氧化剂或促氧化剂笼统有效/有害”的粗放认知，明确区隔低中浓度 `H2O2` 的信号促进作用，以及经 Fenton 反应产生 `OH•` 攻击 `PUFA` 引发的**铁死亡（Ferroptosis）**，系统归纳肿瘤细胞护卫系统（`GPX4-GSH`、`FSP1-QH2`、`DHFR-BH4`、`Squalene` 与单不饱和脂质 `MUFA`）。
- **转移级联的分段代谢开关（图 5）**：转移不再被看作单一事件，而是明确分化为**原发灶渗出前信号促 EMT**（如宿主衰老相关甲基丙二酸 `MMA`）-> **血行播散抵抗高氧失巢死亡**（CTC 抗氧化与一碳 `NADPH`）-> **远端定植组织微环境营养重塑**（肺转移上调丙酮酸羧化酶 `PC`、脑转移依赖 `PHGDH` 丝氨酸与 `FASN` 从头脂合成、淋巴转移摄取油酸对抗铁死亡）。
- **“Box 1 十大核心待破科学问题”定调未来十年**：为本领域系统梳理出从“葡萄糖/氨基酸体外与体内差异”、“线粒体非 ATP 作用”、“致癌代谢物（含 `L-2HG` 与 DNA 修复/PARPi 敏感性）”到“免疫竞争真伪（Reinfeld 髓系占糖假说）”与“饮食调控机制”的十个决定性战区。

```mermaid
flowchart LR
    B1["Box 1: 活体肿瘤代谢十大核心待破问题"] --> M1["1. 体内合成代谢与尿素循环重编程 (ASS1沉默 / CPS1旁路 / 血红素-天冬氨酸限速)"]
    B1 --> M2["2. 非经典酶核内兼职 (FBP1/2) 与 L-2HG/D-2HG 阻断 HR 修复诱发 PARPi 敏感"]
    B1 --> M3["3. ROS 双面性分化: H2O2 增殖信号 vs OH-PUFA 铁死亡与 FSP1/BH4/GPX4 防线"]
    B1 --> M4["4. TME 分化互作: 并非全面营养枯竭, 而见髓系耗糖、Treg 腺苷/TAM 降精氨酸抑制 CD8+ T"]
    B1 --> M5["5. 转移分段适应: MMA 促侵袭 -> CTC 抗氧化 -> 器官特异酶 (PC / PHGDH / FASN)"]
    M1 & M2 & M3 & M4 & M5 --> CL["Fig 6 临床分层转化: (基因突变+影像+TME分型) x (代谢药/饮食 + 标准放化疗/免疫)"]
```

## 2. 领域背景与待破科学问题（Box 1 十大核心追问）

2021 年发表于 *Nature Reviews Cancer* 的这篇展望由代谢通量与线粒体氧化领域权威 Navdeep Chandel 与 Inmaculada Martínez-Reyes 联合执笔，系统回答了自 2016 年“六大标志”以来学界最棘手的分歧：为什么针对单个糖酵解酶或通用抗代谢药在人体实体瘤上屡屡失灵，而研究重心却能迅速在活体代谢示踪、免疫代谢与铁死亡方向开花结果？

**原文 Box 1 提炼的“阐明癌细胞体内代谢的十大未解关键科学问题”**：
1. 为什么体内的实体瘤对**同一癌基因突变**（如 `KRAS`）呈现与体外细胞系显著不同的代谢通路依赖（如肺 NSCLC 中体内的 `PC` 强依赖而非仅依赖谷氨酰胺）？
2. 除去 ATP 产出之外，线粒体在人体活体肿瘤中哪些**非生物能量学功能**（如电子受体再生与天冬氨酸合成、血红素生成、超分子复合物 `Complex I/III` 与 `ROS` 信号）才是不可或缺的限制因子？
3. 糖异生、尿素循环酶在肿瘤中发生广泛重编码（如 `ASS1` 缺失、`CPS1` 激活、`FBP1/2` 兼职核调控）的细胞自主与组织特异进化选择压力是什么？
4. 内源性产生而不涉及基因突变的 **`L-2HG`**（由 `LDHA`/`MDH1`/`MDH2` 在低氧和酸性下催化 `α-KG` 还原产生）与基因突变产出的 **`D-2HG`** 在肿瘤干性维持与 **DNA 同源重组修复（HR）缺陷/PARP 抑制剂增敏** 中的共享和分化机制是什么？
5. 在 `LKB1`/`AMPK` 信号轴的背反效应中，为何缺失抑癌基因 `LKB1` 促进肺癌发生，但 `AMPK` 在体内却多扮演维持肿瘤代谢抗压生存的保护因子？
6. 在高 ROS 压力下，肿瘤细胞如何在激活促增殖 **`H2O2` 信号** 的同时精确避开由自由铁诱导的 **`OH•` 与膜脂质过氧化（铁死亡 Ferroptosis）**？
7. 肿瘤微环境究竟在什么意义上是“真正营养稀缺”的？当 `Reinfeld et al., 2021` 揭示髓系肿瘤浸润细胞比癌细胞吞噬了更多葡萄糖时，TME 中究竟是**竞争主导**还是**细胞程序性摄取分配**与抑制代谢产物堆积（腺苷、犬尿氨酸、精氨酸消耗）主导了 `CD8+ T` 细胞耗竭？
8. 肿瘤转移级联的哪几个精确生化关口（如原发灶出逃前微环境 `MMA` 诱导、循环期失巢抗氧化、或微转移落地后器官营养重构）最具有可干预成药性？
9. 如何结合患者真实饮食营养生理状态（限丝甘、生酮、间歇禁食）精准协同放化疗或免疫检验点疗法，同时防止伤害宿主的正常免疫细胞与激发恶病质（Cachexia）？
10. 哪些**活体无创动态代谢成像或术中微透析/空间代谢组学手段**，能实现按患者代谢亚型进行精准入组分层（图 6）？

## 3. 实验设计、方法学突破与核心机制深解

**一、从体外 CRISPR 到体内/患者原位功能验证（In vivo Anabolism & Mitochondria）**

- **体内功能基因组筛选揭示新限速节点**：体外常规培养因充斥海量营养与氧且不缺维生素/铁，常漏掉真正限速步骤；体内 CRISPR-Cas9 筛选与 GEMM 同位素示踪揭示**血红素合成通路（Haem synthesis，起自线粒体 `Succinyl-CoA`）**及嘌呤/嘧啶合成在体内高度限速，且**线粒体泛醇氧化（Complex III 维持电子流驱动 DHODH 合成嘧啶并支撑 TCA 产出天冬氨酸 `Aspartate`）**比单纯生成线粒体 ATP 对肿瘤增殖更为核心。
- **尿素循环重编向嘧啶“劫道”（图 1b–c）**：正常肝实质细胞通过尿素循环解毒氨，而多种肿瘤发生系统性酶重排以“截留氮原子并灌入核苷酸合成”——
  - **路径 A（`ASS1` 表观沉默，图 1b）**：许多实体瘤下调精氨基琥珀酸合酶 `ASS1`，中断瓜氨酸与天冬氨酸生成精氨基琥珀酸，从而把**高浓度天冬氨酸（↑ Aspartate）蓄积转推至 `CAD`/嘧啶合成路径**（`Rabinovich et al., 2015`）。
  - **路径 B（`KRAS/LKB1` 共突变肺腺癌启用 `CPS1`，图 1c）**：在缺少鸟氨酸转氨甲酰酶（`OTC` 缺失）背景下，线粒体内由 **`CPS1`** 捕获游离 **`NH4+`** 生成大量氨基甲酰磷酸（`↑ Carbamoyl phosphate`）外泄至胞质，反过来直接跳过常规调控直接供给嘧啶从头合成途径；阻断 `CPS1` 引起严重的嘧啶耗竭致死，但正常人肺上皮细胞几乎不表达 `CPS1`，构成极具潜力的精准靶向窗口。

**二、非经典代谢信号与致癌代谢物的双加氧酶阻断（图 2）**

- **代谢酶直接进核“兼职”压制转录因子**：除催促糖异生外，在多种肾癌/肝癌/肉瘤中失表达的果糖-1,6-二磷酸酶 **`FBP1`**（直接结合并抑制核内 `HIFs`，降低 `PDK1`, `GLUT1`, `LDHA`, `VEGF`）与 **`FBP2`**（核内抑制 `Myc` 转录，降低 `NRF1`, `TFAM` 从而限制线粒体 `mtDNA` 生物合成）揭示了糖异生酶的**非催化抑癌作用**（图 2 左）。
- **低氧酸性内源 `L-2HG` 与基因突变 `D-2HG` 的收敛效应（图 2 右）**：除 `mIDH1/2` 制造的 `D-2HG` 外，低氧和微环境酸化可促使 **LDHA、MDH1/2 及 PHGDH** 发生催化副反应将 `α-KG` 还原为 **`L-2HG`**。无论 `D-2HG`、`L-2HG` 还是 `FH`/`SDH` 失活积累的延胡索酸/琥珀酸，都会抑制核内 `TETs`（DNA 去甲基化）与 `JMJDs`（组蛋白 `H3K9me3`/`H3K36me3` 去甲基化）；**关键临床衍生效益**：由于同源重组（HR）DNA 损伤修复依赖 `KDM4` 等 `JMJDs` 酶快速清除损伤位点组蛋白甲基化来招募修复因子，`2-HG`/琥珀酸/延胡索酸积累竟可制造出类似 `BRCA1/2` 缺失的“**同源重组缺陷（BRCAness）**”，促使这类肿瘤细胞对 **PARP 抑制剂（PARPi）高度敏感**（`Sulkowski et al.`）。

**三、活性氧（ROS）物种精细分流与四重抗铁死亡防御（图 3）**

$$
\text{O}_2^{\bullet-} \xrightarrow{\text{SOD1/2}} \text{H}_2\text{O}_2 \xrightarrow{\text{Fe}^{2+} \text{ (Fenton 反应)}} \text{OH}^\bullet + \text{PUFA} \longrightarrow \text{Lipid radical} \longrightarrow \text{Ferroptosis}
$$

- **正负信号与致命过氧化的物理隔离**：`H2O2` 是适度亲电的信号分子，驱动存活、增殖与侵袭；但若遇到胞内不稳定 `Fe2+` 发生 Fenton 反应产生极高反应活性的 **`OH•`**，会从膜磷脂多不饱和脂肪酸（**PUFA**）夺氢引发链式脂质自由基生成与**铁死亡（Ferroptosis）**。
- **四层协同抗铁死亡网络**：除了依赖 `xCT/CD98hc`（SLC7A11/SLC3A2）换入胱氨酸合成 **GSH** 并驱动 **`GPX4`** 清除脂质过氧化物外，本综述专门整合了三大不依赖 GSH 的平行免疫盾牌：**`FSP1–CoQ10 (QH2)`** 质膜还原系统、**`BH4`（四氢生物蝶呤）** 自由基捕获系统、以及富含**单不饱和脂肪酸（`MUFA`）**、胆固醇前体 **角鲨烯（`Squalene`）** 与 **维生素 E** 对多不饱和链的物理稀释与阻断。

**四、TME 互作重新审视与转移级联三部曲（图 4–5）**

- **从单细胞能量竞争到细胞亚群代谢编程（图 4）**：`Reinfeld et al., 2021` 利用正电子示踪发现 TME 中**髓系巨噬细胞/TAM 摄取单糖的速率高于癌细胞本身**，并非所有养分均如早期设想那样被癌细胞耗光导致 T 细胞“饿死”。相反，`CD8+ T` 细胞功能受损更受限于：**肿瘤微酸环境与局部高乳酸抑制**、肿瘤高耗甲硫氨酸（经肿瘤细胞高表达 `SLC43A2` 抢夺）致 T 细胞组蛋白甲基化崩塌、**Treg** 生成强抑制信使 **腺苷（Adenosine）**、以及 **TAM** 表达精氨酸酶导致局部 **精氨酸耗竭（↓ Arginine）** 与肿瘤释放 **犬尿氨酸（Kynurenine）**。
- **转移三步关口的非对称脆弱性（图 5）**：① **原发灶渗入（Intravasation）**：老年宿主血液升高积聚的 **甲基丙二酸（MMA）** 诱导 SOX4 促进上皮-间质转化（EMT）；② **血行期存活（CTCs）**：在血液中脱离 ECM 锚定伴随极度 ROS 危机，细胞借助聚团（CTC clusters）诱导缺氧与抗铁死亡机制（如高表达一碳/谷胱甘肽酶及经淋巴道先摄取抗过氧化油酸，详见 `[[@ubellacker2020Lymph]]`）；③ **远端器官适应性定植**：由于不同转移靶器官液相营养组截然不同，转移细胞须切换基因与酶程序，例如肺微环境高丙酮酸迫使乳腺癌肺转移依赖 **`PC`（丙酮酸羧化酶）**，脑脊液极度匮乏丝氨酸/脂质迫使脑转移强依赖 **`PHGDH`** 与 **`FASN`**。

## 4. 原文核心机制比较、转移适应路径与临床协同矩阵表

**表 1：肿瘤中常见代谢“非经典功能 / 兼职机制”与致癌/抑癌反向悖论汇总**

| 代谢酶 / 代谢物 | 经典代谢生化职责 | 非经典功能 / 病理信号悖论 | 下游细胞决定性结局 | 潜在精确治疗启示 |
| :--- | :--- | :--- | :--- | :--- |
| **`FBP1` & `FBP2`** | 胞质糖异生限速酶（果糖-1,6-二磷酸水解） | 入核直接充当转录抑制因子：**FBP1** 阻断 `HIFs`；**FBP2** 阻断 `c-Myc` | 抑制 `PDK1/GLUT1/LDHA/VEGF` 与 `NRF1/TFAM`/线粒体生成 | 肿瘤常丢失 `FBP1/2` 表达；恢复核内非催化抑制功能可抑瘤 |
| **`CPS1`（伴随 `OTC` 沉默）** | 肝脏线粒体尿素循环第一步固定 `NH4+` | 在 `KRAS/LKB1` 共突变肺腺癌中非尿素循环性地向胞质溢流氨基甲酰磷酸 | 直接向嘧啶从头合成灌入多余氮素与碳架 | 靶向 `CPS1` 对 `KRAS/LKB1` 突变肺癌合成致死且不伤正常肺组织 |
| **`ASS1` 表观沉默** | 尿素循环将瓜氨酸 + 天冬氨酸缩合为精氨基琥珀酸 | 人为“阻塞”瓜氨酸-精氨酸循环，留存高浓度游离 `Aspartate` | 驱动大量 **天冬氨酸** 流向嘧啶合成满足高速增殖；并外源精氨酸依赖 | 使癌细胞产生对**精氨酸耗竭酶（如 ADI-PEG20）**的合成营养脆弱性 |
| **`L-2HG` 与 `D-2HG` / 延胡索酸 / 琥珀酸** | `IDH`/`FH`/`SDH` 突变或低氧酸性副反应产生之 TCA 衍生小分子 | 竞争性抑制核内 `α-KG` 依赖双加氧酶 **`TETs` 与 `JMJDs`** | 阻断分化并**诱发同源重组 DNA 修复缺陷（BRCAness）** | 除 `mIDH` 抑制剂外，可探索**与 PARP 抑制剂（PARPi）联合诱杀** |
| **`LKB1` vs `AMPK` 悖论** | `LKB1` 是激活能量感受器 `AMPK` 的经典上游激酶 | 肺腺癌中 `LKB1` 失活加速癌变，但保留 `AMPK` 反而通过适应性代谢挽救癌细胞存活 | 单纯“激活或强抑 AMPK”在不同阶段/驱动突变下效果截然相反 | 须精确区分“防癌起始”与“耐受缺糖生存”阶段后再调控能量传感轴 |

**表 2：肿瘤转移级联各解剖阶段的特异代谢屏障与器官靶向适配（图 5 与正文总结）**

| 转移演化阶段 / 目标器官微环境 | 微环境特异物理/生化挑战 | 癌细胞特异重编程代谢机制与酶节点 | 可联动参考/实证核心文献 |
| :--- | :--- | :--- | :--- |
| **原发灶突破与 EMT 迁移启动** | 基质重构与老化宿主系统因子诱导 | 衰老宿主升高的 **甲基丙二酸（MMA）** 诱导转录因子 `SOX4` 激发侵袭转移表型 | `[[@bergers2021Metabolism]]` |
| **外周血液循环期（CTCs）** | 失巢（ECM 脱离）及极高氧分压导致的爆发性 ROS 与铁死亡 | 激活 **`NRF2`** 与 **一碳/PPP `NADPH`** 抗氧化物；借助多细胞集群（Clustering）减缓氧化与诱发自噬回收 | `[[@piskounova2015Oxidative]]` |
| **经淋巴结中转保护期** | 血液中直接暴露高游离铁导致的脂质过氧化死劫 | 优先在淋巴液中吸纳**油酸（Oleic acid, `MUFA`）**与 `GSH`，降低膜 `PUFA` 比率以抵御随后入血的铁死亡 | `[[@ubellacker2020Lymph]]` |
| **肺实质转移定植** | 肺间质液富含局部丙酮酸、高氧压、氨基酸相对差异 | 高表达 **丙酮酸羧化酶（`PC`）** 借肺环境充沛丙酮酸直接回补 TCA 循环支持胶原羟化与生物合成（`Christen et al.`） | `[[@elia2019Breast]]` |
| **颅内脑实质转移定植** | 血脑屏障阻隔导致脑脊液氨基酸（尤**丝氨酸/甘氨酸**）与脂质极端匮乏 | 强烈依赖内源 **`PHGDH`** 丝氨酸合成及 **`FASN`** 脂肪酸从头合成通路方能在脑内立足 | Ngo et al., 2020（文内引用机制） |

## 5. 全文插图逐帧精析（正文图 1–6）

![Fig1：肿瘤体内生物合成调控与尿素循环截留氮源至嘧啶合成途径](../attachments/Zotero/martinez-reyes2021Cancer/Fig1_Biomass_Metabolic_Signaling.png)

**图 1：支持肿瘤生物量生成的代谢与尿素循环重编机制（Biomass and metabolic signalling）**
- **Panel a（整体合成骨架）**：浓缩展示细胞外胰岛素/生长因子触发 `RTK-PI3K-AKT-mTORC1`、以及 `Myc` 并行驱动葡萄糖（`PPP`, `One-carbon metabolism`, 糖酵解）、谷氨酰胺（`GLS` -> `α-KG`，箭头双向并标注 `RC` 代表还原羧化）和乙酸（`ACSS2`）输入；值得注意的是本图特意在线粒体 `Succinyl-CoA` 下方突出标注了源自体内 CRISPR 筛选验证必需的 **Haem synthesis（血红素合成）** 与出胞至核苷酸的 **Aspartate**，准确呈现 Chandel 课题组“体内线粒体核心产物导向合成”的立场。
- **Panel b（`ASS1` 沉默导致的尿素循环断流旁路）**：肿瘤中红色斜杠划掉 **`ASS1`** 后，线粒体输出的草酰乙酸衍生天冬氨酸无法转为精氨基琥珀酸，造成 **`↑ Aspartate`** 蓄积（虚线箭头流向红色框 **Pyrimidines**），同时残余瓜氨酸经 `NOS` 生成 `NO` 和多胺维持局部信号。
- **Panel c（`KRAS/LKB1` 共突变肺肿瘤 `CPS1` 截氨通路）**：线粒体内 `OTC` 失活（红色虚线叉掉）但高表达 **`CPS1`**，将线粒体毒性铵根离子（`NH4+`）转化为高水平氨基甲酰磷酸（`↑ Carbamoyl phosphate`）直接穿越线粒体膜外泄入 **Pyrimidines** 合成途径，而胞质精氨酸经 `ARG` 转化为尿素与鸟氨酸，维持 **Polyamines** 供应。

![Fig2：糖异生酶核内兼职（FBP1/FBP2）及致癌代谢物（L-2HG/D-2HG）阻断表观与 DNA 修复机制](../attachments/Zotero/martinez-reyes2021Cancer/Fig2_NonCanonical_Metabolic_Signaling.png)

**图 2：代谢的非经典功能——酶核内兼职与双加氧酶抑制机制（Non-canonical mechanisms in cancer metabolism）**
- **左框（糖异生酶的核内兼职 Moonlighting roles）**：正常情况下 **`FBP1`** 和 **`FBP2`** 在胞质中催化糖异生逆转；而在右侧核内（Nucleus），`FBP1` 可直接结合并红叉阻断 **`HIFs`** 抑制下游 **`PDK1, GLUT1, LDHA, VEGF`**，而 `FBP2` 直接抑制 **`Myc`** 阻断 **`NRF1` 与 `TFAM`** 转录从而降低线粒体 `mtDNA` 复制与生物发生——揭示糖异生酶以“非催化结合阻断剂”抑癌的全新范式。
- **右框（广谱 `2-HG`/琥珀酸/延胡索酸共扼作用与 DNA 修复缺陷）**：全面呈现 `2-HG` 两个立体异构体的差异产生渠道：**`D-2HG`** 由线粒体 **`mIDH2`** 或胞质 **`mIDH1`** 突变新酶产生；**`L-2HG`** 则无需酶突变，可由野生型 **`PHGDH`、`LDHA`、`MDH1` 或 `MDH2`** 在微环境缺氧或酸性条件驱动下还原 `α-KG` 生成！它们与线粒体 **`SDH`/`FH`** 突变蓄积的琥珀酸、延胡索酸汇合，同步抑制核内 **`TETs`（DNA 去甲基化）** 与 **`JMJDs`（组蛋白去甲基化）**——并在图最下方用双链断裂 DNA 图样明确标注：**抑制 `JMJDs` 直接诱发 DNA 损伤与同源重组修复（HR）障碍**，解释了这类代谢突变肿瘤为何对 PARP 抑制剂高度敏感。

![Fig3：活性氧物种精确化学分化——H2O2 促增殖信号 vs OH• 触发铁死亡及四重细胞防御](../attachments/Zotero/martinez-reyes2021Cancer/Fig3_Biology_of_ROS_in_Cancer.png)

**图 3：肿瘤细胞内 ROS 化学物种谱系与抗铁死亡防御全图（Biology of ROS in cancer cells）**
- **左中氧化通路精确路径**：线粒体和细胞膜 **NOX** 产生超氧阴离子 **`O2•-`**，经过氧化物酶 **`SOD1`** 转化为低毒信号信使 **`H2O2`**，通过 **Redox signalling** 推动下游 **Survival / Proliferation / Invasion**，而受 **`PRXs`**（依托 `NADPH`/`GSH` 还原力）精密阻断以防失控。
- **右上 Fenton 致命分支与铁死亡防御盾**：未被清除的多余 `H2O2` 一旦结合游离亚铁离子（`Fe2+ -> Fe3+`）发生 Fenton 反应，即生成攻击力极强的羟自由基 **`OH•`**，从多不饱和脂肪酸（**PUFA**）夺氢制造 **Lipid radical**，最终击穿双分子层脂膜（右上破损细胞膜图标）触发 **Ferroptosis / Cell death**。图明确汇总了四路共同封堵脂质自由基链式反应的胞内防线——**`GPX4`（依赖来自 `xCT/CD98hc` 换入胱氨酸转化的 `GSH`）、`BH4`、还原型泛醇 `QH2`（经 `FSP1` 再生）、`squalene`（角鲨烯）以及高占比 `MUFA` 与 `Vitamin E`**，并标注 **`TIGAR`** 与 **`NRF2`（受 `KEAP1` 抑制）**共同提升胞内 `NADPH` 和 `GSH` 水库。

![Fig4：肿瘤微环境细胞营养复用、应急回收与多因子免疫压制矩阵](../attachments/Zotero/martinez-reyes2021Cancer/Fig4_TME_Metabolic_Crosstalk.png)

**图 4：肿瘤微环境内细胞间代谢对话与 CD8+ T 细胞耗竭网络（Metabolic crosstalk within the TME）**
- **左框生态构型**：肿瘤内部穿插异常血管（Vasculature）、**CAF**、**ECM**、**TAM**、**NK cell**、**DC**、**Treg** 与效应 **T cell** 与大量细胞因子（Cytokine），结构松散混杂。
- **中框癌细胞应急拾荒机制**：面临外周与基质竞争营养，癌细胞通过 **Macropinocytosis** 与 **`AMPK -> Tfe3 -> Autophagy`** 激活溶酶体降解途径回收氨基酸/谷氨酰胺，结合外源 **BCAAs**（补给 Succinyl-CoA）和 **Acetate**（补给 Acetyl-CoA）保卫核心核苷酸（Nucleotide synthesis）与 ATP 循环。
- **右框抑制 `CD8+ T cell` 的三重外源围剿**：① 分泌 **Kynurenine** 激活并扶持右上粉色 **Treg 细胞**，后者大量释放免疫抑制信号 **Adenosine**；② 中层微环境固有物理化学压力（**Nutrient depletion, Hypoxia, Acidosis**）；③ 癌细胞流出 **Lactate** 驯化右下蓝紫色巨噬细胞（TAM）消耗局部精氨酸（**`↓ Arginine`**），三重夹击彻底使右端黄色效应 **`CD8+ T cell`** 失去杀伤能力。

![Fig5：肿瘤转移演化三大独立阶段的时空代谢开关](../attachments/Zotero/martinez-reyes2021Cancer/Fig5_Metabolic_Regulation_Metastasis.png)

**图 5：代谢调控肿瘤转移全级联示意图（Metabolism regulates multisteps of metastasis）**
- **第一步（Intravasation，渗出突破基底膜）**：原发肿瘤受局部或全身特定代谢物信号驱动（明确举例 **`e.g. MMA`**，甲基丙二酸）推动侵袭与穿过上皮细胞（Epithelial cell）入血。
- **第二步（Circulating tumour cells，血液循环期生存）**：进入红色血管内皮通道的 CTCs（循环肿瘤细胞）完全脱离基质并暴露在高氧氧化压力中，极大依赖于特异性 **Metabolism promoting survival**（抗氧化防御体系、抗铁死亡 `GSH/NADPH` 及簇集适应）。
- **第三步（Extravasation & Adaptation to new tissue，渗出与异位定植）**：CTCs 穿出血管抵达次生器官微环境后，能否由微转移长成显性转移灶完全取决于对 **Adaptation to new tissue nutrient availability**（新器官特异性营养构成的适应，如肺依赖 `PC`、脑依赖 `PHGDH/FASN`）的酶系转换效率。

![Fig6：融合驱动突变、诊断成像、微环境与饮食/标准疗法的精准代谢肿瘤治疗闭环](../attachments/Zotero/martinez-reyes2021Cancer/Fig6_Personalized_Cancer_Metabolism_Therapy.png)

**图 6：基于精准分层的个体化肿瘤代谢联合治疗漏斗（Personalized cancer metabolism therapy）**
- **顶层患者精密分层（Patient stratification）**：不再一刀切按“肺癌/肠癌”用药，而是综合三大实时指标——**Driver mutations（驱动癌突变，如 `IDH`/`LKB1`/`KEAP1`）**、**Diagnostic imaging（无创临床代谢/PET/MRS 成像）**与 **Tumour microenvironment（TME 细胞与营养状态）**。
- **中层虚线联合策略框**：左侧 **`Targeting metabolism`** 打破“单细胞吃药”思路，三维叠加 **Intracellular metabolism（靶向胞内特定代谢脆弱性）** + **Organismal metabolism（系统器官生理代谢干预，如胰岛素调控）** + **Diet（靶向饮食营养调节）**；右侧将其与 **`Standard of care`** 中的 **Chemotherapy、Radiotherapy 与 Immunotherapy** 深度耦合。
- **底层出口**：汇聚输出真正具临床可行性的 **Personalized cancer therapy**。

## 6. 学术贡献（优点）与方法/结论局限性（缺点）辩证剖析

| 评价维度 | 突出学术贡献与创新洞见（优点） | 方法局限、适用边界与审慎 critique（缺点/注意） |
| :--- | :--- | :--- |
| **立体解剖体内矛盾悖论** | 极为罕见且犀利地正面指出多项领域“反向悖论”：如 `LKB1` 抑癌与 `AMPK` 护瘤的背反、非突变产生 `L-2HG` 与 DNA 修复缺陷（BRCAness -> PARPi）、以及体内髓系细胞比癌细胞更吸糖的发现，将读者思考深度拉向真实病理复杂度。 | 受限于当时单细胞空间代谢组学尚在起步（详见近年 `[[@najumudeen2025Spatial]]`），2021 版多依赖分选细胞批量流式示踪（FACS-based tracing）及器官切除组织块均值解读，尚无法无失真还原原位细胞间 10 微米尺度代谢物梯度。 |
| **ROS 精准分型与铁死亡合流** | 成功告别“笼统清除或增加 ROS”的早期陷阱，用化学机理彻底理清了 **`H2O2` 信号轴 vs `OH•-Fe2+-PUFA` 铁死亡轴**的物理区隔与四大非冗余解毒屏障（`GPX4`/`FSP1`/`BH4`/`MUFA-Squalene`）。 | 文中提出的“四重铁死亡防线与饮食配合策略”虽极具吸引力，但尚未量化评估正常高灌注器官（如心脏、肾脏、神经元对铁死亡及谷氨酰胺/精氨酸枯竭的长期毒性阈值），实际成药需慎防正常脏器铁死亡损伤。 |
| **分期分阶段转移临床指引** | 把肿瘤转移解构为具有截然不同代谢瓶颈的三阶段（EMT -> 血行氧化 -> 异位器官营养适应），并绘制出融合影像、饮食与标准治疗的分层转化路线（图 6），指导性强。 | 图 6 的临床分层框架理想度高，但在现实临床试验操作中，如何实时测定患者体内肿瘤的 TME 局部精确营养含量并同步执行严苛且患者耐受度高的长期饮食限制，仍面临严峻的生物样本获取和患者依从性障碍。 |

## 7. 跨文献学术演化链条与双语核心术语表

- **学术演进节点**：
  - 本篇是 Chandel 团队在 2016 年综述 [[@deberardinis2016Fundamentals]] 与 DeBerardinis 2020 年 [[@faubert2020Metabolic]] 之基础上，吸纳 2017–2021 年关键原始突破后的全面升华：包括 [[@hui2017Glucose]]（循环乳酸主要碳源论）、[[@vasan2020Mitochondrial]]（线粒体电链/电子受体本质）、[[@reinfeld2021Cellprogrammed]]（髓系耗糖分化）、[[@leone2020Metabolism]]（T 细胞代谢激活）及 [[@elia2019Breast]] / [[@ubellacker2020Lymph]] / [[@bergers2021Metabolism]]（转移阶段代谢可塑性）。
  - 其系统化展望直接启发了后继两篇收官综合述作：[[@pavlova2022Hallmarks]] 对十大特征的精炼定型，以及 [[@stine2022Targeting]] / [[@fendt2024100]] 对如何破解代谢成药性障碍的深层探索；同时其重点强调的 `2-HG` 临床成药性在 2023 年 III 期临床试验 [[@mellinghoff2023Vorasidenib]]（Vorasidenib 治疗 IDH 突变脑胶质瘤）取得了里程碑验证！

**表 3：双语核心术语对照表**

| 英文原词（原文/领域标准） | 简体中文规范译名 | 核心概念边界与说明 |
| :--- | :--- | :--- |
| Moonlighting enzyme | 兼职代谢酶 | 指代谢酶独立于自身经典催化反应之外，直接入核调控基因转录/信号蛋白结合的非经典功能（如 `FBP1/2`） |
| L-2-hydroxyglutarate (L-2HG) | 左旋-2-羟基戊二酸 | 无需酶突变、由 `LDHA`/`MDH1/2` 在缺氧酸性应激下直接催化生成的 `α-KG` 还原拮抗分子，区别于突变产生的 `D-2HG` |
| BRCAness / HR deficiency | BRCA 样表型 / 同源重组修复缺陷 | 由 `2-HG`/琥珀酸/延胡索酸抑制 `JMJDs` 引起类似 `BRCA1/2` 突变的修复漏洞，可被 PARP 抑制剂合成致死 |
| Ferroptosis | 铁死亡 | 依赖胞内游离铁（`Fe2+`）与多不饱和脂肪酸（`PUFA`）发生 Fenton/脂质自由基链式崩溃的新型调节性细胞死亡 |
| Ubiquinol oxidation | 泛醇氧化（复合物 III 功能） | 线粒体呼吸链复合物 III 再生辅酶 Q（CoQ），被证明是支撑天冬氨酸与 `DHODH` 嘧啶合成的体内限速必要环 |
| Nutrient partitioning | 肿瘤微环境营养分配分化 | 指不同 TME 细胞类型受内在遗传转录程序预设偏好性摄取不同养分，而非简单全面饥饿厮杀（如髓系喜糖/癌细胞喜 Gln） |

## 8. 主动回忆自测题（含折叠解析）

> [!question] Q1：为什么在体内实体瘤中，线粒体呼吸链对癌细胞增殖的必要贡献往往不是“产 ATP”，而是维持“泛醇氧化（Complex III）”与“天冬氨酸生成”？（结合图 1 与原文要点）
> 请阐明当复合物 III 阻断后细胞增殖停滞的根本代谢瓶颈及挽救条件。
>
> [!success]- 点击展开参考答案与机制解析
> - **生化机理**：即使当线粒体被抑制或电子传递链（ETC）被部分阻断时，活性活跃的糖酵解仍可在细胞质内产生充足的 ATP 维系生存；然而，线粒体呼吸链核心功能之一是充当**电子倾倒库（Electron sink）**：① 维持 `NAD+/NADH` 比值以驱动线粒体 `TCA` 顺转经苹果酸脱氢酶合成**草酰乙酸 -> 天冬氨酸（Aspartate）**（供嘌呤/嘧啶环组装）；② 泛醇氧化环节（由 **Complex III** 催化 `QH2 -> Q`）为定位于线粒体内膜的嘧啶合成关键酶 **DHODH** 源源不断提供电子受体 `CoQ`！
> - **实验实证**：如作者团队在 *Nature* (2020) 所证实，如果基因敲除复合物 III，肿瘤完全停滞生长；而如果仅外源性回补表达一种不产 ATP、单纯只负责氧化 `QH2 -> Q` 的海洋酵母替代氧化酶（AOX），竟然就足以全面挽救肿瘤在动物体内的增殖能力！

> [!question] Q2：肿瘤细胞常常沉默或丢失尿素循环关键酶（如 `ASS1` 或 `OTC`），反而高表达 `CPS1`，这分别基于什么代谢动力学利益？（对比图 1b 与 1c）
> 请说明这两种重编程各自在氮素转流向和临床合成脆弱性上的差异。
>
> [!success]- 点击展开参考答案与机制解析
> - **`ASS1` 表观沉默（图 1b）**：`ASS1` 负责将线粒体输出的天冬氨酸和瓜氨酸合成精氨基琥珀酸；肿瘤沉默 `ASS1` 等于在尿素循环中段拉闸，使得原本用于造尿素排出体外的昂贵氮载具**天冬氨酸（Aspartate）**大幅积聚，经 **CAD** 转灌向**嘧啶从头合成**。脆弱性在于此类肿瘤无法内源合成精氨酸，因而对细胞外**精氨酸耗竭药物（如 ADI-PEG20）高度敏感**。
> - **`OTC` 缺失配对 `CPS1` 激活（图 1c）**：在 `KRAS/LKB1` 突变非小细胞肺癌中，`CPS1` 在线粒体内消耗 `NH4+` 生成大量氨基甲酰磷酸，但由于下游 `OTC` 缺失无法转向瓜氨酸，高水位的**氨基甲酰磷酸**被迫反向穿梭出线粒体直接涌入胞质嘧啶合成通道。由于正常成年肺组织极少依赖此旁路，抑制 `CPS1` 可精准对 `KRAS/LKB1` 肺癌构成致命打击。

> [!question] Q3：为什么无需携带 `IDH1/2` 突变，严重缺氧或酸化的普通实体瘤也可以蓄积大量 `2-HG` 进而诱导对 PARP 抑制剂的敏感性？（结合图 2 右分析立体异构体差异与表观调控轴）
> 请写出非突变源生成 `L-2HG` 的主要催化酶以及与 DNA 修复关联的核心组蛋白酶家族。
>
> [!success]- 点击展开参考答案与机制解析
> - **`L-2HG` 的内源合成路径（图 2 右）**：突变体 `mIDH1`/`mIDH2` 产生的是右旋 **`D-2HG`**；但在缺氧或酸性微环境中，肿瘤细胞内的常规代谢脱氢酶 **`LDHA`、`MDH1`、`MDH2`**（甚至 `PHGDH`）发生催化的“混杂还原反应”，直接消耗 NADH 把过高的 `α-KG` 还原为左旋异构体 **`L-2HG`**。
> - **PARPi 敏化分子机制**：无论是 `D-2HG`、`L-2HG`，还是 `SDH`/`FH` 失活累积的琥珀酸、延胡索酸，都可以竞争性压制 `α-KG` 依赖型双加氧酶超家族中的组蛋白赖氨酸去甲基酶 **`JMJDs`（如 `KDM4`）**。DNA 双链断裂后，受损部位须依靠 `JMJDs` 清除 `H3K9me3` 标志以暴露位点并招募同源重组修复（HR）复合物；被 `2-HG` 等抑制后造成人为的“**HR 修复缺陷（BRCAness）**”，从而使癌细胞在临床中对 **PARP 抑制剂**产生显著合成致死效应。

> [!question] Q4：根据图 3 与图 5，癌细胞在血行转移期为何极易发生脂质过氧化死劫（Ferroptosis）？细胞是如何在保留促增殖 `H2O2` 信号的同时精准防堵脂质崩溃的？
> 请列举原文汇总的四条抗铁死亡独立防线及淋巴转移中的油酸策略。
>
> [!success]- 点击展开参考答案与机制解析
> - **生理矛盾与精准隔离**：在原发灶阶段，癌细胞依赖适度 `H2O2` 进行氧化还原因子共价信号放大促进生长；但一旦失去基质锚定进入高氧血液循环成为 CTCs，多余 `H2O2` 在游离亚铁 `Fe2+` 催化 Fenton 反应下转化成剧烈自由基 `OH•`，夺取磷脂链中不饱和 **`PUFA`** 氢原子激发链式脂质过氧化导致**铁死亡**。
> - **四重免疫盾牌防线（图 3）**：① 经典轴：**`xCT/CD98hc` 摄取胱氨酸合成 GSH 驱动 `GPX4`**；② **`FSP1–CoQ10 (QH2)`** 在质膜直接再生抗氧化泛醇；③ **`BH4`（四氢生物蝶呤）** 直接捕获脂自由基；④ **饮食与淋巴微环境适应性重组**——例如肿瘤先走淋巴管时高度摄取非易氧化的单不饱和脂肪酸 **油酸（`MUFA`）** 及角鲨烯（`Squalene`），以化学结构物理稀释易于过氧化的 `PUFA` 比例（`[[@ubellacker2020Lymph]]`）。

> [!question] Q5：Reinfeld et al. (2021) 等人在 TME 免疫代谢研究中的颠覆性发现，如何修正了早期“癌细胞吞噬光葡萄糖导致 CD8+ T 细胞饿死”的传统设想？（结合图 4）
> 请指出真实微环境中抑瘤 T 细胞受抑制的核心代谢因素。
>
> [!success]- 点击展开参考答案与机制解析
> - **核心观念修正**：传统观点认为肿瘤组织是单一的碳源贫瘠战场，癌细胞高耗葡萄糖直接把周边浸润 T 细胞“饿废”。但利用体内放射性同位素示踪分选实验揭示：肿瘤组织液中其实依然存在可观的可及葡萄糖，甚至**肿瘤内浸润的髓系免疫细胞（尤其是 TAM）在单细胞层面摄取葡萄糖的能力远超肿瘤上皮细胞本身**，而癌细胞在肿瘤体内反而更多将谷氨酰胺与脂质偏好分配至自身通路——即存在**细胞内源性程序化营养分配分化（Nutrient partitioning）**。
> - **T 细胞真实失活根源（图 4 右）**：对抗肿瘤 `CD8+ T` 细胞造成决定性打击的，并非简单的局部单糖彻底断绝，而是多重主动压制信号与局部稀缺协同：① `Treg` 分泌强免疫抑止剂**腺苷（Adenosine）**；② `TAM` 表达高精氨酸酶造成微环境**精氨酸耗竭（↓ Arginine）**；③ 癌细胞高耗甲硫氨酸（抢夺 T 细胞表观必需 `SAM`）并大量排泄**乳酸与质子（Acidosis）**及**犬尿氨酸（Kynurenine）**，结合局部**缺氧（Hypoxia）**最终联手耗竭杀伤性 T 细胞。

## 9. PDF 高亮批注同步区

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
