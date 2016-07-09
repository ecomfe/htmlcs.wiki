### name

`asset-type`

### description

Default value of attribute `type` (for `<link>/<style>/<script>`) does not need to be set. If set, it reports.

### sample

```html
<!-- Bad -->
<link type="text/css" href="...">
<style type="text/css">...</style>
<script type="text/javascript" src="..."></script>
<script type="text/javascript">...</script>

<!-- Good -->
<link href="...">
<style>...</style>
<script src="..."></script>
<script>...</script>
```

### code

* `001`

  `link[type="text/css"]` or `style[type="text/css"]` found.

* `002`

  `script[type="text/javascript"]` found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

Yes.

