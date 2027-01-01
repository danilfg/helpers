**EN** | [RU](README.ru.md)

# Embedded Linux & Remote Server Management

[← Back to Helpers](../../README.md)

A reference for tiny Linux boards, edge AI experiments and out-of-band management of personal servers.

## 1. Sipeed LicheeRV Nano-W

| Specification | Value |
| --- | --- |
| SoC | SOPHGO SG2002 |
| Main CPU | 1 GHz RISC-V C906 or ARM Cortex-A53 (selectable) |
| Secondary CPU | 700 MHz RISC-V C906 |
| RAM | 256 MB DDR3 |
| NPU | Up to 1 TOPS INT8 (BF16 supported) |
| Network | Dual-band Wi-Fi 6, BLE 5.4 |
| Storage | microSD or SD NAND |
| Interfaces | USB-C OTG, MIPI CSI/DSI, GPIO, UART, SPI, I²C |
| OS | Buildroot Linux, Debian |
| Dimensions | 22.86 × 35.56 mm |
| Indicative price | ~$15 (reported in the source post, not a verified current offer) |

**Resources**

- [Official documentation](https://wiki.sipeed.com/hardware/en/lichee/RV_Nano/1_intro.html)
- [Linux SDK and build system](https://github.com/sipeed/LicheeRV-Nano-Build)
- [SDK examples](https://github.com/sipeed/LicheeRV-Nano-Build/tree/main/demo)

### Purpose

- A low-power embedded Linux computer for IoT, small network services, sensor gateways, and compact computer-vision experiments.

### Practical examples

| Example | Description |
| --- | --- |
| Edge AI | Detect objects locally using a compact, compatible YOLO model with the vendor's TPU/TDL toolchain and a supported camera. |
| IoT gateway | Read sensors via GPIO or I²C and forward measurements to an MQTT broker. |
| Mini web server | Host a lightweight HTTP endpoint for sensor or device status, subject to the installed software. |
| Embedded Linux lab | Experiment with ARM/RISC-V boot images, cross-compilation, SSH and Linux networking. |

### Limitations

- 256 MB RAM makes ordinary Qwen LLMs impractical on this board. NPU throughput alone does not imply support for language models; model conversion, supported operators, memory and runtime compatibility matter. Small YOLO variants are a more realistic starting point. Early hardware revision 70405 is rated for stable operation at 0.5 TOPS per vendor notes.

## 2. Sipeed NanoKVM Full (Cube)

An IP-KVM appliance for controlling a computer remotely at the hardware console level, including before its OS boots.

| Specification | Value |
| --- | --- |
| Platform | LicheeRV Nano |
| Video | HDMI input, up to 1080p |
| Input | USB HID emulation |
| Networking | Ethernet |
| Power control | ATX power/reset via included adapter (Full) |
| Power supply | 5 V USB |
| Indicative price | ~$70 (reported in the source post) |

**Resources**

- [NanoKVM source code](https://github.com/sipeed/NanoKVM)
- [Firmware releases](https://github.com/sipeed/NanoKVM/releases)
- [Official documentation](https://wiki.sipeed.com/hardware/en/kvm/NanoKVM/introduction.html)
- [Quick start](https://wiki.sipeed.com/hardware/en/kvm/NanoKVM/quick_start.html)

### Practical examples

- Recover a home server after a failed Linux upgrade, enter BIOS/UEFI, install an OS using supported virtual media, or reboot a frozen PC through compatible ATX wiring.
- Maintain a lab machine running Proxmox, Docker or CI workloads when SSH is unavailable.

### Basic connection

1. Connect the host HDMI output and USB data port to NanoKVM.
2. Connect NanoKVM to the local network and suitable 5 V power.
3. For the Full version, connect the ATX adapter according to the official wiring guide if power control is required.
4. Open the device's assigned IP address in a browser. Update its firmware and change any default credentials.

**Security** Keep the management interface on a trusted LAN or behind a VPN; do not expose it directly to the public internet. Use only on equipment you own or administer with permission.

## Comparison

| Device | Best for |
| --- | --- |
| LicheeRV Nano-W | Building embedded Linux and edge AI projects |
| NanoKVM Full | Remote hardware-level server management |

Source of discovery: Threads, @eiprovider (screenshots supplied by the user). Prices are anecdotal, not verified market quotes.
