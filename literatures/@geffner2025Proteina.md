---
title: "Proteina: Scaling Flow-based Protein Structure Generative Models"
tags:
  - Literature/ProteinDesign
authors:
  - "Tomas Geffner"
  - "Kieran Didi"
  - "Zuobai Zhang"
  - "Danny Reidenbach"
  - "Zhonglin Cao"
  - "Jason Yim"
  - "Mario Geiger"
  - "Christian Dallago"
  - "Emine Kucukbenli"
  - "Arash Vahdat"
  - "Karsten Kreis"
journal: ""
year: 2025
doi: ""
status: 已附PDF-待精读
related: []
collections:
  - "从头蛋白设计/5. 深度生成范式：幻觉、扩散、流匹配与多模态大模型"
citekey: geffner2025Proteina
zotero-key: YZM96462
zotero_uri: zotero://select/library/items/YZM96462
---

# Proteina: Scaling Flow-based Protein Structure Generative Models

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开](zotero://select/library/items/YZM96462)
> - **PDF 附件**：[arxiv_2503.00710.pdf](file:///C:/Users/yang/Zotero/storage/BMRD5CFQ/arxiv_2503.00710.pdf)
> - **Citekey**：`@geffner2025Proteina`

## 1. 核心结论（TL;DR）
- **摘要（Abstract）**：Recently, diffusion- and flow-based generative models of protein structures have emerged as a powerful tool for de novo protein design. Here, we develop Proteina, a new large-scale flow-based protein backbone generator that utilizes hierarchical fold class labels for conditioning and relies on a tailored scalable transformer architecture with up to 5x as many parameters as previous models. To meaningfully quantify performance, we introduce a new set of metrics that directly measure the distributional similarity of generated proteins with reference sets, complementing existing metrics. We further explore scaling training data to millions of synthetic protein structures and explore improved training and sampling recipes adapted to protein backbone generation. This includes fine-tuning strategies like LoRA for protein backbones, new guidance methods like classifier-free guidance and autoguidance for protein backbones, and new adjusted training objectives. Proteina achieves state-of-the-art performance on de novo protein backbone design and produces diverse and designable proteins at unprecedented length, up to 800 residues. The hierarchical conditioning offers novel control, enabling high-level secondary-structure guidance as well as low-level fold-specific generation.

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
