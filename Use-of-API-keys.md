## API Keys

### Q: Do all rOpenSci packages require an API key to use?

A: No, not all packages require an API key. See our other wiki page [API Keys](https://github.com/ropensci/rOpenSci/wiki/API-Keys) for which packages require an API key.

### Q: Where do I obtain API Keys?

A: You will need to sign on at individual sources to obtain keys. See each package repo on GitHub for links for getting API keys, and for API documentation. 

### Automatically loading keys on R startup

#### Q: How do I make keys load automatically when I launch R?

A: The best way to do this is to add the keys to your .rprofile

**Step 1**: Get your API key at a link above for the package of interest.

**Step 2**: Create a text file called .rprofile in your home directory (help for [mac](http://cran.r-project.org/bin/macosx/RMacOSX-FAQ.html#The-R-Console) and [PC](http://cran.r-project.org/bin/windows/rw-FAQ.html#What-are-HOME-and-working-directories_003f)).

In this file, add all of your API keys so it can be automatically read by R during startup.

    options(PlosApiKey= "YOUR_KEY") # PLoS  
    options(BioHerLibKey="YOUR_KEY") # Biodiversity Heritage Library
    options(MendeleyKey="YOUR_KEY")  # Mendeley
    
**Step 3**: When you open R, type in `options()`. To verify individual keys, use the `getOption()` function like so: 

    getOption('MendeleyKey')
    getOption('PlosApiKey') 
    getOption('BioHerLibKey')

and you should see all of your API keys alongside other options.