This is a rundown of the types used to describe the functions available in utils and tags

#### ConfigObject

```
{
  template: []string,
  default: BuildOption,
  builds: []Build
}
```

#### Build

```
{
  options: BuildOption,
  content: Tag
}
```

#### BuildOption

```
{
  root: string,
  rootFolder: string,
  name: string,
  title: string,
  blurb: string,
  link: string | Tag,
  linkImages: bool,
  versions: []Version,
  version: Version
  template: int,
  templateEmail: string,
  [any]: any
}
```

all values bar `root` and `name` are optional

#### Tag

```
(BuildOption) => string
```

#### Replacement

```
{
  match: regex | string,
  replace: string
}
```

#### Props and Attrs

```
{
  [any]: any
}
```

#### Content

```
string | Tag
```

### ExpContent

```
Content | []Content
```

#### Version

```
any
```
