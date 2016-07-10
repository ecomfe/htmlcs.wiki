### name

`tagname-lowercase`

### description

Tag names must be lowercased. If found not, it reports.

### sample

```html
<!-- Bad -->
<IMG src="test">
<Div class="test-class">
    <span></SPAN>
</div>

<!-- Good -->
<img src="test">
<div class="test-class">
    <span></span>
</div>
```

### code

* `036`

  Tag name found not lowercased.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
