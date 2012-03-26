The Modular Python Bitcoin Miner is a very flexible mining software written in Python, aiming to unify the frontend of FPGA-based mining hardware.

## Features

* Runs on Python 2.6+ / 3.0+
* Very flexible, to allow for all kinds of weird mining hardware and future mining pool protocols
* Multi-pool support (load balancing or failover, configurable)
* Multi-worker support
* Worker hotplug support
* Web interface
* All UI functions available through JSON API
* Can easily handle clusters of tens of gigahashes, dependinding on the board type

## Supported devices

* Simple RS232-based interface, as a starting point for interface developers
* X6500 FPGA mining board (no need for D2XX driver!)
* Icarus board
* ZTEX boards
* Butterfly Labs (BFL) BitFORCE Single
* ...more to follow!
* Feel free to implement your own one!
* Board vendors: Contact [TheSeven](https://bitcointalk.org/index.php?action=profile;u=15929) with an offer (e.g. a board for testing) if you want your board to be added!

## Screenshots

![MPBM v0.1.0 screenshot](http://i.imgur.com/jBi2a.png?1)

([Large version](http://i.imgur.com/jBi2a.png))

## News

* 2012-03-26: v0.1.0beta released
* 2012-03-22: Testing branch almost ready to be released for production use
* 2012-03-21: Added ztex board support to testing branch
* 2012-02-09: Added experimental support for Icarus board
* 2012-02-06: Initial public beta release (v0.0.4beta)

## Documentation / Howtos

* Coming soon...

## Download / Source code

* [Master branch on github](https://github.com/TheSeven/Modular-Python-Bitcoin-Miner)
* Packaged releases:
 * [Hosted on Wuala:](https://www.wuala.com/theseven/mpbm-releases/?key=PxlJ9f779gSC)
  * [mpbm-v0.1.0beta.zip](https://content.wuala.com/contents/theseven/mpbm-releases/mpbm-v0.1.0beta.zip?key=PxlJ9f779gSC&dl=1) (Core package, platform independent)
  * [windows-runtime-v0.1.0beta.zip](https://content.wuala.com/contents/theseven/mpbm-releases/windows-runtime-v0.1.0beta.zip?key=PxlJ9f779gSC&dl=1) (If you don't want to install Python on Windows)
 * [Hosted on MediaFire:](http://www.mediafire.com/?7ufqwl98lgv74)
  * [mpbm-v0.1.0beta.zip](http://www.mediafire.com/?8267yf1ay41ps6y) (Core package, platform independent) 
  * [windows-runtime-v0.1.0beta.zip](http://www.mediafire.com/?9t3lb85xlvbtr8j) (If you don't want to install Python on Windows)

## Getting help

* IRC channel [#mpbm on irc.freenode.net](http://webchat.freenode.net/?channels=mpbm)
* [Bitcointalk.org forum thread](https://bitcointalk.org/index.php?topic=62823.0)

## Donations

* Donations to 18NjWHVHLxcDuuJSyvd2K6hHbo2yTNsLYQ are gratefully accepted 
* Or, even better, donate a small share of your mining power to the MPBM authors by leaving the demo pool entries in the default configuration file enabled