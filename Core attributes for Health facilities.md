# Mandatory

Data import validation rules:
* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Healthsite Attribute | Name in source data  |  To be imported?
-------|--------|------|-----------
mandatory |Date  modified|Date_modified (system to generate) | yes
mandatory|name	|Center|yes
mandatory | geom	|Lat|yes
mandatory  | geom	|Long|yes
mandatory | upstream_id	| Source of info | yes
 
# Core
validation  | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |type	|Type|yes
core |services|	Activity| yes
core |physical_address|	Address| yes
core |Contact Person| | no
core |contact_details |	Phone_Fax | yes
core|contact_detail2	|Cellph provider|yes
core |contact_detail3	|Email|yes
core |url	| Clinic Website |yes

# Other
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
other |  | country| no
other |  |Status| no
other | | Verified| no
other |Date | Date entered| no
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