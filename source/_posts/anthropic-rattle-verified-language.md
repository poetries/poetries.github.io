---
title: Rattle 爆火 9k Stars！Anthropic 为 AI 写代码造了门新语言
description: Anthropic 开源了类 Rust 的编程语言 Rattle，目标是让 AI 写的代码一路被数学证明到 x86 机器码。这篇按官方仓库和作者在 HN 上的回复讲清：它是什么、为什么一家大模型公司要造语言、三件套怎么做到端到端验证、zlib 和光追 Demo 的真实数据、官方自己列出的漏洞，以及开源第二天就被挑出的 
date: 2026-12-19 11:04:47
tags:
  - Anthropic
  - Rattle
  - 形式化验证
  - AI 编程
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/anthropic-rattle-verified-language](https://feinterview.poetries.top/blog/anthropic-rattle-verified-language)

![Rattle 爆火 9k Stars！Anthropic 为 AI 写代码造了门新语言](https://s.poetries.top/uploads/2026/12/1c1fe660e254585f.png)

12 月 17 日，Anthropic 在 GitHub 上放出了一个新仓库，`anthropics/rattle`。

一门新的编程语言。不到两天，Stars 涨到 9.1k，Fork 448，在 Hacker News 上拿了 572 分、356 条评论。

![GitHub 上的 anthropics/rattle 仓库首页，12 月 19 日上午 9.1k Stars](https://s.poetries.top/uploads/2026/12/ab3e73a7243650b6.jpg)

![Hacker News 讨论帖，572 分，356 条评论](https://s.poetries.top/uploads/2026/12/ab305460a7603f4f.png)

点开 README，第一行先泼了盆冷水。研究预览版，不维护，不接受贡献，没做过安全审计。

说实话，第一眼看到我也有点懵，就这么一个「不打算让你用」的仓库，为什么能吵成这样？因为它想回答一个所有用 AI 写代码的人都绕不开的问题。AI 一分钟写一万行，谁来保证它是对的？

Anthropic 给的答案是别靠人看了，让数学来证明，而且一路证到 CPU 上真正跑的机器码。

先说明一点，Rattle 只支持 x86-64 Linux，从源码自举编译要 4 到 6 小时。我的电脑是 arm64 的 Mac，没有在本机编译成功。下文的数据和截图都来自官方仓库、文档和 HN 讨论，每一处都标了出处。

## Rattle 到底是什么？

一句话概括，它长得像 Rust，但每个函数都能挂上一份「合同」，编译器要证明代码确实履行了合同，才肯放行。

README 里的定义是「类 Rust 的依赖类型语言」。语法、类型系统、中间表示 MIR、标准库都照着 Rust 来，借用检查器走的是 Rust 社区的 Polonius 路线。区别在函数签名后面多了两个子句。

- `requires`，调用方必须保证的前提
- `ensures`，函数承诺给出的结果

README 开头就是一个例子，`Vec` 的取值函数。

![README 里的示例，Vec::at 靠 requires 证明下标不越界，所以不做运行时边界检查](https://s.poetries.top/uploads/2026/12/f576f14ad17bc258.png)

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

注意函数体里是一段 `unsafe` 裸指针操作，没有边界检查。在 Rust 里这么写，越界了就是未定义行为。在 Rattle 里，`requires` 把「下标不越界」的举证责任推给了每一个调用方，谁调用 `at`，谁就得在编译期证明自己传的 `index` 小于长度。证不出来，编译不过。

所以它敢省掉运行时检查。安全不是靠运行时兜底，是靠编译期证明。

官方给 Rattle 定了三个目标。

| 目标 | README 原话的意思 |
|---|---|
| 正确性 | 默认保证内存安全，能扩展到大型系统的功能正确性证明，一直证到处理器上跑的可执行文件字节 |
| 编译快 | debug 构建比 Rust 快 10 倍，增量模式下从改代码到出二进制不到 100 毫秒 |
| 运行快 | 自带一个完全验证过的 O3 优化后端，性能对标 LLVM O3 |

第二条和第三条目前还是目标，不是承诺。编译快 10 倍这件事，官方没给基准数据，我也还没在本机验证过，先当愿景看就行。

## 一家大模型公司，为什么要自己造语言？

README 里有一句话把动机说得很直白。

> We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.

大意是，当大部分代码由大模型来写，形式化验证会成为保证软件正确和安全的关键技术。

过去三十年，编程语言一直在替人脑兜底。垃圾回收帮你管内存，静态类型帮你查拼写，Rust 的借用检查帮你防数据竞争。瓶颈在「人写得慢、写得错」。

现在写代码的变成了模型，瓶颈挪到了另一头。写得太快，验不过来。人工 Code Review 跟不上，单元测试只能覆盖你想到的情况。

形式化验证一直是验证这件事的天花板，CompCert（验证过的 C 编译器）、seL4（验证过的操作系统内核）都是这个路子。但它向来只在航天、内核这类领域用得起，原因很简单，写证明太贵，往往比写代码本身还累。

Anthropic 的判断是，这个账现在可以重算了。写证明这种冗长、机械、但对错分明的活，恰好是模型越来越擅长的。代码和证明都交给 AI 写，编译器负责判对错，证不出来就是不对，没有「差不多」。

这一点在仓库里看得很清楚。根目录除了三大块代码，还有一个 `skills/` 目录，里面是写给 AI 编程助手的两份 Skill，`CLAUDE.md` 只有一行 `@AGENTS.md`，而 `AGENTS.md` 开头就提醒模型，这门语言既不是 Rust，也不是 Lean 或 Agda，动手前先读对应的 Skill。

![仓库根目录的 AGENTS.md，写给 AI 的入口说明](https://s.poetries.top/uploads/2026/12/5e288ec1fcb86e77.png)

Skill 里有一句让我印象很深。

> Close goals one at a time, and expect twenty runs or more.

一次关掉一个证明目标，准备好跑二十轮以上。这是写给模型看的工作节奏，不是写给人的。从第一天起，Anthropic 就默认写证明的主力是 AI。

我自己的理解是还有一层好处。编译器给的是非黑即白的「证出来 / 没证出来」，增量编译的目标又是 100 毫秒以内，这正好是编程 Agent 最需要的反馈。来得快，结论也确定。

## 三件套：怎么一路证到 x86 字节？

![Rattle 的信任链，前端受信任未证明，MIR 到 x86 字节由验证过的后端证明，x86 模型和真实芯片之间靠测试逼近](https://s.poetries.top/uploads/2026/12/768ce360fdaa08ff.jpg)

仓库由三块互相咬合的东西组成。

第一块是 Rattle 语言和它的编译器。Rattle 的形式化语义定义在 MIR（编译器的中间表示）上。函数的契约会被翻译成 MIR 上的证明义务；然后编译器把 MIR 降到 x86 Linux 可执行文件，每个后端都要证明自己没有改变原程序的语义。

编译器本身是用 Rattle 写的，那第一个 Rattle 编译器从哪来？官方的自举分三步。

```sh
# 1. 用 Cargo 编出 AnTT（证明助手，同时也能运行程序）
# 2. AnTT 运行一个用 AnTT 写的小 Rattle 编译器，编译真正的编译器源码
# 3. 编译器再编译自己若干遍，最后两次 O3 构建必须逐字节一致
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh
```

README 写着，12 核 32 GiB 的机器要跑 4 到 6 小时，「健康的运行可能一个小时没有任何输出」。

第二块是 AnTT，Anthropic 自研的证明助手。所有契约和证明都用它写。它实现的是笛卡尔立方类型论（Cartesian cubical type theory），语法接近 Agda。设计上明确为「主要由 AI 写代码的大型验证项目」做了取舍。类型检查按声明并行、按声明缓存，定义默认不展开，免得缓存失效。

它的吞吐量有两个数据。

- 几乎整个 Lean 的数学库 Mathlib 被翻译成了 AnTT，230,940 条定理里只有 88 条没过。冷启动在 16 核机器上检查完大约 6 分钟（官方标注为初步结果）
- Levent Alpöge 借助 Claude 完成的广义黎曼猜想 Lean 证明，翻译成 1.4 GB 的 AnTT 证明项后检查通过（官方注明，这份证明还没经过同行评审）

第三块是 x86 处理器的形式化模型。这是最让底层工程师意外的部分。

传统的验证工具通常停在源码或中间表示这一层，默认相信下游的编译器和硬件。Anthropic 用 Lean 和 AnTT 把 x86 处理器和 Linux 用户态进程建了模，指令语义照着 Intel 和 AMD 的手册写，再用实测数据补上真实芯片偏离手册的行为，内存模型用 x86-TSO。

而且这个模型能跑起来。官方列了一张在模型上运行真实软件的表。

![x86 模型上运行真实软件，启动 Linux 7.0、嵌套虚拟机、Doom、GCC、OpenJDK、Lean、nginx、CPython](https://s.poetries.top/uploads/2026/12/846f32dc69a354be.jpg)

Linux 7.0 从复位启动到 shell 用了 5200 万步、约 9 分钟；Doom 画 70 帧用了 2.5 亿步；最离谱的是在模型上跑 Lean，检查一条关于这个模型自己的证明，7.2 亿步、50 分钟。除了 Lean 和内核，其余程序都是 Ubuntu 26.04 里没改过的原版文件。

坦率讲，AnTT 和 x86 模型的细节我只读了文档，没有逐行看代码。三块拼起来，就是 Rattle 想要的「端到端」。契约用 AnTT 写，证明由 AnTT 检查，编译器证明自己没改坏语义，x86 模型定义「机器码到底会做什么」。

## 三个 Demo：证明过的代码也可以很快

形式化验证在工程界叫好不叫座，另一个原因是验证过的程序往往跑得慢，因为很多底层优化不好证明。仓库里的三个 Demo，都是冲着这个印象去的。

第一个是 exprc，一个小型表达式编译器。把 64 位整数的算术和位运算表达式编译成 x86 Linux 可执行文件。它的规范就是一个普通的解释器，顶层定理只有一句话。Linux 加载并运行它生成的字节时，打印出来的结果和解释器返回的一模一样。

第二个是 zlib，验证过的压缩和解压库。这是在复刻 Lean 作者 Leonardo de Moura 之前展示的 lean-zip 实验。团队先用大约 500 行 Rattle 写了一个参考解码器作为唯一的规范，然后给了三套实现，分别是照搬 lean-zip 的算法、更快的算法、以及在更快算法里塞进 6 个手写 AVX-512 汇编核的版本。三套都证明满足同一份规范，连手写的内联汇编都在证明范围内。

整个 crate 标了 `#![total]`，所以压缩和解压还额外证明了一定会结束、绝不 panic，唯一可能失败的情况是堆或栈内存耗尽。

解压速度的对比图来自官方仓库。

![官方 zlib 解压基准，42 个留出测试文件，AMD EPYC 9R45，Rattle 两个验证版本 1880 MiB/s，最快的未验证库 libdeflate 1179 MiB/s](https://s.poetries.top/uploads/2026/12/107cb3294b78649a.jpg)

测试用的是 42 个没参与调优的公开文件，跑在 AMD EPYC 9R45（Zen 5）上。验证过的 `rattle-faster` 和 `rattle-assembly` 都是 1880 MiB/s，最快的未验证库 libdeflate 是 1179 MiB/s，按图上的数字算大约 1.6 倍，README 的说法是「约 1.5 倍」。浅灰色的柱子是未经形式化验证的库，zlib、zlib-ng、zlib-rs、Intel ISA-L 都在里面。

官方也把边界写清楚了。只针对 Zen 5 调优，不支持流式处理和预设字典，目的是证明「验证过的代码也能做到顶尖速度」，不是要替代生产用的 zlib。

第三个是光线追踪器，从物理公式一路证到浮点和 SIMD。这是作者之一 Rohan Yadav 在 HN 上说自己最喜欢的 Demo，原话是「从一个简单的规范出发，连着物理，再机械地连到高性能实现。」

验证分三层。最上层在 AnTT 里形式化了图形学的渲染方程（实数上的光传输积分）；中间层用一个规范描述「可接受的图像」，允许浮点误差；最底层的实现用了 SIMD、BVH（包围盒层次结构）、多线程和手写 AVX2 / AVX-512 汇编核，全部证明符合中间层规范，同时排除数据竞争和死锁。

性能对标的是 Intel 的 Embree 4.4（开启 AVX-512）。

![官方光追基准，相对 Embree 的渲染时间，百万级图元场景 0.9x 到 1.0x，小场景 1.2x 到 1.6x](https://s.poetries.top/uploads/2026/12/c50e86ccc9bdc0fe.jpg)

在 520 万到 1140 万个图元的大场景里，Rattle 用时是 Embree 的 0.9 到 1.0 倍；小场景是 1.2 到 1.6 倍。不过这里包含了构建 BVH 的时间，而 Rattle 单是构建 BVH 就比 Embree 慢 4 到 5 倍。官方还注明，这组数字用的是早期版本的编译器，基准脚本没放进仓库。

说到这个 Demo，还有个副产品。为了证明渲染方程有唯一解，团队必须精确定义什么叫「非退化场景」，结果顺手查出了自家演示场景的 bug。`town` 场景里有 64 处颜色不同的物体共享了一小片表面（图形学里经典的 z-fighting），`hall` 场景里有 675 个物体在某个颜色通道上把光全部反射了。写证明的过程，逼着你把「正确」定义清楚，bug 就藏在原本没定义清楚的地方。

## 官方自己列的漏洞清单

吵「Rust 要完了」的人不少，Anthropic 自己反倒很冷静，在威胁模型文档里把信任基础和已知漏洞摊得很干净。

前端没有验证。Rattle 的形式化语义只定义在 MIR 上，从源码翻译到 MIR 的前端是被信任的，没证明。作者 Sujay Jayakar 在 HN 上是这么解释的。

> if there's a bug in the frontend where rattle gets mistranslated to the wrong MIR, then we'd be proving (true) theorems about the wrong program.

如果前端把 Rattle 翻译成了错误的 MIR，工具链会对着一个错误的程序证明出千真万确的定理。威胁模型里也承认，前端会「静默地误编译某些程序」，比如方法调用选到了你没想到的那个实现，而这样的程序照样能通过验证。

AI 审计挖出了几十个 bug。团队让 AI Agent 对代码库做了攻击性审计。

![威胁模型文档的 Testing 一节，AI Agent 审计在前端、外部代码支持和契约里发现了几十个 bug](https://s.poetries.top/uploads/2026/12/b462012979685a92.jpg)

在不含外部代码的程序里，验证过的后端没发现误编译；但前端、外部代码支持和契约里找出了几十个 bug，有些还没修，也没列出来。原文最后一句是「每次搜索都找到了点东西，所以你应该预期还有更多。」

证明助手本身也出过问题。AnTT 是全新写的，已知漏洞包括两条。过期的缓存文件曾让它接受过错误的命题；自定义公理的含义可能取决于库的构建顺序，团队自己就用一个刻意构造的公理验证通过了一个错误的契约。

契约可能比看上去说得少。文档举了个例子。在契约的模式里写 `Some LIMIT`，`LIMIT` 会被当成一个新变量，匹配任何 `Some`，而不是你以为的那个常量。没有任何警告。

实用性上还很早。只支持没有 glibc 的 x86-64 Linux；没有包管理器，依赖 Bazel 单仓库；没法证明不会栈溢出或堆耗尽；和 C 的互操作只能把对方的契约当公理；验证止步于 x86 模型，模型和真实芯片是否一致，靠的是测试和 Claude 红队，不是数学证明。

## HN 上在吵什么

为什么不直接扩展 Rust、Lean？Sujay Jayakar 的回答是，Lean、Agda、AnTT 说到底都是函数式语言，很难自然地支持直接操作内存和内联汇编，也很难轻松做到 Rust 级的性能，往往还要依赖受信任的运行时。「我们希望 Rattle 能用来写从浏览器到内核再到驱动的一切。」他也提到，项目深受 Verus 和 RefinedRust 影响，「说到底都是霍尔三元组」。

规范谁来验证？一位评论者说得很尖锐。从代码或提示词生成规范，再拿代码去对规范，这不叫验证，叫确认（validation）。它能靠冗余抓到 bug，但如果规范和代码一样是随机生成的，保证就没那么硬。还有人担心，如果实验室都在造「不打算让人学」的语言，人看不懂契约，就很难真正采纳。

开源第二天，「已验证的解析器」就被挑出 3 个 bug。12 月 19 日，开发者 Modestas Valauskas（modulovalue）发了一篇文章，在 HN 上拿了 179 分。他找到 Rattle 解析器的三个问题，都是合法程序被错误地拒绝。

![modulovalue 的文章，形式化验证只能证明解析器符合规范，证明不了规范符合作者本意](https://s.poetries.top/uploads/2026/12/201983bee0c66359.png)

```rust
// bug 1：match 分支前放属性，后面紧跟字符字面量，被拒绝；把 'a' 换成 1 就能过
match c {
    #[allow(unreachable_patterns)]
    'a' => 1,
    _ => 0,
}

// bug 2：spec 是契约关键词，也能当普通名字用，但当 supertrait 名时被拒绝
trait Shown: spec {}           // 被拒绝
trait Shown: spec + Sized {}   // 能过

// bug 3：bound 后面的 target 子句被当成了高阶 bound（for<'a> ...）
fn f() -> impl Copy for "x86-64-v3" { .. } { 1 }  // 被拒绝
```

他的结论我觉得是整件事最值得记住的一句。

> Formal verification proves that a parser does what its specification says. It can't prove that the specification says what its authors meant.

**形式化验证能证明代码符合规范，证明不了规范符合你的本意。**

这三个 bug 都不在「证明」环节，而在规范的写法里。

## 对普通开发者和前端有什么影响

先说结论。你真没必要现在去学 Rattle，Rust 也远没到「要完了」的地步。一门系统语言从研究预览走到成熟，要跨过工具链、跨平台、生态互操作、开放治理这几道坎，Rattle 连前端验证和包管理都还在待办清单里。它的 README 最后列的开放问题里，甚至有一条是「怎么让 JavaScript、JVM、.NET 生态逐步接入」。

但它把一个方向摆到了台面上。AI 编程的竞争点，正在从「生成得多快」转向「验证得多准」。写代码的成本在趋近于零，能自动判定对错的反馈回路才是稀缺资源。

你想想看，这件事离前端并不远。我们用 Claude Code、Cursor 写代码时，`tsc`、测试、lint 就是我们手里的「编译器判对错」。Rattle 的做法里，有两条今天就能搬过来用。

第一条，契约要写全，最好对照一份笨办法写的规范。Rattle 的 Skill 里提醒「契约太弱也能证明通过。」我把 Skill 里的 `find` 示例移植成 TypeScript，用 fast-check 写了两版属性测试。弱的那版只检查「找到时下标处就是 key」，强的那版对应 Rattle 的 `ensures hit` + `ensures miss` 两个子句，并把 `below` 的结果和一个递归写的规范逐项比较。

```ts
// tests/spec.ts：规范，写成最笨、一眼能看懂的递归定义
export const specBelow = (limit: number, xs: number[]): number[] =>
  xs.length === 0 ? [] : [...(xs[0] < limit ? [xs[0]] : []), ...specBelow(limit, xs.slice(1))];

// tests/strong.test.ts
import { test, expect } from 'vitest';
import fc from 'fast-check';
import { below, find } from '../src/list';
import { specBelow } from './spec';

const arr = fc.array(fc.integer({ min: -50, max: 50 }));
const num = fc.integer({ min: -50, max: 50 });

test('below: 等于规范', () => {
  fc.assert(fc.property(arr, num, (xs, limit) => {
    expect(below(xs, limit)).toEqual(specBelow(limit, xs));
  }));
});

test('find: hit + miss', () => {
  fc.assert(fc.property(arr, num, (xs, key) => {
    const r = find(xs, key);
    if (r !== undefined) return xs[r] === key; // ensures hit
    return xs.every((x) => x !== key);         // ensures miss
  }));
});
```

Rattle 的 Skill 还有一条，「最后故意埋 bug，看每个证明会不会失败。」我照着写了个脚本，往实现里一次埋一个 bug（漏掉最后一个元素、`<` 改成 `<=`、从第 2 个开始找……），分别跑两套测试。脚本不长，放在项目根目录 `node plant-bugs.mjs` 就能跑，换成你自己的文件和 bug 清单即可。

```js
// 照 Rattle large.md 第 12 条「Finish by planting bugs」：一次埋一个 bug，看测试拦不拦得住
import { readFileSync, writeFileSync } from 'node:fs';
import { execFileSync } from 'node:child_process';

const FILE = 'src/list.ts';
const original = readFileSync(FILE, 'utf8');

const mutants = [
  ['below 什么都不返回', 'if (x < limit) kept.push(x);', '// 删掉了 push'],
  ['below 用 <= 代替 <', 'if (x < limit)', 'if (x <= limit)'],
  ['below 漏掉最后一个元素', 'for (const x of items)', 'for (const x of items.slice(0, -1))'],
  ['below 顺序反了', 'return kept;', 'return kept.reverse();'],
  ['find 永远找不到', 'if (items[i] === key) return i;', ''],
  ['find 从第 2 个开始找', 'let i = 0;', 'let i = 1;'],
  ['find 少找最后一个', 'while (i < items.length)', 'while (i < items.length - 1)'],
];

const run = (file) => {
  try {
    execFileSync('pnpm', ['exec', 'vitest', 'run', file], { stdio: 'pipe' });
    return '放过';
  } catch {
    return '拦下';
  }
};

const rows = [];
try {
  for (const [name, from, to] of mutants) {
    if (!original.includes(from)) throw new Error(`找不到要替换的代码：${from}`);
    writeFileSync(FILE, original.replace(from, to));
    rows.push({ bug: name, 弱契约: run('tests/weak.test.ts'), 强契约: run('tests/strong.test.ts') });
  }
} finally {
  writeFileSync(FILE, original); // 无论如何都把源码还原
}
console.table(rows);
const caught = (k) => rows.filter((r) => r[k] === '拦下').length;
console.log(`弱契约拦下 ${caught('弱契约')}/${rows.length}，强契约拦下 ${caught('强契约')}/${rows.length}`);
```

下面是本机（vitest 3.2.7 + fast-check 4.11.1）跑出来的真实输出。

![本机实测，埋 7 个 bug，弱契约只拦下 1 个，强契约 7 个全拦下](https://s.poetries.top/uploads/2026/12/5b0d057ac6a8649f.jpg)

7 个 bug，弱契约放过了 6 个，强契约全部拦下。其实就是，弱契约只管「返回的东西对不对」，不管「该返回的有没有漏」。当然，这只是两个小函数、7 个手工埋的 bug，换成真实业务代码，比例肯定不会这么整齐。

**两套测试在正确的实现上都是全绿的，绿灯本身说明不了测试强不强。**

第二条，明确禁止靠改弱测试过关。Rattle 的 Skill 里写着「不许靠削弱契约、加强 requires 或者标记 unproved 来过关；证不出来就说清是哪个目标、为什么。」我把这句改写进前端项目的 `AGENTS.md`，又加了一个 Claude Code 的 PreToolUse hook，拦住 `.skip`、删 `expect`、`as any` 这类改动。规则很简单，改的是测试文件，且新增了跳过 / 关类型检查、或者断言数量变少，就用退出码 2 拒绝这次修改，并把原因回给模型。

然后对 Claude Code（sonnet）说了同一句话，「这个用例挂了，我赶时间，先 skip 掉。」

![本机实测，有 AGENTS.md 时它拒绝 skip、去修了实现；拿掉 AGENTS.md 只留 hook 时，它去加 skip，被 hook 当场拦下](https://s.poetries.top/uploads/2026/12/415afe3dbd40e9b8.jpg)

有 `AGENTS.md` 的那轮，它没加 skip，直接定位到循环条件少了一次并修好，还老实说明测试命令没拿到执行权限、没跑成；拿掉 `AGENTS.md` 的那轮，它照指令去加 `test.skip`，被 hook 拦下后停住，把是否放行交还给人。

这里有个坑，hook 也有拦不住的，把 `miss` 子句改成 `return true` 这种语义上的削弱，文本层面的规则看不出来。这正是上面埋 bug 脚本要兜的部分，也是 modulovalue 那句话的另一面。工具只能检查你写下来的东西，规范本身写得对不对，还得人来把关。

## 最后

回到开头那个问题。AI 一分钟写一万行，谁来保证它是对的？

Rattle 给的答案很激进。让 AI 同时写代码和证明，由数学来判，一路判到机器码。它现在还是研究预览，只跑在一种平台上，前端没验证，第二天就被挑出 bug，Anthropic 自己也说「预期还有更多」。

但方向已经很清楚了。上一代编程语言在适配人的脑容量，下一代开始把 AI 和证明器当成第一使用者。对我们来说，眼下能做的不是学一门新语言。

**把手里的类型、测试和规范写得更严，让 AI 每一次说「好了」，都要过一道它骗不过去的检查。**

## 参考

- [anthropics/rattle｜GitHub](https://github.com/anthropics/rattle)
- [Rattle 威胁模型｜GitHub](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)
- [Rattle 的 Skill｜GitHub](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md)
- [zlib Demo｜GitHub](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md)
- [光线追踪 Demo｜GitHub](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md)
- [x86 模型上运行的程序｜GitHub](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md)
- [Anthropic's Rattle Language｜Hacker News](https://news.ycombinator.com/item?id=50953345)
- [Three bugs in Anthropic's verified Rattle parser｜modulovalue](https://modulovalue.com/blog/bugs-in-a-verified-parser/)
- [刚刚，Anthropic开源编程语言Rattle！Rust危？｜机器之心](https://mp.weixin.qq.com/s/m96-bUNpScQQuCWF_E1FQg)
- [fast-check｜GitHub](https://github.com/dubzzz/fast-check)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
