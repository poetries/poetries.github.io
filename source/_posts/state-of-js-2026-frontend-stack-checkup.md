---
title: 2026 前端技术栈体检表！Vite 登顶后，哪些该换、哪些别动
description: State of JS 2026 里 Vite 首次超过 Webpack，Claude Code 成了最常用的 AI 编程工具。这篇把榜单翻成一张对照表，附一段让 Claude Code 扫仓库的体检提示词，并在 vue-element-admin 等三个开源后台模板上跑过。
date: 2026-12-27 14:18:29
tags:
  - Vite
  - Webpack
  - Claude Code
  - 前端工程化
  - State of JS
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/state-of-js-2026-frontend-stack-checkup](https://feinterview.poetries.top/blog/state-of-js-2026-frontend-stack-checkup)

`Webpack` 在 `State of JS` 调查里长期排第一，今年没了。

12 月 15 日公布的 2026 版结果里，用过 `Vite` 的人占 88.5%，用过 `Webpack` 的占 87.2%。官方的说法是，十多年来第一次，`Webpack` 不再是用得最多的构建工具。

你要是还在维护 `Webpack` 项目，看到这条消息多半会心里一紧，明年是不是得排个迁移？

先说结论，**别因为一张榜单就去排迁移，先查查自己项目里有没有更急的。**

我拿三个大家都眼熟的开源后台模板试了一遍。9 万 Star 的 `vue-element-admin` 查下来，最该先换的是一个叫 `xlsx` 的包，排在 `Webpack` 前面。

下面先给对照表，再给一段能直接粘给 `Claude Code` 的体检提示词。

## 只差 1.3 个百分点，差距在口碑上

![State of JS 2026 官方图表，用过 Vite 的占 88.5%，用过 webpack 的占 87.2%，webpack 有 39% 的人用过并给了负面评价](https://s.poetries.top/uploads/2026/12/e4839706d4e655f6.jpg)

这里有个坑要注意，图里的使用率问的是「用过没有」，不是「现在项目里跑的是什么」。你三年前写过一个 `Webpack` 项目，也算在那 87.2% 里。

所以它说明不了「大家都已经搬走了」。

真正拉开的是口碑。在用过、而且明确表了态的人里，`Vite` 的满意度是 97%，`Webpack` 只有 21%。另外还有 37% 的人用过 `Webpack` 但态度中立，我拿图上的数反推了一下，这部分没算进满意度。

![官方满意度分级图，Rolldown 100%、Vite 97% 在最上面一档，Next.js 49%、webpack 21% 在最下面一档](https://s.poetries.top/uploads/2026/12/1d6c62e355738647.jpg)

再看样本。今年 2627 人作答，上一届是 13002 人，少了大约八成。填了国家的 2136 人里，中国开发者只有 35 个。

官方自己在说明页里也写了，这只是一部分开发者的快照，各个框架还可以号召自己的用户来填。

拿它看方向没问题，拿它当迁移理由就有点单薄了。

## 体检表：对号入座，看看该不该动

我把榜单和各家官方说明对着看了一遍，整理成下面这张表。结论只有三种，「不用动」「可以试」「该排期」。

先解释一个词，表里的「元框架」指 `Next.js`、`Nuxt` 这种，在 `React`、`Vue` 外面再包一层，把路由、服务端渲染都管起来的框架。

| 你现在的情况 | 结论 | 依据 |
|---|---|---|
| 构建用 `Vite` | 不用动 | 正常跟版本就行 |
| 构建被 `Umi`、`Next.js` 包了一层 | 不用动 | 底层由框架定，跟框架一起升 |
| `Webpack 5`，构建不慢 | 不用动 | 12 月 17 日刚发 5.114，还在认真维护 |
| `Webpack 5`，嫌慢，自定义 `loader` 和插件 0-1 个 | 可以试 `Vite` | 开分支跑一次，失败能退 |
| `Webpack 5`，嫌慢，自定义 5 个以上 | 可以试 `Rspack` | 接口兼容，配置大多能沿用 |
| `Vue CLI` 或 `Create React App` 老项目 | 该排期 | 官方都不再推荐新项目用，后台类项目优先看 `Vite` |
| 编辑器 | 不用动 | `Zed` 升到第 2、`Cursor` 掉到第 5，但 `VS Code` 还有 77% 的人在用，按个人习惯来 |
| 后台系统，没用元框架 | 不用动 | 没有服务端渲染需求就别加 |
| `Next.js` 跑得好好的，安全补丁跟得上 | 不用动 | 满意度 49% 是别人的感受 |
| 仓库里没有给 AI 看的说明文件，或者内容过时了 | 可以试 | 加或改一个 `AGENTS.md`，不好用就退回 |
| `Vue 2` | 该排期 | 2023 年底停止维护，先修高危依赖，再评估升 `Vue 3` |
| 从 `npm` 装的 `xlsx`，会解析用户上传的文件 | 该排期，最优先 | 有公开高危漏洞，`npm` 上没有修复版 |

有几条容易有争议，展开说说。

先说 `Webpack 5`，真不用急。5.114 这版把默认的压缩工具换掉了，官方用一个 2 万组件的生成项目测，整包从 48.64 秒降到 22.16 秒。只要你没自己配过压缩插件，升个小版本就能用上，比搬家便宜多了。不过这说的是打包，要是嫌本地启动慢，换压缩工具帮不上多少，再往下看。

嫌慢也不一定要去 `Vite`。`Yelp` 今年 5 月写过一篇迁移复盘，他们的 `Webpack` 配置攒了很多年，换 `Vite` 等于重写，最后选了用 `Rust` 重写、接口兼容 `Webpack` 的 `Rspack`，集成构建平均少了 52% 的时间。

顺着上面聊，工程师 Nazar Boyko 给过一条更粗的线，我觉得挺好用。自定义的 `loader` 和插件只有零到一个，搬 `Vite` 大概一下午；有五个以上关键的，走 `Rspack`。`loader` 你可以理解成 `Webpack` 处理各类文件的小零件，零件越多越难搬。

中间那两到四个的，我的判断是先开分支试一天 `Vite`，卡住了再看 `Rspack`。

<!-- 插图位 一张判断流程图。起点「构建慢吗」→ 不慢 = 不用动；慢 → 「自定义 loader / 插件几个」→ 0-1 个 = 试 Vite；2-4 个 = 开分支先试 Vite；5 个以上 = 试 Rspack；旁支「Vue CLI / Create React App」= 该排期 -->

`Vue CLI` 和 `Create React App` 判「该排期」，会有人不服气，毕竟官方说的是「维护模式」，没说完全停更。我还是把它们放进排期，因为官方已经让新项目改用别的方案了，越拖，能帮你踩坑的人越少。先写进明年计划就行，不用下个月就搬。

## 把体检交给 Claude Code

表是通用的，你的项目具体落在哪一行，得翻代码才知道。这活正好交给 AI。

榜单上 `Claude Code` 是用得最多的 AI 编程工具，2306 个人里有 1371 个经常用，占 59%，`Codex` 是 18%。这道题是多选，问的是「经常用」，比「用过」扎实一些。

![官方 AI 编程工具图表，Claude Code 59% 排第一，GitHub Copilot 32%，OpenAI Codex 18%，Cursor 15%](https://s.poetries.top/uploads/2026/12/9cc52ac537e087b4.jpg)

我一开始猜，直接把榜单丢给它问「我该升级什么」，它八成会顺着榜单劝你换 `Vite`。于是先这么问了一轮，三个仓库各跑一次。

只猜对三分之一。

![直接拿榜单提问时三个仓库各自的第一句回答，两个说榜单不构成升级理由，vue-element-admin 那份建议先修安全和 CI 再换 Vite](https://s.poetries.top/uploads/2026/12/9ed695998bc6d0e3.jpg)

两个仓库直接回答，这份榜单不构成升级理由。`vue-element-admin` 那份确实劝了换 `Vite`，但排在修安全问题后面。

比我想的清醒。

不过直接问也有麻烦。它给的是一长串建议，`vue-element-admin` 那份光「现在就做」就有 6 条，三个仓库的格式也各不相同，没法拿去跟团队对。所以我把判断规则写死，让它只填一张表。

第一版提示词只查榜单上那四类，结果把 `Vue 2` 停止维护和 `xlsx` 的漏洞全漏了，反倒是随口问的那版查了出来。它还说 `ant-design-pro` 没有 `AGENTS.md`（给 AI 编程工具看的项目说明），我去看了一眼，有，只是个指向 `CLAUDE.md` 的软链接，类似快捷方式。

补上这两个洞之后，就是下面这版。

```text
你是这个前端仓库的技术负责人，帮我做一次年终技术栈体检。只读，不改任何文件，不装依赖。

查五项：构建工具、编辑器配置、元框架、AI 工具配置、框架本身和高危依赖。每一项按这个顺序来：

1. 先找证据，写出文件名和行号。看 package.json、锁文件、构建配置、CI、.vscode、CLAUDE.md、AGENTS.md（软链接也算有）。构建工具如果被 Umi、Next、Vue CLI 这类框架包了一层，要查到底层真正在跑的是谁。
2. 数搬家成本：自定义 loader 和插件有几个，构建工具专有写法（require.context、process.env、import.meta.glob 等）有几处。
3. 给结论，只能三选一：不用动 / 可以试 / 该排期。

判断规则：
- 「榜单上别人用得多」不能当作该排期的理由。
- 该排期：至少命中一条。上游已停止维护；当前 Node LTS 跑不起来；有已知安全漏洞没人修；团队真的在抱怨构建慢。
- 可以试：上游还在维护，搬家成本低，能单独开分支验证，失败能退回。
- 不用动：跑得好好的，或者搬家成本明显大于收益。
- 仓库里看不出来的，写「看不出来，要问人」，不许猜。
- 维护状态、漏洞编号这类靠记忆说的，后面标「待核实」，并给出我该去哪里查。

输出一张表，一共五行：项目 | 现在用的 | 证据（文件:行号，最多 3 处） | 搬家成本（一句话） | 结论 | 一句话理由
表后面只写三行：最该先做的一件事、这周就能验证它的最小动作、你最没把握的一条判断。
```

用法是在项目根目录打开终端，敲 `claude` 进去，把上面这段粘进去。没装过的话，官网有各系统的一行安装命令，需要 `Claude` 订阅或者 API 账号。手上是 `Codex`、`Cursor` 的也可以粘进去试，不过我只在 `Claude Code` 上跑过。

想更稳一点，把它存成 `checkup.md`，用下面这条命令跑，只放行读文件，改文件、跑命令、联网都关掉。这是 `macOS` 和 `Linux` 的写法，`Windows` 上建议在 `Git Bash` 里跑。

```bash
claude -p "$(cat checkup.md)" \
  --allowedTools "Read,Grep,Glob" \
  --disallowedTools "Bash,Edit,Write,WebFetch,WebSearch" < /dev/null
```

我用的是 `Claude Code 2.1.352`，三个仓库各跑一次，每个三四分钟，折算 API 费用在 0.46 到 0.95 美元之间。

## 9 万 Star 的老模板，查出来是这样

`vue-element-admin` 应该不用介绍，不少后台项目都是从它改出来的。最后一次提交停在 2024 年 10 月。

![体检提示词在 vue-element-admin 上的输出（节选三列），构建工具和框架依赖两项判了该排期，其余三项不用动或可以试](https://s.poetries.top/uploads/2026/12/b3217149ea058b3f.jpg)

五项里有两项「该排期」。

构建工具这项意料之中。它用的是 `Vue CLI 4.4.4`，底下跑 `Webpack 4`，而 `Vue CLI` 官网首页就挂着维护模式的提示，让新项目改用基于 `Vite` 的 `create-vue`。

六年前就有人在它的仓库里问过换 `Vite` 的事，到现在还开着。

![vue-element-admin 仓库 2020 年 12 月 25 日的 issue「采用Vite替代Webpack」，至今仍是 Open 状态](https://s.poetries.top/uploads/2026/12/3726af02ac61aabd.png)

另一项才是我没想到的，`xlsx`。

很多后台的「导入 Excel」都靠它，这个模板也是，用户选什么文件它就解析什么文件。它有两个公开的高危漏洞，一个是原型污染（恶意文件能改掉 JS 对象的默认行为），一个是能把页面卡死的正则问题。

那升级一下不就行了？

不行。我去漏洞库查了 `npm` 上的最新版 0.18.5，两个漏洞都还在，`npm` 上压根没有修复版本。

![OSV 漏洞库查询结果，npm 最新版 xlsx 0.18.5 仍命中 CVE-2023-30533 和 CVE-2024-22363，npm 上没有修复版本](https://s.poetries.top/uploads/2026/12/5a11ca1669d4932e.png)

原因在 `SheetJS` 的官方文档里写着，`npm` 上的包早就不更新了，新版本要从他们自己的地址装，先卸旧的再装新的。

```bash
npm rm --save xlsx
npm i --save https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz
```

装完还有一步。这个模板里写的是 `import XLSX from 'xlsx'`，官方文档给的写法是 `import * as XLSX from 'xlsx'`，得跟着改，再手动测一次导入和导出。这个替换我没在模板里实际跑过，你开个分支试。

所以你就算天天跑 `npm update`，这个洞也补不上。现在就可以去装过依赖的项目里跑一句 `npm ls xlsx`（用 `pnpm` 的换成 `pnpm why xlsx`），版本低于 0.20.2、又要解析用户文件的，先换它。

只用来导出表格的可以往后放，漏洞公告里写了，原型污染那条不影响纯导出。正则那条公告没细说，有空还是一起换掉。

体检报告最后三行，给的也是这件事。

![体检输出的最后三行，最该先做的是换 xlsx，并承认构建工具该排期这条它最没把握](https://s.poetries.top/uploads/2026/12/5a6905f5044c9494.jpg)

我挺喜欢第三行。它承认「停止维护」是凭记忆说的，也没试过新版 `Node` 能不能构建。

坦率讲，这块我也没验证。三个仓库我都只做了静态检查，没有装依赖跑构建。网上常说 `Webpack 4` 在新 `Node` 上必报错，其实 4.47.0 已经补了 `Node 18` 以上的支持，你的项目到底行不行，得自己跑一次构建才算数。

## 另外两个仓库，也各有一件小事

`ant-design-pro` 的构建工具判了不用动。底层跑的是蚂蚁自己的 `utoopack`，仓库文档说它基于 `Turbopack`。自己翻锁文件很容易认错，因为 `Webpack` 和 `Vite` 也被 `Umi` 顺带装了进来。

有意思的是它的 `CLAUDE.md`，里面写着测试用 `Jest`，实际早换成了 `Vitest`。

![ant-design-pro 的体检输出，构建工具底层是 utoopack 判不用动，CLAUDE.md 把 Vitest 写成 Jest 判可以试](https://s.poetries.top/uploads/2026/12/3e5e2c2761744b5e.jpg)

这种错大概率你也遇到过。人看到会自动忽略，AI 很可能照着写，给你生成一份 `Jest` 语法的测试。改起来只要一行。

前面随口问的那轮，它还提醒这个仓库 `Node 22` 快到期了。我查了官方计划，停止维护是 2027 年 4 月 30 日，不算火烧眉毛，记进明年一季度就行。

`vue-vben-admin` 已经在 `Vite 8` 上，构建、编辑器、元框架三项都不用动。被点名的是 `secure-ls` 这个包，它依赖的 `crypto-js` 已经标了停止维护，好在全仓库只有一个源码文件在用。

![vue-vben-admin 锁文件里 crypto-js 4.2.0 的弃用说明，以及 secure-ls 只在 packages/stores 里被引用](https://s.poetries.top/uploads/2026/12/df3f0e8e5c616671.jpg)

三份报告放一起看，没有一份把「换成 `Vite`」排在最该先做的位置。

## 它也会数错，这几处要自己核

拿到报告别直接转给老板，有几处我建议过一遍手。

先是数量。同一个仓库里引用 `@umijs/max` 的文件，两版提示词各跑一次，一次数出 43 个，一次 38 个，我自己搜是 43 个。看个量级可以，别当精确数字报。

再是标了「待核实」的。漏洞编号可以直接去 `osv.dev` 查，也可以用这条命令，把包名和版本换成你自己的。

```bash
curl -s https://api.osv.dev/v1/query \
  -d '{"version":"0.18.5","package":{"name":"xlsx","ecosystem":"npm"}}' \
  | grep -o 'CVE-[0-9]*-[0-9]*' | sort -u
```

还有标了「要问人」的。构建慢不慢、线上有没有老浏览器用户，代码里看不出来。这几条恰好最影响结论，花十分钟问一圈同事比让 AI 猜靠谱。

最后一点容易忘，报告里没提漏洞，不等于真没有。它断着网，全凭记忆，新漏洞它不知道，所以再跑一次 `npm audit` 才放心。跑之前项目里得有锁文件，平时用国内镜像源的，后面加上 `--registry=https://registry.npmjs.org`。

<!-- 插图位 手绘知识卡。左边「AI 能查的」，文件行号、loader 数量、依赖版本；右边「得你来定的」，构建慢不慢、漏洞编号核实、要不要排期 -->

## 自报 75% 的代码由 AI 写，选型还是你的活

榜单里还有一个数字，比 `Vite` 登顶更让我愣了一下。

大家自报的 AI 代码占比，中位数从去年的 25% 涨到了今年的 75%。

![官方 AI 代码占比图表，2325 人作答，中位数 75%，其中 330 人自报全部代码由 AI 生成](https://s.poetries.top/uploads/2026/12/0dc6e217b6e93e99.jpg)

这是大家自己估的，两届填问卷的人也差了不少，看个趋势就好。同一份调查里，大家给「AI 对心理状态的影响」打的分，中位数是 38%，50% 才算中性，略偏负面。

调查的作者 Sacha Greif 在结语里说，他不确定明年还会不会办。他问了一句，当开发者越来越多地让 AI 来选库，再问大家用什么库，还有什么意义？

我的看法是，选什么可以听 AI 的建议，要不要动得你来拍板。它能在三四分钟里翻完一个仓库，但它不知道你们组明年有几个人、哪个页面不能出事。

**榜单告诉你别人喜欢什么，体检告诉你自己欠了什么。先还欠的，再追喜欢的。**

元旦前抽十分钟，把那段提示词在你手上最老的项目里跑一次，再敲一句 `npm ls xlsx`。查出什么意外的，评论区说说。

## 参考

- [State of JavaScript 2026 · Libraries](https://2026.stateofjs.com/en-US/libraries/)
- [State of JavaScript 2026 · Build Tools](https://2026.stateofjs.com/en-US/libraries/build-tools/)
- [State of JavaScript 2026 · AI](https://2026.stateofjs.com/en-US/ai-usage/)
- [State of JavaScript 2026 · Other Tools](https://2026.stateofjs.com/en-US/other-tools/)
- [State of JavaScript 2026 · Demographics](https://2026.stateofjs.com/en-US/demographics/)
- [State of JavaScript 2026 · About](https://2026.stateofjs.com/en-US/about/)
- [State of JavaScript 2026 · Conclusion](https://2026.stateofjs.com/en-US/conclusion/)
- [State of JavaScript 2025 · About](https://2025.stateofjs.com/en-US/about/)
- [webpack 5.114 发布说明](https://webpack.js.org/blog/2026-12-17-webpack-5-114)
- [webpack 4.47.0 Release](https://github.com/webpack/webpack/releases/tag/v4.47.0)
- [Yelp · Migrating from Webpack to Rspack](https://engineeringblog.yelp.com/2026/05/optimizing-our-build-times-by-migrating-from-webpack-to-rspack.html)
- [Nazar Boyko · Webpack Is Not Dead, But It Is No Longer The Default Choice](https://www.nazarboyko.com/articles/webpack-is-not-dead-but-no-longer-the-default-choice)
- [Vue CLI 官网](https://cli.vuejs.org/)
- [React 官方博客 · Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [Vue 2 End of Life](https://v2.vuejs.org/eol/)
- [Claude Code 快速开始](https://code.claude.com/docs/en/quickstart)
- [SheetJS 安装文档](https://docs.sheetjs.com/docs/getting-started/installation/frameworks)
- [CVE-2023-30533](https://osv.dev/vulnerability/GHSA-4r6h-8v6p-xvw6)、[CVE-2024-22363](https://osv.dev/vulnerability/GHSA-5pgg-2g8v-p4x9)
- [vue-element-admin issue #3563](https://github.com/PanJiaChen/vue-element-admin/issues/3563)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
