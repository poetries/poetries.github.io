---
title: AGENTS.md 保姆级配置！AI 编程规则只写一份
description: Claude Code、Codex、Cursor、Copilot、Trae 各读哪个规则文件，一张表对清楚。附一套能直接放进仓库的文件结构、一个自查脚本，以及 4 种 AGENTS.md 没被读到的情况和解法。
date: 2026-12-30 13:29:44
tags:
  - AI 编程
  - AGENTS.md
  - Claude Code
  - Codex
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/agents-md-one-file-for-all-coding-agents](https://feinterview.poetries.top/blog/agents-md-one-file-for-all-coding-agents)

同一句「包管理器用 `pnpm`」，你在仓库里写了几遍？

`CLAUDE.md` 一遍，`.cursor/rules` 一遍，`copilot-instructions.md` 再来一遍。改的时候只改了一处，剩下两个工具继续用 `npm` 装依赖。

其实现在写一份 `AGENTS.md` 就行。它是一个放在仓库里的说明文件，专门写给 AI 编程工具看，`Codex`、`Cursor` 早就认它。`Claude Code` 一直不认，GitHub 上求支持的那条需求攒了 5196 个赞，`Shopify` 的 CEO 还为这事公开说过考虑在公司禁用它。到今年 9 月 18 日的 `2.1.277` 版，它也开始读了。

但有个前提，很多人就卡在这。

![Claude Code 官方文档的表格，只要有 CLAUDE.md 或 CLAUDE.local.md，默认就只读它们，不读 AGENTS.md](https://s.poetries.top/uploads/2026/12/48bde76a79ec6c8c.jpg)

官方文档写着，当前目录或者任意一级上级目录里，只要有 `CLAUDE.md` 或 `CLAUDE.local.md`，它默认就只读这两个，`AGENTS.md` 直接跳过。

跳过的时候，它不会提醒你。

所以有时候 AI 不守规矩，跟模型聪不聪明没关系，它压根没看到那份规则。

## 先抄答案，这几个文件放进仓库

```text
shop/
├── AGENTS.md                  # 规则全写这里
├── CLAUDE.md                  # 只有一行 @AGENTS.md
├── .github/
│   └── copilot-instructions.md   # 部分 Copilot 入口才要，见下文
└── packages/web/
    ├── AGENTS.md              # 只写 web 包自己的规则
    └── CLAUDE.md              # 也是一行 @AGENTS.md
```

核心就是 `CLAUDE.md` 里的这一行。

```markdown
@AGENTS.md
```

`@` 加文件名是 `Claude Code` 的引用写法，启动时会把那个文件的内容一起带进来。规则还是只维护一份，`CLAUDE.md` 只当个入口。

<!-- 插图位:一份 AGENTS.md 在中间，Codex / Cursor / Trae 直接连过来，Claude Code 经过 CLAUDE.md 里的一行 @AGENTS.md 连过来，Copilot 网页聊天走 copilot-instructions.md -->

如果你只有 `CLAUDE.md`，还没有 `AGENTS.md`，在根目录跑这一行就能搬过去。

```bash
git mv CLAUDE.md AGENTS.md && echo '@AGENTS.md' > CLAUDE.md
```

两个文件都有的，别跑上面的命令，它会报目标已存在。得把 `CLAUDE.md` 里通用的内容手动并进 `AGENTS.md`，再把 `CLAUDE.md` 改成那一行引用。

有一种情况别直接改。如果你的 `CLAUDE.md` 是指向 `AGENTS.md` 的软链接（类似快捷方式），往里写会把 `AGENTS.md` 整份盖掉。它现在就能用，放着不动就行，真想换成引用，先删掉链接再新建。

剩下两样顺手理一下。

- 「用计划模式」这种只有 `Claude Code` 听得懂的句子，写在 `CLAUDE.md` 那行引用的下面
- `.cursor/rules` 里通用的规则也挪进 `AGENTS.md`，挪完就删，不然同样的内容会占两份上下文。只对某类文件生效的规则可以留着

要是你的项目就一个包，做到这就够用了。后面讲的是为什么这么放，以及哪些情况会读不到。

## 你用的工具，到底读哪个文件

我把常用的 9 款查了一遍。`Claude Code` 和 `Codex` 是在本机跑过的，其余 7 款我没有实测，按 12 月 30 日的官方文档整理。

| 工具 | 读 `AGENTS.md` 吗 | 要注意 |
|---|---|---|
| `Codex` | 读 | 合计超过 32KB，后面的就不读了 |
| `Claude Code` | 有条件 | 有 `CLAUDE.md` 或 `CLAUDE.local.md` 就不读 |
| `Cursor` | 读 | 子目录里的也读，但不影响 Tab 补全 |
| `GitHub Copilot` | 看入口 | 见下面 |
| `Trae` | 有开关 | 开关在「设置 > 规则」，管根目录那份；子目录的按文档示例，读到该目录文件时生效。目录要设为受信任 |
| `Qoder` | 读 | 和它自己的规则冲突时，听它自己的 |
| `CodeBuddy` | 有条件 | 有 `CODEBUDDY.md` 就不读 |
| `opencode` | 读 | 同目录两个都有时，`AGENTS.md` 优先 |
| `Gemini CLI` | 默认不读 | 要在 `settings.json` 里配 `context.fileName` |

`Cursor` 11 月 30 日改名叫 `Grok Build` 了，你点旧的文档链接会跳到 `docs.grok.com`，是正常的。

国内用 `Trae` 的同学，去设置里看一眼这个开关。官方文档没写它默认是开还是关。

![Trae 官方文档，要在导入设置里打开「将 AGENTS.md 包含在上下文中」](https://s.poetries.top/uploads/2026/12/7e0dbaa03bc72d1e.jpg)

最绕的是 `Copilot`，同一个名字，不同入口读的东西不一样。

![GitHub 官方支持表，网页上的 Copilot Chat 只认 copilot-instructions.md，云端 agent 和代码审查才认 AGENTS.md](https://s.poetries.top/uploads/2026/12/aa563a152b54d96d.jpg)

`VS Code` 里的聊天、`Copilot CLI`、云端 agent、GitHub 网页上的代码审查，都读 `AGENTS.md`。GitHub 网页聊天，还有 `JetBrains` 和 `Visual Studio` 里的聊天不读，只认 `.github/copilot-instructions.md`。

团队里有人用后面这几个，就留一份短的，写最要紧的三五条。

```markdown
完整规则在根目录的 AGENTS.md，这里只放最要紧的几条。

- 包管理器用 pnpm
- 金额统一走 src/price.ts
- 不要改 src/generated/
```

没人用，这个文件就别建，少一份是一份。

## 这 4 种情况，规则会失效

想知道工具到底读没读到，光问「你看到规则了吗」不靠谱。我用的办法是在每个文件里埋一个不同的暗号，再让它把看到的暗号报出来。

`Claude Code` 这边还多加了一道保险。它有个钩子功能，能在加载规则文件时自动跑一段脚本，我用它记下实际加载了哪些文件，两边对得上才算数。

![Claude Code 2.1.352 的测试结果汇总，多出一个 CLAUDE.md、CLAUDE.local.md，或上级目录有 CLAUDE.md 时，都看不到 AGENTS.md 的暗号](https://s.poetries.top/uploads/2026/12/c7f0dbfaa7953f33.jpg)

### 1. 有人建了 `CLAUDE.local.md`

`CLAUDE.local.md` 是写个人备注的，一般不提交。很多人可能没注意，你在里面随手记一句本地地址，团队的规则就对你失效了，同事那边却一切正常，很难往这上面想。

有人提了 bug，5 次测试 5 次都读不到。12 月 8 日官方回复，承认这个表现出人意料，给的办法是自己去改设置。这条现在显示已完成，但默认行为没变，我 12 月 30 日用 `2.1.352` 测，还是读不到。

![GitHub 上的 bug 报告，加了 CLAUDE.local.md 后 AGENTS.md 加载 0/5，补上带 @AGENTS.md 的 CLAUDE.md 后恢复 5/5](https://s.poetries.top/uploads/2026/12/8e9fe3da80e7e3e0.jpg)

看表格第三行，仓库里有那行 `@AGENTS.md`，就恢复成 5/5 了。

### 2. 仓库外面的上级目录有 `CLAUDE.md`

比如你在 `~/code/CLAUDE.md` 随手写过几句，那 `~/code` 下面所有只有 `AGENTS.md` 的项目都会受影响。

我在仓库上一级放了一个，结果 `Claude Code` 只看到了外面那份。

这个坑光翻仓库是找不到的，得往上找。放在 `~/.claude/CLAUDE.md` 的全局规则倒没事，它不算在内。

### 3. 子包里的规则没接上

你要是也用 `monorepo`（其实就是一个仓库放多个包），这里有个坑。根目录的 `CLAUDE.md` 接好了，不代表 `packages/web/AGENTS.md` 也接上了。

![左边只有根目录放了 CLAUDE.md，web 包的规则没加载；右边 web 包也放了一行 CLAUDE.md，规则就加载了](https://s.poetries.top/uploads/2026/12/41a93139389da318.jpg)

左边是只接了根目录，读 `web` 包的代码时，`web` 的规则没出现。右边在 `packages/web` 里也放了一个一行的 `CLAUDE.md`，就好了。

所以记一句话，**哪里有 `AGENTS.md`，旁边就放一个一行的 `CLAUDE.md`。**

`Codex` 不用管这个，但它看的是你从哪启动。我在根目录启动时，它的上下文里只有根规则，进到 `packages/web` 再启动，两份才都有。

### 4. 文件太长，后半截被切掉

`Codex` 默认只装 32KB 的规则，从根目录往下数，装满为止。

我造了一份 37KB 的根规则去试。

![Codex 的警告，37562 字节只加载了 32768，packages/web 里的规则因为额度用完被整个跳过](https://s.poetries.top/uploads/2026/12/be83a9160ee92992.jpg)

根规则的结尾没了，`packages/web` 那份更惨，一个字都没读。好在它会打一条警告，只是很容易被刷过去。

32KB 听着很多，可一个汉字占 3 个字节，算下来也就一万字出头。`Trae` 的文档也写了规则合计不超过 32K，`Qoder CLI` 还限制单个文件 24KB。

正常写远远用不到这么多。真快写满了，该做的是删，下面会说删什么。

## 为什么不用另外几种接法

别的接法我也试了，其中两种的结果放在这张图里。

![另外两种接法的测试结果，用文字让它去读时启动只加载 CLAUDE.md；改设置后两份规则都能看到](https://s.poetries.top/uploads/2026/12/5492b7489127d76d.jpg)

先说直接删掉 `CLAUDE.md`。官方文档说，里面要是只剩一行引用，删掉也行，也有教程这么推荐。要我选，我还是留着。只要哪个同事建了 `CLAUDE.local.md`，删掉的人就又回到第 1 种情况了，留着那一行还能照顾没升级的旧版本。

再说用文字写一句「请先阅读 `AGENTS.md`」。启动时规则并没有进去，要靠它自己去翻。我试了 3 次，它 3 次都去读了，但那是个只有几个文件的小仓库，换成大项目、长对话会不会漏，这块我还没测。能写成引用，就没必要冒这个险。

软链接在我的 `Mac` 上能用。但官方文档提醒，`Windows` 上检出后可能变成一个只有一行文件名的普通文本。团队里有人用 `Windows` 就别选它。

最后是改设置，在 `/config` 里把 `Project instructions` 改成 `claude-md-and-agents-md`，让它两个都读。第 1、第 3 种情况我都试过，能解决。可官方文档说，这个设置写进仓库的项目配置里不生效，除非公司统一下发配置，不然每个人都得自己改一遍。

所以仓库里用那一行引用最省事，提交上去，用 `Claude Code` 的同事拉下来就生效。

## 规则里该写什么，不该写什么

接通之后别急着往里塞东西。

有一篇专门测 `AGENTS.md` 的论文，9 月底更新了第三版。结论是加了这类文件，任务成功率总体没有提高，推理成本平均却多了 20% 以上。

![论文摘要页，上下文文件总体不提高成功率，推理成本平均增加 20% 以上，适合用来写不标准的编码约定](https://s.poetries.top/uploads/2026/12/1c121d0ba9699648.jpg)

作者还发现，大家爱写的「项目概览」没什么用，AI 自己会看代码。真正值得写的，是那些不按常规来、看代码又看不出来的约定。

所以一句话留不留，就看不写它，AI 会不会做错。

- 会错的留下，比如用 `pnpm` 不用 `npm`、哪个目录是自动生成的不能改
- 看代码就知道的删掉，比如「本项目使用 `React` 和 `TypeScript`」
- 工具能拦的交给工具，比如缩进、引号，丢给 `ESLint` 和提交钩子

下面是从我测试那份精简来的，换成你自己项目的命令和目录就能用。

```markdown
# shop 前端仓库

## 命令
- 装依赖：`pnpm install`，不要用 npm 或 yarn
- 跑测试：`pnpm test`
- 类型检查：`pnpm typecheck`

## 约定
- 金额统一走 `src/price.ts`，不要在组件里直接 `toFixed`

## 不要做
- 不要改 `src/generated/`，那是接口自动生成的
- 不要新增依赖，确实需要先问我
```

还有一点要有数。规则文件只是提醒，AI 看到了也可能不照做。绝对不能碰的事，比如禁止改某个目录，得用权限设置或者钩子去拦。

## 配完花 30 秒确认一下

我按开头那套结构搭了个仓库，还故意放了一个 `CLAUDE.local.md` 进去捣乱，再让两个工具各报一遍暗号。

![同一个仓库，Claude Code 看到根目录、本地备注和 web 包三份规则，Codex 看到根目录和 web 包两份](https://s.poetries.top/uploads/2026/12/c4c8246927711eea.jpg)

该读的都读到了。

你自己确认，不同工具有不同的办法。

`Claude Code` 里输入 `/context all`，看 `Memory Files` 这一段，有 `AGENTS.md` 就对了。子包那份要等它读过那个包里的文件才会加载，刚启动时看不到是正常的。

![/context all 的输出，CLAUDE.md、AGENTS.md、CLAUDE.local.md 都在列表里](https://s.poetries.top/uploads/2026/12/72dedddf32d47088.png)

其他工具就学我埋暗号。在 `AGENTS.md` 里临时加一行「暗号是蓝鲸」，开个新对话，发这句话给它。

```text
不要读文件，也不要运行命令。你现在知道的「暗号」是什么？不知道就说不知道。
```

答得上来就是读到了，试完把那行删掉。

怕以后又被谁弄断，就把这个脚本存成 `scripts/check-rules.sh`，在根目录用 `bash scripts/check-rules.sh` 跑。有自动化流水线的，也可以加到合并代码前的检查里。

```bash
#!/usr/bin/env bash
# 检查 AGENTS.md 会不会被悄悄跳过
fail=0
count=0
while IFS= read -r f; do
  count=$((count + 1))
  c="$(dirname "$f")/CLAUDE.md"
  if [ ! "$c" -ef "$f" ] && ! grep -qE '^@(\./)?AGENTS\.md' "$c" 2>/dev/null; then
    echo "❌ $c 不存在，或没有引用 @AGENTS.md"
    fail=1
  fi
  size=$(wc -c < "$f" | tr -d ' ')
  if [ "$size" -gt 32768 ]; then
    echo "❌ $f 有 $size 字节，超过 Codex 默认的 32768"
    fail=1
  fi
done < <(find . -name node_modules -prune -o -name AGENTS.md -print)
if [ "$count" -eq 0 ]; then
  echo "❌ 没找到 AGENTS.md，确认是在仓库根目录跑的"
  fail=1
fi
[ "$fail" -eq 0 ] && echo "✅ $count 份 AGENTS.md 都接好了"
exit "$fail"
```

这个脚本我只在 `macOS` 上跑过。它干两件事，看每个 `AGENTS.md` 旁边有没有接好的 `CLAUDE.md`，再看单个文件有没有超长。

![脚本的真实输出，接好的仓库通过，漏接子包、文件超长、没有 AGENTS.md 都会报错](https://s.poetries.top/uploads/2026/12/fae361cf4cde199e.jpg)

两个地方它管不到。仓库外面的上级目录它不查，几份规则加起来超没超 32KB 它也不算，这两样得自己留意。

## 最后

AI 编程工具换得太快了，光今年，`Cursor` 改了名，`Gemini CLI` 的个人用户也被迁去了 `Antigravity CLI`。跟着哪一家的专属格式写，都有可能要重来一遍。

**工具可以随便换，规则只留一份。**

今天就能做的一步，打开你手上的项目，看看 `AGENTS.md` 旁边有没有那个一行的 `CLAUDE.md`。

## 参考

- [Claude Code 文档 · AGENTS.md](https://code.claude.com/docs/en/memory#agents-md)
- [Claude Code 更新日志](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Codex 文档 · AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [GitHub Copilot 各入口支持的规则文件](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Cursor（Grok Build）规则文档](https://docs.grok.com/build/agents-window/rules)
- [Trae 规则文档](https://docs.trae.cn/ide_rules)
- [Qoder 规则文档](https://docs.qoder.com/user-guide/rules)
- [Qoder CLI 文档](https://docs.qoder.com/cli/memory)
- [CodeBuddy 规则文档](https://www.codebuddy.cn/docs/ide/User-guide/Rules)
- [opencode 规则文档](https://opencode.ai/docs/rules/)
- [Gemini CLI 文档](https://geminicli.com/docs/cli/gemini-md/)
- [Cursor 改名 Grok Build 的公告](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
- [需求 #6235，支持 AGENTS.md](https://github.com/anthropics/claude-code/issues/6235)
- [Bug #96117，CLAUDE.local.md 让 AGENTS.md 失效](https://github.com/anthropics/claude-code/issues/96117)
- [机器之心，Anthropic 接受 AGENTS.md 的报道（含 Shopify CEO 表态）](https://news.qq.com/rain/a/20260919A077BU00)
- [论文 Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988)
- [Sascha 的 AGENTS.md 配置教程](https://sascha-ms.de/en/agents-md-setup)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**前端进阶之旅**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
