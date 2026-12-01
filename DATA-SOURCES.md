# Open Atlas source snapshots, 18 November 2026

Camera metadata: official Caltrans CWWP2, NDDOT, TfL, Hong Kong TD, Fintraffic Digitraffic, Statens vegvesen OGC, Ontario 511, FL511, Georgia 511, Idaho 511. Dynamic Singapore data.gov.sg. Swiss direct MeteoSwiss/Geneva and public Roundshot operator previews. New Zealand API returned 503 during this update and was not added. Cameras have public operator source links. No authentication-restricted cameras are included.

Image health: web/data/camera-audit.json records a spaced 16-view sample from each main region, all original Swiss images and newly imported Swiss previews. Delivery is distinct from scene freshness. Known Georgia unavailable-placeholder SHA-256 is rejected. Unsampled views remain labeled untested. Runtime only delivers an image for a registered camera ID, never an arbitrary URL. Provider caches/cadences apply. Catalogs are snapshots and require later imports; they do not update themselves automatically.

OpenAI Signals v3.0: https://cdn.openai.com/signals/data-download-csv.zip . Latest quarter in downloaded country/state rank files is 2026-07-01 (Q3 2026). CC BY 4.0. Chatterji et al. (2026). Consumer ChatGPT messages per capita, rank only; population estimates 2023. Countries without published values remain unknown.

Anthropic Economic Index, release 2026-06-26: https://huggingface.co/datasets/Anthropic/EconomicIndex/resolve/main/release_2026_06_26/data/aei_claude_ai_2026-06-26.csv . Filter overall, date_start 2026-05-01, date_end 2026-06-01; usage_pct and usage_per_capita_index. Country shares relative to global; U.S. state shares relative to U.S. Claude. Working-age population index has a different denominator from OpenAI. Data documentation licenses data CC-BY. Massenkoff et al. (2026). No all-provider inference or individual-user data.

Conflict events: https://ucdp.uu.se/downloads/candidateged/GEDEvent_v26_0_9.csv . UCDP Candidate 26.0.9, September 2026, CC BY 4.0. Hegre, Croicu, Eck & Högbladh (2020). Converted to markers; publication lag and location precision retained. No current frontline claims.

Data centers: https://kiankyars.github.io/datacenter-atlas/downloads/latest/sites.geojson and projects.csv . Kian Kyars, Data Center Atlas, CC BY 4.0, updated 2026-11-11. 1,195 Point geometries mapped; non-point geometries omitted. Structured AI workload statements from project workloads and original imported source records determine AI labels, including planned workloads. No free-text keyword inference. Dated status, original evidence link and coordinate scope are displayed. No claim of complete global inventory.

Boundaries: datasets/geo-countries (Natural Earth), PublicaMundi/MappingAPI US states; country rings downsampled for display. Boundaries are cartographic references, not a statement about disputed sovereignty.

Radar: RainViewer plus independent Iowa State University IEM NWS NEXRAD n0q WMS. Radar is precipitation reflectivity. No operational military radar or private drone footage.

## Visible cameras and ND travel layers update

Camera wall displays a paginated set of current images, source labels and explicit video badges. Existing 3,034 catalog video entries are separately filterable (Caltrans HLS and TfL MP4 clips). NDDOT image entries remain labeled stills. Official NDDOT camera gallery is embedded directly with its source link; map tab is also available in that application, but requires WebGL2.

Native ND road map: worker fetches only the documented roads/alerts/workzones/travelalerts GeoJSON sources, transforms them into reduced public fields and returns a shared snapshot cached for five minutes. ETL source files are not fetched directly by visitors. Administrative editor names and unrelated properties are discarded. Per-layer errors, acquisition time, report dates and as-is notice are displayed. Acquisition time is distinct from event/update time. Owner-private, individual noncommercial use is preserved. Source terms: https://www.dot.nd.gov/construction-and-planning/planning-process/gis-and-mapping/web-map-services .

## Worldwide camera and public activity directory, 19 November 2026

web/data/activity-sources.json contains 29 public source records. Eight curated camera destinations span North America, South America, Europe, Africa, Asia and Oceania, plus SkylineWebcams country browsing and EarthCam. Locations mark approximate destinations, not measured camera coordinates. Source pages list the cameras as live; no playback verification is claimed. These source links are separate from the imported image wall and image proxy allowlist.

