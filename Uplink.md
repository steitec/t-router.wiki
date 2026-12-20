# Uplink

The uplink is the existing WiFi that t-router uses to reach the internet.

## Choose a network

<img src="images/uplink.png" alt="List of networks" width="320">

The list shows the strongest networks first; the color of the signal tells how good it is. *open* means without
password. *not supported* are networks that want a user name (WPA2-Enterprise) or use WEP.

- **Search** – scan again
- **By hand** – for hidden networks
- **T-Boot WiFi** – use the network saved in T-Boot again

The T-Deck has a 2.4 GHz radio. 5 GHz networks are not visible.

## Enter by hand

<img src="images/hand.png" alt="Uplink by hand" width="320">

An empty password means an open network. Switch on *Fixed IP address* only if the network has no DHCP server, then fill in
address, netmask and gateway.

## Messages

| Message | Meaning |
|---|---|
| wrong password? | the network refused the login |
| network not found | not in range, switched off or 5 GHz only |
| connected, but no IP address | the network's DHCP server does not answer |
| connection lost | t-router tries again by itself, with growing pauses |

## Same addresses on both sides

If the uplink uses the same addresses as your own WiFi, devices could not reach the internet. t-router notices this and
offers to move its own network. Fixed IPs and port forwards move along, and the devices reconnect.
