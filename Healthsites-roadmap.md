# Healthsites roadmap

Healthsites [Kanban board](https://waffle.io/healthsites/healthsites). 

To partner with us and help develop this roadmap please get in [contact](https://healthsites.io/contact/).
[@sharehealthdata](https://twitter.com/sharehealthdata)

## Field data submission via ODK

In order to allow field workers to easily submit new health facilities or update existing records, the functionality to directly submit data from ODK to Healthsites.io will be created. The geo-coordinates of each submitted record will be matched against existing records in order to determine if the submission is a new facility or an update to an existing record.

In order to achieve the field data submission via ODK, the following activities are required:

1. Create the form that will be filled in by a fieldworker collecting facility data including it’s location
2. Create data schema and mapping to describe that collected data
3. Create a publisher plugin to hand this data to Healthsites for verification

## Validation methods
'As a trusted user I want to publish updates to Healthsites so that I can help to validate the data.'

[Product backlog](https://github.com/healthsites/healthsites/labels/data-validation)

## OSM data editing module
We will update the healthsite.io editing feature to write directly to the OSM data infrastructure. 
The healthsites.io database will be used to cache the data in order to efficiently display/search/group/aggregate data as well as triage and validate data before pushing it to the OSM project.
The Oauth service will be updated to enable OSM users to login with their OSM profiles.

[Product backlog](https://github.com/healthsites/healthsites/labels/OSM-editing-module)

## OSM synchronisation

We will query the OSM DB for updates and ensure that these updates get pulled through to the healthsites.io database.

[Product backlog](https://github.com/healthsites/healthsites/labels/OSM-sync)

## Integration with DHIS2

'As a healthsite data administrator I want to integrate with a national https://www.dhis2.org/ instance so that I can publish accurate healthsite data'

[Product backlog](https://github.com/healthsites/healthsites/labels/DHIS2)

## Masterisation process
We will review the Masterisation functionality and present opportunities for MissingMaps tasks.
This could take the form of presenting opportunities on healthsites.io for masterisation to ‘trusted users’
We could also present .csv healthsite lists for Maproulette users to use.

[Product backlog](https://github.com/healthsites/healthsites/labels/masterisation)

## Landing page redesign
_Healthsites is a global initiative to put every health facility in the world on the map to strengthen health systems. We’re building the tools and community to share and update health facility data. We work with the OpenStreetMap community to bring together citizens and national health agencies to make health facility data open and accessible to improve health systems around the world._

_Anyone can contribute to Healthsites. Join partners like the Humanitarian OpenStreetMap Team, the International Committee of the Red Cross, Medecins Sans Frontières, the International Hospital Federation and others to support health facility mapping projects or update and validate existing health facility information. Join in at healthsites.io._

[Product backlog](https://github.com/healthsites/healthsites/labels/homepage-design)

## Mobile app development
Development of a Mobile application that extends the primary healthsite functionality to mobile users.

## API 
We will further develop the API to make the data more accessible and useful 

[Product backlog](https://github.com/healthsites/healthsites/labels/API)

