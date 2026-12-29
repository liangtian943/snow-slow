# 雪慢下来 · Snow, Slow Down ❄

一个互动雪景小游戏：满屏细雪缓慢飘落，雪点如星；手指或鼠标划过，雪花会绕开。你可以堆一个雪人打扮它、玩 30 秒接雪花挑战，再写一句话，把此刻的雪（和你的雪人）合成一张海报保存下来。

An interactive snow scene with mini-games: fine snow drifting like stars over a deep-blue night sky. Move your finger or mouse and the flakes part around it. Build and dress up a snowman, play a 30-second snow-catching challenge, then turn the moment — snowman included — into a downloadable poster.

## 在线预览 / Live Demo

<!-- GitHub Pages: https://<username>.github.io/snow-slow/ -->

打开 `index.html` 即可游玩，无需安装、无需联网。
Just open `index.html` — no install, no network needed.

## 玩法 / How to Play

顶部三个模式一键切换：

- **👀 看雪** — 划动手指 / 鼠标，雪花绕开你；三档雪量（小雪 / 大雪 / 暴雪）、暂停；写一句话点「生成海报」（或轻点雪地），生成 1080×1440 PNG 海报。
  Watch mode: part the flakes with your finger, switch snowfall levels, pause, and generate a poster from one line of text.
- **⛄ 堆雪人** — 点雪地堆一段雪球，堆满三段成形；再点按钮给它戴帽子（礼帽 / 毛线帽 / 耳罩循环）、系围巾（四色循环）、插胡萝卜鼻子；点雪人它会晃一晃。堆好的雪人会留在雪景里，也会出现在海报上，还能「和雪人合影」。
  Snowman mode: tap the ground to stack three snowballs, then dress it up — hats, scarves and a carrot nose cycle on each tap. Your snowman stays in the scene and appears on the poster.
- **🧺 接雪花** — 30 秒挑战：滑动手指 / 移动鼠标挪动篮子接住雪花（+10），金雪花 +50，躲开冰块 🧊（−20 并清连击）；连续接住攒连击，每 5 连击得分倍率 +1（最高 ×5），漏接普通雪花连击清零；落速随时间加快。
  Catch mode: a 30-second challenge. Move the basket to catch flakes (+10), golden flakes are +50, ice blocks cost 20 points and your combo. Every 5-combo raises your score multiplier up to ×5.

## 进度保存 / Saved Progress

雪量档位、你写的那句话、雪人的样子、接雪花最高分和总局数都存在浏览器 `localStorage` 里，下次打开接着玩；不上传、不收集任何数据。

Snow level, your sentence, your snowman, and your catch-game best score are kept in `localStorage` — fully local, no tracking.

## 功能细节 / Features

- **细雪如星** — Canvas 绘制的深蓝夜空渐变、闪烁星点、月亮、远山与雪地微光；雪花分远近三层，近处大雪花带光晕，飘落带正弦摆动。
  Layered Canvas snowfall over a gradient night sky with twinkling stars, a moon, distant hills and a soft ground glow.
- **雪会绕开你** — 指针周围的雪花被斥力推开，随后弹性回位（三个模式都生效）。
  Pointer repulsion in every mode: flakes scatter, then drift back.
- **移动端适配** — 触摸滑动不滚屏、安全区适配、DPR 高清渲染、按钮触控面积 ≥ 40px；尊重系统的「减少动态效果」设置（雪量减半、落速放慢）。
  Mobile-friendly: touch handling, safe-area padding, retina rendering, and `prefers-reduced-motion` support.

## 技术栈 / Tech Stack

- 原生 HTML / CSS / JavaScript，单文件，零依赖
- Canvas 2D 动画（requestAnimationFrame，dt 归一化）
- 纯本地运行，不收集任何数据
- Vanilla JS, single file, zero dependencies; Canvas 2D; fully local, no tracking.

## License

MIT
