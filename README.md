# 🎄 Christmas Tree v17.6

一棵用代码长出来的圣诞树。纯 Canvas 2D 手工绘制，零依赖、零构建、单文件，双击就能看。

**在线地址**：部署到 GitHub Pages 后填写 → `https://<你的用户名>.github.io/christmas-tree-v17.6/`

![preview](preview.png)

---

## 特性

- **分层枝形树体**：12 层、每层 8~13 条向下耷拉的枝条，外沿有真实的层次断口
- **枝头薄雪**：冷白细雪压在枝上，与暖金灯串形成冷暖对比
- **方向光**：世界空间主光决定受光面偏暖绿、背光面沉入冷调；树身再叠一层上下柔化的明暗，避免“纸片感”
- **灯带**：一条密实的暖金主灯带 + 一条冷蓝 / 朱红的副灯带，反向盘旋；挂饰为金、红、冰蓝、铜
- **顶星闪烁**：四个频率叠加的闪烁曲线（明暗 / 光晕直径 / 光芒长度同步呼吸），外加每约 7 秒一次的短促爆闪，并持续飘出细小星尘
- **地面**：暖色光池 + 贴地冷雾 + 灯光在雪面上的竖条倒影
- **交互**：拖动旋转（带惯性）、滚轮缩放、轻点撒一把星光、`←` `→` 键盘旋转
- **氛围**：飘雪、空气光尘、星点天空、暗角与胶片颗粒
- **音乐**：《Jingle Bells》实时合成（Web Audio，无音频文件）
- **响应式**：竖屏 / 横屏 / 桌面自适应，支持 `prefers-reduced-motion`
- **零依赖**：不加载任何 CDN、字体或图片，离线可用

## 快速开始

```bash
open index.html

# 或
python3 -m http.server 8080
# → http://localhost:8080
```

## 部署到 GitHub Pages

### 方式一：网页设置（最快）

1. 新建仓库 `christmas-tree-v17.6`（Public）
2. 上传 `index.html`、`.nojekyll`、`README.md`
3. **Settings → Pages**
4. **Source** 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，Save
5. 约 30 秒后访问 `https://<用户名>.github.io/christmas-tree-v17.6/`

### 方式二：Actions 自动部署（已内置）

仓库自带 `.github/workflows/pages.yml`。推送到 `main` 后：

1. **Settings → Pages → Source** 选 `GitHub Actions`
2. 之后每次 `git push` 自动发布

## 参数

| 参数 | 说明 |
| --- | --- |
| `?grown` | 跳过生长动画与推镜，直接显示成树（方便截图 / 录屏） |

## 技术说明

- 树体约 2500 个粒子：枝条按层生成并做 `pow(s, 1.7)` 下垂，层高带随机抖动以避免整层排成亮线
- 自实现透视投影：绕 Y（yaw）→ 绕 X（pitch），`s = focal / (dist - z)`，按 `depth` 排序保证遮挡
- 针叶不是实心圆点，而是用 32px 径向渐变精灵绘制——彼此叠加后融成针叶簇，不会出现“波点”感
- 树体实体层是一次性预渲染的柔边锥体（`ctx.filter = 'blur(9px)'`），每帧只做一次 `drawImage`
- 灯光倒影由灯粒子沿 `y = 0` 镜像后拉成竖条，按深度淡出
- 音乐用 3 个振荡器（三角波 + 两个正弦谐波）模拟铃声包络，无外部音频
- 全部逻辑在一个 IIFE 内；`window.__XMAS__` 只暴露版本号与 `reset()`

## 版本

- `17.6`：重做为分层枝形树身，加入方向光、枝头薄雪、地面倒影与冷雾；排版改为画框 + 金色分割线；顶星改为多频闪烁 + 周期爆闪 + 星尘

## License

MIT
