### name

`asset-type`

### description

Default value of attribute `type` (for `<link>/<style>/<script>`) does not need to be set. If set, it reports.

### code

* `001`

  `link[type="text/css"], style[type="text/css"]` found.

  Sample:

  ```html
  <!-- Bad -->
  <link type="text/css" href="...">
  <style type="text/css">...</style>

  <!-- Good -->
  <link href="...">
  <style>...</style>
  ```

* `002`

  `script[type="text/javascript"]` found.

  Sample:

  ```html
  <!-- Bad -->
  <script type="text/javascript" src="..."></script>
  <script type="text/javascript">...</script>

  <!-- Good -->
  <script src="..."></script>
  <script>...</script>
  ```

### config

* `true`

  Do check.

* `false`

  Do not check.

### format support

Yes.

