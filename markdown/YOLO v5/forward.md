神经网络的前向传播（推理）
y = self.model(im, augment=augment, visualize=visualize) if augment or visualize else self.model(im)
`self.model` = 内存里的 YOLOv5 神经网络

Python / PyTorch 会自动在背后做：

1. 把图片 `im` 变成数字矩阵
2. 送入输入层
3. 一层层做数学计算：
    
    - 卷积
    - 激活
    - 池化
    - 上采样
    
4. 最后输出torch 张量：
    - 框坐标
    - 置信度
    - 类别
##### torch 张量
- 图片：3 维 (C, H, W)
- 批次图片：4 维 (B, C, H, W)
- 检测框：2 维 (N, 6)
最终返回的 pred 是一个 2D 张量
每一行 = 1 个框
一行有 6 个数字
假如一张图检测出 2 个目标
返回的张量就是：
```
tensor([ 
	[100, 200, 300, 450, 0.95, 0], # 第1个框 
	[500, 150, 600, 350, 0.92, 1] # 第2个框 
])
```