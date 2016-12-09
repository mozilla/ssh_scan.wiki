# ssh_scan Web API

**API Version:** 1.0 <br>
**Status:** *not ready*

This document explains the ssh_scan Web API, intended to be used in the web interface for ssh_scan.

## Protocol Calls

### `scan`

**API Call:** `scan` <br>
**API Method:** `POST`

Scans a target, with an optional port (default 22). Equivalent to `ssh_scan -t host -p port`.

Parameters:
* `target` (required), which can be a hostname or an IP address

POST Parameters:
* `port` on which to scan (optional)

Returns:
* A JSON document including the uuid for a given scan or an error
```json    
{"uuid" : "uuid_string"}
```
Examples:
* `/api/v1/scan?target=www.mozilla.org`
* `/api/v1/scan?target=115.223.33.44`
  * `port=9999` (POST data)

### `scan/results`

**API Call:** `scan/results` <br>
**API Method:** `GET`

Retrieves the results or status of a given ssh_scan_api request

Parameters:
* `uuid` (required), which is the uuid for a given scan

GET Parameters:
* `uuid` on which to scan (optional)

Returns:
* A JSON array of ssh_scan results
  [{...}]
* A JSON document indicating the scan is not complete
```json  
{"completed": false}
```

Examples:
* `/api/v1/scan/results?uuid=uuid_string`
* `/api/v1/scan/results?uuid=uuid_string`

### `scan/results/delete`

**API Call:** `scan/results/delete/worker_id/uuid` <br>
**API Method:** `POST`

Deletes the scan with their specific `worker_id` and `uuid`.

Parameters:
* `uuid` (required), which is the uuid for a given scan
* `worker_id` (required), which is the unique id for a given worker instance

Returns:
* A JSON document indicating the worker_id or uuid is not found
```json  
{"deleted": false}
```
Examples:
* `/api/v1/scan/results/delete/worker_id/uuid`

### `scan/results/delete`

**API Call:** `scan/results/delete/all` <br>
**API Method:** `GET`

Deletes all of the scans from the database.

Parameters: `None`

Examples:
* `/api/v1/scan/results/delete/all`

### `work`

**API Call:** `work` <br>
**API Method:** `GET`

Retrieves the next unit of work

Parameters:
* `worker_id` (required), which is the unique id for a given worker instance

Returns:
* A job for worker to perform
```json 
{"job": false} 
```
* A JSON document indicating the scan is not complete
  {"job": true
   job_contents
  }

Examples:
* `/api/v1/work/results?worker_id=worker_id_string`

### `work/results`

**API Call:** `work/results/insert` <br>
**API Method:** `POST`

Posts completed work back to data store.

Parameters:
* `worker_id` (required), which is the unique id for a given worker instance
* `uuid` (required), which is the unique id for a given work unit
* `results` (required), the results of a given scan

Returns:
* An acknowledgment that work was accepted
```json
{"accepted": "true"}
```
* An acknowledgment that work was not accepted
```json
{"accepted": "false"}
```

Examples:
* `/api/v1/work/results/insert/worker_id_string/uuid_string`
* {ssh_scan_json_result} (POST data)

### `work/results`

**API Call:** `work/results/worker_id/uuid` <br>
**API Method:** `POST`

Retrieves the results or status of a given ssh_scan_api request with specific worker_id and uuid.

Parameters:
* `worker_id` (required), which is the unique id for a given worker instance
* `uuid` (required), which is the unique id for a given work unit

Returns:
* A JSON array of ssh_scan results
  [{...}]
* An acknowledgment that result was not found
  {"accepted": "false"}

Examples:
* `/api/v1/work/results/worker_id_string/uuid_string`

### `__version__`

**API Call:** `__version__` <br>
**API Method:** `GET`

Returns version details for ssh_scan being used and API.

Example:
* `/api/v1/__version__`
  * Returns `{ "ssh_scan_version": "0.0.1", "api_version": "1" }`

### `__lbheartbeat__`

**API Call:** `__lbheartbeat__` <br>
**API Method:** `GET`

Indicates whether the API is up and working(200) or not.

Example:
* `/api/v1/__lbheartbeat__`
  * Returns `{ "status": "OK", "message": "Keep sending requests. I am still alive." }`