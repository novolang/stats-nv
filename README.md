# stats-nv

Statistics is the description of a sample of numbers and the inference
of what produced it. This package brings three parts of it to
novo-lang: the summaries that describe a sample, six probability
distributions, and seven hypothesis tests. Its references are
[scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) for
what each function means and the Rust crate
[statrs](https://docs.rs/statrs) for the distribution numerics. Every
sample it reads is an array from
[ndarray-nv](https://novo-lang.org/packages/ndarray-nv).

**Status: NOT IMPLEMENTED — interface only.** Every function is declared
with its full signature, but every body is a `todo()` that panics when
called. The package is published so its design can be reviewed and
depended on before it is implemented. Version 0.1.0 will be the first
working release.

## What the three parts are

A **sample** is a list of measurements. A **summary** is a number
computed from a sample: its mean, its median, a quantile, the variance
and the standard deviation that measure its spread, the skew that
measures its asymmetry, and the covariance and correlation that measure
how two samples move together.

A **quantile** at 0.25 is the value a quarter of the sample falls below.
The median is the quantile at 0.5.

**Delta degrees of freedom**, written `ddof`, is the number subtracted
from the sample size in the divisor of a variance. A `ddof` of 0 divides
by the sample size and describes the sample itself. A `ddof` of 1
divides by one less and estimates the variance of whatever produced the
sample. NumPy defaults to 0 and pandas to 1, and this package has no
default at all.

A **probability distribution** describes how likely each value is. A
**continuous** distribution has a **probability density function**,
written `pdf`, and a **discrete** one has a **probability mass
function**, written `pmf`. Both have a **cumulative distribution
function**, `cdf`, which answers the probability of a value at most `x`,
and a **tail** function, which answers the probability of a value above
`x`. The **quantile** function is the inverse of the cumulative one.

| Distribution | Support | Parameters |
| --- | --- | --- |
| `StNormal` | continuous | mean, standard deviation |
| `StUniform` | continuous | low, high |
| `StStudentT` | continuous | degrees of freedom |
| `StChiSquared` | continuous | degrees of freedom |
| `StBinomial` | discrete | number of trials, probability per trial |
| `StPoisson` | discrete | rate |

A **hypothesis test** asks whether a sample is consistent with a stated
claim. Its **statistic** is the number it computes, its **degrees of
freedom** describe the reference distribution, and its **p-value** is
the probability of a statistic at least this extreme if the claim were
true. A **tail** says which direction counts as extreme: both, the lower
one, or the upper one.

| Test | What it asks |
| --- | --- |
| `t_one_sample` | is this sample's mean different from a stated value |
| `t_two_sample` | do two samples have different means |
| `t_paired` | do two measurements of the same subjects differ |
| `chi_squared_fit` | do observed counts match expected counts |
| `chi_squared_independence` | are the two factors of a table independent |
| `ks_one_sample` | does this sample come from a stated distribution |
| `ks_two_sample` | do two samples come from the same distribution |

## Install

```
novo pkg add stats-nv
```

## Example

```novo
use ndfloat
use stsummary
use stdist
use sttest

fn main() [io]
    // Four measurements of one thing.
    match ndfloat.of_list([5.1, 4.9, 5.3, 5.0], [4])
        Err(e) => println(e.message())
        Ok(sample) =>
            // A sample standard deviation. The 1 is ddof, which this
            // package always makes the caller state.
            match stsummary.sd(sample, 1)
                Err(e) => println(e.message())
                Ok(s)  => println("sd = ${s}")

            // Is the mean distinguishable from 5? The answer is a value.
            match sttest.t_one_sample(sample, 5.0, StTwoSided)
                Err(e) => println(e.message())
                Ok(r)  => println("t = ${r.statistic} on ${r.df} df, p = ${r.p_value}")

            // A distribution is its parameters, so this value is the
            // standard normal and there is nothing else to construct.
            match stdist.cdf(StNormal(0.0, 1.0), 1.96)
                Err(e) => println(e.message())
                Ok(p)  => println("P(Z <= 1.96) = ${p}")
```

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: stats-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

`novo test --isolate` gives each test its own process, so the output
names the function each one stopped at.

## What the package contains

| Module | Contents |
| --- | --- |
| `stsummary` | The summaries of one or two samples, a `describe` that answers all of them at once, standardisation, and the two sorting functions a quantile needs. |
| `stdist` | The six distributions as one enum, and the eight questions each answers, plus three that answer over a whole array at once. |
| `sttest` | The seven tests, the result value they share, a recomputation of a p-value at another tail, and a confidence interval for a mean. |
| `stdraw` | Turning a list of uniform random numbers into draws from a distribution, into a shuffle, into a bootstrap resample or into a sample of positions. |
| `stfault` | Every reason a statistic or a test refuses, as one enum with ten variants. |

## How to choose an entry point

**`stsummary.describe` answers nine numbers in one pass**: the count,
the mean, the standard deviation, the smallest value, the three
quartiles, the largest value and the skew. Call the individual
functions when you want one of them. Both take the same `ddof`.

**`stdist.cdf` answers one value and `stdist.cdf_of` answers a whole
array.** The array forms exist so that a plot of a density, or a
Kolmogorov-Smirnov test's reference column, is one call rather than a
loop. `pdf_of` and `quantile_of` are the same.

**`stdist.tail` is not one minus `stdist.cdf`.** In the far tail the
subtraction loses every significant digit. Use `tail` whenever the
answer is expected to be small. This follows scipy's `sf`.

**`stdraw` takes the random numbers as an argument.** Nothing in this
package draws entropy. Every function in `stdraw` takes a list of
uniform values between 0 and 1, which the caller obtains in the part of
the program that is allowed to. The list is the reproducible object: save
it beside the answer, hand it back, and get the same bootstrap.
`stdraw.uniforms_needed` says how many a call will consume, and
supplying too few is an error that names both numbers rather than a
short result.

## The rules a user needs

1. **`ddof` is an argument with no default.** `variance`, `sd`,
   `covariance`, `describe` and `standardise` all take it. Zero is the
   population statistic and one is the sample estimate. NumPy and pandas
   disagree about which to default to, which is the most common reason
   two notebooks report different standard deviations for one column.
   `correlation` takes no `ddof`, because the correction cancels.
2. **A constant sample is refused, not answered with NaN.** A
   correlation whose input never varies has no value. The refusal is
   `StNoVariance`, and it names which sample. scipy answers NaN with a
   warning, which a report of thirty pairwise correlations will not
   show.
3. **NaN in a sample is not skipped.** A missing measurement should be a
   null in a dataframe column, where `dfcolumn.to_floats` refuses it,
   rather than a NaN that a summary quietly drops.
4. **A distribution is a value that carries its parameters.**
   `StNormal(0.0, 1.0)` is the standard normal. There is nothing else to
   construct, and a test that compares against a distribution takes one
   argument.
5. **Parameters are checked when they are read, not when they are
   built.** An enum variant is always constructible, so
   `StNormal(0.0, -1.0)` exists and every function that reads it answers
   `StBadParameter`. `stdist.validate` is the explicit check for a
   caller who wants to make it once.
6. **`pdf` and `pmf` are two functions.** A continuous distribution has
   a density and no mass, and a discrete one has a mass and no density.
   Asking the wrong one is `StWrongSupport`. `stdist.support` says which
   a distribution has, so a caller need not match all six.
7. **A sample quantile interpolates linearly between the two
   neighbouring values.** This is scipy's linear rule, and it is what
   `median`, `quantile` and `describe`'s quartiles all use.
8. **A discrete distribution's quantile is the smallest value whose
   cumulative probability reaches `p`.** This follows scipy's `ppf`.
9. **`describe` answers an optional standard deviation and an optional
   skew.** The standard deviation is absent when the sample is no larger
   than `ddof`, and the skew is absent for a sample of fewer than three
   values and for a constant one. In both cases the divisor would be
   zero.
10. **The normal distribution is parameterised by its standard deviation,
   not its variance.** This follows scipy's `norm(loc, scale)`.
11. **A test answers a value and never prints.** `StTestResult` carries
   the statistic, the degrees of freedom, the p-value, the tail and the
   reference distribution. There is no `significant` function and no
   alpha argument, so the threshold is a comparison written at the call
   site where a reviewer can see it.
12. **`sttest.at_tail` recomputes a p-value at another tail** from a
    result you already hold, because the result carries its reference
    distribution.
13. **`t_two_sample` makes the caller choose.** Its `equal_variance`
    argument selects Student's test or Welch's, with Welch's fractional
    degrees of freedom. scipy defaults to Student's; this package has no
    default.
14. **`chi_squared_fit` takes no tail argument.** A squared distance has
    only one direction in which it can be extreme.
15. **Every refusal carries the numbers.** `StSampleTooSmall` names what
    it wanted and what it got, `StLengthMismatch` names both lengths, and
    `StArrayFault` carries the ndarray-nv failure underneath it
    unchanged.

## What is not included

- **Fitting a distribution to a sample.** It is a different problem for
  each distribution, and the common case is one line the caller writes:
  `StNormal(mean(s), sd(s, 1))`.
- **Analysis of variance, Mann-Whitney U, the Wilcoxon signed-rank test
  and Shapiro-Wilk.** Each is a test this package does not carry.
- **Anything over more than two samples.**
- **Regression.** A least-squares fit is a matrix problem and lives in
  [linalg-nv](https://novo-lang.org/packages/linalg-nv).
- **Multivariate distributions, and kernel density estimation.**
- **A random number generator.** See "How to choose an entry point".
  Drawing entropy costs an effect that a package at this layer does not
  have, and a seed this package never sees could not be recorded beside
  a result.
- **Plotting.** [plot-nv](https://novo-lang.org/packages/plot-nv) draws
  these arrays.
- **A microcontroller build.** A cumulative distribution needs the error
  function, the incomplete gamma function and the incomplete beta function.
  Nothing here is claimed to build for a device with no heap allocator, and
  there is no `tests/embedded_probe.nv`.

## Related packages

- [ndarray-nv](https://novo-lang.org/packages/ndarray-nv) is the array
  every function here reads. Its `linspace` and `map` build a sample,
  and its reductions answer the same means and sums along an axis of a
  matrix.
- [dataframe-nv](https://novo-lang.org/packages/dataframe-nv) holds
  named, typed columns with a null mask. `dfcolumn.to_floats` produces
  the array this package takes, and it refuses a column with nulls in
  it.
- [linalg-nv](https://novo-lang.org/packages/linalg-nv) is where a
  least-squares fit lives, over the same arrays.
- [plot-nv](https://novo-lang.org/packages/plot-nv) draws a histogram or
  a scatter of the arrays summarised here.
- [rand-nv](https://novo-lang.org/packages/rand-nv) is where the uniform
  values `stdraw` takes come from.

## Tests

```bash
novo test tests/stsummary_tests.nv    # 10 tests: the summaries and ddof
novo test tests/stdist_tests.nv       # 10 tests: the six distributions
novo test tests/sttest_tests.nv       # 11 tests: the seven tests and the draws
```

The expected values are scipy.stats's, with statrs's distribution
vectors for the numerics. scipy's own test suite is the oracle the
implementation will be run against.

The suite asserts that `ddof` of 0 and of 1 give different answers on
the same sample, that a constant sample is refused rather than answered
NaN, that `cdf` and `quantile` invert each other, that asking a discrete
distribution for a density is an error, that a test answers a value
carrying its reference distribution, and that every draw consumes
exactly the number of uniforms `uniforms_needed` promised.

The tests compile today and fail at run, each on the
`not implemented: stats-nv.<module>.<fn>` panic that is its body. That
is the expected state of an interface release. They turn green one at a
time as bodies land.

## Implementation status

| Item | Implemented |
| --- | --- |
| `stdist.StDist`, `.StSupport`, `sttest.StTail`, `.StTestResult`, `stsummary.StSummary`, `stfault.StFault` | declared |
| `stsummary.mean`, `.median`, `.quantile`, `.variance`, `.sd`, `.skew` | no |
| `stsummary.covariance`, `.correlation`, `.describe`, `.standardise`, `.sorted`, `.sort_positions` | no |
| `stdist.support`, `.validate`, `.name` | no |
| `stdist.pdf`, `.pmf`, `.cdf`, `.tail`, `.quantile`, `.mean`, `.variance` | no |
| `stdist.cdf_of`, `.pdf_of`, `.quantile_of` | no |
| `sttest.t_one_sample`, `.t_two_sample`, `.t_paired` | no |
| `sttest.chi_squared_fit`, `.chi_squared_independence` | no |
| `sttest.ks_one_sample`, `.ks_two_sample` | no |
| `sttest.at_tail`, `.mean_interval` | no |
| `stdraw.from_uniforms`, `.uniforms_needed`, `.shuffle_positions`, `.bootstrap_positions`, `.sample_positions` | no |
| `stfault`'s ten variants and its `Error` implementation | no |

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
