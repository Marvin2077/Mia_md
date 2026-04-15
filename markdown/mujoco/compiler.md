编译器属性:属于 MuJoCo **模型编译 / 解析阶段** 的配置（而非运行时仿真参数）

| 参数                | 描述                            | 数据格式   | 数值       |
| ----------------- | ----------------------------- | ------ | -------- |
| angle             | 角度单位radian, degree            | string | "degree" |
| [[#eulerseq]]     | 欧拉角旋转顺序                       | string | “xyz”    |
| meshdir           | 网格文件（.stl/.obj 等）的目录 默认xml根目录 | string | ""       |
| texturedir        | 纹理文件（.png/.jpg 等）的目录          | string | ""       |
| assetdir          | 同时设置 `meshdir` 和 `texturedir` | string | ""       |
| discardvisual     | 是否丢弃 “纯视觉元素”                  | bool   | "false"  |
| inertiagrouprange | 指定只两个group范围内的geom 的惯性        | int(2) | "0 5"    |
其他不用管 默认即可
#### eulerseq
必须是 3 个字符，只能从 `{x,y,z,X,Y,Z}` 中选
- 小写（x/y/z）：**内旋（intrinsic）** —— 每一次旋转的轴都随刚体自身坐标系转动（比如先绕 x 转，再绕 “转后的 y” 转）；
- 大写（X/Y/Z）：**外旋（extrinsic）** —— 每一次旋转的轴都固定在父坐标系（比如先绕 X 转，再绕原始的 Y 转）；
URDF 中的 `rpy`（滚转 / 俯仰 / 偏航），对应 MJCF 的 `XYZ`（大写，外旋）；MJCF 默认的 `xyz` 是小写内旋 从 URDF 转换模型，需将 `eulerseq` 设为 `XYZ` 以匹配 rpy 规则