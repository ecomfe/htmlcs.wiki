### name

`rel-stylesheet`

### description

Attribute `rel` of `<link>` (if not set) should be set as `stylesheet`.

### sample

```html
<!-- Bad -->
<link href="test.css">
<link rel="" href="test.css">

<!-- Good -->
<link rel="stylesheet" href="test.css">
<link rel="import" href="component.html">
```

### code

* `022`

  `<link>` found with no attribute `rel` or with empty `rel`.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

Yes.
