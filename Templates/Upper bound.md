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

if (asProblem) {
  tR += await tp.file.include(tp.file.find_tfile("Problem"));
} else {
  let title = cur;
  if (/^(未命名|Untitled)/.test(title)) {
    title = (await tp.system.prompt("Upper bound 分析的名字（不用写 U - ）", hereName.replace(/^P - /, ""))) || title;
  }
  title = title.replace(/[\\/:]/g, "-").trim();
  if (!title.startsWith("U - ")) title = "U - " + title;
  if (title !== cur) await tp.file.rename(title);
  if (isP) parent = `"[[${hereName}]]"`;

  // 新建后刷新项目入口页里的结构树
  await tp.file.include(tp.file.find_tfile("Refresh index"));
}
-%>
<%* if (!asProblem) { -%>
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
