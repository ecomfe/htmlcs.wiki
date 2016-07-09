### name

`attr-lowercase`

### description

Attribute name must be lowercased. If not, it reports.

### sample

```html
<!-- Bad -->
<img SRC="...">
<img Src="...">

<!-- Good -->
<img src="...">
```

### code

* `029`

  Attribute name not lowercased found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.

