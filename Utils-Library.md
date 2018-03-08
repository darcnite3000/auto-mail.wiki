#### `emails(ConfigObject): []EmailObject` [root export]

builds a list of email outputs using both the `build`s and the `versions` to be saved however is needed, giving the name, and path to the mailer.
`rootFolder` `version` and `templateEmail` are all added in the email build process.
the `options` for each build are merged with the default values from the `ConfigObject`s `default`

## `lib/utils.js` Useful helper functions

#### `mailerPath(BuildOption): string`

builds mailer path from the given options

#### `mailerName(BuildOption): string`

builds mailer name from the given options

#### `escapeHtml(string, []Replacement): string`

escapes the given text for html default replacements for `&<>"'`

#### `HTML_REPLACEMENTS`

contains the replacements for `amp`, `lt`, `gt`, `quot`, `squot`

#### `localOptionsDefault(any, string, any): (BuildOption) => any`

first checks if the local value is not defined, then the value in the BuildOption then uses the default value