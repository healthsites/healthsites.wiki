# Data responsibility policy

**Version:** 1.0, 11 December 2026. Takes effect on 11 January 2027.

**Applies to:** the healthsites.io API, bulk downloads, partnership agreements and campaign data services operated by Open Healthsite Consulting

**Read with:** [API](https://github.com/healthsites/healthsites/wiki/API), [API terms](https://github.com/healthsites/healthsites/wiki/API-terms), [Privacy policy](https://github.com/healthsites/healthsites/wiki/healthsites---privacy-policy)

## 1. Purpose

This policy covers three things:

1. who we will and will not provide data services to
2. when we withhold facility data because publishing it could put people at risk
3. how we share data with Ministries of Health and emergency response partners

It adds detail to sections 6 (acceptable use), 7 (data availability) and 13 (suspension and termination) of the API terms (version 1.1).

## 2. The data and the service

- The facility data is a commons. It lives in OpenStreetMap under the Open Database License (ODbL), and the OpenStreetMap Foundation is its legal entity (Open Data Commons, n.d.).
- Open Healthsite Consulting operates the healthsites.io service: API keys, access limits, bulk downloads, partnership agreements and campaigns.
- This policy governs the service. It does not change the ODbL, which does not allow restrictions on who may use the data.
- OpenStreetMap is open and community-edited. Facilities mapped by others stay in OpenStreetMap. We control what we import, enrich and serve, not the whole map.

## 3. Our commitments

- **Clause 0.** healthsites.io has signed Clause 0 of the Ethical AI Alliance. It states that AI, data and cloud infrastructure "must never enable or escalate unlawful violence, occupation, surveillance, or forced displacement" (Ethical AI Alliance, n.d.).
- **Protection of health care.** Under international humanitarian law, medical units used only for medical purposes must be respected and protected in all circumstances (ICRC, n.d.; UN Security Council, 2016).
- **Do no harm.** We manage data so that it does not cause or increase risk to patients, health workers or communities (IASC, 2023). Do no harm by design is also a condition of our recognition as a Digital Public Good (DPGA, n.d.).
- **Ministry of Health as validator of record.** The Ministry of Health is the only body that can publish an authoritative list of a country's health facilities. Opening that list is the Ministry's choice.

## 4. Services we do not provide

We do not issue API keys, raise access limits, provide bulk downloads or custom extracts, sign partnership agreements or give support for use in:

- military targeting, fire control or battle management systems, including AI-enabled targeting and command-and-control platforms
- surveillance or tracking of individuals or groups, including patients and health workers
- profiling of people or communities, including for immigration enforcement or deportation
- forced displacement or control of populations
- reselling or passing on access to any of the above

These limits apply to AI and machine learning systems in the same way as to any other system (see API terms, section 8).

## 5. How we review requests

Free API keys are self-service and open to anyone (API terms, section 2). We review requests for higher access limits, bulk downloads and partnerships. Requests for student projects come through the student's university. We also review any key where the stated purpose or organisation suggests a use listed in section 4.

1. **Information.** We ask for the organisation, the intended use and the system the data will feed.
2. **Screening.** We check the request against section 4. Requests from defence and security forces and their contractors, intelligence and law enforcement bodies, border and immigration agencies, and data brokers get a closer review.
3. **Decision.** The project lead decides higher-risk requests and records the reason. If a request is unclear, we ask for more information before deciding.
4. **Protective uses.** Some requests aim to protect health facilities, for example deconfliction or no-strike lists. We refer these to the humanitarian notification systems set up for that purpose (OCHA, 2018), rather than providing access to a military system.
5. **Response.** We reply from sharehealthdata@healthsites.io. A requester can ask us to reconsider by giving more information.
6. **Suspension.** We may limit or end access under section 13 of the API terms if a key is used in breach of this policy.

We handle requesters' details under the privacy policy and do not publish them. An annual summary of declined requests by category is planned.

## 6. Sensitive locations and conflict-affected areas

Facility locations are not personal data. In conflict settings, though, they can expose patients and staff to risk (OCHA Centre for Humanitarian Data, n.d.). Section 7 of the API terms allows us to withhold data for this reason. This is how we apply it.

- **When we act.** When a Ministry of Health, a health cluster or a humanitarian partner asks us to, or when armed conflict puts health care in an area at risk.
- **What we can do.** Stop serving a country or area through the API and downloads, remove sensitive attributes, or pause updates.
- **Who decides.** The project lead, after consulting the Ministry of Health and the health cluster where possible. Where a response has an information sharing protocol with a sensitivity classification, we follow it (IASC, 2023).
- **Review.** We review each decision at least once a year, or sooner if the situation changes.
- **Current decisions.** We stopped publishing facility data for Ukraine in 2022.

## 7. Sharing data with Ministries of Health and response partners

1. **Agreement.** Before any import, we need a data sharing agreement and written authorisation from the data owner confirming the data can be published under the ODbL. For campaigns, the Ministry of Health and Open Healthsite Consulting sign a data governance annex.
2. **Data reduction.** No patient data and no personal data. We remove names of facility staff, personal phone numbers and security-sensitive details. Withheld areas and facility types are agreed in writing.
3. **Import review.** Imports follow the OpenStreetMap Import Guidelines, including the mandatory 14-day community review before the first import (OpenStreetMap Wiki, n.d.).
4. **Provenance.** Every record carries its source, and OpenStreetMap keeps a public edit history.
5. **Emergencies.** In an emergency response, such as the 2026 Ebola response in the DRC, we work within the response's information sharing protocol. We coordinate with the Ministry of Health, the national public health institute and the health cluster.
6. **Return.** The Ministry of Health receives the checked facility list.

## 8. Personal data

We collect no patient data. We do process limited personal data:

- API account details
- usage logs
- details given in access requests
- details of contributors and data stewards in campaigns

This is handled under the privacy policy and applicable data protection law, including the GDPR and national law where campaigns run.

## 9. Governance

- **Owner.** Project lead, Open Healthsite Consulting.
- **Advice.** We ask humanitarian and public health partners for advice on hard cases.
- **Review.** We review this policy at least once a year and when the guidance it relies on changes. Significant changes follow the notice process in section 16 of the API terms.
- **Contact.** sharehealthdata@healthsites.io

## References

DPGA (Digital Public Goods Alliance) (n.d.). Digital Public Goods Standard. https://www.digitalpublicgoods.net/standard

Ethical AI Alliance (n.d.). Clause 0. https://ethicalaialliance.org/clause-0

IASC (Inter-Agency Standing Committee) (2023). Operational guidance on data responsibility in humanitarian action, 2nd edition. https://interagencystandingcommittee.org/node/43830

ICRC (International Committee of the Red Cross) (n.d.). Customary IHL database, Rule 28: Medical units. https://ihl-databases.icrc.org/en/customary-ihl/v1/rule28

OCHA (UN Office for the Coordination of Humanitarian Affairs) (2018). Recommended practices for effective humanitarian civil-military coordination of foreign military assets in natural and man-made disasters. https://cms.emergency.unhcr.org/sites/default/files/Recommended%20Practices%20in%20Humanitarian%20Civil%20Military%20Coordination%2C%20OCHA%202018.pdf

OCHA Centre for Humanitarian Data (n.d.). What constitutes sensitive data, generally and in the health sector specifically? https://centre.humdata.org/ufaqs/what-constitutes-sensitive-data-generally-and-in-the-health-sector-specifically

Open Data Commons (n.d.). Open Database License (ODbL) v1.0. https://opendatacommons.org/licenses/odbl/1-0/

OpenStreetMap Wiki (n.d.). Import/Guidelines. https://wiki.openstreetmap.org/wiki/Import/Guidelines

UN Security Council (2016). Resolution 2286 (2016). https://digitallibrary.un.org/record/827916
