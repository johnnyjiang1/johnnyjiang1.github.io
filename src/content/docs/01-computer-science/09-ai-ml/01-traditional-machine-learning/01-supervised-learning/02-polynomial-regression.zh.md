---
title: 多项式回归
description: 用多次函数去拟合数据点的算法
---

# 一元多项式回归

一元多项式回归和一元线性回归类似。有的时候，数据点并非近似线性分布，而是近似多项式分布。此时，可以使用一元多项式回归。

假设有数据点$(x_1, y_1), (x_2, y_2), \ldots, (x_n, y_n)$满足近似二次多项式分布，我们可以假设拟合过程中某个一元二次函数是：$y = ax^2 + bx + c$。同样可以使用残差平方和作为损失函数：

$Loss = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2 = \sum_{i=1}^{n}(y_i - (ax_i^2 + bx_i + c))^2$

同样地，对$a$，$b$和$c$求偏导，并令偏导后的式子等于0：

$\frac{\partial Loss}{\partial a} = -2\sum_{i=1}^{n}x_i^2(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^4\right)a + 2\left(\sum_{i=1}^{n}x_i^3\right)b + 2\left(\sum_{i=1}^{n}x_i^2\right)c - 2\sum_{i=1}^{n}x_i^2y_i = 0$

$\frac{\partial Loss}{\partial b} = -2\sum_{i=1}^{n}x_i(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^3\right)a + 2\left(\sum_{i=1}^{n}x_i^2\right)b + 2\left(\sum_{i=1}^{n}x_i\right)c - 2\sum_{i=1}^{n}x_iy_i = 0$

$\frac{\partial Loss}{\partial c} = -2\sum_{i=1}^{n}(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^2\right)a + 2\left(\sum_{i=1}^{n}x_i\right)b + 2nc - 2\sum_{i=1}^{n}y_i = 0$

可见这是一个三元一次的方程组，通过解这个方程就可以得到最佳拟合的一元二次函数。