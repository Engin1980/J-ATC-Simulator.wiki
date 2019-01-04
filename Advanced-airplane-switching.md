# Advanced airplane switching

In advanced airplane switching, it is possible to adjust the departure/arrival routing for departures and arrivals. This page explains, how to adjust preset routing for arrival or departing planes.

## Explanation
When an arrival approaches the airport, CTR atc will assign it a runway, where it is expected to land, and an arrival route. This runway and route are assigned according to the current runway in use. However, sometimes it is possible to assign different runway to land (e.g. if more parallel runways are in use, or if more runways are available for the specific kind of the airplane) or to assign a different route. Moreover, it is possible to omit the route and use simple vectoring for incoming planes.

Similarly, TWR atc will assign a runway and standard departure (SID) for departure according to the current runway(s) in use. Again, it is possible to change this runway according to the current traffic situation.

Note that this procedure is only avilable when a plane is being transfered from CTR to APP atc, or from TWR to APP atc.

## Procedure

In a standard switch procedure, an atc sends a request to APP looking like:


`LKPR_TWR: 0129 (CSA 1023) via 24/DOBEN2A to you`

Then, APP atc confirmation response is:

`-0129`