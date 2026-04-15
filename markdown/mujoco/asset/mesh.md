[[plugin]]

| 参数           | 描述                   | 数据格式     | 数值          |
| ------------ | -------------------- | -------- | ----------- |
| name         | 名称                   | string   | ""          |
| vertex       | 自定义形状 几何顶点三维位置数据     |          | real(3*顶点数) |
| file         | .bin/.STL/.obj/.msh） | string   | ""          |
| [[#class]]   | 分类标签                 | string   | ""          |
| scale        | 沿 X/Y/Z 三个轴分别进行缩放    | real (3) | "1 1 1"     |
| [[#inertia]] | 惯性计算配置               | string   | "legacy"    |
| refpos       | 定义网格中心，所有顶点坐标会减去该向量  | real (3) | "0 0 0"     |
| refquat      | 定义顶点坐标 / 法向量的「参考朝向」  | real(4)  | "1 0 0 0"   |
| [[#builtin]] | 指定生成标准几何             | string   | ""          |
| params       | 为 `builtin` 网格提供生成参数 |          |             |
#### class
许在 `<asset>` 层级通过 `<meshclass>` 元素，为同一 `class` 标签的所有网格统一设置属性
```
<mesh name="arm_link1" class="robot_arm" file="link1.stl"/> 
<mesh name="arm_link2" class="robot_arm" file="link2.stl"/> <!-- 定义装饰网格 --> 
<mesh name="robot_shell" class="decor" file="shell.stl"/> <!-- 为同一class的网格统一设置属性 --> 
<meshclass name="robot_arm" 
			smooth="true"/>  
<meshclass name="decor"  
			smooth="false"/> 
```
#### inertia
convex:快速计算 体积略小
exact：精确计算 要求网格「方向正确 + 水密」，否则报错
legacy：不推荐使用，仅为避免旧模型崩溃
shell：仅适用于薄壳物体
#### builtin

| 类型          | 描述           | 参数               |
| ----------- | ------------ | ---------------- |
| sphere      | 二十面体细分生成的球体  | int(0-4)细分次数     |
| hemisphere  | 半球           | int (0-10)赤道细分次数 |
| cone        | 圆锥 / 截锥 / 棱柱 | real(2)顶点数 顶面半径  |
| supersphere | 超椭球          | real（3）神秘 不懂     |
| supertorus  | 超环面          |                  |
| wedge       | 球面切片         |                  |
| plate       | 矩形平板         | real(2) xy       |
