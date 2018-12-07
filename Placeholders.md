# Placeholders
KeePass allows the use of special commands as [placeholders](http://keepass.info/help/base/placeholders.html). There is a huge number of placeholders available but not all of them are supported by MacPass.

The most obvious place, where placeholders are used it the [[Autotype]] sequence `{USERNAME}{TAB}{PASSWORD}{ENTER}`.
In this case `{TAB}` and `{ENTER}` are [[Autotype Commands]] and `{USERNAME}` and `{PASSWORD}` are entry field placeholders.

Placeholder will always get replaced before the value is used. Before you copy them to the clipboard or use the Autotype feature. Even recursive use is possible. For example, you can use `{USERNAME}` in the title field and `User@{URL}` in the username field and `www.url.com` for the url field. This will result in the title: `User@www.url.com`.

Placeholders allow only to use values of the current entry. If you want to reference values of other entries you have to use [[Field References]]

## Supported Placeholders

### Entry Field Placeholders

Entry field placeholders allow for using the content of another field. MacPass supports the following set of entry field placeholders: `{TITLE} {USERNAME} {URL} {PASSWORD} {NOTES} {S:Name}`. The `{S:Name}` placeholder is special, as it allows to use Custom fields. Name is the name of the field. If you want to use a placeholder for the custom field named `Question 1` you can reference it with `{S:Question 1}`

### Group Placeholder
````
{GROUP}			Name of the entry's parent group
{GROUP_PATH}		Full group path of the entry
{GROUP_NOTES}		Notes of the entry's parent group
{GROUP_SEL}		Name of the currently selected group
{GROUP_SEL_PATH}	Full path of the currently selected group
{GROUP_SEL_NOTES}	Notes of the currently selected group
````

### Url Placeholder
````
{URL:RMVSCM}	Entry URL without scheme name.
{URL:SCM}	Scheme name of the entry URL.
{URL:HOST}	Host component of the entry URL.
{URL:PORT}	Port number of the entry URL.
{URL:PATH}	Path component of the entry URL.
{URL:QUERY}	Query information of the entry URL.
{URL:USERINFO}	User information of the entry URL.
{URL:USERNAME}	User name of the entry URL.
{URL:PASSWORD}	Password of the entry URL.
````

### Environment Placeholder
````
{ENV_DIRSEP}		Platform directory separator /. Note this is not : used in classic Mac OS
{ENV_PROGRAMFILES_X86	Maps to /Applications
````

### Database Placeholder
`````
{DB_PATH}	Path to the database file
{DB_DIR}	Folder the database is located in
{DB_NAME}	Name of the Database
{DB_EXT}	Extension of the database file (.kdbx or .kdb most of the time)
`````

## Supported Placeholders (Planned)
````
{PICKCHARS}, {PICKFIELD}, {HMACOTP}
````