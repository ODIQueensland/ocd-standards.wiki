We're endeavouring to extend the standards to better support accessibility. We're dropping our notes and thoughts in this Wiki.

## Existing Standards
* [Open Council Standards](http://standards.opencouncildata.org/)
* [GTFS Specification](https://developers.google.com/transit/gtfs/reference/)
* BCC [Analysis of Toilet Standards](https://drive.google.com/open?id=0B6_FgKh0OhjbMFRiN1JadVFTLUE)

## Other Projects
* [Open Street Map Project Disabilities](http://wiki.openstreetmap.org/wiki/Disabilities)
* [Open Street Map Features (General)](http://wiki.openstreetmap.org/wiki/Map_Features#Properties)
* [Wheelchair Routing](http://wiki.openstreetmap.org/wiki/Wheelchair_routing) (Beta of tags to support a routing algorithm for wheelchair disability)
* [wheelmap.org](http://wheelmap.org/en/map#/?lat=-27.471058039592176&lon=153.02809238433838&q=Brisbane%2BCity%2BHall&zoom=15) (The current tagged Wheelmap overlay for Open Street Map with the extended tags for wheelchair access and toilets). The routing attributes have not been implemented into an algorithm for this map version. There were betas for some towns in Germany.
* [BrisAccess](http://2015.hackerspace.govhack.org/content/brisaccess)
* [Transport for NSW Accessibility apps](http://www.transportnsw.info/en/travelling-with-us/keep-updated/apps/accessibility.page) including [Metarove](https://metarove.com/) (consider doing a beta test).
* Transport for NSW [GTFS release notes](https://opendata.transport.nsw.gov.au/content/dam/apiportal/transportnsw/docs/TfNSW_GTFS_release_notes.pdf)

## Accessibility Information
Sources of information about public transport accessibility in Queensland: 

### Bus Stops
* Brisbane [data](https://www.data.brisbane.qld.gov.au/data/dataset/brisbane-bus-stops) includes accessibility attributes
* Logan [data](http://data.logancity.opendata.arcgis.com/datasets/8efb9f4ee7b043b58812edf0491d6436_115)
* Sunshine Coast bus stop data for bus stops [with shelter](https://data.sunshinecoast.qld.gov.au/Transportation/Bus-Stops-With-Shelter-Sunshine-Coast/ryxk-xmsx) and [without shelter](https://data.sunshinecoast.qld.gov.au/Transportation/Sunshine-Coast-Bus-Stops-No-Shelter-/h88z-5au2). Data includes DDA Compliant attribute (assume DDA is Disability Discrimination Act)
* TRANSLink data. (TRANSLink installs some bus stops.) 

### Busway Stations 
* TRANSLink [statement](http://translink.com.au/travel-with-us/accessibility) and [maps](http://translink.com.au/plan-your-journey/maps)

### Ferry Terminals 
* CityCat [map](http://translink.com.au/sites/default/files/assets/resources/travel-information/network-information/maps/150701-ferry-network-map.pdf) and [data](https://www.data.brisbane.qld.gov.au/data/dataset/ferry-terminals)

### Train Stations
* Queensland Rail [web page](http://www.queenslandrail.com.au/forcustomers/access/station-access-guide)

### Tram Stations
* Gold Coast G:link [statement](http://translink.com.au/travel-with-us/accessibility)

### All stops
*  The [GTFS specification for stops](https://developers.google.com/transit/gtfs/reference/stops-file) allows a `wheelchair boarding attribute` to be encoded. This field is not present in the TransLink [GTFS data](https://data.qld.gov.au/dataset?q=gtfs).

## Data Packages
* [DataPackage and schemas](https://github.com/Stephen-Gates/GTFS) for South East Queensland GTFS data.
* [Specifications](http://specs.frictionlessdata.io/) on Frictionlessdata.io
* [DataPackagist](http://datapackagist.okfnlabs.org/) a tool to make and validate data packages