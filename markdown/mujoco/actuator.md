动力装置 
```xml
<actuator>
	<motor name="J1-motor" joint="J1" ctrlrange="-5 5" gear="1000"/>
	<general ...>
	...
</actuator>
```

一个执行器只能驱动一个自由度

general:通用执行器
以下数据是通用执行器的参数 其他执行器含义相同

| 参数        | 描述                   | 数据格式    | 数值     |
| --------- | -------------------- | ------- | ------ |
| name      | 名称                   | string  | ""     |
| joint     | 驱动的关节名称              | string  | ""     |
| ctrlrange | 可调节范围（默认为力 其他根据类型不同） | real(2) | "-1 1" |
| gear      | ctrlrange的放大倍数       | real    | "1"    |

[[motor]]:力驱动器
[[position]]:位置驱动器
[[velocity]]:速度驱动器