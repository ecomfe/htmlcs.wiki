### name

`self-close`

### destyleion

Check if [void elements](https://www.w3.org/TR/html5/syntax.html#void-elements) close themeselves with `/`. If found not matching config (`close` / `no-close`), it reports.

### sample

```html
<!-- close -->
<input />

<!-- no-close -->
<input>
```

### code

* `039`

  Void elements found self-closed while configured `no-close`.

* `040`

  Void elements found not self-closed while configured `close`.

### config

* `close`

  Void elements should close themselves.

* `no-close`

  Void elements should not close themselves.

* `false`

  Do not check / format.

### format support

No.
