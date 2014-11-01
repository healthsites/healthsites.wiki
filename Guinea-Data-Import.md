South Africa Health Facilities Loading

# Source

[Source data]()

# Concept Mappings

Healthsite Attribute | Name in source data | To be imported?
--------|------|-----------
Country	
Status	
Verified	
Date	
Center ID	
Center	
Type	
Activity	
Org	
Capacity (N)	
Equipment (R.A.G)	
Staff (N)	
Doctors	
Nurses	
Isolation Facility	
PPE	
Burial Site	
Water	
Power	
Comm.	
Date open	
Date closed	
Region	
Adm1 ID	Prefecture	
Adm2 ID	Sous Prefecture	
Place	
Lat	
Long	
Address	Clinic Website	
Location in OSM	Notes	
Source of info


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
    "upstream_id": "Center ID",
    "geom": ["Long", "Lat"],
    "attributes": {
        "services": "Activity",
        "physical_address": "Address",
        "name": "Center",
        "url": "Clinic Website"
    }
}

```
# Management Command

```bash
scripts/manage.sh import_csv Health testsource /home/web/data_for_import/guinea.csv /home/web/data_for_import/guinea.json
```
