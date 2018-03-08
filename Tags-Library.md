`lib/tags.js` contains the functions that build the content, the following are exported.
See the [Type Explanation](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation) for the descriptions of the types used here 

#### table
`table(Props, ...Content): Tag`

pulls `className: string`, `style: string`, `width: string | int` and `columns: bool` from the `Props` then sends the rest of the Props as attr values and based on the columns setting builds a list of columns or rows out of the given content

#### rows
`rows(Props, ...Content): Tag` or `rows(...Content): Tag`

simple wrapper around `table` defaulting to rows with the ability to skip the `Props`

#### dwRows
`dwRows(Props, ...Content): Tag` or `dwRows(...Content): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'

#### columns
`columns(Props, ...Content): Tag` or `columns(...Content): Tag`

simple wrapper around `table` defaulting to columns with the ability to skip the `Props`

#### dwColumns
`dwColumns(Props, ...Content): Tag` or `dwColumns(...Content): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'


#### tag
`tag(string|function, Props, ...Content): Tag`

Given a tag name or Tag function, essentially wraps the output or passes it on to the specific tag function.
this is the pragma function used for JSX compatibility.


#### div
`div(Props, ...Content): Tag`

wrapper around `tag` 

#### td [aka cell]
`td(Props, ...Content): Tag` [aka `cell`]

wrapper around `tag`. Sets the `valign` to top if not set.

#### p
`p(Props, ...Content): Tag`

wrapper around `tag`

#### span
`span(Props, ...Content): Tag`

wrapper around `tag`

#### strong
`strong(Props, ...Content): Tag`

wrapper around `tag`

#### text
`text(Props, string): Tag` or `text(string): Tag`

If just the string is sent, it returns that string.
If `Props` or `Attrs` are given it wraps the text in a `div` to which it passes the `Props` and `Attrs`
If `Props` contains `replacements` it passes this to a `replacedText` call

#### replacedText
`replacedText({replacements: { [string]: Content }}, string): Tag`

uses the `replacements` to string.replace every matched `#string#` with the string or replacement function given the `BuildOption`

paddedCellText
`paddedCellText(Props, string): Tag`

a combination of a `td` and `text` passing `inner`Props from the `Props` to the `text` and using `top`,`left`,`bottom`,`right` and `sides` to set the padding for the `td`

#### a
`a(Props, ...Content): Tag`

using either the `BuildOption`s `link` or the `Props` `link` it builds an anchor tag around the content

#### img
`img(Props, string): Tag`

builds an image tag given the `alt` from the `Props` and the given string or the `src` from the `Props`.
If the `noRoot` flag is set in the props, the src doesn't add the mail image root path in front.
If there is a `link` set on the `Props` or if the `BuildOption` has the `linkImages` being true and the `Props` does not turn this off by setting `linkWrap` false, it will wrap the image with an `a` passing `wrap`Props to it


#### dwImg
`dwImg(Props, string): Tag`

simple wrapper around `img` defaulting className to 'deviceWidth'

