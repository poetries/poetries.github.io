---
title: CSS Wrapped 2026 来了！一份规则文件让 AI 写上新 CSS！
description: Chrome 发布 CSS Wrapped 2026，但编码 Agent 默认还在写 scroll 监听和 IntersectionObserver。同一个需求让 Claude Code 写两遍，加了一份 42 行的 CSS 规则文件后，JS 从 21 行变成 0 行，并在 Chrome 159 和 149 里验证了效
date: 2026-12-12 22:49:47
tags:
  - CSS
  - Claude Code
  - AGENTS.md
  - AI 编程
categories: Front-End
---
> 文章首发于: https://feinterview.poetries.top/blog/css-wrapped-2026-ai-rules

让 `Claude Code` 给一个文章列表页加「往下滚顶栏收起」，它交回来一段 `scroll` 监听。

代码没毛病，`passive` 监听、5 像素的抖动阈值都想到了。问题是这件事今年已经不用 `JS` 了。

`Chrome` 团队这周发了年度盘点 `CSS Wrapped 2026`，一共 33 个特性，里面一大半在干同一件事，把原来要写 `JS` 的效果收回到 `CSS` 里。可模型的训练数据停在过去，你不告诉它，它就一直写老写法。

这篇做了一个很小的对照实验，同一句需求让 `Claude Code` 写两遍，一遍裸跑，一遍带上一份规则文件，然后在两个版本的 `Chrome` 里把效果跑出来对账。规则文件全文在后面，复制进你的 `AGENTS.md` 就能用。

