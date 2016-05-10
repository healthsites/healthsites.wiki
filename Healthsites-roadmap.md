# Healthsites roadmap

These are the major milestones planned for healthsites. The user stories are [here](https://github.com/healthsites/healthsites/issues)

![healthsites io-roadmap1](https://cloud.githubusercontent.com/assets/38838/15142684/14db7d3c-169e-11e6-8078-36c0b9ca8b1b.png)
![healthsites io-roadmap](https://cloud.githubusercontent.com/assets/38838/14965220/0fae7670-10a4-11e6-8ff9-b5c11f8ed00a.png)


## Upload report

Definition of the updates made to the locations

## Export options

*Downloadable in open formats. (.CSV, .JSON..)
*Access to health care location data via a documented API

## Location Validation Framework

Every attribute can have one or more associated validators, validator functionality can range from a simple: “email address should look like an email address’ to more complex which even rely on external services like: “check if the Locality address is similar to results returned by external geocoding services” or “check if the telephone number is correct by manually calling the number and verifying”

Due to the nature of validations, most will be executed as a asynchronous tasks, which will as a result create more validation tasks that require user feedback, for example: a Locality similarity validator might detect two similar Localities so a user needs to manually mark one of the similar Localities as duplicate 

LVI calculation will be based on all collected history of changes, validator results, user reputations, ...

![healthsites io-validation-framework](https://cloud.githubusercontent.com/assets/38838/13633240/b763b0d6-e5e5-11e5-8306-2f3e3783c124.png)


## Synchronise with OpenStreetMap 

Import healthsites data from OpenStreetMap and organisations focused on health care, validate and improve the data, then share back to the OpenStreetMap project.
