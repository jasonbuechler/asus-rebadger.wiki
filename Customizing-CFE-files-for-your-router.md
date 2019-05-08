# Customizing/modifiying/personalizing/fixing/prepping CFE files for your router

A CFE file is like ... halfway between NVRAM and normal firmware on your router... kinda like a bootloader. CFE stands for Common Firmware Environment and for our purposes, it has some control of aspects of the firmware... some of these aspects are undesirable and should be thought of like any other DRM. For reasons such as this, you may want to flash/install/write a different CFE to your router.

Before you can do so, though, you need to prep one to match the hardware on your specific router (assuming you found one online somewhere and downloaded it.)  There are 4 pieces of information that need to be modified to match your router:
* 3 MAC addresses (two of which seem to always be identical)
  * ``et0macaddr=AA:BB:CC:DD:EE:FF``
  * ``0:macaddr=AA:BB:CC:DD:EE:FF``
  * ``1:macaddr=AA:BB:CC:DD:EE:FF``
* the "secret code" for WPS actions 
  * ``secret_code=12345678``

## Methodology used by The Badger's built-in CFE personalizer

1. find each full pattern (as listed above)
   * ("to keep") in a CFE .bin copied from your own router, and
   * ("to kill") in a "target" CFE you wish to write to the router after overwriting ("killing") the value currently there
1. within the full pattern on your original, "keep" just the MAC/WPS value
1. within the full pattern on the new cfe, note the exact byte-location/address of the MAC/WPS value we will be killing
1. go to the "kill" address and write the "keep" value
1. verify by checking that each *full* pattern from the original now exists in the new file


![](https://github.com/jasonbuechler/asus-rebadger/blob/master/github_resources/cfe-personalizer-methodology.png?raw=true)