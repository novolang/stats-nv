# stats-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`.  Installing this package works;
calling it panics with `not implemented`.

## What this is

Statistics over ndarray-nv arrays, in three parts:

- **Summaries** — mean, median, quantile, variance, standard deviation,
  skew, covariance, correlation, and a `describe` that answers all of
  them at once.
- **Distributions** — normal, uniform, binomial, Poisson, Student's t
  and chi-squared, each with its density or mass, its cumulative
  function, its tail, its inverse, and its theoretical mean and
  variance.
- **Tests** — the one-sample, two-sample and paired t tests, the
  chi-squared goodness-of-fit and independence tests, and the one- and
  two-sample Kolmogorov-Smirnov tests, each answering with a value that
  carries the statistic, the degrees of freedom and the p-value.

It is the top of the novobook tier's numeric core.  ndarray-nv is
underneath; dataframe-nv is beside it and hands it arrays through
`dfcolumn.to_floats`.

```
novo pkg add stats-nv
novo pkg build
novo test --isolate
```

Every call panics with `not implemented` until the implementation lands,
so `novo test --isolate` is what a first-time reader runs: each `@test`
gets its own process and prints the function it stopped at.

## The one example that will work

```novo
use stsummary
use sttest
use ndfloat

fn main() [io]
    // Four measurements: is their mean distinguishable from 5?
    match ndfloat.of_list([5.1, 4.9, 5.3, 5.0], [4])
        Ok(sample) =>
            match sttest.t_one_sample(sample, 5.0, StTwoSided)
                Ok(r) =>
                    // The library returns a value; the caller decides
                    // the threshold and the wording.
                    println("t = ${r.statistic} on ${r.df} df, p = ${r.p_value}")
                Err(e) => println(e.message())
        Err(e) => println(e.message())
```

## The layer, and why

`core`.  Every summary and every test is arithmetic over an array the
caller already holds; no file is read, no clock is consulted, and
nothing is printed.  The whole surface is `[]`, and there are no
`host_modules`.

The one thing that would have cost it is **sampling**, which needs
entropy — and entropy is `[rand]`, a host effect.  Three shapes keep a
`core` package on the right side of that, and this package uses the
first:

1. **Take the draws as an argument.**  Every function in `stdraw` takes
   an already-drawn `[Float]` of uniforms on `[0, 1)` and transforms it.
2. **Bind the effect** — `fn draw<R: Rand[e]>(d: StDist, r: R, n: Int)
   -> NdFloat [e]`, charged whatever the caller's impl costs.
3. **A pump in the host**, looping around a one-value-at-a-time core
   function.

**All three stay inside `[]`, so the choice was not made on budget — it
was made on reproducibility.**  A statistical result has to be
reproducible or it is not a result, and a list of uniforms IS the
reproducible object: print it, save it beside the answer, hand it back
and get the same bootstrap.  Under shape 2 the reproducible object is
the caller's generator's seed, which this package never sees and cannot
record; under shape 3 it is spread across a loop in the host.
proptest-core-nv reached the same conclusion from the other end and made
its tape both a source and a record.

What it costs, stated plainly: the caller has to know how many uniforms
a call needs before making it.  So every function in `stdraw` says
exactly how many it consumes, `stdraw.uniforms_needed` answers the
question in code, and supplying too few is an error naming both numbers
rather than a short result.  The uniforms come from the host —
`rand-nv` is the published package — in the `[rand]` part of the
program, and everything downstream of them is `[]` and replayable.

**No `@tier(embedded)` claim**, and none is intended.  The error
function, the incomplete gamma and the incomplete beta are what a
cumulative distribution costs, and a device that needs a p-value has a
network connection to something that has one.  The audit's
`core-embedded` row passes and says the claim was not made.

## The load-bearing interface

**`StDist` is one enum whose variants CARRY their parameters**, so a
distribution is a value: `StNormal(0.0, 1.0)` IS the standard normal,
with nothing else to construct, and `sttest.ks_one_sample(sample,
StUniform(0.0, 1.0))` takes "the distribution to compare against" as one
argument.  Every result a test returns carries the reference
distribution back, so the p-value can be recomputed at another tail
(`sttest.at_tail`), plotted, or audited.

