# Healthsites data import validation rules

* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

# Mandatory

Validation | Healthsite Attribute 
-------|--------
mandatory |date_modified
mandatory|name	
mandatory | geom	(Lat/Long)
mandatory  | source	

 
# Core
validation  | Healthsite Attribute 
-------|--------
core |physical_address
core|nature-of-facility
core |type	
core|scope-of-service
core|operation
core|inpatient-service
core|ancillary-services
core |services
core|staff
core|ownership
core|public-data-source-URL
core|raw-data-archive-URL



# Other
validation | Healthsite Attribute 
-------|--------
other |contact_person
other |phone 
other|mobile	
other|email	
other |url	
other |  country
other |  Status
other | Verified
other |Date entered
other |Centre ID
other |Org
other |Capacity (N) 
other |Equipment (R.A.G) 
other | Staff (N)
other |Doctors 
other | Nurses
other | Isolation Facility
other | PPE
other | Burial Site
other |Water 
other |Power 
other |Comm. 
other |Date open 
other |Date closed 
other |Province 
other |Adm1 ID 
other |District 
other |Adm2 ID 
other | Place
other | Adm3
other |  Location in OSM
other |   Notes
