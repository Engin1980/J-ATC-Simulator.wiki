This page describes basic syntax rules when sending messages.

# Three kind of messages
There are three kinds of messages which can be passed via text field at the bottom of the radar:
* messages for airplanes,
* messages for ATCs,
* system messages.

Messages for airplanes are commands for airplanes advising e.g. altitude, speed, navigation changes or other requests. Messages for airplanes begins allways with the full callsign, or the callsign number of addressed airplane, e.g.:
<pre> 
EZY5403 ....
5403 ....
</pre>
For more information about sending messages to airplanes see [Plane communication](ShortParser-commands).

Messages for ATCs are represented by communication with other ATCs about airplanes responsibility switching, runway info and other requests. Messages for ATCs begins with:
* <code>-</code> (minus char) immediatelly followed by the message, if message is for the Tower ATC, or
* <code>+</code> (plus char) immediatelly followed by the message, if message is for the Center ATC, e.g.:
<pre>
+7539
-1039
</pre>
For more information about sending messages to ATCs see [ATC communication](ATC-communication).

System messages are messages processed by system typically used to adjust the view or the simulation run, like simulation speed, pausing/resuming run, a definition of command shortcuts or other. System messages always begin with <code>?</code> (question mark char) immediately followed by the message text, e.g.:
<pre>
?METAR
?TICK 500
</pre>
For more information about sending system messages see [System communication](System-commands).

# Entering messages
Messages are entered via text field at the bottom of the radar screen. 

All messages are **case-insensitive** and automatically converted to upper case if necessary. Therefore, if there is a documented message like "Enter the command <code>PD</code>, you may also enter <code>pd</code>, <code>pD</code> or <code>Pd</code>.

Messages are **trimmed** from the left and right, so you may enter any number of spaces before or after the commands. Moreover, **sequencies of two or more spaces are converted into single space** if necessary. So if you enter <code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;548&nbsp;&nbsp;&nbsp;PD&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VOZUM&nbsp;&nbsp;&nbsp;&nbsp;DM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;170&nbsp;&nbsp;&nbsp;</code>, it will be converted to <code>548 PD VOZUM DM 170</code>. However, if command requests a space delimiter in its syntax, the space is (obviously) not added. So you cannot shorten command <code>DM 170</code> to <code>DM170</code>.