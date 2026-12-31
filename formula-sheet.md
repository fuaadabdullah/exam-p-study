# Exam P Formula Sheet

Core formulas for SOA Exam P. **Parameterizations are stated for every distribution** — geometric, negative binomial, gamma, and Pareto each have multiple conventions in textbooks, so check which one a problem is using before applying a mean/variance formula.

Distributions marked † (Pareto, Weibull, lognormal) are supplementary severity models; they are not listed in the July 2026 syllabus learning outcomes (see [`syllabus.md`](syllabus.md)) but are included because they appear constantly in actuarial loss modeling.

## 1. Probability rules

- Complement: $P(A^c) = 1 - P(A)$
- Addition: $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
- Mutually exclusive ($A \cap B = \emptyset$): $P(A \cup B) = P(A) + P(B)$
- Conditional probability: $P(A \mid B) = \dfrac{P(A \cap B)}{P(B)}$, for $P(B) > 0$
- Multiplication: $P(A \cap B) = P(A \mid B)\,P(B) = P(B \mid A)\,P(A)$
- Independence: $P(A \cap B) = P(A)\,P(B)$, equivalently $P(A \mid B) = P(A)$
- Law of total probability, for a partition $B_1, \dots, B_n$ of the sample space:
  $$P(A) = \sum_{i=1}^{n} P(A \mid B_i)\,P(B_i)$$
- Bayes' theorem:
  $$P(B_k \mid A) = \frac{P(A \mid B_k)\,P(B_k)}{\sum_{i=1}^{n} P(A \mid B_i)\,P(B_i)}$$
- Combinations / permutations: $\binom{n}{k} = \dfrac{n!}{k!(n-k)!}$, $\quad {}_nP_k = \dfrac{n!}{(n-k)!}$

## 2. Expectation, variance, moments

- $E[X] = \sum_x x\,p(x)$ (discrete), $\quad E[X] = \int_{-\infty}^{\infty} x f(x)\,dx$ (continuous)
- $E[g(X)] = \sum_x g(x)\,p(x)$ or $\int g(x) f(x)\,dx$ — no need to find the distribution of $g(X)$ first
- Linearity: $E[aX + bY] = aE[X] + bE[Y]$ (always, independent or not)
- $\operatorname{Var}(X) = E[X^2] - (E[X])^2 = E[(X - E[X])^2]$
- $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$; standard deviation $\sigma_X = \sqrt{\operatorname{Var}(X)}$
- Coefficient of variation: $\mathrm{CV} = \sigma_X / E[X]$
- Percentile: the $100p$-th percentile $x_p$ satisfies $F(x_p) = p$; median is $p = 0.5$
- Moment generating function: $M_X(t) = E[e^{tX}]$; moments from derivatives at zero: $E[X^k] = M_X^{(k)}(0)$
- For independent $X, Y$: $M_{X+Y}(t) = M_X(t)\,M_Y(t)$ — the standard way to identify a sum's distribution
- Survival function: $S(x) = P(X > x) = 1 - F(x)$. For nonnegative $X$:
  $$E[X] = \int_0^{\infty} S(x)\,dx, \qquad E[X^2] = \int_0^{\infty} 2x\,S(x)\,dx$$

## 3. Discrete distributions

