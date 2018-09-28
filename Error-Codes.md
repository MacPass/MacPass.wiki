|Code|Type|Decription|
|----|----|----------|
|1000|```KPKErrorNoData```                            | No data given |
|1001|```KPKErrorUnknownFileFormat```                 | The file format is unknown |
|1002|```KPKErrorEncryptionFailed```                  | Failed to encrypt the data |
|1003|```KPKErrorAESEncryptionFailed```               | Failed to encrypt the data using AES |
|1004|```KPKErrorDecryptionFailed```                  | Failed to decrypt the data stream |
|1005|```KPKErrorAESDecryptionFailed```               | Failed to decrypt the file using AES |
|1006|```KPKErrorKdbxKeyUnsupportedVersion```         | The XML-Keyfile is an usupported version |
|1007|```KPKErrorKdbxKeyKeyElementMissing```          | The XML-Keyfile has no key element |
|1008|```KPKErrorKdbxKeyDataElementMissing```         | The XML-Keyfile has no data element |
|1009|```KPKErrorKdbxKeyDataParsingError```           | The XML-data element couldn't be parsed |
|1010|```KPKErrorUnsupportedDatabaseVersion```        | The database version is to high/low |
|1011|```KPKErrorUnsupportedCipher```                 | The header specifies a unsupported and/or wrong chipher methed |
|1012|```KPKErrorUnsupportedKeyDerivation```          | The header specifies an unsupported and/or wrong key derivation method |
|1013|```KPKErrorKeyDerivationFailed```               | The key derivation failed |
|1014|```KPKErrorWrongIVVectorSize```                 | The header has a wrong size of the IV vector for the specified cipher |
|1015|```KPKErrorUnsupportedCompressionAlgorithm```   | The header specifies an unsupporte and/or wrong compressoing algorithm |
|1016|```KPKErrorUnsupportedRandomStream```           | The header specifies an unsupporte stream or it's corrupted |
|1017|```KPKErrorPasswordAndOrKeyfileWrong```         | Password and or keyfile is wrong |
|1018|```KPKErrorIntegrityCheckFailed```              | The startbytes in the header aren't matching the AES stream-start |
|1019|```KPKErrorKdbxHeaderHashVerificationFailed```  | The header hash does not match the one provieded in the database |
|1020|```KPKErrorKdbxKeePassFileElementMissing```     | the Keepass root element is missing |
|1021|```KPKErrorKdbxRootElementMissing```            | The root Elemetn is missing; |
|1022|```KPKErrorKdbxMetaElementMissing```            | The root element has no meta entry |
|1023|```KPKErrorKdbxGroupElementMissing```           | no Group element found |
|1024|```KPKErrorKdbxInvalidHeaderFieldSize```        | KDBX Header field size missmatch |
|1025|```KPKErrorKdbxInvalidHeaderFieldType```        | KDBX Header field type unknown |
|1026|```KPKErrorKdbxInvalidKeyDerivationData```      | The key derivation header data is invalid |
|1027|```KPKErrorKdbxCorrutpedPublicCustomData```     | The custom data stored in the header is corrupted |
|1028|```KPKErrorKdbxCorruptedEncryptionStream```     | The encrypted data was corrupted (KDBX4) |
|1029|```KPKErrorKdbxCorruptedContentStream```        | The content data was corrupted (KDBX3.1) |
|1030|```KPKErrorKdbxCorruptedInnerHeader```          | the inner header is corrupted |
|1031|```KPKErrorKdbxInvalidInnerHeaderFieldType```   | invalid field type in the inner header |
|1032|```KPKErrorKdbHeaderTruncated```                | The header (and thus the file) was truncated |
|1033|```KPKErrorKdbInvalidFieldType```               | KDB Invalid field type |
|1034|```KPKErrorKdbInvalidFieldSize```               | KDB Invalid field size |
|1035|```KPKErrorKdbCorruptTree```                    | Tree sturcture is corrupted |
|1036|```KPKErrorKdbxMalformedXmlStructure```         | KDBX XML file has malformed structure |
|1037|```KPKErrorAttributeKeyValidationFailed```      | Validation of attribute key failed |
|1038|```KPKErrorWindowTitleFormatValidationFailed``` | The Window title for autotype is not supported |
|1039|```KPKErrorNoKeyData```                         | The key file does not contain any data |


---
## "The password and/or the keyfile is wrong (1017)"

<img width="513" alt="Password lock screen where the database is selected as the key file" src="https://user-images.githubusercontent.com/58428/46199682-ee9d1d80-c30f-11e8-8824-6ee86f0a14cb.png">

This error can be caused when you try to use a keypass _database_ as a _keyfile_. The keyfile **is not** the database, it's a file used as a key to unlock a database. Click the "X" button to remove the reference to the keyfile, and then click "Unlock".
