---
title: Next.js 正式告别 Webpack，老项目怎么迁
description: Next.js 17 将在 2027 年初移除 Webpack，只留 Turbopack。这篇给一个能直接跑的自查脚本、一张插件替代表和改好的配置，并实测了两种打包器的构建耗时，以及构建成功但结果不对的两个坑。
date: 2026-12-29 12:28:33
tags:
  - Next.js
  - Webpack
  - Turbopack
  - 前端工程化
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/nextjs-17-removes-webpack-turbopack-migration](https://feinterview.poetries.top/blog/nextjs-17-removes-webpack-turbopack-migration)

![Next.js 正式告别 Webpack，老项目怎么迁](https://s.poetries.top/uploads/2026/12/f7b8c59a5b9a27e1.jpg)

`Next.js` 官宣了，2027 年初发布的 `Next.js 17` 会移除 `Webpack`，以后只剩 `Turbopack` 一个打包器。官方说近一个月里，`Next.js 16` 有 90.4% 的生产构建已经跑在它上面了。

![官方统计，近一个月 Next.js 16 有 90.4% 的生产构建、91.0% 的开发会话在用 Turbopack](https://s.poetries.top/uploads/2026/12/632d3dafa34aeba3.png)

如果你的 `next.config.js` 里还躺着一段没人敢删的 `webpack()`，这次躲不过去了。

先说结论。已经在 16 上、没加过 `--webpack` 也没写 `webpack()` 的，你早就换完了，什么都不用做。加了参数但没有自定义配置的，多半删掉就行。

用了 `Webpack` 插件的要当心，**最麻烦的情况是构建一路绿灯，结果却悄悄不对了**，我在 demo 里就撞上了两回。

下面有一个自查脚本，跑一下就知道你属于哪种。

![Next.js 官方公告，Next.js 17 将在 2027 年初把 Turbopack 作为唯一打包器并移除 webpack 支持](https://s.poetries.top/uploads/2026/12/2a9c22ef7af5952b.jpg)

## 谁最该着急？还在用 15 和更老版本的人

按官方公告，`Next.js 16` 会在 17 发布后至少再维护 18 个月，一直到 2028 年底。所以已经在 16 上的项目，时间很充裕。

急的是 `Next.js 15`。

官方支持政策页写着，15 的安全更新只发到 2027 年 1 月 31 日，离现在就一个月。14 和更早的版本，已经列在不再支持那一栏了。

![Next.js 官方支持政策页，Next.js 15 的安全更新只到 2027 年 1 月 31 日](https://s.poetries.top/uploads/2026/12/a6be0d70f8f72ba8.png)

而从 16 开始，`next build` 默认就用 `Turbopack`。你从 15 升上来，又留着 `webpack()` 配置，第一次构建就会报错。

要我选，我会分两步走。先升到 16，构建命令带上 `--webpack`，打包器先不动，把安全更新接住。等升级稳了再换打包器，两件事混在一起，出了问题很难查。

不过 16 本身也有破坏性改动，动手前先对一遍这几条。

- `Node` 最低要 20.9
- `params`、`cookies()`、`headers()` 这些不能再同步读，要加 `await`
- `next lint` 没了，`next build` 也不再顺带做检查，要单独跑 `ESLint`
- 用了并行路由的，每个插槽都要有 `default.js`，不然构建失败

官方有自动升级命令 `npx @next/codemod@canary upgrade 16`，能改掉一部分，剩下的对着升级指南手动补。命令里写死 16，别用 `latest`，不然 17 发布后可能直接跳过去。它问要不要启用 `Turbopack` 时，先选否。

## 换过去到底快多少

官方拿同时跑过两种打包器的项目做了对比，总构建时间的中位数，4 核机器少 70%，8 核少 75%，30 核最多少 85%。

![官方对比图，同样核数下 Turbopack 的总构建时间在 4 核、8 核、30 核机器上分别少 70%、75%、85%](https://s.poetries.top/uploads/2026/12/a759f6e6266b8ae9.png)

这是官方自己的数据，我也跑了一遍。搭了个 61 页的项目，装上 `MUI`、`recharts`、`lodash-es` 这些常见依赖，两种打包器交替着各冷构建 8 次。机器是 12 核的 `M2 Pro`，跑的时候还开着别的程序。

![61 个页面冷构建 8 轮，webpack 中位数 14.9 秒，Turbopack 中位数 5.85 秒，其中第 3 轮 Turbopack 是 14.8 秒](https://s.poetries.top/uploads/2026/12/b09331f93a0833a9.jpg)

中位数从 14.9 秒降到 5.85 秒，少了约 61%。

图里第 3 轮有个 14.8 秒，我没删。那轮编译只花了 2.7 秒，多出来的时间在编译之外，具体原因我也没查出来。

产物也小了一些，全站 `JS` 压缩后加起来从 557 KB 到 430 KB。不过这只是我这个 demo 的结果，你的项目得自己量。

## 先跑这个脚本，看你属于哪种

先认两个词。`loader` 负责转换单个文件，比如把 `SVG` 变成组件，多半能接着用。插件能插手整个构建过程，只能找替代。脚本主要就是帮你分清这两样。

光搜 `next.config.js` 不够。很多库会包一层你的配置，再偷偷塞个 `webpack()` 进去，你自己的文件里根本看不到。

所以我让脚本去读 `Next.js` 算完之后的最终配置。在 `next.config` 所在的目录存成 `check-webpack.mjs`，执行 `node check-webpack.mjs`。

```js
import fs from 'node:fs'
import path from 'node:path'
import { createRequire } from 'node:module'

const root = process.cwd()
const require = createRequire(path.join(root, 'package.json'))
const read = (f) => (fs.existsSync(f) ? fs.readFileSync(f, 'utf8') : '')
const pkg = JSON.parse(read('package.json'))
let flagged = false
const flag = (msg) => { flagged = true; console.log(`[参数] ${msg}`) }

// 1. 脚本、CI、Dockerfile 里有没有写死 webpack
const ci = fs.existsSync('.github/workflows')
  ? fs.readdirSync('.github/workflows').map((f) => `.github/workflows/${f}`)
  : []
for (const [name, cmd] of Object.entries(pkg.scripts ?? {}))
  if (/--(custom-)?webpack\b/.test(cmd)) flag(`scripts.${name}: ${cmd}`)
for (const f of [...ci, 'Dockerfile', '.gitlab-ci.yml', 'server.js', 'server.ts'])
  if (/--(custom-)?webpack\b|webpack:\s*true/.test(read(f))) flag(f)

// 2. 读最终配置，包装函数加的 webpack() 也能查到
const loadConfig = require('next/dist/server/config').default
const config = await loadConfig('phase-production-build', root)
const hasWebpack = typeof config.webpack === 'function'
console.log(`[配置] 最终配置里${hasWebpack ? '有' : '没有'} webpack()`)

// 3. 列出配置文件里直接写的插件和 loader
const file = ['js', 'mjs', 'ts'].map((e) => `next.config.${e}`).find((f) => fs.existsSync(f))
const src = file ? read(file) : ''
const plugins = [...src.matchAll(/new\s+([\w.]*(?:Plugin|GenerateSW|InjectManifest))\b/g)].map((m) => m[1])
const loaders = [...src.matchAll(/['"]([@\w/-]*(?:-loader|svgr\/webpack))['"]/g)].map((m) => m[1])
if (plugins.length) console.log(`[插件] ${[...new Set(plugins)].join('、')}`)
if (hasWebpack && loaders.length) console.log(`[loader] ${[...new Set(loaders)].join('、')}`)

console.log('结论：' + (
  !hasWebpack ? (flagged ? '删掉 --webpack 就能试' : '没查到 webpack 依赖')
    : plugins.length ? '先给插件找替代'
    : loaders.length ? '搬 loader，再人工看一遍 webpack() 里还有什么'
    : '没列出插件和 loader，先看 webpack() 或包装函数里写了什么'
))
```

我拿两个 demo 跑了一遍，输出长这样。

![自查脚本的真实输出，左边的项目删掉参数就能试，右边的项目有 DefinePlugin 和 CopyPlugin 要先找替代](https://s.poetries.top/uploads/2026/12/a75a8e9a6192f1ae.jpg)

用之前注意三点。

- 它会真的执行你的 `next.config`，只在信得过的项目里跑
- 包装函数内部用了哪些插件，它列不出来，看到「有 `webpack()`」却没列插件，得去翻那个库的文档
- 它借用了 `Next.js` 的内部文件，我只在 16.5.3 上跑通过，别的版本不保证。`CI` 配置放在仓库根目录的 `monorepo`，那部分要自己搜

<!-- 插图位 决策流程图，跑脚本 → 没参数也没 webpack() → 不用动；只有参数 → 删 --webpack；有 webpack() 但没列出插件和 loader → 先查清它干了什么；有 webpack() 只有 loader/别名 → 搬到 turbopack 配置；有插件 → 查替代表 → 有替代就换，没替代就留在 Next.js 16（维护到 2028 年底） -->

## 只有 `--webpack` 的，删掉就行

官方统计，还在用 `Webpack` 的开发会话里，超过一半没有任何自定义配置。大概率是当年图省事加了个参数，后来谁也没去动。

这种最省心。升到 16.5，把脚本里的 `--webpack` 删掉，跑一次构建，日志第一行出现 `(Turbopack)` 就算换过来了。

`CI` 和 `Dockerfile` 里的也别漏。

## 报错提示里，藏着最容易踩的坑

有自定义配置的项目，直接删参数会看到这个。

![删掉 --webpack 后的报错，提示可以加一个空的 turbopack 配置来消除错误](https://s.poetries.top/uploads/2026/12/7c6f3c9f399d566c.jpg)

注意最后几行，它说很多应用不用配置也能跑，加个空的 `turbopack: {}` 就能消掉报错。

加了它，`Turbopack` 会直接忽略你的 `webpack()`，里面的插件一个都不会跑。

有别名或 `loader` 的项目，忽略之后多半会接着报错，反而容易发现。最危险的是只用了插件的项目。

我另外建了一个这样的 demo，只用 `CopyPlugin` 把离线缓存用的 `sw.js` 复制到 `public`，照提示加上空配置，结果是这样。

![同一个项目，webpack 构建后 public 里有 sw.js，加了空 turbopack 配置后构建成功但 public 是空的，日志有删减](https://s.poetries.top/uploads/2026/12/8b4241dfedd4c806.png)

退出码是 0，文件没了。

放到线上，新用户用不了离线功能，老用户可能一直停在旧缓存上，而 `CI` 从头到尾都不会红。

`GitHub` 上有个叫 `Disscount` 的项目，早就在仓库里记过这个风险，直接换回普通的 `next build`，会悄无声息地停止生成离线脚本。他们后来把这一步单独拎出来，放在构建之后跑，换了过去，也在开发环境验证过。作者记录的构建时间从 5 分 45 秒降到 2 分 39 秒，不过同一次还升级了 `React` 和 `Sentry`，不能全算在 `Turbopack` 头上。

所以 `turbopack: {}` 只适合一种情况，你确认过 `webpack()` 里的东西全都不需要了。

## 配置怎么搬，直接看前后对比

回到前面报错的那个项目，它是比较典型的四件套，别名、`SVG` 转组件、注入版本号、复制文件。

```js
// 之前
const path = require('node:path')
const CopyPlugin = require('copy-webpack-plugin')

module.exports = {
  webpack(config, { webpack, isServer }) {
    config.resolve.alias['@icons'] = path.resolve(__dirname, 'src/icons')
    config.module.rules.push({ test: /\.svg$/, use: ['@svgr/webpack'] })
    config.plugins.push(
      new webpack.DefinePlugin({ __APP_VERSION__: JSON.stringify('1.4.0') })
    )
    if (!isServer) {
      config.plugins.push(new CopyPlugin({
        patterns: [{ from: 'static/sw.js', to: path.resolve(__dirname, 'public/sw.js') }],
      }))
    }
    return config
  },
}
```

搬完是这样，`sw.js` 直接放进 `public` 目录，不用再复制。要是它以前写在 `.gitignore` 里，记得移出来提交，不然 `CI` 上还是没有。

```js
// 之后
module.exports = {
  compiler: {
    define: { __APP_VERSION__: '1.4.0' },
  },
  turbopack: {
    resolveAlias: { '@icons/*': './src/icons/*' },
    rules: {
      '*.svg': {
        condition: { not: 'foreign' }, // 跳过 node_modules
        loaders: ['@svgr/webpack'],
        as: '*.js',
      },
    },
  },
}
```

`@svgr/webpack` 还是原来那个包，大部分 `loader` 都能这样接着用，前提是选项里没有函数和正则，这两种传不过去。别名要记得带 `/*`，不带的话只匹配 `@icons` 本身，`@icons/logo.svg` 会找不到。

版本号那行藏着第二个坑。`DefinePlugin` 的习惯是给字符串套一层 `JSON.stringify`，搬到 `compiler.define` 时必须去掉。

![保留 JSON.stringify 时页面里的版本号多了一对引号，直接写值则正常，两次构建都成功](https://s.poetries.top/uploads/2026/12/76519e5fb69d1789.png)

不去掉，构建照样成功，页面上的版本号会多一对引号。要是你注入的是接口地址，那请求地址就是错的。

## 常见插件换成什么

`Turbopack` 不支持 `Webpack` 的插件接口，官方迁移指南写得很明确。插件没法搬，只能找替代。

说到这个，常见的我整理成了一张表，建议先存着。

| 你在用的 | 换成 | 留意 |
|---|---|---|
| `DefinePlugin` | `compiler.define` | 去掉 `JSON.stringify`，数字和布尔值要 16.2.4 起 |
| `CopyWebpackPlugin` | 放进 `public`，或构建前用脚本复制 | 检查线上地址能不能访问 |
| `@next/bundle-analyzer` | `next analyze`，16.4 起可用 | 旧插件不再出报告 |
| `ESLintWebpackPlugin` | 在 `CI` 里单独跑 `ESLint` | 别让检查跟着插件一起消失 |
| `ProvidePlugin` | 在文件里老实写 `import` | 找全用到的地方 |
| `@sentry/webpack-plugin` | `@sentry/nextjs` 的 `withSentryConfig` | 确认线上报错还能还原源码 |
| `next-pwa`、`Workbox` 插件 | 构建后单独跑一步 `Workbox` | 实际断网试一次 |
| `@serwist/next` | `next build` 之后跑 `serwist build` | 注册代码要自己写 |
| `ts-loader` | 普通用途直接删，用内置编译 | 有自定义转换的要保留 |
| `babel-loader` | 直接删，项目里的 `Babel` 配置会自动识别 | 确认自定义插件还在生效 |
| `raw-loader` | 规则里写 `type: 'text'`，16.4 起可用 | 老版本继续用，规则里加 `as: '*.js'` |
| `resolve.fallback` 的 `fs: false` | `resolveAlias` 里写 `fs: { browser: false }` | 16.4 起可用 |

前三行我在 demo 里跑过。`@serwist/next` 那行参考了 `Disscount` 的做法，其余按官方指南整理，都还没逐个验。

## 这几种，已经有人卡住了

官方开了个帖子，专门收集大家被什么卡住。目前三条回复，都挺具体。

![Next.js 官方讨论帖，开发者列出卡住迁移的插件，包括 webpack-subresource-integrity 和 StyleX 的插件](https://s.poetries.top/uploads/2026/12/f650a43fbf4b78d8.jpg)

- 用 `Pages Router`，靠 `webpack-subresource-integrity` 给动态脚本加完整性校验的
- 用 `StyleX` 专用插件抽样式的，换成走 `PostCSS` 的方案在大仓库里太慢，偶尔还会爆内存
- 自己加了额外打包入口、还要和页面共享代码块的，这个项目还停在 13，仍在想办法升

如果你已经在 16，又卡在类似的地方，先留着别硬搬。顺手去帖子里说一声，官方说会按这些反馈决定 17 之前先补什么。

也别指望绕道 `Rspack`。它接入 `Next.js` 靠的正是 `Webpack` 这条通道，`Rspack` 仓库 12 月 23 日已经提了 PR 删掉 `Next.js` 接入指南，现在也合并了。

留在 16 的话，继续用 `--webpack` 就行。想换更新的 `Webpack` 版本才需要 `--custom-webpack`，说实话这个我在最小项目上没跑通，原因也没查清，要用的话早点试。

## 到底什么时候动手

| 你的情况 | 建议 |
|---|---|
| 15 或更早 | 尽快先升到 16，15 的期限是 1 月 31 日，可以先带着 `--webpack` |
| 16，没查到 `webpack` 依赖 | 已经换完了，不用动 |
| 16，只加了 `--webpack` 参数 | 现在就删参数，出问题还能加回来 |
| 16，只有别名和 `loader` | 开个分支，照上面的对比搬 |
| 16，有插件，表里能找到替代 | 17 发布前逐个换，每换一个就验一次功能 |
| 16，插件没有替代 | 留在 16，最晚 2028 年底前解决 |

只要你打算动手，就先用 `next build --webpack` 留一份基线，把 `public` 里的文件和关键页面记下来。换的时候重新克隆一份代码再跑，别在原目录里接着构建，不然上次生成的 `sw.js` 还留在那儿，看着什么都没少。

趁现在还在 16，两个打包器都能用，搬坏了随时能退。等到 17，这条退路就没了。

官方迁移指南里也提醒，光构建通过不能证明运行起来一样。我的理解更直接一点。

**构建变绿只能证明代码能编译，证明不了插件替你干的活还在。**

所以回到那段没人敢删的 `webpack()`，这周先把脚本跑了，至少知道它到底在干什么。

## 参考

- [Next.js 官方公告：Deprecating webpack support](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack)
- [Next.js 迁移指南：Migrating from webpack to Turbopack](https://nextjs.org/docs/app/guides/migrating/turbopack)
- [Next.js 16 升级指南](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Next.js 支持政策](https://nextjs.org/support-policy)
- [Next.js 文档：使用自己安装的 webpack](https://nextjs.org/docs/app/guides/custom-webpack)
- [官方讨论帖：What's blocking you?](https://github.com/vercel/next.js/discussions/103420)
- [Rspack PR：移除 Next.js 接入指南](https://github.com/web-infra-dev/rspack/pull/18054)
- [Disscount 项目 issue #195](https://github.com/OffCrazyFreak/Disscount/issues/195)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
