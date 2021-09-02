The Windows Installer (MSI) will automatically create the service. If you would like to do it manually:

1. Open an administrative Command Prompt
2. Run `sc create "Monitoring Agent" start= auto error= critical binpath= c:\somefolder\monitoring-agent.exe`

To remove the service:

1. Open an administrative Command Prompt
2. Run `sc delete "Monitoring Agent"`