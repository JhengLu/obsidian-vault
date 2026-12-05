<%*
const here = tp.file.folder(true);
const hereName = tp.file.folder();

// 先手动建了 "P - xxx" 文件夹、再在里面新建笔记：这篇就是该问题的同名笔记，不用再问名字
const ownNote = hereName.startsWith("P - ") &&
  (tp.config.target_file.basename === hereName || !app.vault.getAbstractFileByPath(`${here}/${hereName}.md`));

// 自动加 "P - " 前缀；新建的未命名笔记会先问名字
let title = tp.config.target_file.basename;
if (ownNote) {
  title = hereName;
} else {
  if (/^(未命名|Untitled)/.test(title)) {
    title = (await tp.system.prompt("问题名（不用写 P - ）")) || title;
  }
  title = title.replace(/[\\/:]/g, "-").trim();
  if (!title.startsWith("P - ")) title = "P - " + title;
}

// parent：在 "S - xxx/" 里新建，或所在的同名文件夹位于 "S - xxx/" 里时，自动指向那个方案
const upName = here.split("/").slice(-2, -1)[0] || "";
const parent = hereName.startsWith("S - ") ? `"[[${hereName}]]"`
  : (ownNote && upName.startsWith("S - ")) ? `"[[${upName}]]"` : "";

// 问题一律是「同名文件夹 + 同名笔记 + Solutions 子文件夹」，子问题也一样
if (ownNote) {
  // 已经在同名文件夹里：改成同名笔记，补上 Solutions
  if (title !== tp.config.target_file.basename) await tp.file.rename(title);
  if (!app.vault.getAbstractFileByPath(`${here}/Solutions`)) await app.vault.createFolder(`${here}/Solutions`);
} else {
  const dir = (here ? here + "/" : "") + title;
  await tp.file.move(`${dir}/${title}`);
  if (!app.vault.getAbstractFileByPath(`${dir}/Solutions`)) await app.vault.createFolder(`${dir}/Solutions`);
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

