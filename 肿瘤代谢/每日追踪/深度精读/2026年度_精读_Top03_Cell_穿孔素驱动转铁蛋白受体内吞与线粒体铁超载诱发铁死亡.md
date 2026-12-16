---
title: "2026年度精读 Top #3｜Cell：穿孔素不依赖颗粒酶驱动转铁蛋白受体内吞与线粒体铁超载诱发肿瘤铁死亡"
date: 2026-12-16
type: deep-read-note
rank: "2026年度 Top #3"
journal: "Cell"
pub_date: "2026-10-23"
issue_info: "Cell 190, 1–17 (January 21, 2027; Online First October 23, 2026)"
pmid: "42914978"
doi: "10.1016/j.cell.2026.09.062"
openalex_id: "W7223281798"
fulltext_status: "fulltext_oa_pdf_processed"
license: "CC BY-NC-ND 4.0"
source_digest: "[[2026年度_肿瘤代谢与微环境Top50推荐笔记]]"
zotero-key: EB97E6TI
zotero_uri: "zotero://select/library/items/EB97E6TI"
moc: "[[00_肿瘤代谢文献全景导航_MOC]]"
tags:
  - "肿瘤代谢/每日追踪"
  - "肿瘤代谢/免疫代谢与微环境"
  - "肿瘤代谢/线粒体与氧化还原"
  - "肿瘤代谢/系统代谢与临床转化"
  - "肿瘤微环境/免疫生态位"
  - "实验证据/体内模型"
  - "实验证据/临床队列"
---

# 2026年度精读 Top #3｜Cell：穿孔素不依赖颗粒酶驱动转铁蛋白受体内吞与线粒体铁超载诱发肿瘤铁死亡

