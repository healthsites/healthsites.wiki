https://www.hotosm.org/updates/mapping-of-emergency-health-data-in-senegal/

OpenStreetMap Senegal and Healthsites.io will be mapping 197 hospitals in Senegal...and maybe more. We will update the data on the emergency health services available at these facilities. 

The work will compare the open data saved to OpenStreetMap with the datasets developed by the WHO KEMRI-Wellcome Research Program in 2018.  This will enable in-country analysis of the healthcare facilities available to support the COVID-19 outbreak. 

With no in-person visits to facilities, mappers will contact doctors at each facility to confirm the scope of services available. The data will then be shared and validated by the Senegalese Red Cross and others in the Health sector.

## Objectives

Accurate emergency health facility data

**'Definition of the scope, service provision capacities, laboratory capacities, and optimal catchment populations for emergency hospital care should be a priority.'** - [Access to emergency hospital care provided by the public sector in sub-Saharan Africa in 2015: a geocoded inventory and spatial analysis](https://www.thelancet.com/journals/langlo/article/PIIS2214-109X(17)30488-6/fulltext)

* [A rapid and reproducible picture of open access health facility data in Africa to support the COVID-19 response [version 1; peer review: awaiting peer review]](https://wellcomeopenresearch.org/articles/5-157/v1)

## Open development
Healthsites interprets Open development in a number of ways.

* We invite stakeholders in the health cluster to share baseline health facility under an open data license.
* We invite specialists to share user stories, participatory video that communicate emergency health needs in parts of the world where service is poor.
* We invite National statistics offices to work with us in the open to share baseline data.


## User stories

Example: As a < type of user >, I want < some goal including health facility attributes > so that < some reason >.

### Epidemiologist

1. As an epidemiologist I want to know where the **diagnostic services** are so that I can perform **clinical_pathology and sample analysis**.
1. As an epidemiologist I want to know which facilities have **isolation rooms** so that I can **reduce transmission of a disease**
1. As an epidemiologist I want to know which health facilities have **ventilators** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know which health facilities have **ICU beds** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know the **number of Doctors and nurses** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to know the **number of hospital beds** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to identify the presence of a COVID19-TEST-Facility in my facility so that people can find me and do the test. (this tag is not yet available in OSM)

![healthsites-senegal-bed-data](https://user-images.githubusercontent.com/38838/117428948-d4476980-af26-11eb-9e2d-0497c723f434.png)
![healthsites-senegal-ICU-data](https://user-images.githubusercontent.com/38838/117428953-d5789680-af26-11eb-8dfb-88b0ac8ee3fe.png)
![healthsites-senegal-operating-theatre-data](https://user-images.githubusercontent.com/38838/117428957-d5789680-af26-11eb-8aaa-b5101fe7ec0c.png)

### Maternity care

1. As a pregnant mom I would like to know if a facility has a well staffed **operating theatre** should I need a C-section. 
1. As a mother with a newborn baby that has health issues I would like to know if a facility has **Paediatric surgery** so that I can give my baby the best care possible.
1. As a mother with a newborn baby that has health issues I would like to know if a facility has** NICU or neonatal unit or  Providers skilled in emergency obstetric and newborn care (EmONC)** so that I can give my baby the best care possible. 
1. As a pregnant mom preparing for birth I would like to visit a facility with an **ultrasound** so that I can give my baby the best care possible.

![healthsites-senegal-travel-time](https://user-images.githubusercontent.com/38838/117428959-d5789680-af26-11eb-890b-342437c52342.png)
![healthsites-senegal-ultrasound-data](https://user-images.githubusercontent.com/38838/117428962-d6112d00-af26-11eb-95b0-222835f8c3a3.png)

### Road accidents and other emergencies

1. As a citizen responding to a road accident I want to know where the nearest emergency facility is so that I can take the person I’m helping to the right facility
1. As a emergency care specialist I want to make use of an ultrasound to correctly diagnose a condition so that the patient can be referred correctly for the appropriate care


[Human Centered Design to drive the development of baseline health facility data with Healthsites](https://www.missingmaps.org/blog/2020/05/29/a-year-of-blogs/)

### Emergency health attributes

https://wiki.openstreetmap.org/wiki/Global_Healthsites_Mapping_Project#Complete

* ICU unit - healthcare:speciality=intensive
* Ventilators - healthcare:speciality=ventilators
* Hospital beds - beds:*
* Number of Doctors - staff_count:doctors:*
* Number of Nurses - staff_count:nurses:*
* Operating theatre - healthcare:speciality=surgery
* Emergency care facility - healthcare:speciality=emergency
* Paediatric surgery - healthcare:speciality=paediatric_surgery
* Neonatal unit - healthcare:speciality=Neonatal unit 
* Imaging equipment - healthcare:speciality=diagnostic_radiology 
* Diagnostics available - healthcare:speciality=diagnostic_radiology, MRI, Ultrasound, X-ray, MRI/CT-scans, Microscopy, Basic haematology analyses, Serology (ELISA), Molecular detection
* Electricity type - electricity=grid, generator, solar, other, none



**Key | Value	 | Description
------------ | ------------- | -------------
health_amenity:type | clinic, doctors, hospital, dentist, pharmacy  | For describing useful and important facilities for visitors and residents
healthcare:speciality= | anaesthetics, cardiac_surgery, diagnostic_radiology, emergency, emergency_medicine,  infectious_diseases, intensive, obstetrics:antenatal, obstetrics:caesarean_section, obstetrics:postnatal, paediatrics paediatric_surgery, surgery, tropical, tropical_medicine, vaccination   | Emergency Health data attributes
Beds | *<number of beds> | Indicates the number of beds in a hotel or hospital
staff_count:doctors | * | Indicates the number of Doctors at a hospital
staff_count:nurses | * | Indicates the number of Nurses at a hospital
Electricity type | grid, generator, solar, other, none | Used to indicate the source of the power generated

### Emergency health attributes (DRAFT)

* ICU beds 
* Ventilators
* Hospital beds 
* Number of Doctors 
* Number of Nurses
* Operating theatre 
* Emergency care facility
* > Triage facility
* Paediatric surgery
* Neonatal unit 
* Imaging equipment
* > Ultrasound
* > X-ray
* > MRI/CT-scans
* Electricity type
* Diagnostics available
* > Microscopy
> > * Parasitology determination 
> > * Basic blood slide reads (WBC/RBC counts)
> * Basic haematology analyses
> > * Haemoglobin measurements
> > * CRP Measurement
> * Serology (ELISA)
> * Molecular detection
> > * Basic PCR
> > * Quantitative PCR




## Persona

Epidemiologist

## Project site
https://healthsites.github.io/senegal-emergency-health-data/


https://www.hotosm.org/updates/rapid-response-microgrants-covid-19/