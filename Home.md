# Arduino Data Sampler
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

## Programming Interface
There are five "slots" for programming the device; each slot represents one set of criteria for recording a sample.

The number of slots is determined at compile time; you can change it for your application. Each additional slot reduces (slightly) the amount of memory available for the sample buffer.

You program a particular slot by doing a GET (sorry) on /p with a query string. The query string format is:

    DIGITAL FORMAT PROGRAMMING
    n={slot}.d.{pin}.{hi}.{lo}.{timeDelta}.{name}.{timeMax}

where:
* {slot} is a single-digit slot number.
* {pin} is a single-digit input pin number 0 .. 7.
* {hi} is the digitalHigh threshold
* {lo} is the digitalLow threshold
* {timeDelta} is the minimum time that must elapse between samples
* {name} OPTIONAL - an up-to-eight character name string
* {timeMax} OPTIONAL - how often a sample is forced to be recorded regardless

All other characters (the dots, the 'n=' and the 'd') are literal.

If you don't wish to override the built-in timeMax you may omit it. If you aren't using the names feature you may omit the name (you MUST specify a name, however, if you want to set the timeMax; the parsing is purely sequential/positional)

So, for example, entering this into your browser window:

    http://monitor/p?n=0.d.2.925.850.500.basement.36000000

would program slot 0 to operate in DIGITAL mode, with the digitalHigh threshold being 925, the digitalLow threshold 850, and timeDelta 500 milliseconds. The name associated with this pin is "basement" and a sample is recorded every 36000 seconds (10 hours) no matter what (even if there has been no high/low transition during that time).

    ANALOG FORMAT PROGRAMMING
    n={slot}.v.{pin}.{valDelta}.{timeDelta}

blah blah XXX not done documenting yet obviously XXX

State information is stored per-program, so each program operates independently. So it works just fine if you want two separate programs to monitor the same pin for some reason. HOWEVER note that the log is only recorded per-pin, so you (probably) won't be able to tell which particular program triggered a specific data log entry for a pin.

Finally, note that the time recorded in the log is in ticks of 128msec but the times used in these instructions are in msecs. The program will operate at the msec granularity but the timestamp data you see will only have 128msec granularity (i.e., if you set it to trigger every 50msec no matter what, it will in fact trigger but you will end up with multiple sample points with an identical 128msec granularity time stamp. They will still be in time order of course.
