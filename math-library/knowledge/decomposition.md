## Partial Fraction Decomposition: Degree Rule

Before decomposing, compare the degree of the numerator and denominator.

$$
\deg(\text{numerator}) < \deg(\text{denominator})
\quad\Longrightarrow\quad
\text{Decompose directly.}
$$

$$
\deg(\text{numerator}) \geq \deg(\text{denominator})
\quad\Longrightarrow\quad
\text{Perform polynomial long division first.}
$$

## Partial Fraction Decomposition Rules

### Step 1 — Compare Polynomial Degrees

Before decomposing, compare the degree of the
numerator $P(x)$ and denominator $Q(x)$.

- $\deg(P)<\deg(Q)$ → Decompose directly.
- $\deg(P)\geq\deg(Q)$ → Perform polynomial long division first.

### Step 2 — Factor the Denominator

Factor the denominator completely and identify
the type of each factor.

| Denominator Factor | Required Term |
|---|---|
| Linear | $\frac{A}{x-a}$ |
| Repeated linear | $\frac{A}{x-a}+\frac{B}{(x-a)^2}$ |
| Irreducible quadratic | $\frac{Ax+B}{x^2+bx+c}$ |
| Repeated irreducible quadratic | $\frac{Ax+B}{x^2+bx+c}+\frac{Cx+D}{(x^2+bx+c)^2}$ |

---

### Case 1 — Distinct Linear Factors

Each linear factor requires a constant numerator.

```math
\frac{P(x)}{(x-a)(x-b)(x-c)}
=
\frac{A}{x-a}
+\frac{B}{x-b}
+\frac{C}{x-c}
```

### Case 2 — Repeated Linear Factors

Include a separate term for every power of the
repeated factor.

```math
\frac{P(x)}{(x-a)^3}
=
\frac{A}{x-a}
+\frac{B}{(x-a)^2}
+\frac{C}{(x-a)^3}
```

### Case 3 — Distinct Irreducible Quadratic Factors

Each irreducible quadratic factor requires a
linear numerator.

```math
\frac{P(x)}{(x^2+4)(x^2+9)}
=
\frac{Ax+B}{x^2+4}
+\frac{Cx+D}{x^2+9}
```

### Case 4 — Repeated Irreducible Quadratic Factors

Include a separate linear numerator for every
power of the repeated quadratic factor.

```math
\frac{P(x)}{(x^2+4)^2}
=
\frac{Ax+B}{x^2+4}
+\frac{Cx+D}{(x^2+4)^2}
```

### Case 5 — Mixed Factors

Apply the appropriate rule to each factor
independently.

```math
\begin{aligned}
\frac{P(x)}{(x-1)^2(x+2)(x^2+4)}
&=
\frac{A}{x-1}
+\frac{B}{(x-1)^2}\\[6pt]
&\quad+\frac{C}{x+2}
+\frac{Dx+E}{x^2+4}
\end{aligned}
```

---

## Recognition Rules

```math
\boxed{
\begin{aligned}
\text{Linear factor}
&\Longrightarrow A\\[6pt]
\text{Quadratic factor}
&\Longrightarrow Ax+B\\[6pt]
\text{Repeated factor}
&\Longrightarrow \text{Include every power}
\end{aligned}
}
```

For each fully factored denominator:

- Use one unknown coefficient per linear factor power.
- Use two unknown coefficients per irreducible
  quadratic factor power.
- Do not skip powers of repeated factors.
- Do not reuse unknown coefficients for different terms.

### Verification Rule

The total number of unknown coefficients must equal
the degree of the denominator.

```math
\boxed{
\text{Number of unknown coefficients}=\deg(Q)
}
```

This rule applies to the proper rational expression
after polynomial long division, if necessary.

---

## Solving for Unknown Coefficients

1. Multiply both sides by the common denominator.
2. Substitute roots of linear factors to eliminate terms.
3. Expand the remaining expressions if necessary.
4. Equate coefficients of matching powers of $x$.
5. Solve the remaining system of equations.
6. Substitute the coefficients into the decomposition.
7. Integrate each term separately.
8. Include the constant of integration $C$.

## Integration Rule After Partial Fraction Decomposition


### Recognition Rule

```math
\boxed{
(x-a)^{-1}
\Longrightarrow
\ln\lvert x-a\rvert
}
```

```math
\boxed{
(x-a)^n,\ n\neq -1
\Longrightarrow
\text{Use the power rule.}
}
```

After decomposing, look at the power of each linear factor.

```math
\boxed{
\int \frac{1}{x-a}\,dx
=
\ln\lvert x-a\rvert+C
}
```


For other powers, use the power rule:

```math
\boxed{
\int (x-a)^n\,dx
=
\frac{(x-a)^{n+1}}{n+1}+C,
\qquad n\neq -1
}
```

Example:

```math
\int \frac{1}{(x-a)^2}\,dx
=
\int (x-a)^{-2}\,dx
=
-\frac{1}{x-a}+C
```

## Quadratic Denominators: Natural Log vs. Arctangent

