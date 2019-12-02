To partner with us and help develop this roadmap please get in [contact](https://healthsites.io/contact/).
[@sharehealthdata](https://twitter.com/sharehealthdata)

![healthsites io-digitalsquare-simplifiedarchitecture](https://user-images.githubusercontent.com/38838/52655635-e6c3cb80-2ef4-11e9-8cb6-bdf1e1b60774.png)

## healthsites.io data publishing to HDX and CKAN - BUSY

The Aether platform is designed to be extended, utilizing a simple plugin model, in order to connect with external systems. Once a plugin has been created, it can be reused through a configuration process. The following activities will be required to support sending data to HDX via the CKAN connector:
1. Verify that the existing (currently in development) CKAN connector supports the Humanitarian Data Exchange and modify if required.
2. Configure the HDX connector to push data to a specific location in the Humanitarian Data Exchange including the support for HXL.

[Publication to HDX and CKAN](https://waffle.io/healthsites/healthsites?search=hdx)

## OSM data life cycle support - BUSY

1. Implement logic when partners upload new datasets to determine if the records are already lodged in OSM.
2. Publish non conflicting records to a rest service for insertion into OSM via Aether.
3. Implement and deploy the holding table for new records that cannot be directly inserted into OSM
4. Implement the conflict resolution user interface which will allow making a determination as to how to resolve records in conflict.
5. Implement the metastore for storing additional attributes that do not ‘belong’ in OSM (organisational record identifier’s etc.)
6. Implement historic versioning for records so that the changes to a healthsite record over time can be reviewed.
7. Support for single record inserts / edits directly against OSM

[OSM life cycle](https://waffle.io/healthsites/healthsites?search=osm)

## Validation methods

![healthsites-location-validation-process-2](https://cloud.githubusercontent.com/assets/38838/17620836/045ea91a-6087-11e6-8ec6-e471a041cb19.png)

'As a trusted user I want to publish updates to Healthsites so that I can help to validate the data.'

[Product backlog](https://github.com/healthsites/healthsites/labels/data-validation)

## Integration with DHIS2

'As a healthsite data administrator I want to integrate with a national https://www.dhis2.org/ instance so that I can publish accurate healthsite data'



![healthsites-DHIS2-simplifiedarchitecture](https://user-images.githubusercontent.com/38838/64191487-e54df680-ce78-11e9-9787-36f5cbef8f15.png)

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

[Healthsites chat](https://gitter.im/healthsites/healthsites)

## OSM data editing module - DONE

We will update the healthsite.io editing feature to write directly to the OSM data infrastructure. 
The healthsites.io database will be used to cache the data in order to efficiently display/search/group/aggregate data as well as triage and validate data before pushing it to the OSM project.
The Oauth service will be updated to enable OSM users to login with their OSM profiles.

[Product backlog](https://github.com/healthsites/healthsites/labels/OSM-editing-module)

## OSM synchronisation - DONE

We will query the OSM DB for updates and ensure that these updates get pulled through to the healthsites.io database.

[Product backlog](https://github.com/healthsites/healthsites/labels/OSM-sync)

## Field data submission via ODK - DONE

In order to allow field workers to easily submit new health facilities or update existing records, the functionality to directly submit data from ODK to Healthsites.io will be created. The geo-coordinates of each submitted record will be matched against existing records in order to determine if the submission is a new facility or an update to an existing record.

In order to achieve the field data submission via ODK, the following activities are required:

1. Create the form that will be filled in by a fieldworker collecting facility data including it’s location
2. Create data schema and mapping to describe that collected data
3. Create a publisher plugin to hand this data to Healthsites for verification

[ODK updates](https://waffle.io/healthsites/healthsites?search=odk)

## Revision and update process for health facility information

The revision system we propose will track changes to a specific healthsite as represented in OSM over time. With this functionality we will be able to see what changes were made in any given revision and provide ourselves with the potential to resolve system or human contention over changes to a given record.