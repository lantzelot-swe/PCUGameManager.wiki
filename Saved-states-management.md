The carousel supports 4 save slots for each game, it takes a snapshot of the current state in Vice. PCUAE stores all saved states in a folder named ".THEC64SAVE" in the root of the USB stick. You can import that folder in the PCUAE manager, all saved states will appear in the "Saved states" tab next to the system settings for each game. An icon is also added in the game list showing the number of saved states available for each game. When importing it will  copy the entire ".THEC64SAVE" folder to the "saves" folder in the PCUAE manager, even for games not available in the PCUAE manager database. When exporting from the PCUAE manager all saved states are exported. In this way you can use the PCUAE manager as backup for your saved states, even if you only use the file manager.

Saved states are included when you take a backup of the database through the "Tools//backup database" menu option.

## Editing saved states
In the PCUAE manager you can add new saved states or edit existing ones for a specific game. You can also run an existing saved state in Vice. Each saved state contains a Vice snapshot file (.vsf), a screenshot file (.png) and a small info file that keeps track of the play time (.mta). 

To add a new saved state, follow these steps:
1. Launch the game in Vice and play to the point where you want to save.
2. Open the Vice menu: "Snapshot//Save snapshot image..." and give it a name of your choice.
3. Also open the Vice menu: "Snapshot//Save/stop media file..." and create a png screenshot.
4. In the PCUAE manager, pick the saved states slot you want to use and add the .vsf file you created in step 2 to the "Vice snapshot" field. You can drag and drop it or select the file by pressing "...".
5. Also add the screenshot you took in step 3 (drag and drop or "..." for the screenshot area).
6. Add an optional play time. (you can type directly or use arrow up/down to increase/decrease each field).
7. Save the game to store the changes. 

## Play time
When running in Vice from the PCUAE manager there is nothing that keeps track of the play time in the same way as when you run it in TheC64. So you need to manually enter a play time if you want to keep track of that. It's optional, you don't have to enter anything, you can leave it at 00:00:00 if you like. 
 
