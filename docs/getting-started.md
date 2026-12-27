# Getting started

## Prerequisites

Docker, usable without sudo, and Orion-HAL checked out at `../Orion-HAL` (`make setup` fetches it if missing).

```bash
make setup
```

## Build

```bash
make build   # Docker cross-build for ARM64
```

## Run

Install and configure the daemon on a target using the files in `systemd/` and `conf/client.conf.sample` (copy to `/etc/orion/client.conf`). `make deploy-a` and `make run-a` copy to and run on the target set by `IP_A`.

## Test

```bash
make test   # ctest in Docker (ARM64 via QEMU)
```

## Troubleshooting

- Set `server_address` in the client configuration; it is required.
- Hardware-dependent adapters are not verified with hardware in the loop.
