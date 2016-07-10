### name

`lowercase-id-with-hyphen`

### description

Id (value of attribute `id`) should be lowercased words connected with hyphens (`-` instead of `_`). If found not, it reports.

### sample

```html
<!-- Bad -->
<div id="testId"></div>
<div id="test_id"></div>

<!-- Good -->
<div id="test-id"></div>
```

### code

* `020`

  Id found not lowercased.

* `021`

  Id found connected with `_`.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
