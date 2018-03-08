`lib/utils.js` exports some useful helper functions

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