## 特征方程与特征根

**n阶常系数齐次线性微分方程**：

$$
a_n y^{(n)} + a_{n-1} y^{(n-1)} + \cdots + a_1 y' + a_0 y = 0
$$

其中 $a_n, a_{n-1}, \cdots, a_0$ 是常数，$a_n \neq 0$，$y$ 是 $x$ 的函数。

以二阶常系数齐次线性方程为例：

$$
y'' + a y' + b y = 0, \quad a,b \in \mathrm{R}, 
$$

观察方程结构：$y$ 的各阶导数乘以常数后线性组合等于 0。
什么样的函数在求导后形式不变，只是多出一个常数系数？

**指数函数** $y = e^{rx}$（$r$ 为常数）具备这一性质。

$$
y' = r e^{rx} \quad y'' = r^2 e^{rx} \quad \cdots \quad y^{(n)}=r^n e^{rx}
$$

将 $y = e^{rx}$ 代入方程：

$$
\begin{aligned}
   (r^2 e^{rx}) + a (r e^{rx}) + b (e^{rx}) &= 0 \\[4pt]
   e^{rx} ( r^2 + a r + b) &= 0 \\[4pt]
   r^2 + a r + b &= 0 \\[4pt]
\end{aligned}
$$

这个代数方程就称为 **特征方程** ，它的解 $r$ 称为 **特征根** 。
我们通过猜测指数解，把微分方程求解问题转化成了代数方程求根问题。

> 线性无关解：两个函数的比值不是一个常数，如 $2x$ 和 $x$ 的比值为 $\frac{2x}{x}=2$，是一个常数，所以 $2x$ 和 $x$ 是线性相关解
而 $e^{2x}$ 和 $e^x$ 的比值是 $\frac{e^{2x}}{e^x}=e^x$，不是一个常数，则 $e^{2x}$ 和 $e^x$ 是线性无关解

根据二次方程解的情况，特征根 $r$ 可以分为三种情况：

1. 两个不相等的实根 $r_1 \neq r_2$：
    此时得到两个线性无关解 $y_1 = e^{r_1 x}$，$y_2 = e^{r_2 x}$

    > 若 $y_1, y_2$ 是线性无关解，则任意线性组合 $C_1 y_1 + C_2 y_2$ 也是解

    通解为：

    $$
    y = C_1 e^{r_1 x} + C_2 e^{r_2 x}
    $$

2. 重根 $r_1 = r_2 = r$
    此时只得到一个解 $y_1 = e^{r x}$，需要另一个与它线性无关的解。
    有很多种方法可以求出这个线性无关解

    > 法一：
    因为 $y_2$ 和 $y_1$ 线性无关，设 $\frac{y_2}{y_1}=u(x)$，则 $y_2=u(x)y_1$
    求导：
    >
    $$
    \begin{aligned}
        y_2'&=u'(x)y_1+u(x)y_1' \\
        y_2''&=u''(x)y_1+2u'(x)y_1'+u(x)y_1''
    \end{aligned}
    $$
    >
    代入 $y'' + a y' + b y = 0$，得 
    >
    $$
    [u''(x)y_1+2u'(x)y_1'+u(x)y_1'']+a[u'(x)y_1+u(x)y_1']+b[u(x)y_1]=0
    $$
    >
    化简得：
    >
    $$
    \begin{aligned}
        \text{左式}
        &=u(x)(y_1'' + a y_1' + b y_1)+u'(x)(2y_1'+ay_1)+ u''(x) y_1 \\
        &=0+u'(x)(2 y_1'+a y_1)+ u''(x) y_1 \\
        &=u'(x)(2 y_1'+a y_1)+ u''(x) y_1 \\
    \end{aligned}
    $$
    >
    $u''y_1+u'(2y_1'+ay_1)=0$，由 $y_1=e^{rx}, r=-\frac{a}{2}$，有 $2y_1'+ay_1=2re^{rx}+ae^{rx}=0$
    于是 $u''y_1=0$，则 $u''=0$，即 $u=C_1x+C_2$。
    取 $C_1=1,C_2=0$，即 $u(x)=x$ （因为只需要一个线性无关的解即可）
    因此 $y_2 = x e^{rx}$

    > 法二：
    因为两个不同的齐次的解会有一个差值，而这个差值就决定了它是两个不同的齐次解，当两个不同齐次解趋近于相同时，就会导致差值趋近于0
    因为差值极限是零，所以它的变化非常微小，为了把这种变化放大，所以我们用了一个同样趋近于零的分母，把这种变化放大了，也就是让微小变化变成一个不可忽视的变化，即研究变化的变化，也就是**变化率**，而求变化率就是求导
    > ![图1]
    **这个变化率就是一个不同齐次解**
    设 $t=r_2 - r_1$，则 $\dfrac{ e^{r_2 x} - e^{r_1 x} }{r_2 - r_1}=\dfrac{ e^{(r_1 + t) x} - e^{r_1 x} }{t}=e^{r_1 x}\dfrac{e^{tx}-1 }{t}$
    当 $r_2 \to r_1$时（ $r_1=r$），则 $t \to 0$，所以 $\lim\limits_{t \to 0} e^{r_1 x}\dfrac{e^{tx}-1 }{t} = e^{rx}x$

    通解为：

    $$
    y = (C_1 + C_2 x) e^{r x}
    $$

