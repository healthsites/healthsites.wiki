

Health facilities in Nigeria

# Source

[Source data](http://nmis.mdgs.gov.ng/download)

[Health_Mopup_and_Baseline_NMIS_Facility](https://docs.google.com/spreadsheets/d/1x6PBuw01EMgJ9wTLCEJRvTp99bzYFmUkxoFnG6YqCpE/edit?usp=sharing)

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
other | date_of_survey| date_entered | no	
mandatory |Date  modified|date_modified (system to generate) | yes
other |facility_id| upstream_id | yes	
mandatory|facility_name|name	|yes	
core |facility_type_display	|type|yes	
*core |	Activity| services| yes	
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
mandatory 	|latitude| geom|yes
mandatory  	|longitude| geom|yes	
*core |	Address|physical_address| yes
*core | Clinic Website|url	 |yes	
other | Notes | | no
**mandatory| Source of info | data_source	 | yes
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

* not available
** URL = http://nmis.mdgs.gov.ng/download NAME = Health_Mopup_and_Baseline_NMIS_Facility

# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "facility_id",
    "geom": ["longitude", "latitude"],
    "attributes": {
        "name": "facility_name",
        "type": "facility_type_display",
        "data_source": "Source of info"
    }
}
# Management Command

```bash
scripts/manage.sh import_csv Health sbtf_liberia /home/web/data_for_import/liberia.tsv /home/web/data_for_import/liberia.json --tabs
```