---
title: 1.3 万 Stars！把设计师的动效手艺装进 Claude Code，附 A/B 实测
description: DesignCode 作者 Meng To 开源了 310 个 Agent Skills。从零装上其中 3 个动效 Skill，同一个落地页需求让 Claude Code 装和不装各跑一遍，对比代码和效果；再用一个 Skill 把离屏动画从 10 个降到 0，最后讲 Firefox 159 之后哪些滚动动画直接用 CS
date: 2026-12-23 12:55:05
tags:
  - Claude Code
  - Agent Skills
  - GSAP
  - 滚动动画
  - AI 编程
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/mengto-motion-skills](https://feinterview.poetries.top/blog/mengto-motion-skills)

让 AI 写落地页，页面一般不丑，问题出在动起来以后。

每个区块都是淡入加上移，每张卡片 hover 都往上飘一点。Anthropic 自己在 `frontend-design` 这个 Skill 里就写了，这种「每节淡入上移、每张卡片都有 hover」的默认动效，一看就是 AI 做的。

这周 GitHub Trending 上有个仓库在解决这件事。DesignCode 的作者 Meng To 把他做落地页、游戏、短片时用到的交互手法，整理成了 310 个 `SKILL.md`，Claude Code、Codex、Cursor 都能直接用，现在 1.3 万 Stars。

我挑了其中 3 个动效相关的装进 Claude Code，拿同一句需求让它装和不装各写一遍落地页，把代码、对照动图、耗时和花费都摆出来。中间装不上、Skill 自己带 bug 这些坑也都记下来了，照着做能少走一段弯路。

## 它是什么：一个装「手艺说明书」的仓库

![MengTo/Skills 仓库首页，1.3 万 Stars、1.4k forks、MIT 协议](https://s.poetries.top/uploads/2026/12/8ef1eb14fee418dc.jpg)

Skill 就是一个文件夹，里面一份 `SKILL.md` 写着「这类活该怎么干」，有的还附带示例代码和脚本。你可以把它理解成交给新同事的一份操作手册。Claude Code 这类编程 Agent 启动时只读每份手册的标题和一句简介，碰到对口的任务才翻开全文。

Simon Willison 专门算过这笔账。token 可以理解成模型读字的计量单位，读得越多越慢越贵。一个 Skill 平时只占几十个 token。对比一下，MCP（让 AI 连接外部工具的另一种插件方式）里 GitHub 官方那个，一接上就要占掉几万 token。所以装几个 Skill 不用心疼。

<!-- 插图位，Skill 怎么被用上的流程图，启动时只加载名字和描述 → 你的需求命中描述 → Agent 调用 Skill 读全文 → 按里面的做法写代码 -->

Meng To 是 DesignCode 的创始人，教人用 AI 做 App 和游戏。他 7 月 7 日在 X 上发开源帖时只有 75 个 Skill，到现在涨到了 310 个。我用 GitHub API 数了一下分类。

| 分类 | 数量 | 里面有什么 |
|---|---|---|
| web-design | 117 | 滚动动画、GSAP、文字揭示、水墨效果 |
| game-development | 52 | 像素游戏、Boss 战、程序化地牢 |
| 3d | 51 | Three.js 场景、粒子、滚动镜头 |
| codex | 20 | 动画性能优化、截图转提示词 |
| 其他 8 类 | 70 | 插画、视频剪辑、工作流等 |

对前端最有用的是 `web-design` 那 117 个，光名字里带 scroll、gsap、reveal 的动效类就有二十多个。

## 第一步：装上，先绕开一个超时

先确认两样东西。一是装好了 Claude Code 并且能正常登录使用；二是 Node.js 版本够新。装 Skill 用的是 Vercel Labs 出的 `skills` 命令行，我用的 1.12.2 版要求 Node 22.20 以上，`node -v` 看一眼就行。

`skills` 不用单独安装，用 `npx` 临时拉下来跑。我一开始也没多想，直接装远程仓库。

```bash
npx skills add MengTo/Skills \
  --skill animation-on-scroll --skill gsap --skill optimize-web-animations \
  --agent claude-code -y
```

三个参数的意思，`--skill` 指定装哪几个（不写会让你从近 300 个里勾），`--agent claude-code` 表示装到 Claude Code 认的目录，`-y` 跳过确认提示。

等了 5 分钟，报错了。

![直接装远程仓库超时，改成先克隆再装本地路径，2 秒装好](https://s.poetries.top/uploads/2026/12/6129831c2ac0457b.jpg)

原因是这个仓库太大。GitHub 显示仓库体积约 139MB，只拉最新一版（这叫浅克隆，不下载历史提交）下来也有 352M，大头是演示用的 GIF 和视频。`skills` 默认只给下载 300 秒，超时就放弃。

报错信息里给了两个解法，我用的是第二个，先手动克隆，再从本地路径装。下面把仓库放在用户目录的 `skills-src` 里，截图里我是放在当前目录，路径换成你自己的就行。Windows 用 PowerShell 的话，把命令写成一行，路径换成完整路径。

```bash
# 1. 只拉最新一版，不要历史
git clone --depth 1 https://github.com/MengTo/Skills.git ~/skills-src

# 2. 进你的项目目录，从本地路径装需要的那几个
cd your-project
npx skills add ~/skills-src \
  --skill animation-on-scroll --skill gsap --skill optimize-web-animations \
  --agent claude-code -y
```

网络好的话也可以用第一个解法，把超时调到 10 分钟，`SKILLS_CLONE_TIMEOUT_MS=600000 npx skills add MengTo/Skills ...`。

装完会在项目里多出 `.claude/skills/` 目录，三个 Skill 各一个文件夹。不加 `-g` 就只对当前项目生效，我建议先这样装，用顺手了再考虑全局。

装的时候日志里还有一行，很多人可能没注意，扫到 296 个 Skill，另外 14 个 `SKILL.md` 因为描述里的冒号写法不合 YAML 规范，被跳过了。你要的那个恰好在这 14 个里，就会装不上，后面坑那一节会讲怎么处理。

## 310 个只挑 3 个，为什么是这 3 个

全装没必要。Skill 越多，Agent 选错的概率越大，而且大部分是游戏和 3D，写业务页面用不上。

我挑的是写落地页最常碰到的三件事。

| Skill | 管什么 | 里面最有用的一句 |
|---|---|---|
| `animation-on-scroll` | 元素滚进视口时出现 | IntersectionObserver 加关键帧，默认只播一次 |
| `gsap` | 进场编排、滚动绑定 | 用 timeline 串动画，图片加载完要 `ScrollTrigger.refresh()` |
| `optimize-web-animations` | 动画性能 | 先测量再改，目标是屏幕外还在跑的动画数为 0 |

![gsap 这个 Skill 的原文，常用 API、常见坑和三段现成配方](https://s.poetries.top/uploads/2026/12/6c620e532d5e1ccf.jpg)

点开 `gsap` 那份看一眼就明白它的价值，没有讲原理，全是「这样写会卡，改成那样」这种经验。比如动 `top`、`left` 会卡，要改成动 `transform`；React 里不清理 ScrollTrigger 会泄漏。这些正是 AI 平时容易漏的。

## 装好以后怎么用

平时用不需要任何特殊命令，照常打开 Claude Code 就行。

```bash
cd your-project   # 就是刚才装 Skill 的那个目录
claude
```

进去以后有两种用法。

一种是直接说需求，比如「首页 hero 加一个进场动画，往下滚时三张卡片依次出现」。Claude Code 会对照每个 Skill 的简介，觉得对口就自己调用。

另一种是点名。输入 `/` 会弹出命令列表，装好的 Skill 就在里面，`/gsap`、`/optimize-web-animations` 这样直接调用，后面跟上你的需求。想确保用上某个 Skill，点名最稳。

下面这组对比就是用的第一种，看它会不会自己选。

## 实测：同一句需求，装和不装各跑一遍

我在 `/tmp` 下建了两个空项目，A 不装 Skill，B 装上面三个。给的需求一字不差。

```text
帮我做一个单文件落地页 index.html：产品是一个叫「Lumen」的 AI 笔记应用。
页面要有：顶部导航、hero（大标题 + 副标题 + 两个按钮 + 一张产品界面示意）、
3 个功能卡片、一行数据展示、价格区（3 档）、页脚。
动效要求：hero 有进场动画，往下滚的时候各区块依次出现，
数据数字滚动到视口时有计数动画。要有设计感，别做成千篇一律的模板。
只写 index.html 一个文件，可以用 CDN，不要问我问题，直接做完。
```

为了留下完整日志，我没在对话界面里敲，而是用 `claude -p` 跑的，`-p` 就是把需求一次交给它、做完自动退出，不用盯着。你平时用不着这条命令，看个意思就行。

这里有个坑。我电脑上全局装过 `frontend-design` 这类 Skill，不屏蔽的话 A 组也会用上，对比就不干净了。`--setting-sources project` 表示只加载项目里的配置，我跑之前先确认过，加了它以后，可用 Skill 列表里只剩内置的和项目里装的。

```bash
# 需求存在 prompt.txt 里；后面三个参数分别是：输出详细日志、自动同意改文件、只允许读写文件和调用 Skill
claude -p "$(cat prompt.txt)" --setting-sources project \
  --output-format stream-json --verbose \
  --permission-mode acceptEdits --allowedTools "Write Edit Read Skill Glob Grep"
```

![B 组日志，第一轮就调用了 gsap 这个 Skill；A 组没装，调用 0 次](https://s.poetries.top/uploads/2026/12/62cb4d95d2c90841.jpg)

B 组读完需求，第一件事就是调用 `gsap` 这个 Skill。另外两个装了但没被选中，这个后面再说。

直接看效果。我用无头浏览器把两个页面同时打开、用同样的速度往下滚，录下来拼成了一张左右对照的动图，左边 A 组，右边 B 组。开头停住的那一下，是两组进场放完时的首屏。

![左 A 右 B，同时打开、同速滚动，前 4 秒是进场，之后往下滚](https://s.poetries.top/uploads/2026/12/e496f66a0a89b6f9.jpg)

光看停住的那一帧，说实话看不出谁更好。模型是 Opus 5.5，不装 Skill 也写出了有排版感的页面，没有紫色渐变那一套。

**差别在动起来以后。**

左边 A 组是一块一块淡入，区块滚到位置就出现。右边 B 组的标题从遮罩里一行行升起，产品图带着透视落下来，往下滚的时候产品图还会跟着轻轻缩小。

把两份代码拆开对比，区别就清楚了。

![两组的耗时、花费、行数和动效写法对比](https://s.poetries.top/uploads/2026/12/186c080583be34f3.jpg)

## 装了到底差在哪

我的判断是，**这个 Skill 改的不是「好不好看」，是「动效怎么写」。**

A 组走的是 AI 最熟的那条路。手写 IntersectionObserver 让区块出现，数字计数用 `requestAnimationFrame` 自己算。能用，但每个效果各管各的，进场动画全靠 CSS 的 `animation-delay` 一个个错开。

B 组按 Skill 里的套路换成了 GSAP，有三处是 A 组没有的。

- 进场是一条时间线。导航、标题、副标题、产品图、浮动标签一共 11 段，排在 GSAP 的一条时间线（timeline）上，每段可以指定「比上一段提前 0.2 秒开始」这样的位置，前后叠着播，节奏是一整段编排好的，不是 11 个各自倒计时的动画。Anthropic 的文章里也说，一段编排好的进场比到处撒效果更有质感。
- 有跟着滚动走的效果。产品图随着往下滚轻轻缩小，页脚大字跟着滚动浮上来。这种滚多少动多少、往回滚就倒着播的效果，GSAP 里叫 scrub，A 组一处都没有。
- 兜底写全了。图片加载完调用 `ScrollTrigger.refresh()`（ScrollTrigger 是 GSAP 管滚动触发的插件）重新算位置；GSAP 是从 CDN（公共的静态文件服务器）引进来的，万一没加载成功，或者用户在系统里开了「减少动态效果」，就直接显示最终状态。这几条都是 Skill 里「常见坑」那一节写过的。

耗时和花费我也记了，B 组 165 秒、$0.70，A 组 211 秒、$0.76。但这只是各跑一次，差几十秒、几美分算正常波动，别当成「装了更省钱」。

还有一个情况值得说，`animation-on-scroll` 装了但没被用上。Agent 选了 GSAP 方案以后，就不需要它的 IntersectionObserver 那一套了。想指定用哪个，直接在需求里点名，或者用 `/animation-on-scroll` 这种斜杠命令调用。

## 第二个用法：把看不见的动画停掉

A 组的页面还有个问题，滚动的时候看不出来。

它写了 12 个无限循环的 CSS 动画，Logo 跑马灯、背景呼吸光、光标闪烁、浮动标签上下飘。我写了个脚本滚到页面最底部去数，首屏那一堆早就在屏幕外看不见了（下面管这叫「离屏」），还有 10 个动画在跑，另外打字机效果的定时器也一直在改页面内容。

你要是也碰到过页面开久了风扇狂转，很多时候就是这个原因。

这正好是 `optimize-web-animations` 管的事。我把 A 组页面复制到装了 Skill 的目录里，用斜杠命令点名调用。

```bash
claude -p "/optimize-web-animations index.html 这个落地页滚到底部以后，\
上面的循环动画好像还在跑，帮我把看不见的动画停掉，滚回来要能恢复。只改 index.html。"
```

![优化前离屏还在跑 10 个动画，改完 26 行以后降到 0](https://s.poetries.top/uploads/2026/12/3aa928ce1f949a83.jpg)

它跑了 203 秒，先测一遍，再改代码，最后再测一遍。改动只有 26 行，思路其实就是三步。

```css
/* 看不见的时候暂停，看得见再恢复 */
.hero-light.is-offscreen,
.track.is-offscreen,
.float-tag.is-offscreen,
.plan.pro.is-offscreen::after { animation-play-state: paused !important; }
```

再加一个 IntersectionObserver，元素离开视口就挂上 `is-offscreen`，提前 50px 摘掉。打字机那种 JS 定时器 CSS 管不住，它单独处理了，看不见时不再安排下一次。

它自己报告的是 10 个降到 0，我没直接信，用自己的脚本又测了一遍，结果一样，控制台也没有报错。

你也可以自己验。打开页面，滚到最底下，在浏览器开发者工具的控制台里粘这一段，它数的是「无限循环、正在播放、但人在屏幕外」的动画。我在这个页面上跑，改之前输出 10，改之后输出 0。

```js
document.getAnimations().filter((a) => {
  const r = a.effect?.target?.getBoundingClientRect?.()
  return a.effect?.getTiming().iterations === Infinity &&
    a.playState === 'running' && r && (r.bottom < 0 || r.top > innerHeight)
}).length
```

它只数得到 CSS 动画，JS 定时器和 canvas 里的循环数不到，那部分要看 Performance 面板。

有个小插曲。这个 Skill 原本是给 Codex 写的，要求用 Codex 自带的浏览器去测量。Claude Code 里没有这个浏览器，它就自己在 `/tmp` 装了个 `playwright-core`，写了段脚本测。结果没受影响，但你要是在意 Agent 自己装依赖，可以在权限里把 `npm` 关掉。

## 有些动画，连 GSAP 都不用

Skill 帮 AI 把 GSAP 用对了，但不是所有滚动动画都值得上 GSAP。

10 月 27 日 Firefox 159 默认打开了 CSS 滚动驱动动画，Chrome、Safari 之前已经支持，现在主流浏览器全齐了。阅读进度条、元素滚进来时出现这种简单效果，一行 JS 都不用写。

```css
/* 顶部阅读进度条：进度绑在整页滚动上 */
.progress {
  position: fixed; inset: 0 0 auto 0; height: 4px; background: #e4572e;
  transform-origin: 0 50%;
  animation: grow linear both;
  animation-duration: 1ms;           /* Firefox 要求时长不能为 0，数值本身不起作用 */
  animation-timeline: scroll(root);  /* 必须写在 animation 简写之后 */
}
@keyframes grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }

/* 卡片滚进视口时出现：只动 transform 和 opacity */
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .card {
      animation: reveal linear both;
      animation-duration: 1ms;
      animation-timeline: view();
      animation-range: entry 0% entry 60%;
    }
  }
}
@keyframes reveal { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: none; } }
```

![纯 CSS 版本，顶部进度条走到一半，卡片随滚动出现，没有一行 JS](https://s.poetries.top/uploads/2026/12/e7a21de1bc0f2596.png)

这段只在 Chrome 里跑过。本机没装 Firefox，那边还没测，Firefox 的两个要求是照 MDN 和 InfoQ 的报道写的。

为什么值得换？Chrome 官方的案例里，印尼电商 Tokopedia 把商品页的 JS 滚动监听换成 CSS 滚动驱动动画，代码最多少了 80%，滚动时的平均 CPU 占用从 50% 降到了 2%。

![Chrome for Developers 案例，Tokopedia 的工程师说代码减少多达 80%，滚动时平均 CPU 从 50% 降到 2%](https://s.poetries.top/uploads/2026/12/a055036eb2f40c13.jpg)

所以给 AI 下需求时，我现在会先想一下用哪套。

| 想要的效果 | 用什么 | 怎么跟 AI 说 |
|---|---|---|
| 进度条、视差、滚进来出现 | CSS `animation-timeline` | 「用 CSS 滚动驱动动画，不要 JS，加 @supports 兜底」 |
| 进场要编排节奏、多个元素接力 | GSAP timeline | 「用 gsap skill，进场写成一条 timeline」 |
| 区块钉住、横向滚动、滚动讲故事 | GSAP ScrollTrigger | 「用 gsap skill 的 pin 和 scrub」 |
| 页面开久了卡、风扇转 | 优化 Skill | 「/optimize-web-animations 把离屏动画停掉」 |

注意一点，CSS 方案也不是写上就不卡。Bramus 在他的滚动动画课程里提醒过，动 `font-size` 或者 CSS 自定义属性，会让整段滚动动画退回主线程跑。主线程就是页面跑 JS、算布局的那条线，它一忙动画就掉帧。只动 `transform` 和 `opacity` 最稳。

## 坑和推荐配置

### 1. 仓库太大装不上

前面说过，先 `git clone --depth 1` 再装本地路径。

### 2. 有 14 个 Skill 会被跳过

原因是 `description` 里带冒号没加引号，YAML 解析失败。你要的那个刚好被跳过，可以打开它的 `SKILL.md`，把 `description:` 后面整句用双引号包起来再装。这一步我没实际改过，我要的三个都不在这 14 个里。装完用 `npx skills list` 看一眼，要的那个不在列表里，多半就是被跳过了。

### 3. 中文标题的逐词动画会失效

仓库的 issue #16 有人报告，`masked-reveal` 这个文字揭示效果按空格拆词，一整句中文标题会被当成一个词，逐词动画就没了。同一个 issue 还指出，CSS 里先写了 `transform`，GSAP 再去动同一个属性，标题会卡在半路一直不显示。修法是起始状态只在 JS 里设，中文拆字用浏览器自带的 `Intl.Segmenter`。

![issue #16，masked-reveal 的 CSS transform 和 GSAP 冲突，中文整句被当成一个词](https://s.poetries.top/uploads/2026/12/5ab7194d23043048.jpg)

### 4. `animation-on-scroll` 要克制着用

它默认的效果是淡入、上移加模糊，正好是开头说的那种 AI 味最重的写法，也没处理「减少动态效果」这个系统设置（macOS 在系统设置 → 辅助功能 → 显示里，有人开它是因为看多了动画会头晕）。要用的话，只给一两个关键区块，别全页都挂上。

### 5. 看一眼它引的 GSAP 版本

B 组生成的页面从 CDN 引了 GSAP 3.12.5，Skill 里并没有指定版本，是模型自己挑的，而 issue #16 里已经有人在用 3.15.1 了。上线前换成你项目里实际用的版本。

### 6. 装之前读一遍

`skills` 装完会提示「Skill 带着 Agent 的全部权限运行」。动效类的 Skill 基本只是说明文字，但仓库里也有带脚本的，装陌生 Skill 前花两分钟看看它让 Agent 干什么。

## 速查表

| 要做的事 | 命令 |
|---|---|
| 克隆仓库（只要最新版） | `git clone --depth 1 https://github.com/MengTo/Skills.git ~/skills-src` |
| 装到当前项目 | `npx skills add ~/skills-src --skill gsap --agent claude-code -y` |
| 网络好、直接装远程 | `SKILLS_CLONE_TIMEOUT_MS=600000 npx skills add MengTo/Skills --skill gsap --agent claude-code -y` |
| 看装了哪些 | `npx skills list` |
| 删掉不用的 | `npx skills remove gsap` |
| 指定用某个 Skill | 需求里点名，或 `/gsap`、`/optimize-web-animations` |
| 对比时屏蔽全局 Skill | `claude -p "..." --setting-sources project` |

310 个 Skill 看着多，真正写业务页面用得上的就那几个。要我选，就先装 `gsap` 和 `optimize-web-animations`，简单的滚动效果让 AI 直接写 CSS，复杂的编排再交给 GSAP。

用下来最大的感受是，装上它 AI 也不会突然变成设计师，它拿到的是设计师总结好的写法，补的是「怎么写才不出事」的经验。真正决定页面有没有设计感的，还是你在需求里说清楚哪里该动、哪里不该动。

## 参考

- [MengTo/Skills 仓库](https://github.com/MengTo/Skills)
- [gsap Skill](https://github.com/MengTo/Skills/blob/main/agent-skills/web-design/gsap/SKILL.md)
- [optimize-web-animations Skill](https://github.com/MengTo/Skills/blob/main/agent-skills/codex/optimize-web-animations/SKILL.md)
- [Meng To 开源帖（2026-07-07）](https://x.com/MengTo/status/2074511787073106194)
- [MengTo/Skills issue #16](https://github.com/MengTo/Skills/issues/16)
- [Anthropic：Improving frontend design through Skills](https://www.claude.com/blog/improving-frontend-design-through-skills)
- [Anthropic frontend-design SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)
- [Simon Willison：Claude Skills are awesome, maybe a bigger deal than MCP](https://simonwillison.net/2025/Oct/16/claude-skills/)
- [web.dev：New to the web platform in October](https://web.dev/blog/web-platform-10-2026)
- [MDN animation-timeline](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline)
- [Chrome for Developers：滚动驱动动画电商案例](https://developer.chrome.com/blog/css-ui-ecommerce-sda)
- [CSS-Tricks：Unleash the Power of Scroll-Driven Animations](https://css-tricks.com/unleash-the-power-of-scroll-driven-animations/)
- [InfoQ：Firefox 159 支持基于滚动的 CSS 动画](https://www.infoq.cn/article/jES50usyLpuSbfBqUD3D)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
