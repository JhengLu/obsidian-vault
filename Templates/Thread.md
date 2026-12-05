---
type: thread
project: KernelMux
status: active
created: {{date}}
---
## 要回答的问题


## 当前判断


## 想法
<!-- 属性 thread 指向本笔记的想法会自动列在这里 -->
```base
filters:
  and:
    - note.type == "idea"
    - '!file.inFolder("Templates")'
    - file.hasLink(this.file)
views:
  - type: table
    name: 想法
    order:
      - file.name
      - note.status
      - file.mtime
```

## 进展记录
- {{date}} 

