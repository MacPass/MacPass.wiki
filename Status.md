A rough overview, of what works. **Note:** The features noted here are tied to the **master branch** and do not necessarily reflect the features found in the binary releases!

Legend:
* Feature works
* ~~Feature is planned but not yet implemented, or is broken~~

### Data handling

* Open/Save Kdbx and Kdb databases.
  * Load database with only keyfile, key and password, only password.
  * Support keyfile formats. (KeePass 2 XML, KeePass 1 binary, arbitrary)
  * Export as Keepass XML
  * ~~Import from Keepass XML~~
  * Save KDB as KDBX
  * Save KDBX as KDB
  * Load/Save KDBX 4
* Encryption
  * AES
  * ~~Salas20~~
  * ChaCha20
  * TwoFish
* Database
  * Edit name, description (update modification date, ~~update access data~~)
  * ~~Edit, display custom color~~
  * Default username
  * Recycle Bin (enable, disable, select, empty)
  * History (display, edit, restore, create)
  * ~~Protect fields (password, username, title, notes, url)~~
  * Template Group (select, display)
* Undo/Redo on all supported group/entry edit operations
* Groups
  * Add/Remove/Move
  * Edit name
  * Edit icon
  * Edit notes
  * Edit search parameters
  * Edit default Autotype parameter
* Entries
  * Add/Remove/Move
  * Add via Template
  * Tags (edit, add, remove)
  * ~~Foreground color (display, edit)~~
  * ~~Background color (display, edit)~~
  * Edit title, username, password, URL, notes, icon, ~~custom icon~~
  * Custom fields (display, edit, add, remove, ~~protect~~)
  * Attachments (display, export, add, remove)
  * Drag'n'Drop of attachments (drag in, ~~drag out~~)
  * Autotype (display, edit, use)
  * Autotype Window Associations (display, edit, use)
  * Referenced Fields (evaluate on view, evaluate on copy, ~~wizard~~)
* Clear pasteboard on quit/after timeout
* Search for Username/Title/Url/Password/Notes/Custom Fields
* ~~Support read-only mode on locked databases (via .lock file)~~
* Sync support (Unfinished) ([Feature 83](https://github.com/mstarke/MacPass/issues/83))

### UI

* Drag'n'Drop of groups and entries.
* Double click to quick copy entry values (Username,Password,URL)
* Hide/Show entry columns
* Copy custom fields via context menu
* Lock Database
  * Manually, on sleep, after idle time
* Password generator
* Password quality estimation (for random passwords only)
* Global Autotype via Hotkey

### Extensions
* Plugin-System
  * [MacPassHTTP](https://github.com/MacPass/MacPassHTTP) (KeepassHTTP Port)