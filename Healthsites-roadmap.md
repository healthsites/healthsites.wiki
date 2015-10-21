# Healthsites roadmap

These are the major milestones planned for healthsites. The user stories are available [here](https://github.com/healthsites/healthsites/issues)

* [Upload tool](https://github.com/healthsites/healthsites/issues/191)

## Upload report

Details:
* Uploader mark
* Data Loading mode Replace Data
* Uploaded on 2015-10-14 17:23:29.256072+00:00
* Finished loading on None


1. Number of created locality is 149.
2. Number of duplicated locality is 0.
3. Number of modified locality is 0.
4. Number of skipped locality is 0.



## Export options

Downloadable in open formats. (.CSV, .JSON..)
* API

Access to health care location data via a documented API

## Location Validation Framework

Every attribute can have one or more associated validators, validator functionality can range from a simple: “email address should look like an email address’ to more complex which even rely on external services like: “check if the Locality address is similar to results returned by external geocoding services” or “check if the telephone number is correct by manually calling the number and verifying”

Due to the nature of validations, most will be executed as a asynchronous tasks, which will as a result create more validation tasks that require user feedback, for example: a Locality similarity validator might detect two similar Localities so a user needs to manually mark one of the similar Localities as duplicate 

LVI calculation will be based on all collected history of changes, validator results, user reputations, ...

## Synchronise with OpenStreetMap 

Import healthsites data from OpenStreetMap and organisations focused on health care, validate and improve the data, then share back to the OpenStreetMap project.
