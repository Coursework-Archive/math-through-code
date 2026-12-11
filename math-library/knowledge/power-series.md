# Power Series

Section 11.8 · Calculus II

## Recognize a power series

A power series centered at $a$ has the form

```math
\boxed{\sum_{n=0}^{\infty} c_n(x-a)^n
= c_0+c_1(x-a)+c_2(x-a)^2+\cdots}
```

- $n$ counts the terms. Each coefficient $c_n$ can depend on $n$ and is constant with respect to $x$.
- $a$ is the value that makes $x-a=0$. Powers of $x$ give center $0$. Powers of $x+5$ give center $-5$.
- At $x=a$, every positive power vanishes. Only the constant term remains, so the series always converges absolutely at its center.
- Fixing $x$ gives a numerical series. Wherever that series converges, its sum defines a function $f(x)$. Those values of $x$ form its domain.

For example, when $a=0$ and every $c_n=1$, the result is the geometric series $\sum_{n=0}^{\infty}x^n$. Its sum is $1/(1-x)$ for $\lvert x\rvert<1$.

## Find the radius of convergence

1. Identify the center $a$ and write the entire summand as $a_n$. Hold $x$ fixed while taking the limit as $n\to\infty$.
2. Choose the test that simplifies the term.

| What do I see? | What do I try? | Why? |
| --- | --- | --- |
| Factorials or powers that cancel between consecutive terms | Ratio Test, $L=\lim_{n\to\infty}\lvert a_{n+1}/a_n\rvert$ | For $x\ne a$, dividing $(x-a)^{n+1}$ by $(x-a)^n$ leaves $x-a$. |
| An expression raised to the $n$th power | Root Test, $L=\lim_{n\to\infty}\sqrt[n]{\lvert a_n\rvert}$ | Taking the root of $\lvert u\rvert^n$ leaves $\lvert u\rvert$. |
| A geometric series with common ratio $r(x)$ | Solve $\lvert r(x)\rvert<1$. | This gives the convergence condition directly. |

3. For the Ratio or Root Test, solve $L<1$ for $x$ to find absolute convergence. Values giving $L>1$ give divergence. When $L=1$, use another test.
4. For a positive finite radius, isolate the distance from the center. The bound on that distance is $R$.

```math
\boxed{\lvert x-a\rvert<R
\quad\Longleftrightarrow\quad
-R<x-a<R
\quad\Longleftrightarrow\quad
a-R<x<a+R}
```

For example, if the test gives $4\lvert x+2\rvert<1$, divide by $4$. Then $\lvert x+2\rvert<1/4$, so the center is $-2$ and the radius is $1/4$.

## Find the interval of convergence

| Radius | Where does the series converge? |
| --- | --- |
| $R=0$ | Only at the center. The interval is the single point $\{a\}$. |
| $R=\infty$ | Absolutely for every real $x$. The interval is $(-\infty,\infty)$. |
| $0<R<\infty$ | Absolutely for $\lvert x-a\rvert<R$. It diverges for $\lvert x-a\rvert>R$. Test the two endpoints separately. |

### Test each finite endpoint

1. Substitute $x=a-R$ into the **original series** and simplify the signs. Repeat with $x=a+R$. Each substitution gives a numerical series.
2. Identify the resulting series. For $\sum 1/n^p$, convergence requires $p>1$. If the terms fail to approach zero, the series diverges.
3. For an alternating endpoint, check the series of absolute values. If it converges, the endpoint is **absolutely convergent**. If it diverges, return to the signed series. If its magnitudes eventually decrease to zero, the Alternating Series Test proves the signed series converges **conditionally**.
4. Include every convergent endpoint with a bracket. Exclude every divergent endpoint with a parenthesis. For example, if only the left endpoint converges, write $[a-R,a+R)$.

## Where to look in the textbook

| Question | Section 11.8 reference |
| --- | --- |
| How can one endpoint converge and the other diverge? | Example 1, pp. 782–783. Compare the alternating harmonic series at the left endpoint with the harmonic series at the right. |
| What do zero and infinite radii look like? | Examples 2 and 3 and the summary table on p. 784. Compare the factorial in the numerator with the factorial in the denominator. |
| What if the coefficient already contains a negative sign raised to $n$? | Example 4, pp. 784–785. Combine the signs after substituting each endpoint. Here the right endpoint gives the alternating series. |
