多纹理的其中之一

| 参数      | 描述              | 数据格式   | 数值  |
| ------- | --------------- | ------ | --- |
| texture | 绑定已定义的纹理资产      | string | ""  |
| role    | 定义当前图层纹理的「功能角色」 | string | ""  |

| role      | 通道  | 核心语义（渲染作用）                                           | 适用场景                             |
| --------- | --- | ---------------------------------------------------- | -------------------------------- |
| rgb       | 3   | 基础色 / 反照率（Albedo）：纹理的 RGB 直接作为材质的基础颜色                | 所有材质的基础颜色定义（替代单纹理的 `texture` 属性） |
| normal    | 3   | 法线贴图（Bump Map）：存储表面法线方向，模拟凹凸细节（无需修改几何）               | 增加表面纹理细节（如木纹、金属划痕）               |
| occlusion | 1   | 环境光遮蔽（AO）：控制局部区域的环境光强度，模拟缝隙 / 凹陷处的阴影                 | 增强真实感（如墙角、零件接缝的暗部）               |
| roughness | 1   | 粗糙度：值越大表面越粗糙（高光越分散），越小越光滑（高光越集中）                     | PBR 核心属性，区分金属 / 塑料 / 木头的质感       |
| metallic  | 1   | 金属度：0 = 非金属（绝缘体），1 = 纯金属（反射环境色）                      | PBR 核心属性，控制材质的金属特性               |
| opacity   | 1   | 不透明度：值越大越不透明，越小越透明（替代 rgba 的 Alpha 通道）               | 精细控制局部透明度（如镂空纹理）                 |
| emissive  | 4   | 自发光：RGB 是发光颜色，第 4 通道是曝光权重（控制发光强度）                    | 模拟发光物体（如屏幕、指示灯）                  |
| orm       | 3   | 打包贴图：通道 1=Occlusion（AO）、通道 2=Roughness、通道 3=Metallic | 优化性能（一张纹理存储 3 个 PBR 属性）          |
| rgba      | 4   | 打包贴图：通道 1=R、2=G、3=B、4=Alpha（透明度）                     | 同时定义基础色和透明度（减少纹理数量）              |
```
<texture name="metal_albedo" type="2d" file="metal_albedo.png" nchannel="3"/> <!-- rgb角色，3通道 --> 
<texture name="metal_normal" type="2d" file="metal_normal.png" nchannel="3"/> <!-- normal角色，3通道 --> 
<texture name="metal_orm" type="2d" file="metal_orm.png" nchannel="3"/> <!-- orm角色，3通道 --> 
<texture name="metal_emissive" type="2d" file="metal_emissive.png" nchannel="4"/> <!-- emissive角色，4通道 --> 
<!-- 定义PBR材质，使用layer替代texture属性 --> 
<material name="pbr_metal"> 
	<layer texture="metal_albedo" role="rgb"/><!-- 基础色 --> 
	<layer texture="metal_normal" role="normal"/> <!-- 法线细节 --> 
	<layer texture="metal_orm" role="orm"/> <!-- AO+粗糙度+金属度 --> 
	<layer texture="metal_emissive" role="emissive"/> <!-- 自发光 --> 
	<specular>0.8</specular> <!-- 常规高光参数（内置渲染器生效） -->
	<metallic>1</metallic> <!-- 全局金属度系数（外部PBR渲染器生效） --> </material> 
```