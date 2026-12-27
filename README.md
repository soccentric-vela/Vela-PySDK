# Vela-PySDK

## Overview

Vela-PySDK is the Python gRPC client for the Vela `HalService`, published as `vela-sdk` (import `vela_sdk`). The package lives in `vela-sdk/` and runs on any host with Python.

## How it fits

![How Vela-PySDK fits in](docs/diagrams/system.drawio.svg)

It connects to the `HalService` served by Vela-Client over gRPC and generates its bindings from the protos in Vela-HAL.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
