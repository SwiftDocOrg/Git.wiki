# Blob

A file revision object.

``` swift
public final class Blob:​ Object
```

## Inheritance

[`Object`](./Object)

## Properties

### `owner`

The repository containing the blob.

``` swift
var owner:​ Repository
```

### `isBinary`

Whether the blob is binary.

``` swift
var isBinary:​ Bool
```

### `size`

The size in bytes of the content

``` swift
var size:​ Int
```

### `data`

The blob contents.

``` swift
var data:​ Data
```