| Distribution | PMF $p(k)$ | $E[X]$ | $\operatorname{Var}(X)$ | MGF $M(t)$ |
|---|---|---|---|---|
| Binomial$(n, p)$ | $\binom{n}{k} p^k (1-p)^{n-k}$, $k = 0..n$ | $np$ | $np(1-p)$ | $(1-p + p e^t)^n$ |
| Poisson$(\lambda)$ | $e^{-\lambda} \lambda^k / k!$, $k = 0, 1, \dots$ | $\lambda$ | $\lambda$ | $\exp(\lambda(e^t - 1))$ |
| Geometric$(p)$ — trials until 1st success | $p(1-p)^{k-1}$, $k = 1, 2, \dots$ | $1/p$ | $(1-p)/p^2$ | $\dfrac{p e^t}{1 - (1-p)e^t}$ |
| Geometric$(p)$ — failures before 1st success | $p(1-p)^{k}$, $k = 0, 1, \dots$ | $(1-p)/p$ | $(1-p)/p^2$ | $\dfrac{p}{1 - (1-p)e^t}$ |
| Negative binomial$(r, p)$ — trials until $r$-th success | $\binom{k-1}{r-1} p^r (1-p)^{k-r}$, $k = r, r+1, \dots$ | $r/p$ | $r(1-p)/p^2$ | $\left(\dfrac{p e^t}{1 - (1-p)e^t}\right)^r$ |
| Hypergeometric$(N, K, n)$ | $\dfrac{\binom{K}{k}\binom{N-K}{n-k}}{\binom{N}{n}}$ | $nK/N$ | $n\frac{K}{N}\left(1-\frac{K}{N}\right)\frac{N-n}{N-1}$ | no simple closed form |
| Discrete uniform on $\{1, \dots, n\}$ | $1/n$ | $(n+1)/2$ | $(n^2-1)/12$ | $\dfrac{e^t(1 - e^{nt})}{n(1 - e^t)}$ |

Notes:

- Hypergeometric: population $N$ with $K$ "successes," draw $n$ without replacement, $X$ = successes drawn. The factor $(N-n)/(N-1)$ is the finite-population correction.
- Negative binomial (failures version): if $Y$ counts failures before the $r$-th success, $E[Y] = r(1-p)/p$ and $\operatorname{Var}(Y) = r(1-p)/p^2$.
- Poisson thinning: if $N \sim \text{Poisson}(\lambda)$ and each event is independently kept with probability $p$, the kept count is $\text{Poisson}(\lambda p)$, independent of the discarded count $\text{Poisson}(\lambda(1-p))$.
- Sum of independent Poissons is Poisson with summed rate; sum of independent Binomial$(n_i, p)$ with common $p$ is Binomial$(\sum n_i, p)$.

## 4. Continuous distributions

| Distribution | PDF $f(x)$ | $E[X]$ | $\operatorname{Var}(X)$ | MGF $M(t)$ |
|---|---|---|---|---|
| Uniform$(a, b)$ | $1/(b-a)$, $a < x < b$ | $(a+b)/2$ | $(b-a)^2/12$ | $\dfrac{e^{bt} - e^{at}}{t(b-a)}$ |
| Exponential, rate $\lambda$ (mean $\theta = 1/\lambda$) | $\lambda e^{-\lambda x}$, $x > 0$ | $1/\lambda$ | $1/\lambda^2$ | $\dfrac{\lambda}{\lambda - t}$, $t < \lambda$ |
| Gamma, shape $\alpha$, rate $\beta$ (scale $\theta = 1/\beta$) | $\dfrac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\beta x}$, $x > 0$ | $\alpha/\beta$ | $\alpha/\beta^2$ | $\left(\dfrac{\beta}{\beta - t}\right)^\alpha$, $t < \beta$ |
| Normal$(\mu, \sigma^2)$ | $\dfrac{1}{\sigma\sqrt{2\pi}} e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ | $\exp(\mu t + \sigma^2 t^2/2)$ |
| Beta$(\alpha, \beta)$ on $(0,1)$ | $\dfrac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha,\beta)}$ | $\dfrac{\alpha}{\alpha+\beta}$ | $\dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$ | no elementary closed form |
| Pareto† (Lomax form), shape $\alpha$, scale $\theta$ | $\dfrac{\alpha \theta^\alpha}{(x+\theta)^{\alpha+1}}$, $x > 0$ | $\dfrac{\theta}{\alpha-1}$ ($\alpha > 1$) | $\dfrac{\alpha\theta^2}{(\alpha-1)^2(\alpha-2)}$ ($\alpha > 2$) | does not exist for $t > 0$ |
| Weibull†, scale $\theta$, shape $\tau$ | $\dfrac{\tau}{\theta}\left(\dfrac{x}{\theta}\right)^{\tau-1} e^{-(x/\theta)^\tau}$, $x > 0$ | $\theta\,\Gamma\!\left(1 + \tfrac{1}{\tau}\right)$ | $\theta^2\left[\Gamma\!\left(1 + \tfrac{2}{\tau}\right) - \Gamma\!\left(1 + \tfrac{1}{\tau}\right)^2\right]$ | no simple closed form |
| Lognormal†, $\ln X \sim N(\mu, \sigma^2)$ | $\dfrac{1}{x\sigma\sqrt{2\pi}} e^{-(\ln x - \mu)^2/(2\sigma^2)}$, $x > 0$ | $e^{\mu + \sigma^2/2}$ | $(e^{\sigma^2} - 1)e^{2\mu + \sigma^2}$ | does not exist for $t > 0$ |

