Guinea Facilities Loading

# Source

[Source data](https://docs.google.com/spreadsheets/d/144EopvWOxlF8paG2chUQf3PekCjU43ZTOzEh0SMibPM/edit?usp=sharing)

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
mandatory|Center|name	|yes	
core |Type	|type|yes	
core |	Activity| services| yes	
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
other |Region	| |no
other |Adm1 ID| |no	
other |Prefecture| |no	
other |Adm2 ID| |no	
other |Sous Prefecture	| |no
other |Adm3 ID	| |no
other |Place	| |no	
mandatory 	|Lat| geom|yes
mandatory  	|Long| geom|yes	
core |	Address|physical_address| yes	
core | Clinic Website|url	 |yes
other | Location in OSM | | no	
other | Notes | | no	
mandatory| Source of info | data_source	 | yes


# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "ID",
    "geom": ["Lon", "Lat"],
    "attributes": {
        "name": "Center",
        "physical_address": "Place",
        "type": "Type",
        "data_source": "Source"
    }
}
```

# Import status

* **Imported needs QA** - the data has been loaded but someone needs to check it

## Status options

* **Under review** - the data is being reviewed
* **Imported needs QA** - the data has been loaded but someone needs to check it
* **Import completed** - all done here Bruce!
* **Needs update** - there have been updates / improvements to the upstream dataset, so it should be re-imported

