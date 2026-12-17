---
title: 马赛克 13 分钟就被 AI 还原！前端打码组件该换成纯色覆盖了
description: 12 月 17 日 X 上一组测试里，大模型 13 分钟把打了马赛克的微信聊天还原成原文。我在浏览器里复现了这套「自己打一遍码再比对」的思路，马赛克 8px、16px 和模糊都在 2 秒内被排到第 1 名，rgba 半透明黑块除以 0.1 就能反算。这篇给出前端截图打码的改法，50 行左右的 redactImage（不
date: 2026-12-17 12:43:44
tags:
  - Canvas
  - 前端安全
  - 隐私
  - AI
categories: Front-End
---
> 文章首发于: [https://feinterview.poetries.top/blog/mosaic-redaction-canvas](https://feinterview.poetries.top/blog/mosaic-redaction-canvas)

用户在你的产品里点「问题反馈」，截了一张订单页，顺手用你们做的打码工具把手机号抹成了一片马赛克，然后点了提交。

他觉得安全了，你大概也这么觉得。

12 月 17 日，一位科技博主在 `X` 上发了一组测试。同事把两条微信消息打上马赛克发给他，他自己也不知道原文是什么，丢给大模型之后 13 分钟，还原出来的句子，按他贴出的原始截图对照，一字不差。同一篇里还有股票持仓截图、外卖和快递地址，也都被解了出来。

你要是也写过截图反馈、客服截图、标注工具这类组件，多半用过 `canvas` 马赛克或者 `ctx.filter = 'blur()'`。这篇不复述那组测试，只讲前端这边怎么改。我在浏览器里把「还原马赛克」这件事复现了一遍，6 种常见打码写法挨个试，最后给一个能直接抄的 50 行左右的打码导出函数，外加我自己写的时候踩到的两个坑。

## 马赛克没有删掉信息，只是把它摊匀了

先说结论，马赛克从来就没安全过，只是以前破解它太费劲。原理讲明白，后面的改法才有底。

最常见的马赛克算法是把选区切成一个个方格，比如 10×10，算出这 100 个像素的平均色，再把整格涂成这个颜色。白底黑字的地方笔画越密，这一格就越深。「一」和「鑫」打完码，一个浅灰一个深灰，人眼都能分出来。

所以信息还在，只是从「形状」变成了「每一格有多灰」。

<!-- 插图位 手绘知识卡，「一」「田」「鑫」三个字各自打上 10×10 马赛克，笔画越多格子越深，旁边一句「马赛克 = 每格的平均明暗，信息被摊匀而不是删掉」 -->

还原的思路也不是把模糊的地方变清晰，而是反过来猜。先从没打码的文字推出字体、字号和方格大小，再把每个候选答案用同样的参数渲染、打码，跟截图逐格比，误差最小的就是答案。

![马赛克还原的流程，参数估计、圈定候选、正向模拟、逐格比对，几个候选打平时再靠语义挑](https://s.poetries.top/uploads/2026/12/ca06b5b136428d03.jpg)

这套思路一点都不新。2016 年 `UC San Diego` 的 `Hill`、`Shacham` 等人在隐私安全会议 `PETS` 上发过一篇论文，用隐马尔可夫模型（一种按「前一个字猜下一个字」的统计模型）去还原马赛克和模糊过的数字、邮箱和英文句子，能恢复出相当一部分，结论就是这两种手段不适合给文字打码。2022 年安全公司 `Bishop Fox` 的 `Dan Petro` 又开源了 `Unredacter`，逐字符枚举、回溯，结论只有一句，打码就用黑条盖住整段文字，别的都别用。

那为什么现在才炸？以前要做这件事，得自己研究字体、写脚本、一个像素一个像素调参数，没人愿意为一张朋友圈截图花这个成本。那组测试里能看到，模型会自己用没打码的字去推参数，自己写脚本跑比对。碰到「小机灵鬼」和「小机灵税」这种 12 个色块完全一样的，它就按常理挑前者。持仓截图那次，它按马赛克宽度判断是四个字的股票名，拉了 4728 个四字名称挨个打码比对，再去查当天收盘价确认。

成本从「懂行的人花几天」掉到了「把图丢进对话框」。

不过有一点得先说清楚，目前流传的这些案例基本都追溯到同一组测试，我没找到独立复现。所以下面的结论不靠它，靠我自己跑出来的数据。

## 我在浏览器里复现了一遍，1 万个候选最慢不到 2 秒

我不想只转述，就在 `/tmp` 里搭了个最小实验。用无头 `Chromium 159` 渲染一行「验证码 4827」，对验证码那一段打码，再写一个攻击脚本，枚举 `0000` 到 `9999`，每个候选都用同样的方式打码，跟目标图逐像素算误差。

打码和攻击用的都是浏览器自己的 `canvas`，核心就这两段。

```js
// 常见的 canvas 马赛克：块内取平均色
function mosaic(canvas, r, block) {
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  const img = ctx.getImageData(r.x, r.y, r.w, r.h), d = img.data;
  for (let by = 0; by < r.h; by += block) for (let bx = 0; bx < r.w; bx += block) {
    let s = [0, 0, 0], n = 0;
    for (let y = by; y < Math.min(by + block, r.h); y++) for (let x = bx; x < Math.min(bx + block, r.w); x++) {
      const i = (y * r.w + x) * 4; s[0] += d[i]; s[1] += d[i + 1]; s[2] += d[i + 2]; n++;
    }
    for (let y = by; y < Math.min(by + block, r.h); y++) for (let x = bx; x < Math.min(bx + block, r.w); x++) {
      const i = (y * r.w + x) * 4; d[i] = s[0] / n; d[i + 1] = s[1] / n; d[i + 2] = s[2] / n;
    }
  }
  ctx.putImageData(img, r.x, r.y);
  return canvas;
}

// 攻击：枚举所有候选，用同样参数打码，按误差排序
function attack(target, apply) {
  const r = codeRect(), goal = region(target, r), t0 = performance.now();
  const scores = [];
  for (let n = 0; n < 10000; n++) {
    const code = String(n).padStart(4, '0');
    scores.push([code, diff(goal, region(apply(renderLine(code), r), r))]);
  }
  scores.sort((a, b) => a[1] - b[1]);
  return { ms: Math.round(performance.now() - t0), top5: scores.slice(0, 5) };
}
```

`renderLine` 负责把一串字画到画布上，`region` 取打码区的像素，`diff` 算均方误差（每个像素差值平方后取平均，越小越像），都是几行的小函数，这里不占篇幅了。

跑出来是这样的。

![同一行验证码，6 种打码方式的样子和枚举结果，马赛克和模糊都被排到第 1 名，纯色覆盖 1 万个候选误差全一样](https://s.poetries.top/uploads/2026/12/c23395db20c96b4e.jpg)

马赛克 8px，818 毫秒，`4827` 排第 1，误差 0.0，第 2 名 `4627` 的误差是 7.0。

马赛克 16px 看着已经只剩几块灰了，750 毫秒，照样第 1。

高斯模糊 4px 更惨，肉眼都快认出来了，1880 毫秒，第 1。

纯色覆盖那一行，1 万个候选算出来的误差只有 1 种，全是 0.0。不管你猜什么，打出来都是同一块黑，比对这一步直接失效。

为了确认不是碰巧，我换成 `0391` 又跑了一遍，需要枚举的那 5 组结论一模一样。

当然你会说，这个实验太理想了，攻击脚本知道字体、知道块大小。这个质疑是对的，`HN` 上讨论 `Unredacter` 时也有人说「把字体和排版完全对上非常难」。所以我又加了两个干扰，打码后先转成质量 0.7 的 `JPEG`（聊天软件转发都会压图），攻击方也不告诉它块大小，让它从 4px 到 20px 自己扫。

![JPEG 压缩加未知块大小，17 万次比对 16 秒，12px 那组误差 3.0 远低于其他块大小，第 1 名正好是 0391](https://s.poetries.top/uploads/2026/12/032300c1f51409eb.jpg)

17 万次比对，16 秒。块大小猜对的那一组误差是 3.0，最接近的 13px 那组也有 241，差了 80 倍，块大小和原文一起被找出来了。

字体这一项我还没测，实验里字体和文字起点都是已知的，真实截图里这两样都要估。但截图里通常有一大片没打码的字可以当参照，而那组测试显示，模型已经会自己做这一步了。

## 前端最常见的 3 种「假打码」

回到我们自己的代码。翻了一圈常见实现，大概是这三类，从最离谱的说起。

第一种，用 `CSS` 打码。

```html
<span class="masked" style="filter: blur(6px)">13812345196</span>
```

这其实就是没打码，文字原封不动在 `DOM` 里。我在实验页里读了一下这个元素的 `textContent`，输出就是 `13812345196`。只要截图走的是 `html2canvas` 这类重新渲染 `DOM` 的库，或者页面被录屏工具采集了 `DOM`，原文就在数据里。图片也一样，`<img>` 上加 `filter`，`src` 指向的还是原图。

第二种，`canvas` 马赛克或模糊。上面实测过，8px、12px、16px 的块都被还原了，因为输出的每一格都是原像素算出来的。块大到一整段字只剩一两格时确实猜不出来，但那样的马赛克也就跟纯色块差不多了。

第三种最隐蔽，半透明黑块。

设计稿上的遮罩很多是 `rgba(0,0,0,0.9)`，看着跟纯黑没区别。我量了一下，遮罩区最亮的像素值是 25，不把屏幕调得很亮基本看不出字。但半透明叠加是个线性公式，结果像素 = 原像素 × 0.1，反过来除回去就行，连枚举都不用。

```js
// 已知遮罩是 rgba(0,0,0,0.9)，每个像素除以 (1 - 0.9) 就回来了
const a = 0.9;
const img = ctx.getImageData(r.x, r.y, r.w, r.h), d = img.data;
for (let i = 0; i < d.length; i += 4) {
  for (let k = 0; k < 3; k++) d[i + k] = Math.min(255, d[i + k] / (1 - a));
}
ctx.putImageData(img, r.x, r.y);
```

![rgba 0.9 的黑块，每个像素除以 0.1 之后，4827 清清楚楚](https://s.poetries.top/uploads/2026/12/79f4ee6d60cdfe05.jpg)

那组测试里也有个案例，对方换了一种半透明水印式的打码，模型按颜色通道拆开看，就发现了人眼看不到的残留。具体怎么拆的原文没细说，但道理和上面一样，只要原像素还参与了计算，就有办法算回去。

## `Sentry` 和 `Flameshot` 是怎么做的

那成熟的开源项目是怎么写的？我翻了两个。

`Sentry` 的 `JavaScript SDK` 里有个用户反馈组件，截图后可以用「`Hide`」工具盖住敏感区域。源码在 `packages/feedback/src/screenshot/components/ScreenshotEditor.tsx`。

![Sentry 反馈组件的源码，Hide 工具是完全不透明的 rgb(0,0,0) 填充，导出时把截图和标注层画进同一块 outputBuffer](https://s.poetries.top/uploads/2026/12/61ac76e9018b47f2.jpg)

两个细节值得抄。一是 `Hide` 用的是 `rgb(0, 0, 0)`，没有 `alpha`。二是截图和标注分两层画，提交前把两层合成到同一块 `outputBuffer` 再导出，交出去的只有合成后的像素。

`Sentry` 的会话回放也是一个思路，文档里写得很清楚，默认 `maskAllText` 和 `blockAllMedia` 都是 `true`，而且掩码发生在浏览器端，数据发给服务器之前就处理掉了。

另一个是截图工具 `Flameshot`。它的像素化工具源码注释里直接引了 `Unredacter`，说像素化保护不了选区内容，所以改用「伪像素化」，只用选区外沿一圈的颜色生成马赛克效果，选区内部的像素完全不参与计算，自然也就还原不出来。

`HN` 上有条评论把这个原则说得很干脆，大意是打码的输出不应该是敏感区域像素的函数，信息要被替换，而不是被修改。

我觉得这句话可以直接当判断标准。

**打码的输出，不能是原像素算出来的。**

拿你们组件里的打码函数过一遍，只要它读了选区内的像素，就是不安全的。

## 可以直接抄的 `redactImage`

按上面这些原则，我写了一个打码导出函数，在 `Chromium 159` 里跑过。

```js
/**
 * 截图打码导出：纯色覆盖 → 只导出合成后的像素 → 导出后自检
 * rects 用原图像素坐标（不是页面 CSS 坐标）
 */
export async function redactImage(file, rects, { pad = 4, color = '#000', type = 'image/png', quality = 0.92 } = {}) {
  // 1. 解码成位图：按 EXIF 方向摆正，原文件的元数据不会跟着进 canvas
  const bitmap = await createImageBitmap(file, { imageOrientation: 'from-image' });
  const canvas = new OffscreenCanvas(bitmap.width, bitmap.height);
  const ctx = canvas.getContext('2d', { alpha: false, willReadFrequently: true });
  ctx.drawImage(bitmap, 0, 0);
  bitmap.close();

  // 2. 纯色、完全不透明地盖住，四周外扩几像素，防止笔画边缘露出来
  ctx.save();
  ctx.globalAlpha = 1;
  ctx.globalCompositeOperation = 'source-over';
  ctx.filter = 'none';
  ctx.fillStyle = color;
  const boxes = rects.map(r => ({
    x: Math.max(0, Math.floor(r.x - pad)),
    y: Math.max(0, Math.floor(r.y - pad)),
    w: Math.min(canvas.width, Math.ceil(r.x + r.w + pad)) - Math.max(0, Math.floor(r.x - pad)),
    h: Math.min(canvas.height, Math.ceil(r.y + r.h + pad)) - Math.max(0, Math.floor(r.y - pad)),
  })).filter(b => b.w > 0 && b.h > 0); // 整个落在画布外的框丢掉
  for (const b of boxes) ctx.fillRect(b.x, b.y, b.w, b.h);
  ctx.restore();

  // 3. 只导出这张合成后的画布：重新编码出一个全新的文件
  const blob = await canvas.convertToBlob({ type, quality });

  // 4. 自检：把导出的文件重新解码，确认每个打码框里只有一种颜色
  // JPEG 有损压缩会让黑块边缘几像素发虚，所以只查往里缩 8px（一个 JPEG 压缩块）的区域，并放宽容差
  const lossy = type === 'image/jpeg';
  await assertRedacted(blob, boxes, lossy ? 8 : 0, lossy ? 8 : 0);
  return new File([blob], `redacted-${Date.now()}.${type.split('/')[1]}`, { type });
}

export async function assertRedacted(blob, boxes, tolerance = 0, inset = 0) {
  const bmp = await createImageBitmap(blob);
  const c = new OffscreenCanvas(bmp.width, bmp.height);
  const ctx = c.getContext('2d', { willReadFrequently: true });
  ctx.drawImage(bmp, 0, 0);
  for (const b of boxes) {
    if (b.w <= inset * 2 || b.h <= inset * 2) {
      throw new Error(`打码框 (${b.x},${b.y},${b.w}x${b.h}) 太小，JPEG 下没法可靠自检，请改用 PNG 导出`);
    }
    const d = ctx.getImageData(b.x + inset, b.y + inset, b.w - inset * 2, b.h - inset * 2).data;
    let min = 765, max = 0;
    for (let i = 0; i < d.length; i += 4) {
      const v = d[i] + d[i + 1] + d[i + 2];
      min = Math.min(min, v); max = Math.max(max, v);
    }
    if (max - min > tolerance * 3) {
      throw new Error(`打码框 (${b.x},${b.y},${b.w}x${b.h}) 里还有 ${max - min} 的亮度差，导出中止`);
    }
  }
}
```

挑几个很多人可能没注意的地方说一下。

`globalAlpha`、`globalCompositeOperation`、`filter` 都显式重置了一遍。组件里别的代码改过画布状态，你的黑块可能悄悄变成半透明，这种 `bug` 肉眼看不出来。

`pad` 默认外扩 4 像素。抗锯齿会让笔画边缘多出一圈浅灰，框得刚刚好反而会露边。

导出走的是 `convertToBlob`，画布重新编码出一个全新的文件。原文件里的 `EXIF`、文本块这些元数据不会跟过来。这一点有前车之鉴，2023 年的 `aCropalypse` 漏洞，`Pixel` 自带的 `Markup` 工具裁剪截图后没截断原文件，新图写在旧文件开头，后半截原图数据还留在文件尾巴上，报道说能恢复出约 80%。`Windows` 截图工具也出过同类问题。前端只要坚持「重新编码出新文件，不在原文件上改」，就不会掉进这个坑。

最后的 `assertRedacted` 是我觉得最值的一步。它把导出的文件重新解码，检查每个框里是不是只有一种颜色，有亮度差就直接抛错，不让文件上传。导出 `JPEG` 时有损压缩会让黑块边缘发虚，所以检查区往里缩 8px、容差放宽到 8，这是我补测 `JPEG` 时才加上的。

我造了一张带文本块元数据的原图测了一下，又故意把 `color` 改成半透明，再分别导出几种质量的 `JPEG`。

![redactImage 验证结果，导出文件不再包含原图元数据，半透明遮罩被自检拦下，JPEG 0.92 到 0.5 都正常通过](https://s.poetries.top/uploads/2026/12/506e06ef108cfd1c.jpg)

原图 5055 字节，里面有 `SECRET-ORDER` 这串文本。导出后 3618 字节，搜不到了。改成 `rgba(0,0,0,0.9)` 之后，自检报「打码框里还有 66 的亮度差，导出中止」。`JPEG` 质量 0.92、0.7、0.5 都正常通过，半透明在 `JPEG` 下照样被拦。高度只有十几像素的小框，缩完 8px 就没剩什么可查的了，这种情况函数直接报错，让你改用 `PNG` 导出，而不是悄悄跳过。

说实话，我一开始只往里缩了 2px，跑 `JPEG` 0.7 时正常的黑块也被拦了，亮度差 51，就是压缩在边缘糊出来的。`JPEG` 是按 8×8 的块压缩的，缩够一个块才稳。

## 产品非要马赛克的观感怎么办

纯黑块确实丑，设计同学多半会说「能不能还是马赛克那种感觉」。

可以，照 `Flameshot` 的思路做伪马赛克。下面是我在实验里用的最小版本，只读选区上下两条边的颜色，按位置插值再加点随机噪声，选区内部一个像素都不读。

```js
// 伪马赛克：只用选区上下两条边的像素 + 随机噪声，内部像素不参与计算
function pseudoMosaic(canvas, r, block) {
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  const top = ctx.getImageData(r.x, r.y - 1, r.w, 1).data;
  const bottom = ctx.getImageData(r.x, r.y + r.h, r.w, 1).data;
  for (let by = 0; by < r.h; by += block) for (let bx = 0; bx < r.w; bx += block) {
    const t = by / r.h, i = Math.min(bx, r.w - 1) * 4, noise = (Math.random() - 0.5) * 40;
    const ch = k => Math.round(top[i + k] * (1 - t) + bottom[i + k] * t + noise);
    ctx.fillStyle = `rgb(${ch(0)},${ch(1)},${ch(2)})`;
    ctx.fillRect(r.x + bx, r.y + by, block, block);
  }
  return canvas;
}
```

上面那张对比图里，伪马赛克被枚举 1 万次，排第 1 的是 `2141`，换成 `0391` 那轮排第 1 的是 `0375`，跟原文毫无关系。

它的代价是看起来有点「脏」，不像真马赛克那么规整。另外选区边缘本身要是压着敏感内容（比如框得太紧，上边沿正好切过一行字），外沿颜色也会带出一点信息，所以框要留余量。要我选，默认纯黑，伪马赛克做成可选样式。

## 我自己踩的两个坐标坑

代码写完我以为稳了，结果测试图一出来就发现不对。

![同一个 redactImage，框偏 10px 露出半个 8，2 倍图用 CSS 坐标框跑到左上角，乘上 devicePixelRatio 之后才对](https://s.poetries.top/uploads/2026/12/bf47a38e91e2f805.jpg)

第一个坑，框偏了。我第一次手填的 x 是 150，订单号其实从 140 左右开始，框的左边界偏右了 10px，导出图左边露出了半个「8」。更要命的是，自检照样通过了，因为它只检查框里面干不干净，管不了框的位置对不对。

第二个坑，2 倍屏。截图按 `devicePixelRatio` 放大了一倍，我拿页面上的 `CSS` 坐标去框，黑块跑到了左上角，只盖住「No」的上半截。这个坑我估计很多人都踩过，用户在页面上拖出来的框是 `CSS` 像素，截图是物理像素。

修法是别让人手填坐标，能从 `DOM` 拿就从 `DOM` 拿。给敏感元素打个标记，截图时按元素框换算。

```js
// 把带 data-redact 的元素换成截图里的像素坐标
// scale = 截图宽度 / 页面 CSS 宽度（html2canvas 的 scale、截图库的 dpi 都会改它，别默认当 devicePixelRatio）
// 按整页截图算，加了滚动偏移；只截可视区就把 scrollX / scrollY 去掉
function redactRectsFor(scale, root = document) {
  return [...root.querySelectorAll('[data-redact]')].map(el => {
    const r = el.getBoundingClientRect();
    return {
      x: (r.left + window.scrollX) * scale,
      y: (r.top + window.scrollY) * scale,
      w: r.width * scale,
      h: r.height * scale,
    };
  });
}
```

```js
// 接入：截图 → 按 data-redact 元素算框 → 打码导出 → 上传
const shot = await takeScreenshot();               // 你们现有的截图逻辑，返回 Blob
const { width: shotWidth } = await createImageBitmap(shot);
const scale = shotWidth / document.documentElement.scrollWidth; // 截图实际倍率
const safe = await redactImage(shot, redactRectsFor(scale));
await upload(safe);                                // 只上传打码后的新文件
```

我在 `deviceScaleFactor: 2` 的页面上测过，算出来的框是 `x: 243.56, w: 342.59`，正好是 `CSS` 坐标的两倍，导出图里手机号整段被盖住。这里 `scale` 我特意做成必传，因为截图倍率不一定等于 `devicePixelRatio`，截图库的 `scale` 参数、`Sentry` 截图里的 `dpi` 都会改它，最稳的算法是截图宽度除以页面 CSS 宽度。用户在页面上手动拖的框，也要乘上同一个倍率再传进来。

## 导出之外，原图还会从哪漏出去

打码函数写对了，原图也可能从别的地方漏出去。这几个是我觉得最常见的。

标注层单独存。有的标注工具为了能「撤销」「再编辑」，存的是 `{ src: 原图地址, rects: [...] }`，展示时再把黑块画上去。看着打码了，原图 `URL` 一拿就是干净的。要能再编辑，就把原图留在本地内存里，服务端只收合成后的文件。

原图先传了一份。有的流程截完图先上传原图拿 `URL`，再在后台打码。哪怕后面删了，`CDN` 缓存、日志、对象存储的版本历史里可能都还有。

`DOM` 被采集。前面说的 `filter: blur()`，以及会话回放、录屏这类工具，如果采的是 `DOM` 而不是像素，就得在采集侧掩码，像 `Sentry` 那样默认遮掉文字和媒体。

周边信息。打码只盖了正文，标题栏、通知、文件名、缩略图里有同一个手机号，等于白盖。重复出现的值要一起盖。

## 上线前对照这张表

| 检查项 | 不合格的样子 | 合格的样子 |
|---|---|---|
| 打码方式 | 马赛克、模糊、`rgba` 半透明 | 默认不透明纯色，伪马赛克只当可选样式 |
| 画布状态 | 沿用外部的 `globalAlpha`、`filter` | 打码前显式重置 |
| 框的范围 | 刚好贴着文字 | 外扩几像素，重复出现的值一起盖 |
| 坐标 | 拿 `CSS` 坐标直接用 | 乘以截图缩放比，最好从 `DOM` 元素算 |
| 导出 | 原图 + 标注层分开存 | 合成后重新编码出新文件 |
| 原图 | 先上传原图再打码 | 原图只在本地，服务端只收打码后的文件 |
| 自检 | 没有 | 重新解码导出文件，框内只有一种颜色才放行 |
| `DOM` 采集 | `CSS` `filter` 打码 | 采集侧掩码，文字不进数据 |

说实话，我的读法是，带截图上传的产品，这次都值得把打码组件翻出来看一眼。改动量不大，核心就是把读选区像素的那几行换成纯色填充，再加一个导出自检。

马赛克能不能被解，以前是「理论上可以」，现在是「丢给模型试试」。黑块是丑了点，但它是这几种写法里最省心的一个，不用操心边沿取色，也不用操心块大小，你猜什么都对不上。

## 参考

- Hill, Zhou, Saul, Shacham. On the (In)effectiveness of Mosaicing and Blurring as Tools for Document Redaction. PoPETs 2016: https://petsymposium.org/popets/2016/popets-2016-0047.php
- Bishop Fox, Never Use Text Pixelation To Redact Sensitive Information: https://bishopfox.com/blog/unredacter-tool-never-pixelation
- BishopFox/unredacter: https://github.com/BishopFox/unredacter
- Sentry 反馈组件截图编辑器源码: https://github.com/getsentry/sentry-javascript/blob/develop/packages/feedback/src/screenshot/components/ScreenshotEditor.tsx
- Sentry Session Replay 隐私配置: https://docs.sentry.io/platforms/javascript/session-replay/privacy/
- Flameshot 像素化工具源码: https://github.com/flameshot-org/flameshot/blob/master/src/tools/pixelate/pixelatetool.cpp
- aCropalypse（CVE-2023-21036）: https://en.wikipedia.org/wiki/ACropalypse
- 12 月 17 日 X 上的马赛克还原测试长文: https://x.com/Khazix0918/status/2133357909954416938
- HN 讨论 Never Use Pixelation to Hide Sensitive Text: https://news.ycombinator.com/item?id=46345412
- MDN OffscreenCanvas.convertToBlob: https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas/convertToBlob

<!-- PROMO:START -->

---

## 写在最后

如果觉得这篇内容对你有帮助，我想请你帮我 2 个小忙：

- 关注「**程序员poetry**」公众号，每天分享 AI 编程实战：新工具实测、踩坑记录和能直接抄的配置
- 订阅「**AI 编程日报**」[feinterview.poetries.top/ai-monitor](https://feinterview.poetries.top/ai-monitor)，每天 5 分钟跟上 AI 编程圈的大事

<!-- PROMO:END -->
