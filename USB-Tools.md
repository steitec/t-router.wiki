# USB tools

t-router can be watched and operated over USB, for tests and screenshots. Needs Python 3 with `pyserial`.

```bash
scripts/trouter_serial.py shot out.png       # save the screen as a picture
scripts/trouter_serial.py cmd status         # state of uplink, WiFi and memory
```

| Command | Effect |
|---|---|
| `status` | state, addresses, traffic, free memory, last crash |
| `show home` | opens a screen: `home uplink hand wifi qr devices ports more fixed about` |
| `tb up`, `tb down`, `click` | trackball |
| `key TEXT` | types; `\n` is Enter, `\b` deletes |
| `reconnect` | connects the uplink again |
| `clearcrash` | forgets the last crash |

Opening the port can restart the T-Deck.

Screenshots may show your network names, addresses and the WiFi password. Check them before you share them.
