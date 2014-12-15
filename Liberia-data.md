Liberia Facilities Loading

# Source

Health locations
[Source data](https://data.hdx.rwlabs.org/dataset/health-facilities-liberia-oct-2014)

WASH
[Source data](http://wash-liberia.org/data-maps/)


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
other |Staff | |no	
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
other |District| |no	
other |Adm2 ID| |no
other |Adm3| |no	
other |Place| |no	
mandatory 	|Lat| geom|yes
mandatory  	|Long| geom|yes	
core |	Address|physical_address| yes
core | Clinic Website|url	 |yes	
other | Notes | | no
mandatory| Source of info | data_source	 | yes
other | Location in OSM | | no
other | MTI: Zone | | no	
other | MTI: Zonal Facility | | no	
other | UN Team	 | | no
other | UN Site No | | no	
other | UN site name | | no	
other | UTM	 | | no
other | UN Gr	 | | no
other | UNMIL Grid | | no	
other | UNMIL Grid New | | no



# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "Center ID",
    "geom": ["Long", "Lat"],
    "attributes": {
        "name": "Center",
        "services": "Activity",
        "type": "Type",
        "physical_address": "Address",
        "email": "Email",
        "url": "Clinic Website",
        "data_source": "Source of info"
    }
}
```

# Management Command

```bash
scripts/manage.sh import_csv Health sbtf_libera /home/web/data_for_import/glrlsl_liberia.tsv /home/web/data_for_import/liberia.json --tabs
```

