# week6

> **定义 4.1 (奇解)**
> 
> 若对每一点 $Q\in\Gamma$, 邻域内有其他解在 $Q$ 处与 $\Gamma$ 相切, 则称 $\Gamma$ 为奇解.

> **定理 4.1 (奇解的必要条件即 $p$-判别式)**
> 
> 奇解必满足 $F=0$ 与 $F_p'=0$.

> **定理 4.2 (奇解的充分条件)**
> 
> 若 $y=\psi\left(x\right)$ 是解, 且 $F_y'\ne0$, $F_{pp}''\ne0$, $F_p'=0$, 则为奇解.

> **定理 4.3 (包络是奇解)**
> 
> 通积分的包络是微分方程的奇解.

> **定理 4.4 (包络满足 $C$-判别式)**
> 
> 包络满足 $V=0$ 与 $V_C'=0$.

> **定理 4.5 ($C$-判别式是包络的充分条件)**
> 
> 满足非退化条件时 $C$-判别曲线为包络.

## 4-2 题3

说明 $F_p'=0$ 条件不可缺少: $y=2x+p-\frac13p^3$.

### 解答 4-2 题3

由**定理 4.1 (奇解的必要条件即 $p$-判别式)**, 得 $y=2x\pm\frac23$. 其中 $y=2x-\frac23$ 是解但不是奇解, 因 $F_p'=3\ne0$.

$\blacksquare$

## 4-2 题4

证明: $y=0$ 是 $y'=E\left(y\right)$ 的奇解当且仅当 $\int_0^1\frac{\mathrm{d}y}{E\left(y\right)}$ 收敛.

### 解答 4-2 题4

由**定义 4.1 (奇解)**, 收敛时非平凡解在有限横坐标处到达 $y=0$ 并相切; 发散时只渐近逼近.

$\blacksquare$

## 4-3 题2

构造一个微分方程, 使其有奇解 $y=\sin{}x$.

### 解答 4-3 题2

取 $y=\sin{}x$ 的切线族 $y=x\cos{}a+\sin{}a-a\cos{}a$. 由**定理 4.4 (包络满足 $C$-判别式)** 与**定理 4.5 ($C$-判别式是包络的充分条件)**, 其包络为 $y=\sin{}x$. 令 $p=\cos{}a$, 得方程 $y=xp+\sqrt{1-p^2}-p\arccos{}p$. 由**定理 4.3 (包络是奇解)**, $y=\sin{}x$ 为奇解.

$\blacksquare$

## 5-1 题1

利用线性单摆方程估计重力加速度 $g$.

### 解答 5-1 题1

由单摆方程与线性单摆方程, $g=\frac{4\pi^2l}{T^2}$. 测量摆长 $l$ 与周期 $T$ 即可.

$\blacksquare$

## 5-1 题2

证明单摆振动不等时且可发生进动.

### 解答 5-1 题2

由首次积分, 得 $\frac12v^2+\frac{a^2}2x^2-\frac{a^2}{24}x^4=E$. 周期 $T\left(A\right)=\frac4a\int_0^{\pi/2}\frac{\mathrm{d}\varphi}{\sqrt{1-\frac{A^2}{12}\left(1+\sin^2\varphi\right)}}>\frac{2\pi}a$, 随振幅增大而增大. $E>\frac32a^2$ 时轨线不封闭, 对应进动.

$\blacksquare$

## 5-2 题2

叙述并证明 $n$ 维向量形式的 Picard 存在唯一性定理与 Peano 存在定理.

### 解答 5-2 题2

由标准微分方程组与向量形式 及积分方程等价性, Cauchy 问题等价于积分方程. 由 Picard 序列及其一致收敛估计 与 Weierstrass 判别法 (一致收敛), Picard 序列一致收敛, 取极限得解. 唯一性由 Ascoli 引理与 Gronwall 不等式 中的 Gronwall 不等式给出. Peano 定理由 Euler 折线与 Ascoli 引理与 Gronwall 不等式 中的 Ascoli 引理证明.

$\blacksquare$

## 5-2 题3

叙述并证明线性微分方程组初值问题解的存在唯一性定理.

### 解答 5-2 题3

$f\left(x,y\right)=A\left(x\right)y+e\left(x\right)$ 连续. 由 Lipschitz 条件, $\left|f\left(x,y_1\right)-f\left(x,y_2\right)\right|\le\left\|A\left(x\right)\right\|\left|y_1-y_2\right|$, 局部 Lipschitz. 由 Picard 存在唯一性定理 ($n$ 维向量形式) 局部存在唯一. 由 Gronwall 不等式, 解在有界区间上有界, 故可延拓到整个区间.

$\blacksquare$

## 5-3 题2

证明: 若解存在唯一, 则解对初值连续依赖.

### 解答 5-3 题2

由积分方程与 Cauchy 问题的等价性 与 Ascoli 引理, 任一收敛子列的极限满足积分方程. 由唯一性, 所有子列收敛到同一极限, 故整体一致收敛.

$\blacksquare$

## 5-3 题3

举例说明: 不满足唯一性时, 积分曲线族不能局部视作平行直线族.

### 解答 5-3 题3

反例: $y'=3y^{2/3}$. $y\equiv0$ 与 $y=\left(x-c\right)^3$ 均为解, 无穷多条解过原点. 由**定理 5.1 的推论 (解对初值的连续依赖性)**, 一一映射依赖唯一性, 唯一性失效时映射不再一一.

$\blacksquare$
