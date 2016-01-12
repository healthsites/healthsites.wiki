
# Data source

[Source data](https://docs.google.com/spreadsheets/d/1eH5kwrxazQgqvjQM_b8D6dFycb-RBnafDM5R2L3BRnU/edit?usp=sharing)

https://data.hdx.rwlabs.org/dataset/health-facilities-in-guinea-liberia-mali-and-sierra-leone

```json
{
    "uuid": "uuid",
    "upstream_id": "ID",
    "geom": ["Lon", "Lat"],
    "attributes": {
        "name": "STRUCTURE",
        "physical_address": "REGION",
        "type": "TYPE",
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