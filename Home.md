Welcome to the hcal_control wiki!

Most of these scripts will be turned into GUIs through Ignition, as has already been done for the HCal low-voltage.

Generally speaking, you use the scripts in the following order:

0. Racks 3B4, 2E2, and 2W2
(Ignition) Open the Visual_Client_Launcher and open the sPHENIX_Global_Interlocks App. Use it (for the time being), to turn on the racks (go to the "Rack Menu," click on a rack, and click "Turn On."). This function is soon to be migrated to an Ignition-like control framework, so that Ignition can be read-only.

Note that sometimes, but not all, the conditions of Rack 3B4's shutdown require that the "On/Off" bumper on the high-voltage control module (MPOD) must be bumped towards "on" to start networking.

1. "/hcallv/"
(Ignition) Open the Visual_Client_Launcher and open the HCal_Low_Voltage App. Then click on the sectors you wish to turn on.
(Manually) "allon.py" turns on all the low-voltage to the sectors' interface boards. They're ready for work after 15s-30s.

2. "/mpod/"
(GUI) Go to "/pympod/" and start the control GUI. Load in a particular text file for the voltages, start the mainframe, and start up the SiPMs!
(Manually) Start the mainframe with "./hvcontrol_1008_64ch.bin mainframe on", which loads the text file linked by "mpod_voltage.txt", which is usually "mpod_voltages_correct.txt". Start the high-voltage with "./hvcontrol_1008_64ch.bin channel on all".

3. "/control/"
Use the scripts in this directory to change the pulsers' pulse-width, get sector information like temperature and leakage-current and PIN diode readings for the LEDs, set the LEDs, set up the charge-injection test pulse, etc.

4. Data Acquisition
This is beyond the scope of controlling the detectors themselves. We're using "gtm02" to take data independent of the rest of the detector for testing, calibration, and commissioning purposes. From daq01, ssh into gtm02, and start the DAQ! You can use pmonitor to view runs as they run, or use Fun4All to look at data that's been taken.

Enjoy!