3. 共轭复根 $r = \alpha \pm i\beta$（$\beta \neq 0$）
    由欧拉公式，则 $e^{(\alpha + i\beta)x} = e^{\alpha x}(\cos \beta x + i \sin \beta x)$，可组合出实值解：
    
    > 设：
    $$
    \begin{aligned}
        Y_1 &= e^{(\alpha + i\beta)x} = e^{\alpha x}(\cos \beta x + i \sin \beta x) \\
        Y_2 &= e^{(\alpha - i\beta)x} = e^{\alpha x}(\cos \beta x - i \sin \beta x)
    \end{aligned}
    $$
    > 则：
    $$
    \begin{aligned}
        Y_1 + Y_2 &= 2 e^{\alpha x} \cos \beta x \\
        Y_1 - Y_2 &= 2 i e^{\alpha x} \sin \beta x
    \end{aligned}
    $$
    > 所以：
    $$
    \begin{aligned}
        y_1 &= \dfrac{Y_1 + Y_2}{2} = e^{\alpha x} \cos \beta x  \\
        y_2 &= \dfrac{Y_1 - Y_2}{2 i} = e^{\alpha x} \sin \beta x 
    \end{aligned}
    $$
    
    通解为：

    $$
    y = e^{\alpha x}(C_1 \cos \beta x + C_2 \sin \beta x) 
    $$

    > **注**：根据题目场景，$C_1, C_2$ 为任意实数或者任意复数，若题目要求实解，则 $C_1, C_2$为实数，若题目允许复数解，则 $C_1, C_2$为复数

**对于 $n$ 阶常系数齐次线性方程：**

$$
a_n y^{(n)} + a_{n-1} y^{(n-1)} + \cdots + a_0 y = 0,
$$

同样猜测 $y = e^{rx}$，代入得到**特征方程**：

$$
a_n r^n + a_{n-1} r^{n-1} + \cdots + a_0 = 0
$$

根据代数基本定理，这是一个 $n$ 次代数方程，在复数域上恰有 $n$ 个根（重根按重数计），根据解的情况，有四种情况：

- 每个互异实根 $r$ 对应一个解 $e^{r x}$。
- 每个 $k$ 重实根 $r$ 对应 $k$ 个线性无关解：$e^{r x}, x e^{r x}, \cdots, x^{k-1} e^{r x}$。
- 每对互异共轭复根 $\alpha \pm i\beta$ 对应两个解：$e^{\alpha x} \cos \beta x,e^{\alpha x} \sin \beta x$
- 每对 $k$ 重共轭复根 $\alpha \pm i\beta$ 对应 $2k$ 个解：  
  $e^{\alpha x} \cos \beta x, x e^{\alpha x} \cos \beta x, \cdots, x^{k-1} e^{\alpha x} \cos \beta x$，  
  以及对应的正弦项，
  $e^{\alpha x} \sin \beta x, x e^{\alpha x} \sin \beta x, \cdots, x^{k-1} e^{\alpha x} \sin \beta x$

以上共得到 $n$ 个线性无关解，其线性组合就是 $n$ 阶常系数齐次线性微分方程的通解
    
[图1]:../images/1.svg