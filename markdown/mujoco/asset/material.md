该元素创建一个材质资产。它可以复用皮肤、几何体、站点和肌腱，以设置它们的外观
[[layer]]:多个纹理来指定材料的外观 mesh中将不能定义texture

| 参数          | 描述                                         | 数据格式     | 数值        |
| ----------- | ------------------------------------------ | -------- | --------- |
| name        | 名称                                         | string   | ""        |
| class       | 用于填充材质中未显式设置的属性                            | string   | ""        |
| texture     | 绑定已定义的纹理资产                                 | string   | ""        |
| texrepeat   | 仅对 "2d"的纹理生效，控制2D纹理的重复次数                   | real (2) | "1 1"     |
| texuniform  | cube设置true更均匀                              | bool     | "false"   |
| emission    | 自发光强度                                      | real     | "0"       |
| specular    | 镜面反射强度                                     | real     | "0.5"     |
| reflectance | 反射强度  仅对平面 / 立方体 geom 生效                   | real     | "0"       |
| rgba        | 材质的基础颜色和透明度 若绑定了纹理：材质 rgba × 纹理 RGB = 最终颜色 | real (4) | "1 1 1 1" |
其他参数没必要调整
