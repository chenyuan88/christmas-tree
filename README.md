# 🎄 Christmas Tree v17.6

一个纯前端、零依赖的交互式圣诞树网页。整页只有一个 `index.html`，不加载任何外部图片、字体或 CDN，断网也能正常播放。

**在线演示**：https://chenyuan88.github.io/christmas-tree/

## 效果

- 螺旋光点构成的三维锥形圣诞树，持续缓慢自转
- 1700+ 颗发光粒子 + 树体体积雾，形成柔和的光晕边缘
- 红、金、蓝、白四色彩球，随机呼吸闪烁
- 顶端亮星带十字星芒，缓慢脉动
- 三层视差飘雪、背景星点闪烁
- 点击 / 轻触屏幕任意位置，原地炸开一朵烟花；空闲时也会自动放烟花
- 鼠标移动带来轻微视差，跟随手感更真实
- 自适应桌面与手机，支持高分屏（devicePixelRatio）

## 使用

直接双击 `index.html` 用浏览器打开即可；或放到任意静态托管上访问。

部署到 GitHub Pages 时，把 `index.html` 放到仓库根目录，仓库 Settings → Pages → Source 选 **GitHub Actions**（仓库内已带 `.github/workflows/pages.yml`，推送到 `main` 会自动构建发布）。

## 可调参数

都在 `index.html` 的 `<script>` 里，改完刷新即可：

| 想改什么 | 位置 | 说明 |
| --- | --- | --- |
| 树的高矮胖瘦 | `layout()` 里的 `scale` | `H * 0.272` 控高度、`W * 0.32` 控宽度 |
| 树在画面中的位置 | `layout()` 里的 `cy` | 数值越大越靠下 |
| 旋转速度 | `draw()` 里的 `rot += dt * 0.42` | 0.42 → 更快就调大 |
| 粒子密度 | `buildTree()` 里的 `N`（外层）与 `M`（内部雾） | 手机卡顿可降到 900 / 400 |
| 树的颜色 | 顶部 `TREE_COLORS` | 十六进制色值数组 |
| 彩球颜色 | 顶部 `BAUBLE_COLORS` | 同上 |
| 文字 | `.overlay` 里的 `h1` 与 `.sub` | 改文案、字号、字距 |

## 结构

```
index.html                     整页（样式 + 绘制逻辑全部内联）
.github/workflows/pages.yml    推送到 main 自动发布到 GitHub Pages
```

绘制使用 Canvas 2D 的叠加混合（`globalCompositeOperation = 'lighter'`），所有光点都是预渲染的径向渐变贴图，靠 `drawImage` 缩放复用，因此 2500 多个粒子仍然很轻。

## License

MIT，随便拿去用、改、二创。
