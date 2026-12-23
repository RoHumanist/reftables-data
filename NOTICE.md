# Notices for the source data

The data files in this repository are derived from the following sources. Field names and file layout were changed. The values were not edited by hand.

## Unicode CLDR 49.0.0

Copyright © 1991-2026 Unicode, Inc. Unicode and the Unicode Logo are registered trademarks of Unicode, Inc. in the United States and other countries. Distributed under the Unicode License V3. The full text is in [LICENSES/Unicode-3.0.txt](LICENSES/Unicode-3.0.txt).

Used in: `countries`, `currencies`, `languages`, `calling-codes` (country names), `timezones` (Windows zone names where present).

## libphonenumber v9.0.45

Copyright Google LLC and the libphonenumber authors. Licensed under the Apache License, Version 2.0. The full text is in [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt). Changes: calling codes, national prefixes, international prefixes and leading digits were extracted from `PhoneNumberMetadata.xml` and written as JSON and CSV.

Used in: `countries` (calling code), `calling-codes`.

## IANA Time Zone Database 2026f

The tz database is in the public domain. Its license note is in [LICENSES/tz-database-LICENSE.txt](LICENSES/tz-database-LICENSE.txt).

Used in: `timezones`, `countries` (time zones).

## IANA registries

Language Subtag Registry dated 2026-11-30 and Root Zone Database (Wed Dec 16 07:07:02 2026 UTC), published by the Internet Assigned Numbers Authority. IANA and the IETF place their rights in the protocol registries under the Creative Commons CC0 1.0 dedication, as stated at https://www.iana.org/help/licensing-terms

Used in: `languages`, `countries` (internet domains).

## W3C CSS Color Module Level 4

The color keywords and their sRGB values are quoted from the W3C specification at https://www.w3.org/TR/css-color-4/#named-colors. Copyright © World Wide Web Consortium. The specification carries its own copyright statement.

Used in: `colors`.
