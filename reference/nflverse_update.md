# Update nflverse Packages

Check all nflverse packages for available cran updates.

## Usage

``` r
nflverse_update(recursive = FALSE, repos = getOption("repos"), devel = FALSE)
```

## Arguments

- recursive:

  If `TRUE`, will also list all strong dependencies of nflverse
  packages.

- repos:

  the repositories to use to check for updates. Defaults to
  `getOptions("repos")`.

- devel:

  If `TRUE` the function will look for prebuilt development versions on
  <https://nflverse.r-universe.dev/> so it is possible to install
  development versions without GitHub.

## Value

Returns `NULL` invisibly. Called for side effects.

## Examples

``` r
# \donttest{
try(
nflverse_update()
)
#> ✔ All nflverse packages are up-to-date!
try(
nflverse_update(devel = TRUE)
)
#> ℹ The following packages are out of date:
#> • nfl4th   (2.0.0 -> 2.0.0.9000)
#> • nflfastR (7.0.0 -> 7.0.0.9002)
#> • nflplotR (1.7.2 -> 1.7.2.9000)
#> • nflreadr (1.5.1 -> 1.5.1.9008)
#> ── Start a clean R session then run ────────────────────────────────────────────
#> options(repos = c(
#>         nflverse = "https://nflverse.r-universe.dev",
#>         getOption("repos")
#>       ))
#> install.packages(c("nfl4th", "nflfastR", "nflplotR", "nflreadr"))
#> ────────────────────────────────────────────────────────────────────────────────
# }
```
