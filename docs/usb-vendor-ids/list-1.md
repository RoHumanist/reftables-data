---
title: "USB vendor IDs, list 1: 10 vendors with their product IDs"
description: "Who owns 10 USB vendor IDs: the vendor behind each ID in hexadecimal and decimal, with the product IDs and device names of the open usb.ids list."
---

# USB vendor IDs, list 1

A **USB vendor ID** (VID) is a 16-bit number that the USB Implementers Forum (USB-IF) assigns to a company. Every USB device reports it together with a product ID. This list has **10** vendor IDs, each with the product IDs and device names that the usb.ids list has for it.

## Vendor IDs in this list

| Vendor ID | Decimal | Vendor | Product IDs listed |
|---|---|---|---|
| [046e](046e.md) | 1134 | Behavior Tech. Computer Corp. | 15 |
| [04bf](04bf.md) | 1215 | TDK Corp. | 27 |
| [07d0](07d0.md) | 2000 | Dazzle | 21 |
| [0a46](0a46.md) | 2630 | Davicom Semiconductor, Inc. | 5 |
| [0a48](0a48.md) | 2632 | I/O Interconnect | 16 |
| [13fd](13fd.md) | 5117 | Initio Corporation | 16 |
| [1435](1435.md) | 5173 | Wistron NeWeb | 7 |
| [17a0](17a0.md) | 6048 | Samson Technologies Corp. | 23 |
| [1915](1915.md) | 6421 | Nordic Semiconductor ASA | 7 |
| [2133](2133.md) | 8499 | signotec GmbH | 5 |

## About this table

The vendor names, product IDs and device names come from the usb.ids file of the [USB ID Repository](http://www.linux-usb.org/usb-ids.html), version 2026.12.25, which has 3,430 vendors and 20,587 product IDs. The repository offers its data under the GNU General Public License (version 2 or later) or the 3-clause BSD License. These notes use it under the 3-clause BSD License.

20 vendors were drawn at random for a first release on 2026-12-31 and split at random into two lists of ten. Only vendors with 5 to 40 product IDs were in the draw, and only when the list of valid vendor IDs of the USB-IF (file dated 2026-10-28) gives the same company for the number.

A vendor ID is written as four hexadecimal digits. The decimal column is the same number in base 10, which is how the USB-IF list prints it.

## FAQ

### What is a USB vendor ID?

A 16-bit number that the USB-IF assigns to a company. A device reports it together with a product ID that the company chooses. Both are usually written as four hexadecimal digits, such as 046d:c52b.

### Which vendor IDs are in this list?

046e, 04bf, 07d0, 0a46, 0a48, 13fd, 1435, 17a0, 1915, 2133. They were drawn at random.

### How do I find the vendor ID of a device?

On Linux, run `lsusb`. Each line shows `ID` followed by the vendor ID, a colon and the product ID. On Windows, open the device in Device Manager, go to the Details tab and choose Hardware Ids. The value has the form `USB\VID_xxxx&PID_xxxx`.

Source: the [USB ID Repository](http://www.linux-usb.org/usb.ids), usb.ids version 2026.12.25, retrieved 2026-12-31, used under the 3-clause BSD License.

## Where to go next

- All notes: [index](../index.md). Repository: [RoHumanist/reftables-data](https://github.com/RoHumanist/reftables-data)
