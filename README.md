# pi-monitor

Turn a **Raspberry Pi 5** (connected to an HDMI display) into a hardware-accelerated, low-latency **second monitor** for a **Linux Hyprland** workstation — without a physical HDMI dummy plug or a direct video cable to your laptop.

### Why & Connection Options

Don't have the right HDMI / USB-C / DisplayPort cable or dongle to plug an extra monitor into your laptop (or want a cleaner desk without extra video cables)? As long as the monitor is plugged into your Raspberry Pi, you can stream a virtual Hyprland display to it over the network:

- **Direct Ethernet Cable (Recommended):** Connect the laptop and Raspberry Pi directly with a standard Ethernet cable (`1 Gbps`, `~0.2 ms` RTT). Delivers near-native **1080p @ 60 FPS at 60+ Mbps HEVC**.
- **Home/Office Network (Router Ethernet or 5 GHz Wi-Fi):** Works over your existing LAN or Wi-Fi (`PI_MONITOR_BITRATE=20000`–`40000` recommended over Wi-Fi depending on signal quality).
- **Mesh VPN (Tailscale / WireGuard):** Works even across networks by pointing `PI_MONITOR_HOST` to the host's VPN IP and lowering `PI_MONITOR_BITRATE` (e.g. `10000`–`20000`).

`pi-monitor` orchestrates:
1. **Hyprland Headless Output** (`HEADLESS-1`) created/destroyed on demand on the Host.
2. **Sunshine** (`wlr` / `zwlr_screencopy_manager_v1` + hardware encoding such as NVENC/VAAPI) streaming only the virtual display.
3. **Moonlight Qt** on the Raspberry Pi 5 decoding HEVC in hardware (`rpi-hevc-dec` V4L2Request + `drm_prime` zero-copy) in fullscreen.

Over a direct 1 Gbps Ethernet link (`~0.2 ms` RTT), this delivers **1080p @ 60 FPS at 60+ Mbps HEVC** with near-native responsiveness.

---

## Architecture

```text
+----------------------------------+         1 Gbps Ethernet         +----------------------------------+
| Linux Host (Hyprland + Sunshine) | ==============================> | Raspberry Pi 5 (Moonlight Qt)    |
|                                  |   HEVC 1080p60 (60 Mbps UDP)    |                                  |
|  - HEADLESS-1 virtual monitor    |                                 |  - rpi-hevc-dec (V4L2Request)    |
|  - capture = wlr (output_name)   | <============================== |  - drm_prime -> EGL/GLES         |
|  - systemd user service          |     SSH control (pi-monitor)    |  - HDMI-A-1 -> Physical Monitor  |
+----------------------------------+                                 +----------------------------------+
```

---

## Prerequisites

### Host (Linux + Hyprland)
- **Hyprland** (`hyprctl` available)
- **Sunshine** installed and paired with the Raspberry Pi (`systemd --user` service, e.g. `app-dev.lizardbyte.app.Sunshine.service`)
- Passwordless SSH access from the Pi to the Host (e.g. `ssh laptop`)

### Raspberry Pi 5
- **Moonlight Qt** (`moonlight-qt`, e.g. from Cloudsmith Debian `arm64` repo) already paired with the Host
- Active X11/desktop session (`DISPLAY=:0`) for `moonlight-qt` fullscreen output
- Passwordless SSH access from the Host to the Pi (e.g. `ssh pi`) if you want to trigger `pi-monitor` from the Host

---

## Installation

### 1. On the Raspberry Pi 5
```bash
git clone https://github.com/zynordev/pi-monitor.git
cd pi-monitor
./install.sh --pi
```
This installs the `pi-monitor` CLI and sets up persistent systemd services:
- `/etc/systemd/system/labwc-desktop.service`: Runs the lightweight `labwc` Wayland compositor on boot.
- `~/.config/systemd/user/pi-monitor-moonlight.service`: Auto-reconnecting Moonlight client (`Restart=always`) that attaches as soon as the Host comes online.

Edit `~/.config/pi-monitor/config.env` to match your Host IP, SSH alias, and desired resolution/position.

### 2. On the Host (Hyprland)
```bash
git clone https://github.com/zynordev/pi-monitor.git
cd pi-monitor
./install.sh --host
```
Configure Sunshine (`~/.config/sunshine/sunshine.conf`):
```ini
capture = wlr
output_name = HEADLESS-1
origin_web_ui_allowed = lan
min_log_level = info
```
*(See [`config/sunshine.conf.example`](config/sunshine.conf.example).)*

To automatically initialize `HEADLESS-1` on Hyprland startup, add to your Hyprland execs:
```bash
hyprctl monitors all | grep -q 'Monitor HEADLESS-1' || hyprctl output create headless HEADLESS-1
```

### 3. Firewall (Optional, UFW on Host)
Restrict Sunshine ports to your Raspberry Pi's IP:
```bash
./scripts/setup-ufw.sh 192.168.10.2 eno1
```

---

## Usage

Run from **either** the Host or the Raspberry Pi:

```bash
# Enable second monitor on the right (default)
pi-monitor on

# Enable second monitor on the left
pi-monitor on left

# Disable second monitor (stops Moonlight & removes HEADLESS-1)
pi-monitor off

# Toggle on/off
pi-monitor toggle

# Check status
pi-monitor status

# Audio control & Echo prevention
pi-monitor audio off             # Disable audio streaming (zero-echo, audio stays on laptop)
pi-monitor audio on              # Enable audio streaming to dedicated virtual sink
pi-monitor audio status          # Check Pi audio volume & mute state

# Pi monitor volume control
pi-monitor volume 50             # Set Pi HDMI speaker volume to 50%
pi-monitor volume mute           # Mute Pi HDMI speaker
pi-monitor volume unmute         # Unmute Pi HDMI speaker

# Override bitrate on the fly (kbps)
PI_MONITOR_BITRATE=80000 pi-monitor on
```

---

## Configuration

All settings live in `~/.config/pi-monitor/config.env` (see [`config/config.env.example`](config/config.env.example)):

| Variable | Default | Description |
|---|---|---|
| `PI_MONITOR_HOST` | `192.168.10.1` | Host IP for Moonlight streaming |
| `PI_MONITOR_SSH_HOST` | `laptop` | SSH alias from Pi to Host |
| `PI_MONITOR_PI_SSH_HOST` | `pi` | SSH alias from Host to Pi |
| `PI_MONITOR_OUTPUT` | `HEADLESS-1` | Hyprland virtual output name |
| `PI_MONITOR_WIDTH` / `HEIGHT` / `FPS` | `1920` / `1080` / `60` | Virtual monitor mode |
| `PI_MONITOR_POS_RIGHT` / `POS_LEFT` | `1920x0` / `-1920x0` | Hyprland monitor position |
| `PI_MONITOR_BITRATE` | `60000` | Moonlight bitrate in kbps |
| `PI_MONITOR_CODEC` | `HEVC` | Video codec (`HEVC`, `H264`, `AV1`) |
| `PI_MONITOR_AUDIO_ON_HOST` | `1` | Keep audio playback on the Host (`--audio-on-host`) |

---

## License

MIT — see [LICENSE](LICENSE).
