# Mandatory

Data import validation rules:
* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

Validation | Healthsite Attribute | Name in source data  |  To be imported?
-------|--------|------|-----------
mandatory |date_modified|Date_modified (system to generate) | yes
mandatory|name	|Center|yes
mandatory | geom	|Lat|yes
mandatory  | geom	|Long|yes

 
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

# Core attributes from OSM
validation  | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |type	|type|yes
core |services|	...?| yes
core |physical_address|	housenumber, street, ward, postal_code,  city, country| yes
core |contact_person|...? | no
core |phone |	phone | yes
core|mobile	|...?|yes
core |email	|email|yes
core |url	| ...? |yes

# Other attributes from OSM
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
other |  UUID| id:uuid| yes
other |  Official Name|  registry_name=*| yes
other |  Operating_Organization_Name| operator=*| yes
other |  Operating_Organization_Type values| operator:type=| yes
other |  UUID| id:uuid| yes
other |  UUID| id:uuid| yes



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