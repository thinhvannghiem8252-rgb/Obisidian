---
title: Temperate phages enhance bacterial host fitness via RNA-guided flagellar remodelling
tags:
- Literature/GeneEditing
- phage-defense/lysogenic-conversion
- rna-guided/tldr
- structural-biology/cryo-em
- host-pathogen/tlr5-evasion
- evolution/tnpb-domestication
- synthetic-biology/crispri
authors:
- Matt W. G. Walker
- Egill Richard
- Tanner Wiegand
- Jing Wang
- Zaofeng Yang
- Americo A. Casas-Ciniglio
- Florian T. Hoffmann
- Hamna Shahnawaz
- Ryan G. Gaudet
- Nicholas Arpaia
- Israel S. Fernández
- Samuel H. Sternberg
journal: Nature Microbiology
year: 2026
published: '2026-05-27'
doi: 10.1038/s41564-026-02355-x
status: 精读完成
related: []
collections:
- 基因编辑/4. 原核抗噬菌体免疫与反防御机制
citekey: walkerTemperatePhagesEnhance2026
zotero-key: F5XXF8XJ
zotero_uri: zotero://select/library/items/F5XXF8XJ
---

# Temperate phages enhance bacterial host fitness via RNA-guided flagellar remodelling

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/F5XXF8XJ)
> - **PDF 附件**：[Walker 等 - 2026 - Temperate phages enhance bacterial host fitness via RNA-guided flagellar remodelling.pdf](file:///C:/Users/yang/Zotero/storage/JF2NXSZ6/Walker%20%E7%AD%89%20-%202026%20-%20Temperate%20phages%20enhance%20bacterial%20host%20fitness%20via%20RNA-guided%20flagellar%20remodelling.pdf)
> - **Citekey**：`@walkerTemperatePhagesEnhance2026`

---

> [!info] 文献元数据与核心定位
> - **英文标题**：*Temperate phages enhance bacterial host fitness via RNA-guided flagellar remodelling*
> - **作者与通讯单位**：Matt W. G. Walker†, Egill Richard†, Tanner Wiegand, Jing Wang, Zaofeng Yang, Americo A. Casas-Ciniglio, Florian T. Hoffmann, Hamna Shahnawaz, Ryan G. Gaudet, Nicholas Arpaia, Israel S. Fernández & **Samuel H. Sternberg**（哥伦比亚大学 / HHMI；冷冻电镜合作单位：纽约结构生物学中心 Simons 电镜中心 & 西班牙巴斯克大学 Instituto Biofisika）
> - **期刊与 DOI**：*Nature Microbiology*（2026；收稿 2025-07-10，接收 2026-04-10），`https://doi.org/10.1038/s41564-026-02355-x`
> - **公开数据与代码**：高通量测序原始数据（RNA-seq / ChIP-seq / RIP-seq / 长读长测序）存管于 NCBI SRA（BioProject: `PRJNA1256936`）；自定义生信脚本存管于 Zenodo（`10.5281/zenodo.15307114`）；本篇主文及 Reporting Summary 中 **Cryo-EM PDB / EMDB 登录号原文未报告**（统计见未附主 PDF 的 Supplementary Table 8；结构比对引用参照结构 *Salmonella typhimurium* FliC `PDB: 1UCU` 与 *Danio rerio* TLR5–FliC 复合物 `PDB: 3V47`）；相关专利申请 `PCT/US24/40027`。
> - **一句话科学突破**：本研究以人类临床分离株 *Enterobacter* sp. BIDMC93 及其整合的 53.5 kb 鞭毛重塑温和噬菌体（FRφ）为模型，揭示原噬菌体编码的 [[TnpB样核酸酶失活阻遏子|TnpB-like nuclease-dead repressor (TldR)]] 通过 RNA 引导沉默宿主鞭毛蛋白基因 *fliC*<sub>H</sub>，并由噬菌体编码异构体 FliC<sub>P</sub> 重建外径增厚至 ~380 Å 的网状交联鞭毛丝，从而在**不依赖超感染排除或抗嗜鞭毛噬菌体防御**的前提下，同步赋予宿主菌 **3.1 倍运动性增益**、**约 53% 的人源 TLR5/NF-κB 免疫逃逸**及**小鼠肠道 25 天约 1.5–2 个数量级的定植优势**；进一步在肠道共生菌中发现与 [[RNA结合翻译阻遏蛋白CsrA|CsrA]] 偶联的“转录+翻译”双重阻遏型 TldR 及宿主 [[双链RNA内切酶RNase III|RNase III]] 加工的双引导 RNA（dual-gRNA），勾勒出与 CRISPR-Cas 平行的 RNA 引导基因调控演化谱系。

## 1. 研究背景与核心科学问题

在原核生物与可移动遗传元件（MGE）的长期协同演化中，来自 IS200/IS605 与 IS607 转座子家族的 RNA 引导 DNA 内切酶 TnpB 被视为 CRISPR-Cas12 效应蛋白的演化祖先 `[背景补充]`。Sternberg 课题组前期工作（Wiegand et al., *Nature* 2024）发现，TnpB 超家族在演化中经历了多次独立的 RuvC 催化活性位点失活事件，却完整保留了引导 RNA（gRNA）结合与 RNA–DNA 互补配对靶向能力，由此演化出一类天然的 RNA 引导转录因子——**TldR**（功能类似人工改造的 CRISPRi 阻遏系统）。

令人注目的是，其中一个特殊的 TldR 分支并不位于经典转座子内，而是整合在细菌染色体的温和原噬菌体中，并与一个高度分化的噬菌体编码鞭毛蛋白同源基因（*fliC*<sub>P</sub>）紧密连锁。[[溶原转换|lysogenic conversion]] 虽常见于毒素编码（如霍乱弧菌 CTXφ）、生物膜调控或抗噬菌体防御，但原噬菌体直接接管并重塑细菌鞭毛这一高度保守、结构精密的胞外运动细胞器极为罕见。由此引出四个核心科学问题：
1. **生理表型与分子约束**：FRφ 介导的 FliC<sub>H</sub> → FliC<sub>P</sub> 鞭毛身份切换会引发何种可定量表型？TldR 沉默 *fliC*<sub>H</sub> 遵循怎样的 gRNA 种子区与 [[靶标邻近基序|target adjacent motif (TAM)]] 约束？
2. **结构力学基础**：FliC<sub>P</sub> 与宿主 FliC<sub>H</sub> 在原子/近原子分辨率三维架构上有何本质差异？为何前者具备本征运动增强特性？
3. **演化选择压力甄别**：FRφ 鞭毛重塑究竟是为了抵御自身或异源 [[嗜鞭毛噬菌体|flagellotropic phage]] 入侵（即 [[超感染排除|superinfection exclusion (SIE)]] / 噬菌体间竞争），还是为了直接提升宿主菌在哺乳动物肠道微生态中的适应度（免疫逃逸与定植）？
4. **调控范式普适性**：在非噬菌体来源的肠道共生菌基因组中，TldR 是否演化出更复杂的转录/翻译协同调控与 RNA 加工机制？

```mermaid
flowchart TD
    A["温和噬菌体 FRφ (53.5 kb) 经 FhuA-TonB 入侵并整合至 attB"] --> B["原噬菌体 3' 端高表达 tldR-gRNA 与 fliC_P"]
    B --> C["TldR-gRNA 识别 TAM + 6-nt 种子区"]
    C --> D["空间位阻沉默宿主 fliC_H 启动子"]
    B --> E["FliC_P 单体 (556 aa, 含新增 D4 域) 接管装配"]
    D --> E
    E --> F["鞭毛丝外径 240 Å 增厚至 380 Å (Up/Down 跨两圈网状锁合)"]
    F --> G["表型 1: 软琼脂运动晕圈提升 3.1 倍 (2.7 → 8.5 cm)"]
    F --> H["表型 2: 外域屏蔽抑制单体脱落, 人源 TLR5/NF-κB 激活降低 ~53%"]
    G --> I["生态结局: 小鼠肠道 25 天定植丰度提高 1.5–2 个数量级"]
    H --> I
    A -.->|"排除假说"| J["非 SIE (受体为外膜 FhuA, 与鞭毛无关) 且 1,144 株污水筛选 0 株嗜鞭毛噬菌体"]
```

## 2. 核心机制与工程参数全景速查表

> [!abstract] 工程参数提取说明
> 下表所有数据均严格核对自正文、Methods、Figure 1–6 及 Extended Data Fig. 1–10；主文及扩展图未给出精确数值的参数统一标注“原文未报告”，必要的领域背景标注 `[背景补充]`。

| 维度 | 参数 / 元件 | 精确规格与定量数据 | 验证模型 / 关键对照 |
| :--- | :--- | :--- | :--- |
| **宿主与原噬菌体底盘** | 临床宿主菌株 | *Enterobacter* sp. BIDMC93（基因组 ~4.676 Mbp；本研究采用 `ΔfliC2` 洁净背景以排除仅存在于 ~4.4% 基因组中的非调控孤立拷贝 *fliC2*） | 396 株含 *fliC*<sub>P</sub>–*tldR* 基因组分析：~93% 共存 TldR 靶向型 *fliC*<sub>H</sub> |
| **原噬菌体尺寸与形态** | FRφ（Flagellin Remodelling phage） | 全长 **53.5 kb**（位于基因组 ~1,660–1,713 kbp）；长尾噬菌体样（Siphoviridae-like，二十面体头部 + 长而柔韧不可收缩尾部） | Cryo-EM 负染/冷冻电镜成像（Fig. 3c）；λ-Red 重组敲除并精准重建 `attB` |
| **RNA 引导阻遏子** | EntTldR / OspTldR | 失活 RuvC 活性位点的 TnpB 同源物（本篇未单列 EntTldR 精确 aa 长度：**原文未报告**；TnpB/TldR 家族典型尺寸约 350–450 aa `[背景补充]`） | ChIP-seq 验证 EntTldR 原生结合 *fliC*<sub>H</sub> 启动子；RIP-seq 验证原生结合 gRNA |
| **引导 RNA 约束** | TAM 与种子区（Seed） | TAM 位于 `-5` 至 `-1`；**1–6 nt 种子区**为阻遏必需（6 nt 即产生明显抑制 Halo ~2.3 cm，**≥8 nt 达完全沉默** Halo ~0.4 cm）；1–6 nt 内 2-nt 错配完全去阻遏（~6.3–7.7 cm），7–16 nt 错配及天然同源错配均保留强沉默 | *E. coli* AW405 运动性报告体系（J23105 驱动 TldR，J23119 驱动 gRNA） |
| **宿主鞭毛蛋白** | EntFliC<sub>H</sub> | **482 aa**（~51 kDa）；结构域：D0n (9–34), D1n (45–176), D2 (188–279), D3 (284–390), D1c (392–440), D0c (445–480) | Cryo-EM 全局分辨率 **3.7 Å**（5× 经典螺旋对称：rise 24.4 Å, twist −33.5°） |
| **噬菌体鞭毛蛋白** | EntFliC<sub>P</sub> | **556 aa**（~60 kDa，较 FliC<sub>H</sub> 长 74 aa）；新增 **D4** 外域（D2n–D3n–D4–D3c–D2c，约 214–465 aa） | Cryo-EM 混合重建 **7.0 Å**（核心 3.5 Å + 无对称外层 7.0 Å） |
| **鞭毛丝超微几何** | 直径、孔道与对称性 | 共用 11 原丝/圈、核心直径 **~120 Å**、中央输出孔道 **~25 Å**；丝体外径：FliC<sub>H</sub> **~240 Å** vs FliC<sub>P</sub> **~380 Å**（增厚 +58%） | FliC<sub>P</sub> 呈 `down-down-up` / 邻丝 `up-up-down` 180° 翻转二聚体，跨 ~2 螺旋圈互作 |
| **关键界面互作基序** | FliC<sub>P</sub> 外域锁扣 | **N319–L320–T321–K322–N323**；突变（N319A, N319A–N323A, ΔN319–N323）使 Halo 从 ~8.8 cm 骤降至 **~0.5–0.8 cm** | 远端柔性环 **T235–I239** 突变（T238A 等）仍保留 ~6.5–7.9 cm；嵌合体（P 核心 + H 外域）回退至 ~5.3 cm |
| **运动性定量增益** | 软琼脂晕圈（0.2% 琼脂，30 °C，18 h） | 非溶原株 **~2.7 cm** vs WT 溶原株 **~8.5 cm**（**3.1 倍**，`****P < 0.0001`）；组成型表达（J23105）：*E. coli* 5.0 → 8.4 cm (`*P < 0.05`)，*Ent* 5.0 → 8.5 cm (`***P < 0.001`) | 敲除 *fliC*<sub>P</sub>、*tldR* 或换用 NT gRNA 均降至 ~1.1–1.2 cm；LB 生长速率无显著差异（n.s.） |
| **尾丝洗牌子与受体** | Gin–TFP Shufflon & FhuA | 3 种 C 端异构体：**N-C1 (421 aa, ~50%)**、**N-C2 (434 aa, ~25%，唯一感染 *Ent* 活性态)**、**N-C3 (410 aa, ~25%)**；宿主受体为外膜 β-桶 **FhuA**（依赖内膜 **TonB**） | `Δgin` 锁定单态验证；`ΔcI`/`ΔcII` 转化为裂解态；5 株抗性突变体（3× *fhuA*, 2× *tonB*）；*E. coli* MG1655 异源表达 FhuA 获得裂解敏感性 |
| **环境噬菌体筛查** | 污水嗜鞭毛噬菌体筛选 | 三地污水（纽约、波士顿、博兹曼）共筛选 **1,144 株**噬菌体（632 株 96 针复印法 + 512 株 [[噬菌体共培养发现法|Phage DisCo]]） | **0 株**依赖 FliC<sub>H</sub> 感染（*E. coli* χ 噬菌体与 *Ent* `ΔcI`/`ΔfhuA` 阳性对照均有效） |
| **先天免疫逃逸** | 人源 HEK293T-Blue-hTLR5（MOI ≈ 20–30） | 非溶原株 NF-κB 激活为 WT 溶原株的 **~215% vs 100%**（降低 **~53%**，`***P = 0.000131`）；异源表达时 FliC<sub>H</sub> 达 FliC<sub>P</sub> 的 **~4.7 倍**（~470% vs 100%，`****P = 1.97×10⁻⁵`） | 嵌合体（FliC<sub>P</sub> D0–D1 + FliC<sub>H</sub> D2–D3）恢复至 ~355%（`**P = 0.0040`），证实外域结构主导逃逸 |
| **体内肠道定植** | 6 周龄 C57BL/6 雌鼠（n = 5/组） | 连续 3 天灌胃 ~6×10⁹ CFU/次（`Δint` 锁定原噬菌体防止切离）；灌胃后 24 h 至 **第 25 天**，+FRφ 组粪便丰度持续显著高于 –FRφ 组（第 10–25 天高出 **1.5–2 个数量级**，`*q < 0.05`） | 两组体重增长正常（无致病性）；72 h 结晶紫生物膜测定无差异（`P = 0.7906`, n.s.） |
| **共生菌双重调控** | CsrA 关联型 TldR（*Oscillibacter* 等） | TldR 靶向远端 *fliC* **5′ ORF**（如 Osp TAM `5′-AACAC-3′`）阻断 RNAP 延伸；CsrA 结合同一 *fliC* 5′ UTR 茎环 **`5′-CAAGGAUG-3′`**（共识 `CARGGAUG`）阻断核糖体翻译 | OspTldR gRNA 24 bp 扩张茎环被 **RNase III** 切为 13 bp + 2-nt 3′ 悬端；上游 **Hin** 倒位酶催化 ~120 bp（121/123 bp）FliA 启动子倒位 |

## 3. RNA 引导鞭毛重塑与 6-nt 种子区约束机制（Fig. 1 & Extended Data Fig. 1–2）

> [!tip] 机制直觉类比：底盘产线的“停产切换令”与“高扭矩螺旋桨升级”
> 将细菌鞭毛马达类比为一台高速推进的船舶主机，宿主原装的 FliC<sub>H</sub> 是标准薄壁螺旋桨。温和噬菌体 FRφ 整合进细菌基因组后，并非简单地在产线上混入新零件（混装会导致结构失配），而是同时下达两道指令：第一道指令由 **TldR–gRNA** 作为“精准断路器”，卡死宿主原装零件 *fliC*<sub>H</sub> 的启动开关（启动子），使其停产；第二道指令全速开启噬菌体自带的升级零件 *fliC*<sub>P</sub> 产线，让整条鞭毛螺旋桨彻底换装为高刚度、宽叶片的增强型号，从而在同等马达功率下获得 3 倍以上的推进效率。

![c4p17_walker2026_mech1](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech1.webp)

> [!tip] 原理插图导读（定制图 1）
> 该图将非溶原态（Panel a）与 FRφ 溶原态（Panel b）的转录调控与表型输出并列对照，并在 Panel c 中量化呈现了 TldR 引导 RNA 的 6-nt 种子区阈值效应：0–4 nt 匹配几乎无抑制能力，6 nt 触发显著运动衰减，≥8 nt 实现彻底基因沉默。

### 3.1 核心原图逐 Panel 深度拆解（Fig. 1 & Extended Data Fig. 1）

![c4p17_walker2026_fig1](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig1.png)

- **Fig. 1a（总体机制示意）**：非溶原株中 *fliC*<sub>H</sub> 自由转录并装配经典棕色鞭毛；溶原株中 53.5 kb 原噬菌体 FRφ 表达 TldR–gRNA 复合物，反式结合宿主 *fliC*<sub>H</sub> 启动子区的靶位点阻断 RNA 聚合酶（RNAP）起始，同时表达 *fliC*<sub>P</sub> 装配蓝色重构鞭毛，引出运动性改变、免疫逃逸与噬菌体竞争三大假说。
- **Fig. 1b–c（原噬菌体敲除与运动性定量）**：作者利用 λ-Red 重组工程精准切除 53.5 kb FRφ 并完整复原 `attB` 整合位点。在 0.2% 半固体软琼脂平板（30 °C, 18 h）上，WT 溶原株运动晕圈直径高达 **~8.5 cm**，而 `Δprophage` 非溶原株骤降至 **~2.7 cm**（`****P < 0.0001`，3.1 倍落差），双敲除株 `ΔfliC`<sub>H</sub> `Δprophage` 完全丧失运动能力（~0.4 cm）。
- **Fig. 1d（本征生物物理特性验证）**：为区分“表达量差异”与“蛋白本身物理特性”，作者在无内源鞭毛的 *E. coli* AW405 与 *Enterobacter* 背景下，使用完全相同的中等强度组成型启动子（`J23105`）分别表达 *fliC*<sub>H</sub> 或 *fliC*<sub>P</sub>。无论在同源还是异源底盘中，FliC<sub>P</sub> 的运动晕圈（~8.4–8.5 cm）均显著大于 FliC<sub>H</sub>（~5.0 cm），确证运动增强源于 FliC<sub>P</sub> 鞭毛丝自身的生物物理优势。
- **Fig. 1e（TldR 引导长度与 6-nt 种子区阈值）**：在 *E. coli* AW405 中系统截短靶向 *fliC* 启动子的 gRNA 互补长度（0–16 nt）。0、2、4 nt 均维持高运动性（~7.3–7.5 cm）；长度达到 **6 nt** 时晕圈陡降至 **~2.3 cm**；**≥8 nt** 即达到与无鞭毛株相当的完全抑制（~0.4 cm）。结合 Extended Data Fig. 2a–b 的系统性 2-nt 扫描错配与天然同源错配实验，证实 TldR 拥有与 Cas9/Cas12 高度相似的 **1–6 nt 严格种子区**，而远端 7–16 nt 容忍天然进化产生的碱基错配，赋予噬菌体跨菌株靶向不同肠杆菌 *fliC*<sub>H</sub> 启动子的广谱稳健性。

![c4p17_walker2026_edfig1](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_edfig1.png)

- **Extended Data Fig. 1a–c（序列分化、单基因消融与生长无代价验证）**：氨基酸比对显示 EntFliC<sub>H</sub>（482 aa）与 EntFliC<sub>P</sub>（556 aa）的 N/C 端核心域（D0–D1）高度保守，但中间外露区（D2–D4）剧烈分化且 FliC<sub>P</sub> 插入长达 74 aa；在溶原背景中单独敲除 `ΔfliC`<sub>P</sub>、`ΔtldR` 或将 gRNA 替换为非靶向对照（NT）均使晕圈从 ~8.5 cm 崩塌至 ~1.1–1.2 cm（`ΔtldR` 与 NT 组虽同时表达 FliC<sub>P</sub> 和 FliC<sub>H</sub>，混合共装配反而破坏了优化丝体结构），而所有突变株在 10 h LB 液体培养中的归一化指数生长速率均无统计学差异（n.s.）。
- **Extended Data Fig. 1d–f（原生组学闭环）**：RNA-seq 证实溶原状态下 FRφ 基因组大部分裂解/结构基因沉默，唯独 3′ 端的 *fliC*<sub>P</sub>–*tldR*–gRNA 基因盒呈极高转录水平（TPM 峰接近 1,985）；原生 *Enterobacter* 中的 FLAG-EntTldR ChIP-seq 在全基因组 4.676 Mbp 尺度上精准富集于 *fliC*<sub>H</sub> 上游启动子单峰，RIP-seq 则直接捕获到与其结合的连续支架-引导 RNA。

## 4. 冷冻电镜解析 FliC<sub>P</sub> 跨圈网状超微架构（Fig. 2 & Extended Data Fig. 3）

> [!tip] 机制直觉类比：从“纵向螺纹管”升级为“交叉编织碳纤维网套”
> 宿主原装 FliC<sub>H</sub> 鞭毛丝好比一根带有顺时针浅螺纹的普通塑料管（外径 240 Å），外层凸起（D2/D3）彼此接触极少，高速旋转时刚度有限且表面单元容易因剪切力剥落。而噬菌体 FliC<sub>P</sub> 鞭毛丝在保持内部 11 根核心钢索（D0/D1 卷曲螺旋，120 Å）不变的前提下，通过外域近 180° 的“上下交替翻转”并伸出跨两圈的超长臂膀，在核心外围编织出一层厚达 **380 Å 的互锁网状防护套（reticulum）**。这层网套像碳纤维编织层一样，既显著增加了鞭毛丝的弯曲刚度以提升流体推进效率，又把每个单体牢牢锁死在丝体上防止脱落。

![c4p17_walker2026_mech2](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech2.webp)

> [!tip] 原理插图导读（定制图 2）
> Panel a 精准映射了 EntFliC<sub>H</sub>（482 aa）与 EntFliC<sub>P</sub>（556 aa）的线性结构域边界与横截面尺寸对比（240 Å vs 380 Å）；Panel b 拆解了 FliC<sub>P</sub> 沿原丝 `down-down-up` 与邻近原丝 `up-up-down` 的对称二聚网状锁合模型及核心界面的 `N319–N323` 基序；Panel c 汇总了 Fig. 2f 的定点突变与嵌合体运动数据，清晰区分关键互作界面（致死性丧失运动）与远端柔性环（表型保留）。

### 4.1 冷冻电镜结构与定点诱变逐 Panel 拆解（Fig. 2）

![c4p17_walker2026_fig2](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig2.webp)

- **Fig. 2a–b（纯化验证与单体三维折叠）**：在 *E. coli* `ΔfliC` 中重组表达并经 27G 针头机械剪切纯化，SDS–PAGE 显示 FliC<sub>H</sub>（~51 kDa）与 FliC<sub>P</sub>（~60 kDa）高纯度单带。Cryo-EM 重建模型（Relion5 + AlphaFold 3 辅助建模）表明，两者均具有高度相似的 D0/D1 长 α-螺旋束保守核心，但 FliC<sub>P</sub> 在 D2/D3 之间插入了一个显著向外延展的 **D4 结构域**，整体构型呈大跨度弯折臂状。
- **Fig. 2c（鞭毛丝表面与横截面架构）**：两者核心均由 11 个单体/圈环绕 **~25 Å 中央输出孔道**（用于聚合期间运输新单体）构成 **~120 Å 螺旋核心**。差异集中在外部溶剂暴露区：
  - **FliC<sub>H</sub>（3.7 Å 全局分辨率）**：通过信号扣除发现外层存在 5 个连续单体构成的重复单元，采用 5 倍经典螺旋参数（rise 24.4 Å, twist −33.5°；经典核心为 rise 4.88 Å, twist 65.4°）精修至 3.7 Å。外径仅 **~240 Å**，D2/D3 外域彼此接触稀疏，沿丝体轴向形成连续的顺时针螺旋沟槽。
  - **FliC<sub>P</sub>（混合重建 7.0 Å）**：经典核心单独精修至 3.5 Å，但外层网状鞘呈现强烈的非经典对称性——单个 FliC<sub>P</sub> 单体相对于 D0–D1 核心呈现近 **180° 翻转的“up”与“down”两种构象**，沿垂直原丝呈 `down-down-up` 重复，并与相邻原丝的 `up-up-down` 形成交替二聚单元；由于 11 根原丝无法与 3 周期图案完美闭合，体系自然引入了一处对称性破缺。合并映射后的完整丝体外径高达 **~380 Å**，外层网状鞘几乎完全包裹屏蔽了内部核心。
- **Fig. 2d–e（亚基间原子接触热图与核心锁扣界面）**：以 ≤5 Å 原子对距离统计 30 个连续单体间的非共价接触热图（Fig. 2d）可见，FliC<sub>H</sub> 的接触高度局限于对角线附近邻近单体，而 FliC<sub>P</sub> 出现了密集的远距非对角线高接触热点——外域跨越约 **2 个螺旋圈**与远端亚基形成对称强界面（Fig. 2e 放大插图），核心接触环由 **`N319–L320–T321–K322–N323`** 五肽构成，其旁侧存在一个未直接参与锁合的远端柔性环 **`T235–I239`**。
- **Fig. 2f（结构指导的遗传消融与嵌合体验证）**：
  - 将 FliC<sub>P</sub> 的全部外域替换为 FliC<sub>H</sub> 外域构建的**嵌合体**，其运动晕圈从 8.8 cm 精准回退至 ~5.3 cm，几乎完美复刻 FliC<sub>H</sub>（~5.8 cm）。
  - 破坏核心互作界面的三种突变——单点突变 `N319A`（变异体 1）、五联丙氨酸替换 `N319A–N323A`（变异体 2）及五肽缺失 `ΔN319–N323`（变异体 3）——均导致运动性灾难性崩塌（~0.5–0.8 cm），接近空载体对照（~0.5 cm）。
  - 作为严格阴性结构对照，针对远端柔性环的突变 `T238A`、`T235A–I239A` 与 `ΔT235–I239`（变异体 4–6）仍保持 ~6.5–7.9 cm 的高运动性。该对照组合无懈可击地证实了跨圈外域网状互作是 FliC<sub>P</sub> 运动增益的直接结构决定簇。

## 5. FRφ 噬菌体生活史、Gin 洗牌子与 FhuA 受体鉴定（Fig. 3–4）

> [!tip] 机制直觉类比：配备“三合一可换钥匙环”的潜伏特工
> FRφ 并非一具僵死在细菌染色体里的基因化石，而是一名随时可以激活出动的潜伏特工（丝裂霉素 C 诱导或液体培养中均可自发裂解出毒）。更巧妙的是，它在尾丝末端装了一套由 **Gin 重组酶**驱动的“旋转钥匙环”（[[洗牌子|shufflon]]），通过可逆 DNA 倒位随机切换三种不同齿形的钥匙（TFP-C1、C2、C3），以适应不同细菌大门的锁芯；而在 *Enterobacter* 菌株身上，唯有 **TFP-C2** 这把钥匙能精准插入宿主外膜的 **FhuA** 铁载体门锁并借助内膜 TonB 供能完成入侵——整套开锁过程完全不碰细菌的鞭毛！

![c4p17_walker2026_mech3](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech3.webp)

> [!tip] 原理插图导读（定制图 3）
> Panel a 展示了 FRφ 上游 TFP 洗牌子的三种倒位态（C1/C2/C3）长度、长读长占比（~50% : ~25% : ~25%）及仅 C2 具备感染活性的 `Δgin` 锁定验证；Panel b 描绘了 `ΔcI`/`ΔcII` 裂解化改造与 FhuA–TonB 受体通路及充分性/必要性遗传证据；Panel c 系统总结了作者排除“超感染排除（SIE）”与“抗嗜鞭毛噬菌体竞争（1,144 株污水筛选 0 检出）”两大假说的严谨证伪逻辑。

### 5.1 活性噬菌体诱导与正交双色鞭毛重塑实时成像（Fig. 3）

![c4p17_walker2026_fig3](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig3.webp)

- **Fig. 3a–b（双抗性溶原化测定与排除鞭毛受体依赖）**：作者在供体菌原噬菌体内插入卡那霉素抗性基因（`kanR`），在无原噬菌体受体菌 `attB` 下游插入氯霉素抗性基因（`cmR`）。丝裂霉素 C（MMC, 0.5 µg/mL）诱导供体裂解并过滤（0.22 µm）获得游离噬菌体后感染受体，在 `Kan + Cm` 双抗平板上成功筛选出大量新溶原克隆（且无 MMC 时亦存在自发释放，Extended Data Fig. 4a–b；长读长测序确认精准整合至 `attB`，Extended Data Fig. 4c）。关键的是，当受体菌敲除宿主鞭毛基因（`Δprophage ΔfliC`<sub>H</sub>）后，溶原化效率与有鞭毛受体菌**完全无差异**，直接排除了 FRφ 依赖 FliC<sub>H</sub> 入侵进而借鞭毛切换实施超感染排除（SIE）的假说。
- **Fig. 3c（病毒粒子电镜形态）**：冷冻电镜直接捕捉到具有典型二十面体衣壳头部与长而柔韧不可收缩尾部的 Siphoviridae 样噬菌体颗粒（比例尺 100 nm）。
- **Fig. 3d（首创正交双色活细胞标记直击鞭毛切换）**：作者基于 Cryo-EM 结构定位外露柔性环，利用 [[无痕Cas9辅助重组工程|no-SCAR]] 技术分别在 *Ent* FliC<sub>H</sub> 插入四半胱氨酸标签（TC-Tag，绿色 FlAsH 染色）和在 FRφ FliC<sub>P</sub> 插入 15-aa [[内源生物素化标签|AviTag]]（无需外源 BirA 或生物素即可被细菌内源生物素化，红色 Streptavidin–Alexa Fluor 568 染色；Extended Data Fig. 5 验证完全正交无串扰且保留运动功能）。感染前受体菌体表仅见绿色 FliC<sub>H</sub> 鞭毛；FRφ 溶原化后绿色信号彻底熄灭，取而代之的是明亮的红色 FliC<sub>P</sub> 鞭毛，首次在单细胞水平提供了噬菌体介导细胞器身份完全替换的直接视觉证据。

### 5.2 TFP 洗牌子宿主谱调控、裂解化改造与 FhuA 受体鉴定（Fig. 4）

![c4p17_walker2026_fig4](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig4.png)

- **Fig. 4a–c（Gin 驱动 TFP 洗牌子与 C2 专一性）**：长读长测序揭示在 *fliC*<sub>P</sub>–*tldR* 上游存在一个高度异质的尾丝蛋白（TFP）基因座，由下游 Tn3 家族解离酶 TnpR 同源物 **Gin** 催化反向重复序列倒位，在恒定 N 端后拼接三种 C 端结构域：**N-C1 (421 aa, ~50% reads)**、**N-C2 (434 aa, ~25%)** 与 **N-C3 (410 aa, ~25%)**，该比例在染色体原噬菌体（28:11:10）与游离病毒颗粒（17:9:7）中高度一致。敲除 `gin` 将洗牌子永久锁定为单一构型后（如 C3 锁定时 34/34 reads 为 N-C3），三态等基因病毒感染实验表明**唯有 TFP-C2 变体能够成功溶原化 *Enterobacter***。系统发育分析进一步在 *Citrobacter amalonaticus* 等肠杆菌原噬菌体中发现多达 6–7 个 C 端 TFP 旁系同源体（Extended Data Fig. 6）。
- **Fig. 4d–e（λ 样溶原开关与裂解化改造）**：基于 AlphaFold 3 结构叠合（PDBeFold），作者在 FRφ 中精准鉴定出与噬菌体 λ 同源的溶原调控三联体 CI（RMSD 1.99 Å / 63 Cα）、Cro（3.47 Å / 69 Cα）与 CII（1.35 Å / 29 Cα）。以壮观霉素抗性盒（`SmR`）敲除 `cI` 或 `cII` 均成功将温和 FRφ 转化为强裂解型噬菌体，在受体菌苔上形成清晰透亮的裂解噬菌斑。
- **Fig. 4f–g（抗性突变筛选与 FhuA 充分必要性验证）**：利用裂解型 FRφ 筛选 5 株抗性 *Ent* 突变体并长读长测序，发现 3 株位于外膜铁载体 β-桶受体基因 **`fhuA`**（无义突变 `W615*`、`Q727*` 及移码 `f.s.`），2 株位于为其提供构象与能量耦合的内膜蛋白 **`tonB`**（移码突变 `f.s.`），与经典噬菌体 T1、T5、φ80 共享同一外膜入口。遗传验证表明：`Ent ΔfhuA` 完全抵抗裂解，质粒回补 FhuA 完全恢复敏感；尤为惊艳的是，在天然抗性的 *E. coli* MG1655 中异源表达 *Ent* FhuA 即足以赋予 FRφ 裂解感染能力（Fig. 4g 右），但无法在 *E. coli* 中建立稳定溶原（Extended Data Fig. 4d–e），说明受体识别仅取决于 FhuA，而整合与溶原维持仍依赖 *Enterobacter* 特异宿主因子。
- **环境嗜鞭毛噬菌体大规模排筛（Extended Data Fig. 7）**：为彻底检验“抗异源嗜鞭毛噬菌体防御”假说，作者从纽约、波士顿、博兹曼三地污水浓缩病毒颗粒，结合传统 96 针复印噬菌斑法（632 株确认噬菌斑）与高通量双色荧光共培养法 **Phage DisCo**（512 株；FliC<sub>H</sub>-RFP 与 FliC<sub>P</sub>/FliC<sup>−</sup>-GFP 混合菌苔），总计筛查 **1,144 株**噬菌体，结果 **0 株**表现出鞭毛依赖性裂解。由此，演化选择的聚光灯正式转向哺乳动物宿主免疫与肠道微生态。

## 6. 哺乳动物 TLR5 先天免疫逃逸与小鼠肠道定植优势（Fig. 5）

> [!tip] 机制直觉类比：“加厚装甲防掉漆”替代“化学擦除指纹”
> 哺乳动物肠道上皮的 [[Toll样受体5|Toll-like receptor 5 (TLR5)]] 就像一台高度敏锐的安检扫描仪，专门抓取细菌鞭毛脱落到溶液中的游离单体（识别其内部保守的 D1“指纹”区域），一旦捕获就拉响 NF-κB 炎症警报清除细菌。此前已知部分病原菌会分泌蛋白酶去“销毁脱落的指纹碎片”，或直接突变 D1 指纹序列（但往往牺牲运动力）。FRφ 采取了一种极为精妙的**纯物理结构屏蔽策略**：它几乎不改 D1 指纹序列，而是通过 FliC<sub>P</sub> 巨大的外围网状鞘层（D2–D4）把所有单体死死扣紧在鞭毛丝上，极大减少“掉漆”（单体脱落），既保住了高速游动能力，又让宿主的 TLR5 扫描仪“抓不到把柄”，从而在肠道中和平长驻。

![c4p17_walker2026_mech4](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech4.webp)

> [!tip] 原理插图导读（定制图 4）
> Panel a 图解了 FliC<sub>P</sub> 通过外围网状锁合减少游离单体脱落、降低 TLR5 识别的结构屏蔽模型（并排除生物膜混杂效应）；Panel b 定量汇总了 HEK293T-Blue-hTLR5 报告体系中 7 株内源基因座突变体及外域嵌合体的 NF-κB 激活率；Panel c 还原了 C57BL/6 小鼠 25 天粪便定植的对数动态曲线，凸显 +FRφ 溶原株在全周期维持 1.5–2 个数量级（~100×）的持续定植优势。

### 6.1 体外免疫逃逸与体内肠道定植逐 Panel 拆解（Fig. 5）

![c4p17_walker2026_fig5](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig5.png)

- **Fig. 5a–c（人源 TLR5/NF-κB 报告体系与 TldR 因果闭环）**：在表达人源 TLR5 与 NF-κB/AP-1 诱导型 SEAP 报告基因的 HEK293T-Blue-hTLR5 细胞中（MOI ≈ 20–30，信号经 CFU/mL 归一化）：
  - 以 WT 溶原株（FliC<sub>P</sub><sup>+</sup> / FliC<sub>H</sub> 敲低）为 100% 基线，无鞭毛株 `Δprophage ΔfliC`<sub>H</sub> 几乎无背景激活（~2%）；仅保留 FliC<sub>P</sub> 的 `ΔfliC`<sub>H</sub> 株与 WT 无统计学差异（~99%, NS）。
  - 一旦切除整个原噬菌体（`Δprophage`，Fig. 5c）或切除 `ΔfliC`<sub>P</sub>–*tldR*–gRNA 盒（仅表达 FliC<sub>H</sub>，Fig. 5b），NF-κB 激活率飙升至 **~215%–220%**（`***P = 0.000131` / `****P < 0.0001`），即 FRφ 溶原化使免疫激活降低了 **~53%**。
  - 单独敲除 `ΔfliC`<sub>P</sub>（保留 TldR 沉默 FliC<sub>H</sub>）使激活率压低至 ~24%；而敲除 `ΔtldR`–gRNA 或换用 NT gRNA 解除对 FliC<sub>H</sub> 的阻遏后，高激活信号立即恢复（~184%–205%）。这严谨证明了 **TldR 沉默 FliC<sub>H</sub> 是降低免疫原性的必要且充分开关**。
- **Fig. 5d–e（外域结构主导而非 D1 表位序列变异）**：序列比对（Extended Data Fig. 8a）显示 FliC<sub>P</sub> 的 D1 区 TLR5 结合表位与 FliC<sub>H</sub> 高度保守。在 *E. coli* `ΔfliC`（Fig. 5d）与 *Ent* `Δprophage ΔfliC`<sub>H</sub>（Fig. 5e）中异源组成型表达时，FliC<sub>P</sub> 激活率始终显著低于 FliC<sub>H</sub>（在 *Ent* 背景中 FliC<sub>H</sub> 达 **~470%** vs FliC<sub>P</sub> 100%，`****P = 1.968×10⁻⁵`）。尤为关键的是，将 FliC<sub>P</sub> 的 D0–D1 核心与 FliC<sub>H</sub> 的 D2–D3 外域拼接成**嵌合体**后，NF-κB 激活率大幅反弹至 **~355%**（`**P = 0.003951` vs FliC<sub>P</sub>），强有力地支持了“外围网状结构域（D2–D4）稳定丝体、限制游离单体脱落”的结构免疫逃逸模型。
- **Fig. 5f–g（小鼠肠道 25 天定植动态与安全性验证）**：为防止体内原噬菌体自发切离，作者敲除整合酶基因构建锁定溶原株 `Ent Δint`（`KanR`），与非溶原对照 `Ent Δprophage`（`CmR`）分别连续 3 天灌胃 6 周龄无特定病原体 C57BL/6 雌鼠（n = 5 只/组，~6×10⁹ CFU/次；灌胃前确认无内源耐药菌且两组灌胃剂量等价，Extended Data Fig. 8b–c）。末次灌胃后 8 h 至 **第 25 天**的连续粪便活菌计数显示：自 24 h 后的几乎所有时间点起（第 2、3、5、10、13、25 天，`*q < 0.05`），+FRφ 溶原株的肠道丰度显著领先，至第 10–25 天稳定高出非溶原株 **1.5–2 个数量级**（~10⁴–2×10⁵ vs ~10³ CFU/(mL·mg)）。两组小鼠体重增长曲线完全重合（Extended Data Fig. 8d），且 72 h 结晶紫生物膜形成量在 *Ent* 各突变株间无显著差异（Extended Data Fig. 9，`P = 0.7906`），说明定植增益是非致病性的共生适应度优势，且独立于生物膜表型。

## 7. 肠道共生菌 CsrA 关联型 TldR 的双重阻遏与双引导 RNA 演化（Fig. 6 & Extended Data Fig. 10）

> [!tip] 机制直觉类比：水闸+滤网的“双保险静音”与“单股绳剪成双股绳”的演化化石
> 如果说 FRφ 噬菌体只给宿主 *fliC*<sub>H</sub> 装了一道“源头水闸”（TldR 阻断启动子转录），那么厚壁菌门肠道共生菌（如 *Oscillibacter*、*Flavonifractor*）则给替代鞭毛基因装上了**“水闸 + 下游精密滤网”双保险**：上游 TldR 直接堵在远端 *fliC* 编码区 5′ 端充当转录路障（关水闸），伴生的 **CsrA 蛋白**同时牢牢抓紧同一条 *fliC* mRNA 5′ UTR 的茎环，挡住核糖体结合位点（架滤网），彻底封杀任何漏网转录本。更令人拍案叫绝的是，研究者在 *Oscillibacter* TldR 的引导 RNA 中发现了一段膨胀的 24 bp 茎环，被宿主 **RNase III** 剪去顶部后自然裂变为两段互补的独立 RNA——这宛如一块活体分子化石，直观重演了古老单分子 ωRNA 如何一步演化为现代 Type II/V CRISPR-Cas 的 **crRNA–tracrRNA 双分子系统**！

![c4p17_walker2026_mech5](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech5.webp)

> [!tip] 原理插图导读（定制图 5）
> Panel a 拆解了染色体 `hin–tldR–csrA–fliC` 基因座对远端 *fliC* 实施“转录路障 + 5′ UTR 翻译阻断”的双重机制；Panel b 展示 *Oscillibacter* `OspTldR` 24 bp 扩张茎环经 RNase III 切割形成 13 bp + 2-nt 3′ 悬端的双 RNA 加工模型及 `Δrnc`/`rnc105` 遗传验证表；Panel c 描绘了 *Oscillibacter* sp. 1–3 四套基因座对 5 个 *fliC* 拷贝的网状交叉靶向与上游 Hin 倒位酶驱动的 ~120 bp 相变开关。

### 7.1 CsrA 关联型 TldR 与双引导 RNA 逐 Panel 拆解（Fig. 6 & Extended Data Fig. 10）

![c4p17_walker2026_fig6](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_fig6.png)

- **Fig. 6a–c（系统发育分布与双重调控假说）**：在 TnpB/TldR 系统发育树中，作者锁定了一个 RuvC 活性位点失活（内环绿色）、同时高度连锁 *csrA*（中环橙色）与 *fliC*/*hag*（外环蓝色）的独立演化支，广泛分布于人体肠道共生厚壁菌（如 *Flavonifractor plautii*、*Oscillibacter* sp. 1–3、*Intestinibacillus* sp.）。据此提出 TldR（DNA 水平阻断转录）与 CsrA（mRNA 水平阻断翻译）协同调控鞭毛的双模假说。
- **Fig. 6d–f（RIP-seq 证实双靶点协同与 CsrA 基序定位）**：
  - 在 *E. coli* 中异源表达 FLAG-OspTldR 并行 RIP-seq（Fig. 6d），不仅捕获到引导序列（紫色），还意外观察到 *tldR* 下游支架区存在**两个被严重覆盖度深谷隔开的独立富集峰**。
  - 平行 FLAG-OspCsrA RIP-seq（Fig. 6e）显示，全基因组仅有两处呈现 >3 倍富集——经典 CsrA 海绵 sRNA *csrB*（Extended Data Fig. 10f）以及受 TldR 靶向的同一 *fliC* 基因的 **5′ UTR**。二级结构预测（Fig. 6f）精确标定该 5′ UTR 茎环顶部含有一个经典的 CsrA 结合基序 **`5′-CAAGGAUG-3′`**（共识 `CARGGAUG`），紧邻下游 Shine–Dalgarno（SD）序列与 `AUG` 起始密码子，空间上直接阻遏核糖体招募。
- **Fig. 6g–i（RNase III 加工产生双引导 RNA 的遗传确证）**：
  - ChIP-seq 缺失突变验证（Fig. 6g）表明，敲除完整 gRNA（`ΔgRNA`）或上游支架片段（`Δupstream`）会彻底摧毁 OspTldR 对基因组互补靶点的结合，而敲除下游非必需区（`Δdownstream`）无影响。
  - 二级结构比对（Fig. 6h）揭示，相较于祖先 TnpB 的短发夹，OspTldR 支架演化出一个长达 **24 bp 的扩张茎环**，覆盖度深谷恰好对应发夹顶端，切割后留下 **13 bp 残余双链茎与典型 RNase III 特征性的 2-nt 3′ 悬端**。
  - 在 RNase III 缺失株（`Δrnc`）或催化失活点突变株（`rnc105`）中进行 RNA-seq 与 ChIP-seq（Fig. 6g, i），gRNA 的覆盖度深谷完全消失、恢复连续转录本，同时 DNA 靶向活性完好无损。这证明宿主 RNase III 是该双引导 RNA 加工的直接执行酶，且为单分子 ωRNA 向双分子 crRNA–tracrRNA 的演化分裂提供了天然活体证据。
- **Fig. 6j（多重交叉靶向网络）**：*Oscillibacter* sp. 1–3（`GCF_000403435.2`）单株基因组竟携带 **4 个 `csrA–tldR` 基因座**与 **5 个 `fliC` 同源基因**；尽管 `tldR3` 发生移码突变，其关联 gRNA 仍可能反式供其他完整 TldR 复用，四套系统通过保守种子区（`AACATT` / `AATATT`）对 5 个 *fliC* 拷贝形成错综复杂的网状交叉阻遏，构建出高度精密的多态鞭毛切换网络。

![c4p17_walker2026_edfig10](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_edfig10.png)

- **Extended Data Fig. 10a–e（6 种共生菌 TldR 靶向共性：ORF 5′ 端转录路障）**：6 种代表性 CsrA 关联型 TldR 的 RIP-seq 与 ChIP-seq（如 OspTldR TAM `5′-AACAC-3′`）共同表明，其靶点均位于远端非关联 *fliC* 基因 **ORF 的 5′ 编码区内部**（而非像 FRφ 那样位于启动子），通过在编码区前端形成高亲和 RNP 路障直接阻断 RNAP 延伸。
- **Extended Data Fig. 10g–h（Hin 倒位酶相变开关与趋同演化）**：绝大多数 `csrA–tldR` 基因座上游紧邻与 FRφ Gin 同源的 **Hin 倒位酶**；比较基因组学在 *Flavonifractor plautii* 中捕捉到位于 *hin* 下游长达 **~120 bp（121 bp / 123 bp）的精确 DNA 倒位事件**，倒位片段内嵌 FliA（σ²⁸）鞭毛特异启动子基序（PRODORIC `MX000132`），如同沙门氏菌经典的鞭毛 [[相变|phase variation]] 倒位子一样，可逆控制下游 `tldR–csrA` 的开/关状态。

## 8. 演化综合图景、基因组工程启示与局限性批判

![c4p17_walker2026_mech6](../attachments/Zotero/walkerTemperatePhagesEnhance2026/c4p17_walker2026_mech6.webp)

> [!tip] 原理插图导读（定制图 6）
> 该图从宏演化与合成生物学双重视角收束全文：Panel a 梳理了 IS200/IS605 TnpB 祖先向“保留核酸酶活性的 CRISPR-Cas12”与“RuvC 失活的 TldR 转录因子”两条平行驯化支路的分叉；Panel b 系统对比了 FRφ 原噬菌体型与共生菌 CsrA 关联型两类 TldR 系统的 8 项核心工程参数；Panel c 提炼了面向超紧凑 CRISPRi、低免疫活菌疗法（LBP）、正交活细胞标记与裂解噬菌体工程的四项直接转化启示。

### 8.1 局限性与未解之谜（批判性审读）

> [!warning] 论文核心局限与待解问题
> 1. **体内优势的机制解耦尚未完成**：小鼠 25 天肠道定植实验对比的是完整的 `Ent Δint (+FRφ)` 与 `Ent Δprophage (–FRφ)`，虽然排除了生物膜差异，但**尚未在体内进一步拆分“运动性增强”与“TLR5 免疫逃逸”各自的贡献权重**（例如在 `Tlr5⁻/⁻` 敲除小鼠中重复定植竞争实验，或对比 N319A 运动缺陷但仍表达 FliC<sub>P</sub> 的突变株）。
> 2. **FliC<sub>P</sub> 免疫逃逸的“单体脱落假说”缺少直接生化定量**：作者通过嵌合体实验巧妙排除了 D1 表位序列差异并提出“外域网状鞘层减少单体脱落”假说，但未直接测定培养上清中游离 FliC<sub>H</sub> vs FliC<sub>P</sub> 单体的浓度比值（如超速离心上清 Western blot 或 ELISA 定量）。
> 3. **FliC<sub>P</sub> 冷冻电镜外层分辨率限制**：由于 11 原丝与 3 周期 `down-down-up` 外层图案存在几何对称性失配，FliC<sub>P</sub> 整体混合重建分辨率停留在 **7.0 Å**（核心 3.5 Å），外域 `N319–N323` 界面的侧链氢键/疏水作用细节仍主要依赖 AlphaFold 3 模型刚性对接与单轮实空间精修。
> 4. **体内表达动态性未知**：实验室液体/平板条件下 *tldR*–*fliC*<sub>P</sub> 呈组成型高表达，但其在哺乳动物肠道不同生态位（黏液层 vs 肠腔、炎症态 vs 稳态）中是否存在动态调控或与宿主 FliC<sub>H</sub> 交替表达，仍有待体内单菌转录组验证。

## 9. 高阶科研自测题

**题目 1（实验设计与机制解耦）**：在 Fig. 5e 的 HEK293T-Blue-hTLR5 实验中，为什么作者构建“FliC<sub>P</sub> (D0–D1) + FliC<sub>H</sub> (D2–D3)”嵌合体后 NF-κB 激活率从 100% 飙升至 ~355%，而这组数据本身仍不能完全等同于“在小鼠肠道中免疫逃逸是定植优势的唯一原因”？若让你设计一组补充动物实验来彻底解耦运动性与免疫逃逸的贡献，你会如何设计？

> [!success]- 解析与溯源
> - **嵌合体逻辑**：TLR5 的直接结合表位位于高度保守的 D1 域（Extended Data Fig. 8a），嵌合体保留了 FliC<sub>P</sub> 的 D0–D1 核心，仅将外围网状 D2–D4 域替换为 FliC<sub>H</sub> 的松散 D2–D3 域，激活率即大幅恢复（~355% vs FliC<sub>P</sub> 100%, `**P = 0.003951`），直接排除“FliC<sub>P</sub> 的 D1 表位突变丧失亲和力”假说，证明外围结构域对鞭毛丝的物理稳定/屏蔽作用主导了 TLR5 逃逸。
> - **体内解耦方案**：（1）宿主侧对照：将 `Ent Δint (+FRφ)` 与 `Ent Δprophage` 共灌胃或分灌胃至 **`Tlr5⁻/⁻` 基因敲除小鼠**，若定植优势完全消失则免疫逃逸为主导，若仍保留显著优势则运动性增强贡献独立生效；（2）细菌侧对照：引入保留 FliC<sub>P</sub> 表达但破坏运动能力的马达失活突变体（如 `ΔmotA/B` 瘫痪鞭毛）进行竞争定植，从而剥离推进运动与物理免疫屏蔽的独立权重。

**题目 2（分子机制与演化推理）**：在 *Oscillibacter* sp. 1–3 的 CsrA 关联型 `OspTldR` 中，为什么在 `Δrnc` 和 `rnc105` 突变体中 gRNA 的覆盖度缺口消失却**丝毫不影响** OspTldR 的 ChIP-seq DNA 靶向结合？这一“看似非必需”的 RNase III 切割事件为何具有重大演化意义？

> [!success]- 解析与溯源
> - **功能非必需性**：Fig. 6g 与 6i 表明，完整未切割的前体 gRNA 已经具备被 OspTldR 正确折叠并引导 DNA 结合的全部结构要素（真正必需的是上游支架区 `Δupstream`，而非下游非必需延伸区）。
> - **演化中间体意义**：祖先 IS200/IS605 TnpB 使用单分子连续 ωRNA；当 TldR 支架茎环在演化中扩张至 24 bp 达到双链 RNA 内切酶 RNase III 的底物长度阈值时，RNase III 会随机将其顶环切开，留下 13 bp 互补茎和特征性 2-nt 3′ 悬端，从而在不破坏 RNP 靶向功能的前提下，**无代价地将单分子引导 RNA 分裂为两段非共价配对的双分子 RNA**。一旦这两个片段在基因组上发生空间分离，便自然演化出 Type II（Cas9）和部分 Type V CRISPR-Cas 系统标志性的 **crRNA + tracrRNA** 双 RNA 架构。

**题目 3（方法学与工程应用）**：FRφ 噬菌体上游的 Gin–TFP 洗牌子在长读长测序中呈现约 50% C1 : 25% C2 : 25% C3 的稳态多态性，且仅 C2 能感染 *Enterobacter*。请从**基因组组装陷阱**与**工程化噬菌体治疗**两个角度，阐述这一发现的实际警示与改造策略。

> [!success]- 解析与溯源
> - **基因组组装陷阱**：正如作者在 Fig. 4b 及正文中指出的，常规基于非单克隆混合群体（甚至纯化病毒颗粒）的短读长或常规一致性拼接（consensus assembly）往往只会坍缩输出丰度最高的单一异构体（如占 ~50% 的 TFP-C1），从而掩盖真正决定目标宿主感染活性的次要亚群（占 ~25% 的 TFP-C2），导致生物信息学受体预测失准。
> - **工程化治疗策略**：在开发抗耐药肠杆菌（如碳青霉烯耐药 *Enterobacter cloacae* complex）治疗性噬菌体时，可联用本研究的两项基因工程模块——（1）敲除 `cI` 或 `cII` 消除溶原潜能，杜绝原噬菌体整合反而增强病原菌运动性与免疫逃逸的临床风险；（2）敲除 `gin` 将洗牌子永久锁定为高效识别 FhuA 的 **TFP-C2 单一活性态**，使有效感染滴度提升约 4 倍（从 ~25% 活性颗粒提升至 100% 均一活性颗粒），或构建 C1/C2/C3 锁定型噬菌体鸡尾酒以覆盖多受体亚群。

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
