- [Meeting 1](https://github.com/ODIQueensland/ocd-standards/wiki/Actions#meeting-1-18-aug-2016)
- [Meeting 2](https://github.com/ODIQueensland/ocd-standards/wiki/Actions#meeting-2-15-sep-2016)
- [Meeting 3](https://github.com/ODIQueensland/ocd-standards/wiki/Actions#meeting-3-13-oct-2016)
- [Meeting 4](https://github.com/ODIQueensland/ocd-standards/wiki/Actions#meeting-4-2-nov-2016)

Discussions in-between meeting are held in the [forum](https://ask.theodi.org.au/c/projects/accessibility-standards).
***


## Meeting 1 (18 Aug 2016)
**Do we want to do this?** Yes!
- [BCC Accessibility Open Data presentation](https://drive.google.com/open?id=0B6_FgKh0OhjbNDRwNGtBNjdiSXM)
- [CISS Publishing Point-based open data](https://github.com/ODIQueensland/ocd-standards/wiki/Understanding-point-data)

## Meeting 2 (15 Sep 2016)
**How will we do this?**
- Proposal on [work areas and approach](https://drive.google.com/open?id=0B6_FgKh0OhjbS0xPVXk1eFdnSlk)
- [Here's how](https://github.com/ODIQueensland/ocd-standards/wiki)

### Actions
- ~~Stephen to update Wiki~~ 
- ~~Earl to schedule next meeting~~
- ~~Earl to lead [research into existing transport stops standards](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#1-research-specification)~~
  - **Data custodians of this data to provide [examples of the existing stops data](https://github.com/ODIQueensland/ocd-standards/wiki/Transport-Stops-specification#existing-data).**
- ~~Tracey to continue to lead [research into existing toilet stops standards](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#1-research-specification) and start to [define a draft specification](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#2-define-specification)~~ 
  - **Data custodians of this data to provide [examples of the existing toilet data](https://github.com/ODIQueensland/ocd-standards/wiki/Toilets-specification#existing-data).**
- Jason and Stephen to continue to define [json table schema and data package for the GTFS public transport data](https://github.com/Stephen-Gates/GTFS).
- ~~Andrew to enhance information on geographic data in consultation with Open Council Standards. (see [new page](https://github.com/ODIQueensland/ocd-standards/wiki/Understanding-point-data) in this wiki)~~
- ~~Brentyn and Derek to talk with Steve Bennett re: working together.~~ 
- ~~Bonus Action [Write schemas for other Open Council Data Standards](https://github.com/OpenCouncilData/ocd-standards/issues/7) and collaborate on how this may be integrated into the OCD Standards. Deferred given move to "schema snippets"~~


## Meeting 3 (13 Oct 2016)
- Grouping will evolve into schema snippets that can be combined to describe things. E.g. A library has a:
  - place
  - opening times
  - facilities.

### Actions
- ~~Earl to arrange next meeting.~~ 
- ~~Earl to share [colour coded data model template](https://github.com/ODIQueensland/ocd-standards/wiki/Accessibility-Conceptual-Data-Model).~~
- ~~Everyone to review the [toilet specification](https://docs.google.com/spreadsheets/d/1TB4e6D-CJhfcFY5tt9iOnxf_MuGt4sbF_E9AMoLInjI/edit?usp=sharing), comment and suggest groupings.~~
- ~~Stephen, Jason to brief Travis on [json table schema and data package for the GTFS public transport data](https://github.com/Stephen-Gates/GTFS). (27 Oct 2016)~~
- ~~Derek to arrange meeting with Travis, Stephen, Johannes and Thuan on Stops data. (3 Nov 2016)~~
  - ~~BCC sharing metadata~~
  - Derek/Stephen creating [analysis of stops data](https://docs.google.com/spreadsheets/d/1plW7Q8_zwfgb8FWDzTESBV0vaqcsWNVSYCQ-hgJX2t0/edit?usp=sharing)
- ~~**Bonus Action**: Stephen to create [json schema for toilet specification](https://github.com/ODIQueensland/toilets)~~

## Meeting 4 (2 Nov 2016)
### Toilet specification review
- See spreadsheet comments for more detail.
- Agreed the 10 character limit will be maintained as a short name but longer field names are allowed. (fixed in sheet)
- Agreed we'll default to CSV and GeoJSON as open file formats.
- Agreed not to bound `lat` and `lon` values to Australia. (fixed in sheet)
- Agreed to leave `name` as is. (fixed in sheet)
- Agreed to use [`Boolean`](http://specs.frictionlessdata.io/json-table-schema/#boolean) instead of `string` (Yes | No). Note Boolean allow a variety of values to represent `true` and `false`. (fixed in sheet)
- Agreed to include count of toilets (capacity) as an optional field. (fixed in sheet)
- Consider `Lighting` as an attribute (and potential reusable schema snippet). (added in sheet)
- Consider separate `adult_change_facility` (Yes | No) and `changing_place` (Blue | Green)
  - Break out lower level details (hoist, table, etc.)
 


### Actions
- Any actions not struck out above (especially providing sample data).
- ~~Stephen G to update toilet spreadsheet to reflect review.~~ Yellow items in [toilet spreadsheet](https://docs.google.com/spreadsheets/d/1TB4e6D-CJhfcFY5tt9iOnxf_MuGt4sbF_E9AMoLInjI/edit?usp=sharing) still need review by team.
- Renato suggested that opening hours needs to be more flexible. Team to review how [Good Relations](http://www.heppnetz.de/ontologies/goodrelations/v1.html#OpeningHoursSpecification) do it.
- Explain what left means on `transfer-side` (facing or sitting on toilet? Tracey to find out)
- ~~Stephen G. to create~~ [discussion forum](https://ask.theodi.org.au/c/projects/accessibility-standards). ~~Invitations will be sent soon~~.
- Derek to provide conceptual model from interns. Andrew to review this for potential to start defining schema snippets
- Steve B. to discuss common reference data (e.g. roads, parks, property boundaries, venues) at next meeting
  - many things hang off this reference data - let's agree these as a start to defining schema snippets
- All comment on Andrew's pages ([here](https://github.com/ODIQueensland/ocd-standards/wiki/Understanding-point-data) and [here](https://github.com/ODIQueensland/ocd-standards/wiki/Open-Data-Principles))
 - Andrew to get GitHub pages work by doing a Push to trigger the build.
- ~~add link to~~ PAS standard http://www.bsigroup.com/en-GB/smart-cities/ 
- Earl to arrange next meeting
- Earl will present this work at the cross-government open data meetup (23 Nov 2016) 9:30-10:30am Brisbane time at ABS Office. [Slides available here](https://drive.google.com/open?id=0B9sFGUvj0u1WV0lzam1RSDA1OEViZUlLal9KMlUzZXE3S1FN).

## Meeting 5 (week starting 21 Nov 2016?)
- Review Action items (Earl)
- Discuss common reference data and "schema snippets" (Steve B)
- Update on Stops specification (Stephen G)
- Finalise review of toilet specification (Earl)
- other business



 