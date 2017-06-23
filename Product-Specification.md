# Communication provider options
* WiFi : only in inhabited areas, presence of access points doesn't mean they allow them to be used to user data to the service.
* Satellite : worldwide coverage outdoors, but too expensive
* **[Cellular](https://github.com/LieBtrau/bike-locator/wiki/Selection-Cellular-Communications-Provider)** : worlwide coverage both indoors & outdoors, relatively cheap
    * 2G already phased out in Japan, US to follow in 2020.

# Key components
* [GSM Modem](https://github.com/LieBtrau/bike-locator/wiki/Selection-GSM-Modem) : SimCom SIM868
    * Low sleep current : 650uA
    * 2G (no 3G module achieves such a low sleep current)
    * Availability of open source libraries and user experience.
    * Includes GPS receiver
* [GSM Antenna](https://github.com/LieBtrau/bike-locator/wiki/Selection-GSM-Antenna)
* [GPS Antenna](https://github.com/LieBtrau/bike-locator/wiki/Selection-GPS-Antenna)
* [MCU Platform](https://github.com/LieBtrau/bike-locator/wiki/Selection-MCU-Platform) : ESP12F

# Power management
* Main power source is 6Vac/3W from hub alternator on the front wheel of the bike
* AC converted to correct main DC voltage with SEPIC.
* Main DC voltage used for LiPo charger : MCP73831
* LiPo cell : 
