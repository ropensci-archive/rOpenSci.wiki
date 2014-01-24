# Workflow for rOpenSci Code Development

## Joining a particular project
Each project corresponds to a unique R package, and appears as a separate repository on github.  There are two ways to join a specific project.  See [ropensci's github page](https://github.com/ropensci) for a list of all current projects.  
###  With admin privileges

1. Clone to your machine
1. Add/edit code/add man pages if required (See "Formatting/style/man pages")
1. Commit changes (early and often with short but meaningful commit messages)
1. Push changes
1. Look at repo on GitHub site, and it should show your recent changes OR do an immediate pull right after a push. 

### Without admin privileges

1. Fork repo (click Fork button)
1. Once forked to your GitHub account you can copy/clone it to your machine
1. Add/edit code/add man pages if required (See "Formatting/style/man pages")
1. Commit changes (early and often with short but meaningful commit messages)
1. Push changes to your fork
1. After a significant update (say a fully working function), submit pull request to the original repo (you can add comments to your pull request if you want)
1. Someone with admin privileges will either approve or reject (or approve parts of) your pull request
1. Changes will be represented in the original repo



## Formatting/style/man pages

* Use the formatting and style we use on our rOpenSci pkgs (indentation, etc., following Hadley Wickham’s style guide [here](https://github.com/hadley/devtools/wiki/Style)), and put documentation above the function, where each line starts with `#’`
* When a function is complete enough to add documentation pages (aka, man pages) use the pkg roxygen2 to create man documents, as follows (this will create man pages in the /man directory within your repo folder on your machine using those comments you created on the top of each function file}):

```r
install.packages("devtools")
require(devtools)
document("/path/to/repo/on/your/machine") 
```

* When starting a package/repo, write functions from the start with roxygen documentation style.  This will make code development much easier in the short and long run. Here is an example

```r
#' This function does something.
#' @import PACKAGES THIS FXN DEPENDS ON
#' @param value Value to be squared.
#' @return Squared value.
#' @export
#' @examples 
#' myfunc(2)
#' 
myfunc <- function(value){
  value^2
}
```

#### A few notes
 * Internal functions (not called by users of the packages) should omit the export command.  Instead, add `@keywords internal`
 * Examples requiring internet connectivity should be wrapped in \dontrun{ }, to ensure that the package can compile and install on unconnected platforms.  
 * This is a minimal example of documenting during the development phase.  See Hadley's roxygen documentation for instructions on writing out full documentation for [functions](http://adv-r.had.co.nz/Documenting-functions.html) and [packages](http://adv-r.had.co.nz/Documenting-packages.html).  

## Using devtools
Install the devtools package, `install.packages("devtools")` to have access to some very useful development functions.  
* Generate documentation files from the inline roxygen documentation using 
```r
document("/path/to/package/source")
```
* Run standard checks on the R package, including testing the code listed in the @examples documentation, with the check function.  (This will also generate the documentation above.  

```r
check("/path/to/package/source")
```

Load all available functions (internal and external) without having to source individual R files using `load_all`, install a packages with `install` and submit a finished or updated package to CRAN with `release`.  More information about the `devtools` package & on good development practices is available in [its wiki](https://github.com/hadley/devtools/wiki).  

## Notes on collaborative code development:

* When you have admin privileges, sometimes you may push commits up and someone else has already pushed new commits up to the same repo that are newer than the version of the repo you started editing. To avoid this, make sure to sync  your local version on your machine (by pulling for example) prior to pushing your own commits.
* GitHub help on pull requests: http://help.github.com/send-pull-requests/
* If command line or native git app seems cumbersome, KR highly recommends [GitBoxApp](http://gitboxapp.com/) (totally worth the price just for the keyboard shortcuts alone).  Similar to gitbox, there is the GitHub application for OSX (see [here](http://mac.github.com/)).
* Communication:
    * For package specific topics, use the __Issues__ interface for the specific package in question
    * To get an RSS feed of commits to rOpenSci packages, subscribe to the RSS feed for commits (click on the RSS button that says “News Feed” in [this screenshot](http://f.cl.ly/items/3D3e1F1T21231a1o1t1w/Screen%20Shot%202012-02-06%20at%208.01.41%20AM.png))

## Naming rOpenSci Packages
Although we have been inconsistent in the past, name rOpenSci packages 

* in a consistent manner
* in all lowercase letters
* make sure that the name isn't already taken 
    * Look [here](http://cran.r-project.org/web/packages/available_packages_by_name.html)
    * Also, when you run check on your package, the process will ping CRAN to make sure there isn't pkg name conflict
* github repository name should match the package name. Note that valid package names cannot have hyphens. 
* make sure that the name you choose does not make the entity that provides the data upset - e.g., they may not want you to use their name as part of the package name (e.g., Acme may not want you to name R package `acme`)


## Package and function layout

```
|
|_pkgname_
          |
          |_data
          |_inst
          |_man
          |_man-roxygen
            |_man.r # template for roxygen documentation
          |_R
            |_fxn.r
          |_tests
            |_testthat
            |_test-all.r
          |_vignettes
            |_vignette.Rmd
```

All packages must meet the standard R package layout with a valid DESCRIPTION file and R functions in R/, etc, as specified by the ["Writing Extensions" Manual](http://cran.r-project.org/doc/manuals/R-exts.html).  In addition to these guidelines, we follow a few optional conventions and styles:

* **One-file/one function rule** Any user-level function (functions exported to the NAMESPACE) should appear in its own file in `R/` directory and the filename should match the function name.  
* Functions designed for internal use of a single user-level function should appear in the same file below the exported function.  
* functions should be named in all lower-case, separated by underscores, following the Style Guide recommendations linked above.  
* All functions (or at least generic-named functions) should be prefixed with a two-letter abbreviation indicating the package name to prevent namespace collisions.  

#### Examples and tutorials
* `inst/doc` should be used for formal documentation (manuscripts, etc.), except for vignettes.  All of these should be written in `.Rmd` format.  
* `inst/examples` should be used for standalone demos used with the `demo()` function, in typically in `Rmd` format as well. Of course, examples should be included with most functions in the file with that function.
* `vignettes/` directory should include vignettes written in `.Rmd` format.

#### Testing

* The `tests/` directory in the root of your package should include a `test-all.R` file, and a directory 'testthat' with actual `test-fxn_name.R` files. The `test-all.R` file should include 

```coffee
library(testthat)
test_package("taxize") # replace with name of your package
```

See Hadley's [Advanced R book section on testing](http://adv-r.had.co.nz/Testing.html) for more information.


## Error handling

Try to give informative error messages. fill in more info here...