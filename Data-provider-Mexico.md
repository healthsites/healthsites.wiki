# Overview
Data received was in a spreadsheet that needed to be worked on so that it could be loaded to Healthsites.
1. The column headers have been translated. 
2. An extraction of relevant columns for HS.io have been done. 

These columns are:

1. CLUES	ENTITY NAME	
1. NAME OF THE MUNICIPALITY	
1. NAME OF LOCALITY	
1. NAME OF THE JURISDICTION	
1. NAME TYPE ESTABLISHMENT	
1. TYPOLOGY NAME	
1. NAME OF SUBTIPOLOGY	
1. TOTAL OF OFFICES	
1. TOTAL BEDS	
1. SETTLEMENT	
1. OUTDOOR NUMBER	
1. OPERATING STATUS	
1. POSTAL CODE	
1. LONGITUD	
1. LATITUD	
1. OBSERVATIONS OF THE ADDRESS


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