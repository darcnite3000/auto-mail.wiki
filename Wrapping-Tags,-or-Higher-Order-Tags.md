the benefit of the [`Tag`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#tag) method allows for the composition and wrapping of smaller `Tag`s into more specific and useful `Tag`s. When a section seems to be repeated or close to being the same but with certain values set Higher Order Tags (HOTs) are recommended, even some of the `Tag`s from the Tag Library are composed of smaller tags.

### Examples

#### `Tag`
The generic `Tag` `Tag` which allows you to add and style any html tag both wraps many of the more fancy tags (tr, table, rows, columns, text) and is wrapped by many tags to make it easier to grok the content (p,strong,span,td)

#### "deviceWidth" default versions
`DWImg`, `DWColumns`, `DWRows` are all HOTs wrapping their base Tag and adding a default value for the class (`deviceWidth`). The use of these are to be pulled in and named as the base Tag for cases where a default of deviceWidth is the norm not the exception.
```javascript
function DWImg(props = {}, content, attrs) {
  props.className = props.className != undefined ? props.className : 'deviceWidth'
  return Img(props, content, attrs)
}
```


#### `paddedCellText`
`paddedCellText` started as a HOT extracted from a config's content where i had to continuously add padding around some entered text, and the left and right being the same.

```javascript
function paddedCellText({
    innerProps,
    innerAttrs,
    style = '',
    top = 10,
    bottom = 0,
    sides = 20,
    left = sides,
    right = sides
  },
  content,
  attrs = {}
) {
  style = `${style}${ifs(top, `padding-top:${top}px;`)}${ifs(
    bottom,
    `padding-bottom:${bottom}px;`
  )}${ifs(left, `padding-left:${left}px;`)}${ifs(
    right,
    `padding-right:${right}px;`
  )}`
  if (innerProps || innerAttrs)
    return td({
        style
      },
      Text(innerProps, content, innerAttrs),
      attrs
    )
  return TD({
      style
    },
    staticContent(content),
    attrs
  )
}
```

the original version didn't have the check for innerProps or innerAttrs, that was added in making it more flexible for future use. Also added was the left, right default being the sides value.

`ifs` is an internal helper just to cut down on writing
```javascript
function ifs(val, output) {
  return val ? output : ''
}
```

#### `siteColumns`
Another example is `siteColumns` a HOT to describe the case of two linked images side by side with needed classes set, not very complex, but I needed to do the same thing multiple times, and I didn't want to add the boiler plate styling to each by hand. This HOT simplified this for me.

```javascript
const siteColumns = ({
  link: llink,
  alt: lalt,
  img: limg
}, {
  link: rlink,
  alt: ralt,
  img: rimg
}) => columns({
  className: 'deviceWidth'
}, [
  Cell({
    className: 'td_block_last',
  }, Img({
    className: 'maxWidth',
    link: llink,
    linkWrap: true,
    alt: lalt
  }, limg)),
  Cell({
    className: 'td_block_last',
  }, Img({
    className: 'maxWidth',
    link: rlink,
    linkWrap: true,
    alt: ralt
  }, rimg))
])
```

This HOT is essentially a configured `columns` with the two `img` tags wrapped in `cell`s and styled.

