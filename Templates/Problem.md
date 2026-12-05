---
type: problem
status: open
parent:
created: {{date}}
---
<!-- 放在与本笔记同名的文件夹里：.../问题A/问题A.md，它的 solution 都放进这个文件夹 -->
<!-- parent 可选：填上一层笔记的链接 "[[笔记名]]"，关系图谱里才有连线 -->
## 问题


## 当前判断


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
- {{date}} 

