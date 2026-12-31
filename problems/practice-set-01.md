# Practice Set 01 — 12 Original Problems

All problems are original, written in Exam P style. Attempt each before reading the solution. Final answers were verified by independent Python computation.

---

## Problem 1 — Bayes' theorem

**Topic:** General Probability — Bayes' theorem / law of total probability

An insurer classifies drivers as low-risk (70% of policyholders) or high-risk (30%). In a given year, a low-risk driver files a claim with probability 0.05 and a high-risk driver with probability 0.20. A randomly chosen policyholder filed a claim this year. What is the probability the policyholder is high-risk?

**Solution**

Let $H$ = high-risk, $L$ = low-risk, $C$ = claim filed.

$$P(C) = P(C \mid L)P(L) + P(C \mid H)P(H) = (0.05)(0.70) + (0.20)(0.30) = 0.035 + 0.060 = 0.095$$

$$P(H \mid C) = \frac{P(C \mid H)P(H)}{P(C)} = \frac{0.060}{0.095} \approx 0.632$$

**Answer: ≈ 0.632**

---

## Problem 2 — Poisson thinning

**Topic:** Univariate Random Variables — Poisson thinning

Claims arrive at a small insurer as a Poisson process with rate 4 claims per month. Each claim is independently an auto claim with probability 0.25 (and otherwise a property claim). What is the probability of exactly 2 auto claims in a given month?

**Solution**

By Poisson thinning, the auto-claim count is Poisson with rate $4 \times 0.25 = 1$ per month, independent of the property-claim count.

$$P(N = 2) = e^{-1} \frac{1^2}{2!} = \frac{e^{-1}}{2} \approx 0.184$$

**Answer: ≈ 0.184**

---

## Problem 3 — Exponential memorylessness

**Topic:** Univariate Random Variables — exponential distribution

The lifetime of a machine part is exponentially distributed with mean 5 years. A part has already survived 3 years. What is the probability it survives at least 2 more years?

**Solution**

Rate $\lambda = 1/5$. By memorylessness, the remaining lifetime has the same distribution as a new part's lifetime, so the 3 years already survived are irrelevant:

$$P(X > 5 \mid X > 3) = P(X > 2) = e^{-\lambda \cdot 2} = e^{-2/5} \approx 0.670$$

**Answer: ≈ 0.670**

---

## Problem 4 — Deductible expected payment

**Topic:** Univariate Random Variables — insurance payments (deductible)

Ground-up loss $X$ is exponential with mean 1000. A policy has an ordinary deductible of 250. Calculate (a) the expected payment per loss and (b) the expected payment per payment.

**Solution**

Payment per loss is $Y^L = (X - 250)_+$. Using $E[(X-d)_+] = \int_d^\infty S(x)\,dx$ with $S(x) = e^{-x/1000}$:

$$E[Y^L] = \int_{250}^{\infty} e^{-x/1000}\,dx = 1000\, e^{-250/1000} = 1000 e^{-0.25} \approx 778.80$$

Payment per payment conditions on $X > 250$. By memorylessness of the exponential, the excess over the deductible is again exponential with mean 1000:

$$E[Y^P] = \frac{E[Y^L]}{P(X > 250)} = \frac{1000 e^{-0.25}}{e^{-0.25}} = 1000$$

**Answer: (a) ≈ 778.80 per loss; (b) 1000 per payment**

---

## Problem 5 — Joint PDF

**Topic:** Multivariate Random Variables — joint distribution

Random variables $X$ and $Y$ have joint PDF $f(x, y) = x + y$ for $0 < x < 1$, $0 < y < 1$, and 0 otherwise. Calculate $P(X + Y < 1)$.

**Solution**

Integrate over the triangle $x > 0$, $y > 0$, $x + y < 1$:

$$P(X + Y < 1) = \int_0^1 \int_0^{1-x} (x + y)\,dy\,dx = \int_0^1 \left[ x(1-x) + \frac{(1-x)^2}{2} \right] dx$$

