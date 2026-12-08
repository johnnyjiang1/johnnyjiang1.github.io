---
title: Polynomial Regression
description: An algorithm to fit data points using a polynomial function.
---

# Univariate polynomial regression

Similar to univariate linear regression, when data points are not scattered approximately along a straight line, but instead along a polynomial curve, we can use univariate polynomial regression.

Assuming we have data points $(x_1, y_1), (x_2, y_2), \ldots, (x_n, y_n)$ that lie approximately along a quadratic polynomial curve, we can assume that the quadratic polynomial function is: $y = ax^2 + bx + c$. SSE can also be used as a loss function here:

$Loss = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2 = \sum_{i=1}^{n}(y_i - (ax_i^2 + bx_i + c))^2$

We can also take partial derivatives with respect to $a$, $b$, and $c$, and set them to 0:

$\frac{\partial Loss}{\partial a} = -2\sum_{i=1}^{n}x_i^2(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^4\right)a + 2\left(\sum_{i=1}^{n}x_i^3\right)b + 2\left(\sum_{i=1}^{n}x_i^2\right)c - 2\sum_{i=1}^{n}x_i^2y_i = 0$

$\frac{\partial Loss}{\partial b} = -2\sum_{i=1}^{n}x_i(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^3\right)a + 2\left(\sum_{i=1}^{n}x_i^2\right)b + 2\left(\sum_{i=1}^{n}x_i\right)c - 2\sum_{i=1}^{n}x_iy_i = 0$

$\frac{\partial Loss}{\partial c} = -2\sum_{i=1}^{n}(y_i - (ax_i^2 + bx_i + c)) = 2\left(\sum_{i=1}^{n}x_i^2\right)a + 2\left(\sum_{i=1}^{n}x_i\right)b + 2nc - 2\sum_{i=1}^{n}y_i = 0$

This is a system of three linear equations in three unknowns. Solving this system yields the best-fitting univariate quadratic polynomial function for the data points.