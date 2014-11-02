Sierra Leone Facilities Loading

# Source

[Source data]()

# Concept Mappings

Healthsite Attribute | Name in source data | To be imported?
--------|------|-----------
upstream_id |	standbytaskforce* | yes
	| Status |
	|Verified |
	|Date|
	|Centre ID|
name	|Center|yes
	|Type|
services|	Activity| yes
	|Org|
	|Capacity (N)|
	|Equipment (R.A.G)|
	|Staff (N)|
	|Doctors|
	|Nurses|
	|Isolation Facility|
	|PPE|
	|Burial Site|
	|Water|
	|Power|
	|Comm.|
	|Date open|
	|Date closed|
	|Province|
	|Adm1 ID|
	|District|
	|Adm2 ID|
	|Place|
	|Adm3|
geom	|Lat|yes
geom	|Long|yes
physical_address|	Address| yes
	|Contact Person| no
contact_details |	Phone_Fax 
	|Cellph provider|
contact_details	|Email|
url	| Clinic Website |
	| Location in OSM | no
	| Notes | no
	| Source of info | no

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

