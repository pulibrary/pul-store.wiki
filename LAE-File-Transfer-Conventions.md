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
The output from JHOVE serves two purposes: to provide a manifest of contents of the drive, and to prove the validity and well-formedness of each file. In the JHOVE output every `mime` attribute should contain "image/tiff" and every `status` attribute should contain "valid". Ideally, Crowley will check this before returning the materials, thus limiting the need for re-processing images or, at worse, re-shooting materials after they have been sent back to Princeton.

JHOVE is available for [download from Sourceforge](http://sourceforge.net/projects/jhove/) and a [tutorial is available](http://jhove.sourceforge.net/using.html) from the [JHOVE project's page](http://jhove.sourceforge.net/). The desired output can be achieved from the following command line:

```
jhove -k \
  -c /opt/local/jhove/conf/jhove.conf \
  -h audit \
  -t /tmp \
  -o /path/to/image/root_dir.jhove.xml \
  /path/to/image/root_dir

```

assuming JHOVE is installed at `/opt/local/jhove` and configured properly. 

The output [looks something like this](https://raw.github.com/wiki/pulibrary/pul-store/files/example.jhove.xml). (This will change when we have a sample that includes the OCR).

## Imaging Details and Specifications

 * We will unstaple, no document reconstruction required.
 * Scans will be at 400 DPI.
 * We will specify, by means of a "B" on the folder, whether the folder should be shot as **Book** or **Poster**, the latter being the default.
   * **Poster** (default): Open/Unfold all the way, shoot front and back. There will always be two resultant images.
   * **Book**: Shoot the front cover, followed by one or more images of two facing pages (aka "two ups"), followed by the back cover.
 * Images will be in greyscale unless otherwise specified. 
   * Folders that should be shot in color will have a green sticker on them.
   * Color images will have an Adobe 1998 color profile applied.
   * We anticipate that approximately 50% of the folders will require color imaging.
 * Crowley will supply TIFFs and OCR XML only (default language should be Spanish). We will make pdfs and jp2s.
 * Scans should be less conservative with regard to density, compared with the first pilot set. According to Roel in Jan. 2012:

> ... imaging technicians were overly cautious with scanner density settings. The results are images that are “flat” in their appearance with color ranges compressed within the color gamut. Determining appropriate density settings for each item to be digitized is ideal, though it's understood this is likely cost prohibitive. A good compromise is to use a Q13 card, or similar calibration target, to determine Dmin/Dmax and maintain those density settings for the duration of project digitization.

## Pilot Box #2

We will send a second pilot (1 box) to Crowley by 1 Feb to deterimine:

 * A more accurate number of pages per folder (we estimage 6-8 images per folder)
 * Does poster vs. book scanning approach work?
 * How much color vs. greyscale
 * To get OCR XML
 * To get better image quality WRT image 


