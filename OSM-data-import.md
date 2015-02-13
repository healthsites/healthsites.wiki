# OSM reference
http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags/Humanitarian_Data_Model#Health_Facility

Data import validation rules:
* mandatory - don't import data unless data present
* core - optional but import if available
* other - don't import

# Mandatory attributes from OSM
validation  | Name in source data | Healthsite Attribute |   To be imported?
-------|--------|------|-----------
mandatory| Source of info | data_source	 | yes
mandatory |Date  modified|date_modified (system to generate) | yes
mandatory|Center|name	|yes
mandatory 	|Lat| geom|yes
mandatory  	|Long| geom|yes
mandatory| Source of info | data_source	 | yes

# Core attributes from OSM
validation  | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
core |type	|health_facility:type*|yes
core |services|	amenity:baby_hatch, clinic, dentist, doctors, hospital, nursing_home, pharmacy, veterinary| yes
core |physical_address|	 addr:housenumber=*, addr:housename,  addr:street=*, addr:place, addr:postcode, addr:city, addr:country, street, ward, postal_code,  city, country| yes
core |contact_person|...? | no
core |phone |	contact:phone=* | yes
core|mobile	|...?|yes
core |email	| contact:email=*|yes
core |url	| contact:website=* |yes

# Other attributes from OSM
validation | Healthsite Attribute | Name in source data |   To be imported?
-------|--------|------|-----------
other |  UUID| id:uuid| yes
other |  Official Name|  registry_name=*| yes
other |  Operating_Organization_Name| operator=*| yes
other |  Operating_Organization_Type values| operator:type=*| yes
other | Location in OSM | | no
other | Notes | | no


# Mapping JSON 

```json
{
    "uuid": "uuid",
    "upstream_id": "id",
    "geom": ["Long", "Lat"],
    "attributes": {
        "name": "Center",
        "Official Name": "registry_name",
        "Operating_Organization_Name": "operator",
        "Operating_Organization_Type values": "operator:type=",
        "services": "Activity",
        "type": "Type",
        "physical_address": "Address",
        "phone": "phone",
        "email": "Email",
        "url": "Clinic Website",
        "data_source": "data_source"
        "date_modified": "Date modified"
        "Location in OSM": "??????"
        "Notes": "??????""
    }
}
```



