# 写实角色案例素材

来源：`D:\unity practice\Demo` 的 `Assets/Scenes/写实人物渲染.unity`。
shader 在 `Assets/Shaders/` 下：`Face/Face.shader`、`Eye/Eye_Zhihu.shader`，同一个角色还有 NPR 版本，两套在同一个棚拍灯光下对照。

## 文件

| 文件 | 内容 |
|---|---|
| hero.jpg / hero-card.jpg | 主视觉，从 2560×1440 渲染里裁出面部和胡子，1920×1080 / 1280×720 |
| face-loop.gif | 绕头部的小幅环绕，640×360，32 帧 10fps，3.2 秒乒乓 |
| sss.jpg | SSS 层单独输出，1000×563（2026-12-08 重拍，修掉边缘蓝斑） |
| skin-base.jpg / skin-sss.jpg | 基础贴图（不计光照）/ SSS + 光照，同一机位，1000×563 |
| sss-off.jpg / sss-on.jpg | SSS 关/开，同一机位，开侧用放大的示意强度，1000×563 |
| btdf-off.jpg / btdf-on.jpg | 皮肤透射关/开，耳朵和颈侧，侧逆光，1000×563 |
| spec-off.jpg / spec-on.jpg | 双 Lobe 高光关/开，鼻梁和颧骨，1000×563 |
| beard.jpg | 胡子特写，两叶各向异性高光，1000×563 |
| beard-cards.jpg | 同一机位，关闭 alpha 裁剪，露出方形发片，1000×563 |
| beard-spec-off.jpg | 两叶高光关闭，同机位，1000×563 |
| beard-maps/ | 胡子反照率、alpha、法线、各向异性偏移四张输入图，560px |
| eye-scale-normal.jpg / eye-scale-big.jpg | 虹膜 UV 缩放 1.0 / 0.7（0.7 放大），1000×563 |

## 拍摄条件

- 棚里四盏灯：柔光板打底，主光、补光、轮廓光各一盏。皮肤的效果依赖侧逆光，正面光下 BTDF 和 SSS 的边缘色几乎看不出。
- 眼球对象（`EyeballLeft/Right/Left(1)/Pirate_Eyes`）是测试资产，全部保留；画面右上角多出的一颗测试眼球（`EyeballLeft (1)`）在拍摄时临时隐藏，拍完恢复，脸部的两只眼睛不受影响。
- 页面里不出现衣服和帽子：所有用图拍摄时临时关闭外套、斗篷、腰带、帽子、武器和配饰渲染器，只留皮肤、胡子和眼睛，拍完恢复。皮肤、SSS、BTDF 和高光特写还额外隐藏了胡子与髭须，让面部和皮肤不被毛发挡住。
- 对比图通过克隆材质逐项关闭：BTDF 厚度归零、虹膜 UV 缩放改 1.0 / 0.7、胡子的 R / TRT 高光强度归零、alpha 裁剪阈值降到不裁剪。
- 皮肤对比只改 `_SSSStrength`：关到 0 拍左图，右图放大到能看清的程度作为示意值，生产值更低；面部高光对比复制了一份 `Face.shader`，临时加 `_SpecStrength` 乘到 GGX 两叶上，关到 0 拍左图，拍完删除临时 shader。
- 基础贴图对比用临时复制的 `Face_AlbedoDebug.shader`，加一个 `_ShowBase` 直接返回 albedo；拍完删除临时 shader。三张（SSS 层、基础贴图、SSS 成品）同机位：Cam_Face 移到 (0.19, 2.71, 0.95) 看向 (0.03, 2.68, 0.05)，FOV 14，2× SSAA 后从 2560×1440 裁切再缩到 1000×563。
- SSS 层图边缘原本会冒出蓝色小光斑：LUT 贴图的 Wrap 是 Repeat，高曲率处的 UV 越界回绕采到异常值。把 `Assets/Textures/R-character/LUT.png` 的 Wrap 改成 Clamp（mipmap、压缩保持原样）后消失，生产渲染也一并受益。
- 静帧 2× SSAA + MSAA 4；GIF 是相机绕头部的小幅环绕，观察高光和虹膜随视角变化。

## 已知短板

- 眼球只有虹膜缩放和视差，没有做角膜折射；侧看时虹膜不会真正错位。
- 头发和胡子共用 `Hair_Marschner_M.shader`，页面用胡子拆这套毛发 shader；角色头顶没有头发网格，去掉帽子后是光头，构图时避开头顶。
- SSS 是预积分 LUT 加三条模糊法线的近似，强逆光下耳朵和脖子的透光靠 BTDF 补。
- BTDF 的厚度来自贴图，薄厚变化大的部位需要单独画厚度图。