$$= \left(\frac{1}{2} - \frac{1}{3}\right) + \frac{1}{6} = \frac{1}{6} + \frac{1}{6} = \frac{1}{3} \approx 0.333$$

(Sanity check: $f$ is a valid PDF since $\int_0^1\!\int_0^1 (x+y)\,dy\,dx = \tfrac12 + \tfrac12 = 1$.)

**Answer: 1/3 ≈ 0.333**

---

## Problem 6 — Conditional expectation / variance decomposition

**Topic:** Multivariate Random Variables — double expectation

A risk's claim frequency parameter $\Lambda$ equals 2 with probability 0.5 and 6 with probability 0.5. Given $\Lambda$, the claim count $N$ is Poisson with mean $\Lambda$. Calculate $E[N]$ and $\operatorname{Var}(N)$.

**Solution**

$E[N \mid \Lambda] = \Lambda$ and $\operatorname{Var}(N \mid \Lambda) = \Lambda$.

$$E[N] = E\big[E[N \mid \Lambda]\big] = E[\Lambda] = 0.5(2) + 0.5(6) = 4$$

$$\operatorname{Var}(N) = E\big[\operatorname{Var}(N \mid \Lambda)\big] + \operatorname{Var}\big(E[N \mid \Lambda]\big) = E[\Lambda] + \operatorname{Var}(\Lambda)$$

$\operatorname{Var}(\Lambda) = E[\Lambda^2] - (E\Lambda)^2 = (0.5 \cdot 4 + 0.5 \cdot 36) - 16 = 20 - 16 = 4$, so

$$\operatorname{Var}(N) = 4 + 4 = 8$$

Note $\operatorname{Var}(N) > E[N]$: mixing over $\Lambda$ creates overdispersion relative to a plain Poisson.

**Answer: $E[N] = 4$, $\operatorname{Var}(N) = 8$**

---

## Problem 7 — Normal approximation (CLT)

**Topic:** Multivariate Random Variables — Central Limit Theorem

An insurer covers 100 independent policies. Each policy's annual claim amount has mean 50 and variance 400. Using the Central Limit Theorem, approximate the probability that total annual claims exceed 5500.

**Solution**

Total $S$ has mean $100 \times 50 = 5000$ and variance $100 \times 400 = 40000$, so $\sigma_S = 200$.

$$P(S > 5500) \approx P\left(Z > \frac{5500 - 5000}{200}\right) = P(Z > 2.5) = 1 - \Phi(2.5) \approx 0.0062$$

**Answer: ≈ 0.0062**

---

## Problem 8 — Order statistics

**Topic:** Multivariate Random Variables — order statistics

Five i.i.d. random variables are Uniform$(0, 10)$. Calculate the expected value of the range, $\max - \min$.

**Solution**

For i.i.d. Uniform$(0, \theta)$, $E[X_{(k)}] = \theta \cdot \dfrac{k}{n+1}$. With $\theta = 10$, $n = 5$:

$$E[\min] = 10 \cdot \frac{1}{6} \approx 1.667, \qquad E[\max] = 10 \cdot \frac{5}{6} \approx 8.333$$

$$E[\text{range}] = E[\max] - E[\min] = \frac{40}{6} \approx 6.667$$

**Answer: ≈ 6.67**

---

## Problem 9 — MGF identification

**Topic:** Univariate Random Variables — moment generating functions

A discrete random variable $X$ has MGF $M_X(t) = \dfrac{0.3\, e^t}{1 - 0.7\, e^t}$. Identify the distribution of $X$ and calculate $E[X]$ and $\operatorname{Var}(X)$.

**Solution**

The geometric distribution counting trials until the first success, with success probability $p$, has MGF $\dfrac{p e^t}{1 - (1-p)e^t}$. Matching terms, $p = 0.3$: $X$ is Geometric$(p = 0.3)$ on $\{1, 2, \dots\}$.

$$E[X] = \frac{1}{p} = \frac{1}{0.3} \approx 3.33, \qquad \operatorname{Var}(X) = \frac{1-p}{p^2} = \frac{0.7}{0.09} \approx 7.78$$

