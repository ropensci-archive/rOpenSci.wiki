* [Geolocation API](http://ip-api.com/docs/home)
    * Could get location information if we pull down IP addresses for some reason. 

* [Singly API](https://singly.com/)
    * One stop shop API for social APIs (including e.g., FB, twitter, foursquare, github, etc., etc.)
    * Really nice API interface. 

* [pdf-extract, from CrossRef](http://extracto.labs.crossref.org/)
    * Perhaps add pdf-extract functionality to one of our packages, which allows someone to upload a pdf, extract the references, then retrieve the references in XML format. There is a version that runs locally on your machine, but written in Ruby and no good way to use Ruby from R - [see here](https://github.com/CrossRef/pdfextract).

* [G+ API](https://developers.google.com/+/api/latest/activities/search)
    * add to raltmet?

* [Nature Publishing Group metadata API](http://developers.nature.com/page)
    * They obviously do not serve full content of their papers, so just metadata. Thus, not really worth a separate package for their API, but then where would it go?

* [Opentree of Life API](http://opentree.wikispaces.com/)
    * Contact - Karen Cranston at NESCENT

* [CKAN API repo](http://wiki.ckan.org/API#API_Reference_Documentation)
    * [other link](http://docs.ckan.org/en/latest/api-tutorial.html)

* [Slideshare API](http://www.slideshare.net/developers/documentation)
    * add to raltmet?

* [Phylopic API](http://phylopic.org/)
    * [API site](http://phylopic.org/api/) (not published yet)
    * Idea is to allow users to get these images to use in plotting phylogenies.  Although, I do remember having problems adding images to phylogenies, but maybe that was including ggplot2 plots in phylogenies, anyway...

* [Pangaea API](http://www.pangaea.de/)
    * [API docs](http://wiki.pangaea.de/wiki/OAI-PMH)

* [Bibsoup API](http://bibsoup.net/)
    * [API docs](http://bibserver.org/docs/get-records-out-of-bibserver/)
    * An example query:
    ```r
    require(RCurl); require(RJSONIO)
    fromJSON("http://bibsoup.net/query?q=collection:pitman&from=0&size=200")
    ```
* [PMC journals API](http://www.ncbi.nlm.nih.gov/pmc/)
    * [OAI docs](http://www.ncbi.nlm.nih.gov/pmc/tools/oai/)

* [App.net API](http://app.net/) - the *new* Twitter
    * [API code](https://github.com/appdotnet/api-spec)
    * [API docs wiki](https://github.com/appdotnet/api-spec/wiki/api-spec-wiki)

* [Geekli.st API](http://geekli.st/) - to add to raltmet possibly
    * [API code](http://hackers.geekli.st/)
    * [API sandbox](http://sandbox.geekli.st/)
    * [API application](http://sandbox.geekli.st/applications)

* [Databib](http://databib.org/index.php) - "collaborative, annotated bibliography of primary research data repositories"
    * They don't really have an API per se, but they support Open Search, which maybe we could use to pull in data.

* [Microsoft Academic Research API](http://academic.research.microsoft.com/)
    * [API docs](http://academic.research.microsoft.com/about/Microsoft%20Academic%20Search%20API%20User%20Manual.pdf)
    * Suggested by Martin Fenner

* [CrossRef Metadata API](http://search.labs.crossref.org/)
    * [API docs](http://search.labs.crossref.org/help/api)
    * I (Scott) will add this to the rmetadata package

* [Sherpa API for looking up publisher copyright policies & self-archiving](http://www.sherpa.ac.uk/romeo/api.html)
    * Could be useful, except their API is pretty bad. E.g. no way to do paging, returns 50 results, then you just have to modify your query to get others.

* [Worldcat API, look up similar ISSN's, maybe useful?](http://xissn.worldcat.org/xissnadmin/doc/api.htm)
    * could be interesting.

### From the UK
* [NBN Gateway - in the UK](http://data.nbn.org.uk/)
    * [NBN web services](http://data.nbn.org.uk/Documentation/Web_Services/)
    * Some of their data is in GBIF.  Just emailed (25-Sep-12) to find out how much, and if it's worth it to write another R pkg for NBN. 

* [MarLIN - the Marine Life Information Network](http://www.marlin.ac.uk/)
    * [BIOTIC traits database](http://www.marlin.ac.uk/biotic/)
        * emailed asking about an API on 25-Sep-12
    * [Seabed Indicator Species Database](http://www.marlin.ac.uk/indicatorspp/Indicator_search.php)
        * doesn't appear to have any web services

***

## Have ideas for other APIs that should go on our list? 
* Edit this wiki or shoot us an email at info@ropensci.org