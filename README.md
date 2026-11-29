# 🎄 Christmas Tree v17.6

一棵用代码长出来的圣诞树。纯 Canvas 2D 手工绘制，零依赖、零构建、单文件，双击就能看。

**在线地址**：部署到 GitHub Pages 后填写 → `https://<你的用户名>.github.io/christmas-tree-v17.6/`

![preview](preview.png)

---

## 特性

- **程序化 3D 粒子树**：锥面松针 + 双螺旋灯带 + 挂饰 + 顶部五角星，每帧实时投影、按深度排序绘制
- **交互**：拖动旋转、滚轮缩放、轻点撒一把星光、`←` `→` 键盘旋转
- **氛围**：下雪、空气光尘、地面暖色光池、星点天空与暗角
- **音乐**：《Jingle Bells》实时合成（Web Audio，无音频文件，不占体积）
- **响应式**：竖屏 / 横屏 / 桌面自适应，支持 `prefers-reduced-motion`
- **零依赖**：不加载任何 CDN、字体或图片，离线可用，首屏即完整

## 快速开始

```bash
# 直接打开
open index.html

# 或起一个本地静态服务
python3 -m http.server 8080
# → http://localhost:8080
```

## 部署到 GitHub Pages

### 方式一：网页设置（最快）

1. 新建仓库 `christmas-tree-v17.6`（Public）
2. 上传 `index.html`、`.nojekyll`、`README.md`
3. 仓库 → **Settings → Pages**
4. **Source** 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，Save
5. 等 30 秒左右，访问 `https://<用户名>.github.io/christmas-tree-v17.6/`

### 方式二：Actions 自动部署（已内置）

仓库里已带 `.github/workflows/pages.yml`。推送到 `main` 后：

1. 仓库 → **Settings → Pages → Source** 选 `GitHub Actions`
2. 每次 `git push` 会自动构建发布，地址在 Actions 的 deploy 步骤里

## 参数

| 参数 | 说明 |
| --- | --- |
| `?grown` | 跳过 1.8s 的生长动画，直接显示成树（适合截图 / 录屏） |

## 技术说明

- 树体由约 2400 个粒子构成：2000 个松针（按锥体面积加权采样，底部更密），430 个灯带光点（两条反向螺旋），42 个挂饰
- 自实现透视投影：先绕 Y 轴（yaw）再绕 X 轴（pitch），`s = focal / (dist - z)`，按 `depth` 排序保证前后遮挡正确
- 光晕全部用预渲染的径向渐变精灵（`drawImage`）叠加 `lighter` 混合，避免逐帧 `shadowBlur`
- 背景（星空 / 雾团 / 暗角）离屏预渲染一次，每帧只做一次 `drawImage`
- 所有逻辑在一个 IIFE 内，无全局污染；`window.__XMAS__` 仅暴露版本号与 `reset()`

## 版本

- `17.6`：重做灯带排布与光晕强度，修正底沿硬边，新增文字层兜底与 `?grown` 参数

## License

MIT
