Sierra Leone Facilities Loading

# Source

[Source data](https://docs.google.com/spreadsheets/d/1Nz48Ig3ISEKd3H_bF0YZibYROKMihVUe-ncmDjn-4Fs/edit?usp=sharing)

# Concept Mappings

Data import validation rules:

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Name in source data | Healthsite Attribute |  To be imported?
-------|--------|------|-----------
other | country | | no
other | Status | | no
other |Verified | | no
other |Date entered| Date| no
mandatory |Date  modified|Date_modified (system to generate) | yes
other |Centre ID| | no
mandatory|name	|Center|yes
core |type	|Type|yes
core |services|	Activity| yes
other |Org| | no
other |Capacity (N)| |no
other |Equipment (R.A.G)| |no
other |Staff (N)| |no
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
other |Province| |no
other |Adm1 ID| |no
other |District| |no
other |Adm2 ID| |no
other |Place| |no
other |Adm3| |no
mandatory | geom	|Lat|yes
mandatory  | geom	|Long|yes
core |physical_address|	Address| yes
core |Contact Person| | no
core |contact_details |	Phone_Fax | yes
core|contact_detail2	|Cellph provider|yes
core |contact_detail3	|Email|yes
core |url	| Clinic Website |yes
other | Location in OSM | | no
other | Notes | | no
mandatory | upstream_id	| Source of info | yes

# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "Source of info",
    "geom": ["Long", "Lat"],
    "datetime": ["datetime"],
    "attributes": {
        "services": "Activity",
        "contact_details": "Phone_Fax",
        "contact_detail2": "Cellph provider",
        "contact_detail3": "Email",
        "physical_address": "Address",
        "name": "Centre",
        "url": "Clinic Website",
        "type": "Type",
        "services": "Activity",
        "url": "Clinic Website",

    }
}
```
# Management Command  - AMEND*

```bash
scripts/manage.sh import_csv Health testsource /home/web/data_for_import/sa-health-sites.csv /home/web/data_for_import/sa-health-sites.json
```

