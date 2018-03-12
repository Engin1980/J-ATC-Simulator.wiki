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

Consequence-part contains a set of commands which will be executed when a condition is fulfiled. Consequence part can contain a set of multiple commands. 

## Conditional command in consequents
There may happen that the consequent part may contain also another conditional command, like
<pre>
CSA203 DM 50 PD ERASU AN ERASU TR 150 DM 40 AA 40 TR 210 C I 24
</pre>
... saying that "CSA 203, descend to 5000ft, proceed direct to ERASU, when passing ERASU turn right to heading 150 and descend to 4000ft. When passing 4000ft turn right to heading 210 and at the same moment you are cleared for ILS I approach runway 24".
It is important that the command is firstly processed as sequences:
1. CSA203 DM 50 PD ERASU
2. CSA203 AN ERASU TR 150 DM 40 AA 40 TR 210 C I 24

The complex 2. command is decomposed at the moment when ERASU is reached, to:
2.a. CSA203 TR 150 DM 40
2.b. CSA203 AA 40 TR 210 C I 24

And again, when CSA203 descends to altitude 4000 ft, the last sequence is processed
2.a.i CSA203 TR 210 C I 24

That means that every conditional commands makes all the rest of the command line as a consequent.



# Sequence commands
Sequence commands are an extension of conditional commands. They are based on the specific command T - "then", which relates to the previous command in a sequence line and converts it into the condition commands. For example
<pre>
CSA203 PD LOMKI T PD ERASU
</pre>
has a meaning "CSA203, proceed to LOMKI, then proceed to ERASU" and is decomposed internally into
<pre>
CSA203 PD LOMKI AN LOMKI PD ERASU
</pre>
which has the same meaining "CSA203, proceed to LOMKI, when passing LOMKI proceed to ERASU".

The then command (T) can and must be used only when preceeding command is PD (proceed direct), CM/DM (climb/descend) or SE/SL/SM commands (speed exact/less/more), or aircraft will refuse the whole command line.

Note that the order of the commands is important. The following two commands has significantly different meaning:
<pre>
CSA203 PD LOMKI DM 50 T PD ERASU
</pre>
or
<pre>
CSA203 DM 50 PD LOMKI T PD ERASU
</pre>
The first line says "CSA203 proceed direct to LOMKI, descend to 5000ft and then, when passing 5000ft proceed to ERASU"
, but the second line says "CSA203 proceed direct to LOMKI, descend to 5000ft and then after LOMKI proceed to ERASU".

Finally, complex example:
<pre>
CSA 203 PD LOMKI T DM 50 PD ERASU T TR 330 DM 40 T TR 210 C I 24
</pre>
"CSA 203, proceed direct to LOMKI, then descend to 5000ft and proceed direct to ERASU, after ERASU turn right to 330 and descend to 4000 ft and when passing 4000ft turn right to heading 210 and you are cleared to ILS approach runway 24.