<!-- Raw: https://raw.github.com/wiki/pulibrary/pul-store/LAE-Workflow-and-&quot;States&quot;.md -->

LAE Boxes and Folders require a set of **conditions** to be true in order to to be available online. The values of those conditions determine the implicit **state** of the object. This document describes those conditions and states.

 > ***Implementation note:*** Each object should have a `state` property which returns the label for the current state (for use in a facet). The states themselves are private methods of the object, determined by examining the object's properties. We may need to call a setter method in a callback before each save to make sure the object is indexed appropriately. Some kind of visual progress bar in the administravie view of the object might be a neat way to show what the object needs and what it has.

The workflow that is implied is generally linear, but there is some flexibility. Most notably, more or all of the cataloging may happen before shipping.

There are four types of objects with which the project is concerned. Boxes, Folders, Hard Drives, and Pages. The former three are discussed here. "Page" is pul-store's generic term for an image or set of images that represent a surface (side) of a sheet, along with its text, etc.

### Boxes
Boxes contain folders (one-to-many). Order is not significant. There is a one-to-one relationship between a Hard Drive and Box. Boxes can be full, get shipped and received on specific dates, and have a [barcode](Barcode-Checksum-Algorithm). Boxes can have an error, which is implied by the pressence of an error note.

#### Box Properties
| Name                 | Initial Value | Type       | Cardnality  |
| -------------------- | ------------- | ---------- | ----------- |
| `barcode`            | `nil`         | `Barcode`  | one-to-one  |
| `full?`              | `False`       | `Boolean`  | one         |
| `tracking_number`    | `nil`         | `String`   | zero-or-one |
| `shipped_date`       | `nil`         | `DateTime` | zero-or-one |
| `received_date`      | `nil`         | `DateTime` | zero-or-one |
| `folders`            | `[]`          | `Folder`   | one-to-many |
| `error_note`         | `nil`         | `String`   | zero-or-one |
| `state`              | "New"         | `String`   | zero-or-one |
| `physical_location`  | [set as constant]`*` | `String` | one       |

`*`  Just the ReCAP location code. This + the box barcode + the folder barcode will enable calling the item back.

#### Box States
| Method            | Facet Value     | True when...                           |
| ----------------- | --------------- | -------------------------------------- |
| `[default]`       | "New"           | `!error_note.is_nil?` |
| `#ready_to_ship?` | "Ready to Ship" | `full? && folders.all(f.has_prelim_md?)` |
| `#shipped?`       | "Shipped"       | `all([#ready_to_ship?, !shipped_date.nil?, !tracking_number.is_nil?`]) |
| `#received?`      | "Received"      | `all([#shipped?, !received_date.nil?])` |
| `#error?`         | "Error"         | `!error_note.is_nil?` |
| `#all_in_production?` | "All in Prodution" | `received? && folders.all(f.in_production?)` |


> ***Implementation note:*** `#error?` should trump the implicit state, so always check that first.

### Folders

Folders contain Pages. There is one set of descriptive elements per Folder, i.e a Folder is considered a logical item. Folders know their box ID (digital object), and their box barcode (physical object). Folders can be suppressed and have errors.

#### Folder Properties
Only the properties related to workflow are discussed here. See the [LAE Descriptive Elements](LAE-Descriptive-Elements) document for a complete list.

| Name           | Initial Value | Type      | Cardnality   |
| -------------- | ------------- | --------- | ------------ |
| `barcode`      | `nil`         | `Barcode` | one-to-one   |
| `box`          | `nil`         | `Box`     | many-to-one  |
| `pages`        | `[]`          | `Page`    | one-to-many  |
| `passed_qc?`   | `False`       | `Boolean` | one          |
| `error_note`   | `nil`         | `String`  | zero-or-one  |
| `suppress?`    | `False`       | `Boolean` | one          |
| `state`        | "New"         | `String`  | zero-or-one  |

#### Folder States
| Method            | Facet Value            | True when... |
| ----------------- | ---------------------- | -------------|
| `#has_prelim_md?` | "Has Prelim. Metadata" | `!any([barcode.is_nil?, box_barcode.is_nil?, extent.is_nil?, genre.is_nil?]` |
| `#has_core_md?`   | "Has Core Metadata"    | [See [LAE Descriptive Elements](LAE-Descriptive-Elements)] for conditions |
| `#needs_qc?`      | "Needs QC"             | `#has_core_metadata && !pages.empty? && all(pages.valid?)` |
| `#production?`    | "Production"           | `all([#needs_qc?, passed_qc?, !suppress?, !#error])` |
| `#error?`         | "Error"                | `!error_note.is_nil?` |
| `#suppress?`      | "Suppressed"           | `suppress?` |

> ***Implementation note:*** `#error?` should trump the implicit state, so always check that first.

### Hard Drives
#### Hard Drive Properties
| Name                  | Initial Value   | Type       | Cardnality  |
| --------------------- | --------------- | ---------- | ----------- |
| `barcode`             | `nil`           | `Barcode`  | one-to-one  |
| `current_box_barcode` | `nil`           | `Barcode`  | one-to-one  |
| `state`               | "Free"          | `String`   | one         |

#### Hard Drive State
| Method            | Facet Value            | True when...  |
| ----------------- | ---------------------- | ------------- |
| `#is_free?`       | "Free" or "Full"       | `box.folders.all(f.production?)` |

> ***Implementation note:*** For the sake of convenience, we may want to alias the box's `shipped_date`, `received_date` and maybe other properties here.

------------
Whiteboard from the initial planning meeting ([view full size](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)):

![Whiteboard from the initial planning meeting](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)
