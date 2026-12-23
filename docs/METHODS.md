# How I measure

"Not recorded" means I have not written it down yet. I do not guess.

| Column in water.csv | What it is | Tool | Unit |
|---|---|---|---|
| salinity_sg | Salinity as specific gravity | Refractometer | none |
| temp_c | Water temperature | Thermometer | °C |
| nh3 | Ammonia | Salifert kit | mg/L |
| no3 | Nitrate | Salifert kit (from week 8) | mg/L |
| po4 | Phosphate | Salifert kit (from week 8) | mg/L |
| kh | Carbonate hardness | Salifert kit (from week 8) | dKH |
| water_change_pct | Share of water changed that week | - | % |

## When I test
Usually on Sunday, before the water change.

## Top-off water
Evaporated water is replaced with water from a purified water machine.

## Rules
- Empty cell = not measured. `0` = measured, and the kit showed its lowest color.
- Notes use semicolons, not commas, so the table does not break.
- Old measurements are not changed. If one was typed wrong, I say so in the commit message.

## Not recorded yet
- Refractometer: brand
- Thermometer: brand and accuracy
- Time of day I test
- Smallest step each kit can show. All KH readings so far are 6.1 or 6.4, which may be just one step of the kit and not a real change

## Changes
| Date | Change |
|---|---|
| 2026-10 (week 8) | Started NO3, PO4 and KH with Salifert kits |
| 2026-12-23 | Moved photos into weekly folders; added notes to water.csv and created events.csv, both from log.md |
| 2026-12-23 | Checked the refractometer with pure water. It read 0, so no adjustment was needed. Check with the 35 ppt standard: read [__] |
