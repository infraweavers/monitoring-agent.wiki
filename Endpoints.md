* [`/runscript`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscript)
* [`/runscriptstdin`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscriptstdin)
* [`/info`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#info)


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
* `timeout`: Overrides `DefaultScriptTimeout` in [`configuration.ini`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini)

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
* `signature`: The minisign signature for the script. Must be supplied if `SignedStdInOnly` is set to `true` in [`configuration.ini`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini). See [security](https://github.com/infraweavers/monitoring-agent/wiki/Security#script-signing) for more information.
* `timeout`: Overrides `DefaultScriptTimeout` in [`configuration.ini`](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini)

**Response Parameters**:

* `exitcode`: The exit code of the underlying script, unless the script has timed out or an error has occured JSON encoding the results, in which case it will be `3` which equates to UNKNOWN under Nagios and similar monitoring platforms
* `output`: The stdout of the command that was run, unless the script timed out in which case it will be `The script timed out`

**HTTP Exit Codes**:

* `200`: Status OK (The script was run, the script timed out. Check the response parameters)
* `400`: Bad Request (Usually a parsing error)


## info


