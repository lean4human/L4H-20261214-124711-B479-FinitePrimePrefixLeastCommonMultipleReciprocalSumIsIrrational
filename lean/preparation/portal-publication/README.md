# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 269 on the irrationality of the sum of reciprocals of prefix least common multiples for a finite prime set

## Original statement

    For every finite set $P$ of primes with $|P|\ge 2$, let $a_1<a_2<\cdots$ enumerate all positive integers whose prime divisors belong to $P$. For each $n\ge 1$, set $L_n=\operatorname{lcm}(a_1,\ldots,a_n)$.
    
    The real series
    $$\sum_{n=1}^{\infty}\frac{1}{L_n}$$
    is irrational. The sum includes one term for each index $n$, even when several indices give the same denominator.

## Source or original work

    Paul Erdős, Letter to the Editor, The Fibonacci Quarterly 12 (1974), no. 4, p. 335, letter dated January 1, 1973. The finite-prime hypothesis is explicit in his 1988 restatement on p. 106.

## Definitions and assumptions

    The enumeration starts at $a_1=1$, since $1$ has no prime divisors. Each $L_n$ is the least common multiple in the positive integers of a nonempty prefix.

## Source attribution

Authors: Paul Erdős

Location: The Fibonacci Quarterly, vol. 12, no. 4, p. 335, conjecture after the New Year greeting. The last sentence of the prime-sequence paragraph on p. 106 of the 1988 restatement gives the finite set size condition.

Paul Erdős posed the conjecture in his letter dated January 1, 1973, published in 1974, and restated it in 1988. The checked references give related results for distinct denominators and for infinite prime sets.

Previous manuscript commit: `96c6bbde89039b33451d3941052169a23a5bdfb5`

## 中文题名

Erdős 第 269 题（有限素数集下前缀最小公倍数倒数和的无理性）

## 中文题面

对任意满足 $|P|\ge 2$ 的有限素数集 $P$，令 $a_1<a_2<\cdots$ 严格递增地枚举所有素因子均属于 $P$ 的正整数。对每个 $n\ge 1$，设 $L_n=\operatorname{lcm}(a_1,\ldots,a_n)$。

实数级数
$$\sum_{n=1}^{\infty}\frac{1}{L_n}$$
的和是无理数。每个下标 $n$ 都贡献一项，分母相同的项也分别计入。

## 中文假设

序列从 $a_1=1$ 开始，因为 $1$ 没有素因子。每个 $L_n$ 都是在正整数中对一个非空前缀取最小公倍数。

## 中文来源说明

Paul Erdős，《致编辑的信》，The Fibonacci Quarterly 第 12 卷第 4 期（1974 年），第 335 页。信件署 1973 年 1 月 1 日。1988 年重述第 106 页明确有限素数集的大小条件。

## Mathematical value

The proposition fixes the finite prime set, the increasing enumeration, and the multiplicity of each denominator. A proof settles Erdős’s conjecture for every admissible set, and a counterexample gives an admissible set with a rational sum.

## 中文价值说明

该命题固定有限素数集、严格递增枚举和各分母的计项方式。证明覆盖所有符合条件的素数集，否证则给出一个级数和为有理数的合规素数集。
