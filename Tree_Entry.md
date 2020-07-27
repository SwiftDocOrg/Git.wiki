# Tree.Entry

A tree entry.

``` swift
public struct Entry: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(_:)`

``` swift
init(_ pointer: OpaquePointer)
```

### `init(_:)`

``` swift
public init(_ object: Object)
```

## Properties

### `pointer`

``` swift
var pointer: OpaquePointer!
```

### `attributes`

The file attributes of a tree entry

``` swift
var attributes: Int32
```

### `name`

The filename of the tree entry.

``` swift
var name: String
```

### `object`

The object corresponding to the tree entry.

``` swift
var object: Object?
```
