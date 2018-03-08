at the core of **auto-mail** is the `config.js` file which is expected to exist in the `src` folder
this file is expected to export the `ConfigObject` which is used by **auto-mail** to build the email html files.

## example config:

```javascript
const { cell, columns, row, text, img } = require('../lib/tags')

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
  builds: [
    {
      options: {
        root: '',
        name: 'bar',
        link: 'http://other.com',
        versions: [1, 2, 3]
      },
      content: columns({ style: 'background-color:pink;' }, [
        img({ linkWrap: true }, 'foo'),
        cell({}, [text('foo'), text('bar')])
      ])
    },
    {
      options: { name: 'baz' },
      content: rows(
        { style: 'background-color:pink;' },
        cell({}, img({}, 'bar', { alt: 'foo bar baz' }))
      )
    }
  ]
}
```

