The Modular Python Bitcoin Miner is a very flexible mining software written in Python, aiming to unify the frontend of FPGA-based mining hardware.

## Features

* Runs on Python 2.6+ / 3.0+
* Very flexible, to allow for all kinds of weird mining hardware and future mining pool protocols
* Multi-pool support (load balancing or failover, configurable)
* Multi-worker support
* Worker hotplug support
* Curses-based console UI
* Configured through Python configuration file
* Can easily handle clusters of tens of gigahashes, dependinding on the board type

## Supported devices

* Simple RS232-based interface, as a starting point for interface developers
* X6500 FPGA mining board (no need for D2XX driver!)
* Icarus board
* ...more to follow!
* Feel free to implement your own one!

## News

* 2012-02-09: Added experimental support for Icarus board
* 2012-02-06: Initial public beta release (v0.0.4beta)

## Download / Source code

* [Master branch on github](https://github.com/TheSeven/Modular-Python-Bitcoin-Miner)

## Screenshots

![MPBM v0.0.4 screenshot](http://img715.imageshack.us/img715/5480/clipboardertemp34470a9d.png)

## Getting help

* IRC channel [#mpbm on irc.freenode.net](http://webchat.freenode.net/?channels=mpbm)
* [Bitcointalk.org forum thread](https://bitcointalk.org/index.php?topic=62823.0)

## Donations

* Donations to 18NjWHVHLxcDuuJSyvd2K6hHbo2yTNsLYQ are gratefully accepted 
* Or, even better, donate a small share of your mining power to the MPBM authors by leaving the demo pool entries in the default configuration file enabled