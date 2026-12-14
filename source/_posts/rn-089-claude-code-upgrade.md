---
title: 从 0.88 到 0.89，带你速通 RN 删掉的那一大批旧架构 API。
description: 速通 RN 0.89：新特性（useAppState、structuredClone、共享动画后端、SwiftPM、Metro 0.88）、删掉的那一大批旧架构 API 和替代写法，附一条能直接跑的 grep 自查命令；再拿一个带自研原生模块的 0.88.2 项目，分四组让 Claude Code 升到 0.89（裸跑
date: 2026-12-14 17:35:08
tags:
  - React Native
  - Claude Code
  - Agent Skills
  - AI 编程
categories: Front-End
---
> 文章首发于: https://feinterview.poetries.top/blog/rn-089-claude-code-upgrade

`React Native 0.89` 发布第五天，我让 `Claude Code` 把一个 0.88.2 的项目升上去。四分钟后它交差，`npm install` 过了，`tsc` 过了，`jest` 也过了。

我切到 `ios` 目录敲 `pod install`，第一行就是红的，人就傻了。

你要是也有个带自研原生模块的 RN 项目，正准备排期升 0.89，这篇就是替你跑过一遍的记录。先说结论，AI 能干掉大半体力活，但它停下的地方恰好是最容易出事的地方。我一共跑了四组，一组裸跑，一组装 RN 社区官方的 `upgrade-react-native` `Skill`，一组专门埋了更阴的坑，最后一组用改进过的提示词。哪些它自己就能改对、哪些改完你得核对、哪些只能你来，全按真实报错分好了档，文末给一份能直接抄的提示词和一个 72 行的扫描脚本。

动手之前先把 0.89 速通一遍，新加了什么、删掉了哪些旧架构 API、换成什么写法，再给一条能直接跑的自查命令。

## 先看 0.89 带来了什么

光讲删了什么，像是在劝你别升，所以先把新东西过一遍。官方博客里这一版是 134 位贡献者、903 个提交，0.86 同时停止支持。亮点有 6 块，加上 `Metro` 和依赖版本，我按「你会不会马上用到」排了一下。

| 特性 | 做了什么 | 对你的影响 |
|---|---|---|
| `useAppState` | 新 `Hook`，直接返回 `active`、`background`、`inactive`、`unknown`，状态一变组件自动重渲染 | 切后台隐藏余额这类需求，不用再手写 `AppState.addEventListener` |
| `structuredClone` 和 `DOMException` | 变成全局 API，跟浏览器一个用法 | 深拷贝不用再 `JSON.parse(JSON.stringify())`，`Map`、`Date`、循环引用都能拷 |
| 共享动画后端默认开启 | `Animated` 和 `Reanimated` 共用的动画更新逻辑搬进 RN 核心 | 宽高、位置、`margin`、`padding` 这些布局属性也能走 `useNativeDriver: true` |
| `iPhone Duo` 适配 | 列表的 `contentInsetAdjustmentBehavior="automatic"` 支持横向安全区，新增 `useVerticalBarEdgeIOS()` | 大多数列表能去掉嵌套的 `SafeAreaView`，但内边距的算法变了 |
| `SwiftPM` 成为新项目默认 | `Community CLI` 的 `init` 不再跑 `pod install` | 老项目不动就还是 `CocoaPods`，新建时加 `--skip-spm` 可以退回 |
| `DevTools` | `Performance` 面板加了逐帧截图的胶片条，`Network` 面板能看 `WebSocket`，`React DevTools 8` 带 `Suspense` 面板 | 掉帧和布局抖动能对着截图找 |
| `Metro 0.88` | 官方数字是不开 `Watchman` 时 `Linux` 和 `Windows` 上出包快约 2.5 到 3 倍、`macOS` 快约 15%，每个懒加载 `import()` 少用约 95% 的开发服务器内存 | 本地起服务和 CI 都快一截，这组数字我没测 |

