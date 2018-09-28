To install, download or compile the app and put it in your applications folder.

### Downloading MacPass
Releases of MacPass can be found on [the Github Repository's *Releases* page](https://github.com/mstarke/MacPass/releases). 
Alternately, you can build a bleeding-edge copy yourself by checking out the repository on github and using [Xcode](https://developer.apple.com/xcode/). Follow the instructions in the README to install.

# First-time Setup
The first time you open the app, you will see a welcome screen asking you to either create a KeePass database or open an existing one. Creating a new database will immediately kick you into the new database, while loading an existing one will bring you to a file picker where you can select the appropriate KeePass file. At the next screen, you will have the opportunity to enter your password and/or choose your keyfile.  
![Screenshot of Welcome Screen](http://i.imgur.com/jB1nVlI.png)

## Creating your Database
Click the "Create new Database" and you will be presented with a blank KeePass database, loaded with a few starter categories.  
![Screenshot of blank database](http://i.imgur.com/UTSvdkn.png)

The database is not saved yet. You must save the database to complete the creation process.

### First Save
The first time saving your database, you will get a prompt to create a keyfile and/or password. If you wish to use a password, enter it in the top fields and confirm. **Remember this password!** If you forget the master password to your database, all of the information will be lost for good!  
Similarly, to create a keyfile, click the "Generate Keyfile" button and save your keyfile somewhere on your computer. Don't lose this file if you decide to use a keyfile! Without it, the database cannot be opened.
![Picture of "No Password or Keyfile selected!" dialog box](http://i.imgur.com/PXLLt6A.png)

### Password versus Keyfile?
Each authentication method has its upsides and downsides, but both can be used together and complement each other very well.

Password protecting means that only someone who knows the password can open the file. This helps keep pesky intruders, siblings, and pets from viewing all of your information.

A keyfile is useful if you have a database that you sync with something like Dropbox or Google Drive. You can put the database in the cloud, but keep a keyfile only on the devices you use (e.g. your phone, your laptop). Keyfiles do not change, and can be kept separate from the KeePass database.