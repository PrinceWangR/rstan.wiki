# Andrew / Bob proposal 
https://groups.google.com/d/msg/stan-dev/k6f1OyhcaOQ/5lax1C9YXkQJ

## Objects
* foo.stan [Stan program:  a text file]
* foo.so [compiled model:  a dynamic shared object that exists in the R workspace]
* foo.rda [compiled model:  stored as a file in the working directory for R, or maybe in a library directory of compiled Stan models]
* foo.instantiated [instantiated model:  I assume this is a dynamic shared object too, it is created by putting the data into the compiled model]
* foo.adapt [adaptation information for 1 chain:  a stan object of some sort]
* foo.fit.single [fitted model for 1 chains:  a stan object]
* foo.fit.multiple [fitted model for multiple chains:  a stan object that includes the simulations, R-hat, and n_eff, and the scramble code]
* foo.fit.mle [fitted point estimate with cov matrix, conf intervals, possibly simulations] 

## Main low-level functions
* `foo.so <- stan_compile(“foo.stan”, boost_lib, eigen_lib, verbosity)`
* `foo.instantiated <- stan_instantiate(foo.so, data, verbosity)`
* `foo.adapt <- stan_adapt(foo.instantiated, algorithm(sub_arguments), init, seed, chain_id, n_warmup, verbosity)`
* `foo.fit.single <- stan_simulate(foo.instantiated, foo.adapt, algorithm(sub_arguments), parameters_to_save, init, seed, chain_id, n_iter, verbosity)`
* `foo.fit.multiple <- stan_combine(list(foo.fit.single.1,foo.fit.single.2,…), seed, verbosity)`

## Other low-level functions
* `point.estimate <- stan_optimize(foo.instantiated, algorithm(sub_arguments), init, seed, verbosity)`
* `parameters_new <- stan_transform(foo.instantiated, parameters)` to transform forward and back
* `log.prob <- stan_logprob(foo.instantiated, parameters, format)`
* `gradient <- stan_gradient(foo.instantiated, parameters, format)`
* `hessian <- stan_hessian(foo.instantiated, parameters, format)`
In the above 3 functions, the `format` argument tells whether these are on the original or transformed scale, also they could be supplied as a list of named parameters or as a vector with all of them strung together.

## The make function:
`stan_make (“foo.stan”, data, file_save)`
This creates (if necessary) the compiled model foo.so in the R workspace, and, if `file_save = TRUE`, also saves it as foo.rda.  If data are supplied, this function call also creates (if necessary) the instantiated model and saves it as foo.instantiated in the R workspace.  This function can also have a bunch of optional arguments telling it what directory to use and what names to call the R object and the files.

## Workhorse user-facing functions:
* `foo.fit.multiple <- stan(“foo.stan”, algorithm(sub_arguments), parallelism, parameters_to_save, init, seed, n_iter, n_warmup, thin, n_chains, verbosity)`
* `foo.fit.mle <- stan(“foo.stan”, algorithm(sub_arguments), parameters_to_save, init, seed, verbosity)`

## Extractor functions
* `sims <- stan_sims(foo.fit.multiple)`
* `diagnostics <- stan_diagnostics(foo.fit.multiple)`
* `estimates <- stan_estimate(foo.fit.mle)`
* `stderrs <- stan_se(foo.fit.mle)`
* `sims <- stan_sims(foo.fit.mle, algorithm(sub_arguments))`, here the algorithm could be normal approx, stabilized importance sampling, or wedge sampling

# Ben's counter-proposal
The basic idea here is to use reference classes
http://stat.ethz.ch/R-manual/R-devel/library/methods/html/refClass.html
so that the calling is as similar as possible to PyStan
https://pystan.readthedocs.org/en/latest/
with the inevitable exception that R uses a `$` where Python and every other language uses a `.`

## Objects
Just `foo`, which can be constructed via something like `stan_make()` or `stan()` in Andrew / Bob's proposal

## Fields
* dso [cxxdso]
* options [list]
* model_name [character]
* model_code [character]
* model_cpp [list]
* model_pars [character]
* par_dims [list]
* sims [list]
* inits [list]
* date [character]
* data [list]

## Main low-level methods
* `foo$initialize(file, model_code)`
* `foo$compile()`
* `foo$set_data(list)`
* `foo$adapt(warmup)`
* `foo$sample(iterations)`
* `foo$set_option(silent = TRUE, write_csv = FALSE)` or whatever

## Other low-level methods
* `foo$maximize()` more descriptive than `optimize()`
* `foo$logprob(theta)` by default `theta` would be the mode if `foo$maximize()` has been called
* `foo$gradient(theta)`
* `foo$hessian(theta)`

## Extractor methods
* `foo$get_sims(unbounded = FALSE)`
* `foo$get_diagnostics()`
* `foo$get_point_estimates(unbounded = FALSE)`
* `foo$get_se(unbounded = FALSE)`
* `foo$get_sims(unbounded = FALSE)`