Local snow sources: City of Fargo Public Works Services Tracker (fargo.focus511.com, linked from the official city page), NDDOT travel map (equipped state plow positions/photos per its February 24, 2026 announcement), MnDOT 511 plow cameras, Moorhead snow removal information, West Fargo official tracker page. Moorhead municipal live GPS was not confirmed. Fargo street-service coverage is not labeled truck GPS. External provider viewers load only after user selection with a source-site fallback.

Incident sources: ND Roads, Minnesota 511, Fargo report requests, Moorhead records requests; official Ontario 511, Traffic Scotland, Live Traffic NSW and New Zealand Police traffic alerts. Regional sites remain source-hosted; there is no aggregated worldwide incident stream. Existing connected ND road alerts remain unchanged.

Police sources: official Fargo/Moorhead/Red River dispatch logs, Cass ND and Clay MN Broadcastify directories, and the international Broadcastify directory. County directories list fire/weather; police audio was not confirmed. Radio category, feed availability, delay and permissions remain with publishers. No encrypted radio access or automatic transcription is attempted.

All new records start unverified by the owner. Owner verification, saved records and reported failures persist locally in openSkyActivity. Source review date is separate from provider data timestamp; unknown data age remains explicit. No background scheduling was added.

## Minnesota statewide travel viewer, December 1, 2026

Minnesota roads & alerts opens the official https://511mn.org/ application in a dedicated panel, with a persistent direct-open fallback. MnDOT's layer help documents Road Reports, Winter Driving, Critical Disruptions, Cameras, Plow Cameras, Weather Warnings, Radar, Traffic Speeds and Trucker Reports: https://home.511mn.org/help/section/how-to-use-the-map-layer-controls.html . Controls and reports belong to the provider, not the Open Sky world-map overlay. No completeness, playback, embedding or current-event verification is implied by loading a frame. State highway/interstate coverage does not imply complete municipal street coverage.

The official CARS hub https://mn.carsprogram.org/hub/index.jsf links to https://www.castlerockits.com/xml-data-feeds, which requires requesting access and receiving credentials. No credentials were requested and no restricted feeds are imported.

Browser QA on December 1: the embedded official Minnesota application loaded its map and report markers. Layer controls were verified for cameras, plow cameras, winter driving, weather alerts, incidents, closures, work zones, future construction and traffic speeds. The launch URL selects these layers plus neighboring-state information at a statewide Minnesota center (46, -94.5, zoom 6). Provider report accuracy and individual camera playback were not audited.

## Local ten-day forecasts

Top-of-page city buttons show Fargo ND, Moorhead MN and Lisbon ND, from Open-Meteo /v1/forecast daily weather_code, temperature_2m_max/min and precipitation_probability_max, forecast_days=10, Fahrenheit, America/Chicago. Forecasts fetch on page load and refresh on request or after 30 minutes while visible. Retrieval time is separate from model issue time; missing data remains unknown and refresh failures preserve earlier data with a notice. Precipitation chance includes rain or snow. Later forecast days are less certain. API documentation: https://open-meteo.com/en/docs .

## U.S. respiratory illness activity, December 1, 2026

CDC state ARI dataset f3zz-zga5 provides overall respiratory illness categories based on emergency department visits. The UI requests the latest reporting week, shades imported state boundaries and leaves missing data gray. This is an activity signal, not a case-count or confirmed cluster map. Broad ARI includes common-cold diagnoses. Alaska, Hawaii and reported territories remain available in the state table; the all-states map control includes Alaska and Hawaii.

CDC wastewater dataset atcp-73re supplies site-level SARS-CoV-2, influenza A and RSV categories with counties served, site identifier, source and provider update. No site-category-to-state-risk aggregation or exact infection location is inferred. High / Very High filtering defaults on; other levels remain available. Per-virus site reports are separate from the ARI map. Influenza A wastewater does not distinguish human from animal sources. Incomplete surveillance is not absence of illness.

