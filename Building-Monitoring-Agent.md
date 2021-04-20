## Windows

Using a cmd window:

1. Install [GO](https://golang.org/doc/install)
2. `git clone https://github.com/infraweavers/mama %GOPATH%\src\mama`
3. `cd %GOPATH%\src\mama`
4. `go get .\...`
5. `go build -o monitoring-agent.exe` 

To run monitoring agent, type: `.\monitoring-agent.exe` and hit `<enter>`

## Linux

Using a terminal: 

1. Install [GO](https://golang.org/doc/install)
2. `git clone https://github.com/infraweavers/mama $GOPATH/src/mama`
3. `cd $GOPATH/src/mama`
4. `go get ./...`
5. `go build -o monitoring-agent` 

To run monitoring agent then type: `./monitoring-agent` and hit `<enter>`

