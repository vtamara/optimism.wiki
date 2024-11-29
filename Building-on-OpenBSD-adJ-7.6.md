```
% uname -a
OpenBSD selah.pasosdeJesus.org 7.6 APRENDIENDODEJESUS.MP#1 amd64
% git --version
git version 2.46.1
% go version
go version go1.23.1 openbsd/amd64
% node --version
v20.17.0
```

https://docs.optimism.io/builders/node-operators/tutorials/node-from-source

Se intenta con [op-node v1.10.0 - Sepolia Holocene](https://github.com/ethereum-optimism/optimism/releases/tag/op-node%2Fv1.10.0)

No opera pnpm install por falta de package.json

Se intenta con instrucciones de:

https://github.com/ethereum-optimism/optimism/blob/op-node/v1.10.0/CONTRIBUTING.md#development-quick-start

Y con rama master

Avanza gmake build excepto:
```
make -C ./op-node op-node
env GO111MODULE=on GOOS= GOARCH= go build -v -ldflags "-X main.GitCommit= -X main.GitDate= -X github.com/ethereum-optimism/optimism/op-node/version.Version=v0.0.0 -X github.com/ethereum-optimism/optimism/op-node/version.Meta=" -o ./bin/op-node ./cmd/main.go
github.com/quic-go/quic-go/internal/qtls
# github.com/quic-go/quic-go/internal/qtls
../../../../go/pkg/mod/github.com/quic-go/quic-go@v0.32.0/internal/qtls/go121.go:5:13: cannot use "The version of quic-go you're using can't be built on Go 1.21 yet. For more details, please see https://github.com/quic-go/quic-go/wiki/quic-go-and-Go-versions." (untyped string constant "The version of quic-go you're using can't be built on Go 1.21 yet. F...) as int value in variable declaration
*** Error 1 in /home/vtamara/comp/go/optimism/op-node (Makefile:12 'op-node')
gmake: *** [Makefile:32: op-node] Error 2
```


