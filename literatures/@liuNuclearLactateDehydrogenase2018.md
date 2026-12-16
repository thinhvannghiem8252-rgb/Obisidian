---
title: Nuclear lactate dehydrogenase A senses ROS to produce α-hydroxybutyrate for HPV-induced cervical tumor growth
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/氧化还原
- 表观遗传/组蛋白甲基化
- 非经典酶功能/核内LDHA
- 病毒致癌/HPV宫颈癌
- 文献精读/NatureCommunications
authors:
- Yuan Liu
- Ji-Zheng Guo
- Ying Liu
- Kui Wang
- Wencheng Ding
- Hui Wang
- Xiang Liu
- Shengtao Zhou
- Xiao-Chen Lu
- Hong-Bin Yang
- Chenyue Xu
- Wei Gao
- Li Zhou
- Yi-Ping Wang
- Weiguo Hu
- Yuquan Wei
- Canhua Huang
- Qun-Ying Lei
journal: Nature communications
year: 2018
doi: 10.1038/s41467-018-06841-7
status: 精读完成
related: []
collections:
- 肿瘤代谢
citekey: liuNuclearLactateDehydrogenase2018
zotero-key: JSPS4T4J
zotero_uri: zotero://select/library/items/JSPS4T4J
published: '2018'
---

