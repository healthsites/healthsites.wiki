# Healthsites data import validation rules

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

# Mandatory

No. |Validation | Healthsite Attribute | value
----|-------|-------- |-----
1. | mandatory |date_modified| date time stamp of data modification
2. | mandatory|name	| Name of the facility local name and in English
3. |mandatory | geom |lat/long
4. |mandatory  | source |	name of the organisation supplying the data

 
# Core
validation  | Healthsite Attribute | value
-------|--------| -----------------
5. |core |physical_address (1)| address
6. |core |contact number| number including international dialing code (+250 252 588888)
7. |core|nature-of-facility| clinic without beds, clinic with beds, first referral hospital, second 
8. | referral hospital or General hospital, tertiary level including University hospital
9. |core|scope-of-service| all type of services, specialized care, general acute care, rehabilitation 
10. |care, old age/hospice care.
11. |core|operation (2) | 24/24 &7/7 ; open only during business hours ; other (specify)
12. |core|inpatient-service (3)| Number of full time beds, number of part time beds
13. |core|ancillary-services| Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department
14. |core |activities| medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care
15. |core|staff (4)| X full time equivalent doctors and Y full time equivalent Nurse
16. |core|ownership| public, private not for profit, private commercial
17. |core|public-data-source-URL| the website of the organisation supplying the data
18. |core|raw-data-archive-URL| a link to the raw data file (.csv ect)


**To consider: ownership of the facility.**

1. The Physical address was not requested in the IHF attribute list
1. [operation](https://github.com/healthsites/healthsites/issues/263)
1. [inpatient service](https://github.com/healthsites/healthsites/issues/264)
1. [staff](https://github.com/healthsites/healthsites/issues/265)

## Updated attribute list based on IHF recommendations
This list was shared by the International Hospital Federation

1. Geo localization of the facility (GPS coordinate)
1. Name of the facility local name and in English
1. Nature of facility: clinic without beds, clinic with beds, first referral hospital, second referral hospital or General hospital, tertiary level including University hospital
1. Scope of service : all type of services, specialized care, general acute care, rehabilitation care, old age/hospice care.
1. Operation : 24/24 &7/7 ; open only during business hours ; other (specify)
1. Inpatient service: Number of full time beds, number of part time beds
1. Ancillary services : Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department
1. Activities : medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care
1. Staff: X full time equivalent doctors and Y full time equivalent Nurse
1. Ownership: public, private not for profit, private commercial
1. public-data-source-URL: the website of the organisation supplying the data
1. raw-data-archive-URL: a link to the raw data file (.csv ect)
1. Source: name of the organisation supplying the data

# Other
validation | Healthsite Attribute 
-------|--------
other |contact_person
other |phone 
other|mobile	
other|email	
other |url	
other |  country
other |  Status
other | Verified
other |Date entered
other |Centre ID
other |Org
other |Capacity (N) 
other |Equipment (R.A.G) 
other | Staff (N)
other |Doctors 
other | Nurses
other | Isolation Facility
other | PPE
other | Burial Site
other |Water 
other |Power 
other |Comm. 
other |Date open 
other |Date closed 
other |Province 
other |Adm1 ID 
other |District 
other |Adm2 ID 
other | Place
other | Adm3
other |  Location in OSM
other |   Notes