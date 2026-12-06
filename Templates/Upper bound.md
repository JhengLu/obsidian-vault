<%*
// 在 "P - xxx/" 文件夹里新建笔记时套用：
// 该问题的同名笔记还不存在 → 这篇就是问题本身，交给 Problem 模板；
// 已经存在 → 这篇是这个问题的 upper bound 分析，自动加 "U - " 前缀，parent 指向该问题
const folder = tp.config.target_file.parent;
const hereName = folder.name;
const cur = tp.config.target_file.basename;
const isP = hereName.startsWith("P - ");
const asProblem = isP && (cur === hereName || !app.vault.getAbstractFileByPath(`${folder.path}/${hereName}.md`));
let parent = "";

let done = asProblem;   // true 表示内容已由别的模板生成，下面的 U 正文不再输出
const fresh = /^(未命名|Untitled)/.test(cur);

if (asProblem) {
  tR += await tp.file.include(tp.file.find_tfile("Problem"));
} else {
  // 新建时先问类型：upper bound 分析，还是这个问题的方案
  let kind = "u";
  if (fresh && isP) {
    kind = (await tp.system.suggester(
      ["Upper bound 分析（U）", "方案（Solution）"], ["u", "s"], false, "新建的是什么？")) || "u";
  }
  if (kind === "s") {
    let name = (await tp.system.prompt("方案名（不用写 S - ）")) || "未命名方案";
    name = name.replace(/[\\/:]/g, "-").trim();
    if (!name.startsWith("S - ")) name = "S - " + name;
    const dir = `${folder.path}/Solutions`;
    if (!app.vault.getAbstractFileByPath(dir)) await app.vault.createFolder(dir);
    await tp.file.move(`${dir}/${name}`);
    // 内容、parent 和结构树刷新都交给 Solution 模板
    tR += await tp.file.include(tp.file.find_tfile("Solution"));
    done = true;
  } else {
    let title = cur;
    if (fresh) {
      title = (await tp.system.prompt("Upper bound 分析的名字（不用写 U - ）", hereName.replace(/^P - /, ""))) || title;
    }
    title = title.replace(/[\\/:]/g, "-").trim();
    if (!title.startsWith("U - ")) title = "U - " + title;
    if (title !== cur) await tp.file.rename(title);
    if (isP) parent = `"[[${hereName}]]"`;

    // 新建后刷新项目入口页里的结构树
    await tp.file.include(tp.file.find_tfile("Refresh index"));
  }
}
-%>
<%* if (!done) { -%>
---
type: upper-bound
status: todo
gain: 
parent: <% parent %>
created: <% tp.date.now("YYYY-MM-DD") %>
---
## 假设
<!-- 假设这个问题被完美解决：具体去掉了什么开销、放宽了什么限制 -->


## 估算方法
<!-- 怎么得到上界：理论推算 / oracle 实验 / 关掉某个机制后的对照 -->


## 实验
<!-- 每行一个 Linear issue，后面写一句话结论。把 JIA-0 换成真实编号。 -->
- [JIA-0 标题](linear://jiahenglu/issue/JIA-0) — 

## Artifacts
<!-- Claude artifact / Codex page 的链接 -->
- 

## 上界结论
<!-- 最多能带来多少优化（同时把数字填到上面的 gain 属性里），以及这个问题值不值得继续做 -->

<%* } -%>