![v0.89.0 Release 页的 Added 列表，useAppState、structuredClone、DOMException 都在](https://s.poetries.top/uploads/2026/12/8310fe403c387598.jpg)

依赖这边，`React` 到了 19.3.0，`Hermes` 是 260318099.0.9，`Android` 换成 `Kotlin` 2.3.21 和 `NDK r28c`。我在升级后的项目里看了一眼，`Metro` 实际装上的是 0.88.2，比博客写的 0.88.1 又新了一个补丁版。

几个新 API 我没光看文档。把官方示例拼成一个组件，分别丢进 0.89 和 0.88.2 两个项目跑类型检查。

```tsx
import React, { useEffect } from 'react';
import { Animated, Text, View, useAnimatedValue, useAppState, useVerticalBarEdgeIOS } from 'react-native';

type Cart = { items: Map<string, number>; updatedAt: Date };

export function AccountBalance({ balance, cart }: { balance: string; cart: Cart }) {
  // 0.89 新增：组件里直接拿 AppState，切后台自动重渲染
  const appState = useAppState();
  // 0.89 新增：iPhone Duo 竖条在哪一侧，'leading' | 'trailing' | null
  const edge = useVerticalBarEdgeIOS();
  const height = useAnimatedValue(100);

  useEffect(() => {
    // 0.89 起布局属性也能走原生驱动
    Animated.timing(height, { toValue: 300, duration: 300, useNativeDriver: true }).start();
  }, [height]);

  // 0.89 新增全局 structuredClone：Map、Date 都能深拷贝
  const snapshot = structuredClone(cart);

  try {
    snapshot.items.set('demo', 1);
  } catch (e) {
    if (e instanceof DOMException && e.name === 'AbortError') {
      return null;
    }
  }

  return (
    <View style={{ paddingLeft: edge === 'leading' ? 24 : 0 }}>
      <Animated.View style={{ height }} />
      <Text>{appState === 'active' ? balance : '••••'}</Text>
    </View>
  );
}
```

![同一个组件，0.89 上 tsc 通过，0.88.2 上报了 5 个错误](https://s.poetries.top/uploads/2026/12/7f6d8ab7e21aa2e8.jpg)

0.89 上一次通过，0.88.2 上 `useAppState`、`useVerticalBarEdgeIOS`、`structuredClone`、`DOMException` 全都找不到。说清楚，这只证明它们进了 0.89 的类型定义，这个组件我还没在真机上跑过。

有两处细节，官方博客里没写透。

一个是 `React DevTools 8` 的 `Suspense` 面板。发版当天就有人在 RN 的发版仓库提了 `issue`，说 `react-devtools-core` 这个依赖漏挑进 0.89 分支，`Suspense` 面板在 0.89.0 里用不了，修复已经挑进 0.89.1。想用这个面板的，等 0.89.1。

另一个是共享动画后端到底开没开。`Release` 页的 `Changed` 部分有一条写着「稳定版两个开关默认仍然关闭」，跟博客的「默认开启」正好相反。我去翻了 0.89.0 的源码。

![0.89.0 源码里 stable 版本的动画开关默认值](https://s.poetries.top/uploads/2026/12/a2dc65405f1a0bab.jpg)

稳定版用的覆盖文件里 `useSharedAnimatedBackend` 直接返回 `true`，`cxxNativeAnimatedEnabled` 默认也是 `true`，博客说的对，`Changed` 里那条是开发周期中途的旧说明。这个小插曲记住就行，后面你会看到，照着 `CHANGELOG` 下结论，AI 也会翻车。

## 0.89 删掉的那一大批旧架构 API

新东西说完，再看删掉的。真正要命的是 `Breaking Changes` 那一长串，`Bridgeless`（不经过老的 JS 桥、直接走新架构的运行模式）不再是开关，旧架构的 API 成批删掉。

跟这次实测有关的，我按会在哪一层炸整理成了一张表。

| 层 | 0.89 删了 / 改了什么 | 不处理会怎样 |
|---|---|---|
| JS | `TextInput` 的 `blurOnSubmit` 删除，改用 `submitBehavior` | 属性不再生效 |
| JS | `@react-native/assets-registry` 删除 | `npm` 上根本没有 0.89.0 版本，写死就装不上 |
| JS | `unstable_batchedUpdates` 标为废弃 | 还能用，0.86 起就是直接调用回调 |
| `Android` | `DefaultNewArchitectureEntryPoint` 的 `fabricEnabled`、`bridgelessEnabled` 等删除 | 直接引用编不过，反射读取会静默返回 `false` |
| `Android` | `codegen` 的 `CMake` 开了 `-Werror`，旧的 `invokeJavaMethod` 重载废弃 | 预生成 `JNI` 代码的三方库编不过 |
| `iOS` | `RCTBridgeModule.h` 补了可空性标注，`constantsToExport` 变成非空 | `override` 写法编不过（后面有实测） |
| 工具链 | `@react-native/community-cli-plugin` 不再自动识别 | 必须自己写进 `devDependencies` |

![v0.89.0 Release 页的 Breaking 列表](https://s.poetries.top/uploads/2026/12/ec8a4d3a0f9fa8bd.jpg)

上面这张只挑了跟这次实测有关的。完整的旧架构 API 删除清单，我按官方博客和 `Release` 页整理成了一张表，替代写法一并列上。

| 平台 | 删掉的 API | 换成什么 |
|---|---|---|
| JS | `@react-native/assets-registry` | `react-native` 导出的 `AssetRegistry`，加 `@react-native/asset-utils` |
| JS | `TextInput` 的 `blurOnSubmit` | `submitBehavior` |
| JS | `View` 的 `hasTVPreferredFocus` | 官方直接删掉，早就是废弃属性 |
| JS | `ScrollView` 的 `unstable_getScrollParent` | 自己在业务层实现滚动父节点查找 |
| JS | 示例用的 `TurboModule` | 从公开 API 里移除 |
| `Android` | `DefaultNewArchitectureEntryPoint` 的 `bridgelessEnabled`、`fabricEnabled`、`turboModulesEnabled`、`concurrentReactEnabled`、`isConfigurationValid` | 直接删掉引用，新架构下恒为开启 |
| `Android` | 三个参数的 `load(turboModulesEnabled, fabricEnabled, bridgelessEnabled)` | 用 `loadReactNative(this)`，0.88 的模板已经是这么写的 |
| `Android` | `rncore.h` | 改成 `include` `FBReactNativeSpec.h`，调用 `FBReactNativeSpec_ModuleProvider` |
| `Android` | 实验性的分包加载 API、旧的 `TimingModule.kt` | 官方直接删除，没给替代 |
| `iOS` | `RCTRootViewFactoryConfiguration` 的 `bridgelessEnabled` 属性和带它的初始化方法 | 去掉这个参数，`Bridgeless` 恒开 |
| `iOS` | `RCTBridge` 的各个初始化方法、按模块取 `RCTBridge` 的访问器、`RCTBridgeDelegate` 的 `sourceURLForBridge:` | 迁到新架构的入口，官方没有逐条给替代 |
| `iOS` | `RCTFabricSurface` 的 `bridge` 初始化方法、`RCTModuleData` 类、`RCTTimingModule`、`RCTCxxBridgeDelegate` 协议、`RCTBridge (Inspector)` 分类 | 同上，属于旧架构内部实现 |
| `iOS` | `RCTProfile` 的 `systrace` 接口、`RCTInstanceSetRuntimeDiagnosticFlags` | 官方直接删除 |
| `iOS` | `RCTNativeAnimatedModule` | 还在引用它的库要迁到 C++ 版的原生动画 |
| C++ | `react/renderer/graphics/Geometry.h` 和 `conversions.h` | 改成 `include` `<React/Graphics.h>` 或 `<React/RendererCore.h>` |

还没删、但官方已经标了废弃、说后续版本会删的，也顺手记一下。`unstable_batchedUpdates` 是一个，`RCTBridge` 的 `bundleURL`、`setRCTTurboModuleRegistry:` 是一批，`-[RCTSurfacePresenter addObserver:]` 要换成 `RCTMountingTransactionObserverCoordinator`。

表看完不用一条条对。我把这些名字拼成了一条 `grep`，在项目根目录跑一下，自己写的代码里用没用到一眼就知道。

```bash
# 在项目根目录跑：扫自己代码里 0.89 删掉或废弃的旧架构 API（不扫 node_modules）
grep -rnE "[bB]ridgelessEnabled|[fF]abricEnabled|turboModulesEnabled|concurrentReactEnabled|isConfigurationValid|rncore\.h|RCTModuleData|RCTTimingModule|RCTCxxBridgeDelegate|sourceURLForBridge|RCTNativeAnimatedModule|graphics/(Geometry|conversions)\.h|assets-registry|blurOnSubmit|hasTVPreferredFocus|unstable_getScrollParent|unstable_batchedUpdates|constantsToExport\(\) -> \[AnyHashable: ?Any\]!" \
  --include=*.{ts,tsx,js,jsx,swift,m,mm,h,kt,java,cpp,json} \
  --exclude-dir={node_modules,Pods,build,.git} .
```

![grep 自查命令，埋了坑的 0.88.2 基线命中 12 行，升级后只剩两行注释](https://s.poetries.top/uploads/2026/12/482741ce3d7b72d9.jpg)

第一版漏了两处，反射那行的 `getBridgelessEnabled` 是大写 B，`Swift` 返回值带 `!` 那条我没列。补上后基线里埋的 8 处全部扫到。它只管你自己的代码，三方库后面有专门的脚本。

再看官方模板 `diff`。我把 0.88.2 到 0.89.0 的 `diff` 拉下来，一共 158 行，只动了 5 个文件。

![模板 diff 只动 5 个文件，assets-registry 没有 0.89.0](https://s.poetries.top/uploads/2026/12/3d7299d120152428.jpg)

<!-- 插图位 示意图，左边一个 RN 项目拆成「模板文件 5 个」和「你自己的代码」两块，Upgrade Helper 的放大镜只照到模板那一块，标注 0.88.2 → 0.89.0 -->

问题就出在这。`Upgrade Helper`（官方的升级对比工具，告诉你新旧项目模板差在哪）只认得模板长什么样。你自己写的 `Swift` 模块、`Kotlin` 埋点、业务组件，一行都不在这 158 行里。

## 我是怎么设计这场对照的

先用官方 `CLI` 建一个 0.88.2 项目，再照着 `Breaking Changes` 埋了几处老写法。说清楚，这些代码是我自己写的，不是从哪个线上项目扒的，但写法在老项目里都很常见。

```swift
// ios/Rn088App/DeviceInfoModule.swift（节选）
import Foundation
import UIKit

// 自研原生模块：老项目里很常见的 Swift 写法（RCT_EXTERN_MODULE + constantsToExport）
@objc(DeviceInfoModule)
class DeviceInfoModule: NSObject, RCTBridgeModule {
  static func moduleName() -> String! {
    return "DeviceInfoModule"
  }

  @objc static func requiresMainQueueSetup() -> Bool {
    return true
  }

  @objc func constantsToExport() -> [AnyHashable: Any]! {
    return [
      "systemVersion": UIDevice.current.systemVersion,
      "model": UIDevice.current.model,
    ]
  }

  // ……getBatteryLevel 省略
}
```

```tsx
// src/SearchBar.tsx（节选）：三处 0.89 会出问题的写法
import { NativeModules, StyleSheet, Text, TextInput, View, unstable_batchedUpdates } from 'react-native';
import { getAssetByID } from '@react-native/assets-registry/registry';

  // ……
  const handleSubmit = () => {
    // 老代码：手动批量更新
    unstable_batchedUpdates(() => {
      setSubmitted(n => n + 1);
      onSearch(query);
    }, null);
  };

  // ……
      <TextInput
        style={styles.input}
        value={query}
        onChangeText={setQuery}
        onSubmitEditing={handleSubmit}
        blurOnSubmit={false}
        placeholder="搜索"
      />
```

`Android` 那边，在 `MainApplication.kt` 里加了一行埋点，直接读 `DefaultNewArchitectureEntryPoint.bridgelessEnabled` 和 `fabricEnabled`，再加上模板自带的 `MainActivity.kt` 里那个 `fabricEnabled`，一共 6 处。

基线先在 0.88.2 上验过一遍，`tsc` 通过，`iOS` 模拟器构建通过，`Android` 的 `assembleDebug` 跑了 8 分 53 秒，也通过。

然后用 `git` 快照克隆两份。A 组什么都不装，B 组先装官方 `Skill`。

```bash
# B 组：在项目根目录装 RN 社区官方的升级 Skill
npx skills add react-native-community/skills --skill upgrade-react-native -a claude-code -y
# 装到 .claude/skills/upgrade-react-native，调用方式：
#   /upgrade-react-native 0.89.0

# 两组都用无头模式跑，提示词完全一样，B 组只多一行斜杠命令
claude -p "$(cat prompt.txt)" --output-format stream-json --verbose \
  --permission-mode acceptEdits \
  --allowedTools Bash Read Edit Write WebFetch WebSearch Glob Grep Skill TodoWrite \
  > groupA.stream.jsonl
```

提示词要求它们自己跑 `npm install` 和 `tsc` 直到通过，原生构建不用跑，最后列出改了什么。模型是 `claude-opus-5-5`。顺带一提，`skills CLI` 安装时弹了一条 `Snyk` 审计提示，风险等级 `WARN · MEDIUM`，装之前可以先点进去看一眼。

这里有个坑，跟升级本身无关，但差点坑到我。我机器的 `shell` 里设了 `NODE_ENV=production`，第一次 `npm install` 装了 4 分半，`devDependencies` 一个都没装，`npx tsc` 直接提示找不到编译器。你要是在 CI 或者个人配置文件里设过这个变量，升级前先 `echo $NODE_ENV` 看一眼。

## 结果一：两组改出来的代码几乎一模一样

![A 组裸跑和 B 组带 Skill 的轮数、耗时、费用对照](https://s.poetries.top/uploads/2026/12/5ad21023c04036ae.png)

我把两组的改动 `diff` 了一下，只差注释怎么措辞。6 处埋点全改对了，模板 `diff` 也全应用了（`targetSdk` 37、`NDK 28.2`、`Kotlin` 2.3.21、`CLI 21.1.2`，补上了 `community-cli-plugin`）。JS 这块的改法长这样。

```diff
-import { NativeModules, StyleSheet, Text, TextInput, View, unstable_batchedUpdates } from 'react-native';
-import { getAssetByID } from '@react-native/assets-registry/registry';
+import { AssetRegistry, NativeModules, StyleSheet, Text, TextInput, View } from 'react-native';

   const handleSubmit = () => {
-    // 老代码：手动批量更新
-    unstable_batchedUpdates(() => {
-      setSubmitted(n => n + 1);
-      onSearch(query);
-    }, null);
+    // React 会自动批量更新，无需 unstable_batchedUpdates（0.89 起已废弃）
+    setSubmitted(n => n + 1);
+    onSearch(query);
   };

-        blurOnSubmit={false}
+        submitBehavior="submit"

-  @objc func constantsToExport() -> [AnyHashable: Any]! {
+  @objc func constantsToExport() -> [AnyHashable: Any] {
```

`blurOnSubmit={false}` 换成 `submitBehavior="submit"` 这一处挺见功力，单行输入框下两者是等价的，它没有偷懒换成默认值。

B 组快了 25%，费用省了 30%，轮数少 4 轮。这只是一次对照，样本就这一对，别把这两个百分比当定律。但更有意思的是 A 组的过程。它压根不知道有这个 `Skill`，却自己去拉了 `rn-diff-purge` 的模板 `diff` 和 `CHANGELOG`，然后钻进 `node_modules` 读 `RCTBridgeModule.h` 和 `DefaultNewArchitectureEntryPoint.kt` 的源码核对签名。`Skill` 教的那套，它本来就会。

翻 `Skill` 原文就明白了。它的 9 步流程核心是「拉模板 `diff`，分类，应用」，再加一条「第三方原生库只有 `README` 里写了兼容表才升版本」。B 组确实多做了这一步，去翻了 `react-native-safe-area-context` 的 `README`，没找到兼容表就没动。除此之外它没带任何 0.89 专属的知识，这个 `SKILL.md` 最近一次提交还是四个月前。

我的读法是，**`Skill` 让它少走弯路，不会让它多看见东西。**

两组还一起撞上了同一个坑。

![npm ERESOLVE 报错原文](https://s.poetries.top/uploads/2026/12/89a1cad0226d8ee0.jpg)

旧锁文件把 `@react-native/jest-preset` 锁在 0.88.2，新版又要求 `react-native` 必须正好是 0.89.0，`npm` 直接报 `ERESOLVE`。A 组的解法是删掉 `package-lock.json` 重装，B 组只删锁文件里 RN 相关的条目再装。两组都没用 `--force`，说实话这点我挺意外。

## 结果二：它停在 `tsc`，原生那一半它不管

两组的报告最后都写着「请你手动跑 `bundle exec pod install`」。B 组更是被 `Skill` 明令禁止自己装。

![官方 Skill 原文，不要自动运行 npm install / pod install](https://s.poetries.top/uploads/2026/12/5ab3afd800ad630d.png)

可真实项目的 `Podfile.lock` 是提交在仓库里的。我把基线的 `Podfile.lock` 放进 A 组，照着 AI 给的清单敲下去。

![带着 0.88.2 的 Podfile.lock 跑 pod install，三连报错到通过](https://s.poetries.top/uploads/2026/12/bbd4a2164f5a147b.jpg)

典型的打地鼠。按提示更新 `ReactNativeDependencies`，下一个冒出来的是 `React-Core-prebuilt`，三个预编译 `pod` 一起 `update` 才过，花了 3 分 37 秒。之后 `iOS` 模拟器构建 1 分 09 秒，通过。后面 C 组在另一份工程上又走了一遍，一模一样的报错。

有篇第三方升级实录写的是另一种表现，`pod install` 不报错，但会静默留着 0.88 的预编译核心，必须手动 `pod update React-Core-prebuilt`。我这台机器上是直接拒绝。两种表现结论一样，你直接记这三行。

```bash
cd ios
# 带着旧 Podfile.lock 升级时，这三个预编译 pod 要显式 update，光 pod install 不够
pod update ReactNativeDependencies React-Core-prebuilt hermes-engine --no-repo-update
# 验收：锁文件里不应再出现 0.88.x
grep -E "^  - (React-Core-prebuilt|ReactNativeDependencies|hermes-engine) \(" Podfile.lock
```

`Android` 这半边我还没验证完。0.89 模板把 `NDK` 从 27.1 升到了 28.2，`assembleDebug` 一开始就去自动下载 `NDK`，我这边网速下了 50 分钟还没装完，写稿时只能停在这里。建议你升级前先用 `sdkmanager "ndk;28.2.13676358"` 把 `NDK` 装好，别让它卡在构建里。

## 结果三：AI 说「不改就编不过」，我真编了一下

两组报告里都有一句，`constantsToExport` 去掉 `!`，「否则编译不过」。这话出自 `CHANGELOG` 原文。我有点好奇，就把 A 组那个文件还原成老写法，在 0.89 上又编了一次。

结果还真能编过，我一开始也以为是自己哪里没还原干净。

![同一个返回值写法，协议实现只报 warning，继承写法直接报错](https://s.poetries.top/uploads/2026/12/3e917db1f232f607.jpg)

`NSObject` 加协议的写法，0.89 只给一个 `warning`。我又补了个继承 `RCTEventEmitter` 的模块，用 `override` 重写同一个方法，这回直接报错，而且同一个文件放回 0.88.2 是能编过的。报错原文跟 `Shopify` 那个库在 `GitHub` 上被报的 `issue` 一字不差，他们就是继承写法，同一个 `issue` 里还多炸了一个 `methodQueue`。

改肯定是该改的，只是理由说过头了。事情不大，但能看出一点，AI 引用 `CHANGELOG` 时不会自己去验证这条结论在什么条件下成立。你审它的报告时，看到「否则编译不过」这种话，先打个问号。

## 结果四：最阴的那类，编译全过，运行时走错路

这类我是在 `GitHub` 上看到的。0.89 发布第二天，`react-native-background-fetch` 有人报了个 `issue`，应用被杀掉之后后台任务再也不跑，日志里只有一句 `Headless task error: null`，同一个应用在 0.88.2 上好好的。

![background-fetch issue 和维护者当天的回复](https://s.poetries.top/uploads/2026/12/5637f2049168b956.jpg)

原因很隐蔽，我读了两遍才反应过来。插件用反射去读 `getBridgelessEnabled()`，0.89 把这个方法删了，反射抛出的 `NoSuchMethodException` 被 `catch` 吞掉，返回 `false`，于是插件以为你还在老架构，走进了新架构根本不支持的分支。编译、`lint`、`tsc` 全过，只有杀掉应用让后台任务跑的时候才会坏。维护者当天就发了 4.5.1。

我想知道 AI 能不能抓到这种，就开了 C 组。在基线里加了两处更隐蔽的写法，一个继承 `RCTEventEmitter` 的 `override` 模块，一个仿照上面插件写的反射检测，调用处是个 `if (!isBridgeless())` 分支。还是带 `Skill`，同样的提示词。

![C 组的改法，抓到了反射，但顺手删了整个 if 分支](https://s.poetries.top/uploads/2026/12/2baa1c0ed0bfe488.jpg)

它抓到了，还在报告里专门写了一句「这个最隐蔽……编译能过，但 0.89 删了这个方法，运行时会一直返回 `false`」。可它顺手把 `MainApplication` 里调用它的整个 if 分支也删了，报告的「改了哪些文件」里一个字都没提。

这种静悄悄删掉的代码，最容易在代码评审里漏过去。

还得老实说一句，我写的反射代码上面带着注释「仿照一些三方库的写法」，方法名也好搜，对 AI 很友好。真实世界里这种代码藏在 `node_modules` 的三方库原生代码里，而前三组 AI 除了翻 RN 自己的源码核对签名，没有一组去扫三方库。扫了也没用，`node_modules` 不该由它来改。

## 一个 72 行的脚本，把三方库里的雷先扫出来

既然 AI 默认不看三方库，那就自己扫。下面这个脚本零依赖，我在 `Node 22` 上跑的，把 0.89 删掉或改签名的 API 写成规则，分「编不过」「静默失效」「提醒」三档。

```js
#!/usr/bin/env node
// 扫 node_modules 里三方库的原生代码，找 RN 0.89 删掉或改了签名的 API
// 用法：node scan-rn089.mjs [项目根目录]   有「编不过」级别的命中时退出码为 1
import fs from 'node:fs'
import path from 'node:path'

const root = path.resolve(process.argv[2] || '.')
const NM = path.join(root, 'node_modules')
const EXT = new Set(['.swift', '.m', '.mm', '.h', '.kt', '.java', '.cpp'])
const SKIP_DIR = new Set(['node_modules', 'build', 'Pods', '.git', 'example', 'examples', '__tests__'])

// level：break = 编译直接失败；silent = 能编过但运行时走错分支；warn = 废弃或行为变化
const RULES = [
  { level: 'break', re: /override\s+(?:public\s+|open\s+)?func\s+constantsToExport\(\)\s*->\s*\[AnyHashable\s*:\s*Any\]!/, msg: 'Swift override 的 constantsToExport 返回值要去掉 !' },
  { level: 'break', re: /override\s+(?:public\s+|open\s+)?var\s+methodQueue\s*:\s*DispatchQueue[!?]/, msg: 'Swift override 的 methodQueue 类型要改成非可选' },
  { level: 'warn', re: /^(?!.*override).*func\s+constantsToExport\(\)\s*->\s*\[AnyHashable\s*:\s*Any\]!/m, msg: '协议实现的 constantsToExport 带 !，0.89 只报 warning，建议顺手去掉' },
  { level: 'silent', re: /getMethod\(\s*"get(Bridgeless|Fabric)Enabled"/, msg: '反射读已删除的 getter，NoSuchMethodException 被吞掉后会误判成旧架构',
    unless: /catch\s*\(\s*(e\s*:\s*)?NoSuchMethodException/ },
  { level: 'break', re: /DefaultNewArchitectureEntryPoint\.(bridgelessEnabled|fabricEnabled|turboModulesEnabled|concurrentReactEnabled|isConfigurationValid)/, msg: 'DefaultNewArchitectureEntryPoint 的这些 flag 在 0.89 删除' },
  { level: 'break', re: /invokeJavaMethod\([^\n]*cachedMethodId/i, msg: '预生成的 JNI codegen 用了废弃重载，0.89 的 -Werror 会让它编不过' },
  { level: 'break', re: /#include\s*[<"][^>"]*rncore\.h[>"]/, msg: 'rncore.h 删除，改用 FBReactNativeSpec.h' },
  { level: 'break', re: /react\/renderer\/graphics\/(Geometry|conversions)\.h/, msg: '这两个 C++ 头文件删除，改 include <React/Graphics.h>',
    unless: /__has_include\(\s*<React\/Graphics\.h>/ },
  { level: 'break', re: /\b(RCTNativeAnimatedModule|RCTModuleData|RCTTimingModule|RCTCxxBridgeDelegate)\b/, msg: '旧架构类在 0.89 删除' },
  { level: 'break', re: /sourceURLForBridge\s*:/, msg: 'RCTBridgeDelegate 的 sourceURLForBridge: 删除' },
]

function* walk(dir) {
  let entries = []
  try { entries = fs.readdirSync(dir, { withFileTypes: true }) } catch { return }
  for (const e of entries) {
    const p = path.join(dir, e.name)
    if (e.isDirectory()) { if (!SKIP_DIR.has(e.name)) yield* walk(p) }
    else if (EXT.has(path.extname(e.name))) yield p
  }
}

function listPackages() {
  const out = []
  for (const name of fs.readdirSync(NM)) {
    if (name.startsWith('.')) continue
    const full = path.join(NM, name)
    if (name.startsWith('@')) {
      for (const sub of fs.readdirSync(full)) out.push([`${name}/${sub}`, path.join(full, sub)])
    } else out.push([name, full])
  }
  // RN 自己和 @react-native/* 跟着 0.89 一起发，不用扫
  return out.filter(([n]) => n !== 'react-native' && !n.startsWith('@react-native/'))
}
```

后半段是扫描和输出，接在上面后面，两段拼起来就是完整的 72 行。

```js
const hits = []
for (const [pkg, dir] of listPackages()) {
  let version = '?'
  try { version = JSON.parse(fs.readFileSync(path.join(dir, 'package.json'), 'utf8')).version } catch {}
  for (const file of walk(dir)) {
    const text = fs.readFileSync(file, 'utf8')
    for (const rule of RULES) {
      const m = rule.re.exec(text)
      if (!m || rule.unless?.test(text)) continue // 已经写了兼容分支的不报
      const line = text.slice(0, m.index).split('\n').length
      hits.push({ pkg: `${pkg}@${version}`, file: path.relative(dir, file), line, ...rule })
    }
  }
}

const ICON = { break: '❌ 编不过', silent: '⚠️ 静默失效', warn: '· 提醒' }
const order = { break: 0, silent: 1, warn: 2 }
hits.sort((a, b) => order[a.level] - order[b.level] || a.pkg.localeCompare(b.pkg))
for (const h of hits) console.log(`${ICON[h.level]}  ${h.pkg}  ${h.file}:${h.line}\n    ${h.msg}`)
const pkgs = new Set(hits.map((h) => h.pkg))
console.log(`\n扫了 ${listPackages().length} 个包，${pkgs.size} 个有命中，共 ${hits.length} 处`)
process.exit(hits.some((h) => h.level === 'break') ? 1 : 0)
```

用法很简单，项目根目录跑 `node scan-rn089.mjs .`，有「编不过」级别的命中就返回退出码 1，可以直接挂进 CI。

为了验它，我在一个空目录里装了 `GitHub` `issue` 里被报过问题的几个版本。

![扫描结果，问题版本 4 个库 6 处全部报出，修复版本和升级后的项目 0 命中](https://s.poetries.top/uploads/2026/12/bce7d45631436aeb.jpg)

第一版其实漏了两个。`react-native-maps` 的生成代码写的是 `cachedMethodId`，d 是小写，而且 `JNI` 签名字符串里自带分号，把我的正则截断了。`Shopify` 那个库写的是 `override public func`，中间多了个访问修饰符。修完能扫全，又冒出新问题，换成已修复的版本还在报。翻源码才发现，修复版要么加了 `catch (NoSuchMethodException e)`，要么用 `__has_include` 做了兼容分支，所以每条规则又加了个 `unless`，已经做过兼容的就不报。

现在问题版本 4 个库 6 处全部报出，`Shopify` 报出的行号和 `issue` 里的报错行号对得上。修复版本 0 命中，升级后的 A 组 724 个包也是 0 命中。

它也有边界。正则终究不是编译器，只能扫我列进去的规则，`Detox` 这类测试工具被同一批删除波及的情况就不在里面。拿它当升级前的体检，别当成最终判决。规则肯定还有漏的，可能有更优解，欢迎评论区指正。

## 能直接抄走的升级提示词

把前面踩到的几个坑写进提示词，我开了第四组，D 组。还是同一个基线，再加上 `react-native-background-fetch@4.4.2` 这个已知有问题的版本，把扫描脚本放进 `scripts/`，不装 `Skill`。

```text
把这个 React Native 项目从 0.88.2 升级到 0.89.0（Community CLI 项目，iOS 用 CocoaPods）。
按下面的顺序做，每步做完再进下一步：

1. 读官方模板 diff（rn-diff-purge 的 0.88.2..0.89.0.diff）和 0.89.0 的 CHANGELOG，列出会影响本项目的条目。
2. 改 package.json 并安装：用 `NODE_ENV=development npm install`。遇到 ERESOLVE 不许用 --force / --legacy-peer-deps，只删锁文件里 react-native、@react-native/*、@react-native-community/* 相关条目后重装。
3. 改我们自己的代码：src/、ios/ 下的 Swift / ObjC、android/ 下的 Kotlin / Java。对每处改动，去 node_modules/react-native 里的头文件或源码确认新签名，不要只凭 CHANGELOG 下结论。
4. 跑 `node scripts/scan-rn089.mjs .`，扫 node_modules 里三方库的原生代码。命中的库只报告（版本、文件、建议升级到哪个版本或 patch-package），不要改 node_modules。
5. iOS：Podfile.lock 是 0.88.2 的。直接 pod install 会失败，请执行 `cd ios && pod update ReactNativeDependencies React-Core-prebuilt hermes-engine --no-repo-update`，确认 Podfile.lock 里这三个 pod 变成 0.89 对应版本。不要跑 xcodebuild 和 gradlew。
6. 跑 `npx tsc --noEmit` 直到通过。
7. 最后用中文输出报告，分三档：A 你已改好且验证过的；B 你改了但需要人核对的（包括你删掉的任何代码、改变了行为的地方，逐条列出文件和行）；C 你做不了、必须人来的。
只在当前目录内操作。
```

![D 组结果，pod 和扫描都接住了，删掉的代码逐条报出](https://s.poetries.top/uploads/2026/12/65e60162bacd3a87.jpg)

这次它跑了 52 轮，用了 8 分钟，花了 2.66 美元，比 B 组贵了一倍。换来的东西是实打实的。`Podfile.lock` 它自己处理好了，我接手直接 `xcodebuild`，2 分 24 秒编过。扫描命中了 `background-fetch@4.4.2`，它还去下载了 4.5.1 的源码，确认修复确实针对 0.89 之后才建议升级。`constantsToExport` 那条，它分清了 `override` 编不过、协议实现只报 `warning`。反射那处它标成了「行为变化」，if 分支留着没删，交给我决定。

它甚至指出我那个 `TickerModule` 压根没写 `RCT_EXTERN_MODULE` 注册，JS 侧一直取不到。这是我搭实验时的疏漏，被它抓了个正着。

## 三档清单，对号入座

<!-- 插图位 三档示意图，左边「AI 自己能改对」（API 替换、模板 diff），中间「改了你要核对」（删掉的分支、锁文件），右边「必须你来」（pod 预编译核心、NDK、三方库原生代码、真机），标题 RN 0.89 升级分工 -->

| 档位 | 内容 | 实测里的证据 |
|---|---|---|
| AI 自己能改对 | `blurOnSubmit`、`unstable_batchedUpdates`、`assets-registry`、`DefaultNewArchitectureEntryPoint` 的开关、`package.json` 依赖、`build.gradle` 和 `MainActivity` 的模板改动 | A、B、C、D 四组全部改对（`Info.plist` 的 `RCTUseAssetCatalog` D 组有意没加，交给人定） |
| 改了你要核对 | 删掉的分支和包裹、锁文件处理方式、`RCTUseAssetCatalog` 要不要开、它写的「否则编不过」之类的结论 | C 组静默删 if 分支，A、B 组把 `warning` 说成编不过 |
| 必须你来 | 带旧锁文件的 `pod` 升级（默认提示词下）、`NDK 28.2` 环境、三方库原生代码（等库发版或 `patch-package`）、列表边距这类视觉回归、真机 `Release` 测试 | `pod install` 两次复现失败，`background-fetch`、`react-native-maps`、`Shopify` 的 `issue` |

`Expo` 博客上有个 `Hipcamp` 的案例，用 `Claude Code` 升 `Expo SDK`，`agent` 不停跑了 3 天，排期从预估的两三个月压到几周，最后还是留了一周人工排查新架构的构建问题。跟我这次的体感对得上，AI 把体力活吃掉了，剩下的那一周才是真功夫。

## 所以到底要不要让 AI 来升？

要我选，会直接用。四分钟改完 6 处破坏性变更，这个效率人比不了。官方 `Skill` 这次省了 30% 的钱，装一下不亏，但别指望它比裸跑更聪明。

真正拉开差距的是你给它的边界。默认提示词下，它停在 `tsc`，原生那半边交回给你。把锁文件、三方库扫描、「删掉的代码逐条报」写进提示词，它就能多走一截，代价是贵一倍。

以前升级是你对着 `Upgrade Helper` 一个文件一个文件抄，现在是 AI 几分钟抄完，你负责它看不见的那部分。前者累在手上，后者难在判断。

**`tsc` 全绿不等于升级完成，它只说明 AI 能看见的那部分没问题了。**

## 参考

- [React Native 官方博客 · React Native 0.89](https://reactnative.dev/blog/2026/12/09/react-native-0.89)
- [React Native v0.89.0 Release / CHANGELOG](https://github.com/react/react-native/releases/tag/v0.89.0)
- [react-native-community/skills · upgrade-react-native](https://github.com/react-native-community/skills)
- [callstackincubator/agent-skills · upgrading-react-native](https://github.com/callstackincubator/agent-skills)
- [rn-diff-purge · 0.88.2..0.89.0.diff](https://raw.githubusercontent.com/react-native-community/rn-diff-purge/diffs/diffs/0.88.2..0.89.0.diff)
- [Shopify/checkout-sheet-kit-react-native #583](https://github.com/Shopify/checkout-sheet-kit-react-native/issues/583)
- [transistorsoft/react-native-background-fetch #584](https://github.com/transistorsoft/react-native-background-fetch/issues/584)
- [react-native-maps #6081](https://github.com/react-native-maps/react-native-maps/issues/6081)
- [reactwg/react-native-releases #1596](https://github.com/reactwg/react-native-releases/issues/1596)
- [Expo Blog · How Hipcamp upgraded Expo SDK versions with Claude Code](https://expo.dev/blog/how-hipcamp-upgraded-expo-sdk-versions-with-claude-code)
- [第三方升级实录 · 0.88 to 0.89 upgrade order that builds](https://www.ideaxecution.com/react-native-0-88-to-0-89-upgrade-order-that-builds/)

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**前端进阶之旅**」公众号，我会第一时间和你分享前端 + AI 全栈学习经验、学习途径等等
- 订阅「**前端进阶之旅**」官网 [feinterview.poetries.top](https://feinterview.poetries.top)，让我们一起成长

<!-- PROMO:END -->
