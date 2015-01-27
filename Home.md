# Arduino Data Sampler - Overview
This program continuously monitors analog input pins and records events in an HTTP-accessible continuous ("ring") buffer. I developed this program to monitor an indicator light on a piece of equipment using a photo-resistor taped onto the light and interfaced to an Arduino. I also use the same idea to monitor whether the lights have been left on in my basement and, in fact, **when** they had been turned on or off.

## Sampled Data Storage Format
Each sample reading is stored as a triple packed into 32 bits:

    [ time : value : pin ]

where:

* time:  19 bits. This is in units of 128 millisecond ticks since boot. It wraps approximately every 18 hours.
* value: 10 bits. 0 .. 1023 corresponding to Arduino D/A analog input range.
* pin:    3 bits. 0 .. 7.

The goal of packing the data this way is to maximize the number of samples that can be stored in the ring buffer even on small (standard) 2K RAM Arduino boards. Currently the ring buffer can hold 248 entries (992 bytes of memory) even on a 2K Arduino (the remainder of memory being needed for program stack, HTTP/network buffers, etc).

## Sample output from web server
The code implements a web server so you can see the current data states from any web browser. Here is an example output from my current set up. Pin 2 is my basement light sensor and this report is telling me the history of when my basement lights have been on or off recently:

```
Now: 455119899 pack-masked: 52466688 uptime wrap-arounds: 0
pin 2 = 850 @ 40658944 deltaT 11807744 ID 0.51
pin 2 = 1020 @ 15158272 deltaT 25500672 ID 0.47
pin 2 = 925 @ 46267136 deltaT 36000000 ID 0.43
pin 2 = 232 @ 25314176 deltaT 20952960 ID 0.42
pin 2 = 850 @ 21540992 deltaT 3773184 ID 0.40
pin 2 = 1023 @ 65276288 deltaT 23373568 ID 0.37
pin 2 = 1023 @ 29276288 deltaT 36000000 ID 0.33
pin 2 = 1023 @ 60385152 deltaT 36000000 ID 0.31
pin 2 = 1019 @ 24385152 deltaT 36000000 ID 0.27
pin 2 = 1021 @ 55494016 deltaT 36000000 ID 0.23
pin 2 = 1019 @ 19494016 deltaT 36000000 ID 0.19
pin 2 = 926 @ 50602880 deltaT 36000000 ID 0.15
pin 2 = 850 @ 30816256 deltaT 19786624 ID 0.13
pin 2 = 1019 @ 4903168 deltaT 25913088 ID 0.9
pin 2 = 925 @ 36012032 deltaT 36000000 ID 0.5
pin 2 = 850 @ 10547072 deltaT 25464960 ID 0.4
pin 2 = 1021 @ 12416 deltaT 10534656 ID 0.2
```
I surfed "http://monitor/2" to get this report; "monitor" is the hostname of the sensor and I just happen to know I've set up pin 2 as my basement light sensor. Of course this is basically a raw data dump of the arduino's ring buffer; I also wrote some small programs to intepret this data and generate human-readable reports such as "the basement light has been on for 3.2 hours today".

## Network support
The code uses DHCP to get an IP address. I recommend you set up a static DHCP address in your home router and assign a hostname to the device that way. 

The examples in this document use "monitor" as the hostname/IP address of the device.

All access to the device is via HTTP on port 80. For example if you surf http://monitor/help you will see this:

    GET / -- just output a report
    GET /0 -- only output pin 0 values (works for 0 .. 9 only)
    GET /m -- available memory report
    GET /p -- output the program table
    GET /p?qstring -- load the program table from qstring
    GET /r -- resets the sample ring buffer
    GET /v0 -- immediately read value of input 0
      /v1, v2, v3 etc immediately read that pin
    GET /write-eeprom -- store program params into EEPROM
    GET /help -- this info
    GET /j -- JSON resource object

## Details
* [Programming Interface](https://github.com/outofmbufs/arduino-datamon/wiki/Programming-Interface)
* [Reading Data With a Browser](https://github.com/outofmbufs/arduino-datamon/wiki/Browser-Interface)
* [JSON Interface](https://github.com/outofmbufs/arduino-datamon/wiki/JSON)
* [Administration Commands](https://github.com/outofmbufs/arduino-datamon/wiki/Administration)
