WLED 7-SEGMENT CLOCK - FIRMWARE & SETUP
=======================================

The clock runs on WLED 0.15.5 with the "Seven Segment Display Reloaded" usermod.
The LED layout of this clock is already preset in the firmware, so after
flashing it shows the time right away (once it is on your Wi-Fi).
Color, brightness and effects are controlled as usual in the WLED app.


1) WHICH FILE?
--------------
- ESP8266 (NodeMCU, Wemos D1 mini)  ->  WLED_Clock_ESP8266.bin
- ESP32 (ESP32 DevKit / WROOM)      ->  WLED_Clock_ESP32_FULL_flash_at_0x0.bin
- WLED_Clock_ESP32_update_only.bin  ->  only for updating an ESP32 that already
                                        runs this clock firmware (via OTA)


2) FLASHING (no software install needed)
----------------------------------------
1. Open https://espressif.github.io/esptool-js/ in Chrome or Edge on a PC.
2. Plug the ESP in with a USB DATA cable, click "Connect" and pick its port.
3. Click "Erase Flash" and wait until it finishes.
4. Set Flash Address to 0x0, choose the .bin file for your board,
   click "Program" and wait until it finishes.
5. Unplug and plug the ESP back in.

Already running WLED on an ESP8266? You can also just upload
WLED_Clock_ESP8266.bin in WLED: Config -> Security & Updates -> Manual OTA Update.
(For ESP32 please use the full flash above - an OTA update over the normal
WLED release does not work for this build.)


3) WI-FI
--------
1. Connect your phone to the Wi-Fi "WLED-AP" (password: wled1234).
2. A page opens (or go to http://4.3.2.1) -> enter your home Wi-Fi -> Save.
3. Find the clock in the WLED app (Android / iOS).


4) SETTINGS
-----------
- Time: Config -> Time & Macros -> enable "Get time from NTP server" and pick
  your time zone (or set the UTC offset in seconds, e.g. +3h = 10800). Save.
- LEDs: Config -> LED Preferences
    Length = 30 (already preset)
    Data GPIO: ESP8266 = GPIO2 (D4), ESP32 = GPIO16 (preset defaults -
    change it here if your data wire is on another pin)
    Maximum Current: a bit below your power supply, e.g. 850 mA for a 1 A
    USB charger.
- 12h / 24h: Config -> Usermods -> Display Mask: "H:m" = 24h, "h:m" = 12h.
- If some digits stay dark: Segments -> "Reset segments".


5) WIRING
---------
- 5V from the USB power supply -> VIN of the ESP and 5V of the LEDs
- GND of the power supply -> GND of the ESP and GND of the LEDs (all GND together)
- LED data wire -> D4 (ESP8266) or GPIO16 (ESP32)

LED order (30 LEDs, 1 LED per segment, numbered from 0):
- The strip starts at the right-most digit (minutes ones) and runs right to left:
  LED 0-6   minutes, right digit
  LED 7-13  minutes, left digit
  LED 14-15 colon dots
  LED 16-22 hours, right digit
  LED 23-29 hours, left digit
- Inside every digit: bottom-right -> bottom -> bottom-left -> middle
  -> top-right -> top -> top-left

If you wired it in a different order, change the numbers in
Config -> Usermods (LED Numbers Hours / Minutes / Colons). Preset values:
  Hours:   21;20;16;17;18;22;19:28;27;23;24;25;29;26
  Minutes: 5;4;0;1;2;6;3:12;11;7;8;9;13;10
  Colons:  14-15
Format: segments A;B;C;D;E;F;G (top, top-right, bottom-right, bottom,
bottom-left, top-left, middle), digits separated by ":".


SOURCE / LICENSE
----------------
Built from WLED v0.15.5 (https://github.com/wled/WLED), licensed under
EUPL-1.2, with the usermod "seven_segment_display_reloaded" enabled
(-D USERMOD_SSDR). Envs: nodemcuv2 (ESP8266) and esp32dev_V4 (ESP32).
The only code change: default values in
usermods/seven_segment_display_reloaded/usermod_seven_segment_reloaded.h
  bool   umSSDRDisplayTime = true;
  String umSSDRHours   = "21;20;16;17;18;22;19:28;27;23;24;25;29;26";
  String umSSDRMinutes = "5;4;0;1;2;6;3:12;11;7;8;9;13;10";
  String umSSDRColons  = "14-15";
