Masterisation is the process of identifying one and only one canonical record per health facility. All other records for that entity should be considered synonyms and non-canonical.

We will implement support for defining aliases between records.

# Documentation
https://docs.google.com/document/d/1afFXk-Z2stflLXJJRx1RSudMWRZL4w7s-1AiQ4EGvpE/edit?usp=sharing

# Overview
* A record may not be a master record and an alias for another record
* If record B is declared to be a synonym of record a, then all of record B’s existing synonyms will be transferred to record A
* For the map display and the API, we will only display records that are master records unless the API call specifically supports synonym operations.

# Backlog
https://waffle.io/healthsites/healthsites?label=masterisation

* define a healthsite as a master
* manually mark a healthsite as a potential synonym
* automatically mark a healthsite as a potential synonym

# Call notes 090516:



## Data model

![masterisation](https://cloud.githubusercontent.com/assets/38838/15113595/1d4d99c0-15ed-11e6-8412-c91edd549f13.png)


* Have not confirmed as a synonym
* Have confirmed as a synonym
* Master record

Confirmed synonym is the locality that is already established as synonym of master.
Unconfirmed synonym is the locality that is needed to be checked as synonym. It is still shown on map.

All synonims are synonims of each other and have bi-directional relationships. 
When a master is established they all point to the master only.

Side panel needs to show users synonims
Tick box: Yes, this is a synonim. No, this is not

Promote to master

# Process flow

![healthsites io-masterisation-synonyms](https://cloud.githubusercontent.com/assets/38838/15148664/35b1d73e-16be-11e6-8dcc-fa5ec1448805.png)


Out of scope:
Consensus view
Aggregrate all the attributes