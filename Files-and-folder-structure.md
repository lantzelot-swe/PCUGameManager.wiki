PCUGameManager holds game information in an SQLite database, the pcusb.db file. Covers, screenshots and game files are in the covers, screens and games folders. The jre folder contains a JRE (Java Runtime Environment) which is needed to run the application. The Vice folder contains the Vice emulator (C64 and Vic20) and is used when running games.

A backup folder is also created when a backup of the database is created. Each backup gets a separate folder named by the date and time it was created.

The file pcusb.log contains debug logging and is useful to include when reporting bugs.