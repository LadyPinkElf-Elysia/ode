## 封闭性

求导运算对多项式，指数，三角函数封闭，且对多项式×指数、多项式×三角函数、指数×三角函数、指数×多项式×三角函数这种复合类型也封闭

我们先证明这四种复合类型对求导是封闭的并推导出待定系数法怎么设这些形式的特解：

- 多项式×指数：
    设多项式最高次数为 $m$，指数形式为 $e^{\lambda x}$，则设 $y^*=(a_mx^m+\cdots+a_1x+a_0)\cdot e^{\lambda x}$
    ${y^*}'=(ma_mx^{m-1}+\cdots+a_1)\cdot e^{\lambda x}+\lambda (a_mx^m+\cdots+a_1x+a_0)\cdot e^{\lambda x}$
    也就是说 $y^*$ 求导后的 ${y^*}'$ 仍然是多项式×指数这一形式，多项式的最高次数可能变，但还是多项式
    如果二阶常系数线性微分方程，其中 $P(x)$ 是 $m$ 次多项式:
    $$
    y''+ay'+by=P(x)e^{\lambda x}
    $$
    由于系数都是常数，且 $P(x)e^{\lambda x}$ 是多项式×指数。那么 $y^*,{y^*}',{y^*}''$ 也一定是 多项式×指数的形式
    设 $y^*=Q(x)e^{\lambda x}$ （$Q(x)$ 是个次数待定的多项式），则：
    $$
    \begin{aligned}
        {y^*}'&=Q'(x)e^{\lambda x}+\lambda Q(x)e^{\lambda x} \\
        {y^*}''&=Q''(x)e^{\lambda x}+2\lambda Q'(x)e^{\lambda x}+\lambda^2 Q(x)e^{\lambda x}
    \end{aligned}
    $$
    代入原方程，则：
    $$
    Q''(x) + (2\lambda+a)Q'(x) + (\lambda^2+a\lambda+b)Q(x)=P(x)
    $$
    - 若 $\lambda$ 不是特征根，则 $\lambda^2+a\lambda+b \neq 0$，那么 $P(x)$ 就和 $Q(x)$ 是同次多项式，由于 $P(x)$ 是 $m$ 次多项式，那么 $Q(x)$ 也是 $m$ 次多项式
    - 若 $\lambda$ 是一重特征根，则 $\lambda^2+a\lambda+b=0$，$2\lambda+a \neq 0$，那么 $P(x)$ 就和 $Q'(x)$ 是同次多项式，由于 $P(x)$ 是 $m$ 次多项式，那么 $Q(x)$ 是 $m+1$ 次多项式
    - 若 $\lambda$ 是二重特征根，则 $\lambda^2+a\lambda+b=0$，$2\lambda+a=0$，那么 $P(x)$ 就和 $Q''(x)$ 是同次多项式，由于 $P(x)$ 是 $m$ 次多项式，那么 $Q(x)$ 是 $m+2$ 次多项式

    > 实际上是特征根时，只要乘上 $x^k$ （$k$ 是特征根重数）即可，不必待定完整的 $m+k$ 次多项式（所谓的特征根重数就是 $\lambda$ 是特征根相同的个数，如果特征根有一个根和 $\lambda$  相同，特征根重数就是 $1$，有两个相同重数就是 $2$，一个都不相同就是 $0$）
    为什么呢？思考一下，因为 $\lambda$ 是 $k$ 重特征根，那么齐次通解一定会有 $C_1e^{\lambda x}+\cdots+C_kx^{k-1}e^{\lambda x}$，如一重特征根，齐次通解中一定有 $C_1e^{\lambda x}$，二重特征根，齐次通解中一定有 $C_1e^{\lambda x}+C_2xe^{\lambda x}$。
    如果待定完整的 $m+k$ 次多项式，实际上低于 $k$ 次的项都是齐次解，会被任意常数吸收。
    比如是一重特征根，齐次通解有 $C_1e^{\lambda x}$，待定 $m+1$ 次多项式时，$y^*=(a_{m+1}x^{m+1}+\cdots+a_1x+a_0)e^{\lambda x}=(a_{m+1}x^{m+1}+\cdots+a_1x)e^{\lambda x}+a_0e^{\lambda x}$，$a_0e^{\lambda x}$ 实际上就是齐次解，会被任意常数吸收，所以没必要待定出来，所以只要待定 $y^*=x^kQ(x)e^{\lambda x}$ （$k$ 是特征根重数，$Q(x)$ 是 $m$ 次多项式）