# Nuclear lactate dehydrogenase A senses ROS to produce α-hydroxybutyrate for HPV-induced cervical tumor growth

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/JSPS4T4J)
> - **PDF 附件**：[Liu et al. - 2018 - Nuclear lactate dehydrogenase A senses ROS to produce α-hydroxybutyrate for HPV-induced cervical tum.pdf](zotero://open-pdf/library/items/7MULI6DW)
> - **Citekey**：`@liuNuclearLactateDehydrogenase2018`

---

> [!abstract] 一句话核心结论（TL;DR）
> 高危型 [[人乳头瘤病毒|HPV16/18]] 癌蛋白 **E7** 诱导胞内 [[活性氧|ROS]] 蓄积，促使经典胞质四聚体 [[乳酸脱氢酶A|LDHA]] 解聚为**二聚体**并转位入核；核内二聚体 LDHA 发生⭐==底物偏好翻转==，由催化丙酮酸产乳酸转为催化 **$\alpha$-酮丁酸（$\alpha$-KB）还原生成 $\alpha$-羟基丁酸（$\alpha$-HB）**；局部蓄积的 $\alpha$-HB 促进 LDHA 与组蛋白甲基转移酶 [[DOT1L|DOT1L]] 结合并激活 **H3K79 高甲基化**，一方面经 **LDHA–DOT1L–NRF2 轴** 激活 7 个抗氧化基因以清除致命 ROS，另一方面经 **NRF2 非依赖性 DOT1L 轴** 激活 Wnt 靶基因（*MYC*、*CTNNB1*、*CCND1*），协同保障 HPV 阳性宫颈癌细胞在氧化应激下的存活与增殖。

---

## 1. 研究背景与核心科学问题

宫颈癌是全球女性第三大常见恶性肿瘤（年新发约 52.8 万例，死亡约 26.6 万例），其中约 **95%** 由高危型人乳头瘤病毒（HR-HPV）持续感染引起；HPV16 与 HPV18 分别占宫颈癌病例的 **55%–60%** 与 **10%–15%**。病毒早期癌蛋白 **E7** 是维持宫颈癌恶性表型和病毒复制的核心驱动因子。

在病毒致癌过程中存在一个经典的**氧化还原悖论**：包括 EBV、HCV、HBV 及 HPV 在内的多种致癌病毒都会在宿主细胞中诱发持续的氧化应激（ROS 升高），适度 ROS 有助于提高 HPV16 DNA 整合入宿主角质形成细胞基因组的频率；然而，**过量 ROS 对宿主细胞本身具有致死毒性**。因此，HPV 阳性肿瘤细胞必须演化出一套精密的“感知-解毒-促增殖”耦合机制，才能在高 ROS 环境下不仅存活下来，还保持高速增殖。

另一方面，[[瓦伯格效应|Warburg 效应]] 的关键末端酶 **LDHA** 长期被视为纯粹的胞质糖酵解酶（催化丙酮酸还原为乳酸并再生 $\mathrm{NAD^+}$）。尽管人类蛋白质图谱（Human Protein Atlas）早已在结直肠癌、乳腺癌、前列腺癌、肺癌和肝癌等多种肿瘤中观察到 LDHA 的**细胞核定位**，但**究竟是什么信号驱动 LDHA 入核、入核后的 LDHA 又执行何种非经典功能**，在此之前一直是肿瘤代谢领域的未解之谜。

### 物理与生理直觉类比

可以将 LDHA 想象为一座**“战时可变形的双模式发电与应急指挥站”**：
- **平时（低 ROS 胞质态）**：4 个亚基紧密咬合成大型**四聚体工厂**，在胞质里全速运转“丙酮酸→乳酸”流水线，为细胞高速糖酵解提供动力。
- **战时（高 ROS 警报态）**：HPV E7 引发的 ROS 风暴直接冲散四聚体装配，使其拆分为轻便的**二聚体特种小队**并潜入细胞核“中枢司令部”；拆分后的催化口袋构象重排，改而利用甲硫氨酸代谢副产物 $\alpha$-KB 现场合成信号弹 **$\alpha$-HB**，就近拉响表观遗传警报（招募并激活 DOT1L 写入 H3K79 甲基化），同时下达两道指令——**拉起防空护盾（NRF2 抗氧化程序）**与**启动扩军生产（Wnt 增殖程序）**。

---

## 2. 全局分子通路与生化反应机制

### 2.1 经典催化 vs 非经典催化反应式对比

在生理 pH 条件下，LDHA 均以 $\mathrm{NADH}$ 为氢负离子（$\mathrm{H^-}$）供体催化 $\alpha$-酮酸还原为相应的 $\alpha$-羟基酸，区别仅在于底物碳链长度多出一个亚甲基（$-\mathrm{CH_2}-$）：

- **胞质四聚体 LDHA（经典糖酵解活性，Canonical）**：催化 3 碳 [[丙酮酸|Pyruvate]] 还原为 [[乳酸|Lactate]]

$$\mathrm{CH_3-CO-COOH \;(Pyruvate)} + \mathrm{NADH} + \mathrm{H^+} \xrightarrow{\text{胞质四聚体 LDHA}} \mathrm{CH_3-CH(OH)-COOH \;(Lactate)} + \mathrm{NAD^+}$$

- **核内二聚体 LDHA（非经典抗氧化代谢活性，Noncanonical）**：催化 4 碳 [[α-酮丁酸|α-Ketobutyrate (α-KB)]] 还原为 [[α-羟基丁酸|α-Hydroxybutyrate (α-HB)]]

$$\mathrm{CH_3-CH_2-CO-COOH \;(\alpha\text{-KB})} + \mathrm{NADH} + \mathrm{H^+} \xrightarrow{\text{核内二聚体 LDHA}} \mathrm{CH_3-CH_2-CH(OH)-COOH \;(\alpha\text{-HB})} + \mathrm{NAD^+}$$

> [!note] 底物特异性的阴性对照边界
> 原文明确测试了另外两种潜在非经典底物，均**未检出**催化活性：
> 1. $\beta$-酮丁酸（$\beta$-KB）$\to \beta$-羟基丁酸（$\beta$-HB，一种已知的内源性 HDAC 抑制剂）：在本研究实验条件下未检测到催化活性。
> 2. $\alpha$-酮戊二酸（$\alpha$-KG）$\to \alpha$-羟基戊二酸（$\alpha$-HG，文献报道 LDHA 在**酸性 pH** 下可产生 L-2-HG）：在本研究中性 pH 7.4 条件下亦未检测到该活性。

### 2.2 全通路因果级联图（Mermaid）

```mermaid
flowchart TD
    A["HPV16 / HPV18 E7 癌蛋白"] --> B["线粒体呼吸链 (MitoSOX+) + NOXs (DPIC敏感)"]
    B --> C["胞内 ROS 剧增 (可被 1 mM NAC 清除)"]
    D["外源 H2O2 (10-50 uM)"] --> C
    C --> E["胞质四聚体 LDHA (~158 kDa) 解聚为二聚体 (~70 kDa)"]
    E --> F["非经典途径穿 NPC 入核 (入核率 ~5% -> ~50%)"]
    F --> G["核内二聚体 LDHA 底物翻转: α-KB + NADH -> α-HB + NAD+"]
    G --> H["核内局部 α-HB 蓄积 (~1.6x) 增强 LDHA-DOT1L 结合"]
    H --> I["DOT1L 催化基因体 H3K79 高甲基化 (EPZ004777 3 uM 阻断)"]
    I --> J["分支 A: NRF2 依赖性抗氧化轴 (ML385 10 uM / NRF2 KO 阻断)"]
    I --> K["分支 B: NRF2 非依赖性 Wnt 促增殖轴"]
    J --> L["SOD1 / CAT / GPX1 / NQO1 / PRDX5 / GCLC / HMOX1"]
    K --> M["MYC / CTNNB1 / CCND1"]
    L --> N["清除过量 ROS 维持氧化还原稳态"]
    M --> O["驱动 HPV 阳性宫颈癌细胞增殖与肿瘤生长"]
    N --> O
```

### 2.3 胞质四聚体 LDHA vs 核内二聚体 LDHA 核心特征对比表

| 比较维度 | 胞质四聚体 LDHA（经典模式） | 核内二聚体 LDHA（非经典应激模式） | 原文关键证据与参数 |
| :--- | :--- | :--- | :--- |
| **主导环境与触发条件** | 稳态、低 ROS（HPV 阴性或 NAC 清除 ROS） | 高 ROS 氧化应激（HPV16/18 E7 或 10–50 μM $\mathrm{H_2O_2}$） | Fig. 1c–h, 3a–b |
| **寡聚态与表观分子量** | **四聚体**（凝胶过滤组分 #56–57，约 140–158 kDa） | **二聚体**（组分 #60–61，约 70 kDa）及少量单体（~35 kDa） | 0.025% 戊二醛交联 + Superdex 200（Fig. 3a–e） |
| **亚细胞定位与工程标签** | 胞质滞留（对照模拟突变体：$\mathrm{LDHA^{NES}}$） | 细胞核富集（入核率 ~5% → ~50%；模拟突变体：$\mathrm{LDHA^{NLS}}$） | IF、1.8 M 蔗糖梯度纯核分离（Fig. 1, 2f–g） |
| **主要催化底物与产物** | 丙酮酸（Pyruvate）$\to$ 乳酸（Lactate） | $\alpha$-酮丁酸（$\alpha$-KB）$\to$ $\alpha$-羟基丁酸（$\alpha$-HB） | LC-MS/MS MRM 负离子定量（Fig. 2a–g） |
| **催化活性对比（二聚体 vs 四聚体）** | 产乳酸活性极高（为二聚体的 **>3.8 倍**） | 产 $\alpha$-HB 活性显著升高（为四聚体的 **>1.7 倍**），产乳酸骤降 **>3.8 倍** | 凝胶过滤分离组分体外酶活测定（Fig. 3c） |
| **核内结合伴侣与表观效应** | 不结合 DOT1L；无 H3K79 甲基化上调效应 | 结合 **DOT1L**，局部 $\alpha$-HB 促其催化基因体 **H3K79me1/2/3** | 内源性双向 Co-IP + WB（Fig. 4d–g） |
| **下游转录与生物学功能** | 维持 Warburg 糖酵解供能与 $\mathrm{NAD^+}$ 再生（无应激时足以支持正常生长） | 激活 **NRF2 抗氧化基因（7个）** + **Wnt 靶基因（3个）**，抵御氧化致死并驱动体内成瘤 | 氧化应激克隆形成 + 裸鼠成瘤（Fig. 5–7） |

---

## 3. 核心原理图解拆解（自制高精度原理图）

### 3.1 ROS 传感、四聚体解聚与底物偏好翻转

![liu2018_illust1_ros_tetramer_dimer_switch](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_illust1_ros_tetramer_dimer_switch.webp)

> [!tip] 原理插图导读（图解 1）
> 本图浓缩了全文最核心的生物物理转折——**“构象-定位-催化”三位一体耦合开关**（对应原文 Fig. 1–3）：
> 1. **左侧（胞质低 ROS）**：LDHA 以四聚体（~158 kDa）为主，高效催化 3 碳丙酮酸产乳酸，核内比例仅 ~5%。
> 2. **中间（ROS 传感开关）**：HPV16/18 E7 通过线粒体呼吸链（MitoSOX 阳性）与 NOXs（DPIC 敏感）双源升高胞内 ROS，冲散四聚体为二聚体（HaCaT 中升至 ~1.9×，HT-3 中 ~1.5×）并驱动穿核孔入核（~50%）；1 mM NAC 可完全逆转。
> 3. **右侧（核内高 ROS）**：二聚体 LDHA 的底物偏好发生惊人翻转——经典产乳酸活性下降 >3.8 倍，而非经典产 $\alpha$-HB 活性上升 >1.7 倍，导致纯核与全细胞 $\alpha$-HB 蓄积 ~1.6 倍。

### 3.2 核内 α-HB—DOT1L—H3K79me 与双分支转录重编程

![liu2018_illust2_alpha_hb_dot1l_nrf2_epigenetics](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_illust2_alpha_hb_dot1l_nrf2_epigenetics.webp)

> [!tip] 原理插图导读（图解 2）
> 本图揭示了代谢物信号向染色质表观遗传的转换枢纽及**极易被忽略的下游分流逻辑**（对应原文 Fig. 4–5）：
> 1. **代谢物与组蛋白位点双重专一性**：在四种相关代谢物中仅 $\alpha$-HB 上调 H3K79 甲基化；在六个常见组蛋白甲基化位点中仅 **H3K79** 响应；外源 1 mM $\alpha$-HB 单独即可增强内源 LDHA–DOT1L 互作。
> 2. **关键的 NRF2 依赖 vs 非依赖双分支（Fig. 5g）**：*LDHA* KO 同时阻断 4 个代表基因（*SOD1*、*CAT*、*CTNNB1*、*MYC*）基因体的 H3K79me2，但 ***NRF2* KO 仅阻断抗氧化基因（*SOD1*、*CAT*），却不阻断 Wnt 靶基因（*CTNNB1*、*MYC*）**！这证明 DOT1L 复合物在下游分叉为两条并行通路。
> 3. **排除旁路转录因子**：HIF-1α（*SLC2A1*、*VEGFA*）与 NF-κB（*IL-10*、*TNFB1*）靶基因虽然也受 E7/$\mathrm{H_2O_2}$ 诱导，但**不受 EPZ004777 或 *LDHA* KO 阻断**。

### 3.3 亚细胞定位因果验证矩阵与药理学拯救逻辑

![liu2018_illust3_nls_nes_rescue_logic](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_illust3_nls_nes_rescue_logic.webp)

> [!tip] 原理插图导读（图解 3）
> 本图系统拆解了作者如何用**“定位突变体（WT / NLS / NES）+ 代谢物回补（$\alpha$-HB）+ 三重特异性抑制剂（NAC / EPZ004777 / ML385）”**严格剥离核内非经典功能与胞质经典糖酵解：
> - **核心对照设计**：在无氧化应激时，$\mathrm{LDHA^{WT}}$、$\mathrm{LDHA^{NLS}}$ 与 $\mathrm{LDHA^{NES}}$ 的生长曲线毫无差异（Fig. 6a），证明胞质糖酵解在常规培养下已够用；一旦施加持续 10 μM $\mathrm{H_2O_2}$ 或进入体内裸鼠成瘤微环境，$\mathrm{LDHA^{NES}}$ 立即崩溃，而 $\mathrm{LDHA^{NLS}}$ 展现最强存活与成瘤优势。
> - **充分性闭环**：向 $\mathrm{LDHA^{NES}}$ 细胞外源补充 0.25–1 mM $\alpha$-HB 即可逆转 H3K79me2/3、ROS 水平、10 个靶基因表达及细胞增殖，证明 **$\alpha$-HB 是核内 LDHA 发挥抗氧化保护的直接功能介质**。

### 3.4 体内遗传干预与临床宫颈癌转化证据链

![liu2018_illust4_invivo_clinical_translation](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_illust4_invivo_clinical_translation.webp)

> [!tip] 原理插图导读（图解 4）
> 本图汇总了从异种移植、原位转基因鼠到人临床双队列的三级体内验证：
> - **裸鼠成瘤（Fig. 7a–d）**：8 对裸鼠皮下配对成瘤证实核定位信号直接放大体内肿瘤体积（NLS ~155 mm³ vs NES ~55 mm³），并同步上调瘤体 H3K79me3、NRF2、SOD1 与 MYC。
> - **原位因果敲除（Fig. 7e）**：在 K14-HPV16 转基因小鼠阴道局部递送靶向 E7 的 TALEN 质粒，Day 0 → Day 12 → Day 24 动态追踪显示 E7 消失与核内 Ldha 清零、H3K79me3 衰减完全同步。
> - **临床双队列（Fig. 1a–b, 7f）**：66 例基因分型队列 + 52 例连续切片评分队列均证实 HPV16 E7、核内 LDHA 与 H3K79me3 三者在人原发性宫颈癌中显著正相关。

---

## 4. 逐图逐 Panel 深度精讲与关键参数提取

### 4.1 Figure 1：HPV16/18 E7 通过 ROS 蓄积诱导 LDHA 核转位

![liu2018_fig1](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig1.webp)

在前期筛选中，作者利用 **iodoTMT-126/127 氧化还原蛋白质组学**（厌氧箱裂解标记自由巯基 `-SH`，TCEP 还原后再标氧化态半胱氨酸，Q-Exactive HF LC-MS/MS 定量，PRIDE 编号 `PXD011058`）比较了 HPV 阴性 **C33A**、HPV16 阳性 **SiHa** 与 HPV18 阳性 **HeLa** 细胞的半胱氨酸氧化还原组，筛选出糖酵解关键酶 **LDHA** 为潜在的 HPV 相关氧化还原敏感效应分子。

- **Panel a–b（临床队列 1，n = 66）**：收集自四川省人民医院与四川大学华西第二医院的 66 例宫颈癌标本，经 PCR-RDB 基因分型分为 HPV16 阴性（$n=27$）与 HPV16 阳性（$n=39$）。IHC 半定量评分显示，HPV16 阳性肿瘤中核内 LDHA 主导（$\mathrm{N \ge C}$）的病例比例远高于阴性组（约 86% vs 33%），提示核内 LDHA 与 HPV16 感染高度相关。
- **Panel c–e（PHKs 细胞 E7 过表达与 NAC 逆转）**：在原代人宫颈角质形成细胞（PHKs，第 3–5 代）中逆转录病毒稳定表达 Flag-HPV16 E7 或 Flag-HPV18 E7（也在 HaCaT 和 HT-3 中验证）。结果发现：E7 使 LDHA 入核细胞比例从 **~5%** 飙升至 **~50%**（c, d），同时 CM-H2DCFDA 流式检测显示胞内 ROS 升高至 **~2.0–2.4 倍**（e）；而加入 ROS 清除剂 **1 mM NAC 处理 6 h** 几乎完全逆转了 ROS 升高与 LDHA 入核。
  - *ROS 来源补充验证（Supplementary Fig. 4）*：MitoSOX Red（10 μM）证实 E7 增加线粒体超氧化物生成；NADPH 氧化酶（NOXs）抑制剂 **DPIC** 降低胞内 ROS，说明**线粒体呼吸链与 NOXs 共同贡献了 E7 诱导的 ROS**。
- **Panel f–g（$\mathrm{H_2O_2}$ 剂量依赖性诱导）**：在 HaCaT（以及 HT-3、U2OS、HeLa）中分别以 **0、10、25、50 μM $\mathrm{H_2O_2}$** 处理，LDHA 迅速呈剂量依赖性由胞质转位入核（10 μM 即达 ~50%，25 μM 达 >80%）。
- **Panel h（纯核分离 WB 验证）**：HT-3 细胞经 **10 μM $\mathrm{H_2O_2}$ 处理 6 h**（或随后换液加 **1 mM NAC 延长处理 6 h**），进行核质分离后 WB 检测（Tubulin 为胞质质控、Lamin B1 为核质控），证实全细胞 LDHA 总量不变，但分离核内的 LDHA 随 $\mathrm{H_2O_2}$ 显著富集并被 NAC 逆转。

---

### 4.2 Figure 2：核内 LDHA 获得非经典酶活性并蓄积 α-HB

![liu2018_fig2](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig2.webp)

- **Panel a（双反应模式示意图）**：对比经典反应（Pyruvate $\to$ Lactate）与非经典反应（$\alpha$-KB $\to \alpha$-HB），两者均消耗 $\mathrm{NADH}$ 生成 $\mathrm{NAD^+}$。体外酶活测定体系为：50 mM Tris-HCl (pH 7.4)、20 μM NADH、**2 mM 丙酮酸**（经典）或 **3.3 mM $\alpha$-KB**（非经典），25 °C 下通过荧光分光光度计（Ex 350 nm / Em 470 nm）监测 NADH 衰减，并归一化至 LDHA 蛋白量。
- **Panel b–c（E7 与 $\mathrm{H_2O_2}$ 选择性上调非经典活性）**：在 HaCaT 与 HT-3 细胞中，HPV16 E7 表达（b）或 10 μM $\mathrm{H_2O_2}$ 处理 6 h（c）使 LDHA 的**产 $\alpha$-HB 非经典活性升高 ~1.5 倍**，而经典产乳酸活性无显著升高（或仅微弱波动）；补充 1 mM NAC 6 h 显著回落非经典活性。
- **Panel d–e（LC-MS/MS 靶向代谢组定量）**：采用 AB Sciex 6500 Q-Trap 负离子 MRM 模式同步定量四种代谢物（丙酮酸 `87.0>43.0`、乳酸 `89.0>43.0`、$\alpha$-KB `101.0>57.0`、$\alpha$-HB `103.0>57.0`；标准曲线 0.1–50.0 μM）。在 HT-3 细胞中，HPV16 E7（d）或 10 μM $\mathrm{H_2O_2}$（e）均导致 **$\alpha$-HB 蓄积 ~1.6 倍**，而丙酮酸与乳酸水平无显著变化；1 mM NAC 完全阻断 $\alpha$-HB 上升。
  - *核内代谢物分离验证（Supplementary Fig. 6b–g）*：利用 **1.8 M 蔗糖梯度超速离心（30,000×g，45 min）**纯化细胞核，证实**核内 $\alpha$-HB 同样在 E7/$\mathrm{H_2O_2}$ 下显著蓄积并被 NAC 消除**；而在 *LDHA* KO 细胞中 $\alpha$-HB 蓄积消失，确立 LDHA 的必要性。
- **Panel f–g（WT / NLS / NES 定位回补验证）**：在稳定敲低内源 LDHA 的 HeLa（$\mathrm{HeLa^{shLDHA}}$）细胞中分别回补抗 shRNA 的 Flag-LDHA 野生型（WT）、核定位信号融合体（$\mathrm{LDHA^{NLS}}$，序列 `PKKKRKV`）与核输出信号融合体（$\mathrm{LDHA^{NES}}$，序列 `LQLPPLERLTL`）。结果表明：**强制入核的 $\mathrm{LDHA^{NLS}}$ 表现出最高的非经典产 $\alpha$-HB 活性（~2.0×）与胞内 $\alpha$-HB 蓄积（~1.8×）**，而强制出核的 $\mathrm{LDHA^{NES}}$ 虽保留甚至略升经典产乳酸活性，却完全丧失 $\alpha$-HB 产生活性与蓄积。

---

### 4.3 Figure 3：ROS 破坏 LDHA 四聚体组装并驱动二聚体非经典催化翻转

![liu2018_fig3](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig3.webp)

这是全篇生物化学机制最硬核的一组实验，直接回答了“为什么入核后底物偏好会改变”：

- **Panel a（化学交联测定寡聚态）**：HaCaT 与 HT-3 细胞经 10 μM $\mathrm{H_2O_2}$ 处理 6 h 后，用 **0.025 wt.% 戊二醛（37 °C，30 min，50 mM 甘氨酸终止）**交联并跑 8% SDS-PAGE。结果清晰显示：$\mathrm{H_2O_2}$ 显著削减四聚体条带（~130–170 kDa），同步大幅增加**二聚体（~70–100 kDa）与单体（~40 kDa）**。补充实验（Supplementary Fig. 8a）定量显示 HPV16 E7 使二聚体在 HaCaT 中增加 **~1.9 倍**、在 HT-3 中增加 **~1.5 倍**。
- **Panel b（Superdex 200 Increase 凝胶过滤层析）**：$1 \times 10^7$ HT-3 细胞裂解液以 0.4 mL/min 流速过柱，每 0.25 mL 收集一管（分子质量标尺 158 kDa 与 43 kDa）。正常条件下内源 LDHA 主要分布于高分子量/四聚体组分；经 10 μM $\mathrm{H_2O_2}$ 处理后，LDHA 显著向低分子量的**二聚体组分（#60–64）**迁移。
- **Panel c（分离组分的直接酶活翻转 ⭐）**：直接取凝胶过滤分离出的**四聚体组分（Fraction #56, #57）**与**二聚体组分（Fraction #60, #61）**分别测经典与非经典酶活。结果呈现戏剧性翻转：**与四聚体相比，二聚体组分的非经典产 $\alpha$-HB 活性显著升高 >1.7 倍，而经典产乳酸活性骤降 >3.8 倍**（$p<0.001$）！
- **Panel d–e（NLS vs NES 寡聚态对比）**：在 HEK293T *LDHA* KO 细胞中表达 Flag-WT / NLS / NES 并行交联（d）与凝胶过滤（e）。令人惊讶的是，**$\mathrm{LDHA^{NLS}}$ 组的二聚体组分（#60–63）远多于 $\mathrm{LDHA^{NES}}$ 组**，说明核内微环境与二聚体状态高度偶联。

---

### 4.4 Figure 4：核内 α-HB 经由 DOT1L 介导组蛋白 H3K79 高甲基化

![liu2018_fig4](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig4.webp)

- **Panel a（代谢物特异性筛选）**：前期在 HaCaT 细胞中筛查了 6 种常见组蛋白二甲基化位点（H3K4、H3K9、H3K27、H3K36、H3K79、H4K20），发现 $\alpha$-HB 呈剂量和时间依赖性特异上调 H3K79 甲基化。进一步以 **1 mM** 四种 LDHA 相关代谢物（$\alpha$-HB、$\alpha$-KB、Lac、Pyr）处理 HaCaT 和 HT-3 细胞 **24 h**，**仅 $\alpha$-HB 显著上调 H3K79me1、H3K79me2 与 H3K79me3**（其中 H3K79me3 升幅最突出，达 ~1.6–1.9×）。
- **Panel b–c（$\mathrm{H_2O_2}$ 与 HPV16/18 E7 诱导 H3K79me3）**：10 μM $\mathrm{H_2O_2}$ 处理 6 h（b，1 mM NAC 预处理 1 h 可逆转）或稳定表达 HPV16/18 E7（c，PHKs 与 HaCaT，1 mM NAC 6 h 可逆转）均显著上调 H3K79me2/3。
- **Panel d（定位突变体 + $\alpha$-HB 拯救 + EPZ004777 阻断）**：在 $\mathrm{HeLa^{shLDHA}}$ 回补体系中：
  - 未加药时：以 WT 为 1.00，**$\mathrm{LDHA^{NLS}}$** 使 H3K79me1/2/3 升至 **1.17 / 1.52 / 1.43**；**$\mathrm{LDHA^{NES}}$** 降至 **0.82 / 0.86 / 0.91**。
  - **外源拯救**：向 $\mathrm{LDHA^{NES}}$ 补充 **1 mM $\alpha$-HB（48 h）**，H3K79me1/2/3 恢复至 **0.96 / 1.17 / 1.29**。
  - **DOT1L 抑制剂阻断**：加入 DOT1L 特异性抑制剂 **3 μM EPZ004777（48 h）**后，无论 WT、NLS、NES 还是 NES+$\alpha$-HB 组，H3K79me1/2/3 全部坍塌至 **0.13–0.37**（DOT1L 总蛋白量不变），确证 DOT1L 是 $\alpha$-HB 诱导 H3K79 高甲基化的唯一必需酶。
- **Panel e–g（内源性 Co-IP 揭示 $\alpha$-HB 促 LDHA–DOT1L 互作）**：在 HT-3 和 HaCaT 细胞中，HPV16 E7（e）、10 μM $\mathrm{H_2O_2}$（f）以及**单独添加 1 mM $\alpha$-HB（24 h，双向 Co-IP，g）**均显著增强内源性 LDHA 与 DOT1L 的物理结合，且 E7/$\mathrm{H_2O_2}$ 诱导的结合可被 1 mM NAC 削弱。

---

### 4.5 Figure 5：LDHA–DOT1L–NRF2 轴与 Wnt 分支的双重转录激活

![liu2018_fig5](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig5.webp)

- **Panel a（10 个靶基因 qPCR 谱）**：在 HT-3 细胞中检测了 **7 个抗氧化基因**（*SOD1*, *GPX1*, *NQO1*, *PRDX5*, *CAT*, *GCLC*, *HMOX1*）和 **3 个 Wnt 靶基因**（*MYC*, *CCND1*, *CTNNB1*）。HPV16 E7 表达与 10 μM $\mathrm{H_2O_2}$ 均显著上调绝大多数靶基因（注：$\mathrm{H_2O_2}$ 组 *CTNNB1* 呈 NS，而 E7 组显著上调），且可被 NAC 阻断（Supplementary Fig. 10a–b）。
- **Panel b（ChIP-qPCR 验证基因体 H3K79me2 富集）**：[背景补充] H3K79me2 是 DOT1L 催化、与活跃转录延伸高度相关的基因体（gene body）表观标志。在 HaCaT 细胞中，HPV16 E7 显著提高了 ***SOD1*、*CAT*、*CTNNB1* 与 *MYC* 基因体区**的 H3K79me2 富集度（相对 Input %），1 mM NAC 显著逆转该富集。
- **Panel c（DOT1L 抑制剂筛选出 NRF2 专一性）**：在 HaCaT 细胞中，**3 μM EPZ004777（24 h）** 彻底阻断了 E7 与 $\mathrm{H_2O_2}$ 诱导的 **NRF2 靶基因（*NQO1*、*GCLC*）**表达，却**不影响** HIF-1α 靶基因（*SLC2A1*、*VEGFA*）或 NF-κB 靶基因（*IL-10*、*TNFB1*）（Supplementary Fig. 11a）。
- **Panel d–f（NRF2 与 LDHA 的遗传及药理学验证）**：
  - *NRF2* KO HeLa 细胞（d）或 **NRF2 特异性抑制剂 ML385（10 μM，24 h，HaCaT，e）** 彻底阻断 $\mathrm{H_2O_2}$ 或 E7 诱导的 *NQO1* 与 *GCLC* 表达。
  - *LDHA* KO HeLa 细胞（f）显著削弱 $\mathrm{H_2O_2}$ 诱导的 *NQO1* 与 *GCLC* 激活（且 *LDHA*/*NRF2* 双敲除 DKO 进一步降低抗氧化基因表达）。
- **Panel g（关键机制分流点 ⭐）**：在 HeLa *LDHA* KO 与 *NRF2* KO 细胞中行 ChIP-qPCR：
  - ***LDHA* KO** 显著阻断 $\mathrm{H_2O_2}$ 诱导的 ***SOD1*、*CAT*、*CTNNB1*、*MYC*** 全部 4 个基因体的 H3K79me2 升高；
  - ***NRF2* KO** 仅阻断 ***SOD1* 与 *CAT*** 基因体的 H3K79me2 升高，**但对 *CTNNB1*（仅微弱）与 *MYC*（NS）基因体 H3K79me2 无阻断效应**！由此精准界定了 **LDHA–DOT1L–NRF2（抗氧化）** 与 **LDHA–DOT1L–Wnt（促增殖）** 两条并行分支。

---

### 4.6 Figure 6：核内 LDHA 生成的 α-HB 保护宫颈癌细胞抵御氧化应激

![liu2018_fig6](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig6.webp)

- **Panel a–c（无应激 vs 持续氧化应激下的增殖与克隆形成）**：
  - 无 $\mathrm{H_2O_2}$ 时（a）：$\mathrm{LDHA^{WT}}$、$\mathrm{LDHA^{NLS}}$ 与 $\mathrm{LDHA^{NES}}$ 三组 HeLa 稳转株 8 天增殖曲线无显著差异（均高于 GFP/Vec 空载）。
  - 持续 **10 μM $\mathrm{H_2O_2}$** 氧化应激下（每 24 h 换液以防 $\mathrm{H_2O_2}$ 分解，b–c）：$\mathrm{LDHA^{NLS}}$ 展现最强生长与 14 天克隆形成优势（克隆数几乎不受 $\mathrm{H_2O_2}$ 抑制），其次为 $\mathrm{LDHA^{WT}}$；而 **$\mathrm{LDHA^{NES}}$ 组在氧化应激下生长与克隆数剧烈崩塌**（与空载 Vec 接近）。
- **Panel d–e（靶基因激活与稳态 ROS 控制）**：$\mathrm{LDHA^{NLS}}$ 细胞即使在无应激状态下，*SOD1*、*CAT*、*MYC*、*CTNNB1* 的基础 mRNA 水平即显著高于 WT 与 NES（d），且胞内稳态 ROS 水平最低（e）；相反，敲低 LDHA（Vec）使 ROS 升至 ~1.5×，$\mathrm{LDHA^{NES}}$ 无法有效压低 ROS。
- **Panel f–i（外源 $\alpha$-HB 的剂量依赖性功能拯救）**：
  - 在 $\mathrm{LDHA^{NES}}$ 细胞中预补充 **1 mM $\alpha$-HB（48 h）** 显著缓解急性 **50 μM $\mathrm{H_2O_2}$（30 min）**引起的 ROS 飙升（f）；
  - 补充 **1 mM $\alpha$-HB（24 h）** 显著上调 $\mathrm{LDHA^{NES}}$ 细胞在 10 μM $\mathrm{H_2O_2}$ 下的全部 10 个抗氧化与 Wnt 靶基因（g）；
  - **0.25、0.5、1 mM $\alpha$-HB** 呈剂量依赖性显著拯救 $\mathrm{LDHA^{NES}}$ 细胞在持续 10 μM $\mathrm{H_2O_2}$ 下的 8 天增殖（h）与 14 天克隆形成能力（i）。

---

### 4.7 Figure 7：核内 LDHA 驱动体内成瘤与临床宫颈癌进展

![liu2018_fig7](../attachments/Zotero/liuNuclearLactateDehydrogenase2018/liu2018_fig7.webp)

- **Panel a–d（裸鼠异种移植成瘤，n = 8 对）**：将 $5 \times 10^6$ HeLa *LDHA* KO 回补细胞（Vec/WT/NLS/NES）皮下接种于 6 周龄雄性无胸腺裸鼠双侧腋窝（鼠 1–8 左 Vec / 右 WT；鼠 1'–8' 左 NLS / 右 NES），Day 30 解剖测量体积（公式 $L \times W \times H \times \pi/6$）。结果：
  - 瘤体体积排序：**$\mathrm{LDHA^{NLS}}$（~155 mm³）> $\mathrm{LDHA^{WT}}$（~115 mm³）>> $\mathrm{LDHA^{NES}}$（~55 mm³）$\approx$ Vec（~40 mm³）**（$p<0.001$）。
  - 瘤体 WB（d，代表性鼠 3/3' 与 4/4'）证实：$\mathrm{LDHA^{NLS}}$ 瘤体中 **H3K79me3**（注：图注 7d 文字误写为 H3K79me2，但图 7d 实际免疫印迹条带标注与正文第 8 页均为 **H3K79me3**）、**NRF2、SOD1 与 MYC** 蛋白均显著升高。
- **Panel e（K14-HPV16 转基因小鼠 TALEN 原位敲除 E7）**：在 6–8 周龄雌性 `FVB.Cg-Tg(KRT14-HPV16)wt1Dh` 转基因小鼠阴道局部递送靶向 HPV16 E7 的 TALEN 质粒（TurboFect 体内转染，n = 3/组），分别于 **Day 0、Day 12、Day 24** 取材连续切片 IHC。随着 E7 蛋白逐步清除，宫颈鳞状上皮异常增生消退，**核内 Ldha 同步消失、H3K79me3 急剧衰减**（Day 24 时 E7 与核内 Ldha 几乎均不可检出）。
- **Panel f（临床队列 2，n = 52 连续切片相关性）**：52 例人原发性宫颈癌标本按 HPV16 E7 IHC 强度分为 4 组：**0 分（$n=17$）、1 分（$n=13$）、2 分（$n=13$）、3 分（$n=9$）**。核内 LDHA 评分（0–12）与 H3K79me3 评分（0–12）均随 E7 评分呈阶梯式显著正相关（3 分 vs 0 分均 $p<0.001$）。
- **Panel g（全文机制模型图）**：总结胞质四聚体（低 ROS，PYR→LAC）与核内二聚体（高 ROS，α-KB→α-HB → DOT1L/NRF2 → H3K79 高甲基化 → 抗氧化 + Wnt 增殖）的动态平衡。

---

## 5. 关键实验方法与技术细节速查

```mermaid
flowchart LR
    S1["1. 氧化还原蛋白质组筛查<br/>iodoTMT-126/127 + Q-Exactive HF<br/>C33A / SiHa / HeLa"] --> S2["2. 寡聚态与核分离<br/>0.025% 戊二醛交联<br/>Superdex 200 凝胶过滤<br/>1.8 M 蔗糖超离纯核"]
    S2 --> S3["3. 酶活与靶向代谢组<br/>NADH 荧光衰减 (350/470 nm)<br/>6500 Q-Trap 负离子 MRM<br/>Pyruvate/Lactate/α-KB/α-HB"]
    S3 --> S4["4. 表观遗传与转录<br/>内源 Co-IP (LDHA-DOT1L)<br/>H3K79me2 ChIP-qPCR<br/>EPZ004777 / ML385 / CRISPR KO"]
    S4 --> S5["5. 体内外功能与临床<br/>WT/NLS/NES 裸鼠成瘤<br/>K14-HPV16 TALEN 敲除<br/>临床双队列 (n=66, n=52)"]
```

| 实验模块 | 核心试剂 / 仪器 / 细胞株 | 关键参数与质控条件 |
| :--- | :--- | :--- |
| **细胞系与培养基** | PHKs（iCell，第 3–5 代）；HaCaT, HEK293T, SiHa, C33A, HeLa；HT-3, U2OS | PHKs 用 EpiLife + EDGS + Coating Matrix；HaCaT 等用 DMEM + 10% FBS；HT-3/U2OS 用 RPMI-1640 + 10% FBS |
| **氧化应激与抗氧化剂** | $\mathrm{H_2O_2}$（Sigma 323381）；NAC（Sigma A7250）；DPIC（Selleck S8639） | 常规应激 10 μM $\mathrm{H_2O_2}$ 6 h（梯度 0/10/25/50 μM；急性 50 μM 30 min）；NAC 1 mM 6 h；增殖/克隆实验每 24 h 换液 |
| **抑制剂与外源代谢物** | EPZ004777（Selleck S7353）；ML385（MCE HY-100523）；钠盐 $\alpha$-HB（Santa Cruz） | EPZ004777 **3 μM**（24–48 h）；ML385 **10 μM**（24 h）；$\alpha$-HB 常规 **1 mM**（24–48 h），拯救梯度 0.25 / 0.5 / 1 mM |
| **纯核代谢物提取** | Sigma Nuclei PURE Prep（NUC201）；80% 冰甲醇液氮冻融提取 | **1.8 M 蔗糖梯度，30,000×g，45 min** 甩头超离；$2 \times 10^6$ 细胞或细胞核提取，蛋白浓度归一化 |
| **基因编辑工具** | lentiCRISPRv2（*LDHA* 3 条 sgRNA，*NRF2* 2 条 sgRNA）；pQCHIX 逆转录病毒回补 | shLDHA 筛选 2 μg/mL 嘌呤霉素 1 周；回补筛选 200 μg/mL 潮霉素 B 1 周；NLS/NES 融合在 Flag-LDHA 上 |
| **临床 IHC 定量** | 四川省人民医院 & 华西第二医院标本；Motic + ImagePro Plus 6.0 | 资深病理医师随机取 5 个视野定量 DAB；E7 评分 0–3；核内 LDHA 与 H3K79me3 评分 0–12 |

---

## 6. 学术批判性评述、机制留白与转化视野

### 6.1 尚未阐明的分子细节（原文未报告清单）

为保持零幻觉学术严谨，以下关键机制在原文正文与 Methods 中均属于**原文未报告**或作者在 Discussion 中明确承认的待解问题：

1. **氧化修饰的具体半胱氨酸位点（原文未报告）**：尽管研究起点是 iodoTMT 半胱氨酸氧化还原蛋白质组学（Supplementary Data 1），但正文与主图未点名 LDHA 上具体哪一个/哪几个 Cys 残基发生氧化修饰、以及点突变该 Cys 残基是否能阻断四聚体解聚与入核。
2. **LDHA 穿核孔复合体（NPC）的转运机制（原文未报告）**：作者在 Discussion 明确指出 LDHA **缺乏经典 NLS 序列**，推测依赖非经典核定位序列或未知结合伴侣（Importin/Chaperone）介导核转位，但尚未鉴定具体转运蛋白。
3. **二聚体 LDHA 对 $\alpha$-KB 的精确酶动力学参数（原文未报告）**：原文测定了相对活性倍数（>1.7× vs >3.8×），但未报告四聚体与二聚体分别对丙酮酸和 $\alpha$-KB 的稳态动力学常数（$K_m$、$k_{cat}$、$k_{cat}/K_m$）。
4. **$\alpha$-HB 与 LDHA 变构激活 DOT1L 的结构机制（原文未报告）**：作者明确承认“LDHA 与 DOT1L 结合后如何激活 DOT1L 甲基转移酶活性仍属未知，值得后续研究”，且未提供体外重组 DOT1L + 核小体 + $\alpha$-HB 的直接甲基转移酶活性测定，以区分 $\alpha$-HB 是直接变构激活 DOT1L、还是作为“分子胶”促进 LDHA–DOT1L 复合物在染色质上的招募。
5. **体内氧化还原正前馈环路（假说）**：[背景补充] $\alpha$-HB 是肝细胞和肿瘤细胞中**甲硫氨酸 → 胱硫醚 → 半胱氨酸 → 谷胱甘肽（GSH）**转硫途径（transsulfuration pathway）的经典副产物（胱硫醚-$\gamma$-裂解酶催化胱硫醚裂解生成半胱氨酸与 $\alpha$-KB，后者再被 LDH 还原为 $\alpha$-HB）。作者在 Discussion 提出，核内 $\alpha$-HB 激活 NRF2（包括谷胱甘肽合成限速酶亚基 *GCLC*）后，可能进一步拉动转硫通量与 $\alpha$-KB 供给，形成**抗氧化正前馈环路**，但该环路尚未在同位素示踪（如 $^{13}\mathrm{C}$-甲硫氨酸）中直接验证。

### 6.2 领域意义与临床转化启示

- **打破“代谢酶=胞质流水线”的传统范式**：与核内丙酮酸脱氢酶复合体（PDC 产核内乙酰辅酶 A 供组蛋白乙酰化，Sutendra et al., *Cell* 2014）及核内 PKM2（蛋白激酶功能，Gao et al., *Mol Cell* 2012）相呼应，Liu et al. (2018) 首次展示了**寡聚态解聚（四聚体→二聚体）直接改写代谢酶的底物谱**，并在细胞核内产生“表观信号代谢物” $\alpha$-HB。
- **肿瘤联合治疗新策略**：HPV 阳性宫颈癌对放疗和顺铂等**促 ROS 疗法**往往产生耐药。既然核内 LDHA 是肿瘤在氧化风暴中的“表观防空洞”，开发**特异性阻断 LDHA 核转位（或稳定 LDHA 四聚体构象）的小分子**，或联合 **DOT1L 抑制剂（如 EPZ004777 / Pinometostat）**，有望在不严重干扰正常组织基础糖酵解的前提下，精准瓦解宫颈癌的抗氧化防线，与放化疗产生协同致死效应。

---

## 7. 高阶自测题（检验深度理解）

**Q1. 为什么在常规无氧化应激培养条件下，$\mathrm{LDHA^{NES}}$（强制出核）与 $\mathrm{LDHA^{WT}}$、$\mathrm{LDHA^{NLS}}$ 的细胞生长速率没有显著差异，但在持续 10 μM $\mathrm{H_2O_2}$ 或裸鼠皮下成瘤中 $\mathrm{LDHA^{NES}}$ 却显著受抑？这说明了什么实验设计逻辑？**

> [!example]- 参考答案与解析（点击展开）
> 1. **原因**：$\mathrm{LDHA^{NES}}$ 仍滞留于胞质且维持四聚体构象，**完整保留了经典的糖酵解产乳酸活性**（Fig. 2f, 3d–e）。在体外富营养、低氧化应激的标准培养条件下，经典糖酵解已足以满足基础增殖需求，因此三组生长曲线重合（Fig. 6a）。
> 2. **应激与体内微环境差异**：当处于持续外源 $\mathrm{H_2O_2}$ 刺激或体内肿瘤高代谢/高 ROS 微环境时，细胞面临氧化致死压力；此时 $\mathrm{LDHA^{NES}}$ 无法入核解聚产 $\alpha$-HB，导致 DOT1L–H3K79me–NRF2/Wnt 轴失活、ROS 无法清除，增殖与成瘤随之崩溃（Fig. 6b–c, 7a–c）。
> 3. **设计逻辑**：这一“无应激无表型、应激下现原形”的对照，完美排除了“$\mathrm{LDHA^{NES}}$ 仅仅是蛋白失活或糖酵解缺陷”的混杂假说，**精准剥离出核内非经典功能在氧化应激与体内成瘤中的独立必要性**。

**Q2. 原文 Fig. 5g 中，*LDHA* KO 与 *NRF2* KO 对 *SOD1*、*CAT*、*CTNNB1*、*MYC* 四个基因体 H3K79me2 富集的影响有何关键差异？该差异揭示了怎样的信号拓扑结构？**

> [!example]- 参考答案与解析（点击展开）
> - **实验差异**：$\mathrm{H_2O_2}$ 刺激下，***LDHA* KO** 阻断了上述全部 4 个基因体的 H3K79me2 升高；而 ***NRF2* KO** 仅阻断抗氧化基因 ***SOD1* 与 *CAT*** 基因体的 H3K79me2，对 Wnt 靶基因 ***CTNNB1* 与 *MYC*** 几乎无阻断作用（*MYC* 为 NS）。
> - **信号拓扑结构**：核内 LDHA–$\alpha$-HB–DOT1L 位于共同上游，随后在表观转录层面**分叉为两条并行分支**——一条依赖转录因子 **NRF2** 激活抗氧化基因（7 个 ARE 靶基因），另一条**不依赖 NRF2**、由 DOT1L 复合物直接驱动 **Wnt 促增殖靶基因**（*MYC*、*CTNNB1*、*CCND1*）。

**Q3. 若某研究者试图通过测定全细胞裂解液中的乳酸/丙酮酸比值，来评估 HPV16 E7 是否激活了 LDHA 的核内非经典通路，这种策略是否可行？应改用何种检测方案？**

> [!example]- 参考答案与解析（点击展开）
> - **不可行**：Fig. 2b–e 明确表明，HPV16 E7 或 10 μM $\mathrm{H_2O_2}$ 诱导下，胞内总丙酮酸与乳酸水平及经典产乳酸活性均**无显著变化**（因为胞质中仍保留大量经典四聚体 LDHA，且全细胞乳酸库极大，掩盖了局部变化）。
> - **正确方案**：应采用（1）**1.8 M 蔗糖梯度纯核分离 + 负离子 MRM LC-MS/MS** 直接定量核内及胞内 **$\alpha$-HB**（特征离子对 `103.0 > 57.0`）；（2）**0.025% 戊二醛交联或 Superdex 200 凝胶过滤**监测四聚体→二聚体迁移；（3）**以 3.3 mM $\alpha$-KB 为底物**的体外 NADH 荧光衰减法专测非经典酶活；（4）免疫荧光/IHC 联合检测 **核内 LDHA 与 H3K79me3**。

**Q4. 在 K14-HPV16 转基因小鼠模型（Fig. 7e）中，作者为何选择阴道局部递送靶向 E7 的 TALEN 质粒并追踪 Day 0、Day 12、Day 24，而不是只做裸鼠皮下移植瘤（Fig. 7a–d）？**

> [!example]- 参考答案与解析（点击展开）
> 1. 裸鼠皮下移植瘤采用的是人工改造的 HeLa *LDHA* KO + NLS/NES 回补细胞，虽能证明“核内 LDHA 本身足以促进成瘤（充分性）”，但属于**异位移植 + 人工定位标签**模型，无法直接证明自然状态下内源性 HPV16 E7 是核内 LDHA 和 H3K79me3 的上游驱动因。
> 2. K14-HPV16 转基因小鼠在宫颈原位表达 HPV16 癌基因并自发形成鳞状上皮瘤变；通过局部 TALEN 原位敲除内源 E7 并做时间序列追踪，证明了**“内源 E7 消失 → 核内 Ldha 同步消失 → H3K79me3 急剧衰减 → 上皮增生逆转”**的原位动态因果关系，大幅提升了生理与临床转化说服力。

**Q5. 结合本文发现与代谢酶非经典功能研究范式，设计一个后续实验，以验证“是 LDHA 特定半胱氨酸残基的氧化修饰直接导致了四聚体解聚与入核”。**

> [!example]- 参考答案与解析（点击展开）
> 1. **位点锁定**：从本研究已公开的 iodoTMT 氧化还原蛋白质组数据（`PXD011058`）中，筛选在 SiHa/HeLa（HPV+）相对 C33A（HPV-）中氧化比率升高最显著、且位于 LDHA 四聚体亚基交界面（dimer-dimer interface）的保守半胱氨酸残基（记为 $\mathrm{Cys}^X$）。
> 2. **抗氧化突变体验证**：构建不可被氧化的丝氨酸点突变体 $\mathrm{LDHA^{C\to S}}$（以及模拟氧化负电荷的 $\mathrm{LDHA^{C\to D}}$ 突变体），在 *LDHA* KO 宫颈癌细胞中回补表达。
> 3. **表型闭环**：施加 10 μM $\mathrm{H_2O_2}$ 或过表达 HPV16 E7，检测 $\mathrm{LDHA^{C\to S}}$ 是否**抵抗四聚体解聚**（交联/凝胶过滤）、**丧失核转位能力**（IF/核分离）、**无法产生 $\alpha$-HB 及激活 H3K79me3**，从而在氧化应激下表现为类似 $\mathrm{LDHA^{NES}}$ 的致死敏感表型；反之，若 $\mathrm{LDHA^{C\to D}}$ 即使在无 ROS 条件下也自发解聚为二聚体并入核产 $\alpha$-HB，即可完成分子机制的最终闭环。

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
