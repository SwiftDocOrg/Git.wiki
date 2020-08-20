# Tag

A named reference to an object or another reference.

``` swift
public final class Tag:​ Reference
```

## Inheritance

[`Reference`](./Reference)

## Properties

### `name`

The tag name.

``` swift
var name:​ String
```

### `target`

The target of the reference.

``` swift
var target:​ Object?
```

## Methods

### `peel()`

``` swift
public func peel() throws -> Object?
```
