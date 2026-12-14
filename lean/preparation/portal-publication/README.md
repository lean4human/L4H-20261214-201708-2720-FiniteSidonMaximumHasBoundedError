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
