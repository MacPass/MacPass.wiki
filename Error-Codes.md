|Code|Type|Decription|
|----|----|----------|
|1000|````KPKErrorNoData````|No data to read|
|1001|````KPKErrorUnknownFileFormat````|The file format is unknown|
|1002|````KPKErrorHeaderCorrupted````|The header is corrupted|
|1003|````KPKErrorWriteFailed````|Couldn't write the file|
|1004|````KPKErrorDecryptionFaild````|Failed to decrypt the data stream|
|1005|````KPKErrorEncryptionFaild````|Faled to encrypt the data stream|
|1006|````KPKErrorDatabaseParsingFailed````|The XML-database couldn't be parsed|
|1007|````KPKErrorXMLKeyUnsupportedVersion````|The XML-keyfile is an usupported version|
|1008|````KPKErrorXMLKeyKeyElementMissing````|The XML-keyfile has no key element|
|1009|````KPKErrorXMLKeyDataElementMissing````|The XML-keyfile has no data element|
|1010|````KPKErrorXMLKeyDataParsingError````|The XML-data element couldn't be parsed|
|1011|````KPKErrorUnsupportedDatabaseVersion````|The database version is to high/low|
|1012|````KPKErrorUnsupportedCipher````|The header specifies an unsupported and/or wrong chipher method|
|1013|````KPKErrorUnsupportedCompressionAlgorithm````|The header specifies an unsupporte and/or wrong compression algorithm|
|1014|````KPKErrorUnsupportedRandomStream````|The header specifies an unsupported stream or it's corrupted|
|1015|````KPKErrorPasswordAndOrKeyfileWrong````|Password and or keyfile is wrong|
|1016|````KPKErrorIntegrityCheckFaild````|The startbytes in the header aren't matching the AES stream-start|
|1017|````KPKErrorXMLKeePassFileElementMissing````|the Keepass root element is missing|
|1018|````KPKErrorXMLRootElementMissing````|The root element is missing;|
|1019|````KPKErrorXMLMetaElementMissing````|The root element has no meta entry|
|1020|````KPKErrorXMLGroupElementMissing````|no group element found|
|1021|````KPKErrorXMLInvalidHeaderFieldSize````|KDBX header field size missmatch|
|1022|````KPKErrorXMLInvalidHeaderFieldType````|KDBX header field type unknown|
|1023|````KPKErrorLegacyInvalidFieldType````|KDB Invalid field type|
|1024|````KPKErrorLegacyInvalidFieldSize````|KDB Invalid field size|
|1025|````KPKErrorLegacyHeaderHashCorrupted````|Header missmatch|
|1026|````KPKErrorLegacyCorruptTree````|Tree structure is corrupted|
|1027|````KPKErrorAttributeKeyValidationFailed````|Validation of attribute key failed|
|1028|````KPKErrorWindowTitleFormatValidationFailed````|The window title for autotype is not supported|
|1029|````KPKErrorAutotypeSequenceValidationFailed````|The autotype sequence wasn't valid|

---

## "The password and/or the keyfile is wrong (1017)"

<img width="513" alt="Password lock screen where the database is selected as the key file" src="https://user-images.githubusercontent.com/58428/46199682-ee9d1d80-c30f-11e8-8824-6ee86f0a14cb.png">

This error can be caused when you try to use a keypass _database_ as a _keyfile_. The keyfile **is not** the database, it's a file used as a key to unlock a database. Click the "X" button to remove the reference to the keyfile, and then click "Unlock".