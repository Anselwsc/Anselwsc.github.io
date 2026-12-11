# 能量切换案例素材

来源：`D:\unity practice\Demo` 的 World_A，运行时以 Additive 方式加载 World_B（`EnergyShieldWorldBFeed`）。
拍摄位置在 A→B 唯一的接缝地面上：玩家 `(-68, 44.7, -458)`，朝向 yaw 225；相机放在角色身后 5 米、下俯 15°，FOV 跟第三人称一致。
主片 2560×1440、30fps、349 帧（11.6 秒）；页面视频压到 1280×720 CRF 22，GIF 480×270。

## 拍摄条件

- 关掉 `CinemachineBrain` 和全部 `CinemachineCamera`，CG 机位 `CG_DollyShots` 一并停用；第三人称相机控制器也不接管，机位手动摆。
- `CharacterController` 在传送前关掉，否则 Transform 会被拉回出生点。拍完重进场景恢复。
- 主相机渲染到 RenderTexture（MSAA 4×）再回读 PNG，不用 `ScreenCapture`；`WorldPortalRendererFeature.allowRenderToTexture` 在拍摄时为 true。
- 合成的 PassEvent 在拍摄时临时挪到 `AfterRenderingPostProcessing`：CameraB 保留了它自己的后处理，若仍在透明之后合成，B 的颜色会被主相机再 tonemap 一次，发荧光。正式运行时的时序是 AfterRenderingTransparents，B 相机不带后处理。
- `Time.captureFramerate = 30`，暖机 30 帧后开始记录，落到 B 之后再拍 30 帧尾巴。

## 调试变体（不在正式工程里）

- `band-only.jpg` / `split.jpg`：同一机位、同一扫描半径，前者关掉 B 替换只留能量带，后者是完整合成。两个都是拍摄时克隆 `WorldPortalComposite` 材质再逐项设置（`_Opacity`、`_CoreIntensity`、`_OuterGlow`、`_AxisGlowIntensity`、`_ContactEdgeIntensity` 等），不写回工程材质。
- `contact.jpg` 是从该组截图里裁出的边界接触光局部。
- `stages.jpg` 是四帧拼图：A 场景、球体成形、B 从球内露出、落在 B。

## 文件

| 文件 | 内容 |
|---|---|
| `hero-card.jpg` | 首页卡片与案例首屏海报（1920×1080） |
| `transition-loop.mp4` / `transition.gif` | 完整切换循环：A 洞厅 → 球从脚下长起 → 扫过地面露出 B → 落地 |
| `reveal.jpg` | 球体扫描到一半，前方地面已换成 B |
| `ball.jpg` | 能量带特写（噪声与轴光可见） |
| `landing.jpg` | 切换完成、站在 B 的日出草地 |
| `band-only.jpg` / `split.jpg` | 对比滑块用：只画罩 vs 球内换成 B |
| `contact.jpg` | 边界接触光裁图 |
| `stages.jpg` | 四帧节奏拼图 |

原始逐帧序列在 `Demo/Shots/TransitionShowcase/frames_final/`（`f_0000..f_0348.png`），分层静帧在 `layers/`；拍摄工具 `ShowcaseCaptureRunner` 从 `Assets/ShowcaseCapture/` 归档到 `Demo/Shots/ShowcaseCapture/Tools/`，`config_final.json`、`config_shell.json` 记录机位、模式与帧数。

网页第 04 节新增了 `layers/shell_band.jpg`、`layers/shell_contact.jpg`、`layers/shell_split.jpg`，由 Demo 的 `Shots/TransitionShowcase/layers` 中同名 PNG 导出为 JPG，仅用于页面展示；原始 PNG 仍以 Demo 目录为准。

## 已知短板

- 遮罩靠场景深度判断，不写深度的物体（水面、水晶、透明特效）留在球面上不被替换，视频里水塘和水晶会跟着 A 一起保留。取景时要么避开，要么接受这个穿帮。
- 天空没有可还原的表面，只有相机进入球内之后才按 `insideAmount` 补 B 的底色；相机在球外正对天空的方向仍显示 A 的天空。
- 拍摄时的合成时序与运行时不同（见上），亮度与 B 贴图的对比在网页上比实机略干净一点。
- 没有音频。接触光与能量带的闪烁是时间函数，逐帧录制后节奏与运行时一致，但录屏里听不到任何声音提示。
- `Player_Render_B` 副本会写深度，换成不写深度的 NPR 材质时角色会在球内“消失”。
