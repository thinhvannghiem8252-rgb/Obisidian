---
title: "De novo protein design by deep network hallucination"
tags:
  - Literature/ProteinDesign
authors:
  - "Ivan Anishchenko"
  - "Samuel J Pellock"
  - "Tamuka M Chidyausiku"
  - "Theresa A Ramelot"
  - "Sergey Ovchinnikov"
  - "Jingzhou Hao"
  - "Khushboo Bafna"
  - "Christoffer Norn"
  - "Alex Kang"
  - "Asim K Bera"
  - "Frank DiMaio"
  - "Lauren Carter"
  - "Cameron M Chow"
  - "Gaetano T Montelione"
  - "David Baker"
journal: "Nature"
year: 2021
doi: "10.1038/s41586-021-04184-w"
status: 已附PDF-待精读
related: []
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: anishchenko2021Novo
zotero-key: MBGFBXXD
zotero_uri: zotero://select/library/items/MBGFBXXD
---

# De novo protein design by deep network hallucination

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/MBGFBXXD)
> - **PDF 附件**：[s41586-021-04184-w.pdf](file:///C:/Users/yang/Zotero/storage/TMYP4M9L/s41586-021-04184-w.pdf)
> - **Citekey**：`@anishchenko2021Novo`

## 1. 核心结论（TL;DR）
- **摘要（Abstract）**：There has been considerable recent progress in protein structure prediction using deep neural networks to predict inter-residue distances from amino acid sequences1-3. Here we investigate whether the information captured by such networks is sufficiently rich to generate new folded proteins with sequences unrelated to those of the naturally occurring proteins used in training the models. We generate random amino acid sequences, and input them into the trRosetta structure prediction network to predict starting residue-residue distance maps, which, as expected, are quite featureless. We then carry out Monte Carlo sampling in amino acid sequence space, optimizing the contrast (Kullback-Leibler divergence) between the inter-residue distance distributions predicted by the network and background distributions averaged over all proteins. Optimization from different random starting points resulted in novel proteins spanning a wide range of sequences and predicted structures. We obtained synthetic genes encoding 129 of the network-'hallucinated' sequences, and expressed and purified the proteins in Escherichia coli; 27 of the proteins yielded monodisperse species with circular dichroism spectra consistent with the hallucinated structures. We determined the three-dimensional structures of three of the hallucinated proteins, two by X-ray crystallography and one by NMR, and these closely matched the hallucinated models. Thus, deep networks trained to predict native protein structures from their sequences can be inverted to design new proteins, and such networks and methods should contribute alongside traditional physics-based models to the de novo design of proteins with new functions.

## 2. 方法与关键数据
- **研究对象 / 模型**：
- **核心方法**：
- **关键数据与结果**：

## 3. 个人思考 / 关联项目
- 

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