Requests go through /api/health, restricted to these two CDC datasets and the three supported viruses. Latest-week reports are cached for one hour after a successful fetch. Failures are not cached as successful responses; refresh remains available. The data limit is checked to avoid silently truncating an entire reporting week. CDC source methods: https://www.cdc.gov/respiratory-viruses/data/activity-levels.html and https://www.cdc.gov/wastewater/respiratory-viruses/state.html . Reporting week, retrieval and source update dates are distinct. Publication does not imply background monitoring while the page is closed.

ARI fallback: a saved CDC snapshot is available for the week ending November 21, retrieved December 1, 2026. It is used only if the live request fails and no map has loaded. The UI identifies it as a saved snapshot and states that live updating failed. State data reported North Dakota and Minnesota as Low and Wyoming as High in that week. These describe broad ARI, not confirmed clusters.

## Navigation, accessibility and static hosting fixes

December 1, 2026: Main views are reduced to four visible actions plus a More views disclosure. Native details/summary sections group camera options, camera lists, map layers, AI controls, viewer help and source notes. Weather remains at the top with a collapse control. Toolbar and notice height are measured to prevent overlapping panels when text or viewport size changes. Status notices occupy their own layout row. Illness map controls are visible independently of the main map.

Accessibility work includes a skip link, explicit dialog names, selected-state attributes, 44px primary controls, readable secondary text, visible keyboard focus, native keyboard disclosures, reduced motion, and an inert mobile sidebar while closed. Dialog Escape handling and focus return were checked in the browser. No claim of a complete WCAG conformance audit is made; provider-hosted iframes are external experiences.

Static hosting regression checks cover missing /api/flights returning 404 and falling back to the fixed public adsb.lol provider, coordinate validation, and a clear missing-server message. A missing ND road route switches to the official ND viewer and disables the unavailable native overlay. Camera images try their official operator image once on proxy failure, retaining a direct source link. Netlify deployment steps accompany the export. No external Netlify deployment was changed in this conversation.

## Los Angeles camera shortcuts, December 1, 2026

Added geographic presets over the existing imported Caltrans camera catalog: West Hollywood nearby freeways (10km around 34.09,-118.3617); Hollywood (6km around 34.1016,-118.3269); Los Angeles (25km around 34.0522,-118.2437); North Hollywood (7km around 34.1722,-118.3781). These are radial discovery areas, not municipal boundaries. Raw matching counts before health filtering at implementation were 56, 21, 332 and 28 respectively. Counts are dated catalog entries, not confirmation of live availability. Results are ordered by distance to the selected center. Camera/source links and optional video remain the existing Caltrans entries. No duplicate cameras were imported or claimed as new feeds.

Caltrans District 7 lists its public cameras and QuickMap at https://dot.ca.gov/caltrans-near-me/district-7/ . West Hollywood public city-street camera playback was not confirmed. Nearby freeway views are explicitly labeled; no restricted city safety cameras are connected.

## Hollywood outage placard fix, December 1, 2026

A targeted check of 56 Caltrans catalog images within 10km of the West Hollywood preset found 47 known Temporarily Unavailable placards and 9 non-placard road images. The source catalog still marked some placards in service. Existing successful JPEG decoding was not sufficient evidence of a road view. Camera-audit.json now records the dated checks and operator-placeholder reasons. Hollywood Blvd and Western Ave returned road scenes; Vine St and Gower St returned the placard. Image delivery does not establish scene freshness; operator timestamps remain essential.

A client-side recognizer matches 64 blue-text and 64 white-background anchor pixels from the visually verified 320x260 Caltrans outage template, excluding its changing timestamp. It is restricted to Caltrans and that image size. It does not attempt general image understanding. Proxy-delivered images can be inspected; direct cross-origin images may prevent pixel reads, in which case the recognizer makes no determination. Dated audit results support HTML-only delivery. Offline placards are excluded from the default view and tested road images rank before unchecked results. The unavailable filter allows retry, and audit-only placard exclusions expire after six hours. Session observations apply until reload.

Video links are labeled unverified rather than advertised as proof of playable video. No offline operator feed was repaired or replaced with unrelated footage. Recognition was checked against actual downloaded Vine St placard and Hollywood Blvd road-image bytes. Caltrans status catalog was retrieved for comparison; no replacement URL was needed for the named cameras.
