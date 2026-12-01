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
