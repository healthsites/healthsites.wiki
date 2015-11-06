# Application of attributes

## The challenge

How do we clearly distinguish the attributes we are collecting?

## Questions / issues

1. Should we include the address?
1. Should we include the contact number?
1. Should we link the name of the org to the org site and the raw data file to the data source?
1. Should we use 'activities' rather than 'services'? 

## Notes

Ideally we would like the data in this design to be 100% correct. However, we have put it together from a page on the US embassy site and the Rwandan Ministry of Health site to illustrate the data life-cycle in the animation. This will most probably be a common occurrence and support the need to see who made changes at an attribute level when. We might want to be able to roll back to the previous attribute.

==========================================================

## This is how the data was received

http://rwanda.usembassy.gov/doctors_in_rwanda.html

King Faisal Hospital (KFH) –Emergency care (24 hour care)

Outpatient consultation and in-patient hospitalization 
Location: Kacyiru; turn left at the Umubano Hotel (coming from the US Embassy) and go to the end of the road.   
Tel:  252588888/252582421/252582654/252582655/252582659
Free call from a mobile phone: 3939 or 3938
Free call from a landline 239

This hospital provides 24-hour assistance with physicians and nurses on duty in their emergency room. It has surgical facilities, digital x-ray, CT, EKO, fluoroscopy machines and adult and neonatal intensive care units.  It has a computerized laboratory, specialist-run radiology department and a 24-hour pharmacy.  Specialists can provide dialysis, neurosurgery, oncology, urology, endocrinology, anesthesia, and chemotherapy.  Though King Faisal Hospital is investing heavily in new equipment, as a general rule, hospitals, laboratories and x-ray facilities in Kigali are not as modern or as well-equipped as those in the United States.  It is for these reasons that serious surgical cases are usually medically evacuated from Kigali to Nairobi or Pretoria.  MRIs are normally done in Nairobi.  King Faisal has a 150-bed capacity ambulance service but can accommodate more in the event of a disaster with assistance from the Red Cross and Rwandan military.  Private, self-contained rooms with individual menus, TV and refrigerators are available.


===========================================================

## This is how we separated into HS attributes

name - King Faisal Hospital (KFH) – Emergency care (24 hour care)

nature-of-facility - first referral hospital

date_modified - 2015-10-14 17:23:15

physical_address  - Location: Kacyiru; turn left at the Umubano Hotel (coming from the US Embassy) and go to the end of the road. 
Kigali City, Gasabo  District

Tel:  +250 252588888/252582421/252582654/252582655/252582659
Free call from a mobile phone: 3939 or 3938
Free call from a landline 239

operation  - This hospital provides 24-hour assistance

public-data-source-URL - Republic of Rwanda, Minstry of Health www.moh.gov.rw/

raw-data-archive-URL - http://moh.gov.rw/index.php?id=144

scope-of-service - Specialized care, General acute care, Rehabilitation care

ancillary-services - Surgical facilities, digital x-ray, CT, EKO, Fluoroscopy machines, Adult and neonatal intensive care units.  
It has a computerized laboratory, specialist-run radiology department and a 24-hour pharmacy.

Activities - Dialysis, neurosurgery, oncology, urology, endocrinology, anesthesia, and chemotherapy. 

inpatient-service  - King Faisal has a 150 full time beds -bed capacity ambulance service but can accommodate more in the event of a disaster with assistance from the Red Cross and Rwandan military. 

staff - with physicians and nurses on duty in their emergency room. 

ownership - Private, self-contained rooms with individual menus, TV and refrigerators are available.

Outpatient consultation and in-patient hospitalization 

##
The design

https://flic.kr/p/AJMbTL


## healthsites attributes
https://github.com/healthsites/healthsites/wiki/Healthsite-attributes

## Other sites

https://www.facebook.com/King-Faisal-Hospital-Kigali-215331395315495/info/?tab=page_info


====================================================





