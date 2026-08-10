![healthsites-context-diagram-osm](https://user-images.githubusercontent.com/38838/54016446-45423980-4183-11e9-82d6-9c38f0deb7a9.png)

To partner with us and help develop this roadmap, please get in [contact](https://healthsites.io/contact/). [@sharehealthdata](https://twitter.com/sharehealthdata) / [chat space](https://healthsites.slack.com)

healthsites.io is a member of the [Digital Public Goods Alliance](https://digitalpublicgoods.net/) and is recognised as a UN Digital Public Good.

**How to read this page:** items are marked **Live** (in production today), **In development** (funded and underway), or **Planned** (roadmap intent, not yet built). We keep this distinction explicit so partners and funders can see exactly what they can rely on now versus what they are helping to build.

# Strategy

Drive the development of health facility data in OpenStreetMap through emergency health [user stories](https://github.com/healthsites/emergency-health-data/wiki), and build the sustainable revenue and partnership base that keeps this Digital Public Good operating as permanent infrastructure rather than a grant-dependent project.

# Goal — accurate, open, and sustainably maintained health facility data that lives in OpenStreetMap

## Key activities

- Run Human Centred Design campaigns to drive the development of the data
- Support stakeholders in the health cluster to share health facility data to OpenStreetMap
- Support collaboration between national health agencies and OpenStreetMap chapters
- Connect multiple data streams to build higher quality data
- Build a sustainable business model that funds validation, infrastructure, and governance without compromising the open data commons

---

# Partnerships — **Live and in development**

- **[healthsites.io Common Geo-Registry (CGR)](https://github.com/healthsites/healthsites.io-CGR/wiki/healthsites.io-Common-Geo%E2%80%90Registry)** — open identifier infrastructure connecting healthsites.io facility UUIDs to national geo-registries (GeoPrism), DHIS2, and the Global Open Facility Registry. **In development.**
- **[DRC Health Facility Data Pipeline](https://github.com/healthsites/drc-ebola-2026/wiki/DRC-Health-Facility-Data-Pipeline)** — a managed pipeline feeding responder-identified facilities into OSM within 48 hours during the DRC Ebola (BDBV2026) response, consumed live by the [BDBV Epidemic Intelligence Dashboard](https://inrb-umie.github.io/BDBV2026-Epidemic_Dashboard/). **Live deployment**, built with INRB, INSP, and the University of Oxford Pandemic Sciences programme.
- **Mozambique Health Information Platform consortium** — healthsites.io leading Emergency Health Mapping; HOT leading field implementation in Sofala and Nampula. **In development.**
- **[Senegal](https://campaigns.healthsites.io/campaigns/senegal/)** — the flagship of the healthsites.io campaign methodology, covering 14 medical regions in partnership with the Senegalese Ministry of Health and Social Action, WHO, UNICEF, and OpenStreetMap Senegal. Saint-Louis completed Étape 1 in 2021 (398 facilities validated and published to OSM) and is now the template for the rest of the country. **Live.**
- **[Tambacounda, Senegal](https://campaigns.healthsites.io/campaigns/senegal/tambacounda/)** — one of Senegal's largest and most remote regions, with a dispersed rural population and significant data gaps. €60,000 needed to launch Étape 1. **Seeking partnership / funding.**

Partner and funder enquiries: **https://campaigns.healthsites.io/**

---

# Code / DPG framework development

## Current backlog prioritization

https://github.com/healthsites/healthsites/projects/13

## API

We will continue developing the API to make the data more accessible and useful.

https://github.com/healthsites/healthsites/wiki/API

## Open identifier infrastructure — **In development**

The [healthsites.io Common Geo-Registry (CGR)](https://github.com/healthsites/healthsites.io-CGR/wiki/healthsites.io-Common-Geo%E2%80%90Registry) closes the identifier gap between the open OSM-based facility commons and national geo-registries. It gives every healthsites.io facility a resolvable, persistent UUID, and a governed two-way bridge to DHIS2, FHIR, and the Global Open Facility Registry, without writing Ministry of Health data directly into OSM. All inbound changes route through a human validation queue, preserving the ODbL open data licence.

## Location Validation Index (LVI) — **Planned**

The LVI is a computable, per-facility data quality score. It is not yet operational; the roadmap below sets out the design intent.

'As a trusted user I want to publish updates to healthsites.io so that I can help validate the data.'

'As a healthsites.io user I would like to get an accurate representation of data quality so that I can understand the capacity of a health facility.'

![healthsites-location-validation-process-2](https://cloud.githubusercontent.com/assets/38838/17620836/045ea91a-6087-11e6-8ec6-e471a041cb19.png)

The [Location Validation Index](https://drive.google.com/file/d/1BWbSXIiM7fm81rW-NmJJ3LuooGdoeIM8/view?usp=sharing) combines user status, attribute completeness, and the recency of each update into a single LVI score for a health facility.

The design is a reputation system in which each healthsite earns points that reflect the credibility of its data. Points are awarded for validating interactions and decay when a site goes unvalidated over time. For example, a site validated by 100 people over a year would score highly; a site with no validation activity in that period would lose credibility points. Validators will be pluggable, and we invite software developers to build new validators.

## healthsites.io — Master Facility List integration (FHIR support) — **In development**

Support for Master Facility List maintenance.

'As a Ministry data administrator I want to connect to the healthsites.io API so that I can use baseline health facility data from OpenStreetMap to help maintain my master facility list.'

'As a Ministry data administrator I want to connect to the healthsites.io API so that I can share updates from the Ministry's master facility list with OpenStreetMap.'

'As a healthsite data administrator I want to integrate with a national [DHIS2](https://www.dhis2.org/) instance so that I can publish accurate healthsite data.'

![Healthsites OpenHIE integration-FHIR](https://user-images.githubusercontent.com/38838/80184739-6f66ed00-860b-11ea-87b1-070298382d90.png)

[Product backlog](https://github.com/healthsites/healthsites/labels/DHIS2)

## healthsites.io mobile data collection — **Planned**

'As a mobile data surveyor I would like to use an application on my phone to collect and save healthsites data to OSM so that I can help improve baseline health facility data in OSM.'

https://github.com/healthsites/healthsites/issues/1347

## Humanitarian Data Exchange

We publish to https://data.humdata.org/organization/healthsites

---

# Campaigns

## Campaign support — **Live**

healthsites.io is building a baseline of health facility data with OpenStreetMap through structured mapping campaigns.

![healthsites-campaign-process-flow](https://private-user-images.githubusercontent.com/38838/606252818-2cc2f735-6c89-4c24-9aba-e9b8f545c0b6.png)

Every campaign, whether led by a Ministry of Health, a UN agency, or a local OSM community, runs through a single entry point:

**Start or join a campaign: https://campaigns.healthsites.io/**

See also: [Healthsites Emergency Health Campaign](https://github.com/healthsites/emergency-health-data/wiki/Emergency-health-mapping-campaign)

## DRC Health Facility Data Pipeline — **Live**

The [DRC Health Facility Data Pipeline](https://github.com/healthsites/drc-ebola-2026/wiki/DRC-Health-Facility-Data-Pipeline) is a live, operational example of healthsites.io's emergency response capability. Built with INRB, INSP, and the University of Oxford Pandemic Sciences programme for the DRC Ebola (BDBV2026) response, it takes responder-identified facility data, validates and publishes it to OpenStreetMap under ODbL within 48 hours, and feeds a real-time facility-density layer into the BDBV Epidemic Intelligence Dashboard's SEIR model.

---

# Policy

## Open data policy development

### Vision statement

The global ecosystem for health site data is heavily siloed and lacking in openness. This means that when international funders need to respond to health crises, or when they are trying to improve the healthcare sector in normal times, expensive workarounds are needed to understand physical health infrastructure in a country.

The creation of an open data policy for baseline health site data, for ministries of health to govern the publication of data, could make healthcare initiatives in LMICs more impactful for local populations, and less expensive for international funders. The initial policy is being drafted, contextualised, and tested in Senegal with the healthsites.io team active there, then generalised for global scalability.

[Concept note](https://docs.google.com/document/d/1dMDFtBo6rWPPaODhy3jfq-DlXYhrAQXx3Lv8qfA6xAg/edit?usp=sharing)

[Add a custom footer](https://github.com/healthsites/healthsites/wiki/_new?wiki%5Bname%5D=_Footer)