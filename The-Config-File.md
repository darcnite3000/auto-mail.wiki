At the core of **auto-mail** is the `config.js` file which is expected to exist in the `src` folder.
This file is expected to export the [`ConfigObject`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#configobject) as `config` which is used by **auto-mail** to build the email html files.

## example config:

```javascript
import {
  td,
  table,
  text,
  img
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
      content: table({
          style: 'background-color:pink;',
          columns: true
        },
        img({
          linkWrap: true
        }, 'foo'),
        td({}, text('foo'), text('bar'))
      )
    },
    {
      options: {
        name: 'baz'
      },
      content: table({
          style: 'background-color:pink;'
        },
        td({}, img({}, 'bar', {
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

[`columns`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#columns) creates a `table` which assumes the inner content is a row of `td`s if you want to explicitly describe a `td`s value you use a `cell` or `td` wrapper around the content.

[`rows`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#rows) is the same as `columns` but it assumes each content item is it's own row (**nb:** you cannot individually style a `tr` within auto-mail to simplify things)

[`cell`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#td-aka-cell) also exported as `td`, is a wrapping tag that gives the option to add style to the `table`'s, `columns`', or `rows`' content

[`text`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#text) is mostly used in the form of `text({}, 'foo')` because this form wraps the content in a div and gives the ability to pass in a [`replacements`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#replacement) object into the props, `text('foo')` is equivalent to `'text'` as all functions in the `tags.js` allow for a `string`, as well as `Tag` functions. (**nb:** `replacedText` is a great tool for creating a `link` function as this expects a `Tag` function or `string`)

[`img`](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#img) is a tag that allows you to stick an image into the content and allows you with the `link` and `linkWrap` flag, wrap the tag with a link or `a` tag. `linkWrap` can also make an image unlinked if the `linkImages` flag is set in the `BuildOption` (the defaults or the build's options)


## another example showing JSX

```jsx
import {
  tag,
  text
} from '../lib/tags'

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
        <cell>{text('foo')}bar</cell>
        <Test test="foobarbaz" />
      </columns>
    )
  }]
}

```


