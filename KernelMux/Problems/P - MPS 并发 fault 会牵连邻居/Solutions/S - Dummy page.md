---
type: solution
status: raw
parent: "[[P - MPS 并发 fault 会牵连邻居]]"
created: 2026-12-05
---
<!-- 笔记名以 "S - " 开头，放在所属问题的 Solutions 文件夹里。引出新问题时，建一个与本笔记同名的文件夹，把本笔记和新问题都放进去 -->
<!-- parent 可选：填所属问题的链接 "[[问题笔记名]]"，关系图谱里才有连线 -->
## 方案


## 实验
<!-- 每行一个 Linear issue，后面写一句话结论。把 JIA-0 换成真实编号。 -->
- [JIA-0 标题](linear://jiahenglu/issue/JIA-0) — 

## Artifacts
<!-- Claude artifact / Codex page 的链接 -->
- 

## 当前判断


## 引出的新问题
<!-- 本笔记有同名文件夹时，文件夹里的内容会自动列在这里 -->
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
