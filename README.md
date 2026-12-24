# hwtop

Terminal monitor for small Linux home servers: RAM, CPU (per core, P/E cores, temperatures), GPU (compute + video engines, GPU memory), NPU, network download/upload, and a per-program table grouped by Docker container / systemd service.

Single Python file, no dependencies beyond the Python 3 standard library.

![hwtop screenshot](screenshot.png)

## Features

- RAM + swap, CPU total and per-core load with mini graphs, per-core temperatures
- GPU load split into compute and video (Intel `xe`), GPU memory per program
- Intel NPU load, frequency and memory (`intel_vpu`)
- Network download / upload speed of physical interfaces (Docker, veth and VPN interfaces excluded), auto-scaled graphs
- Temperatures: board, NVMe, LAN, Wi-Fi, SATA/USB disks (via `smartctl`, sleeping disks are not woken up)
- Program table grouped by Docker container, systemd service or process name; columns for RAM, CPU, GPU compute, GPU video, GPU memory, NPU and a status (`running` / `hard on system` / `not responding`)
- Graphs use a green → yellow → red gradient (256 colours, falls back to 8); everything else uses the terminal's own colours
- Panels for hardware that is not present are hidden
- Adapts to the window size: below 100 columns the side-by-side panels stack vertically and less important table columns are hidden; on short windows NPU, network and core panels are dropped first (minimum 40×12)
- Follows terminal resizes even when running through `sudo`

UI text is in Estonian.

## Hardware support

| Part | Supported |
|---|---|
| RAM, CPU, program table | any Linux |
| CPU temperatures | Intel `coretemp`, AMD `k10temp` / `zenpower` |
| P/E core labels | Intel hybrid CPUs (others shown as `C`) |
| GPU | Intel `xe` (compute + video), Intel `i915`, AMD `amdgpu` |
| GPU per program | drivers with DRM fdinfo stats (`xe`, `i915`, `amdgpu`) |
| NPU | Intel NPU (`intel_vpu`) |
| Network | any Linux (physical interfaces) |
| Not supported | NVIDIA, macOS, Windows |

## Install

```sh
mkdir -p ~/.local/bin
curl -o ~/.local/bin/hwtop https://raw.githubusercontent.com/SCIEN-00/hwtop/main/hwtop   # or copy the file
chmod +x ~/.local/bin/hwtop
```

Per-program GPU/NPU usage and disk temperatures need root. If passwordless `sudo` is available, hwtop re-executes itself with `sudo -n`; use `--no-sudo` to skip that. Disk temperatures need `smartmontools`.

## Usage

```
hwtop            # interactive
hwtop --once     # one text snapshot
hwtop --no-sudo  # run without root
```

| Key | Action |
|---|---|
| `q` / Esc | quit |
| `+` / `-` | faster / slower refresh |
| `r` `c` `g` `v` `n` | sort by RAM, CPU, GPU compute, GPU video, NPU |
| ↑ ↓ `j` `k` PgUp PgDn Space Home End, mouse wheel | scroll the program list |

With mouse wheel enabled, hold Shift to select text in the terminal.

## License

MIT
