### name

`img-alt`

### description

Attribute `alt` of `<img>` is recommended to be set. If found not set, it reports.

### sample

```html
<!-- Bad -->
<img src="../sample.jpg">
<img src="../sample.jpg" alt="">

<!-- Good -->
<img src="../sample.jpg" alt="sample">
```

### code

* `012`

  Attribute `alt` of `<img>` found not set.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