返回总表：[[2026年度_肿瘤代谢与微环境Top50推荐笔记]] ｜ 知识全景导航：[[00_肿瘤代谢文献全景导航_MOC]] ｜ Zotero 条目与 PDF：[在 Zotero 中打开](zotero://select/library/items/EB97E6TI)（`EB97E6TI` / PDF `LRZTMTTQ` / 笔记 `6XSMTDIG`）

> [!abstract] 核心结论一句话速览（Full-Text OA PDF 全文深度精读）
> **密歇根大学 Weiping Zou（邹伟平）与 Ilona Kryczek 团队联合哈佛医学院 Judy Lieberman、奥尔巴尼医学院 Margarida Barroso 及墨尔本 Peter MacCallum 癌症中心 Joseph A. Trapani** 在 *Cell* 发文，彻底改写了细胞毒性淋巴细胞（$\text{CD8}^+$ T 细胞与 NK 细胞）杀伤肿瘤的经典教科书范式：过去认为**穿孔素（Perforin, Prf1）**在生理条件下仅负责在靶细胞质膜打孔以递送**颗粒酶（Granzymes, Gzms）**；本研究首次确证 **Prf1 本身即可独立于 Gzms 与 IFN-$\gamma$ 直接执行肿瘤细胞[[铁死亡|Ferroptosis]]**。其亚细胞机制为：亚溶胞剂量 Prf1 在质膜成孔引发依赖胆固醇与发动蛋白（Dynamin）的膜修复性内吞，协同将**转铁蛋白受体（TFR/CD71）**与全转铁蛋白（holo-TF）大量内化形成巨大内体（Gigantosome），进而显著增加**内体-线粒体物理接触位点（"Kiss-and-Run"）**，将铁直接转运入线粒体引发**线粒体铁超载、膜电位崩溃（$\Delta\Psi_m\downarrow$）、甜甜圈样线粒体碎片化及线粒体脂质过氧化**，最终触发不可逆铁死亡。在体内，高膳食铁（3,000 ppm）可**严格依赖宿主免疫与 Prf1（而不依赖 GzmA/B 或肿瘤 IFNGR）**抑瘤并强效协同抗 PD-L1 治疗；在泛癌与免疫检查点阻断（ICB）临床队列中，高 `PRF1` 表达及高 `PRF1/GZMB` 比值独立预测更优总生存与病理完全缓解（pCR）。

## 原文图文摘要（Graphical Abstract）

下图直接裁切自开放获取全文 PDF（*Cell*, CC BY-NC-ND 4.0，250 DPI），完整勾勒了 $\text{CD8}^+$ T/NK 细胞释放穿孔素（Perforin）协同 TFR 内吞、内体-线粒体铁转移、线粒体功能障碍、脂质 ROS 爆发至铁死亡的全链条：

![[assets/Annual2026_Top03_GraphicalAbstract.webp]]

## 文献元信息与研究团队谱系

| 维度 | 实证核查信息（来源：Cell 全文 PDF / PubMed XML / OpenAlex `W7223281798`） |
| :--- | :--- |
| **英文原题** | Perforin triggers iron-induced mitochondrial damage to drive ferroptosis and anti-tumor immunity |
| **期刊与卷期** | *Cell*, Vol. 190, pp. 1–17.e1–e5（Online First: 2026-10-23；正式期号：2027-01-21；投稿 2025-08-28，修回 2026-06-17，接收 2026-09-29） |
| **唯一标识与链接** | PMID: [`42914978`](https://pubmed.ncbi.nlm.nih.gov/42914978/) ｜ DOI: [`10.1016/j.cell.2026.09.062`](https://doi.org/10.1016/j.cell.2026.09.062) ｜ OpenAlex: [`W7223281798`](https://openalex.org/W7223281798) |
| **全文获取状态** | Hybrid Open Access（`CC BY-NC-ND 4.0`），已通过合规通道获取 23 页完整原版 PDF 并完成全文本与 6 组主图高精度拆解 |
| **第一作者与通讯作者** | **一作**：Hannah N. Bell（U-M, NCI K99 获得者）；**共同通讯**：Ilona Kryczek（U-M）、Margarida Barroso（Albany Medical College，内体-线粒体 Kiss-and-Run 铁转运权威）、Judy Lieberman（Harvard Medical School / Boston Children's，穿孔素/颗粒酶与 Gigantosome 发现者）、**Weiping Zou**（Lead Contact，U-M Rogel Cancer Center，T 细胞介导肿瘤铁死亡奠基人） |
| **核心合作者** | Joseph A. Trapani（Peter MacCallum Cancer Centre，提供 `Prf1-/-` 与 `GzmA/B-/-` 基因敲除鼠及孔道锁死突变体）、Yatrik M. Shah（U-M，结直肠癌铁代谢专家）、Miguel Gijon & Samantha Goodwin（Cayman Chemical，氧化脂质组学）、Raphael Rodriguez（Institut Curie，提供线粒体铁螯合剂 NarAM23） |
| **官方关键词** | `NK cell`、`T cell`、`ferroptosis`、`granzyme`、`immune checkpoint blockade`、`iron`、`mitochondria`、`perforin`（PubMed 刚上线尚未分配 MeSH） |
| **文献引用规模** | 参考文献共 103 篇；截至 2026-12 被引 `0`（2026-10 刚上线） |

## 科学背景与待解痛点：为什么这项发现改写教科书？

经典免疫学将细胞毒性淋巴细胞（CTL 与 NK 细胞）的颗粒胞吐杀伤拆解为“运输车 + 弹头”的固定分工：**穿孔素（Prf1）**在靶细胞质膜形成跨膜孔道（生理亚溶胞浓度下仅引发瞬时 $\text{Ca}^{2+}$ 内流与膜修复，不导致直接渗透裂解），从而把真正的杀伤蛋白酶——**颗粒酶（GzmA/B 等）**递送进靶细胞启动凋亡（Caspase 依赖/非依赖）或焦亡（如 GzmA 切割 GSDMB）。

然而，该领域长期存在三个悬而未决的悖论：

1. **颗粒酶缺失鼠仍能强力抑瘤**：早在二十余年前（Davis et al., 2001; Waterhouse et al., 2006; Regner et al., 2009），Joseph Trapani 等人就观察到 `GzmA/B-/-` 小鼠的 CTL/NK 细胞虽然丧失 DNA 片段化凋亡能力，却仍能通过一种动力学与表型迥异于经典凋亡的途径有效清除肿瘤，而 `Prf1-/-` 小鼠则彻底丧失肿瘤免疫监视。
2. **肿瘤微环境中的“高穿孔素、无颗粒酶”淋巴细胞亚群与内源蛋白酶抑制**：肿瘤细胞普遍高表达颗粒酶内源性丝氨酸蛋白酶抑制剂（如 `SERPINB1`、`SERPINB6`、`SERPINB9/PI-9`）及抗凋亡蛋白 `BCL-2`，且缺氧自噬会降解 GzmB，导致经典颗粒酶通路在实体瘤中频频失效。
3. **T 细胞诱发肿瘤铁死亡的“缺失执行者”**：Weiping Zou 团队在 2019 年 *Nature* 与 2022 年 *Cancer Cell* 中先后证实 T 细胞分泌的 IFN-$\gamma$ 通过下调 `SLC7A11`、协同花生四烯酸经 `ACSL4` 脂质重塑**敏化**肿瘤铁死亡，但 **IFN-$\gamma$ 单用并不足以直接杀伤肿瘤**——究竟是谁在免疫突触层面扣动了铁死亡的“直接扳机”？

本文以极高的实验严谨度证明：**穿孔素（Prf1）本身就是那个长期寻找的、不依赖颗粒酶的细胞毒性淋巴细胞铁死亡直接执行者。**

## 核心机制全景图（Mermaid）

下图整合了全文 Figures 1–6 的多尺度分子、细胞器与免疫治疗协同机制：

```mermaid
flowchart TD
    A["CTL / NK 细胞免疫突触释放: 亚溶胞剂量穿孔素 (Prf1)"] --> B["靶细胞质膜 Ca2+ 依赖性成孔 (TMH1 结构域必需)"]
    B --> C["触发膜修复性内吞 (Dynamin / 胆固醇依赖)"]
    D["胞外全转铁蛋白 (holo-TF) 结合 TFR (CD71)"] --> C
    E["膳食高铁 (3,000 ppm) 提升微环境与胞外铁供给"] --> D
    C --> F["Prf1 孔道与 TFR/TF 协同内化: 形成巨大内体 (Gigantosome)"]
    F --> G["胞质不稳定铁池升高 (DMT1 辅助转运)"]
    F --> H["内体-线粒体物理接触显著增多 (EEA1-TOM20 / Kiss-and-Run)"]
    H --> I["线粒体铁超载 (MitoFerroGreen 剂量依赖升高)"]
    I --> J["线粒体膜电位崩溃 (ΔΨm下降) + 甜甜圈样碎片化 + mitoROS 爆发"]
    J --> K["线粒体及膜磷脂过氧化: 氧化 PE 物种与 4-HNE 激增"]
    L["T 细胞来源 IFN-γ: 下调 SLC7A11 减少胱氨酸摄取"] -.->|"协同敏化 (非 Prf1 杀伤必需)"| K
    M["ACSL4 上调: 促进 PUFA 掺入膜磷脂"] -.-> K
    K --> N["肿瘤细胞铁死亡 (Ferroptosis): 绕过 SERPIN/BCL-2 凋亡耐药"]
    N --> O["强化 CD8+ T 细胞浸润与效应功能 (IFN-γ/TNF-α升高) 并协同抗 PD-L1"]
```

## 逐图实验逻辑与硬核数据拆解（Figures 1–6）

### Figure 1：穿孔素不依赖颗粒酶主导临床预后、ICB 响应与体内抗肿瘤免疫

作者首先在单细胞转录组水平量化了“只表达 Prf1 而缺乏 GzmA/B”的细胞毒淋巴细胞比例，随后用泛癌大队列、ICB 队列以及 `WT` / `GzmA/B-/-` / `Prf1-/-` 遗传小鼠逐层证伪“Prf1 仅是 Gzm 通道”的旧假设：

- **TME 中广泛存在 $\text{Prf1}^+\text{GzmA/B}^-$ 细胞群**：在人类结直肠癌（CRC）、黑色素瘤、三阴性乳腺癌（TNBC）和非小细胞肺癌（NSCLC）单细胞数据中，**15%–25%** 的 $\text{Prf1}^+$ T 细胞及 **3%–10%** 的 NK 细胞不表达 GzmA/B（Fig. 1A）；在小鼠 MC38、YUMM5.2、B16F10-OVA 及原位 LAKTP-CRC 类器官模型中该比例分别为 **10%–50%**（T 细胞）与 **3%–15%**（NK 细胞）（Fig. 1B）。
- **Prf1 独立于 GzmB 预测泛癌生存与 ICB 疗效**：
  - TCGA 泛癌队列（`n = 7,489`）：高 `PRF1` 显著改善总生存（`p = 0.0068`，Fig. 1C）。
  - 混合实体瘤 ICB 队列：高 `PRF1` 强力预测抗 PD-1（`n = 520`, `p = 4.6e-06`）、抗 PD-L1（`n = 486`, `p = 2e-09`）及抗 CTLA-4（`n = 121`, `p = 1.2e-05`）后的无病/总生存（Fig. 1D–E），且 ICBAtlas 中响应者 `PRF1` 显著高于无响应者（Fig. 1F）。
  - **多变量似然比检验（LRT）关键硬证**：仅纳入 `GZMB` 时预测模型 LRT 为 `8.64`；加入 `PRF1` 后 LRT 翻倍至 `17.36`，且 `PRF1` 保持独立显著性而 `GZMB` 失去统计学意义。
  - **“穿孔素主导表型（Prf1-dominant）”**：黑色素瘤 ICB 队列（Gide + Van Allen，`n = 109`）中，高 `PRF1/GZMB` 比值显著延长 OS（`p = 0.031`，Fig. 1G）；NSCLC 抗 PD-1 单细胞队列（`GSE243013`, `n = 221`: 82 pCR, 41 MPR, 98 non-MPR）中，假批量（pseudobulk）$\text{CD8}^+$ T 细胞与 NK 细胞的 `PRF1:GZMB` 及 `PRF1:GZMA` 比值在 pCR 组均显著高于 non-MPR 组（`p < 0.001` 至 `p < 0.0001`，Fig. 1H）。
- **体外与体内敲除对照确立 Gzm 非依赖性杀伤**：
  - 在人源 YT-INDY NK 细胞中分别敲除 `GZMB` 或 `PRF1` 后与 HT1080（肉瘤）、HCT116（结肠癌）、HeLa 共培养：`GzmB-/-` NK 细胞几乎完全保留杀伤力，而 `Prf1-/-` NK 细胞彻底丧失杀伤（Fig. 1I）。
  - 药理抑制 GzmB（1 μM GzmB inhibitor I）、广谱颗粒酶丝氨酸蛋白酶抑制剂 3,4-dichloroisocoumarin（250 μM）或泛 Caspase 抑制剂 ZVAD-FMK（5 μM）均不能削弱 NK 或 OT-I T 细胞杀伤（Fig. 1J–M）；RNA-seq 揭示人源 HT1080/HCT116/HeLa 高表达内源颗粒酶抑制蛋白 `SERPINB1` 与 `SERPINB6`（而小鼠敏感靶细胞 YAC-1 不表达，Fig. S1E），这合理化了实体瘤对 Gzm 凋亡的天然抵抗。
  - **四大同源小鼠肿瘤模型平行对比**（MC38、YUMM5.2、MCA-205、LLC）：与 WT 相比，`GzmA/B-/-` 小鼠的瘤重均无显著差异（`ns`），而 `Prf1-/-` 小鼠在全部 4 种模型中均出现肿瘤暴发式生长与瘤重激增（Fig. 1P–S）；且在 `Prf1-/-` 鼠中进一步清除 $\text{CD8}^+$ T 或 NK1.1 细胞不再加速肿瘤进展（Fig. 1T），并通过辐射骨髓/脾细胞过继重建证实其为淋巴细胞内源性功能（Fig. S1M）。

下文折叠块附 Figure 1 原版高清全图以供核对曲线与统计显著性：

> [!example]- 点击展开 Figure 1 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure1.webp]]

