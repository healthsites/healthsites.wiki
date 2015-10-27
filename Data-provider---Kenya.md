# Source

[Kenya data](https://docs.google.com/spreadsheets/d/1SjGGbfCI8OgIMy6nTDLs9QizXtseyTsmgDD_mt8kAMo/edit?usp=sharing)


# Mapping JSON

```json
{
    "uuid": "uuid",
    "upstream_id": "ID",
    "geom": ["Lon", "Lat"],
    "attributes": {
        "name": "Facility Name",
        "type": "Facility Type NAME",
        "physical_address": "LOCATION",
        "data_source": "Source of info"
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