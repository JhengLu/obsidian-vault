---
type: problem
status: open
parent:
created: 2026-12-05
---
## 问题
在 MPS 下跑 KernelBench 正确性检查时，一个坏的候选 kernel 会让同一张 GPU 上的其他候选一起挂掉。MPS 的隔离到底在哪里失效，怎么加强？

- 每个 MPS client 有独立地址空间，坏 kernel 改不了邻居的内存。
- 但所有 client 共用一个 GPU context 和 channel group，致命 fault（如 Xid 31）会停掉整个 group，MPS server 让该 GPU 上所有 client 退出。
- OOM 只影响出错的 client 自己。

来源：[JIA-26](linear://jiahenglu/issue/JIA-26)、[JIA-14](linear://jiahenglu/issue/JIA-14)

## 当前判断
目标是 MPS 下的 correct 数量与 time-slice 一致。目前三个方向见下表。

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
