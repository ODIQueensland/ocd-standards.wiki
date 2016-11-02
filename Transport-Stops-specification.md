This page contains stuff related to developing the Transport Stops specification. 

Earl is leading this stream. 

It has 4. steps: 

1. [Research standards](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#1-research-specification)
2. [Define specification](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#2-define-specification)
3. [Publish data](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#3-publish-data)
4. [Use data](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#4-use-data)

# 1. Research standards

## Existing standards
- The UK Department of Transport (DtF) has produced a range of standards on this topic, based around the [National Public Transport Access Nodes](https://www.gov.uk/government/publications/national-public-transport-access-node-schema) (NaPTAN) database. The database contains detailed data element designs for site accessibility (e.g. ferry terminal, and train or bus station) and stop (bus stop, ferry pier or train platform) accessibility data. DtF also provide an XML Schema design (v2.5) to provide data to NaPTAN, as well as the [TransXChange](https://www.gov.uk/government/collections/transxchange) standard for exchanging bus schedules and related data. TransXChange includes the design for the accessibility data elements. 
- Transport for [NSW API Gateway](https://opendata.transport.nsw.gov.au/site/en_us/documentation.html) seems to use TransXChange v2.4, and therefore it is unlikely it contains detailed accessibility data beyond a wheelchair accessibility indicator.
- Transport for NSW [GTFS release notes](https://opendata.transport.nsw.gov.au/content/dam/apiportal/transportnsw/docs/TfNSW_GTFS_release_notes.pdf) clarifying their interpretation of some fields.
- Public Transport Victoria seem to have defined [Stop Facilities accessibility data](https://www.ptv.vic.gov.au/about-ptv/ptv-data-and-reports/digital-products/ptv-timetable-api/ptv-timetable-api-reference/stop-facilities/) in their [PTV Timetable API](https://www.data.vic.gov.au/data/dataset/ptv-timetable-api) which is stating the level of compliance to the DDA.
- European Committee for Standardisation (CEN) – CEN/TR 16427:2013 [Traveller Information for Visually Impaired People](https://standards.cen.eu/dyn/www/f?p=204:110:0::::FSP_PROJECT,FSP_ORG_ID:36788,6259&cs=1434BFFC1158A07DD47494001059C99D9)  
- [GTFS](https://developers.google.com/transit/gtfs/reference/) stops.txt
- See [How does Wheelmap.org work?](http://news.wheelmap.org/en/faq/) on the Wheelmap.org FAQ.
- All public transport services, including associated infrastructure and public transport vehicles, are subject to the:
  - [Disability (Access to Premises – Buildings) Standards 2010 (Cwlth)](https://www.comlaw.gov.au/Details/F2011C00214) 
  - [Disability Standards for Accessible Public Transport 2002](https://www.legislation.gov.au/Details/F2011C00213).


## Requirements / User stories
- [Commonwealth Games – Gold Coast 2018 Transport Strategic Plan](https://www.gc2018.com/sites/default/files/Transport-Strategic-Plan-221215.pdf); 3.3 Games Route Network – “GOLDOC is obliged to provide ‘safe, secure, reliable and accessible transport’ for the Games Family”
- [Queensland Rail Accessibility Action Plan](https://www.queenslandrail.com.au/Customers/Documents/QueenslandRail_AccessibilityActionPlan2014_FINAL.pdf)
- [Disability Action Plan — Improving Access to 2017](https://translink.com.au/sites/default/files/assets/resources/travel-information/Disability-Action-Plan-2017.pdf)
- __As a__ passenger, __I want to__ plan my journey from A to B in the most accessible way for me, __so that__ I arrive on time.
- __As a__ publisher of GTFS data, __I want__ to derive the `wheelchair_boarding field` in the [GTFS stops.txt file](https://developers.google.com/transit/gtfs/reference/stops-file) from Transport Stops data __so that__ passengers planning their journey can know if a stop is [wheelchair accessible and the vehicle can be boarded](https://groups.google.com/d/msg/gtfs-changes/xyPh5stQ8o4/ATa1nQZLcb8J). 
- __As a__ publisher of Transport Stops data, __I want__ to contribute my data to other popular apps (e.g. [Wheelmap](http://wheelmap.org/en/map#/?lat=-27.471058039592176&lon=153.02809238433838&q=Brisbane%2BCity%2BHall&zoom=15)) __so that__ I increase the options for passengers to plan their journey based on wheelchair accessibility. 
- __As an__ asset owner, __I want to__ demonstrate my compliance with the law __so that__ my performance is transparent and I can be held accountable. 
- __As a__ ..., __I want to__ ... __so that__ ... 

- See [Improving access to rail information for disabled passengers](https://www.scribd.com/document/252705229/Improving-access-to-rail-information-for-disabled-passengers) by the ODI.

## Data custodians
- Queensland Government, Transport and Main Roads, TRANSLink
- Local Councils
- Queensland Rail

## Existing data

[Analysis of data](https://docs.google.com/spreadsheets/d/1plW7Q8_zwfgb8FWDzTESBV0vaqcsWNVSYCQ-hgJX2t0/edit?usp=sharing) using these sources of information about public transport accessibility in Queensland: 

### Bus Stops
* Brisbane [data](https://www.data.brisbane.qld.gov.au/data/dataset/brisbane-bus-stops) includes accessibility attributes
* Logan [data](http://data.logancity.opendata.arcgis.com/datasets/8efb9f4ee7b043b58812edf0491d6436_115)
* Sunshine Coast bus stop data for bus stops [with shelter](https://data.sunshinecoast.qld.gov.au/Transportation/Bus-Stops-With-Shelter-Sunshine-Coast/ryxk-xmsx) and [without shelter](https://data.sunshinecoast.qld.gov.au/Transportation/Sunshine-Coast-Bus-Stops-No-Shelter-/h88z-5au2). Data includes DDA Compliant attribute (assume DDA is [Disability Discrimination Act](https://www.legislation.gov.au/Details/C2016C00763))
* TRANSLink data. (TRANSLink installs some bus stops.) 

### Busway Stations 
* TRANSLink [statement](http://translink.com.au/travel-with-us/accessibility) and [maps](http://translink.com.au/plan-your-journey/maps)

### Ferry Terminals 
* CityCat [map](http://translink.com.au/sites/default/files/assets/resources/travel-information/network-information/maps/150701-ferry-network-map.pdf) and [data](https://www.data.brisbane.qld.gov.au/data/dataset/ferry-terminals)

### Train Stations
* Queensland Rail [web page](http://www.queenslandrail.com.au/forcustomers/access/station-access-guide), [PDF](http://www.queenslandrail.com.au/Customers/Stations%20and%20Maps/StationDocuments/QueenslandRail_StationAccessGuide_0615.pdf), [Data](https://docs.google.com/spreadsheets/d/1cbNotLbkLA2jLRQ8eWZpk60UBT6WMG1-vGQe_dXdKFI/edit?usp=sharing)

### Tram Stations
* Gold Coast G:link [web page](http://ridetheg.com.au/%EF%BF%BCriding-the-g/mobility-access/)

### All stops
*  The [GTFS specification for stops](https://developers.google.com/transit/gtfs/reference/stops-file) allows a `wheelchair boarding attribute` to be encoded. This field is not present in the TransLink [GTFS data](https://data.qld.gov.au/dataset?q=gtfs).


# 2. Define specification
The specification will be:
  - contributed to [Open Council Standards](http://standards.opencouncildata.org/) to encourage use across all Australian Local Councils
  - defined as a [data package](http://specs.frictionlessdata.io/data-packages/) and [json table schema](http://specs.frictionlessdata.io/json-table-schema/).

The specification is being drafted and commented on in this [Google Sheet](https://docs.google.com/spreadsheets/d/13xrgcB-ZF36xGr80lgdjadB8CZrBUnrGF2SsOv-yWPs/edit?usp=sharing).

# 3. Publish data
- Transport stops assets owners will publish their stops data to the standard and using identifiers that make it easy to link to the TMR GTFS data.
- TMR derives the `wheelchair_boarding field` in the [GTFS stops.txt file](https://developers.google.com/transit/gtfs/reference/stops-file) from the Transport Stops data files and published an enhanced GTFS file.
  - add `wheelchair_boarding field` to the GTFS stops.txt file
  - default all bus, train and ferry values to `0 (or empty): Indicates that there is no accessibility information for the stop`
  - default all G:Link tram values to `1: Indicates that at least some vehicles at this stop can be boarded by a rider in a wheelchair`.
- TMR considers if defaults can be set for `wheelchair_accessible` in [GTFS trips.txt](https://developers.google.com/transit/gtfs/reference/trips-file)
  - default all bus and ferry values to `0 (or empty): Indicates that there is no accessibility information for the trip`.
  - default all G:Link tram values to `1: Indicates that the vehicle being used on this particular trip can accommodate at least one rider in a wheelchair`.
  - default all train values to `1` based on this [web page](http://www.queenslandrail.com.au/Customers/Pages/AccessforAll.aspx#access-onboard-our-trains).
- TMR publishes a [json table schema and data package for the GTFS public transport data](https://github.com/Stephen-Gates/GTFS).

# 4. Use data
Potential functions:
- show stop accessibility
- journey planning based on accessibility needs.

Potential data consumers:
## Community Information Support Services
- [Community Information Support Services](http://www.communityinfo.org.au/)

## Open Street Map
- [Open Street Map Project Disabilities](http://wiki.openstreetmap.org/wiki/Disabilities)
- [Open Street Map Features (General)](http://wiki.openstreetmap.org/wiki/Map_Features#Properties)
- [Wheelchair Routing](http://wiki.openstreetmap.org/wiki/Wheelchair_routing) (Beta of tags to support a routing algorithm for wheelchair disability)

## Wheelmap.org
- [wheelmap.org](http://wheelmap.org/en/map#/?lat=-27.471058039592176&lon=153.02809238433838&q=Brisbane%2BCity%2BHall&zoom=15) (The current tagged Wheelmap overlay for Open Street Map with the extended tags for wheelchair access and toilets). The routing attributes have not been implemented into an algorithm for this map version. There were betas for some towns in Germany. [Get the app](http://mapmyday.org/en/)

## Other Apps
- [BrisAccess](http://2015.hackerspace.govhack.org/content/brisaccess)
- [Transport for NSW Accessibility apps](http://www.transportnsw.info/en/travelling-with-us/keep-updated/apps/accessibility.page) including the [NSW Journey Planner](https://tp.transportnsw.info/nsw/XSLT_TRIP_REQUEST2?language=en) and [Metarove](https://metarove.com/) (consider doing a beta test).
- [Public Transport Victoria Journey Planner](https://www.ptv.vic.gov.au/journey#jpsearch%5Baction%5D=showPlanner) 
- [Access Earth](http://access.earth/index.php)
- [Stations made easy](http://www.nationalrail.co.uk/stations_destinations/default.aspx). Try [Liverpool Central] (http://www.nationalrail.co.uk/stations-and-destinations/stations-made-easy/liverpool-central) and [view the plan](http://www.nationalrail.co.uk/stations-and-destinations/stations-made-easy/liverpool-central-station-plan).

# Google Maps
- Wheel chair accessibility shown in Google Maps. (Find example implementation)

## Apple Maps
- [limited Global implementations](http://www.apple.com/au/ios/feature-availability/#maps-transit)
- Station and entrance data shown. Limited accessibility information.

![Station - map view](https://dl.dropboxusercontent.com/u/67526403/Accessibility/apple-maps-station-mapview.PNG) 

Note icons on Station Entrance 

![Station entry - map view](https://dl.dropboxusercontent.com/u/67526403/Accessibility/apple-maps-station-entry.PNG)

![Station services](https://dl.dropboxusercontent.com/u/67526403/Accessibility/apple-maps-services.PNG) 

![Attribution](https://dl.dropboxusercontent.com/u/67526403/Accessibility/apple-maps-attribution.PNG)