# HOLONOʻO — Daily Dive Question Bank Lab

**Status:** Research draft only — not approved for gameplay  
**Research snapshot:** January 2, 2027  
**Production impact:** None. This file does not change the live question bank, accepted answers, scoring, or current edition.

## Why this file exists

The current seven-question Daily Dive already covers islands/islets/atolls, Waikīkī roads, populated places, named waterfalls, named summits, high schools, and K/M hiking trails. The current embedded bank contains 2,234 accepted answer records across those seven categories. New categories should add genuinely different local knowledge rather than repackage an existing question.

The goal is to build answer banks from clear, auditable sources, with explicit inclusion rules, island tags, variant spellings, and notes for ambiguous names. Do not publish any of these prompts or answer lists until they have been reviewed.

## Best candidates to build next

### 1. Ahupuaʻa

**Draft prompt:** “Name one ahupuaʻa in Hawaiʻi.”

**Draft help text:** “Use a named ahupuaʻa in the State of Hawaiʻi’s current State GIS ahupuaʻa layer. Moku, islands, neighborhoods, and other land divisions no count.”

**Primary source:** [Hawaiʻi State GIS — Ahupuaa feature layer](https://geodata.hawaii.gov/arcgis/rest/services/HistoricCultural/MapServer/1)

**Why this is strong**
- The layer is statewide and has a dedicated ahupuaʻa name field.
- It includes diacritical marks and records the names as historic land divisions.
- State GIS metadata documents updates by DLNR’s State Historic Preservation Division, including a July 2026 update to the moku and ahupuaʻa layers for part of east Oʻahu.

**Eligibility rules to test**
- Only records with a non-empty ahupuaʻa name; do not count “N/A”.
- One canonical record per named ahupuaʻa. Keep island and moku as metadata.
- If the same name occurs in more than one place, qualify the canonical answer by island or moku; do not let one bare answer accidentally score for multiple distinct places.
- Preserve the official spelling and diacritics; add predictable unaccented/ASCII spellings as aliases.
- Do not add names from memory or from unrelated maps unless they are independently sourced and explicitly marked as supplemental.

**Cultural and accuracy note:** The State GIS metadata says the layer is based on historic mapping and is not survey-grade or checked for legal validity. It is a usable, documented game source, not a claim that one map settles every historical or cultural question about ahupuaʻa. Explain that scope in internal documentation.

**Build priority:** Very high.

### Draft answer data created

A first-pass, **unpublished** State Parks system answer file now exists at [`docs/drafts/state-parks-answer-bank.json`](drafts/state-parks-answer-bank.json). It has 52 source-listed units across Oʻahu, Kauaʻi, Hawaiʻi Island, Maui, and Molokaʻi. It deliberately contains no aliases, points, or rarity tiers yet; those need human review, exact orthography checking, and a duplicate/ambiguity pass.

### 2. Hawaiʻi State Parks system sites

**Draft prompt:** “Name one site in the Hawaiʻi State Parks system.”

**Draft help text:** “Count the named units listed by DLNR State Parks on its island pages. Parks, recreation areas, waysides, monuments, historic sites, scenic shorelines, wilderness parks, and recreational piers all count. Trails inside a park no count.”

**Primary sources (DLNR Division of State Parks):**
- [Kauaʻi parks](https://dlnr.hawaii.gov/dsp/parks/kauai/)
- [Oʻahu parks](https://dlnr.hawaii.gov/dsp/parks/oahu/)
- [Hawaiʻi Island parks](https://dlnr.hawaii.gov/dsp/parks/hawaii/)
- [Maui parks](https://dlnr.hawaii.gov/dsp/parks/maui/)
- [Molokaʻi parks](https://dlnr.hawaii.gov/dsp/parks/molokai/)
- [State Parks brochures and visitor guide](https://dlnr.hawaii.gov/dsp/brochures/)

**Why this is strong**
- There is an official list split across all five major islands.
- DLNR describes the system as having 50+ parks covering roughly 30,000 acres.
- The category has good island variety and more than just famous beach parks.

**Eligibility rules to test**
- Use only named units on the official DLNR island lists for the current edition.
- Include official unit types even when the title does not literally end in “State Park” (for example, state waysides and state recreation areas).
- Exclude trails, lookouts within a listed unit, campgrounds, individual heiau, and other internal features unless DLNR lists them as a separate park-system unit.
- Where one unit has a variant or shortened name, map it to one canonical name.
- Do not mix in county parks unless a separate county-park question is created.

**Build priority:** Very high. A full initial bank can be assembled island-by-island from the official pages.

### 3. 2020 Census-designated places (letter-filtered)

**Draft prompt template:** “Name a 2020 Census-designated place in Hawaiʻi that starts with [LETTER].”

**Alternative template:** “Name a 2020 Census-designated place in Hawaiʻi between [LETTER] and [LETTER], inclusive.”

**Primary sources:**
- [DBEDT Census — 2020 CDP links by county](https://census.hawaii.gov/acs/acs-2020/)
- [Hawaiʻi State GIS — 2020 Census Designated Places metadata](https://www.arcgis.com/sharing/rest/content/items/3c7011c057564757be1e2a38e0512f3f/info/metadata/metadata.xml?format=default&output=html)
- [Census Bureau explanation of CDPs](https://www.census.gov/programs-surveys/geography/about/glossary.html)

**Why this is strong**
- It creates many possible editions from one consistent dataset.
- The exact letter condition makes the task clear and produces controllable difficulty.
- Hawaiʻi has no incorporated places recognized by the Census Bureau; places in its decennial census products are CDPs.

**Eligibility rules to test**
- Freeze the source vintage to the **2020 Census** for this bank. Do not silently mix 2010, 2020, and later boundary vintages.
- The accepted answer is the official 2020 CDP name. Store county/island and 2020 population as metadata, not as part of the answer.
- Do not include neighborhoods, subdivisions, ahupuaʻa, or mailing-address localities unless they are actual 2020 CDPs.
- Do not count “Honolulu city” separately from Honolulu County; Census notes that the City of Honolulu is coextensive with Honolulu County and does not show it as a separate CDP.
- Choose the letter or range only after counting the candidate names. Aim for a bank large enough to give a meaningful rarity spread; avoid selecting a letter purely because it sounds hard.

**Build priority:** Very high.

### 4. Named streams and rivers

**Draft prompt:** “Name one named stream or river in Hawaiʻi.”

**Draft help text:** “Named streams, creeks, and rivers in Hawaiʻi count. Unnamed drainage channels and irrigation ditches no count.”

**Primary source:** [USGS GNIS Domestic Names data](https://www.usgs.gov/us-board-on-geographic-names/download-gnis-data)

**Hawaiʻi cross-check:** [Hawaiʻi State GIS — Streams (DAR) layer metadata](https://geodata.hawaii.gov/arcgis/rest/services/FreshWater/MapServer/1/metadata?f=html&format=default)

**Why this is strong**
- GNIS is the federal repository for official geographic names and its domestic names data is refreshed every other month.
- GNIS provides feature names, locations, counties, and variant names, and the Stream feature class includes streams and river-type names.
- Hawaiʻi’s DAR freshwater resources describe a database that covers perennial and intermittent streams, reservoirs, lakes, ponds, ditches, and diversions.

**Important data-age note**
- The DAR Streams GIS layer is valuable as a Hawaiʻi cross-check, but its metadata says the underlying stream data is current as of March 2008. Use current GNIS as the primary source for the initial answer bank; use DAR to identify local stream/tributary terminology, not as proof of current completeness.

**Eligibility rules to test**
- Include GNIS Stream features whose state is Hawaiʻi.
- Include a named river as a stream answer; the game prompt should say “stream or river” so players are not tripped up by the feature-class terminology.
- Decide whether to include named tributaries. Recommended: yes, where GNIS gives the tributary a distinct named feature.
- Exclude irrigation ditches, canals, drains, and unnamed stream segments.
- Resolve duplicated stream names using county/island qualifiers in the canonical answer when needed.
- Use GNIS variant names as aliases, but do not accept a short alias that could refer to several different streams.

**Build priority:** High, but it requires a careful GNIS export and duplicate review.

## Good niche idea: match a business chain to a real community

Instead of asking “What town has a restaurant?” and relying on the address label the business chooses, use the 2020 Census CDP boundaries to turn the question into a precise geographic test.

### 5. CDPs with a Zippy’s

**Draft prompt:** “Name a 2020 Census-designated place in Hawaiʻi with a Zippy’s location.”

**Primary source:** [Zippy’s official location finder](https://www.zippys.com/locations)

**Current locator notes:** The official locator includes Hawaiʻi locations and Las Vegas locations. Keep only Hawaiʻi addresses. The page also displays temporary closures and upcoming closures, so snapshot the locator on the edition’s source date and decide how to handle those statuses before publishing.

**Build method**
1. Export the active Hawaiʻi restaurant addresses from the official Zippy’s locator.
2. Remove non-Hawaiʻi locations.
3. Decide whether temporarily closed or closing-soon locations count; recommended rule: exclude locations marked temporarily closed or with a published closing date on the snapshot date.
4. Geocode each remaining street address.
5. Spatially join the points to the 2020 Census CDP polygons.
6. Deduplicate the resulting CDP names and keep the store address as supporting evidence, not as an answer.
7. Manually review border cases and addresses that geocode to a shopping center or parcel edge.

**Build priority:** High and fun. It has a clear Hawaiʻi connection and produces a recognizable set of answers.

### 6. CDPs with a 7-Eleven

**Draft prompt:** “Name a 2020 Census-designated place in Hawaiʻi with a 7-Eleven.”

**Primary source:** [7-Eleven Hawaiʻi official location list](https://7elevenhawaii.com/locations/)

**Build method:** Same CDP spatial-join workflow as Zippy’s. Use only the Hawaiʻi chain’s official Hawaiʻi stores and snapshot the locator date. This probably yields a much broader and easier bank than Zippy’s.

**Build priority:** Medium-high. Good as a contrast to Zippy’s, but check whether the list makes the answer bank too common.

### 7. CDPs with L&L Hawaiian Barbecue

**Draft prompt:** “Name a 2020 Census-designated place in Hawaiʻi with an L&L Hawaiian Barbecue location.”

**Primary source:** [L&L Hawaiian Barbecue official location finder](https://www.hawaiianbarbecue.com/locations) and [locations by state/island](https://www.hawaiianbarbecue.com/ll-locations-listing)

**Why it may work:** It is a clearly defined restaurant brand with many Hawaiʻi locations and a local identity, unlike a subjective category such as “Hawaiian restaurant.”

**Build method:** Use only Hawaiʻi addresses, then spatially join them to 2020 CDP polygons. The chain has many locations outside Hawaiʻi, so strict geographic filtering is required.

**Build priority:** Medium-high.

**General rule for chain questions:** Store an edition-date snapshot of the official location list, the source URL, address, geocoded coordinates, CDP result, and store status. Do not rely on a manually typed “city” field as the town definition. Business locations change, so these questions need periodic refreshes.

## Other categories worth investigating

### 8. Named beaches

**Draft prompt:** “Name a named beach in Hawaiʻi.”

This is an excellent-feeling category, but the answer source needs more work before the bank is reliable. A beach-monitoring list is only a list of sampled beaches, not a complete list of named beaches. A general beach question needs a curated, cross-island source rule that can distinguish a named beach from a beach park, surf break, shoreline, and bay.

**Possible research starting points**
- [Hawaiʻi Department of Health — Beach Monitoring Program](https://health.hawaii.gov/cwb/beach-monitoring/)
- [Hawaiʻi State Parks with beaches](https://www.hawaiistateparks.org/beaches)
- USGS GNIS/Names data and county beach-park lists, where appropriate.

**Recommendation:** Keep this as a high-priority research topic, but do not build an “all named beaches” answer bank from the monitoring list alone.

### 9. Numbered highways / state routes

**Draft prompt:** “Name a numbered State or County highway route in Hawaiʻi.”

**Primary research source:** [Hawaiʻi Department of Transportation — Federal-Aid Functional Classification Update and Policy](https://hidot.hawaii.gov/highways/files/2026/04/250910-FCUpdateMethods_v4_approved_ADA.pdf)

The HDOT policy explains that numbered State and County routes have two-, three-, or four-digit numbers and that the first digit is associated with the island: Hawaiʻi (1 or 2), Maui (3), Molokaʻi/Lānaʻi (4), Kauaʻi (5), and Oʻahu (6–9). It also explains that route numbers can change as the road network changes.

**Eligibility rules to test**
- Use only a route number in HDOT’s current route inventory.
- Store route number, route name, island, and whether it is State- or County-owned.
- Decide whether interstates such as H-1, H-2, H-201, and H-3 are included; recommended: yes, but keep their canonical format distinct from plain State Route numbers.
- Do not accept ordinary street names unless they are explicitly part of a numbered route in the source.

**Build priority:** Medium. It needs a current route inventory, not just the policy document.

### 10. County parks

**Draft prompt:** “Name a county park in Hawaiʻi.”

Hawaiʻi State GIS has a statewide-named County Parks layer, but its metadata says the merged statewide dataset currently covers Hawaiʻi County and Honolulu County only. It is therefore not a complete statewide source for Kauaʻi and Maui counties.

**Recommendation:** Do not use that one layer as a statewide bank. Either build each county’s list from its own parks department, or keep the question island/county-specific.

## Related official datasets for future ideas

The State GIS Infrastructure service also lists layers for state parks, county parks, public schools, private schools, state libraries, small boat harbors, commercial harbors, airports, and golf courses. These are promising seeds for additional questions after the most interesting categories above are built.

- [Hawaiʻi State GIS — Infrastructure layers](https://geodata.hawaii.gov/arcgis/rest/services/Infrastructure/MapServer/layers)
- [Hawaiʻi State GIS — County Parks layer metadata](https://geodata.hawaii.gov/arcgis/rest/services/Infrastructure/MapServer/30)
- [Hawaiʻi State Parks — About Our Parks](https://dlnr.hawaii.gov/dsp/parks/about-our-%20parks/)

## Recommended build order

1. **Ahupuaʻa:** a strong cultural/geographic category with a statewide GIS layer and a recent 2026 update. Carefully preserve island/moku tags and metadata cautions.
2. **State Parks system sites:** very straightforward to compile from DLNR’s five island lists.
3. **2020 CDPs by selected letter/range:** exact definition and repeatable letter-filtered editions.
4. **Zippy’s in a CDP:** fun, local, and distinctive; requires location snapshot + geospatial join.
5. **Named streams/rivers:** potentially deep answer pool; use GNIS as the current primary source and DAR as cross-check.
6. **L&L / 7-Eleven in a CDP:** broaden the business-chain theme after Zippy’s.
7. **Named beaches and numbered highways:** keep researching because their answer-bank rules need more work.

## Database fields to use for each future question

For a future draft answer-bank record, keep these fields in the research layer before transforming anything into the gameplay JSON:

- `question_key`
- `canonical`
- `aliases`
- `island`
- `county`
- `source_name`
- `source_url`
- `source_feature_id` (when supplied by the source)
- `source_checked_at`
- `edition_snapshot_date` (required for changing business locations)
- `eligibility_note`
- `ambiguous_aliases`
- `preferred_aliases`
- `verification_status` (unreviewed / source-checked / manually-reviewed / approved)

Keep the answer-bank research source records separate from the live `BANKS` in `index.html`. Once a round has been reviewed and approved, convert only approved canonical answers and aliases into the production bank.

## Source references

- Hawaiʻi State GIS Ahupuaa layer: https://geodata.hawaii.gov/arcgis/rest/services/HistoricCultural/MapServer/1
- Ahupuaa layer metadata: https://files.hawaii.gov/dbedt/op/gis/data/ahupuaa.pdf
- DLNR State Parks: https://dlnr.hawaii.gov/dsp/parks/
- DBEDT 2020 Census CDP page: https://census.hawaii.gov/acs/acs-2020/
- Census CDP glossary: https://www.census.gov/programs-surveys/geography/about/glossary.html
- USGS GNIS downloads: https://www.usgs.gov/us-board-on-geographic-names/download-gnis-data
- Hawaiʻi DAR Freshwater survey database: https://dlnr.hawaii.gov/dar/habitat/about-streams/survey-data/
- Hawaiʻi Streams DAR GIS layer: https://geodata.hawaii.gov/arcgis/rest/services/FreshWater/MapServer/1
- Zippy’s locations: https://www.zippys.com/locations
- 7-Eleven Hawaiʻi locations: https://7elevenhawaii.com/locations/
- L&L Hawaiian Barbecue locations: https://www.hawaiianbarbecue.com/locations
- Hawaiʻi Beach Monitoring Program: https://health.hawaii.gov/cwb/beach-monitoring/
- HDOT highway classification policy: https://hidot.hawaii.gov/highways/files/2026/04/250910-FCUpdateMethods_v4_approved_ADA.pdf
- State GIS Infrastructure layers: https://geodata.hawaii.gov/arcgis/rest/services/Infrastructure/MapServer/layers