When the denominator begins with $x^2$, look at the **numerator** to decide whether to think natural log or arctangent.

### Natural Log Pattern

If the numerator matches the derivative of the denominator, think:

```math
\boxed{
\int \frac{f'(x)}{f(x)}\,dx
=
\ln\lvert f(x)\rvert+C
}
```

For example:

```math
\int \frac{2x}{x^2+4}\,dx
=
\ln(x^2+4)+C
```

If the numerator is only $x$:

```math
\int \frac{x}{x^2+4}\,dx
=
\frac12\ln(x^2+4)+C
```

### Arctangent Pattern

If the denominator has the form

```math
x^2+a^2
```

and there is **no $x$ in the numerator**, think arctangent:

```math
\boxed{
\int \frac{1}{x^2+a^2}\,dx
=
\frac{1}{a}
\arctan\left(\frac{x}{a}\right)+C
}
```

With a constant numerator:

```math
\boxed{
\int \frac{K}{x^2+a^2}\,dx
=
\frac{K}{a}
\arctan\left(\frac{x}{a}\right)+C
}
```

Example:

```math
\int \frac{2}{x^2+4}\,dx
=
2\left(
\frac12\arctan\left(\frac{x}{2}\right)
\right)
=
\arctan\left(\frac{x}{2}\right)+C
```

### Recognition Rule

```math
\boxed{
\frac{x}{x^2+a^2}
\Longrightarrow
\text{Think }u=x^2+a^2
}
```

```math
\boxed{
\frac{1}{x^2+a^2}
\Longrightarrow
\text{Think arctangent}
}
```

The key question is:

```math
\boxed{
\text{Is there an }x\text{ in the numerator that matches the derivative of }x^2?
}
```

- Yes $\Longrightarrow$ think $u$-substitution.
- No $\Longrightarrow$ check for the arctangent form.


# Logarithmic Integrals: Choosing Between \(u\)-Substitution and Integration by Parts

## Recognition Rule

When an integral contains a logarithm, first ask:

1. Is the derivative of the expression inside the logarithm already present?
2. Is the logarithm standing alone or multiplied by an algebraic function?

---

## Case 1: Use \(u\)-Substitution

If the derivative of the logarithm is already present, use \(u\)-substitution.

Example:

```math
\int \frac{\ln(4x)}{x}\,dx
```

Choose

```math
u=\ln(4x)
```

Differentiate:

```math
du=\frac{1}{4x}(4)\,dx
=\frac{1}{x}\,dx
```

Then

```math
\int \frac{\ln(4x)}{x}\,dx
=
\int u\,du
```

```math
=
\frac{u^2}{2}+C
```

Substitute back:

```math
\boxed{
\frac{(\ln(4x))^2}{2}+C
}
```

### Recognition Cue

```math
\boxed{
\ln(f(x))\,\frac{f'(x)}{f(x)}
\Longrightarrow
u=\ln(f(x))
}
```

---

## Case 2: Logarithm by Itself

If the logarithm appears by itself, use integration by parts.

Example:

```math
\int \ln(3x)\,dx
```

Choose

```math
u=\ln(3x)
```

```math
dv=dx
```

Then

```math
du=\frac{1}{x}\,dx
```

```math
v=x
```

Apply integration by parts:

```math
\int u\,dv
=
uv-\int v\,du
```

```math
\int \ln(3x)\,dx
=
x\ln(3x)
-
\int x\left(\frac{1}{x}\right)\,dx
```

Simplify:

```math
=
x\ln(3x)-\int 1\,dx
```

```math
\boxed{
x\ln(3x)-x+C
}
```

---

## Case 3: Logarithm Multiplied by a Power of \(x\)

If a logarithm is multiplied by an algebraic function such as \(x^n\), use integration by parts.

Example:

```math
\int x^2\ln x\,dx
```

Using LIATE, choose the logarithm for \(u\):

```math
u=\ln x
```

```math
dv=x^2\,dx
```

Then

```math
du=\frac{1}{x}\,dx
```

```math
v=\frac{x^3}{3}
```

Apply integration by parts:

```math
\int x^2\ln x\,dx
=
\frac{x^3}{3}\ln x
-
\int
\frac{x^3}{3}
\left(\frac{1}{x}\right)\,dx
```

Simplify:

```math
=
\frac{x^3}{3}\ln x
-
\int \frac{x^2}{3}\,dx
```

```math
\boxed{
\frac{x^3}{3}\ln x
-
\frac{x^3}{9}
+C
}
```

---

## Quick Recognition Guide

| If You See | Think |
|---|---|
| $\dfrac{\ln(f(x))f'(x)}{f(x)}$ | \(u\)-substitution |
| $\ln(f(x))$ by itself | Integration by parts |
| $x^n\ln x$ | Integration by parts |
| Polynomial $\times$ logarithm | Integration by parts |

```math
\boxed{
\text{Derivative pattern present}
\Longrightarrow
u\text{-substitution}
}
```

```math
\boxed{
\text{Logarithm alone or multiplied by an algebraic function}
\Longrightarrow
\text{Integration by parts}
}
```
