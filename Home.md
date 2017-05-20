# Product requirement
The goal of this project is to allow the user to track and trace her/his bike reliably worldwide.  
The solution will consist of two parts: the tracking device and the tracking service.

## Device
### Manufacturing cost
Less than €50/pce

### Install
* The solution must be easily concealed in the bike to avoid the tracker being disabled upon theft.
* It must be possible for inexperienced user to install the device in the bike.

### Usage
* Preferably it should not be needed to charge the device at all.  If this is needed however, it should not be needed more than once a month.  The user should be warned by the service that the battery is running out and charging is needed.
* The device should be able to return accurate (<3m) positioning indoors & outdoors.
* Usage cost for the customer should be less than €1/month or $1/month whichever is less

### After useful life
* Easily disassembled and disposed of properly

## Service
* Provided free of charge
* Secure login needed
* Simple to use
* Show location of the tracker on an interactive map (user can zoom in/out, scroll)

# Product  specification
## Communication provider options
* WiFi : only in inhabited areas, presence of access points doesn't mean they allow them to be used to user data to the service.
* Satellite : worldwide coverage outdoors, but too expensive
* **Cellular** : worlwide coverage both indoors & outdoors, relatively cheap
 * 2G already phased out in Japan, US to follow in 2020.
### Choice of cellular communications provider
* [Particle IO](https://www.particle.io):
    * Access to Particle Cloud : free for prototyping
    * Cellular data fee : $3/month + $1/MB when > 1MB
    * Requires buying a $49 kit.
* [Hologram IO](https://hologram.io)
    * SIM card : $5
    * Cellular data fee : 
        * Plan : Pay as you go : $0.40/month + $0.60/MB (billed per KB)
        * Plan : Monthly : $0.60/month, includes 500KB data, 1$/MB over the usage limit
    * 2G/GPRS, 3G HSPDA, 4G LTE compatible
    * up to 250K events/month, no guarantee on uptime
    * includes SDK, RestAPI, encrypted communications