This page describes how to setup the ssh_scan_api and ssh_scan_worker processes and how you can get a working environment up pretty quick for development/testing/production environments.

First, make sure you follow the project's README.md and have a source checkout of the ssh_scan project and have a working Ruby environment all setup.  This page assumes you've done this already.

**1. Start the API like so...**

    $ ./bin/ssh_scan_api 
    == Sinatra (v1.4.7) has taken the stage on 8000 for development with backup from Thin
    Thin web server (v1.7.0 codename Dunder Mifflin)
    Maximum connections set to 1024
    Listening on 127.0.0.1:8000, CTRL+C to stop

**2. Start one or more Workers like so... (1 is enough to test with, but you can start as many as you like)**

    $ ./bin/ssh_scan_worker

**3. At this point, assuming the worker(s) can talk to the api, the worker(s) will begin polling the API for jobs available in the background.**

**4. You can now task a scan to the API via simple curl request...**

    **With authentication disabled (default)**    
    $ curl -k -X POST http://127.0.0.1:8000/api/v1/scan?target=ssh.mozilla.com
    {"uuid":"80ec9e08-2019-4998-8670-2ff7a1063245"}

**5. The uuid you're getting back is the unique identifier for the scan.  If you look at STDOUT for the worker process, you will see that one of your workers has picked up the job, performed the scan, and posted the results back to the API.**

    I, [2016-12-16T15:38:05.653737 #49586]  INFO -- : No jobs available (waiting 5 seconds)
    I, [2016-12-16T15:38:10.660099 #49586]  INFO -- : Started job: 26f20433-d8df-4ce3-b587-6fdc1dda5ea2
    I, [2016-12-16T15:38:13.452838 #49586]  INFO -- : Completed job: 26f20433-d8df-4ce3-b587-6fdc1dda5ea2
    I, [2016-12-16T15:38:13.457450 #49586]  INFO -- : Posted job: 26f20433-d8df-4ce3-b587-6fdc1dda5ea2
    I, [2016-12-16T15:38:13.459702 #49586]  INFO -- : No jobs available (waiting 5 seconds)

**6. When the scan is completed you can perform a REST request to return the scan result.**

    **With authentication disabled (default)**
    $ curl -k https://sshscan.rubidus.com/api/v1/scan/results?uuid=80ec9e08-2019-4998-8670-2ff7a1063245

**7. The response to the request in #6 will be equivalent to the content found in https://github.com/mozilla/ssh_scan/blob/master/examples/github.com.json, but will contain the content for the server you scanned.**