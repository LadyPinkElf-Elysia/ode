## 其他方程化归

伯努利方程，其中 $n \neq 1$：

$$
y' + P(x)\,y = Q(x)\,y^n
$$

书本上会用换元 $z=y^{1-n}$ ，展示如何将非线性转化为线性，再求解这个

但本文出发点在于，为什么是这样（即为什么想到令 $z=y^{1-n}$ 这样的换元）

首先，这是非线性方程。
我们要把非线性化归为线性，就要让右边 $y$ 的次幂为0，可以两边同除 $y^n$

则：

$$
y'\cdot y^{-n} + P(x)\,y^{1-n} = Q(x)
$$

现在微分方程的出现 $y'\cdot y^{-n}$ 这样的非线性项，为了消除这个非线性项，我们可以把这个整体看成一个新函数。

因为 $(y^{1-n})'=(1-n)y^{-n}\cdot y'$，所以上式两边同乘 $1-n$

$$
(y^{1-n})' + (1-n)P(x)\,y^{1-n} = (1-n)Q(x)
$$

把 $y^{1-n}$ 整体打包换元成 $z$，则：

$$
(z)' + (1-n)P(x)\,z = (1-n)Q(x)
$$

现在已经是线性方程，求出 $z$，再反代即可，不再赘述

---

黎卡提方程：

$$
y'=P(x)y^2+Q(x)y+R(x)
$$

书本上会设该方程的一个特解 $y^*$，然后设通解 $y=y^*+\dfrac{1}{u(x)}$，然后代入原方程，化简得 $u'+(2P(x)y^*+Q(x))u+P(x)=0$，这是一个一阶线性微分方程

但本文的出发点在于，为什么是这样？（即为什么想到令 $y=y^*+\dfrac{1}{u(x)}$ 这样的换元）

首先，这是一个非线性方程。
我们观察，这个方程的非线性项来源于 $y^2$，我们尝试通过一定手段把 $y^2$ 项消除。

已知 $y^*$ 满足 ${y^*}'=P(x){y^*}^2+Q(x)y^*+R(x)$，我们尝试做差，因为做差后可以用导数的差就是函数差的导数，将 $y'-{y^*}'$转化为${y-y^*}'$

因此令 $z=y-y^*$，则 $(y-y^*)'=P(x)(y^2-{y^*}^2)+Q(x)(y-y^*)$变成 $z'=P(x)z\cdot(z+2y^*)+Q(x)z$，故而 $z'-(2y^*\cdot P(x)+Q(x))z=P(x)z^2$ 是一个伯努利方程

而这个我们只需要再做一次换元 $z=\dfrac{1}{u(x)}$，则 $z'=-\dfrac{u'}{u^2}$