The three alternatives and why not:

| shape | why not |
| --- | --- |
| a struct per distribution and a trait over them | a trait bound in this language carries an EFFECT argument and never a type argument (SPEC § 3.6), and `dyn Trait` costs a `core` package its budget — so "some distribution" cannot be spelled as a bound, and six structs would mean six copies of every test |
| one struct with a tag and six optional parameters | every function then checks at run time that the right parameters are present for the tag, and the type stops helping |
| free functions per distribution — `normal_cdf(x, mean, sd)` | twenty-four functions instead of six variants and four questions, and no way to pass "the reference distribution" as one argument |

Two consequences a reader should know:

- **Parameters are checked at every call, not at construction.**  A
  variant is data, so `StNormal(0.0, -1.0)` is constructible; every
  function that reads it answers `StBadParameter`.  A fallible
  constructor per variant would be six more functions and would still
  not stop the direct construction, because a `pub enum`'s variants are
  always constructible.  `stdist.validate` is the explicit check for a
  caller who wants it once.
- **`pdf` and `pmf` are two functions, not one.**  A continuous
  distribution has a density and no mass; a discrete one has a mass and
  no density.  Asking the wrong one is `StWrongSupport`, and
  `stdist.support` is how a caller finds out which they hold without
  matching all six.

**And a test returns a value and never prints.**  There is no
`significant` function and no alpha argument: `r.p_value < 0.05` is one
comparison the caller writes at the call site, where the threshold is
visible and reviewable.  A helper with a 0.05 default inside a library
is a threshold nobody looked at.

## Two conventions, chosen out loud

- **`ddof` is an argument with no default.**  numpy divides by `n` and
  pandas by `n - 1`, and that is the single most common disagreement
  between two notebooks computing "the standard deviation" of the same
  column.  A statistics package that picked one would just be a third
  opinion, so `variance`, `sd` and `covariance` make the call site say
  which.  (`correlation` takes none: the correction cancels, so asking
  would be theatre.)
- **A constant sample is an error, not a NaN.**  scipy answers a
  correlation of a constant column with NaN and a warning nobody reads;
  a notebook that correlates thirty columns pairwise and gets one NaN
  back has a silently wrong report, where one that gets `StNoVariance`
  naming the column has a bug it can fix.  Likewise NaN in a sample is
  NOT skipped — a missing value should have been a null in a
  dataframe-nv column, where `to_floats` refuses it.

## What is not here

Named so a reader stops looking: no fitting (`fit(sample) -> StDist` is
a different problem per distribution and a notebook writes
`StNormal(mean(s), sd(s, 1))` in one line), no ANOVA, no Mann-Whitney U,
no Wilcoxon signed rank, no Shapiro-Wilk, nothing over more than two
samples, no regression (that is a linalg-nv row), no multivariate
distribution, no kernel density estimate, and no plotting — `plot-nv` is
its own row, and this package hands it arrays.

## The reference implementation

**scipy.stats** (BSD-3-Clause) for the semantics, and **statrs**
(MIT) for the distribution numerics.  The behaviours borrowed verbatim,
so a reader can check the port rather than trust it: the normal
parameterised by its standard deviation rather than its variance
(`norm(loc, scale)`); the discrete quantile being the smallest value
whose cdf reaches `p` (`ppf`); a separate tail function rather than
`1 - cdf` (`sf`), because in the far tail the subtraction is where the
precision goes; the linear quantile rule; and Welch's fractional degrees
of freedom.

Where this package departs, it says so in the doc comment: a constant
sample is an error rather than a NaN, `t_two_sample` makes the caller
choose between Student's and Welch's rather than defaulting to Student's,
and `chi_squared_fit` takes no tail argument because a squared distance
has only one.

scipy's own test suite is the oracle the implementation lane will run
the ported subset against, with statrs's distribution test vectors for
the numerics.

## Status

Every function is `todo()`.  `novo test --isolate` is the readable form
of that verdict.

| module | public functions | implemented |
| --- | --- | --- |
| `stfault` | the `StFault` enum and its `Error` impl | no |
| `stsummary` | 12 | no |
| `stdist` | 13 | no |
| `stdraw` | 5 | no |
| `sttest` | 9 | no |
