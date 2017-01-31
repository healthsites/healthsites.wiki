
#healthsites.io backlog

[Backlog](https://github.com/healthsites/healthsites/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Version+2.1%22)

# Envisaged life cycle

How to make OSM the primary database of healthsite data.

![data-life-cycle](https://cloud.githubusercontent.com/assets/38838/21852116/1e5e522c-d812-11e6-8fcd-630b79995956.png)

* HS - editor - OSM: Updates made to healthsites are saved directly to OSM database
* OSM - HS: Determine the difference between HS and OSM and publish a diff file
* Diff - maproulette.org: Share the diff file with maproulette.org

## 1 - healthsites.io database
A cache in order to efficiently display/search/group/aggregate data.

## 2 - OSM database
Primary data storage


***

# Envisaged process flows

Color |Data status
----|-------
Blue | Good data
Green | OSM raw data
Red | Truster user data not in OSM
Yellow | OSM user data	

![osm-data-update-process](https://cloud.githubusercontent.com/assets/38838/21852514/9e893ee8-d813-11e6-85e7-34fce3b93b47.png)

Step |Action 
----|-------
[1-2](https://github.com/healthsites/healthsites/issues/856) | OSM import
[3-4](https://cloud.githubusercontent.com/assets/38838/20225389/f5d90542-a83a-11e6-97e4-267b01dd74f1.png) | .csv health facility upload
4-5 | ID diff and present masterisation and update options. Update OSM/HS
6-7 | .csv health facility upload
7-8 | ID diff and present masterisation and update options. Update OSM/HS
9-10 | OSM User update. Sync to HS
10-11-12 | Update notification to validation agent
12-13 | Review update and accept or reject. Update OSM/HS
14-15 | OSM User update. Sync to HS
15-16-17 | Update notification to validation agent
17-18 | Review update and accept or reject. Update OSM/HS

https://github.com/healthsites/healthsites/issues/881

# OSM data release questions

As an OSM data Administrator I want to explain to a potential data provider what it means to release data under an ODBL license.

## Questions to ask

## ODBL license  

http://opendatacommons.org/licenses/odbl/
http://opendatacommons.org/licenses/odbl/summary/
http://opendatacommons.org/licenses/odbl/1.0/

#Chat spaces
* https://gitter.im/healthsites/healthsites
* https://gitter.im/hotosm/health

# Meeting notes - 181115

* Establish a Health sites identifier that can be shared with OSM
* Establish a Diff status table
* Orphaned records set
* Fuzzy match
* Make use of the OSM Nominatum
* Hook to OSM ID's

## 3 sets of location data

1. New locations
1. Modified locations
1. Unknown or missing locations

## Workflows
We need a work flow for each data set and different scenarios

Some attributes may not be appropriate for OSM.
Keep a mapping between the two systems.

## Questions

1. Use OSM as a supplementary data source?
1. How do we handle data sources with different levels of quality and reliability, 
1. How do we manage duplicates?
1. How do we define a universal unique identifier per healthsite ?

## Suggested workshop

Given that there are a number of issues to deal with in achieving a data life cycle with healthsites and OSM we should consider establishing a working group and running a series of work shops.

The workshops would allow a cross functional team to collaborate in the same room and build requirements and interfaces to address a prioritised backlog.

The working group would include diverse persona's who would behave in different ways:
* user [curious]
* user [disruptive]
* Hospital administrator 
* MSF field agent 
* Clinic manager 
* OSM data administrator

# Links

## Meeting notes 
https://pad.riseup.net/p/kRYkzMd9xWrI

##OSM mapping
https://docs.google.com/spreadsheets/d/1ycaqJH-GHHs-Z5wyNpRaWOh8HWCZpSz_K-nz5a34imw/edit?usp=sharing

http://wiki.openstreetmap.org/wiki/Proposed_features/Healthcare_2.0

http://wiki.openstreetmap.org/wiki/Import_CAR_UNICEF_FOSA
http://wiki.openstreetmap.org/wiki/Import_CAR_UNICEF_workflow
http://wiki.openstreetmap.org/wiki/Proposed_features/Healthcare_2.0
https://wiki.openstreetmap.org/wiki/Import_Nigeria_eHealth_Borno_Health_Facilities#Changeset_Tags
http://wheelmap.org/en/map#/?lat=12.006066653649006&lon=8.539220094680786&q=kano&zoom=17

