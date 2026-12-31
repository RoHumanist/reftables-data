# Notices for the source data

The data files in this repository are derived from the following sources. Field names and file layout were changed. The values were not edited by hand. Three territories were left out of `fips-10-4` by hand, as the README explains. One column was added by hand: `iso639_1_status` in `languages`, which marks the code `sh` as deprecated in ISO 639-1 (source: the Library of Congress list of ISO 639 code changes).

## Unicode CLDR 49.0.0

Copyright © 1991-2026 Unicode, Inc. Unicode and the Unicode Logo are registered trademarks of Unicode, Inc. in the United States and other countries. Distributed under the Unicode License V3. The full text is in [LICENSES/Unicode-3.0.txt](LICENSES/Unicode-3.0.txt).

Used in: `countries`, `currencies`, `languages`, `code-lookup`, `fips-10-4`, `calling-codes` (country names), `timezones` (Windows zone names where present).

## libphonenumber v9.0.45

Copyright Google LLC and the libphonenumber authors. Licensed under the Apache License, Version 2.0. The full text is in [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt). Changes: calling codes, national prefixes, international prefixes and leading digits were extracted from `PhoneNumberMetadata.xml` and written as JSON and CSV.

Used in: `countries` (calling code), `calling-codes`.

## IANA Time Zone Database 2026f

The tz database is in the public domain. Its license note is in [LICENSES/tz-database-LICENSE.txt](LICENSES/tz-database-LICENSE.txt).

Used in: `timezones`, `countries` (time zones).

## IANA registries

Language Subtag Registry dated 2026-11-30 and Root Zone Database (Wed Dec 16 07:07:02 2026 UTC), published by the Internet Assigned Numbers Authority. IANA and the IETF place their rights in the protocol registries under the Creative Commons CC0 1.0 dedication, as stated at https://www.iana.org/help/licensing-terms

Used in: `languages`, `code-lookup`, `countries` (internet domains).

## W3C CSS Color Module Level 4

The color keywords and their sRGB values are quoted from the W3C specification at https://www.w3.org/TR/css-color-4/#named-colors. Copyright © World Wide Web Consortium. The specification carries its own copyright statement.

Used in: `colors`.

## lichess-org/chess-openings

The opening names and moves in `docs/chess-openings` come from the table at https://github.com/lichess-org/chess-openings, retrieved on 2026-12-31. Its README says that the data set is in the public domain as a collection of facts and that the curation is released under the CC0 Public Domain Dedication.

Used in: the notes in `docs/chess-openings`.

## USB ID Repository (usb.ids)

The vendor names, product IDs and device names in `docs/usb-vendor-ids` come from the usb.ids file of the USB ID Repository at http://www.linux-usb.org/usb-ids.html, version 2026.12.25, retrieved on 2026-12-31. The repository is maintained by Stephen J. Gowdy with entries from volunteers. Its home page says that the contents of the database and the generated files can be distributed under the terms of either the GNU General Public License (version 2 or later) or the 3-clause BSD License. These notes use them under the 3-clause BSD License. The text is in [LICENSES/BSD-3-Clause.txt](LICENSES/BSD-3-Clause.txt). The home page gives no copyright line, so the first line of that text is left as the template has it. Changes: 20 vendors were selected, and the decimal form of each vendor ID and the counts were calculated.

The company names were compared with the list of valid vendor IDs that the USB Implementers Forum (USB-IF) links from https://www.usb.org/developers. That list is not reproduced in this repository.

Used in: the notes in `docs/usb-vendor-ids`.
