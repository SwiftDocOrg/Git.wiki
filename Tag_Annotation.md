# Tag.Annotation

A tag annotation.

``` swift
public final class Annotation:​ Object
```

## Inheritance

[`Object`](./Object)

## Properties

### `tagger`

The signature of the tag author.

``` swift
var tagger:​ Signature
```

### `message`

The tag message, if any.

``` swift
var message:​ String?
```

## Methods

### `peel()`

``` swift
public func peel<T:​ Object>() throws -> T?
```
