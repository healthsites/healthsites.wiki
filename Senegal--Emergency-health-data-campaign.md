OpenStreetMap Senegal and Healthsites.io will be mapping 197 hospitals in Senegal...and maybe more. We will update the data on the emergency health services available at these facilities. 

The work will compare the open data saved to OpenStreetMap with the datasets developed by the WHO KEMRI-Wellcome Research Program in 2018.  This will enable in-country analysis of the healthcare facilities available to support the COVID-19 outbreak. 

With no in-person visits to facilities, mappers will contact doctors at each facility to confirm the scope of services available. The data will then be shared and validated by the Senegalese Red Cross and others in the Health sector.

## Objectives

Accurate emergency health facility data

**Definition of the scope, service provision capacities, laboratory capacities, and optimal catchment populations for emergency hospital care should be a priority.**

* [Access to emergency hospital care provided by the public sector in sub-Saharan Africa in 2015: a geocoded inventory and spatial analysis](https://www.thelancet.com/journals/langlo/article/PIIS2214-109X(17)30488-6/fulltext)

* [A rapid and reproducible picture of open access health facility data in Africa to support the COVID-19 response [version 1; peer review: awaiting peer review]](https://wellcomeopenresearch.org/articles/5-157/v1)

## User stories

Example: As a < type of user >, I want < some goal including health facility attributes > so that < some reason >.

1. As an epidemiologist I want to know where the **diagnostic services** are so that I can perform **clinical_pathology and sample analysis**.
1. As an epidemiologist I want to know which facilities have **isolation rooms** so that I can **reduce transmission of a disease**
1. As an epidemiologist I want to know which health facilities have **ventilators** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know which health facilities have **ICU beds** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know the **number of Doctors and nurses** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to know the **number of hospital beds** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to identify the presence of a COVID19-TEST-Facility in my facility so that people can find me and do the test. (this tag is not yet available in OSM)


### Attributes
https://wiki.openstreetmap.org/wiki/Global_Healthsites_Mapping_Project#Complete

### Priority attributes

1. ICU unit 
1. Ventilators
1. Hospital beds 
1. Number of Doctors 
1. Number of Nurses
1. Operating theatre 
1. Emergency care facility
1. Paediatric surgery
1. Neonatal unit 
1. Imaging equipment
1. Diagnostics available
1. Electricity type


allergology, biology, blood_check, clinical_pathology, diagnostic_radiology, medical_physics, medical_engineering, radiology


=== Complete  ===
{| class="wikitable"
|+
! colspan="4" |Wish List Healthsite OSM Model
|-
!No
!Key
!Value
!Description
|-
|1
|[[Key:amenity#Healthcare|amenity]]
|clinic, doctors, hospital, dentist, pharmacy
|For describing useful and important facilities for visitors and residents
|-
|2
|[[Key:healthcare|healthcare]]
|doctor, pharmacy, hospital, clinic, dentist, physiotherapist, alternative, laboratory, optometrist, rehabilitation, blood_donation, birthing_center
|A key to tag all places that provide healthcare (are part of the healthcare sector)
|-
|3
|[[Key:healthcare#Subtags|healthcare:speciality]]
|biology, blood_check, clinical_pathology, diagnostic_radiology, medical_physics, medical_engineering, radiology
|A key to detail the special services provided by a healthcare facility. To be used in conjunction with the 'healthcare=*' tag. For example 'healthcare=laboratory', and 'healthcare:speciality=blood_check'
|-
|4
|[[Key:name|name]]
|<name of health facility>
|The primary tag used for naming an element
|-
|5
|[[Key:operator|operator]]
|<name of operator>
|The operator tag is used to name a company, corporation, person or any other entity who is directly in charge of the current operation of a map object
|-
|6
|[[Key:operator:type|operator:type]]
|public, private, community, religious, government, ngo, combination
|This tag is used to give more information about the type of operator for a feature
|-
|7
|[[Key:addr#Commonly used subkeys|addr:full]]
|<full address>
|Used for a full-text, often multi-line, address for buildings and facilities
|-
|8
|[[Key:contact:phone|contact:phone]]
|<phone number>
|The contact tag is the prefix for several contact:* keys to describe contacts
|-
|9
|[[Humanitarian OSM Tags/operational status|operational_status]]
|operational, non_operational, unknown
|Used to document an observation of the current functional status of a mapped feature
|-
|10
|[[Key:opening hours|opening_hours]]
|<days/times of opening>
|Describes when something is open or closed. There is a specific standard format for this data <nowiki>https://wiki.openstreetmap.org/wiki/Key:opening_hours/specification</nowiki>
|-
|11
|[[Key:beds|beds]]
|<number of beds>
|Indicates the number of beds in a hotel or hospital
|-
|12
|staff_count:doctors
|<number of doctors>
|Indicates the number of doctors in a health facility
|-
|13
|staff_count:nurses
|<number of nurses>
|Indicates the number of nurses in a health facility
|-
|14
|healthcare:equipment
|ultrasound, mri, x_ray, dialysis, operating_theater, laboratory, imaging_equipment, intensive_care_unit, emergency_department
|Indicates what type of speciality medical equipment is available at the health facility
|-
|15
|[[Key:dispensing|dispensing]]
|yes, no
|Whether a pharmacy dispenses prescription drugs or not. Used to add information to something that is already tagged as amenity=pharmacy
|-
|16
|[[Key:wheelchair|wheelchair]]
|yes, no
|Used to mark places or ways that are suitable to be used with a wheelchair and a person with a disability who uses another mobility device (like a walker)
|-
|17
|[[Key:emergency|emergency]]
|yes, no
|This key describes various emergency services
|-
|18
|insurance:health
|none, public, private, unknown
|This key describes the type of health insurance accepted at the healthsite
|-
|19
|[[Key:water source|water_source]]
|well, water_works, manual_pump, powered_pump, groundwater, rain
|Used to indicate the source of the water for features that provide or use water
|-
|20
|[[Key:electricity|electricity]]
|grid, generator, solar, other, none
|Used to indicate the source of the power generated
|-
|21
|[[Key:url|url]]
|<url of source data>
|Specifying a url related to a feature, in this case the wiki page if it is linked to an organised mapping effort, both through surveying and importing
|-
|22
|[[Key:source|source]]
|<nowiki><source of data></nowiki>
|Used to indicate the source of information (i.e. meta data) added to OpenStreetMap
|}




## Persona

Epidemiologist




https://www.hotosm.org/updates/rapid-response-microgrants-covid-19/