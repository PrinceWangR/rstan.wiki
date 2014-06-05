This page describes the installation procedure for RStan on Mac OS X.  

<a name="step1"></a>
### Step 1.  Install or Upgrade R

If you already have R installed to your liking, proceed to [Step 2, Install C++ Toolchain](#step2).

<a name="step1_1"></a>
#### Step 1.1:  Check if R is already installed<a name="step1_1"></a>

* Type __command + space__ to open Spotlight.
* In the upper right of your screen, where Spotlight opens, enter __r__ into the search box.
* If R does not pop up under "Applications" heading, you do not have R installed, and you should proceed to [Step 1.3, Install R](#step3).
* If R does pop up, click on **R** under "Applications" heading to open the R GUI and proceed to [Step 1.2, Upgrade R](#step1_2).

<a name="step1_2"></a>
#### Step 1.2:  Upgrade R

* Under the R menu item, click on **Check for R Updates**.
* If the response after the prompt is "Your version of R is up to date", proceed to [Step 2, Install C++ Toolchain](#step2).
* These are very primitive instructions that require you to re-install all of your applications;  suggestions for better approaches would be greatly appreciated (send to stan-dev@mc-stan.org):
    * To uninstall R, follow the official instructions, [Uninstalling R under OS X](http://cran.r-project.org/doc/manuals/R-admin.html#Uninstalling-under-OS-X)
    * Proceed to [Step 1.3, Install R](#step3). 

<a name="step1_3"></a>
#### Step 1.3:  Install R

The rather terse official instructions on [Installing R under OS X](http://cran.r-project.org/doc/manuals/R-admin.html#Installing-R-under-OS-X).  This is an expanded version.

* Go to the official [Download R page](http://cran.r-project.org/mirrors.html).

* Choose a mirror and click on it; you can go straight to the [0-cloud CRAN mirror](http://cran.rstudio.com), which is maintained by the RStudio project.

* Click on the link under the bullet item **Download R for (Mac) OS X**.

* Click on the link **R-3.<i>minor.patch</i>.pkg (latest version)** (for some value of <i>minor.patch</i>) to download the latest R package binary.

* Navigate to the package download in the finder (available through the download link at the upper right of Safari), and click on the .pkg file.

* Follow the instructions;  all defaults are OK for RStan, but you probably want the GUI to make your life easier in the future for things like checking for updates.

* Proceed to [Step 2, Install C++ Toolchain](#step2).

<a name="step1_4"></a>
#### Step 1.4 (Optional) Install RStudio

RStudio is an interactive development environment (IDE) for R. 

* Visit the [RStudio Home Page](http://www.rstudio.com) 
* Navigate to the download page by clicking on the **Download Now** button.
* Click on **Download RStudio Desktop**.
* Click on the **64-bit Mac OS install link** under the Recommended for Your System header to download the .dmg installer.
* Double click on the downloaded RStudio .dmg file and follow the installation instructions.


&nbsp;

<a name="step2"></a>
### Step 2.  Install C++ Toolchain

If you already have a C++ compiler and GNU-compatible version make installed that you are happy with, proceed to [Step 3, Install RStan](#step3). 

The simplest way to install a complete C++ toolchain for Mac OS is to use an official Xcode release from Apple. 

<a name="step2_1"></a>
#### Step 2.1  Determine which version of OS X you are running

* Click on <i>Apple logo</i> in upper left of your monitor.
* Scroll down and click on the first menu item, __About this Mac__.
* Read version number.

<a name="step2_2"></a>
#### Step 2.2.  Determine if you already have Xcode installed

* Type __command + space__ to open Spotlight.
* In the upper right of your screen, where Spotlight opens, enter __xcode__ into the search box.
* If Xcode does not pop up under "Applications" heading, you do not have Xcode installed.
    * Proceed to [Step 2.3, Install Xcode](#step2_3).
* If Xcode does pop up under "Applications", make sure you have the latest version.
    * Click __command + space__ to open Spotlight.
    * Enter enter __app store__ into search box for Spotlight in upper right of your screen.
    * Click on __App Store__ under Applications to open.
    * In App Store, click on __Updates__ menu item (below blue downarrow).
    * If Xcode has an update, click to install.
* Proceed to [Step 3, Install RStan](#step3).

<a name="step2_3"></a>
#### Step 2.3.  Install Xcode

##### For OS X 10.9 "Mavericks" or OS X 10.8 "Mountain Lion"

* Go to [Apple Xcode Page](https://developer.apple.com/xcode/).

* Click on button __View in Mac App Store__.  This will open the "Mac App Store Preview" page in your browser and also the Xcode page in iTunes. 

* From the Xcode page in iTunes, click the install button, which should be labeled __Free__.

* Click through the installer;  using all default options is fine for Stan.

* Proceed to [Step 3, Install RStan](#step3).

##### For OS X 10.7 "Lion" or Mac OS X 10.6 "Snow Leopard"

This is a much more involved process which requires you to register as an Apple Developer, find the appropriate version of Xcode, install it, and then open it to manually install the Command-Line Tools.

* If you are not registered as a developer, click on [Register as an Apple Developer](https://developer.apple.com/register/index.action) and follow the instructions to register;  you will need an Apple ID.

* Go to the [Apple Xcode Page](https://developer.apple.com/xcode/).

* Scroll down to the link after "past versions", and click on __View Downloads__.

* If you are not logged in to the Developer site with your Apple ID, do so.

* Select the latest Xcode 4.<i>minor</i> version available and install it.

* Install command-line tools, which you will need to run RStan
    * Open Xcode (see Step 2.2 above).
    * Select menu item **Xcode**, option **Preferences**.
    * Click on **Downloads** tab on top.
    * Click on *Install* button next to Command Line Tools.

* Proceed to [Step 3, Install RStan](#step3)

&nbsp;

<a name="step3"></a>
### Step 3.  Install RStan

* Open R (either the R GUI, in the terminal using command R, or by opening the RStudio application).

* Set the number of processes to use for the build to the number of cores on your machine you want to devote to the build.  For example, to use 4 processes, execute the following in R.

```
Sys.setenv(MAKEFLAGS = "-j4") 
```

* Run the following install script, which will ask you to select a CRAN mirror.  

```
install_rstan <- function() {
  on.exit(Sys.unsetenv("R_MAKEVARS_USER"))
  on.exit(Sys.unsetenv("R_MAKEVARS_SITE"), add = TRUE)

  try(remove.packages("rstan"), silent = TRUE)
  Sys.setenv(R_MAKEVARS_USER = "foobar")
  Sys.setenv(R_MAKEVARS_SITE = "foobar")
  options(repos = c(getOption("repos"), 
          rstan = "http://wiki.rstan-repo.googlecode.com/git/"))
  install.packages(c("inline", "Rcpp"), type = "source")
  install.packages("rstan", type = 'source')
  library(rstan)
  set_cppo("fast")
  if (any(grepl("^darwin", R.version$os, ignore.case = TRUE))) {
    cat('CC=clang', 'CXX=clang++ -stdlib=libstdc++', 
        file = "~/.R/Makevars", sep = "\n", append = TRUE)
  }
  return(invisible(NULL))
}
install_rstan()
```