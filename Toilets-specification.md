This page contains stuff related to developing the Toilets specification. 

Tracey is leading this stream. 

It has 4. steps: 

1. [Research standards](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#1-research-specification)
2. [Define specification](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#2-define-specification)
3. [Publish data](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#3-publish-data)
4. [Use data](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#4-use-data)

# 1. Research standards

## Existing standards
- [Open Council Standards](http://standards.opencouncildata.org/#/toilets)
- [a schema for public toilet data in the UK](http://schemas.opendata.esd.org.uk/PublicToilets) and the [schema](http://schemas.opendata.esd.org.uk/publictoilets/PublicToilets.json?v=1.0.0.3)
- [changing places](http://changingplaces.org.au/build-a-toilet/)
- BCC Analysis of Toilet Standards [version 1](https://drive.google.com/open?id=0B6_FgKh0OhjbMFRiN1JadVFTLUE) and [version 2](https://drive.google.com/open?id=0B6_FgKh0OhjbN05lNy1NWFFqenM).


## Requirements / User stories
- __As a__ person in a wheelchair, __I want to__ ..., __so that__ ... .
- __As a__ publisher of Toilet data, __I want__ to contribute my data to other popular apps (e.g. [Open Street Map](https://www.openstreetmap.org/node/1546628274#map=18/-27.46306/153.01953&layers=C), [the National Public Toilet Map](https://toiletmap.gov.au/)) __so that__ I increase the options for people to easily find and assess toilet facilities. 
- __As an__ asset owner, __I want to__ demonstrate my compliance with the law __so that__ my performance is transparent and I can be held accountable. 


## Data custodians
- Queensland Government, Transport and Main Roads, TRANSLink
- Local Councils
- Queensland Rail

## Existing data
Sources of information about toilets in Queensland: 
- [Data tagged toilets on data.gov.au](http://data.gov.au/dataset?sort=extras_harvest_portal+asc%2C+score+desc&q=&tags=toilets)
- [Changing places](http://changingplaces.org.au/wp-content/uploads/2014/08/Changing-places-toilet-listing-180416.pdf)
- [Transport and Main Roads](https://data.qld.gov.au/dataset/roadside-amenities-queensland) 
- [Gold Coast](http://data.gov.au/dataset/public-toilets)
- [Sunshine Coast](https://data.sunshinecoast.qld.gov.au/browse?q=toilet&sortBy=relevance&utf8=✓)
- [Brisbane City](https://www.data.brisbane.qld.gov.au/data/dataset?q=toilet)
- [Logan City](http://data.logancity.opendata.arcgis.com/datasets?q=toilet&sort_by=relevance)
- [Moreton Bay](http://data.moretonbay.qld.gov.au/datasets?q=toilet&sort_by=relevance)


# 2. Define specification
The specification will be:
  - contributed to [Open Council Standards](http://standards.opencouncildata.org/) to encourage use across all Australian Local Councils
  - defined as a [data package](http://specs.frictionlessdata.io/data-packages/) and [json table schema](http://specs.frictionlessdata.io/json-table-schema/).

The specification is being drafted and commented on in this [Google Sheet](https://docs.google.com/spreadsheets/d/1TB4e6D-CJhfcFY5tt9iOnxf_MuGt4sbF_E9AMoLInjI/edit?usp=sharing).

# 3. Publish data
- publish some test data
- publish metadata i.e. a [json schema for the toilet specification](https://github.com/ODIQueensland/toilets)

# 4. Use data
## Potential data consumers:
- [Community Information Support Services](http://www.communityinfo.org.au/)
- [Open Street Map Project Disabilities](http://wiki.openstreetmap.org/wiki/Disabilities). Create mapping from this specification to support bulk import to OSM.
- [Open Street Map Features (General)](http://wiki.openstreetmap.org/wiki/Map_Features#Properties)
- [Wheelmap.org](https://wheelmap.org/).  Create mapping from this specification to support bulk import to Wheelman.org.

## Potential uses
- show toilets on a map
- find my nearest open toilet that fits my needs
- rate the data
- crowd-source the data