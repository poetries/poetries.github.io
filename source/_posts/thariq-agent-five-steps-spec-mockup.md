---
title: 前 Claude Code 工程师的五步法：写页面前先做 HTML 原型！
description: 前 Claude Code 工程师 Thariq 的 Agent 五步法，用一个「批量导入用户」需求在 Claude Code 里完整跑了一遍：采访 61 秒问出 32 个问题，可点原型又挖出 7 个新问题，一句话直写版按 53 条验收只满足 12 条。附每一步能直接抄的提示词和推倒重来的判断表。
date: 2026-12-17 10:40:52
tags:
  - Claude Code
  - Codex
  - AI 编程
  - 工作流
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/thariq-agent-five-steps-spec-mockup](https://feinterview.poetries.top/blog/thariq-agent-five-steps-spec-mockup)

上周有条帖子在 X 上传得很凶，2 万多个赞，167 万浏览。

发帖的是 Thariq，以前在 Anthropic 做 `Claude Code`，据 Business Insider 报道，他 10 月去了 `OpenAI`。他说做复杂项目，别一句话让 `Agent` 一口气写完，要分五步来，先让模型采访你，再做一个能点的 `HTML` 原型。

道理谁都懂，我更想知道的是，一句话让 AI 写完，它到底替你做了多少你不知道的决定？我拿一个前端天天会接的需求，后台「批量导入用户」，在 `Claude Code`（2.1.311，模型 `claude-opus-5-5`）里把两条路都跑了一遍。一句话直写的版本，265 秒出来 1086 行，界面看着比原型还像成品，按需求逐条验收只满足 12 条，一共 53 条。

这篇把五步每一步的提示词、真实耗时和费用、踩到的坑都摊开，你可以直接拿去用在下一个大需求上。

## 那条 2 万赞的帖子到底说了什么

原帖就这么几行，我照抄下来。

![Thariq 原帖原文和互动数据](https://s.poetries.top/uploads/2026/12/a7d58ca1033d32f6.jpg)

上面这张是帖子原文，互动数据是 12 月 17 日用 fxtwitter（一个公开读取 X 帖子数据的第三方接口）取的，当时 20889 个赞。

翻成人话就是五步。

1. 写一份详细的 `spec`（需求规格说明），让模型反过来采访你
2. 做覆盖核心流程和设计的交互式 `HTML` 原型，改到感觉对为止
3. 把这些上下文交给 `Agent`，拆任务，一块一块做
4. 按需迭代
5. 偏得太远就扔掉重来，带着这一轮学到的东西重新开始

最后一句最扎心，他说「就算模型做得到，一次成型（不管是从 `spec` 还是从一句提示词）我通常都会后悔」。

这套东西不是他一个人的偏好。`Claude Code` 官方的最佳实践文档里，有一节几乎一模一样。

![Claude Code 官方最佳实践里的采访和推倒重来](https://s.poetries.top/uploads/2026/12/f6044c13e2cd9922.jpg)

官方写得更直白，让 `Claude` 采访你直到能写出 `spec`，写完开一个新会话去实现；纠正两次还不对，就 `/clear` 重写提示词，别纠正第三次。

当然也有人唱反调。ThePrimeagen 在帖子下面回复说他正好反着来，一开始就在产品里嵌一个提示词窗口，边用边改，`spec` 留在脑子里。这条我后面会说，先看五步实际跑起来是什么样。

<!-- 插图位 五步法流程图，采访 → HTML 原型 → 拆任务 → 一块块实现并测试 → 偏离太多就推倒重来（回到第 1 步，带着新信息），每步标出产出物 SPEC.md / mockup.html / TODO.md / 测试 -->

## 第一步：别给 AI 写需求，让它采访你

很多人用 AI 写大功能，第一反应是自己憋一份很长的需求文档。

问题是你写的都是你想到的，没想到的那部分，AI 会替你随手补上，而且补得很自信。采访这一步就是把顺序倒过来，让模型来挖你没想到的东西。

Thariq 自己用的采访提示词，他在另一条帖子里公开过，原文是这样的。

```text
read this @SPEC.md and interview me in detail using the AskUserQuestionTool about literally anything:
technical implementation, UI & UX, concerns, tradeoffs, etc. but make sure the questions are not obvious

be very in-depth and continue interviewing me continually until it's complete, then write the spec to the file
```

下面是我改的中文版，意思一样，交互模式下直接用。

```text
读一下 @SPEC.md，用 AskUserQuestion 工具详细采访我，什么都可以问：
技术实现、UI 和交互、边界情况、顾虑、取舍。
别问显而易见的问题，挑我可能没想到的难点问。
一直问到你觉得能写完整 spec 为止，然后把 spec 写回这个文件。
```

`AskUserQuestion` 是 `Claude Code` 内置的提问工具，会弹出单选、多选题让你点，不用打字。用 `Codex` 或者别的工具、没有这种弹题工具的话，直接用下面这个无头版的写法，一样能用。

但我这次是用 `claude -p` 无头跑的（非交互模式，方便记录耗时和费用），这个模式下它没法一问一答。我的办法是让它一次把问题全列出来，每题带推荐答案，我按编号回。

```text
读一下 SPEC.md，就里面的功能详细采访我：技术实现、UI 和交互、边界情况、顾虑、取舍，
什么都可以问，但别问显而易见的问题，挑我可能没想到的难点问。
现在是非交互模式，你没法一问一答，所以把你要问的全部问题一次性列出来：
按类别分组、编号，每题给 2-4 个可选答案并标出你推荐哪个。
先不要写代码，也不要写 spec。
```

喂给它的 `SPEC.md` 只有两行，「运营上传 `CSV` 批量导入新用户，单文件 `HTML` + 原生 `JS`，不接后端」。

61 秒，花了 0.32 美元，它列了 32 个问题。

![采访阶段列出的问题节选](https://s.poetries.top/uploads/2026/12/614da07bd92157c1.jpg)

这张是从它的原始输出里摘的几条，没改字。

好家伙，看到 B1 和 B3 的时候我是服气的。运营在中文 `Windows` 的 `Excel` 里另存 `CSV`，默认是 `GBK` 编码，直接按 `UTF-8` 读中文全是乱码；手机号 `13800138000` 被 `Excel` 改成 `1.38001E+10`。你要是也做过导入功能，这俩坑大概率踩过，以前都是上线后运营截图来骂才知道。

A2 那题更要命，密码怎么办。我那两行需求里压根没提，你品一下，真要上线，这玩意是要出安全事故的。

## 采访问出来的东西，比你想的多

我按编号回答，大部分照它的推荐来，几题按自己的情况改了。

```text
A1c A2b A3d A4a A5b
B1 选 b + c（自动识别 GBK，再给下拉框兜底）
B2 选 a：演示环境不能联网，必须零依赖，自己写解析器，但你列的那 5 种情况都要覆盖
C4 选 b + c：上限 2000 行 / 1MB，超出直接拒绝；提交分批
D3 选 b：每批 100 条，串行 + 进度条
E7 选 a；不做拖拽上传
F1 a + b，+86 放行；F2 认可；F3b
G1b G2b（用 URL 参数 ?mock=ok|partial|timeout）
```

（中间几行省略了，没写到的题它按推荐处理。）

然后让它把问题和答案整理成完整的 `SPEC.md`，并且必须带一节编号的验收清单。

```text
读 SPEC.md（最小版）、questions.md（你上一轮列的采访问题）、answers.md（我的回答，没写到的按你的推荐）。
把它们整理成完整的 SPEC.md，覆盖原文件。结构：目标与范围（含明确不做的）、字段与业务规则、
CSV 解析规则、校验规则、提交语义、页面流程与交互、安全、结果页、模拟接口、
验收清单（编号 AC-01 开始，每条可验证）、待定问题。只写 spec，不写代码。
```

238 秒，0.92 美元，两行需求变成了 516 行的 `spec`，53 条验收项（AC，Acceptance Criteria，每条都是一句能验证真假的话）。

验收清单是这一步最值钱的产出。

后面拆任务、写代码、做验收，全都对着这 53 条来。随手贴三条感受一下它有多具体。

```markdown
- **AC-04** 上传用中文 Windows Excel「另存为 CSV」得到的 GBK 文件，中文正常显示，页面显示「已按 GBK 解析」。
- **AC-25** 第 3 行和第 7 行的邮箱分别是 `A@corp.com` 和 `a@corp.com`，两行**都**标为错误，提示里互相指出对方的行号。
- **AC-36** 导入 250 条有效数据时，发出 3 批请求（100 / 100 / 50），一批返回后才发下一批；进度条按批次推进。
```

每条都能直接变成一个测试用例，这就是「写下来的完成标准」。

## 第二步：先出一个能点的 `HTML` 原型

`spec` 写得再细，也是文字。文字最大的问题是你读的时候会自动脑补。

所以第二步不写正式代码，先让它做一个能点的原型。

```text
读 flow/SPEC.md。先别写正式代码，做一个可以点的 HTML 原型 flow/mockup.html，用来确认核心流程和界面：
- 覆盖三步向导（上传 → 预览校验 → 导入中/结果）每一步的样子，顶部放一排按钮能直接跳到任意一步、
  切换「有错误 / 全部正确 / 部分失败」几种状态
- 数据全部写死假数据（10 行左右，包含已修正、警告、错误、文件内重复各至少一行），不实现解析和校验逻辑
- 单文件、内联 CSS、零依赖，桌面和 375px 手机宽度都能看
- 页面右上角写「原型 · 非正式实现」
做完列出你在画原型时发现 SPEC 里没说清、需要我拍板的地方（不超过 8 条）。
```

顶部那排「跳到任意一步、切换状态」的按钮一定要加。不加的话你想看结果页，得从上传开始一路点过去，看三次就烦了。

256 秒，1.27 美元，580 行。下面是我用无头 `Chrome` 截的预览校验页。

![原型第 2 步，预览校验](https://s.poetries.top/uploads/2026/12/8bf9692d35c63e6a.jpg)

科学计数法的手机号、文件内重复的邮箱、公式注入的姓名（以 `=` 开头的单元格，`Excel` 打开时会当公式执行），都标红了，按钮写着「导入 5 条有效数据（跳过 5 条）」。`spec` 里那些规则，第一次变成了眼睛能核对的东西。

更有意思的是最后那句「列出没说清的地方」。它又交回来 8 个问题，其中 7 个在 `spec` 阶段一个都没冒出来（剩下 1 个是我自己的指令前后矛盾，后面说）。

![原型第 3 步，部分失败的结果页](https://s.poetries.top/uploads/2026/12/d7ae7b0bb248419c.jpg)

看这张结果页就明白了。被跳过的 5 行（校验没过的）和真正导入失败的 2 行挤在同一张明细表里，运营根本分不清哪些是「我文件写错了」，哪些是「接口挂了可以重试」。

文字 `spec` 里这两类写得清清楚楚，我一开始也没觉得有问题，画出来才反应过来别扭。

另外几个也是同一类，比如只有不到 100 行时只发一批，进度条会从 0 直接跳到 100%，「取消导入」按钮也没意义。还有一条怪我自己，`spec` 写了「不做移动端」，我在原型提示词里又要求 375px 能看，它老老实实指出两条打架，没自己挑一个糊弄过去。

产品经理 Nathan Payne 写过一篇博客讲这件事，他有句话说得特别准。

> Pasting an annotated screenshot is asking the agent to do art criticism. Pasting an HTML file is asking it to do diffs.

贴一张标注截图，是让 `Agent` 做艺术评论；贴一个 `HTML` 文件，是让它做 `diff`。前端写页面，原型本来就是自己的主场，这一步对我们的收益比后端大得多。

Thariq 今年 5 月还写过一篇长文讲 `Claude Code` 团队为什么越来越多用 `HTML` 而不是 `markdown` 输出 `spec`、计划和原型，理由是 `HTML` 虽然更费 token，但人真的会去看、会去点，人能一直留在回路里。这次原型挖出 7 个新问题，算是给这个说法补了个实例。

## 第三步：拆任务，每一项都能单独验收

我把 8 个问题回答完，让它先改 `spec`，再拆任务。

```text
读 flow/SPEC.md 和 flow/mockup.html（原型已确认）。原型阶段你提的 8 个问题，我的回答：（略）
先把这些回答更新进 SPEC.md（改对应章节，并从待定问题里删掉）。
然后写 flow/TODO.md，把实现拆成可以一项一项交付的任务：
- 每项写清：做什么、改哪些文件 / 函数、对应哪些 AC 编号、怎么验证（能用 node 跑的纯函数写出验证命令）
- 先做没有 UI 的纯逻辑（解码、解析、表头匹配、清洗、校验、查重），再做 UI，最后做提交和结果页
- 每项控制在一个会话能做完、改动不超过 200 行
- 最后给一张 AC 覆盖表，确认 53 条 AC 每条都落到了某一项
只改 SPEC.md 和 TODO.md，不写实现代码。
```

这一步最慢，411 秒，1.98 美元，拆出 23 项。每一项长这样（原文摘录）。

```markdown
### T04 CSV 解析器

- **做什么**：实现 SPEC 3.3。
- **函数**：`Core.parseCsv(text)` → `{ records: [{ line, fields }] }` 或 `{ error: { line } }`
- **AC**：AC-08、09（行号部分）、10、11、12、13
- **测试要覆盖**：
  - 引号里的逗号
  - 引号里的换行：值保留 `\n`，下一条记录的 `line` 加 2
  - `\r\n` / `\n` / `\r` 三种换行，结果用 deepEqual 比较完全一样
  - 没闭合的引号返回开始的行号
- **验证**：`node --test app/test/parse.test.mjs`
- **预计**：约 140 行
```

拆任务的提示词里有两个约束我觉得最关键。

一是「先纯逻辑、后 UI」。纯函数能用 `node --test` 验，UI 只能靠眼睛和浏览器，越早把能自动验的部分做掉，后面越省心。

二是 AC 覆盖表。53 条每条必须落到某一项，漏了一眼就能看出来。Erik Bethke 写过一个从原型反推 `spec` 的流程，第一版只让 `Agent` 点页面读可见文字，事后估计只抓到大约 85%，数据模型和隐藏弹窗全漏了。覆盖表就是防这种漏。

![TODO 末尾的 AC 覆盖表](https://s.poetries.top/uploads/2026/12/75090d3bce98c721.jpg)

覆盖表每行写清哪项负责实现、哪项负责验收，标 node 的有自动测试，标浏览器的要人工点。

还有个容易忽略的点，每项任务只喂相关的 `spec` 章节。Addy Osmani 在《How to write a good spec for AI agents》里专门讲过，一次把整份大 `spec` 塞给 `Agent`，要求一多它的注意力就会顾此失彼，按任务切小、经常开新会话效果更好。516 行的 `spec` 拆成 23 项，正好是这个思路。

## 第四步：一个会话只做几项，做完就跑测试

这一步照官方说的，开新会话。上下文里只有 `spec`、原型和 `TODO`，没有前面几轮讨论的历史包袱。

```text
读 flow/SPEC.md、flow/TODO.md，原型在 flow/mockup.html 只作界面参考。
这是一个新会话，只做 TODO 里的 T01、T03、T04 三项，按顺序：每做完一项就跑这一项写的验证命令，
全过了再做下一项；没过就修，修两次还不过就停下来报告。
不做其它任务项。做完输出：每项改了哪些文件、验证命令和真实输出的最后几行、遇到的问题。
```

「修两次还不过就停下来报告」这句是从官方那条「纠正两次就 `/clear`」借过来的，别让它在一个坑里转十圈。

121 秒，0.88 美元，三项都做完，21 个测试全过。我自己又复跑了一遍。

![分步实现后复跑测试](https://s.poetries.top/uploads/2026/12/f79023ff570ca14e.jpg)

这里有个坑，注意下半截那个报错。`TODO` 里写的全量测试命令是 `node --test app/test/`，在 `Node 22` 上会把目录当成模块去加载，直接报找不到模块。这是实现会话自己发现、自己报告的，它没偷偷改 `TODO`，而是问我要不要改。

一块一块做的好处就在这。错在第 4 项就停在第 4 项，不会等 1000 行写完才发现地基歪了。

`T04` 产出的 `CSV` 解析器我贴出来，引号里的逗号、引号里的换行、`""` 转义、三种换行符、未闭合引号报行号都处理了，测试全过，做导入功能的可以直接拿走。

```js
function parseCsv(text) {
  var records = [];
  var fields = [];
  var field = '';
  var fieldStart = true;
  var inQuotes = false;
  var quoteLine = 0;
  var line = 1;
  var recLine = 1;
  var i = 0;
  var n = text.length;

  function endField() {
    fields.push(field);
    field = '';
    fieldStart = true;
  }
```

上面是状态和 `endField`，下面接着是 `endRecord`、`skipEol` 和主循环（两段拼在一起就是完整的函数）。

```js
  function endRecord() {
    endField();
    // 全是空字段的行跳过，但照样占行号，报错时才能和 Excel 对上
    if (fields.some(function (f) { return f !== ''; })) {
      records.push({ line: recLine, fields: fields });
    }
    fields = [];
  }

  // 吃掉 j 处的换行（\r\n 算一个），返回下一位置
  function skipEol(j) {
    return text[j] === '\r' && text[j + 1] === '\n' ? j + 2 : j + 1;
  }

  while (i < n) {
    var c = text[i];
    if (inQuotes) {
      if (c === '"') {
        if (text[i + 1] === '"') { field += '"'; i += 2; }
        else { inQuotes = false; i++; }
      } else if (c === '\r' || c === '\n') {
        field += '\n';
        line++;
        i = skipEol(i);
      } else {
        field += c;
        i++;
      }
      continue;
    }
    if (c === ',') {
      endField();
      i++;
    } else if (c === '\r' || c === '\n') {
      endRecord();
      i = skipEol(i);
      line++;
      recLine = line;
    } else if (c === '"' && fieldStart) {
      inQuotes = true;
      quoteLine = line;
      fieldStart = false;
      i++;
    } else {
      field += c;
      fieldStart = false;
      i++;
    }
  }

  if (inQuotes) return { error: { line: quoteLine } };
  if (fields.length || !fieldStart) endRecord();
  return { records: records };
}
```

想自己验证的话，把上面两段拼起来存成 `parse.mjs`，末尾加一行 `export { parseCsv };`，再建一个 `parse.test.mjs`，挑两条最容易出错的测，引号里的换行之后行号要跳 2，引号没闭合要报开始的行号。

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { parseCsv } from './parse.mjs';

test('引号里的换行：值保留 \\n，下一条记录的 line 加 2', () => {
  const r = parseCsv('h1,h2\nmulti,"第一行\n第二行"\nnext,v\n');
  assert.deepEqual(r.records, [
    { line: 1, fields: ['h1', 'h2'] },
    { line: 2, fields: ['multi', '第一行\n第二行'] },
    { line: 4, fields: ['next', 'v'] }
  ]);
});

test('引号没闭合时返回开始的行号', () => {
  assert.deepEqual(parseCsv('a,b\nx,"没闭合\ny,z\n'), { error: { line: 2 } });
});
```

`node --test parse.test.mjs` 跑一下，我这边这个自包含版本是 2 个用例全过。

行号这个细节，一句话直写的那版就栽在这。

## 一句话直写的那份，到底输在哪

回到开头那个 1086 行的版本。提示词就一句，「做一个后台管理系统里的批量导入用户页面，单文件，原生 `JS`，不接后端，提交时模拟接口」。265 秒，1.24 美元。

![一句话直写版的首页](https://s.poetries.top/uploads/2026/12/cf83cafe12def6c4.jpg)

说实话，第一眼挺唬人的。侧边栏、面包屑、步骤条、拖拽上传，比我那个原型像成品多了。

但你仔细看「导入说明」那五行字。

姓名和手机号必填、邮箱选填、角色可以填管理员、最多 5000 行 2MB、已注册的跳过。每一行都是一个产品决定，没有一个是我拍的板。

我开了个新会话，让它拿 `spec` 第 10 节的 53 条逐条读源码核对，98 秒、0.82 美元。

![按 spec 验收一句话直写版](https://s.poetries.top/uploads/2026/12/78ce8fa499245c8f.jpg)

满足 12 条，部分满足 25 条，不满足 16 条。

先别急着下结论，这里得说句公道话。这个版本从来没见过我的 `spec`，上限是 2MB 还是 1MB 这种差异，不能算它写错，是它替我选了。真正有业务后果的是另外几条，没有用户名字段、没有初始密码和凭据下载、角色逐行填还允许填管理员、导入时不拦公式注入、自带自动重试和我要的语义冲突。

而且它也不是全错。科学计数法的提示、邮箱转小写再查重，这些它自己就想到了，比不少人手写的还周到。

问题不在模型写不出来，在于没人告诉它你要什么，它就按「看起来合理」的默认值全填上了。

**一次成型最大的风险不是代码烂，是它替你做了几十个决定，而你直到验收才知道。**

还要交代一句，这只是一次对照，单模型，验收是新会话读源码判断，不是在浏览器里逐条点。数字当参考，别当结论。后面 T05 到 T23 我还没跑完，整个功能做完之后 53 条能过多少，这次没验到，不敢替它打包票。

## 第五步：什么时候该推倒重来

五步里最难的是最后一步，大部分人舍不得扔。

我把官方文档、Thariq 的说法和这次实测的体感合在一起，整理了一张判断表。

| 信号 | 怎么做 |
|---|---|
| 同一个问题纠正了两次还不对 | `/clear`，把学到的东西写进一条新提示词重来（官方原话） |
| 原型阶段改了核心流程（步骤顺序、数据怎么流） | 回第 1 步更新 `spec`，重拆 `TODO`，别在旧任务上打补丁 |
| 实现中发现 `spec` 里有条规则根本做不到 | 停下来改 `spec` 和 AC，再继续 |
| 已经做完的任务项里，超过三分之一要返工 | 扔掉代码，留下 `spec`、原型和踩坑记录，从第 3 步重新拆 |
| 只是样式、文案、单个边界条件不对 | 不用重来，正常迭代 |

推倒重来不是从零开始。`spec`、原型、踩过的坑都留着，扔掉的只是代码，而代码恰恰是现在最便宜的东西。

Thariq 在回复里还补了一句，`spec` 会过时，他一般不建议提交进仓库。我的读法是 `spec` 是这一轮的施工图，功能做完、代码和测试才是长期的真相。

## 账算下来，值不值

把这次的耗时和费用放一起看。

![两条路的耗时和费用对比](https://s.poetries.top/uploads/2026/12/bfed4596150be746.jpg)

五步法到动手写正式代码之前，采访、`spec`、原型、拆任务合计大约 16 分钟、4.49 美元，再加上实现 T01、T03、T04 那一轮的 121 秒、0.88 美元。剩下 20 项我没跑，整套做完总共要花多少，这次给不出数。

一句话直写 265 秒、1.24 美元，便宜是真便宜。但 53 条里只有 12 条对得上，没对上的 41 条要分开看，大部分是它替你选了默认值，你认了就行；真正要返工的是没有用户名、没有初始密码、允许填管理员、不拦公式注入、重试语义冲突这几条，而且每一条都不是改个配置的事。

所以要我选，判断标准就一条，看需求里有没有「不可逆」和「多状态」。

| 场景 | 建议 |
|---|---|
| 改个样式、加个字段、修个 `bug` | 直接说，五步是杀鸡用牛刀 |
| 探索期，自己也不知道要什么 | 学 ThePrimeagen，先做个能用的东西边用边改 |
| 多角色、多状态、有部分成功 / 失败 / 重试 | 至少做第 1 步采访 + 验收清单 |
| 涉及建账号、扣钱、删数据这类不可逆操作 | 五步走全，原型那步别省 |
| 要交给别人或者交给夜里跑的 `Agent` | 五步走全，`spec` 和 AC 就是交接文档 |

反方的做法我也认同一半。StrideUX 有篇文章主张先做原型、客户试过再写 `spec`，像建筑的竣工图。他们碰到的最大问题是「没人拍板的地方，`Agent` 会编一个看起来像决定的东西」。这跟我这次在一句话直写版上看到的是同一件事，只是他们的解法是把这些写成待定问题，要求 `Agent` 去问而不是去编。

殊途同归，核心都是别让 AI 替你做产品决定。

## 这几个坑我替你踩过了

坑一，`claude -p` 下没有一问一答。现象是采访提示词在无头模式里不会弹题。原因是 `AskUserQuestion` 要交互界面。解法就是上面那段「一次列全、编号、带推荐」的写法，代价是少了「根据你上一题的回答追问」。交互模式下应该会更好，不过这次为了记录耗时我没在交互模式里重跑，这条是推断。

坑二，原型会话说自己没验证过。原因是我只给了 `Read Write Edit` 三个工具。

![原型会话交回来时的原话](https://s.poetries.top/uploads/2026/12/b8dabdb0b6e50010.jpg)

这张是它的原话，没在浏览器里看过就老实说没看过。解法是要么放开无头浏览器的权限，要么自己截图核对，我是自己用无头 `Chrome` 截的。

坑三，`TODO` 里的测试命令跑不通。`node --test app/test/` 在 `Node 22` 报找不到模块，改成 `node --test 'app/test/*.test.mjs'`。小坑，但如果是一口气写完，这种错会埋在一堆输出里没人看见。

坑四，原型被当成正式实现。原型里的假数据和写死的状态很像真的，所以提示词里要求右上角写「原型 · 非正式实现」，拆任务时也明确说原型「只作界面参考」。

## 最后

五步法听起来像老派软件工程，需求评审、原型评审、任务拆解、迭代、复盘，一个不少。

区别在于以前这套流程按天算，这次从两行需求到拆好任务是 16 分钟。

以前我们省掉前面几步，是因为时间都花在写代码上了。现在最贵的反而是你没说清楚的那些决定。

**AI 能一口气写完，不代表你该让它一口气写完。先让它问清楚、画出来，再动手。**

## 参考

- [Thariq · Agent 五步法原帖](https://x.com/trq212/status/2132202069406994826)
- [Thariq · 采访提示词原帖](https://x.com/trq212/status/2005315279455142243)
- [Digital Today · 转述 Business Insider 报道（Thariq 离开 Anthropic 加入 OpenAI）](https://www.digitaltoday.co.kr/en/view/140305/openai-developer-five-step-approach-to-using-ai-agents-for-complex-projects)
- [ThePrimeagen · 反方回复](https://x.com/ThePrimeagen/status/2132227433277349985)
- [Claude Code 官方 · Best practices](https://code.claude.com/docs/en/best-practices)
- [Thariq · Using Claude Code: The Unreasonable Effectiveness of HTML](https://x.com/trq212/status/2052809885763747935)
- [Nathan Payne · The HTML Mock-up Is the Spec](https://nathanpayne.com/blog/html-mockups-as-spec/)
- [Erik Bethke · Building a Prototype-to-Spec Pipeline with Claude Code and Playwright](https://erikbethke.com/blog/post/27d4904d-b491-40ba-9bca-055c62b443af)
- [StrideUX · Spec-driven development with Claude Code: write the spec last](https://strideux.io/journal/spec-driven-development)
- [Addy Osmani · How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
