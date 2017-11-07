# ShortParser commands

_ShortParser_ is a current default parser used to parse commands ordered by user for Airplanes. This parser is also used to parse SID/STAR routing from the XML area file. 

To order a command/notification to a plane, enter plane's callsign and commands, all separated by spaces only (no commas, dots, etc.). Simple examples:

> EZY2034 DM 50

... means EasyJet 2034, descend and maintain FL 50 (see commands explanation below).

More complex example:
> EZY2034 RC PD LOMKI DM 50 SL 220

... means Easyjet 2034, I have radar contact of you, proceed directly to fix LOMKI, descend and maintain flight level 50, keep speed at most 220 kts.

All following commands/notifications are case insensitive.

Current available commands are:

**heading**

* FH ### - turn to exact heading
* TL ### - turn left to heading
* TR ### - turn right to heading

**altitude**

* MA - maintain current altitude
* CM - climb to altitude or flight level (value is always entered as FL, even if under transition altitude, eg. CM 20 means climb to 2000ft)
* DM - descend to altitude or flight level (see remark in CM command)

**speed**

nothing

Current avilable notifications are:
* rc - to confirm radar contact.