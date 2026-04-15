连接两个物体，与joint不同的是是约束两个点位完全重合/两个关节保持一个公式的关系
一般是连接多层的子关节和最底层的父关节形成一个闭环
```xml
<equality>
	<connect site1="site1" site2="site2">
	<joint joint1 ="joint1" joint2 = "joint2" polycoef="0 1 0 0 0">

</equality>
```

general：connect：连接两个site 可选参数：name，active
weld：额外参数torquescale：连接点角度变换阻力，0时和site一致
joint/tendon：polycoef"a0 a1 a2 a3 a4 "y−y0​=a0​+a1​(x−x0​)+a2​(x−x0​)2+a3​(x−x0​)3+a4​(x−x0​)4
joint1关节的位置以这个多项式跟踪joint2
0 1 0 0 0表示完全跟踪