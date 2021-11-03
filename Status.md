The following features work in the current release (0.7.x)

Legend:
- ✅ Feature works
- ❌ Feature is planned but not yet implemented, or is broken
- ⚠️ Feature was dropped

### Data handling
* Open/Save Kdbx and Kdb databases.
  * ✅ Load database with only keyfile, key and password, only password.
  * ✅ Support keyfile formats. (KeePass 2 XML V1 and V2, KeePass 1 binary, arbitrary)
  * ✅ Export as Keepass XML
  * ✅ Import from Keepass XML
  * ✅ Save KDB as KDBX
  * ✅ Save KDBX as KDB
  * ✅ Load/Save KDBX 4
  * ✅ Load/Save KDBX 4.1
* Encryption
  * ✅ AES
  * ❌ Salsa20
  * ✅ ChaCha20
  * ✅ TwoFish
* Database
  * ✅ Edit name, description
  * ✅ Edit custom color
  * ❌ Display custom color
  * ✅ Default username
  * ✅ Recycle Bin (enable, disable, select, empty)
  * ✅ History (display, edit, restore, create)
  * ✅ Template Group (select, display)
  * ⚠️ Protection settings for default values. Keepass dropped this feature so MacPass did too
* ✅ Undo/Redo on all supported group/entry edit operations
* Groups
  * ✅ Add/Remove/Move
  * ✅ Edit name
  * ✅ Edit icon
  * ✅ Edit notes
  * ✅ Edit search parameters
  * ✅ Edit default Autotype parameter
  * ❌ Edit tags
* Entries
  * ✅ Add/Remove/Move
  * ✅ Add via Template
  * ✅ Tags (edit, add, remove)
  * ❌ Display and edit foreground color
  * ✅ Display background color
  * ❌ Edit background color
  * ✅ Edit title, username, password, URL, notes, icon
    * ✅ Display, edit custom icon
    * ❌ Display and edit custom icon names
    * ✅ Dowload Fav-Icons
    * ✅ Drag in-custom Icons
  * ✅ Edit, Add, Remove custom fields
  * ✅ Edit protection of custom fields
  * ✅ Attachments (display, export, add, remove)
  * ✅ Drag'n'Drop of attachments
    * ✅ drag in
    * ✅ drag out
  * ✅ Autotype (display, edit, use)
  * ✅ Autotype Window Associations (display, edit, use)
  * ✅ Referenced Fields (evaluate on view, evaluate on copy)
    * ❌ Reference Wizzard
  * ✅ Support for HmacOTP, TimeOTP (Steam, RFC and Custom)
* ✅ Clear pasteboard on quit/after timeout
* ✅ Search for Username/Title/Url/Password/Notes/Custom Fields/Duplicate Passwords/Expired Entries
* ❌ Support read-only mode on locked databases (via .lock file)
* ✅ Merge/Synchronise Databases

### UI
* ✅ Drag'n'Drop of groups and entries inside a database.
* ✅ Drag'n'Drop of groups and entries between databases.
* ✅ Double click to quick copy entry values (Username,Password,URL)
* ✅ Hide/Show entry columns
* ✅ Copy custom fields via context menu
* ✅ Lock Database
  * ✅ Manually
  * ✅ on sleep
  * ✅ after idle time
  * ✅ after logout
* ✅ Password generator
* ✅ Password quality estimation (for random passwords only)
* ✅ Global Autotype via Hotkey

### Extensions
* ✅ Plugin-System
  * [MacPassHTTP](https://github.com/MacPass/MacPassHTTP) (KeepassHTTP Port)