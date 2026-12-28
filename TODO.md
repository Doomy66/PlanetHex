# To do

## Hold everything The Traveller Map has on a sector, and make it all up for a sector generated from scratch

Asked for on 28 December 2026. The import (AppSpec 8) reads nine columns of the world table and part of the metadata, and drops the rest. TravellerOne needs the rest and reads it for itself for now (its `src/shared/survey.ts`, kept in the sector document under `survey`, which `parseSectorDoc` passes over). It belongs here, so that a sector generated from a seed has it as a published one does.

### 1. Hold it

A field of its own on the document for each, saved, loaded, edited and exported like the rest, not text in a note.

| What | Where the map has it | Now |
| --- | --- | --- |
| Importance | `{Ix}`, a signed number, about -3 to 5 | dropped |
| Economics: resources, labour, infrastructure, efficiency | `(Ex)`, such as `(D7E+5)` | dropped |
| Culture: heterogeneity, acceptance, strangeness, symbols | `[Cx]`, such as `[9C6D]` | dropped |
| Nobility | `Nobility`, a letter a rank: `BcCeF`, capitals and small letters differing | dropped |
| Worlds in the system | `W` | dropped; the system level makes up its own number |
| Resource units | `RU` | dropped; it follows from economics |
| Labels, and shaded regions such as nebulae | metadata `Labels`, `Regions` | dropped |
| Routes that leave the sector, and a route's type | metadata `Routes`: `StartOffsetX`, `EndOffsetX`, `Type` | dropped |
| Main world a gas giant's moon, far out or close in | Remarks `Sa`, `Lk` | text in the note |
| Owner, and colonies | `O:0304`, `O:Troj-2402`, `Cy` | text in the note |
| Peoples: home worlds, those died out, shares of the population | `(Ebokin)4`, `[Droyne]`, `Di(Daccamites)`, `Droy4`, `DaryW`; names at `/t5ss/sophonts` | text in the note |
| Research station, prison, penal colony, reserve, military rule, Ancient site, data repository | `RsB`, `Px`, `Pe`, `Re`, `Mr`, `An`, `Ab` | text in the note |
| Capitals | `Cp`, `Cs`, `Cx` | text in the note |

### 2. Make it up from a seed

Each as the Second Survey works it out or, where the books give no rule, by a rule of our own written down as one. Each from its own named stream (PlanetSpec 6.12.1), so that nothing already generated from a seed moves.

- **Worked out from what is there:** importance from the port, Tech Level, population, trade codes and bases; economics from the profile, belts, gas giants and importance; culture from population, importance and Tech Level; nobility from the trade codes and importance; the number of worlds from the system the hex opens into, so the two agree.
- **Rolled:** which worlds are gas giants' moons, and then the system level puts them there (SystemSpec 5); owners, for governments of type 6; native peoples and their names; research stations, prisons, reserves, military rule and Ancient sites, about as often as published sectors have them; a capital for each polity and subsector.
- **For the map:** labels and regions are a referee's to draw. None are generated.

### 3. Then

- A save from before any of this still opens, with those fields empty.
- Tell TravellerOne: its reader can go, and it takes all of this from the document.
