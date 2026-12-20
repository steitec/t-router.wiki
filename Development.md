# Development

t-router is written in C and C++ with ESP-IDF 5.5.4 and LVGL 9.2.

```bash
scripts/build.sh             # build/t-router.bin
scripts/build.sh --test      # build-test/: with a simulated WiFi device
scripts/check_rules.sh       # rules that protect T-Boot and the other slot
cmake -S test/host -B build-host && cmake --build build-host && ctest --test-dir build-host
```

| Folder | Content |
|---|---|
| `main/` | start |
| `components/router_core/` | uplink, own WiFi, NAT, DNS forwarding |
| `components/router_logic/` | logic without hardware (host tests) |
| `components/router_tables/` | fixed IPs, port forwards |
| `components/dhcpserver/` | DHCP server with fixed IPs |
| `components/vpn/` | VPN: states, tunnel, registration, login pages |
| `components/esp_wireguard/` | WireGuard for lwIP |
| `components/settings/` | everything stored in NVS |
| `components/crash_log/` | reason of the last crash |
| `components/tdeck_hw/` | display, keyboard, trackball, touch, sleep |
| `components/ui/` | screens |
| `test/` | host tests, simulated WiFi device |

## Simulated device

The test build contains a device that joins the own WiFi without radio. Its frames take the same way as those of a real
one, through DHCP server, DNS and NAT. Commands over USB: `vc dhcp`, `vc dns NAME`, `vc ping IP`,
`vc forward tcp 8080 80` and more, see `test/virtual_client/include/virtual_client.h`.

## Sharing the flash with T-Boot

T-Boot and both slots share one NVS partition. t-router only writes to the namespace of its slot, never erases the
partition and writes no other partition. `scripts/check_rules.sh` checks this.

Design documents (German): [docs/design](https://github.com/steitec/t-router/tree/main/docs/design).
