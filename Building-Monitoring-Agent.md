These instructions have been tested with Go 1.16

## Windows

1. Install [GO](https://golang.org/doc/install)
2. Open a cmd window
3. `git clone https://github.com/infraweavers/monitoring-agent c:\somefolder\monitoring-agent`
4. `cd c:\somefolder\monitoring-agent`
5. `go get .\...`
6. `go build -o monitoring-agent.exe` 

To run monitoring agent, type: `.\monitoring-agent.exe` and hit `<enter>`

## Linux

Using a terminal: 

1. Install [GO](https://golang.org/doc/install)
2. Open a terminal window
3. `git clone https://github.com/infraweavers/monitoring-agent /home/me/somefolder/monitoring-agent`
4. `cd /home/me/somefolder/monitoring-agent`
5. `go get ./...`
6. `go build -o monitoring-agent` 

To run monitoring agent, type: `./monitoring-agent` and hit `<enter>`

