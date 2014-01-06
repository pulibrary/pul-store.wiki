LAE Boxes and Folders require a set of **conditions** to be true in order to to be available online. The values of those conditions determine the implicit **state** of the object. This document describes those conditions and states.
32101067700821

  ***Implementation note:*** states are still properties of the object, but their values are determined (perhaps in a callback) by examining the object properties.

The workflow that is implied is generally linear, but there is some flexibility. Most notably, more or all of the cataloging may happen before shipping.

There are four types of objects with which the project is concerned:

<!-- MarkdownTOC -->
- Boxes
  - Box Properties
  - Box States
- Folders
- Hard Drives
<!-- /MarkdownTOC -->

### Boxes
Boxes contain folders (one-to-many). Order is not significant. There is a one-to-one relationship between a Hard Drive and Box. Boxes can be full, get shipped and received on specific dates, and have a [barcode](Barcode-Checksum-Algorithm).

#### Box Properties
| Name                 | Initial Value   | Type       | Cardnality  |
| -------------------- | --------------- | ---------- | ----------- |
| `barcode`            | `nil`           | `Barcode`  | one-to-one  |
| `hard_drive_barcode` | `nil`           | `Barcode`  | one-to-one  |
| `full?`              | `False`         | `Boolean`  | one         |
| `tracking_number`    | `nil`           | `String`   | zero-or-one |
| `shipped_date`       | `nil`           | `DateTime` | zero-or-one |
| `received_date`      | `nil`           | `DateTime` | zero-or-one |
| `folders`            | `[]`            | `Folder`   | one-to-many |

#### Box States
| Name             | Facet Label   | True when...                           |
| ---------------- | ------------- | -------------------------------------- |
| `ready_to_ship?` | Ready to Ship | `full? && all(folders.has_prelim_md?)` |
| `shipped?`       | Shipped       | `ready_to_ship? && !shipped_date.nil? && !tracking_number.is_nil?` |
| `received?`      | Received      | `!shipped? && !received_date.nil?` |


### Folders

### Hard Drives

###Images

------------
Whiteboard from the initial planning meeting ([view full size](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)):

![Whiteboard from the initial planning meeting](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)



-----
[Back to LAE Index](Latin-American-Ephemera-Project)
