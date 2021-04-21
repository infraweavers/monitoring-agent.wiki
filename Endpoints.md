* [`/info`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#info)
* [`/runscript`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscript)
* [`/runscriptstdin`](https://github.com/infraweavers/monitoring-agent/wiki/endpoints#runscriptstdin)

## info

**Description**: Executes a script as specified in a HTTP request and returns an HTTP response with the result

**Mandatory Parameters**: `path`, `args[]`

**Optional Parameters**: `timeout`

**Example Request**:

```
{"path":"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe","args":["-command","write-host 'Hello, World'"],timeout: "2s"}
```

**Example Response**:

```
{"exitcode":0,"output":"Hello, World\n"}
```

## runscript

## runscriptstdin