# Installation

t-router runs in a slot of [T-Boot](https://github.com/steitec/t-boot). Installing overwrites the firmware in the slot
you choose; T-Boot and the other slot stay as they are.

## 1. Install

**From the online catalog (recommended).** In T-Boot open the catalog → **Tools** → *t-router (WiFi Router)* and choose a
slot. T-Boot needs a WiFi connection for this. See T-Boot's page
[Online catalog](https://github.com/steitec/t-boot/wiki/Online-Catalog).

**From the SD card.** Copy `t-router-vX.Y.Z-app.bin` from a [release](https://github.com/steitec/t-router/releases) to the
card, then in T-Boot: **SD** → file → slot.

## 2. Start

Start t-router from the T-Boot dashboard and go on with [[First steps|First-Steps]].

Tested in slot 1 of a T-Deck Plus with T-Boot 0.3.0. Slot 2 has not been tested yet.

## Build it yourself

You need [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/v5.5.4/esp32s3/get-started/) 5.5.4 in
`~/esp/esp-idf-v5.5.4`, or `IDF_PATH` pointing to it.

```bash
git clone https://github.com/steitec/t-router
cd t-router
scripts/build.sh             # writes build/t-router.bin
scripts/flash_slot.sh 1      # or 2: writes it into the slot over USB
```

The script checks first that the T-Deck has T-Boot's partition table and writes only the slot.

## Without T-Boot

`idf.py flash` installs t-router **standalone** with its own partition table. This replaces T-Boot **and its slots**.
Not tested yet.
