# Port forwards

A port forward makes a device behind t-router reachable from the uplink's network, for example a web server on a
Raspberry Pi.

<img src="images/ports.png" alt="Port forwards" width="320"> <img src="images/forward.png" alt="New port forward" width="320">

## Add

1. **Ports** → **New** and choose the device. Or **Devices** → device → **Forward a port**.
2. Choose TCP or UDP with the first button.
3. **Outer port:** the port on t-router. **Inner port:** the port on the device.

With outer port 8080 and inner port 80, the device's web server is reachable at `http://<uplink address>:8080`. The
uplink address is on the start screen.

A forward needs a fixed IP. If the device has none, t-router creates it along with the forward and says so.

## Remove

Choose the forward in the list and confirm.

## Good to know

- With the [[VPN]] on, forwards are reachable only from the uplink's own network.
- 32 forwards, TCP and UDP count separately.
- If the uplink gives t-router a new address, the forwards keep working at the new one.
- To be reachable **from the internet**, the router in front of t-router needs a forward as well.
