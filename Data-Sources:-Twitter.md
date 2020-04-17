To collect Twitter data we are using [Epicosm](https://github.com/DynamicGenetics/Epicosm), a piece of software created by the Dynamic Genetics group for Twitter data harvesting. Epicosm has a 'geo_harvester' utility, which takes a series of bounding boxes as input and collects tweets that come from within that area. Not all tweets are collected, as the Twitter Streaming API gives each tweet roughy 1% chance of being returned. 

The bounding boxes used are presented below: 
<p align="center">
<img src="https://github.com/DynamicGenetics/Covid-Communities-Map/wiki/images/bboxes.png" width="450">  

The Twitter data is then processed using a series of scripts in the `tweet-processing` files. 

As an initial pass we are including tweets which contain the following terms:   

Any AND combination for the following:  
"help"  
"shop | food | medic | pharmac"  
"street | neighbour | road | village"   
"facebook | whatsapp | nextdoor "  
OR
"community support | support group | community group"
OR
"volunt"  
  
The Twitter data then displayed on the map is the number of returned tweets by Local Authority divided by the population of the Local Authority is matched it. 