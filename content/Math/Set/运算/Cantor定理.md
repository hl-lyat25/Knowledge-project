> [!note] 定理 1：Cantor
> 对任意集合 $A$，$\left|\mathcal{P}(A)\right|>\left|A\right|$.

**证明** 设 $f:A\to\mathcal{P}(A)$ 是任意映射，令 $$B=\{x\in A\mid x\notin f(x)\}.$$ 由分离公理模式，$B\subseteq A$，故 $B\in\mathcal{P}(A)$. 若存在 $x_0\in A$ 使 $f(x_0)=B$，则 $x_0\in B\iff x_0\notin f(x_0)=B$，矛盾. 故不存在这样的 $x_0$，即 $f$ 不是满射，从而 $A$ 与 $\mathcal{P}(A)$ 不可能等势. 又 $x\mapsto\{x\}$ 是 $A$ 到 $\mathcal{P}(A)$ 的单射，故 $\left|\mathcal{P}(A)\right|>\left|A\right|$.

不存在最大的基数.
