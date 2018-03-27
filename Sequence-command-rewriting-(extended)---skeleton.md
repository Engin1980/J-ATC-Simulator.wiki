This page describes the behaviour of previously confirmed sequence commands when new commands are inserted.

Sequence may look like:
<pre>
"route":
AN A PD B
AN B SL 220
AN B PD C
AN C PD D
"ext":
AA 80 SL 250
AN C SL 190
</pre> 


Modifications:

<code>PD / H / FH</code>
- deletes all commands in "route" list of AN->?, ?->FH/PD/H

<code>AA xxx</code>
