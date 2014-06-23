<wiki:toc max_depth="3" /> 

&nbsp;
### Latest Version: _2.3.0_  &nbsp; <small>(23 Jun 2014)</small>

All install instructions below are for the latest version of RStan.

### Introduction 

RStan is the R (http://www.r-project.org/) interface for Stan. This how-to includes:

  * [Prerequisites for installing RStan](RStan-Getting-Started#prerequisites)
  * [How to install RStan](RStan-Getting-Started#how-to-install-rstan)
  * [How to use RStan](RStan-Getting-Started#how-to-use-rstan)

For more information on Stan and its modeling language, see:

  * [Stan Home Page](http://mc-stan.org/)


### Prerequisites 

#### R

R version 2.15.1 or later is required; the latest version is available from

http://www.r-project.org/ 

Follow the download link, then choose a mirror (we recommend Austria), then
click on the link for your platform (Windows, Linux, or Mac).  For Windows,
there is an additional step of choosing the "base" package before the download.

The Linux and Mac versions of the R command-line and GUI should install and
work with the default configurations.  


<!--
**RStudio**

For [RStudio](http://www.rstudio.org/) users on the Mac platform, the
environment variable `R_ARCH` might not be set appropriately.   
For version 0.97.168 or later, this step can be skipped (the safe way is to execute `Sys.getenv('R_ARCH')`
and see if the result is not empty).  For versions before 0.97.168, 
it must be set to one of the following values _before installing and
using Stan_:
```text
# for 64-bit RStudio 
> Sys.setenv(R_ARCH = '/x86_64')
```
```text
# for 32-bit RStudio
> Sys.setenv(R_ARCH = '/i386')
```
If you are unsure whether to use the 32-bit or 64-bit configuration, execute
the following in R: 
```text
> .Platform$r_arch
```
-->

#### Other R packages

As an R package, rstan depends on packages
[Rcpp](http://cran.r-project.org/web/packages/Rcpp/index.html) and
[inline](http://cran.r-project.org/web/packages/inline/index.html).
So before
installing rstan, these packages need to be installed as the following R code
shows. 
```text
install.packages('inline')
install.packages('Rcpp')
```

Mainly for Windows users, if Rcpp version is less than 0.10.3, it needs to be installed 
in a directory without space. So to avoid any issue that might come up if an old version
of Rcpp was installed before, just update to the latest version. 

#### C++ compiler

The same as Stan, RStan requires a C++ compiler that can be accessed by R. See
Stan's manual on how to install a C++ compiler on the platform of interest. In
short, a C++ compiler for Mac/Windows/Linux can be obtained using the following
information. 

  * *Mac:* Xcode from Apple, for Mac OS X 10.7 ("Lion") or later:  https://developer.apple.com/xcode/  <br/> Xcode's Command Line Tools option needs to be installed. If using an installer application, it should be an option in the install process. If installed via the App Store, it is available under the downloads tab in Xcode's preferences. <br /> An alternative distribution of the C++ compiler tools, available for OS X 10.6 ("Snow Leopard") or later, is available from https://github.com/kennethreitz/osx-gcc-installer/

  * *Windows:*  [How to install Rtools on Windows](https://github.com/stan-dev/rstan/wiki/Install-Rtools-for-Windows).

  * *Linux:* GCC or Clang. Generally it is easy to use a package management tool in your Linux distribution such as _apt_ on Debian (or Debian based) and _yum_ on Fedora (or Fedora based). For example, use `apt-get install build-essential` on Debian.

We can use the following R code to see if there is a C++ compiler that can be
used by R. 
```text
# using library inline to compile a C++ code on the fly
library(inline) 
library(Rcpp)
src <- ' 
  std::vector<std::string> s; 
  s.push_back("hello");
  s.push_back("world");
  return Rcpp::wrap(s);
'
hellofun <- cxxfunction(body = src, includes = '', plugin = 'Rcpp', verbose = FALSE)
cat(hellofun(), '\n') 
```

If you run the above lines in R and you have C++, you'll get `hello world` to
appear in your R console.

### How to Install RStan

#### Prerequisites

Make sure that you have satisfied the prerequisites for installing RStan (see above).  

#### Prepare
   
If there is not any version of rstan installed before, skip this step. 
Otherwise, call `set_cppo('fast')` first and then uninstall rstan (the following
code can be used.) 

```text
library(rstan)
set_cppo('fast')
detach("package:rstan", unload = TRUE)
remove.packages('rstan') 
```

#### Special Steps for Windows Users

This might not be necessary, but it's possible that your configuration has been tweaked by another program.  In which case, you can try one of the following two options.

*Option 1* If you are having trouble installing, you can try to do this from R:

```text
> Sys.getenv("HOME")
[1] "/Users/carp"
```

This will show you where your home directory is and in that directory you should find a subdirectory `.R` and a file in that subdirectory `.R/Makevars`.  If there is such a file, you want to make sure to (a) remove the `-g` option (just delete it), as it will cause the Windows compiler to blow out creating debug information you don't need, and (b) change the option `-O0` to `-O3` (that first character is the letter O).

*Option 2*
Replace the install instructions below with this
```text
Sys.setenv(R_MAKEVARS_USER = "foobar")
options(repos = c(getOption("repos"), rstan = "http://wiki.rstan-repo.googlecode.com/git/"))
install.packages('rstan', type = 'source')
Sys.unsetenv("R_MAKEVARS_USER")
```

Warning:  You may get a 403 error due to glitches on the googlecode side;  if that happens, just try again.  

This temporariliy redirects R to use a non-existent file `foobar` instead of the default `Makevars` in the `.R` directory.  This approach is kinder to other R programs that may have had you tweak the `Makevars` file in a different way.  When loading, make sure to set the C++ compiler options to the fast mode, as in
```text
library(rstan)
set_cppo("fast")
```


#### Special Steps for Xcode 5.0.1 + R 3.0.2 + Mac OS X 10.9 (Mavericks)

To use the latest tools

* Mac OS X version 10.9 (aka Mavericks), 
* Xcode toolset version 5.0.1 including the latest command-line tools for Mavericks (now a separate download from Xcode), and 
* R version 3.0.2 (installed in the usual way from the precompiled binary ```.pkg``` file), 

You need to create or edit the file

```text
~/.R/Makevars
```

so that its content is exactly

```text
CXX=g++ -arch x86_64 -ftemplate-depth-256 -stdlib=libstdc++
```

before proceeding.  Without the architecture and library link, the library will build but can't be linked to R. 

If you're having trouble finding `~/`, it's the directory returned by the R command `Sys.getenv("HOME")`.
The directory `.R` will not display in the finder because it starts with a dot, so you will need to type the path in directly into a text editor to open it.

One way you can achieve this is to execute this from within R:
```text
if (!file.exists("~/.R/Makevars")) {
  cat('CXX=g++ -arch x86_64 -ftemplate-depth-256 -stdlib=libstdc++\n
       CXXFLAGS="-mtune=native  -O3 -Wall -pedantic -Wconversion"\n', 
       file="~/.R/Makevars");
} else {
   file.show("~/.R/Makevars");
}
```
If the `Makevars` file already exists, its content will be displayed and you can decide whether to run the `cat` part of the above command and destroy the existing `Makevars` file.

The compiler `clang++` can be specified instead of ```g++``` in the ```CXX``` definition; it compiles much faster than `g++`


#### Install RStan

Currently, RStan is not on [CRAN](http://cran.r-project.org/). Installing this release requires 
setting up a special repository. 

<!--
Sys.setenv(R_MAKEVARS_USER='')
-->
```text
options(repos = c(getOption("repos"), rstan = "http://wiki.rstan-repo.googlecode.com/git/"))
install.packages('rstan', type = 'source')
```

Warning:  You may get a 403 error due to glitches on the googlecode side;  if that happens, just try again.  


After the new version of RStan is installed, please restart R. 

In addition, for some operating systems such as Windows, if both 32-bit and 64-bit of RStan 
needs to be installed (for example, on some Mac if both R 32-bit GUI (R.app) and 64-bit GUI (R64.app) are used), `--merge-multiarch` needs to be added to `install.packages`. If you are not sure you need both of them or if you are using RStudio, chances are this option is not needed and this part of instruction can be ignored. 
Information regarding 32-bit or 64-bit version of R for windows can be found at [R for Windows FAQ](http://cran.r-project.org/bin/windows/base/rw-FAQ.html#Should-I-run-32_002dbit-or-64_002dbit-R_003f)
and the idea there can be applied to Mac similarly. 

```text
install.packages('rstan', type = 'source', INSTALL_opts = "--merge-multiarch")
```

### How to Use RStan

#### Load rstan
The package names is rstan, so we need to use `library(rstan)` to load the package. 
```text
library(rstan) 
```

#### Set up optimization level for compiling C++ code

For a Stan model, RStan generates C++ code and compiles it. The optimization level
of how to compile the C++ code can be changed through function `set_cppo` in package rstan.
In general, we suggest using the `fast` mode as indicated by the following first example.  
And to make debug easier, mode `debug` can be used. More details can be found in the documentation.

```text
library(rstan)
set_cppo("fast")  # for best running speed
```

```text
library(rstan)
set_cppo('debug') # make debug easier
```

Once `set_cppo` is called, it will take effects until another call with different
optimization level.  So do not forget to set the optimization level back to `fast`, which
we suggest, after for example setting it to `debug`. 
 
#### Example 1: Eight Schools

This is an example in Section 5.5 of Gelman _et al_ (2003), which studied
coaching effects from eight schools. For simplicity, we call this example
"eight schools." 

```text
schools_code <- '
  data {
    int<lower=0> J; // number of schools 
    real y[J]; // estimated treatment effects
    real<lower=0> sigma[J]; // s.e. of effect estimates 
  }
  parameters {
    real mu; 
    real<lower=0> tau;
    real eta[J];
  }
  transformed parameters {
    real theta[J];
    for (j in 1:J)
      theta[j] <- mu + tau * eta[j];
  }
  model {
    eta ~ normal(0, 1);
    y ~ normal(theta, sigma);
  }
'

schools_dat <- list(J = 8, 
                    y = c(28,  8, -3,  7, -1,  1, 18, 12),
                    sigma = c(15, 10, 16, 11,  9, 11, 10, 18))

fit <- stan(model_code = schools_code, data = schools_dat, 
            iter = 1000, chains = 4)

```

In this model, we let `theta` be transformed parameters of `mu` and `eta`
instead of directly declaring `theta` as parameters. By parameterizing this
way, the sampler will run more efficiently.  

In RStan, we can also specify the Stan model using a file. For example, we can download
[8schools.stan](https://raw.github.com/wiki/stan-dev/rstan/8schools.stan)
file to our working directory and use the following usage of function `stan` instead. 
```text
fit1 <- stan(file = '8schools.stan', data = schools_dat, 
             iter = 1000, chains = 4)
```

Once a model is fitted, we can use the fitted result as an input to 
fit the model with other data or settings. This would save us time
of compiling the C++ code for the model. By specifying parameter
`fit` for function `stan`, we can fit the model again. For example,
if we want to sample more iterations, we can proceed as follows. 
```text
fit2 <- stan(fit = fit1, data = schools_dat, iter = 10000, chains = 4)
```

The object `fit2`, returned from function `stan` is an S4 object of class
`stanfit`. Methods such as `print` and `plot` are associated with the fitted
result so we can use the following code to check out the results in `fit2`. 
`print` provides a summary for the parameter of the model as well
as the log-posterior with name `lp__` (see the following example output).  
For more methods and details of class `stanfit`, see the help of class `stanfit`. 

In particular, we can use `extract` function on `stanfit` objects to 
obtain the samples. `extract` extracts samples from the stanfit
object as a list of arrays for parameters of interest, or just an array. 
In addition, S3 functions `as.array` and `as.matrix` are defined 
for `stanfit` object (using `help("as.array.stanfit")` to check
out the help document in R). 

```text
print(fit2)
plot(fit2)

la <- extract(fit2, permuted = TRUE) # return a list of arrays 
mu <- la$mu 

### return an array of three dimensions: iterations, chains, parameters 
a <- extract(fit2, permuted = FALSE) 

### use S3 functions as.array (or as.matrix) on stanfit objects
a2 <- as.array(fit2)
m <- as.matrix(fit2)
```

```text
> print(fit, digits = 1)
Inference for Stan model: schools_code.
4 chains, each with iter=1000; warmup=500; thin=1; 
post-warmup draws per chain=500, total post-warmup draws=2000.

         mean se_mean  sd  2.5%  25%  50%  75% 97.5% n_eff Rhat
mu        7.9     0.2 4.9  -2.1  4.5  7.9 11.0  17.8   422    1
tau       6.3     0.3 5.0   0.2  2.5  5.2  8.9  18.7   214    1
eta[1]    0.4     0.0 0.9  -1.5 -0.2  0.4  1.0   2.1   928    1
eta[2]    0.0     0.0 0.9  -1.8 -0.6  0.0  0.5   1.8  1640    1
eta[3]   -0.2     0.0 1.0  -2.1 -0.8 -0.2  0.4   1.8  1243    1
eta[4]    0.0     0.0 0.9  -1.7 -0.6  0.0  0.6   1.7  1421    1
eta[5]   -0.3     0.0 0.9  -2.0 -1.0 -0.4  0.3   1.5   883    1
eta[6]   -0.2     0.0 0.9  -2.0 -0.8 -0.2  0.4   1.6   926    1
eta[7]    0.4     0.0 0.9  -1.4 -0.2  0.4  0.9   2.1   969    1
eta[8]    0.1     0.0 1.0  -1.8 -0.6  0.1  0.7   2.0  1365    1
theta[1] 11.4     0.3 8.1  -1.4  5.9 10.3 15.2  30.6   574    1
theta[2]  7.7     0.2 6.1  -3.7  3.9  7.8 11.4  19.5   762    1
theta[3]  5.8     0.3 7.9 -12.1  1.8  6.5 10.5  19.9   715    1
theta[4]  8.0     0.2 6.5  -5.4  3.9  8.1 12.3  20.2   977    1
theta[5]  5.0     0.3 6.7 -10.3  1.3  5.7  9.5  16.5   667    1
theta[6]  6.0     0.2 6.6  -8.4  2.0  6.2 10.2  18.6   976    1
theta[7] 10.8     0.3 6.8  -1.1  6.2 10.2 14.9  26.0   596    1
theta[8]  8.6     0.3 7.9  -6.1  4.0  8.1 12.6  27.7   629    1
lp__     -5.0     0.1 2.6 -10.7 -6.6 -4.8 -3.1  -0.5   367    1

Samples were drawn using NUTS2 at Fri Apr 12 22:09:54 2013.
For each parameter, n_eff is a crude measure of effective sample size,
and Rhat is the potential scale reduction factor on split chains (at 
convergence, Rhat=1).
```


In addition, as in BUGS (or JAGS), Stan (different from RStan here) needs all
the data to be in an R dump file. In the case we have this file, rstan provides
function `read_rdump` to read all the data into an R list.  For example, we
have a file named _8schools.rdump_ that contains the following text in our
working directory. 

```text
J <- 8
y <- c(28,  8, -3,  7, -1,  1, 18, 12)
sigma_y <- c(15, 10, 16, 11,  9, 11, 10, 18)
```


Then we can read the data from "8schools.rdump" as follows. 
```text
schools_dat <- read_rdump('8schools.rdump')
```

The R dump file actually can be sourced using function `source` in R into the global environment. In this case, we can specify the data for function `stan` using
object names. That is, 
```text
source('8schools.rdump') 
fit <- stan(file = '8schools.stan', data = c("J", "y", "sigma_y"), 
            iter = 1000, chains = 4) 
```
 

#### Example 2: Rats

The Rats example is also a popular example. For example, we can find the
[OpenBUGS](http://www.openbugs.net) version from
[here](http://www.openbugs.net/Examples/Rats.html), which originally is from
Gelfand _et al_ (1990). 
The data are about the growth of 30 rats weekly for five weeks. 
In the following table, we list the data, in which we use `x` to denote the dates
the data were collected. We can try this example using the linked data 
[rats.txt](https://raw.github.com/wiki/stan-dev/rstan/rats.txt)
and model code [rats.stan](https://raw.github.com/stan-dev/stan/develop/src/models/bugs_examples/vol1/rats/rats.stan).

Rat  | x=8 | x=15|x=22 | x=29|x=36 |     | Rat | x=8 | x=15|x=22 |x=29 |x=36 
-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----
  1  | 151 | 199 | 246 | 283 | 320 |     | 16  | 160 | 207 | 248 | 288 | 324 
  2  | 145 | 199 | 249 | 293 | 354 |     | 17  | 142 | 187 | 234 | 280 | 316 
  3  | 147 | 214 | 263 | 312 | 328 |     | 18  | 156 | 203 | 243 | 283 | 317 
  4  | 155 | 200 | 237 | 272 | 297 |     | 19  | 157 | 212 | 259 | 307 | 336 
  5  | 135 | 188 | 230 | 280 | 323 |     | 20  | 152 | 203 | 246 | 286 | 321 
  6  | 159 | 210 | 252 | 298 | 331 |     | 21  | 154 | 205 | 253 | 298 | 334 
  7  | 141 | 189 | 231 | 275 | 305 |     | 22  | 139 | 190 | 225 | 267 | 302 
  8  | 159 | 201 | 248 | 297 | 338 |     | 23  | 146 | 191 | 229 | 272 | 302 
  9  | 177 | 236 | 285 | 350 | 376 |     | 24  | 157 | 211 | 250 | 285 | 323 
 10  | 134 | 182 | 220 | 260 | 296 |     | 25  | 132 | 185 | 237 | 286 | 331 
 11  | 160 | 208 | 261 | 313 | 352 |     | 26  | 160 | 207 | 257 | 303 | 345 
 12  | 143 | 188 | 220 | 273 | 314 |     | 27  | 169 | 216 | 261 | 295 | 333 
 13  | 154 | 200 | 244 | 289 | 325 |     | 28  | 157 | 205 | 248 | 289 | 316 
 14  | 171 | 221 | 270 | 326 | 358 |     | 29  | 137 | 180 | 219 | 258 | 291 
 15  | 163 | 216 | 242 | 281 | 312 |     | 30  | 153 | 200 | 244 | 286 | 324 


```text
library(rstan)  
y <- read.table('rats.txt', header = TRUE)
x <- c(8, 15, 22, 29, 36)
rats_dat <- list(N = nrow(y), T = ncol(y), 
                 x = x, y = y, xbar = mean(x))
rats_fit <- stan(file = 'rats.stan', data = rats_dat, verbose = FALSE)
```

#### Sample multiple chains in parallel

[*Warning: The ```parallel``` library is only able to use a single core on Windows, and thus does not provide any parallelization opportunity.  Other parallel libs may be used.*]

To facilitate running multiple chains in parallel, RStan provides function `sflist2stanfit` to consolidate a list of `stanfit` objects for the same model to one `stanfit` object.  But it is the responsibility of users to run multiple chains on a local computer or on a cluster (RStan itself does not implement running multiple chains in parallel: in function `stan`, multiple chains are run sequentially). An example of using function `mclapply` using package parallel is provided in the example section of the document of `sflist2stanfit`. 

```text
library(parallel)
library(rstan)
example(sflist2stanfit)
```

For example, to run four chains for the model in file `foo.stan` in parallel on two cores, use:

```text
foo_data <- ...;
rng_seed <- ...;
foo <- stan("foo.stan", data=foo_data, chains = 0)
sflist <- 
  mclapply(1:4, mc.cores = 2, 
           function(i) stan(fit=foo, data=foo_data, seed = rng_seed, 
                            chains = 1, chain_id = i, refresh = -1))
```

The `1:4` indicates how many chains to run, and the `mc.cores` indicates how many cores to use;  as in this example, these don't have to match.  It's important that you use different values for chain ID and that you use `chains=1` in each call.  

If you already have a fit object (here `foo`) for `foo.stan`, you can specify `fit=foo` as an argument to `stan()` to avoid the overhead of compiling the model again for each chain. By specifying `chains=0` originally, the model compiles but does not draw any samples.

To collect the results back into a single Stan fit object for inference, use:

```
fit <- sflist2stanfit(sflist)
```

### More Help

More details about RStan can be found in the documentation including the vignette of package rstan. 
For example, using `help(stan)` and `help("stanfit-class")` to check out the help for function `stan` 
and S4 class `stanfit`.  
And see Stan's manual for details about Stan and Stan modeling language.

In addition, the [Stan User's Mailing list](https://groups.google.com/forum/?fromgroups#!forum/stan-users)
can be used to discuss the use of Stan, post examples or ask questions about (R)Stan. When help is needed,
it is important to provide enough information such as the following:
  * model code in Stan modeling language 
  * data 
  * necessary R code 
  * dump of error message using `verbose=TRUE` for calling function `stan` 
  * version of the C++ compiler, for example, using `g++ -v` to obtain this if `gcc` is used
  * information about R by using function `sessionInfo` in R 

### References
  
  * Gelman, A., Carlin, J. B., Stern, H. S., and Rubin, D. B. (2003). _Bayesian Data Analysis_, CRC Press, London, 2nd Edition. 
  * The Stan Development Team (2013).  [Stan Modeling Language User's Guide and Reference Manual](https://github.com/stan-dev/stan/releases/download/v2.3.0/stan-reference-2.3.0.pdf).  
  * Gelfand, A. E., Hills S. E., Racine-Poon, A., and Smith A. F. M. (1990). "Illustration of Bayesian Inference in Normal Data Models Using Gibbs Sampling", Journal of the American Statistical Association, 85, 972-985. 
  * [Stan](http://mc-stan.org)
  * [R](http://www.r-project.org)
  * [BUGS](http://www.mrc-bsu.cam.ac.uk/bugs/)
  * [OpenBUGS](http://www.openbugs.net/w/FrontPage)
  * [JAGS](http://mcmc-jags.sourceforge.net/)
  * [Rcpp](http://cran.r-project.org/web/packages/Rcpp/index.html)
