# Requirements
* Built in WiFi
* Low Power, availability of sleep modes
* Open Source libraries & examples

# ESP8266
* [Sparkfun ESP8266 Thing](https://www.sparkfun.com/products/13231)
* [ESP-14](https://www.aliexpress.com/item/2015-New-version-1PCS-ESP8266-serial-WIFI-model-ESP-14-Authenticity-Guaranteed-Internet-of-things/32519152948.html) : $2.02
     * [STM8 + ESP8266 in one module](https://github.com/hexagon5un/hackaday_esp-14_power_meter/tree/master/docs)
     * Seems to be hardly usable
* **[ESP-12F](https://www.aliexpress.com/item/2015-New-version-1PCS-ESP-12F-ESP-12E-upgrade-ESP8266-remote-serial-Port-WIFI-wireless-module/32521015580.html)** : $1.74
     * Popular module
     * RST & GPIO16 broken out
     * Deep-sleep usage : [wire GPIO16 to RST](http://www.esp8266.com/wiki/doku.php?id=esp8266_power_usage)
        * Connnect RST & GPIO16
        * Remove power LED
        * Pull up GPIO0 & GPIO2, Pull down GPIO15 : boot from flash
     * [ESP8266 Development board](https://www.aliexpress.com/item/1PCS-Wireless-module-CH340-NodeMcu-V3-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266/32665100123.html), more info on [GitHub](https://github.com/nodemcu/nodemcu-devkit)
# [Particle Photon](https://docs.particle.io/datasheets/photon-datasheet/)
* Expensive
* Wifi/MCU Combo module

# ESP-WROOM-32
* Bluetooth + WiFi
* Dual core CPU
* [AliExpress $4.45 module](https://www.aliexpress.com/item/ESP-32S-ESP-WROOM-32-ESP32-ESP-32-Bluetooth-and-WIFI-Dual-Core-CPU-with-Low/32802438946.html)
* There is no Arduino IDE setup for this yet, nor is there a Lua or micropython port