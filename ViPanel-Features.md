![](https://trello-attachments.s3.amazonaws.com/56766c75773d646357eb4562/640x517/370db7b3be576a9ae24b9e6bf3a9c76b/ViCase-Mini-IO-PCB.png)


# Features Overview
- Independent all time ATX Power Monitor with detailed reporting
   - Beep on ATX PSU Power Failure
   - Reporting to same PC during normal operation
   - Reporting to 2nd PC when debugging power supply
   - You need the [[ViPanel Accessories►USB to TTL Cable|ViPanel Accessories#usb-to-ttl]] to use this feature
- Accurate and responsive thermal sensor, independent from BIOS or OS
- 3 configurable fan outputs
   - each fan can be 3 pin or 4 pin fan option
   - 3 pin fan has LC filter to smooth PWM for silent fan operation
   - each 3 pin fan can be speed controlled
- Arduino Mini Pro compatible socket (DIP24W)
- 3 RGB LED Light Strip ports (4 Pin with key)
- PCB design in KiCAD, Open Source, published on GitHub
- Firmware in Arduino C, Open Source, published on Arduino Forum
- Option for Remote Power On/Off and Status LED via ViCase-Access
- One PCB, can be used in 4 Housing types:
   1. ViCase Tiny
   2. ViCase Mini
   3. ViCase Small
   4. Regular Desktop PC with 5.25" Bay: 5.25" Desktop PC Front Panel
- 3.5 mm Headset + Microphone Port with quality filter that removes the noise typically found in Desktop PC Audio Ports
- 4 Additional USB ports: 3 external, 1 internal
- Power On / Off Button
- Remote Control Option to set CPU target temperature and RGB LED Color and Pattern

# Connectors
## Inside Case
Connectors listed left to right:

1. **Power Switch:** 2 Pin Pin Header, no key. Connected to Mobo
2. **Analog Audio Port:** 2x5 Pin Header, Missing Pin Key. Connected to MoBo
3. **CPU Fan 3 Pin Fan:** 3 Pin Fan Connector. Wafer Key. For ViCase Use
4. **CPU Fan 4 Pin Fan:** 4 Pin Fan Connector. Wafer Key. For ViCase Use
5. **Chassis-1 3 Pin Fan:** 3 Pin Fan Connector. Wafer Key. For Desktop
6. **Chassis-1 4 Pin Fan:** 4 Pin Fan Connector. Wafer Key. For Desktop
7. **Chassis-2 3 Pin Fan:** 3 Pin Fan Connector. Wafer Key. For Desktop
8. **Chassis-2 Pin Fan:** 4 Pin Fan Connector. Wafer Key. For Desktop
9. **Thermal Sensor:** Mounted to base of CPU cooler
10. **Arduino TTL Port:** 5 Pin. No Key.
11. **Arduino GPIO Port:** 2 PWM and 3 Digital IO Ports
12. **USB-to-Mobo-1:** 2x5 Pin Header. Missing Pin Key. Connected to Mobo
13. **Arduino USB Port:** USB Host Port. Keyed. To connect to USB-TTL
14. **USB-to-Mobo-2:** 2x5 Pin Header. Missing Pin Key. Connected to Mobo
15. **ATX 4 Pin In:** Connect from 20 + 4 Pin ATX PSU cable connector
16. **ATX 4 Pin Out:** Connect to 20+4 pin ATX socket in MoBo
17. **Arduino Pro Mini Socket:** DIP 24 Wide
18. **Mounting Holes:** Three mounting screws, CGND connection
19. **LED Strip Port:** 4 Pin connector with key. Designed to crimp cable.
20. **LED Strip Port:** 4 Pin connector with key. Designed to crimp cable.
21. **LED Strip Port:** 4 Pin connector with key. Designed to crimp cable.
22. **HDD-LED:**  2 Pin Pin Header, no key. Connected to Mobo
23. **Remote Control Port:** Connect IR Remote control LED for Remote Control Option

## Panel Connectors
24. **Power LED**
25. **Power Button**
26. **Headset Audio Out** (Green)
27. **Headset Microphone In** (Pink)
28. **ViCase Access Port:** 4 Contact 3.5 mm Audio Port (Black)
29. **USB 2 Port**
30. **USB 2 Port**
31. **USB 2 Port**

## Total 31 Connectors
- 23 Internal Connectors
- 8 External Connectors

# Included Cables & Sensors
- 1 x **Power Switch Cable:** 2 Pin-Header, no key
- 1 x **HDD Cable:** 2 Pin-Header, no key
- 1 x **Analog Port Cable:** 2x5 Pin-Header, keyed
- 1 x **CPU Thermal Sensor:** 2 Pin, keyed
- 2 x **USB-to-Mobo:** 2x5 Pin-Header, keyed
- 1 x **ATX 4 Pin:** 4 Pin, Molex, special key
- 

# Mounting Options
##  In ViCase
ViPanel is built into ViCase. It is placed under the motherboard. The panel connectors are located at the rear panel of ViCase.

## In Desktop PC
The Desktop version comes with a 5.25" drive enclosure, that will fit into a 5.25" Bay of your Desktop PC. 


