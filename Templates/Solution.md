<%*
let title = tp.config.target_file.basename;
const fresh = /^(未命名|Untitled)/.test(title);
const folder = tp.config.target_file.parent;
let asProblem = false;
let parent = "";

// 在 Solutions 文件夹里新建时先问类型：方案，还是某个方案引出的子问题
if (fresh && folder.name === "Solutions") {
  const sols = folder.children
    .filter(c => c.name.startsWith("S - ") && (c.children || c.extension === "md"))
    .map(c => c.children ? c.name : c.basename)
    .sort();
  if (sols.length) {
    const kind = await tp.system.suggester(
      ["方案（Solution）", "某个方案引出的子问题（Problem）"], ["s", "p"], false, "新建的是什么？");
    if (kind === "p") {
      const sol = await tp.system.suggester(sols, sols, false, "这个问题是哪个方案引出的？");
      if (sol) {
        let name = (await tp.system.prompt("问题名（不用写 P - ）")) || "未命名问题";
        name = name.replace(/[\\/:]/g, "-").trim();
        if (!name.startsWith("P - ")) name = "P - " + name;
        // 方案还是单篇笔记时，先升级成同名文件夹
        const dir = `${folder.path}/${sol}`;
        if (!app.vault.getAbstractFileByPath(dir)) {
          await app.vault.createFolder(dir);
          const solNote = app.vault.getAbstractFileByPath(`${folder.path}/${sol}.md`);
          if (solNote) await app.fileManager.renameFile(solNote, `${dir}/${sol}.md`);
        }
        await tp.file.move(`${dir}/${name}`);
        asProblem = true;
      }
    }
  }
}

if (asProblem) {
  // 内容、parent 和结构树刷新都交给 Problem 模板
  tR += await tp.file.include(tp.file.find_tfile("Problem"));
} else {
  // 自动加 "S - " 前缀；新建的未命名笔记会先问名字
  if (fresh) title = (await tp.system.prompt("方案名（不用写 S - ）")) || title;
  title = title.replace(/[\\/:]/g, "-").trim();
  if (!title.startsWith("S - ")) title = "S - " + title;
  if (title !== tp.config.target_file.basename) await tp.file.rename(title);

  // 放在 "P - xxx/Solutions/" 里时，parent 自动指向那个问题
  const parts = tp.file.folder(true).split("/");
  if (parts.length >= 2 && parts[parts.length - 1] === "Solutions" && parts[parts.length - 2].startsWith("P - ")) {
    parent = `"[[${parts[parts.length - 2]}]]"`;
  }

  // 新建后刷新项目入口页里的结构树
  await tp.file.include(tp.file.find_tfile("Refresh index"));
}
-%>
<%* if (!asProblem) { -%>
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
<%* } -%>
