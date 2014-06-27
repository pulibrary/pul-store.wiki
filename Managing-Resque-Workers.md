## Starting Workers
To Start a single worker listening for any queue
```
BACKGROUND=yes QUEUE=* ./bundle exec rake environment resque:work >> ../log/resque.log 2>> ../log/resque.log
```

## Killing Workers
To have a worker killed gracefully
```
kill -s QUIT pid
```