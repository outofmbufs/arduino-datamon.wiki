# Reading Data with a Browser
The sensor implements a web server. Assuming your arduino's hostname is "monitor", then the following URLs are available:

* `http://monitor` displays an overall report.
* `http://monitor/help` displays a help screen.
* `http://monitor/0` displays a report for pin 0. Use `/1`, `/2`, etc for other pins.
* `http://monitor/v0` reads and displays the current value of pin 0 and displays it.
* `http://monitor/m` displays a memory report.
* `http://p` displays the program table.
* `http://j` displays the top-level JSON object. See [JSON](https://github.com/outofmbufs/arduino-datamon/wiki/JSON)

In addition to the display commands, several administrative functions can be invoked via browser access. See [Administration](https://github.com/outofmbufs/arduino-datamon/wiki/Administration) and [Programming](https://github.com/outofmbufs/arduino-datamon/wiki/Programming-Interface).