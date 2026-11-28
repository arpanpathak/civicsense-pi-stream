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

<table width="100%">
  <thead>
    <tr>
      <th width="34%" align="left">Repository</th>
      <th width="16%" align="center">Stage</th>
      <th width="50%" align="left">Responsibility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/arpanpathak/civicsense-pi-stream">civicsense-pi-stream</a></strong><br/><sub>This repository</sub></td>
      <td align="center"><img src="https://img.shields.io/badge/Produce-1D4ED8?style=flat-square" alt="Produce"/></td>
      <td>CSI capture and live HTTP MJPEG / UDP frame distribution</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/arpanpathak/civicsense-stream-client">civicsense-stream-client</a></strong><br/><sub>Candle inference consumer</sub></td>
      <td align="center"><img src="https://img.shields.io/badge/Perceive-0F766E?style=flat-square" alt="Perceive"/></td>
      <td>Pure-Rust YOLOv8n inference (Candle) consuming the MJPEG stream</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/arpanpathak/driving-civicsense-vision-model">driving-civicsense-vision-model</a></strong><br/><sub>Core safety engine</sub></td>
      <td align="center"><img src="https://img.shields.io/badge/Reason-6D28D9?style=flat-square" alt="Reason"/></td>
      <td>Deep SORT tracking, kinematic decision engine, and prioritized alerts</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="assets/full-pipeline.svg" alt="CivicSense end-to-end edge pipeline: Pi Stream produces frames, Stream Client runs inference, and CivicSense reasons on-device" width="940"/>
</p>

---

## Architecture & Binaries

The crate ships one shared library (`src/*.rs`) and three thin binaries targeting distinct transport profiles:

<table width="100%">
  <thead>
    <tr>
      <th width="20%" align="left">Binary</th>
      <th width="28%" align="left">Transport</th>
      <th width="14%" align="center">Port</th>
      <th width="38%" align="left">Use Case</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>pi_stream_http</code></td>
      <td>HTTP <code>multipart/x-mixed-replace</code></td>
      <td align="center"><img src="https://img.shields.io/badge/8000-1D4ED8?style=flat-square" alt="8000"/></td>
      <td>Browser preview (<code>&lt;img&gt;</code> tag, no JS) and HTTP inference clients</td>
    </tr>
    <tr>
      <td><code>pi_stream_udp</code></td>
      <td>Fragmented UDP (<code>PIST</code> header)</td>
      <td align="center"><img src="https://img.shields.io/badge/9000-0E7490?style=flat-square" alt="9000"/></td>
      <td>Broadcast or unicast feed to mobile companion apps</td>
    </tr>
    <tr>
      <td><code>pi_stream</code></td>
      <td>HTTP + UDP concurrently</td>
      <td align="center"><img src="https://img.shields.io/badge/8000_+_9000-047857?style=flat-square" alt="8000 + 9000"/></td>
      <td>Default all-in-one deployment for standalone in-vehicle hotspot mode</td>
    </tr>
  </tbody>
</table>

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

<table width="100%">
  <thead>
    <tr>
      <th width="36%" align="left">Component</th>
      <th width="64%" align="left">Specification &amp; Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>Raspberry Pi Zero 2 W</strong><br/><sub>or Pi 3 / 4 / 5</sub></td><td>Reference 512 MB ARMv7 / ARM64 edge node</td></tr>
    <tr><td><strong>Arducam 5 MP IMX335 CSI</strong><br/><sub>1/2.8&quot; low-light sensor</sub></td><td>M12 lens with 15–22 pin CSI ribbon cable</td></tr>
    <tr><td><strong>5 V / 2.5 A Power Supply</strong><br/><sub>Regulated USB</sub></td><td>Prevents brownouts during camera ISP current spikes</td></tr>
    <tr><td><strong>microSD Card (&ge; 8 GB, A2)</strong><br/><sub>OS storage</sub></td><td>Raspberry Pi OS Lite (32-bit or 64-bit)</td></tr>
  </tbody>
</table>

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

<table width="100%">
  <thead>
    <tr>
      <th width="12%" align="center">Offset</th>
      <th width="14%" align="center">Size (B)</th>
      <th width="18%" align="left">Field</th>
      <th width="56%" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="center"><code>0</code></td><td align="center"><code>4</code></td><td><code>magic</code></td><td>ASCII <code>&quot;PIST&quot;</code> (<code>0x50 0x49 0x53 0x54</code>)</td></tr>
    <tr><td align="center"><code>4</code></td><td align="center"><code>4</code></td><td><code>sequence</code></td><td>Monotonic frame counter (<code>u32</code>, wrapping)</td></tr>
    <tr><td align="center"><code>8</code></td><td align="center"><code>2</code></td><td><code>fragment</code></td><td>0-based fragment index within frame (<code>u16</code>)</td></tr>
    <tr><td align="center"><code>10</code></td><td align="center"><code>2</code></td><td><code>total</code></td><td>Total fragments for this frame (<code>1</code> = unfragmented)</td></tr>
    <tr><td align="center"><code>12</code></td><td align="center"><code>4</code></td><td><code>length</code></td><td>JPEG payload byte count in this datagram (<code>u32</code>)</td></tr>
    <tr><td align="center"><code>16</code></td><td align="center"><code>length</code></td><td><code>payload</code></td><td>Raw JPEG bytes</td></tr>
  </tbody>
