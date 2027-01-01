# Orion-Client

On-device gRPC client that runs Orion hardware tests and reports the results.

Orion-Client is a C++17 daemon for ST STM32MP157F-DK2. It takes run commands from Orion-Server, runs the tests through Orion-HAL and streams the results back. Test scripts can also call it directly through Orion-PySDK.

## Features

- Outbound gRPC stream to Orion-Server (port 50051 by default) that carries run commands, results, logs and status, and reconnects with exponential backoff
- Inbound `HalService` gRPC endpoint (port 50052 by default) that Orion-PySDK calls directly
- Run modes: single-shot, long-term, monitoring and event-based, with pause, resume and stop
- Test adapters for 35 hardware modules, calling the Orion-HAL C++ library
- SQLite spool that keeps results until the server acknowledges them and replays them after a reconnect
- Log forwarding from `/dev/kmsg` and `/var/log/syslog`
- Unix diagnostic socket that returns the connection state, spool size and active runs as JSON

## Status

- Tested by the repository: unit tests for result serialisation and the run orchestrator. They run in an ARM64 container under QEMU.
- Not recorded: any test result on ST STM32MP157F-DK2 hardware.
- `systemd/orion-client.service` is malformed. Its `[Service]` line is joined to the line before it, so systemd finds no start command. The Yocto recipe installs the same file. Repair it before you rely on the service.
- `conf/client.conf` is rejected because its `server_address` line is part of a comment. Start from `conf/client.conf.sample`.
- The module list in Orion-HAL (`protos/registry/modules.yaml`) currently contains only comments. The client starts with a warning and reports no modules, so Orion-PySDK cannot discover any.
- Modules without a real adapter report a skipped result. A skipped result is not evidence that hardware works.
- TLS with certificate file paths does not work: the client passes the paths to gRPC instead of the file contents. Only plaintext is usable.
- `HalService` calls ignore the module configuration, event expression and monitor items in the request.
- `log_paths` is accepted but not used.
- The Docker build produces 64-bit ARM binaries. The STM32MP157F is a 32-bit Cortex-A7, so those binaries do not run on the board. Build for the board with the Yocto recipe.
- `run.sh` has a shell syntax error and does not run. Start the binary directly.

## Quick start

You need:

- A Linux host with Docker, usable without sudo, and Make
- Orion-HAL checked out next to this repository; `make setup` clones it if it is missing

```bash
git clone https://github.com/soccentric-orion/Orion-Client.git
cd Orion-Client
make setup
make build
```

The binaries are in `build/cross/bin`. They are for ARM64, not for the Orion board (see Status). On the board, use the client that the Yocto image installs.

## Configuration

The client reads `/etc/orion/client.conf` (TOML) unless you pass `--config`. Options: `--config PATH` and `--debug`. Put `--debug` first.

Minimal configuration for the board, in `/etc/orion/client.conf`:

```toml
server_address = "192.168.1.100"   # your Orion-Server
server_port    = 50051
```

| Key | Default |
|---|---|
| `server_address` | required |
| `server_port` | `50051` |
| `hal_service_bind` | `0.0.0.0` |
| `hal_service_port` | `50052` |
| `spool_path` | `/var/lib/orion/spool/spool.db` |
| `result_spool_cap_bytes` | 2 GiB |
| `log_spool_cap_bytes` | 500 MiB |
| `client_id_path` | `/var/lib/orion/client_id`, created at first start |
| `modules_yaml_path` | `/etc/orion/modules.yaml` |
| `tls_ca`, `tls_cert`, `tls_key` | empty; see Status |

For a local trial, `conf/client.conf.dev` binds to loopback and expects a server on `127.0.0.1:50051`.

`HalService` is meant for a trusted lab network. On any other network, set `hal_service_bind = "127.0.0.1"` or restrict the port with a firewall.

### Service

The unit file is `systemd/orion-client.service`; it is meant to run `/usr/bin/orion-client` as the user `orion`, but it does not load correctly at present (see Status). After you repair and install it, manage it as usual:

```bash
systemctl status orion-client
journalctl -u orion-client
```

The meta-orion recipe installs the client in `orion-image-ivv`, not in the production image.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker, buildx and ARM64 emulation, and clone the HAL if it is missing |
| `make build` | Build in Docker for ARM64 |
| `make test` | Run the unit tests in Docker (ARM64 under QEMU) |
| `make list` | List the built programs |
| `make deploy`, `make deploy-a`, `make deploy-b` | Copy the build to both boards, or to one |
| `make run-a [name]`, `make run-b [name]` | Run one program on a board, or all of them without a name |
| `make docker-shell` | Open a shell in the build container |
| `make clean` | Remove the build directory |
| `make ci` | Run the setup, build, test and lint stages through `bootstrap.sh` |
| `make help` | List all targets |

`make format`, `make lint` and `make doc` exist, but the Docker image does not contain clang-format, cppcheck or Doxygen, so they fail.

Deployment copies to `/tmp/acu-test` on the boards given by `IP_A` and `IP_B`, for example `make deploy-a IP_A=192.168.1.50`. The SSH user comes from `HAL_SSH_USER` (default `root`) and an optional password from `HAL_SSH_PASS`, which needs `sshpass`. Use it only on a trusted lab network.

## Testing

```bash
make test
```

This runs the unit tests for result serialisation and the run orchestrator in Docker. No board or server is needed. Add or change tests in `tests/`.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Daemon: configuration, stream, spool, run orchestrator, adapters, `HalService`, logs |
| `conf/` | Example configuration files |
| `systemd/` | Service unit |
| `tests/` | GoogleTest unit tests |
| `cmake/` | CMake helper modules |
| `docker/` | Build image |
| `docs/` | Guides and the system diagram |
| `bootstrap.sh` | Runs the CI stages |

## How it fits

![How Orion-Client fits in](docs/diagrams/system.drawio.svg)

It streams results to Orion-Server over gRPC and serves the local `HalService` endpoint that Orion-PySDK connects to. It builds against the sibling Orion-HAL sources, and meta-orion packages it into the image.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
