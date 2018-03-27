This page describes the behaviour of previously confirmed sequence commands when new commands are inserted.

Sequence may look like:
<pre>
AN A PD B
AN B SL 220
AN B PD C
AN C PD D
AA 80 SL 250
AN C SL 190
</pre> 


Modifications:

<code>PD / H / FH</code>
- deletes all commands in "route" list of <code>AN->?</code>, <code>?->FH/PD/H</code>

<code>CM/DM</code>
- deletes all <code>?->CM/DM</code>

<code>SL/SM</code>
- deletes all <code>?->SL/SM/SR</code>

Modifications II:
<pre>
AN A PD B
AN B SL 220
AN B PD C
AN C PD D
AA 80 SL 250
AN C SL 190
</pre> 

<code>AA -> PD/FH/H</code>
- deletes all <code>?->FH/PD/H</code> commands (except connected following ones), however not when inserted, but when applied
<code>AA -> ? (other)</code>
- deletes nothing

<code>AN -> PD/FH/H</code>
- deletes all following commands from the same navaid

<code>AN -> CM/DM</code>
- deletes all CM/DM consequences higher than current
