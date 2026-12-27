# Orion-Client

## Overview

Orion-Client is the on-device C++17 daemon that runs Orion hardware-validation requests. It loads TOML configuration, spools results in SQLite and runs as a systemd service on the ARM64 target of its Docker cross-build.

## How it fits

![How Orion-Client fits in](docs/diagrams/system.drawio.svg)

It streams results to Orion-Server over gRPC and serves the local `HalService` endpoint that Orion-PySDK connects to. It builds against the sibling Orion-HAL sources, and meta-orion packages it into the image.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
