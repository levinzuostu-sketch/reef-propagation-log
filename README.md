# reef-propagation-log

Open logbook of my home reef tank, started in July 2026. Every week I record water parameters, observations, mistakes and open questions.

- **Current tank:** self-built, ~50 cm, ~160 L, sump with refugium. Running since 2026-08-12.
- **First tank:** a small 37.5 L marine tank, kept from about September 2025.

![The same tank from week 1 to week 17](docs/tank_timeline.jpg)

## Current status (2026-12-23)
- Stocked gradually since late August.
- 17 weeks of logs since 2026-08-24, 15 of them with measurements. Week 1 was setup. Week 10 was missed (away for a school match) and left blank, not filled in.
- Now building an alarm system for this tank in a separate repository: [reef-monitor](https://github.com/levinzuostu-sketch/reef-monitor).

## What is in here
| Where | What |
|---|---|
| [log.md](log.md) | Weekly log: observations, actions, mistakes |
| [data/water.csv](data/water.csv) | Weekly water measurements |
| [data/events.csv](data/events.csv) | Livestock added or lost, equipment changes, incidents |
| [photos/](photos) | Photos by week |
| [docs/METHODS.md](docs/METHODS.md) | How each number is measured, and what is not known yet |
| [docs/equipment.md](docs/equipment.md) | Equipment list |
| [docs/weekly_template.md](docs/weekly_template.md) | The steps I follow every Sunday |

## Known limits
- Test kits read color bands, not exact numbers.
- NH3 has read ~0 every week. I have not yet checked the reagent against a known sample, so these zeros are not confirmed.
- One tank with no control tank. The log can suggest causes but cannot prove them.

## Open questions
1. KH reads 6.1–6.4, but the Red Sea salt should give ~8. Tank consumption, kit offset, or the salt?
2. NH3 reads ~0 every week. Is the reagent actually working?

## Why monitoring matters (from my own log)
- **Week 11:** while I was away, the auto top-off was not plugged in for several days and the live rock was exposed. Without top-off, evaporation also raises salinity.
- **Week 14:** I spilled water on a power strip. The short circuit cut the power to the whole house.
- **Week 18:** the auto top-off broke. I topped up by hand for two days until the new one was installed.

## Direction
In November my leading idea was to test how reliable low-cost temperature and conductivity sensors are in a reef tank. In December 2026 I narrowed it: the first version of [reef-monitor](https://github.com/levinzuostu-sketch/reef-monitor) covers temperature, power loss, leaks and sump level, and each part gets tested before I rely on it. Conductivity is left out for now because reliable probes are expensive and need regular calibration.

## Experiments
- E01 (retired): light reduction vs nuisance algae, old tank. Uncontrolled diagnostic.
- E02 (planned): KH of freshly mixed salt water vs tank water.
- E03 (planned): test the NH3 kit on a sample with a known amount of ammonia.

## How AI was used
AI (Claude) assisted with planning and English drafting. The hands-on work, measurements and data are my own.

## Notes
I am still learning how GitHub works, so the structure may change.
