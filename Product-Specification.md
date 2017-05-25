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
* [SimCom SIM808](https://cdn-shop.adafruit.com/product-files/2637/SIM808_Hardware+Design_V1.02.pdf)
    * 1mA in sleep state
* [Quectel GC10](https://www.soselectronic.com/a_info/resource/Quectel/GC10_GSM_Specification_V1.0.pdf)
    * 17.6 * 15.9mm
### 3G
* [SimCom SIM5320](https://cdn-shop.adafruit.com/datasheets/SIM5320_Hardware+Design_V1.07.pdf)
    * 2.5mA in sleep state