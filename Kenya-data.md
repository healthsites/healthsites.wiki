# Source

[Kenya data](https://docs.google.com/spreadsheets/d/1Fk_kDY60fmNGVa_9_2gJlZBuS7qHBVJ7cvmdBLCjPeU/edit?usp=sharing)

[Kenya Open data] (https://www.opendata.go.ke/view/4enn-tj9d)

# Concept Mappings

Data import validation rules:

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Name in source data | Healthsite Attribute |  To be imported?
-------|--------|------|-----------
other | Country | | no
other | Status | | no
other |Verified | | no
other | Date| date_entered | no    
mandatory |Date  modified|date_modified (system to generate) | yes
other |Centre ID| upstream_id | yes    
mandatory|Facility Name|name    |yes    
core |Facility Type NAME    |type|yes    
core |    ...| services| no   
other |Org| | no    
other |Capacity (N)| |no
other |Equipment (R.A.G)| |no    
other |Staff (N)| |no
other |Doctors| |no
other |Nurses| |no    
other |Isolation Facility| |no
other |PPE| |no
other |Burial Site| |no    
other |Water| |no
other |Power| |no
other |Comm.| |no    
other |Date open| |no
other |Date closed| |no    
other |Region    | |no
other |Adm1 ID| |no    
other |Prefecture| |no    
other |Adm2 ID| |no    
other |Sous Prefecture    | |no
other |Adm3 ID    | |no
other |Place    | |no    
mandatory     |Geolocation| geom|yes
mandatory      |Geolocation| geom|yes    
core |    LOCATION|physical_address| yes    
core | ...|url     |no
other | Location in OSM | | no    
other | Notes | | no    
mandatory| Source of info | data_source     | yes


# Mapping JSON

```json
{
    "uuid": "uuid",
    "upstream_id": "ID",
    "geom": ["Geolocation"],
    "attributes": {
        "name": "Facility Name",
        "type": "Facility Type NAME",
        "physical_address": "LOCATION",
        "https://www.opendata.go.ke/view/4enn-tj9d": "Source of info"
    }
}
```
# Management Command

```bash

```