Notes:

- Exponential memorylessness: $P(X > s + t \mid X > s) = P(X > t) = e^{-\lambda t}$. Median $= \ln 2 / \lambda$.
- Gamma with $\alpha = 1$ is exponential; gamma with integer $\alpha = r$ and rate $\beta$ is the waiting time for the $r$-th event of a Poisson process with rate $\beta$ (Erlang).
- $B(\alpha, \beta) = \Gamma(\alpha)\Gamma(\beta)/\Gamma(\alpha+\beta)$. Beta$(1,1)$ is Uniform$(0,1)$.
- Pareto survival function (Lomax form): $S(x) = \left(\dfrac{\theta}{x+\theta}\right)^\alpha$. Mean exists only for $\alpha > 1$, variance only for $\alpha > 2$ — heavy tail.
- Normal standardization: $Z = (X - \mu)/\sigma \sim N(0,1)$; $P(X \le x) = \Phi\!\left(\dfrac{x-\mu}{\sigma}\right)$.

## 5. Multivariate, conditional, covariance

- Joint / marginal / conditional (discrete): $p_X(x) = \sum_y p(x, y)$, $\quad p_{Y \mid X}(y \mid x) = p(x, y)/p_X(x)$
- Independence: $p(x, y) = p_X(x)\,p_Y(y)$ for all $x, y$ (or $f(x,y) = f_X(x) f_Y(y)$)
- Covariance: $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y]$
- Correlation: $\rho = \operatorname{Cov}(X, Y)/(\sigma_X \sigma_Y)$, always in $[-1, 1]$
- $\operatorname{Var}(aX + bY) = a^2\operatorname{Var}(X) + b^2\operatorname{Var}(Y) + 2ab\operatorname{Cov}(X, Y)$; covariance term drops if independent
- Double expectation: $E[X] = E\big[E[X \mid Y]\big]$
- Conditional variance decomposition: $\operatorname{Var}(X) = E\big[\operatorname{Var}(X \mid Y)\big] + \operatorname{Var}\big(E[X \mid Y]\big)$
- Independent normals: $aX + bY$ is normal with mean $a\mu_X + b\mu_Y$ and variance $a^2\sigma_X^2 + b^2\sigma_Y^2$

## 6. Transformations

- CDF method: for $Y = g(X)$, find $F_Y(y) = P(g(X) \le y)$ by rewriting the event in terms of $X$, then differentiate.
- Monotone $g$ (density method): $f_Y(y) = f_X\big(g^{-1}(y)\big) \left|\dfrac{d}{dy} g^{-1}(y)\right|$
- Two variables, $U = g_1(X,Y)$, $V = g_2(X,Y)$: $f_{U,V}(u,v) = f_{X,Y}(x(u,v), y(u,v))\,|J|$, where $J$ is the Jacobian determinant of $(x, y)$ with respect to $(u, v)$.
- Probability integral transform: if $X$ is continuous with CDF $F$, then $F(X) \sim \text{Uniform}(0,1)$; conversely $F^{-1}(U)$ has CDF $F$ when $U \sim \text{Uniform}(0,1)$ (inverse-transform sampling).

