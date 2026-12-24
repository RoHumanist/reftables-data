---
title: "How many FIPS 10-4 country codes differ from ISO 3166-1?"
description: "144 of the 249 ISO 3166-1 countries and territories have a different FIPS 10-4 code. 68 of those codes are another country's ISO code."
---

# How many FIPS 10-4 country codes differ from ISO 3166-1?

144 of the 249 countries and territories in ISO 3166-1 have a different two-letter code in FIPS 10-4, a United States federal standard that was withdrawn on September 2, 2008 ([Federal Register notice, 73 FR 51276](https://www.govinfo.gov/content/pkg/FR-2008-09-02/html/E8-20138.htm)). Germany is `DE` in ISO 3166-1 and [`GM`](https://reftables.vercel.app/code-lookup/gm/) in FIPS 10-4. Spain is `ES` and [`SP`](https://reftables.vercel.app/code-lookup/sp/).

- 68 of these FIPS codes are the ISO 3166-1 code of a different country. [`CH`](https://reftables.vercel.app/code-lookup/ch/) is Switzerland in ISO 3166-1 and China in FIPS 10-4.
- The other 76 are not assigned in ISO 3166-1, for example [`UK`](https://reftables.vercel.app/code-lookup/uk/) for the United Kingdom (`GB`), [`JA`](https://reftables.vercel.app/code-lookup/ja/) for Japan (`JP`) and `SP` for Spain (`ES`).
- A country that is not in the table has the same code in both standards or has no FIPS 10 code on record in Unicode CLDR. The table does not say which of the two applies.

A data file that follows FIPS 10-4 writes `SP` for Spain and `GM` for Germany. Read as ISO 3166-1 codes, `SP` is not assigned and `GM` is the Gambia.

## Which two-letter codes mean a different country in FIPS 10-4 than in ISO 3166-1?

These 68 codes name one country in ISO 3166-1 and another in FIPS 10-4.

| Letters | Country in ISO 3166-1 | Country in FIPS 10-4 (its ISO code) |
|---|---|---|
| `AG` | Antigua & Barbuda | Algeria (`DZ`) |
| `AQ` | Antarctica | American Samoa (`AS`) |
| `AS` | American Samoa | Australia (`AU`) |
| `AU` | Australia | Austria (`AT`) |
| `BA` | Bosnia & Herzegovina | Bahrain (`BH`) |
| `BD` | Bangladesh | Bermuda (`BM`) |
| `BF` | Burkina Faso | Bahamas (`BS`) |
| `BG` | Bulgaria | Bangladesh (`BD`) |
| `BH` | Bahrain | Belize (`BZ`) |
| `BL` | St. Barthélemy | Bolivia (`BO`) |
| `BM` | Bermuda | Myanmar (Burma) (`MM`) |
| `BN` | Brunei | Benin (`BJ`) |
| `BO` | Bolivia | Belarus (`BY`) |
| `BY` | Belarus | Burundi (`BI`) |
| `CD` | Congo - Kinshasa | Chad (`TD`) |
| `CF` | Central African Republic | Congo - Brazzaville (`CG`) |
| `CG` | Congo - Brazzaville | Congo - Kinshasa (`CD`) |
| `CH` | Switzerland | China (`CN`) |
| `CI` | Côte d'Ivoire | Chile (`CL`) |
| `CK` | Cook Islands | Cocos (Keeling) Islands (`CC`) |
| `CN` | China | Comoros (`KM`) |
| `CW` | Curaçao | Cook Islands (`CK`) |
| `DO` | Dominican Republic | Dominica (`DM`) |
| `ES` | Spain | El Salvador (`SV`) |
| `GA` | Gabon | Gambia (`GM`) |
| `GB` | United Kingdom | Gabon (`GA`) |
| `GG` | Guernsey | Georgia (`GE`) |
| `GM` | Gambia | Germany (`DE`) |
| `GQ` | Equatorial Guinea | Guam (`GU`) |
| `IS` | Iceland | Israel (`IL`) |
| `KN` | St. Kitts & Nevis | North Korea (`KP`) |
| `KR` | South Korea | Kiribati (`KI`) |
| `LI` | Liechtenstein | Liberia (`LR`) |
| `LS` | Lesotho | Liechtenstein (`LI`) |
| `LT` | Lithuania | Lesotho (`LS`) |
| `MA` | Morocco | Madagascar (`MG`) |
| `MC` | Monaco | Macao (`MO`) |
| `MF` | St. Martin | Mayotte (`YT`) |
| `MG` | Madagascar | Mongolia (`MN`) |
| `MH` | Marshall Islands | Montserrat (`MS`) |
| `MN` | Mongolia | Monaco (`MC`) |
| `MO` | Macao | Morocco (`MA`) |
| `MP` | Northern Mariana Islands | Mauritius (`MU`) |
| `MU` | Mauritius | Oman (`OM`) |
| `NE` | Niger | Niue (`NU`) |
| `NG` | Nigeria | Niger (`NE`) |
| `NI` | Nicaragua | Nigeria (`NG`) |
| `NU` | Niue | Nicaragua (`NI`) |
| `PA` | Panama | Paraguay (`PY`) |
| `PM` | St. Pierre & Miquelon | Panama (`PA`) |
| `PS` | Palestinian Territories | Palau (`PW`) |
| `RS` | Serbia | Russia (`RU`) |
| `SB` | Solomon Islands | St. Pierre & Miquelon (`PM`) |
| `SC` | Seychelles | St. Kitts & Nevis (`KN`) |
| `SE` | Sweden | Seychelles (`SC`) |
| `SG` | Singapore | Senegal (`SN`) |
| `SN` | Senegal | Singapore (`SG`) |
| `ST` | São Tomé & Príncipe | St. Lucia (`LC`) |
| `SX` | Sint Maarten | South Georgia & South Sandwich Islands (`GS`) |
| `SZ` | Eswatini | Switzerland (`CH`) |
| `TD` | Chad | Trinidad & Tobago (`TT`) |
| `TK` | Tokelau | Turks & Caicos Islands (`TC`) |
| `TL` | Timor-Leste | Tokelau (`TK`) |
| `TN` | Tunisia | Tonga (`TO`) |
| `TO` | Tonga | Togo (`TG`) |
| `TT` | Trinidad & Tobago | Timor-Leste (`TL`) |
| `VI` | U.S. Virgin Islands | British Virgin Islands (`VG`) |
| `ZA` | South Africa | Zambia (`ZM`) |

## All 144 countries and territories with a different FIPS 10-4 code

The last column shows what the FIPS letters mean when they are read as an ISO 3166-1 code.

| Country or territory | ISO 3166-1 | FIPS 10-4 | The FIPS letters in ISO 3166-1 |
|---|---|---|---|
| Algeria | `DZ` | `AG` | Antigua & Barbuda |
| American Samoa | `AS` | `AQ` | Antarctica |
| Andorra | `AD` | `AN` | not assigned |
| Anguilla | `AI` | `AV` | not assigned |
| Antarctica | `AQ` | `AY` | not assigned |
| Antigua & Barbuda | `AG` | `AC` | not assigned |
| Aruba | `AW` | `AA` | not assigned |
| Australia | `AU` | `AS` | American Samoa |
| Austria | `AT` | `AU` | Australia |
| Azerbaijan | `AZ` | `AJ` | not assigned |
| Bahamas | `BS` | `BF` | Burkina Faso |
| Bahrain | `BH` | `BA` | Bosnia & Herzegovina |
| Bangladesh | `BD` | `BG` | Bulgaria |
| Belarus | `BY` | `BO` | Bolivia |
| Belize | `BZ` | `BH` | Bahrain |
| Benin | `BJ` | `BN` | Brunei |
| Bermuda | `BM` | `BD` | Bangladesh |
| Bolivia | `BO` | `BL` | St. Barthélemy |
| Bosnia & Herzegovina | `BA` | `BK` | not assigned |
| Botswana | `BW` | `BC` | not assigned |
| British Virgin Islands | `VG` | `VI` | U.S. Virgin Islands |
| Brunei | `BN` | `BX` | not assigned |
| Bulgaria | `BG` | `BU` | not assigned |
| Burkina Faso | `BF` | `UV` | not assigned |
| Burundi | `BI` | `BY` | Belarus |
| Cambodia | `KH` | `CB` | not assigned |
| Cayman Islands | `KY` | `CJ` | not assigned |
| Central African Republic | `CF` | `CT` | not assigned |
| Chad | `TD` | `CD` | Congo - Kinshasa |
| Chile | `CL` | `CI` | Côte d'Ivoire |
| China | `CN` | `CH` | Switzerland |
| Christmas Island | `CX` | `KT` | not assigned |
| Cocos (Keeling) Islands | `CC` | `CK` | Cook Islands |
| Comoros | `KM` | `CN` | China |
| Congo - Brazzaville | `CG` | `CF` | Central African Republic |
| Congo - Kinshasa | `CD` | `CG` | Congo - Brazzaville |
| Cook Islands | `CK` | `CW` | Curaçao |
| Costa Rica | `CR` | `CS` | not assigned |
| Côte d'Ivoire | `CI` | `IV` | not assigned |
| Czechia | `CZ` | `EZ` | not assigned |
| Denmark | `DK` | `DA` | not assigned |
| Dominica | `DM` | `DO` | Dominican Republic |
| Dominican Republic | `DO` | `DR` | not assigned |
| El Salvador | `SV` | `ES` | Spain |
| Equatorial Guinea | `GQ` | `EK` | not assigned |
| Estonia | `EE` | `EN` | not assigned |
| Eswatini | `SZ` | `WZ` | not assigned |
| French Guiana | `GF` | `FG` | not assigned |
| French Polynesia | `PF` | `FP` | not assigned |
| French Southern and Antarctic Lands | `TF` | `FS` | not assigned |
| Gabon | `GA` | `GB` | United Kingdom |
| Gambia | `GM` | `GA` | Gabon |
| Georgia | `GE` | `GG` | Guernsey |
| Germany | `DE` | `GM` | Gambia |
| Grenada | `GD` | `GJ` | not assigned |
| Guam | `GU` | `GQ` | Equatorial Guinea |
| Guernsey | `GG` | `GK` | not assigned |
| Guinea | `GN` | `GV` | not assigned |
| Guinea-Bissau | `GW` | `PU` | not assigned |
| Haiti | `HT` | `HA` | not assigned |
| Honduras | `HN` | `HO` | not assigned |
| Iceland | `IS` | `IC` | not assigned |
| Iraq | `IQ` | `IZ` | not assigned |
| Ireland | `IE` | `EI` | not assigned |
| Israel | `IL` | `IS` | Iceland |
| Japan | `JP` | `JA` | not assigned |
| Kiribati | `KI` | `KR` | South Korea |
| Kuwait | `KW` | `KU` | not assigned |
| Latvia | `LV` | `LG` | not assigned |
| Lebanon | `LB` | `LE` | not assigned |
| Lesotho | `LS` | `LT` | Lithuania |
| Liberia | `LR` | `LI` | Liechtenstein |
| Liechtenstein | `LI` | `LS` | Lesotho |
| Lithuania | `LT` | `LH` | not assigned |
| Macao | `MO` | `MC` | Monaco |
| Madagascar | `MG` | `MA` | Morocco |
| Malawi | `MW` | `MI` | not assigned |
| Marshall Islands | `MH` | `RM` | not assigned |
| Martinique | `MQ` | `MB` | not assigned |
| Mauritius | `MU` | `MP` | Northern Mariana Islands |
| Mayotte | `YT` | `MF` | St. Martin |
| Monaco | `MC` | `MN` | Mongolia |
| Mongolia | `MN` | `MG` | Madagascar |
| Montenegro | `ME` | `MJ` | not assigned |
| Montserrat | `MS` | `MH` | Marshall Islands |
| Morocco | `MA` | `MO` | Macao |
| Myanmar (Burma) | `MM` | `BM` | Bermuda |
| Namibia | `NA` | `WA` | not assigned |
| Nicaragua | `NI` | `NU` | Niue |
| Niger | `NE` | `NG` | Nigeria |
| Nigeria | `NG` | `NI` | Nicaragua |
| Niue | `NU` | `NE` | Niger |
| North Korea | `KP` | `KN` | St. Kitts & Nevis |
| Northern Mariana Islands | `MP` | `CQ` | not assigned |
| Oman | `OM` | `MU` | Mauritius |
| Palau | `PW` | `PS` | Palestinian Territories |
| Panama | `PA` | `PM` | St. Pierre & Miquelon |
| Papua New Guinea | `PG` | `PP` | not assigned |
| Paraguay | `PY` | `PA` | Panama |
| Philippines | `PH` | `RP` | not assigned |
| Pitcairn Islands | `PN` | `PC` | not assigned |
| Portugal | `PT` | `PO` | not assigned |
| Puerto Rico | `PR` | `RQ` | not assigned |
| Russia | `RU` | `RS` | Serbia |
| São Tomé & Príncipe | `ST` | `TP` | not assigned |
| Senegal | `SN` | `SG` | Singapore |
| Seychelles | `SC` | `SE` | Sweden |
| Singapore | `SG` | `SN` | Senegal |
| Slovakia | `SK` | `LO` | not assigned |
| Solomon Islands | `SB` | `BP` | not assigned |
| South Africa | `ZA` | `SF` | not assigned |
| South Georgia & South Sandwich Islands | `GS` | `SX` | Sint Maarten |
| South Korea | `KR` | `KS` | not assigned |
| Spain | `ES` | `SP` | not assigned |
| Sri Lanka | `LK` | `CE` | not assigned |
| St. Barthélemy | `BL` | `TB` | not assigned |
| St. Kitts & Nevis | `KN` | `SC` | Seychelles |
| St. Lucia | `LC` | `ST` | São Tomé & Príncipe |
| St. Martin | `MF` | `RN` | not assigned |
| St. Pierre & Miquelon | `PM` | `SB` | Solomon Islands |
| Sudan | `SD` | `SU` | not assigned |
| Suriname | `SR` | `NS` | not assigned |
| Sweden | `SE` | `SW` | not assigned |
| Switzerland | `CH` | `SZ` | Eswatini |
| Tajikistan | `TJ` | `TI` | not assigned |
| Timor-Leste | `TL` | `TT` | Trinidad & Tobago |
| Togo | `TG` | `TO` | Tonga |
| Tokelau | `TK` | `TL` | Timor-Leste |
| Tonga | `TO` | `TN` | Tunisia |
| Trinidad & Tobago | `TT` | `TD` | Chad |
| Tunisia | `TN` | `TS` | not assigned |
| Türkiye | `TR` | `TU` | not assigned |
| Turkmenistan | `TM` | `TX` | not assigned |
| Turks & Caicos Islands | `TC` | `TK` | Tokelau |
| U.S. Virgin Islands | `VI` | `VQ` | not assigned |
| Ukraine | `UA` | `UP` | not assigned |
| United Kingdom | `GB` | `UK` | not assigned |
| Vanuatu | `VU` | `NH` | not assigned |
| Vatican City | `VA` | `VT` | not assigned |
| Vietnam | `VN` | `VM` | not assigned |
| Western Sahara | `EH` | `WI` | not assigned |
| Yemen | `YE` | `YM` | not assigned |
| Zambia | `ZM` | `ZA` | South Africa |
| Zimbabwe | `ZW` | `ZI` | not assigned |

## How the FIPS codes were checked

The FIPS 10-4 codes are the FIPS 10 codes in Unicode CLDR, which records one only where it differs from the ISO 3166-1 code. 3 territories are left out by hand: Svalbard & Jan Mayen (SV names Svalbard alone in FIPS 10-4, and Jan Mayen is JN); Palestinian Territories (GZ names the Gaza Strip alone in FIPS 10-4, and the West Bank is WE); Serbia (CLDR records RB, and the Wikipedia list of FIPS country codes gives RI). On 2026-12-23 the 144 codes were compared with the [Wikipedia list of FIPS country codes](https://en.wikipedia.org/wiki/List_of_FIPS_country_codes), where 144 name the same country, and with the text of the [April 1995 edition of FIPS PUB 10-4](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub10-4.pdf), where 137 do.

## How this was calculated

A program compares the 249 ISO 3166-1 alpha-2 country codes with the 184 two-letter language codes of the IANA Language Subtag Registry. Country names, official languages and FIPS 10 codes come from Unicode CLDR. Every row in the tables is calculated by the program. Two values are entered by hand, the deprecation of `sh` and the withdrawal date of FIPS 10-4, as the [README](https://github.com/RoHumanist/reftables-data#how-the-values-are-made) explains.

Versions: Unicode CLDR 49.0.0, IANA Language Subtag Registry dated 2026-11-30. Prepared on 2026-12-16.

## Where to go next

- See the same table with a page for each code: [FIPS 10-4 codes that differ from ISO 3166-1](https://reftables.vercel.app/code-lookup/fips-10-4/). Look up any two-letter code on RefTables: [reftables.vercel.app/code-lookup/](https://reftables.vercel.app/code-lookup/)
- Download the data: [code-lookup.json](https://reftables.vercel.app/data/code-lookup.json), [code-lookup.csv](https://reftables.vercel.app/data/code-lookup.csv), [fips-10-4.json](https://reftables.vercel.app/data/fips-10-4.json), [fips-10-4.csv](https://reftables.vercel.app/data/fips-10-4.csv)
- All notes: [index](index.md). Repository: [RoHumanist/reftables-data](https://github.com/RoHumanist/reftables-data)
