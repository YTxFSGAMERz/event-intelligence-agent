# Classified technology communities

Updated 2026-12-28. Enriched companion to [community_groups.txt](../community_groups.txt), original blob `9b65765bc162811fd28e681aeae7366b3faea7a6`. Original remains unchanged. All 10,124 original rows retained exactly (network, title, URL, source, status), plus two public Surat AWS groups. **10,126 unique URLs** in the six primary shards; the corridor is a subset, not counted twice.

- **7,109** entries with geographic country/territory codes across **158** codes; **5,899** city/locality labels.

- **1,207** India entries, **162** corridor/nearby entries using named-city filter, **44** non-exclusive topic labels.

- **1,778** entries have format evidence; **8,348** unknown.

- The 3,158 project collectives are not necessarily event organizers. Collective country is public project-account location, not a guarantee of event location or member residence.

## Files
| File | Rows | Code range |
|---|---:|---|
| [india.txt](india.txt) | 1,207 | IN–IN |
| [global_or_unknown_01.txt](global_or_unknown_01.txt) | 2,930 | GLOBAL–UNKNOWN |
| [global_or_unknown_02.txt](global_or_unknown_02.txt) | 87 | UNKNOWN–UNKNOWN |
| [world_01.txt](world_01.txt) | 2,774 | AD–IT |
| [world_02.txt](world_02.txt) | 2,630 | IT–US |
| [world_03.txt](world_03.txt) | 498 | US–ZW |
[Ahmedabad–Mumbai corridor index](ahmedabad_mumbai_corridor.txt): 162 rows already included in India. Named city and alias filter; not a 150 km distance calculation or verification of nearby event venues. Check actual cost, location, current event, and eligibility.
## Schema
`country_code | city | network_id | community | url | technical_subfields | availability | geography_evidence | availability_evidence | topic_evidence | source_id | status_id`
- Country codes are ISO 3166-1 alpha-2 where available (XK commonly used non-ISO code); GLOBAL and MULTI mean explicitly broad scope; UNKNOWN means no reliable country label. City/locality is a publisher field or title match, not an event venue. Some localities are metro areas or regions.
- Geography evidence: directory_fields, directory_location, directory_country, directory_location_label are explicit publisher fields. public_collective_location is public project metadata. osm_country_coverage and osm_country_directory_scope are geographic coverage, not a city or event venue. curated_country_heading is the published heading; title_city_match (also as a compound) is a cautious match against published city labels, NOT independently verified. organizer_group_page means the group page was checked. Hidden location fields were not used.
- Technical tags are network-level taxonomy plus conservative title/public-tag keyword matches, not an audited technical syllabus. Open source/Project and Technology/General mean more specific specialization is not established. Multiple tags per record.
- Availability does not imply eligibility, exclusively one format, current active membership, or free participation. Unknown is intentional where sources did not establish format; city labels alone do not prove in-person events.
| Availability | Records |
|---|---:|
| unknown | 8,348 |
| physical_space | 855 |
| online_community | 465 |
| in_person_events_observed | 271 |
| both_event_formats_observed | 90 |
| online_events_observed | 53 |
| online_chapter | 44 |
**online_community:** public online collaboration/discussion channel, not a scheduled event. **online_chapter:** explicit virtual/online label. **physical_space:** hackerspace directory lists a physical facility; verify access and active status. **online_events_observed**, **in_person_events_observed**, **both_event_formats_observed:** publisher event history, not future or exclusive format. WordPress mode evidence uses prior-365-day event counts or exact name and city matches explicitly labelled. Two Surat groups use organizer event listing evidence. Unknown is not a negative finding.
## Technical subfields
Tags overlap; search any primary shard by exact tag.
| Subfield | Records |
|---|---:|
| Open source/Project | 3,158 |
| Software development/Google technologies | 2,155 |
| Education/Students | 1,453 |
| Programming languages | 1,322 |
| Web/Frontend | 1,165 |
| Hardware/Maker | 855 |
| Cybersecurity/AppSec | 486 |
| Web development/WordPress | 445 |
| Cloud/Infrastructure | 434 |
| Cybersecurity | 379 |
| AI/ML | 347 |
| CRM/Salesforce | 345 |
| Java/JVM | 288 |
| DevOps/Collaboration | 283 |
| Data engineering/Analytics | 253 |
| Backend/APIs | 225 |
| Cloud-native/Containers | 210 |
| Web standards | 203 |
| Open source/Research | 194 |
| Mobile | 167 |
| Geospatial/Open mapping | 166 |
| Game development/Unreal Engine | 151 |
| Hardware/IoT/Robotics | 146 |
| Desktop/OS | 141 |
| APIs/Integration | 133 |
| Technology/General | 126 |
| RPA/Automation | 104 |
| Game development/XR | 104 |
| Low-code/App development | 92 |
| DevOps/SRE | 75 |
| Testing/QA | 55 |
| Cloud/AWS | 42 |
| Python | 34 |
| Accessibility/UX | 33 |
| Web3/Blockchain | 25 |
| Geospatial | 22 |
| Scientific computing | 19 |
| Networking/Telecom | 19 |
| Open source/Linux | 13 |
| Open source/General | 12 |
| Bioinformatics/HealthTech | 8 |
| DevOps/Salesforce | 6 |
| Entrepreneurship | 6 |
| FinTech | 4 |
## Country / territory index
| Code | Country/scope | Rows | File(s) |
|---|---|---:|---|
| AD | Andorra | 2 | [world_01.txt](world_01.txt) |
| AE | United Arab Emirates | 35 | [world_01.txt](world_01.txt) |
| AF | Afghanistan | 1 | [world_01.txt](world_01.txt) |
| AL | Albania | 11 | [world_01.txt](world_01.txt) |
| AM | Armenia | 7 | [world_01.txt](world_01.txt) |
| AO | Angola | 8 | [world_01.txt](world_01.txt) |
| AR | Argentina | 36 | [world_01.txt](world_01.txt) |
| AT | Austria | 54 | [world_01.txt](world_01.txt) |
| AU | Australia | 131 | [world_01.txt](world_01.txt) |
| AW | Aruba | 1 | [world_01.txt](world_01.txt) |
| AZ | Azerbaijan | 10 | [world_01.txt](world_01.txt) |
| BA | Bosnia and Herzegovina | 4 | [world_01.txt](world_01.txt) |
| BD | Bangladesh | 30 | [world_01.txt](world_01.txt) |
| BE | Belgium | 40 | [world_01.txt](world_01.txt) |
| BF | Burkina Faso | 1 | [world_01.txt](world_01.txt) |
| BG | Bulgaria | 21 | [world_01.txt](world_01.txt) |
| BH | Bahrain | 7 | [world_01.txt](world_01.txt) |
| BI | Burundi | 2 | [world_01.txt](world_01.txt) |
| BJ | Benin | 6 | [world_01.txt](world_01.txt) |
| BN | Brunei Darussalam | 1 | [world_01.txt](world_01.txt) |
| BO | Bolivia | 20 | [world_01.txt](world_01.txt) |
| BR | Brazil | 201 | [world_01.txt](world_01.txt) |
| BW | Botswana | 2 | [world_01.txt](world_01.txt) |
| BY | Belarus | 3 | [world_01.txt](world_01.txt) |
| CA | Canada | 208 | [world_01.txt](world_01.txt) |
| CD | Congo, The Democratic Republic of the | 7 | [world_01.txt](world_01.txt) |
| CH | Switzerland | 71 | [world_01.txt](world_01.txt) |
| CI | Côte d'Ivoire | 12 | [world_01.txt](world_01.txt) |
| CL | Chile | 21 | [world_01.txt](world_01.txt) |
| CM | Cameroon | 19 | [world_01.txt](world_01.txt) |
| CN | China | 110 | [world_01.txt](world_01.txt) |
| CO | Colombia | 47 | [world_01.txt](world_01.txt) |
| CR | Costa Rica | 25 | [world_01.txt](world_01.txt) |
| CY | Cyprus | 7 | [world_01.txt](world_01.txt) |
| CZ | Czechia | 30 | [world_01.txt](world_01.txt) |
| DE | Germany | 416 | [world_01.txt](world_01.txt) |
| DK | Denmark | 31 | [world_01.txt](world_01.txt) |
| DO | Dominican Republic | 4 | [world_01.txt](world_01.txt) |
| DZ | Algeria | 12 | [world_01.txt](world_01.txt) |
| EC | Ecuador | 18 | [world_01.txt](world_01.txt) |
| EE | Estonia | 10 | [world_01.txt](world_01.txt) |
| EG | Egypt | 57 | [world_01.txt](world_01.txt) |
| ES | Spain | 182 | [world_01.txt](world_01.txt) |
| ET | Ethiopia | 10 | [world_01.txt](world_01.txt) |
| FI | Finland | 40 | [world_01.txt](world_01.txt) |
| FO | Faroe Islands | 1 | [world_01.txt](world_01.txt) |
| FR | France | 165 | [world_01.txt](world_01.txt) |
| GA | Gabon | 1 | [world_01.txt](world_01.txt) |
| GB | United Kingdom | 220 | [world_01.txt](world_01.txt) |
| GE | Georgia | 9 | [world_01.txt](world_01.txt) |
| GH | Ghana | 30 | [world_01.txt](world_01.txt) |
| GM | Gambia | 2 | [world_01.txt](world_01.txt) |
| GN | Guinea | 1 | [world_01.txt](world_01.txt) |
| GR | Greece | 29 | [world_01.txt](world_01.txt) |
| GT | Guatemala | 12 | [world_01.txt](world_01.txt) |
| HK | Hong Kong | 22 | [world_01.txt](world_01.txt) |
| HN | Honduras | 7 | [world_01.txt](world_01.txt) |
| HR | Croatia | 18 | [world_01.txt](world_01.txt) |
| HU | Hungary | 19 | [world_01.txt](world_01.txt) |
| ID | Indonesia | 94 | [world_01.txt](world_01.txt) |
| IE | Ireland | 28 | [world_01.txt](world_01.txt) |
| IL | Israel | 17 | [world_01.txt](world_01.txt) |
| IN | India | 1,207 | [india.txt](india.txt) |
| IQ | Iraq | 7 | [world_01.txt](world_01.txt) |
| IR | Iran | 2 | [world_01.txt](world_01.txt) |
| IS | Iceland | 6 | [world_01.txt](world_01.txt) |
| IT | Italy | 114 | [world_01.txt](world_01.txt), [world_02.txt](world_02.txt) |
| JO | Jordan | 15 | [world_02.txt](world_02.txt) |
| JP | Japan | 114 | [world_02.txt](world_02.txt) |
| KE | Kenya | 54 | [world_02.txt](world_02.txt) |
| KG | Kyrgyzstan | 1 | [world_02.txt](world_02.txt) |
| KR | South Korea | 64 | [world_02.txt](world_02.txt) |
| KW | Kuwait | 4 | [world_02.txt](world_02.txt) |
| KY | Cayman Islands | 1 | [world_02.txt](world_02.txt) |
| KZ | Kazakhstan | 19 | [world_02.txt](world_02.txt) |
| LA | Laos | 1 | [world_02.txt](world_02.txt) |
| LB | Lebanon | 10 | [world_02.txt](world_02.txt) |
| LK | Sri Lanka | 12 | [world_02.txt](world_02.txt) |
| LS | Lesotho | 2 | [world_02.txt](world_02.txt) |
| LT | Lithuania | 8 | [world_02.txt](world_02.txt) |
| LU | Luxembourg | 8 | [world_02.txt](world_02.txt) |
| LV | Latvia | 13 | [world_02.txt](world_02.txt) |
| LY | Libya | 2 | [world_02.txt](world_02.txt) |
| MA | Morocco | 23 | [world_02.txt](world_02.txt) |
| MD | Moldova | 4 | [world_02.txt](world_02.txt) |
| ME | Montenegro | 1 | [world_02.txt](world_02.txt) |
| MG | Madagascar | 5 | [world_02.txt](world_02.txt) |
| MK | North Macedonia | 6 | [world_02.txt](world_02.txt) |
| ML | Mali | 1 | [world_02.txt](world_02.txt) |
| MM | Myanmar | 3 | [world_02.txt](world_02.txt) |
| MN | Mongolia | 4 | [world_02.txt](world_02.txt) |
| MO | Macao | 1 | [world_02.txt](world_02.txt) |
| MR | Mauritania | 1 | [world_02.txt](world_02.txt) |
| MT | Malta | 2 | [world_02.txt](world_02.txt) |
| MU | Mauritius | 9 | [world_02.txt](world_02.txt) |
| MW | Malawi | 1 | [world_02.txt](world_02.txt) |
| MX | Mexico | 72 | [world_02.txt](world_02.txt) |
| MY | Malaysia | 37 | [world_02.txt](world_02.txt) |
| MZ | Mozambique | 2 | [world_02.txt](world_02.txt) |
| NA | Namibia | 3 | [world_02.txt](world_02.txt) |
| NE | Niger | 5 | [world_02.txt](world_02.txt) |
| NG | Nigeria | 142 | [world_02.txt](world_02.txt) |
| NI | Nicaragua | 9 | [world_02.txt](world_02.txt) |
| NL | Netherlands | 92 | [world_02.txt](world_02.txt) |
| NO | Norway | 40 | [world_02.txt](world_02.txt) |
| NP | Nepal | 19 | [world_02.txt](world_02.txt) |
| NZ | New Zealand | 31 | [world_02.txt](world_02.txt) |
| OM | Oman | 2 | [world_02.txt](world_02.txt) |
| PA | Panama | 8 | [world_02.txt](world_02.txt) |
| PE | Peru | 29 | [world_02.txt](world_02.txt) |
| PF | French Polynesia | 1 | [world_02.txt](world_02.txt) |
| PH | Philippines | 57 | [world_02.txt](world_02.txt) |
| PK | Pakistan | 95 | [world_02.txt](world_02.txt) |
| PL | Poland | 80 | [world_02.txt](world_02.txt) |
| PR | Puerto Rico | 2 | [world_02.txt](world_02.txt) |
| PS | Palestine, State of | 7 | [world_02.txt](world_02.txt) |
| PT | Portugal | 51 | [world_02.txt](world_02.txt) |
| PY | Paraguay | 3 | [world_02.txt](world_02.txt) |
| QA | Qatar | 3 | [world_02.txt](world_02.txt) |
| RO | Romania | 34 | [world_02.txt](world_02.txt) |
| RS | Serbia | 17 | [world_02.txt](world_02.txt) |
| RU | Russian Federation | 35 | [world_02.txt](world_02.txt) |
| RW | Rwanda | 6 | [world_02.txt](world_02.txt) |
| SA | Saudi Arabia | 32 | [world_02.txt](world_02.txt) |
| SC | Seychelles | 1 | [world_02.txt](world_02.txt) |
| SD | Sudan | 4 | [world_02.txt](world_02.txt) |
| SE | Sweden | 57 | [world_02.txt](world_02.txt) |
| SG | Singapore | 27 | [world_02.txt](world_02.txt) |
| SI | Slovenia | 12 | [world_02.txt](world_02.txt) |
| SK | Slovakia | 9 | [world_02.txt](world_02.txt) |
| SN | Senegal | 6 | [world_02.txt](world_02.txt) |
| SO | Somalia | 1 | [world_02.txt](world_02.txt) |
| SS | South Sudan | 1 | [world_02.txt](world_02.txt) |
| SV | El Salvador | 9 | [world_02.txt](world_02.txt) |
| SX | Sint Maarten (Dutch part) | 1 | [world_02.txt](world_02.txt) |
| SY | Syria | 1 | [world_02.txt](world_02.txt) |
| SZ | Eswatini | 1 | [world_02.txt](world_02.txt) |
| TG | Togo | 4 | [world_02.txt](world_02.txt) |
| TH | Thailand | 24 | [world_02.txt](world_02.txt) |
| TJ | Tajikistan | 2 | [world_02.txt](world_02.txt) |
| TM | Turkmenistan | 1 | [world_02.txt](world_02.txt) |
| TN | Tunisia | 26 | [world_02.txt](world_02.txt) |
| TR | Türkiye | 105 | [world_02.txt](world_02.txt) |
| TT | Trinidad and Tobago | 2 | [world_02.txt](world_02.txt) |
| TW | Taiwan | 52 | [world_02.txt](world_02.txt) |
| TZ | Tanzania | 7 | [world_02.txt](world_02.txt) |
| UA | Ukraine | 51 | [world_02.txt](world_02.txt) |
| UG | Uganda | 31 | [world_02.txt](world_02.txt) |
| US | United States | 1,284 | [world_02.txt](world_02.txt), [world_03.txt](world_03.txt) |
| UY | Uruguay | 9 | [world_03.txt](world_03.txt) |
| UZ | Uzbekistan | 9 | [world_03.txt](world_03.txt) |
| VE | Venezuela | 7 | [world_03.txt](world_03.txt) |
| VN | Vietnam | 34 | [world_03.txt](world_03.txt) |
| XK | Kosovo | 3 | [world_03.txt](world_03.txt) |
| YE | Yemen | 4 | [world_03.txt](world_03.txt) |
| ZA | South Africa | 27 | [world_03.txt](world_03.txt) |
| ZM | Zambia | 4 | [world_03.txt](world_03.txt) |
| ZW | Zimbabwe | 8 | [world_03.txt](world_03.txt) |
| GLOBAL | Global | 1 | [global_or_unknown_01.txt](global_or_unknown_01.txt) |
| MULTI | Multi | 1 | [global_or_unknown_01.txt](global_or_unknown_01.txt) |
| UNKNOWN | Unknown | 3,015 | [global_or_unknown_01.txt](global_or_unknown_01.txt), [global_or_unknown_02.txt](global_or_unknown_02.txt) |
## Source and status IDs
See [community_directory_attribution.txt](../community_directory_attribution.txt) for source licenses and [community_groups.txt](../community_groups.txt) for provenance. Dec 27 community directory snapshots enriched with public Dec 28 Open Collective account tags and country (documented [accounts query](https://graphql-docs-v2.opencollective.com/queries/accounts)). Only public community names/URLs, location labels, public project tags, and event-mode counts retained, no private member records or organizer contacts.
- N01 = AWS user/student group
- N02 = Atlassian
- N03 = CNCF group
- N04 = Copado
- N05 = Databricks
- N06 = GDG
- N07 = Global AI Community
- N08 = Hackerspace
- N09 = Independent tech community
- N10 = Java User Group
- N11 = Linux Foundation
- N12 = MuleSoft
- N13 = OWASP
- N14 = Open source community
- N15 = Open source project collective
- N16 = OpenStreetMap / YouthMappers
- N17 = OutSystems
- N18 = PyLadies
- N19 = Salesforce Trailblazer
- N20 = Security BSides chapter
- N21 = UiPath
- N22 = Unreal Engine
- N23 = W3C community group
- N24 = WordPress group
- N25 = Zulip public community
- S01 = https://ace.atlassian.com/
- S02 = https://bsides.org/chapters/
- S03 = https://builder.aws.com/community/student-builder-groups
- S04 = https://builder.aws.com/community/user-groups
- S05 = https://communities.unrealengine.com/
- S06 = https://community.linuxfoundation.org/
- S07 = https://community.uipath.com/
- S08 = https://community.zulip.com/communities/
- S09 = https://dev.java/community/jugs/
- S10 = https://developers.opencollective.com/queries/accounts
- S11 = https://events.wordpress.org/group/
- S12 = https://gdg.community.dev/
- S13 = https://github.com/MartinRosenberg/Awesome-Tech-Communities
- S14 = https://github.com/OWASP/owasp.github.io/blob/main/_data/chapters.json
- S15 = https://github.com/chaoss/oscdb
- S16 = https://github.com/osmlab/osm-community-index
- S17 = https://globalai.community/chapters
- S18 = https://meetups.mulesoft.com/
- S19 = https://ocgroups.dev/explore?entity=groups&community%5B0%5D=cncf
- S20 = https://opencollective.com/europe
- S21 = https://opencollective.com/numfocus
- S22 = https://opencollective.com/opensource
- S23 = https://pyladies.com/locations/
- S24 = https://trailblazercommunitygroups.com/
- S25 = https://usergroups.copado.com/
- S26 = https://usergroups.databricks.com/
- S27 = https://usergroups.outsystems.com/
- S28 = https://wiki.hackerspaces.org/List_of_Hacker_Spaces
- S29 = https://wordpress.github.io/wp-events-dashboard/
- S30 = https://www.w3.org/community/groups/
- D01 = community_directory_listed
- D02 = curated_candidate_unchecked
- D03 = directory_listed
- D04 = directory_marks_active
- D05 = public_collective_not_event_verified
- D06 = publisher_recent_or_fading
- S31 = https://awsugsurat.com/
- S32 = https://www.meetup.com/aws-sbg-at-bhagwan-mahavir-college-of-engineering-and-tech/
- D07 = organizer_group_page_verified (public page and locality checked, individual event eligibility varies)
Discovery candidates only. Cross-platform aliases may still represent the same underlying community. Do not feed the directory directly into sources.txt; verify terms and supported adapters first. No live polling configuration changed.
