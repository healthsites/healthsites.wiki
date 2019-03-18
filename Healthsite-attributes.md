# Healthsites attribute development

[Data Models // Healthsites <> OSM - V1](https://docs.google.com/spreadsheets/d/1P11VJPocQ5EkmoFaTMItg3z6Rdon2A1M2kIqqjIc-Cw/edit?usp=sharing)

Please reference links on 
https://github.com/healthsites/healthsites/wiki/Healthsites-data-model when developing the tables below

# Healthsites data import validation rules

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

# Mandatory

| No. | Validation | Healthsite Attribute | value | Data Type | Max Length | Name in OSM |
| ----|-------|-------- |----- |----- |----- |----- |
| 1. | mandatory | upstream_id| upstream ID | char | 32 |osm_id
| 2. | mandatory | date-modified| date time stamp of data modification |  |  |timestamp
| 3. | mandatory| name	| Name of the facility local name and in English | text | -| name=* + name:en=*
| 4. |mandatory | geom | lon,lat | geom | - |lat="  " , lon=""
| 5. |mandatory  | source |	Name and or website of the organisation supplying the data | text | - |source=* (maybe also source:date=* too...)

 
# Core
**All of core attributes use "Text" Data Type**

| No. | Validation | Healthsite Attribute | value | Data Type | Max Length | Name in OSM |
| ----|-------|-------- |----- |----- |----- |----- |
| 5. |core |type | Hospital, Medical and Orthopaedic clinics | char | 32 |health_facility:type
| 6. |core |physical-address (1)| address | char| 32 |addr:full=* .
| 7. |core |contact-number| number including international dialing code (+250 252 588888) | char| 32 |contact:phone*
| 8. |core|nature-of-facility| clinic without beds, clinic with beds, first referral hospital, second referral hospital or General hospital, tertiary level including University hospital | char| 32 |nature_of_facility: "Must to cement with zinc",
| 9. |core|scope-of-service| all type of services, specialized care, general acute care, rehabilitation care, old age/hospice care. | char| 32 |facility:
| 10. |core|operation (2) | 24/24 &7/7 ; open only during business hours ; other (specify) | char| 32 |opening_hours=*
| 11. |core|inpatient-service (3)| Number of full time beds, number of part time beds | char| 32 |bed_count: "5",
| 12. |core|ancillary-services| Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department | char| 32 |-----------------
| 13. |core |activities| medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care | char| 32 |-----------------
| 14. |core|staff (4)| X full time equivalent doctors and Y full time equivalent Nurse, Level of competency of the Health workers | char| 32 |nurses_num: "7",doctors_num: "0",
| 15. |core|ownership| public, private not for profit, private commercial | char| 32 |operator:type=*
| 16. |core|raw-data-archive-URL (5) | a link to the raw data file (.csv ect) | char| 32 |-----------------



# Suggested attributes to include

| No. | Validation | Healthsite Attribute | value | Data Type | Max Length | Name in OSM |
| ----|-------|-------- |----- |----- |----- |----- |
| 1. | core | ....... | unique id | char | 32 | medical_system:*=yes/no
| 2. | core | ....... | unique id | char | 32 | water_source: "tubewell"
| 3. | core | ....... | unique id | char | 32 | operator: "ngo",
| 4. | core | ....... | unique id | char | 32 | electricity: "solar",
| 5. | core | ....... | unique id | char | 32 | tags: {
| 6. | core | ....... | unique id | char | 32 | dispensing: "yes",
| 6. | core | ....... | unique id | char | 32 | healthcare:speciality: "OIC",
| 6. | core | ....... | unique id | char | 32 | healthcare=midwife
| 6. | core | ....... | unique id | char | 32 | amenity=
| 6. | core | ....... | unique id | char | 32 | toilets:*
| 6. | core | operational status (yes/no) | unique id | char | 32 | ...?
| 6. | core | ....... | unique id | char | 32 | healthcare=midwife
| 6. | core | ....... | unique id | char | 32 | healthcare=midwife

See also the various OSM wiki pages documenting the using of health facility related tags:

 * https://wiki.openstreetmap.org/wiki/Category:Health ( great starting place to find other health-related tags)
 * https://wiki.openstreetmap.org/wiki/Key:healthcare
 * https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dhospital
 * https://wiki.openstreetmap.org/wiki/Proposed_features/Healthcare_2.0/Examples

Also see the HOT healt facilities proposal: https://github.com/hotosm/health/wiki/Health-facility-tagging-within-OSM-(proposal)

[Spreadsheet template](https://docs.google.com/spreadsheets/d/1ZJGEA5htgzWMhGG_QeZNz31Jp9vQyWovRLcuIuibTWw/edit?usp=sharing)


**To consider: ownership of the facility.**

1. [operation](https://github.com/healthsites/healthsites/issues/263)
1. [inpatient service](https://github.com/healthsites/healthsites/issues/264)
1. [staff](https://github.com/healthsites/healthsites/issues/265)
1. This should be the original data source link

## 040817 - Attribute session at MSF

1. medical_system:western=yes
1. amenity
1. healthcare
1. name=
1. addr:*
1. phone
1. amenity=doctors + health_facility:type
1. amenity=clinic + health_facility:type
1. amenity=hospital + health_facility:type
1. health_specialty:emergency_medicine
1. health_specialty:obstetrics:antenatal
1. health_specialty:obstetrics:caesarean_section
1. health_specialty:paediatrics
1. health_service:prevention:vaccination=
1. capacity:beds=
1. capacity:women=
1. capacity:disability=
1. opening_hours
1. doctors_num
1. nurses_num
1. staff
1. operator
1. operator_name
1. source=
1. operator:type=
1. source:date
1. power_supply=
1. Note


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
1. raw-data-archive-URL: a link to the raw data file (.csv ect)
1. Source: name of the organisation supplying the data

# Other
**All of Other attributes use "Text" Data Type**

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