`lib/tags.js` contains the functions that build the content, the following are exported.
See the [Type Explanation](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation) for the descriptions of the types used here 

#### table
`table(Props, ExpContent, Attrs): Tag`

pulls `className: string`, `style: string`, `width: string | int` and `columns: bool` from the `Props` and based on the columns setting builds a list of columns or rows out of the given content

#### rows
`rows(Props, ExpContent, Attrs): Tag` or `rows(ExpContent, Attrs): Tag`

simple wrapper around `table` defaulting to rows with the ability to skip the `Props`

#### dwRows
`dwRows(Props, ExpContent, Attrs): Tag` or `dwRows(ExpContent, Attrs): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'

#### columns
`columns(Props, ExpContent, Attrs): Tag` or `columns(ExpContent, Attrs): Tag`

simple wrapper around `table` defaulting to columns with the ability to skip the `Props`

#### dwColumns
`dwColumns(Props, ExpContent, Attrs): Tag` or `dwColumns(ExpContent, Attrs): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'


#### tag
`tag(string, Props, ExpContent, Attrs): Tag`

Given a tag name essentially wraps the output or passes it on to the specific tag function.
Also an attempt to get close to the hypertext format.


#### div
`div(Props, Content, Attrs): Tag`

wrapper around `tag` 

#### td [aka cell]
`td(Props, ExpContent, Attrs): Tag` [aka `cell`]

wrapper around `tag`

#### p
`p(Props, ExpContent, Attrs): Tag`

wrapper around `tag`

#### span
`span(Props, ExpContent, Attrs): Tag`

wrapper around `tag`

#### strong
`strong(Props, ExpContent, Attrs): Tag`

wrapper around `tag`

#### text
`text(Props, Content, Attrs): Tag` or `text(Content): Tag`

If just the `Content` is sent, it returns that `Content` assuming it a string.
If `Props` or `Attrs` are given it wraps the text in a `div` to which it passes the `Props` and `Attrs`
If `Props` contains `replacements` it passes this to a `replacedText` call

#### replacedText
`replacedText({replacements: { [string]: Content }}, Content): Tag`

uses the `replacements` to string.replace every matched `#string#` with the string or replacement function given the `BuildOption` for the `Content`

paddedCellText
`paddedCellText(Props, Content, Attrs): Tag`

a combination of a `td` and `text` passing `innerProps` and `innerAttrs` from the `Props` to the `text` and using `top`,`left`,`bottom`,`right` and `sides` to set the padding for the `td`

#### a
`a(Props, ExpContent, Attrs): Tag`

using either the `BuildOption`s `link` or the `Props` `link` it builds an anchor tag around the content

#### img
`img(Props, string, Attrs): Tag`

builds an image tag given the `alt` from the `Props` and the given string
If there is a `link` set on the `Props` or if the `BuildOption` has the `linkImages` being true and the `Props` does not turn this off by setting `linkWrap` false, it will wrap the image with an `a` passing `wrapProps` and `wrapAttrs` to it


#### dwImg
`dwImg(Props, string, Attrs): Tag`

simple wrapper around `img` defaulting className to 'deviceWidth'

