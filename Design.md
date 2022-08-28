# 设计思路

所谓分光计模拟，就是设计一个系统来描述光线在真实物理世界中的规律；

由于在分光计实验中，入射出射透镜的均为平行光，因此可以用三维中的线段( [_Line](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Line) )来描述这些光线；

![演示图片1](https://user-images.githubusercontent.com/45928024/187063415-da010eae-9f6c-4262-9cb6-59730f257726.jpg)
![演示图片2](https://user-images.githubusercontent.com/45928024/187067015-6fa5ff0e-27d4-48de-ba81-c7e5aace729d.jpg)


有了出入射的平行光，我们还需要设计一个模型( [_Lens](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Lens) )来模拟不同的棱镜、平面镜，该算法需要输入一条光线[_Line](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Line)并输出若干光线，以描述光线在棱镜内的光路以及出射光线的光路，即输出一个数组[ [_Line](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Line) , [_Line](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Line) , ... ]。

如果想知道光线a作用在透镜A上的结果，只需调用透镜A的一个方法A.[effect](https://github.com/caojiale233/Spectrometer/wiki/Objects#_Lens)(a)，就能得到光线作用在透镜A上的光路：[ 光线b , 光线c ，... ]，输出数组的最后一个元素就是最终出射透镜的那条光线。

同样地，我们可以将这条出射光线作为入射光线继续作用在其他透镜上直到满足我们预设的结束条件。

# 折射与反射

如果在入射光线与透镜界面的交点处建系，同时沿用原来的x、y、z轴方向，则可以将模型简化

![演示图片3](https://user-images.githubusercontent.com/45928024/187063711-33a5da1c-1795-49d7-910b-8fa080f7e6c1.jpg)

此时仅需考虑入射光线、法线、出射光线之间的角度关系。如若再将这几条线同时旋转到以法线为z轴的坐标系中，入射角与出射角就直接简化为了入射方向的theta角和出射方向的theta角

![演示图片4](https://user-images.githubusercontent.com/45928024/187063808-2ddec5f8-b1b1-4972-9a25-13c245bf04b5.jpg)

* 因此我们可以先将入射光线旋转到以法方向为z轴的直角系中；
* 再根据折射定律确定出射角，即出射光线的theta，同时出射光线的phi应与入射光线的phi相等；
* 接着把出射光线旋转回原坐标系中；
* 最后将出射光线的起始点设置为光线与透镜边界的交点

# 载物台旋转

载物台的旋转，除了正常的顺/逆时针旋转，还需考虑载物台未调平导致的载物台倾斜，实现方式仍然是构建一个旋转矩阵，先根据两调平螺丝的状态将载物台倾斜，后按照用户输入进行绕z轴旋转。

---
[下一篇](https://github.com/caojiale233/Spectrometer/wiki/Objects)[线段模型_Line]
