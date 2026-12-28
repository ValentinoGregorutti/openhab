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
| OpenHAB | 5.2.0, MQTT binding 5.2.0 |
 
Other units and versions may work, but have not been tested.
 
## 2. Parts and tools
 
For **each** unit:
 
- ESP32-C3 SuperMini
- 4-channel BSS138 bidirectional level shifter (5 V / 3.3 V)
- Carrier PCB (see `esphome/hardware/`)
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
git clone <URL-of-this-repository>
cd <repository-folder>/esphome
 
python3 -m venv .venv
source .venv/bin/activate
 
pip install esphome==2026.11.0
esphome version
 
# lock the version
echo "esphome==2026.11.0" > requirements.txt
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
 
Create `esphome/secrets.yaml` (**never commit it**):
 
```yaml
wifi_ssid: "your-2.4GHz-network"
wifi_password: "..."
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
# cdz-sala-pt and cdz-corridoio-pt reuse their ota_ password for the access point
```
 
Make sure the key names match the `!secret` entries in your YAML files.
 
The essential blocks look like this (excerpt, not a complete file):
 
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
  broker: <BROKER_IP>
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
 
The KiCad project and a printable PNG of the carrier board are in `esphome/hardware/`.
 
1. Solder the header pins to the carrier PCB.
2. Solder the ESP32-C3 and the level shifter, checking their orientation against the PCB drawing.
3. Prepare the 4-wire cable.
4. Inspect every joint. A single cold joint on the cable is enough to stop all communication.
 
Electrical connections:
 
| From | To |
|---|---|
| Cable +5V | jumper, then ESP `5V` and shifter `HV` |
| Cable GND | shifter `GND` (HV side) |
| Shifter `GND` (LV side) | ESP `G` |
| ESP `3V3` | shifter `LV` |
| Unit TX | `HV1` → `LV1` → ESP `GPIO4` (RX) |
| Unit RX | `HV2` → `LV2` → ESP `GPIO3` (TX) |
 
`HV3`, `HV4`, `LV3` and `LV4` are not connected. TX and RX are named **from the unit's point of view**.
 
Before powering anything, use the multimeter in continuity mode to check each connection, and verify there is no short between +5 V, 3V3 and GND.
 
The jumper disconnects the unit's +5 V: **remove it before plugging in USB**.
 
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
  -t 'clima/cdz-sala-1p/climate/condizionatore/mode/command' -m cool
```
 
## 9. OpenHAB
 
1. Install the **MQTT binding** (Settings → Add-on Store → Bindings).
2. Add an **MQTT Broker** Thing: host `127.0.0.1`, port `1883`, user `openhabian`.
3. Add one **Generic MQTT Thing** per unit, with that broker as bridge.
4. Add the channels below (prefix `clima/cdz-sala-1p/`).
5. Link the channels to the Items in `items/`, then add the widgets from `widgets/` and your pages from `pages/`.
 
| Function | State topic | Command topic | Values |
|---|---|---|---|
| Mode | `climate/condizionatore/mode/state` | `climate/condizionatore/mode/command` | `off`, `auto`, `cool`, `heat`, `dry`, `fan_only` |
| Target temperature | `climate/condizionatore/target_temperature/state` | `climate/condizionatore/target_temperature/command` | 16 to 30 |
| Current temperature | `climate/condizionatore/current_temperature/state` | (read only) | °C |
| Fan speed | `climate/condizionatore/fan_mode/state` | `climate/condizionatore/fan_mode/command` | `0 - Auto`, `1` to `5` |
| Plasma | `switch/plasma/state` | `switch/plasma/command` | `on` / `off` |
| X-Fan | `switch/xfan/state` | `switch/xfan/command` | `on` / `off` |
 
Swing, Display, Quiet, Turbo and Power follow the same pattern under `select/<name>/` and `switch/<name>/`. The exact `<name>` comes from your YAML: list the live topics with `mosquitto_sub` as shown above.
 
A value can be `nan` before the unit reports it: handle it in your transformation or rule.
 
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
 
