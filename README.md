# MachOS Standard Library

The MachOS-support fork of [Briar Systems' Mach standard library](https://github.com/briar-systems/mach-std), maintained for [MachOS](https://github.com/Wmakes/MachOS).

This fork follows upstream std **11.16.0** and requires Mach **8.23.0 or later**.
MachOS-specific development is on `main`. Mach 6 projects must remain pinned
to the older fork revision until migrated.

## Installation

Add std as a dependency in your project's `mach.toml`:

```toml
[dep.std]
git = "https://github.com/Wmakes/machos-std.git"
ref = "branch/main"
```

Or with the dependency manager:

```bash
mach dep add . std --git https://github.com/Wmakes/machos-std.git --ref branch/main
```

The dependency manager pins the selected commit.

## Support

Select the MachOS backend with:

```toml
[target.machos]
arch = "x86_64"
sys = "freestanding"
abi = "sysv64"
isa = "x86-64"
of = "elf"
base = 0x400000
platform = "machos"
```

Build on the host with `mach build . -t machos -p release`, then run the
executable inside MachOS. Pin the resolved commit for reproducible builds.
The backend supplies startup, native argument and environment views, files,
directories, mappings, entropy, clocks, threads, process supervision and lifecycle
events, TCP/UDP, readiness queues, asynchronous IO, DNS and terminal control.
DNS configuration comes from `/proc/net/resolv.conf`.

Native guarantees depend on the kernel and filesystem. Local sockets, thread
priorities, page locking and advisory file locks are currently unsupported;
file mappings are private and cannot promise writeback. Secret storage requires
the unlocked allocation API. Publication capabilities are
queried from the kernel. Static TLS supports alignments through 4096 bytes.
The focused guest integration checks pass, but the complete upstream guest suite
still has failures and timeouts; this port does not claim full suite conformance.

`[project].mach` in a release's [mach.toml](./mach.toml) is the range of compilers it builds with. std is tested on linux (x86_64, aarch64, riscv64), darwin (x86_64, aarch64) and windows (x86_64), and builds for linux riscv32, windows aarch64 and wasm32-wasi preview 1, where a program runs under wasmtime. Its OS-free core also builds for freestanding targets, freestanding wasm32 among them, where `std.allocator.heap.linear_source` grows the module's linear memory, and for uefi targets, and on uefi (x86_64, aarch64) `std.runtime` enters the image and `std.system.uefi` lays out the firmware's tables.

std follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). See the [changelog](./CHANGELOG.md).

## API surface

The semantic versioning promise covers the driver and library modules, such as `std.net.async` and `std.net.async.local`. Code that uses only those keeps building across minor and patch releases.

std is designed so that callers can reach past a driver when it does not give them what they need, and doing so is expected. The only thing to know is what the version number covers. The `net.async` backend modules are outside the promise:

- `std.net.async.readiness` (`src/net/async/readiness.mach`)
- `std.net.async.unix` (`src/net/async/unix.mach`)
- `std.net.async.linux` (`src/net/async/linux.mach`)
- `std.net.async.darwin` (`src/net/async/darwin.mach`)
- `std.net.async.windows` (`src/net/async/windows.mach`)
- `std.net.async.iocp` (`src/net/async/iocp.mach`)
- `std.net.async.iocp.port` (`src/net/async/iocp/port.mach`)
- `std.net.async.local.unix` (`src/net/async/local/unix.mach`)
- `std.net.async.local.windows` (`src/net/async/local/windows.mach`)

Their signatures may change in a minor release. If you call one directly, check the CHANGELOG when you upgrade.

The reason: each backend is compiled for its own target only, so exactly one backend exists in any build, and the driver above it owns the portable contract. This list is exactly what was ruled on and says nothing about other modules.

std 5.3.0 is the release that raised the question: #793 changed the backend `cancel` signatures and shipped as a minor release, with the change named in its own CHANGELOG entry. The owner then approved this rule.

## Documentation

- [doc/std](./doc/std/README.md): the API reference, which `mach doc .` writes from the doc comments under [src](./src).
- [CHANGELOG.md](./CHANGELOG.md): release changes.
- [MIGRATION.md](./MIGRATION.md): upgrading across major versions.
- [OS-CONTRACT.md](./OS-CONTRACT.md): the `std.system.os` primitive contract.

## Contributing

Open MachOS-specific issues and pull requests against `main` in this repository.
For general std contributions, see the [upstream project](https://github.com/briar-systems/mach-std)
and [CONTRIBUTING.md](./CONTRIBUTING.md), which describes upstream conventions.

## Licence

This fork remains under the [MIT licence](./LICENSE). Briar Systems' original
copyright notice is retained, with an additional notice for Wmakes's MachOS
contributions.
