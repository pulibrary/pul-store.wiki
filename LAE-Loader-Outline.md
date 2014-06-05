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
 1. Create and check the manifest  
     1. Make the manifest a hash
     2. Make sure box exists in repo (fail and exit if not)
     3. Do all paths exist (box AND folder) on the drive?  
     4. Check same number of OCR files as images? (log problems to stderr, mark not to ingest)
     5. Make sure manifest says all are well-formed/valid (log problems to stderr, mark not to ingest)
 2. For each folder that is not well-formed, subdir by subdir:
     1. Make sure folder exists in repo (log to stderr, move on to next folder)
     2. Ingest TIFFs and OCR into repo:
         1. Check if exists, in case of a restart, or whatever
         2. Move each image to staging area. Run FITS and see if we agree on w-f/valid/checksums
             * If we don't agree but source was allegedly well-formed and valid, try once more, otherwise, take out of staging, log to stderr, add to error_note for Folder (be sure to include image #)
         3. Make derivatives and get them on the image server
     3. After everything in the subdir has been attempted:
         1. Check same number pages w/ folder as unique filenames (w/o ext) in dir. log errors to stderr and to f.error_note
         2. Log success to stdout
     4. If anything went wrong with, copy log info/errors to :error_note attribute of folder
 3. Add JHOVE manifest to Box. If anything went wrong add list of problem folders with errors to box's error_note.