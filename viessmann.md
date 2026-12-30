# Viessmann / Gree split units: local control with ESP32-C3, ESPHome and OpenHAB

Step-by-step guide to replacing the original Wi-Fi module (`2ADAP-CS532AE`) of a Viessmann Vitoclima split unit with an ESP32-C3, controlled through a local MQTT broker.

> ⚠️ **Read first**
> - The unit runs on mains voltage. **Switch off its breaker** before opening it, and if you are not qualified, ask someone who is.
> - This modification may void your warranty. Proceed at your own risk.
> - **Never connect the USB cable while the board is also powered by the unit's +5 V.**

## Contents

1. [Tested setup](#1-tested-setup)
2. [Parts and tools](#2-parts-and-tools)
3. [Install Python and ESPHome](#3-install-python-and-esphome)
4. [Set up the MQTT broker](#4-set-up-the-mqtt-broker)
5. [Configure the firmware](#5-configure-the-firmware)
6. [First flash on the bench](#6-first-flash-on-the-bench)
7. [Solder the board and the cable](#7-solder-the-board-and-the-cable)
8. [Install in the unit](#8-install-in-the-unit)
9. [OpenHAB](#9-openhab)
10. [Troubleshooting](#10-troubleshooting)
11. [Credits and license](#11-credits-and-license)

```text
Split unit <-- UART 5 V --> BSS138 level shifter <-- 3.3 V --> ESP32-C3 <-- Wi-Fi / MQTT over TLS --> Mosquitto <--> OpenHAB
```

## 1. Tested setup

| Item | Version / model |
|---|---|
| Split units | 2 × Vitoclima 232-S, 1 × Vitoclima 300-S |
| Board | ESP32-C3 SuperMini |
| ESPHome | 2026.11.0 (framework ESP-IDF) |
| PC | Ubuntu 26.04, Python 3.14.4 |
| Broker | Mosquitto 2.0.21 on openHABian |
| OpenHAB | 5.2.5 and 5.3.0 |

Other units and versions may work, but have not been tested.

## 2. Parts and tools

For **each** unit:

- ESP32-C3 SuperMini
- 4-channel BSS138 bidirectional level shifter (5 V / 3.3 V)
- Carrier PCB, about 42 × 25 mm (see `esphome/hardware/`)
- 2.54 mm male header pins and one jumper
- 4-wire cable matching the connector of the original module
- USB-C **data** cable

Tools: soldering iron, solder, multimeter, wire cutter/stripper, screwdrivers.

## 3. Install Python and ESPHome

On Ubuntu:

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip git openssl
python3 --version        # tested with 3.14.4
```

Get the repository, then install ESPHome in an isolated virtual environment with a **fixed version**:

```bash
git clone https://github.com/ValentinoGregorutti/openhab.git
cd openhab/esphome

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt   # esphome==2026.11.0
esphome version

# optional: record every dependency
pip freeze > requirements.lock     # every dependency, pinned
```

To rebuild the same environment later: `pip install -r requirements.lock`.

Do not upgrade ESPHome without checking that the `sinclair_ac` component still compiles: ESPHome releases can remove functions it uses.

Allow your user to access the serial port, then log out and back in:

```bash
sudo usermod -aG dialout $USER
```

## 4. Set up the MQTT broker

The ESP boards connect on port **8883 with TLS**. OpenHAB, on the same machine, uses port **1883 on localhost only**. Run these commands on the broker host. Replace `<BROKER_IP>` and `<BROKER_HOSTNAME>`; the broker needs a fixed IP.

```bash
sudo apt install mosquitto mosquitto-clients openssl
```

### 4.1 Certificates

```bash
mkdir ~/mqtt-ca && cd ~/mqtt-ca

# private certificate authority
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=Home MQTT CA"

# broker certificate
openssl req -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr -subj "/CN=<BROKER_HOSTNAME>"
printf "subjectAltName=IP:<BROKER_IP>,DNS:<BROKER_HOSTNAME>\nextendedKeyUsage=serverAuth\n" > san.ext
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 3650 -extfile san.ext -out server.crt

sudo mkdir -p /etc/mosquitto/certs
sudo cp ca.crt server.crt server.key /etc/mosquitto/certs/
sudo chown mosquitto: /etc/mosquitto/certs/server.key
sudo chmod 600 /etc/mosquitto/certs/server.key
```

Keep `ca.key` private, back it up, and **never commit it**.

### 4.2 Users and permissions

```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd openhabian
sudo mosquitto_passwd /etc/mosquitto/passwd viessmann
sudo chown mosquitto: /etc/mosquitto/passwd
```

`/etc/mosquitto/acl`:

```text
user openhabian
topic readwrite #

user viessmann
topic readwrite clima/#
```

`/etc/mosquitto/conf.d/10-auth.conf`:

```text
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl
```

`/etc/mosquitto/conf.d/20-listeners.conf`:

```text
listener 1883 127.0.0.1

listener 8883
cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
```

```bash
sudo systemctl restart mosquitto
systemctl status mosquitto
```

Test from another computer that has a copy of `ca.crt`:

```bash
mosquitto_sub -h <BROKER_IP> -p 8883 --cafile ca.crt -u viessmann -P '<PASSWORD>' -t 'clima/#' -v
```

## 5. Configure the firmware

The `esphome/` folder holds one YAML file per unit and a patched copy of the component in `components/sinclair_ac/`.

Copy `secrets.yaml.example` to `secrets.yaml` and fill it in (**never commit it**):

```yaml
wifi_ssid: "your-2.4GHz-network"
wifi_password: "..."
mqtt_broker: "<BROKER_IP>"
mqtt_user: "viessmann"
mqtt_password: "..."
mqtt_ca: |
  -----BEGIN CERTIFICATE-----
  ...content of ca.crt...
  -----END CERTIFICATE-----
# one set per device
ota_sala_1p: "..."
ota_sala_pt: "..."
ota_corridoio_pt: "..."
ap_sala_1p: "..."          # fallback access point password, 8 to 63 characters
ap_sala_pt: "..."
ap_corridoio_pt: "..."
```

Make sure the key names match the `!secret` entries in your YAML files.

For a complete file see `cdz-sala-pt.yaml`. Your broker address goes in `secrets.yaml`. The essential blocks are (excerpt):

```yaml
esp32:
  board: esp32-c3-devkitm-1
  variant: esp32c3
  framework:
    type: esp-idf

logger:
  level: DEBUG              # on the native USB, not on the UART pins

uart:
  tx_pin: GPIO3
  rx_pin: GPIO4
  baud_rate: 4800
  parity: EVEN              # 8E1

mqtt:
  broker: !secret mqtt_broker
  port: 8883
  username: !secret mqtt_user
  password: !secret mqtt_password
  certificate_authority: !secret mqtt_ca
  topic_prefix: clima/cdz-sala-1p
  discovery: false
  discover_ip: false

external_components:
  - source:
      type: local
      path: components
    components: [sinclair_ac]
```

Notes:

- There is no ESPHome native API: only MQTT, plus OTA with a password.
- Entity names become part of the MQTT topics. Keep them identical on all boards and avoid accented characters.
- Avoid GPIO20/21 (bootloader log), GPIO18/19 (USB) and GPIO2/8/9 (strapping pins) for the UART. The blue on-board LED is on GPIO8.

### Changes to the `sinclair_ac` component

Compared with the original:

- custom fan modes moved to the climate entity (needed by ESPHome 2026.11);
- a short pause before each transmission, without which the unit ignored most commands;
- fan speed as `0 - Auto` and `1` to `5`, with separate Quiet, Turbo and Power entities.

See `components/sinclair_ac/PATCH-NOTES.md`.

## 6. First flash on the bench

Flash each board over USB **before** connecting it to anything.

```bash
esphome config  cdz-sala-1p.yaml      # validate
esphome compile cdz-sala-1p.yaml      # the first build takes a while
esphome upload  cdz-sala-1p.yaml --device /dev/ttyACM0
esphome logs    cdz-sala-1p.yaml --device /dev/ttyACM0
```

If the upload does not start, hold **BOOT**, press **RESET**, release BOOT and retry.

Check that the board joins Wi-Fi and publishes under `clima/cdz-sala-1p/`. Later updates go over the air:

```bash
esphome compile cdz-sala-1p.yaml
esphome upload  cdz-sala-1p.yaml --device <ESP_IP>
```

`upload` does **not** compile: always run `compile` first.

## 7. Solder the board and the cable

The single-sided carrier board is in `esphome/hardware/esp32_condizionatori.xcf` (GIMP format).

**Printing:** the image is mirrored, ready for toner transfer. Scale it so that the board outline measures about **42 × 25 mm**; printing the file at its stored 300 dpi gives a much larger board (726 dpi gives the right size). Check on paper that the pins of both modules (2.54 mm pitch) line up before etching.

| Part | Board label |
|---|---|
| ESP32-C3 SuperMini, USB-C on the marked side | `U1` |
| Level shifter, `LV` and `HV` rows as marked | `U2` |
| 4-pin cable connector: `GND`, `+5V`, `TX`, `RX` | `J1` |
| +5 V jumper | `JP1` |

1. Etch and drill the board, including the four mounting holes.
2. Solder the header pins and the jumper pins.
3. Solder the ESP32-C3 and the level shifter, matching `LV`, `HV` and `USB-C` on the board.
4. Prepare the 4-wire cable. Order the wires by the `J1` labels, not by the order on the original module's plug.
5. Inspect every joint. A single cold joint on the cable is enough to stop all communication.

Electrical connections made by the board:

| From | To |
|---|---|
| `J1 +5V` | `JP1`, then ESP `5V` and shifter `HV` |
| `J1 GND` | shifter `GND` (both sides) and ESP `G` |
| ESP `3V3` | shifter `LV` |
| `J1 TX` (from the unit) | `HV2` → `LV2` → ESP `GPIO4` (RX) |
| `J1 RX` (to the unit) | `HV1` → `LV1` → ESP `GPIO3` (TX) |

`HV3`, `HV4`, `LV3` and `LV4` are not used. TX and RX are named **from the unit's point of view**.

Before powering anything, use the multimeter in continuity mode to check each connection, and verify there is no short between +5 V, 3V3 and GND.

Removing the `JP1` jumper disconnects the unit's +5 V: **remove it before plugging in USB**, and fit it for normal use.

## 8. Install in the unit

1. Switch off the breaker.
2. Open the indoor unit and locate the original Wi-Fi module and its cable.
3. Unplug the module and keep it, so you can restore the original setup.
4. Identify the wires with a multimeter. On the tested cable **red = +5 V** and **brown = GND**; the other two are data. Colours may differ on your unit.
5. Connect the new board, with USB **unplugged**. Secure it so that no contact can touch metal or other electronics.
6. Close the unit and restore power. About 4.95 V was measured on the +5 V line.
7. Follow the messages:

```bash
mosquitto_sub -h <BROKER_IP> -p 8883 --cafile ca.crt -u viessmann -P '<PASSWORD>' -t 'clima/cdz-sala-1p/#' -v
```

Fan mode, current temperature and the selects appear only after the first report from the unit.

Turn the unit on and test one command at a time:

```bash
mosquitto_pub -h <BROKER_IP> -p 8883 --cafile ca.crt -u viessmann -P '<PASSWORD>' \
  -t 'clima/cdz-sala-1p/climate/air_conditioner/mode/command' -m cool
```

## 9. OpenHAB

Tested on OpenHAB 5.2.5 and 5.3.0.

1. Install the **MQTT binding** (Settings → Add-on Store → Bindings).
2. Add an **MQTT Broker** Thing: host `127.0.0.1`, port `1883`, user `openhabian`.
3. Add one **Generic MQTT Thing** per unit, with that broker as bridge.
4. Add the channels below, with prefix `clima/<device>/` (for example `clima/cdz-sala-pt/`).
5. Create the Items and link them to the channels (see [Items and widgets](#items-and-widgets)).

For each row, the state topic is the name plus `/state` and the command topic is the name plus `/command`.

| Function | Topic | Values |
|---|---|---|
| Power | `switch/power` | `ON` / `OFF` |
| Mode | `climate/air_conditioner/mode` | `off`, `auto`, `cool`, `heat`, `dry`, `fan_only` |
| Target temperature | `climate/air_conditioner/target_temperature` | 16 to 30 |
| Current temperature | `climate/air_conditioner/current_temperature` | state only, °C |
| Fan speed | `climate/air_conditioner/fan_mode` | `0 - Auto`, `1` to `5` |
| Quiet | `select/quiet` | `off`, `auto`, `quiet` |
| Turbo | `switch/turbo` | `ON` / `OFF` |
| Vertical swing | `select/vertical_swing` | `00 - OFF`, `01 - Swing - Full`, and others up to `11 - Constant - Up` |
| Horizontal swing | `select/horizontal_swing` | `0 - OFF`, `1 - Swing - Full`, and others up to `6 - Constant - Right` |
| Display | `select/display` | `0 - OFF`, `1 - Auto`, `2 - Set temperature`, `3 - Actual temperature`, `4 - Outside temperature` |
| Plasma | `switch/plasma` | `ON` / `OFF` |
| X-Fan | `switch/xfan` | `ON` / `OFF` |
| Sleep | `switch/sleep` | `ON` / `OFF` |
| Energy saving | `switch/energy_saving` | `ON` / `OFF` |

A value can be `nan` before the unit reports it: handle it in your transformation or rule. The full option lists are in `components/sinclair_ac/climate.py`.

### Items and widgets

The files in `widgets/` use openHAB's YAML configuration format: copy them to `$OPENHAB_CONF/yaml/` (on openHABian, `/etc/openhab/yaml/`). Widgets loaded this way are read-only in the Main UI, and should not share an ID with a widget you already created there. `gree_ac_widget` is the main card and uses the other five.

Set its `item` parameter to the unit's Group Item. The group name must contain `AC` followed by a number (for example `groupItemAC1_Room`), and the other Items must use the same prefix:

| Item | Type | Function |
|---|---|---|
| `AC1_Power` | Switch | Power |
| `AC1_Mode` | String | Mode |
| `AC1_Temperature` | Number:Temperature | Target temperature |
| `AC1_CurrentTemperature` | Number:Temperature | Current temperature |
| `AC1_WindSpeed` | String | Fan speed |
| `AC1_Quiet` | String | Quiet |
| `AC1_Turbo` | Switch | Turbo |
| `AC1_SwingUpDown` | String | Vertical swing |
| `AC1_SwingLeftRight` | String | Horizontal swing |
| `AC1_Display` | String | Unit display |
| `AC1_Plasma` | Switch | Plasma |
| `AC1_XFan` | Switch | X-Fan |

The two swing Items need command options (the values listed in `climate.py`), otherwise their selection menu is empty.

Note: these widgets are English translations of the ones I use and have not been tested in this form. You may need to adjust them.

## 10. Troubleshooting

| Symptom | Check |
|---|---|
| No serial port | Use a data USB cable; check the `dialout` group |
| TLS connection fails | The IP or hostname must be in the certificate; `mqtt_ca` must match the CA |
| No data from the unit | Solder joints, GND, 4800 baud **EVEN**; power off and try swapping TX and RX |
| Command has no effect | The unit must be on: in standby it accepts very little. A command equal to the current state is dropped |
| Publishing works, nothing happens | The topic must end in `/command` |
| Warning "unknown fan mode" | Seen after powering the unit on; harmless, falls back to Auto |
| OTA reports OK but nothing changes | Run `compile` before `upload`; check the uptime |
| Unstable Wi-Fi | Check the signal at the unit; 2.4 GHz only |

## 11. Credits and license

- [piotrva/esphome_gree_ac](https://github.com/piotrva/esphome_gree_ac): the `sinclair_ac` component (GPL-3.0)
- [bekmansurov/gree-hvac-protocol](https://github.com/bekmansurov/gree-hvac-protocol): protocol notes
- [Home Assistant community thread](https://community.home-assistant.io/t/open-source-gree-wifi-module-replacement/896581) on replacing the Gree Wi-Fi module

The patched component remains under GPL-3.0. Everything else follows the license in [README.md](README.md).

This project is not affiliated with or endorsed by Viessmann or Gree.
