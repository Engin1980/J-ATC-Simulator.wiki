This page describes how a conditional command can be created or how multiple commands can be joined in a sequence. It expects that the reader is familiar with the command syntax.

# Conditional commands
Conditional commands are used to define a command which will be performed when some condition is met - e.g.:
<pre>
CSA203 AN DONAD DM 50 SL 220
</pre>
CSA203, after reaching navaid DONAD descend FL50 and adjust speed to less than 210kts.

The conditional command consists of three parts
<pre>
{flight-number} {condition} {consequences}
</pre>
Flight number defines a flight callsign, as usual.

Condition-part defines a condition to be met to consequences be processed. There are three conditions available:
* when a fix is reached - using command AN {fix-name}, e.g.:
<pre>
CSA203 AN LOMKI PD ERASU DM 50          -- CSA 203, when passing LOMKI fix, proceed to ERASU fix and descend to FL 50
</pre>
* when an altitude is passed - using command AA {altitude}, e.g.:
<pre>
CSA203 AA 110 PD VOZ CM 170          -- CSA 203, after altitude 110 proceed to VOZ and climb to FL 170
</pre>
* when a speed is reached - using command AS {speed}, e.g.:
<pre>
CSA203 AS 230 TR 330 DM 40          -- CSA 203, when reached speed 230kts, turn right to heading 330 and descend to 4000 ft
</pre>





# Principle
The main point of this function is the ability to join a set of commands into a sequence. Simple example:

<pre>
CSA203 PD ANAVA T DM 130 SL 250 PD 
</pre>