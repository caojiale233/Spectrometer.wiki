# Matrix
原汁原味的JS是没有矩阵这种类型的，更不会有矩阵的运算操作，但是好在可以自己简易地实现一下矩阵的基本功能，Matrix是window下一个Object类型的全局变量，包含了所有的矩阵功能。

* 构造函数constructor

* 属性properties
  * .matrix : [matrix](#matrix)

    返回matrix类的构造函数，使用new关键词可以创建一个实矩阵
  * .complex : complexMatrix

    返回complexMatrix类的构造函数，使用new关键词可以创建一个复矩阵，目前还没实现(因为懒)

* 方法methods
  * .tr( m : [matrix](#matrix) ) : Number

    返回输入矩阵m的秩，即Trace
  * .I( n : Number) : [matrix](#matrix)

    返回一个n阶的单位矩阵，即identity matrix
  * .zero( n : Number ) : [matrix](#matrix)

    返回一个n阶的零矩阵
  * .det( m : [matrix](#matrix) ) : Number

    返回输入矩阵m的行列式，即determinant。还没做好，暂时用最暴力的方法求2、3阶的凑合一下

---

# matrix
实矩阵，真实存储形式是一个二维数组

* 构造函数constructor
  * [Matrix](#Matrix).matrix( value : [Array, Array, ...] )
    value - (必选参数) 输入一个二维数组，value[i][j]为矩阵元a<sub>ij</sub>

$$Array\begin{bmatrix}
 \begin{bmatrix}a_{11}, &a_{12}, &a_{13}\end{bmatrix},\\
 \begin{bmatrix}a_{21}, &a_{22}, &a_{23}\end{bmatrix},\\
 \begin{bmatrix}a_{31}, &a_{32}, &a_{33}\end{bmatrix}
\end{bmatrix}
\Rightarrow matrix
\begin{bmatrix}
a_{11} &a_{12} &a_{13}  \\
a_{21} &a_{22} &a_{23}  \\
a_{31} &a_{32} &a_{33}  
\end{bmatrix}$$

* 属性properties
  * .value : Array

    存储矩阵的值
  * .size : Array

    存储矩阵的尺寸[row,column]

* 方法methods
  * .help() : Undefined

    控制台显示矩阵所有方法
  * .x( m : matrix ) : matrix

    用此矩阵右乘矩阵m，返回值为一个全新的矩阵
  * .add( m : matrix ) : matrix

    用此矩阵加上矩阵m，返回值为一个全新的矩阵
  * .inv() : matrix

    构建增广矩阵，用初等行变换求该矩阵的逆矩阵，返回值为一个全新的矩阵。目前存在一定bug，主对角线元素为0时会计算N/0的表达式
  * .T() : matrix

    求该矩阵的转置矩阵，返回值为一个全新的矩阵