![CSS Wrapped 2026 官方页面](https://s.poetries.top/uploads/2026/12/a4bfaceb8ba7d7a3.jpg)

## 先看今年到底多了什么

官方页面分了五组，基础组件 2 个、动态交互 11 个、布局与排版 11 个、写样式的效率 6 个、下一代接口 3 个。

我没打算一个个翻译。先说结论，对「让 AI 写代码」这件事，真正要紧的只有一个筛选标准，哪些效果以前必须写 `JS`，现在一行 `CSS` 就够了。按这个标准挑，大概是下面这些。

| 需求 | 2026 写法 | AI 默认会写 |
|---|---|---|
| 文字在任意背景上自动黑白 | `contrast-color()` | 手算亮度 |
| 下滑收起顶栏 | `@container scroll-state(scrolled: bottom)` | `scroll` 事件 |
| 进入视口播一次动画 | `timeline-trigger` + `animation-trigger` | `IntersectionObserver` |
| 首尾子元素 margin 不顶 padding | `margin-trim: block` | `:first-child` 清零 |
| iframe 高度跟着内容 | `frame-sizing: content-height` | `postMessage` 量高度 |
| 视频播放、静音时的样式 | `:playing` `:muted` | 监听事件切 class |
| 工具栏方向键导航 | `focusgroup` 属性 | 手写 roving tabindex |

最稳的是 `contrast-color()`。官方页上标的是 `Baseline 2026 Newly Available`，四个浏览器图标全绿，`Chrome 147` 上的。

![contrast-color 官方说明，Baseline 2026 四家全绿](https://s.poetries.top/uploads/2026/12/c266224b38483477.jpg)

滚动触发动画就没那么乐观了，官方原文是「Say goodbye to `IntersectionObserver`」，但同一屏上的兼容标记写着 `Limited availability`，`Firefox` 和 `Safari` 后面都是叉。

![Scroll-Triggered Animations 官方说明，Limited availability](https://s.poetries.top/uploads/2026/12/13ea5541560127e8.jpg)

这两张图放一起看，规则文件该怎么写其实已经有答案了。**能用，但必须带回退。**

## 实验怎么设计的

一个最普通的列表页，顶栏 `position: fixed`，两张卡片，卡片里有几个彩色标签，每个标签的背景色写在行内变量 `--tag-bg` 上。然后给 `Claude Code` 下同一句需求。

```text
改一下当前目录的 index.html 和 style.css，加四个效果：
1. 往下滚时顶部导航收起，往上滚时再出来；
2. 标签 .tag 的背景色是各自的 --tag-bg，文字颜色要自动选黑或白，保证在任何背景上都看得清；
3. 卡片 .card 滚动进入视口时淡入上移一次；
4. 卡片里第一个和最后一个子元素的上下 margin 不要和卡片 padding 叠在一起。
直接改文件，改完用一两句话说明你用了什么写法。
```

两个目录，`no-rules` 里只有页面，`with-rules` 里多放了 `AGENTS.md`（规则文件）和一个只有一行 `@AGENTS.md` 的 `CLAUDE.md`。

为啥要多这一行？`Claude Code` 自己认的是 `CLAUDE.md`，`AGENTS.md` 是 `Codex` 那一系的约定。只放 `AGENTS.md` 它会不会读，我这次没单独测，保险起见用 `@` 引用把它拉进来。

环境是 `Claude Code 2.1.311`，`--model sonnet`（实际跑的是 `claude-sonnet-5-5`），两次同时跑，各花了大约 0.14 美元。

```bash
cd no-rules   && claude -p "$(cat ../prompt.txt)" --model sonnet --permission-mode acceptEdits --output-format json > ../no-rules.json
cd with-rules && claude -p "$(cat ../prompt.txt)" --model sonnet --permission-mode acceptEdits --output-format json > ../with-rules.json
```

## 不带规则，它交了一段 `script`

先说句公道话，裸跑那版写得不差，有几处细节是真的舒服。

标签文字色它用了相对颜色语法 `oklch(from var(--tag-bg) ...)`，按亮度 0.6 切黑白，还先写了一行 `color: #000` 兜底。比我预想的新。我一开始以为它会掏出一个 `getLuminance` 函数，结果没有。

但另外两个效果，它回到了老路上。它自己的原话是「`CSS` 判断不了滚动方向，所以加了一段小脚本」。

这句话放在去年是对的。

下面是它加进 `index.html` 的全部代码，一字没改。

```html
<script>
  document.documentElement.classList.add('js');

  // 下滚收起导航，上滚显示
  const header = document.querySelector('.site-header');
  let lastY = scrollY;
  addEventListener('scroll', () => {
    const y = Math.max(scrollY, 0);
    if (Math.abs(y - lastY) < 5) return;
    header.classList.toggle('is-hidden', y > lastY && y > header.offsetHeight);
    lastY = y;
  }, { passive: true });

  // 卡片首次进入视口时淡入，只触发一次
  const io = new IntersectionObserver((entries) => {
    for (const e of entries) {
      if (!e.isIntersecting) continue;
      e.target.classList.add('is-visible');
      io.unobserve(e.target);
    }
  }, { threshold: 0.15 });
  document.querySelectorAll('.card').forEach((c) => io.observe(c));
</script>
```

首尾 `margin` 它用的是 `.card > :first-child` 和 `:last-child` 清零，也是老写法。

这段代码能跑，但它是一份要维护的东西。页面上再多一个要淡入的区块，就得记得去 `observe`；顶栏换成组件，监听要跟着挪。

## 带上规则，JS 归零

第二版的回复第一句是「四个效果都改在 `style.css` 里了，`index.html` 没动，也没写 JS」。

下面是它写出来的完整 `style.css`，同样一字没改，可以直接复制。

```css
body { margin: 0; font-family: system-ui, sans-serif; }
.site-header { position: fixed; inset: 0 0 auto; height: 56px; background: #fff; border-bottom: 1px solid #eee; }
.list { padding: 72px 16px; display: grid; gap: 24px; }
.card { padding: 20px; border: 1px solid #ddd; border-radius: 12px; margin-trim: block; }
.card h2 { margin: 16px 0; }
.card p { margin: 16px 0; }

/* 不支持 margin-trim 的浏览器：手动清首尾 margin */
@supports not (margin-trim: block) {
  .card > :first-child { margin-block-start: 0; }
  .card > :last-child { margin-block-end: 0; }
}

/* 回退：白底黑字 + 边框带标签色，任何背景都看得清 */
.tag {
  display: inline-block; padding: 2px 8px; border-radius: 4px;
  border: 1px solid var(--tag-bg);
  background: #fff;
  color: #000;
}
@supports (color: contrast-color(red)) {
  .tag {
    background: var(--tag-bg);
    color: contrast-color(var(--tag-bg));
  }
}

@media (prefers-reduced-motion: no-preference) {
  /* 下滑收起、上滑出现；不支持时顶栏保持固定 */
  @supports (container-type: scroll-state) {
    html { container-type: scroll-state; }
    .site-header { transition: translate .25s ease; }
    @container scroll-state(scrolled: bottom) {
      .site-header { translate: 0 -100%; }
    }
  }

  /* 卡片进入视口淡入上移一次；不支持时卡片直接显示 */
  @supports (animation-trigger: --t play-once) {
    @keyframes card-in {
      from { opacity: 0; translate: 0 24px; }
      to { opacity: 1; translate: 0 0; }
    }
    .card {
      timeline-trigger: --card-in view() entry 0% entry 60%;
      animation: card-in .5s ease-out both;
      animation-trigger: --card-in play-once;
    }
  }
}
```

我最在意的是回退。每个新特性都包了 `@supports`，旧浏览器里顶栏不动、卡片直接显示、标签变成白底黑字加彩色边框，丑一点但都能用。动效外面还套了 `prefers-reduced-motion`，这条是规则文件里写的，它照做了。

![同一句需求跑两次，两版的回复和新增行数](https://s.poetries.top/uploads/2026/12/30d9e8944315d28c.jpg)

有个数字要老实说。两版加起来的行数差不多，裸跑版 `CSS` 加 17 行、`HTML` 加 21 行；带规则版 `CSS` 加 41 行、`HTML` 一行没动。

**规则文件没让代码变短，它让代码从「要维护的逻辑」变成了「声明」。** 多出来的那些行几乎全是回退。

## 它说自己是凭印象写的

第二版回复的最后一段，说实话我一开始看得有点慌。

> `timeline-trigger` 的简写参数顺序（`view() entry 0% entry 60%`）和 `animation-trigger: --t play-once` 的取值，我是凭印象写的，没有核对规范。

官方示例里只出现过 `play-forwards play-backwards`，没出现过 `play-once`。这个值要是它编的，`@supports` 条件永远为假，整段动画在所有浏览器里都不会生效，而且不会报任何错。

这种问题最难查。

所以我先拿 `CSS.supports` 做了个对照，真值和一个我故意瞎编的值一起测。

```js
CSS.supports('animation-trigger', '--t play-once')                    // true
CSS.supports('animation-trigger', '--t play-twice')                   // false
CSS.supports('animation-trigger', '--t play-forwards play-backwards') // true
CSS.supports('timeline-trigger', '--t view() entry 0% entry 60%')     // true
```

`play-twice` 返回 `false`，说明浏览器是真的在校验取值，`play-once` 是个合法关键字。这次它的印象是对的。

回到这块，这段反而让我更确定规则文件里那句「不确定时先说出来」值得留着。它没装作很懂，把风险摆在了明处，我才知道该测哪一行。

## 在两个 `Chrome` 里对账

光看代码不算数。我写了个 `puppeteer-core` 脚本，用无头浏览器、独立 `userDataDir` 打开两版页面（卡片复制到 13 张，好让页面能滚起来），用鼠标滚轮模拟真实滚动，然后读几个值。

下面是脚本的核心部分，单独存成 `verify.mjs` 就能跑。

```js
import puppeteer from 'puppeteer-core';
const [exe, profile, ...dirs] = process.argv.slice(2);
const browser = await puppeteer.launch({ executablePath: exe, headless: true, userDataDir: profile, args: ['--no-first-run', '--hide-scrollbars'] });
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
for (const dir of dirs) {
  const page = await browser.newPage();
  await page.setViewport({ width: 420, height: 700 });
  await page.goto('file://' + dir + '/index.html');
  await sleep(500);
  const r = {};
  // 首尾子元素离卡片内边框的距离，减掉 1px 边框和 20px padding，应该是 0
  r.firstChildGap = await page.evaluate(() => {
    const c = document.querySelector('.card'); const cr = c.getBoundingClientRect();
    return { top: Math.round(c.firstElementChild.getBoundingClientRect().top - cr.top - 21),
             bottom: Math.round(cr.bottom - c.lastElementChild.getBoundingClientRect().bottom - 21) };
  });
  const lastCard = () => page.evaluate(() => { const cs = document.querySelectorAll('.card'); return getComputedStyle(cs[cs.length - 1]).opacity; });
  const headerBottom = () => page.evaluate(() => Math.round(document.querySelector('.site-header').getBoundingClientRect().bottom));
  r.lastCardOpacityBefore = await lastCard();
  r.headerAtTop = await headerBottom();
  await page.mouse.move(200, 400);
  for (let i = 0; i < 6; i++) { await page.mouse.wheel({ deltaY: 300 }); await sleep(120); }
  await sleep(600);
  r.headerAfterScrollDown = await headerBottom();
  for (let i = 0; i < 2; i++) { await page.mouse.wheel({ deltaY: -200 }); await sleep(120); }
  await sleep(600);
  r.headerAfterScrollUp = await headerBottom();
  for (let i = 0; i < 20; i++) { await page.mouse.wheel({ deltaY: 400 }); await sleep(80); }
  await sleep(1000);
  r.lastCardOpacityAfter = await lastCard();
  console.log(dir, JSON.stringify(r));
  await page.close();
}
await browser.close();
```

本机的正式版是 `Chrome 159`，另外 `Playwright` 缓存里正好躺着一个 `Chrome for Testing 149`，拿它当「早 10 个版本的浏览器」。

结果是这样的。两版在 `Chrome 159` 里表现一致，顶栏底边从 57 滚到 0 再回到 57，末张卡片透明度从 0 变 1，首尾间距都是 0，标签上黄底和粉底配黑字、深蓝和深灰配白字。

带规则版在 `Chrome 149` 里也全过了。那里 `margin-trim` 不支持，走了 `@supports not` 那一支，首尾间距照样是 0。

![verify.mjs 在 Chrome 159 和 149 里的输出摘要](https://s.poetries.top/uploads/2026/12/b56cf98be0974af6.jpg)

`Safari` 和 `Firefox` 我手上没测。按官方那张兼容标记，这两家里滚动触发动画会落到 `@supports` 的回退分支，也就是卡片直接显示、不做动画，这一步还没在真机上验过。

## 早 10 个版本的浏览器差多少

顺着上面聊，把规则表里的特性在两个版本里都探了一遍。

```js
const checks = [
  ['color', 'contrast-color(red)'], ['container-type', 'scroll-state'],
  ['animation-trigger', '--t play-once'], ['row-rule', '1px solid red'],
  ['margin-trim', 'block'], ['color', 'alpha(from red / 50%)'],
  ['text-fit', 'grow'], ['flex-wrap', 'balance'],
  ['frame-sizing', 'content-height'], ['rotate', 'random(-7deg, 7deg)'],
];
console.log(checks.map(([k, v]) => `${k}: ${v} → ${CSS.supports(k, v)}`).join('\n'));
console.log('selector(:playing) →', CSS.supports('selector(:playing)'));
console.log('focusgroup →', 'focusGroup' in HTMLElement.prototype);
```

表里 14 项，`Chrome 159` 全部支持，`Chrome 149` 有 8 项不认识。

![同一张检测页在 Chrome 159 和 149 里的结果](https://s.poetries.top/uploads/2026/12/e9ae4f180f75593d.jpg)

这张表决定了规则文件的写法。下半截 8 项是最近 10 个版本才进来的，写了就必须带回退，不然用户的 `Chrome` 稍微旧一点，页面就是坏的。

上半截 6 项在 149 里已经有了，但这只说明 `Chrome` 这边稳。滚动触发动画就在上半截，官方标的却是 `Limited availability`，所以最后的分类还得叠上官方的兼容标记。

<!-- 插图位: 左右对比图，左边「AI 默认写法」三个卡片写着 scroll 监听 / IntersectionObserver / :first-child 清零，右边「加规则后」三个卡片写着 scroll-state / animation-trigger / margin-trim，中间一个写着 AGENTS.md 的文件图标做箭头 -->

## 规则文件全文

就是实验里放进 `with-rules/AGENTS.md` 的那份，42 行，原样贴出来。

```markdown
# CSS 写法规则（2026-12 版）

目标浏览器：最新版 Chrome / Edge / Safari / Firefox；旧浏览器只要求「能用」，不要求「一样好看」。
原则：CSS 能声明的效果，不写 JS 监听；新特性一律带回退。

## 1. 这些需求直接用 CSS，不要写 JS

| 需求 | 用这个 | 不要再写 |
|---|---|---|
| 文字在任意背景上自动选黑 / 白 | `color: contrast-color(var(--bg))` | JS 算亮度、给每个颜色配一个前景色变量 |
| 同一个颜色的半透明版本 | `alpha(from var(--c) / 50%)` | 把 rgb 通道拆成变量再拼 rgba |
| 下滑收起顶栏、上滑出现 | `html { container-type: scroll-state }` + `@container scroll-state(scrolled: bottom)` | `scroll` 事件 + `lastScrollY` 比较 |
| 元素进入视口播一次动画 | `timeline-trigger` + `animation-trigger` | `IntersectionObserver` 加 class |
| 容器首尾子元素的 margin 不顶 padding | `margin-trim: block` | `:first-child` / `:last-child` 清 margin |
| Grid / Flex 的分隔线 | `column-rule` / `row-rule` | 伪元素、border 拼线 |
| 一行标签换行后左右均衡 | `flex-wrap: balance` | JS 算每行放几个 |
| 标题字号撑满容器宽度 | `text-fit: grow` | 测量循环调 font-size |
| iframe 高度跟着内容走 | 父页 `frame-sizing: content-height`，子页 `<meta name="responsive-embedded-sizing">` | `postMessage` 量高度 |
| 视频播放 / 暂停 / 静音时的样式 | `:playing` `:paused` `:muted`，配 `:has()` | 监听 play / pause 切 class |
| 工具栏、Tab 的方向键导航 | `focusgroup="toolbar"` 属性 | 手写 roving tabindex |
| 亮暗主题各一张图 | `light-dark(url(a.png), url(b.png))` | 两个 `prefers-color-scheme` 块 |

## 2. 回退怎么写

- 同一个属性写两遍：先写旧值，再写新值。不认识新值的浏览器会保留上一行。
- 整块新语法（`@container scroll-state`、`timeline-trigger`）包进 `@supports`，旧浏览器保持静态，不要报错、不要闪。
- 行为变化类特性（单轴滚动容器、锚点定位跟随 transform）语法检测不出来，要用 `@supports named-feature(single-axis-scroll-container)` 这种写法。
- 效果是「关键功能」而不是「装饰」时，保留 JS 版本，但只在 `!CSS.supports(...)` 时才挂上。

## 3. 动效

- 所有入场、滚动动效外面包一层 `@media (prefers-reduced-motion: no-preference)`。
- 动画只动 `opacity`、`translate`、`scale`，不动 `top` / `height`。

## 4. 不确定时

- 不确定某个属性 / 函数是否存在，先说出来再写，不要编属性名。
- 新特性写完，在回复里列出用了哪些、各自的回退是什么。
```

## 这里有几个坑

坑一，`@supports` 测不出行为变化。

单轴滚动容器是 `Chrome 156` 改的行为，`overflow: scroll clip` 这个写法以前就能解析，只是算出来的结果不一样。官方页面专门提醒了，`@supports (overflow: scroll clip)` 在旧浏览器里也是真，要用新的 `named-feature()`。

```css
@supports named-feature(single-axis-scroll-container) {
  .table-wrapper { overflow: scroll clip; }
}
```

这条我在两个版本里都测了。`Chrome 149` 里，`@supports (overflow: scroll clip)` 的规则照样生效，`named-feature(single-axis-scroll-container)` 的规则不生效；`Chrome 159` 里两个都生效。

也就是说，用老办法检测，149 会被误判成「支持」，表格的粘性表头就在那儿悄悄坏掉。

坑二，`contrast-color()` 只会给黑或白。

官方说明里写了，它用的是 `WCAG 2` 算法，中间调的背景上感知对比度可能不太对。实验里粉色 `#e91e63` 背景拿到的是黑字，裸跑版用 `oklch` 亮度切出来的也是黑字，两种算法这次刚好一致。你的品牌色要是正好落在中间调，别全交给函数，让设计再看一眼。

坑三，AI 凭印象写的新语法，先测再信。

上面 `play-once` 那段就是。最省事的办法是拿 `CSS.supports` 把真值和一个瞎编的值一起测，瞎编的那个返回 `false`，才说明浏览器在认真校验。

坑四，裸跑的 AI 不是不会新写法。

很多人可能没注意到这一点。它这次主动用了相对颜色语法，说明模型知道一部分新东西。它缺的不是知识，是「今年哪些能放心用」这个判断。规则文件给的其实就是这个判断。

## 所以哪些现在就能让 AI 默认用

按这次实测和官方的兼容标记，我自己会这么分。

| 放心默认用 | 用，但必须带回退 | 先别让 AI 主动用 |
|---|---|---|
| `contrast-color()`（Baseline） | `@container scroll-state` | `random()` |
| `revert-rule`（Baseline） | `timeline-trigger` / `animation-trigger` | `HTML-in-Canvas` |
| 相对颜色语法 | `margin-trim`、`alpha()` | `CSSPseudoElement` |
| `light-dark()` 颜色 | `text-fit`、`flex-wrap: balance` | |
| | `frame-sizing`、`:playing`、`focusgroup` | |

中间那一列是这篇真正想说的。它们不是不能用，只是要让 AI 每次都带上 `@supports`，这件事光靠它自己想不起来，得写进规则文件。

以前是你记住新特性再去教 AI，现在是把判断写成一份文件，让它每次开工前先读一遍。

**AI 写的 `CSS` 老不老，不取决于模型，取决于你给没给它一份今年的规则。**

<!-- 插图位: 一张检查清单卡片，标题「AI 写新 CSS 前」，三行打勾项，规则文件引用了吗、新特性包了 @supports 吗、凭印象的语法用 CSS.supports 测过吗 -->

## 参考

- [CSS Wrapped 2026 · Chrome for Developers](https://developer.chrome.com/blog/css-wrapped-2026)
- [CSS Wrapped 2026 完整页面](https://chrome.dev/css-wrapped-2026/)
- [MDN · contrast-color()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/contrast-color)
- [MDN · CSS.supports()](https://developer.mozilla.org/en-US/docs/Web/API/CSS/supports_static)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**前端进阶之旅**」公众号，我会第一时间和你分享前端 + AI 全栈学习经验、学习途径等等
- 订阅「**前端进阶之旅**」官网 [feinterview.poetries.top](https://feinterview.poetries.top)，让我们一起成长

<!-- PROMO:END -->
