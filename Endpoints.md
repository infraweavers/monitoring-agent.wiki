* [`/runexecutable`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runexecutable)
* [`/runscriptstdin`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscriptstdin)
* [`/info`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#info)
* [`/os_specific`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#os_specific)

## runexecutable

**Description**: Executes an executable as specified in a HTTP request and returns an HTTP response with the result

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
* `timeout`: Overrides `DefaultScriptTimeout` in [`configuration.json`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.json). Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h".

**Response Parameters**:

* `exitcode`: The exit code of the underlying script, unless the script has timed out or an error has occured JSON encoding the results, in which case it will be `3` which equates to UNKNOWN under Nagios and similar monitoring platforms
* `output`: The stdout of the command that was run, unless the script timed out in which case it will be `The script timed out`

**HTTP Exit Codes**:

* `200`: Status OK (The script was run, the script timed out. Check the response parameters)
* `400`: Bad Request (Usually a parsing error)


## runscriptstdin

**Description**: Executes a script included with the post request, passing it into the specified command via standard input. Returns a http response with the result

**HTTP Methods**: `POST`

**Mandatory Parameters**: `path`, `args[]`, `stdin`

**Optional Parameters**: `signature`, `timeout`

**Example Request**:

```
{
	"path": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
	"args": [
		"-command",
		"-"
	],
	"stdin": "Write-Host 'Hello, World'"
}
```

**Example Response**:

```
{"exitcode":0,"output":"Hello, World\n"}
```

**Request Parameters**:

* `path`: The path to the command to run on the monitored host
* `args[]`: Arguments to pass to the command
* `stdin`: The standard input piped to the command which is run on the monitored host
* `stdinsignature`: The minisign signature for the script. Must be supplied if `SignedStdInOnly` is set to `true` in [`configuration.json`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.json). See [security](https://github.com/infraweavers/monitoring-agent/wiki/Security#script-signing) for more information.
* `timeout`: Overrides `DefaultScriptTimeout` in [`configuration.json`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.json). Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h".

**Response Parameters**:

* `exitcode`: The exit code of the underlying script, unless the script has timed out or an error has occured JSON encoding the results, in which case it will be `3` which equates to UNKNOWN under Nagios and similar monitoring platforms
* `output`: The stdout of the command that was run, unless the script timed out in which case it will be `The script timed out`

**HTTP Exit Codes**:

* `200`: Status OK (The script was run, the script timed out. Check the response parameters)
* `400`: Bad Request (Usually a parsing error)


## info

**Description**: Returns information about the Monitoring Agent Process

**HTTP Methods**: `GET`

**Mandatory Parameters**: none

**Optional Parameters**: none

**Example Response**:

```
{
	"Memory": {
		"Alloc": 931760,
		"TotalAlloc": 931760,
		"Sys": 8669640,
		"Lookups": 0,
		"Mallocs": 9217,
		"Frees": 487,
		"HeapAlloc": 931760,
		"HeapSys": 3932160,
		"HeapIdle": 1826816,
		"HeapInuse": 2105344,
		"HeapReleased": 1761280,
		"HeapObjects": 8730,
		"StackInuse": 262144,
		"StackSys": 262144,
		"MSpanInuse": 37264,
		"MSpanSys": 49152,
		"MCacheInuse": 9344,
		"MCacheSys": 16384,
		"BuckHashSys": 1445749,
		"GCSys": 2005760,
		"OtherSys": 958291,
		"NextGC": 4473924,
		"LastGC": 0,
		"PauseTotalNs": 0,
		"PauseNs": [
			0,
			0
		],
		"PauseEnd": [
			0,
			0
		],
		"NumGC": 0,
		"NumForcedGC": 0,
		"GCCPUFraction": 0,
		"EnableGC": true,
		"DebugGC": false,
		"BySize": [
			{
				"Size": 0,
				"Mallocs": 0,
				"Frees": 0
			},
			{
				"Size": 8,
				"Mallocs": 56,
				"Frees": 0
			}
		]
	}
}
```

**Response Parameters**:

See [Go runtime/mstats](https://golang.org/src/runtime/mstats.go?s=16847:16877#L462)

**HTTP Response Codes**:

* `200`: Status OK


## os_specific

**Description**: Handles things that only available on specific Operating Systems (i.e. Windows, does nothing on other platforms)

**HTTP Methods**: `POST`

**Mandatory Parameters**: `CounterPath`

**Example Request**:

```
{ "CounterPath": "\\Processor(*)\\% Processor Time" }
```

**Example Response**:

```
{"Results":[{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"_Total","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"0","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"1","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"2","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"3","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"4","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"5","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"6","Value":"0.000000"},{"CounterName":"\\Processor(*)\\% Processor Time","InstanceName":"7","Value":"0.000000"}]}
```

**Request Parameters**:

* `CounterPath`: The name of the windows performance counter in `\Object(Instance)\Counter` format


**Response Parameters**:

* `Results`: Array of Counter results, 
* `Results[].CounterName`: The name of the performance counter (essentially the same as the CounterPath passed in)
* `Results[].InstanceName`: The name of the specific instance, (for example which core number for `% Processor Time`, this is often written as the "Instance" in the format: `\Object(Instance)\Counter`, i.e. the bit in the brackets).
* `Results[].Value`: The actual value as a string of the instance at the point in time that the request was sampled.

**HTTP Exit Codes**:

* `200`: Status OK 
* `400`: Bad Request (Usually a parsing error)