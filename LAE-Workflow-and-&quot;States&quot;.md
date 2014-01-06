LAE Folders require a set of **conditions** to be true in order to to be available online. The values of those conditions determine the **state** of the Folder. This document describes those conditions and states.

The workflow that is implied is generally linear, but there is some flexibility. Most notably, more or all of the cataloging may happen before shipping.

There are four types of objects with which the project is concerned:

### Boxes
Boxes contain folders (one-to-many). Order is not significant. There is a one-to-one relationship between a Hard Drive and Box. Boxes can be full, get shipped and received on specific dates, and have a [barcode](Barcode-Checksum-Algorithm).

#### Box Properties
| Name                 | Initial Value   | Type      | Cardniality |
| -------------------- | --------------- | --------- | ----------- |
| `barcode`            | `nil`           | `Barcode` | one-to-one  |
| `hard_drive_barcode` | `nil`           | `Barcode` | one-to-one  |
| `isFull?`            | `False`         | `Boolean` | n/a         |


### Folders

### Hard Drives

###Images

------------
Whiteboard from the initial planning meeting ([view full size](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)):

![Whiteboard from the initial planning meeting](https://raw.github.com/wiki/pulibrary/pul-store/img/20131217_120538.jpg)



-----
[Back to LAE Index](Latin-American-Ephemera-Project)
