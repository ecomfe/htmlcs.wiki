### name

`tag-pair`

### description

Tags (except [void elements](https://www.w3.org/TR/html5/syntax.html#void-elements)) must be paired. If found not, it reports.

### sample

```html
<!-- Bad -->
<div><p></div>

<!-- Good -->
<div><p></p></div>
```

### code

* `035`

  Unpaired tag found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
