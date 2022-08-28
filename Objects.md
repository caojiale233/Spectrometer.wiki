# _Point
**点模型**

* 构造函数constructor

  * _Point( x : Number\_or\_[matrix](Matrix#matrix) , y : Number , z : Number )

    x - (必选参数) 点的x坐标或点对应的[列向量](Matrix#matrix)

    y - (可选参数) 点的y坐标，当x为Number时为必选，x为matrix时自动忽略

    z - (可选参数) 点的y坐标，当x为Number时为必选，x为matrix时自动忽略


* 属性properties

  * .x : Number

    点的x坐标
  * .y : Number

    点的y坐标
  * .z : Number

    点的z坐标

* 方法methods

  * .toArray() : Array

    将点转变为数组[x, y, z]
  * .toMatrix() : [matrix](Matrix#matrix)

    将点坐标转变为列向量
  * .disTo() : number

    获取到点point的距离
  * .getAngle() : [_Spherical](#_Spherical)

    将点转变为球坐标下的角度
  * .subtract(point : _Point) : _Point

    减去点point，返回一个新的点
  * .toVectorMatrix() : [matrix](Matrix#matrix)

    将点(也可以称之为矢量)转变为向量积的矩阵
    ```
    [[0, -this.z, this.y], 
    [this.z, 0, -this.x], 
    [-this.y, this.x, 0]]
    ```
  * .isEqual(point : _Point) : Boolean

    比较两点是否重合

---

# _Spherical
**球坐标系下角度**

* 构造函数constructor

  * _Spherical( theta : Number , phi : Number )

    theta - (必选参数) 球坐标系下方向与z轴的夹角theta，采用弧度制

    phi - (必选参数) 球坐标系下方向在xOy平面的投影与x轴的夹角phi，采用弧度制

* 属性properties

  * .theta : Number

    球坐标系下方向与z轴的夹角theta，采用弧度制
  * .phi : Number

    球坐标系下方向在xOy平面的投影与x轴的夹角phi，采用弧度制

* 方法methods

  * .toCartesian( length : Number ) : [_Point](#_Point)

    将此方向转化为直角坐标(向量)，length为向量长度，默认值为1，即生成单位向量
  * .rotateFromZ() : [matrix](Matrix#matrix)

    获取将z轴旋转到此方向的旋转矩阵，即先绕y轴旋转theta，再绕z轴旋转phi
  * .rotateToZ() : [matrix](Matrix#matrix)

    获取将此方向旋转到z轴的旋转矩阵，即先绕z轴旋转phi，再绕y轴旋转theta

---

# _Line
**线段/射线模型**

* 构造函数constructor

  * _Line( start : [_Point](#_Point) , angle : [_Spherical](#_Spherical) )

    start - (必选参数) 射线/线段起点

    angle - (必选参数) 射线/线段的朝向

* 属性properties

  * .start : [_Point](#_Point)

    线段/射线的起点
  * .end : [_Point](#_Point)

    线段的终点
  * .angle : [_Spherical](#_Spherical)

    射线/线段的朝向

* 方法methods
  * .endAt( point : [_Point](#_Point) ) : this

    将线段/射线终点设置为point，返回值为模型本身
  * .endTo( length : Number ) : this

    令线段/射线结束于angle方向length长度处，返回值为模型本身

---

# _Edge
**透镜边界模型/透镜的一个面**

* 构造函数constructor

  * _Edge( { point : [_Point](#_Point) , angle [_Spherical](#_Spherical) , n21 : Number , valid : ( Function([_Point](#_Point)) : Boolean ) } )

    point - (必选参数) 此边界/面的中心点

    angle - (必选参数) 此边界/面的法向，即该界面的法线方向，方向由光疏介质指向光密介质

    n21 - (必选参数) 透镜的相对折射率，由于方向为光疏介质指向光密介质，故>1时表示此面计算折射，=1时表示此面无效果，<1时表示此面计算反射

    valid - (必选参数) 输入界面上的一个点，该函数需判断此点是否在此界面上，返回一个布尔值

* 属性properties

  * .point : [_Point](#_Point)

    此边界/面的中心点
  * .angle : [_Spherical](#_Spherical)

    此边界/面的法向，即该界面的法线方向，方向由光疏介质指向光密介质
  * .n21 : 透镜的相对折射率，由于方向为光疏介质指向光密介质，故>1时表示此面计算折射，=1时表示此面无效果，<1时表示此面计算反射

    射线/线段的朝向
  * .valid : ( Function([_Point](#_Point)) : Boolean )

    输入界面上的一个点，该函数需判断此点是否在此界面上，返回一个布尔值

* 方法methods
  * .effect( line : [_Line](#_Line) ) : [_Line](#_Line)

    令线段作用在此界面上，返回出射界面的光线，计算原理请参考[折射/反射原理](#)

---

# _Lens
**透镜模型**

* 构造函数constructor

  * _Line( edge : Array , keyPoints : Array )

    edge - (必选参数) 组元为[_Edge](#_Edge)输入参数的数组，这些数组元分别生成的界面共同构成整个透镜

    keyPoints - (必选参数) 透镜注册的关键点，如透镜的顶点，这些关键点将跟着透镜整体共同旋转

* 属性properties

  * .edge : Array

    透镜注册的原始边界，不随旋转变化
  * .result : Array

    透镜旋转后的边界
  * .keyPoints : Array

    透镜注册的原始关键点，不随旋转变化
  * .resultPoints : Array

    透镜旋转后的关键点
  * .rotateMatrix : [matrix](Matrix#matrix)

    透镜最后一次使用的旋转矩阵

* 方法methods
  * .rotate( rotateMatrix : [matrix](Matrix#matrix) ) : undefined

    设置透镜的旋转矩阵并执行此旋转行为
  * .effect( line : [_Line](#_Line) ) : Array

    递归执行以下步骤：计算最先与入射光线相交的界面[_Edge](#_Edge)，执行该界面的.[effect](#_Edge)()方法，将出射光线作为入射光线再次调用本函数。直到出射光线不与任一界面相交，此时按顺序将透镜内的光路以及出射光线返回为数组

