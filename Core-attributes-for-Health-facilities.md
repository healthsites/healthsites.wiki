Data import validation rules:

Data import validation rules:
* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import


# Potential top 10 attribute list
This list was shared by the International Hospital Federation

1. Geo localization of the facility (GPS coordinate)
1. Name of the facility local name and in English
1. Nature of facility: clinic without beds, clinic with beds, first referral hospital, second referral hospital or General hospital, tertiary level including University hospital
1. Scope of service : all type of services, specialized care, general acute care, rehabilitation care, old age/hospice care.
1. Operation : 24/24 &7/7 ; open only during business hours ; other (specify)
1. Inpatient service: Number of full time beds, member of part time beds
1. Ancillary services : Operating theater, laboratory, imaging equipment, intensive care unit, Emergency department
1. Activities : medicine and medical specialties, surgery and surgical specialties, Maternal and women health, pediatric care, mental health, geriatric care, social care
1. Staff: X full time equivalent doctors and Y full time equivalent Nurse
1. Ownership: public, private not for profit, private commercial


Validation | Healthsite Attribute | Name in OSM  |  Name in source data |  To be imported?
-------|--------|------|-----------|-----------
mandatory | geom	||Lat|yes
mandatory  | geom	||Long|yes
mandatory|name||------|-yes
core|nature-of-facility||------|yes
core|scope-of-service||------|yes
core|operation||------|yes
core|inpatient-service||------|yes
core|ancillary-services||------|yes
core |services|| Activity| yes
core|staff||------|yes
core|ownership||------|yes
core|public-data-source-URL||------|yes
core|raw-data-archive-URL||------|yes
mandatory|source||------|yes

# Import script

```json
{
    "uuid": "uuid",
    "upstream_id": "OrganisationID",
    "geom": ["Longitude", "Latitude"],
    "attributes": {
        "name": "name",
        "physical_address": "Address1",
        "type": "OrganisationType",
        "phone": "Phone",
        "data_source": "Source",
        "nature-of-facility": "nature-of-facility",
        "scope-of-service": "scope-of-service",
        "operation": "operation",
        "inpatient-service": "inpatient-service",
        "ancillary-services": "ancillary-services",
        "services": "services",
        "staff": "staff",
        "ownership": "ownership",
        "public-data-source-URL": "public-data-source-URL",
        "raw-data-archive-URL": "raw-data-archive-URL"
        "source": "source",

    }
}
```

[Humanitarian OSM Tags/Humanitarian Data Model](http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags/Humanitarian_Data_Model#Health_Facility)

# Mandatory


Validation | Healthsite Attribute | Name in source data  |  To be imported?
-------|--------|------|-----------
mandatory |date_modified|Date_modified (system to generate) | NA
mandatory|name	|Center|yes
mandatory | geom	|Lat|yes
mandatory  | geom	|Lon|yes
mandatory  | source	||yes

 
# Core
validation  | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |type	|Type|yes
core |services|	Activity| yes
core |physical_address|	Address| yes
core |contact_person| | no
core |phone |	Phone_Fax | yes
core|mobile	|mobile|yes
core |email	|Email|yes
core |url	| Clinic Website |yes
core|nature-of-facility|------|yes
core|operation|------|yes
core|inpatient-service|------|yes
core|ancillary-services|------|yes
core|staff|------|yes
core|ownership|------|yes


# Other
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
other |  | country| no
other |  |Status| no
other | | Verified| no
other |date | Date entered| no
other || Centre ID| no
other ||Org| no
other ||Capacity (N) |no
other ||Equipment (R.A.G) |no
other || Staff (N)|no
other ||Doctors |no
other || Nurses|no
other || Isolation Facility|no
other || PPE|no
other || Burial Site|no
other ||Water |no
other ||Power |no
other ||Comm. |no
other ||Date open |no
other ||Date closed |no
other ||Province |no
other ||Adm1 ID |no
other ||District |no
other ||Adm2 ID |no
other || Place|no
other || Adm3|no
other |  |Location in OSM | no
other |  | Notes| no




# WASH focused core attributes
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |	| Ownership of the water point |yes
core |	| Is there a WASH committee organized? |yes
core |	| Type of water point |yes
core |	| Does the water point have a storage tank |yes
core |	| Was a water quality test conducted? |yes
core |	| Date test conducted |yes
core |	| Was the source approved for drinking purposes? |yes
core |	| Name of verifier |yes
core |	| Date verified |yes
