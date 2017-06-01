# Requirements
* Usable in quad band GSM : GSM-850, GSM-900, GSM-1800, GSM-1900
* U.FL connector

# Components
* [IS](https://www.aliexpress.com/item/FPC-Soft-Antenna-IPEX-Interface-Black-IPEX-Interface-Cable-PCB-Board-Design-For-3G-GSM-GPRS/32730408197.html) : $1.60
* [Wavgat](https://www.aliexpress.com/item/2-4G-3G-GSM-Antenna-with-IPX-interface-signal-booster-for-GSM-Module-GPRS-CDMA-WCDMA/32727171023.html) : $0.69
* [Meng Deep Electronics](https://www.aliexpress.com/item/GSM-GPRS-3G-internal-antenna-built-in-module-aerial-FPC-soft-board-ipex-connector-CDMA-2/32510766682.html) : $1.51
    * VSWR < 3 : 780-960MHz
    * VSWR < 3.5 : 1710-2170MHz
    * Gain : 2 +/- 0.7 dBi @ 880MHz, 180MHz
    * 32 x 8 mm
* [MT Technology Co](https://www.aliexpress.com/item/Free-Shipping-2pcs-Notebook-mini-pci-network-card-GSM-2G-3G-Antenna-PCB-Internal-antenna-i/32285120251.html) : $0.43
    * VSWR < 3 : 880-960MHz
    * VSWR < 3.5 : 1700-1800MHz
* [Adafruit 1991](https://www.adafruit.com/product/1991) : $2.95
    * 3dB gain 
    * 75mm length wire
    * U.FL

# Evaluation
Order two samples of each antenna and connect them to a vector network analyzer to measure:
* VSWR (S11)
* S21