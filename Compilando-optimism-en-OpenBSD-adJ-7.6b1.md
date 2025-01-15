```
% uname -a
OpenBSD selah.pasosdeJesus.org 7.6 APRENDIENDODEJESUS.MP#1 amd64
% git --version
git version 2.46.1
% go version
go version go1.23.1 openbsd/amd64
% node --version
v20.17.0
% rustc --version
rustc 1.81.0 (eeb90cda1 2024-09-04) (built from a source tarball)
```

# 1. Mala documentación oficial 1

https://docs.optimism.io/builders/node-operators/tutorials/node-from-source

Se intenta con [op-node v1.10.0 - Sepolia Holocene](https://github.com/ethereum-optimism/optimism/releases/tag/op-node%2Fv1.10.0)

No opera `pnpm install` por falta de `package.json`

# 2. Mala documentación oficial 2

Se intenta con instrucciones de:

https://github.com/ethereum-optimism/optimism/blob/op-node/v1.10.0/CONTRIBUTING.md#development-quick-start

Y con rama `master`

Avanza `gmake build` excepto:
```
make -C ./op-node op-node
env GO111MODULE=on GOOS= GOARCH= go build -v -ldflags "-X main.GitCommit= -X main.GitDate= -X github.com/ethereum-optimism/optimism/op-node/version.Version=v0.0.0 -X github.com/ethereum-optimism/optimism/op-node/version.Meta=" -o ./bin/op-node ./cmd/main.go
github.com/quic-go/quic-go/internal/qtls
# github.com/quic-go/quic-go/internal/qtls
../../../../go/pkg/mod/github.com/quic-go/quic-go@v0.32.0/internal/qtls/go121.go:5:13: cannot use "The version of quic-go you're using can't be built on Go 1.21 yet. For more details, please see https://github.com/quic-go/quic-go/wiki/quic-go-and-Go-versions." (untyped string constant "The version of quic-go you're using can't be built on Go 1.21 yet. F...) as int value in variable declaration
*** Error 1 in /home/vtamara/comp/go/optimism/op-node (Makefile:12 'op-node')
gmake: *** [Makefile:32: op-node] Error 2
```

# 3. Artículo no oficial más confiable

Se intenta con base en las instrucciones de https://medium.com/@hiroyukinaito.eth/running-base-node-without-docker-part-1-323958adfeeb

```
mkdir op-stack 
cd op-stack
git clone https://github.com/ethereum-optimism/optimism.git --branch op-node/v1.7.5 --single-branch . && \
    git switch -c branch-v1.7.5 && \
    bash -c '[ "$(git rev-parse HEAD)" = "e87e5ef2b96893eb8b446da420f7ba7f3e3c5985" ]'
cd op-node
gmake VERSION=v1.7.5 op-node
```

Pero se detiene en 

```
...
github.com/ethereum-optimism/optimism/op-node
github.com/ethereum-optimism/optimism/op-node/cmd/networks
command-line-arguments
# command-line-arguments
link: github.com/fjl/memsize: invalid reference to runtime.stopTheWorld
gmake: *** [Makefile:24: op-node] Error 1
```

Se debe a incompatibilidad de una herramienta usada por ethereum con go 1.23 antes y que se quito recientemente.

Se intenta el mismo procedimiento en rama `master`, pero se detiene por falta de `just`

# 4. `just` en OpenBSD/adJ

Se revisa paquete `just` para FreeBSD en <https://github.com/freebsd/freebsd-ports/blob/main/deskutils/just/Makefile> Está en rust, se compila con `cargo`.

Se propone un paquete nuevo basado en `devel/elfcat` reusando dependencias del porte para FreeBSD pero actualizandolas y completandolos para una versión más reciente de `just` (en un largo proceso de prueba y actualización paquete por paquete para dar con la versión correcta de cada uno).

Tras ese largo proceso en un adJ 7.5 se detuvo con:
```
error: package `just v1.37.0 (/usr/ports/pobj/just-1.37.0/just-1.37.0)` cannot be built because it requires rustc 1.74 or newer, while the currently active rustc version is 1.72.1
```

Se continuó en un adJ 7.6beta1 donde se completó y fue posible instalar, el porte resultante queda en <https://gitlab.com/pasosdeJesus/adJ/-/tree/main/arboldes/usr/ports/mystuff/devel/just>


Se lograron correr pruebas de regresión en `/usr/ports/pobj` siguiendo el `README.md`, aunque es más simple:

```
git clone git@github.com:casey/just.git/
cargo build
cargo install --path .   # Instalará en la ruta configurada para rust que en OpenBSD es /usr/local/bin y en Linux con rustup es ~/.cargo/bin
cargo test
```

Al correr pruebas de regresión se encontró:

* Que faltaba una instrucción en la documentación y se reportó (<https://github.com/casey/just/issues/2491>) y aportó (<https://github.com/casey/just/pull/2492>) a lo que casey respondió con otro PR: https://github.com/casey/just/pull/2493
* Una prueba no pasaba porque espera el locale estándar, se reportó <https://github.com/casey/just/issues/2494> y aportó solución <https://github.com/casey/just/pull/2495>
* Dos pruebas no pasaban por falta de atributo para OpenBSD/adJ comos se reportó <https://github.com/casey/just/issues/2496>. Se ubicó el uso del atributo macos e imitandolo se agregó atributo para OpenBSD con lo que ya pasaron las dos pruebas en adJ y Ubuntu. Se aportó la solución <https://github.com/casey/just/pull/2497> y fue mejorada e integrada por el autor.
* Se completó el porte de `just`, se planea aportar a OpenBSD con la próxima versión de just que incluya los cambios.


# 5. Compilación de `op_node` 

Con el `just` portado, no se logró con `just` pero si con 

```sh
% cd op-node
% /usr/local/bin/just`
```

y se ejecuta con:
```
% ./bin/op-node -v
op-node version untagged-b2f66287-1732981901
% ./bin/op-node    
CRIT [12-02|11:08:25.527] Application failed                       message="failed to setup: unable to create the rollup node config: flag l1 is required"
```


# 6. Compilación de `op_geth` 


```sh
% cd ~/comp/go/
% git clone https://github.com/ethereum-optimism/op-geth.git
% cd op-geth
% go run build/ci.go install -static ./cmd/geth
% ./build/bin/geth -v
geth version untagged-b84907bf-20241126 
```


# 7. Corriendo en Linux con Docker

```
$ uname -a
Linux shela 6.11.0-13-generic #14-Ubuntu SMP PREEMPT_DYNAMIC Sat Nov 30 23:51:51 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
$ lsb_release --all
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 24.10
Release:	24.10
Codename:	oracular
$ git --version
git version 2.45.2
$ node --version
v20.16.0
```

Siguiendo https://docs.celo.org/cel2/l2-operator-guide primero se intentó con https://github.com/vtamara/celo-l2-node-docker-compose?tab=readme-ov-file clonado de https://github.com/celo-org/celo-l2-node-docker-compose pero no presentaba progreso en sincronización.  Se propusieron unas pequeñas mejoras: https://github.com/celo-org/celo-l2-node-docker-compose/pull/24

Después se intentó con las instrucciones de https://docs.celo.org/network/node/run-alfajores que resultaron simples y directas.  Tras estas se ve progreso en sincronización porque https://celo-alfajores.blockscout.com/ muestra casi 36'000.000 de bloques y se ve:
```
$ docker ps
...
$ docker logs 651669648da3
...
INFO [01-14|18:39:42.519] Imported new chain segment               blocks=1254 txs=516 mgas=158.018 elapsed=8.005s      mgasps=19.738 number=1574 hash=bbc5c5..0075c9 age=4y6mo3w dirty=1.21MiB
...
INFO [01-14|18:47:25.664] Imported new chain segment               blocks=1271 txs=8   mgas=0.453   elapsed=8.000s      mgasps=0.057  number=73271 hash=dcf964..9b9706 age=4y6mo2w dirty=1.71MiB
```

por lo que se puede aproximar:

```
números por segundo = (73271-1574)/(47*60+25-(39*60+42)) = 154
```

Y el tiempo de completación en 64 horas o 3 días.

Por otra parte https://celo-baklava.blockscout.com/ muestra menos de 28'000.000 por lo que si la velocidad de sincronización es similar estaría lista en 50 horas que es casí 2 días.

No se han visto muchos recursos para baklava y segúnu documento de Noviembre (que parece oficial) las pruebas deben seguirse haciendo con Alfajores.

# Analizando contenedor

```
$ ./usr/local/bin/geth version
Celo
Version: 1.8.4-stable
Architecture: amd64
Go Version: go1.19.13
Operating System: linux
GOPATH=
GOROOT=

$ docker history us.gcr.io/celo-org/geth:alfajores
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
c93c43a0438f   8 months ago   LABEL commit= version= buildnum=                0B        buildkit.dockerfile.v0
<missing>      8 months ago   ARG BUILDNUM=                                   0B        buildkit.dockerfile.v0
<missing>      8 months ago   ARG VERSION=                                    0B        buildkit.dockerfile.v0
<missing>      8 months ago   ARG COMMIT=                                     0B        buildkit.dockerfile.v0
<missing>      8 months ago   ENTRYPOINT ["sh" "/run_geth_in_docker.sh"]      0B        buildkit.dockerfile.v0
<missing>      8 months ago   EXPOSE map[30303/tcp:{} 30303/udp:{} 8545/tc…   0B        buildkit.dockerfile.v0
<missing>      8 months ago   ADD scripts/run_geth_in_docker.sh / # buildk…   145B      buildkit.dockerfile.v0
<missing>      8 months ago   RUN |1 COMMIT_SHA= /bin/sh -c echo $COMMIT_S…   1B        buildkit.dockerfile.v0
<missing>      8 months ago   COPY /go-ethereum/build/bin/geth /usr/local/…   51.7MB    buildkit.dockerfile.v0
<missing>      8 months ago   RUN |1 COMMIT_SHA= /bin/sh -c apt update && …   9.43MB    buildkit.dockerfile.v0
<missing>      8 months ago   ARG COMMIT_SHA                                  0B        buildkit.dockerfile.v0
<missing>      8 months ago   /bin/sh -c #(nop)  CMD ["bash"]                 0B        
<missing>      8 months ago   /bin/sh -c #(nop) ADD file:4b1be1de1a1e5aa60…   74.8MB    

$  cat run_geth_in_docker.sh 
# Prevent error related to running geth without a tty
# 150 is an arbitrary choice, which seems good enough
stty cols 150
sleep 1
exec geth "$@"


```
