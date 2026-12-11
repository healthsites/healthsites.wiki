# HEALTHSITES API DOCUMENTATION

Use of the API is subject to the [API terms](https://github.com/healthsites/healthsites/wiki/API-terms), our [privacy policy](https://github.com/healthsites/healthsites/wiki/healthsites---privacy-policy) and our [data responsibility policy](https://github.com/healthsites/healthsites/wiki/Data-responsibility-policy).

Step 1 - Establish an OpenStreetMap account:
https://www.openstreetmap.org/user/new

Step 2 - Sign into Healthsites with your OSM account
https://healthsites.io/map

Step 3 - Get an API token off your profile page
Click on your user profile to open your profile page. Here you will find an option to generate the token.

Interactive reference: https://healthsites.io/api/docs/

## Quick reference

All requests need your key as `api-key=YOUR_KEY`.

| Endpoint | Use |
|---|---|
| `GET /api/v3/facilities/?country=Sudan&page=1` | List facilities, 100 per page |
| `GET /api/v3/facilities/statistic/?country=Sudan` | Facility counts for a country |
| `GET /api/v3/facilities/{osm_type}/{osm_id}` | One facility |
| `GET /api/v3/shapefile/{country}` | Download a country as a zipped shapefile |

### Pagination

- 100 records per page.
- Start at `page=1` and increment.
- Past the last page, the API returns an empty list `[]`.

### Output format

- `output=json` (default), `geojson` or `xml`.
- `flat-properties=true` returns attributes as flat fields.
- `tag-format=osm` (default) or `hxl`.

### Filtering

- `country`: full country name. See [Country names](#country-names).
- `extent`: bounding box as `minLng,minLat,maxLng,maxLat`.
- `from` / `to`: Unix timestamps. Returns facilities modified in that window.

### Bulk download and regular refreshes

For a full country, use the shapefile endpoint (one request per country), not page-by-page requests.

- Shapefiles are generated on request and cached.
- A `404` means the file is still being built. Retry a few minutes later.
- Use the exact capitalisation from the country list, because files are cached under the name as sent.

To keep a copy up to date, do one full download, then use `from=<timestamp of your last run>` to fetch only changed facilities.

## Country names

The `country` parameter takes a **full country name**, not an ISO code.

- Matching ignores case: `Sudan` and `sudan` both work.
- ISO codes fail: `SDN` or `SD` returns a `400` error.
- Encode spaces in URLs: `South Sudan` → `South%20Sudan`.
- Continent names also work: `Africa`, `Antarctica`, `Asia`, `Europe`, `North America`, `Oceania`, `South America`.

To look up a name, use the public autocomplete endpoint (no key, at least 3 characters):
`https://healthsites.io/api/public/countries/autocomplete?q=con`

### Where the names come from

Names come from an OpenStreetMap country-boundary snapshot (2019), stored in the repository at `django_project/localities/data/osm_boundaries/`. They are the OSM English names (`name:en`), with one exception: Côte d'Ivoire is **Ivory Coast**.

Some names differ from current usage, for example Turkey, East Timor, Cape Verde, Congo-Brazzaville and Palestinian Territories. Use the names in the table below.

Kosovo is not available as a filter.

### Country list (217 countries)

| API name | ISO3 | ISO2 | Continent |
|---|---|---|---|
| Afghanistan | AFG | AF | Asia |
| Albania | ALB | AL | Europe |
| Algeria | DZA | DZ | Africa |
| Andorra | AND | AD | Europe |
| Angola | AGO | AO | Africa |
| Anguilla | AIA | AI | North America |
| Antigua and Barbuda | ATG | AG | North America |
| Argentina | ARG | AR | South America |
| Armenia | ARM | AM | Asia / Europe |
| Australia | AUS | AU | Oceania |
| Austria | AUT | AT | Europe |
| Azerbaijan | AZE | AZ | Asia / Europe |
| Bahrain | BHR | BH | Asia |
| Bangladesh | BGD | BD | Asia |
| Barbados | BRB | BB | North America |
| Belarus | BLR | BY | Europe |
| Belgium | BEL | BE | Europe |
| Belize | BLZ | BZ | North America |
| Benin | BEN | BJ | Africa |
| Bermuda | BMU | BM | North America |
| Bhutan | BTN | BT | Asia |
| Bolivia | BOL | BO | South America |
| Bosnia and Herzegovina | BIH | BA | Europe |
| Botswana | BWA | BW | Africa |
| Brazil | BRA | BR | South America |
| British Indian Ocean Territory | IOT | IO | Asia |
| British Virgin Islands | VGB | VG | North America |
| Brunei | BRN | BN | Asia |
| Bulgaria | BGR | BG | Europe |
| Burkina Faso | BFA | BF | Africa |
| Burundi | BDI | BI | Africa |
| Cambodia | KHM | KH | Asia |
| Cameroon | CMR | CM | Africa |
| Canada | CAN | CA | North America |
| Cape Verde | CPV | CV | Africa |
| Cayman Islands | CYM | KY | North America |
| Central African Republic | CAF | CF | Africa |
| Chad | TCD | TD | Africa |
| Chile | CHL | CL | South America |
| China | CHN | CN | Asia |
| Colombia | COL | CO | South America |
| Comoros | COM | KM | Africa |
| Congo-Brazzaville | COG | CG | Africa |
| Cook Islands | COK | CK | Oceania |
| Costa Rica | CRI | CR | North America |
| Croatia | HRV | HR | Europe |
| Cuba | CUB | CU | North America |
| Cyprus | CYP | CY | Asia / Europe |
| Czechia | CZE | CZ | Europe |
| Democratic Republic of the Congo | COD | CD | Africa |
| Denmark | DNK | DK | Europe |
| Djibouti | DJI | DJ | Africa |
| Dominica | DMA | DM | North America |
| Dominican Republic | DOM | DO | North America |
| East Timor | TLS | TL | Asia |
| Ecuador | ECU | EC | South America |
| Egypt | EGY | EG | Africa |
| El Salvador | SLV | SV | North America |
| Equatorial Guinea | GNQ | GQ | Africa |
| Eritrea | ERI | ER | Africa |
| Estonia | EST | EE | Europe |
| Eswatini | SWZ | SZ | Africa |
| Ethiopia | ETH | ET | Africa |
| Falkland Islands | FLK | FK | South America |
| Faroe Islands | FRO | FO | Europe |
| Federated States of Micronesia | FSM | FM | Oceania |
| Fiji | FJI | FJ | Oceania |
| Finland | FIN | FI | Europe |
| France | FRA | FR | Europe |
| Gabon | GAB | GA | Africa |
| Georgia | GEO | GE | Asia / Europe |
| Germany | DEU | DE | Europe |
| Ghana | GHA | GH | Africa |
| Gibraltar | GIB | GI | Europe |
| Greece | GRC | GR | Europe |
| Greenland | GRL | GL | North America |
| Grenada | GRD | GD | North America |
| Guatemala | GTM | GT | North America |
| Guernsey | GGY | GG | Europe |
| Guinea | GIN | GN | Africa |
| Guinea-Bissau | GNB | GW | Africa |
| Guyana | GUY | GY | South America |
| Haiti | HTI | HT | North America |
| Honduras | HND | HN | North America |
| Hungary | HUN | HU | Europe |
| Iceland | ISL | IS | Europe |
| India | IND | IN | Asia |
| Indonesia | IDN | ID | Asia |
| Iran | IRN | IR | Asia |
| Iraq | IRQ | IQ | Asia |
| Ireland | IRL | IE | Europe |
| Isle of Man | IMN | IM | Europe |
| Israel | ISR | IL | Asia |
| Italy | ITA | IT | Europe |
| Ivory Coast | CIV | CI | Africa |
| Jamaica | JAM | JM | North America |
| Japan | JPN | JP | Asia |
| Jersey | JEY | JE | Europe |
| Jordan | JOR | JO | Asia |
| Kazakhstan | KAZ | KZ | Asia / Europe |
| Kenya | KEN | KE | Africa |
| Kiribati | KIR | KI | Oceania |
| Kuwait | KWT | KW | Asia |
| Kyrgyzstan | KGZ | KG | Asia |
| Laos | LAO | LA | Asia |
| Latvia | LVA | LV | Europe |
| Lebanon | LBN | LB | Asia |
| Lesotho | LSO | LS | Africa |
| Liberia | LBR | LR | Africa |
| Libya | LBY | LY | Africa |
| Liechtenstein | LIE | LI | Europe |
| Lithuania | LTU | LT | Europe |
| Luxembourg | LUX | LU | Europe |
| Madagascar | MDG | MG | Africa |
| Malawi | MWI | MW | Africa |
| Malaysia | MYS | MY | Asia |
| Maldives | MDV | MV | Asia |
| Mali | MLI | ML | Africa |
| Malta | MLT | MT | Europe |
| Marshall Islands | MHL | MH | Oceania |
| Mauritania | MRT | MR | Africa |
| Mauritius | MUS | MU | Africa |
| Mexico | MEX | MX | North America |
| Moldova | MDA | MD | Europe |
| Monaco | MCO | MC | Europe |
| Mongolia | MNG | MN | Asia |
| Montenegro | MNE | ME | Europe |
| Montserrat | MSR | MS | North America |
| Morocco | MAR | MA | Africa |
| Mozambique | MOZ | MZ | Africa |
| Myanmar | MMR | MM | Asia |
| Namibia | NAM | NA | Africa |
| Nauru | NRU | NR | Oceania |
| Nepal | NPL | NP | Asia |
| Netherlands | NLD | NL | Europe |
| New Zealand | NZL | NZ | Oceania |
| Nicaragua | NIC | NI | North America |
| Niger | NER | NE | Africa |
| Nigeria | NGA | NG | Africa |
| Niue | NIU | NU | Oceania |
| North Korea | PRK | KP | Asia |
| North Macedonia | MKD | MK | Europe |
| Norway | NOR | NO | Europe |
| Oman | OMN | OM | Asia |
| Pakistan | PAK | PK | Asia |
| Palau | PLW | PW | Oceania |
| Palestinian Territories | PSE | PS | Asia |
| Panama | PAN | PA | North America |
| Papua New Guinea | PNG | PG | Oceania |
| Paraguay | PRY | PY | South America |
| Peru | PER | PE | South America |
| Philippines | PHL | PH | Asia |
| Pitcairn Islands | PCN | PN | Oceania |
| Poland | POL | PL | Europe |
| Portugal | PRT | PT | Europe |
| Qatar | QAT | QA | Asia |
| Romania | ROU | RO | Europe |
| Russia | RUS | RU | Asia / Europe |
| Rwanda | RWA | RW | Africa |
| Sahrawi Arab Democratic Republic | ESH | EH | Africa |
| Saint Helena, Ascension and Tristan da Cunha | SHN | SH | Africa |
| Saint Kitts and Nevis | KNA | KN | North America |
| Saint Lucia | LCA | LC | North America |
| Saint Vincent and the Grenadines | VCT | VC | North America |
| Samoa | WSM | WS | Oceania |
| San Marino | SMR | SM | Europe |
| Saudi Arabia | SAU | SA | Asia |
| Senegal | SEN | SN | Africa |
| Serbia | SRB | RS | Europe |
| Seychelles | SYC | SC | Africa |
| Sierra Leone | SLE | SL | Africa |
| Singapore | SGP | SG | Asia |
| Slovakia | SVK | SK | Europe |
| Slovenia | SVN | SI | Europe |
| Solomon Islands | SLB | SB | Oceania |
| Somalia | SOM | SO | Africa |
| South Africa | ZAF | ZA | Africa |
| South Georgia and the South Sandwich Islands | SGS | GS | Antarctica |
| South Korea | KOR | KR | Asia |
| South Sudan | SSD | SS | Africa |
| Spain | ESP | ES | Europe |
| Sri Lanka | LKA | LK | Asia |
| Sudan | SDN | SD | Africa |
| Suriname | SUR | SR | South America |
| Sweden | SWE | SE | Europe |
| Switzerland | CHE | CH | Europe |
| Syria | SYR | SY | Asia |
| São Tomé and Príncipe | STP | ST | Africa |
| Taiwan | TWN | TW | Asia |
| Tajikistan | TJK | TJ | Asia |
| Tanzania | TZA | TZ | Africa |
| Thailand | THA | TH | Asia |
| The Bahamas | BHS | BS | North America |
| The Gambia | GMB | GM | Africa |
| Togo | TGO | TG | Africa |
| Tokelau | TKL | TK | Oceania |
| Tonga | TON | TO | Oceania |
| Trinidad and Tobago | TTO | TT | North America |
| Tunisia | TUN | TN | Africa |
| Turkey | TUR | TR | Asia / Europe |
| Turkmenistan | TKM | TM | Asia |
| Turks and Caicos Islands | TCA | TC | North America |
| Tuvalu | TUV | TV | Oceania |
| Uganda | UGA | UG | Africa |
| Ukraine | UKR | UA | Europe |
| United Arab Emirates | ARE | AE | Asia |
| United Kingdom | GBR | GB | Europe |
| United States | USA | US | North America |
| Uruguay | URY | UY | South America |
| Uzbekistan | UZB | UZ | Asia |
| Vanuatu | VUT | VU | Oceania |
| Vatican City | VAT | VA | Europe |
| Venezuela | VEN | VE | South America |
| Vietnam | VNM | VN | Asia |
| Yemen | YEM | YE | Asia |
| Zambia | ZMB | ZM | Africa |
| Zimbabwe | ZWE | ZW | Africa |