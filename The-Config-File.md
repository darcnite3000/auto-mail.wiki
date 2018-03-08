at the core of **auto-mail** is the `config.js` file which is expected to exist in the `src` folder
this file is expected to export the [`ConfigObject`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#configobject) which is used by **auto-mail** to build the email html files.

## example config:

```javascript
const {
  cell,
  columns,
  rows,
  text,
  img
} = require('../lib/tags')

module.exports = {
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
        link: 'http://other.com',
        versions: [1, 2, 3]
      },
      content: columns({
        style: 'background-color:pink;'
      }, [
        img({
          linkWrap: true
        }, 'foo'),
        cell({}, [text('foo'), text('bar')])
      ])
    },
    {
      options: {
        name: 'baz'
      },
      content: rows({
          style: 'background-color:pink;'
        },
        cell({}, img({}, 'bar', {
          alt: 'foo bar baz'
        }))
      )
    }
  ]
}

```

this creates the following files:
 - 'bar_1_email.html'
 - 'bar_2_email.html'
 - 'bar_3_email.html'
 - 'baz_email.html'

bar_[1-3]_email.html are 'versions' of the first build which pass the version id down into the builds options
baz_email.html is the second build.

a config should have at least one build for auto-mail to work and will pass in the [`BuildOption`](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation#buildoption) which is made from the merging defaults and the options in the specific build. 

Note: versions are worked out after the build specific config is worked out and these set the `version` value in the `BuildOption`.


