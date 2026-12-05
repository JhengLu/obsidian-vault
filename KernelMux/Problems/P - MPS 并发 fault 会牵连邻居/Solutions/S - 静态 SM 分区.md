---
type: solution
status: to-test
parent: "[[P - MPS 并发 fault 会牵连邻居]]"
created: 2026-12-05
---
## 方案
`--mps-partition-checks`：每个正确性 worker 分到一个独立的 MPS 静态 SM 分区，失败的检查再放到一整张 GPU 上复查。

## 实验
- [JIA-14 How to do the MPS fault tolerance](linear://jiahenglu/issue/JIA-14) — 单卡 2 分区：12 个历史上会 fault 的候选没有牵连另一分区；64 个随机样本与整卡检查结论一致

## Artifacts
- 

## 当前判断
小规模结果是好的。还没验证的：完整的 3433 样本流，以及 SM exception（Xid 13）能不能被分区挡住。

## 引出的新问题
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
