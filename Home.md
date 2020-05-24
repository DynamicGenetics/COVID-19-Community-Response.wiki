<p align="center">
<img src="https://github.com/DynamicGenetics/Covid-Communities-Map/wiki/images/uob-logo.png" width="250">  
<img src="https://github.com/DynamicGenetics/Covid-Communities-Map/wiki/images/phw-logo.png" width="250">
</p>
  

   
## Welcome to the COVID-19 Community Response Code Wiki

The pages found here will tell you about the code used to obtain, analyse and map data in effort to identify vulnerable communities in wales during the COVID-19 pandemic. You can browse the pages through the sidebar on the right hand side.

We use a combination of data and analysis methods to produce the map. Data collection and pipeline is performed in the back-end (Python):
* Obtaining live data frequently using data download methods ('scrapers')
* Analysis of the number of community support groups per area (count)
* Analysis of Tweets (regEx relating to community support)
* Data read-in of static data downloaded from publicly accessible web sources and public data access requests
* Data read-in of confidential data files transformed in collaboration with the relevant organisation so that they can be publicly releasable

Analysis is conducted on the front-end (JavaScript):
* Univariate analysis for quantifying support or need seperately
* Bivariate analysis for quantifying support vs need