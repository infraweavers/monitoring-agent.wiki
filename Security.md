## Configuration

The [default configuration](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.json) of Monitoring Agent is **insecure**. The default configuration is provided for evaluation purposes only. Using it in production is not recommended.

Monitoring Agent enables _Remote Code Execution_. The default configuration will permit any code to be executed on monitored hosts using publicly available credentials.

In order to run Monitoring Agent with a degree of security, the following configuration changes are recommended...

### Authentication

Monitoring Agent supports HTTP Basic Authentication, which is configured by default.

```
"Authentication": {
        "Username": "test",
        "Password": "secret"
    },
```

Use randomly generated values for `Username` and `Password`. Restrict access to these secrets to relevant personnel.

### Security

```
"Security": {
        "DisabledHTTPs": false,
        "SignedStdInOnly": false,
        "PublicKey": "RWTV8L06+shYI7Xw1H+NBGmsUYlbEkbrdYxr4c0ImLCAr8NGx75VhxGQ",
        "AllowedAddresses": ["::1/128","127.0.0.0/8","0.0.0.0/0"],
        "UseClientCertificates": false,
        "ClientCertificateCAFile": "PathToClientCertificateCAFile",
        "ApprovedPathArgumentsOnly": false,
        "ApprovedPathArguments": {
            "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe": [
                ["-command", "-"],
                ["-command","start-sleep 1"],
                ["-command","Write-Host 'Hello, World'"],
                ["-command","Write-Host \"Hello, World\""],
                ["-command"]
            ],
            "sh": [
                ["-s"],
                ["-c"]
            ]
        }
    }
```

#### IP Restrictions

Restrict the IP addresses of the hosts which can use the Monitoring Agent API with `AllowedAddresses`. This range should ideally be restricted to your monitoring servers themselves.

#### Client Certificates

Use client certificates. You will need to create a certificate authority. Change `UseClientCertificates` to `true` and set `ClientCertificateCAFile` to be the path to your CAs certificate file, which will need to be deployed with Monitoring Agent. The CA's private key should not be deployed with Monitoring Agent.

#### Script Signing

Monitoring Agent supports execution of signed scripts. If `SignedStdInOnly` is changed to `true`, each script script used with the `/runscriptstdin` endpoint must be signed and Monitoring Agent will verify the signature before executing the script. This is not supported with the `/runscript` endpoint. It is not a security feature _per se_ as Monitoring Agent can still be used to run ad-hoc commands but it does give the assurance that scripts executed on a host via a monitoring platform are the same as those in a repository/filestore.

Monitoring Agent uses [minisign](https://jedisct1.github.io/minisign/) for script signing. Set `PublicKey` to be the minisign public key. The private key should not be present anywhere other than the place the scripts are signed and suitably protected.

### Securing the configuration.json file

It is recommended that the permissions/ACLs on the `configuration.json` are restricted so that only system administrators and user running Monitoring Agent has access to the file.

## TLS

Monitoring Agent uses TLS for all connections. The `server.crt` and `server.key` should either be in the configuration directory optionally specified at runtime or stored alongside the monitoringagent executable. The `server.key` permissions/ACLs should be suitably restrictive.

## Example configuration.json

```
{
    "Authentication": {
        "Username": "test",
        "Password": "secret"
    },
    "Logging": {
        "LogFilePath": "output.log",
        "LogLevel": "INFO",
        "LogArchiveFilesToRetain": 10,
        "LogRotationThresholdInMegaBytes": 100,
        "LogHTTPRequests": false,
        "LogHTTPResponses": false
    },
    "Server": {
        "BindAddress": "0.0.0.0:9000",
        "HTTPRequestTimeout": "300s",
        "DefaultScriptTimeout": "15s",        
        "LoadPprof": false
    },
    "Security": {
        "DisabledHTTPs": false,
        "SignedStdInOnly": false,
        "PublicKey": "RWTV8L06+shYI7Xw1H+NBGmsUYlbEkbrdYxr4c0ImLCAr8NGx75VhxGQ",
        "AllowedAddresses": ["::1/128","127.0.0.0/8","0.0.0.0/0"],
        "UseClientCertificates": false,
        "ClientCertificateCAFile": "PathToClientCertificateCAFile",
        "ApprovedPathArgumentsOnly": false,
        "ApprovedPathArguments": {
            "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe": [
                ["-command", "-"],
                ["-command","start-sleep 1"],
                ["-command","Write-Host 'Hello, World'"],
                ["-command","Write-Host \"Hello, World\""],
                ["-command"]
            ],
            "sh": [
                ["-s"],
                ["-c"]
            ]
        }
    }
}
```