**Why does MacPass always force me to change my master password?**

The Keepass container has two settings to recommend and/or to force a password change after a certain amount of days. This can be set to 0 to force a change every time you open the database. Due to a bug in MacPass 0.4.x the defaults for a newly created database where set to 0. MacPass 0.4 never honoured those two settings, so only if you opened the file on e.g. Keepass you would see a prompt. Since version 0.5 MacPass will display a warning that reminds (or forces) you to change the password.

<img src="https://raw.githubusercontent.com/mstarke/MacPass/master/Assets/Screenshots/PasswordExpiredAlert.png" width="879" height="627">

To fix this issue got to `File > Database Settings…` and select the `Advanced` tab. On the bottom there are two check boxes. Uncheck them and save the database.

<img src="https://raw.githubusercontent.com/mstarke/MacPass/master/Assets/Screenshots/SettingsForExpiredPasswords.png" width="879" height="627">

**Where do I find the database created by MacPass?**

MacPass does not use any special locations. Databases are just files and if you create a new file it's not stored anywhere until you decide to save the file. The location is the the one you chose for the file to be saved.