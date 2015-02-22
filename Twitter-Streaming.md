###Persist Data

Die Tweets werden durch den Flume Agent auf dem HDFS in folgendem Schema abglegt: 
> /studenten/s0540031/tweets/JAHR/MONAT/TAG/STUNDE >

The Flume Agent persists all Twitter Tweets on the HDFS with the following scheme:
```
<yourFolder>/YEAR/MONTH/DAY/HOUR/*
```
Already persisted data ends with *.data, current written data ends with *.tmp

You can modify this behavior for sure.
