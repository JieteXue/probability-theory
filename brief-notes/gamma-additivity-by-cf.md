# Additivity of Gamma Distributions via Characteristic Functions

## Definition

A random variable \(X\) has a gamma distribution with shape \(\alpha>0\)
and rate \(\lambda>0\), written \(X\sim\operatorname{Gamma}(\alpha,\lambda)\),
if its density is
\[
f_X(x)=
\begin{cases}
\dfrac{\lambda^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\lambda x},
& x>0,\\
0, & x\le 0,
\end{cases}
\qquad
\Gamma(\alpha)=\int_0^\infty u^{\alpha-1}e^{-u}\,du.
\]
The corresponding scale parameter is \(\theta=1/\lambda\).

## Additivity

Let \(X_1,\ldots,X_n\) be independent random variables with
\[
X_k\sim\operatorname{Gamma}(\alpha_k,\lambda),
\qquad \alpha_k>0,\quad \lambda>0,
\]
where \(\alpha_k\) is the shape and \(\lambda\) is the common rate. Then
\[
\boxed{\sum_{k=1}^n X_k
\sim\operatorname{Gamma}\!\left(\sum_{k=1}^n\alpha_k,\lambda\right).}
\]

## Proof

The characteristic function of \(X_k\) is
\[
\varphi_{X_k}(t)
=E[e^{itX_k}]
=\left(\frac{\lambda}{\lambda-it}\right)^{\alpha_k},
\qquad t\in\mathbb R.
\]
For noninteger shapes, the power is defined using the continuous logarithm
of \(\lambda/(\lambda-it)\) that is zero at \(t=0\).

By independence, the characteristic function of \(S=\sum_{k=1}^n X_k\) is
\[
\begin{aligned}
\varphi_S(t)
&=\prod_{k=1}^n\varphi_{X_k}(t)\\
&=\prod_{k=1}^n
  \left(\frac{\lambda}{\lambda-it}\right)^{\alpha_k}\\
&=\left(\frac{\lambda}{\lambda-it}\right)^{\sum_{k=1}^n\alpha_k}.
\end{aligned}
\]
This is the characteristic function of
\(\operatorname{Gamma}(\sum_{k=1}^n\alpha_k,\lambda)\). The uniqueness
theorem for characteristic functions therefore gives the result.

## Conditions and example

- Both independence and a common rate are essential to this argument. With
  different rates, the sum is not generally gamma distributed.
- Equivalently, using the scale \(\theta=1/\lambda\), independent gamma
  variables with a common scale have a gamma sum with that scale and the
  sum of their shapes.
- If \(X_1,\ldots,X_n\) are independent exponential random variables with
  rate \(\lambda\), then each is \(\operatorname{Gamma}(1,\lambda)\), so
  \(\sum_{k=1}^nX_k\sim\operatorname{Gamma}(n,\lambda)\).

See also [Characteristic Functions of Common Distributions](CF-of-common-distribution.md)
and [Characteristic Functions: An Introduction](characteristic-functions.md).
