# Calculus II — Convergence Tests

**Midterm Reference — Stewart Sections 11.1–11.5 (Modules 5–6)**

## 1. Sequences vs. Series

| Property | Sequence | Infinite Series |
|---|---|---|
| Notation | $a_n$ | $\sum_{n=1}^{\infty}a_n$ |
| What is evaluated? | Individual terms | Partial sums |
| Convergence | $\lim_{n\to\infty}a_n=L$ | $\lim_{N\to\infty}S_N=L$ |
| Finite limit | Sequence converges to $L$ | Series converges to $L$ |
| Infinite or nonexistent limit | Sequence diverges | Series diverges |

```math
S_N=\sum_{n=1}^{N}a_n
```

### Important Distinction

```math
\boxed{
\lim_{n\to\infty}a_n=0
\quad\not\Longrightarrow\quad
\sum_{n=1}^{\infty}a_n=0
}
```

Individual terms approaching zero does not establish that an
infinite series converges or that its sum is zero.

---

## 2. Sequence Convergence Methods

| Method | When to Use It | Key Result | Determines Exact Limit? |
|---|---|---|---|
| Direct Limit Evaluation | Limit can be evaluated directly. | Finite limit $L$ means convergence. | Yes |
| Dividing by Highest Power | Rational expressions involving $n$. | Compare dominant polynomial powers. | Yes |
| L'Hôpital's Rule | Indeterminate forms $\frac{0}{0}$ or $\frac{\infty}{\infty}$ with an appropriate continuous extension. | Evaluate the limit using derivatives. | Yes, if successfully evaluated |
| Squeeze Theorem | Terms can be bounded by two expressions approaching the same limit. | If both bounds approach $L$, then $a_n\to L$. | Yes |
| Geometric Sequence | Sequence contains $r^n$. | Evaluate the behavior of the common ratio. | Yes, when convergent |
| Monotone Convergence Theorem | Sequence is monotonic and appropriately bounded. | Establishes convergence. | No, not by itself |

### Rational Sequences

For rational sequences of the form

```math
a_n=\frac{P(n)}{Q(n)}
```

| Relationship | Limit |
|---|---|
| $\deg(P)<\deg(Q)$ | $0$ |
| $\deg(P)=\deg(Q)$ | Ratio of leading coefficients |
| $\deg(P)>\deg(Q)$ | Diverges |

### Geometric Sequences

For $a_n=ar^n$, where $a\neq0$:

| Condition | Behavior |
|---|---|
| $\lvert r\rvert<1$ | Converges to $0$ |
| $r=1$ | Converges to $a$ |
| $r=-1$ | Diverges by oscillation |
| $r>1$ | Diverges |
| $r<-1$ | Diverges with increasing oscillation |

### Monotone Convergence Theorem

| Behavior | Required Bound | Conclusion |
|---|---|---|
| Increasing | Bounded above | Converges |
| Decreasing | Bounded below | Converges |
| Increasing and unbounded above | None | Diverges |
| Decreasing and unbounded below | None | Diverges |

---


## 11. Test Selection — Recognition Rules

#### Which Test Should You Choose?

| Absolute-Value Term $\lvert a_n\rvert$ | Preferred Test |
|---|---|
| $\dfrac{1}{n^3}$ | p-Series Test |
| $\left(\dfrac{2}{5}\right)^n$ | Geometric Series |
| $\dfrac{1}{n}-\dfrac{1}{n+1}$ | Telescoping Series |
| $\dfrac{1}{n(\ln n)^2}$ | Integral Test |
| $\dfrac{1}{\sqrt{n^8+9}}$ | Direct Comparison Test |
| $\dfrac{3n+2}{5n^4+7}$ | Limit Comparison Test |

### Recommended Testing Order for Alternating Series

| Step | Test or Action | Result | Next Action |
|---|---|---|---|
| 1 | Divergence Test | Magnitudes do not approach zero | **STOP — Divergent.** |
| 1 | Divergence Test | Magnitudes approach zero | Continue to Step 2. |
| 2 | Test absolute-value series | Converges | **STOP — Absolutely convergent.** |
| 2 | Test absolute-value series | Diverges | Continue to Step 3. |
| 2 | Test absolute-value series | Inconclusive | Choose another applicable test. |
| 3 | Alternating Series Test | Magnitudes are eventually decreasing | **STOP — Conditionally convergent.** |
| 3 | Alternating Series Test | Cannot establish decreasing behavior | Inconclusive — another argument is required. |

