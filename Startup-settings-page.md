This page describes the startup settings window, which affects the startup settings for the simulation.

The page consists of the shared *Source XML files* panel and three tabs panel.

## Source XML files panel
[[images/startupA.jpg]]

The *Source XML files* panel is used to load XML files later used to define startup settings. They are four main files:
* **Area XML file** - defines file containing area used in the simulation. Area specifies the airports, which can be later selected.
* **Company fleets XML file** - defines plane types used for specific companies.
* **Airplane types XML file** - defines known airplane types and their performance specifications.
* **Traffic XML file** - defines custom traffic flowing through the simulation.
* **Weather XML file** (in future) - defines custom weather sequence, which can be used in the simulation.

The button **Load XML files** is used to load all the files at once. It is not possible to load the files separately.

## Airport and Weather panel
(see the same image as above)
This panel is used to define the current simulation airport and customize the weather source.

* **Select airport** - this combo box offers the airports available for the simulation. When the window is displayed, the combo box contains the recently used airport. To see available airports, the area-xml-file must be loaded (see the previous section). Then, all available airports in the area are filled in the combo box.
* **Weather** - this block is used to choose the weather used during the simulation. The options are:
  * **use real weather continuously downloaded from the web** - when this option is selected, the weather is updated automatically in the background of the simulation run.
  * **Use XML defined weather** (in future) - when this option is selected, the weather is updated according the specification defined in the weather-xml-file (see the previous section).
  * **user-set weather** - when this option is selected, the fixed weather is used during the whole simulation time. 

The user can specify:
* wind direction - in the range 0-359. Ignored for calm wind.
* wind speed - wind speed in kts. Use 0 for calm wind.
* Visibility - defines horizontal visibility in meters.
* Cloud intensity - defines cloud intensity either by level (CLR/FEW/BKN/SCT/OVC) or in percentage 0-100%.
* Base altitude - defines cloud base altitude in feet.

The **Choose preset** combo box can be used to select predefined weather. The button **Download and use current** is used to download the current weather and set it as the fixed simulation weather.



