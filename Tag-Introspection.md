All the tags available from the [tag library](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library) have a measure of introspection, adding the `tag` that is being placed onto the page with ([text](https://github.com/darcnite3000/auto-mail/wiki/Tags-Library#text) is a edgecase) the `props` passed to the Tag and the `children` of the Tag

#### Example
the following layout
```
<columns style='color:#ffffff;'><cell>foo</cell></columns>
```

has the following introspection
```
{ 
  tag: 'table',
  props:
   { 
     className: '',
     style: 'color:#ffffff;',
     columns: true,
     width: undefined,
     border: 0,
     cellpadding: 0,
     cellspacing: 0 
  },
  children: [
    {
      tag: 'td',
      props: { valign: 'top' }, 
      children: [ 'foo' ]
    }
  ]
}
```