* [`/info`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#info)
* [`/runscript`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscript)
* [`/runscriptstdin`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscriptstdin)

## info

## runscript

**Description**: Executes a script as specified in a HTTP request and returns an HTTP response with the result

**HTTP Methods**: `POST`

**Mandatory Parameters**: `path`, `args[]`

**Optional Parameters**: `timeout`

**Example Request**:

```
{
	"path": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
	"args": [
		"-command",
		"write-host 'Hello, World'"
	],
	"timeout": "2s"
}
```

**Example Response**:

```
{"exitcode":0,"output":"Hello, World\n"}
```

**Request Parameters**:

* `path`: The path to the command to run on the monitored host
* `args[]`: Arguments to pass to the command
* `timeout`: A timeout can be specified to override `DefaultScriptTimeout` in (`configuration.ini`)[https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini]

**Response Parameters**:

* `exitcode`: The exit code of the underlying script, unless the script has timed out or an error has occured JSON encoding the results, in which case it will be `3` which equates to UNKNOWN under Nagios and similar monitoring platforms
* `output`: The stdout of the command that was run, unless the script timed out in which case it will be `The script timed out`

**HTTP Exit Codes**:

* `200`: Status OK (The script was run, the script timed out. Check the response parameters)
* `400`: Bad Request (Usually a parsing error)

## runscriptstdin