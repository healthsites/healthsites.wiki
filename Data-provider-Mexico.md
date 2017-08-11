# Overview
Data received was in a spreadsheet that needed to be worked on so that it could be loaded to Healthsites.
1. The column headers have been translated. 
2. An extraction of relevant columns for HS.io have been done. 

These columns are:

1. CLUES ENTITY NAME ( what is CLUES?)
1. NAME OF THE MUNICIPALITY (Name of Municipality)	
1. *NAME OF LOCALITY (Health facility name)	
1. NAME OF THE JURISDICTION (Name of Juridiction)
1. *NAME TYPE ESTABLISHMENT (Health facility type)	
1. TYPOLOGY NAME (Health facility type..?)	
1. NAME OF SUBTIPOLOGY ((Health facility sub type..?)	
1. TOTAL OF OFFICES (Number of buildings?_	
1. *TOTAL BEDS	(Number of hospital beds)
1. SETTLEMENT (Village name..?)
1. OUTDOOR NUMBER (Address number of the facility)	
1. *OPERATING STATUS (Open, closed)	
1. POSTAL CODE	(Address)
1. *LONGITUD (Longitude)	
1. *LATITUD (Latitude)
1. OBSERVATIONS OF THE ADDRESS (?)

* Can be shared to Healthsites. (OPERATING STATUS is planned for inclusion in the [updated attributes](https://github.com/healthsites/healthsites/wiki/Healthsites-data-model) )

# Data
[Source of data](http://www.dgis.salud.gob.mx/contenidos/intercambio/clues_gobmx.html)
It was difficult to load this page from London.

[List of locations](https://drive.google.com/file/d/0B5CAbAqCEH-VeHIyZnZ3bGtOV3M/view?usp=sharing)
The source data has been loaded to a spreadsheet here.

[070817-Updated list](https://docs.google.com/spreadsheets/d/1lYZiRuZcWq5YF8AcA_M3dcv4ICS7SkPsr3C92sqBbm8/edit?usp=sharing)
The source data has been cleaned and prepared for loading to Healthsites. It needs to be checked and then transferred into the Healthsites template.

The data doesn't include health district's names. The column CLUES is a unique identifier that maybe can be use to get the names using a probable existing database with the names.

# Import status

* **Under review** - the data is being prepared (Headers translated)

## Status options

* **Under review** - the data is being prepared
* **Under review** - the data is being reviewed
* **Imported needs QA** - the data has been loaded but someone needs to check it
* **Import completed** - all done here Bruce!
* **Needs update** - there have been updates / improvements to the upstream dataset, so it should be re-imported