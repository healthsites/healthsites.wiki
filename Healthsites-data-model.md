This page describes the concepts and workflows associated with healthsites.

# Key concepts

## Healthsites attributes

Definition of the [healthsites attributes](https://github.com/healthsites/healthsites/wiki/Healthsite-attributes)

## Concept: Domain

![Domain ER Diagram](https://s3-eu-west-1.amazonaws.com/uploads-eu.hipchat.com/35909/249331/fNmijcbevklyJxK/Domains%20ER%20-%20New%20Page.png)

A **domain** is a topic or rallying point for a dataset. Our intention with [healthsites.io](healthsites.io) is to facilitate broad and flexible usage within the public health arena. Because of this, we are catering for different domains e.g.:

* health
* clean water
* disease reports such as ebola incidences

Each domain can have one or more **localities** (see below) and one or **domainattributes** (see below) associated with it.



## Concept: Locality

![Locality ER diagram](https://s3-eu-west-1.amazonaws.com/uploads-eu.hipchat.com/35909/249331/Wf4RQIVqv3m1FKV/LocalityER%20-%20New%20Page.png)

A **locality** is a unque position on the earth defined in Longitude/Latitude on the [World Geodetic System](http://en.wikipedia.org/wiki/World_Geodetic_System). Each locality in healthsites is stored as a geometry object in the database such that we can perform spatial operations and analyses on it in the future. Each locality record also includes the data it was created and the date it was last modified. As well as an internal unique database identifier, each locality also has a public universally unique identifier (**UUID**) that can be used to canonically refer to any locality in the database.

## Concept: Specification

A specification describes one unique permutation of Domain and attribute and can be expressed imply as a 'has a' sentence e.g. ``A domain has a name attribute``. The **attribute** relation references a unique attribute type for the specification. The **domain** relation references a unique domain for the specification.

