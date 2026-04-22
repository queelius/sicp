---
title: "Distributions as Algebraic Objects"
date: 2021-02-01
draft: false
tags:
  - statistics
  - probability
  - distributions
  - R
  - algebra
  - sicp
categories:
  - Statistics
  - Software Development
linked_project: [algebraic.dist]
series: ["sicp"]
series_weight: 12
description: "What happens when you treat probability distributions as things you can add, scale, and transform, instead of bags of parameters to pass to dnorm()."
---

Most statistical software treats probability distributions as parameter sets. You pass `mean=5, sd=2` to `rnorm()` and get samples back. The distribution itself isn't a thing in the language. It's implicit, spread across function calls.

[algebraic.dist](https://github.com/queelius/algebraic.dist) takes the opposite approach: distributions are first-class objects with algebraic operations defined on them. You can add them, scale them, transform them, and the result is always another distribution object.

```r
X <- Normal(mean=5, sd=2)
Y <- Normal(mean=3, sd=1)
Z <- X + Y
```

`Z` is `Normal(mean=8, sd=sqrt(5))`. Not a sample. Not an approximation. The algebra works it out: the sum of independent normals is normal, with parameters determined by the summation rules for the family. The object knows its own type and parameters.

## The Algebra

The operations follow the mathematical structure of probability theory:

**Addition.** If \(X\) and \(Y\) are independent, their sum \(X + Y\) has a distribution determined by convolution. For normal distributions, this is closed: \(N(\mu_1, \sigma_1^2) + N(\mu_2, \sigma_2^2) = N(\mu_1+\mu_2, \sigma_1^2+\sigma_2^2)\). The package knows which families are closed under addition and computes exact parameters when they are.

**Scalar multiplication.** Scaling a distribution scales its parameters: \(cX\) where \(X \sim N(\mu, \sigma^2)\) gives \(N(c\mu, c^2\sigma^2)\).

**Mixtures.** A weighted combination of distributions produces a mixture model:

```r
M <- 0.3 * Normal(0, 1) + 0.7 * Normal(5, 2)
```

This is a proper mixture distribution. You can sample from it, compute its density, find its moments. The weights must sum to 1, and the package enforces this.

**Transformation.** Applying a function to a distribution produces a transformed distribution:

```r
L <- exp(Normal(0, 1))  # Lognormal
```

When the transformation has a known closed form (exp of normal is lognormal), the package uses it. Otherwise, it falls back to Monte Carlo.

## Symbolic Before Numeric

The key design decision: defer sampling as long as possible. When you write `X + Y`, the package doesn't draw samples and add them. It computes the resulting distribution symbolically. Sampling happens only when you explicitly ask for it.

This means you can build complex distributional expressions, simplify them algebraically, and only pay the Monte Carlo cost at the end, if you need it at all. For families with closed-form algebra (normal, exponential, gamma), you never need simulation. The exact answer is computable.

```r
portfolio <- 0.6 * StockA + 0.4 * StockB
risk <- sd(portfolio)  # Computed from parameters, not samples
```

This is the same lazy evaluation principle from SICP Chapter 3.5: separate the description of a computation from its execution. A distribution expression is a description. Sampling is execution.

## The SICP Connection

SICP's core lesson about data abstraction: represent things by what operations they support, not by how they're stored. A rational number is something you can add, multiply, and compare, not necessarily a pair of integers.

Similarly, a distribution is something you can sample, compute density, find moments, add to other distributions, and transform. The representation (parameters, density function, CDF) is an implementation detail. The algebra is the interface.

The closure property matters here too. Adding two distributions gives a distribution. Scaling a distribution gives a distribution. The operations are closed over the type. This means you can compose operations freely:

```r
result <- exp(0.5 * Normal(0, 1) + 0.5 * Normal(2, 1))
```

Each sub-expression is a well-typed distribution object. No intermediate sampling, no loss of structure.

## Relationship to Likelihood Estimation

This package is one piece of a larger project. [algebraic.mle](https://github.com/queelius/algebraic.mle) uses the same algebraic approach for likelihood functions: likelihood objects compose under multiplication (they form a monoid), and the package preserves this structure through the estimation process. [compositional.mle](/post/2025-12-17-compositional-mle/) handles the optimization side, where solvers themselves compose.

The common thread: find the algebra that the problem domain already has, then build software that respects it. Distributions have an algebra. Likelihoods have an algebra. Solvers have an algebra. The software should mirror the math.

---

*This post is part of a [series on SICP](/series/sicp/), exploring how the ideas from Structure and Interpretation of Computer Programs appear in modern programming practice.*
