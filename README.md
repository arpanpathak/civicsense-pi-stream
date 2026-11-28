<div align="center">

# CivicSense Pi Stream

**Pure-Rust CSI camera capture and low-latency HTTP MJPEG / UDP streaming daemon for Raspberry Pi.**

[![Release](https://img.shields.io/github/v/release/arpanpathak/civicsense-pi-stream?style=for-the-badge&logo=github&logoColor=white&color=2f7f86)](https://github.com/arpanpathak/civicsense-pi-stream/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-3da639?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.70+-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Target-Pi%20Zero%202%20W-a22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![Docker Multi-Arch](https://img.shields.io/badge/Build-Docker%20Multi--Arch-2496ed?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)
[![CivicSense](https://img.shields.io/badge/Ecosystem-CivicSense-14508c?style=for-the-badge&logo=github&logoColor=white)](https://github.com/arpanpathak/driving-civicsense-vision-model)

</div>

---

## Overview

**CivicSense Pi Stream** is the edge capture tier of the [CivicSense](https://github.com/arpanpathak/driving-civicsense-vision-model) distributed vision stack. It turns a 512 MB **Raspberry Pi Zero 2 W** paired with an **Arducam IMX335** CSI camera into a self-contained, privacy-first dashcam streaming server with zero Python, zero OpenCV, and zero cloud dependency.

Frames are captured via `rpicam-vid` (libcamera) over `stdout`, stored in a single lock-synchronized latest-frame buffer, and fanned out over **HTTP `multipart/x-mixed-replace`** (for browser inspection and inference clients) and **raw UDP datagrams** (for low-latency broadcast to mobile clients over a local hotspot).

### Design Rationale

- **Minimal memory footprint:** Runs in ~50 MB resident memory on ARMv7, leaving the remaining ~450 MB available on a Pi Zero 2 W.
- **Zero interpreter overhead:** Compiles to self-contained static-friendly native binaries with sub-second startup and deterministic thread safety.
- **Delegated ISP & encoding:** Consuming `rpicam-vid --codec mjpeg --output -` leverages upstream libcamera sensor initialization and hardware ISP tuning without reimplementing camera drivers.
- **Latest-frame semantics:** Keeping a single newest complete JPEG rather than per-client frame queues ensures slow viewers drop stale frames instead of accumulating unbounded latency.

---

## Role in the CivicSense Pipeline

| Repository | Pipeline Stage | Responsibility |
| :--- | :--- | :--- |
| **[civicsense-pi-stream](https://github.com/arpanpathak/civicsense-pi-stream)** *(this repo)* | **Produce** | CSI capture and live HTTP MJPEG / UDP frame distribution |
| **[civicsense-stream-client](https://github.com/arpanpathak/civicsense-stream-client)** | **Perceive** | Pure-Rust YOLOv8n inference (Candle) consuming the MJPEG stream |
| **[driving-civicsense-vision-model](https://github.com/arpanpathak/driving-civicsense-vision-model)** | **Reason** | Deep SORT tracking, kinematic decision engine, and prioritized alerts |

<p align="center">
  <img src="assets/full-pipeline.svg" alt="CivicSense end-to-end edge pipeline: Pi Stream produces frames, Stream Client runs inference, and CivicSense reasons on-device" width="940"/>
</p>

---

## Architecture & Binaries

The crate ships one shared library (`src/*.rs`) and three thin binaries targeting distinct transport profiles:

| Binary | Transport | Port | Use Case |
| :--- | :--- | :--- | :--- |
| `pi_stream_http` | HTTP `multipart/x-mixed-replace` | `8000` | Browser preview (`<img>` tag, no JS) and HTTP inference clients |
| `pi_stream_udp` | Fragmented UDP datagrams (`PIST` header) | `9000` | Broadcast or unicast feed to mobile companion apps |
| `pi_stream` | HTTP + UDP concurrently | `8000` / `9000` | Default all-in-one deployment for standalone in-vehicle hotspot mode |

<p align="center">
  <img src="assets/camera-pipeline.svg" alt="Camera capture pipeline: Arducam IMX335 -> CSI-2 -> libcamera -> rpicam-vid -> MJPEG stdout" width="920"/>
</p>

<p align="center">
  <img src="assets/stream-pipeline.svg" alt="Internal streaming pipeline: rpicam-vid -> camera.rs -> SharedFrame -> HTTP and UDP fan-out" width="880"/>
</p>

### Reference Performance (Raspberry Pi Zero 2 W)

- **Sensor:** Arducam 5 MP IMX335 (2624×1944 raw sensor downscaled to 640×480 MJPEG by default)
- **Throughput:** ~15 FPS at 640×480, ~50 MB RAM, 40–60% CPU
- **Supported Targets:** `armv7-unknown-linux-gnueabihf` (32-bit Pi OS), `aarch64-unknown-linux-gnu` (64-bit Pi OS), and `x86_64-unknown-linux-gnu`

---

## Quick Start

Cross-compile reproducible binaries for all targets with Docker and install the `systemd` unit on the Pi:

```bash
make build                 # outputs ./bin/<target-triple>/pi_stream*
sudo ./scripts/install.sh  # installs binaries to /usr/local/bin + systemd service
sudo systemctl start pi_stream
```

Verify the HTTP stream at `http://<pi-ip>:8000` or listen for UDP broadcasts on port `9000`.

---

## Hardware & Headless Setup

### Bill of Materials

| Component | Notes |
| :--- | :--- |
| **Raspberry Pi Zero 2 W** (or Pi 3/4/5) | Reference 512 MB ARMv7/ARM64 node |
| **Arducam 5 MP IMX335 CSI module** | Low-light 1/2.8" sensor with M12 lens and 15–22 pin CSI ribbon |
| **5 V / 2.5 A power supply** | Prevents brownouts during camera ISP spikes |
| **microSD card (≥ 8 GB, A2)** | Raspberry Pi OS Lite (32-bit or 64-bit) |

### 1. SSH Keypair & OS Flashing

Generate an Ed25519 SSH keypair on your workstation before flashing:

```bash
ssh-keygen -t ed25519 -a 100 -C "civicsense-pi"
cat ~/.ssh/id_ed25519.pub
```

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to flash **Raspberry Pi OS Lite**, pre-configuring hostname (`civicsense`), public-key-only SSH authentication with your `id_ed25519.pub`, Wi-Fi credentials, and regulatory country code. After first boot, connect over SSH:

```bash
ssh pi@civicsense
```

### 2. Arducam IMX335 libcamera Configuration

Install Arducam's `libcamera` and `rpicam-apps` packages on the Pi:

```bash
wget -O install_pivariety_pkgs.sh \
  https://github.com/ArduCAM/Arducam-Pivariety-V4L2-Driver/releases/download/install_script/install_pivariety_pkgs.sh
chmod +x install_pivariety_pkgs.sh
./install_pivariety_pkgs.sh -p libcamera_dev
./install_pivariety_pkgs.sh -p libcamera_apps
```

Enable the IMX335 device-tree overlay in `/boot/firmware/config.txt` (or `/boot/config.txt` on older images):

```ini
camera_auto_detect=0
dtoverlay=imx335
```

Reboot and confirm camera enumeration:

```bash
sudo reboot
rpicam-hello --list-cameras
# Expected: 0 : imx335 [2624x1944 12-bit RGGB] ...
```

---

## Building

### Native Build on the Pi

```bash
git clone https://github.com/arpanpathak/civicsense-pi-stream.git ~/pi_stream
cd ~/pi_stream
cargo build --release
./target/release/pi_stream   # HTTP :8000 + UDP :9000
```

### Multi-Arch Docker Cross-Compilation (Recommended)

The Dockerfile builds inside Debian Bookworm so linked `glibc` versions match Raspberry Pi OS cleanly across architectures:

```bash
make build                                          # builds armv7, aarch64, and x86_64 into ./bin/
make build TARGETS="aarch64-unknown-linux-gnu"      # single target
make build-legacy                                   # fallback without docker buildx
```

---

## UDP Wire Protocol

`pi_stream_udp` and `pi_stream` transmit JPEG frames as self-describing UDP datagrams with a 16-byte little-endian header. Frames exceeding the IPv4 UDP payload limit (`65,507 - 16` bytes) are automatically fragmented across consecutive datagrams sharing the same `sequence` counter.

| Offset | Size (bytes) | Field | Description |
| :--- | :--- | :--- | :--- |
| `0` | 4 | `magic` | ASCII `"PIST"` (`0x50 0x49 0x53 0x54`) |
| `4` | 4 | `sequence` | Monotonic frame counter (`u32`, wrapping) |
| `8` | 2 | `fragment` | 0-based fragment index within frame (`u16`) |
| `10` | 2 | `total` | Total fragments for this frame (`1` = unfragmented) |
| `12` | 4 | `length` | JPEG payload byte count in this datagram (`u32`) |
| `16` | `length` | `payload` | Raw JPEG bytes |

- **Broadcast mode (default, `PI_STREAM_UDP_BROADCAST=1`):** Sends frames to `255.255.255.255:<port>` so clients on the Pi's hotspot subnet receive video without IP discovery.
- **Unicast discovery:** Clients send the 4-byte ASCII packet `PING`; the daemon replies `PONG` and registers the sender when broadcast mode is disabled.

---

## In-Vehicle Wi-Fi Hotspot & `systemd` Deployment

Two hotspot setup scripts cover both Raspberry Pi OS network stacks (default SSID `CivicSense`, override via `PI_STREAM_SSID` / `PI_STREAM_PASSWORD`):

```bash
# Raspberry Pi OS Bookworm+ (NetworkManager)
sudo ./scripts/hotspot-nmcli.sh

# Legacy hostapd + dnsmasq setups
sudo ./scripts/hotspot-hostapd.sh

# Install binaries and enable autostart on boot
sudo ./scripts/install.sh
sudo systemctl status pi_stream
journalctl -u pi_stream -f
```

---

## Configuration Reference

All runtime parameters are configured via environment variables (compatible with shell invocation, Docker, and `systemd` unit files):

| Variable | Default | Scope | Description |
| :--- | :--- | :--- | :--- |
| `PI_STREAM_CAMERA_BIN` | `rpicam-vid` | All | Capture binary path |
| `PI_STREAM_WIDTH` | `640` | All | Output frame width (px) |
| `PI_STREAM_HEIGHT` | `480` | All | Output frame height (px) |
| `PI_STREAM_FRAMERATE` | `15` | All | Capture framerate (fps) |
| `PI_STREAM_HTTP_PORT` | `8000` | HTTP / All-in-one | HTTP MJPEG listen port |
| `PI_STREAM_UDP_PORT` | `9000` | UDP / All-in-one | UDP target port |
| `PI_STREAM_UDP_BROADCAST` | `1` | UDP / All-in-one | Enable `255.255.255.255` broadcast |
| `PI_STREAM_UDP_FPS` | `15` | UDP / All-in-one | UDP transmit rate cap |
| `PI_STREAM_UDP_TARGETS` | *(none)* | UDP / All-in-one | Comma-separated extra unicast `ip[:port]` targets |

Example override without recompiling:

```bash
PI_STREAM_WIDTH=800 PI_STREAM_HEIGHT=600 PI_STREAM_FRAMERATE=24 ./target/release/pi_stream
```

---

## Project Layout

```text
civicsense-pi-stream/
├── src/
│   ├── lib.rs                 # Shared library root
│   ├── config.rs              # Environment-variable configuration
│   ├── frame.rs               # Latest-frame buffer and JPEG boundary demuxer
│   ├── camera.rs              # rpicam-vid subprocess supervisor
│   ├── http.rs                # HTTP multipart/x-mixed-replace server
│   ├── udp.rs                 # UDP PIST fragmenter, broadcaster, and PING handler
│   └── bin/
│       ├── pi_stream.rs       # All-in-one HTTP + UDP daemon
│       ├── pi_stream_http.rs  # HTTP-only server
│       └── pi_stream_udp.rs   # UDP-only streamer
├── scripts/                   # Hotspot (nmcli/hostapd) and systemd installers
├── deploy/pi_stream.service   # Production systemd unit
├── Dockerfile                 # Multi-arch Debian Bookworm cross-compiler
└── Makefile
```

---

## Troubleshooting

| Symptom | Cause & Resolution |
| :--- | :--- |
| `rpicam-hello: command not found` | Install `rpicam-apps` or rerun Arducam's Pivariety installer script. |
| Camera missing from `--list-cameras` | Verify CSI ribbon orientation and `dtoverlay=imx335` in `config.txt`. |
| `SEGFAULT` on Raspberry Pi | `glibc` version mismatch; build via `make build` (Docker Debian Bookworm) rather than host cross-linking. |
| Periodic Wi-Fi drops during streaming | Disable kernel Wi-Fi power management at boot (`iw dev wlan0 set power_save off`). |
| No UDP packets on phone client | Confirm `PI_STREAM_UDP_BROADCAST=1` and verify both devices share the Pi's hotspot subnet. |

---

## Credits & License

- [Arducam](https://www.arducam.com/) for IMX335 libcamera drivers.
- [bachp](https://github.com/bachp) for the original C `raspivid-mjpeg-server` HTTP streaming approach.

Licensed under the **MIT License** ([`LICENSE`](LICENSE)).
