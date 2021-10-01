The [default configuration](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini) of Monitoring Agent is **insecure**. The default configuration is provided for evaluation purposes only and should be completely changed before use.

If you have not already, please read the section on [security](https://github.com/infraweavers/monitoring-agent/wiki/Security).

This page discusses some of useful configuration settings not otherwise mentioned in the security section.

## Settings

### `Authentication`

#### `Username`
The username used for authentication with the monitoring agent.

#### `Password`
The password used for authentication with the monitoring agent.

### `Logging`

#### `LogFilePath`
The path set here is where monitoring-agent logs to.

#### `LogLevel`

Granularity of logging. Valid values are:

* `CRITICAL`
* `ERROR`
* `WARNING`
* `NOTICE`
* `INFO`
* `DEBUG`

#### `LogArchiveFilesToRetain` and `LogRotationThresholdInMegaBytes`

These settings control the rotation and retention of logfiles. `LogRotationThresholdInMegaBytes` is the size of the log file can reach before it gets rotated. Once the log file reaches a given size, the next write to the log file will cause the rotation to occur.

`LogArchiveFilesToRetain` determines how many historic log files are kept on disk. Once this number of log files is reached, the oldest log file will get deleted on the next rotation.

#### `LogHTTPRequests`

Setting `LogHTTPRequests` to `true` will enabled HTTP request logging. Each HTTP request will be logged to the log file, irrespective of `LogLevel`. This should normally be `false` unless this information is needed to investigate a problem.

#### `LogHTTPResponses`

Setting `LogHTTPResponses` to `true` will enabled HTTP response logging. Each HTTP response will be logged to the log file, irrespective of `LogLevel`. This should normally be `false` unless this information is needed to investigate a problem.

### `Server`

#### `BindAddress`
The IP address that the monitoring-agent will listen for incoming requests on.

#### `HTTPRequestTimeout`
This is a global timeout for HTTP requests handled by the HTTP server. It should be larger than the `DefaultScriptTimeOut` and also larger than the any overriding `timeout` values submitted to the `/runscript` and `/runscriptstdin` endpoints. Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

#### `DefaultScriptTimeout`
This is a global timeout for script execution. This will apply to any scripts run via monitoring agent without a `timeout` specified. Any script run without a `timeout` specified, taking longer than this duration, will be killed and returned with an `exitcode` of 3. Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

#### `LoadPprof`
Enable the [Go HTTP Performance Profiler](https://golang.org/pkg/net/http/pprof/). In most situations this should be switched off. Valid values are `true` and `false`.

### `Security`

#### `DisableHTTPs`
When set to `true` this option makes Monitoring Agent drop HTTPs (TLS) support. Requests and responses will be served over plain old HTTP. This __is not__ a recommended setting and is recommended for testing/debugging purposes only in non-critical environments. Without TLS enabled any request could be intercepted to harvest credentials or inject a malicious payload to be executed on a host running Monitoring Agent.

#### `SignedStdInOnly`
When set to `true` this option will only allow stdin scripts to be run that have a valid signature passed as part of the request.  The script must be signed with minisign - see [security](https://github.com/infraweavers/monitoring-agent/wiki/Security).

#### `PublicKey`
The public key that can be used to verify scripts signed with the associated private key. This is required for the script signing to work.

#### `AllowedAddresses`
A collection of addresses which can be used to restrict the addresses that can make requests to the monitoring-agent.

#### `UseClientCertificates`

Set to true and set ClientCertificateCAFile to be the path to your CAs certificate file to enforce the use of client certificates.

#### `ClientCertificateCAFile`

The file containing certificate authority to be used to check client certificates for validity.

#### `ApprovedExecutablesOnly`
When set to `true` this option will only run path and argument combinations that exist in the configuraton.json.

#### `ApprovedExecutableArguments`
This is where the acceptable path and argument combinations are defined for use when running with `ApprovedExecutablesOnly` = `true`.

#### `AllowScriptArguments`
This permits the addition of arbitrary arguments on the end of the defined `ExecutableArguments` so that we don't need to whitelist every possible set of arguments. This potentially has security implications if the underlying script execution engine (i.e. `perl`, `python`, `bash` etc) mishandles these.