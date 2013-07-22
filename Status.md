A rough overview, of what works (or at least I think does)

###Data handling

* Open/Save Kdbx and Kdb databases.
 * ~~Save and load unprotected databases (no password, no key file)~~ Removed!
 * Load database with only keyfile, key and password, only password.
 * Support keyfile formats. (KeePass 2 XML, KeePass 1 binary, arbitrary)
* Database
 * Edit name, description (update modification date, ~~update access data~~)
 * ~~Edit, display custom color~~
 * ~~Default username~~
 * Recycle Bin (enable, disable, select, empty)
 * ~~History (display, edit)~~
 * ~~Protect fields (password, username, title, notes, url)~~
 * ~~Template Group~~
* Undo/Redo on all supported group/entry edit operations
* Groups
 * Add/Remove/Move
 * Edit name
 * ~~Edit icon~~
 * ~~Edit Notes~~
* Entries
 * Add/Remove/Move
 * ~~Tags (edit, add, remove)~~
 * ~~Foreground color (display, edit)~~
 * ~~Background color (display, edit~~
 * ~~Add with template~~
 * Edit title, username, password, URL, notes, ~~icon~~
 * Custom fields (display, edit, add, remove, ~~protect~~)
 * Attachments (display, export, add, remove)
 * ~~Autotype (display, edit, use)~~
 * ~~Referenced Fields~~
* Clear pasteboard on quit/after timeout
* Search for Username/Title/Url
* ~~Support read-only mode on locked databases (via .lock file)~~

###UI

* ~~Drag'n'Drop of groups and entries~~ (disable for now).
* Double click to quick copy entry values (Username,Password,URL)
* Lock Database
 * Manually, on sleep, after idle time
* Password generator
* ~~Password quality estimation~~

###Extras
* ~~Support for KeePassHttp~~