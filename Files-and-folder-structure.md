PCUGameManager holds game information in an SQLite database, the pcusb.db file. Covers, screenshots and game files are in the "covers", "screens" and "games" folders. The "saves" folder contains saved states. The "jre" folder contains a JRE (Java Runtime Environment) which is needed to run the application. The "vice" folder contains the Vice emulator (C64 and Vic20) and is used when running games.

A backup folder is also created when a backup of the database is created. Each backup gets a separate folder named by the date and time it was created.

The file pcusb.log contains debug logging and is useful to include when reporting bugs.

## Upgrading to a later version
The file PcuGameManager.exe is the main application executable. New releases are published [here](https://github.com/lantzelot-swe/PCUGameManager/releases).  There is a menu option for checking if there are later versions available in the help menu. It's only this exe file that needs to be replaced when upgrading the application.