</table>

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

<table width="100%">
  <thead>
    <tr>
      <th width="30%" align="left">Environment Variable</th>
      <th width="16%" align="center">Default</th>
      <th width="18%" align="center">Scope</th>
      <th width="36%" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>PI_STREAM_CAMERA_BIN</code></td><td align="center"><code>rpicam-vid</code></td><td align="center"><img src="https://img.shields.io/badge/All-475569?style=flat-square" alt="All"/></td><td>Capture binary path</td></tr>
    <tr><td><code>PI_STREAM_WIDTH</code></td><td align="center"><code>640</code></td><td align="center"><img src="https://img.shields.io/badge/All-475569?style=flat-square" alt="All"/></td><td>Output frame width (px)</td></tr>
    <tr><td><code>PI_STREAM_HEIGHT</code></td><td align="center"><code>480</code></td><td align="center"><img src="https://img.shields.io/badge/All-475569?style=flat-square" alt="All"/></td><td>Output frame height (px)</td></tr>
    <tr><td><code>PI_STREAM_FRAMERATE</code></td><td align="center"><code>15</code></td><td align="center"><img src="https://img.shields.io/badge/All-475569?style=flat-square" alt="All"/></td><td>Capture framerate (fps)</td></tr>
    <tr><td><code>PI_STREAM_HTTP_PORT</code></td><td align="center"><code>8000</code></td><td align="center"><img src="https://img.shields.io/badge/HTTP-1D4ED8?style=flat-square" alt="HTTP"/></td><td>HTTP MJPEG listen port</td></tr>
    <tr><td><code>PI_STREAM_UDP_PORT</code></td><td align="center"><code>9000</code></td><td align="center"><img src="https://img.shields.io/badge/UDP-0E7490?style=flat-square" alt="UDP"/></td><td>UDP target port</td></tr>
    <tr><td><code>PI_STREAM_UDP_BROADCAST</code></td><td align="center"><code>1</code></td><td align="center"><img src="https://img.shields.io/badge/UDP-0E7490?style=flat-square" alt="UDP"/></td><td>Enable <code>255.255.255.255</code> broadcast</td></tr>
    <tr><td><code>PI_STREAM_UDP_FPS</code></td><td align="center"><code>15</code></td><td align="center"><img src="https://img.shields.io/badge/UDP-0E7490?style=flat-square" alt="UDP"/></td><td>UDP transmit rate cap</td></tr>
    <tr><td><code>PI_STREAM_UDP_TARGETS</code></td><td align="center"><em>(none)</em></td><td align="center"><img src="https://img.shields.io/badge/UDP-0E7490?style=flat-square" alt="UDP"/></td><td>Comma-separated extra unicast <code>ip[:port]</code> targets</td></tr>
  </tbody>
</table>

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

<table width="100%">
  <thead>
    <tr>
      <th width="36%" align="left">Symptom</th>
      <th width="64%" align="left">Cause &amp; Resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>rpicam-hello: command not found</code></td><td>Install <code>rpicam-apps</code> or rerun Arducam's Pivariety installer script.</td></tr>
    <tr><td><strong>Camera missing from <code>--list-cameras</code></strong></td><td>Verify CSI ribbon orientation and <code>dtoverlay=imx335</code> in <code>config.txt</code>.</td></tr>
    <tr><td><strong><code>SEGFAULT</code> on Raspberry Pi</strong></td><td><code>glibc</code> version mismatch; build via <code>make build</code> (Docker Debian Bookworm) rather than host cross-linking.</td></tr>
    <tr><td><strong>Periodic Wi-Fi drops</strong></td><td>Disable kernel Wi-Fi power management at boot (<code>iw dev wlan0 set power_save off</code>).</td></tr>
    <tr><td><strong>No UDP packets on phone</strong></td><td>Confirm <code>PI_STREAM_UDP_BROADCAST=1</code> and verify both devices share the Pi's hotspot subnet.</td></tr>
  </tbody>
</table>

---

## Credits & License

- [Arducam](https://www.arducam.com/) for IMX335 libcamera drivers.
- [bachp](https://github.com/bachp) for the original C `raspivid-mjpeg-server` HTTP streaming approach.

Licensed under the **MIT License** ([`LICENSE`](LICENSE)).
