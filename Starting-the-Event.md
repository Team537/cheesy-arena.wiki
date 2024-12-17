

## Setting up a Cheesy Arena event from scratch

### Pre-Work:

1) Download "code" from the Team537 Cheesy Arena Github repository
2) Unzip the downloaded code to the desktop and archive or delete any older CA (Cheesy Arena), folders
3) Download and install GO linked from the Github readme
4) In a terminal navigate to the CA folder
5) Type "GO BUILD" and hit enter to execute the command. 
     *The terminal will now execute a number of actions. Wait until the build process is complete and an executable (.exe) file is created in the cheesy arena folder
	 
6) In a file browser navigate too the Cheesy Arena project folder-->static-->img
7) Replace any event images with corresponding Sussex Scrimmage images/logos or other images as game/FIRST appropriate being careful to exactly match the original images name


### Event Settings:

1) Double click the "cheesy-arena.exe" desktop shortcut or open the CA folder and run the executable from there
     *If asked to run as admin or allow the executable to run confirm/select yes in this pop-up
	 *A command prompt window will pop-up and a few lines of code may execute or status messages may be displayed. Minimize (but DO NOT CLOSE) this window if no errors or concerns. Make any adjustments necessary (like setting a static IP on the FMS computer) and close/re-run cheese-arena.exe

2) Open a browser and navigate to 10.0.100.5:8080 or localhost:8080
3) Click the Setup dropdown and select "Settings"
4) Update the event settings matching the following setup images - modify a particular setting if necessary
5) Click SAVE at the bottom of the webpage when all settings are inserted

### Importing Teams:

1) Create a list of teams in the event in a text editor like notepad, notepad++, word, etc...with 1 team per line
2) Highlight all teams and copy them to the clipboard
3) With the CA server running, click the "Setup" dropdown and select "Team List"
4) Click in the test input box in the upper left and paste the team list into the box
5) Click the "Add Teams" button
	 *This will add all the teams listed to the CA Event database file and download all team information from TheBlueAlliance if that setting was selected in the Event Settings
     *NOTE: Teams can be ADDED after the fact quite easily, simply add the team 1 per line to the text box and select "Add Teams" - but REMOVING teams from the DB file in the User Interface is NOT POSSIBLE. You need to "Clear Team List" and re-add ALL TEAMS to remove any team from the team list. This may not strictly be necessary if running only practice matches where you can substitute missing teams out on-the-fly when the match is loaded, but if more than 2 teams are missing and you are OK with re-generating the match schedule it is probably worth the work at that point to re-import the teams and re-run the match scheduler.

### Match Scheduling




### Awards




### Lower Thirds




### Sponsor Slides

*Sponsor Slides can be made and displayed onto audiance displays and in the event stream. Input can either be text only, or an image with a subtitle text. Each "Sponsor Slide" can be configured with a display time before it is auto cycled to the next slide. Place images in the specified directory on the Sponsor Slides Configuration page, and guide CA to the correct image by inputting the Image File Name in the correct field on the "Sponsor Slides" Configuration page at "Setup"-->"Sponsor Slides"


### Scheduled Breaks

*This screen is not needed for the Sussex Scrimmage. It displays scheduled breaks in qualification and playoff matches but is not used for practice matches.



### Display Configuration

*Display Configuration under the "Setup" dropdown shows all devices and their IP's connected to the CA Server and showing a "Display" - i.e. Audience Display, FTA Monitor, etc...
*NOTE: you can use this screen to redirect specific devices/screens remotely to show a particular CA Display without needing to update the URL on the connected device. The connected device URL will stay the same but the information fed to it from CA will update to your selection after you change it in the dropdown and "refresh" the display. This could be useful if a display is incorrect during the event or if people want to make on-the-fly changes to what is being displayed on a particular CA connected display.

### Field Testing

*The Field Testing Page is a good testing/status page to ensure game sounds work, and check the status of connected devices like PLC's and their associated I/O















## Setting up a Cheesy Arena event with a pre-made database file