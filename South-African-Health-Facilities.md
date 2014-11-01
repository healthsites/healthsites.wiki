South Africa Health Facilities Loading

# Source

[Source data]()

# Concept Mappings

Healthsite Attribute | Name in source data | To be imported?
--------|------|-----------
upstream_id | _num | Yes
 | _widgetName | No
 | _source | No
 | _resultNumber | No
url | _pageUrl | Yes
name | name | Yes
services | services | Yes
physical_address | physical_address | Yes
contact_details | contact_details | Yes
 | gps | No
 | lat_string | No
 | lon_string | No
geom | lat | Yes
geom | lon | Yes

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
        "url": "_pageUrl"
    }
}
```
# Management Command

```bash
scripts/manage.sh import_csv Health testsource /home/web/data_for_import/sa-health-sites.csv /home/web/data_for_import/sa-health-sites.json
```

