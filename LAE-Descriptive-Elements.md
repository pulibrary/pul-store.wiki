...and their RDF mappings

### Folder Descriptive Properties

| Label                 | Required | Repeatable | Vocabulary       | RDF Mapping |
| --------------------- | -------- | ---------- | ---------------- | ----------- |
| Creator/Contributor   | N        | Y          |                  | `dc:creator`/`dc:ontributor`, Inherited from `Item` |
| Publisher             | N        | Y          |                  | `dc:publisher` |
| Title                 | ***Y***  | N          |                  | `dc:title`, Inherited from `Item` |
| Sort Title (1)        | ***Y***  | N          |                  | `puli:sortTitle`, Inherited from `Item` |
| Alt. Title            | N        | Y          |                  | `dc:alternative` |
| Date Created (2)      | ***Y***  | N          | ISO 8601         | `dc:created`, Inherited from `Item` |
| Subject               | ***Y***  | Y          | LAE Vocab        | `dc:subject` |
| Genre (3)             | ***Y***  | N          | Subset of LC G/F | `dc:format` (??) |
| Geographic (4)        | ***Y***  | Y          | ISO 3166         | `dc:coverage` |
| Extent (3)            | ***Y***  | N          |                  | `dc:extent` |
| Language              | ***Y***  | Y          | ISO 639-2        | `dc:language` |
| Rights (5)            | ***Y***  | N          |                  | `dc:rights` |
| Series                | N        | Y          |                  | `pult:isPartOfSeries` |
| Description           | N        | N          |                  | `dc:description` |

### Folder System Properties

Possibly stored in a separate provenance metadata stream

| Label                 | Required | Repeatable | Vocabulary       | RDF Mapping |
| --------------------- | -------- | ---------- | ---------------- | ----------- |
| Physical Location (7) | ***Y***  | N          |                  | TBD |
| Type (6)              | ***Y***  | N          |                  | `dc:type`, Inherited from `ActiveFedora` |
| Barcode               | ***Y***  | N          |                  | TBD |                
| Box Barcode           | ***Y***  | N          |                  | TBD |                
| Passed QC             | ***Y***  | N          | (Boolean)        | TBD, default False|
| Error Note            | ***N***  | N          |                  | TBD |
| Suppressed            | ***Y***  | N          | (Boolean)        | TBD, default False |
| State                 | ***Y***  | N          |                  | TBD |

Notes:
 1. UI should copy whatever is entered in the title field, and then try to catch common English, Spanish, and Portuguese initial articles. We'll need a list of these.
 2. Date should be entered with a date picker or something that ensure a valid format
 3. The genre term, after it is supplied, should dictate the extent format (i.e. pages or dimensions). We'll have a list from cataloging and some kind of hook for knowing what the form should look like.
 4. They will supply a mapping of ISO to LC geographic names so that we can build LCSH from Subject and Geographic.
 5. Rights will be a boilerplate string, with an option to edit
 6. System supplied, will always be the name of the Model (i.e. Folder or Box).
 7. Just the ReCAP location code. This + the box barcode + the folder barcode will enable calling the item back.

### Namespaces:
 * `dc` : `http://purl.org/dc/terms/`
 * `puli` : `http://princeton.edu/pulstore/items/`
 * `pult` : `http://princeton.edu/pulstore/texts/`

### Initial Articles for English, Spanish, and Portuguese:

These should be stripped from the front of titles for sort titles.

| Article | Language |
| ------- | -------- |
| a       | eng      |
| an      | eng      |
| the     | eng      |
| el      | spa      |
| la      | spa      |
| los     | spa      |
| las     | spa      |
| o       | por      |
| os      | por      |
| as      | por      |
| um      | por      |
| uns     | por      |
| uma     | por      |
| umas    | por      |