### Figure 2：亚溶胞穿孔素直接诱发肿瘤铁死亡，并与 RSL3 及 IFN-$\gamma$ 协同

为排除高浓度穿孔素引起的非调控性渗透坏死，作者严格滴定了**生理性亚溶胞剂量（sublytic Prf1）**：该剂量在短期内可诱导瞬时 $\text{Ca}^{2+}$ 内流并允许颗粒酶进入，但自身急性坏死率 `< 5%`（Fig. S2B–C）。

- **细胞死亡抑制剂谱系精准定性**：亚溶胞 Prf1 处理 4 h 后诱导的 PI 阳性死亡**无法**被坏死性凋亡抑制剂 Necrostatin-2（10 μM）、凋亡抑制剂 ZVAD-FMK（5 μM）或焦亡 Gasdermin D 抑制剂 LDC7559（20 μM）阻断（Fig. 2A）；相反，**铁螯合剂**（原文标注为 `deferiprone (DFO)` 50 μM、地拉罗司 `deferasirox (DFX)` 50 μM；注：化学惯例中 DFO 通常指去铁胺 deferoxamine，DFP 指去铁酮 deferiprone，此处忠实记录原文图注表述）以及**脂质自由基捕获抗氧化剂** Ferrostatin-1（3 μM）和 Liproxstatin-1（3 μM）在 HT1080、HCT116 与 HeLa 中均几乎完全逆转 Prf1 致死（Fig. 2B）。
- **细菌成孔毒素阴性对照证明 Prf1 特异性**：同样在含胆固醇质膜成孔的链球菌溶血素 O（SLO）诱导的细胞死亡**不能**被 Ferrostatin-1 挽救（Fig. S2G），说明并非任意打孔都能触发铁死亡。
- **ROS、脂质过氧化与氧化脂质组学铁证**：
  - 体外 Prf1 处理显著抬高总 ROS（CellRox Green, Fig. 2C）与膜脂质过氧化（BODIPY 581/591 C11, Fig. 2E, 2G）；Cayman Chemical 氧化脂质组学证实亚溶胞 Prf1 显著富集特征性过氧化磷脂酰乙醇胺物种：`PE(P-18:1_20:4;O)`、`PE(P-16:0_20:4;O)`（`*`）及 `PE(18:0_18:2;O)`（`*`）（Fig. 2F）。
  - 体内 MC38 模型中，`Prf1-/-` 宿主肿瘤的总 ROS（Fig. 2D）、4-HNE 免疫组化阳性细胞数（Fig. 2H）、腹腔模型肿瘤细胞 PI 死亡率（Fig. 2I）及氧化脂质比值（Fig. 2J）均显著低于 WT 宿主。
  - 人类 CRC 单细胞队列（`GSE178341`, `n = 62`）GSEA 显示，高 Prf1 免疫浸润肿瘤显著富集 WikiPathway 铁死亡基因集（`WP4313`, `p = 0.0003`，Fig. 2K）。
