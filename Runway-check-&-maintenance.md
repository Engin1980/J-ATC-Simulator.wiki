This page describes how a runway check and maintenance is invoked and processed.

*Remark: Note that as all commands are send to the Tower ATC, they are prefixed with the "-" (minus) character. Sending this commands to the Center ATC has no effect.*

# Background mechanism
The Tower ATC keeps information about all active runways in the simulation and their scheduled maintenance. Maintenance can be common, scheduled cca every 4 hours, or nonstandard, invoked by weather (snow on the runway) or other issues (e.g. emergencies). When a runway maintenance is in progress, the runway is closed and no landings or departures are possible.

When the scheduled maintenance time is approaching (that is less than 30 minutes before the start), the Tower ATC will inform the Approach ATC about the latest possible time when the maintenance will start. The Approach ATC than adjusts the incoming traffic to the expected runway closure and confirms the Tower ATC that he is ready for the maintenance. When the Tower ATC obtains the maintenance confirmation, it will start the maintenance as soon as the situation allows (no arrivals/departures on the runway) - so before the announced scheduled time.

If the Approach ATC does not confirm the maintenance, the maintenance will start automatically anyway, at the announced time.

So, the Approach ATC has not to confirm the maintenance, but the confirmation allows him to affect the maintenance begin time.

# The procedure

When a maintenance is coming, the Tower ATC will inform the approach with the message like:
<pre> The runway 08R-26L has scheduled maintenance at 7:42 expected for 5 minutes. [EGKK_TWR] </pre>

From now, the Approach TWR can "force" the maintenance begin time by sending the command
<pre> -RWYCHECK DO 26L </pre>
... saying to the Tower ATC that he can "do" (= start anytime) the maintenance for the runway 08R-26L (08R or 26L can be used to refer to the runway 08R-26L).

Then the Tower ATC will confirm the "do" command by information that the maintenance will start as soon as possible when able:
<pre> Maintenance of the runway 08R-26L is approved and will start shortly. [EGKK_TWR]</pre>

The Approach ATC should no more send aircrafts on the approach as they may go around when the runway become closed.

Some seconds to minutes later the Tower ATC starts the maintenace:
<pre> Maintenance of the runway 08R-26L is now in progress. [EGKK_TWR]</pre>

While in maintenance, no aircraft can enter the runway. However, the Tower ATC **will still asks switching of departing airplanes**. They will then wait on a holding point until the runway is reopened.

Once the maintenance is closed and the runway is reopened, the message will be:
<pre>Maintenance of the runway 08R-26L has ended. [EGKK_TWR]</pre>

In the same time the new maintenance for the runway is scheduled and the Approach ATC will be informed about it 30 minutes before its beginning.

# Commands
There are 3 possible commands combinations allowed to be sent from the Approach ATC:
* <code>-RWYCHECK TIME</code> - to ask the Tower ATC about the time of the next scheduled maintenance for all active runways. When some runway is under a maintenance, the command will return the expected time of the end of the maintenance.
* <code>-RWYCHECK TIME 08</code> - to ask the Tower ATC about the time of the next scheduled maintenance for the specific runway (here 08-26). To designate the runway only one threshold must be used (so 08 or 26 for runway 08-26). When the runway is under the maintenance, the command will return the expected time of the end of the maintenance.
* <code>-RWYCHECK DO 08</code> - to inform the Tower ATC to start the scheduled maintenance of the specified maintenance as soon as possible in any time. The runway designator is mandatory here except the situation that the airport has only one active runway.