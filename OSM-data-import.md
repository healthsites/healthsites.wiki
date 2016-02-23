
# OSM reference
http://wiki.openstreetmap.org/wiki/Map_Features

Data import validation rules:
* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

# Updated attribute list based on IHF recommendations
This list was shared by the International Hospital Federation

1. Geo localization of the facility (GPS coordinate)
1. Name of the facility local name and in English
1. Nature of facility: clinic without beds, clinic with beds, first referral hospital, second referral hospital or General hospital, tertiary level including University hospital
1. Scope of service : all type of services, specialized care, general acute care, rehabilitation care, old age/hospice care.
1. Operation : 24/24 &7/7 ; open only during business hours ; other (specify)
1. Inpatient service: Number of full time beds, member of part time beds
1. Ancillary services : Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department
1. Activities : medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care
1. Staff: X full time equivalent doctors and Y full time equivalent Nurse
1. Ownership: public, private not for profit, private commercial
1. public-data-source-URL: the website of the organisation supplying the data
1. raw-data-archive-URL: a link to the raw data file (.csv ect)
1. Source: name of the organisation supplying the data


# Core
No. |validation  | Healthsite Attribute | value | OSM
----|-------|--------| ----------------- |------
5. |core |physical-address (1)| address | addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country
6. |core |contact-number| number including international dialing code (+250 252 588888) |
7. |core|nature-of-facility| clinic without beds, clinic with beds, first referral hospital, second referral hospital or General hospital, tertiary level including University hospital | keep="amenity=hospital =clinic
8. |core|scope-of-service| all type of services, specialized care, general acute care, rehabilitation care, old age/hospice care. |
9. |core|operation (2) | 24/24 &7/7 ; open only during business hours ; other (specify) |
10. |core|inpatient-service (3)| Number of full time beds, number of part time beds | health_facility:bed=*
11. |core|ancillary-services| Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department | 
12. |core |activities| medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care |
13. |core|staff (4)| X full time equivalent doctors and Y full time equivalent Nurse, Level of competency of the Health workers |
14. |core|ownership| public, private not for profit, private commercial |
15. |core|raw-data-archive-URL (5) | a link to the raw data file (.csv ect) |

Validation | Healthsite Attribute | Name in OSM  
-------|--------|------
mandatory |date_modified
mandatory | geom	(Lat/Long)
mandatory|name|
mandatory|source|
core |physical_address|	 addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country
core|nature-of-facility / type |keep="amenity=hospital =clinic 
core|scope-of-service|
core|operation|
core|inpatient-service|health_facility:bed=*
core|ancillary-services|
core |services| 
core|staff|
core|ownership|
core|public-data-source-URL|
core|raw-data-archive-URL|



# Import script

```json
{
    "uuid": "id:uuid=*",
    "upstream_id": "OrganisationID",
    "date_modified": "date_modified",
    "geom": ["Longitude", "Latitude"],
    "attributes": {
        "name": "name=*",
        "source": "source",
        "physical_address": "addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country",
        "nature-of-facility": "nature-of-facility",
        "type": "health_facility:type=*",
        "scope-of-service": "scope-of-service",
        "operation": "operation",
        "inpatient-service": "health_facility:bed=*",
        "ancillary-services": "ancillary-services",
        "services": "amenity:Hospital, Doctors, Dentist, Pharmacy, Health clinic",
        "staff": "staff",
        "ownership": "ownership",
        "public-data-source-URL": "contact:website=*",
        "raw-data-archive-URL": "raw-data-archive-URL",

    }
}
```

[Humanitarian OSM Tags/Humanitarian Data Model](http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags/Humanitarian_Data_Model#Health_Facility)