### Reuse Previously Established Conditions

- Step 1 establishes whether the positive magnitudes approach zero.
- Step 2 may establish decreasing behavior if the Integral Test is used.
- Step 3 requires verification of decreasing behavior only if it has not already been established.
- Do not repeat calculations or perform unnecessary tests.
- The Divergence Test does not require decreasing behavior.


## 3. Absolute and Conditional Convergence — When to Stop Testing

### Identify Which Series You Are Testing

- **Original series:** $\sum a_n$.
- **Absolute-value series:** $\sum\lvert a_n\rvert$.
- For nonnegative terms, these are the same series.
- For sign-changing terms, they may have different convergence behavior.

### When to Stop

| Established Result | Conclusion or Next Step |
|---|---|
| The original terms do not approach zero | **STOP — Divergent.** |
| The original series diverges by a valid test | **STOP — Divergent.** |
| The absolute-value series converges | **STOP — Absolutely convergent.** The original series also converges. |
| The absolute-value series diverges and original terms are nonnegative | **STOP — Divergent.** These are the same series. |
| The absolute-value series diverges and original terms change sign | Absolute convergence is ruled out. Determine whether the original series converges, unless already established. |
| The original series converges and the absolute-value series diverges | **STOP — Conditionally convergent.** |
| The original series converges but absolute convergence is unknown | Convergence is established. Test the absolute-value series to classify it as absolute or conditional. |
| A test is inconclusive | Use another applicable test. An inconclusive test does not classify the series. |

The Alternating Series Test establishes convergence of the **original alternating series**. Checking its magnitudes does not mean that the series of magnitudes converges.

### Convergence Tests

In the comparison and Integral Test rows, $c_n$ denotes the nonnegative terms being tested: either the original terms or their absolute values. The symbol $b_n$ denotes a comparison term, except in the Alternating Series Test, where it denotes the magnitude.

