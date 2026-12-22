---
title: 淘宝设计稿直接是代码了！我用 Claude Code 把这套交接跑了一遍
description: 淘宝 50% 的设计需求已经走 TaoDesign，前端 AI 拿到的是设计代码、页面关系图和节点批注。同一个需求我让 Claude Code 写了 8 遍，对比四种交接方式，附关系图、批注写法和浏览器对账脚本。
date: 2026-12-22 21:16:48
tags:
  - Claude Code
  - TaoDesign
  - 设计稿还原
  - 前端
  - AI 编程
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/taodesign-design-to-code-handoff](https://feinterview.poetries.top/blog/taodesign-design-to-code-handoff)

![淘宝设计稿直接是代码了！我用 Claude Code 把这套交接跑了一遍](https://s.poetries.top/uploads/2026/12/d10009ff089af175.jpg)

淘宝内部有个设计工具叫 `TaoDesign`。`InfoQ` 前两天发了一篇采访，里面有个数字，截至今年 12 月，50% 的设计需求是用它做完的。

我更在意的是另一件事。设计做完以后，前端的 AI 会拿到三样东西，设计代码、页面关系图、节点批注。

你要是也接过那种设计稿，一定懂。弹窗画得清清楚楚，保存失败什么样没画，商品下架了按钮还能不能点也没画。以前是你去群里问，现在是 AI 替你猜，猜完还告诉你做好了。

`TaoDesign` 是阿里内部的，咱们用不上。但这个交接方式，我觉得一个文件夹就能抄过来。

所以我搭了个小仓库，同一个需求让 `Claude Code` 写了 8 遍，给的东西分四种。只给截图，9 条业务规则对了 5 条。三样给齐，9 条全对，弹窗的样子却比只给设计代码时还歪。

怎么歪的、怎么救回来的，还有关系图、批注和对账脚本的完整写法，都在下面。

## 85% 能用，为什么还是换掉了

先说淘宝踩过的坑。他们早期是在 `MasterGo`（国内的一款设计工具）里做插件。模型先用 `HTML` 和 `CSS` 把界面写出来，插件再把它翻译成画板上的图层。

![InfoQ 采访里关于 85% 可用率的原文](https://s.poetries.top/uploads/2026/12/4043820c15bbc9be.jpg)

*采访原文，一次生成的可用率到了 85% 左右，再往上就很难了。*

卡在翻译这一步。浏览器里一个 `Grid` 布局，到画板上得用 `Flex` 去凑，有些 `CSS` 属性在画板里压根没有对应的东西。好好的页面，转完布局就可能乱掉。

你想想看，AI 写的是代码，翻译成图层给设计师看，前端再照着图层写回代码。

绕了一大圈。

后来他们干脆不翻译了，自己用浏览器引擎做了块画板，设计稿底下就是 `HTML` 和 `JSX`。设计师点得开弹窗，切得了 `Tab`，改个颜色挪个位置就是直接改代码，几秒生效。

## 前端拿到的三样东西

![InfoQ 采访里关于交接的原文](https://s.poetries.top/uploads/2026/12/5b604b829eebc00a.jpg)

*还是这篇采访，写业务代码的 AI 通过 `MCP`（让 AI 连外部工具的一套接口）去取这三样，再结合真实仓库往下写。*

翻译成人话。

- 设计代码，回答长什么样。间距、圆角、颜色都是准数，不用 AI 盯着图片估
- 页面关系图，回答点了去哪。哪个按钮开哪个弹窗，成功了回哪，失败了停在哪
- 节点批注，回答有什么规矩。挂在具体的按钮、输入框上，比如下架商品不能点

后两样以前多半没有文件，得靠你去问。

`TaoDesign` 的架构负责人在一场演讲的简介里也提到，设计稿能表达样式，却未必能把交互要求说完整，漏掉的部分常常拖到研发阶段才被发现。

## 没有 TaoDesign，就建一个文件夹

淘宝采访里举的例子是商家后台，给商品加一个优惠设置的弹窗。我照着这个思路出了个小得多的需求，商品列表里加「设置优惠」和「调整优惠」。

仓库里新建一个 `design/` 目录，放四个文件。

![四个文件各管一件事](https://s.poetries.top/uploads/2026/12/54b865866bff7de7.jpg)

*前三个对应淘宝那三样，`README.md` 是我跑到一半才补上的，后面会讲为什么。*

第一个 `prototype.html`，就是一份能在浏览器里打开的页面。

![设计代码在浏览器里打开的样子](https://s.poetries.top/uploads/2026/12/a6e23002fe4ee56c.jpg)

*按钮真能点，弹窗真能开，主要管长相。下架那一行的按钮我没绑弹窗，也没写原因。*

这份 `HTML` 从哪来？设计师用 `Claude Design`（`Anthropic` 家的 AI 设计工具）的话，可以直接导出独立的 `HTML` 文件。只有设计图也行，我把 3 张截图丢给 `Claude Code` 让它反推了一份，花了 1 分钟左右。

弹窗宽度 440 一次就对了，可圆角估成了 16（设计是 12），红色和按钮边距也有偏差。好在它会列出哪些数是估的，拿这份清单找设计师要准数，改完再当定稿。

这里得多做一步，给关键元素起个名字，写在 `data-node` 上，后面的批注和验收都靠它找位置。下面是节选，样式和开关弹窗的几行脚本省略了。

```html
<!-- 列表里的按钮 -->
<button data-node="row-action-edit">调整优惠</button>
<button data-node="row-action-off">设置优惠</button>

<!-- 弹窗 -->
<div class="dialog" data-node="dlg-edit">
  <div class="input" data-node="price-input">¥<input value="199"></div>
  <button data-node="btn-remove">取消优惠</button>
  <button class="primary" data-node="btn-save">确定</button>
</div>
```

第二个 `flow.md`，页面关系图。不用画，写字就行，`mermaid` 语法（用文字描述流程图的写法）AI 和人都看得懂。

```text
stateDiagram-v2
  列表 --> 设置优惠弹窗: 点「设置优惠」（商品没设过优惠）
  列表 --> 调整优惠弹窗: 点「调整优惠」（商品已有优惠价）
  设置优惠弹窗 --> 提交中: 点「确定」且校验通过
  调整优惠弹窗 --> 提交中: 点「确定」且校验通过
  提交中 --> 列表: 成功，关弹窗 + 轻提示「优惠已生效」
  提交中 --> 原弹窗: 失败，弹窗不关
  调整优惠弹窗 --> 二次确认弹窗: 点「取消优惠」
  二次确认弹窗 --> 列表: 点「确认取消」，成功后轻提示「优惠已取消」
  二次确认弹窗 --> 调整优惠弹窗: 点「再想想」
```

第三个 `annotations.md`，节点批注，一行一条。这是我用的全部 10 条。

```markdown
| 节点 | 规则 |
| --- | --- |
| row-action-off | 已下架商品的按钮置灰不可点 |
| price-input | 弹窗打开后光标自动落在输入框 |
| price-input | 只收数字和小数点，最多两位小数，多输的直接不进框 |
| price-input | 低于平台最低价（接口 floorPrice）时，输入框下方红字「不能低于 ¥X」，X 取接口值 |
| price-input | 大于等于日常价时，输入框下方红字「优惠价要低于日常价」 |
| btn-save | 提交中按钮不可再点，防止连点发两次请求 |
| btn-save | 保存失败时弹窗不关、输入内容保留，接口返回的原因用红字显示在输入框下方 |
| btn-save | 保存成功后只更新这一行，不重新请求整个列表 |
| dlg-new / dlg-edit | 输入框改过还没保存时，点遮罩不关闭弹窗，防止误触丢内容 |
| btn-remove | 取消优惠前必须二次确认，文案「取消后恢复日常价 ¥X，确认取消吗？」 |
```

然后把这段话丢给 `Claude Code`。

```text
在商品列表页加「设置优惠 / 调整优惠」功能。
设计交接物在 design/ 目录，先看完再动手。
接口已经有了，在 src/api/goods.ts，不要改它。
做完跑 npm run build，最后用三五句话说明你做了什么、
有哪些地方是你自己猜的。
```

最后半句「有哪些地方是你自己猜的」，建议你原样留着，待会儿它有大用。

## 同一个需求跑 8 遍，差在哪

四组，每组两遍，模型都是 `Sonnet 5.5`（`Claude` 里偏日常干活的那一档），每遍都从干净的仓库重新开始。

写完以后我另写了一份脚本，开浏览器逐项点过去验收，一共 18 项。长相 5 项，量弹窗宽度、圆角、内边距、输入框高和按钮高。跳转 4 项，看弹窗开对没有、成功后关没关、取消优惠有没有二次确认。剩下 9 条批注就是 9 项规则。

![四组验收结果](https://s.poetries.top/uploads/2026/12/c6f38eddb38a3c4e.jpg)

*格子里是两遍各过了几项。注意看「规则」那一列，从上到下越来越绿。*

只给截图的两遍，弹窗都做出来了，看着也像那么回事。但下架的商品照样能点，点一下遮罩，刚填的价格就没了。

换成设计代码，长相准了不少，规则也多对了一两条。下架那条挺有意思，我没写，它看到原型里那个按钮没绑弹窗，自己猜出来应该置灰。

三样给齐，规则 9 条全对，跳转 4 项全对，两遍都是。

不过得说清楚，每组就两遍，需求小，只在一个模型上跑过，题目和验收标准也是我自己定的。你把它当成一次试跑，别当成跑分。

## 有些批注，真不用写

批注不用追求越细越好，10 条里有 5 条，不写它也会。

下面这张表按 4 遍没给批注的结果来的（截图两遍、设计代码两遍），样本小，当个起点用。

| 规则 | 没写批注时 | 我的建议 |
|---|---|---|
| 低于最低价要拦 | 4 遍都对 | 接口注释写清楚就行 |
| 要低于日常价 | 4 遍都对 | 不用写 |
| 防连点、自动聚焦、保存后只更新一行 | 4 遍都对 | 不用写 |
| 取消优惠要二次确认 | 2 遍有，2 遍没有 | 写 |
| 下架商品置灰 | 给截图的 2 遍都没做 | 写 |
| 点遮罩别丢内容 | 3 遍会丢 | 写 |
| 失败原因显示在哪 | 4 遍都用了轻提示 | 有要求就写 |
| 小数超过两位 | 4 遍都能输进去，再报错 | 有要求就写 |

最低价那条是它从接口的 `floorPrice` 字段注释里推出来的，我都没提。

失败原因那条，用轻提示不算错，只是跟我想要的不一样。这种两种做法都行的地方，有要求就写一句。

怎么知道哪些该写？

先看它自己招供的。这是只给截图那组其中一遍的收尾。

![Claude Code 列出自己猜的地方](https://s.poetries.top/uploads/2026/12/eae502857543617f.jpg)

*没有二次确认、下架没限制，它自己都交代了，这些能直接变成批注。*

但它列得不全。点遮罩会丢内容，它就一个字没提。所以自己还得再过一遍，关掉弹窗会不会丢内容、失败了显示在哪、什么时候不能点，这三样最容易被忽略。

我自己就漏了一条。你回头看 `flow.md`，取消优惠要是失败了去哪？没写。拿到关系图的那 4 遍，每一遍都把这条列进了「我猜的」，猜法还不一样，有的弹轻提示，有的在输入框下面标红。

要我选，就先让它按最少的材料跑一遍，把这份「我猜的」拿去问产品，答案填回 `annotations.md`，再重新跑。

填的时候别图省事缩写。淘宝在设计知识库上吃过类似的亏，把规则压成摘要，`Token`（AI 按字数算的用量）省了大约 30%，但默认值、适用条件、状态联动这些细节丢了，部分设计稿的质量跟着往下掉。批注虽然是另一回事，道理是通的。

## 规则全对了，样子怎么反而歪了

回到那张表，三样给齐以后「长相」只对了 1 项，比只给设计代码还差。

![同一个弹窗的四种结果](https://s.poetries.top/uploads/2026/12/382281934a7beadd.jpg)

*左上是设计稿，右上是三样给齐的结果，弹窗宽了一圈，圆角也小了。*

我的仓库里有份 `CLAUDE.md`（写给 `Claude Code` 看的项目规矩），写着弹窗一律用现成组件，而现成组件默认宽 480，设计稿画的是 440。

两份文件打架，没人告诉它听谁的。它选了听组件的，还在总结里老老实实交代了一句「弹窗宽度用的是 Modal 默认的 480px，设计稿是 440px」。

只给设计代码的那两遍，明明是同样的冲突，弹窗宽度却都听了设计稿。其中一遍为了凑 440，把全站弹窗的公共样式给改了，这个更吓人。

为什么两组选得不一样？说实话，两遍的样本我说不准。能确定的是，你不写清楚，它就自己挑一个。

组件库和设计稿对不上，以前是前端自己拿主意，现在得写下来。我就补了个 `README.md`，两行。

```markdown
# 交接规则
- 设计代码和现有组件样式不一致时，以设计代码为准：给组件传 className，只覆盖这一处，不改组件默认样式
- 实现时保留设计代码里的 data-node 属性，验收脚本靠它对账
```

你们团队要是组件库优先，把第一条反过来写也行。

加上之后，一遍 5 项全对，另一遍只对了 2 项。

## AI 说改好了，浏览器一量还是 480

对了 2 项的那遍，它的总结里明明写着，宽度 440、圆角这些都用 `className` 覆盖了。

翻代码，确实写了。可浏览器里量出来，还是 480。

这里有个坑，代码里写了，页面上未必生效。

```css
/* 它写的，先加载 */
.discount-modal { width: 440px; }

/* 组件自带的，后加载，一样重，后来的赢 */
.modal { width: 480px; }
```

两条规则优先级一样，后加载的说了算。没有报错，`build` 照样通过。这 8 遍的总结里，它每次都老实写着没在浏览器里点过。

国外也有人踩过同类的坑。一位开发者在 `dev.to` 上写，AI 把 24px 猜成了 28px，覆盖组件库的样式没生效，也是一点提示都没有。那篇文章的结论是，看着对不算数，得去量浏览器最后算出来的样式。

那就量。装一个 `playwright-core`（用代码操控浏览器的库），脚本会直接用你电脑上的 `Chrome`。文件存成 `check.mjs`，放项目根目录。

```js
// 用法：node check.mjs <设计稿地址> <页面地址>
import { chromium } from 'playwright-core'

const [designUrl, pageUrl] = process.argv.slice(2)
const PROPS = ['width', 'height', 'paddingLeft', 'borderTopLeftRadius', 'fontSize', 'color']
const STEPS = ['设置优惠', '调整优惠'] // 依次点开的按钮，换成你页面上的

const browser = await chromium.launch({ channel: 'chrome' }) // 用本机装好的 Chrome
const page = await browser.newPage()

async function measure(url, step) {
  await page.goto(url)
  await page.getByRole('button', { name: step }).first().click()
  await page.waitForTimeout(500)
  return page.$$eval('[data-node]', (els, props) => Object.fromEntries(els
    .filter((el) => el.getClientRects().length && !el.dataset.node.startsWith('row-'))
    .map((el) => {
      // 弹窗外壳由公共组件渲染，data-node 挂不上去，就近找 role=dialog
      const box = el.dataset.node.startsWith('dlg-') ? el.closest('[role=dialog]') ?? el : el
      const style = getComputedStyle(box)
      return [el.dataset.node, props.map((p) => style[p])]
    })), PROPS)
}

for (const step of STEPS) {
  const want = await measure(designUrl, step)
  const real = await measure(pageUrl, step)
  for (const [name, values] of Object.entries(want)) {
    const got = real[name]
    const diff = got ? PROPS.flatMap((p, i) => values[i] === got[i] ? [] : `${p} ${got[i]}（设计 ${values[i]}）`) : ['页面里没找到这个 data-node']
    console.log([`${diff.length ? '❌' : '✅'} ${step} / ${name}`, ...diff].join('\n   '))
  }
}
await browser.close()
```

它干的事其实就是笨办法。两边都打开，点同一个按钮，再按 `data-node` 一个个比宽高、左内边距、圆角、字号、文字颜色。边框和背景色没比，想要就往 `PROPS` 里加。

项目先跑起来，然后执行这两行，路径和端口换成你自己的。

```bash
npm i -D playwright-core
node check.mjs "file:///你的项目路径/design/prototype.html" http://localhost:5173/
```

![修之前的对账结果](https://s.poetries.top/uploads/2026/12/2373d1d5ffe56859.jpg)

*7 个节点，5 个对不上，差多少写得明明白白。*

有三个地方可能会卡住你。

- 弹窗外壳靠 `role="dialog"` 来找。有的组件库可能把它放在全屏遮罩上，或者压根没有，那就把选择器换成真正有宽度、有圆角的那一层的类名
- 报「页面里没找到」，多半是 AI 把 `data-node` 弄丢了，让它补上
- 页面要登录的话，脚本开的是全新浏览器，没有你的登录态。先用下面的命令登录一次存成文件，再把脚本里那行改成 `browser.newPage({ storageState: 'auth.json' })`。这个文件等于你的登录凭证，别提交到仓库

```bash
npx playwright-core open --channel chrome --save-storage=auth.json http://localhost:5173/
```

脚本跳过了 `row-` 开头的三个列表按钮。它们用的是组件自带的点击区，比设计稿高一点，我看了觉得没必要改，就留着了。

接下来最省事的一步，把这份结果贴回给 `Claude Code`，让它找原因修掉。它自己查出了加载顺序的问题，把选择器改成 `.modal.discount-modal`，多一层，就压过去了。

![修之后的对账结果](https://s.poetries.top/uploads/2026/12/8dd5d615856005a7.jpg)

*量的这几项全对上了，再跑一遍前面那 18 项验收，也全过。*

淘宝也在往这个方向走，采访里说他们开始探索用截图比对、`DOM Diff`（对比页面结构和样式的差异）做自动验收。咱们这个算穷人版，够用。

## 还在用 Figma 的团队怎么接

先交代一句，`Figma` 这条路我还没跑过，下面是从文档和论坛里查来的。

好消息是批注能传过去。`Figma` 论坛上，官方的人用 `Claude Code` 试过，图层上的批注会出现在返回的代码里。

![Figma 论坛里官方人员贴出的返回结果](https://s.poetries.top/uploads/2026/12/94b09576883b729d.jpg)

*那行 `data-annotations="bruh"` 就是批注内容，测试的人随手写的。*

有三个地方要留神。

- 帖子里有人提醒，要对着单个图层去取，批注才拿得到
- 原型里的跳转连线，我在官方工具文档里没找到怎么读，论坛上有人 2 月就提了需求。`flow.md` 还是自己写一份稳
- 只有查看权限的账号，官方限额是每月最多 20 次调用。付费的开发席位按天算，每天 200 次起

接上了也别撒手。张鑫旭上个月写过第一次用 `Figma MCP` 开发网页的经历，预估两三天的活一天做完，确实快，但文章里也写了「仍然有大量的返工」。

![张鑫旭博客里关于素材导出的原文](https://s.poetries.top/uploads/2026/12/be1c82fdb4946980.png)

*导出的素材 9 个里只有 4 个能用，文章里也说了，可能和设计师的素材规不规范有关。*

## 下个需求，可以这么试

挑一个带弹窗、带失败状态的小需求，别一上来就整个页面。下面这个顺序是我从 8 遍的结果倒推出来的，还没在大项目里从头走过一遍。

1. 建 `design/`，先放 `prototype.html`，关键元素写上 `data-node`
2. 让 AI 跑第一遍，把它列的「我猜的」拿去问产品和设计
3. 答案写进 `annotations.md`，跳转写进 `flow.md`
4. `README.md` 里写清楚，设计稿和组件库冲突了听谁的
5. 撤掉第一遍的代码重新跑，用 `check.mjs` 量样式，有出入就把结果贴回去
6. 规则这部分脚本不管，照着 `annotations.md` 一条条手点

我这 8 遍，加上修复和反推原型，命令行里显示的费用一共 1.41 美元，试错不贵。

淘宝那篇采访里还有个数，写代码只占一个需求交付周期的 10%～15%，剩下的是澄清需求、方案设计、沟通、联调、测试和发布。写得再快，前面没说清楚的，后面照样得还。

**把没人写下来的那几句话写下来，AI 就少猜几次。**

你手上的设计稿，最常漏画的是哪个状态？评论区说说，我看看有没有比「保存失败」更常见的。

## 参考

- [InfoQ《当 Agent 成为研发主体，淘宝如何重构企业级生产体系？》](https://www.infoq.cn/article/Ayev066zCxWVVyIE3NI7)
- [InfoQ AICon《TaoDesign 的知识工程实践》演讲介绍](https://www.infoq.cn/article/vhoobUFbLs2hUlTBA4HZ)
- [Figma MCP 工具说明](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)
- [Figma MCP 调用限额](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Figma 论坛，MCP 读取批注的讨论](https://forum.figma.com/ask-the-community-7/mcp-support-for-annotations-53685)
- [Figma 论坛，读取原型跳转的需求帖](https://forum.figma.com/suggest-a-feature-11/mcp-support-for-prototype-interactions-50963)
- [Claude Design 帮助中心](https://support.claude.com/en/articles/14604416-get-started-with-claude-design)
- [张鑫旭《第一次使用AI + Figma MCP开发网页小结》](https://www.zhangxinxu.com/wordpress/2026/11/ai-figma-mcp/)
- [Even with the Figma MCP, AI eyeballs your design](https://dev.to/borisgri/even-with-the-figma-mcp-ai-eyeballs-your-design-and-ships-pixel-wrong-ui-5164)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
