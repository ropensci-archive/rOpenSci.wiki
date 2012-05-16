What is an [API key](http://en.wikipedia.org/wiki/Application_programming_interface)? It is a alphanumeric string that authenticates the user hitting the API endpoint. Some API's require this - some don't. Some of the API's we hook to only require one after a certain number of API calls - pleas see the respective API documentation for more information. In all of our packages you can enter your API key when you call the function, but to make things less painful, you can put your API keys in your .Rprofile file which allows you to run a function that requires the key without entering the key. See [here](http://ropensci.org/installation/) for how to do that. 


package	  | API_service | needAPI_key? | Description
-------   | ----------- | ------------ | ------------
treebase  |	TreeBASE | No | An R interface to the treeBASE API
rfishbase |	Fishbase | No | R interface to the fishbase.org database
ropensci.github.com |	NONE | No | Project page for rOpenSci
taxize |	EOL | Yes | Search web taxonomy sites and download data
taxize |	TNRS | No | Search web taxonomy sites and download data
taxize |	ITIS | No | Search web taxonomy sites and download data
taxize |	Phylomatic | No | Search web taxonomy sites and download data
taxize |	uBio | Yes | Search web taxonomy sites and download data
taxize |	Tropicos | Yes | Search web taxonomy sites and download data
raltmet |	CitedIn | No | Interface to many altmetrics data services.
raltmet	| TotalImpact | No | Interface to many altmetrics data services.
raltmet	| Altmetric.com | No | Interface to many altmetrics data services.
raltmet	| GitHub | No | Interface to many altmetrics data services.
raltmet	| Bit.ly | Yes | Interface to many altmetrics data services.
raltmet	| GooglePlus | Yes | Interface to many altmetrics data services.
raltmet	| Digg	| No | Interface to many altmetrics data services.
raltmet	| Stackexchange	| No |	Interface to many altmetrics data services.
citeulike | 	Citeulike |	No	| R interface to CiteULike. 
rbhl	| BHL | yes | R interface to the Biodiversity Heritage Library (BHL) API
rbold	| BOLD Systems | No | Interface to the Bold Systems barcode website
rdatacite |  DataCite | No | Wrapper to DataCite metadata
rdryad | Dryad | No	| R implementation of the API for the Dryad biological data repository
rebird | 	eBird | No | Wrapper to the eBird API. 
rEcoData | 	EcoData Retriever |	Unknown |	Programmatic interface to the ecodata retreiver
rEWDB | 	EWDB | No | An R wrapper for Ecological Web Database
rfisheries | 	Fisheriers data |	No |	package for interacting with fisheries databases
rflybase | 	FlyBase	| No | A wrapper to FlyBase data
rfna	| Flora of North Amer.	| No | 	Web page scraping for Flora of North America
rgbif	| GBIF	| No | Wrapper to the Global Biodiversity Information Facility API
ritis	| ITIS	| No | Wrapper to the Integrated Taxonomic Information Service (ITIS) API
RMendeley | Mendeley | OAuth | Implementation of the Mendeley API in R (now on CRAN)
rnpn | NPN | No | Wrapper to the National Phenology Network database API
rOpenSci | NONE	| No | R interface for literature and data repositories
ropensciToolkit	| NONE	| No | Helper functions for ropensci packages
ropensnp | OpenSNP | No  | Wrapper to the openSNP data API
rpensoft | Pensoft Journals | No | Wrapper to PENSOFT journals web services. 
rplos | PLoS Journals | Yes |  Wrapper for the PLoS Journals API
rspringer | Springer Journals | Yes | Wrapper for the Springer Journals API
rvertnet | VertNet | No | Wrapper to the VertNet API
textmine | NONE	| No | Our textmining using rOpenSci pkgs manuscript
usecases | NONE	| No | Use cases for rOpenSci packages