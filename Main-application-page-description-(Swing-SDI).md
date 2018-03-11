JAtcSim supports multiple user interface layouts, as it has an extendable model. However, now only two are implemented, SDI and MDI models. Here SDI model is described.

The main page in SDI layout looks like this:
[[images/mainPage.jpg]]

The screen is divided into four sections:
* A - the main section of the radar screen
* B - the current flight strips
* C - the scheduled flights
* D - some statistics (in development)

## Main radar screen
On the top of the screen, there are buttons to adjust visible items in the radar.
In the middle, the radar situation is presented. The airplanes are captured in different colors depending on their state and responsible ATC.
On the bottom, there is a very important *command line* where a user can enter commands for airplanes. This is the main tool used to drive the aircraft.

The aircraft information again depends on the aircraft state and responsible air traffic controller. For approach, visible information are callsign, altitude, altitude derivation, target altitude, squawk and airplane type, like:
<pre>
EZY 5495
056↑080 247
1203 A319
</pre>
That means EZY 5495 is climbing (arrow ↑) through FL56 to FL80, the current indicated sped is 247kts, squawk (used when hanging off to another controller) is 1203 and airplane type is Airbus A319.

There are also messages visible on the main radar screen. There are four types of messages:
* time - in the top left corner
* messages from airplanes - in the bottom left corner
* messages from other atcs - in the bottom right corner
* system messages - in the top right corner

## Flight strip panel
In this panel there are information about all active flights in the area. The background color indicates responsible atc.

The displayed information are:
<pre>
{Callsign}  {arr/dep} {route}
{Airplane type and category} {current}{up/down}{target altitude}
{squawk} {heading}//{indicated speed}
</pre>

For example, in the aforementioned image:
<pre>
AUA 08QJ   ▲ VOZ1A
A319 (C)   069↑170
0357       245 // 250 kts
</pre>
... means that flight AUA 08QJ is a departure (▲ symbol) via VOZ1A route. It is Airbus A319 airplane of category (C), currently passing FL69 climbing(↑) to FL170. Squawk of the flight is 0357, current heading is 245°, current IAS speed is 250kts.

## Scheduled flights
Scheduled flighs panel is on the right. It shows following information:
<pre>
{callsign} {airplane-type} {arrival/departure}
{on-screen-time} {delay-in-minutes}
</pre>

## Stats panel
Statistics panel is on the bottom right side of the screen. It is under development, so following layout information may be out of date. However, displayed information is:
* Seconds elapsed in game
* How log takes it to recalculate the simulation. This value should be < 1, as game is evaluated every second. It is only for testing purposes to see how complex the background computation is and if the optimalization is needed :-)
* Number of served planes - departures/arrivals/total
* Movements per hour - departures/arrivals/total. Value is increased when airplane stopped on the runway (arrivals) or is no more served by centre atc (departures).
* Max planes in game - departures/arrivals/total
* Current number of planes in game - departures/arrivals/total
* Max planes in control under player (that is approach atc) - departures/arrivals/total
* Current number of planes in control under player - departures/arrivals/total
* Number of planes at the holding point (ready for departure) - current/maximum
* Time how long the planes are waiting on the holding point - mean/maximum