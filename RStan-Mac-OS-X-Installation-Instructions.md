This page describes the installation procedure for RStan on Mac OS X.  

### Step 1.  Install R

### Step 2.  Install C++ Toolchain

The simplest way to install a complete C++ toolchain for Mac OS is to use an official Xcode release from Apple. 

#### Step 2.1  Determine which version of OS X you are running

* click on <i>Apple logo</i> in upper left of your monitor
* scroll down and click on the first menu item, __About this Mac__
* read version number

#### Step 2.2.  Determine if you already have Xcode installed

* Type __command + space__ to open Spotlight;
* In the upper right of your screen, where Spotlight opens, enter __xcode__ into the search box;
* If Xcode does not pop up under "Applications" heading, you do not have Xcode installed
    * Proceed to Step 2.3, Installing Xcode
* If Xcode does pop up under "Applications", make sure you have the latest version
    * click __command + space__ to open Spotlight
    * enter enter __app store__ into search box for Spotlight in upper right of your screen
    * click on __App Store__ under Applications to open
    * in App Store, click on __Updates__ menu item (below blue downarrow)
    * if Xcode has an update, click to install
* Proceed to Step 3, Installing RStan

#### Step 2.3.  Install Xcode

##### For OS X 10.9 "Mavericks" or OS X 10.8 "Mountain Lion"

* Go to [Apple Xcode Page](https://developer.apple.com/xcode/)

* Click on button __View in Mac App Store__.  This will open the "Mac App Store Preview" page in your browser and also the Xcode page in iTunes. 

* From the Xcode page in iTunes, click the install button, which should be labeled __Free__

* Click through the installer;  using all default options is fine for Stan

* Proceed to Step 3, Installing RStan

##### Else if you are running OS X 10.7 "Lion" or Mac OS X 10.6 "Snow Leopard"

* Go to [Apple Xcode Page](https://developer.apple.com/xcode/)
If you have a recent version of 

### Step 3.  Install RStan

* Set the number of processes to use for the build to the number of cores on your machine you want to devote to the build, e.g.,

```
Sys.setenv(MAKEFLAGS = "-j4") 
```

* Run Install Script

Open R (in terminal, GUI, or RStudio) and run the following script

```
install_rstan <- function() {
  on.exit(Sys.unsetenv("R_MAKEVARS_USER"))
  on.exit(Sys.unsetenv("R_MAKEVARS_SITE"), add = TRUE)

  try(remove.packages("rstan"), silent = TRUE)
  Sys.setenv(R_MAKEVARS_USER = "foobar")
  Sys.setenv(R_MAKEVARS_SITE = "foobar")
  options(repos = c(getOption("repos"), 
          rstan = "http://wiki.rstan-repo.googlecode.com/git/"))
  install.packages(c("inline", "Rcpp"))
  install.packages("rstan", type = 'source')
  library(rstan)
  set_cppo("fast")
  if (any(grepl("^darwin", R.version$os, ignore.case = TRUE))) {
    system("echo 'CC=clang' >> ~/.R/Makevars")
    system("echo 'CXX=clang++' >> ~/.R/Makevars")
  }
  return(invisible(NULL))
}
install_rstan()
```