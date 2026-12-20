# t-router

t-router turns the **LilyGO T-Deck** and **T-Deck Plus** into a small **WiFi router**. It connects to an existing WiFi
(the *uplink*) and opens its own, with NAT in between. Everything is set up on the T-Deck itself, with display,
keyboard, trackball and touch. No PC and no browser needed.

<img src="images/home.png" alt="Start screen" width="320"> <img src="images/vpn.png" alt="VPN page" width="320"> <img src="images/qr.png" alt="QR code for phones" width="320">

## Features

- **Uplink:** scan and choose, hidden networks by hand, WPA/WPA2/WPA3 or open, DHCP or fixed IP. Without any setup it
  uses the WiFi saved in T-Boot.
- **VPN for public WiFi:** free, without an account, on with one click, with a kill switch. Or your own WireGuard file.
- **Own WiFi:** up to 8 devices, random password on the first start, **QR code** for phones.
- **Devices:** who is connected, with address, signal and traffic.
- **Fixed IPs** (10) and **port forwards** (32, TCP and UDP).
- Says why the uplink is gone and reconnects by itself.
- Restarts by itself after a crash or hang.
- **Runs under [T-Boot](https://github.com/steitec/t-boot)**, the dual-boot launcher for the T-Deck.

## Pages

- [[Installation]] – from the T-Boot catalog, SD card or source
- [[First steps|First-Steps]] – start screen, controls, connecting a phone
- [[Uplink]] – choosing the network t-router connects to
- [[VPN]] – free VPN, kill switch, WiFi login pages, own WireGuard file
- [[My WiFi|My-WiFi]] – name, password, QR code, router address
- [[Devices and fixed IPs|Devices-and-Fixed-IPs]]
- [[Port forwards|Port-Forwards]]
- [[Settings]] – DNS, country, reset, back to T-Boot
- [[USB tools|USB-Tools]] – screenshots and remote control over USB
- [[Troubleshooting]]
- [[Development]] – project layout, tests
- [[Changelog]]

The screenshots show example data.

## License

MIT. Source: [github.com/steitec/t-router](https://github.com/steitec/t-router). Inspired by
[esp32_nat_router](https://github.com/martin-ger/esp32_nat_router); parts come from its MIT licensed sister project
[esp32_ethernet_router](https://github.com/martin-ger/esp32_ethernet_router). Details:
[THIRD_PARTY.md](https://github.com/steitec/t-router/blob/main/THIRD_PARTY.md).
