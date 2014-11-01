South Africa Health Facilities Loading

# Source

[Source data]()

# Concept Mappings

Healthsite Attribute | Name in source data | To be imported?
--------|------|-----------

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

