Tested under Windows 10 20H2 with WiX Toolset v3.11.2

1. Install the [WiX Toolset](https://wixtoolset.org/releases/)
2. Open a Command Prompt
3. `cd c:\somefolder\monitoring-agent`
4. [Build Monitoring Agent](https://github.com/infraweavers/monitoring-agent/wiki/Building-Monitoring-Agent#windows)
5. Create the WiX object file:

```"C:\Program Files (x86)\WiX Toolset v3.11\bin\candle.exe" .\monitoring-agent.wxs -arch x64 -dPlatform="x64" -dMajorVersion=0 -dMinorVersion=0 -dRevisionNumber="999" -dGitSha="ffffff"```

6. Run the linker against the object file and build the MSI: 

```"C:\Program Files (x86)\WiX Toolset v3.11\bin\light.exe" .\monitoring-agent.wixobj```
