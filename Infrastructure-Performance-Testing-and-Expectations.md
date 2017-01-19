This document will describe the theoretical expectation vs. real-life performance testing expectations.

Based on some basic observation, we would expect a worker to complete a given scan of a live SSH service in about ~3 seconds.  So, being extremely naive of any other components, we might expect service throughput to be something like this...

|**# of Workers**|**# of request per second**|**# of request per min**|
|---|---|---|
|1|0.33|20|
|2|0.67|40|
|3|0.99|60|
|4|1.33|80|
|5|1.67|100|

Next up we gather data from real targets to establish an empirical avg per worker and then populate that via the table...

|**# of Workers**|**# of request per second**|**# of request per min**|
|---|---|---|
|1|?|?|
|2|?|?|
|3|?|?|
|4|?|?|
|5|?|?|

After this we will run actual scans against real-life targets and monitor the end-to-end performance, which will include the non-worker functions, so we can see what our admin overhead is on tasking/etc.

|**# of Workers**|**# of request per second**|**# of request per min**|
|---|---|---|
|1|?|?|
|2|?|?|
|3|?|?|
|4|?|?|
|5|?|?|
