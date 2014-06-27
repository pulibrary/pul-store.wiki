## Running a job with two workers

1. Kill all existing workers - See Below
2. Note the location of the $JHOVE_FILE you wish to ingest.
3. Run the following:
```
cd /opt/pul-store/current/bin
BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:work >> ../log/resque.log 2>> ../log/resque.log
./bundle exec rake lae:ingest_box[$JHOVE_FILE] &
```
You can find the ingest and resque logs in /opt/pul-store/current/log

## Starting Workers

To Start a single worker listening for any queue:

```
cd /opt/pul-store/current/bin
BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:work >> ../log/resque.log 2>> ../log/resque.log
```

To start multiple workers, change `resque:work` to `resque:workers` and add `COUNT`, e.g.:

```
COUNT=2 BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:workers >> ../log/resque.log 2>> ../log/resque.log
```
## Killing Workers
To have a worker killed gracefully do the following
```
kill -s QUIT pid
```

All workers should killed and restarted before a job run. This command will show you all the PIDs of active resque workers

```
$ ps -aef | grep "resque"
1002     18426 15652  0 12:12 pts/2    00:00:00 grep --color=auto resque
1002     24617     1  0 Jun26 ?        00:00:11 resque-1.25.2: Waiting for *                                                 
1002     24668     1  0 Jun25 ?        00:01:02 resque-1.25.2: Waiting for *                                                 
1002     24761     1  0 Jun26 ?        00:00:10 resque-1.25.2: Waiting for * 
```

## Basic Ingest Workflow from the `proc` Machines

Note that these recipes point to the dev server.

As the systems user:

 1. Rsync the contents of the drive to the `to_ingest` directory in the pul-store home directory over ssh (ssh key has been set up). e.g.:

   ```
   $ rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress "/media/My       Passport/" pul-store@pulstoredemo:~/to_ingest
   ```
 
 2. ssh into the server

   ```
   $ ssh pulstoredemo
   ```

 3. Assuming workers are running, start the task in the background

   ```
   /opt/pul-store/current/bin/bundle exec rake lae:ingest_box[$PATH_TO_JHOVE_AUDIT] &
   ```

 4. Tail the log for a bit to make sure all is well:

   ```
   $ tail -f /opt/pul-store/current/log/lae_ingestYYYY-MM-DD.log
   ```

 5. When the jobs have finished, check the log for errors and report as necessary.
