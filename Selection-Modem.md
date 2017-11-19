# Requirements
* Low standby current
* Availability of breakout boards, user libraries
* Long-life technology : in US and Japan, 2G is getting obsolete (2017), in Europe it's still frequently used both for industrial and user applications.
* Worldwide use : 3G uses different frequency bands in these regions

# LTE Cat NB1 (NB-IoT)
* not US (will invest in LTE-M)
* Data rate : 170k-250kbps up, 50k-144kbps down
* RX bandwidth : 200KHz
* TX power : 23dBm
* Latency : 10s
* Antennas : 1
* Duplex mode : half
* Mobility : No connected mobility (only idle mode reselection)
* Module manufacturers
    * [U-Blox Sara N2](https://www.u-blox.com/en/product/sara-n2-series)
    * [U-Blox SARA-R410M-02B, will be used by Hologram](https://www.u-blox.com/en/product/sara-r4-series)
    * [Digi XBee NB-IoT](https://www.digi.com/products/xbee-rf-solutions/embedded-cellular-modems/digi-xbee-cellular-nb-iot)

# 2G
* **[SimCom SIM868](http://simcomm2m.com/en/module/detail.aspx?id=145)**
    * 650uA sleep state
    * Hologram.io has a [helper library](https://github.com/hologram-io/hologram-SIMCOM)
    * Development Boards
        * [UNV-SIM868](https://www.aliexpress.com/item/SIM868-GSM-GPRS-GPS-BT-CELLULAR-MODULE-MINI-SIM868-board-SIM868-breakout-board-instead-of-SIM808/32827367795.html), more info on [TaoBao](https://world.tmall.com/item/551838609038.htm) : €14.39
        * [AND BK-SIM868](https://www.aliexpress.com/item/SIM868-GSM-GPRS-GPS-CELLULAR-MODULE-MINI-SIM868-board-SIM868-breakout-board-instead-of-SIM808-free/32780790201.html) : $17
            * 37 * 37 mm
        * [MikroE MIKROE-2440](https://shop.mikroe.com/click/wireless-connectivity/gsmgnss-2)
            * $69
* [SimCom SIM808](https://cdn-shop.adafruit.com/product-files/2637/SIM808_Hardware+Design_V1.02.pdf)
    * 24 * 24 mm
    * 1mA in sleep state
    * [Adafruit Fona 808](https://www.adafruit.com/product/2636)
    * [AliExpress breakout board, no antennas](https://www.aliexpress.com/item/GSM-GPS-SIM808-Breakout-Board-SIM808-core-board-2-in-1-Quad-band-GSMGPRS-Module-Integrated/32728910086.html) : $12.35
* [AI-thinker A7](http://en.ai-thinker.com/gprs?s[]=a7)
    * 22.8 * 19.8 mm
    * [AliExpress breakout board with antennas](https://www.aliexpress.com/item/GSM-GPS-SIM808-Breakout-Board-SIM808-core-board-2-in-1-Quad-band-GSMGPRS-Module-Integrated/32728910086.html)
    * Information mainly in chinese
* [Quectel GC10](https://www.soselectronic.com/a_info/resource/Quectel/GC10_GSM_Specification_V1.0.pdf)
    * 17.6 * 15.9mm
* Other, without GPS
    * [Neoway M590E](http://www.neoway.com/en/product/detail.aspx?id=100000009969378&nodecode=105010001) : Very cheap, 2.5mA in sleep state
    * A6 GPRS module: 3mA in sleep state
    * SIM800L
# 3G
Is too power hungry.
* [SimCom SIM5320](https://cdn-shop.adafruit.com/datasheets/SIM5320_Hardware+Design_V1.07.pdf)
    * 2.5mA in sleep state
    * [Adafruit FONA 3G Cellular Breakout](https://www.adafruit.com/product/2696)
    * EU or US version : 3G uses different frequency bands in these regions
    * [AliExpress](https://www.aliexpress.com/item/SIM5320E-3G-Module-GSM-GPRS-GPS-Modules-for-Arduino-51-STM32-AVR-MCU/32762510143.html)