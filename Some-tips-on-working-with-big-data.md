Once we can get the data from the web into R, we're faced with handling large, complex data objects.  Here's a few ideas and tips we've encountered along the way.  Feel free to add or propose additions.  

## Useful concepts

### Tidy data

The tidy data concept is very powerful. See Hadley's packages [tidyr](https://github.com/hadley/tidyr), [reshape2](https://github.com/hadley/reshape), and [plyr](https://github.com/hadley/plyr). 

### dplyr

[`dplyr`](https://github.com/hadley/dplyr) allows a piping workflow (aka `%>%`), combined with connectors to many SQL backends (MySQL, PostgreSQL, SQLite, etc.), makes manipulating data big and small quite seamless. It's a little harder to use `dplyr` for programming than for interactive use, but is still possible, and we do us it in some of our packages for efficient manipulation of lists to data.frames, and for seamless connectors to backend SQL databases. 

#### data.table

[`data.table`](http://cran.r-project.org/web/packages/data.table/index.html) is another useful package for big data. `fread()` and `rbindlist()` are functions we sometimes use for reading in big datasets, and binding together lists of data.frames, respectively.  
