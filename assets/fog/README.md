# 体积雾案例素材

来源分两部分：
- `hero.jpg` 和首页封面取自 `World_A` 的蘑菇谷镜头（`frame_0150` 那一帧）。
- 逐层对比图取自 `D:\unity practice\Demo` 的 `VolumetricLightDemo` 场景模式 6，shader 是 `Assets/VolumetricLightDemo/Shaders/VDZoneFog.shader`。

演示场景是 `World_A` 分区雾的复刻：四个分区 AABB、层高、噪声参数与主场景一致，机位换到室内，方便逐层开关。

## 文件

| 文件 | 内容 |
|---|---|
| hero.jpg / hero-card.jpg | 主视觉，1920×1080 / 1600×900 |
| fog-loop.gif | 演示场景模式 6 四层全开，绕房间的循环，640×360，34 帧 10fps，3.6 秒乒乓 |
| analytic-only.jpg / volume-only.jpg / banks-only.jpg | 分别只开解析雾、体积层、噪声雾团，1000×563 |
| debug-shadow.jpg | 太阳阴影缓冲，白是受光、黑是被挡，1000×563 |
| debug-L.jpg | 1/3 分辨率的散射亮度缓冲，1000×563 |
| debug-T.jpg / debug-sigma.jpg | 透射率和消光缓冲，1000×563（页面未使用） |

## 拍摄条件

- 太阳光斜射进窗，柱子和角色把光柱切出形状；场景里另有两盏局部灯，检查雾里的光晕。
- 解析层给远景雾墙和贴地薄雾，体积层在 AABB 内做 20 步 raymarch 并采样太阳阴影和局部灯，噪声层是两层 3D 噪声的雾团。
- 编辑模式里由 `VolumetricDemoController.PushGlobals()` 推全局参数，不需要进 Play。
- 逐层图通过开关各层的贡献拍；调试图用 shader 的调试分支输出。
- 静帧 2× SSAA；GIF 是相机绕房间一圈，取 34 帧拼乒乓。

## 已知短板

- 体积只在 1/3 分辨率上算，重建时细柱边缘能看到按块存储的痕迹。
- 步进固定 20 步，取样间隔随视线长度变大，细光柱和远处薄遮挡会失真。
- 只有太阳方向有阴影；局部灯在雾里有光晕，但不投影。
- 分区之外退回解析雾，跨界处靠混合，贴得很近能看到参数切换。
