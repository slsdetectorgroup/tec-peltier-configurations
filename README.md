# TEC peltier configurations
Configuration files for the TEC Peltier controller(s)

## Preparation

1. Download the [latest version](https://www.meerstetter.ch/de/kundencenter/downloads/category/31-latest-software) of the TEC Configuration Software from the official website. (Requires .NET runtime, asks for it after launch if not present).
2. Launch the TEC Configuration Software program.
3. Power on the TEC controller and connect via USB-B connector to the PC.

## Installation of configuration file

1. Import the XML Config via the File -> Import XML Config: ![alt text](assets/select_xml.png)
2. The software might ask you for the necessary firmware update. Allow if available.
3. In order to upload the XML configuration to controller press the "Unsaved parameters." button in right bottom corner.![alt text](assets/save_xml.png)

## Creating of configuration file

1. Import the previous latest XML Config as described below.
2. Change the parameters you find worth changing.
3. Update the "User notes" with the next version "vX.Y.Z" -> "vX.Y.M"
4. Update the version shown on the boot. Open the display tab, find the line containing "vX.Y.Z" and change to the same "vX.Y.M". (Currently, the Display lines cannot be formatted with the "User Notes")
5. Export the XML Config via the File -> Export XML Config.
6. Propose a Pull Request with the updated file (best practice) or push the commit with the updated file (accepatable but try to avoid).

## Support
Ask @lrlunin for any of questions regarding the TEC Peltier controller(s).
