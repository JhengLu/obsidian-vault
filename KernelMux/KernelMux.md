---
type: project
---
# KernelMux

- 问题和方案：[[KernelMux/Problems/Problems|Problems]]
- 评测：[[KernelMux/Eval/Eval|Eval]]
- 会议记录：[[Meeting note 索引]]
- Linear：[打开 workspace](linear://jiahenglu)

## 结构

新建问题或方案时自动刷新；移动、改名、删除之后，在项目内任意笔记上按 `Option + E` 运行 Refresh index 手动刷新。

<!-- tree:start -->
- [P - MPS 并发 fault 会牵连邻居](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85) · open
  - [S - 乐观运行加隔离重跑](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FSolutions%2FS%20-%20%E4%B9%90%E8%A7%82%E8%BF%90%E8%A1%8C%E5%8A%A0%E9%9A%94%E7%A6%BB%E9%87%8D%E8%B7%91) · tested
  - [S - 分层隔离调度](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FSolutions%2FS%20-%20%E5%88%86%E5%B1%82%E9%9A%94%E7%A6%BB%E8%B0%83%E5%BA%A6%2FS%20-%20%E5%88%86%E5%B1%82%E9%9A%94%E7%A6%BB%E8%B0%83%E5%BA%A6) · raw
    - [P - MPS 与 MIG 切换开销](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FSolutions%2FS%20-%20%E5%88%86%E5%B1%82%E9%9A%94%E7%A6%BB%E8%B0%83%E5%BA%A6%2FP%20-%20MPS%20%E4%B8%8E%20MIG%20%E5%88%87%E6%8D%A2%E5%BC%80%E9%94%80%2FP%20-%20MPS%20%E4%B8%8E%20MIG%20%E5%88%87%E6%8D%A2%E5%BC%80%E9%94%80) · open
  - [S - 静态 SM 分区](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FSolutions%2FS%20-%20%E9%9D%99%E6%80%81%20SM%20%E5%88%86%E5%8C%BA) · to-test
  - [U - MPS 并发 fault 会牵连邻居](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FU%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85) · todo
  - [U - 未命名](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20MPS%20%E5%B9%B6%E5%8F%91%20fault%20%E4%BC%9A%E7%89%B5%E8%BF%9E%E9%82%BB%E5%B1%85%2FU%20-%20%E6%9C%AA%E5%91%BD%E5%90%8D) · todo
- [P - Time check时间长不好share](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20Time%20check%E6%97%B6%E9%97%B4%E9%95%BF%E4%B8%8D%E5%A5%BDshare%2FP%20-%20Time%20check%E6%97%B6%E9%97%B4%E9%95%BF%E4%B8%8D%E5%A5%BDshare) · open
  - [S - test](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20Time%20check%E6%97%B6%E9%97%B4%E9%95%BF%E4%B8%8D%E5%A5%BDshare%2FSolutions%2FS%20-%20test%2FS%20-%20test) · raw
    - [P - test](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20Time%20check%E6%97%B6%E9%97%B4%E9%95%BF%E4%B8%8D%E5%A5%BDshare%2FSolutions%2FS%20-%20test%2FP%20-%20test%2FP%20-%20test) · open
  - [S - 未命名](obsidian://open?vault=Obsidian%20Vault&file=KernelMux%2FProblems%2FP%20-%20Time%20check%E6%97%B6%E9%97%B4%E9%95%BF%E4%B8%8D%E5%A5%BDshare%2FSolutions%2FS%20-%20%E6%9C%AA%E5%91%BD%E5%90%8D%2FS%20-%20%E6%9C%AA%E5%91%BD%E5%90%8D) · raw
<!-- tree:end -->

## Problems 和 Solutions

层级由 `KernelMux/Problems` 下的文件夹嵌套决定，下表按所在文件夹分组。

```base
filters:
  and:
    - file.inFolder("KernelMux/Problems")
    - file.ext == "md"
    - note.type != "index"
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
      - note.gain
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
    U - 问题A.md            upper bound 分析：假设问题解决了，最多能带来多少优化
    Solutions/
      S - 方案2.md          solution，没有引出新问题时就是一篇笔记
      S - 方案1/            引出了新问题的 solution 升级成文件夹
        S - 方案1.md
        P - 子问题X/        子问题和顶层问题一样，也是文件夹
          P - 子问题X.md
          Solutions/
```

问题一律是「同名文件夹 + 同名笔记 + `Solutions`」，因为问题一般都会有方案；方案默认只是一篇笔记，引出新问题时才升级成文件夹。

在某个 `Solutions` 文件夹里新建笔记时会先问类型：选「方案」就建在这里；选「子问题」再选它属于哪个方案，那个方案会自动升级成同名文件夹，子问题建在里面，`parent` 和上面的结构树都自动更新。

在 `P - xxx` 文件夹里（不是 `Solutions` 里）新建笔记，就是这个问题的 upper bound 分析，自动加 `U - ` 前缀，`parent` 指向该问题。一个问题可以有多篇。

前缀：`P - ` 是 problem，`S - ` 是 solution，`U - ` 是 upper bound 分析。文件夹和里面的同名笔记要带一样的前缀。

## 状态取值

- Problem `status`：`open`（未解决）/ `solved`（已解决）/ `dropped`（不再追）
- Upper bound `status`：`todo`（还没做）/ `done`（已有结论）；`gain` 填上界数字，比如 `最多 +18% 吞吐`
- Solution `status`：`raw`（刚记下）/ `to-test`（准备验证）/ `tested`（已有结论）/ `dropped`（放弃）
