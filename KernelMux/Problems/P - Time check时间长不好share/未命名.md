<%*
// 自动加 "P - " 前缀；新建的未命名笔记会先问名字
let title = tp.file.title;
if (/^(未命名|Untitled)/.test(title)) {
  title = (await tp.system.prompt("问题名（不用写 P - ）")) || title;
}
title = title.replace(/[\\/:]/g, "-").trim();
if (!title.startsWith("P - ")) title = "P - " + title;

// 在 "S - xxx/" 里新建时，parent 自动指向那个方案
const here = tp.file.folder(true);
const hereName = tp.file.folder();
const parent = hereName.startsWith("S - ") ? `"[[${hereName}]]"` : "";

// 方案文件夹里的子问题：只是一篇笔记，不另建文件夹
// 其他位置（顶层问题）：放进同名文件夹，并建好 Solutions 子文件夹
if (hereName.startsWith("S - ")) {
  if (title !== tp.file.title) await tp.file.rename(title);
} else if (hereName !== title) {
  const dir = (here ? here + "/" : "") + title;
  await tp.file.move(`${dir}/${title}`);
  if (!app.vault.getAbstractFileByPath(`${dir}/Solutions`)) await app.vault.createFolder(`${dir}/Solutions`);
} else if (title !== tp.file.title) {
  await tp.file.rename(title);
}

// 新建后刷新项目入口页里的结构树
await tp.file.include(tp.file.find_tfile("Refresh index"));
-%>
---
type: problem
status: open
parent: <% parent %>
created: <% tp.date.now("YYYY-MM-DD") %>
---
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
- <% tp.date.now("YYYY-MM-DD") %> 

