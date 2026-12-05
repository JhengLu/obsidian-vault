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
      // 只有顶层问题用 [[ ]] 链接（会在关系图谱里连到入口页）；
      // 更深的层级用 obsidian:// 链接：能点开，但不产生图谱连线，层级连线由各笔记的 parent 提供
      const vault = encodeURIComponent(app.vault.getName());
      const link = (f, depth) => depth === 0
        ? `[[${f.basename}]]`
        : `[${f.basename}](obsidian://open?vault=${vault}&file=${encodeURIComponent(f.path.replace(/\.md$/, ""))})`;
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
            out.push(note ? `${pad}- ${link(note, depth)}${status(note)}` : `${pad}- ${c.name}`);
            out.push(...walk(c, depth + 1, note));
          } else if (isMd(c)) {
            out.push(`${pad}- ${link(c, depth)}${status(c)}`);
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
      // 稍等一下再写：让新笔记的内容和 status 先落盘，也避免在入口页自身上运行时互相覆盖
      setTimeout(() => write().catch(e => new Notice("结构树刷新失败：" + e.message)), 1500);
    }
  }
} catch (e) {
  console.error("Refresh index failed", e);
  new Notice("结构树刷新失败：" + e.message);
}
-%>
