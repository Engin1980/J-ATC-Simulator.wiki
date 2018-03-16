# System commands

System commands are entered into the standard input line. They affect system behaviour. They are always prefixed by <code>?</code>. Available commands are:

* <code>?</code> - prints a commands syntax using the current parser. Example: <code>?</code>.
* <code>TICK {value}</code> - sets simulation speed. {value} is a number defining how long took one second in simulation in real life miliseconds. E.g.: <code>?TICK 200</code> will set simulation speed such that one simulation second lasts 200 real-life miliseconds.
* <code>METAR</code> - will print current weather report. E.g.:<code>?METAR</code>
* <code>REMOVE {code}</code> - will delete an airplane from the simulation. This is used when mostly in the cases of bugs, when an airplane has unpredicted behavior and/or cannot be controlled. Note that airplane is adressed via its code, not callsign. Note also that there is no confirmation question, so use this command carefully. Example: <code>?REMOVE 2042</code>.
