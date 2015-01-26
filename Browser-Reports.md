# Reading Data with a Browser
The sensor implements a web server. Assuming your arduino's hostname is "monitor", then the following URLs are available:

* http://monitor - will display an overall report.
* http://monitor/help - displays a help screen.
* http://monitor/0 - displays a report for pin 0. Works for pins 0 through 7.
* http://monitor/v0 - Reads the current value of pin 0 and displays it. Works for pins 0 through 7.
* http://monitor/m - displays a memory report.
* http://p - displays the program table.

In addition to the display commands, several administrative functions can be invoked via browser access. See [Administration](https://github.com/outofmbufs/arduino-datamon/wiki/Administration) and [Programming](https://github.com/outofmbufs/arduino-datamon/wiki/Programming-Interface).