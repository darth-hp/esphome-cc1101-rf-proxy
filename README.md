# ESPHome CC1101 RF Proxy

[![Validate](https://img.shields.io/github/actions/workflow/status/darth-hp/esphome-cc1101-rf-proxy/validate.yml?branch=main&label=Validate)](https://github.com/darth-hp/esphome-cc1101-rf-proxy/actions/workflows/validate.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A thin, device-agnostic **ESPHome `ir_rf_proxy`** package for **ESP32 + CC1101** transceivers. It turns a CC1101 module into a silent, native Home Assistant `radio_frequency` bridge supporting **ASK/OOK**, **2-FSK**, and **on-demand RX sniffing** — with all device protocol logic kept cleanly inside separate Home Assistant integrations.

## Features

* **Silent by default (`IDLE`):** On boot, the CC1101 stays in `IDLE` — no continuous 433 MHz noise floor, no Wi-Fi chatter, and no self-echoes.
* **Three native `radio_frequency` entities (full CC1101 frequency range):**
  * `CC1101 OOK TX` — transmits ASK/OOK frames at the requested frequency.
  * `CC1101 2-FSK 25kHz TX` — transmits 2-FSK frames with configurable deviation (default `25kHz`, ~25.39 kHz in the CC1101 `DEVIATN` register).
  * `CC1101 RX Sniffer` — exposes raw received timings when enabled.
* **On-demand RX (`RX Sniffer (30s)`):** A diagnostic template switch enables ASK/OOK reception only when needed (e.g. for remote key detection) and automatically returns the radio to `IDLE` after 30 s.
* **Overridable substitutions:** Every GPIO pin and RF parameter can be overridden cleanly via ESPHome `substitutions:`.

## Compatible Home Assistant Integrations

This proxy carries no device-specific code. Any integration using Home Assistant's native `radio_frequency` platform can consume it:

* [`darth-hp/ha-hamulight-l2446`](https://github.com/darth-hp/ha-hamulight-l2446) — Hamulight Apex L2446 garden/pergola lighting (2-FSK, dimming, pairing, key detection)
* [`darth-hp/ha-hgpower-fan`](https://github.com/darth-hp/ha-hgpower-fan) — HG Power SX100M / SX150M / SX200M reversible fans (ASK/OOK, 3 speeds, exhaust/intake)

## ESP32 + CC1101 Wiring

> **⚠️ WARNING: Connect CC1101 `VCC` strictly to `3.3 V`. Connecting it to `5 V` will permanently damage the CC1101 module.**

| CC1101 Pin | Function | Default ESP32 GPIO | Substitution |
| :--- | :--- | :--- | :--- |
| `VCC` | 3.3 V supply | `3V3` | — |
| `GND` | Ground | `GND` | — |
| `SCK` | SPI Clock | `GPIO18` | `clk_pin` |
| `MISO` | SPI MISO | `GPIO19` | `miso_pin` |
| `MOSI` | SPI MOSI | `GPIO23` | `mosi_pin` |
| `CSN` | SPI Chip Select | `GPIO5` | `cs_pin` |
| `GDO0` | TX data (`remote_transmitter`) | `GPIO27` | `tx_pin` |
| `GDO2` | RX data (`remote_receiver`) | `GPIO26` | `rx_pin` |

## Usage

### Option A — Include as a remote ESPHome package (recommended)

Add the package directly to your ESPHome device YAML:

```yaml
esphome:
  name: cc1101-rf-proxy
  friendly_name: "CC1101 RF Proxy"

esp32:
  board: esp32dev
  framework:
    type: esp-idf
    advanced:
      sram1_as_iram: true
      flash_chip: generic

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Optional overrides
substitutions:
  freq_rx: 433.945MHz
  freq_2fsk: 25kHz

packages:
  cc1101_rf_proxy: github://darth-hp/esphome-cc1101-rf-proxy/packages/cc1101-rf-proxy.yaml@main
```

### Option B — Copy the example YAML

Start from [`examples/cc1101-rf-proxy.yaml`](examples/cc1101-rf-proxy.yaml) and make sure your ESPHome `secrets.yaml` defines `api_encryption_key`, `ota_password`, `wifi_ssid`, `wifi_password`, and `ap_password`.

## Crystal Offset Calibration

Inexpensive CC1101 boards frequently have a crystal offset of ±15–25 kHz (especially noticeable with 2-FSK receivers).

* **TX frequency** is passed dynamically per call by each Home Assistant integration, so you can compensate TX crystal offset directly in that integration's **Configure** dialog without reflashing.
* **RX frequency** (used by `RX Sniffer (30s)`) can be adjusted via the `freq_rx` substitution (default `433.945MHz` targets the upper edge of a 433.920 MHz 2-FSK signal).

## License

Licensed under the [Apache License 2.0](LICENSE).
