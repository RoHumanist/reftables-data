---
title: "ISO 639-1 language codes that are not country codes"
description: "74 two-letter language codes such as ko and ja are not ISO 3166-1 country codes. The table gives the country codes where each language is official."
---

# ISO 639-1 language codes that are not country codes

74 of the 184 two-letter language codes are not ISO 3166-1 country codes. The language code for Korean is [`ko`](https://reftables.vercel.app/code-lookup/ko/) and the country code of South Korea is `KR`. The language code for Japanese is [`ja`](https://reftables.vercel.app/code-lookup/ja/) and the country code of Japan is `JP`. A locale code needs both, the language first and the country second, as in `ko-KR` and `ja-JP`.

## Is the code for Korean ko or kr? Is the code for Japanese ja or jp?

The language code for Korean is `ko`. `KR` is the country code of South Korea, and `kr` in lowercase is the language code for Kanuri. The language code for Japanese is `ja`. `JP` is the country code of Japan and is not a language code.

## The 62 language codes that lead to a country

The table lists the 62 of the 74 codes that lead to a country: the language is official somewhere, a country name suggests the letters, or the letters are an internet domain. The third column gives the ISO 3166-1 codes of the countries where Unicode CLDR lists the language as official.

| Language code | Language (ISO 639-1) | Country codes where it is official | Country names that suggest these letters (real code) |
|---|---|---|---|
| `aa` | Afar | none listed | none |
| `ab` | Abkhazian | none listed | Antigua & Barbuda (`AG`) |
| `ak` | Akan | none listed | none |
| `an` | Aragonese | none listed | Andorra (`AD`), Angola (`AO`), Anguilla (`AI`), Antarctica (`AQ`) |
| `av` | Avaric | none listed | none |
| `ay` | Aymara | `BO` | none |
| `ce` | Chechen | none listed | none |
| `cs` | Czech | `CZ` | none |
| `da` | Danish | `DK` | none |
| `dv` | Divehi | `MV` | none |
| `el` | Greek | `CY`, `GR` | none |
| `en` | English | `AG`, `AI`, `AS`, `AU`, `BB`, `BI`, `BM`, `BS`, `BW`, `BZ`, `CA`, `CC`, `CK`, `CM`, `CX`, `DM`, `ER`, `FJ`, `FK`, `FM`, `GB`, `GD`, `GG`, `GH`, `GI`, `GM`, `GS`, `GU`, `GY`, `HK`, `IE`, `IM`, `IN`, `IO`, `JE`, `JM`, `KE`, `KI`, `KN`, `KY`, `LC`, `LR`, `LS`, `MG`, `MH`, `MP`, `MS`, `MT`, `MU`, `MW`, `NA`, `NF`, `NG`, `NR`, `NU`, `NZ`, `PG`, `PH`, `PK`, `PN`, `PR`, `PW`, `RW`, `SB`, `SC`, `SD`, `SG`, `SH`, `SL`, `SS`, `SX`, `SZ`, `TC`, `TK`, `TO`, `TT`, `TV`, `TZ`, `UG`, `UM`, `US`, `VC`, `VG`, `VI`, `VU`, `WS`, `ZA`, `ZM`, `ZW` | none |
| `eu` | Basque | none listed | none |
| `fa` | Persian | `AF`, `IR` | none |
| `ff` | Fula | none listed | none |
| `fy` | Western Frisian | none listed | none |
| `gv` | Manx | `IM` | none |
| `ha` | Hausa | none listed | Haiti (`HT`) |
| `he` | Hebrew | `IL` | none |
| `hi` | Hindi | `IN` | Heard Island & McDonald Islands (`HM`) |
| `ho` | Hiri Motu | `PG` | Honduras (`HN`) |
| `hy` | Armenian | `AM` | none |
| `iu` | Inuktitut | none listed | none |
| `ja` | Japanese | `JP` | Jamaica (`JM`), Japan (`JP`) |
| `ka` | Georgian | `GE` | Kazakhstan (`KZ`) |
| `kk` | Kazakh | `KZ` | none |
| `kl` | Kalaallisut | `GL` | none |
| `ko` | Korean | `KP`, `KR` | none |
| `ks` | Kashmiri | none listed | none |
| `ku` | Kurdish | none listed | Kuwait (`KW`) |
| `kv` | Komi | none listed | none |
| `lg` | Ganda | none listed | none |
| `ln` | Lingala | none listed | none |
| `lo` | Lao | `LA` | none |
| `mi` | Māori | `NZ` | Marshall Islands (`MH`), Micronesia (`FM`) |
| `nb` | Norwegian Bokmål | `NO`, `SJ` | none |
| `nd` | North Ndebele | `ZW` | none |
| `nn` | Norwegian Nynorsk | `NO` | none |
| `ny` | Nyanja | `MW` | none |
| `oc` | Occitan | none listed | none |
| `or` | Odia | none listed | none |
| `os` | Ossetic | none listed | none |
| `pi` | Pali | none listed | Pitcairn Islands (`PN`) |
| `qu` | Quechua | `BO`, `EC`, `PE` | none |
| `rm` | Romansh | none listed | none |
| `rn` | Rundi | `BI` | none |
| `sq` | Albanian | `AL` | none |
| `su` | Sundanese | none listed | Sudan (`SD`), Suriname (`SR`) |
| `sw` | Swahili | `KE`, `TZ`, `UG` | Sweden (`SE`), Switzerland (`CH`) |
| `ta` | Tamil | `LK`, `SG` | Taiwan (`TW`), Tajikistan (`TJ`), Tanzania (`TZ`) |
| `te` | Telugu | none listed | none |
| `ti` | Tigrinya | `ER` | Timor-Leste (`TL`) |
| `ts` | Tsonga | none listed | none |
| `ty` | Tahitian | `PF` | none |
| `uk` | Ukrainian | `UA` | Ukraine (`UA`), United Kingdom (`GB`) |
| `ur` | Urdu | `PK` | Uruguay (`UY`) |
| `wa` | Walloon | none listed | none |
| `wo` | Wolof | `SN` | none |
| `xh` | Xhosa | none listed | none |
| `yo` | Yoruba | `NG` | none |
| `zh` | Chinese | `CN`, `HK`, `MO`, `SG`, `TW` | none |
| `zu` | Zulu | none listed | none |

## How this was calculated

A program compares the 249 ISO 3166-1 alpha-2 country codes with the 184 two-letter language codes of the IANA Language Subtag Registry. Country names, official languages and FIPS 10 codes come from Unicode CLDR. Every row in the tables is calculated by the program. Two values are entered by hand, the deprecation of `sh` and the withdrawal date of FIPS 10-4, as the [README](https://github.com/RoHumanist/reftables-data#how-the-values-are-made) explains.

Versions: Unicode CLDR 49.0.0, IANA Language Subtag Registry dated 2026-11-30. Prepared on 2026-12-16.

## Where to go next

- Look up any two-letter code on RefTables: [reftables.vercel.app/code-lookup/](https://reftables.vercel.app/code-lookup/)
- Download the data: [code-lookup.json](https://reftables.vercel.app/data/code-lookup.json), [code-lookup.csv](https://reftables.vercel.app/data/code-lookup.csv), [fips-10-4.json](https://reftables.vercel.app/data/fips-10-4.json), [fips-10-4.csv](https://reftables.vercel.app/data/fips-10-4.csv)
- All notes: [index](index.md). Repository: [RoHumanist/reftables-data](https://github.com/RoHumanist/reftables-data)
