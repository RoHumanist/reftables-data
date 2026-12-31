---
title: "RefTables data notes: answers about country codes, language codes and FIPS 10-4"
description: "Short answers about two-letter country codes, language codes and FIPS 10-4 codes, calculated from the open RefTables data files."
---

# RefTables data notes

Short answers about standard codes, calculated from the open [RefTables data files](https://github.com/RoHumanist/reftables-data). [RefTables](https://reftables.vercel.app/) is a lookup site for the codes and names that software and documents rely on, with a page for every entry.

## Notes

- [Which two-letter codes are both a country code and a language code?](country-codes-that-are-also-language-codes.md) 110 of the 184 two-letter language codes are also country codes, and 76 of them name a language that is not official in that country.
- [How many FIPS 10-4 country codes differ from ISO 3166-1?](fips-10-4-country-codes-that-differ-from-iso-3166-1.md) 144 of 249, and 68 of those FIPS codes are the ISO code of a different country.
- [Two-letter codes that look like a country code but are not](two-letter-codes-that-look-like-country-codes.md) `SP` is not Spain, `UK` is not the United Kingdom and `GE` is not Germany in ISO 3166-1.
- [ISO 639-1 language codes that are not country codes](language-codes-that-are-not-country-codes.md) 74 language codes such as `ko` and `ja` are not country codes.
- [Which countries and territories use the +1 country calling code?](countries-that-use-the-plus-1-country-calling-code.md) 25 places share +1, and the area code after +1 shows which one a number belongs to.

## Chess opening codes

- [Chess opening codes (ECO)](chess-openings/index.md) What 20 ECO codes stand for, with every named line and its moves.

## USB vendor IDs

- [USB vendor IDs, list 1](usb-vendor-ids/list-1.md) Who owns 10 USB vendor IDs, with the product IDs and device names of each vendor.
- [USB vendor IDs, list 2](usb-vendor-ids/list-2.md) Who owns 10 USB vendor IDs, with the product IDs and device names of each vendor.

## The tables

| Table | Entries | Browse on RefTables | Download |
|---|---|---|---|
| CSS named colors | 148 | [reftables.vercel.app/colors/](https://reftables.vercel.app/colors/) | [JSON](https://reftables.vercel.app/data/colors.json), [CSV](https://reftables.vercel.app/data/colors.csv) |
| Time zones | 312 | [reftables.vercel.app/time-zones/](https://reftables.vercel.app/time-zones/) | [JSON](https://reftables.vercel.app/data/timezones.json), [CSV](https://reftables.vercel.app/data/timezones.csv) |
| Country codes (ISO 3166-1) | 249 | [reftables.vercel.app/country-codes/](https://reftables.vercel.app/country-codes/) | [JSON](https://reftables.vercel.app/data/countries.json), [CSV](https://reftables.vercel.app/data/countries.csv) |
| Country calling codes | 204 | [reftables.vercel.app/calling-codes/](https://reftables.vercel.app/calling-codes/) | [JSON](https://reftables.vercel.app/data/calling-codes.json), [CSV](https://reftables.vercel.app/data/calling-codes.csv) |
| Currency codes (ISO 4217) | 153 | [reftables.vercel.app/currency-codes/](https://reftables.vercel.app/currency-codes/) | [JSON](https://reftables.vercel.app/data/currencies.json), [CSV](https://reftables.vercel.app/data/currencies.csv) |
| Language codes (ISO 639) | 184 | [reftables.vercel.app/language-codes/](https://reftables.vercel.app/language-codes/) | [JSON](https://reftables.vercel.app/data/languages.json), [CSV](https://reftables.vercel.app/data/languages.csv) |
| Code lookup | 253 | [reftables.vercel.app/code-lookup/](https://reftables.vercel.app/code-lookup/) | [JSON](https://reftables.vercel.app/data/code-lookup.json), [CSV](https://reftables.vercel.app/data/code-lookup.csv) |
| FIPS 10-4 codes that differ from ISO 3166-1 | 144 | [reftables.vercel.app/code-lookup/fips-10-4/](https://reftables.vercel.app/code-lookup/fips-10-4/) | [JSON](https://reftables.vercel.app/data/fips-10-4.json), [CSV](https://reftables.vercel.app/data/fips-10-4.csv) |

The files and the license texts of their sources are in the repository [RoHumanist/reftables-data](https://github.com/RoHumanist/reftables-data). How each table is made is described on the [sources page](https://reftables.vercel.app/about/) of the site.

## Related

[PrefixTables](https://prefixtables.vercel.app/) lists the phone number prefixes under 187 country calling codes, with the carrier or the area each prefix was first assigned to. It is made by the same author from the libphonenumber data (Apache-2.0).
