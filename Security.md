The [default configuration](https://github.com/infraweavers/monitoring-agent/blob/master/configuration.ini) of Monitoring Agent is **insecure**. Using the default configuration for anything other than testing purposes is ill-advised.

Monitoring Agent enables _Remote Code Execution_. The default configuration will permit any code to be executed on monitored hosts using publicly available credentials.

In order to run Monitoring Agent with a degree of security, the following configuration changes are recommended:


### Authentication

Monitoring Agent supports HTTP Basic Authentication, which is configured by default.

```
[Authentication]
Username=test
Password=secret
```

Use randomly generated values for `Username` and `Password`. Restrict access to these secrets to relevant personnel.

### Security

```
[Security]
SignedScriptsOnly=false
PublicKey=YourPublicKeyForAuthenticatingSignedScriptsHere
AllowedAddresses=::1/128,127.0.0.0/8,0.0.0.0/0
UseClientCertificates=false
ClientCertificateCAFile=PathToClientCertificateCAFile
```

#### IP Restrictions

Restrict the IP addresses of the hosts which can use the Monitoring Agent API with `AllowedAddresses`. This range should ideally be restricted to your monitoring servers themselves.

#### Client Certificates

Use client certificates. You will need to create a certificate authority. Change `UseClientCertificates` to `true` and set `ClientCertificateCAFile` to be the path to your CAs certificate file, which will need to be deployed with Monitoring Agent. The CAs private key should not be deployed with Monitoring Agent.

#### Script Signing