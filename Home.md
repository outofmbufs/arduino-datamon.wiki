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

## Event Programming
The readings go into the ring buffer based on an event program which operates either in ANALOG mode or DIGITAL mode.

In ANALOG ("SAMPLE_LEVEL") mode, samples are only recorded ("trigger") if they meet these criteria:
* at least `timeThreshold` msecs has elapsed since last trigger
* the value has changed by at least `deltaThreshold`

In DIGITAL ("SAMPLE_DIGITAL") mode, samples are only recorded if:
* at least `timeThreshold` msecs has elapsed since last trigger
* if current state is Low, the value is greater than or equal to `digitalHigh`
* if current state is High, the value is less than or equal to `digitalLow`

This allows you to implement digital hysteresis if desired by setting different thresholds for low->high vs high->low transition. Of course you can set both thresholds to be identical if that makes sense for your application.

In either mode a sample will be recorded at least every "timeMax" milliseconds. By default, timeMax is set to a number that is just below the time wraparound maximum (approximately 18 hours). This covers the case where an input doesn't trigger for longer than the wraparound time. If we didn't force a new sample entry before then you would lose the information of how long it really was -- it will alias to something modulo the maximum time. You can reprogram the timeMax via the network interface.

In digital mode we also accumulate the total time in High and Low state. This is bordering on something that YOU should do rather than the sensor. However, it's useful sometimes because this will accumulate the correct time even if you don't poll the device often enough. Time is accumulated in seconds.msecs granularity but only reported in seconds (it won't wrap around 32 bits for 130 years). You have to surf/parse the programming table JSON object to get this reading.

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
* [Reading Data With a Browser](https://github.com/outofmbufs/arduino-datamon/wiki/Browser-Reports)
* [JSON Interface](https://github.com/outofmbufs/arduino-datamon/wiki/JSON)
* [Miscellaneous Commands](https://github.com/outofmbufs/arduino-datamon/wiki/Miscellaneous Commands)
