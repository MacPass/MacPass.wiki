MacPass allows you to read and write Keepass KDB and KDBX databases. Below there's a brief overview on what both formats offer and how they compare to each other. When you create a new database with MacPass, the default format is KDBX. You can alway upgrade a KDB database to a KDBX database, as KDBX fully supports all KDX features. If in doubt, stick to KDBX. You rarely should have a reason to use KDB instead.

## Features

|Feature                       |KBD           |KDBX 3|KDBX 4|KDBX 4.1|
|------------------------------|--------------|------|------|--------|
|Groups                        | ✅           | ✅   | ✅   | ✅    |
|Group Icon                    | ✅           | ✅   | ✅   | ✅    |
|Custom Group Icon             | 🚫[^1] ✅[^2] | ✅   | ✅   | ✅    |
|Custom Icon Name              | 🚫           | 🚫   | 🚫   | ✅    |
|Custom Icon Name              | 🚫           | 🚫   | 🚫   | ✅    |
|Group Name                    | ✅           | ✅   | ✅   | ✅    |
|Group Expiration Date         | ✅ Date only | ✅ Date and separate expires attribute | ✅ | ✅ |
|Group Notes                   | ✅           | ✅   | ✅   | ✅    |
|Exclude Group from Search     | 🚫           | ✅   | ✅   | ✅    |
|Exclude Group from Autotype   | 🚫           | ✅   | ✅   | ✅    |
|Entries                       | ✅ Not in Root Group| ✅   | ✅    |
|Entry Title                   | ✅           | ✅   | ✅   | ✅    |
|Entry Icon                    | ✅           | ✅   | ✅   | ✅    |
|Entry Tags                    | 🚫           | ✅   | ✅   | ✅    |
|Custom Entry Icon             | 🚫<br>✅ for KeePassX, KeePassXC and MacPass | ✅ | ✅ | ✅ |
|Entry URL                     | ✅           | ✅   | ✅   | ✅    |
|Entry Password                | ✅           | ✅   | ✅   | ✅    |
|Disable Entry Password Quality| 🚫           | 🚫   | 🚫   | ✅    |
|Entry Expiration Date         | ✅ Date only | ✅ Date and separate expires attribute| ✅   | ✅    |
|Exclude Entry from Search     | 🚫           | ✅   | ✅   | ✅    |
|Exclude Entry from Autotype   | 🚫           | ✅   | ✅   | ✅    |

[^1]: test
[^2]: for KeePassX, KeePassXC and MacPass

KDBX now comes in two versions. KDBX3.1 and KDBX4.