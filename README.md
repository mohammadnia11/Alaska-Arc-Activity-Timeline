# Alaska Arc Activity Timeline

An interactive, single-file web visualization of volcanic activity along the Alaska–Aleutian arc from **January 2018 to 11 November 2026**, shown against **M≥7.0 earthquakes** in Alaska and the wider North Pacific (Kamchatka, Kuril Islands, Komandorski Islands, Japan).

**Live page:** https://mohammadnia11.github.io/Alaska-Arc-Activity-Timeline/ (after GitHub Pages is enabled)

## What it shows

- **24 Alaska volcanoes**, ordered west to east along the arc, each with two lanes:
  - **Activity** reported by the Alaska Volcano Observatory (AVO): eruptions, unrest with a raised alert level, seismic unrest without an alert change, and discrete explosions.
  - **Ground deformation** from InSAR or GNSS: uplift (inflation) and subsidence, including windows where the onset is only bracketed (e.g. by a winter data gap).
- **Large earthquakes (M≥7.0)** as circles sized by magnitude and coloured by hypocentre depth, with line styles that show the distance to the nearest volcano (≤300 km, 300–1000 km, >1000 km).
- **InSAR season layer** that separates snow-free summer months (coherent C-band / Sentinel-1) from winter months with low coherence. Selectable windows: Jun–Oct (Wang et al. 2023), Jul–Sep (high edifices), May–Nov (low flanks).
- **After-quake windows** (3, 6 or 12 months) after M≥7.5 events.
- **Linked map** (Albers equal-area, Natural Earth coastline) of volcanoes and earthquakes, with zoom/pan, optional **OPERA DISP-S1 Sentinel-1 frame outlines** (102 ascending, 131 descending), and AV/AK **seismic stations** around the selected volcano.
- **Seismic monitoring table**: operating AV and AK seismic sites within 20 km of each summit (FDSN station metadata), station turnover during the record, and azimuthal gaps.
- **Rough base-rate check**: tests whether new episode onsets cluster after nearby M≥7.5 earthquakes more often than chance (Poisson). Result: no excess beyond chance (e.g. within 300 km and 12 months, 4 of 52 onsets vs ≈3.3 expected, p ≈ 0.4).
- **Source cards**: click any bar, explosion or earthquake to open its card with links to the AVO notice, report or paper behind it. A full data table and source list are at the bottom of the page.

## Key observations

- **No statistical excess** of volcanic onsets after large earthquakes at 300, 1000 or 2000 km. Timing alone is not evidence of triggering; physical measures (stress change, deep long-period event rate, uplift) are needed.
- **Chignik M8.2 (29 Jul 2021)**: followed by Semisopochnoi returning to Watch, Pavlof eruption (unrest began before the quake), an Atka swarm, an Okmok inflation pulse and deep long-period events at Aniakchak that led to the 2022–2023 intrusion.
- **July 2025 (M7.3 Sand Point, M8.8 Kamchatka)**: followed in time by unrest at Shishaldin, Korovin, Pavlof, Kupreanof and Atka, though most lie far from the epicentres.
- **InSAR timing**: several key onsets fall in low-coherence winter months and can only be bracketed between two summers.

## How to use

Open `index.html` in any modern browser. No build step or server is required; everything is in one file (fonts load from Google Fonts).

- **Hover** any bar, circle or line for a preview.
- **Click** a bar or earthquake to pin a card with source links.
- **Click a volcano name** to jump to it on the map, and click a volcano on the map to jump back to its row.
- Use the controls above the timeline to filter earthquakes by magnitude and distance, and to switch on the InSAR season and after-quake windows.
- Light and dark themes follow your system setting.

## Data sources

- Alaska Volcano Observatory (AVO): annual summaries (2019–2024), event pages and Hazard Notification System notices
- Smithsonian Institution, Global Volcanism Program
- USGS earthquake catalogue
- FDSN station metadata for networks AV (Alaska Volcano Observatory) and AK (Alaska Earthquake Center)
- NASA CMR: OPERA DISP-S1 frame footprints
- Natural Earth coastlines
- Published studies, including Wang et al. (2023), Grapenthin et al. (2024), Nishimura (2017, 2021) and USGS Data Series 1115

Compiled 11 November 2026. Dates are UTC where the source gives UTC. Some 2025–2026 end dates and some epicentres are approximate and are marked as such in the page. Epicentre-to-volcano distances are great-circle distances from approximate coordinates, rounded to 10 km.

## Limitations

This is a first look, not a significance test. Onsets are not independent, small or remote volcanoes are under-reported, and seismic monitoring changed during the period (e.g. Seguam and Yunaska have no seismic station within 20 km). Station counts do not reflect sensor type, data return or outages.
