The `rstan` package depends on the `StanHeaders` package. When there is a new Stan release, the `StanHeaders` package is uploaded to CRAN first, which may mean that it is incompatible with the version of `rstan` on CRAN. During these transition periods, there are two options to obtain a working `rstan` installation. You can either downgrade your `StanHeaders` from archived CRAN sources or upgrade your `rstan` via a non-CRAN mechanism.

## Downgrading `StanHeaders`

1. With a webbrowser, go to https://cran.r-project.org/src/contrib/Archive/StanHeaders/ and download whatever is the version with the most recent date.
2. Call `install.packages(pkgs = file.choose(), repos = NULL)` and navigate to where you downloaded the previous `StanHeaders` in step 1.

At this point, the old version of `rstan` on CRAN should work but you probably want to upgrade to the new version of `rstan` when it becomes available on CRAN in a few days.

## Upgrading `rstan`

There are two ways to upgrade to the new version of `rstan` that circumvent the traditional CRAN-based installation mechanism.

### Windows binary
1. With a webbrowser, download http://win-builder.r-project.org/46ZTjEGxl4O9/rstan_2.9.0.zip
2. Call `install.packages(pkgs = file.choose(), repos = NULL, dependencies = TRUE)` and navigate to where you downloaded the new `rstan` in step 1.

### From GitHub source
1. If you do not already have the `devtools` package, execute `install.packages("devtools")`.
2. Call `devtools::install_github("stan-dev/rstan", ref = "develop", subdir = "rstan/rstan")`

