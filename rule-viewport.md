### name

`viewport`

### description

`<meta>` for viewport (`<meta name="viewport" content="...">`) is required. If not found, it reports.

### sample

```html
<!-- Bad -->
<head>
    <meta charset="UTF-8">
    <title>sample</title>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<head></head>
<body>
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
</body>

<!-- Good -->
<head>
    <meta charset="UTF-8">
    <title>standard file</title>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
    <meta name="viewport" content="width=device-width, initial-scale=2, maximum-scale=1">
</head>
```

### code

* `027`

  `<meta>` for viewport not found.

### config

* `true`

  Do check / format.

* `false`

  Do not check / format.

### format support

Yes.
