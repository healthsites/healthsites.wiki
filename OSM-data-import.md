See [Core attributes page](Core-attributes-for-Health-facilities)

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

Validation | Healthsite Attribute | Name in OSM  |  Name in source data |  To be imported?
-------|--------|------|-----------|-----------
mandatory | geom	||Lat|yes
mandatory  | geom	||Long|yes
mandatory|name||------|-yes
core |physical_address|	 addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country|------|yes
core|nature-of-facility||------|yes
core |type	||------|yes
core|scope-of-service||------|yes
core|operation||------|yes
core|inpatient-service|health_facility:bed=*|------|yes
core|ancillary-services||------|yes
core |services|amenity:Hospital, Doctors, Dentist, Pharmacy, Health clinic| Activity| yes
core|staff||------|yes
core|ownership||------|yes
core|public-data-source-URL||------|yes
core|raw-data-archive-URL||------|yes
mandatory|source||------|yes


# Import script

```json
{
    "uuid": "id:uuid=*",
    "upstream_id": "OrganisationID",
    "geom": ["Longitude", "Latitude"],
    "attributes": {
        "name": "name=*",
        "physical_address": "addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country",
        "type": "health_facility:type=*",
        "phone": "Phone",
        "data_source": "Source",
        "nature-of-facility": "nature-of-facility",
        "scope-of-service": "scope-of-service",
        "operation": "operation",
        "inpatient-service": "health_facility:bed=*",
        "ancillary-services": "ancillary-services",
        "services": "amenity:Hospital, Doctors, Dentist, Pharmacy, Health clinic",
        "staff": "staff",
        "ownership": "ownership",
        "public-data-source-URL": "contact:website=*",
        "raw-data-archive-URL": "raw-data-archive-URL",
        "source": "source",

    }
}
```

[Humanitarian OSM Tags/Humanitarian Data Model](http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags/Humanitarian_Data_Model#Health_Facility)

# Mandatory attributes from OSM
validation  | Name in source data | Healthsite Attribute |   To be imported?
-------|--------|------|-----------
mandatory| Source of info | source	 | yes
mandatory |Date  modified|date_modified (system to generate) | yes
mandatory|Center|name	|yes
mandatory 	|Lat| geom|yes
mandatory  	|Long| geom|yes
mandatory| Source of info | data_source	 | yes

# Core attributes from OSM
validation  | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |type	|health_facility:type*|yes
core |services|	amenity:baby_hatch, clinic, dentist, doctors, hospital, nursing_home, pharmacy, veterinary| yes
core |physical_address|	 addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country| yes
core |contact_person|...? | no
core |phone |	contact:phone=* | yes
core|mobile	|...?|yes
core |email	| contact:email=*|yes
core |url	| contact:website=* |yes

# Other attributes from OSM
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
other |  UUID| id:uuid| yes
other |  Official Name|  registry_name=*| yes
other |  Operating_Organization_Name| operator=*| yes
other |  Operating_Organization_Type values| operator:type=*| yes
other | Location in OSM | | no
other | Notes | | no


# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "id:uuid",
    "geom": ["Long", "Lat"],
    "attributes": {
        "name": "Center",
        "source": "source",
        "Official Name": "registry_name",
        "Operating_Organization_Name": "operator",
        "Operating_Organization_Type values": "operator:type=",
        "services": "amenity:baby_hatch, clinic, dentist, doctors, hospital, nursing_home, pharmacy, veterinary",
        "type": "health_facility:type*",
        "physical_address": "addr:housenumber, housename, street, place, postcode, city, country, street, ward, postal_code, city, country",
        "phone": "contact:phone=*",
        "email": "contact:email=*",
        "url": "contact:website=*",
        "data_source": "data_source",
        "date_modified": "Date modified",
        "Notes": "description"
    }
}
```



