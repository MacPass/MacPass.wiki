Autotype and Global Autotype are two important features of KeePass and MacPass.

#Autotype
Autotype simulates key strokes to enter data into applications. It simulates key strokes to enter text. This concept makes it possible to enter user credentials in web forms, type passwords into terminals or enter data into a login input in a custom application. For example you can use Autotype to enter you username and password in the App Store app but also on www.icloud.com. Autotype is invoked by clicking ```Perform Autotype``` in the context menu for an entry. MacPass then will activate the last application and perform the keystroke sequence defined by the auto type sequence for the selected entry.

## Example in Safari

1. Open a website in safari
2. click at the user login input form
3. switch to MacPass ans select the corresponding entry
4. ```Perform Autotype```

Safari will get the focus again and if everything is set to defaults MacPass will type the username in the input field then a Tab will get pressed so the focus switches to the password input, MacPass will then type the password and after that an Enter is sent. With this sequence, most web forms will get submitted correctly. 

#Global Autotype
To make Autotype even better, there is Global Autotype. It works the same way as Autotype described above but eliminates the process of having to select the right entry manually. Global auto type is invoked via a shortcut from any application. MacPass then tries to find an entry based on the Window Title of the Application that was front most when the shortcut for auto type was invoked. If MacPass finds a single entry, it will then perform an Autotype a described above. If multiple entries are found, MacPass will present a window to choose which entry to use or it will just fail with no match.

## Matching

The matching can be customised in the Preferences.
Since MacPass needs to find an entry to use, it searches for entries matching the following criteria.

If a window associations matches, then the entry is selected.
A window association matches, if the window title is exactly the same or the window title matches the regular expression of the association.

If no window association matches and title match is enabled, an entry matches, if it's title is included in the window title or the window title is included in the entrie's title

If no title match was found and URL matching is enabled, a match is found if the window title contains the URL of the entry

If not URL match was found and host matching is enabled, a match is found if the window title contains the host of the entry URL.

If no host match was found and tag matching is enabled, an entry matches if any of it's tags is contained in the window title.

## Example in Safari

**Database with two entries**

Entry A Title: MacPass, URL: www.macpass.com

Entry B Title: Pass, URL: www.pass.com

Entry C Title: Mac, URL: http://www.mac.com

**MacPass Autotype settings are set to include only title and URL matches.**

1. Open "www.pass.com" in safari. Safari's window title is "Pass.com"
2. click at the user login input form
3. press the global auto type keystroke

Entry A does not match
- Pass.com does not contain MacPass (Title mismatch)
- MacPass does not contain Pass.com. (Title mismatch)
- www.macpass.com does not contain Pass.com (URL mismatch)

Entry B does match
- Pass.com does contain Pass (Title match)

Entry C does not match
- Pass.com does not contain Mac (Title mismatch)
- Mac dose not contain Pass.com (Title mismatch)
- Pass.com does not contain http://www.mac.com (URL mismatch)

MacPass should now fill the form automatically with the data of Entry A