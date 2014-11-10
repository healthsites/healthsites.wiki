Healthsites is a framework for capturing, publishing and sharing critical health and sanitation related data to help make these facilities more accessible and relevant to the communities they serve. Our framework does not limit our endeavours to these domains and in the future we plan to support additional domains where it is helpful in humanitarian work.

![An early prototype showing clustering of health clinics in Guinea](https://s3-eu-west-1.amazonaws.com/uploads-eu.hipchat.com/35909/249331/9oMoz6d6Syeqi3i/Selection_003.png)

# Overview

For an overview of this project see this [Presentation](https://docs.google.com/a/kartoza.com/presentation/d/1k28qBQvidXUA7tyst2JvJ-zNsw_TB7huNcABq6ohCT8/edit#slide=id.g4df62a017_05)

# Data model

We use a key value store to provide a conceptual model like this (subject to revision):

![](https://cloud.githubusercontent.com/assets/394314/4890003/dd3dbe6a-639a-11e4-8b19-7b7795b997bb.png)

In this model:

* A **domain** defines a domain (e.g. 'clinics')
* The list of properties that can be configured for a particular domain are defined in the **attributes** table.
* The list of spatial entities that are related to a domain are store in the **locality** table.
* A **value** defines the particular state for a given attribute for a single locality.

# Data sources

Please see [Data Sources](Data-Sources) for a comprehensive list of imported data sources.

# Conceptual mappings

In order to import data into the data model, you need to provide a conceptual mapping between the source dataset and the Healthsites domain (group) schema.

## Healthsite mappings

We are using http://facilityregistry.org/ to guide the development of our healthsite model

* [[Standby task force|Standby-Task-Force-Data-Imports]] 

## Sanitation data mappings