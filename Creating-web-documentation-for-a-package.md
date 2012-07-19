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