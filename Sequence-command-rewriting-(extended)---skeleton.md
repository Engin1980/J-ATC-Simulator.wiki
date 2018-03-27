This page describes the behavior of previously confirmed sequence commands when new commands are inserted.

Sequence may look like:
<pre>
"rt":
AN A PD B
AN B SL 220
AN B PD C
AN C PD D
"ex":
AA 80 SL 250
AN C SL 190
</pre> 


Modifications:

* "rt" commands do not affect others

<table>
<tr>
<th>No.</th>
<th>Source</th>
<th>Command</th>
<th>Sequence "tr" effect</th>
<th>Sequence "ex" effect</th>
</tr>

<tr>
<td>1.</td>
<td>rt</td>
<td>any</td>
<td>remove all previous route commands</td>
<td>
none
</td>
</tr>

<tr>
<td>2.</td>
<td>-</td>
<td>PD/FH/H</td>
<td>delete all</td>
<td>
delete ?->PD/FH/H<br/>
delete AN->?
</td>
</tr>

<tr>
<td>3.</td>
<td>-</td>
<td>SH</td>
<td>delete all before shortcut point, apply alti/speed restritions immediatelly</td>
<td>
delete ?->PD/FH/H<br/>
delete AN->?
</td>
</tr>

<tr>
<td>4.</td>
<td>-</td>
<td>CM/DM</td>
<td>none</td>
<td>
delete ?->CM/DM higher than value (for app)
</td>
</tr>

<tr>
<td>5.</td>
<td>-</td>
<td>SL/SM</td>
<td>
delete ?->SL/SM higher than value (for app)
</td>
<td>
delete ?->SL/SM higher than value (for app)
</td>
</tr>

<tr>
<td>6.</td>
<td>-</td>
<td>SR</td>
<td>
delete ?->SL/SM<br/>
add all consequences from following AS->? to previous command
</td>
<td>
delete ?->SL/SM/SR
</td>
</tr>

<tr>
<td colspan="4">
<hr />
</td>
</tr>

<tr>
<td>7.</td>
<td>ex</td>
<td>PD/FH/H</td>
<td>
delete all
</td>
<td>
none
</td>
</tr>

<tr>
<td>8.</td>
<td>ex</td>
<td>SH</td>
<td>
delete all before shortcut point, apply alti/speed restritions immediatelly
</td>
<td>
none
</td>
</tr>

<tr>
<td>9.</td>
<td>ex</td>
<td>CM/DM</td>
<td>
none
</td>
<td>
delete ?->CM/DM higher than value (for app)
</td>
</tr>

<tr>
<td>10.</td>
<td>ex</td>
<td>SL/SM</td>
<td>
none
</td>
<td>
delete ?->SL/SM faster than value (for app)
</td>
</tr>

<tr>
<td>11.</td>
<td>ex</td>
<td>SR</td>
<td>
delete ?->SL/SM<br/>
add all consequences from following AS->? to previous command
</td>
<td>
delete all ?->SL/SM/SR
</td>
</tr>

</table>

1) <code>PD / H / FH</code>
- deletes all commands in "route" list of <code>AN->?</code>, <code>?->FH/PD/H</code> of different context

2) <code>CM/DM</code>
- deletes all <code>?->CM/DM</code> higher (for apps) or lower (for deps) than current

3) <code>SL/SM</code>
- deletes all <code>?->SL/SM/SR</code> faster (for apps) or slower (for deps) than current. SR are retained.

4) <code>SR</code>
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
