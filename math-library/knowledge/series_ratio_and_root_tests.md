The Ratio and Root Tests

## What to write before solving

1. **Goal.** “I need to decide whether this series converges absolutely.” Adapt this sentence to the question. Absolute convergence means that $\sum \lvert a_n\rvert$ converges, which also guarantees that $\sum a_n$ converges.
2. **First move.** “I notice ___ in $a_n$, so I’ll try ___ because ___.” Name the feature and the algebra it makes easier.

| What I notice | What I would write |
| --- | --- |
| A factorial or an exponential factor | “I’ll try the Ratio Test because dividing consecutive terms lets me cancel common factors.” |
| The whole term has the form $(b_n)^n$ | “I’ll try the Root Test because taking the $n$th root leaves the magnitude of the base.” |
| The terms clearly fail to approach zero | “I’ll use the Test for Divergence because convergence requires $a_n\to 0$.” |

## How to apply either test

| Test | Limit to compute | How to say it aloud |
| --- | --- | --- |
| Ratio Test | $L=\lim_{n\to\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ | “Divide the next term by the current term, take the absolute value, then take the limit.” |
| Root Test | $L=\lim_{n\to\infty}\sqrt[n]{\lvert a_n\rvert}$ | “Take the $n$th root of the magnitude of the current term, then take the limit.” |

For the Ratio Test, the terms in the denominator must be nonzero for all sufficiently large $n$. Both tests use the same decision rule.

```math
\boxed{\begin{aligned}
0\le L<1 &\quad\Longrightarrow\quad \text{the series converges absolutely} \\
L>1\text{ or }L=\infty &\quad\Longrightarrow\quad \text{the series diverges} \\
L=1 &\quad\Longrightarrow\quad \text{the test is inconclusive}
\end{aligned}}
```

## Ratio Test example

Consider $\sum_{n=1}^{\infty}\frac{(-4)^n}{n!}$. Write the next term by replacing every $n$ with $n+1$. Dividing by the current term means multiplying by its reciprocal. The absolute value removes the alternating sign.

```math
\begin{aligned}
\left\lvert\frac{a_{n+1}}{a_n}\right\rvert
&=\frac{4^{n+1}}{(n+1)!}\cdot\frac{n!}{4^n} \\
&=\frac{4\cdot4^n}{(n+1)n!}\cdot\frac{n!}{4^n}
=\frac{4}{n+1}.
\end{aligned}
```

Since $L=\lim_{n\to\infty}\frac{4}{n+1}=0<1$, the series converges absolutely by the Ratio Test.

## Root Test example

Consider $\sum_{n=1}^{\infty}\left(\frac{n}{4n+1}\right)^n$. The base is positive. Taking the $n$th root removes the outer power. Dividing the numerator and denominator by $n$ reveals the limit.

```math
\sqrt[n]{\lvert a_n\rvert}
=\frac{n}{4n+1}
=\frac{1}{4+1/n}
\longrightarrow \frac14.
```

Since $L=\frac14<1$, the series converges absolutely by the Root Test.

## Why geometric series appear in the proof

For a geometric series with nonzero terms, the ratio $a_{n+1}/a_n$ is the same number $r$ at every step. The Ratio Test also works when the ratio varies. In the factorial example it is the magnitude $4/(n+1)$ that varies with $n$.

If the ratio limit satisfies $L<1$, choose a number $r$ between $L$ and $1$. Eventually each term’s magnitude is at most $r$ times the previous one. After $k$ steps, $\lvert a_{N+k}\rvert\le\lvert a_N\rvert r^k$. The geometric series with these upper bounds converges, so the tail converges absolutely by direct comparison.

For the Root Test, the same choice of $r$ eventually gives $\sqrt[n]{\lvert a_n\rvert}<r$. Raising both sides to the $n$th power gives the geometric bound $\lvert a_n\rvert<r^n$.

## What to do when the limit is 1

Write “The test is inconclusive,” then use another feature of the series. Switching between the Ratio and Root Tests cannot settle this case.

| Series | Why the Ratio Test gives $L=1$ | What decides convergence |
| --- | --- | --- |
| $\sum_{n=1}^{\infty}1/n$ | $n/(n+1)\to1$ | The harmonic series diverges. |
| $\sum_{n=1}^{\infty}1/n^2$ | $(n/(n+1))^2\to1$ | The $p$-series converges because $p=2>1$. |

In textbook Example 5, the displayed solution switches to the reciprocal of the term in the question. The stated term is $a_n=(1+1/n)^n$. Its $n$th root approaches $1$, so the Root Test is inconclusive. The term itself approaches $e$, so the series diverges by the Test for Divergence. The reciprocal term approaches $1/e$, which also gives divergence.

## If the question asks for an estimate

The test limit $L$ describes the terms’ behavior. To estimate the sum, compute a partial sum $S_N$ and bound the omitted tail. For alternating terms with magnitudes decreasing to zero, the error is at most $\lvert a_{N+1}\rvert$. If successive term magnitudes from $a_{N+1}$ onward have ratio at most $r<1$, a geometric tail gives $\lvert S-S_N\rvert\le\lvert a_{N+1}\rvert/(1-r)$.
