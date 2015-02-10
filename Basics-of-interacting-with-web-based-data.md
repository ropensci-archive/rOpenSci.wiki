## Foundational packages

Most of the core functionality in the web interface of ropensci packages is provided by the packages `httr` or `RCurl`, and `XML` or `jsonlite`.

## Packages providing common tools for ropensci

### httr 

[httr](https://github.com/hadley/httr) is the best package for performing curl/http requests.  

### RCurl

[RCurl](http://cran.r-project.org/web/packages/RCurl/index.html) is a good package for performing curl/http requests, is very detailed, but is relatively hard to work with, and does not get updated very often.

### XML
xpath is an incredibly powerful way to move through data.  We strongly recommend becoming familiar first few pages of the [W3Schools XPath Tutorial](http://www.w3schools.com/xpath/) to start leveraging this.  

### JSON

We strongly recommend using `jsonlite` as your default JSON parser. 