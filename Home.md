Welcome to the MachineLearning wiki!

# 机器学习之数学基础（一）---- 数学分析

## 1 导数与梯度





### 1.2 方向导数

如果函数$z=f(x,y)在点P(x,y)是可微分的，那么，函数在该点任一方向L的方向导数都存在，且有：
$$
\frac{1}{2}=1
$$






## 2 Taylor展示的应用

**Taylor公式-Maclaurin公式**
$$
f(x)=f(x_0)+f^{'}(x-x_0)+\frac{f^{''}(x_0)}{2}(x-x_0)^2+...+\frac{f^{(n)}(x_0)}{n!}(x-x_0)^n+R_n(x)
$$
令$x_0=0$，则
$$
f(x)=f(0)+f^{'}(0)x+\frac{f^{''}(0)}{2!}+...+\frac{f^{(n)}(0)}{n!}x^n+o(x^n)
$$
可以采用Taylor公式对一些初等函数在原点展开进行计算
$$
sinx = x-\frac{x^3}{3!}+\frac{x^5}{5!}-\frac{x^7}{7!}+\frac{x^9}{9!}+...+(-1)^{m-1}\frac{x^{2m-1}}{(2m-1)!}+R_{2m}
$$

$$
e^x = 1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+...+\frac{x^n}{n!}+R_n
$$

在实际编程或者实践过程中需要进行一定的变换才更加容易实现。

* 1 如何计算$e^x$

思路：

由于任何一个实数x都可以表示为一个整数加上一个小数，即$x=k+r,其中r\le0.5$，因此对于上述计算方便，可以便是为：
$$
x'\ln2 = k'*\ln2+r'*\ln2
$$
进一步变换：
$$
x = k*\ln2+r,|r|\le0.5*\ln2
$$
从而：
$$
\begin{equation}
e^x = e^{k\ln2+r} \\
= e^{k\ln2} e^r \\
= 2^k e^r \
\end{equation}
$$
具体相关代码见jupyter notebook.

* Taylor公式的应用2：Gini系数

考察Gini系数的图像、熵、分类误差率的关系

将$f(x)=-\ln x$在x=1处一阶展开，忽略高阶无穷小得到$f(x)\approx 1-x$

由此可以将其代入熵的计算公式得到
$$
\begin{equation}
H(X) = -\sum_{k=1}^{K}p_k\ln p_k \\
\approx \sum_{k=1}^{K}p_k(1-p_k)
\end{equation}
$$





