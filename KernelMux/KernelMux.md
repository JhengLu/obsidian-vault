---
type: project
---
# KernelMux

- 会议记录：[[Meeting note 索引]]
- Linear：[打开 workspace](linear://jiahenglu)

## 探索线

```base
filters:
  and:
    - note.type == "thread"
    - '!file.inFolder("Templates")'
    - note.project == "KernelMux"
views:
  - type: table
    name: 探索线
    order:
      - file.name
      - note.status
      - file.mtime
```

## 想法

```base
filters:
  and:
    - note.type == "idea"
    - '!file.inFolder("Templates")'
    - note.project == "KernelMux"
views:
  - type: table
    name: 全部
    groupBy:
      property: note.status
      direction: ASC
    order:
      - file.name
      - note.thread
      - note.status
      - file.mtime
  - type: table
    name: 待验证
    filters:
      and:
        - note.status == "to-test"
    order:
      - file.name
      - note.thread
      - file.mtime
```

## 状态取值

- 想法 `status`：`raw`（刚记下）/ `to-test`（准备验证）/ `tested`（已有结论）/ `dropped`（放弃）
- 探索线 `status`：`active` / `paused` / `dead`
