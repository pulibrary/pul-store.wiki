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
To Start a single worker listening for any queue
```
cd /opt/pul-store/current/bin
BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:work >> ../log/resque.log 2>> ../log/resque.log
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