- 多项式×三角函数：
    可以利用欧拉公式把三角函数变成复指数，然后就可以化归为第一种形式：多项式×指数了。
    如果非齐次项是 $P(x)\sin{\beta x}$ 或 $P(x)\cos{\beta x}$，那么只要先求这个方程对应的复方程 $P(x)e^{i\beta x}$ 的特解，再根据是正弦还是余弦，求特解的虚部还是实部

    > 为什么能取实部、虚部？
    方程 $y''+ay'+by=P(x)\cos \beta x$ 或 $y''+ay'+by=P(x)\sin \beta x$ 是**实系数**的：左边只对函数求导、乘常数、相加，不含复数，是实系数线性运算
    对任意复数 $Y=u+iv$，利用线性性，可以让实系数线性算子 $L$ 作用时实部与虚部分开：
    $$
    L(Y)=L(u+iv)=L(u)+L(iv)=L(u)+i\,L(v)
    $$
    对 $L(Y)$ 取实部实际就是对 $L(u)+i\,L(v)$ 取实部，右边的实部就是 $L(u)$，其中 $u$ 就是 $Y$ 的实部 ，即 $\operatorname{Re}(L(Y))=L(\operatorname{Re}Y)$
    也就是**先被算子作用再取实部，等于先取实部再被算子作用**：
    $$
    \operatorname{Re}(L(Y))=L(\operatorname{Re}Y)
    $$
    虚部同理
    $$
    \operatorname{Im}(L(Y))=L(\operatorname{Im}Y)
    $$
    复方程右边的 $P(x)e^{i\beta x}=P(x)(\cos \beta x+i\sin \beta x)$，实部是 $P(x)\cos \beta x$、虚部是 $P(x)\sin \beta x$。两边取实部：
    $$
    L(\operatorname{Re}Y)=\operatorname{Re}(P(x) e^{i \beta x})=P(x)\cos \beta x
    $$
    这就是原 $\cos$ 型方程，所以 $\operatorname{Re}Y$ 是它的特解。
    取虚部同理得 $L(\operatorname{Im}Y)=P(x)\sin \beta x$。
    取实部对应 $\cos$ 型、取虚部对应 $\sin$ 型，来自实系数线性算子作用与取实部、取虚部可交换。

    对实多项式×复指数来说，第一种形式的结论也适用。只不过对应的封闭族是复多项式×复指数，因为实多项式×复指数对求导并不封闭，求导后，多项式的系数就是复数，变成复多项式了，所以对应的特解应该设成复多项式×复指数。

    对于二阶常系数非齐次线性微分方程，其中 $P(x)$ 是 $m$ 次的实系数多项式
    $$
    y''+ay'+by=P(x)\cos \beta x
    $$
    对应的复方程是：
    $$
    Y''+aY'+bY=P(x)e^{i\beta x}
    $$
    根据封闭性，设 $Y^*=Q(x)e^{i\beta x}$ （$Q(x)$ 是次数待定的复多项式，把实多项式和虚多项式分离，$Q(x)=U(x)+iV(x)$，$U(x),V(x)$ 都是和 $Q(x)$ 同次的实多项式）
    $$
    \begin{aligned}
    Y^* &= e^{i\beta x} Q(x) \\
    &= (\cos\beta x + i\sin\beta x)(U(x) + i V(x)) \\
    &= (U(x) \cos\beta x - V(x) \sin\beta x)+i(U(x) \sin\beta x + V(x) \cos\beta x) 
    \end{aligned}
    $$
    原方程是 $\cos \beta x$，那么取复特解的实部，若原方程是 $\sin \beta x$，那么取复特解的虚部

    形式二同样要考虑是否是特征根，只不过要考虑的是 $i\beta$ 是不是特征根（因为此时的 $\lambda$ 是复指数的 $\lambda$ 了）

    - 如果 $i\beta$ 不是特征根，那么 $P(x)$ 与 $Q(x)$ 是同次的，$U(x),V(x)$ 是 $m$ 次实多项式，因此原方程的特解形式应该是两个 $m$ 次多项式分别和正余弦相乘再相加，这两个多项式就用 $u(x),v(x)$ 表示
    那么只要待定 $y^*=u(x)\cos \beta x+v(x) \sin \beta x$（$u(x),v(x)$ 是 $m$ 次的实多项式）
    - 如果 $i\beta$ 是特征根，那么就待定 $y^*=x(u(x)\cos \beta x+v(x) \sin \beta x)$（$u(x),v(x)$ 是 $m$ 次的实多项式）

    >因为实系数的特征方程的特征根如果是复数，那么总是成对出现，对于二阶来说，不可能有二重的，所以只有乘 $x$ 的
  
