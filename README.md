# FMI get temperature

`fmi_get_temp` is a small command-line tool that fetches the latest temperature
reading of a weather station from the Finnish Meteorological Institute (FMI) open
data API, prints it, and optionally forwards it with MQTT and/or CoAP.

## Features

- Prints just the temperature to stdout, so it is easy to use in scripts and cron jobs
- Works with any FMI weather station, selected by its station ID (`fmisid`)
- Checks the reading: right station, newest timestamp, not stale, finite number
- MQTT publishing: retained JSON message, QoS 1, optional login and TLS
- CoAP publishing with a simple `key value` payload
- HTTPS with certificate validation, and time and size limits for FMI requests
- Configured entirely with command-line options; no API key or config file needed
- Usable as a Rust library

## Contents

- [Quick start](#quick-start)
- [Station IDs](#station-ids)
- [Options](#options)
- [Fetching from FMI](#fetching-from-fmi)
- [MQTT publishing](#mqtt-publishing)
- [CoAP publishing](#coap-publishing)
- [Output, errors and logging](#output-errors-and-logging)
- [Library use](#library-use)
- [Development](#development)
- [License](#license)

## Quick start

Install with a stable Rust toolchain from a checkout of this repository:

```sh
cargo install --path .
```

Fetch the temperature for Helsinki-Vantaa:

```console
$ fmi_get_temp --fmi-sid 100968
2.5
```

To run without installing, use `cargo run -- --fmi-sid 100968`.

## Station IDs

A list of FMI stations and `fmisid` values is available here:

<https://www.ilmatieteenlaitos.fi/havaintoasemat>

Common examples:

| Station | `fmisid` |
| --- | --- |
| Helsinki-Vantaa lentoasema | 100968 |
| Pirkkala lentoasema (default) | 101118 |
| Vaasa lentoasema | 101462 |
| Oulu lentoasema | 101786 |
| Rovaniemi lentoasema | 101920 |
| Kittilä lentoasema | 101986 |
| Salla Naruska | 101966 |

## Options

| Option | Default | Description |
| --- | --- | --- |
| `--fmi-sid` | `101118` | Station ID |
| `--fmi-mins` | `60` | How far back to query observations, in minutes |
| `--fmi-max-age-mins` | `1440` | Maximum accepted age of the newest observation, in minutes |
| `--fmi-max-body-bytes` | `2097152` | Maximum decompressed response size |
| `--fmi-url` | FMI open data | Query URL template |
| `--mqtt-enabled` | off | Publish with MQTT |
| `--mqtt-host` | `localhost` | Broker host |
| `--mqtt-port` | `1883` | Broker port |
| `--mqtt-topic` | `fmi_temp/<fmi-sid>` | Topic, used exactly as given |
| `--mqtt-username`, `--mqtt-password` | none | Broker login, always given together |
| `--mqtt-tls` | off | Use TLS |
| `--mqtt-tls-ca` | system roots | PEM CA bundle to trust instead; needs `--mqtt-tls` |
| `--mqtt-client-id` | unique per run | Client ID |
| `--mqtt-timeout-secs` | `15` | Deadline for the whole MQTT operation |
| `--coap-enabled` | off | Publish with CoAP |
| `--coap-url` | `coap://localhost/store` | CoAP resource to POST to |
| `--coap-key` | `temperature` | Key sent before the value |
| `-v`/`--verbose`, `-d`/`--debug`, `-t`/`--trace` | errors only | Log level |

`fmi_get_temp --help` shows the same options, including the full default URL.

## Fetching from FMI

The newest observation is selected by its parsed timestamp, including its UTC
offset, and must match the configured station and the `t2m` temperature
parameter. A missing or non-finite temperature in the newest observation is an
error, as are conflicting temperatures at the same timestamp. Older readings are
never used as a fallback.

The newest observation must be no older than `--fmi-max-age-mins`. Timestamps
more than five minutes in the future are rejected, which allows a small amount
of clock skew. This check does not widen the `--fmi-mins` query window.

Connecting may take up to 5 seconds and the whole request up to 10 seconds.
Responses must be UTF-8 XML with a `text/xml`, `application/xml`, `text/*+xml` or
`application/*+xml` content type. Documents are limited to 100,000 XML nodes, and
DTDs are rejected.

A custom `--fmi-url` may contain the placeholders `###FMI_SID###` and
`###START_TIME###`, which are replaced with the station ID and the start of the
query window.

## MQTT publishing

```sh
fmi_get_temp --mqtt-enabled --mqtt-host broker.example --mqtt-topic home/outdoor
```

The message is a JSON object such as `{"temperature":2.5}`, published as retained
with QoS 1. The program waits for the broker to acknowledge it.

MQTT uses plaintext and port 1883 by default. For TLS, also select the broker's
TLS port:

```sh
fmi_get_temp --mqtt-enabled --mqtt-host broker.example --mqtt-tls --mqtt-port 8883
```

The broker certificate is validated against the system trust roots, or against
the CA bundle given with `--mqtt-tls-ca`.

- The username must not be empty, but an explicitly empty password is allowed.
  Command-line arguments may be visible to other users of the same machine.
- The topic must not be empty or contain the wildcards `+` and `#`.
- The username, topic and client ID must not contain NUL characters. They and the
  password are limited to 65,535 bytes each.
- Every run uses a clean session.

## CoAP publishing

```sh
fmi_get_temp --coap-enabled --coap-url coap://localhost/store --coap-key temperature
```

This sends a POST request with the payload `temperature 2.5`, with a 5-second
timeout. CoAP and MQTT can be enabled together and then run concurrently.

## Output, errors and logging

On success, stdout has the temperature followed by a newline. All diagnostics go
to stderr.

| Failure | Exit status |
| --- | --- |
| Invalid options, or fetching or parsing FMI data | Nonzero, nothing on stdout |
| MQTT publishing | Nonzero, but the temperature has already been printed |
| CoAP publishing | Zero; the error is only logged |

`--verbose`, `--debug` and `--trace` control application logging. With any of them
set, dependencies log at warning level, and otherwise at error level. `RUST_LOG`
overrides all of this, and an invalid filter is an error:

```sh
RUST_LOG='warn,fmi_get_temp=debug,rumqttc=info' fmi_get_temp --mqtt-enabled
```

Raw FMI response bodies are logged only at trace level.

## Library use

The crate also exports the building blocks of the tool: `OptsCommon` for the
options, `get_temp` for fetching, and `mqtt_send` and `coap_send` for publishing.
See [src/bin/fmi_get_temp.rs](src/bin/fmi_get_temp.rs) for how they fit together.

`mqtt_send` uses exactly the client ID given in its `client_id` argument and
ignores `OptsCommon::mqtt_client_id`; resolving that option is up to the caller.

## Development

```sh
cargo build                     # debug build
cargo build --release           # optimized build
cargo build --profile minsize   # stripped, size-optimized build
cargo test
cargo fmt
cargo clippy --all-targets --all-features
```

Tests use XML fixtures and local mock servers, so they need no network access.

See [AGENTS.md](AGENTS.md) for contributor guidelines and
[CHANGELOG.md](CHANGELOG.md) for the version history.

## License

Licensed under either the [MIT license](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.