代入得 $-\dfrac{u'}{u^2}-(2y^*{P(x)}+Q(x))\dfrac{1}{u}=P(x)\dfrac{1}{u^2}$

化简得 $u'+(2y^*P(x)+Q(x))u+P(x)=0$，这是一个一阶线性微分方程，剩下不再赘述

---

欧拉方程

$$
x^2y''+pxy'+qy=0
$$

书本上会用换元 $x=e^t$，展示如何将变系数转化为常系数，再求解这个

但本文出发点在于，为什么是这样？（即为什么想到令 $x=e^t$ 这样的换元）

首先，这是一个变系数方程，分析式子，发现 $x$ 的次幂与 $y$ 的导数次幂相等，即有 $x^2y'',x^1y',x^0y$ 这样的结构。
如果我们能把这个整体化成一个函数的导数就好了，这样就是一个常系数方程

根据：

$$
\begin{aligned}
   xy'
   &=x\cdot \dfrac{dy}{dx} \\[4pt]
   &= \dfrac{x}{dx} \cdot dy \\[4pt]
   &= \dfrac{1}{\dfrac{dx}{x} } \cdot dy \\[4pt]
   &= \dfrac{dy}{ d\ln x } \\[4pt]
\end{aligned}
$$

把 $\ln x$当成一个整体 $t$，问题就变成了 $y$ 关于 $t$ 的微分方程（即令 $t=\ln x$）

因为这样 $\dfrac{dy}{d\ln x}$ 变成了 $\dfrac{dy}{dt}$，即：

$$
xy' = \dfrac{dy}{dt}
$$

那对于 $x^2y''$，我们还需要再处理，因为 $y'' = \dfrac{d}{dx}\left( \dfrac{dy}{dx} \right) = \dfrac{d}{dx}\left( \dfrac{1}{x} \cdot \dfrac{dy}{dt} \right)$

>注：这里用到了刚才的结果 $\dfrac{dy}{dx} = \dfrac{1}{x} \cdot \dfrac{dy}{dt}$

继续求导（对 $x$ 求导时， $\dfrac{1}{x}$和$\dfrac{dy}{dt}$ 都要分别对 $x$ 求导）：

$$
\begin{aligned}
   y'' 
   &= \frac{d}{dx}\left( \frac{1}{x} \cdot \frac{dy}{dt} \right) \\[4pt]
   &= \frac{d}{dx}\left( \frac{1}{x} \right) \cdot \frac{dy}{dt} + \frac{1}{x} \cdot \frac{d}{dx}\left( \frac{dy}{dt} \right)\\[4pt]
   &= -\frac{1}{x^2} \cdot \frac{dy}{dt} + \frac{1}{x} \cdot \left( \frac{1}{x} \cdot \frac{d^2y}{dt^2} \right) \\[4pt]
   &= \frac{1}{x^2}\left( \frac{d^2y}{dt^2} - \frac{dy}{dt} \right) \\[4pt]
\end{aligned}
$$

>注：第二项中，由链式法则：$\dfrac{d}{dx}\left( \dfrac{dy}{dt} \right) = \dfrac{dt}{dx} \cdot \dfrac{d^2y}{dt^2} = \dfrac{1}{x} \cdot \dfrac{d^2y}{dt^2}$

因此：

$$
x^2 y'' = \frac{d^2y}{dt^2} - \frac{dy}{dt}
$$

>或者写成导数的形式
$$
\begin{aligned}
   y''(x)
   &=[ y'(x) ]' \\[4pt]
   \textnormal{因为}xy'(x) &= \dfrac{dy}{dt}=y'(t) ，t=\ln x \\[4pt]
   \textnormal{则}y'(x) &= \dfrac{1}{x} \cdot y'(t) \\[4pt]
   \textnormal{即}[ y'(x) ]' &=[\dfrac{1}{x} \cdot y'(t)]' \\[4pt]
   &= [-\dfrac{1}{x^2} \cdot y'(t) + \dfrac{1}{x} y''(t) \cdot t' ] \\[4pt]
   &= [-\dfrac{1}{x^2} \cdot y'(t) + \dfrac{1}{x} y''(t) \cdot (\ln x)' ] \\[4pt]
   &= [-\dfrac{1}{x^2} \cdot y'(t) + \dfrac{1}{x^2} y''(t) ] \\[4pt]
   &= \dfrac{1}{x^2} \left[ y''(t) - y'(t) \right] \\[4pt]
   \\
   \textnormal{因此} y''(x) &= \dfrac{1}{x^2} \left[ y''(t) - y'(t) \right] \\[4pt]
\end{aligned}
$$

现在把 $xy'$ 和 $x^2y''$ 代入原方程 $x^2y''+pxy'+qy=0$，每一项都变成了对 $t$ 的导数：

$$
\left( \frac{d^2y}{dt^2} - \frac{dy}{dt} \right) + p\left( \frac{dy}{dt} \right) + qy = 0,
$$

整理得：

$$
\frac{d^2y}{dt^2} + (p-1)\frac{dy}{dt} + qy = 0
$$

即：

$$
y''(t)+(p-1)y'(t)+qy(t)=0
$$

这就是一个关于 $t$ 的二阶常系数线性微分方程，求出 $y(t)$，再代入 $t=\ln x$ 即可。

>若方程中出现 $(ax+b)^k y^{(k)}(x)$ 这种欧拉方程的推广形式，令 $u = ax+b$，$t = \ln u$，方法基本相同