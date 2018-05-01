`lib/tags.js` contains the functions that build the content, the following are exported.
See the [Type Explanation](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation) for the descriptions of the types used here 

#### Rows
`Rows(Props, ...Content): Tag` or `Rows(...Content): Tag`

pulls `className: string`, `style: string`, `width: string | int` from the `Props` then sends the rest of the Props as attr values and builds a list of rows out of the given content

_JSX:_ `<rows></rows>`

#### DWRows
`DWRows(Props, ...Content): Tag` or `DWRows(...Content): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'

_JSX:_ `<dw-rows></dw-rows>`

#### Columns
`Columns(Props, ...Content): Tag` or `Columns(...Content): Tag`

pulls `className: string`, `style: string`, `width: string | int` from the `Props` then sends the rest of the Props as attr values and builds a list of columns out of the given content

_JSX:_ `<columns></columns>`

#### DWColumns
`DWColumns(Props, ...Content): Tag` or `DWColumns(...Content): Tag`

simple wrapper around `rows` defaulting className to 'deviceWidth'

_JSX:_ `<dw-columns></dw-columns>`

#### Tag
`Tag(string|function, Props, ...Content): Tag`

Given a tag name or Tag function, essentially wraps the output or passes it on to the specific tag function.
this is the pragma function used for JSX compatibility. It will add the introspection values for `tag`,`props` and if not a singleton tag, `children`

#### Div
`Div(Props, ...Content): Tag`

wrapper around `tag` 

#### Cell
`Cell(Props, ...Content): Tag`

wrapper around `tag`. Sets the `valign` to top if not set.

#### P
`P(Props, ...Content): Tag`

wrapper around `tag`

#### Span
`Span(Props, ...Content): Tag`

wrapper around `tag`

#### Strong
`Strong(Props, ...Content): Tag`

wrapper around `tag`

#### Text
`Text(Props, string): Tag` or `Text(string): Tag`

If just the string is sent, it returns that string.
If `Props` are given it wraps the text in a `div` to which it passes the `Props`
If `Props` contains `replacements` it uses the `replacements` to string.replace every matched `#string#` with the string or replacement function given the `BuildOption`

_JSX:_ `<text></text>`

#### A
`A(Props, ...Content): Tag`

using either the `BuildOption`s `link` or the `Props` `link` it builds an anchor tag around the content

_JSX:_ `<a></a>`

#### Img
`Img(Props, string): Tag`

builds an image tag given the `alt` from the `Props` and the given string or the `src` from the `Props`.
If the `noRoot` flag is set in the props, the src doesn't add the mail image root path in front.
If there is a `link` set on the `Props` or if the `BuildOption` has the `linkImages` being true and the `Props` does not turn this off by setting `linkWrap` false, it will wrap the image with an `a` passing `wrap`Props to it

_JSX:_ `<img />`

#### DWImg
`DWImg(Props, string): Tag`

simple wrapper around `img` defaulting className to 'deviceWidth'

_JSX:_ `<dw-img />`

#### paddedCellText
`paddedCellText(Props, string): Tag`

a combination of a `td` and `text` passing `inner`Props from the `Props` to the `text` and using `top`,`left`,`bottom`,`right` and `sides` to set the padding for the `td`
