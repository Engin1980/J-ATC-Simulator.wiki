# Airplane commands

There can be different languages used to parse commands from a user. Now, _ShortParser_ is a current default parser used to parse commands ordered by the user for airplanes. This parser is also used to parse SID/STAR routing from the XML area file. 

## How to enter a command

To order a command/notification to a plane, enter plane's callsign and commands, all separated by spaces only (no commas, dots, etc.). Simple examples:

<pre> EZY2034 DM 50 </pre>

... means EasyJet 2034, descend and maintain FL 50 (see commands explanation below).

More complex example:
<pre> EZY2034 RC PD LOMKI DM 50 SL 220 </pre>

... means Easyjet 2034, I have radar contact of you, proceed directly to fix LOMKI, descend and maintain flight level 50, keep speed at most 220 kts.

All following commands/notifications are case insensitive.

To identify a plane you can also use a callsign shortcut, last 3/4 digits/characters of the callsign without a company prefix. Example:

<pre> EZY5495 .... </pre>
<pre> 5495 .... </pre>

This shorcut can be used only if there are no two airplanes with different company and equivalent number as it is not then possible to distinguish between called planes.

## Available commands and notifications

Commands are items used to order a plane to do something. Notification is only an information passed to a plane.

### Commands

**Heading / directs**

Heading commands are always followed by heading values as a three-digit value.

* FH {three-digit-value} - turn to exact heading
* TL {three-digit-value} - turn left to heading
* TR {three-digit-value} - turn right to heading
* PD {navaid-name} - proceed direct to navaid (and abort all other routing, including SID/STAR/transition orders)
* SH {navaid-name} - take a shortcut to the navaid (and then continue on your current routing, used to shortcut SIDs/STARs)

<pre> EZY5495 TL 230 </pre>
<pre> EZY5495 PD LOMKI </pre>

**Altitude**

Altitude values are always entered in hundred feet. The entered value is automatically converted in the meaning of altitude/flight level. A user has not to deal with this conversion.

* MA {integer-value} - maintain current altitude
* CM {integer-value} - climb to altitude or flight level
* DM {integer-value} - descend to altitude or flight level (see remark in CM command)

<pre> EZY5495 DM 50 </pre>

**Speed**

Speed values are entered as an integer value in knots.

* SE {integer-value} - achieve and keep the ordered speed
* SM {integer-value} - keep speed at most the ordered value
* SL {integer-value} - keep speed at least the ordered value
* SR - resume own speed (used to cancel previously ordered speed by Atc or STAR/transition).

<pre> EZY5495 SM 210 </pre>
<pre> EZY5495 SR </pre>

**Contacting other ATCs**

Contacting another ATC can be ordered to an airplane only after its switching has been previously confirmed by the other ATC.

* CC - contact center (CTR)
* CT - contact tower (TWR)

> EZY5495 CT </pre>

**Approach clearance**

Approach clearance can be given according to a runway in use and to an available kind of approach supported by the runway equipment.

* C {kind} {runway} - gives airplane approach clearance and allow the airplane to follow the approach path.  For {kind} explanation see following paragraph. Runway designator is simple runway character marking.

There are following kinds of approach:
* I - ILS cat I
* II - ILS cat II
* III - ILS cat III
* G - GPS-based approach
* V - VOR-based approach (typically VOR-DME)
* R - runway visual approach

<pre> EZY5495 C I 24  </pre>
<pre> EZY5495 C III 24 </pre>
<pre> EZY5495 C R 24 </pre>

**Holding**

For holding you can use either published holds specified in Area XML file, or own holding patterns. Aircraft is holding until new heading or proceed-direct command is ordered.

* H P {navaid-name} - hold over specified navaid as published in Area XML file.
* H {navaid-name} {three-digit-heading} {turn-direction} - hold over a specified navaid with specified inbound heading. Turn direction can be left (L) or right (R).

<pre> EZY5495 H P ERASU </pre>
<pre> EZY5495 H ERASU 290 L </pre>

## Notifications
Current avilable notifications are:
* RC - to confirm radar contact after ATC switch. Airplane without confirmed radar contact refuses to follow orders.

<pre> EZY5495 RC </pre>