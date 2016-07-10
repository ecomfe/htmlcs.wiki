### name

`nest`

### description

Elements should be nested abiding by [specific rules](https://github.com/ecomfe/html-nest-rule). If found not, it reports.

### sample

```html
<!-- Bad -->
<span><div>Hi</div></span>

<!-- Good -->
<div><span>Hi</span></div>
```

### code

* `041`

  Element found with wrong [content](https://www.w3.org/TR/html5/dom.html#element-dfn-content-model).

* `042`

  Element found in wrong [context](https://www.w3.org/TR/html5/dom.html#element-dfn-contexts).

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

No.
