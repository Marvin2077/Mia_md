最外层没有属性 需要在子default
属性class：在这里功能类似name  后面在下面子模块调用default参数直接把在default预先设定好的参数一键设定
其他子项目和body差不多
一次性给所有 geom、joint、tendons、actuator 设统一参数。
[[geom]]：几何外壳
[[inertial]]：物体的性质（质量 摩擦力...）
[[joint]]：关节（运动的方式，没有则默认固定）
[[site]]：连接其他物体的点位
[[replicate]]：复制体 可以用于制作雷达激光
[[camera]]：相机
[[material]]：纹理贴图
[[mesh]]：网格形状
```xml
<default>
	<!-- 碰撞物体 -->
	<default class="collision">
		<geom contype="1" conaffinity="1">
	</default>
	<!-- 外观物体不参与碰撞 -->
	<default class="visual">
		<geom contype="0" conaffinity="0">
	</default>
</default>

<worldbody>
	<body name="human" pos="-1 -1 0.1" euler = "0 0 0">
		<geom name ="human_mesh" type = "mesh" mesh = "base_link" size = "1 1 1" 
		class="collision"/><!-- 碰撞物体 -->
	</body>
	<body name="virtual_box" pos="-1 -1 0.1" euler = "0 0 0">
		<geom name ="human_mesh" type = "mesh" mesh = "base_link" size = "1 1 1" 
		material="virtual_box" class="visual"/><!-- 渲染物体 -->
	</body>
</worldbody>
```
