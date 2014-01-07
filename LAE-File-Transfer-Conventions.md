## Image Arrangement

Images shall be arranged as follows on the hard drives:

```
/
├── <box_barcode>.jhove.xml
├── <box_barcode>
│   ├── <folder_barcode>
│   │   ├── 0001.tif
│   │   ├── 0002.tif
│   │   ├── 0003.tif
│   │   └── 0004.tif
│   ├── <folder_barcode>
│   │   ├── 0001.tif
│   │   ├── 0002.tif
│   │   ├── 0003.tif
│   │   └── 0004.tif
│   ├── <folder_barcode>
│   │   ├── 0001.tif
│   │   ├── 0002.tif
│   │   ├── 0003.tif
│   │   └── 0004.tif
...
```

There shall be no hidden files, e.g. OS X desktop store ("`.DS_Store`") or resource fork ("`._*`") files. Permissions should be set to `0755` for directories and `0644` for files.

## JHOVE
The output from JHOVE serves two purposes: to provide a manifest of contents of the drive, and to prove the validity and well-formedness of each file. In the JHOVE output every `mime` attribute should contain "image/tiff" and every `status` attribute should contain "valid". 

JHOVE is available for [download from Sourceforge](http://sourceforge.net/projects/jhove/) and a [tutorial is available](http://jhove.sourceforge.net/using.html) from the [JHOVE project's page](http://jhove.sourceforge.net/). The deesired output can be achieved from the following command line:


```
jhove -k \
  -c /opt/local/jhove/conf/jhove.conf \
  -h audit \
  -t /tmp \
  -o /path/to/output.jhove.xml \
  /path/to/image/root_dir

```

assuming JHOVE is installed at `/opt/local/jhove` and configured properly.

The output [looks like this](https://raw.github.com/wiki/pulibrary/pul-store/files/example.jhove.xml).

## Image Specs

TBD
