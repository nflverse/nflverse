# Changelog

## nflverse (development version)

- Update required nflverse package versions.
  ([\#22](https://github.com/nflverse/nflverse/issues/22))
- nflverse now requires R 4.1 to allow the package to use R’s native
  pipe `|>` operator. This follows the [Tidyverse R version support
  rules](https://www.tidyverse.org/blog/2019/04/r-version-support/).
  ([\#22](https://github.com/nflverse/nflverse/issues/22))
- `nflverse_update(devel = TRUE)` now checks if the installed R version
  is supported by the r-universe development repo. If not, it suggests
  installing dev version from GitHub using the {pak} package.
  ([\#23](https://github.com/nflverse/nflverse/issues/23))

## nflverse 1.0.3

CRAN release: 2023-08-14

- Minor changes - requested by CRAN - related to nfl4th.

## nflverse 1.0.2

CRAN release: 2022-07-07

- [`nflverse_update()`](https://nflverse.nflverse.com/reference/nflverse_update.md)
  includes the nflverse package.
- improved installation instructions for `nflverse_update(devel = TRUE)`

## nflverse 1.0.1

CRAN release: 2022-02-08

- fixed output of `nflverse_update(devel = TRUE)`

## nflverse 1.0.0

CRAN release: 2022-02-01

- Initial release.
