![healthsites-context-diagram-osm](https://user-images.githubusercontent.com/38838/54016446-45423980-4183-11e9-82d6-9c38f0deb7a9.png)

healthsites.io builds accurate, open and sustainably maintained health facility data in OpenStreetMap. It is a member of the [Digital Public Goods Alliance](https://digitalpublicgoods.net/) and recognised as a UN Digital Public Good.

**Partner with us:** [campaigns.healthsites.io](https://campaigns.healthsites.io/) · [contact](https://healthsites.io/contact) · [@sharehealthdata](https://twitter.com/sharehealthdata) · [chat space](https://healthsites.slack.com)

---

## Status key

| Status | Meaning |
|---|---|
| 🟢 **Live** | In production today |
| 🟡 **In development** | Funded and underway |
| 🟠 **Awaiting decision** | Proposal submitted, waiting for a funding decision |
| 🔵 **Seeking funding** | Ready to start once a partner or funder commits |
| ⚪ **Planned** | Roadmap intent, not yet built |

We keep this distinction explicit so partners and funders can see what they can rely on now and what they are helping to build.

## At a glance

| Workstream | Item | Status |
|---|---|---|
| Campaigns | [Campaign support](#campaign-support) | 🟢 Live |
| Campaigns | [Senegal](#senegal) | 🟢 Live |
| Campaigns | [Tambacounda, Senegal](#tambacounda-senegal) | 🔵 Seeking funding |
| Campaigns | [Mozambique](#mozambique) | 🟠 Awaiting decision |
| Emergency response | [DRC Health Facility Data Pipeline](#drc-health-facility-data-pipeline) | ⚪ Planned |
| Data infrastructure | [API](#api) | 🟢 Live |
| Data infrastructure | [Humanitarian Data Exchange](#humanitarian-data-exchange) | 🟢 Live |
| Data infrastructure | [Common Geo-Registry (CGR)](#common-geo-registry-cgr) | 🟠 Awaiting decision |
| Data infrastructure | [Mobile data collection](#mobile-data-collection) | ⚪ Planned |
| Policy | [Open data policy](#open-data-policy) | 🟡 In development |
| Sustainability | [Sustainable business model](#sustainable-business-model) | 🟡 In development |

---

## Strategy

Drive the development of health facility data in OpenStreetMap through emergency health [user stories](https://github.com/healthsites/emergency-health-data/wiki). Build the revenue and partnership base that keeps this Digital Public Good running as permanent infrastructure rather than a grant-dependent project.

**Key activities**

- Run Human Centred Design campaigns to develop the data
- Support health cluster stakeholders to share facility data to OpenStreetMap
- Connect national health agencies with OpenStreetMap chapters
- Combine multiple data streams into higher-quality data
- Fund validation, infrastructure and governance without compromising the open data commons

---

## 1. Campaigns

### Campaign support
🟢 **Live**

Structured mapping campaigns build a baseline of health facility data in OpenStreetMap. Every campaign, whether led by a Ministry of Health, a UN agency or a local OSM community, starts from one entry point.

- **Start or join a campaign:** [campaigns.healthsites.io](https://campaigns.healthsites.io/)
- **Method:** [Emergency Health Campaign](https://github.com/healthsites/emergency-health-data/wiki/Emergency-health-mapping-campaign)

### Senegal
🟢 **Live**

The flagship of the campaign method, covering 14 medical regions.

- **Partners:** Ministry of Health and Social Action, WHO, UNICEF, OpenStreetMap Senegal
- **Result:** Saint-Louis completed Étape 1 in 2021, with 398 facilities validated and published to OSM. It is now the template for the rest of the country.
- **Link:** [campaigns.healthsites.io/campaigns/senegal](https://campaigns.healthsites.io/campaigns/senegal/)

### Tambacounda, Senegal
🔵 **Seeking funding**

One of Senegal's largest and most remote regions, with a dispersed rural population and significant data gaps.

- **Need:** €60,000 to launch Étape 1
- **Link:** [campaigns.healthsites.io/campaigns/senegal/tambacounda](https://campaigns.healthsites.io/campaigns/senegal/tambacounda/)

### Mozambique
🟠 **Awaiting decision**

Part of the Mozambique Health Information Platform consortium. The proposal has been submitted and we are waiting for a funding decision.

- **Roles:** healthsites.io leads Emergency Health Mapping; HOT leads field implementation in Sofala and Nampula
- **Link:** [campaigns.healthsites.io/campaigns/mozambique](https://campaigns.healthsites.io/campaigns/mozambique/)

---

## 2. Emergency response

### DRC Health Facility Data Pipeline
🟢 **Live**

A managed pipeline for the DRC Ebola (BDBV2026) response. It takes responder-identified facilities, validates them and publishes them to OpenStreetMap under ODbL within 48 hours. The data feeds a real-time facility-density layer into the SEIR model of the [BDBV Epidemic Intelligence Dashboard](https://inrb-umie.github.io/BDBV2026-Epidemic_Dashboard/).

- **Partners:** INRB, INSP, University of Oxford Pandemic Sciences programme
- **Links:** [Pipeline documentation](https://github.com/healthsites/drc-ebola-2026/wiki/DRC-Health-Facility-Data-Pipeline) · [Campaign page](https://campaigns.healthsites.io/campaigns/drc/)

---

## 3. Data infrastructure

### API
🟢 **Live**

We continue to develop the API to make the data more accessible and useful.

- **Documentation:** [API](https://github.com/healthsites/healthsites/wiki/API)

### Humanitarian Data Exchange
🟢 **Live**

We publish regularly to [HDX](https://data.humdata.org/organization/healthsites).

### Common Geo-Registry (CGR)
🟠 **Awaiting decision**

Open identifier infrastructure that closes the gap between the OSM-based facility commons and national geo-registries. The proposal has been submitted and we are waiting for a funding decision.

- Gives every healthsites.io facility a resolvable, persistent UUID
- Provides a governed two-way bridge to national geo-registries (GeoPrism), DHIS2, FHIR and the Global Open Facility Registry
- Never writes Ministry of Health data directly into OSM: all inbound changes go through a human validation queue, preserving the ODbL licence
- **Documentation:** [healthsites.io Common Geo-Registry](https://github.com/healthsites/healthsites.io-CGR/wiki/healthsites.io-Common-Geo%E2%80%90Registry)

### Mobile data collection
⚪ **Planned**

> As a mobile data surveyor, I would like to use an application on my phone to collect and save healthsites data to OSM, so that I can help improve baseline health facility data in OSM.

- **Issue:** [#1347](https://github.com/healthsites/healthsites/issues/1347)

### Backlog
Current development priorities: [project board](https://github.com/healthsites/healthsites/projects/13)

---

## 4. Policy

### Open data policy
🟡 **In development**

The global ecosystem for health facility data is siloed and closed. When funders respond to a health crisis, or work to improve a health sector in normal times, they need expensive workarounds just to understand a country's physical health infrastructure.

An open data policy that lets ministries of health govern the publication of baseline facility data would make health initiatives in LMICs more effective for local populations and less expensive for funders. The policy is being drafted and tested in Senegal, then generalised for global use.

- **Read more:** [Concept note](https://docs.google.com/document/d/1dMDFtBo6rWPPaODhy3jfq-DlXYhrAQXx3Lv8qfA6xAg/edit?usp=sharing)

---

## 5. Sustainability

### Sustainable business model
🟡 **In development**

A revenue and partnership base that funds validation, infrastructure and governance, so healthsites.io operates as permanent infrastructure. The data itself stays open under ODbL.

<!-- Add current offers here, e.g. API subscription tiers, campaign partnerships, managed pipelines. -->

---

## Get involved

To partner with us, fund a campaign or help shape this roadmap: **[campaigns.healthsites.io](https://campaigns.healthsites.io/)** or [contact us](https://healthsites.io/contact).