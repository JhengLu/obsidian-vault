<%*
// 自动加 "S - " 前缀；新建的未命名笔记会先问名字
let title = tp.file.title;
if (/^(未命名|Untitled)/.test(title)) {
  title = (await tp.system.prompt("方案名（不用写 S - ）")) || title;
}
title = title.replace(/[\\/:]/g, "-").trim();
if (!title.startsWith("S - ")) title = "S - " + title;
if (title !== tp.file.title) await tp.file.rename(title);

// 放在 "P - xxx/Solutions/" 里时，parent 自动指向那个问题
const parts = tp.file.folder(true).split("/");
let parent = "";
if (parts.length >= 2 && parts[parts.length - 1] === "Solutions" && parts[parts.length - 2].startsWith("P - ")) {
  parent = `"[[${parts[parts.length - 2]}]]"`;
}

// 新建后刷新项目入口页里的结构树
await tp.file.include(tp.file.find_tfile("Refresh index"));
-%>
---
type: solution
status: raw
parent: <% parent %>
created: <% tp.date.now("YYYY-MM-DD") %>
---
## 方案


## 实验
<!-- 每行一个 Linear issue，后面写一句话结论。把 JIA-0 换成真实编号。 -->
- [JIA-0 标题](linear://jiahenglu/issue/JIA-0) — 

## Artifacts
<!-- Claude artifact / Codex page 的链接 -->
- 

## 当前判断


## 引出的新问题
<!-- 引出新问题时：建一个与本笔记同名的文件夹，把本笔记拖进去，再在里面新建问题 -->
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