| Test | When to Use It | Steps and Key Result | What the Result Establishes | When Another Step Is Needed | Determines Exact Sum? | Calculated Expression | Meaning |
|---|---|---|---|---|---|---|---|
| **Divergence Test** | Check whether individual terms approach zero. | 1. Examine $\lim_{n\to\infty}a_n$. <br> 2. If the limit is nonzero or does not exist → **Diverges**. <br> 3. If the limit is zero → **Inconclusive**. | Establishes divergence only. If $\lvert a_n\rvert$ does not approach zero, the original series also diverges. | If $a_n\to0$, another test is needed. | No | $\lim_{n\to\infty}a_n$ | Limit of individual terms, not the sum |
| **Geometric Series** | Consecutive terms have a constant ratio. | 1. Identify the first term $a$ and common ratio $r$. <br> 2. If $\lvert r\rvert<1$ → **Absolutely convergent**, with sum $\frac{a}{1-r}$. <br> 3. If $\lvert r\rvert\geq1$ and $a\neq0$ → **Divergent**. | Classifies the geometric series completely. | No further test is needed. If $a=0$, the series is identically zero. | Yes | $\frac{a}{1-r}$ | Exact sum when $\lvert r\rvert<1$ |
| **Telescoping Series** | Terms cancel in successive partial sums. | 1. Write $S_N$. <br> 2. Expand and cancel terms. <br> 3. Evaluate $\lim_{N\to\infty}S_N$. <br> 4. Finite limit → **Converges**. Otherwise → **Diverges**. | Determines convergence of the series whose partial sums were calculated. Convergence alone does not establish absolute convergence for sign-changing terms. | If the original signed series converges, test absolute convergence if its classification is still unknown. If the original series diverges, stop. | Yes, when the finite limit is evaluated | $\lim_{N\to\infty}S_N$ | Exact sum of the tested series |
| **p-Series Test** | The tested series has the form $\sum\frac{1}{n^p}$, possibly multiplied by a positive constant. | 1. Identify $p$. <br> 2. $p>1$ → **Converges**. <br> 3. $p\leq1$ → **Diverges**. <br> 4. $p=1$ is the harmonic series. | For the original positive-term series, the result is final. If applied to magnitudes, convergence proves absolute convergence. | If magnitudes form a divergent p-series with $0<p\leq1$, test the original signed series. If $p\leq0$, magnitudes do not approach zero, so the original series diverges. | No | $p$ | Exponent determining p-series behavior |
| **Integral Test** | $c_n=f(n)$, where $f$ is positive, continuous, and decreasing for sufficiently large $x$. | 1. Define $f$. <br> 2. Verify all three conditions. <br> 3. Evaluate $\int_k^\infty f(x)\,dx$. <br> 4. Finite integral → $\sum c_n$ **converges**. Infinite integral → $\sum c_n$ **diverges**. | The nonnegative series and integral have the same convergence behavior. Their values need not be equal. | If the original nonnegative series was tested, stop. If only magnitudes were tested and their series diverges, determine the original signed series separately. | No | $\int_k^\infty f(x)\,dx$ | Value of the improper integral |
| **Direct Comparison Test** | Nonnegative terms can be bounded by terms of a known series. | 1. Choose $\sum b_n$. <br> 2. Prove an inequality for sufficiently large $n$. <br> 3. $0\leq c_n\leq b_n$ and $\sum b_n$ converges → $\sum c_n$ **converges**. <br> 4. $0\leq b_n\leq c_n$ and $\sum b_n$ diverges → $\sum c_n$ **diverges**. | Establishes convergence or divergence of the nonnegative series being compared. | An inequality in the unhelpful direction is inconclusive. If comparison proves only that the magnitude series diverges, determine the original signed series separately. | No | $0\leq c_n\leq b_n$ or $0\leq b_n\leq c_n$ | Term-by-term inequality |
| **Limit Comparison Test** | Positive terms resemble those of a familiar series for large $n$. | 1. Choose $b_n>0$. <br> 2. Calculate $L=\lim_{n\to\infty}\frac{c_n}{b_n}$. <br> 3. If $0<L<\infty$, both series have the **same convergence behavior**. <br> 4. State whether $\sum b_n$ converges or diverges. | Establishes the behavior of the positive-term series being tested. A positive, finite limit does not mean convergence by itself. | If the original positive-term series was tested, stop once classified. If only the magnitude series was shown to diverge, determine the original signed series separately. Limits outside $0<L<\infty$ require another argument or an extended comparison result. | No | $\lim_{n\to\infty}\frac{c_n}{b_n}$ | Limit comparing two different sequences |
| **Alternating Series Test** | The original series has the form $\sum(-1)^n b_n$ or $\sum(-1)^{n-1}b_n$, with $b_n\geq0$. | 1. Identify the magnitudes $b_n$. <br> 2. Verify $b_{n+1}\leq b_n$ eventually. <br> 3. Verify $b_n\to0$. <br> 4. If both hold → the **original alternating series converges**. | Establishes convergence of the original series, not convergence of $\sum b_n$. Does not establish absolute convergence by itself. | If $\sum b_n$ is already known to diverge, conclude **conditional convergence**. Otherwise, determine absolute convergence. If $b_n$ does not approach zero, use the Divergence Test. Failure of the decreasing condition alone is inconclusive. | No | $b_{n+1}\leq b_n$ eventually and $\lim_{n\to\infty}b_n=0$ | Decreasing magnitudes approaching zero |
| **Absolute Convergence Test** | Determine whether a signed series converges absolutely. | 1. Form $\sum\lvert a_n\rvert$. <br> 2. Apply an appropriate test. <br> 3. If it converges → the original series **converges absolutely**. | Absolute convergence guarantees convergence of the original series. | If $\sum\lvert a_n\rvert$ diverges, absolute convergence is ruled out; determine the original series separately if its behavior is unknown. | No | $\sum\lvert a_n\rvert$ | Series of term magnitudes |
| **Limit of Partial Sums** | A formula for partial sums can be determined. | 1. Calculate $S_N=\sum_{n=1}^N a_n$. <br> 2. Evaluate $\lim_{N\to\infty}S_N$. <br> 3. Finite limit → **Converges**. Otherwise → **Diverges**. | Directly determines convergence of the original series. | If a signed series converges, determine absolute convergence separately if needed. If it diverges, stop. | Yes, when the finite limit is evaluated | $\lim_{N\to\infty}S_N$ | Exact sum when finite |
| **Ratio Test** | Factorials, growing products, or exponential factors; terms are nonzero eventually. | 1. Write $a_{n+1}$. <br> 2. Form $\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$. <br> 3. Simplify and calculate its limit $L$. <br> 4. $L<1$ → **Absolutely convergent**. <br> 5. $L>1$, including $\infty$ → **Divergent**. <br> 6. $L=1$ → **Inconclusive**. | A decisive result classifies the original series, even when its signs alternate. | If $L=1$ or the limit does not exist, the standard limit form is inconclusive. Otherwise, stop; no Alternating Series Test is needed. | No | $\lim_{n\to\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ | Limit of consecutive-term magnitude ratios |
| **Root Test** | An entire expression is raised to the $n$th power or a multiple of $n$. | 1. Form $\sqrt[n]{\lvert a_n\rvert}$. <br> 2. Simplify, retaining remaining powers. <br> 3. Calculate its limit $L$. <br> 4. $L<1$ → **Absolutely convergent**. <br> 5. $L>1$, including $\infty$ → **Divergent**. <br> 6. $L=1$ → **Inconclusive**. | A decisive result classifies the original series, even when its signs alternate. | If $L=1$ or the limit does not exist, the standard limit form is inconclusive. Otherwise, stop; no Alternating Series Test is needed. | No | $\lim_{n\to\infty}\sqrt[n]{\lvert a_n\rvert}$ | Limit of the nth root of term magnitudes |

### Remainder Estimates — Not Convergence Tests

| Estimate | Conditions | Error Bound | Meaning |
|---|---|---|---|
| **Integral Remainder Estimate** | A convergent positive-term series with $a_n=f(n)$, where $f$ is continuous and decreasing on the relevant interval. | $\int_{N+1}^\infty f(x)\,dx\leq R_N\leq\int_N^\infty f(x)\,dx$ | Bounds the remaining sum after $N$ terms |
| **Alternating Series Remainder Estimate** | Magnitudes decrease to zero throughout the remaining tail. | $\lvert R_N\rvert\leq b_{N+1}$ | Absolute error is no greater than the first omitted magnitude |

Here $R_N=S-S_N$. These estimates bound approximation error; they do not generally give the exact sum.
---

## 4. Convergence, Divergence, and Inconclusive Results


### Integral Test

```math
\int_k^{\infty}f(x)\,dx
```

| Result | Conclusion |
|---|---|
| All conditions satisfied and integral is finite | Converges |
| All conditions satisfied and integral is infinite | Diverges |
| Required conditions are not satisfied | Test cannot be applied |

The value of the improper integral is not necessarily the
exact sum of the series.

### Direct Comparison Test

| Relationship | Known Comparison Series | Original Series |
|---|---|---|
| $0\leq a_n\leq b_n$ | $\sum b_n$ converges | Converges |
| $0\leq b_n\leq a_n$ | $\sum b_n$ diverges | Diverges |
| $0\leq a_n\leq b_n$ | $\sum b_n$ diverges | Inconclusive |
| $0\leq b_n\leq a_n$ | $\sum b_n$ converges | Inconclusive |

```math
\boxed{
\begin{aligned}
\text{Smaller than a convergent series}
&\Longrightarrow \text{Converges}\\
\text{Larger than a divergent series}
&\Longrightarrow \text{Diverges}
\end{aligned}
}
```

### Limit Comparison Test

```math
L=\lim_{n\to\infty}\frac{a_n}{b_n}
```

| Limit | Known Comparison Series | Original Series |
|---|---|---|
| $0<L<\infty$ | Converges | Converges |
| $0<L<\infty$ | Diverges | Diverges |
| $L=0$ | Converges | Converges |
| $L=0$ | Diverges | Inconclusive |
| $L=\infty$ | Diverges | Diverges |
| $L=\infty$ | Converges | Inconclusive |
| Limit does not exist | Either | Inconclusive |

The standard Limit Comparison Test uses a positive,
finite limit. The one-sided cases involving $0$ and
$\infty$ follow from comparison arguments.

```math
\boxed{
0<L<\infty
\Longrightarrow
\text{Same convergence behavior}
}
```

A positive, finite limit does not automatically mean
the original series converges.

### Alternating Series Test

For an alternating series of the form

```math
\sum(-1)^n b_n
\qquad\text{or}\qquad
\sum(-1)^{n+1}b_n
```

where $b_n>0$:

| Decreasing Magnitudes Eventually? | Limit of $b_n$ | Conclusion |
|---|---|---|
| Yes | $0$ | Converges |
| No | $0$ | Inconclusive |
| Yes or No | Nonzero | Diverges by Divergence Test |
| Yes or No | Does not exist | Diverges by Divergence Test |

---

## 5. Absolute and Conditional Convergence

### Definitions

| Classification | Original Series | Absolute-Value Series |
|---|---|---|
| Absolutely convergent | $\sum a_n$ converges | $\sum\lvert a_n\rvert$ converges |
| Conditionally convergent | $\sum a_n$ converges | $\sum\lvert a_n\rvert$ diverges |
| Divergent | $\sum a_n$ diverges | $\sum\lvert a_n\rvert$ diverges |

### Procedure

1. Construct the absolute-value series:

```math
\sum\lvert a_n\rvert
```

2. Apply an appropriate convergence test.

3. If the absolute-value series converges:

```math
\boxed{\text{Absolutely convergent}}
```

4. If the absolute-value series diverges, test the original series.

5. If the original series converges:

```math
\boxed{\text{Conditionally convergent}}
```

6. If the original series diverges:

```math
\boxed{\text{Divergent}}
```

### Alternating p-Series

```math
\sum_{n=1}^{\infty}\frac{(-1)^n}{n^p}
```

| Exponent | Original Series | Absolute-Value Series | Classification |
|---|---|---|---|
| $p>1$ | Converges | Converges | Absolutely convergent |
| $0<p\leq1$ | Converges | Diverges | Conditionally convergent |
| $p\leq0$ | Diverges | Diverges | Divergent |

---

## 6. Integral Remainder Estimates

The Integral Test establishes convergence, while the
Integral Remainder Estimate bounds the error associated
with using a finite partial sum.

### Definitions

| Symbol | Meaning |
|---|---|
| $s$ | Exact infinite sum |
| $s_N$ | Sum of the first $N$ terms |
| $R_N$ | Remainder or truncation error |
| $\epsilon$ | Maximum permitted error |

```math
\boxed{R_N=s-s_N}
```

### Remainder Bounds

For a convergent series satisfying the Integral Test conditions:

```math
\boxed{
\int_{N+1}^{\infty}f(x)\,dx
\leq R_N
\leq
\int_N^{\infty}f(x)\,dx
}
```

### Bounds for the Exact Sum

```math
\boxed{
s_N+\int_{N+1}^{\infty}f(x)\,dx
\leq s
\leq
s_N+\int_N^{\infty}f(x)\,dx
}
```

### Recognition Table

| Question | Calculation |
|---|---|
| Find the upper remainder bound. | $\int_N^\infty f(x)\,dx$ |
| Find the lower remainder bound. | $\int_{N+1}^\infty f(x)\,dx$ |
| Estimate the actual sum. | Add $s_N$ to both remainder bounds. |
| Find the required number of terms. | Solve $\int_N^\infty f(x)\,dx\leq\epsilon$ for $N$. |

### Required Number of Terms

1. Establish the upper remainder bound.
2. Evaluate the improper integral in terms of $N$.
3. Set the upper bound less than or equal to the permitted error.
4. Solve the inequality for $N$.
5. Round up when necessary.

```math
\boxed{
\int_N^\infty f(x)\,dx\leq\epsilon
}
```

---

## 8. Alternating Series Remainder Estimate

For a series satisfying the Alternating Series Test conditions,
the absolute error is no greater than the magnitude of the
first omitted term.

```math
\boxed{\lvert R_N\rvert\leq b_{N+1}}
```

| Question | Calculation |
|---|---|
| Find the error after $N$ terms. | $\lvert R_N\rvert\leq b_{N+1}$ |
| Find the required number of terms. | Solve $b_{N+1}\leq\epsilon$ for $N$. |
| Determine an approximation. | Calculate $s_N$ and report the error bound. |

### Comparison of Remainder Estimates

| Estimate | Upper Error Bound |
|---|---|
| Integral Remainder Estimate | $\int_N^\infty f(x)\,dx$ |
| Alternating Series Remainder Estimate | $b_{N+1}$ |

---

## 9. Selecting a Comparison Series

### Dominant Powers

For rational expressions, identify the highest power
in both the numerator and denominator.

```math
\frac{An^p+\cdots}{Bn^q+\cdots}
\sim
\frac{An^p}{Bn^q}
=
\frac{A}{B}n^{p-q}
```

Ignore nonzero constant coefficients when selecting
a familiar comparison series with the same asymptotic behavior.

### Examples

| Original Term | Dominant Expression | Comparison Term |
|---|---|---|
| $\frac{1}{n^3+5}$ | $\frac{1}{n^3}$ | $\frac{1}{n^3}$ |
| $\frac{5n^2+3}{2n^4+7}$ | $\frac{5}{2n^2}$ | $\frac{1}{n^2}$ |
| $\frac{3n^3+5}{7n^4+2}$ | $\frac{3}{7n}$ | $\frac{1}{n}$ |
| $\frac{1}{\sqrt{n^2-1}}$ | $\frac{1}{n}$ | $\frac{1}{n}$ |
| $\frac{1}{\sqrt{n^6+4}}$ | $\frac{1}{n^3}$ | $\frac{1}{n^3}$ |
| $\frac{2n+7}{\sqrt{n^6+3}}$ | $\frac{2}{n^2}$ | $\frac{1}{n^2}$ |

### Radicals and Negative Exponents

| Expression | Simplification |
|---|---|
| $\sqrt{n^2}$ | $n$ |
| $\sqrt{n^6}$ | $n^3$ |
| $\sqrt[3]{n^2}$ | $n^{2/3}$ |
| $\frac{n^2}{n^4}$ | $n^{-2}=\frac{1}{n^2}$ |
| $\frac{n^3}{n^4}$ | $n^{-1}=\frac{1}{n}$ |

```math
\boxed{
\sqrt[k]{n^p}=n^{p/k}
}
```

### Comparing Positive Denominators

Establish the relationship between the denominators
before comparing their reciprocals.

```math
\boxed{
A>B>0
\Longrightarrow
\frac{1}{A}<\frac{1}{B}
}
```

| Denominator Relationship | Reciprocal Relationship |
|---|---|
| $n^3+5>n^3$ | $\frac{1}{n^3+5}<\frac{1}{n^3}$ |
| $\sqrt{n^2-1}<n$ | $\frac{1}{\sqrt{n^2-1}}>\frac{1}{n}$ |
| $\sqrt{n^6+4}>n^3$ | $\frac{1}{\sqrt{n^6+4}}<\frac{1}{n^3}$ |

Dominant behavior helps select a comparison series,
but the Direct Comparison Test still requires proof
of the appropriate inequality.

---

---

## 12. Midterm Error Prevention Checklist

- [ ] Distinguish between a sequence and an infinite series.
- [ ] Check whether individual terms approach zero.
- [ ] Remember that a zero term limit does not prove convergence.
- [ ] Preserve the sign of the first term of a geometric series.
- [ ] Write partial sums before canceling telescoping terms.
- [ ] Identify dominant powers in both the numerator and denominator.
- [ ] Simplify radicals by multiplying fractional exponents.
- [ ] Preserve negative exponents and reciprocals.
- [ ] Compare denominators before comparing fractions.
- [ ] Verify positivity, continuity, and decreasing behavior for the Integral Test.
- [ ] Include the inner derivative when applying the chain rule.
- [ ] Distinguish differentiation from integration.
- [ ] Evaluate improper integrals at the bounds before taking the limit.
- [ ] Distinguish remainder bounds from actual sum bounds.
- [ ] Determine the convergence behavior of the comparison series.
- [ ] Do not interpret a positive, finite comparison limit as proof of convergence by itself.
- [ ] Remove the alternating sign factor when identifying positive magnitudes.
- [ ] Verify both conditions of the Alternating Series Test.
- [ ] Distinguish absolute convergence from conditional convergence.
- [ ] Report an exact numerical sum only when the method establishes it.
- [ ] State the name of the test in the final conclusion.

---
