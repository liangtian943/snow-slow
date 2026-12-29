<div align="center">

# 雪 慢 下 来

### SNOW, SLOW DOWN

满屏细雪，雪点如星。手指划过，雪会绕开；<br>
写一句话，把此刻的雪留成一张海报。

Fine snow drifting like stars. Part the flakes with your finger,<br>
add one line, and keep the moment as a poster.

[玩法](#玩法--how-to-play) · [海报尺寸](#海报尺寸--poster-sizes) · [技术栈](#技术栈--tech-stack) · [License](#license)

| 单文件 | 零依赖 | 离线可用 | 不收集数据 |
|:---:|:---:|:---:|:---:|
| `index.html` | 原生 JS | 打开即用 | 本地保存 |

</div>

---

## 这是什么 / About

一个安静的互动雪景页面：深蓝偏灰的夜空、闪烁星点、月亮与远山，雪花分远近三层缓慢飘落。没有目标、没有输赢，就是看雪——再把一句话落在雪里，生成海报保存下来。

A quiet, interactive snow scene: a muted slate-blue night sky, twinkling stars, a moon and distant hills, with three layers of slowly falling snow. No goals, no winning or losing — just watch the snow, then set one line of text into it and save it as a poster.

<table>
<tr>
<td width="50%" valign="top">

**雪绕手指**<br>
划动手指或鼠标，指针周围的雪花被推开，随后弹性回位。

*Flakes part around your finger or mouse, then drift back.*

</td>
<td width="50%" valign="top">

**三档雪量**<br>
小雪 / 大雪 / 暴雪一键切换，落速与风力随档位变化，还可暂停。

*Light / heavy / blizzard, with matching fall speed and wind. Pause anytime.*

</td>
</tr>
<tr>
<td width="50%" valign="top">

**一句话海报**<br>
写一句话点「生成海报」（或轻点雪地、按回车），四种尺寸可选下载。

*One line becomes a poster in four sizes — tap the snow or press Enter.*

</td>
<td width="50%" valign="top">

**本地保存**<br>
雪量、一句话、海报尺寸存在浏览器里，下次打开接着用，不上传。

*Snow level, sentence and poster size stay in your browser. Nothing is uploaded.*

</td>
</tr>
</table>

## 在线预览 / Live Demo

<!-- GitHub Pages: https://<username>.github.io/snow-slow/ -->

打开 `index.html` 即可使用，无需安装、无需联网。
Just open `index.html` — no install, no network needed.

## 玩法 / How to Play

1. **看雪** — 划动手指 / 鼠标，雪花绕开你。
2. **调雪量** — 点左下按钮在小雪 / 大雪 / 暴雪之间切换，或暂停。
3. **做海报** — 输入一句话，点「生成海报」；在预览里选尺寸，点「保存海报」下载 PNG。

## 海报尺寸 / Poster Sizes

| 尺寸 | 分辨率 | 适合 |
|---|---|---|
| 竖版 Portrait | 1080×1440 | 分享图、朋友圈 |
| 方版 Square | 1080×1080 | 头像、方图帖子 |
| 横版 Landscape | 1920×1080 | 桌面壁纸、横图 |
| 手机壁纸 Wallpaper | 1080×1920 | 手机锁屏 / 桌面 |

在海报预览里点尺寸即可切换重新生成，下载文件名带尺寸，如 `snow-slow-poster-1080x1920.png`。
Switch sizes right in the poster preview; the download filename includes the dimensions.

## 功能细节 / Features

- **细雪如星** — Canvas 绘制的夜空渐变、星点、月亮、远山与雪地微光；近处大雪花带柔光晕，飘落带正弦摆动。配色克制，以灰蓝与雪白为主。
  Layered Canvas snowfall over a muted gradient sky; a restrained slate-and-snow palette throughout.
- **移动端适配** — 触摸滑动不滚屏、安全区适配、DPR 高清渲染、按钮触控面积 ≥ 40px；尊重系统的「减少动态效果」设置（雪量减半、落速放慢）。
  Mobile-friendly: touch handling, safe-area padding, retina rendering, and `prefers-reduced-motion` support.
- **进度保存** — 雪量档位、你写的那句话、海报尺寸都存在浏览器 `localStorage` 里。
  Snow level, your sentence, and poster size are kept in `localStorage` — fully local, no tracking.

## 技术栈 / Tech Stack

| | |
|---|---|
| 语言 | 原生 HTML / CSS / JavaScript，单文件，零依赖 |
| 渲染 | Canvas 2D（requestAnimationFrame，dt 归一化） |
| 数据 | 纯本地运行，不收集任何数据 |

Vanilla JS, single file, zero dependencies; Canvas 2D; fully local, no tracking.

## License

MIT
