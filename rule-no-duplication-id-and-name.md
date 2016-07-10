### name

`no-duplication-id-and-name`

### description

Element's `id` and `name` should be unique in page. If found not, it reports.

ref: [#82](https://github.com/ecomfe/htmlcs/issues/82)

### sample

```html
<!-- Bad -->
<div id="test"></div>
<i name="test"></i>
<span id="test"></span>
<p name="test"></p>

<!-- Good -->
<div id="test-id"></div>
<i name="test-name"></i>
<span id="another-id"></span>
<p name="another-name"></p>
```

### code

* `043`

  Duplicated `id` / `name` found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
