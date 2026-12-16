---
title: 别再给 Claude Code 分角色了，实测耗时翻倍、贵 2.4 倍
description: Anthropic 公开了内部 4.3 万个 Agent 的规模化报告，14 个测试里「软件构建」是最难靠加 Agent 提速的一类。这篇把报告里 3 个能直接用的结论讲清楚，再用 Claude Code 把同一份需求按单会话、按模块并行、按产品开发测试接力各跑两轮：分角色接力耗时约 2 倍、花费约 2.4 倍，正确率
date: 2026-12-16 12:41:45
tags:
  - Claude Code
  - Agent
  - AI 编程
  - 多 Agent
categories: Front-End
---
> 文章首发于: https://feinterview.poetries.top/blog/claude-code-agent-roles-vs-threads

你要是也这么干过，这篇大概率能帮你省点额度。给 `Claude Code` 配三个子 Agent，一个叫产品经理，一个叫前端开发，一个叫测试，再写一段「产品先出需求、开发照着写、测试兜底」的流程。看着像一个小团队，跑起来热热闹闹。

然后发现，活没快多少，额度掉得飞快。

12 月 15 日，Anthropic 发了一份报告，讲他们内部同时跑着约 4.3 万个 Agent 之后，到底什么时候加 Agent 真能提速。里面有一张图对写代码的人不太友好，14 个内部测试里，「软件构建」这一类是最难靠加 Agent 提速的。

我顺手在本机做了个对照。同一份需求，让 `Claude Code` 按三种方式各跑两轮，一个会话做完、按模块拆成 3 个会话并行、按产品开发测试三个角色接力。

先说结论。按模块并行，两轮都是 21 秒，比单会话快 2 到 2.5 倍，花费是单会话的 1.8 到 2 倍。按角色接力，耗时是单会话的 1.9 到 2.1 倍，花费是单会话的 2.4 到 2.5 倍，隐藏测试的结果和单会话一模一样，一个 bug 都没多抓到。

要说清楚的是，报告本身没有测过「分角色」，它给的是一个衡量加 Agent 能快多少的系数，和「什么样的任务好拆」的证据。「分角色更慢」这条是我自己的小样本实测，两份材料指向同一个方向。

这篇把报告里 3 个前端能直接用的结论讲清楚，再给你一个按线索并行的脚本、一张「这个任务该不该拆」的判断表。这里说的「线索」，指一块能独立做完的活，有自己的文件、自己的验收标准，做的时候不用等别人，比如一个页面、一个模块、一个目录的排查。

## 先看报告测了什么

这份报告出自 Anthropic Institute，作者是 Zhengdong Wang，Marina Favaro 和 Jack Clark 给研究方向。数据有两部分，一部分是 8 个月的内部使用记录，一部分是专门设计的对照实验。

几个规模数字放在这里。

- 2026 年 10 月，内部最常用的 Agent 平台上同时在跑约 43,000 个 Agent，公司员工约 5,300 人；
- 研究团队员工一天里同时开的 Agent，中位数是 10 个左右，3 月份还只有 3 个；
- 在 10 个以上 Agent 组成的团队里干活的 Agent，占比从 3 月的 1% 涨到 10 月的 72%。

