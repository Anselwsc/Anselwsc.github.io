# GPU 草案例素材

来源：`D:\unity practice\Demo\Assets\Scenes\World_B.unity`，相机 `CameraB`。
所有静帧 1920×1080、MSAA 4×；GIF 由 72 帧、24fps 的逐帧序列压到 640×360、10fps。

## 拍摄条件

- 天空 Timeline（`controlling_Skybox`）在 Play 里暂停在 `t = 0.1`，固定日光，避免昼夜时钟在长录里改光。对应 Directional Light 约 33°、强度 0.91。
- 拍草时把第三人称相机控制器关掉，手动摆 `CameraB`；拍完恢复。
- 角色 `Player_Render_B` 的 Animator 在走路镜头里关掉 Root Motion，由脚本按帧移动 Transform；其余镜头直接用 `playerPos` 摆位。
- 草的材质为 `Assets/G-T/Grass/Materials/1.mat`；除“外观与光照”的对比外，参数保持场景默认。

## 调试视图（不在正式工程里）

- **遮罩洞**：`g_mask` / `mask-map.png` 是运行时把 `Terrain (1)` 的 alphamap 在 `(-66, -479)` 挖了一个半径 4 米的洞，拍完恢复。World_B 原场景整块草地都是草层，没有这个洞。
- **tile 线框**：`g_tiles_ortho` / `g_tiles_persp` 用的调试 shader 把 `visibleTiles` 画成抬高 2 米的线框；绿 / 黄 / 粉对应 L0 / L1 / L2。
- **推挤环**：`push.jpg` / `interaction.gif` 里的粉色圆圈是 1.7 米碰撞半径的调试环。为了让半径看得清，这两张的 `pushStrengthMultiplier` 从场景默认的 0.84 调到 2.0。
- **草簇对比**：`clump-on.jpg` / `clump-off.jpg` 是 `pullToCenter` 与 `pointInSameDirection` 归零前后的同机位；正面平光下差别不大，主要看叶片疏密与朝向。
- **法线偏移对比**：`appearance-on.jpg` / `appearance-off.jpg` 是 `_NormalOffsetStrength` 0 与 0.5 的同机位；平光下差别很细，看叶片边缘的明暗。

## 文件

| 文件 | 内容 |
|---|---|
| `hero.jpg` / `hero-card.jpg` | 首屏与首页卡片 |
| `mask-map.png` / `mask.jpg` | 遮罩演示（运行时挖洞）与结果 |
| `tiles-ortho.jpg` / `tiles-persp.jpg` | 5×5 tile 俯视图、按 LOD 上色的线框 |
| `clump-cells.png` / `clump.jpg` / `clump-on.jpg` / `clump-off.jpg` | Voronoi cell 图、草簇地面、开关对比 |
| `far.jpg` | 从北侧看远近 LOD 层次 |
| `wind.gif` / `wind.jpg` | 风循环与首帧 |
| `interaction.gif` / `push.jpg` | 角色穿草与推挤半径 |
| `macro.jpg` | 近处叶片 |
| `appearance-on.jpg` / `appearance-off.jpg` | 法线偏移对比 |
| `world.jpg` | World_B 中角色与草地的关系 |

原始 PNG 与逐帧序列在 `Demo/Shots/GrassShowcase/`；`config.json` 记录每个镜头的机位、开关、帧数，`report.json` 记录固定日光下的可见 tile 数与 LOD 分布。

## 已知短板

- 叶片是扁平条带（材质 `Cull Off`，两面都渲染），正上方俯视几乎看不见（`tiles-ortho.jpg` 只剩地表色），这张图只用来读 tile 切分。
- 草没有 shadow caster，不投阴影，只收主光阴影。
- 遮罩是 0.5 硬切，洞边缘是硬边；软边没有做。
- 风是逐帧重算的实时效果，GIF 首尾不严格循环，重播时会跳一下。
- 交互只有实时推挤，没有踩倒后的恢复状态。
