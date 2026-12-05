---
type: solution
status: raw
parent: "[[P - MPS 并发 fault 会牵连邻居]]"
created: 2026-12-05
---
## 方案
把隔离分成几层，从强到弱：单独一张 GPU → MIG → MPS 静态分区（不同 SM）→ MPS 同一 SM。做成一个以最小化 fault 为目标的调度系统：RL 是多轮运行，可以按之前的 run 或 sample 给 task 打标签，再按标签分派不同级别的隔离。

## 实验
- [JIA-25 MPS fault isolation solution](linear://jiahenglu/issue/JIA-25) — 进行中，待确认可行性
- [JIA-29 MPS fault isolation baseline study](linear://jiahenglu/issue/JIA-29) — 进行中，调研是否已有类似解法

## Artifacts
- 

## 当前判断
依赖的前提是「大部分 fault 来自少数特定 task」，这张 motivation 图还要补到 Linear 里。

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
