---
title: "ColabFold: making protein folding accessible to all"
tags:
  - Literature/ProteinDesign
  - 文献笔记
  - 从头蛋白设计
  - 结构预测
  - ColabFold
  - MMseqs2
  - 复合物建模
authors:
  - "Milot Mirdita"
  - "Konstantin Schütze"
  - "Yoshitaka Moriwaki"
  - "Lim Heo"
  - "Sergey Ovchinnikov"
  - "Martin Steinegger"
journal: "Nature Methods"
year: 2022
published: "2022-05-30"
doi: "10.1038/s41592-022-01488-1"
status: "精读完成"
related:
  - "[[@jumper2021Highly]]"
  - "[[@baek2021Accurate]]"
  - "[[@liu2023Enhancing]]"
collections:
  - "从头蛋白设计/3. 结构预测、共折叠与干实验过滤体系"
citekey: mirdita2022ColabFold
zotero-key: BIN8QJVJ
zotero_uri: zotero://select/library/items/BIN8QJVJ
---

# ColabFold: making protein folding accessible to all — `ColabFold`：基于 MMseqs2 极速同源检索的普惠化高通量蛋白结构与复合物预测平台

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/BIN8QJVJ)
> - **PDF 附件**：[BIN8QJVJ.pdf](file:///C:/Users/yang/Zotero/storage/7J4CXX4T/BIN8QJVJ.pdf)
> - **核心元数据**：*Nature Methods* 19, 679–682 (2022-06; online 2022-05-30) · DOI: `10.1038/s41592-022-01488-1` · 开源仓库：[sokrypton/ColabFold](https://github.com/sokrypton/ColabFold) & [localcolabfold](https://github.com/YoshitakaMo/localcolabfold) · 环境序列库：[colabfold.mmseqs.com](https://colabfold.mmseqs.com)
> - **主题坐标**：`3. 结构预测、共折叠与干实验过滤体系`（`MMseqs2` 极速 MSA 构建 × 精简冗余宏基因组库 `ColabFoldDB` × JAX 编译复用与 `pLDDT` 早停加速 × 从头设计蛋白多轮循环调优接口）

---

# 一、核心结论与时代意义（TL;DR）

## 一句话核心贡献

**本文解决了 AlphaFold2（[[@jumper2021Highly]]）与 RoseTTAFold（[[@baek2021Accurate]]）开源初期“单个样本光同源检索就要耗费数小时且需 `>2 TB` 本地硬盘”的算力与工程门槛，将世界顶尖蛋白结构预测系统真正推向每一位研究者与蛋白设计师的日常桌面：**作者通过用自研高速序列检索工具 **`MMseqs2`** 替换传统缓慢的 `HMMer` / `HHblits`，并构建去冗余内存驻留版 **`BFD/MGnify`（仅 `84 GB` 内存）** 与涵盖真核/噬菌体宏基因组的新型 **`ColabFoldDB`**，实现了**同源序列搜索提速 `40–60` 倍**；同时围绕 JAX 推理管线引入单模型编译复用、长度排序防重编译填充（`make_fixed_size`）与 **`pLDDT >= 85` 早停机制（Early stop）**，在 CASP14 与 ClusPro 复合物基准上均完整保持与官方原版持平乃至略优的预测精度，却能使单次预测提速约 **`5` 倍**、全蛋白质组批量预测整体提速高达约 **`90` 倍**（单张 GPU 每天近 `1,000` 个结构；`M. jannaschii` 1,762 个蛋白从约 `4,200 h` 压榨至仅 **`48 h`**），并直接开放 **`recycle = 12`**、`dropout` 构象系综采样和链间位置编码偏移等功能，迅速成为全球从头蛋白设计干实验流水线的事实标准前端。

## 四大关键工程与算法突破速览

| 维度 | 原生 AlphaFold2 瓶颈 | `ColabFold` 核心工程解决方案 | 量化收益与意义 |
| :--- | :--- | :--- | :--- |
| **1. 极速 MSA 构建与内存缩容** | `HHblits/HMMer` 单条耗时几十分钟至数小时；原始 `BFD+MGnify` 需 `>2 TB` 磁盘与 `~517 GB` 头/序列内存 | `MMseqs2` 三轮迭代检索 **`UniRef30`（`29.3M` 聚类共识 vs `277.5M` 全库，先提速 `~10x`）** + 预建内存驻留索引（`createindex` + `vmtouch`）+ **分桶多样性滤波器（Diversity-aware filter）** | 搜索提速 **`40–60` 倍**；去冗余 `BFD/MGnify` 从 `2.5B` 压至 `513M` 序列（仅 **`84 GB` RAM**） |
| **2. 扩增真核与病毒环境库 (`ColabFoldDB`)** | BFD 与 MGnify 偏重原核与常规土壤，缺乏真核生物和病毒远缘同源域 | 额外合并 `SMAG`、`MetaEuk`、`TOPAZ`（真核）与 `MGV`、`GPD`（DNA 病毒/噬菌体）及新版 `MetaClust` | 构建包含 **`~2.09 亿`（`209,335,865`）代表序列 / `~7.39 亿`（`738,695,580`）成员**的数据库，显著改善 `<30` 成员 Pfam 家族多样性 |
| **3. 批处理与早停推理加速** | 每个输入蛋白都会触发耗时的 JAX 图重编译；高置信结构盲目跑满 5 模型×3 循环 | 无模板仅编译 **Model 5 复用全 5 套权重**（省 7 min）；有模板仅编 Model 1/3（省 5 min）；长度升序+10% 裕度批填充 + **`pLDDT >= 85` 早停** | 批量蛋白组预测总耗时暴降约 **`90` 倍**（`4,200 h -> 48 h`，`Stop >= 85` 比默认快 **`3.7x`**、比每次重编快 **`4.8x`**） |
| **4. 暴露蛋白设计所需高阶可控参数** | 原生 Colab/脚本隐藏 `max_recycle`、`dropout` 等超参，且无法直接处理人工孤儿蛋白与灵活定制复合物 | 开放 **`recycle` 自定义（高达 12 次）**、随机种子与 **`is_training` dropout 系综采样**、物种/操纵子配对 MSA、自定义 A3M 上传与 `colabfold_batch` CLI | CASP14 配 `12 recycles` 均值升至 **`0.898`**；多轮循环显著帮助**无同源序列从头设计蛋白**折叠验证（助推解析 **`120 MDa` 人类核孔复合物**） |

---

# 二、工程架构与核心优化拆解

## 1. 两阶段敏感同源检索引擎与“分桶多样性筛选”

为了让普通浏览器（Google Colab）以及有限显存服务器平稳运行，`ColabFold` 设计了一套兼顾速度、敏感度与小内存占用的三步骤 MSA 生产线（Fig. 1b–c，Methods 2.2）：

1. **序列聚类代表迭代检索与极速扩展（`10×` 减法 + `createindex`/`vmtouch`）**：
   - 将用户序列提交给 `MMseqs2` 服务端后，模型并不直接暴力扫描拥有 `2.775 亿`（`277.5M`）序列的庞大 `UniRef100`，而是先以 `3` 轮 Profile 迭代仅检索仅含 `2,930 万`（`29.3M`）簇共识序列的 `UniRef30`（`E-value < 0.1`），随后基于终端 Profile 直接从内存预缓存索引提取出各个对应 `UniRef100` 簇的成员序列执行重比对扩增（这一机制既快 10 倍，又通过簇共识增强了对远缘同源物的检索灵敏度）；接着沿用同一 UniRef30 Profile 搜索 `BFD/MGnify` 或 `ColabFoldDB`。
   - 服务端利用升级版 `mmseqs createindex` 将集群成员序列及代表–成员成对联配直接打包并用 **`vmtouch`** 锁定在操作系统页面缓存中，基本消除磁盘 I/O 与多模块切换延迟。
2. **三段式分桶多样性过滤器（Diversity-aware Filter）**：
   - 针对普通全量滤波容易在同源簇扎堆区间损失极端远缘同源序列的问题，作者扩展了 `HHblits v3.3.0` 的滤波策略：先确保单簇最大序列一致性 `<95%`，大于 100 条命中的簇要求覆盖度分值 `--qsc 0.8`，最终全局筛选时**将序列按与 Query 的相似度划分为 5 个独立区间桶：`[0.0–0.2]`、`(0.2–0.4]`、`(0.4–0.6]`、`(0.6–0.8]`、`(0.8–1.0]`**，每个桶内独立保留最具多样性的 **`3,000` 条序列**（少于 1,000 条的桶免过滤）。这样既能压缩体积防内存溢出，又死守住了决定折叠拓扑的极低同源深层序列信息。
3. **模板预过滤混合加速**：
   - 先用 `MMseqs2` 快速预筛 `PDB70` 簇代表，随后仅对排名前 `20` 的候选模板调用精确 `HHsearch` 构造输入特征（避免对全 `PDB70` 跑慢速 HMM-HMM 全库搜索）。

## 2. 数据库瘦身工程与 `ColabFoldDB` 的诞生

- **从 `2.5B` 到 `513M`（`517 GB -> 84 GB`）**：将原生 `MGnify (2019_05, ~300M)` 合并入 `BFD (~2.2B, 64M clusters)` 形成 `1.82 亿`（`182M`）聚类后，使用 `mmseqs filterresult --diff 10` 每簇仅保留最具多样性的 10 条序列，将序列总数从 `25 亿` 大幅无损瘦身至 `5.13 亿`，常驻头信息内存骤降逾 `6` 倍。
- **专补非原核短板（`ColabFoldDB`）**：原版环境库因宏基因组组装及真核内含子/外显子基因注释困难，真核和噬菌体序列严重偏少。团队纳入 **`SMAG`、`MetaEuk`、`TOPAZ`** 等真核宏基因组及 **`MGV`、`GPD`** 病毒噬菌体库扩编合并去冗余后建成 **`ColabFoldDB`**（包含约 `2.09 亿`代表序列与 `7.39 亿`总序列，原文表 2.3.2 误印单位后缀为 “million”），大幅拉升 `<30` 成员稀疏 Pfam 家族的 MSA 覆盖厚度（Supplementary Fig. 2）。

## 3. 复合物配对策略与推理百倍加速技巧

- **两种复合物建模模式并行支持（Methods 2.4）**：
  - 不仅全面集成专门微调的 **`AlphaFold-multimer`**，还保留了基于 [[@baek2021Accurate]] 与社区启发（Y. Moriwaki 甘氨酸接头法 $\rightarrow$ M. Baek 相对位置偏置法）的 **`Residue-index` 偏移法**：利用 `AlphaFold2` 相对位置编码 $|i-j| \ge 32$ 即截断封顶的特性，链间跳跃 $>32$ 即可在纯单体权重下欺骗模型分别折叠并对接多条肽链；**针对同源寡聚体（Homomers），实验发现用 `-` 填充复制的独立块状 MSA 比左右首尾硬拼接效果显著更好**！针对异源复合物，新建 `pairaln` 模块按 NCBI Taxonomy 同物种最高命中（`>=50%` 覆盖）或原核基因共线距离配对构建 `MSApaired`，并与 `Unpaired MSA` 联合喂入模型。
- **五大工程级吞吐加速器（Methods 2.5）**：
  1. 静态图权重无缝热替换：无模板只编译一次 Model 5（节省 7 min）；有模板只编译 Model 1 与 3（节省 5 min）。
  2. 隐式 Batch Padding (`make_fixed_size`)：在 CLI 工具 `colabfold_batch` 中将序列按长度升序排序，并以 **10% 冗余窗口** 自动补齐张量维度，相邻长度序列共享同一套已编译计算图，短链预测效率几何倍增。
  3. 置信度阈值早停（Early Stop）：当某一循环或某一模型已经取得 **`pLDDT >= 85`**（或更高 `ipTM`）时直接终止后续其余模型与循环。
  4. 高级研究开关：开放 **`max_recycle`（例如 12 次，极其利好无同源序列的从头设计物验证）**、`num_ensemble`、`random seed` 遍历以及保留 **`is_training` Dropout** 用于采样多态/不确定区域构象系综；允许禁用 MMseqs2 组成滤波器以救活特殊偏倚成分序列（如 **`T1084` 从 `TM = 0.457` 一举升至 `0.872`**）。
  5. 轻量化 2D+3D 可视化引擎：自研基于 Matplotlib 按 z 轴深度顺序绘制阴影线段的新型 **2D 矢量“伪 3D”丝带渲染器**，结合 **`py3Dmol`** 交互视图以及 MSA 覆盖度热图、逐残基 `pLDDT` 和链间 `PAE` 图。

---

# 三、全文献图表逐帧深度解析（Main Figures）

## Fig. 1：`ColabFold` 三段式系统流、配对对齐与内置质量可视化看板

![Fig. 1 ColabFold平台工作流MSA配对与置信度诊断面板](../attachments/Zotero/mirdita2022ColabFold/Fig1_ColabFold_Workflow_MMseqs2.png)

- **Panel a & b（极简前端与高速 `MMseqs2` 检索服务端）**：用户序列既可经由浏览器里的 Google Colab Notebook（支持 `AlphaFold2_mmseqs2`、`AlphaFold2_advanced`、`AlphaFold2_batch` 与 `RoseTTAFold` 四款主笔记本）也可通过命令行（`colabfold_batch` / `localcolabfold`）一键递交至后端 `MMseqs2` 服务器；服务器以三轮迭代搜索 `UniRef100` 与宏基因组环境库，快速回传全覆盖与多样性最优的 `A3M` 格式比对结果（图中吉祥物标注直观传达了轻量化科研工具基因）。
- **Panel c i vs c ii（单体与复合物双分支推理特征组装）**：
  - **单体分支 (`c i`)**：将双库 `A3M` 经分桶多样性滤波送入 5 个独立模型推理，按 **`pLDDT`** 降序排序输出。
  - **复合物分支 (`c ii`)**：同时构造同物种配对序列区（顶部 `UniRef30 paired`，捕获跨链共进化界面）以及补齐间隔符的独立非配对区块（底部 `Unpaired` 上下错位梯形块，稳定各亚基单链局部折叠），再交由模型推理并改按全局/界面 **`pTM-score`** 降序排位。
- **Panel d（“防黑箱”四合一诊断可视化看板）**：直接呈现在用户笔记输出底端的核心质检视图，依次包含：① 单体序列覆盖热图（横轴残基、纵轴同源条数，按相似度红–绿着色）；② 复合物双链对齐深度分割图（一目了然看出哪条链是“孤儿序列”、跨链配对区域多厚）；③ 五大独立预测模型的逐残基 **`pLDDT`** 曲线（清楚标出 ~160 位之后的低置信柔性无序尾）；④ 二维 **成对对齐误差矩阵 `PAE`**（对角线深蓝 block 代表高确定性域内折叠，非对角线区间颜色深浅直接决定链 A 与链 B 相对接口位置是否可信）。

## Fig. 2：CASP14 单链精度/耗时基准、ClusPro 复合物对接及 `90×` 蛋白组吞吐加速

![Fig. 2 ColabFold单链复合物准确性测试与百倍批量加速评估](../attachments/Zotero/mirdita2022ColabFold/Fig2_Monomer_Complex_Benchmarks.png)

- **Panel a（CASP14 全部 `65` 个靶标、`91` 个结构域——含左侧 `20` 靶/`28` 域自由建模 `FM`——的逐靶标 `TM-score` 对比，无模板模式）**：
  - **令人惊喜的无损甚至反超表现**：在最严苛的无模板 `FM` 子集上，**`ColabFold-AlphaFold2-BFD/MGnify` 平均 `TM-score` 达到 `0.826`**、**`ColabFold-AlphaFold2-ColabFoldDB` 达到 `0.818`**，双双**超越启用全套模板的官方原版 `AlphaFold2` (`0.79`)** 以及 Google 官方精简版 `AlphaFold-Colab` (`0.744`，绿色方点在 `T1039-D1` 等多个 FM 靶标出现 `~0.35` 剧烈掉队) 和 `ColabFold-RoseTTAFold` (`0.62`)！在全部 91 个结构域全集上，`AlphaFold2` (`0.888`)、`ColabFold-AF2-BFD/MGnify` (`0.887`) 与 `ColabFold-AF2-ColabFoldDB` (`0.886`) 几乎完全一致（千分之一误差内），印证了精简压缩库与高速分桶滤波并未损伤 Fold 主干结构精度。
- **Panel b（单条蛋白的 MSA 生成 vs 模型推理耗时对数图，按长度从 `95 aa` 到 `949 aa` 排序）**：
  - 实线对比揭示核心瓶颈转移：**原生 `AlphaFold2`（橙虚线）与 `AlphaFold-Colab`（绿虚线）的 MSA 耗时高达 `~15–170 min`**, 绝大多数情况下远高于推理时间本身；而 **`ColabFold` 的 `MMseqs2` 搜索（蓝/粉虚线，均在统一单核 CPU 公平测试下）几乎全程稳定在 `<1 min`（绝大多数仅零点几分钟）**，足足快出 `40–60` 倍！综合推理后单查询总端到端时间平均提速 **`5` 倍**（且随着模型变长优势仍旧稳健）。
- **Panel c（ClusPro `17` 个基准异源复合物的 `DockQ` 界面对接质量评估）**：
  - 绿色方块（`ColabFold-unpaired + paired-multimer`）在整体均值上高居第一（略超官方原生参考 `AlphaFold-multimer` 黄圈，得益于更充沛环境 MSA）；而蓝色菱形（基于单体权重改残基序号的 `paired-residue-index`）总体方差略大，却在个别无明显常规配对偏好的靶标（如 `5zng`、`6a6i`）上出人意料地击败了专门训练的 Multimer 模型，体现两路线共存互补的价值。
- **Panel d（詹氏甲烷球菌 *M. jannaschii* 全蛋白组 `1,762` 条 `<1,000 aa` 蛋白批量预测累积耗时曲线）**：
  - 仅用单台 `24 GB Nvidia Titan RTX`（MSA 阶段用 24 核 AMD CPU 全部算完仅需 **`113 min`**，峰值内存 `308 GB`），展示四档批处理策略的天壤之别：官方原版 `AlphaFold2 (reduced_dbs)` 按 50 样本外推需惊人的 **`~4,200 h`（近半整年！）**；`ColabFold Recompile` 为 **`242 h`**；开启长度批填充去重编译（`ColabFold Default`）压到 **`174 h`**；最终叠加 **`pLDDT >= 85` 早停后整体仅耗 `48 h`（推理 `46 h` + MSA `2 h`）——净提速高达近 `90` 倍**！而全蛋白组平均 `pLDDT` 仅从原版 AlphaFoldDB 的 `89.75` 微幅波动至 `88.77`（Default 为 `89.38`），以几乎零代价交换了近两个数量级的算力解放。

---

# 四、方法论优势、局限性与跨代演进定位

## 核心优势

1. **科研民主化与生态基建级影响**：大幅砍掉了 `>2 TB` SSD 阵列的入门门槛，通过云端免配 Colab 与轻量化本地 CLI（`localcolabfold` / `colabfold_batch`）让分子生物学实验组、合成生物学工程师与蛋白设计研究者以零成本或单卡机器即可每日运行百千次高精度预测。
2. **揭示了高效率检索与多轮循环工程红利**：不仅证明 `MMseqs2` 集群预计算 + 分桶抽样能够完胜暴力全库 HMM 搜索，而且实证揭示**将 `recycle` 从默认值拉升至 `12`（CASP14 均值升破 `0.898`）**以及保留非配对序列块对同/异源蛋白和无同源**从头设计蛋白**干实验验证的巨大收益。
3. **直击实际科研痛点（如联合解决 `120 MDa` 核孔复合体）**：集成 PAE/pLDDT 一键诊断面板并快速出图（如轻量矢量图），成为结构拟合实验（cryo-EM / 晶体学）与计算设计流水线的无缝粘合剂。

## 局限性与使用陷阱

1. **序列组成偏倚与低复杂度过滤副作用**：`MMseqs2` 默认启用的组成偏置过滤器（Compositional bias filter）在少数富含重复残基或偏态氨基酸域中会误删真实同源序列（例如本文披露 **`T1084` 从 `0.872` 惨跌至 `0.457`** 直到手工关闭该过滤器方才恢复），说明高速启发式检索仍需针对极端序列留有回退开关。
2. **公网 MSA 服务器并发上限与隐私顾虑**：绝大多数普通用户共享的 `api.colabfold.com` 免费队列在全实验室/药企保密序列设计或超大规模（万级/十万级）干实验筛选中存在并发速率限制与数据外传合规隐患（商业高通量蛋白设计管道通常需自建内网 `MMseqs2 + ColabFoldDB` 服务，并占用 **`>=84 GB` 至 `>300 GB` RAM** 才能将检索索引锁死于高速缓存中）。
3. **仍然继承基座模型的静态与单分子类别局限**：本质是对 AlphaFold2/Multimer 和 RoseTTAFold 的输入工程及推理排程加速外衣，无法自行突破无配体小分子、核酸或蛋白大尺度构象动力学等基座能力天花板。

## 跨代演进定位

| 文献 | 年份 | 范式角色 | 与 `ColabFold (2022)` 的上下游脉络 |
| :--- | :---: | :--- | :--- |
| [[@jumper2021Highly]] & [[@baek2021Accurate]] | 2021 | 深度学习结构预测基石模型 (`AF2` / `RF`) | 提供全部折叠神经网络模型权重；本文同时率先采用并推广了 [[@baek2021Accurate]] 提出的 `residue_index` 跨链跳变法 |
| **`mirdita2022ColabFold`**（本篇） | **2022** | **高速 MSA 与普惠推理基础设施** | 用 `MMseqs2` 40–60× 提速与近 90× 批处理加速把科研结构预测变成日常“水电煤”服务 |
| [[@bennett2023Improving]] | 2023 | 从头结合蛋白干实验验证管线 | 高通量设计滤波常直接依赖精简单序列/去重编译批处理思想（以及后续 `AF2-Initial Guess` 本地部署逻辑） |
| [[@liu2023Enhancing]] | 2023 | CASP15 多源 MSA 与 Foldseek 增强 (`MULTICOM`) | 代表另一极路线：针对极难盲测复合物，放弃“精简通用快速 MSA”转而重算并穷举多源多样化 MSA 池 + 结构搜索增补，精度更胜一筹但算力昂贵得多 |

---

# 五、核心术语表与自测思考题

## 核心专业术语表（Glossary）

- **`MMseqs2`（Many-against-Many Sequence Searching）**：基于紧凑 k-mer 预筛选与向量化 Smith-Waterman 比对的超高通量序列相似性搜索系统，在本作中通过 `UniRef30` 代表集群迭代扫描+预建内存索引将 MSA 生成耗时由小时级压至亚分钟级。
- **`ColabFoldDB`**：作者将原生 `BFD` 与 `MGnify` 去冗余压缩至 `84 GB` 后，额外汇入真核宏基因组（`SMAG`、`MetaEuk`、`TOPAZ`）及噬菌体/病毒基因组（`MGV`、`GPD`）建成的 **`~7.39 亿`**条序列环境宏基因组增强库。
- **分桶多样性筛选（Bucketed Diversity-aware Filter）**：区别于全局一刀切阈值，把命中序列按序列一致性划分到 `[0.0–0.2]` 到 `(0.8–1.0]` 等 5 个独立梯度区间内各自抽取最具差异的代表（上限 3,000 条），精准守护了低同源序列的结构折叠线索。
- **JAX `make_fixed_size` 长度分组填充**：针对静态图深度学习框架一旦改变输入张量维度就触发数分钟 XLA 图重编译的痛点，将批量序列排序并用 10% 冗余长度窗口向上圆整对齐，从而一次编译通扫同一窗口内上百条不同长度序列。

## 自我检验与思考题（Active Recall Q&A）

> [!question] Q1：原生 `BFD + MGnify` 多达 `25 亿` 序列且单内存索引头文件就要 `517 GB`，`ColabFold` 为什么敢裁剪掉近 80% 序列（压到 `5.13 亿`、`84 GB`）还能在 CASP14 上不掉分甚至超越官方原版（FM 靶标 `0.826` vs `0.79`）？
> [!success]- 点击查看解析
> 蛋白质宏基因组数据存在极其严重的测序偏倚与大量高度近缘重复拷贝：真正驱动 AlphaFold2 `Evoformer` 学到进化耦合规律的是序列空间中的 **“有效多样性与远缘分布均匀性”**，而非成百上千条 99% 一模一样的近亲细菌副本。`ColabFold` 在数据库端每簇按 `--diff 10` 只留 10 条最多样化代表、在 MSA 检索后又按 5 个一致性区间的分桶滤波器均匀抽取——相当于用信息熵更高的“黄金浓缩 MSA”替换了冗余臃肿的原始库，既挤干了内存水分又提升了非细菌低同源区域的信噪比（`FM` 反超的原因之一正是 `UniRef30` 共识迭代与分桶多样化抓住了深层进化信号）。

> [!question] Q2：在 `ColabFold` 设计并测试蛋白质全基因组批处理时（Fig. 2d），那 **近 `90` 倍的整体速度飞跃** 究竟是由哪几块算力优化接力凑成的？
> [!success]- 点击查看解析
> 可以拆解为三道叠加的组合拳：① **MSA 预处理层提速 `40–60` 倍**：用基于内存缓存（`createindex` + `vmtouch`）的 `MMseqs2` 把 `1,762` 个蛋白全库搜索直接压进 **`113 min`**；② **消除 JAX 静态编译与五模型重复开销**：按长度升序+10% Padding（从 Recompile `242 h` 压到 Default `174 h`）并共享同构模型权重；③ **`pLDDT >= 85` 早停剪枝（从 `174 h` 再暴降 `3.7` 倍到 `46 h` 推理）**：自然界绝大多数中等难度蛋白仅凭第一个模型、一两轮 Recycle 就已经高确定折叠完好（`pLDDT >= 85`），立刻刹车省掉了其余 4 个模型和多余循环的无效计算——三管齐下将 `~4,200 h` 压到总计仅 **`48 h`**。

> [!question] Q3：做从头蛋白设计时，为什么常常不能无脑使用默认参数（3 次循环 + `pLDDT >= 85` 早停）直接跑 `ColabFold`，反而有时需要把 **`max_recycle` 调到 `12`** 并关闭模板/配对？
> [!success]- 点击查看解析
> 1）从头设计的新序列在自然界没有同源物（**单序列输入 `single_sequence` 模式、`Neff = 1`**），此时 Evoformer 内部没有任何来自 MSA 的共进化线索，完全依靠神经元内隐式学到的物理能量函数与几何推理“盲折”——就像 [[@jumper2021Highly]] Fig. 4b 的极难孤儿靶标 `T1064 D1` 一样，仅靠默认 3 轮循环极易卡在半折叠态无法收敛，需要 `ColabFold` 开放的 **`6–12` 次循环** 逐轮通过 `Structure Module` 反馈更新空间拓扑才得以成功塌缩折实；
> 2）另外，若设计目标本身追求亚稳态构象对比或评估精细界面的微小突变，过早截断或引入同源模板污染（Template bias）会导致结构“照抄老骨架”而不是真实检验新设计序列的自主折叠能力。

> [!question] Q4：在复合物预测结果评估（Fig. 1d）中，为什么面对两条链的组合，只看高 `pLDDT` 往往会骗过自己，而必须同时紧盯 **链间 `PAE` 图** 与 **`pTM` / `ipTM`**？
> [!success]- 点击查看解析
> 因为 **`pLDDT` 本质是一个强局部尺度指标（15 Å 半径内的局部距离差异校验）**：只要单体 A 链内部自身螺旋/折叠片搭得很准、单体 B 链各自内部也搭得很准，哪怕 A 和 B 之间根本没有结合、相对漂移方向完全胡猜，`pLDDT` 依然全段高达 `90+`！而二维 **`PAE`（Predicted Aligned Error）矩阵的非对角线象限** 专门测算“把坐标系锚定在 A 链任意残基时，B 链各残基空间位置的预期偏移埃数”——只有当非对角线象限也呈现出清晰低误差深蓝色（`<5–10 Å`）时，才证明两链互锁接口真实成立，也因此 `ColabFold` 专门规定单体按 `pLDDT` 排序，而复合物必须按全局/界面 **`pTM`** 排序。

---

## Zotero 原始标注与笔记同步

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
