# Vela-PySDK

Python SDK for running Vela hardware tests over gRPC.

Vela-PySDK provides the package `vela-sdk`, imported as `vela_sdk`. It runs on a laptop, test bench or other machine and calls the `HalService` endpoint of Vela-Client on the device (Qualcomm QCS6490 (RB3 Gen 2)). Use it for test scripts that do not need Vela-Server.

## Features

- Connect to a device and list its peripherals
- Single tests, monitoring streams, event-triggered runs and long-running sessions
- Pause and resume of a running test
- Typed configuration and result classes for 51 hardware modules, generated from the Vela-HAL protobuf files
- Exceptions for connection, configuration, timeout and test errors; a failed test is a normal result, not an exception
- Type hints throughout, checked with `mypy --strict`

## Status

- Tested by the repository: the API against an in-process fake `HalService`. No board is needed.
- Not recorded: any test result against Qualcomm QCS6490 (RB3 Gen 2) hardware or a running Vela-Client.
- The first call that builds a module configuration raises `KeyError` unless that module's protobuf file is already imported. The example below imports it by hand.
- Vela-Client sends a single test result where the SDK expects a result list. The SDK then returns an undecoded message, which you decode with `.unpack()`. The example below handles both.
- Vela-Client currently reports no modules, because the module list in Vela-HAL contains only comments. `peripherals()` is then empty and `peripheral()` raises `PeripheralNotFound`.
- The scripts in `vela-sdk/examples/` default to port 50051, which is the Vela-Server port. Pass the client address with port 50052.
- `connect()` has no TLS or token option. Use the SDK on a trusted lab network.
- `vela-sdk/README.md` and `vela-sdk/examples/README.md` are outdated and have lost their line breaks. Use this file instead.
- There is no command-line tool. The package is not recorded as published on PyPI; install it from this repository.

## Quick start

You need:

- Python 3.10 or later
- [uv](https://docs.astral.sh/uv/) and Make for development, or only pip to use the SDK
- A device that runs Vela-Client, reachable from your machine

```bash
git clone https://github.com/soccentric-vela/Vela-PySDK.git
cd Vela-PySDK
make setup                # development environment in .venv
```

To install the SDK in your own environment instead:

```bash
pip install ./vela-sdk
```

Then list the peripherals of a device:

```bash
.venv/bin/python vela-sdk/examples/01_connect_and_discover.py <board-ip>:50052
```

## Usage

Use the address of the board and the `HalService` port of Vela-Client, 50052 by default. This is not the Vela-Server port.

```python
import vela_sdk
import vela_sdk._proto.modules.imu_pb2  # needed once per module, see Status

with vela_sdk.connect("192.168.1.50:50052") as dev:
    print(dev.peripherals())
    result = dev.peripheral("imu").run_oneshot()
    if hasattr(result, "unpack"):
        result = result.unpack()
    for test in getattr(result, "results", [result]):
        print(test.name, test.output.status.name)
        for key, value in test.output.metrics.items():
            print(" ", key, vela_sdk.metric_value(value))
```

| Call | Purpose |
|---|---|
| `connect(address, timeout=5.0)` | Open a connection and return a `Device`; the address must include the port |
| `dev.peripherals()`, `dev.module_info(id)` | List module ids, or read one entry |
| `dev.peripheral(id)` | Return a `Peripheral` |
| `run_oneshot()`, `self_test()` | Run once and return the result |
| `monitor(period_ms, duration_s)` | Yield results at an interval |
| `arm_event(...)` | Yield results when a condition is met |
| `start_long_running()`, `query_long_running()`, `stop_long_running()` | Control a background session |
| `pause()`, `resume()` | Pause or resume the running test |
| `metric_value(value)` | Convert a metric to a Python value |

The test calls are methods of `Peripheral`. A device runs one test at a time per connection. All SDK exceptions derive from `vela_sdk.IVVError`.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Create `.venv` with uv and install the SDK in editable mode with development tools |
| `make test` | Run pytest with coverage |
| `make lint`, `make typecheck` | Run ruff, or `mypy --strict` |
| `make check` | Run lint, type check and tests |
| `make build` | Build the sdist and wheel in Docker, into `vela-sdk/dist` |
| `make gen` | Regenerate the bindings from `../Vela-HAL/protos` |
| `make gen-check` | Fail if the committed bindings are out of date |
| `make docker-test`, `make docker-lint` | Run the tests or the linter in a container, without Python on the host |
| `make clean`, `make distclean` | Remove build output, or the virtual environment as well |
| `make help` | List all targets |

`make gen` and `make gen-check` need Vela-HAL checked out next to this repository.

## Testing

```bash
make check
```

The tests start a fake `HalService` on a local port and cover connection, discovery, each run mode and type conversion. They do not show that a module works on hardware.

## Repository layout

| Path | Contents |
|---|---|
| `vela-sdk/src/vela_sdk/` | The SDK; `_proto/` and `types/` are generated, do not edit them |
| `vela-sdk/examples/` | Seven scripts, from discovery to a small application |
| `vela-sdk/tests/` | Tests and the fake `HalService` |
| `vela-sdk/tools/` | Binding generators |
| `vela-sdk/pyproject.toml` | Package metadata and dependencies |
| `docs/` | Guides and the system diagram |
| `bootstrap.sh` | Runs the CI stages (`make ci`) |

## How it fits

![How Vela-PySDK fits in](docs/diagrams/system.drawio.svg)

It connects to the `HalService` served by Vela-Client over gRPC and generates its bindings from the protos in Vela-HAL.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
