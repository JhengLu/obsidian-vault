---
type: solution
status: tested
parent: "[[P - MPS 并发 fault 会牵连邻居]]"
created: 2026-12-05
---
## 方案
`--mps-ft`：先在普通 MPS 下并发跑，所有失败的任务标为嫌疑，再单独放到非 MPS 的 executor 里重跑。每个 client 按 UUID 固定到自己的 GPU。

## 实验
- [JIA-14 How to do the MPS fault tolerance](linear://jiahenglu/issue/JIA-14) — 8 GPU、3433 个样本：correct 1668，比 time-slice 的 1670 少 2；普通 MPS 少 160

## Artifacts
- 

## 当前判断
正确数基本追平 time-slice，代价是判定延迟变长（均值 76.6 s，time-slice 为 18.5 s）。丢的 2 个样本里有 1 个是容错机制本身造成的超时。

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
