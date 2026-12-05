---
type: problem
status: open
parent: "[[S - 分层隔离调度]]"
created: 2026-12-05
---
## 问题
分层隔离需要在不同层之间切换。MPS 切换静态分区、MIG 单卡切换 slice 的开销分别是多少？

来源：[JIA-27](linear://jiahenglu/issue/JIA-27)

## 当前判断
还没有数据。

## 这个问题下面的内容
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

## 进展记录
- 2026-12-05 从 Linear 整理成笔记
