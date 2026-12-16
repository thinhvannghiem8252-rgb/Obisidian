---
title: 'Nucleotide metabolism: a pan-cancer metabolic dependency'
tags:
- Literature/TumorMetabolism
- 肿瘤代谢/核苷酸代谢
- 肿瘤代谢/抗代谢物治疗
- 肿瘤代谢/氧化还原稳态
- 肿瘤代谢/免疫逃逸
- 肿瘤代谢/治疗耐药
authors:
- Nicholas J Mullen
- Pankaj K Singh
journal: Nature Reviews. Cancer
year: 2023
doi: 10.1038/s41568-023-00557-7
status: 精读完成
related: []
collections:
- 肿瘤代谢/2. 核心代谢通路重构：营养摄取、氨基酸、脂质与核苷酸
citekey: mullen2023Nucleotide
zotero-key: X83HCMWM
zotero_uri: zotero://select/library/items/X83HCMWM
published: 2023-05
---

# Nucleotide metabolism: a pan-cancer metabolic dependency

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/X83HCMWM)
> - **PDF 附件**：[Mullen and Singh - 2023 - Nucleotide metabolism a pan-cancer metabolic dependency.pdf](zotero://open-pdf/library/items/ETAGHC2Y)
> - **Citekey**：`@mullen2023Nucleotide`

---

> [!abstract] 文献核心定位与总纲
> **Mullen & Singh (2023)** 系统阐述了超活化的[[核苷酸代谢|nucleotide metabolism]]为何构成跨癌种、跨基因背景的**泛癌代谢依赖性（pan-cancer metabolic dependency）**。基于逾 600 项已发表定量数据的汇总，肿瘤细胞胞内 dNTP 浓度较非恶性增殖细胞高 **6–11 倍**，NTP 浓度高 **1.25–5 倍**。超生理水平的 `(d)NTP` 池不仅支撑 DNA 复制与 RNA 转录，更直接驱动**核糖体生物发生、RNA Pol II 转录延伸、蛋白质 O-GlcNAc 糖基化、氧化还原稳态、线粒体抗铁死亡/抗凋亡、肿瘤免疫逃逸、RHO-GTPase 介导的转移及放化疗耐药**。本文深度剖析了 [[二氢乳清酸脱氢酶|DHODH]]、[[次黄嘌呤单磷酸脱氢酶|IMPDH1/2]]、[[胸苷酸合酶|TS]]、[[二氢叶酸还原酶|DHFR]] 与 [[核糖核苷酸还原酶|RNR]] 五大成药靶点的差异化耗竭效应、临床前/临床联合治疗策略（Table 1–2）、补救旁路与自噬/核糖体自噬耐药机制，以及代谢酶抑制剂区别于烷化剂的**持续阈值暴露（time-above-threshold）**临床给药范式。

---

## 一、核苷酸生物合成全景：从头合成与补救途径的底层逻辑差异

### 1.1 嘧啶与嘌呤合成的根本生化逻辑

> [!info] 物理/生理直觉类比
> 嘧啶与嘌呤的从头合成如同两种截然不同的工业装配线：**嘧啶合成是“先铸环、再装柄”**——先在胞质与线粒体内膜间装配出完整的芳香环（乳清酸），再一次性嫁接到 [[5-磷酸核糖-1-焦磷酸|PRPP]] 的核糖骨架上；**嘌呤合成则是“先立柱、再逐砖砌环”**——以 PRPP 为基底，在核糖骨架上逐步砌出双环结构。这一装配逻辑的根本差异直接决定了两类游离碱基能否经磷酸核糖转移酶被高效补救。

1. **嘧啶从头合成（Pyrimidine de novo pathway）**：
   - 以谷氨酰胺、天冬氨酸、$\text{HCO}_3^-$ 和 ATP 为底物，经多酶复合体 [[CAD复合体|CAD]]（整合氨甲酰磷酸合成酶 II [CPSII]、天冬氨酸转氨甲酰酶 [ATC] 与二氢乳清酸酶 [DHOase]）催化生成二氢乳清酸（DHO）。
   - **唯一线粒体步骤**：DHO 在线粒体内膜外表面经 ⭐[[二氢乳清酸脱氢酶|DHODH]] 氧化为乳清酸（Orotate），该反应**强制偶联线粒体电子传递链（ETC）**，将一对电子传递给泛醌（$\text{CoQ}_{\text{ox}} \to \text{CoQH}_2$），进而输入复合物 III 驱动氧化磷酸化（OXPHOS）。
   - 乳清酸随后与来自[[磷酸戊糖途径|PPP]]的 PRPP 经 [[UMP合酶|UMPS]] 缩合生成 UMP（所有嘧啶 `(d)NTP` 的共同前体），经磷酸化生成 UTP，并由 [[CTP合成酶|CTPS]] 转化为 CTP（注：原文仅统称 CTPS，未细分 CTPS1/2 亚型差异，具体亚型分工**原文未报告**）。
   - **脱氧还原与胸苷酸合成**：[[核糖核苷酸还原酶|RNR]] 催化 NDP 核糖 $2'$ 碳还原生成 dNDP（UDP $\to$ dUDP，CDP $\to$ dCDP）；dUDP 经转化生成 dUMP，再由 [[胸苷酸合酶|TS]] 以 5,10-亚甲基四氢叶酸（5,10-MTHF）为甲基供体催化生成 dTMP，伴随生成二氢叶酸（DHF），后者需经 [[二氢叶酸还原酶|DHFR]] 还原再生四氢叶酸（THF）。
   $$\text{DHO} + \text{CoQ}_{\text{ox}} \xrightarrow{\text{DHODH (IMM)}} \text{Orotate} + \text{CoQH}_2$$
   $$\text{dUMP} + 5,10\text{-MTHF} \xrightarrow{\text{TS}} \text{dTMP} + \text{DHF} \xrightarrow{\text{DHFR, NADPH}} \text{THF}$$

2. **嘌呤从头合成（Purine de novo pathway）**：
   - 从 PRPP 起步，消耗 ATP、谷氨酰胺氮源、天冬氨酸以及叶酸循环提供的甲酰基，经 [[甘氨酰胺核糖核苷酸甲酰基转移酶|GART]]、[[AICAR甲酰基转移酶/IMP环水解酶|ATIC]] 等多步反应（中间体包括 GAR、FGAR、AICAR、FAICAR）合成共同前体肌苷单磷酸（IMP）。
   - IMP 呈双臂分支：
     - **鸟苷酸臂**：经 ⭐[[次黄嘌呤单磷酸脱氢酶|IMPDH1/2]] 氧化为 XMP（伴随 $\text{NAD}^+ \to \text{NADH}$），再由 [[GMP合成酶|GMPS]] 生成 GMP，最终形成 `(d)GTP`；[[GMP还原酶|GMPR]] 可逆向将 GMP 转化回 IMP。
     - **腺苷酸臂**：经 [[腺苷酸琥珀酸合成酶|ADSS]] 与 [[腺苷酸琥珀酸裂解酶|ADSL]] 生成 AMP，最终形成 `(d)ATP`；[[AMP脱氨酶|AMPD]] 可逆向将 AMP 脱氨回 IMP。
   - **关于 PPAT 与嘌呤体（Purinosome）**：原文未单独展开限速酶 PPAT（磷酸核糖焦磷酸酰胺转移酶）及嘌呤体（purinosome）多酶复合体组装细节（**原文未报告**）。`[背景补充]` PPAT 催化 PRPP 与谷氨酰胺生成 5-磷酸核糖胺（PRA），是嘌呤从头合成的首步不可逆限速步骤；在嘌呤耗竭或低氧条件下，GART、PFAS、PAICS、ADSL、ATIC 等酶可发生可逆组装形成无膜细胞器“嘌呤体（purinosome）”以提升底物通道效率。

3. **核苷酸补救途径（Salvage pathway）的根本不对称性**：
   - **嘧啶补救**：通过单步 ATP 依赖性磷酸化将**核苷/脱氧核苷**转化为 `(d)NMP`——[[尿苷-胞苷激酶|UCK1/2]] 磷酸化尿苷/胞苷；[[脱氧胞苷激酶|DCK]] 磷酸化脱氧胞苷（dC $\to$ dCMP）；[[胸苷激酶|TK1/2]] 磷酸化胸苷（dT $\to$ dTMP）。此外，[[胞苷脱氨酶|CDA]] 将胞苷/脱氧胞苷脱氨为尿苷/脱氧尿苷（dU），[[脱氧胞苷酸脱氨酶|DCTD]] 将 CMP/dCMP 脱氨为 UMP/dUMP。==哺乳动物细胞中游离嘧啶碱基（尿嘧啶、胞嘧啶、胸腺嘧啶）无法经 PRPP 依赖性磷酸核糖转移酶反应高效补救，也无法转化为乳清酸进入从头合成途径==。
   - **嘌呤补救**：嘌呤核糖核苷（腺苷、鸟苷、肌苷）不能直接磷酸化为 NMP，必须先经 [[嘌呤核苷磷酸化酶|PNP]] 裂解为对应游离碱基（腺嘌呤、鸟嘌呤、次黄嘌呤；腺苷亦可先经 [[腺苷脱氨酶|ADA]] 转化为肌苷），再由 [[腺嘌呤磷酸核糖转移酶|APRT]] 或 [[次黄嘌呤-鸟嘌呤磷酸核糖转移酶|HGPRT]]（HPRT1）消耗 PRPP 合成 AMP/GMP/IMP。但**嘌呤脱氧核苷（dA、dG）可直接经 DCK 磷酸化**生成 dAMP 和 dGMP。

![mullen2023_fig1](../attachments/Zotero/mullen2023Nucleotide/mullen2023_fig1.webp)

> [!note] 原图 Fig. 1 逐 Panel 精讲（Mullen & Singh, 2023, p. 278）
> - **Panel a（嘧啶合成与调控）**：红色箭头标示从头合成（CAD $\to$ 线粒体内膜 DHODH $\to$ UMPS $\to$ UMP $\to$ UTP/CTP，经 RNR 进入脱氧链，经 TS/DHFR 与叶酸循环偶联生成 dTMP/dTTP）；蓝色箭头标示补救途径（UCK1/2、CDA、DCTD、DCK、TK1/2）。紫色框标出抑制剂靶点：BQ/Lef 阻断 DHODH，HU 阻断 RNR，5-FU/Pem 阻断 TS，Pem/MTX 阻断 DHFR。黄色椭圆示致癌/应激调控因子：MAPK 与 mTORC1 激活 CAD，PPP（可受 HIF1α、MUC1、MYC、SREBP1 上调）供给 PRPP，ATM/ATR 激活 RNR，ATR 激活 DCK。
> - **Panel b（嘌呤合成与调控）**：红色箭头示 PRPP 经 GART、ATIC 等步至 IMP，再分流至 ADSS/ADSL $\to$ AMP/ATP/dATP 及 IMPDH1/2 $\to$ XMP $\to$ GMPS $\to$ GMP/GTP/dGTP；蓝色箭头示 PNP/ADA/HGPRT/APRT 碱基补救及 DCK 脱氧核苷补救。紫色虚线箭头提示 Pem 与 MTX 通过破坏叶酸循环**间接抑制** GART 与 ATIC；MPA 阻断 IMPDH1/2；黄色椭圆示功能获得性突变 p53（GOF-mut-p53）转录激活 GMPS，ATM/ATR 激活 RNR 与 DCK。

![mullen2023_illust1_denovo_vs_salvage_logic](../attachments/Zotero/mullen2023Nucleotide/mullen2023_illust1_denovo_vs_salvage_logic.webp)

> [!tip] 原理插图导读：从头合成逻辑对比与补救逃逸
> 本图将嘧啶（左）与嘌呤（右）的“先建环后接糖”与“先接糖后建环”逻辑并置，清晰呈现了两类补救途径的底物准入差异（游离嘧啶碱基不可高效补救 vs 游离嘌呤碱基经 HGPRT/APRT 高效补救），并在底部标注细胞膜 [[平衡型核苷转运体|ENT1/2]] 介导的胞外核苷摄取如何构成抗代谢药物治疗后的核心旁路逃逸通道。

### 1.2 生理稳态定量参数与致癌基因驱动的重编程

| 维度 | 静息/正常增殖细胞 | 肿瘤细胞（泛癌水平） | 关键分子调控机制 |
| :--- | :--- | :--- | :--- |
| **胞内 NTP 浓度** | 正常增殖细胞：$100\ \mu\text{M}$ 至数 $\text{mM}$（静息转分裂需扩增 $\ge 10$ 倍） | 较正常增殖细胞高 **1.25–5 倍** | KRAS、PI3K、MYC 上调从头合成酶及葡萄糖/氨基酸摄取；mTORC1-S6K（CAD Ser1869）与 MAPK-ERK（CAD Thr456）磷酸化激活 CAD |
| **胞内 dNTP 浓度** | 正常增殖细胞：$10\text{–}100\ \mu\text{M}$（静息转分裂需扩增 **5–10 倍**） | 较正常增殖细胞高 **6–11 倍** | RNR 变构反馈维持四类 dNTP 平衡；[[SAMHD1|SAMHD1]]（原文拼作 SAMDH1）水解 dNTP 为脱氧核苷，其失活突变或沉默导致 dNTP 池扩张 |
| **从头合成 vs 补救依赖** | 终末分化组织仅靠补救途径即可维持稳态；仅骨髓造血细胞与胃肠上皮祖细胞依赖从头合成 | 强烈依赖从头合成快速扩增池容，但同位素示踪显示 DNA 嘧啶残基中 **$>50\%$（最高达 $80\%$）**可来自补救途径 | 解释了系统性从头合成抑制剂的**可耐受治疗窗**（主要毒性限于骨髓与胃肠道）以及补救途径介导的**适应性耐药** |

---

## 二、五大临床成药靶点与代表性抗代谢药物机制

原文 Table 2 系统总结了 5 个已获批或进入临床研究的核苷酸合成靶点及其代表药物的作用机制：

| 靶点酶 | 代表化合物 | 分子抑制机制 | 代谢池耗竭特征 | 临床转化现状（原文报告） |
| :--- | :--- | :--- | :--- | :--- |
| **DHODH** | 特立氟胺（来氟米特活性代谢物）、布喹那（Brequinar, BQ） | 结合 DHODH 疏水性泛醌结合口袋，与 DHO **非竞争性、可逆**抑制 | 耗竭**全部嘧啶 `(d)NTP`**（所有嘧啶均源自 UMP） | 来氟米特/特立氟胺获 FDA 批准用于自身免疫病；BQ、JNJ-74856665、PTC299 等正在 AML 等血液肿瘤临床试验（NCT04609826、NCT02509052、NCT05246384）中评估 |
| **TS** | 5-氟尿嘧啶（5-FU） | 代谢为 5-FdUMP，与底物 dUMP **竞争性、可逆**抑制（但会诱发 dUMP 蓄积而削弱自身效能） | 选择性耗竭 **dTTP**，引发 dUTP 蓄积与 dUTP/dTTP 失衡 | 实体瘤化疗基石药物 |
| **TS**（兼抑 DHFR/嘌呤） | 培美曲塞（Pemetrexed, Pem） | 结合 TS **叶酸结合位点**，与 5,10-MTHF **竞争性、可逆**抑制（不受 dUMP 蓄积削弱） | 主要通过 **dTTP 耗竭**致死，兼间接抑制 GART/ATIC | 非小细胞肺癌（NSCLC）一线基石；2018 年获 FDA 批准与卡铂 + 帕博利珠单抗联用 |
| **DHFR** | 甲氨蝶呤（Methotrexate, MTX） | 与 DHF **竞争性、可逆**抑制 | 耗竭叶酸循环中间体（THF），主要经间接抑制 TS 导致 **dTTP 耗竭** | 广泛用于肿瘤、类风湿关节炎及移植物抗宿主病（GVHD） |
| **IMPDH1/2** | 麦考酚酸（MPA） | 与 IMP **反竞争性（uncompetitive，正文称 non-competitive，Table 2 标 uncompetitive）、可逆**抑制 IMPDH1 与 IMPDH2 | 选择性耗竭 **`(d)GTP`** | 获批用于抗器官移植排斥与自免病；肿瘤临床验证进行中（如 GBM 联合放疗 I 期试验 NCT04477200） |
| **IMPDH1/2 & GMPS** | 咪唑立宾（Mizoribine） | 核苷类似物，磷酸化为单磷酸形式后与 IMP **竞争性、可逆**抑制 IMPDH1/2 与 GMPS | 选择性耗竭 **`(d)GTP`** | 获批用于免疫抑制；临床前证实可增强抗 PD-1 疗效 |
| **RNR** | 羟基脲（Hydroxyurea, HU） | 转化为氮氧自由基，淬灭 RNR 活性中心酪氨酰自由基，与 NDP **非竞争性、不可逆**抑制 | 阻断所有 NDP $\to$ dNDP 还原，耗竭**全部 dNTP** | 获批用于镰状细胞贫血、骨髓增殖性疾病等 |
| **RNR**（兼 DNA 链终止） | 吉西他滨（Gemcitabine, dFdC） | 经 DCK 磷酸化后，dFdCDP 与 NDP **竞争性、可逆**抑制 RNR 的 RRM1 亚基；dFdCTP 掺入 DNA 导致链终止 | 消耗 dNTP 并直接阻断 DNA 复制延伸 | 胰腺导管腺癌（PDAC）等多种实体瘤标准治疗 |

---

## 三、`(d)NTP` 耗竭对肿瘤生长、转录、糖基化与氧化还原稳态的多维打击

### 3.1 DNA 复制应激、无胸腺嘧啶死亡与复制检查点合成致死

1. **无胸腺嘧啶死亡（Thymineless death）**：5-FU、培美曲塞或 MTX 抑制 TS/DHFR 导致 dTTP 耗竭而 dUTP 剧增。由于 DNA 聚合酶无法区分 dUTP 与 dTTP，尿嘧啶大规模错误掺入 DNA，引发碱基切除修复（BER）的**无效修复循环（futile repair cycling）**，造成单链缺口不断扩大并激活 FAS–FASL 信号，最终诱导无胸腺嘧啶死亡。
2. **ATM/ATR 复制应激响应（Replication stress response）的双向代偿**：
   - dNTP 不足导致复制叉停滞，激活检查点激酶 [[ATM/ATR激酶|ATM/ATR]]。
   - **ATR** 一方面暂停细胞周期，另一方面通过直接磷酸化激活 **DCK**（增强脱氧核苷补救）并转录诱导 RNR 小亚基 **RRM2**；**ATM** 则通过磷酸化稳定 RNR 亚基 **RRM2B（p53R2）**（ATM 纯合失活突变患者的成纤维细胞中 RNR 全部三个亚基表达均下降）。
   - **合成致死机会**：联合抑制核苷酸合成与复制应激检查点（如 RNR + DCK + ATR 抑制剂 VE-822）已在 **p53 缺失实体瘤、B-ALL、AML 及 PTEN 缺失乳腺癌**中展现显著合成致死效应（在 B-ALL 小鼠模型中实现长期无病生存）。

### 3.2 核糖体生物发生（Pol I）、转录延伸（Pol II）与肿瘤细胞分化诱导

> [!info] 物理/生理直觉类比
> 核糖体 RNA（rRNA）占细胞总 RNA 质量的绝大多数，如同高负荷运转的“分子印刷机”对纸张（NTP）的吞吐需求。单纯阻断 dNTP 仅停摆 DNA 拷贝，而阻断 DHODH 或 IMPDH1/2 会同时抽干 NTP 库，使 RNA Pol I（核仁 rRNA 合成）与 RNA Pol II（致癌基因 mRNA 延伸）双双“断纸停机”。

- **核仁肥大与 rRNA 合成阻滞**：在胶质母细胞瘤（GBM）中，必须同时敲除或以 MPA 双重抑制 **IMPDH1 与 IMPDH2**，方可充分耗竭 GTP、抑制 RNA Pol I 介导的 rRNA/tRNA 转录并使肥大核仁恢复正常形态；DHODH 抑制同样在 GBM 中限制 rRNA 转录。鉴于超活化蛋白翻译是顺铂与紫杉醇耐药的已知机制，NTP 耗竭具备广谱化疗增敏潜力。
- **Pol II 启动子近端暂停释放障碍**：White 等在斑马鱼黑色素瘤模型中证实，来氟米特抑制 DHODH 引起的嘧啶耗竭模拟了转录延伸因子 *Spt5* 缺失表型——阻断 P-TEFb 介导的 DSIF/NELF 磷酸化及 Pol II 由启动子近端暂停向生产性延伸的转换，全局抑制黑色素瘤神经嵴谱系驱动基因表达。
- **强制分化（Enforced differentiation）与“失衡而非单纯饥饿”悖论**：Sykes 等发现布喹那抑制 DHODH 可在多种 AML 模型中强制白血病母细胞向正常中性粒细胞分化（可能与 ATR–CHK1 激活及 MYC 下调有关）。值得注意的是，**药物上调 RNR（奈拉滨 nelarabine）或敲低 SAMHD1 虽增加总 `(d)NTP` 池，却同样诱导 AML 分化**，证明==核苷酸池失衡（imbalance）本身而非单纯耗竭（starvation）即可触发分化程序==。

### 3.3 蛋白质 O-GlcNAc 糖基化与氧化还原稳态（DHODH 的非经典线粒体功能）

- **UTP 驱动 O-GlcNAc 修饰**：UTP 与氨基己糖生物合成途径（HBP）产物 GlcNAc-1P 经 UGGP 生成 **UDP-GlcNAc**，在 O-GlcNAc 转移酶（OGT）催化下对 **MYC、HIF1α、PFK1** 等关键蛋白的 Ser/Thr 残基进行 O-GlcNAc 糖基化（与磷酸化竞争），维持 MYC 稳定并促进合成代谢型葡萄糖利用。AML 中 DHODH 抑制显著降低全局 O-GlcNAc 修饰与 MYC 蛋白丰度。
- **双轨抗氧化与内质网应激（ER stress）缓解**：
  1. **脱氧尿苷（dU）淬灭 ROS**：PDAC 细胞中，MUC1 激活 [[胞苷脱氨酶|CDA]] 产生 **dU**，显著减轻毒胡萝卜素（thapsigargin）或吉西他滨诱发的 ROS 与 ER 应激；以四氢尿苷（THU）抑制 CDA 或以来氟米特抑制 DHODH 可耗竭 dU 并放大 ER 应激致死效应。
  2. **DHODH 偶联 ETC 释放 $\alpha$-KG 维稳胞质 NADPH/GSH**：KRAS 驱动肿瘤同时需要线粒体 ROS（mitoROS，适度衰减 ERK 信号）与胞质 MDH1–ME1 通路再生 NADPH/GSH（二者均竞争 $\alpha$-KG）。DHODH 经还原型辅酶 Q（$\text{QH}_2$）向复合物 III 供电子直接产生 mitoROS，从而**解放 $\alpha$-KG 进入胞质 MDH1–ME1 轴维持 GSH 稳态**。

![mullen2023_fig2](../attachments/Zotero/mullen2023Nucleotide/mullen2023_fig2.webp)

> [!note] 原图 Fig. 2 逐 Panel 精讲（Mullen & Singh, 2023, p. 282）
> - **Panel a（无胸腺嘧啶死亡）**：5-FU/Pem 抑制 TS、Pem/MTX 抑制 DHFR，导致 dTMP/dTTP 耗竭而 dUMP/dUTP 暴增，尿嘧啶错配掺入 DNA，经 FAS–FASL 信号与无效修复循环引发无胸腺嘧啶死亡。
> - **Panel b（RNA 转录与核糖体生成）**：左侧示 BQ/Lef 经未知机制阻断 P-TEFb 介导的 DSIF/NELF 磷酸化与 Pol II 生产性延伸；右侧示 BQ/Lef（耗竭 UTP/CTP）与 MPA（耗竭 GTP）令 Pol I 缺乏底物，阻断 rRNA 与核糖体组装，共同压制致癌基因表达。
> - **Panel c（O-GlcNAc 糖基化）**：嘧啶从头合成（PyrDNP）供给 UTP，与 HBP 产物经 UGGP 生成 UDP-GlcNAc，OGT 修饰 MYC、HIF1α 及 PFK1（抑制 PFK1 活性以将糖酵解流导入合成代谢），驱动致癌转录与合成代谢。
> - **Panel d（氧化还原与 ER 应激稳态）**：线粒体内膜 DHODH 氧化 DHO 并将电子传给 $\text{Q}_{\text{ox}} \to \text{QH}_2 \to \text{CIII/CIV}$ 产生 mitoROS，解放 $\alpha$-KG 经胞质 MDH1–ME1 轴生成 NADPH/GSH；同时 MUC1-CDA 轴生成 dU/rU 共同抑制 ROS 与毒胡萝卜素诱导的 ER 应激。

![mullen2023_illust2_dhodh_mito_multifunction](../attachments/Zotero/mullen2023Nucleotide/mullen2023_illust2_dhodh_mito_multifunction.webp)

> [!tip] 原理插图导读：DHODH 线粒体内膜多维功能网络
> 本图整合了 Mullen & Singh (2023) 正文 Fig. 2d 与 Fig. 5c 的全部线粒体机制，清晰拆解 DHODH 如何凭借“唯一锚定于线粒体内膜外表面的核苷酸合成酶”这一独特解剖定位，同时统领**抗铁死亡（非嘧啶依赖的 $\text{QH}_2$ 清除脂质过氧自由基）、抗凋亡（维持 $\Delta\Psi_m$）与胞质氧化还原稳态（解放 $\alpha$-KG 与供应 dU）**三大生存轴。

---

## 四、核苷酸代谢重塑驱动免疫逃逸、肿瘤转移与治疗耐药

### 4.1 嘌呤能信号、FAMIN 生化免疫检查点与免疫检查点阻断（ICB）的“自免悖论”

```mermaid
flowchart LR
    ICD["免疫原性细胞死亡 / 凋亡 Treg"] --> ATP["胞外促炎性 ATP 释放"]
    ATP -->|"CD39 (ATP/ADP -> AMP)"| AMP["胞外 AMP"]
    AMP -->|"CD73 (AMP -> 腺苷)"| ADO["免疫抑制性腺苷 (Adenosine)"]
    ENT["肿瘤细胞 ENT1/2 外排"] --> ADO
    ADO -->|"A2AR 信号抑制"| EFF["CD8+ T / CD4+ T / NK / DC 抗肿瘤功能下降"]
    ADO -->|"A2AR 信号激活"| SUP["TAM / MDSC 免疫抑制活性增强"]
    DC["树突状细胞内 FAMIN (LACC1) 失活"] -->|"阻断 PNP 补救 -> IMPDH1/2 通量上升"| ACID["NADH/NAD+ 升高 -> 胞质酸化 -> 囊泡转运与 MHC I/II 提呈增强"]
    DC -->|"减少肌苷 (Inosine) 分泌"| TPRIM["解除 T 细胞 A2AR 抑制 -> 增强 T 细胞启动"]
```

1. **CD39–CD73–腺苷轴的双重免疫抑制**：胞外高浓度 ATP 本是强效促炎危险信号（源自坏死或免疫原性细胞死亡），但肿瘤细胞及凋亡 Treg 表面高表达的 [[CD39|CD39]]（ATP/ADP $\to$ AMP）与 [[CD73|CD73]]（AMP $\to$ 腺苷）不仅**清除了促炎 ATP**，更将其转化为经 [[腺苷A2A受体|A2AR]] 抑制 CD8+ T 细胞、NK 细胞与 DC、并激活 TAM/MDSC 的**免疫抑制性腺苷**（肿瘤亦可经 ENT1/2 直接外排腺苷）。抗 CD73 抗体与小分子抑制剂已进入多项临床试验（NCT05173792、NCT05227144 等）。
2. **⭐[[FAMIN|FAMIN]]（LACC1）：树突状细胞内的“生化免疫检查点”**：
   - 生殖系 *ADA* 或 *PNP* 失活导致严重联合免疫缺陷（SCID），而兼具 ADA 与 PNP 等四种嘌呤代谢活性的多功能酶 **FAMIN** 失活却引发严重幼年自身免疫病（Still 病）。
   - Saveljeva 等揭示，DC 特异性失活 FAMIN 通过两条独立机制放大抗肿瘤免疫并排斥同系移植瘤：（1）限制 PNP 介导的嘌呤碱基补救，迫使代谢流转向 **IMPDH1/2**，升高胞质 $\text{NADH}/\text{NAD}^+$ 比值，引发**胞质酸化与囊泡转运加速**，全面增强 MHC II 类抗原提呈与 MHC I 类交叉提呈；（2）阻断 DC 分泌**肌苷（Inosine）**，解除肌苷经 T 细胞 A2AR 对 T 细胞启动（priming）的抑制。
3. **TLR7/8 与 ICB 增敏的“自免悖论”解析**：
   - 溶酶体先天免疫受体 **TLR7 与 TLR8** 的完全激活分别依赖**鸟苷与尿苷**结合，DHODH/IMPDH 抑制剂耗竭溶酶体核苷可能部分解释其免疫调节效应。
   - **自免药为何能联用 PD-1 抑制剂？** 2018 年 FDA 批准**培美曲塞 + 卡铂 + 帕博利珠单抗**一线治疗晚期 NSCLC（KEYNOTE-021）：培美曲塞诱导免疫原性细胞死亡、促进 CD8+ T 细胞浸润并增强 T 细胞 OXPHOS，且可上调弥漫大 B 细胞淋巴瘤 MHC I 表达；咪唑立宾亦通过上调免疫蛋白酶体增强 MHC I 新抗原提呈。
   - **Teri-DYNAMIC 试验（NCT01863888）解谜**：健康人连续 30 天服用特立氟胺并不损害回忆抗原迟发型超敏反应及狂犬病疫苗保护性抗体滴度；Teri-DYNAMIC 进一步发现，**高亲和力 TCR 克隆（如驱动自身免疫病的自身反应性 T 细胞）比中/低亲和力 T 细胞更强烈依赖线粒体 OXPHOS**，因此特立氟胺选择性抑制高亲和力自身反应性 T 细胞，而相对保留对肿瘤/病原体的适应性 T 细胞应答。
4. **关于 cGAS–STING 通路**：原文未直接讨论核苷酸代谢扰动激活胞质 DNA 感受器 cGAS–STING 通路的分子细节（**原文未报告**）。`[背景补充]` 在肿瘤免疫领域，复制应激、RNR/TS 抑制或 DNA 损伤诱发的微核与胞质双链 DNA（dsDNA）可激活 cGAS–STING–TBK1–IRF3 轴并诱导 I 型干扰素应答，与原文所述的免疫原性细胞死亡及 MHC I 上调协同重塑热肿瘤微环境。

![mullen2023_fig3](../attachments/Zotero/mullen2023Nucleotide/mullen2023_fig3.webp)

> [!note] 原图 Fig. 3 逐 Panel 精讲（Mullen & Singh, 2023, p. 284）
> - **Panel a（腺苷介导 TME 免疫逃逸）**：肿瘤细胞免疫原性死亡释放 ATP，被肿瘤细胞表面 CD39/CD73 级联水解为腺苷（亦可经 ENT1/2 外排）；腺苷全面抑制 CD8+ T、CD4+ T、DC、NK 细胞，同时激活 TAM 与 MDSC。
> - **Panel b（DC 内 FAMIN 生化免疫检查点）**：FAMIN 以 PNP 活性驱动鸟苷/腺苷补救与次黄嘌呤 $\to$ 肌苷合成；FAMIN 失活一方面使代谢流经 IMPDH1/2 产生 NADH 致胞质酸化、加速囊泡转运与 MHC I/II 提呈，另一方面阻断肌苷外排及对 T 细胞 A2AR 的抑制。

### 4.2 超生理 GTP 池与 DHODH 驱动肿瘤转移

- **GTP–RHO-GEF–小 GTP 酶轴**：RHO 家族小 GTP 酶（**RHO、RAC、CDC42**）仅在 GTP 结合态处于活化状态，驱动细胞外基质（ECM）降解、基底膜侵袭与迁移。转移性黑色素瘤常呈现 **GMPR 下调与 IMPDH2 上调**；多种肿瘤中的**功能获得性突变 p53（GOF-mut-p53）**直接结合 **GMPS 启动子**驱动其转录，扩增 GTP 池并促进乳腺癌脑转移。过表达 GMPR、敲低 GMPS 或使用 MPA 抑制 IMPDH1/2 均可降低 GTP 结合态 RHO/RAC/CDC42 比例并阻断体内转移。
- **DHODH 与结直肠癌肝转移**：高肝转移性结直肠癌 PDX 显著富集嘧啶从头合成中间体，来氟米特抑制 DHODH 可消除小鼠肝转移；此外，人类 *DHODH* 生殖系部分失活突变导致 **Miller 综合征**（胚胎期咽弓细胞迁移障碍致颅面畸形），提示 DHODH 可能独立于增殖直接参与细胞迁移调控。

![mullen2023_fig4](../attachments/Zotero/mullen2023Nucleotide/mullen2023_fig4.webp)

> [!note] 原图 Fig. 4 精讲（Mullen & Singh, 2023, p. 287）
> 展示 GOF-mut-p53 上调 GMPS、IMPDH1/2 催化 IMP $\to$ XMP 与 GMPR 逆向分流共同决定胞内 GTP 池容量；高 GTP 水平驱动 RHO-GEF 将无活性 RHO/RAC/CDC42-GDP 转化为活性 GTP 结合态，进而推动 ECM 降解、侵袭与迁移，最终促成远处转移；MPA 抑制 IMPDH1/2 可从上游截断该转移轴。

### 4.3 放化疗耐药三大机制与靶向/细胞死亡协同增敏（含 Table 1 联合策略精选）

1. **内源性核苷酸与核苷类似物的“全程分子竞争”**：
   - **吉西他滨（dFdC）耐药（PDAC）**：dFdC 从 ENT1/2 摄取、DCK 磷酸化（dFdCMP）、CMPK/NDPK 磷酸化到掺入 DNA，全程与内源性脱氧胞苷类物质（dC/dCMP/dCDP/dCTP）竞争。**细胞自主机制**：MUC1 与 HIF1α 驱动葡萄糖经非氧化磷酸戊糖途径（NonOx PPP）供应 PRPP 并激活 CTPS，大幅升高 dCTP 池（抑制 DHODH 或以地高辛抑制 HIF1α 可恢复敏感性，已启动 II 期临床试验 NCT04141995）。**微环境旁分泌机制**：PDAC 中的 **TAM 与 CAF 直接向 TME 分泌脱氧胞苷（dC）**，竞争性阻断肿瘤细胞摄取与 DCK 磷酸化吉西他滨；清除髓系细胞可逆转耐药。
   - **去甲基化药物（地西他滨 / 阿扎胞苷）**：同样与内源性 dCTP 竞争掺入 DNA；DHODH 抑制剂 PTC299 或 JNJ-74856665 联用可显著增敏（I 期试验 NCT04609826）。
   - **替莫唑胺（TMZ）耐药（GBM）**：TMZ 烷化鸟嘌呤形成 $O^6$-甲基鸟嘌呤（$O^6$-MG），核酸降解后 $O^6$-MG 经 HGPRT 补救再掺入 DNA 造成二次损伤。GBM 通过表观遗传下调嘌呤补救酶并上调从头合成逃逸 $O^6$-MG 补救；联用 **MPA 抑制 IMPDH** 迫使细胞重新依赖补救途径并耗竭内源性 GTP，显著放大 $O^6$-MG 掺入与 DNA 损伤。
2. **超活化 DSB 修复对 dNTP 池的刚性依赖**：
   - 放疗、多柔比星、顺铂、依托泊苷、奥沙利铂等均依赖诱发 DNA 双链断裂（DSB）杀伤肿瘤，而耐药的核心并非“未形成 DSB”，而是**超活化的 DSB 修复消耗巨量 dNTP**。
   - 临床前证实：三阴性乳腺癌（TNBC）与黑色素瘤中 DHODH 抑制剂（Lef/BQ）联用多柔比星、小细胞肺癌（SCLC）中联用顺铂/依托泊苷、GBM 中 **MPA 耗竭 `(d)GTP` 联合放疗**（已入 I 期临床 NCT04477200）均显著阻断 DSB 修复。作者指出：**将 DSB 诱导剂与核苷酸合成抑制剂联用，比叠加多种 DSB 诱导剂更具机制合理性**。
3. **致癌激酶抑制剂与细胞死亡诱导剂的双重协同**：
   - **冗余阻断（Redundant targeting）**：PTEN 缺失型 GBM（高 $\text{CAD}^{\text{S1869}}$ 磷酸化）联用 Lef + PI3K 抑制剂（Buparlisib），EGFR 扩增型 GBM（高 $\text{CAD}^{\text{T456}}$ 磷酸化）联用 Lef + EGFR 抑制剂（Lapatinib），可双重封锁嘧啶从头合成。
   - **非嘧啶依赖的抗铁死亡阻断**：Mao 等证实 DHODH 在线粒体内膜生成的还原型泛醌（$\text{QH}_2$）直接中和线粒体脂质过氧自由基（$\text{Lipid-OO}^\bullet$），与 GPX4/GSH 并行防御铁死亡；**补充尿苷无法逆转 BQ 对铁死亡的增敏**，BQ 联用 GPX4 抑制剂或柳氮磺吡啶（sulfasalazine）可强效诱导线粒体脂质过氧化与铁死亡。
   - **抗凋亡阻断**：DHODH 抑制降低线粒体膜电位（$\Delta\Psi_m$），与 **TRAIL**（可被尿苷逆转）及 BCL-2 抑制剂 **Venetoclax** 协同促凋亡（JNJ-74856665 + Venetoclax I 期试验 NCT04609826）。

| 核苷酸靶点 | 联合药物 / 干预（Table 1 精选） | 核心协同机制 | 癌种与验证层级 |
| :--- | :--- | :--- | :--- |
| **DHODH** | 吉西他滨 / 阿扎胞苷 | 降低内源性 dCTP 分子竞争 | PDAC / MDS（动物模型） |
| **DHODH** | 多柔比星 / 顺铂+依托泊苷 | 阻断 DNA 损伤修复 | TNBC / SCLC（动物模型） |
| **DHODH** | GPX4 抑制剂（或柳氮磺吡啶） | 阻断 $\text{QH}_2$ 生成，放大线粒体脂质过氧化与铁死亡 | 多癌种（动物模型） |
| **DHODH** | Buparlisib (PI3K) / Lapatinib (EGFR) | 上下游冗余阻断嘧啶从头合成 | PTEN 缺失 / EGFR 扩增 GBM（动物模型） |
| **DHODH** | 双嘧达莫 (ENT1/2) / ENT1 敲除 | 阻断核苷补救，增强 `(d)NTP` 耗竭 | CRC / 神经母细胞瘤 / AML / PDAC（细胞/动物） |
| **TS** | 卡铂 + 帕博利珠单抗 (PD-1) | 免疫原性细胞死亡、增强 T 细胞 OXPHOS | NSCLC（**FDA 已批准**） |
| **IMPDH1/2** | 放疗 / 替莫唑胺 / 抗 PD-1 | 阻断 DSB 修复 / 放大 $O^6$-MG 补救掺入 / 上调 MHC I | GBM / TNBC（动物模型；放疗联用入 I 期临床） |
| **RNR** | DI-39 (DCK) + VE-822 (ATR) | 协同耗竭 dCTP 并触发致命复制应激 | B-ALL（动物模型） |

![mullen2023_fig5](../attachments/Zotero/mullen2023Nucleotide/mullen2023_fig5.webp)

> [!note] 原图 Fig. 5 逐 Panel 精讲（Mullen & Singh, 2023, p. 288）
> - **Panel a（分子竞争耐药）**：展示 dFdC 与 dC 从 ENT1/2 摄取、DCK/CMPK/NDPK 三级磷酸化到 DNA 复制的全程竞争；左侧示 CAF/TAM 分泌外源 dC，右侧示 MUC1/HIF1α 驱动 NonOx PPP–PRPP–CTPS 扩增内源 dCTP。
> - **Panel b（DSB 修复增敏）**：放疗、烷化剂、铂类、拓扑异构酶毒剂等诱发 DSB 后，修复高度依赖四类 dNTP；MPA（断 dGTP）、BQ/Lef（断 dCTP/dTTP）、5-FU/Pem（断 dTTP）从底物端阻断 DSB 修复。
> - **Panel c（抗铁死亡与抗凋亡）**：线粒体内膜 DHODH 氧化 DHO 产生 $\text{QH}_2$，一方面协同 GPX4/GSH 清除 $\text{Lipid-OO}^\bullet$ 阻断铁死亡，另一方面向复合物 III/IV 供电子维持 $\Delta\Psi_m$ 拮抗 TRAIL 与 Venetoclax 诱导的凋亡。

![mullen2023_illust3_tme_immune_resistance_network](../attachments/Zotero/mullen2023Nucleotide/mullen2023_illust3_tme_immune_resistance_network.webp)

> [!tip] 原理插图导读：免疫逃逸、转移与耐药全景
> 本图浓缩了原文后半篇的三大转化主线：Panel A 呈现 CD39/CD73–腺苷轴与 DC 内 FAMIN 免疫检查点；Panel B 归纳 GOF-mut-p53/IMPDH2/GMPR 调控 GTP 池激活 RHO/RAC/CDC42 的转移级联；Panel C 并列展示吉西他滨分子竞争、DSB 修复 dNTP 依赖，以及烷化剂脉冲 MTD 与核苷酸抑制剂持续阈值暴露的给药动力学差异。

---

## 五、抗代谢药物的耐药逃逸机制与临床试验设计范式革新

### 5.1 补救途径、转运体与自噬/核糖体自噬（Ribophagy）耐药

1. **节点特异性的补救旁路**：
   - **RNR 抑制**：仅可被 DCK 与 TK1/2 介导的**脱氧核苷**补救绕过，核糖核苷与碱基无效。
   - **TS 抑制**：仅可被 **TK1/2** 介导的胸苷补救绕过。
   - **ENT1/2 转运体封锁与药代陷阱**：体外 BQ 联用 ENT1/2 抑制剂双嘧达莫（dipyridamole）强效协同，但体内仅见微弱增效，根源在于双嘧达莫血浆清除极快（COVID-19 试验需每日 3–4 次给药，而肿瘤动物实验仅每日 1 次）；肿瘤特异性敲除 **ENT1** 在耐药 PDAC 模型中则戏剧性增强 BQ 疗效，证明亟需开发长效 ENT 抑制剂。
   - **补救酶表达决定固有敏感性**：SCLC 较 PDAC 与肺腺癌对 BQ 更敏感，归因于 SCLC 低表达 **DCTD**（dCMP $\to$ dUMP）；在 PDAC/肺腺癌中敲除 DCTD 可恢复 BQ 敏感性。类似地，B-ALL 中阻断 **DCK**（DI-39）可消除 RNR 抑制后的 dCTP 补救逃逸。
2. **自噬与核糖体自噬（Ribophagy）回收核酸**：
   - 自噬体降解胞内 RNA 直接产出 `(d)NMP`，**完全不依赖胞外核苷摄取及激酶/磷酸核糖转移酶补救**。在 HEK-293T 细胞中，嘌呤耗竭通过拮抗 mTOR 激活自噬，而嘧啶耗竭则以 **mTOR 非依赖**机制激活自噬。
   - 秀丽隐杆线虫研究证实，溶酶体 T2 核糖核酸内切酶 *rnst-2*（人类 RNase T2 同源物）介导的 rRNA 降解（**核糖体自噬 ribophagy**）可挽救嘧啶从头合成缺陷胚胎的致死表型，其在人类肿瘤抗代谢耐药中的贡献亟待验证。
3. **关于 MTAP 缺失与 MTA / PRMT5 合成致死**：原文未讨论 9p21 染色体 *MTAP*（甲硫腺苷磷酸化酶）共缺失引发甲硫腺苷（MTA）蓄积及 PRMT5/MAT2A 合成致死机制（**原文未报告**）。`[背景补充]` *MTAP* 位于 *CDKN2A* 旁侧，在约 15% 人类实体瘤中缺失；MTAP 负责在甲硫氨酸补救途径中裂解 MTA 生成腺嘌呤（进入 APRT 嘌呤补救）与 5-甲硫基核糖-1-磷酸，其缺失导致胞内 MTA 蓄积并选择性抑制精氨酸甲基转移酶 PRMT5，构成 MTA 协同性 PRMT5 抑制剂及 MAT2A 抑制剂的精准靶向窗口。

### 5.2 临床转化核心教训：为何 1990 年代布喹那试验全线折戟？

```mermaid
flowchart TD
    subgraph ALK["传统烷化剂（铂类 / TMZ / 环磷酰胺）"]
        A1["共价结合 DNA -> 药物物理消耗"] --> A2["疗效与总暴露量 (AUC) 成正比"]
        A2 --> A3["最优方案：间歇脉冲最大耐受剂量 (MTD) + 恢复期"]
    end
    subgraph NUC["核苷酸合成抑制剂（BQ / DHODH / IMPDH 抑制剂）"]
        N1["可逆结合代谢酶 -> 存在浓度抑制阈值"] --> N2["疗效取决于高于阈值的持续抑制时间 (Time-above-threshold)"]
        N2 --> N3["1990s 教训：BQ 半衰期仅 10-12 h，每周 1 次 MTD 导致数日处于亚治疗窗"]
        N3 --> N4["现代范式：每日持续低毒给药 + 血浆上游代谢物 (如 DHO) / 18F-PET / 13C-MRI 靶点占有监测"]
    end
```

- **给药动力学范式重构**：1990 年代多项布喹那单药 II 期临床试验沿用烷化剂的“每周一次 MTD”方案全部失败；鉴于布喹那人体半衰期仅 **10–12 小时**，周给药导致两次给药间存在长达数日的“通路脱抑制窗口”。当代临床试验（如 NCT04609826、NCT02509052、NCT05246384 及 COVID-19 试验 NCT04575038）已全面转向**每日给药（daily dose schedule）**并证实良好安全性。
- **靶点占有率（Target engagement）动态监测**：通过纵向定量血浆上游底物蓄积（如 DHODH 抑制后监测血浆 **DHO** 水平），结合外周血肿瘤细胞连续采样（血液肿瘤）以及 $^{18}\text{F}$-PET 与 $^{13}\text{C}$-MRI 代谢成像，实现体内药效动力学（PD）闭环验证。

---

## 六、高阶自测题（科研级深度检验）

1. **为什么系统性抑制核苷酸从头合成酶（如 DHODH、TS、IMPDH）在人体内并未引起致死性全身毒性，其主要剂量限制性毒性又为何集中在骨髓和胃肠道？**
   > [!success]- 点击查看参考答案
   > 绝大多数终末分化组织细胞几乎不表达或极低表达从头合成酶，仅依赖能耗更低的**核苷/碱基补救途径**即可维持稳态所需的 `(d)NTP` 池；唯有处于持续高速更新的增殖细胞群——即骨髓造血干细胞与胃肠道上皮祖细胞——必须依赖从头合成途径维持连续分裂，因此系统性抑制从头合成具有可耐受的治疗窗，且主要毒性集中于造血与消化道系统。

2. **5-氟尿嘧啶（5-FU）与培美曲塞（Pemetrexed）均直接抑制胸苷酸合酶（TS），为何培美曲塞在分子机制上规避了 5-FU 的一个固有药理学缺陷？**
   > [!success]- 点击查看参考答案
   > 5-FU 经代谢生成 5-FdUMP，通过**竞争 TS 的内源性底物 dUMP 结合位点**发挥抑制作用；但 TS 被抑制后会导致上游 dUMP 大量蓄积，反向与 5-FdUMP 竞争从而削弱其自身效能。相反，培美曲塞竞争性结合 TS 的**叶酸（5,10-MTHF）结合位点**，因此其抑制活性不受 dUMP 蓄积的削弱。

3. **在胰腺导管腺癌（PDAC）中，肿瘤细胞自身与肿瘤微环境（TME）如何通过“双管齐下”的分子竞争机制导致吉西他滨（dFdC）耐药？据此应如何设计增敏策略？**
   > [!success]- 点击查看参考答案
   > - **细胞自主轴**：MUC1 与 HIF1α 协同将葡萄糖导入非氧化磷酸戊糖途径（NonOx PPP）提供 PRPP 并增强 CTPS 活性，大幅扩增内源性 **dCTP** 池，在 DNA 复制掺入环节竞争拮抗 dFdCTP。
   > - **微环境旁分泌轴**：肿瘤诱导 **TAM 与 CAF** 向 TME 分泌大量**脱氧胞苷（dC）**，在 ENT1/2 摄取与 **DCK** 磷酸化激活环节直接与 dFdC 竞争。
   > - **增敏策略**：联用 DHODH 抑制剂（如来氟米特/布喹那）或 HIF1α 抑制剂（如地高辛）耗竭内源性 dCTP，或靶向清除/重编程分泌 dC 的髓系细胞（TAM）。

4. **DHODH 抑制剂（如布喹那）增敏铁死亡诱导剂（GPX4 抑制剂/柳氮磺吡啶）与增敏凋亡诱导剂（TRAIL）在“尿苷挽救实验”中的表型有何本质区别？这揭示了 DHODH 的哪两类不同功能？**
   > [!success]- 点击查看参考答案
   > - **TRAIL 凋亡增敏可被外源尿苷挽救**，说明该效应依赖于 DHODH 抑制导致的**嘧啶核苷酸池耗竭**（以及由此伴随的线粒体膜电位 $\Delta\Psi_m$ 下降）。
   > - **铁死亡增敏不可被外源尿苷挽救**，揭示了 DHODH 独立于嘧啶合成的非经典线粒体功能：DHODH 位于线粒体内膜外表面，催化 DHO 氧化时必将电子传递给泛醌生成**还原型泛醌（$\text{QH}_2$）**，后者直接中和线粒体内膜脂质过氧自由基（$\text{Lipid-OO}^\bullet$），与 GPX4/GSH 并行阻断铁死亡。

5. **既然特立氟胺等核苷酸合成抑制剂被广泛用于抑制自身免疫病中的 T 细胞破坏，为何在临床上仍可探索其与 PD-1/PD-L1 免疫检查点抑制剂联用？Teri-DYNAMIC 试验提供了怎样的代谢免疫学解释？**
   > [!success]- 点击查看参考答案
   > Teri-DYNAMIC 试验（NCT01863888）及动物模型证实，特立氟胺对效应 T 细胞的抑制程度取决于 **TCR 与抗原–MHC 复合物的亲和力**：驱动自身免疫病的**高亲和力 T 细胞克隆**比中/低亲和力 T 细胞更高度依赖线粒体 **OXPHOS**，因此对特立氟胺引起的 OXPHOS 受损最为敏感；而针对肿瘤或病原体的中/低亲和力适应性 T 细胞免疫在很大程度上得以保留。同时，抗代谢药（如培美曲塞、咪唑立宾）还能通过诱导免疫原性细胞死亡、上调 MHC I 表达增强肿瘤免疫原性，从而在特定情境下与 ICB 产生协同。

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
