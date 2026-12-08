# esp32-door-presence

An ESP32-based Bluetooth Low Energy (BLE) presence receiver for Home Assistant.
Place it at your front door and it detects a registered Apple Watch or phone
approaching, so Home Assistant can run presence-based automations — for example,
unlocking a smart door lock only when you have just arrived home.

Built and tested with an **ESP32-WROOM-32U DevKitC (Type-C)** board with an
external 2.4 GHz antenna, [ESPHome](https://esphome.io) and the
[Bermuda BLE Trilateration](https://github.com/agittins/bermuda) integration.

## Why

Phone GPS location in the Home Assistant app can be slow or unreliable indoors,
and a door lock must never open by accident. This project combines two signals
before unlocking:

1. A presence transition (away → home), and
2. A close BLE signal from your watch at the entrance receiver.

Only when both are true does the example automation unlock the door, and it
re-locks automatically if the door is not opened within a minute.

## Hardware

| Item | Notes |
| --- | --- |
| ESP32-WROOM-32U DevKitC (Type-C) | External antenna required — the 32U has no internal antenna |
| 2.4 GHz IPEX/U.FL antenna | Included in most "1Set" listings |
| USB power adapter (5 V) | Stays plugged in at the entrance |
| USB-C **data** cable | Needed once, for the first flash |
| Case | Any plastic case; the antenna should stay outside the case |

## Quick start

1. Install the [ESPHome Device Builder](https://esphome.io) add-on in Home Assistant.
2. Copy `esphome/entrance-ble-receiver.yaml` into ESPHome, set your Wi-Fi
   credentials in Home Assistant's secrets, and flash the board over USB.
3. Unplug the board and power it at your entrance. It joins your Wi-Fi and
   connects to Home Assistant as a Bluetooth proxy.
4. Install Bermuda from the Home Assistant Marketplace and register your
   watch/phone as a private BLE device (you will need its IRK — see
   [docs/install.md](docs/install.md)).
5. Import the example automation from `examples/door-unlock-automation.yaml`
   and adjust the entity IDs to your home.

Full step-by-step instructions: [docs/install.md](docs/install.md)

## Safety notes

- The example automation requires an away → home transition first, so a watch
  that never left home cannot trigger an unlock on its own.
- Keep the unlock distance threshold conservative (about 3 m) and test it
  from outside your door before relying on it.
- An auto re-lock timer is included in the example automation.

## License

MIT
