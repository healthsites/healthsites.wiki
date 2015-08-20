Guinea Facilities Loading

# Source

[Source data request](https://sobanukirwa.rw/request/health_care_location_details_for)

[Source data google doc](https://docs.google.com/spreadsheets/d/11q2hmFxIu3x6DtVekE2NIx3MZkCIwXkeIw21jn8nw5Y/edit#gid=1528637946) - Google doc




```

# Concept Mappings

Data import validation rules:

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Name in source data | Healthsite Attribute |  To be imported?
-------|--------|------|-----------
mandatory| http://moh.gov.rw | data_source	 | yes
mandatory |Date  modified|date_modified (system to generate) | yes
mandatory|Health Facility|name	|yes
mandatory 	|Lat| geom|yes
mandatory  	|Lon| geom|yes
core |	District|physical_address| yes	


# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "ID",
    "geom": ["Lon", "Lat"],
    "attributes": {
        "name": "Health Facility",
        "physical_address": "Address",
        "http://moh.gov.rw": "Source of info"
    }
}

```
# Management Command

```bash
scripts/manage.sh import_csv Health foi_rwanda /home/web/data_for_import/rwanda.tsv /home/web/data_for_import/rwanda.json --tabs
```