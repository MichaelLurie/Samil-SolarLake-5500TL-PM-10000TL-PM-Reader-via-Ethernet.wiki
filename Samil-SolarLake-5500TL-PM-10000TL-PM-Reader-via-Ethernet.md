Welcome to the Samil-SolarLake-5500TL-PM-10000TL-PM-Reader-via-Ethernet wiki!

The information provided on this page will allow you to get status-data from the Samil SolarLake-inverters via the ethernet-interface. In the repository you will find two examples how do use it in PHP and Python.

<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
<input type="hidden" name="cmd" value="_s-xclick">
<input type="hidden" name="hosted_button_id" value="HG48522LSP9ZS">
<input type="image" src="https://www.paypalobjects.com/de_DE/CH/i/btn/btn_donateCC_LG.gif" border="0" name="submit" alt="Jetzt einfach, schnell und sicher online bezahlen – mit PayPal.">
<img alt="" border="0" src="https://www.paypalobjects.com/de_DE/i/scr/pixel.gif" width="1" height="1">
</form>

Broadcast and keep alive
Software send the following package:
To port 60000: 55 AA 00 0C 01 00 00 00 00 07 00 00 00 00 01 13 
To port 1300:55 AA 00 40 02 00 0B 49 20 41 4D 20 53 45 52 56 45 52 04 3A 

The broadcast gets repeated every 5 seconds

Data exchange: Communication start
Inverter contacts from a port between 4090 and 4110 the software on port 60001
After the handshake the request gets sent to inverter on the port it was contacted from.

General data request (one time only)
Request:
55 AA 00 11 01 00 00 00 00 00 00 00 02 80 01 00 00 00 7A 02 0E 
Result:
55 AA 00 8B 01 00 00 00 00 03 Header
00 00 Free
03 80 01 00 00 00 7A 00 32 
20 20 37 30 30 30 VA Rating
53 4C 20 20 20 37 30 30 30 54 4C 2D 50 4D 
20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 20 Model Number
00 20 
53 61 6D 69 6C 50 6F 77 65 72 
00 20 20 20 20 20 20 20 20 20 20 20 20 
20 20 20 20 20 20 20 20 20 Producer
54 30 32 31 34 35 43 30 37 31
00 00 00 00 00 00 00 00 00 00 00 00 00 
00 00 00 00 00 00 00 00 00 Serial Number
56 32 2E 30 30 Softwareversion [COM]
20 
56 32 2E 30 30 Softwareversion [Master CPU]
20 
56 32 2E 30 30 Softwareversion [Slave CPU]
20 
15 85

Request status data (repetively):
55 AA 00 11 01 00 00 00 00 00 00 01 02 80 01 03 E8 00 4A 02 CA
Where bold is counter and last two bytes the checksum (not sure how it's done yet)

Result
55 AA 00 5B 01 00 00 00 00 03 Header
00 02 Counter 
03 80 01 03 E8 00 4A 02 
30 0C Today generations
65 10 CF 
00 46 PV Ampere 1 (*0.1 A)
00 47 PV Ampere 2 (*0.1 A)
08 BF PV input 1 
0C 16 PV input 2 
02 26 00 4A 08 EA 13 89 00 4A 
08 E1 Grid voltage (?)
13 89 Grid frequency ( / 100)
00 49 Grid current (?)
08 FC 
13 89 Amb Temp ( / 100)
00 00 76 F3 Total Generation
00 00 05 37 Running Time
04 CC 
00 00 13 B4 Output Power
00 01 
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0F 06 Checksum
