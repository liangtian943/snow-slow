# 雪慢下来 · Snow, Slow Down ❄

一个互动雪景生成器：满屏细雪缓慢飘落，雪点如星；手指或鼠标划过，雪花会绕开；写一句话，一键把此刻的雪合成一张海报保存下来。

An interactive snow scene generator: fine snow drifting like stars over a deep-blue night sky. Move your finger or mouse and the flakes part around it. Write one line, and turn this exact moment of snow into a downloadable poster.

## 在线预览 / Live Demo

<!-- GitHub Pages: https://<username>.github.io/snow-slow/ -->

打开 `index.html` 即可游玩，无需安装、无需联网。
Just open `index.html` — no install, no network needed.

## 功能 / Features

- **细雪如星** — Canvas 绘制的深蓝夜空渐变、闪烁星点、月亮与底部雪地微光；雪花分远近三层，近处大雪花带光晕，飘落带正弦摆动。
  Layered Canvas snowfall over a gradient night sky with twinkling stars, a moon, and a soft glow along the snowy ground.
- **雪会绕开你** — 鼠标 / 手指划过时，指针周围的雪花被斥力推开，随后弹性回位。
  Pointer repulsion: flakes scatter away from your cursor or fingertip, then drift back.
- **三档雪量** — 小雪 / 大雪 / 暴雪一键切换（160 / 420 / 900 片，风速与落速同步变化）。
  Three snowfall levels: light, heavy, blizzard.
- **暂停** — 冻住这一刻的雪。
  Pause the snowfall at any moment.
- **一句话海报** — 输入一句话（留空则用默认句），点「生成海报」或轻点雪地，把当前雪景 + 你的话合成 1080×1440 的 PNG 海报，可下载保存；长句自动换行。
  One-line poster: your sentence composited onto the current snowfall as a 1080×1440 PNG, ready to download. Tap the snow to generate, too.
- **移动端适配** — 触摸滑动不滚屏、安全区适配、DPR 高清渲染。
  Mobile-friendly: touch handling, safe-area padding, retina rendering.

## 使用方法 / Usage

1. 打开页面，看雪。
2. 划动手指或鼠标，逗一逗雪花。
3. 在输入框写一句话，点「生成海报」（或轻点雪地），保存图片。

1. Open the page and watch the snow.
2. Swipe to part the flakes.
3. Type a line, hit **生成海报** (or tap the snow), and save your poster.

## 技术栈 / Tech Stack

- 原生 HTML / CSS / JavaScript，单文件，零依赖
- Canvas 2D 动画（requestAnimationFrame，dt 归一化）
- 纯本地运行，不收集任何数据
- Vanilla JS, single file, zero dependencies; Canvas 2D; fully local, no tracking.

## License

MIT
