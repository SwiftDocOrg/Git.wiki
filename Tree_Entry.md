# Tree.Entry

A tree entry.

``` swift
public final class Entry
```

## Inheritance

`Hashable`

## Properties

### `object`

The object corresponding to the tree entry.

``` swift
var object:​ Object?
```

### `attributes`

The file attributes of a tree entry

``` swift
var attributes:​ Int32
```

### `name`

The filename of the tree entry.

``` swift
var name:​ String
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Tree.Entry, rhs:​ Tree.Entry) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
