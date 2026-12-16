## 微分算子法

把求导运算 $\frac{d}{dx}$ 记为算子 $D$，则  $Dy = y'$，$D^2 y = y''$，$\cdots$，$D^n y = y^{(n)}$

于是常系数线性微分方程：$a_ny^{(n)}+\cdots+a_1y'+a_0y=f(x)$ 可以写成 $P(D)y=f(x)$（其中 $P(D)=a_n D^n + \cdots + a_1 D + a_0$ 是一个关于 $D$ 的多项式）

$P(D)y$ 表示的是把 $a_ny^{(n)}+\cdots+a_1y'+a_0y$ 封装成更简洁的形式。

现在分析当非齐次项分别为纯指数，指数乘多项式这两类

- 纯指数：
    此时 $P(D)y=e^{\lambda x}$，要求出 $y$，就是求 $P^{-1}(D)e^{\lambda x}$。

    > $P^{-1}(D)$ 不是算子多项式的倒数，而是求特解的形式逆，形式上可以写成 $\dfrac{1}{P(D)}$，但不是真的除法

    由于 $De^{\lambda x}=\lambda e^{\lambda x}$，$D^2e^{\lambda x}=\lambda^2 e^{\lambda x}$，$\cdots$，$D^ke^{\lambda x}=\lambda^k e^{\lambda x}$。
    因此：
    $$
    \begin{aligned}
        P(D) e^{\lambda x} &= (a_n D^n + \cdots + a_1 D + a_0) e^{\lambda x} \\
        &= a_n \lambda^n e^{\lambda x} + \cdots + a_1 \lambda e^{\lambda x} + a_0 e^{\lambda x} \\
        &= (a_n \lambda^n + \cdots + a_1 \lambda + a_0) e^{\lambda x} \\
        &= P(\lambda) e^{\lambda x} 
    \end{aligned}
    $$
    所以
    $$
    P(D) e^{\lambda x}=P(\lambda) e^{\lambda x} 
    $$
    
    > - 当 $P(\lambda) \neq 0$ 时，则 $P(D)(\dfrac{e^{\lambda x}}{P(\lambda)}) = e^{\lambda x}$，即 $P^{-1}(D)e^{\lambda x}=\dfrac{e^{\lambda x}}{P(\lambda)}$
    > - 当 $P(\lambda) = 0$，$P'(\lambda) \neq 0$ 时，由于 $P(D) e^{\lambda x}=P(\lambda) e^{\lambda x}$ 是关于 $\lambda$ 的恒等式，该式两边对 $\lambda$ 求导：$P(D) \big( x e^{\lambda x} \big) = P'(\lambda) e^{\lambda x} + P(\lambda) \cdot x e^{\lambda x}$，又由于 $P(\lambda) = 0$，则 $P(D) \big( x e^{\lambda x} \big) = P'(\lambda) e^{\lambda x}$，即 $P^{-1}(D)e^{\lambda x}=\dfrac{xe^{\lambda x}}{P'(\lambda)}$
    > - 当 $P(\lambda)=P'(\lambda)=\cdots=P^{(k-1)}(\lambda)=0$，$P^{(k)}(\lambda)\neq 0$ 时，则 $P^{-1}(D)e^{\lambda x}=\dfrac{x^ke^{\lambda x}}{P^{(k)}(\lambda)}$
    即：
    $$
    \frac{1}{P(D)} e^{\lambda x} = \frac{1}{P^{(k)} (\lambda)} x^{k} e^{\lambda x}
    $$

    > **封装了什么？**  
    这是待定系数法中特征根乘 $x^k$ 规则的另一种阐述
    >- 单根时，设 $y^* = A x e^{\lambda x}$，代入后所有含 $A e^{\lambda x}$ 的项抵消，剩下 $A P'(\lambda) e^{\lambda x} = e^{\lambda x}$，解出 $A = 1/P'(\lambda)$  
    >- 二重根时，设 $y^*=A x^2 e^{\lambda x}$，同样消去低阶项，系数由 $P''(\lambda)$ 相关 
    算子法直接通过对 $\lambda$ 求导一步完成“升次—比较系数”全过程，无需待定系数和比对系数

    >例1：$y'' - 3y' + 2y = e^{2x}$。
    $\lambda=2$，$P(\lambda)=P(2)$
    $P(D)=D^2-3D+2$，$P(2)=0$，
    求导 $P'(D)=2D-3$，$P'(2)=1\neq 0$。
    $$
    \begin{aligned}
        y_p 
        &= \dfrac{1}{P'(2) }\, x\cdot e^{2x} \\[4pt]
        &= \dfrac{1}{1} \, x\cdot e^{2x} \\[4pt]
        &= x e^{2x} \\[4pt]
    \end{aligned}
    $$
    例2：$y'' - 2y' + y = e^{x}$。  
    $\lambda=1$，$P(\lambda)=P(1)$
    $P(D)=(D-1)^2$，$P(1)=0$ 
    求导 $P'(D)=2(D-1)$，$P'(1)=0$ 
    求导 $P''(D)=2$，$P''(1)=2 \neq 0$，
    故：
    $$
    \begin{aligned}
        y_p &= \dfrac{1}{P''(1) }\, x^2 \cdot e^{x} \\[4pt]
        &= \dfrac{1}{2}\, x^2  e^{x} \\[4pt]
    \end{aligned}
    $$

- 指数乘多项式：
    此时 $P(D)y=Q(x)e^{\lambda x}$（$Q(x)$ 是 $m$ 次多项式），要求出 $y$，就是求 $P^{-1}(D)Q(x)e^{\lambda x}$。

    由于 $D(e^{\lambda x} Q(x)) = e^{\lambda x}(D+\lambda)Q(x)$，$D^2(e^{\lambda x} Q(x)) = e^{\lambda x}(D+\lambda)^2 Q(x)$，$\cdots$，$D^k(e^{\lambda x} Q(x)) = e^{\lambda x} (D+\lambda)^k Q(x)$。
    因此 $P(D)(e^{\lambda x} Q(x)) = e^{\lambda x} P(D+\lambda) Q(x)$
    所以 $P^{-1}(D)(e^{\lambda x} Q(x)) = e^{\lambda x} P^{-1}(D+\lambda) Q(x)$

    >现在 $\dfrac{1}{P(D+\lambda)}$ 是一个关于 $D$ 的有理分式。
    因为 $Q(x)$ 是 $m$ 次多项式，$D^{m+1} Q(x) = 0$，所以我们只需将 $\dfrac{1}{P(D+\lambda)}$ 按 $D$ 的升幂展开到 $D^m$ 项（用多项式除法或形式级数），然后每一项直接对多项式求导即可

    > 形式级数计算 $\dfrac{1}{P(D+\lambda)}$ 
    >- 若 $\lambda$ 不是特征根时，$P(\lambda)\neq 0$
    将 $P(D+\lambda)$ 写成常数项加高阶项的形式：
    $$
    P(D+\lambda) = P(\lambda) + S(D)
    $$
    其中 $S(D)$ 是 $D$ 的幂次 $\ge 1$ 的项之和。
    则：
    $$
    \frac{1}{P(D+\lambda)} = \frac{1}{P(\lambda)} \cdot \frac{1}{1 + \frac{S(D)}{P(\lambda)}}
    $$
    利用 $\dfrac{1}{1+u} = 1 - u + u^2 - u^3 + \cdots$（形式级数）：
    $$
    \frac{1}{P(D+\lambda)} = \frac{1}{P(\lambda)} \left( 1 - \frac{S(D)}{P(\lambda)} + \left(\frac{S(D)}{P(\lambda)}\right)^2 - \cdots \right)
    $$
    截断到 $D^m$ 项即可。
    **例**：计算 $\dfrac{1}{(D+1)^2}$ 展开到 $D^2$ 项。
    $P(D+\lambda) = (D+1)^2 = 1 + 2D + D^2$，$P(\lambda)=1$，$S(D)=2D + D^2$。
    $$
    \dfrac{1}{(D+1)^2} = \dfrac{1}{1 + (2D + D^2)} = 1 - (2D + D^2) + (2D + D^2)^2 - \cdots
    $$
    截断到 $D^2$：$1 - 2D+3D^2$。
    作用在 $x^2$ 上：$(1 - 2D+3D^2)x^2 = x^2-2(2x)+3\times 2=x^2-4x+6$。
    >- 若 $\lambda$ 是特征根时，$P(\lambda)=0$
    此时 $P(D+\lambda)$ 的常数项 $P(\lambda)$为零，需要先提取 $D$ 的公因子。
    设 $\lambda$ 是 $k$ 重特征根，则 $P(D+\lambda)$ 可写为 $D^k \cdot R(D)$，其中 $R(0) \neq 0$。
    此时 $\dfrac{1}{P(D+\lambda)} = \dfrac{1}{D^k} \cdot \dfrac{1}{R(D)}$，其中 $\dfrac{1}{D^k}$ 表示 $k$ 次积分，而 $\dfrac{1}{R(D)}$ 再用上面的方法计算
    例：计算 $\dfrac{1}{D^2 + D}$ 的升幂展开到 $D$ 项。
    $$
    \dfrac{1}{D^2 + D} = \dfrac{1}{D} \cdot \dfrac{1}{1 + D} = \dfrac{1}{D} \cdot (1 - D + D^2 - \cdots)
    $$
    截断到 $D$：$\dfrac{1}{D} - 1 + D$。
    作用在 $x$ 上：$\dfrac{1}{D}x - 1\cdot x + Dx = \dfrac{x^2}{2} - x + 1$。
    也可以只把 $\dfrac{1}{1 + D}$ 展开到 $D$
    $$
    \dfrac{1}{D^2 + D} = \dfrac{1}{D} \cdot \dfrac{1}{1 + D} = \dfrac{1}{D} \cdot (1 - D + \cdots)
    $$
    截断到 $D$：$\dfrac{1}{D} - 1$。
    作用在 $x$ 上：$\dfrac{1}{D}x - 1\cdot x = \dfrac{x^2}{2} - x$。
    相差常数项不会影响，因为我们求的是特解

    > **封装了什么？**  
    计算 $\dfrac{1}{P(D+\lambda)}$ 是一个代数操作。
    这相当于把“设 $Q(x)$ → 代入 → 比较系数 → 解方程组”这一整套流程，封装成了“展开算子 → 逐项求导”的计算。

    实际上这里的指数也可以是复指数，所以遇到三角函数就用欧拉公式变成复指数再用微分算子法即可。

---

其实欧拉方程也可以用微分算子法，但这个的算子定义要变一下

设欧拉方程的一般形式为：
$$
a_n x^n y^{(n)}(x) + a_{n-1} x^{n-1} y^{(n-1)}(x) + \cdots + a_1 x y'(x) + a_0 y(x) = f(x)
$$

观察表达式 $x y'(x)$：
$$
x y'= x \cdot \dfrac{dy}{dx} = \dfrac{dy}{\dfrac{dx}{x}} = \dfrac{dy}{d(\ln x)} 
$$

这个变形揭示了：$y$ 对 $x$ 求导再乘 $x$，等价于对 $\ln x$ 求导。

于是我们令 $t = \ln x$（即 $x = e^t$），则 $y(x)=y(e^t)$，然后 $y(e^t)$ 记作 $Y(t)$，再定义算子：$D = \frac{d}{dt}$，则上述等式可写为：$x \frac{d}{dx} = D$

由等式 $x\dfrac{d}{dx} = D$，可推出对任意正整数 $k$：
$$
x^k \cdot y^{(k)}(x) = D(D-1)(D-2)\cdots(D-k+1) \cdot Y(t) 
$$

>证明（使用数学归纳法证明）：
归纳奠基：$k=1$ 时，
$$
x \cdot y'(x) = D\,Y(t)
$$
由 $xy'=x\cdot \dfrac{dy}{dx} = \dfrac{dy}{d\ln {x} } = \dfrac{dy}{dt}$，则成立。
归纳递推：假设对某个正整数 $k$，有
$$
x^k \cdot y^{(k)}(x) = P_k(D)\,Y(t)
$$
其中 $P_k(D) = D(D-1)(D-2)\cdots(D-k+1)$。
目标：证明 $k+1$ 时也成立。
对等式 $x^k y^{(k)}(x) = P_k(D)\,Y(t)$ 两边关于 $x$ 求导。
左边对 $x$ 求导：
$$
\frac{d}{dx}\left[x^k y^{(k)}(x)\right] = k x^{k-1} y^{(k)}(x) + x^k y^{(k+1)}(x) \tag{1}
$$
右边对 $x$ 求导：由于 $t = \ln x$，$\dfrac{dt}{dx} = \dfrac{1}{x}$，而右边是 $t$ 的函数，由链式法则 $\dfrac{d}{dx} = \dfrac{1}{x}\dfrac{d}{dt} = \dfrac{1}{x}D$，故
$$
\frac{d}{dx}\left[P_k(D)\,Y(t)\right] = \frac{1}{x} \cdot D\left[P_k(D)\,Y(t)\right] = \frac{1}{x} \cdot D P_k(D)\,Y(t) \tag{2}
$$
由 (1) = (2) 得：
$$
k x^{k-1} y^{(k)}(x) + x^k y^{(k+1)}(x) = \frac{1}{x} \cdot D P_k(D)\,Y(t)
$$
两边乘以 $x$：
$$
k x^k y^{(k)}(x) + x^{k+1} y^{(k+1)}(x) = D P_k(D)\,Y(t) 
$$
将第一项移到右边：
$$
x^{k+1} y^{(k+1)}(x) = D P_k(D)\,Y(t) - k x^k y^{(k)}(x) \tag{3}
$$
利用归纳假设 $x^k y^{(k)}(x) = P_k(D)\,Y(t)$ 替换 (3) 中的 $x^k y^{(k)}(x)$：
$$
x^{k+1} y^{(k+1)}(x) = D P_k(D)\,Y(t) - k P_k(D)\,Y(t)
$$
提取公因子 $P_k(D)Y(t)$：
$$
x^{k+1} y^{(k+1)}(x) = (D - k) P_k(D)\,Y(t)
$$
而
$$
(D - k) P_k(D) = (D - k) \cdot D(D-1)\cdots(D-k+1)
$$
将因子 $(D-k)$ 放到连乘的最后：
$$
(D - k) P_k(D) = D(D-1)\cdots(D-k+1)(D-k)
$$
这是 $P_{k+1}(D) = D(D-1)\cdots(D-k+1)(D-k)$。
因此：
$$
x^{k+1} y^{(k+1)}(x) = P_{k+1}(D)\,Y(t)
$$
即 $k+1$ 时也成立。
由数学归纳法，$x^k \cdot y^{(k)}(x) = D(D-1)(D-2)\cdots(D-k+1) \cdot Y(t)$ 对所有正整数 $k$ 成立。

> **封装了什么？**  
> 每次遇到欧拉方程，我们都要重复“令 $x=e^t$，然后用链式法则展开 $y'$，$y''$，$\cdots$”这一套操作。
> 把 $xy'$ 封装成算子 $D$，然后把链式法则求 $xy'$，$x^2y''$ 表达式封装成一个连乘形式的算子公式

>例：$x^2 y''(x) - 2x y'(x) + 2y(x) = x^3$。
令 $t = \ln x$，把 $y(x)$ 改写成以 $t$ 为自变量的函数 $Y(t)$，$D = d/dt$。
由连乘算子：
>
>- $x^2 y''(x) = D(D-1)Y(t) = (D^2 - D)Y(t)$
>- $x y'(x) = D Y(t)$
代入得：
$$
(D^2 - D)Y(t) - 2D Y(t) + 2Y(t) = e^{3t}
$$
$$
(D^2 - 3D + 2)Y(t) = e^{3t}
$$
由 $P(D) = D^2 - 3D + 2$，$\lambda = 3$，$P(3) = 9 - 9 + 2 = 2 \neq 0$：
$$
y_p(t) = \frac{1}{2} e^{3t}
$$
齐次通解 $y_h(t) = C_1 e^t + C_2 e^{2t}$。
故 $Y(t) = C_1 e^t + C_2 e^{2t} + \dfrac{1}{2} e^{3t}$。
代回 $t = \ln x$：
$$
y(x) = C_1 x + C_2 x^2 + \frac{1}{2} x^3
$$

>注意：前面默认 $x>0$，当 $x<0$ 时，则 $-x>0$，$t=\ln (-x)$，其实就是 $t=\ln \lvert x \rvert$
如果是欧拉方程的变体，只要令 $t=\ln \lvert ax+b \rvert$，然后就得到 $(ax+b)y'=aD$，$(ax+b)^k \cdot y^{(k)}(x) = a^k D(D-1)(D-2)\cdots(D-k+1) \cdot Y(t)$ 