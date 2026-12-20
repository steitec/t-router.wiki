# VPN

In a hotel or cafe, the operator of the WiFi can see which addresses your devices visit. With the VPN they see only encrypted
data to one server.

<img src="images/vpn-offer.png" alt="Offer of the free VPN" width="320"> <img src="images/vpn.png" alt="VPN page" width="320">

## Switch it on

Start screen → **VPN** → switch on → *Accept and switch on*. t-router registers itself at Cloudflare WARP, openly as `t-router`
and with nothing but a new key. No account, no e-mail. Before you accept
[Cloudflare's terms](https://www.cloudflare.com/application/terms/), nothing is sent to Cloudflare. From then on the VPN starts by
itself.

**Check it:** open <https://www.cloudflare.com/cdn-cgi/trace> on a connected device. It must say `warp=on`.

> **Turn off automatic network switching on your phone.** Otherwise it may change to mobile data or another WiFi unnoticed and go
> online without the VPN.

## States

| Start screen | Meaning |
|---|---|
| green: VPN on, protected | everything goes through the VPN |
| amber: …, internet blocked | the VPN is not connected, your devices have no internet |
| amber: WiFi login needed | see below |
| red: UNPROTECTED | devices use the WiFi without VPN |
| blue: trusted network | you switched the VPN off for this network |

## Kill switch

*Block internet without VPN* is on from the beginning. Until the VPN is connected, devices get no internet and no DNS answers, also
right after the start and while changing the network. t-router and the other devices in your WiFi stay reachable.

## WiFi with a login page

<img src="images/vpn-login.png" alt="Login page" width="320">

Many hotels want a login on a web page first. t-router recognizes this and shows **WiFi login**:

1. Choose **WiFi login** → **Log in now**. Your devices now use the WiFi **without VPN**, for at most 10 minutes.
2. Open `http://neverssl.com` on your phone, or scan the code. The login page appears.
3. After the login t-router closes the internet again by itself and starts the VPN.

It never opens by itself.

## Own WireGuard file

Instead of the free VPN you can use your own, for example from a VPN provider, a FRITZ!Box or your own server:

1. Copy the `.conf` file to the SD card (FAT32), into the main folder or into `/wireguard`.
2. **VPN** → **Own WireGuard file** → choose it.

The file needs an IPv4 address, one `[Peer]` and `AllowedIPs = 0.0.0.0/0`. Afterwards t-router does not need it any more; delete it
from the card if others can get at it.

## Trusted networks

*Trust … (no VPN)* switches the VPN off for the current network, for example at home. Only networks with a password can be trusted,
because anyone can imitate an open one. t-router remembers four.

## More privacy

In foreign networks t-router uses its own MAC address for each network and sends no device name. In trusted networks and in T-Boot's
WiFi it uses its real address.

## What the VPN does not do

- It does **not make you anonymous**. Logins, cookies and the browser still tell websites who you are. Cloudflare sees your address
  and which servers you use.
- Cloudflare offers WARP for its own app. This way in is not official and may stop working at any time. t-router is not made or
  endorsed by Cloudflare.
- It costs speed: 5.4 Mbit/s in a speed test with a phone.
- Keys are stored unencrypted in the flash, like the WiFi passwords. **Delete registration** removes them here and at Cloudflare.
- Port forwards are reachable only from the uplink's own network while the VPN is on.
