Definition of how healthsites establishes a unique identifier enabling defacto universal reference 

# healthsite unique identifier

....


# Flexible data model and import process
A Locality is defined by it’s Domain.   
Domain defines a common theme for the data, for example: Health, Sanitation and Education, 
might be considered as unique domains. 
 
Every Domain is associated with a set of Attributes through a Specification. For example, an 
Attribute ‘name’ can be associated with Health and Education Domains, but for the Health 
Domain, a ‘name’ attribute might have a different set of validators. Values are stored for each 
Specification for a particular Locality. 
 
Data model was inspired by the OpenStreetMap data model that enables users to store 
information about anything. It’s also based on Entity–Attribute–Value model ideas. 
FullTextSearch index has already been implemented, and it enables searching for textual data. 
 
Importing  process is based on similar approach, a user needs to define an attribute mapping 
file for Attributes that are going to be imported. These attributes are defined as either 
mandatory, core or other. We work with organisations to prioritise these and only import 
mandatory and core attributes. 



