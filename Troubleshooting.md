# Troubleshooting

**The display is black.** Click the trackball first: t-router switches the display off after T-Boot's sleep time and only
a click wakes it. If that does not help, press reset.

**The T-Deck restarts when a PC is connected.** Programs that open the USB port can restart the T-Deck.

**My WiFi network is not in the list.** The T-Deck only knows 2.4 GHz. Use **By hand** for hidden networks.

**"wrong password?" although it is right.** A weak signal can look the same. Move closer and try again.

**Connected, but no internet.** Look at the start screen. The uplink needs an address in green. If the VPN line is amber, the kill
switch blocks the internet until the VPN is connected, see [[VPN]].

**"WiFi login needed".** The network wants a login on a web page: **VPN** → **WiFi login**.

**The VPN is unreachable.** The network may block it. t-router tries several ports and keeps trying. Your devices stay blocked until
you switch the VPN or the kill switch off.

**My devices show another country or address.** That is the VPN.

**`warp=off` although t-router says "VPN on".** The phone is in another network, often mobile data. Check its WiFi settings.

**The device did not get its fixed IP.** Disconnect and reconnect its WiFi.

**A port forward does not answer.** Test from a device in the uplink's network, not from your own WiFi. Check that the
service runs on the inner port.

**It is slow.** Both networks share one radio. Put the T-Deck where the uplink is strong.

**It restarted by itself.** t-router restarts after a crash or hang. **More** → **About** shows the reason; please add that
line to an [issue](https://github.com/steitec/t-router/issues).

**Not supported:** networks with user name and password (WPA2-Enterprise), 5 GHz, IPv6.
