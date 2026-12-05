---
type: solution
status: raw
parent: "[[P - Time check时间长不好share]]"
created: 2026-12-05
---
## 方案


## 实验
<!-- 每行一个 Linear issue，后面写一句话结论。把 JIA-0 换成真实编号。 -->
- [JIA-0 标题](linear://jiahenglu/issue/JIA-0) — 

## Artifacts
<!-- Claude artifact / Codex page 的链接 -->
- 

## 当前判断


## 引出的新问题
<!-- 引出新问题时：建一个与本笔记同名的文件夹，把本笔记拖进去，再在里面新建问题 -->
```base
filters:
  and:
    - file.path.contains("/" + this.file.basename + "/")
    - file.path != this.file.path
    - file.ext == "md"
views:
  - type: table
    name: 下层
    groupBy:
      property: file.folder
      direction: ASC
    order:
      - file.name
      - note.type
      - note.status
      - file.mtime
```