- **与 GPX4 抑制剂 RSL3 及 IFN-$\gamma$ 的协同与层级关系**：
  - 亚致死剂量 RSL3（0.25 μM）+ 非致死剂量 Prf1 产生剧烈协同杀伤（`****`，Fig. 2L）。
  - 黑色素瘤多变量 Cox 回归显示，控制 `PRF1` 后 `IFNG` 的保护效应丧失统计学显著性，而 `PRF1` 维持独立保护作用（Fig. S2L）。功能上，IFN-$\gamma$（10 ng/mL）预处理强效放大 Prf1 致死（Fig. 2M），且可被 Ferrostatin/Liproxstatin 完全阻断（Fig. 2N）；但阻断 IFN-$\gamma$ 受体（抗 IFNGR 抗体）**并不削弱** Prf1 自身的直接杀伤（Fig. S2O）。由此确立**双信号模型**：IFN-$\gamma$ 抑制 SLC7A11 削弱胱氨酸/GSH 护盾（“卸甲/敏化”），Prf1 直接引爆铁驱动脂质过氧化（“扣动扳机”）（Fig. 2O）。

下文折叠块附 Figure 2 原版高清全图：

> [!example]- 点击展开 Figure 2 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure2.webp]]

### Figure 3：膳食补铁以“免疫依赖、Prf1 依赖、GzmA/B 非依赖”方式抑瘤并协同抗 PD-L1

为检验全身铁供给能否放大体内 Prf1 铁死亡通路，作者使用 Dyets 定制 AIN-93G 配方饮食，对比标准对照铁饮食（`80 ppm` 元素铁）与高铁饮食（`3,000 ppm` 元素铁，造瘤前预处理 4 周）：

- **免疫健全与 `GzmA/B-/-` 小鼠显著抑瘤**：高铁饮食在 WT C57BL/6 小鼠中显著抑制 MC38（体积 `**`，瘤重 `p = 0.059`）与 YUMM5.2（体积与瘤重均 `**`）生长（Fig. 3A–B），在缺乏免疫系统的 NSG 小鼠中则毫无抑瘤效应（Fig. S3A–B）。关键的是，在 **`GzmA/B-/-` 小鼠**中，高铁饮食同样显著抑制 MC38（`*`）和 YUMM5.2（`*`）进展（Fig. 3C–D）。
- **`Prf1-/-` 小鼠彻底丧失获益——甚至暴露铁的“双刃剑”风险**：在 `Prf1-/-` 小鼠中，高铁饮食完全不能抑制 YUMM5.2（Fig. 3F），而在 MC38 模型中**高铁饮食组瘤重反而略高于正常饮食组（`*`，Fig. 3E）**！这一极其宝贵的反向结果说明：当宿主缺乏功能性 Prf1 介导的肿瘤铁死亡时，过量外源铁可能反被肿瘤用于增殖代谢；因此补铁获益严格依赖于功能完整的 Prf1 轴。
- **体内铁死亡因果确认与 IFNGR 非依赖性**：腹腔注射 Liproxstatin-1（30 mg/kg，每 3 天一次）在正常饮食下不改变 YUMM5.2 瘤重，却完全逆转了高铁饮食带来的抑瘤效应（`*`，Fig. 3G）。高铁饮食显著提升 MC38 瘤内 4-HNE 染色（`***`，Fig. 3H）与腹腔 B16F10 肿瘤脂质氧化（`*`，Fig. 3I），且在敲除 `IFNGR` 的 B16F0 肿瘤中抑瘤效应依然保留（Fig. S3C）。
- **重塑效应 T 细胞功能并增敏抗 PD-L1“药物假期”模型**：高铁饮食在 WT（而非 `Prf1-/-`）小鼠中增加肿瘤浸润 $\text{CD4}^+/\text{CD8}^+$ T 细胞（Fig. S3D），并显著提高瘤内 $\text{CD8}^+$ T 细胞的 IFN-$\gamma$（`**`）与 TNF-$\alpha$（`*`）分泌比例（Fig. 3J）。在 MC38 抗 PD-L1“药物假期（仅第 7/10/13 天给药 3 次）”模型中，**高铁饮食 + 抗 PD-L1 联合组几乎完全压制并消除肿瘤复发**（`**`，Fig. 3K），显著优于单药抗 PD-L1 或单纯高铁。

下文折叠块附 Figure 3 原版高清全图：

> [!example]- 点击展开 Figure 3 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure3.webp]]

### Figure 4：穿孔素成孔触发膜修复性 TFR（CD71）内吞，驱动主动铁摄取

Prf1 并未一致改变 TFR、DMT1、SLC7A11 或 GPX4 的总蛋白表达（仅上调 ACSL4，Fig. S4A），而是直接重塑了细胞铁转运的膜动力学：

