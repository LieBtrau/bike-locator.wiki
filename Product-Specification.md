# Communication provider options
* WiFi : only in inhabited areas, presence of access points doesn't mean they allow them to be used to user data to the service.
* Satellite : worldwide coverage outdoors, but too expensive
* **Cellular** : worlwide coverage both indoors & outdoors, relatively cheap
    * 2G already phased out in Japan, US to follow in 2020.
## Choice of cellular communications provider
* [Particle IO](https://www.particle.io):
    * Access to Particle Cloud : free for prototyping
    * Cellular data fee : $3/month + $1/MB when > 1MB
    * Requires buying a $49 kit.
* [EasyM2M](http://www.easym2m.eu)
    * Prepaid SIM : €10
    * Postpaid SIM : €1.5
    * Cellular data fee : 
        * Plan : Pay per use : €0.90/month + €0.57/MB (zone 1, billed per KB)
        * Plan : EU28+2 Bundle 1MB : €1.10/month, includes 1MB data, €0.85/MB over the usage limit
        * Zone6 up to €28/MB!
* [Comgate](http://www.comgate.nl)
    * Expensive : cheapest monthly fee is €4.70
* **[Hologram IO](https://hologram.io)**
    * SIM card : $5
    * Cellular data fee : 
        * Plan : Pay as you go : $0.40/month + $0.60/MB (billed per KB)
        * Plan : Monthly : $0.60/month, includes 500KB data, 1$/MB over the usage limit
    * 2G/GPRS, 3G HSPDA, 4G LTE compatible
    * up to 250K events/month, no guarantee on uptime
    * includes SDK, RestAPI (to be avoided because of [big overhead](https://medium.com/hologram-io/hologram-io-data-usage-breakdown-3fc48f7a24c8)), encrypted communications

# Key components
## GSM Modem
### 2G
* [SimCom SIM868](http://simcomm2m.com/en/module/detail.aspx?id=145)
    * 650uA sleep state
    * [AliExpress breakout](https://www.aliexpress.com/item/SIM868-GSM-GPRS-GPS-CELLULAR-MODULE-MINI-SIM868-board-SIM868-breakout-board-instead-of-SIM808-free/32780790201.html)
        * 37 * 37 mm
* [SimCom SIM808](https://cdn-shop.adafruit.com/product-files/2637/SIM808_Hardware+Design_V1.02.pdf)
    * 24 * 24 mm
    * 1mA in sleep state
    * [Adafruit Fona 808](https://www.adafruit.com/product/2636)
    * [AliExpress breakout board, no antennas](https://www.aliexpress.com/item/GSM-GPS-SIM808-Breakout-Board-SIM808-core-board-2-in-1-Quad-band-GSMGPRS-Module-Integrated/32728910086.html) : $12.35
        * [IPEX GSM antenna](https://www.aliexpress.com/item/Free-Shipping-2pcs-Notebook-mini-pci-network-card-GSM-2G-3G-Antenna-PCB-Internal-antenna-i/32285120251.html) : $0.43
        * [Molex 1462200200 IPEX GPS antenna](https://www.digikey.be/product-detail/en/molex-llc/1462200200/WM12964-ND/5982800) : €3.05
        * [Generic IPEX GPS antenna](https://www.aliexpress.com/item/1pcs-GPS-antenna-28dB-High-Gain-Cirocomm-ceramic-patch-internal-GPS-active-antenna-1575-42MHZ-28/32813703004.html) : $4.95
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
### 3G
* [SimCom SIM5320](https://cdn-shop.adafruit.com/datasheets/SIM5320_Hardware+Design_V1.07.pdf)
    * 2.5mA in sleep state
    * [Adafruit FONA 3G Cellular Breakout](https://www.adafruit.com/product/2696)
    * EU or US version : 3G uses different frequency bands in these regions
    * [AliExpress](https://www.aliexpress.com/item/SIM5320E-3G-Module-GSM-GPRS-GPS-Modules-for-Arduino-51-STM32-AVR-MCU/32762510143.html)