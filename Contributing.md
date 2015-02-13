First of all, thanks for contributing!

Some packages have `CONTRIBUTING.md` files, which will show up when you open an issue or submit a pull request. Look for these. If they don't exist, then follow the general suggestions below:

## Pull requests

Requirements for making a pull request:

* Some knowledge of [git]()
* Some knowledge of [GitHub]()

Read more about pull requests on GitHub at [https://help.github.com/articles/using-pull-requests/](https://help.github.com/articles/using-pull-requests/)

Then: 

* Fork the repo to your GitHub account
* Clone the version on your account down to your machine from your account, e.g,. `git clone git@github.com:ropensci/<package name>.git`
* Make sure to track progress upstream (i.e., on our version of the package at `ropensci/<package name>`) by doing `git remote add upstream git@github.com:ropensci/<package name>.git`. Each time you go to make changes on your machine, be sure to pull changes in from upstream (aka the ropensci version) by doing either `git fetch upstream` then merge later or `git pull upstream` to fetch and merge in one step
* Make your changes (we prefer if you make changes on a new branch)
* Ideally included in your contributions:
    * Well documented code in roxygen docs
    * If you add new functions or change functionality, add one or more tests.
    * Make sure the package passes `R CMD CHECK` on your machine without errors/warnings
* Push up to your account
* Submit a pull request to home base at `ropensci/<package name>`
* Once you submit your pull request, one of the rOpenSci leadership team will review the pull request, and either merge it right away, or ask for clarification and/or additional changes. If additional changes, you can commit those on top of the pull request you made to modify it. As part of the review we'll be looking to see if continuous integration tests pass, for especially Travis-CI, and we'll look at Appveyor builds as well for Windows. 

## Documentation contributions

Documentation contributions are surely much needed in every project as each could surely use better instructions. If you are editing any files in the repo, follow the above instructions for pull requests to add contributions. However, if you are editing the wiki, then you can just edit the wiki and no need to do git, pull requests, etc. 
