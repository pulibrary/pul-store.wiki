Goal: Validate, transfer and match images with LAE objects

Interface
---------
From the root directory of the application:

`bin/lae_ingest.sh <path_to_jhove_audit/BARCODE.jhos.xml>`

Start a worker:

`BACKGROUND=yes QUEUE=* rake environment resque:work`

Logs go to `~/lae_ingest_logs`

### Notes
 * The JHOVE output is the "manifest".
 * Use the manifest as a manifest, i.e., only treat what's in the hash, thus ignoring .DS_Store files, etc.

Implementation Flow 
-------------------
See [lib/tasks/lae.rake])(https://github.com/pulibrary/pul-store/blob/development/lib/tasks/lae.rake#L59-L81)