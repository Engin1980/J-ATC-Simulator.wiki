# Communication with other Air traffic controllers

A communication with other air traffic controllers (ATCs) is done using the same text field which is used to send commands to the airplanes. This communication is visible at the bottom-right corner of the radar screen.

So far the both-side communication is limited only to requesting/confirming airplanes between ATCs. Moreover, one-way communication from computer ATC to user ATC is done only as normal text messages without confirmation, like information about a change of a runway in use, stopping/resuming runway activity or other info.

## Switching an airplane to control (CTR) or tower (TWR)
To the CTR, an airplane can be switched only if it is departing and has achieved minimal requested altitude (this value is specified in Area XML file), typically over FL100. To the TWR, an airplane can be switched only if it arrival which is cleared for any kind of approach and established in it. 

Switching is done by entering command in form {prefix}{squawk}, where:
* "+" (plus symbol) - is a prefix used to communicate with CTR
* "-" (minus symbol) - is a prefix used to communicate with TWR

There is no space between prefix and squawk code. Example:

> +0192

> -1032

If the ATC confirms by a message that he is ready to accept the airplane switch, you can order to the airplane to change the frequency (see airplane commands).

## Accepting an airplane from control (CTR) or tower (TWR)
Control ATC is trying to switch a plane to you if it is arriving and had descended low enough. Tower ATC is trying to switch an airplane to you when it is ready to a departure. The airplane can depart upon you switch confirmation.

Information that any ATC is trying to switch an airplane to you is displayed including airplane squawk code and callsign. If you do not confirm switch request, it will be repeated.

To confirm the request, just use the syntax {prefix}{squawk}., where:
* "+" (plus symbol) - is a prefix used to communicate with CTR
* "-" (minus symbol) - is a prefix used to communicate with TWR

There is no space between prefix and squawk code. Example:
> +0192

> -1032

You can see that request to switch or switch confirmation is done using the same codes. The difference is given only by a current context.