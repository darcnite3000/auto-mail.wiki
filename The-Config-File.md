At the core of **auto-mail** is the `config.js` file which is expected to exist in the `src` folder.
This file is expected to export the [`ConfigObject`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#configobject) as `config` which is used by **auto-mail** to build the email html files.

## example config:

```javascript
import {
  Cell,
  Columns,
  Rows,
  Text,
  Img
} from '../lib/tags'


export const config = {
  templates: ['src/template.html'],
  defaults: {
    root: 'http://whatever.com/',
    name: 'food',
    title: 'This is a test',
    blurb: 'check out the latest from here',
    link: options => '',
    versions: [],
    template: 0
  },
  builds: [{
      options: {
        root: '',
        name: 'bar',
        link: 'http://test.com',
        versions: [1, 2, 3]
      },
      content: Columns({
          style: 'background-color:pink;'
        },
        Img({
          linkWrap: true
        }, 'foo'),
        Cell({}, Text('foo'), Text('bar'))
      )
    },
    {
      options: {
        name: 'baz'
      },
      content: Rows({
          style: 'background-color:pink;'
        },
        Cell({}, Img({}, 'bar', {
          alt: 'foo bar baz'
        }))
      )
    }
  ]
}

```

this creates the following files in the `dist` directory:
 - `bar_1_email.html`
 - `bar_2_email.html`
 - `bar_3_email.html`
 - `baz_email.html`

bar_[1-3]_email.html are 'versions' of the first build which pass the version id down into the builds options
baz_email.html is the second build.

a config should have at least one build for auto-mail to work and will pass in the [`BuildOption`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#buildoption) which is made from the merging defaults and the options in the specific build. 

_**Note:** versions are worked out after the build specific config is worked out and these set the `version` value in the `BuildOption`._

In the above example version I pull the functions to describe the content from `../lib/tags.js` assuming the config is placed in the `src` directory. See the [Tags Library](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library) for descriptions of all exposed functions, i'll explain the ones used below.

[`Columns`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#columns) creates a `table` which assumes the inner content is a row of `td`s if you want to explicitly describe a `td`s value you use a `cell` or `td` wrapper around the content.

[`Rows`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#rows) is the same as `columns` but it assumes each content item is it's own row (**nb:** you cannot individually style a `tr` within auto-mail to simplify things)

[`Cell`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#td-aka-cell) also exported as `td`, is a wrapping tag that gives the option to add style to the `table`'s, `columns`', or `rows`' content

[`Text`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#text) is mostly used in the form of `text({}, 'foo')` because this form wraps the content in a div and gives the ability to pass in a [`replacements`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#replacement) object into the props, `text('foo')` is equivalent to `'text'` as all functions in the `tags.js` allow for a `string`, as well as `Tag` functions. (**nb:** `replacedText` is a great tool for creating a `link` function as this expects a `Tag` function or `string`)

[`Img`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#img) is a tag that allows you to stick an image into the content and allows you with the `link` and `linkWrap` flag, wrap the tag with a link or `a` tag. `linkWrap` can also make an image unlinked if the `linkImages` flag is set in the `BuildOption` (the defaults or the build's options)


## another example showing JSX with the `Tag` pragma

```jsx
import { Tag } from '../lib/tags'

const Test = (props, ...children) => (options) => props.test

export const config = {
  templates: ['src/template.html'],
  defaults: {
    root: 'http://whatever.com/',
    name: 'food',
    title: 'This is a test',
    blurb: 'check out the latest from here',
    link: options => '',
    versions: [],
    template: 0
  },
  builds: [{
    options: {
      root: '',
      name: 'bar',
      link: 'http://test.com',
      versions: [1, 2, 3]
    },
    content: (
      <columns style="background-color:pink;">
        <img linkWrap={true} src="foo" alt="bar" />
        <cell>foobar</cell>
        <Test test="foobarbaz" />
      </columns>
    )
  }]
}

```

I recommend using the JSX style as it allows you to either stick within the auto-mail library functions, or use the full html levers available. 
I have deliberately not exported functions to handle `<table>` `<tr>` `<td>` because i find that in most cases i don't want to care about the `tr` tags, and prefer to not have a table to have both columns and rows (i tend to nest columns and rows where needed). However through the `Tag` function you can add any html tags in.

