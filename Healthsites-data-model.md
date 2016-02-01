This page describes the concepts and workflows associated with healthsites.


# Features

## Collaborative user feedback

Social authentication backend enables users to login using external services like OpenStreetMap OAuth or Google/Facebook/Twitter. Authenticated users can make changes to existing, or create new, healthcare location data.

## Planned features:

* Track user activity and validate contributions, use accumulated ‘points’ as a social currency to start building a network of reputations.
* Network of reputation will serve as a basis for calculating Locality Validity Index (LVI) - key indicator of a Locality information quality.
* Enable user to define “areas of local knowledge” - contributions in those areas will contribute more to the LVI.
* Location Validation Framework

## Planned features:

Every attribute can have one or more associated validators, validator functionality can range from a simple: “email address should look like an email address’ to more complex which even rely on external services like: “check if the Locality address is similar to results returned by external geocoding services” or “check if the telephone number is correct by manually calling the number and verifying”
Due to the nature of validations, most will be executed as a asynchronous tasks, which will as a result create more validation tasks that require user feedback, for example: a Locality similarity validator might detect two similar Localities so a user needs to manually mark one of the similar Localities as duplicate
LVI calculation will be based on all collected history of changes, validator results, user reputations, ...
Flexible data model and import process

## A Locality is defined by its Domain. 	
Domain defines a common theme for the data, for example: Health, Sanitation and Education, might be considered as unique domains.

## Healthsites attributes

Every Domain is associated with a set of Attributes through a Specification. For example, an Attribute ‘name’ can be associated with Health and Education Domains, but for the Health Domain, a ‘name’ attribute might have a different set of validators. Values are stored for each Specification for a particular Locality.

Definition of the [healthsites attributes](https://github.com/healthsites/healthsites/wiki/Healthsite-attributes

## Data model
The data model was inspired by the OpenStreetMap data model that enables users to store information about anything. It’s also based on Entity–Attribute–Value model ideas. FullTextSearch index has already been implemented, and it enables searching for textual data.

Importing  process is based on similar approach, a user needs to define an attribute mapping file for Attributes that are going to be imported. These attributes are defined as either mandatory, core or other. We work with organisations to prioritise these and only import mandatory and core attributes.

## Clustered location rendering

As we expect a lot of data, we opted for server based clustering approach. First of all we have full control of what actually gets clustered, as some search queries might return a lot of data, or some data is only visible for certain users. Clustered rendering minifies amount of data transfer between client and the server, which is nice for areas with limited connectivity or slow ‘mobile data plans’.