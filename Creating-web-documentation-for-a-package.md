## Creating html documentation for a package

Although documentation for any package will be available from the R console, we should also strive to provide web based documetation linked from any package's page on ropensci.org. Here's how to do it:

1. Assuming you have all `ropensci` projects in a single folder, create another one under it called *Documentation*. 
2. Next, create a sub-folder under documentation called `packagename_documentation`.
3. Load up the R package (install it first), then run the following to generate html documentation:

```r
library(package)
library(staticdocs)
build_package('package', 'path/to/package_documentation')
```

4. Once documentation is created, go back to the root documentation folder (e.g. `~/Github/ropensci/documentation`)
5. Clone the git repo for this package


```
git://github.com/ropensci/package.git
cd package
git branch gh-pages
git checkout gh-pages
git push --all git@github.com:ropensci/package.git
 rm -rf *
cp -r ../package_documentation/* .
 git add *
 git commit -m "adding documentation"   
 git push git@github.com:ropensci/package.git
```

This should push the documentation as web pages. Now visiting [ropensci.github.com/package/](https://ropensci.github.com/package/) should link to web based documentation. You should link this in the functions section of a package page. e.g. [RMendeley page on ropensci.org](http://ropensci.org/packages/rmendeley.html#functions)



## Alternative route, including protocol for doing new ropensci landing pages [like this](http://ropensci.github.com/rAltmetric/)

1. Remove `dontrun` text in all functions to be able to run staticdocs

### The function nodontrun removes the `dontrun` text. Don't worry about the warnings.

```r
nodontrun <- function(path) {
    sdpath <- paste(path, "_sd", sep = "")
    system(paste("cp -R ", path, " ", sdpath, sep = ""))
    setwd(paste(sdpath, "/R", sep = ""))
    files <- dir(paste(sdpath, "/R", sep = ""))
    foo <- function(y) {
        dat <- readLines(y)
        dat[grep("dontrun", dat)] <- "#' @examples"
        dat[grep("#' }", dat)][[1]] <- "#' "
        write(dat, y)
    }
    l_ply(files, foo)
}
```

### Remove `dontrun` text, then run roxygenize to recreate `.Rd` files. `nodontrun` replaces the .r files with new ones without the dontrun\{} text so that staticdocs will work

```r
library(plyr); library(roxygen2)
nodontrun("/pathto/mypackage") # will create a new folder with dontrun removed
roxygenize("/pathto/mypackage_sd")
```

2. Build staticsdocs html pages

### staticdocs and parser packages are easy to get, but highlight has been orphaned. Get it at R-Forge [here](http://r-forge.r-project.org/scm/?group_id=384)

```r
library(staticdocs)
library(parser)
library(highlight)
build_package(package="/pathto/mypackage_sd", base_path="/pathto/mypackage_sd/staticdocs", 
    examples=T)
```

3. In your main package folder (e.g., "/pathto/mypackage"), make and switch to `gh-pages` branch.

4. Download template landing page for the `gh-pages` page from github
`https://github.com/ropensci/taxize_/archive/gh-pages.zip`

5. Edit [the main index.html](https://github.com/ropensci/taxize_/blob/gh-pages/index.html) page for the landing page for your staticdocs page, by adding examples, etc. You can make the examples in a .Rmd file [like this one](https://github.com/SChamberlain/work/blob/master/taxize_staticdocs.Rmd), then convert to html. You can then add these examples into replace the ones in the index.html file.

6. Include the staticdocs folder from "/pathto/mypackage_sd" in your main package folder on the `gh-pages` branch, and change folder name to `help`. Edit the index.html file in the help file at will. 

7. Push `gh-pages` branch to github.