软体
[[contact]]：定义接触的参数
[[edge]]：定义边缘的参数
pin:固定的位置

| 参数         | 描述                            | 数据格式    | 数值               |
| ---------- | ----------------------------- | ------- | ---------------- |
| name       | 名称                            | string  | ""               |
| [[#dim]]   | 维度，可以写1,2,3                   | int     | 2                |
| [[#dof]]   | 弯曲自由度 full, radial, trilinear | string  | "full"           |
| type       | 类型                            | string  | "grid"           |
| spacing    | 点之间的间距                        | real(3) | "0.02 0.02 0.02" |
| mass       | 总质量                           | real(1) | "1"              |
| inertiabox | 对角转动惯量                        | real(1) | "0.0005"         |
| file       | 加载网格的文件的名称                    | string  | ""               |
| rigid      | 如果为true 每个点都固定（刚性）            | string  | "false           |
| pos        | xyz                           | real(3) |                  |
| euler      | rpy                           | real(3) |                  |
#### dim
维度，可以写1,2,3。在 1D 中，元素是胶囊，在 2D 中，元素是 具有半径的三角形，在 3D 中，元素是具有（可选）半径的四面体。
#### dof
full:柔性材料充满整个物体 很慢 不用
radial:没看懂
trilinear：没看懂 计算量小一般用于网格形状

#### type
grid, box, cylinder, ellipsoid, disc, circle, mesh, gmsh, direct