# Go sigar

## Overview

Go sigar is a golang implementation of the
[sigar API](https://github.com/hyperic/sigar).  The Go version of
sigar has a very similar interface, but is being written from scratch
in pure go/cgo, rather than cgo bindings for libsigar.

## Test drive

    $ git clone https://github.com/cloudfoundry/gosigar.git
    $ cd gosigar/examples
    $ go run uptime.go
    $ go run df.go
    $ go run free.go
    $ go run ps.go

## Filesystem usage units

`GetFileSystemUsage` and `FileSystemUsage.Get` report `Total`, `Used`, `Free`
and `Avail` in **KiB**. Divide by 1024 twice to convert KiB to GiB.
`Files` and `FreeFiles` are counts, not sizes.

```go
s := sigar.ConcreteSigar{}
usage, err := s.GetFileSystemUsage(path)
if err != nil {
    return err
}
fmt.Printf("%.2f GiB used\n", float64(usage.Used)/1024/1024)
```

## Supported platforms

Currently targeting modern flavors of macOS (Darwin), Windows and Linux.

## License

Apache 2.0
