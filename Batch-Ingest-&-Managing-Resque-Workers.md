## Starting Workers

To Start a single worker listening for any queue:

```bash
 $ cd /opt/pul-store/current/bin
 $ BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:work >> ../log/resque.log 2>> ../log/resque.log
```

## Killing Workers
To have a worker killed gracefully do the following:

```bash
$ kill -s QUIT pid
```

All workers should killed and restarted before a job run. This command will show you all the PIDs of active resque workers

```bash
$ ps -aef | grep "resque"
1002     18426 15652  0 12:12 pts/2    00:00:00 grep --color=auto resque
1002     24617     1  0 Jun26 ?        00:00:11 resque-1.25.2: Waiting for *                                                 
1002     24668     1  0 Jun25 ?        00:01:02 resque-1.25.2: Waiting for *                                                 
1002     24761     1  0 Jun26 ?        00:00:10 resque-1.25.2: Waiting for * 
```

Note that there may be stale workers (they don't show up when grepping through processes, but do in the Resque Web UI). You can unregister these in the Rails console like this:

```ruby
Resque.workers.each {|w| w.unregister_worker}
```

## Basic Ingest Workflow from the `proc` Machines

Note that these recipes point to the dev server.

As the systems user:

 1. Rsync the contents of the drive to the `to_ingest` directory in the pul-store home directory over ssh (ssh key has been set up). e.g.:

   ```bash
   $ rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress "/media/My Passport/" pul-store@pulstoredemo:~/to_ingest
   ```
 
 2. ssh into the server

   ```bash
   $ ssh pulstoredemo
   ```

 3. Verify the contents of the directory (this will take quite a while):

    ```bash
    $ cd /opt/pul-store/current/bin/
    $ ./bundle exec rake lae:verify_drive[$PATH_TO_JHOVE_AUDIT]
    ```

    Assuming all is well, there will be a new file called `$BARCODE.jobs.yml` in the same directory as the audit (if not, examine standard output for why). So....

 4. Assuming workers are running, start the ingest jobs task in the background

   ```bash
   $ cd /opt/pul-store/current/bin/
   $ ./bundle exec rake lae:ingest_drive[$PATH_TO_BARCODE.jobs.yml] &
   ```

 5. Check http://pulstore.princeton.edu/resque and make sure jobs are piling up--if not check the logs in `/opt/pul-store/current/log`

 6. When the jobs have finished, check the log for errors and report as necessary.
