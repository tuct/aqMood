# AqMood - a slightly emotional Air Quality Monitor

AqMood measures PM, VOC, CO2, NOx, temperature and humidity. It shows emojis or details on an LCD. aRGB LEDs show the air quality.

## Description

AqMood is a DIY air quality monitor with a custom PCB and an ESPHome firmware. It works standalone or with Home Assistant.

There are two case versions:

* **Desk version**: a standing case with an LED tower. It uses an ESP32-S3 or ESP32-C3.
* **Wall version**: a case for wall installation. It uses the ESP32-C3. Refer to [Wall version](#wall-version).

## Features

* 1.8" color LCD with 6 display modes
* 4 aRGB LED groups that show the AQI for PM, VOC, CO2 and NOx
* Touch button: a short press changes the display mode, a long press turns the LEDs on or off
* Home Assistant integration (optional)
* Automatic fan cleaning of the SEN66 sensor (Home Assistant versions only)
* Easy to build with the custom PCB

AqMood measures:

* PM 1.0, PM 2.5, PM 4.0 and PM 10
* VOC
* CO2
* NOx
* Temperature
* Humidity
* AQI for PM 2.5, VOC, CO2, NOx and an overall AQI

### Display modes

AqMood has 6 display modes. You can turn the LEDs on and off.

#### aRGB LEDs show the AQI for PM 2.5, VOC and CO2
![aRGB LEDs show the AQI for PM 2.5, VOC and CO2](images/aqMood_Leds.png "aRGB LEDs show the AQI for PM 2.5, VOC and CO2")

#### Big emoji - a summary of the 3 AQI values (PM 2.5, VOC, CO2)
![Big emoji](images/aqMood_emoji.png "Big emoji - a summary of the 3 AQI values")

#### Emoji AQI overview
![Emoji AQI overview](images/aqMood_emoji_small.png "Emoji AQI overview")

#### AQI details
![AQI details](images/aqMood_details.png "AQI details")

#### Temperature, humidity and NOx
![Temperature, humidity and NOx](images/aqMood_temp.png "Temperature, humidity and NOx")

#### Particle details
![Particle details](images/aqMood_particles.png "Particle details")

#### Display off
![Display off](images/aqMood_off.png "Display off")

## Hardware

### Bill of materials
![Bill of materials](images/bom.png "Bill of materials")

* XIAO Seeed ESP32-S3 or ESP32-C3 - [Amazon S3](https://amzn.to/423OqtX), [Amazon C3](https://amzn.to/4iRqP58)
* SEN66 sensor - [eBay, EU only](https://www.ebay.at/itm/388088341147)
* LCD 1.8" SPI - [Amazon](https://amzn.to/3FvKMQR)
* WS2812b LED strip, 60 LEDs/m - [Amazon](https://amzn.to/4bvql2q)
* Custom PCB, order from JLCPCB or PCBWay
* Touch button TTP223 - [Amazon](https://amzn.to/4knrMUJ)
* 1 x GH1.25 male, 6 pin - [Amazon](https://amzn.to/3XXllhl)
* 1 x JST-XH 2.5 male, 4 pin - [Amazon](https://amzn.to/426rlXr)
* 2 x JST-XH 2.5 male, 3 pin - [Amazon](https://amzn.to/426rlXr)
* 1 x JST-XH 2.5 female, 4 pin - [Amazon](https://amzn.to/426rlXr)
* 2 x JST-XH 2.5 female, 3 pin - [Amazon](https://amzn.to/426rlXr)
* 1 x pin header 2.54, 8 pin (8.5 mm) - [Amazon](https://amzn.to/41SFNRz)
* 2 x pin header 2.54, 7 pin - [Amazon](https://amzn.to/41SFNRz)
* Wires
* 3D printed case parts

### Tools

* Soldering iron
* Crimping tool

### Sensirion SEN66

The SEN66 is an all-in-one air quality sensor from Sensirion. It measures PM, VOC, NOx, CO2, temperature and humidity.

The SEN66 was approximately 55 € in early 2025. You can buy it from these suppliers:

* [TME](https://www.tme.eu/at/details/sen66-sin-t/gassensoren/sensirion/3-001-030/)
* [Mouser](https://www.mouser.at/ProductDetail/Sensirion/SEN66-SIN-T-ES)
* [DigiKey](https://www.digikey.at/en/products/detail/sensirion-ag/sen66-sin-t/25700945)

I sell some spare sensors on [eBay](https://www.ebay.at/itm/388088341147).

## PCB
![PCB](images/pcb.png "PCB")

Order the PCB from JLCPCB, PCBWay or a different manufacturer. Use this Gerber file:
[Gerber_aqMood_PCB_aqMood_seeed_c3_2025-03-14.zip](PCB/Gerber_aqMood_PCB_aqMood_seeed_c3_2025-03-14.zip)

You can also get the PCB project from [OSHWLab](https://oshwlab.com/tobi.stanzel/aqmood).

The Qwiic connector is optional. It needs SMD soldering equipment.

## Print instructions (desk version)

The desk version has 3 parts. You can print the top part in multiple colors. I use the 0.2 mm SPEED profile on a Prusa XL and MK4 with PLA.

![Print overview](images/print_overview.png "Print overview")

### AqMood-Bottom

Print this part in the main color.

This part needs supports. Refer to this example:

![Supports for the bottom part](images/print_bottom_support.png "Supports for the bottom part")

### AqMood-Top

When you import the file, select "Yes" for "... single object having multiple parts?".

![Import as a single object with multiple parts](images/print_small_shell_multi_parts.png "Import as a single object with multiple parts")

Print this part in a transparent color.

On a multi-color printer, set the parts as shown below. Yellow is the main color. Gray is transparent.

![Multi-color settings for the top part](images/print_small_shell_settings.png "Multi-color settings for the top part")

![Top part](images/print_small_shell.png "Top part")

### AqMood-LedTower

Print this part in the main color.

## Wall version

The wall version uses the same PCB, the same electronics and the same firmware as the ESP32-C3 desk version.

The print files for the wall version are not available yet. They will be added to the `3dModel` folder.

To configure a wall device:

1. Copy `esphome/aq-mood-c3-wall.yaml` to a new file, for example `esphome/aq-mood-c3-wall-kitchen.yaml`.
2. In the new file, set a unique `id_prefix`, `node_name` and `name`.
3. Build and install the new file. Refer to [Build with ESPHome](#build-with-esphome).

Git ignores files that start with `aq-mood-c3-wall-`. Thus your device files stay private.

## Build guide (desk version)

### Prepare the PCB

1. Bend the 8 pin header by 90 degrees. Use a solid surface.

   ![Bend the 8 pin header](images/8pin_bend.png "Bend the 8 pin header")

2. Solder all connectors and pin headers to the PCB as shown below. Solder the 8 pin header for the LCD from the bottom.

   ![Assembled PCB](images/pcb_assembled.png "Assembled PCB")

You do not need the Qwiic connector. It is optional and needs SMD soldering equipment.

### Prepare the LEDs

You need 1 strip of 7 LEDs and 2 strips of 3 LEDs, 13 LEDs in total.

1. Prepare the strips as shown below.

   ![LED strips](images/leds.png "LED strips")

2. Make sure that + and ground are correct.
3. Install the 7 LED strip first. Start on the side with the notch. Go over the top and back into the bottom.

   ![7 LED strip on the LED tower](images/leds_tower_1.png "7 LED strip on the LED tower")

4. Install the two 3 LED strips on the left side. Go to the top, then go below the first strip and down on the other side.

   ![3 LED strips on the LED tower](images/leds_tower_2.png "3 LED strips on the LED tower")

The order of the LEDs is important. It must agree with the text on the top part.

### Prepare the touch button

![Touch button](images/button.png "Touch button")

Make sure that + and ground are correct.

### Prepare the SEN66

Make a cable with a GH1.25 male 6 pin connector on one end and a JST-XH 2.5 male 4 pin connector on the other end:

![SEN66 cable](images/sen66_1.png "SEN66 cable")

![SEN66 cable connected](images/sen66_2.png "SEN66 cable connected")

### Connect and test the hardware

Test all parts before the final assembly.

1. Connect all parts.
2. Install the firmware. Refer to [Firmware](#firmware).

   ![Test assembly](images/test_assembly.png "Test assembly")

3. Make sure that the LCD shows the UI.
4. Make sure that the LEDs come on. If the LEDs are off, push and hold the touch button.
5. Push the touch button to go through all display modes.

The first measurements are available after approximately 1 minute.

### Final assembly

1. Remove the supports from the 3D printed parts.
2. Disconnect the SEN66 from the PCB.
3. Put the SEN66 sensor into the bottom part.

   ![SEN66 in the bottom part](images/build_sen66.png "SEN66 in the bottom part")

4. Put the heat insert into the bottom part.
5. Put the PCB with the LCD into the bottom part.
6. Connect all cables.
7. Attach the PCB with an M3x5 screw.

   ![PCB in the bottom part](images/build_assembly.png "PCB in the bottom part")

8. Install the LED tower.
9. Install the top part.

![Final build](images/final_build_2.png "Final build")

![Final build](images/final_build.png "Final build")

## Firmware

You can build the firmware with ESPHome. Refer to [Build with ESPHome](#build-with-esphome).

You can also use one of the 4 pre-built firmware files:

* [firmware.c3.bin](esphome/bin/firmware.c3.bin) - ESP32-C3 with Wi-Fi and Home Assistant
* [firmware.c3.standalone.bin](esphome/bin/firmware.c3.standalone.bin) - ESP32-C3, no Wi-Fi and no Home Assistant
* [firmware.s3.bin](esphome/bin/firmware.s3.bin) - ESP32-S3 with Wi-Fi and Home Assistant
* [firmware.s3.standalone.bin](esphome/bin/firmware.s3.standalone.bin) - ESP32-S3, no Wi-Fi and no Home Assistant

The pre-built files are an older version (ESPHome 2025.2.2). They do not have the automatic fan cleaning.

Make sure that you install the correct file for your ESP32.

### Install the firmware with ESPHome Web

1. Go to https://web.esphome.io/.
2. Connect the XIAO ESP32-S3 or ESP32-C3 to your computer with a USB cable.
3. Push and hold the reset button and the boot button.
4. Release the reset button.
5. Release the boot button. The ESP32 is now in flash mode.
6. Click "Connect" and select the device.

   ![Connect](images/fw_connect.png "Connect")

7. Click "Install".

   ![Install](images/fw_install.png "Install")

8. Select the firmware file and click "Install". The installation takes approximately 1 to 2 minutes.

   ![Installation in progress](images/fw_upload_running.png "Installation in progress")

   ![Installation done](images/fw_install_done.png "Installation done")

AqMood restarts and starts to measure.

## Wi-Fi setup

Do this procedure only if you use AqMood with Home Assistant.

1. Connect to the access point of AqMood:
   * Access point: `mista-aq-mood-c3` or `mista-aq-mood-s3`
   * Password: `aqMoodaqMood`
2. Go to `192.168.4.1` in your browser.

   ![Wi-Fi configuration](images/wifisetup_configure.png "Wi-Fi configuration")

3. Set your SSID and Wi-Fi password.

## Home Assistant

This image shows all values that AqMood sends to Home Assistant.

![Home Assistant](images/home_assistant.png "Home Assistant")

### Passwords for the pre-built firmware

* Home Assistant API password: `aqmoodpw`
* ESPHome OTA password: `aqmoodpw`

If you build the firmware yourself, the values come from your `secrets.yaml`. Refer to [Build with ESPHome](#build-with-esphome).

### Automatic fan cleaning

The SEN66 has a fan. Dust collects on the fan over time. A fan cleaning runs the fan at maximum speed for approximately 10 seconds to remove the dust.

The Home Assistant versions start a fan cleaning automatically. The firmware keeps the time of the last cleaning, also after a restart. Approximately once an hour, it compares this time with the cleaning interval.

The fan cleaning adds these entities to Home Assistant:

| Entity | Function |
|---|---|
| Last fan cleaning | Time of the last fan cleaning |
| Next fan cleaning | Time of the next fan cleaning |
| Fan cleaning interval | Days between two cleanings, 1 to 30. The default is 7. |
| Start fan cleaning | Starts a fan cleaning immediately |

The automatic cleaning needs the time from Home Assistant. The standalone versions do not have automatic cleaning.

During a fan cleaning, the sensor stops the measurement for approximately 15 seconds.

## Build with ESPHome

The current version compiles with ESPHome 2026.11.3. It uses the official ESPHome `sen6x` component for the SEN66.

1. Go to the `esphome` folder.
2. Copy `secrets.example.yaml` to `secrets.yaml`.
3. Set your values in `secrets.yaml`.
4. Run `esphome run aq-mood-c3.yaml` to build and install the firmware.

For the ESP32-S3, use `aq-mood-s3.yaml`. For a version without Wi-Fi and Home Assistant, use `aq-mood-c3-standalone.yaml` or `aq-mood-s3-standalone.yaml`.

You can change the AQI limits, colors and pins in the `substitutions` section of the main file, for example `aq-mood-c3.yaml`.

The Wi-Fi and Home Assistant settings are in `src/aq-mood-home-assistant.yaml`.

Do not publish firmware files that you build with your own `secrets.yaml`. The files contain your Wi-Fi password and your API key.
