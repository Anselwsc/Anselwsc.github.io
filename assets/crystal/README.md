# 水晶案例素材

来源：`D:\unity practice\Demo` 的 `Assets/Scenes/Showcase_WaterCrystalCrack.unity`，水晶簇按 World_A 水晶洞的光位复刻。
shader 是 `Assets/Shaders/sence/crystal.shader`，在 SineVFX 的晶体 shader 上改，展示场景用蓝紫调。

## 文件

| 文件 | 内容 |
|---|---|
| hero.jpg / hero-card.jpg | 主视觉，1920×1080 / 1600×900，2× SSAA 渲染后缩放 |
| crystal-loop.gif | 绕水晶簇的循环，640×360，34 帧 10fps，3.6 秒乒乓 |
| translucency-off.jpg / translucency-on.jpg | 背光透光关/开，1000×563 |
| spec-off.jpg / spec-on.jpg | 高光遮罩关/开，晶尖裁切，1000×563 |
| shadow-off.jpg / shadow-on.jpg | 投影关/开，底部裁切，1000×563 |

三组对比都是同机位同裁切；高光裁到晶尖，阴影裁到台面光池，让效果本身占满画面。

## 拍摄条件

- 背光在水晶簇后方，主光偏侧前。透光项只在光从晶体背面穿过来时可读，正面光下几乎看不出。
- 深色洞窟背景托自发光，晶体轮廓靠背光和高光区分。
- 对比图通过克隆材质逐项关闭：透光强度归零、高光遮罩断开、关闭渲染器的投影。
- 静帧 2× SSAA + MSAA 4；GIF 是相机绕水晶簇的小幅环绕。

## 已知短板

- 没有做真实折射，晶体的“透明感”由自发光、透光和高光叠出来。
- 透明队列里 Unity 的雾不会自动作用到它，shader 里手动补了一次 `MF_ApplyFog`。
- 没有实时环境反射，亮度主要靠自发光、透光和高光，晶体不会映出周围环境。