## 7. Order statistics

For i.i.d. $X_1, \dots, X_n$ with CDF $F$ and PDF $f$, let $X_{(1)} \le \dots \le X_{(n)}$.

- Minimum: $F_{X_{(1)}}(x) = 1 - (1 - F(x))^n$, $\quad f_{X_{(1)}}(x) = n(1 - F(x))^{n-1} f(x)$
- Maximum: $F_{X_{(n)}}(x) = F(x)^n$, $\quad f_{X_{(n)}}(x) = n F(x)^{n-1} f(x)$
- $k$-th order statistic:
  $$f_{X_{(k)}}(x) = \frac{n!}{(k-1)!(n-k)!} F(x)^{k-1} \big(1 - F(x)\big)^{n-k} f(x)$$
- Uniform$(0, \theta)$ special case: $E[X_{(k)}] = \theta \cdot \dfrac{k}{n+1}$; in particular $E[\min] = \theta/(n+1)$, $E[\max] = n\theta/(n+1)$.

## 8. Central Limit Theorem

For i.i.d. $X_i$ with mean $\mu$ and variance $\sigma^2$, with $S_n = X_1 + \dots + X_n$:

$$\frac{S_n - n\mu}{\sigma\sqrt{n}} \;\xrightarrow{d}\; N(0,1), \qquad P(S_n \le s) \approx \Phi\!\left(\frac{s - n\mu}{\sigma\sqrt{n}}\right)$$

Equivalently for the sample mean: $\bar{X} \approx N(\mu, \sigma^2/n)$. Use a continuity correction ($\pm 0.5$) when approximating a discrete count.

## 9. Insurance payments: deductibles, limits, coinsurance

Let $X \ge 0$ be the ground-up loss with survival function $S(x) = P(X > x)$.

- Ordinary deductible $d$:
  - Payment per loss: $Y^L = (X - d)_+ = \max(X - d, 0)$
  - Payment per payment: $Y^P = X - d$ given $X > d$ (only claims that produce a payment)
  - $E[Y^L] = E[(X-d)_+] = \displaystyle\int_d^{\infty} S(x)\,dx$
  - $E[Y^P] = \dfrac{E[Y^L]}{P(X > d)} = \dfrac{E[Y^L]}{S(d)}$
- Policy limit $u$ (maximum payment $u$): payment $= \min(X, u) = X \wedge u$, and
  $$E[X \wedge u] = \int_0^{u} S(x)\,dx$$
- Deductible $d$ and limit $u$ on the payment (payment capped at $u$): payment $= \min\big((X-d)_+, u\big)$, with
  $$E[\text{payment}] = \int_d^{d+u} S(x)\,dx$$
  (If the limit $u$ instead caps the *loss* considered, payment $= \min(X, u) - d$ when positive; read the policy wording.)
- Coinsurance: insurer pays fraction $\alpha$ of the amount above the deductible: payment $= \alpha (X - d)_+$, so $E[\text{payment}] = \alpha\, E[(X-d)_+]$.
- Loss elimination ratio: $\mathrm{LER} = \dfrac{E[X \wedge d]}{E[X]}$ — the fraction of expected loss removed by deductible $d$.
- Inflation: if losses inflate by factor $(1 + r)$ but the deductible stays fixed, recompute with $X' = (1+r)X$; equivalently $E[(X' - d)_+] = (1+r)\,E\big[\big(X - \tfrac{d}{1+r}\big)_+\big]$. The deductible's bite shrinks under inflation.
- Exponential shortcut: if $X$ is exponential with mean $\theta$, memorylessness gives $E[Y^P] = \theta$ and $E[Y^L] = \theta e^{-d/\theta}$.
- Second moments via survival function, for variance of payments:
  $$E\big[(X \wedge u)^2\big] = \int_0^{u} 2x\,S(x)\,dx, \qquad E\big[\big((X-d)_+\big)^2\big] = \int_d^{\infty} 2(x-d)\,S(x)\,dx$$
