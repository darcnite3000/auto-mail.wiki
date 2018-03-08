`lib/utils.js` exports some useful helper functions.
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

first checks if the local value is not defined, then the value in the `BuildOption` then uses the default value

#### staticContent
`staticContent(any): () => any`

function that takes a given content and returns a function that returns the given content, usually used with strings such that the function returned maps to a `Tag` type

#### emptyString
`emptyString(): () => string`

function returns a function that returns an empty string

#### ifVersion
`ifVersion(Version, Tag, Tag): Tag`

if the current `BuildOption`s `version` matches do the first `Tag` else the second `Tag`

#### ifVersionSwitch
`ifVersionSwitch({[Version]: Tag}, Tag): Tag`

using an object use the keys to match the `BuildOption`s version and do the matching `Tag` else the given default `Tag`
