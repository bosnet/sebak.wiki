## Prerequisite
Before installing, you must install Go 1.9 or above and *dep*. You can check how to install *dep* in [dep installation](https://github.com/golang/dep#installation).

To start sebak:

```
$ mkdir sebak
$ cd sebak
$ export GOPATH=$(pwd)
$ go get boscoin.io/sebak
$ cd src/boscoin.io/sebak
$ dep ensure
```
```
$ go install boscoin.io/sebak/cmd/sebak
```

## Test

You can test sebak.

```
$ go test ./...
```

You can see the detailed logs:
```
$ go test ./... -v
```