- **主动、成孔依赖的胞内二价铁激增**：亚溶胞 Prf1 处理 4 h 显著提升 HT1080/HCT116/HeLa 胞内不稳定 $\text{Fe}^{2+}$（FerroOrange 与 RhoNox-1 探针双验证，Fig. 4A, S4B–C）。在阻断主动内吞的 `4°C` 条件下，Prf1 无法提升胞内铁（仅 `37°C` 有效，Fig. 4B），排除了铁离子经孔道被动扩散的假说。使用无法跨膜打孔的 **TMH1 锁死突变体（A144C-W373C）** 或细菌毒素 **SLO** 均无法引起胞内铁升高或脂质过氧化（Fig. 4C, S4D–G）。
- **劫持膜修复内吞将 TFR/holo-TF 拽入细胞**：Prf1 成孔会触发经典的 $\text{Ca}^{2+}$ 依赖性网格蛋白/发动蛋白膜修复内吞。使用 Dynamin 抑制剂 **Dynasore（5 μM）** 或胆固醇抽提剂 **M$\beta$CD（0.5 μM）** 阻断内吞可大幅挽救 Prf1 致死（`****`，Fig. 4E）。非透膜流式检测证实，Prf1 处理或 NK 细胞共培养均导致细胞膜表面 TFR（CD71）表达显著下降（Fig. 4F–G），同时酸敏感荧光标记转铁蛋白（pHRhodo-TF）内化显著激增（`**`，Fig. 4H）。
- **holo-TF 增效而自由铁盐无效，且 TFR + DMT1 双阻断/TFR 敲除验证因果**：
  - 无血清体系中补充铁饱和全转铁蛋白（holo-TF）显著放大 Prf1 杀伤（`****` / `*`，Fig. 4I），而直接补充可跨膜自由铁柠檬酸铁铵（FAC）则无协同效应（Fig. S4M）——精准锁定**受体介导的内吞铁通路**而非泛泛的自由铁浓度。
  - 联用 TFR 降解剂 **Ferristatin II（50 μM）** 与 **DMT1 阻滞剂 2（5 μM）**（或 Ferristatin II + `DMT1 shRNA`）显著压低线粒体铁激增并挽救细胞死亡（Fig. 4J–M）。
  - 敲除小鼠黑色素瘤 B16F10 的 `Tfr`（`Tfr-/-`）后，肿瘤细胞在体外耐受 Prf1 杀伤（`****`，Fig. 4N），在腹腔 NK 免疫杀伤体内模型中亦表现为线粒体铁降低（`**`，Fig. 4O）与肿瘤死亡减少（`**`，Fig. 4P）。

下文折叠块附 Figure 4 原版高清全图：

> [!example]- 点击展开 Figure 4 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure4.webp]]

### Figure 5：穿孔素引发线粒体铁超载、膜电位崩解与线粒体脂质 ROS 爆发

作者将焦点进一步聚焦于细胞铁代谢中枢——线粒体：

- **线粒体去极化与氧化磷酸化脆弱性**：亚溶胞 Prf1 或亚致死 NK 共培养均导致线粒体膜电位（$\Delta\Psi_m$，MT-1 与 TMRE 双探针）大幅下降（Fig. 5A–B）；氧化磷酸化解偶联剂 **CCCP（10 μM）** 与 Prf1 产生强效协同杀伤（`****`，Fig. 5C）。
- **线粒体超氧化物与线粒体脂质过氧化同步飙升**：Prf1 与 NK 共培养显著诱导线粒体超氧化物（MitoSoxGreen，Fig. 5D–E）以及线粒体特异性脂质过氧化（MitoPeDPP，Fig. 5F）。
- **剂量依赖性线粒体铁蓄积及线粒体靶向挽救**：
  - MitoFerroGreen 检测表明，Prf1 在 `6.25`、`12.5`、`25 ng/μL` 梯度下呈剂量依赖性急剧推高线粒体 $\text{Fe}^{2+}$（Fig. 5G），并在多种人类肿瘤细胞系、OT-I 抗原特异及异基因 T 细胞杀伤模型中普遍重现（Fig. S5J–N）。
  - **亚细胞定位因果验证**：线粒体靶向铁螯合剂 **NarAM23（1 μM）**（Fig. 5H）与线粒体靶向抗氧化剂 **Mitoquinone（MitoQ, 1 μM）**（Fig. 5I）均显著挽救 Prf1 诱导的细胞死亡（值得注意：当 Prf1 与 IFN-$\gamma$ 联用时，TFR/DMT1 双阻断可完全挽救而 MitoQ 不能完全挽救，提示 IFN-$\gamma$ 叠加后胞质/质膜过氧化贡献进一步扩大，Fig. S5H）。
  - **基因敲除 NK 对照**：WT 与 `GzmA/B-/-` NK 细胞均能强力诱导靶细胞线粒体铁超载，唯有 `Prf1-/-` NK 细胞显著丧失该能力（Fig. 5J）。

下文折叠块附 Figure 5 原版高清全图：

> [!example]- 点击展开 Figure 5 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure5.webp]]

### Figure 6：超分辨 3D 成像与电镜直击“巨型内体（Gigantosome）-线粒体”接触位点及临床结肠癌印证

这是全文最具视觉震撼力的亚细胞生物学证据，由 Margarida Barroso 与 Judy Lieberman 团队的看家成像技术联合呈现：

- **Airyscan 3D 超分辨共聚焦与 Imaris 表面接触面积（SCA）定量**：Prf1（2.5 ng/μL, 4 h）处理 HCT116 后，线粒体外膜标志 TOM20 呈现典型应激损伤形态——**“甜甜圈（donut）”样线粒体与严重碎片化**（Fig. 6A 箭头），单细胞线粒体数量与总体积均显著缩减（`***`，Fig. 6D–E）。与此同时，早期内体标志 EEA1 与 TOM20 之间的三维表面接触面积（`TOM20-EEA1 SCA`，归一化至线粒体总量）显著飙升（`***`，Fig. 6B–C）。
- **高压冷冻透射电镜（HPF-TEM）超微结构实证**：2000× 与 6000× 电镜直接捕捉到 Prf1 诱发形成的标志性异常巨型内吞泡——**Gigantosome**（由 Lieberman 组于 2011 年 *Nat Immunol* 命名），并且清晰可见 Gigantosome 膜与线粒体膜之间形成紧密物理接触（Fig. 6F 红色箭头），为“Kiss-and-Run”内体-线粒体直接铁递送提供了肉眼可见的结构基础。
- **活细胞动态时间序列追踪（TMRM + pHRhodo-TF）**：脉冲标记 2 min 后连续 3 轮时间序列（每轮 7 周期×2 s 间隔）定量显示，Prf1 显著增加单细胞内总 TF 信号（`***`，Fig. 6G）、单个 TF 内体平均体积（`***`，Fig. 6H）、TF 内体数量（`*`，Fig. 6I）以及 `TMRM-TF` 动态接触面积（`*`，Fig. 6J）；且随时间推进至第 3 轮采集时，Prf1 组胞内 TF 持续显著累积（`****`，Fig. 6K）。
- **人源结肠癌临床组织 ICP-MS 与 CD71 免疫预后关联**：对 9 例人类结肠癌肿瘤组织平行开展 RT-PCR 与电感耦合等离子体质谱（ICP-MS）铁定量，证实肿瘤内 *PRF1* mRNA 表达与组织绝对铁含量（ng iron / mg tissue）呈显著正相关（`Slope = 0.03`, `p = 0.02`，Fig. 6M）；此外，在抗 PD-1/PD-L1/CTLA-4 治疗队列中，高 `CD71`（`TFRC`）表达同样与更佳生存显著相关（Fig. S6G），赋予了 CD71 作为 ICB 伴随生物标志物的新视角。