- 指数×三角函数：
    可以利用欧拉公式把三角函数变成复指数，然后就可以化归为第一种形式：多项式×指数了。
    如果非齐次项是 $e^{\lambda x}\cos \beta x$ 或 $e^{\lambda x}\sin \beta x$，对应复方程的非齐次项是 $e^{(\lambda+i\beta)x}$，这里的多项式是常数 $1$

    对于实常数×复指数来说，第一种形式的结论也适用。只不过对应的封闭族是复常数×复指数，因为实常数×复指数对求导并不封闭，求导后，常数就是复数，所以对应的特解应该设成复常数×复指数。

    对于二阶常系数非齐次线性微分方程
    $$
    y''+ay'+by=e^{\lambda x}\cos \beta x
    $$
    对应的复方程是：
    $$
    Y''+aY'+bY=e^{(\lambda+i\beta)x}
    $$
    根据封闭性，设 $Y^*=De^{(\lambda+i\beta)x}$（$D$ 是复常数，可写成 $D=D_1+iD_2$）
    $$
    \begin{aligned}
    Y^*&=De^{(\lambda+i\beta)x} \\
    &=(D_1 + i D_2) e^{\lambda x}(\cos\beta x + i\sin\beta x) \\
    &= e^{\lambda x}\big[ (D_1\cos\beta x - D_2\sin\beta x) + i\,(D_1\sin\beta x + D_2\cos\beta x) \big] 
    \end{aligned}
    $$
    原方程是 $\cos \beta x$，那么取复特解的实部，若原方程是 $\sin \beta x$，那么取复特解的虚部

    形式三同样要考虑是否是特征根，只不过要考虑的是 $\lambda+i\beta$ 是不是特征根。

    - 如果 $\lambda+i\beta$ 不是特征根，那么待定 $y^*=(d_1 \cos \beta x+d_2 \sin \beta x)e^{\lambda x}$
    - 如果 $\lambda+i\beta$ 是特征根，那么待定 $y^*=x(d_1 \cos \beta x+d_2 \sin \beta x)e^{\lambda x}$

- 指数×多项式×三角函数：
    可以利用欧拉公式把三角函数变成复指数，然后就可以化归为第一种形式：多项式×指数了。
    如果非齐次项是 $P(x)e^{\lambda x}\cos \beta x$ 或 $P(x)e^{\lambda x}\sin \beta x$，对应复方程的非齐次项是 $P(x)e^{(\lambda+i\beta)x}$

    实多项式×复指数不封闭，特解设复多项式×复指数。

    对于二阶常系数非齐次线性微分方程，其中 $P(x)$ 是 $m$ 次的实系数多项式
    $$
    y''+ay'+by=P(x)e^{\lambda x}\cos \beta x
    $$
    对应的复方程是：
    $$
    Y''+aY'+bY=P(x)e^{(\lambda+i\beta)x}
    $$
    根据封闭性，设 $Y^*=Q(x)e^{(\lambda+i\beta) x}$ （$Q(x)$ 是次数待定的复多项式，把实多项式和虚多项式分离，$Q(x)=U(x)+iV(x)$，$U(x),V(x)$ 都是和 $Q(x)$ 同次的实多项式）
    $$
    \begin{aligned}
    Y^* &= e^{(\lambda+i\beta) x} Q(x) \\
    &= e^{\lambda x}(\cos\beta x + i\sin\beta x)(U(x) + i V(x)) \\
    &= e^{\lambda x}[(U(x) \cos\beta x - V(x) \sin\beta x)+i(U(x) \sin\beta x + V(x) \cos\beta x)]
    \end{aligned}
    $$
    原方程是 $\cos \beta x$，那么取复特解的实部，若原方程是 $\sin \beta x$，那么取复特解的虚部

    形式四同样要考虑是否是特征根，只不过要考虑的是 $\lambda+i\beta$ 是不是特征根。

    - 如果 $\lambda+i\beta$ 不是特征根，那么待定 $y^*=(u(x)\cos \beta x+v(x) \sin \beta x)e^{\lambda x}$（$u(x),v(x)$ 是 $m$ 次的实多项式）
    - 如果 $\lambda+i\beta$ 是特征根，那么待定 $y^*=x(u(x)\cos \beta x+v(x) \sin \beta x)e^{\lambda x}$（$u(x),v(x)$ 是 $m$ 次的实多项式）

实际上上面的并不局限于二阶常系数线性微分方程，一般的，对于 $n$ 阶常系数线性方程也适用。只不过特征根的重数 $k$ 范围就变了，可以从 $0$ 到 $n$ （如果是复数特征根，由于复根成对，重数应该为 $0$ 到 $\lfloor \frac{n}{2} \rfloor$），特解形式一样，只不过考虑特征根乘上 $x^k$ 
    