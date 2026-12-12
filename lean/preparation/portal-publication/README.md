# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Trace-norm convergence of Cauchy corners to a half-line side

## Original statement

    Prove that $C_\infty$ is trace class and that $\|C_\infty-C_N\|_1\to0$ as $N\to\infty$. Show that the full trace norms $\|C_N\|_1$ increase to $\|C_\infty\|_1$.

## Source or original work

    loning, Trureturing Books, issue 10057, 2026. First checklist item, the half-line limit with the shorter side fixed.

## Definitions and assumptions

    Fix $a>0$ and a finite length $m\ge 0$. For $N\ge m$, use the rectangular kernel $[a-i(u+v)]^{-1}$ on $(0,m)\times(0,N)$ or on its transpose, with the same orientation throughout. Denote the zero-extended operator on complex $L^2(\mathbb R)$ by $C_N$, and use $C_\infty$ when the longer interval is $(0,\infty)$.

## Source attribution

Authors: loning

Location: First checklist item, the half-line limit with the shorter side fixed. 核对清单第一项，固定短边的半直线极限。

loning supplied the subsequent written proof in the same issue thread. The rotated integral and the longer interval, followed by the final paragraph of The square and compression. The estimate on a tail starting at the truncation gives convergence in trace norm. loning 在同一议题的后续评论中给出了书面证明。旋转积分与长区间一节，以及方形与压缩一节的末段。从截断点起的尾项估计给出迹范数收敛。

Previous manuscript commit: `03ad9d068f9d63d56bc7ab51977a85d542221902`

## 中文题面

证明 $C_\infty$ 属于迹类，且当 $N\to\infty$ 时 $\|C_\infty-C_N\|_1\to0$。证明完整迹范数 $\|C_N\|_1$ 单调趋于 $\|C_\infty\|_1$。
