Sierra Leone Facilities Loading

# Source

[Source data](https://docs.google.com/spreadsheets/d/1Nz48Ig3ISEKd3H_bF0YZibYROKMihVUe-ncmDjn-4Fs/edit?usp=sharing)

# Concept Mappings

validation | Name in source data | Healthsite Attribute |  To be imported?
-------|--------|------|-----------
optional | country | | no
optional | Status | | no
optional |Verified | | no
compulsory |Date entered| Date| yes
compulsory |Date  modified|Date_modified | yes
optional |Centre ID| | no
compulsory|name	|Center|yes
optional |type	|Type|yes
optional |services|	Activity| yes
optional |Org| | no
optional |Capacity (N)| |no
optional |Equipment (R.A.G)| |no
optional |Staff (N)| |no
optional |Doctors| |no
optional |Nurses| |no
optional |Isolation Facility| |no
optional |PPE| |no
optional |Burial Site| |no
optional |Water| |no
optional |Power| |no
optional |Comm.| |no
optional |Date open| |no
optional |Date closed| |no
optional |Province| |no
optional |Adm1 ID| |no
optional |District| |no
optional |Adm2 ID| |no
optional |Place| |no
optional |Adm3| |no
compulsory| geom	|Lat|yes
compulsory | geom	|Long|yes
optional |physical_address|	Address| yes
optional |Contact Person| | no
optional |contact_details |	Phone_Fax | yes
optional |contact_detail2	|Cellph provider|yes
optional |contact_detail3	|Email|yes
optional |url	| Clinic Website |yes
optional| Location in OSM | | no
optional| Notes | | no
compulsory | upstream_id	| Source of info | yes

# Mapping JSON - AMEND*

```json
{
    "uuid": "uuid",
    "upstream_id": "Source of info",
    "geom": ["Long", "Lat"],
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

