# Updates to the FliX Firmware project

<!-- ditronix-updates-introduction -->
This page tracks FliX Firmware releases, development changes and availability updates.
<!-- /ditronix-updates-introduction -->

[Back to the wiki home](Home)

## Latest updates

- **14 December 2026 · Wiki pages reorganised.** On the Docs site, Wiki Home comes first and the other guides are listed alphabetically. Project updates now have their own page.

- 250615 - Updated ESPAsyncWebServer due to library changes.
	 -  Removed: me-no-dev/ESP Async WebServer @ ^1.2.3
	 -  Added: esp32async/ESPAsyncWebServer@^3.7.8
	 -  Disabled PWM.  Requires updating
	 -  Version: 250112 to 250615

## Repository update history

  - 250112 - Tweaks

### FLiX Updates

  - 250111 - Main  Release.
	 -  Supports ATM90E32
	 -  Supports ATM90E36
	 -  Major housekeeping
	 -  Register and function updates for ATM90E36
	 -  Various Bug fixes
	 -  Japan Voltage Support
	 -  Voltage and Current Harmonics

  - 231129 - Beta Release Primarily for the ATM09E32 with basic ATM90E36 support.

### FLiX PiHat Updates

- 250615 - Beta version being tested prior to upload

  - 250601 - Beta Release being tested on updated ESPuno Pi Zero boards

  - 250407 - Internal preparation for **FLiX PiHat** (For IPEM PiHat and  IPEM PiHat Lite boards)
	 -  Supports only ATM90E36
	 -  Supports IPEM PiHats via ESP32 Interposer
	 -  Beta Release to GitHub delayed due to wanting to test on the preproduction ESPuno Pi Zero

[Back to the wiki home](Home)
