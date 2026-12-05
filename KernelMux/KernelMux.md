---
type: project
---
# KernelMux

- 会议记录：[[Meeting note 索引]]
- Linear：[打开 workspace](linear://jiahenglu)

## 结构

新建问题或方案时自动刷新；移动、改名、删除之后，在项目内任意笔记上按 `Option + E` 运行 Refresh index 手动刷新。

<!-- tree:start -->
- [[P - MPS 并发 fault 会牵连邻居]] · open
  - [[S - Dummy page]] · raw
  - [[S - djeiw]] · raw
  - [[S - 乐观运行加隔离重跑]] · tested
  - [[S - 分层隔离调度]] · raw
    - [[P - MPS 与 MIG 切换开销]] · open
  - [[S - 未命名]] · raw
  - [[S - 静态 SM 分区]] · to-test
<!-- tree:end -->

## Problems 和 Solutions

层级由 `KernelMux/Problems` 下的文件夹嵌套决定，下表按所在文件夹分组。

```base
filters:
  and:
    - file.inFolder("KernelMux/Problems")
    - file.ext == "md"
views:
  - type: table
    name: 全部
    groupBy:
      property: file.folder
      direction: ASC
    order:
      - file.name
      - note.type
      - note.status
      - file.mtime
  - type: table
    name: 未解决的问题
    filters:
      and:
        - note.type == "problem"
        - note.status == "open"
    order:
      - file.name
      - file.folder
      - file.mtime
  - type: table
    name: 待验证的方案
    filters:
      and:
        - note.type == "solution"
        - note.status == "to-test"
    order:
      - file.name
      - file.folder
      - file.mtime
```

## 文件夹约定

```
Problems/
  P - 问题A/
    P - 问题A.md            problem，与文件夹同名
    Solutions/
      S - 方案2.md          solution，没有引出新问题时就是一篇笔记
      S - 方案1/            引出了新问题的 solution 升级成文件夹
        S - 方案1.md
        P - 子问题X.md      子问题直接是一篇笔记，不另建文件夹
```

子问题需要自己的方案时，再把它升级成同名文件夹，并在里面建 `Solutions`。

前缀：`P - ` 是 problem，`S - ` 是 solution。文件夹和里面的同名笔记要带一样的前缀。

## 状态取值

- Problem `status`：`open`（未解决）/ `solved`（已解决）/ `dropped`（不再追）
- Solution `status`：`raw`（刚记下）/ `to-test`（准备验证）/ `tested`（已有结论）/ `dropped`（放弃）
