# Administration
The following URLs perform administrative functions on the device. There is no security implemented at all.

* `http://monitor/r` resets the ring buffer to its initialized state. All recorded data is lost.
* `http://monitor/write-eeprom` writes the current programming information to EEPROM. It will be loaded into memory automatically whenever the device reboots.
* `http://monitor/ZAP-eeprom` clears the current programming and the saved mac address from EEPROM. The mac address built into the code will be rewritten into EEPROM (and used as the mac address) at the next boot. 

## About mac addresses
You should modify the code and enter in the mac address that came with your Ethernet shield. If for some reason you do not have a mac address then you can just make one up (at your own risk); follow the guidelines in the comments in the code.

Every time the code boots up it will look for a "magic string" in the EEPROM indicating that a prior bootup of this code saved a mac address in EEPROM. Obviously the first time you ever run this code it won't find that magic string, and will use the mac address programmed into the source code. It will then write that mac address into the EEPROM. Subsequent boot ups will use the EEPROM mac address and will **not** use the `mac[]` address in the source code. This is on purpose so that one set of firmware can be used to program multiple devices but each with its own `mac[]` address (albeit the mechanism for supporting this is pretty damn clumsy).

Once you have the magic number in the EEPROM indicating a stored mac address is present, there is only one way to change the mac address if you need to:

1. Edit the source code and put the correct value into the `mac[]` bytes array.
1. Load this code onto your arduino. Note: this will NOT, by itself, change the mac address as the mac address will still be coming from EEPROM (unless this is your first time ever loading the code, in which case you are now done).
1. Save your programming information. Use the `/p` URL and copy all of the programming strings it displays (this is a pain, you have to manually select just the programming string from each line and save it away).
1. Browse the `http://monitor/ZAP-eeprom` URL. This will erase the stored mac address in the EEPROM (and also erase your saved programming information, which is why you saved it).
1. Reboot or power cycle the arduino. When the software starts up it won't find a mac address saved in the EEPROM and will therefore use (and save) the `mac[]` address programmed into the source.