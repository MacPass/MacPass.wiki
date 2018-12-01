MacPass support merging of databases. You can merge arbitrary databases into a single one.

## Automatic Merge

MacPass automatically detects, when the database you have opened is changed by another application (e.g. the cloud file just got updated to the version from your phone). If this happens, you will get an alert that asks you how MacPass should handle the change.

<img width="912" alt="Alert on external file change." src="https://user-images.githubusercontent.com/58428/49328706-64726f00-f575-11e8-930e-5f222d15eed8.png">

If you select the little check box, MacPass will set the choice you've made as the default. You can always change that if you got to ```Preferences > General``` and select the behaviour you like in the file handling section.

<img width="512" alt="File change handling preferences" src="https://user-images.githubusercontent.com/58428/49328769-317cab00-f576-11e8-8bcc-e2f7d4d6b494.png">

When you tell MacPass to merge the file, it will try to unlock the database with the current key. If this doesn't work, you'll get a password prompt. If the other database has a different password or key this will not be merged. Your open database will keep the same old password and/or keyfile! If you have questions about how MacPass stores your password and keyfile, please refer to the [[FAQ|FAQ#does-macpass-store-my-password-and-keyfile-in-memory]]

## Manual Merge

If you want to merge another database into the current one, you can do this by going to ```File > Merge With…```. After you've selected the file the content of it will be merged into the open database. Just like with Automatic Merge, MacPass will use the current key for the database and try to unlock it. If this fails, a password prompt will be shown.

## Difference to KeePass Synchronisation

The synchronisation feature in KeePass works a bit differently. If you synchronise two files in KeePass the result will be saved as **both files**. MacPass does not do this. Only the database you have opened right now will change. The file you selected to be merged in does **not** change. If you need to get that done, simply copy the merged file over.