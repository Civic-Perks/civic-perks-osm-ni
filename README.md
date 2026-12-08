# Nicaragua — OpenStreetMap places and cities

The named places and the cities of **Nicaragua** (NI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 60,124 places in 5 part(s) of this repository
- 28,417 cities, towns, villages and hamlets in 3 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **19 cities**, **140 towns** and 28,258 smaller settlements, 28,417 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bilwi | city | 14.0284 | -83.3823 |
| Bilwi | city | 14.0413 | -83.3978 |
| Bluefields | city | 12.0131 | -83.7649 |
| Boaco | city | 12.4726 | -85.6599 |
| Chinandega | city | 12.6311 | -87.1347 |
| Corinto | city | 12.4817 | -87.1713 |
| Estelí | city | 13.0930 | -86.3562 |
| Granada | city | 11.9304 | -85.9535 |
| Jinotega | city | 13.0920 | -86.0032 |
| Jinotepe | city | 11.8478 | -86.1993 |
| Juigalpa | city | 12.1061 | -85.3652 |
| León | city | 12.4350 | -86.8789 |
| Managua | city | 12.1547 | -86.2737 |
| Masaya | city | 11.9740 | -86.0960 |
| Matagalpa | city | 12.9284 | -85.9185 |
| Ocotal | city | 13.6319 | -86.4744 |
| Rivas | city | 11.4389 | -85.8287 |
| San Carlos | city | 11.1231 | -84.7783 |
| Somoto | city | 13.4837 | -86.5826 |
| Achuapa | town | 13.0538 | -86.5899 |
| Acoyapa | town | 11.9704 | -85.1719 |
| Alamikambang | town | 13.5001 | -84.2244 |
| Altagracia | town | 11.5670 | -85.5787 |
| Belén | town | 11.5016 | -85.8868 |
| Boca de Sábalos | town | 11.0426 | -84.4723 |
| Bocana de Paiwas | town | 12.7877 | -85.1233 |
| Bonanza | town | 14.0307 | -84.6001 |
| Brig Bay | town | 12.1747 | -83.0604 |
| Buenos Aires | town | 11.4683 | -85.8163 |
| Camoapa | town | 12.3844 | -85.5126 |
| Catarina | town | 11.9124 | -86.0741 |
| Chichigalpa | town | 12.5704 | -87.0280 |
| Cinco Pinos | town | 13.2296 | -86.8677 |
| Ciudad Antigua | town | 13.6407 | -86.3081 |
| Ciudad Darío | town | 12.7278 | -86.1234 |
| Ciudad Sandino | town | 12.1657 | -86.3486 |
| Comalapa | town | 12.2843 | -85.5109 |
| Condega | town | 13.3614 | -86.3974 |
| Cuapa | town | 12.2680 | -85.3820 |
| Cárdenas | town | 11.1971 | -85.5095 |
| Dipilto | town | 13.7204 | -86.5060 |
| Diriamba | town | 11.8561 | -86.2403 |
| Diriomo | town | 11.8746 | -86.0510 |
| Diriá | town | 11.8864 | -86.0559 |
| Dolores | town | 11.8562 | -86.2158 |
| Duyure | town | 13.6341 | -86.8110 |
| El Almendro | town | 11.6777 | -84.7024 |
| El Ayote | town | 12.4973 | -84.8191 |
| El Coral | town | 11.9208 | -84.6492 |
| El Crucero | town | 11.9889 | -86.3103 |
| El Cuá | town | 13.3681 | -85.6729 |
| El Jicaral | town | 12.7285 | -86.3808 |
| El Jícaro | town | 13.7221 | -86.1369 |
| El Rama | town | 12.1590 | -84.2197 |
| El Realejo | town | 12.5425 | -87.1649 |
| El Rosario | town | 11.8333 | -86.1660 |
| El Sauce | town | 12.8860 | -86.5390 |
| El Tortuguero | town | 12.8201 | -84.2000 |
| El Viejo | town | 12.6620 | -87.1674 |
| Esquipulas | town | 12.6636 | -85.7881 |

The other 99 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
