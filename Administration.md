# Administration
The following URLs perform administrative functions on the device. There is no security implemented at all.

* `http://monitor/r` resets the ring buffer to its initialized state. All recorded data is lost.
* `http://monitor/write-eeprom` writes the current programming information to EEPROM. It will be loaded into memory automatically whenever the device reboots.
* `http://monitor/ZAP-eeprom` clears the current programming and the saved mac address from EEPROM. The mac address built into the code will be rewritten into EEPROM (and used as the mac address) at the next boot. 

## About mac addresses
You should modify the code and enter in the mac address that came with your Ethernet shield. If for some reason you do not have a mac address then you can just make one up (at your own risk); follow the guidelines in the comments in the code.

The first time you fire up this sketch on an arduino it will look for a "magic string" in the EEPROM indicating that a prior bootup of this code saved a mac address in EEPROM. If it finds the magic string then it will use the mac address found in EEPROM. Thus, the very first time you load and boot this on an arduino the appropriate mac address (if you entered it into the code) will be programmed and remembered thereafter. If you forgot to enter in a mac address, or if you have more than one arduino running this code, or for whatever other reason you might need to someday change the mac address, here is the recommended procedure.

1. Edit the source code and put the correct EEPROM value into the mac[] bytes array.
1. Load this code onto your arduino. Note: this will NOT, by itself, change the mac address as the mac address will still be coming from EEPROM (unless this is your first time ever loading the code, in which case you are now done).
1. Save your programming information. Use the `/p` URL and copy all of the programming strings it displays (this is a pain, you have to manually select just the programming string from each line and save it away).
1. Browse the `http://monitor/ZAP-eeprom` URL. This will erase the stored mac address in the EEPROM (and also erase your saved programming information, which is why you saved it).
1. Reboot or power cycle the arduino. When the software starts up it won't find a mac address saved in the EEPROM and will therefore use (and save) the mac[] address programmed into the source.