### name

`ie-edge`

### description

To display the webpage in edge mode, `<meta http-equiv="X-UA-Compatible" content="IE=Edge">` is recommended. If not found, it reports.

### sample

```html
<!-- Bad -->
<head>
    <meta charset="UTF-8">
    <title>sample</title>
</head>
<head>
    <meta charset="UTF-8">
    <title>sample</title>
    <meta http-equiv="X-UA-Compatible" content="IE=9">
</head>

<!-- Good -->
<head>
    <meta charset="UTF-8">
    <title>sample</title>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>
<head>
    <meta charset="UTF-8">
    <title>sample</title>
    <meta content="IE=Edge" http-equiv="X-UA-Compatible">
</head>
```

### code

* `011`

  `<meta http-equiv="X-UA-Compatible" content="IE=Edge">` not found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

Yes.
