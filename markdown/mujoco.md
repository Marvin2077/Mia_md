#### 1.xml的写法
世界的根节点
```xml
<mujoco model="名称">
	...
</mujoco>
```
include：加载xml文件（参数file="xxx.xml"）
[[asset]]：加载外部文件（纹理 模型 网格、材质等，用于给gemo的type调用）
[[compiler]]：编译器属性:属于 MuJoCo **模型编译 / 解析阶段** 的配置（而非运行时仿真参数）
[[option]]：世界的故有属性 重力 风速 粘度等
[[visual]]：全局装饰设计
[[worldbody]]：世界中的实体
[[sensor]]：传感器
[[actuator]]：动力装置 马达...
[[tendon]]：关节组合，肌腱
[[default]]：参数一键设定
[[deformable]]：可变形对象
[[keyframe]]：向mujoco直接写入驱动器/关节值等数据

#### 2.api的写法