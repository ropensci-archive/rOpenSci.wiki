## Foundational packages
Most of the core functionality in the web interface of ropensci packages is provided by the packages RCurl and XML.  On a Linux machine, make sure you have installed the dependencies for these packages first.  



### Getting the most from XML
xpath is an incredibly powerful way to move through data.  We strongly recommend becoming familiar first few pages of the [W3Schools XPath Tutorial](http://www.w3schools.com/xpath/) to start leveraging this.  

## RJSONIO
Several data repositories provide content in JSON instead of XML.  
`install.packages("rjsonio")`


## Packages providing common tools for ropensci
### ropensciToolkit
Provides (will provide) functions commonly used by all ropensci projects.  
### httr 
[httr](https://github.com/hadley/httr) is a new package by Hadley Wickam, provides a nice API for common RCurl/XML requests.  
### ropensci, the one to rule them all

