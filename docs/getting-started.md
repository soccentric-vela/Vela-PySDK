# Getting started

## Prerequisites

- Python and uv, or Docker for `make docker-test`
- `Vela-HAL` checked out beside this repository (for `make gen`)

## Build

```sh
make setup
make gen
make build   # sdist and wheel, in Docker
```

## Run

This is a library; import `vela_sdk` from your program. See `vela-sdk/README.md` and `vela-sdk/examples/`.

## Test

```sh
make test
make check
make docker-test
```

## Troubleshooting

No known issues recorded.
