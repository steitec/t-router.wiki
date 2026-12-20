# My WiFi

<img src="images/wifi.png" alt="My WiFi" width="320">

| Field | Meaning |
|---|---|
| Name | name of your network, at first `T-Deck-` and four characters |
| Password | 8 to 63 characters. A random one is made on the first start |
| Switched on | turns your own WiFi off and on |
| Allow WPA3 too | WPA2 and WPA3 instead of WPA2 only. Not tested yet |
| Hide the name | devices have to know the name |
| Router IP | address of t-router in your network; the devices get addresses from the same range |

**Save** restarts the WiFi, so connected devices are gone for a moment.

There is no open network without a password on purpose.

## QR code

<img src="images/qr.png" alt="QR code" width="320">

Scan the code with the phone's camera to connect. Name and password are next to it.

## Good to know

- Up to 8 devices at the same time.
- Your WiFi always uses the channel of the uplink, because the T-Deck has only one radio. Both share its speed.
- Passwords are stored **unencrypted** in the flash of the T-Deck, as in T-Boot.
