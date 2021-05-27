# Introduction

Health catchment area : A region served by a health care facility or health plan, and delineated by population distribution, geography, or transportation patterns. 

(Source: McGraw-Hill Concise Dictionary of Modern Medicine. © 2002 by The McGraw-Hill Companies, Inc.) 

[![video](https://user-images.githubusercontent.com/63583180/83612243-10858380-a57a-11ea-80dc-787a370daf30.jpg)](https://youtu.be/jQZRnLoORs0)

As Ministries of Health and medical organizations, health catchment areas are the minimum baseline health spatial data necessary to monitor health surveillance. 
When not available, operational health catchment areas datasets can  be created following specific methodologies. The generated files will be shared in the Humanitarian Data Exchange (HDX) platform and accessible to all humanitarian actors.
Whatever the chosen method is, public health facilities master lists, lists of villages per catchment areas
and geolocation of respective villages and health facilities will be needed.
Thanks to this collaborative and coordinated approach we can improve those  data to allow a faster and effective response to outbreaks.

MSF, WHO, Healthsites.io, HDX and other humanitarian organizations and academics want to join their effort to contribute to the creation of a centralized operational health catchment areas spatial database.

# Goal
To create a system that enables each country to manage it’s health boundary data in collaboration with WHO and stakeholders in the Health cluster.

# Problem statement

Health catchment areas geospatial database doesn't exist today or is not properly maintained in many areas where medical actors like MSF operates (DRC, CAR, Chad...). 


## Objectives
* Establish a workshop structure that explains the method of sharing and invites participation
* Identify experts who can lead the workshop and support stakeholders
* Define the benefit of such a system
* Publish the health core dataset (health catchment areas, health facilities, population, populated places) to HDX 
* Establish the naming convention
* Define a [Logical framework approach](https://docs.google.com/document/d/10L5gZTMVAqWby9YhS8NyrXqqpJRep14Mzi8mdvwCRD4/edit?usp=sharing)

# Terms

* Health boundaries - A tag for health divisions limits and relations (an official static data point)
* Health zones - A tag for health divisions limits and relations (an official static data point)
* Health catchment area -(a  dynamic data point used for vaccination dependant on a variety of consideratins)

# Steps
* Clearly define health catchment area and different levels of health catchment area (per main health facility type - i.e: hospital, health centre)
* Create an inventory of (non-) existing health catchment areas
* Obtain health facilities masterlists from MoHs
![Catchment area](https://user-images.githubusercontent.com/63583180/82387330-9d82f580-9a2e-11ea-8399-5de276943ae5.png)
* Obtain list of villages per catchment areas
* Collect geolocation of villages and health facilities
* Define the structure of the geo-data (attributes, pcodes...)
* Create a clear methodology to create geospatial health catchment areas using those data uploaded to OSM
* Establish a clear validation process on the method to create health catchment area (similar to the official admin boundaries provided by OCHA) - [Presentation](https://docs.google.com/presentation/d/1-9KvAfjzE2I_3xV0ARMw6Q3F2VVES1J0KjYyCsmW7rU/edit?usp=sharing) on the technical GIS tests conducted in order to validate the methodology proposed
* Define a proper maintenance system of the database


# User stories

As a < type of user >, I want < some goal including health facility attributes > so that <  some reason >.

1. As a Health Ministry official I want to know the health zoning of a facility so that I can understand health catchment areas AND population. 
1. As a Health Ministry official I can improve my outbreak surveillance system
1. As a Health Ministry official I want to know the health zoning of a facility so that I can prevent stockouts
1. As a Health Ministry official I want to know the health zoning of a facility so that I can understand what human resources are needed in each zone
1. As a Health Ministry official I want to know the health zoning of a facility so that I can perform aggregation exercises to the national level
1. As a data analyst I want to know the health zoning of a facility so that I can perform spatial analysis
1. As a district referral coordinator, I want to know the health zoning of all facilities in the district so that I can facilitate transport,  communication and feedback of referrals between these facilities
1. As a district health director, I want to understand the health zoning of my district so that I can ensure adequate communication and collaboration between health facilities. 
1. As a health facility administrator I want to load the local villages that come to our clinic so that I can help update health catchment areas
# FAQ:  

Is this work supposed to replace the existing role of the ministries of health in defining their own official health boundaries? 

No, the idea is to work together with authorities and other actors to improve the countries specific geospatial datasets based on their existing data. 
 

What about maintenance? What about official buy in? Data ownership? Licensing 

[Logical Framework](https://docs.google.com/document/d/10L5gZTMVAqWby9YhS8NyrXqqpJRep14Mzi8mdvwCRD4/edit?usp=sharing)

#GeONG 2020

![2020 GeOnG_Poster_final](https://user-images.githubusercontent.com/45817889/99680186-af446480-2a74-11eb-8c51-abdf3e4fd32b.png)](url)
[HCA - GeONG - 2nd Nov. 2020.pdf](https://github.com/healthsites/healthsites/files/5567408/HCA.-.GeONG.-.2nd.Nov.2020.pdf)

# Interested? 

[Join the discussion every **first and third Thursday** of the month at 3pm to 4pm GMT](https://meet.google.com/ptc-kwrs-kfw) Any issue with the link, just [contact us](https://healthsites.io/contact/)

# Appendix
[MSF HDX](https://data.humdata.org/organization/msf)

[Health catchment areas](https://youtu.be/jQZRnLoORs0)

[Most Maps of the New Ebola Outbreak Are Wrong](https://www.theatlantic.com/health/archive/2018/05/most-maps-of-the-new-ebola-outbreak-are-wrong/560777/)

[Geo boundaries](https://www.geoboundaries.org/)

[CartONG - Data collaborative project in DRC](https://cartong.org/news/challenge-localizing-sdgs-data-collaborative-drc)

[Identification of Hospital Catchment Areas Using Clustering](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2838157/)

[Determining health-care facility catchment areas in Uganda using data on malaria-related visits](https://www.who.int/bulletin/volumes/92/3/13-125260/en/) 

[Polio global eradication initiative - health admin boundaries](http://polioboundaries-who.hub.arcgis.com/datasets/6b44e83b8efe45c89e22d2721ec824bb_4)

[A Novel Method for Defining Health Facility Catchment Areas in a Low Income Country](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4512361/) 

[Determining health-care facility catchment areas in Uganda using data on malaria-related visits](https://www.researchgate.net/publication/261374899_Determining_health-care_facility_catchment_areas_in_Uganda_using_data_on_malaria-related_visits)

[Global maps of travel time to healthcare facilities](https://www.nature.com/articles/s41591-020-1059-1)

[Health Spatial Data Infrastructure](https://www.ogc.org/projects/initiatives/healthsdi)

[CHAI CGR](https://healthgeolab.net/resource_framework/master-lists-common-geo-registry/)

[Open data registry Place overview](https://index.okfn.org/place/)

[GRID3 Health Facility Cleaning](https://github.com/ciesin-geospatial/GRID3_ODP_HF)

[Open Health Information Exchange](https://ohie.org/)

A list of [Data Types](https://drive.google.com/file/d/17-JkuyxhUyUfNOUxKhcF73COuTJUUs4h/view?usp=sharing) used in [Health Facilities in sub-Saharan Africa](https://data.humdata.org/dataset/health-facilities-in-sub-saharan-africa)