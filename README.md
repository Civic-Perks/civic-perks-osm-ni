# Nicaragua — OpenStreetMap places and cities

The named places and the cities of **Nicaragua** (NI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 60,150 places in 5 part(s) of this repository
- 28,432 cities, towns, villages and hamlets in 3 file(s) under `cities/`
- 6,474 transport stops and 206 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **19 cities**, **140 towns** and 28,273 smaller settlements, 28,432 rows in all:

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
| Masaya | city | 11.9736 | -86.0960 |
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
| Greytown | town | 10.9466 | -83.7357 |
| Jalapa | town | 13.9220 | -86.1253 |
| Karawala | town | 12.9312 | -83.5768 |
| Kukra Hill | town | 12.2425 | -83.7484 |
| La Concepción | town | 11.9373 | -86.1902 |
| La Concordia | town | 13.1958 | -86.1668 |
| La Conquista | town | 11.7339 | -86.1930 |
| La Cruz de Río Grande | town | 13.1122 | -84.1870 |
| La Dalia | town | 13.1370 | -85.7340 |
| La Libertad | town | 12.2162 | -85.1658 |
| La Paz Centro | town | 12.3394 | -86.6763 |
| La Paz de Carazo | town | 11.8227 | -86.1279 |
| La Trinidad | town | 12.9680 | -86.2353 |
| Laguna de Perlas | town | 12.3379 | -83.6729 |
| Las Praderas | town | 13.3486 | -85.9432 |
| Las Sabanas | town | 13.3430 | -86.6215 |
| Macuelizo | town | 13.6522 | -86.6130 |
| Malpaisillo | town | 12.5934 | -86.6790 |
| Mancarrón | town | 11.1742 | -85.0006 |
| Masatepe | town | 11.9156 | -86.1438 |
| Mateare | town | 12.2363 | -86.4305 |
| Matiguás | town | 12.8369 | -85.4616 |
| Morrito | town | 11.6218 | -85.0808 |
| Moyogalpa | town | 11.5401 | -85.6979 |
| Mozonte | town | 13.6602 | -86.4387 |
| Muelle de los Bueyes | town | 12.0663 | -84.5428 |
| Mulukukú | town | 13.1720 | -84.9603 |
| Murra | town | 13.7586 | -86.0189 |
| Muy Muy | town | 12.7634 | -85.6298 |
| Nagarote | town | 12.2648 | -86.5631 |
| Nandaime | town | 11.7562 | -86.0534 |
| Nandasmo | town | 11.9250 | -86.1207 |
| Nindirí | town | 12.0030 | -86.1202 |
| Niquinohomo | town | 11.9042 | -86.0945 |
| Nueva Guinea | town | 11.6872 | -84.4564 |
| Palacagüina | town | 13.4567 | -86.4064 |
| Posoltega | town | 12.5434 | -86.9809 |
| Potosí | town | 11.4934 | -85.8554 |
| Potosí | town | 11.4947 | -85.8561 |
| Pueblo Nuevo | town | 13.3802 | -86.4813 |
| Quezalguaque | town | 12.5078 | -86.9030 |
| Quezalguaque | town | 12.5086 | -86.9041 |
| Quilalí | town | 13.5676 | -86.0267 |
| Rancho Grande | town | 13.2375 | -85.5591 |
| Rosita | town | 13.9237 | -84.3996 |
| Río Blanco | town | 12.9326 | -85.2259 |
| San Dionisio | town | 12.7623 | -85.8517 |
| San Fernando | town | 13.6759 | -86.3137 |
| San Francisco del Norte | town | 13.1989 | -86.7707 |
| San Francisco Libre | town | 12.5062 | -86.2963 |
| San Isidro | town | 12.9306 | -86.1944 |
| San Jorge | town | 11.4561 | -85.8007 |
| San José de Bocay | town | 13.5425 | -85.5402 |
| San José de Cusmapa | town | 13.2880 | -86.6544 |
| San José de los Remates | town | 12.5970 | -85.7620 |
| San Juan de Limay | town | 13.1744 | -86.6121 |
| San Juan de Oriente | town | 11.9045 | -86.0736 |
| San Juan del Río Coco | town | 13.5446 | -86.1648 |
| San Juan del Sur | town | 11.2542 | -85.8723 |
| San Lorenzo | town | 12.3779 | -85.6672 |
| San Lucas | town | 13.4140 | -86.6116 |
| San Marcos | town | 11.9092 | -86.2047 |
| San Miguelito | town | 11.4028 | -84.9004 |
| San Nicolás | town | 12.9328 | -86.3484 |
| San Pedro de Lóvago | town | 12.1299 | -85.1148 |
| San Pedro del Norte | town | 13.2761 | -86.8778 |
| San Rafael del Norte | town | 13.2136 | -86.1106 |
| San Rafael del Sur | town | 11.8465 | -86.4389 |
| San Ramón | town | 12.9231 | -85.8380 |
| San Sebastián de Yalí | town | 13.3057 | -86.1867 |
| Santa Lucía | town | 12.5326 | -85.7112 |
| Santa María | town | 13.7464 | -86.7083 |
| Santa Rosa del Peñón | town | 12.8009 | -86.3696 |
| Santa Teresa | town | 11.8037 | -86.1634 |
| Santo Domingo | town | 12.2632 | -85.0828 |
| Santo Tomás | town | 12.0699 | -85.0906 |
| Santo Tomás del Norte | town | 13.1858 | -86.9227 |
| Siuna | town | 13.7341 | -84.7789 |
| Somotillo | town | 13.0446 | -86.9051 |
| Sébaco | town | 12.8550 | -86.0985 |
| Telica | town | 12.5212 | -86.8606 |
| Telpaneca | town | 13.5317 | -86.2869 |
| Terrabona | town | 12.7310 | -85.9650 |
| Teustepe | town | 12.4202 | -85.7999 |
| Ticuantepe | town | 12.0218 | -86.2053 |
| Tipitapa | town | 12.1962 | -86.0964 |
| Tisma | town | 12.0815 | -86.0173 |
| Tola | town | 11.4391 | -85.9386 |
| Tonalá | town | 12.7667 | -87.1322 |
| Totogalpa | town | 13.5630 | -86.4927 |
| Trojes | town | 14.0814 | -85.9987 |
| Villa El Carmen | town | 11.9797 | -86.5070 |
| Villa Sandino | town | 12.0500 | -84.9929 |
| Villanueva | town | 12.9647 | -86.8156 |
| Waslala | town | 13.3363 | -85.3713 |
| Waspán | town | 14.7407 | -83.9726 |
| Wiwilí de Jinotega | town | 13.6200 | -85.8182 |
| Wiwilí de Nueva Segovia | town | 13.6272 | -85.8258 |
| Yalagüina | town | 13.4854 | -86.4924 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
