Sierra Leone Facilities Loading

# Source

[Source data](https://docs.google.com/spreadsheets/d/1Nz48Ig3ISEKd3H_bF0YZibYROKMihVUe-ncmDjn-4Fs/edit?usp=sharing)

# Concept Mappings

Healthsite Attribute | Name in source data | To be imported?
--------|------|-----------
upstream_id |	standbytaskforce* | yes
	| Status |no
	|Verified |no
	|Date|no
	|Centre ID|no
name	|Center|yes
	|Type|
services|	Activity| yes
	|Org|no
	|Capacity (N)|no
	|Equipment (R.A.G)|no
	|Staff (N)|no
	|Doctors|no
	|Nurses|no
	|Isolation Facility|no
	|PPE|no
	|Burial Site|no
	|Water|no
	|Power|no
	|Comm.|no
	|Date open|no
	|Date closed|no
	|Province|no
	|Adm1 ID|no
	|District|no
	|Adm2 ID|no
	|Place|no
	|Adm3|no
geom	|Lat|yes
geom	|Long|yes
physical_address|	Address| yes
	|Contact Person| no
contact_details |	Phone_Fax 
	|Cellph provider|no
contact_details	|Email|
url	| Clinic Website |
	| Location in OSM | no
	| Notes | no
upstream_id	| Source of info | yes

# Mapping JSON - AMEND*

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
# Management Command  - AMEND*

```bash
scripts/manage.sh import_csv Health testsource /home/web/data_for_import/sa-health-sites.csv /home/web/data_for_import/sa-health-sites.json
```

