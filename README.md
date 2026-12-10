# Christmas Tree · v17.6

一棵用 Canvas 2D 手绘的圣诞树：伪 3D 锥体点云 + 螺旋灯串 + 彩色挂饰 + 星芒顶灯 + 飘雪 + 偶发流星。
纯单文件、零依赖（只有一份自托管字体通过 CDN 引入，字体加载失败会回落到系统衬线体）。

## 本地预览

双击 `index.html`，或：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动 | 手动旋转（松手带惯性） |
| 双指捏合 / 滚轮 / `+` `-` | 缩放 |
| 单击 / 空格 | 撒一把雪 |
| 双击 | 暴雪（48 颗雪花 + 缩放脉冲） |
| `←` `→` | 点按转向 |

手势基于 Pointer Events（`pointerdown/move/up` + `pointerId`），canvas 上设 `touch-action: none`，页面 viewport 关闭 `user-scalable`，并拦截 iOS 的 `gesturestart`，所以双指操作不会被浏览器抢走。

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "Christmas Tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/Christmas-tree-v17.6.git
git push -u origin main
```

然后在仓库 **Settings → Pages** 里把 Source 设为 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后约 1 分钟即可访问
`https://<你的用户名>.github.io/Christmas-tree-v17.6/`。

`.nojekyll` 用来跳过 Jekyll 处理，纯静态页面加不加都能跑，留着更稳。

## 说明

- 全部效果在 `index.html` 内用原生 JS + Canvas 实现，无构建步骤、无 npm 依赖。
- 树是「画」出来的：锥体用分层函数 `radiusAt(t)` 生成轮廓，灯串沿螺旋线分布，每帧按深度排序后加色混合绘制。
- 分辨率自适应：`devicePixelRatio` 上限取 2，移动端降采样以保帧率。
