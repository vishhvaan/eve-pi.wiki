The EVE web interface has several tabs that perform different functions.
The functions of the tabs are as follows:

1.  Pump control – This tab allows users to turn on specific pumps of
    specific morbidostats connected to the circuit board. The ‘EVE \#’
    field allows users can select multiple devices simultaneously by
    entering a comma separated list (i.e: 1,2,3) or using the text “all”
    to select all the enabled morbidostat systems. Users are able to
    input time and the pump type (e.g.: media and drugs alone). The
    program relies on the configuration file to find the hardware
    addresses of the morbidostats. If the morbidostat is disabled in the
    configuration file, the program will not activate the pumps for the
    system. This is a safety mechanism that prevents activation of
    mis-configured pumps.

2.  One of the main functions of this program, in the context of the
    EVE, is sterilization of the silicone tubes prior to the experiment.
    When reservoirs of 10% bleach and 70% ethanol are connected to the
    pumps, this program can be run to pump fluid through the tubes,
    cleaning it prior to the exposure to media during the experiment .
    Instructions for these steps are detailed below.

3.  Fan Control – This tab allows users to toggle power to specific or
    multiple fans.

4.  Morbidostat Experiment – This tab runs the experiment on multiple
    morbidostat based on the configuration file.

5.  Configuration Editor – This tab runs the editor for the
    configuration file. Users can view the configuration file and edit
    specific keys. This program offers an alternative for users who are
    not familiar with the Linux terminal and don’t want to use SSH to
    edit the configuration file.

6.  PD Test – This tab tests the functionality of the LED and
    photodiodes of specific or multiple morbidostats. Users have the
    ability to modify the time between queries and number of times each
    PD is queried. This program can be used to test the circuit and
    debug the setup.

7.  Pumps and LED Off – This tab turns off all the pumps and LED in all
    the morbidostats. This program provides a method to stop pumps or
    LED activity before the original program finishes running. In the
    event of an error, this program can also be used to an efficient way
    to halt the pumps the LED.

8.  Resource Viewer – This tab displays system statistics for the Pi,
    including real-time CPU and memory usage.

9.  Pi Power Control – This tab allows users to restart or power off the
    Pi.

After the experiment is begun, the live plotting interface is
automatically deployed after the first set of data is written to the
file (approximately 1 minute after the experiment starts). To visit the
live plotting interface, users edit the web address based on the address
of the web interface by adding the port 8050. For instance, if the users
accessed http://localhost for the web interface, the live plotting
interface can be found at <http://localhost:8050>. If the users accessed
the device by the hostname or the IP address, the same rule applies
(e.g.: <http://eve.ccf.org:8050> if the web interface is found at
<http://eve.ccf.org>)

The live plotting interface can be navigated with the tabs at the top of
the website. Every time the web page is refreshed, the Dash server
processes the data from the output file and displays the most recent
data. This *ad hoc* method of processing data for graphing proves to be
less of a computational burden on the Pi compared to a strategy where
data is processed on a regular basis. The first tab provides an overview
of all the data while the other tabs (Pumps, Drug Concentration,
Threads, and others) provide focused comparisons of specific data types.
Users can select specific culture vials to compare in the second row of
tabs.

![Web Interface](WebInterface.png)
