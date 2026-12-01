# xdp-tools

The [xdp-tools](https://github.com/xdp-project/xdp-tools) programs from the
Ubuntu archive, for **Ubuntu Core**. On classic Ubuntu (desktop and server),
install the `xdp-tools` deb instead; this snap has no classic route.

| Series | Base | Deb | Version | Tools |
|---|---|---|---|---|
| series24 | core24 | `xdp-tools` | 1.4.2-1ubuntu4 | xdp-bench, xdp-filter, xdp-loader, xdp-monitor, xdp-trafficgen |
| series26 | core26 | `xdp-tools` | 1.6.2-1ubuntu1 | the same, and xdp-forward |

There is no series22: Ubuntu 22.04 has no `xdp-tools`.

## One snap, no library snap

Unlike gpiod, this is a single snap
([design review](https://github.com/canonical/universe-tool-snaps/issues/4)).
It fits two of the exceptions in
[doc/1-why-split.md](../doc/1-why-split.md#when-one-snap-is-still-the-right-choice):

- The programs link libxdp statically, so they never load `libxdp.so`.
- The only shared library they load, `libbpf.so.1`, is in the base snap. On
  Ubuntu Core the base is the system, so the tools run against the system's
  libbpf.

What the `libxdp1` deb adds at run time is data: BPF objects
(`xdp-dispatcher.o`, `xdpfilt_*.o`, ...). They are locked to the exact
version of the tools. The snap ships them in `$SNAP/bpf`, and
`LIBXDP_OBJECT_PATH` points there.

`xdpdump` is left out. Under strict confinement it cannot capture in XDP
mode (`perf_event_open` is refused), and it is the only program that needs
libraries the base does not have (`libpcap`, `libibverbs`).

## Plugs

| Plug | Why | Connect |
|---|---|---|
| `network-control` | attach XDP programs, `bpf()` | always |
| `network-observe` | list interfaces and their XDP state | always |
| `bpf` | pin programs and maps under `/sys/fs/bpf/xdp` (`xdp-loader`, `xdp-filter`); read the kernel BTF `/sys/kernel/btf/vmlinux` (`xdp-bench`, `xdp-monitor`, `xdp-trafficgen`) | always |

`bpf` is a `system-files` plug, so snapd does not connect it by itself.

## Build

```bash
cd xdp-tools/series24
snapcraft pack
```

## Use

```bash
sudo snap install --dangerous ./xdp-tools_<version>_[<series>_]<arch>.snap
sudo snap connect xdp-tools:network-control
sudo snap connect xdp-tools:network-observe
sudo snap connect xdp-tools:bpf
```

Take the snap of the same series as the system (`series24` for Ubuntu Core 24).

## Aliases (part of environment setup)

A snap app is exposed as `/snap/bin/xdp-tools.<app>`. Tests and people call
the plain names (`xdp-bench`, ...), so an environment setup that installs
this snap must also create the aliases, after the install and the connects:

```bash
# series24
for t in xdp-bench xdp-filter xdp-loader xdp-monitor xdp-trafficgen; do sudo snap alias xdp-tools.$t $t; done
# series26 also has xdp-forward
for t in xdp-bench xdp-filter xdp-forward xdp-loader xdp-monitor xdp-trafficgen; do sudo snap alias xdp-tools.$t $t; done
sudo xdp-loader status    # start-up check: lists the interfaces and their XDP state
```

- The aliases stay across `snap refresh` and reboot. `snap aliases xdp-tools`
  lists them; `sudo snap unalias <name>` removes one.
- The environment setup must make them: the recipe cannot. `aliases:` in
  `snapcraft.yaml` is ignored for `--dangerous` installs, and a snap hook
  cannot create aliases.

## Notes

The tools need root (`sudo`). `xdp-loader load` and `xdp-bench` attach a
program to an interface and can drop its traffic: on a remote DUT, do not
run them on the interface your SSH session uses.

`xdp-loader`, `xdp-filter`, `xdp-bench` and `xdp-forward` print `--help` as
a usage error (exit 1); that is how upstream behaves, so use
`xdp-loader status` as the start-up check.

The kernel logs `apparmor="DENIED" ... capname="bpf"` (and `perfmon`) when a
tool starts. They are harmless: the tools fall back to `CAP_SYS_ADMIN`, which
root has.
