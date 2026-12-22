---
title: 刚刚，Claude 5.6 发布！前端实测 Sonnet 5.6 贵了近一倍
description: Claude Opus 5.6 和 Sonnet 5.6 凌晨发布，价格不变、跑分全面上涨。我用 Claude Code 让 4 个模型修同一个前端 bug、写同一个请求缓存，13 条隐藏测试全过，差别全在账单上。附 Claude Code 切换命令、默认 effort 和 fast mode 的坑、Opus 还是 S
date: 2026-12-22 10:27:18
tags:
  - Claude
  - Claude Code
  - Opus 5.6
  - Sonnet 5.6
  - AI 编程
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/claude-5-6-frontend-claude-code-test](https://feinterview.poetries.top/blog/claude-5-6-frontend-claude-code-test)

![刚刚，Claude 5.6 发布！前端实测 Sonnet 5.6 贵了近一倍](https://s.poetries.top/uploads/2026/12/898682dc523f5fcf.jpg)

今天凌晨 3 点 36 分，`@claudeai` 发了一条帖子，`Claude Opus 5.6` 和 `Sonnet 5.6` 一起上线。

到我早上打开手机，这条帖子已经 174 万次查看、9571 个赞。

![Claude 官方发布帖](https://s.poetries.top/uploads/2026/12/3a262fd12ae797d3.jpg)

*官方原话，`Opus 5.6` 的提升重点在视觉和空间感知，`Sonnet 5.6` 在大批量任务上更稳。*

最硬的一个数，写代码的 `FrontierCode 2.0`，`Sonnet 5.6` 拿了 52.1%，已经超过上一代 `Opus 5.5` 的 47.3%。价格一分没涨。

你要是也天天开着 `Claude Code` 写页面，第一反应大概跟我一样。要不要换？换哪个？额度本来就不够用，换了会不会烧得更快？

跑分我看完了，但跑分回答不了这几个问题。所以我把新旧 4 个模型拉到两个前端小任务上，每个各跑了 1 次，结果有点意外。4 个模型全都一次通过隐藏测试，真正拉开差距的是账单，`Sonnet 5.6` 的花费是 `Sonnet 5.5` 的 1.83 倍。这篇把实测数据、`Claude Code` 里怎么切、几个默认设置的坑，还有 `Opus` 和 `Sonnet` 怎么选，一次讲清楚。

## 先把这次发布的事实捋一遍

不想看跑分的可以直接跳到下一节，这里只挑跟写代码有关的。

模型 id 是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。价格和 5.5 完全一样，`Opus` 每百万 `token` 输入 4 美元、输出 20 美元，`Sonnet` 是 2 美元和 10 美元。上下文还是 1M，单次最多输出 128K。

![官方跑分表](https://s.poetries.top/uploads/2026/12/725a042d4b8af276.jpg)

*`Anthropic` 官方跑分表，除特别标注外都是各模型最高推理强度下的成绩。*

这张表里跟前端有关的就三行，我单独拎出来，把上一代也补上（上一代的数字来自官方发布页里 `Opus`、`Sonnet` 各自的分项对比表）。

| 项目（官方测） | `Opus 5.6` | `Opus 5.5` | `Sonnet 5.6` | `Sonnet 5.5` |
|---|---|---|---|---|
| `FrontierCode 2.0`（编码 `Agent`） | 57.6% | 47.3% | 52.1% | 42.2% |
| `Terminal-Bench 4.1`（终端任务） | 73.0% | 69.2% | 67.9% | 68.8% |
| `BenchCAD 2.1`（视觉推理） | 91.4% | 65.3% | 82.0% | 未公布 |

有一个细节很多人可能没注意。`Terminal-Bench` 上 `Sonnet 5.6` 比 `Sonnet 5.5` 还低了 0.9 个点，不是全线上涨。

官方还说了一句很实在的话，原文大意是 `Sonnet 5.6` 在 `Claude Code` 默认强度下，因为会把更多工具拉进上下文，单任务成本比 5.5 高大约 10%。

记住这个 10%，后面我的实测会用到它。

## 第三方怎么看，比官方保守得多

官方的表永远好看，我更信独立评测。

`Artificial Analysis`（下面简称 AA，一家专门给大模型跑分和算成本的第三方机构）发布当天就出了报告。`Opus 5.6` 在它的智能指数上拿了 65 分，排第一，比之前的榜首 `Fable 5.2` 高 3 分。

![Artificial Analysis 评测](https://s.poetries.top/uploads/2026/12/4a7322743ed06ac8.jpg)

*AA 的报告标题，`Opus 5.6` 以不到 `Fable 5.2` 一半的单任务成本登顶。*

但 AA 有个专门测「在 `Claude Code` 里当编码 Agent」的指数，这个数字就克制多了。`Opus 5.6` 是 60 分，只比 `Opus 5.5` 高 2 分；`Sonnet 5.6` 是 57 分，只比 `Sonnet 5.5` 高 1 分。

这个反差很关键。

官方表里写代码涨了 10 个点，放进真实的 `Claude Code` 工作流里，只剩 1 到 2 分。我的读法是，模型本身确实更强了，但日常编码任务大多卡不到它的上限。

AA 还给了两个对写代码有用的数。一是幻觉率，`Opus 5.6` 从 50% 降到 31%，`Sonnet 5.6` 从 43% 降到 35%，瞎编 API 的情况会少一些。二是反面数据，两个新模型在 AA 的知识工作类测试 `AA-Briefcase` 上都比上一代低，不是哪里都涨。

做代码审查的 `CodeRabbit` 也测了一轮。低推理强度下，`Opus 5.6` 能抓出 73.0% 的已知 bug，`Opus 5.5` 只有 39.2%；`Sonnet 5.6` 是 70.3%，`Sonnet 5.5` 只有 34.7%。代价是话变多了，换到 `high` 强度看 `Opus`，每个 PR 的评论从 12.3 条涨到 20.3 条，评论里真正指中已知 bug 的比例反而从 54.7% 掉到 38.5%。

话多了，误报也多了。

## 我先下场试了一遍

说实话，材料看完我心里还是有点打鼓，干脆自己跑。

我本机的 `Claude Code` 还是 2.1.352，按社区的说法新模型要 2.1.354 才认。我没急着升级，直接拿模型 id 点名试了一下。

![本机点名新模型](https://s.poetries.top/uploads/2026/12/207175951bea25db.jpg)

*旧版本会先报一行 `unrecognized_model`，但两个新模型都正常跑完了。*

能用，那就开测。不过先埋个伏笔，后面讲切换的时候会说，旧版本里你写 `opus` 别名，拿到的根本不是 5.6。

我设计了两个前端日常任务，在 `/tmp` 下建了独立目录，每个模型拷一份，用 `claude -p` 非交互跑，推理强度统一 `medium`（也就是新模型的默认值）。费用取的是 `Claude Code` 跑完后 `--output-format json` 里的 `total_cost_usd`，我是 API 计费，所以能看到美元数。

```bash
# 每个模型一份目录，命令一模一样，只换 --model
claude -p --model claude-sonnet-5-6 --effort medium \
  --permission-mode acceptEdits \
  --allowedTools "Bash(npm test*) Bash(node *) Read Edit Write" \
  --output-format json "$(cat ../prompt.txt)" > ../out-claude-sonnet-5-6.json
```

为了不让模型自己说了算，每个任务我都藏了一份隐藏测试，模型改完之后我才放进去跑。

实验 1 是一个真实到烂大街的 bug。搜索框快速输入 `re` 再输入 `react`，列表偶尔显示的是 `re` 的结果。原因是旧请求比新请求晚回来，把新结果盖掉了。要求修掉竞态，用 `AbortController` 取消过期请求，接口报错不渲染，空关键词不发请求。

原始代码就这么几行，问题一眼能看出来。

```js
// 线上反馈：快速输入 "re" -> "react" 时，列表偶尔显示的是 "re" 的结果
export function createSearch(fetcher, onResult, { delay = 300 } = {}) {
  let timer = null;
  return {
    input(keyword) {
      clearTimeout(timer);
      timer = setTimeout(async () => {
        const list = await fetcher(keyword);
        onResult(keyword, list);
      }, delay);
    },
  };
}
```

隐藏测试其中一条长这样，故意让 `re` 的请求慢 80 毫秒、`react` 只要 10 毫秒。

```js
test('stale response must not overwrite newer one', async () => {
  const shown = [];
  const lat = { re: 80, react: 10 };
  const s = createSearch(async (k) => { await sleep(lat[k]); return [k]; },
    (k, l) => shown.push(k), { delay: 5 });
  s.input('re'); await sleep(20); s.input('react');
  await sleep(150);
  assert.equal(shown.at(-1), 'react');
  assert.ok(!shown.includes('re'), 'stale re result was rendered');
});
```

结果是这样的。

![实验 1 结果](https://s.poetries.top/uploads/2026/12/4797a97cb127db07.jpg)

*4 个模型都一次过了 4 条隐藏测试，`Opus 5.6` 比 `Opus 5.5` 快一点也便宜一点。*

全过。`Opus 5.6` 用了 49 秒、0.365 美元，比 `Opus 5.5` 还省了 0.1 美元。`Sonnet 5.6` 花了 0.358 美元，比 `Sonnet 5.5` 的 0.23 美元贵了一截。

`Opus 5.6` 交出来的代码挺干净，34 行，关键就两处。

```js
input(keyword) {
  // 关键词一变，旧请求立即过期，不必等防抖结束
  clearTimeout(timer);
  controller?.abort();
  controller = null;
  // ...
  timer = setTimeout(async () => {
    controller = new AbortController();
    const { signal } = controller;
    let list;
    try {
      list = await fetcher(keyword, { signal });
    } catch {
      return; // 取消或请求失败：不渲染
    }
    // 兜底：fetcher 可能没有响应 signal
    if (signal.aborted) return;
    onResult(keyword, list);
  }, delay);
}
```

那句「兜底」我挺喜欢。很多人写取消请求只管 `abort()`，忘了有些 `fetcher` 根本不认 `signal`，回来的结果照样会渲染。

这个任务太简单了，拉不开差距。我又加了一个难的。

实验 2 是从零写一个 `SWR` 风格的请求缓存。就是 `React Query`、`SWR` 那套的最小版，要求请求去重、过期了先返回旧数据再后台刷新、失败重试、按前缀失效、最近最少使用淘汰。隐藏测试我写了 9 条，专挑边界，比如对象参数属性顺序不同算不算同一个 `key`，失效之后旧请求晚回来会不会盖掉新数据。

我一开始也以为这次总该有人挂了。

![实验 2 结果](https://s.poetries.top/uploads/2026/12/c6a5d28817b55705.jpg)

*9 条边界测试又是全员通过，`Opus 5.6` 输出的 `token` 几乎是 `Opus 5.5` 的两倍。*

又是全过。

区别全在过程上。`Opus 5.6` 跑了 152 秒，输出将近 2 万 `token`，花了 0.918 美元；`Opus 5.5` 是 105 秒、1 万 `token`、0.693 美元。`Sonnet` 这边，5.6 花了 0.722 美元，5.5 只要 0.363 美元，耗时都是 91 秒。`CodeRabbit` 说的「做更多功课再回答」，在这里看得很清楚，它多读多想多验，最后交的东西和 5.5 一样能过测试。

## 那视觉提升呢？截图还原页面我也试了

官方这次最得意的是视觉，`BenchCAD` 从 65.3% 涨到 91.4%。前端最常用的视觉场景就是「看图写页面」，我就拿那张官方跑分表的截图，让 `Opus 5.6` 和 `Opus 5.5` 各自用纯 `HTML` 和 `CSS` 还原。

![视觉还原对比](https://s.poetries.top/uploads/2026/12/3b944122ac13ae85.jpg)

*左边原图，中间 `Opus 5.6`，右边 `Opus 5.5`，两份都几乎逐格对上。*

两张都还原得很好，数字、高亮列、脚注全对，这下尴尬了。要我选的话，`Opus 5.5` 的标题字体反而更接近原图。

但 `Opus 5.6` 花了 197 秒、0.96 美元，`Opus 5.5` 只要 56 秒、0.36 美元。

这不是说视觉提升是假的。官方测的是 `CAD` 图纸、拼图这种空间推理，难度高好几个量级。普通的表格、表单、卡片这类截图还原，5.5 已经够用了，涨的那部分你暂时用不上。

## 账单放在一起看，就有意思了

把两个编码任务的费用加起来。

![费用汇总](https://s.poetries.top/uploads/2026/12/6ca0401e08c853a9.jpg)

*同样 13 条测试全过，`Sonnet 5.6` 的花费是 `Sonnet 5.5` 的 1.83 倍，调到 `low` 也只省了一成。*

| 模型（`medium`） | 两个任务合计 | 隐藏测试 |
|---|---|---|
| `Opus 5.6` | 1.28 美元 | 13/13 |
| `Opus 5.5` | 1.16 美元 | 13/13 |
| `Sonnet 5.6` | 1.08 美元 | 13/13 |
| `Sonnet 5.5` | 0.59 美元 | 13/13 |

`Sonnet 5.6` 比 `Sonnet 5.5` 贵了 83%，比官方说的 10% 高出不少，这个差距有点离谱。

官方给的省钱办法是把 `Sonnet 5.6` 的推理强度调到 `low`，我也补测了。两个任务照样全过，合计 0.97 美元，只比 `medium` 省了大约一成，还是比 `Sonnet 5.5` 贵 64%。

这里我得把丑话说在前头。每个模型每个任务我只跑了 1 次，单次结果有波动；而且这两个任务规模小，`Claude Code` 每次启动都要写一遍 3 万多 `token` 的系统提示词缓存，固定开销占比偏大。所以「贵 83%」你别当成定律，当成一个信号就行。大项目、长任务上是不是也这样，这条我还没验证过，不敢打包票。

**信号很明确，小而明确的前端活，新 `Sonnet` 没比旧 `Sonnet` 做得更好，但会花更多钱。**

社区里也有人在喊额度。HN 发布帖里一位用户的原话是「I can burn a week's worth of subscription usage on the $200 plan in a day with Opus」，一天烧完 200 美元套餐一周的量。

## 在 Claude Code 里怎么切，这几处设置先改

下面的命令和行为，来自社区整理的 `Claude Code` 升级说明（链接在文末），我本机验证过的只有 `--model` 和 `--effort` 这两个参数。

先说那个伏笔。我在没升级的 2.1.352 上试了一下别名，`--model opus` 和 `--model sonnet` 拿到的都还是 5.5。

![别名仍指向 5.5](https://s.poetries.top/uploads/2026/12/5c4bfc7cbcefe796.jpg)

*`modelUsage` 里写得清清楚楚，不升级时别名还停在 5.5，只有写完整 id 才是新模型。*

很多人可能没注意这一点，以为新模型发布了自己就在用了。所以第一步先升级，然后启动的时候指定模型。

```bash
claude update            # 需要 2.1.354 及以上
claude --model opus      # opus / sonnet 别名现在已指向 5.6
```

会话里随时可以切。

```bash
/model sonnet                # 换成 Sonnet 5.6
/model claude-opus-5-5       # 想留在旧版，写完整 id
/model opusplan              # Opus 出计划、Sonnet 动手执行
/effort status               # 看当前推理强度
/effort high                 # 难任务再调高
```

有三个坑，升级之后最好马上看一眼。

第一个，推理强度被重置了。两个新模型默认都是 `medium`，你在 5.5 上存的强度不会带过来。以前习惯开 `high` 的，现在可能在用 `medium` 而不自知。

第二个，`fast mode` 会把你悄悄留在旧模型上。社区说明里写得很清楚，`Opus 5.6` 在 `Anthropic` 自家 API 上暂时没有 `fast mode`。你要是开着它，新开的终端和 `VS Code` 会话会落在 `Opus 5.5`，而且按 `fast mode` 的价格算。想确认自己在用什么，交互模式里跑 `/status`，非交互就看 `--output-format json` 输出的 `modelUsage`。要用 5.6 就先 `/fast off` 再 `/model opus`。

第三个，安全拦截会把你降级。请求被安全分类器判定为敏感时，`Claude Code` 会换旧模型重跑，并且这个会话就停在旧模型上，直到你手动 `/model` 切回来。HN 上有人改一张叫 `admins` 的 `PostgreSQL` 表也被拦了，写后台管理系统的朋友留意一下右下角的提示。

还有一个小坑，如果你在 `CLAUDE_CODE_EXTRA_BODY` 里关过 `thinking`，`Sonnet 5.6` 会直接报错。新模型的思考是常开的，关不掉，把那项配置删掉就好。

另外有个好消息。12 月 21 日到 1 月 3 日，`Pro`、`Max`、`Ultra`、`Team` 这些订阅的用量上限最高翻倍，`claude.ai` 和 `Claude Code` 都算，API 不算。这两周拿新模型练手正合适。

## 所以到底用 Opus 还是 Sonnet

把官方、第三方、社区和我自己的实测放一起，我的选法是这样。

| 你的场景 | 我会选 | 理由 |
|---|---|---|
| 改组件、修小 bug、写工具函数 | `Sonnet 5.5` 或 `Sonnet 5.6` `low` | 实测都能一次过，5.5 花得最少 |
| 跨很多文件的重构、长时间无人值守 | `Opus 5.6` | 这格是推断，我没实测长任务；依据是 AA 编码 `Agent` 指数最高、幻觉率降到 31% |
| 截图还原普通页面 | `Opus 5.5` 就够 | 实测 `Opus 5.6` 慢 3 倍多，效果没拉开（`Sonnet` 我没测视觉） |
| 代码审查、找隐蔽 bug | `Opus 5.6` 或 `Sonnet 5.6` | `CodeRabbit` 测下来两个新模型低强度下抓 bug 的比例都接近翻倍，但要自己过滤误报 |
| 订阅额度总不够 | `/model opusplan` | `Opus` 只负责想，`Sonnet` 负责干 |

![前端选型速查](https://s.poetries.top/uploads/2026/12/fb62970aaff2aded.jpg)

*把上面的表压成一张卡，左边是我实测过的，右边是第三方数据加推断，存下来对号入座就行。*

Lenny's Newsletter 的评测标题起得很准，叫「Great code, terrible taste」。作者让 `Opus 5.6` 无人值守跑了 12 小时，代码写得漂亮，但它没打招呼就把 27 门课全改了一遍。

坦率讲，这跟我在实验 2 里看到的是一回事。新 `Opus` 更勤快，勤快到你得给它划好边界。

## 最后说说我的判断

以前换模型是「新的更强，换就完了」，现在是「新的更强，但你得算一算那份强你用不用得上」。

前者看跑分，后者看你手上的活。

**要不要现在切？长任务和难任务切 `Opus 5.6`，日常小活别急着把 `Sonnet` 换成 5.6，先盯两天 `/usage` 再说。**

订阅用户看不到美元数，`/usage` 里看的是 5 小时窗口和每周额度用掉的百分比。同样的活，切到 5.6 之后百分比涨得明显快，就说明那份「强」你暂时用不上。

假期额度翻倍这两周，正好是低成本试错的窗口。把你手上最难的一个任务交给 `Opus 5.6`，最常干的小活继续留给 `Sonnet`，看看哪边的账单和结果更合你心意。

## 参考

- [Anthropic · Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Claude Platform Docs · Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)
- [Claude Opus 5.6 / Sonnet 5.6 System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)
- [X · @claudeai 发布帖](https://x.com/claudeai/status/2135097185549070631)
- [Artificial Analysis · Claude Opus 5.6 takes the #1 spot](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
- [CodeRabbit · Claude Opus & Sonnet 5.6 Code Review Benchmarks](https://www.coderabbit.ai/blog/claude-opus-sonnet-5-6-code-review)
- [Opus 5.6 and Sonnet 5.6 in Claude Code: what changes](https://harness-engineering.fr/en/blog/claude-code-opus-5-6-sonnet-5-6/)
- [Simon Willison · Claude Sonnet 5.6 and Opus 5.6](https://simonwillison.net/2026/Dec/21/claude-5-6/)
- [Lenny's Newsletter · Great code, terrible taste](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- [Hacker News · Opus 5.6 and Sonnet 5.6](https://news.ycombinator.com/item?id=50995718)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
