# 水案例素材

来源：`D:\unity practice\Demo` 的 `Assets/Scenes/Showcase_WaterCrystalCrack.unity`，相机 `Camera_Water`。
材质是 `M_Water_Showcase`，2026-12-08 起与主世界 `Assets/Shaders/water/Custom_Water.mat` 参数一致。

## 文件

| 文件 | 内容 |
|---|---|
| hero.jpg / water-card-hd.jpg | 主视觉，1920×1080 / 2560×1440，2× SSAA 渲染后缩放 |
| water-loop.gif | 案例页动态展示，640×360，40 帧 10fps，3.9 秒乒乓循环 |
| caustic.jpg | 焦散层单独输出（调试分支），1000×563，裁切 |
| distort-on/off.jpg | 法线扰动开/关，1000×563，同一裁切 |
| foam-on/off.jpg | 泡沫开/关，1000×563，同一裁切 |
| debug-reflection.jpg | 反射项单独输出，1100×619，裁切 |
| ramp-lut.png | `WaterColor` 生成的两行深度色带，512×2 最近邻放大 |
| water-loop.mp4 | 1280×720，30fps，118 帧乒乓循环，H.264 8Mbps |

对比图两两同机位、同裁切；裁切时让效果本身占满画面，不留大片空背景。

## 拍摄条件

- 渲染器 `VolumetricDemo_Renderer`，Copy Depth Mode 在 Opaques 之后（透明 Pass 读深度的前提）。
- 两块石头不透明、写深度、与水面相交，否则泡沫和焦散不成立。
- 场景反射 cubemap 是压暗的 `T_DarkReflection`，反射项因此很弱。
- 静帧 2× SSAA + MSAA 4；视频和 GIF 都在 Play 模式用 `Time.captureFramerate = 30` 逐帧抓 60 帧，乒乓成 118 帧，再抽帧。GIF 用近景机位（白石头和焦散），MP4 用全景机位。

## 调试视图怎么来的

复制一份 `Water.shader`，加 `_DebugMode` 浮点属性和分支，按模式返回 caustic / foamMask / depthWater / specular / reflection / ramp / 法线。拍完删除，工程里不留。反射图用的分支：

```hlsl
if (_DebugMode > 5.4) return half4(reflection.rgb * 3, 1);
```

## 已知短板

- 泡沫和焦散的 UV 是世界空间 XZ，花纹按米计算。展示池 4.56 m、主世界湖面 160 m，同一套 tiling 在池子里花纹明显偏大。
- 池底是平的，焦散看起来铺满整片水，换成起伏地形才有形状。
- 屏幕空间折射在画面边缘和遮挡处会拉伸。
- 没有实时反射、交互波纹、水下体积散射。
