# Changelog

## 2026-12-24

- New folder `docs`: four notes that answer common questions about the two-letter codes, calculated from the same files.
- New table `code-lookup`: 253 two-letter codes that are easy to mix up, compared across ISO 3166-1 country codes, ISO 639-1 language codes and FIPS 10-4 country codes.
- New table `fips-10-4`: 144 countries and territories whose FIPS 10-4 country code differs from their ISO 3166-1 alpha-2 code.
- Correction in `languages`: the code `sh` (Serbo-Croatian) was listed like a current ISO 639-1 code. ISO 639-1 deprecated it in 2000. The new field and column `iso639_1_status` says `deprecated 2000` for `sh` and `current` for the other 183 codes.

## 2026-12-23

- First public release of the data files, as JSON and CSV.
- Tables: CSS named colors, time zones, country codes, country calling codes, currency codes, language codes.
- Sources: tz database 2026f, Unicode CLDR 49.0.0, libphonenumber v9.0.45, IANA Language Subtag Registry 2026-11-30.
