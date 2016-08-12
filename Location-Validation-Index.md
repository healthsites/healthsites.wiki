
![healthsites-location-validation-process-2](https://cloud.githubusercontent.com/assets/38838/17620836/045ea91a-6087-11e6-8ec6-e471a041cb19.png)


We differentiate ourselves from other great open data projects like OpenStreetMap, Ushahidi, Sahana by our design philosophy: Focus on the long term continued curation and validation of data for a single domain (i.e. healthsites) and then exchange and share data freely with other initiatives. So for example we will import healthsite data from OpenStreetMap, validate and improve the data, then push it back to the OpenStreetMap project. We will use a reputation system where each site is awarded points that speak to the credibility of the data at that site. Points are awarded based on interactions with the site, and lost when no interactions occur. For example if 100 people validate a site as being correct over a year, we will score the data highly. If nobody validates a site over a time period, it may lose credibility points. Validators will be pluggable and we invite software developers to create new validators.

## Planned features

* Every attribute can have one or more associated validators, validator functionality can range from a simple: “email address should look like an email address’ to more complex which even rely on external services like: “check if the Locality address is similar to results returned by external geocoding services” or “check if the telephone number is correct by manually calling the number and verifying”
* Due to the nature of validations, most will be executed as a asynchronous tasks, which will as a result create more validation tasks that require user feedback, for example: a Locality similarity validator might detect two similar Localities so a user needs to manually mark one of the similar Localities as duplicate
* LVI calculation will be based on all collected history of changes, validator results, user reputations, ...