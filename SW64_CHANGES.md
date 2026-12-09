# sw64 (Sunway) support for github.com/tklauser/go-sysconf

Adds `linux/sw64` values for `_SC_*`/`sysconf(3)` limits, for the community
`go1.24.6 linux/sw64` toolchain (sw64 is the Sunway/申威 ISA).

`zsysconf_values_linux_sw64.go` is a cgo-generated table with the same shape
as the `loong64` file; glibc on sw64 is a 64-bit LP64 userland, so the values
match the generic 64-bit Linux ones. Purely additive.

Validated by building `yaklang` on a real Sunway WX-H8000 machine
(`sysconf.NumCPU`, `sysconf.PageSize` and friends are used during startup).
