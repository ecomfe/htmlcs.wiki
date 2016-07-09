### name

`attr-value-double-quotes`

### description

Attribute value must be closed by double quotes. If found not, it reports.

### sample

```html
<!-- Bad -->
<img src='test'>
<img src=test>

<!-- Good -->
<img src="test">
```

### code

* `028`

  Attribute value not closed by double quotes found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.

