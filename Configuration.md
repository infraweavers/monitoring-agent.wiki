The [default configuration](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini) of Monitoring Agent is **insecure**. The default configuration is provided for evaluation purposes only. Using it in production is not recommended.

If you have not already, please read the section on [security](https://github.com/infraweavers/monitoring-agent/wiki/Security).

This page discusses some of less obvious configuration settings not otherwise mentioned in the security section.

## Settings

### `HTTPRequestTimeout`

This is a global timeout for HTTP requests handled by the HTTP server. It should be larger than the `DefaultScriptTimeOut` and also larger than the any overriding `timeout` values submitted to the `/runscript` and `/runscriptstdin` endpoints. Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

### `DefaultScriptTimeout`

This is a global timeout for script execution. This will apply to any scripts run via monitoring agent without a `timeout` specified. Any script run without a `timeout` specified, taking longer than this duration, will be killed and returned with an `exitcode` of 3. Valid suffixes are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

### `LogLevel`

Granularity of logging. Valid values are:

* `CRITICAL`
* `ERROR`
* `WARNING`
* `NOTICE`
* `INFO`
* `DEBUG`

### `LoadPprof`

Enable the [Go HTTP Performance Profiler](https://golang.org/pkg/net/http/pprof/). In most situations this should be switched off. Valid values are `true` and `false`.
