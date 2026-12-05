<%*
// 重新生成项目入口页里的结构树（<!-- tree:start --> 和 <!-- tree:end --> 之间的部分）
// 由 Problem / Solution 模板在新建笔记后自动调用；也可以在项目内任意笔记上按 Option+E 手动运行
try {
  const file = tp.config.target_file;
  const segs = file.path.split("/");
  const i = segs.indexOf("Problems");
  let projPath = null;
  if (i >= 1) projPath = segs.slice(0, i).join("/");
  else if (file.parent && app.vault.getAbstractFileByPath(file.parent.path + "/Problems")) projPath = file.parent.path;

  if (projPath) {
    const projName = projPath.split("/").pop();
    const index = app.vault.getAbstractFileByPath(`${projPath}/${projName}.md`);
    const root = app.vault.getAbstractFileByPath(`${projPath}/Problems`);
    if (index && root) {
      const isMd = c => c.extension === "md";
      const status = f => {
        const s = app.metadataCache.getFileCache(f)?.frontmatter?.status;
        return s ? ` · ${s}` : "";
      };
      const walk = (folder, depth, skip) => {
        const out = [];
        const kids = [...folder.children].sort((a, b) => a.name.localeCompare(b.name));
        for (const c of kids) {
          if (c === skip) continue;
          const pad = "  ".repeat(depth);
          if (c.children) {
            // Solutions 文件夹不单独占一层
            if (c.name === "Solutions") { out.push(...walk(c, depth, null)); continue; }
            const note = c.children.find(x => isMd(x) && x.basename === c.name);
            out.push(note ? `${pad}- [[${note.basename}]]${status(note)}` : `${pad}- ${c.name}`);
            out.push(...walk(c, depth + 1, note));
          } else if (isMd(c)) {
            out.push(`${pad}- [[${c.basename}]]${status(c)}`);
          }
        }
        return out;
      };
      const START = "<!-- tree:start -->", END = "<!-- tree:end -->";
      const write = async () => {
        const tree = walk(root, 0, null).join("\n") || "（还没有内容）";
        await app.vault.process(index, text => {
          const a = text.indexOf(START), b = text.indexOf(END);
          if (a === -1 || b === -1 || b < a) return text;
          return text.slice(0, a + START.length) + "\n" + tree + "\n" + text.slice(b);
        });
      };
      // 在入口页自身上运行时，等 Templater 写完再改，避免互相覆盖
      if (file === index) setTimeout(write, 800); else await write();
    }
  }
} catch (e) {
  console.error("Refresh index failed", e);
  new Notice("结构树刷新失败：" + e.message);
}
-%>
