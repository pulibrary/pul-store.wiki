## File Transport
PUL will supply a hard drive with each physical box. Each hard drive will have a barcode (different from the  box) that will be stored with the metadata about the box.

The second pilot will give us a better idea about how large these drives need to be, but for now we will assume 1 TB, and that no more than four will be necessary. This should allow us ample time to get folder images into production before wiping and recycling a drive.

## Image Arrangement

Images and OCR shall be arranged as follows on the hard drives:

```
/
├── <box_barcode>.jhove.xml  <---- FILE
├── <box_barcode>  <---- DIRECTORY
│   ├── <folder_barcode>  <---- DIRECTORY
│   │   ├── 0001.tif  <---- FILE
│   │   ├── 0001.xml  <---- FILE OCR
│   │   ├── 0002.tif
│   │   ├── 0002.xml
│   │   ├── 0003.tif
│   │   ├── 0003.xml
│   │   └── 0004.tif
│   │   └── 0004.xml
├── <box_barcode>
│   ├── <folder_barcode>
│   │   ├── 0001.tif
│   │   ├── 0001.xml
│   │   ├── 0002.tif
│   │   ├── 0002.xml
├── <box_barcode>
│   ├── <folder_barcode>
│   │   ├── 0001.tif
│   │   ├── 0001.xml
│   │   ├── 0002.tif
│   │   ├── 0002.xml
│   │   ├── 0003.tif
│   │   ├── 0003.xml
│   │   └── 0004.tif
│   │   └── 0004.xml
...
```

There shall be no hidden files, e.g. OS X desktop store ("`.DS_Store`") or resource fork ("`._*`") files. Permissions should be set to `0755` for directories and `0644` for files.

## JHOVE
The output from JHOVE serves two purposes: to provide a manifest of contents of the drive, and to prove the validity and well-formedness of each file. In the JHOVE output every `mime` attribute should contain "image/tiff" and every `status` attribute should contain "valid". Ideally, the vendor will check this before returning the materials, thus limiting the need for re-processing images or, worse, re-shooting materials after they have been returned.

JHOVE is available for [download from Sourceforge](http://sourceforge.net/projects/jhove/) and a [tutorial is available](http://jhove.sourceforge.net/using.html) from the [JHOVE project's page](http://jhove.sourceforge.net/). On Unix and Unix-like systems the desired output can be achieved from the following command line:

```
jhove -k \
  -c /opt/local/jhove/conf/jhove.conf \
  -h audit \
  -t /tmp \
  -o /path/to/image/root_dir.jhove.xml \
  /path/to/image/root_dir

```

assuming JHOVE is installed at `/opt/local/jhove` and configured properly. 

The output [looks something like this](https://raw.github.com/wiki/pulibrary/pul-store/files/example.jhove.xml), (Note that this sample lacks entries for OCR).

## Imaging Details and Specifications

 * We will unstaple, no document reconstruction required.
 * Scans will be at 400 DPI.
 * We will specify, by means of a "B" on the folder, whether the folder should be shot as **Book** or **Poster**, the latter being the default.
   * **Poster** (default): Open/Unfold all the way, shoot front and back. There will always be two resultant images.
   * **Book**: Shoot the front cover, followed by one or more images of two facing pages (aka "two ups"), followed by the back cover.
 * Images will be in 8-bit grayscale unless otherwise specified. 
 * We will apply a green sticker to folders that should be shot in color.
   * Color images will be 24-bit and have an Adobe 1998 color profile applied.
   * We anticipate that approximately 50% of the folders will require color imaging.
 * Vendor will supply TIFFs and OCR XML only (default language should be Spanish). We will make any necessary derivative files.


