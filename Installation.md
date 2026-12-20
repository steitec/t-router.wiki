# Installation

t-router runs in a slot of [T-Boot](https://github.com/steitec/t-boot). There is no ready-made image yet, so it has to
be built first.

## 1. Build

You need [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/v5.5.4/esp32s3/get-started/) 5.5.4 in
`~/esp/esp-idf-v5.5.4`, or `IDF_PATH` pointing to it.

```bash
git clone https://github.com/steitec/t-router
cd t-router
scripts/build.sh        # writes build/t-router.bin
```

## 2. Install into a slot

**Over USB.** This overwrites the firmware in that slot:

```bash
scripts/flash_slot.sh 1      # or 2
```

The script checks first that the T-Deck has T-Boot's partition table and writes only the slot.

**From the SD card.** Copy `build/t-router.bin` to the card, then in T-Boot: **SD** → file → slot. See T-Boot's page
[Installing firmware](https://github.com/steitec/t-boot/wiki/Installing-Firmware).

## 3. Start

Start t-router from the T-Boot dashboard and go on with [[First steps|First-Steps]].

Tested in slot 1 of a T-Deck Plus with T-Boot 0.3.0. Slot 2 has not been tested yet.

## Without T-Boot

`idf.py flash` installs t-router **standalone** with its own partition table. This replaces T-Boot **and its slots**.
Not tested yet.