(Caution: the "failures before first success" version has MGF $\dfrac{p}{1-(1-p)e^t}$ — the $e^t$ in the numerator is what tells you this $X$ counts the successful trial.)

**Answer: Geometric$(0.3)$ (trials version); $E[X] \approx 3.33$, $\operatorname{Var}(X) \approx 7.78$**

---

## Problem 10 — Mixture distribution

**Topic:** Univariate Random Variables — mixtures

A loss $X$ comes from a low-severity class with probability 0.8, where it is exponential with mean 500, and from a high-severity class with probability 0.2, where it is exponential with mean 2000. Calculate $E[X]$ and the standard deviation of $X$.

**Solution**

$$E[X] = 0.8(500) + 0.2(2000) = 400 + 400 = 800$$

For an exponential with mean $\theta$, $E[X^2] = 2\theta^2$, so

$$E[X^2] = 0.8 \cdot 2(500)^2 + 0.2 \cdot 2(2000)^2 = 400{,}000 + 1{,}600{,}000 = 2{,}000{,}000$$

$$\operatorname{Var}(X) = 2{,}000{,}000 - 800^2 = 2{,}000{,}000 - 640{,}000 = 1{,}360{,}000$$

$$\sigma_X = \sqrt{1{,}360{,}000} \approx 1166.19$$

**Answer: $E[X] = 800$, $\sigma_X \approx 1166.19$**

---

## Problem 11 — Covariance and correlation

**Topic:** Multivariate Random Variables — covariance / correlation

Discrete random variables $X$ and $Y$ have joint PMF:

| $(x, y)$ | (0, 0) | (0, 1) | (1, 0) | (1, 2) | (2, 1) | (2, 2) |
|---|---|---|---|---|---|---|
| $p(x, y)$ | 0.2 | 0.1 | 0.1 | 0.2 | 0.2 | 0.2 |

Calculate $\operatorname{Cov}(X, Y)$ and the correlation coefficient $\rho$.

**Solution**

$$E[X] = 0(0.3) + 1(0.3) + 2(0.4) = 1.1, \qquad E[Y] = 0(0.3) + 1(0.3) + 2(0.4) = 1.1$$

$$E[XY] = (1)(2)(0.2) + (2)(1)(0.2) + (2)(2)(0.2) = 0.4 + 0.4 + 0.8 = 1.6$$

$$\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y] = 1.6 - 1.21 = 0.39$$

$$E[X^2] = 0(0.3) + 1(0.3) + 4(0.4) = 1.9 \;\Rightarrow\; \operatorname{Var}(X) = 1.9 - 1.21 = 0.69$$

By symmetry $\operatorname{Var}(Y) = 0.69$ as well, so

$$\rho = \frac{0.39}{\sqrt{0.69 \cdot 0.69}} = \frac{0.39}{0.69} \approx 0.565$$

**Answer: $\operatorname{Cov}(X, Y) = 0.39$, $\rho \approx 0.565$**

---

## Problem 12 — Transformation

**Topic:** Univariate Random Variables — transformations (CDF method)

Let $U \sim \text{Uniform}(0, 1)$ and $Y = -\ln(1 - U)$. Find the distribution of $Y$ and calculate $P(Y > 2)$.

**Solution**

For $y > 0$, using the CDF method:

$$F_Y(y) = P(-\ln(1-U) \le y) = P(\ln(1-U) \ge -y) = P(1 - U \ge e^{-y}) = P(U \le 1 - e^{-y}) = 1 - e^{-y}$$

That is the CDF of an exponential distribution with rate 1 (mean 1). Therefore

$$P(Y > 2) = e^{-2} \approx 0.135$$

This is inverse-transform sampling: $Y = F^{-1}(U)$ for the Exp(1) CDF $F$.

**Answer: $Y \sim \text{Exponential}(\text{rate } 1)$; $P(Y > 2) \approx 0.135$**
