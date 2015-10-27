South Africa Health Facilities Loading

# Source

[Source data]()

# Additional source

* hospitals.code4sa.org
* https://data.code4sa.org/widgets/ft5b-smjr

This data needs to be mapped and loaded


# Concept Mappings

Data import validation rules:

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Name in source data | Healthsite Attribute |  To be imported?
-------|--------|------|-----------
other| _num	|upstream_id|yes
other| _widgetName|-----------|no	
other| _source|data_source|yes
other| _resultNumber |-----------|no
mandatory| _pageUrl | url	 | yes
mandatory| name	|name	| yes
core| services| services	| yes
core| physical_address	|physical_address| yes
core| contact_details	| contact_details | yes (strip 'Primary Number:  0' ADD '+27' >31 332 2111)
mandatory| lat|geom|yes	
mandatory| lon|geom|yes
mandatory |--------- |	Date_modified (system to generate) |	yes


# Mapping JSON

```json
{
    "uuid": "uuid",
    "upstream_id": "_num",
    "geom": ["lon", "lat"],
    "attributes": {
        "services": "services",
        "contact_details": "contact_details",
        "physical_address": "physical_address",
        "name": "name",
        "url": "_pageUrl",
        "data_source": "_source"
    }
}

```
# Management Command

```bash
scripts/manage.sh import_csv Health ZA_sites /home/web/data_for_import/sa-health-sites.csv /home/web/data_for_import/sa-health-sites.json
```

