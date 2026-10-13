# tesla-ble (darek-margas)

A C++ library for Tesla's vehicle Bluetooth protocol: pairing, sessions, signed commands and vehicle state, for ESP-IDF and ESPHome. It's derived from [yoziru/tesla-ble](https://github.com/yoziru/tesla-ble) v5.2.0, and maintained as the library behind [esphome-tesla-ble-multi](https://github.com/darek-margas/esphome-tesla-ble-multi).

The [README](https://github.com/darek-margas/tesla-ble#readme) covers usage and the full list of changes, and the [release notes](https://github.com/darek-margas/tesla-ble/blob/multicar/.github/fork-release-notes.md) give each release with its roll-back tag. This wiki explains the choices behind them.

## Pages

- **[Differences from upstream](Differences-from-upstream)**: what this library keeps, what it took from upstream, what it leaves out, and why.
- **[Releasing](Releasing)**: version numbers, how a release is made, and what to do when the tests fail.

## Using it

```yaml
esp32:
  framework:
    components:
      - name: tesla-ble
        source: https://github.com/darek-margas/tesla-ble.git
        ref: v2026.10.14
```

Needs ESP-IDF 5.3 or newer (ESPHome 2026.9 uses 5.5). It builds with Mbed TLS 3.6 and 4.x, so ESP-IDF 6 works too. Targets: ESP32, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-C5.

## Versions

- Releases are tagged `vYYYY.M.N`: year, month and a release number that counts up (from `v2026.10.12`).
- Earlier releases were `v5.2.0-dm.1` to `v5.2.0-dm.10`. Those tags stay, so old refs keep building.
- Tags are never moved.
