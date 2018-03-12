This page describes the content of a fleet file.

# The purpose of the file
This file defines the fleet of the airline companies. It is used when a traffic generator needs to generate a new random movement and needs to pick appropriate airplane type for the company.

# Syntax of the file

Generally, the syntax of the file caputers the companies and their fleet in the manner:
1. company
   1. fleet type
   1. fleet type
1. other company
   1. fleet type
   1. fleet type
1. another company
   1. fleet type
.. etc.

The XML syntax of the file is

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;fleets&gt;
  &lt;company icao="ICA"&gt;
    &lt;types&gt;
      &lt;type name="TPN" weight="WGH"/&gt;
      &lt;type name="TPN" weight="WGH"/&gt;
      &lt;!-- more types --&gt;
    &lt;/types&gt;
  &lt;/company&gt;
  &lt;company icao="CIA"&gt;
    ...
  &lt;/company&gt;
  &lt;!-- more companies --&gt;
&lt;/fleets&gt;
</pre>
The meaning of placeholders:
* ICA is three digit icao code of the company
* TPN is the standard type reference name (e.g. A319, B747, etc.) 
* WGH is the integer numeric weight of the type. The higher the value, the more probably the type will be selected. We suggest write here a count of airplanes of the specified kind in the company. 

This data can be e.g. extracted from [Airfleets avaition](http://www.airfleets.net/home/ web) web.

# Example
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;fleets&gt;
  &lt;company icao="EZY"&gt;
    &lt;types&gt;
      &lt;type name="A319" weight="99"/&gt;
      &lt;type name="A320" weight="98"/&gt;
    &lt;/types&gt;
  &lt;/company&gt;
  &lt;company icao="CSA"&gt;
    &lt;types&gt;
      &lt;type name="A319" weight="7"/&gt;
      &lt;type name="A330" weight="1"/&gt;
      &lt;type name="ATR42" weight="3"/&gt;
      &lt;type name="ATR72" weight="5"/&gt;
    &lt;/types&gt;
  &lt;/company&gt;
&lt;/fleets&gt;
</pre>