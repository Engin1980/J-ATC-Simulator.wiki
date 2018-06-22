Welcome to the J-ATC-Simulator wiki!

[[images/demo.jpg]]

**J-ATC-Simulator** is in Java implemented simulator of approach air traffic controller. It should be a quite complex simulation including airplane switching, full holding support, complex command support -- all this in comparison with lite and easy-to-play ATC simulating games.

At this wiki, you can aim at two different areas:

* J Atc Simulator manual (for users)
* [J Atc Simulator implementation documentation (for developers)](Implementation-details)
Both are under construction now. For more info, look at the navigation menu on the right side.

## Features
### Implemented
* Switching from CTR -> APP -> TWR for arrivals or back from departures.
* Landings under TWR control, go-arounds.
* Landings in bad weather, unstabilized or lost visual contact -> go around.
* Holding over fixes, including published holds. All three entering patterns supported.
* IAS vs GS simulation, wind effect.
* Complex commands with conditions (eg. _when passing fix, descend and go to another one_).
* FL100 airplane 250kts speed restriction
* Modularity - areas, airports, traffic, radar display settings in XML files, configurable, extendable.
* Separation checking
* Real weather downloading
* Emergencies
* Runway closing for checks/snow removal
* Diverts

### Scheduled
* Parallel runway/multi-runway support
* Statistics and scoring (partially done)
* Weather (storms) effects & avoiding

### Download

Go to the [releases](https://github.com/Engin1980/J-ATC-Simulator/releases) page to get the newest release.