下文折叠块附 Figure 6 原版高清全图：

> [!example]- 点击展开 Figure 6 高清原图（250 DPI）
> ![[assets/Annual2026_Top03_Figure6.webp]]

## 多学科生物信息与转化药物交叉核查（Science 插件实证）

本节所有蛋白注释、结构数、化合物理化参数、靶点成药性与临床试验数据均通过官方 Science 插件脚本实时核查（UniProt SPARQL、RCSB PDB、Open Targets v4 GraphQL、PubChem PUG-REST、ClinicalTrials.gov API v2），严格独立于论文原文。

### 1. 核心蛋白靶点全景注释与 Open Targets 成药性评估

| 基因 / 蛋白 | UniProt Accession (`Entry Name`) | Ensembl ID | 长度 (aa) | 亚细胞定位（UniProt / Open Targets） | 人类实验 PDB 结构数（RCSB） | Reactome 通路数 | 靶点成药性与遗传约束（Open Targets） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PRF1** (Perforin-1) | [`P14222`](https://www.uniprot.org/uniprotkb/P14222) (`PERF_HUMAN`) | `ENSG00000180644` | 555 | 胞质溶粒 (`Cytolytic granule`)、分泌型、靶细胞质膜跨膜孔道、内体腔 (`Endosome lumen`) | **0**（人类尚无实验结构；鼠源 Prf1 已有晶体/冷冻电镜孔道结构） | **1**（`R-HSA-9725371`） | **SM**：具 High-Quality Ligand 与 Druggable Family，无临床药；**AB**：膜/分泌高置信定位；**PROTAC**：具半衰期与小分子结合剂数据；临床候选药 `0`；gnomAD `lof o/e = 0.942`（单等位耐受，双等位致家族性噬血细胞综合征 FHL2） |
| **TFRC** (CD71 / Transferrin receptor 1) | [`P02786`](https://www.uniprot.org/uniprotkb/P02786) (`TFR1_HUMAN`) | `ENSG00000072274` | 760 | 细胞膜（II 型单次跨膜蛋白）、内体、溶酶体、黑素体、分泌型 | **24**（代表：`1CX8`, `1DE4`, `1SUV`, `11QC`, `11RN`） | **18**（核心：`R-HSA-917977` Transferrin endocytosis and recycling；`R-HSA-8856825` 网格蛋白内吞） | **SM**：High-Quality Pocket = True；**AB**：已达 **Phase 1**（A27.15, E2.3）；**其他模态（OC）**：已达 **Advanced Clinical / Approval**（如穿血脑屏障融合蛋白 Pabinafusp alfa）；gnomAD `lof o/e = 0.408`（中度必需基因约束，注意红系与中枢铁稳态安全窗） |
| **GPX4** (Phospholipid hydroperoxide GPX4) | [`P36969`](https://www.uniprot.org/uniprotkb/P36969) (`GPX4_HUMAN`) | `ENSG00000167468` | 197（线粒体）/ 170（胞质） | 线粒体、胞质、核质 | **23**（代表：`2GS3`, `2OBI`, `5H5Q`, `5H5R`, `5H5S`） | **7**（花生四烯酸及消退素脂质过氧化物还原） | **SM**：**Structure with Ligand = True** 且 **High-Quality Ligand = True**（含硒代半胱氨酸 Sec 催化中心，表面浅平故无高分口袋，目前临床候选药 `0`；注：2026 年度 Top #16 *Cell* 报道了首款口服生物利用度 GPX4 抑制剂 KY0418）；**PROTAC**：具泛素化、半衰期与小分子结合剂数据；`lof o/e = 1.008` |
| **ACSL4** (Long-chain-fatty-acid--CoA ligase 4) | [`O60488`](https://www.uniprot.org/uniprotkb/O60488) (`ACSL4_HUMAN`) | `ENSG00000068366` | 711 / 670 | 线粒体外膜、内质网膜、质膜、高尔基体（III 型跨膜蛋白） | **0** | **2**（`R-HSA-75876` 极长链脂酰 CoA 合成等） | 催化长链多不饱和脂肪酸（如花生四烯酸）酯化并掺入膜 PE，决定铁死亡底物供给；本文证实 Prf1 处理后 ACSL4 蛋白水平上调；临床候选药 `0` |

### 2. 临床常用补铁剂 PubChem 化学信息核查

考虑到本文提出了“膳食/外源补铁协同 ICB”的转化构想，而临床肿瘤患者常采用口服或静脉补铁纠正缺铁性贫血，下表通过 `pubchem_api.py` 核查了三类代表性临床补铁剂的化学参数：

| 临床补铁剂 | 给药途径 | PubChem 标识符 | 分子式 | 分子量 (MW, Da) | 关键理化参数与药学备注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **硫酸亚铁 (Ferrous sulfate)** | 口服（一线经典） | **CID [`24393`](https://pubchem.ncbi.nlm.nih.gov/compound/24393)** | `FeO4S` | `151.91` | 精确质量 `151.886665`；TPSA `88.6 Å²`；InChIKey `BAUYGSIQEAFULO-UHFFFAOYSA-L`；释放游离 $\text{Fe}^{2+}$，易受肠道铁调素（Hepcidin）调控且胃肠道刺激明显 |
| **羧基麦芽糖铁 (Ferric carboxymaltose / Injectafer)** | 静脉（现代高剂量 IV 铁剂） | **SID `386330727`**（CAS `9007-72-1`）关联单体 **CID [`139266768`](https://pubchem.ncbi.nlm.nih.gov/compound/139266768)** | `C24H44FeO25-`（单体配合物） | `788.4`（单体配合物） | TPSA `382 Å²`；临床实际给药形态为高分子量多核氢氧化铁-羧基麦芽糖胶体复合物（~150 kDa），可绕过肿瘤慢性炎症引起的高铁调素肠道吸收障碍，单次快速高剂量静脉补铁，且低游离铁急性毒性 |
| **枸橼酸铁 (Ferric citrate)** | 口服（备选） | **CID [`61300`](https://pubchem.ncbi.nlm.nih.gov/compound/61300)** | `C6H5FeO7` | `244.94` | 精确质量 `244.938463`；TPSA `141 Å²`；InChIKey `NPFOYSMITVOQOS-UHFFFAOYSA-K`；兼作高磷血症磷结合剂与补铁剂 |

### 3. ClinicalTrials.gov“铁干预 × 肿瘤免疫治疗”临床试验版图核查

通过 `clinical_trials_api.py`（ClinicalTrials.gov API v2）检索显示，目前全球范围内明确将**铁制剂干预与肿瘤免疫检查点抑制剂联合**的临床试验数量极少——严格限定 `cancer` + `intervention=iron` + `immunotherapy` 仅 **3 项**；扩展至 `checkpoint/PD-1/PD-L1/pembrolizumab/nivolumab` 等共 **8 项**；宽泛纳入 `ferrous/ferric/ferumoxytol/ferric carboxymaltose` 与 ICB 共 **23 项**，绝大多数尚处于探索或成像示踪阶段，存在巨大的蓝海转化窗口：

| NCT 编号 | 试验标题与核心方案 | 阶段 / 状态 | 拟入组 / 主导机构 | 与本文机制的转化关联度 |
| :--- | :--- | :--- | :--- | :--- |
| [`NCT07872696`](https://clinicaltrials.gov/study/NCT07872696) | **口服硫酸亚铁/琥珀酸亚铁 + 斯鲁利单抗（抗 PD-1）+ SOX** 新辅助治疗胃癌前瞻性队列研究 | Phase 2 ｜ `NOT_YET_RECRUITING`（2026-09 启动） | `N = 54` ｜ 华中科技大学同济医学院附属协和医院 | **极高（直接呼应本文）**：首次在实体瘤新辅助免疫化疗中前瞻性评估口服二价铁增敏 PD-1 阻断的疗效，极适合同步回测活检中 `PRF1/GZMB`、CD71 与 4-HNE 生物标志物 |
| [`NCT06508827`](https://clinicaltrials.gov/study/NCT06508827) | **静脉右旋糖酐铁（1,000 mg IV）联合标准免疫治疗**用于伴缺铁性贫血的黑色素瘤 | Phase 2 ｜ `WITHDRAWN`（2025-05） | `N = 0` ｜ 印第安纳大学 | **极高**：原本直接检验 IV 补铁增敏黑色素瘤 ICB，撤回可能反映入组/方案设计挑战，也提示静脉补铁的剂型选择（如羧基麦芽糖铁对比右旋糖酐铁）与人群分层需更精细设计 |
| [`NCT03347617`](https://clinicaltrials.gov/study/NCT03347617) / [`NCT03325166`](https://clinicaltrials.gov/study/NCT03325166) | **氧化铁纳米粒 Ferumoxytol + 帕博利珠单抗（抗 PD-1）**用于胶质母细胞瘤 / NSCLC 脑转移 | Phase 2 ｜ `TERMINATED` | `N = 52` / `N = 2` ｜ OHSU Knight Cancer Institute | **中等**：初衷是将 Ferumoxytol 用作 MRI 巨噬细胞炎症成像示踪剂，客观上也提供了静脉纳米铁与抗 PD-1 联用的临床安全性先例 |
| [`NCT02125344`](https://clinicaltrials.gov/study/NCT02125344) | GeparOcto：高危早期乳腺癌新辅助化疗联合**静脉羧基麦芽糖铁（Ferric carboxymaltose）** | Phase 3 ｜ `COMPLETED` | `N = 961` ｜ GBG Forschungs GmbH | **背景安全参考**：大规模 III 期肿瘤队列验证了羧基麦芽糖铁在肿瘤围治疗期静脉应用的安全性与可行性 |

## 批判性方法学审视、横向关联与未来研究启发

> [!warning] 方法学局限性与关键“双刃剑”警示（基于全文实证与独立审视）
> 1. **膳食补铁的 Prf1 依赖性安全红线（Fig. 3E 的隐藏警示）**：在缺乏 Prf1 的 `Prf1-/-` 小鼠 MC38 模型中，3,000 ppm 高铁饮食不仅未能抑瘤，反而使瘤重**显著高于**正常饮食组（`*`）。这与既往报道的“铁促进结肠癌糖酵解与增殖”（Liu et al., 2023; Kim et al., 2023）及“铁螯合激活卵巢癌先天免疫”（Sandoval et al., 2024）完全吻合。因此，临床若盲目对“免疫冷肿瘤（低 $\text{CD8}^+$ 浸润 / 低 `PRF1` / 低 `CD71`）”患者大剂量补铁，存在**适得其反促瘤**的真实风险，未来临床转化必须以基线 `PRF1`、`CD71` 及血清铁/铁蛋白/铁调素状态进行精准伴随分层。
> 2. **小鼠 3,000 ppm 膳食铁剂量与人类药代转换**：本研究小鼠高铁饮食含 3,000 ppm 元素铁（为对照 80 ppm 的 37.5 倍）且需预处理 4 周；在人类癌症患者中，慢性炎症常上调肝脏 Hepcidin 锁死肠道铁吸收，单纯高剂量口服铁往往难以达到同等局部铁负荷且易引发胃肠菌群紊乱——静脉高剂量铁剂（如羧基麦芽糖铁或铁纳米递送系统）或是更现实的临床桥接路径。
> 3. **重组穿孔素与真实免疫突触极化递送的差距**：作者在 Limitations 中坦诚指出，体外均质加入重组 Prf1（来自大肠杆菌表达体系）虽便于精准滴定亚溶胞窗口，但与 CTL/NK 在免疫突触局部微区瞬时高浓度极化释放穿孔素的生物物理动力学仍有差异；同时，**Prf1 与 Gzm 协同激活时，细胞如何决定走向凋亡、焦亡还是铁死亡的层级开关（hierarchy）**尚待进一步解析。
> 4. **图注化学简称与统计呈现细节**：正文与 Fig. 2B 将 `deferiprone` 简写为 `DFO`（药理学通常将 `DFO` 专指去铁胺 deferoxamine，将 `DFP` 指去铁酮 deferiprone）；此外，STAR Methods 说明体外统计检验基于单次代表性实验的技术重复（虽声明在至少 3 次独立生物学重复中均各自显著），阅读时应结合多细胞系、基因敲除及多体内模型的一致性进行综合评估。

### 与 2026 年度 Top 50 兄弟研究的横向拼图

把本文放进 2026 年整个肿瘤代谢与免疫全景中，会看到一张极为震撼的**“铁死亡 × 免疫微环境”多维攻防网**：

- **正反免疫闭环（对接 Top #5 *Cell*, Liu et al.）**：本文揭示 CTL/NK 借 Prf1 主动处决肿瘤发生铁死亡；但 Top #5 指出铁死亡癌细胞会释放**胞外 GPX4** 结合树突状细胞 `ZP3` 受体、经 cAMP-PRKA 抑制 DC 糖酵解从而踩下“免疫原性刹车”。两者合看提示：**膳食/静脉补铁（放大 Prf1 铁死亡）+ 阻断胞外 GPX4-ZP3（解除 DC 刹车）+ 抗 PD-L1** 构成极具潜力的下一代三联免疫代谢方案。
- **双边铁死亡博弈（对接 Top #9 *Cell*, Chen et al. 与 Top #36 *Nature*）**：补铁虽可经 Prf1 加速肿瘤铁死亡，但微环境中 $\text{CD8}^+$ T 细胞自身亦面临核黄素（VB2）剥夺（SLC52A2/SLC52A3 竞争）或高 PUFA 饮食诱发的 **T 细胞自身铁死亡**。未来设计“补铁增敏 ICB”方案时，需严密监测瘤内效应 T 细胞自身的线粒体铁负荷与氧化应激耐受阈值。
- **破解铁死亡内源耐药（对接 Top #15 *Nature* 精胺螯合铁 & Top #16 *Cell* 口服 GPX4 抑制剂 KY0418）**：Top #15 揭示肿瘤可借 ALDH18A1 合成**精胺（Spermine）作为内源 $\text{Fe}^{2+}$ 螯合剂**中和铁死亡，而本文 Fig. 2L 证实 GPX4 抑制剂（RSL3）与 Prf1 具极强协同效应；将口服 GPX4 抑制剂（如 KY0418）或精胺合成抑制剂与高 Prf1 细胞疗法（CAR-T / TCR-T / NK 疗法）联用，有望攻克高表达 `SERPINB` / `BCL-2` 的抗凋亡实体瘤。

### 实验室可立即落地的衍生课题设想

1. **CAR-T / CAR-NK 的“穿孔素增效 + 抗凋亡瘤穿透”改造**：对于高表达 `BCL-2` 或 `SERPINB9` 而抵抗 GzmB 凋亡的难治实体瘤，可在 CAR-T/NK 中探索强化 `PRF1` 表达或与靶向肿瘤微环境的铁纳米载药联用，并检测靶细胞 `TFRC/CD71` 表达作为入组生物标志物。
2. **解析 Prf1 孔道特异性募集 TFR 内吞的分子桥梁**：为什么 Prf1 成孔能强力诱发 TFR 内吞与 Gigantosome-线粒体接触，而同样在含胆固醇膜打孔的细菌毒素 SLO 却完全不能？利用邻近标记（TurboID/APEX2）解析 Prf1 孔道微区脂筏蛋白组（如 ESCRT、Rab 家族、MFN2/VDAC 等内体-线粒体锚定蛋白），将揭开免疫突触操控细胞器互作的底层密码。
3. **基于 `PRF1/GZMB` 比值 + `TFRC` + 血清铁谱的 ICB 联合预测模型**：在真实世界胃癌（如对标 `NCT07872696`）或结直肠癌免疫治疗队列中，联合验证肿瘤基线 `PRF1:GZMB`、肿瘤细胞 `CD71`（IHC）与外周血血清铁/转铁蛋白饱和度对 pCR 的联合预测效能。

## 核查数据源与合规声明

本研究深度精读整合并严格核实了以下权威开放数据与文献来源（遵循各数据库许可与使用条款）：

- **原文全文与图源**：*Cell* Open Access Article (`CC BY-NC-ND 4.0`)，经 OpenAlex Content API（[`W7223281798`](https://openalex.org/W7223281798)）合规下载并拆解，原文链接 [`https://doi.org/10.1016/j.cell.2026.09.062`](https://doi.org/10.1016/j.cell.2026.09.062) / PubMed [`https://pubmed.ncbi.nlm.nih.gov/42914978/`](https://pubmed.ncbi.nlm.nih.gov/42914978/)。
- **跨学科交叉核查工具**：UniProt Knowledgebase（SPARQL 端点，条款见 `https://www.uniprot.org/help/license`）、RCSB PDB（条款见 `https://www.rcsb.org/pages/usage-policy`）、Open Targets Platform v4（条款见 `https://platform-docs.opentargets.org/licence`）、PubChem PUG-REST（条款见 `https://pubchem.ncbi.nlm.nih.gov/docs/citation-guidelines`）及 ClinicalTrials.gov API v2（`https://clinicaltrials.gov/`）。
