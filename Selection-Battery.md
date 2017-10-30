# Battery configurations
* NiMH and Li-Ion can be parallelled without trouble.  Check the cell voltage before connecting.
* It might be more beneficial for some applications to use 3S2P configuration with a boost converter instead of 6S1P that delivers enough voltage.  A double string of cells has only half the internal resistance of a single string.  For higher current apps (e.g. a bike light with 1.5A load current) this can make a difference.
* [Reference](http://batteryuniversity.com/learn/article/serial_and_parallel_battery_configurations)

# NiMH versus Li-Ion

| Parameter | NiMH | Li-Ion |
|-----------|------|--------|
|Energy consumer price [Wh/€] | 1.07 | **3.00** |
|Specific energy [Wh/kg] | 84.4 | **259** |
|Energy density [Wh/l] | 280 | **706** |
|(Energy over lifetime)/V (=mAh*cyclecount) [J/V] | **14.4M** | 6.6M |
|Self discharge rate [%/month] | **3** (wikipedia) | 8(wikipedia) |
|Safety level | **safe for consumers** | not safe for consumers | 

# NiMH
There are two types of NiMH-cells.  The regular type has a high capacity (up to 2700mAh), but high self-discharge.  The low self-discharge type has a slightly smaller capacity, but is [recommended](http://nimhbatterytest.org/) in most cases.
* [Panasonic BK-3MCCE/4BE Eneloop](https://www.amazon.de/Panasonic-eneloop-Ladezyklen-geringe-Selbstentladung/dp/B00IWS52MI) : €8.88 (4 cells)
    * [Panasonic website](http://www.panasonic.com/my/consumer/battery-torchlight/battery/rechargeable-battery/bk-3mcce-aa-size.html)
    * 1900mAh / 1.2V

# Lithium (Li-Ion & LiPo)
## Round cells
* [Samsung INR18650-35E](https://eu.nkon.nl/rechargeable/18650-size/samsung-inr18650-35e.html) : €4.25/cell
    * 3.7V / 3500mAh
    * LiNiCoMnO2 (dangerous)
    * unprotected
    * [Battery review](http://lygte-info.dk/info/BatteriesRidiculousRatings%20UK.html)
    * [datasheet](https://www.akkuparts24.de/mediafiles/Datenblaetter/Samsung/Samsung%20INR18650-35E.pdf)
* [Sanyo/Panasonic NCR18650GA 3500mAh (Red)](https://www.amazon.de/Sanyo-Panasonic-NCR18650GA-6V-3500mAh/dp/B06VT9WFTD) : €4.75/cell
    * [NKON Reseller](https://www.nkon.nl/rechargeable/18650-size/sanyo-18650ga.html)
    * 3.7V / 3500mAh
    * [Battery review](http://lygte-info.dk/review/batteries2012/Sanyo%20NCR18650GA%203500mAh%20(Red)%20UK.html)
* [PKCell ICR18650](https://www.amazon.de/Samsung-SDI-INR18650-35E-Akku-LiNiMnCoO2/dp/B0176HVMX8) 
* [Turnigy nano-tech 1200mah 1S 15C Round Cell](https://hobbyking.com/en_us/turnigy-nano-tech-1200mah-1s-15c-round-cell.html) : $2.80 (+€6.52 shipping to Belgium)
    * 3.7V
    * 1200mAh
    * 58 x 15 mm
    * 15C constant discharge
* Ultrafire to be avoided
* Farnell, RS only offers cells and batteries at prices > €8. Conrad is also more expensive than Amazon.
* Protection circuit needed:
    * [AliExpress: how to connect](https://www.aliexpress.com/item/2PCS-a-lot-1S-3-7V-3A-li-ion-BMS-PCM-battery-protection-board-pcm-for/32688006795.html)
    * [AliExpress order](https://www.aliexpress.com/item/5PCS-LOT-1S-3-7V-3A-li-ion-BMS-PCM-battery-protection-board-pcm-for-18650/32788165963.html)

### Rectangular shaped cells & battery packs
On HobbyKing, the [LiPo finder](https://hobbyking.com/en_us/lipo.html) can be used to quickly find your batteries.
* [Adafruit 258](https://www.adafruit.com/product/258) : $9.95
    * 1200mAh / 3.7V
    * Can also be bought in large quantities from [LiPol Battery Co., Ltd](http://lipolbattery.com/lithium%20polymer%20battery.html)
    * Weight : 23g
    * [EHAO 503562](https://www.aliexpress.com/item/3-7V-1250mAh-503562-Lithium-Polymer-LiPo-Rechargeable-Battery-For-Mp3-GPS-PSP-DVD-mobile-phone/32736579149.html) : $8.50
* [Mi Mo 11894](https://www.aliexpress.com/item/3-7V-1000MAH-1200mAh-25C-Lipo-Battery-For-RC-Walkera-WKLIPO-5-10-5G4Q3-SYMA-S006/32610930315.html) : $3.13
    * Capacity:1200MAh
    * Continuous Discharge Rate: 25C
    * Size: 62.8mm x 30.3mm x7.3mm
    * Voltage: 3.7V
* [Turnigy 1200mAh 1S 1C Lipoly w/ 2 Pin JST-PH Connector](https://hobbyking.com/en_us/turnigy-1200mah-3-7v-w-2-pin-jst-ph.html) : $4.00
    * 48 x 33 x 6mm
    * 1C constant discharge

