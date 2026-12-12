Analogizer Configurator
=======================
* Release 0.1 [31/01/2025]: initial release
* Release 0.2 [03/02/2025]: Simplified interface for a better user experience. Thanks for the suggestions to **@Denymetanol**
* Release 0.3 [04/02/2025]: Fixed an error that stores wrong value into analogizer.bin configuration file.
* Release 0.4 [19/03/2025]: Added regional settings for analogizer.
* Release 0.5 [03/09/2025]: Added new JVS IO SNAC device.
* Release 0.6 [17/08/2026]: Added new PS/2 Keyboard and Mouse + gamecontroller SNAC options.
* Release 0.7 [20/08/2026]: Added global Analogizer adapter enable/disable option (disable will bypass remaining options).
* Release 0.8 [12/12/2026]: Added new N64 SNAC game controller option (Joybus, up to four pads).
![diagram](img/AnalogizerConfigurator.png)

Utility for generating Analogizer configuration file for the Analogue Pocket FPGA game system.
Copy the generated `analogizer.bin` to `/Assets/analogizer/common` folder.
Install first some supported core as the Analogizer Amiga Core or NeoGeo.
The regional settings can configure a core to use specific machine configuration based on the
intended region for the machine or the game. For example in the NES core you can configure your
preference to run a game using the NTSC, PAL or Dendy NES.

