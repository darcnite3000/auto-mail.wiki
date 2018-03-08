`lib/utils.js` exports some useful helper functions
See the [Type Explanation](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation) for the descriptions of the types used here 

#### mailerPath
`mailerPath(BuildOption): string`

builds mailer path from the given options

#### mailerName
`mailerName(BuildOption): string`

builds mailer name from the given options

#### escapeHtml
`escapeHtml(string, []Replacement): string`

escapes the given text for html default replacements for `&<>"'`

#### HTML_REPLACEMENTS
contains the replacements for `amp`, `lt`, `gt`, `quot`, `squot`

#### localOptionsDefault
`localOptionsDefault(any, string, any): (BuildOption) => any`

first checks if the local value is not defined, then the value in the BuildOption then uses the default value