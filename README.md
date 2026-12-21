OpenCatFlap
=====

Work in progress...

Being fed up with SurePets cat flap requiring cloud connection to properly work, I decided to design my own flap.
The 3D model is intended to fit into the SurePet adapter already installed.

I want my flap to have at least these features:
1. Easily managable via an API and/or WebUI/MQTT
2. Powered by battery OR power plug!
3. Easy install via AP/Wifi
4. Motion detection on both sides of the flap to check on where a cat is and where it moves to
5. Light barrier that detects into which direction the flap got opened
6. Sensor in both sides of the "tunnel" to check into which direction the cat moved (not on v4, see [tunnel_tof_plan.md](plans/tunnel_tof_plan.md))
7. Independent control of mechanic in and out control. (My cats outsmart SureFlap by letting each other out/in)
8. Two RFID sensors to detect cats on each side and possibly both!
9. Modular design to easily remove the cover, the electronics and the mechanical parts without having to unscrew screws from the outside.

In addition to that the software should be capable of everything SureFlap is capable of, plus:
1. Set pets as "outdoor only"
2. Quickly and more easily set specific per-cat permissions
3. Manually "unlock once" option for each direction

Current state:
------
**Hardware:**

**Board version: v4_untuned.** The schematic in `cad/opencatflap` has calculated antenna values that aren't matched to real coils yet, and the PCB layout doesn't include them. Don't order it. [V4_TUNING.md](plans/V4_TUNING.md) lists what to measure and change to get to v4. The last built board is v3 (commit b72d1a2).

It is bases on an ESP32 (Arduino Nano ESP32 for development) with various sensors and two servos to lock/unlock.
The 3D model is ready to be tested and a printed version is already in use to debug the code. Slight adjustments to the
antenna design will be done in future.

Used vital parts:
- 2x PIR (motion detection): Senba SB312 (earlier boards: Panasonic AMN33111)
- 2x light barrier for flap detection: TCST 1103
- 2x RFID reader: EM4095
- 2x Servo: DSM44

**Software:**

The software runs a main process that handles global configs and aggregates events reported by the two state machines.
RFID tags are read through the two EM4095. The light barriers for the flap are on the board, but the firmware doesn't use them yet. The tunnel light barriers on boards up to v3 aren't used either and are removed from v4.

## State machines
The locking and unlocking logic is split up into two independent state machines, one for each direction of travel.
One state machine handles the PIR, RFID and Servo on one side of the cat flap.

This way the flap can idependently unlock for ougoing or incoing cats without acidentally opening the other direction aswell, allowing false passages.

Roughly speaking there are 3 states: Idle (only PIR active to wait for motion), Reading (RFID enabled when motion is detected) and unlocked (when a correct RFID is read).

## Wifi

If no Wifi is configured, the flap acts as an AP opening an open "OpenCatFlap" wifi. One can either use this wifi for full control via api, or send credentials to connect to an existing wifi.

## MQTT

MQTT can be configured to connect to an existing MQTT server. The flap will then send events to topics `opencatflap/<flapname>/<type>`.
Configuration via MQTT is planned.

## Webserver

Current means to configure the flap is via http. There is a webserver running on :80 that takes requests to configure wifi, mqtt, lock allowance and cats, aswell as getting some status information.


How to configure (for now):
Wifi: `curl -H "Content-Type: application/json" http://192.168.4.1/api -d '{"command": "wifiConfig", "ssid": "Bockenburg", "passphrase": "", "ntpServer": "ip preffered, hostname possible"}'`
MQTT: `curl -H "Content-Type: application/json" 'http://10.5.0.60/api' -d'{"command": "mqttConfig", "server": "mosquitto.ahome", "port": 8011, "ssl": true, "logActivity": true}'`
MQTT Certificates: 
```
curl -H "Content-Type: text/plain" 'http://10.5.0.60/api/certs?name=key' --data-binary @/home/alex/trash/opencatflap.key
curl -H "Content-Type: text/plain" 'http://10.5.0.60/api/certs?name=cert' --data-binary @/home/alex/trash/opencatflap.crt
curl -H "Content-Type: text/plain" 'http://10.5.0.60/api/certs?name=ca' --data-binary @/home/alex/trash/ca.crt
```

## Getting started with a new Arduino Nano ESP32

A new board ships with Arduino's stock partition table, which has no `spiffs` partition. DFU uploads only replace the app, so the first flash has to be done with esptool. Otherwise the webserver fails with `File system is not mounted`.

1. In `platformio.ini`, make sure `upload_protocol = esptool` is active in `[env:arduino_nano_esp32]`.
2. Optional: put `wifi_configuration.json`, `mqtt_configuration.json` and the MQTT certificates into `data/` to have them preinstalled. They are ignored by git and can also be set later via the API.
3. Close any serial monitor and enter bootloader mode: connect B1 to GND, press reset, then remove the connection. The board now shows up as `303a:1001` in `lsusb`.
4. Flash the bootloader, partition table and firmware:
   ```
   pio run -e arduino_nano_esp32 -t upload
   ```
5. Flash the filesystem. If the board left bootloader mode, repeat step 3 first. This replaces everything on the filesystem with the contents of `data/`.
   ```
   pio run -e arduino_nano_esp32 -t uploadfs
   ```
6. Press reset and wait about 20 seconds for the flap to boot.
7. Without a Wifi config, connect to the open "OpenCatFlap" wifi and open http://192.168.4.1. Configure Wifi and MQTT as described above.

The partition table only has to be flashed once per board. Afterwards, firmware updates can use DFU (comment out `upload_protocol = esptool`) or the `arduino_nano_esp32_ota` environment. Filesystem uploads always need esptool.

**Future Improvements:**
- More RFID range: a bare chip currently reads up to about 4 cm from the antenna plane (see [V4_TUNING.md](plans/V4_TUNING.md))
- Cheaper connectors for the PCB and external sensors
- Battery backup circuit
- ESP32 directly onboard

Schematic of board v1. The current one is in `cad/opencatflap`.

![schematic of board v1](img/electronics.png)
![pcb](img/pcb.jpg)
![pic1](img/IMG_3608.PNG)
![pic2](img/IMG_2905.jpg)
![cat approved](img/IMG_2830.JPG)
