# Tag.Annotation

A tag annotation.

``` swift
public final class Annotation: Object
```

## Inheritance

[`Object`](./Object)

## Properties

### `type`

``` swift
var type: git_object_t
```

### `name`

The tag name.

``` swift
var name: String?
```

### `tagger`

The signature of the tag author.

``` swift
var tagger: Signature
```

### `message`

The tag message, if any.

``` swift
var message: String?
```
