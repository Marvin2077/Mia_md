接触特性 与几何接触性质大体相同

| 参数           | 描述           | 数据格式    | 数值      |     |
| ------------ | ------------ | ------- | ------- | --- |
| internal     | 启用内部碰撞       | string  | "false" |     |
| vertcollide  | 启用或禁用顶点碰撞    | string  | "false" |     |
| [[#condim]]  | 摩擦类型         | int     | "3"     |     |
| friction     | 滑动 旋转 滚动摩擦系数 | real(3) | "0 0 0" |     |
| [[#contype]] | 接触类型         | int     | "1"     |     |
| conaffinity  | 被接触类型        | int     | "1"     |     |
| priority     | 按优先级更高的摩擦    | int     | "0"     |     |
contype, conaffinity, condim, priority, friction, solmix, solref, solimp, margin, gap
与[[geom]]定义相同
#### condim

| 参数  | 描述     |
| --- | ------ |
| 1   | 无摩擦接触  |
| 3   | 加入滑动摩擦 |
| 4   | 加入旋转摩擦 |
| 6   | 加入滚动摩擦 |
#### contype
接触类型 设置自己碰撞别人的类型
conaffinity设置接受什么样的碰撞类型
只有碰撞类型和被碰撞类型有一位相与为1 则视为碰撞