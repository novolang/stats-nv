# Changelog

All notable changes to stats-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-10-10

The implementation lands.  Every `todo()` in the five modules is a
body and `stability` moves from `draft` to `"experimental"`.  The four
test files were written first and are the specification the bodies were
written to; all of them pass.

### Added

- The bodies of `stsummary`, `stdist`, `stdraw` and `sttest`.  The
  numerics are the reference's: `erfc` from its series and its
  continued fraction, the incomplete gamma and beta by modified Lentz,
  and a quantile by bisection down to adjacent floats.  A tail is
  computed as a tail rather than as one minus a cumulative, so a
  p-value six standard deviations out keeps its digits.
- `tests/stats_edge_tests.nv` — the other half of the contract: every
  `StFault` variant and the sentence it prints, every refusal the API
  suites do not reach, and the arguments a well-behaved sample never
  takes, from a binomial count in the millions to a table whose grand
  total is zero.
- `// cov: skip` markers on the guards no input can reach: the
  convergence caps and the Lentz floors in the error, gamma and beta
  functions, whose loops exit long before their bounds.

### Changed

- `novo` floor raised to `>= 0.20.2`, the compiler the implementation
  was built and tested against.

This release requires novo 0.23.0 or later.

## 0.0.4 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- ndarray-nv: `^0.0.1` to `^0.1.4`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-10

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `stfault` — one error enum for the whole package, ten variants. A
  constant sample is `StNoVariance` rather than a NaN, which is the
  deliberate departure from scipy and the reason is in the module
  comment.
- `stsummary` — mean, median, quantile, variance, standard deviation,
  skew, covariance, correlation, `describe`, `standardise`, and the
  sort ndarray-nv deliberately does not have. `ddof` is an argument
  with no default, because numpy and pandas disagree about it and a
  third opinion would not help.
- `stdist` — six distributions as one enum whose variants CARRY their
  parameters, so a distribution is a value a test can take as one
  argument and a result can carry back. `pdf` and `pmf` are two
  functions and the wrong one is an error; `tail` is its own function
  because `1 - cdf` loses the precision a p-value lives in.
- `stdraw` — sampling from uniforms the caller hands in. A `core`
  package may not draw entropy, and of the three shapes that respect
  that, this one was chosen for reproducibility rather than budget: a
  list of uniforms is an object a person can print, save and hand back.
  Every function says how many it consumes.
- `sttest` — the three t tests, the two chi-squared tests and the two
  KS tests, each answering with `StTestResult` — statistic, degrees of
  freedom, p-value, tail and reference distribution — and none of them
  printing. There is no `significant` and no alpha argument.

### Known

- No `@tier(embedded)` claim, and none is intended: the error function
  and the incomplete gamma and beta are what a cumulative distribution
  costs, and a device that needs a p-value has a network connection to
  something that has one.
- `sttest.ks_two_sample`'s p-value is the asymptotic one. The exact
  small-sample distribution is not one of `StDist`'s six, and the doc
  comment says not to trust the p-value below about 20 values a side
  until it is.
