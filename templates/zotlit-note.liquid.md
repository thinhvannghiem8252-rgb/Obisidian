# {{ zt.title }}

> [!info] 文献定位与直达链接
> - **Zotero 条目**：[在 Zotero 中打开]({{ zt.backlink }})
> - **PDF 附件**：{{ zt.attachments | map: "fileLink" | compact | join: " · " }}
> - **Citekey**：`@{{ zt.citationKey | default: zt.key }}`

## 1. 核心结论（TL;DR）
- 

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
