# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bounded error for the maximum size of a finite Sidon set (Erdős Problem 30)

## Original statement

    For each positive integer $N$, let $h(N)$ be the largest cardinality of a Sidon subset of $\{1,\ldots,N\}$. Do there exist a real $C\ge0$ and a positive integer $N_0$ such that for every integer $N$ satisfying $N\ge N_0$,
    $$
    \bigl|h(N)-\sqrt N\bigr|\le C?
    $$
    In other words, does $h(N)=\sqrt N+O(1)$ as $N\to\infty$?

## Source or original work

    Paul Erdős, Some unsolved problems (1961), printed page 226, item 10. Erdős attributed the conjecture jointly to himself and Pál Turán in Extremal problems in number theory (1972), section II, equation (4), and again in Some problems and results on combinatorial number theory (1989), equation (14).

## Definitions and assumptions

    A set $A$ of integers is a Sidon set if the sums $a+b$ over pairs $a,b\in A$ with $a\le b$ are pairwise distinct. This includes pairs with $a=b$. The interval $\{1,\ldots,N\}$ includes both endpoints.

## Source attribution

Authors: Paul Erdős, Pál Turán

Location: Part I, item 10, printed page 226 (PDF page 6), the sentence after equation I.10.2.

Erdős printed the bounded-error suggestion in 1961. His later accounts explicitly credit Turán jointly for this conjecture. Erdős and Turán established the classical upper estimate with a quarter-power error. The Formal Conjectures authors record the bounded-error statement as a variant.

Previous manuscript commit: `c41875768bedf874a35a14614120126b7a498f93`

## 中文题名

有限西东集的最大基数与平方根之差是否有界（埃尔德什第 30 题）

## 中文题面

对每个正整数 $N$，令 $h(N)$ 为 $\{1,\ldots,N\}$ 的西东子集所能达到的最大基数。是否存在实数 $C\ge0$ 和正整数 $N_0$，使每个满足 $N\ge N_0$ 的整数 $N$ 都有
$$
\bigl|h(N)-\sqrt N\bigr|\le C?
$$
也就是说，当 $N\to\infty$ 时，是否有 $h(N)=\sqrt N+O(1)$？

## 中文假设

若整数集合 $A$ 中满足 $a\le b$ 的元素对 $a,b\in A$ 给出的和 $a+b$ 两两不同，则称该集合为西东（Sidon）集。允许 $a=b$。区间 $\{1,\ldots,N\}$ 包含两个端点。

## 中文来源说明

保罗·埃尔德什，《一些未解决的问题》（1961 年），印本第 226 页第 10 题。作者在《数论中的极值问题》（1972 年）第二节第（4）式和《组合数论中的一些问题与结果》（1989 年）第（14）式将猜想归为自己与帕尔·图兰共同提出。

## Mathematical value

This asks for one constant that controls the deviations in both directions at all sufficiently large endpoints.

## 中文价值说明

该猜想要求同一个常数在所有充分大的端点处同时控制极值偏高和偏低的幅度。