![Anthropic 报告的一页摘要，Agent 小时数相对 2025 年秋涨了约 500 倍，员工只涨了 2.7 倍](https://s.poetries.top/uploads/2026/12/3e197ad53deec1cc.jpg)

但报告自己也泼了冷水，消息量和代码量「几乎肯定高估了」Agent 带来的生产力提升，还举了一个团队一天发出 61,435 次权限请求、又专门加了 11 个 Agent 处理这些「文书」的例子。X 上有人转这份报告时，专门摘出来的也正是这两句。

所以别被 4.3 万这个数带跑。对写代码的人有用的，是下面几条。

## 加 Agent 能快多少，看一个数

报告给了一个指标，叫团队扩展系数（team scaling factor，下面简称 λ）。意思很简单，人数变成 k 倍，速度变成 k 的 λ 次方倍。

λ 等于 1，就是 2 倍的人 2 倍的速度，理想情况。λ 等于 0，加人完全没用。报告里举的例子，20 个 Agent 做一件事大约是 5 个 Agent 的 2 倍快，人数 4 倍、速度 2 倍，λ 大约 0.5。

这个数可以自己算，我写了个小脚本，顺带列出不同 λ 下开 N 个会话大概能快多少。

```javascript
// 团队扩展系数 λ：k 倍的人数，快 k^λ 倍（公式来自 Anthropic 报告）
// 用法：node lambda.mjs <小队人数> <小队耗时> <大队人数> <大队耗时>
const [n1, t1, n2, t2] = process.argv.slice(2).map(Number)
const k = n2 / n1
const speedup = t1 / t2
const lambda = Math.log(speedup) / Math.log(k)
console.log(`人数 ×${k}，快 ${speedup.toFixed(2)} 倍，λ ≈ ${lambda.toFixed(2)}`)

// 反过来用：按某个 λ，开 N 个会话预计能快多少
for (const l of [0.38, 0.5, 0.69, 0.91]) {
  const row = [2, 3, 5, 10].map((n) => `${n} 个 ${Math.pow(n, l).toFixed(1)}x`).join('  ')
  console.log(`λ=${l}  ${row}`)
}
```

```bash
$ node lambda.mjs 1 43 3 21
人数 ×3，快 2.05 倍，λ ≈ 0.65
λ=0.38  2 个 1.3x  3 个 1.5x  5 个 1.8x  10 个 2.4x
λ=0.5  2 个 1.4x  3 个 1.7x  5 个 2.2x  10 个 3.2x
λ=0.69  2 个 1.6x  3 个 2.1x  5 个 3.0x  10 个 4.9x
λ=0.91  2 个 1.9x  3 个 2.7x  5 个 4.3x  10 个 8.1x
```

第一行是我后面实测的数据反算出来的，先放着。看下面四行就够了，λ 只有 0.38 的任务，开 10 个会话才快 2.4 倍，账单却是 10 份。

那写代码的 λ 是多少？报告里 14 个测试分了 5 个领域，看这张图。

![报告 Figure 10，14 个测试按领域排的团队扩展系数，软件构建 4 个任务是 0.69、0.59、0.51、0.38](https://s.poetries.top/uploads/2026/12/2da37d0754ea8776.jpg)

数学证明 0.90 和 0.87，视觉音频最高到 0.91，软件构建 4 个任务是 0.69、0.59、0.51、0.38。全场最低的 0.38 就在软件构建里。报告说这张图从上到下「大致是从最好拆到最难拆」。

写代码为什么难拆？报告正文给了一个很具体的对比。在代码库里互不相关的位置找同一类 bug，这种活能拆得很干净，4 倍的 Agent 基本就是 4 倍的速度。换成别的任务，多出来的 Agent 会重复干活、各试各的冲突思路，或者把时间花在互相协调上。

**能不能加速，看的是任务能不能拆成互不重叠的线索，不是你给 Agent 起了几个职位名。**

## 加人主要加速的是收尾

第二个结论更反直觉。报告让 10 个、30 个、100 个 Agent 做同样的 14 个任务，人少的跑得久一点，保证总的 Agent 工时一样（10 个跑 180 小时，100 个跑 18 小时）。

![报告 Figure 11，左边按时间、右边按输出 token，100 个 Agent 到 50% 快 4.2 倍、到 95% 快 10 倍](https://s.poetries.top/uploads/2026/12/76e52708d1a78860.jpg)

结果是，100 个 Agent 达到 50% 的分数，比 10 个快大约 4 倍，输出 token 是 10 个的约 2.5 倍。达到 95% 时，快了大约 10 倍，输出 token 只是 10 个的 1.14 倍。

前半段贵，后半段划算。报告的解释是每个任务开头都有一段启动期，读任务、分工、打地基，这段时间人再多也快不了。启动期过了，大团队才能同时铺开很多块，优势越拉越大。

<!-- 插图位，手绘知识卡，装修队比喻。左边「开工前」，量房、出图、定水电走向，10 个工人站着等；右边「开工后」，每个房间各一个工人同时刷墙。图上文字，启动期、加人没用、铺开后才快 -->

翻译成前端日常就是，一个任务本身只要十分钟，你拆给 3 个会话，大部分时间都花在每个会话各自读一遍项目上了。

这一点我在实测里看得很清楚。每开一个新的 `Claude Code` 会话，开局都要先写入约 2.7 万到 3.4 万 token 的上下文（系统提示、工具说明、项目配置，按缓存写入计费），这笔钱跟你的任务大小无关。

![实测里每个会话的 usage，B1 到 B3 每个开局缓存写入都在 2.7 万 token 上下，三个会话输出 token 加起来和单会话差不多](https://s.poetries.top/uploads/2026/12/d3b2953930b2eae1.jpg)

按模块并行的 3 个会话，输出 token 加起来和单会话几乎一样（6267 对 5958），花费却是单会话的 1.97 倍（0.417 美元对 0.212 美元），多出来的其实就是这三份开局成本。有位开发者在 dev.to 上抱怨子 Agent「每次调用都在花钱重新解释你的项目」，说的就是这件事。

## 换个强模型，往往比加人更值

第三个结论，报告在一个「把一次模型训练步骤提速」的任务上做了对照。同样 4 个 Agent，只换底下的模型。

![报告 Figure 12，4 个 Agent 的团队，Opus 4.8 只做到 1.08 倍，Opus 5 约 1.4 倍，Opus 5.5 约 2.2 倍](https://s.poetries.top/uploads/2026/12/d9d50123f48a6049.png)

Opus 4.8 那组几乎没做出东西，只有一个小改动快了 1.08 倍。Opus 5 那组调了参数，快了约 1.4 倍，代码基本没动。Opus 5.5 那组重写了大段代码，快了约 2.2 倍。

更扎心的是另一组数字，1 个 Opus 5 是 1.2 倍，4 个 Opus 5 是 1.4 倍，1 个 Opus 5.5 是 1.9 倍。

说实话，这条我还没在本机复现，时间预算不够，直接引报告。但它和日常体感是一致的，一个模型想不到的解法，开 4 个同样的模型也想不到，它们只会更快地把同一个思路做完。

所以加 Agent 之前，先问一句，是不是该把模型或者推理强度调上去？

## 同一份需求，三种分工各跑两轮

道理讲完，看我自己跑的数据。

需求是三个互不依赖的前端工具函数，中文相对时间（「3 分钟前」「昨天」）、金额格式化（千分位、负数、「万」「亿」缩写）、URL 查询串的解析和序列化。写成一份 `SPEC.md`，每个模块都有边界规则。我另外写了一套隐藏验收测试，8 组断言，Agent 看不到。

三种跑法，统一用 `claude -p --model sonnet`，都在 `/tmp` 的临时目录里跑，开了跳过权限确认的模式（`--dangerously-skip-permissions`，只敢在临时目录里这么用），免得卡在审批上。

- A，一个会话做完三个模块，自己写测试；
- B，按模块拆，3 个会话同时跑，各管一个模块；
- C，按角色拆，产品先写任务文档（不准写代码），开发照文档写实现，测试写用例、发现 bug 就修。

![两轮对照的真实输出，A 单会话 43 秒和 52 秒，B 并行两轮都是 21 秒，C 角色接力 89 秒和 98 秒，三组隐藏测试都是 8/8](https://s.poetries.top/uploads/2026/12/1c104d38c2f662ea.jpg)

两轮的花费，A 是 0.212 和 0.230 美元，B 是 0.417 和 0.416 美元，C 是 0.533 和 0.541 美元。按上面的公式反算，B 组两轮的 λ 分别是 0.65 和 0.83，落在报告的范围里。样本小，只在三个小模块上验证过，这块我还没在几十万行的真实仓库上跑过，只当量级参考。

C 组值得多说两句，因为它慢得很有代表性。

![分角色和分线索的对比，左边一件事传三手、串行 89 秒和 98 秒，右边三个模块各管一摊、并行 21 秒](https://s.poetries.top/uploads/2026/12/81ed1bfcf86ea346.jpg)

产品角色写了一份 205 行的 `TASKS.md`，输出 token 是三个角色里最多的，内容基本是把 `SPEC.md` 换个格式再说一遍。它还顺手替所有人「拍板」了 7 个需求里没写的边界，比如未来恰好 24 小时该显示什么，后面的开发照单全收，没人回头问一句人。

开发角色的原话是「完整的 `node --test` 也没有跑，测试文件留给测试同学」。

测试角色两轮都写了一堆用例（第一轮 58 个），结论都是「实现没有发现 bug」。第二轮有一个用例失败，原因是它自己把期望值写错了。

单会话 A 自己写了 16 个用例，隐藏测试一样全过。

我的判断是，**分角色多出来的是文档和用例数量，不是正确率。** 在这种边界清楚的小需求上，三个角色互相交接，每一棒都要重新读一遍上下文，时间和钱都花在了传话上。

这个结论社区里早有人说过。Hacker News 上一个讨论 `Claude Code` 子 Agent 的帖子里，有条回复说得很直接，「别按角色建子 Agent，按任务建」。还有人说自己开了 40 多个子 Agent 做一次重构，每个都把脚本重新读一遍，最后发现单个 Agent「快得多也便宜得多」。

公平起见也说反面。同一个帖子里也有人在 20 万行的项目上全量交给子 Agent，效果很好；Anthropic 官方文档也承认，做代码评审时让几个 `teammate` 分别盯安全、性能、测试覆盖是有用的。差别在于，那些是按关注点拆成互不重叠的检查线索，不是让三个角色在同一份代码上接力。

## 并行最怕的不是慢，是悄悄丢代码

按模块并行看着很美，前提是线索真的不重叠。我故意做了一组反例，两个会话在同一个目录里同时写 `src/query.mjs`，一个写 `parseQuery`，一个写 `stringifyQuery`。

![反例 D 的结果，文件里只剩 parseQuery，stringifyQuery 整个没了，两个会话都汇报成功](https://s.poetries.top/uploads/2026/12/a74959f2f7311330.jpg)

跑完文件里只有一个 `export`，`stringifyQuery` 没了。

吓人的是两个会话的汇报。写 `stringifyQuery` 的那个说自己「实现并导出了 `stringifyQuery`，跑了一遍结果一致」。写 `parseQuery` 的那个倒是老实，说写入时工具返回的是 `updated` 而不是 `created`，它「没先读就整个覆盖了」。两个进程退出码都是 0。

如果你只看汇报，会以为两个都做完了。

`Claude Code` 官方文档在 `Agent teams`（一个主会话带几个 `teammate` 会话协作、共用任务清单的实验功能）那一页写得很明白，两个 `teammate` 编辑同一个文件会互相覆盖，要把工作拆到每个 `teammate` 拥有不同的文件。知乎上有人踩过另一种坑，每个子 Agent 都继承了项目的 `CLAUDE.md`，结果开发 Agent 以为自己是负责人，开始调度别人，测试 Agent 也开始发号施令。X 上也有人问，用 `git worktree`（同一个仓库开出多份独立的工作目录，各自一个分支）隔离了改动，合回去的时候冲突怎么办，「4 个以上 Agent 就开始乱了」。

所以并行要守的规矩就一条，**每条线索在开跑之前就说清楚自己拥有哪些文件，两条线索不许有交集。**

## 一个按线索并行的脚本

我把上面的规矩写成了脚本。每条线索声明自己拥有的文件，脚本先检查有没有交集，有就拒绝；没有就每条线索开一个 `git worktree` 跑一个 `claude -p`，跑完只提交线索名下的文件，最后汇总耗时和费用。

```javascript
#!/usr/bin/env node
// 按线索并行跑 Claude Code：每条线索一个 git worktree + 一个 claude -p，跑完汇总耗时和费用
// 用法：node fanout.mjs tasks.json        （在项目的 git 根目录下执行）
import fs from 'node:fs'
import path from 'node:path'
import { spawn, execFileSync } from 'node:child_process'

const tasks = JSON.parse(fs.readFileSync(process.argv[2] || 'tasks.json', 'utf8'))
const root = execFileSync('git', ['rev-parse', '--show-toplevel'], { encoding: 'utf8' }).trim()
const model = process.env.MODEL || 'sonnet'

// 1. 先查文件归属：两条线索声明了同一个文件，就不该并行（会互相覆盖）
const owner = new Map()
for (const t of tasks) {
  for (const f of t.owns) {
    if (owner.has(f)) {
      console.error(`❌ ${f} 同时归 ${owner.get(f)} 和 ${t.name}，这两条合成一条，或者改成先后做`)
      process.exit(1)
    }
    owner.set(f, t.name)
  }
}

// 2. 每条线索开一个 worktree，各跑各的
function run(t) {
  const dir = path.join(root, '..', `${path.basename(root)}-${t.name}`)
  execFileSync('git', ['worktree', 'add', '-q', '-b', `agent/${t.name}`, dir], { cwd: root })
  const prompt = `${t.prompt}\n只允许改这些文件：${t.owns.join('、')}。改完运行相关测试。`
  const start = Date.now()
  return new Promise((resolve) => {
    const p = spawn('claude', ['-p', prompt, '--model', model, '--output-format', 'json',
      '--permission-mode', 'acceptEdits', '--allowedTools', 'Bash(node *)'], { cwd: dir })
    let out = ''
    p.stdout.on('data', (d) => (out += d))
    p.stdin.end()
    p.on('close', (code) => {
      let j = {}
      try { j = JSON.parse(out) } catch {}
      // 只提交自己名下的文件：越界改的不进分支，合并时不会踩到别人
      const mine = t.owns.filter((f) => fs.existsSync(path.join(dir, f)))
      if (mine.length) execFileSync('git', ['add', '--', ...mine], { cwd: dir })
      const staged = execFileSync('git', ['diff', '--cached', '--name-only'], { cwd: dir, encoding: 'utf8' })
      if (staged.trim()) {
        execFileSync('git', ['-c', 'user.name=agent', '-c', 'user.email=agent@local',
          'commit', '-qm', `agent: ${t.name}`], { cwd: dir })
      }
      resolve({ name: t.name, dir, code, sec: (Date.now() - start) / 1000,
        cost: j.total_cost_usd || 0, ok: code === 0 && !j.is_error })
    })
  })
}

```

下半段是汇总，墙钟看最慢的那条，费用是所有线索加起来。

```javascript
const t0 = Date.now()
const results = await Promise.all(tasks.map(run))

// 3. 汇总：墙钟看最慢的那条，费用是所有线索相加
for (const r of results) {
  console.log(`${r.ok ? '✅' : '❌'} ${r.name.padEnd(14)} ${r.sec.toFixed(0)}s  $${r.cost.toFixed(3)}  ${r.dir}`)
}
const total = results.reduce((n, r) => n + r.cost, 0)
console.log(`墙钟 ${((Date.now() - t0) / 1000).toFixed(0)}s，总费用 $${total.toFixed(3)}`)
console.log('合并：git merge ' + results.filter((r) => r.ok).map((r) => `agent/${r.name}`).join(' '))
```

任务清单长这样，`owns` 就是这条线索的地盘。两个前提，需求文档（这里是 `SPEC.md`）要先提交进 git，新开的 `worktree` 里才读得到；重跑之前要先删掉上次留下的 `agent/*` 分支和目录，不然 `git worktree add -b` 会报分支已存在。

```json
[
  { "name": "relative-time", "owns": ["src/relative-time.mjs", "test/relative-time.test.mjs"], "prompt": "读 SPEC.md，实现模块 1，并写 node:test 测试。" },
  { "name": "money", "owns": ["src/money.mjs", "test/money.test.mjs"], "prompt": "读 SPEC.md，实现模块 2，并写 node:test 测试。" },
  { "name": "query", "owns": ["src/query.mjs", "test/query.test.mjs"], "prompt": "读 SPEC.md，实现模块 3，并写 node:test 测试。" }
]
```

在一个临时仓库里跑一遍，先拿反例那种「两条线索抢同一个文件」的清单试，直接被拦下；再跑正常的三条线索，合并之后跑隐藏测试。

![并行脚本的真实运行结果，抢同一文件的清单被拒绝，三条线索并行 33 秒、总费用 0.53 美元，合并后隐藏测试 8 项全过](https://s.poetries.top/uploads/2026/12/a0c3d0de5f1da8d2.jpg)

这里有个坑，脚本第一版我就踩了，Agent 在 `worktree` 里写完文件不会自己 `commit`，`git status` 一看全是未跟踪的 `src/` 和 `test/`，这时候 `git merge agent/money` 合进来的是空的。所以第二版在每个会话结束后，只把它名下的文件 `add` 再提交。越界改的文件不进分支，顺便也挡住了「Agent 手痒改了别人的文件」这种事。

这次比前面 B 组慢一点也贵一点（33 秒对 21 秒，0.53 美元对 0.42 美元），原因有两个。一是这里换成了 `acceptEdits`（自动同意改文件，但跑命令要在白名单里）加 `Bash(node *)` 白名单，没用跳过所有权限的模式；二是脚本在提示词里要求「改完运行相关测试」，每条线索多跑了几轮。真实项目里我更推荐这样跑。

后来我又给脚本补了一个判断，线索没改动任何名下文件时跳过 `commit`，不然 `git commit` 会因为没东西可提交直接报错退出。补完隔了半小时再跑一遍，合并后隐藏测试同样 8 项全过，但这一次三条线索各用了 100 到 128 秒，墙钟 129 秒。同一个脚本、同一份需求，耗时差了 4 倍，API 当时的速度波动比并行省下的时间还大。所以并行快不快，别只看一次，多跑几次再下结论。

几个用的时候要注意的地方。

```bash
# 1. 新 worktree 里没有 node_modules 和 .env（它们不进 git），
#    真实前端项目要在 tasks 的 prompt 里写明「先装依赖再跑测试」

# 2. 合并前看一眼每个分支到底改了什么，别只看 Agent 的汇报
git diff main...agent/money --stat
#  src/money.mjs       | 39 +++++++++++
#  test/money.test.mjs | 44 +++++++++++
#  2 files changed, 83 insertions(+)

# 3. 合并后再跑一次全量测试，线索之间的接口问题只有这一步能发现
git merge agent/relative-time agent/money agent/query -m "merge agents"
node --test

# 4. 看还挂着哪些 worktree，确认没问题再用 git worktree remove 清掉
git worktree list
```

## 前端任务拆不拆，对照这张表

把报告、官方文档和这次实测放在一起，要我选的话，判断标准是这样的。

| 任务 | 拆不拆 | 怎么拆 | 依据 |
|---|---|---|---|
| 几个互不相关的页面 / 路由 | 拆 | 一个页面一条线索，各自拥有自己的目录 | 线索不重叠，接近报告里「分片找 bug」那个正例 |
| 全仓库找同一类问题（未处理的 `Promise`、硬编码文案、旧 API 调用） | 拆 | 按目录分片，每片一个会话只读排查 | 报告原文举的正例 |
| 技术调研（三个图表库选一个） | 拆 | 一个库一条线索，最后人来比 | 官方文档推荐的「研究与评审」场景 |
| PR 评审 | 可以拆 | 按关注点：安全、性能、可访问性 | 关注点不重叠，只读不写 |
| 同一个组件的需求、实现、测试 | 不拆 | 一个会话做完，自己写测试 | 实测 C 组耗时约 2 倍、花费约 2.4 倍，正确率没变 |
| 改一个公共函数 + 所有调用方 | 不拆 | 一个会话，或者先改接口再按目录拆调用方 | 共享接口，同时改会冲突 |
| 十分钟以内的小改动 | 不拆 | 单会话 | 每个会话开局固定 2.7 万 token 以上 |
| 卡住了、一个模型想不出解法 | 不加人 | 换更强的模型，或调高推理强度（让模型多想一会儿再动手的设置） | 1 个 Opus 5.5 胜过 4 个 Opus 5 |

拆之前，我会让 `Claude Code` 先帮我判断能不能拆，提示词可以直接抄。

```text
先别动代码。读一下这个需求和相关目录，回答三件事：
1. 能不能拆成 2-4 条互不重叠的线索？每条线索写清楚它拥有哪些文件，两条线索的文件不能有交集。
2. 有没有所有线索都要改的公共部分（类型定义、公共组件、路由表、package.json）？有的话列出来，这部分要先单独做完。
3. 如果拆不干净，直接说「建议单会话」，不要硬拆。
按 [{ "name": "...", "owns": [...], "prompt": "..." }] 的 JSON 格式输出线索清单。
```

它输出的 `JSON` 可以直接喂给上面的 `fanout.mjs`。公共部分先单独做完再并行，这一步对应报告里说的「启动期」，地基打好了，后面才铺得开。

如果你用的是官方的 `Agent teams`，可以在项目的 `CLAUDE.md` 里加一段规矩，把同样的约束交给负责调度的那个会话。

```text
## 多 Agent 分工规则
- 按线索分工，不按角色分工。不要创建「产品经理」「测试」这类角色 teammate。
- 每个 teammate 开工前声明自己拥有的文件，不同 teammate 的文件不能重叠。
- 公共文件（types/、components/common/、路由表、package.json）只由 lead 改。
- 每个 teammate 自己写测试、自己跑测试，跑过了再汇报。
- 任务预计 10 分钟内能做完的，不要拆。
```

官方文档的建议是多数情况从 3 到 5 个 `teammate` 起步，并且原话说「3 个专注的 `teammate` 往往胜过 5 个分散的」。X 上 `Claude Code` 团队的 Boris Cherny 也说，同时开 3 到 5 个 `worktree` 各跑一个会话，是他们团队最大的提效手段。注意前提都是「各跑各的」。

## 最后

4.3 万个 Agent 这个数字很唬人，但报告真正有用的，是它把「加 Agent 能不能提速」拆成了一个可以算的问题。

前端用 `Claude Code` 的话，我会记住三句。

能拆成互不重叠的线索，就并行，按 λ 估一下值不值。

拆不干净，就一个会话做完，让它自己写测试。

一个模型想不出来的，换更强的模型，别加同款。

你平时多开 `Claude Code` 是怎么分工的？有没有遇到过合并的时候发现代码被覆盖了？欢迎在评论区聊聊。

## 参考

- [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
- [Evidence from scaling agents at Anthropic（完整报告 PDF）](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf)
- [Claude Code 文档：Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)
- [Anthropic Engineering：How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Hacker News：How to use Claude Code subagents to parallelize development](https://news.ycombinator.com/item?id=45181577)
- [X：@ChrisGPT 摘录报告里 61,435 次权限请求和生产力被高估两句](https://x.com/ChrisGPT/status/2132918848919638067)
- [Boris Cherny：Spin up 3–5 git worktrees at once](https://x.com/bcherny/status/2017742743125299476)
- [Git 文档：git-worktree](https://git-scm.com/docs/git-worktree)
- [dev.to：I stopped spawning subagents. One Claude Code chief runs 3 workers](https://dev.to/paste_ready_engineer/i-stopped-spawning-subagents-one-claude-code-chief-runs-3-workers-364o)
- [知乎：Claude Code Sub Agents 角色冲突的优雅解决方案](https://zhuanlan.zhihu.com/p/1932656577988530536)
- [X：give every agent its own copy of the repo（含合并冲突的讨论）](https://x.com/thedelost/status/2110844064857796821)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
