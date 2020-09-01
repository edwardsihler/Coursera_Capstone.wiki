# Identification of "food deserts" is vitial for a number of groups such as:
## Introduction
Identification of "food deserts" is vitial for a number of groups such as: 
1. The grocer looking to build a store
2. Zoneing officals looking to locate a store to improve the local comunity 
3. Public health offices looking to improve conditions such as obecity amongst others.

The problems of "Food Deserts" is well documented:
* https://www.theguardian.com/society/2018/oct/12/more-than-a-million-uk-residents-live-in-food-deserts-says-study
* https://en.wikipedia.org/wiki/Food_desert
* https://www.smf.co.uk/publications/barriers-eating-healthily-uk/
* https://www.mdpi.com/1660-4601/14/11/1290
* https://journals.cdrs.columbia.edu/wp-content/uploads/sites/25/2016/10/120-237-1-PB.pdf

While usualy thought of as problems food deserts also represent opportunites for grocerers 

While searches for food deserts are identified in cities like New York and Chicago but the research to identify these areas are time consuming and often the result of many man years work.

In this project I will endevor to develope a tool using foursquare data, US census (2010) by zip code to identify food deserts, replicating the work below as a proof of concept.

https://www.usccr.gov/pubs/docs/IL-FoodDeserts-2011.pdf

Additionaly accepted definition of a food desert is lots of fast food with relatively few grocery stores but the population should also be included such that it is not just the ratio fast food to grocery stores but also the population that matters becuase only fast food in a airport with no fixed population is much less an issue than say a residential area where lack of access to affordable alternatives to fast food is important to community health.


***

## Data Sources, Descriptions and Issues noted

* Foursquare for food store types and locations.

* Chicago zip codes
    * https://namecensus.com/igapo/zip_codes/metropolitan-areas/metro-zip/Chicago%20(IL)1.html

* Us population by zipcode
    * https://s3.amazonaws.com/SplitwiseBlogJB/2010+Census+Population+By+Zipcode+(ZCTA).csv

* lat long of us zipcodes
    * https://public.opendatasoft.com/explore/dataset/us-zip-code-latitude-and-longitude/table/
    * https://public.opendatasoft.com/explore/dataset/us-zip-code-latitude-and-longitude/download/?format=csv&timezone=America/New_York&lang=en&use_labels_for_header=true&csv_separator=%3B

* Folium for mapping and plotting

* Foursquare in particular categories
    * https://developer.foursquare.com/docs/build-with-foursquare/categories/
    * From the Resaurant group
        * Fast Food Restaurant
    * From the Food and Dining Shop group
        * Liquor Store
        * Convenience Store
        * Farmers Market
        * Organic Grocery
        * Supermarket
        * Grocery Store

## Data Usage:
The data will be combinded to generate a data set consiting of a count of the Facebook groups with Grocery stores and like as good things while Fast Food and Liquor Stores counting as bad each as a ratio of population then it is time for stats to see what can be learned and what models can be built

Pulling in the zip code population data
![Zip code population](https://github.com/edwardsihler/Coursera_Capstone/blob/master/zipPopulation.png)

Pulling in the zip code location data
![Zip Code location](https://github.com/edwardsihler/Coursera_Capstone/blob/master/zipCodeLocations.png)

It is import to note that the zipcode population data can represent more than one zipcode thus not all of the Chicago zipcodes will be present in the merged data.

Putting it all together her are the first 30 of 315 Chicago zipcodes
![unified location zipcode population date](https://github.com/edwardsihler/Coursera_Capstone/blob/master/unifiedChicagoZipPopLocation.png)


Using the folium library the collected zipcodes were overlayed just to check that we are looking at Chicago.
![Chicago Zip Codes](https://github.com/edwardsihler/Coursera_Capstone/blob/master/zipCodeMap.png)



### Data Issues Discussion:
* I had originally planned to use London in the UK but the post codes covered too few people and too little area thus trying to form geographic areas and populations became an issue.  It would have been a very interesting project to create these larger areas taking into account things like the London wall, rivers and other geographic barriers.




## Methodology
* Trying to normalize the data I divided the population of a zip code by the number of grocery stores or fast food restaurants this give you population per venue expecting that more fast food or liquor stores as compared with grocery stores might provide additional differentiation.

* The various measures were compared as box plots and also as scatter plots to see what relations might be spotted.
## Results

## Discussion

## Conclusion
