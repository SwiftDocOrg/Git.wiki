# Repository.Index.Entry

An entry in the index.

``` swift
public final class Entry:​ Equatable, Comparable, Hashable
```

## Inheritance

`Comparable`, `Equatable`, `Hashable`

## Properties

### `path`

The file path of the index entry.

``` swift
var path:​ String
```

### `fileSize`

The size of the index entry.

``` swift
var fileSize:​ Int
```

### `creationTime`

The creation time of the index entry.

``` swift
var creationTime:​ Date
```

### `modificationTime`

The modification time of the index entry

``` swift
var modificationTime:​ Date
```

### `blob`

The blob object for the index entry, if any.

``` swift
var blob:​ Blob?
```

### `isConflict`

``` swift
var isConflict:​ Bool
```

### `stage`

``` swift
var stage:​ Stage
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Repository.Index.Entry, rhs:​ Repository.Index.Entry) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ Repository.Index.Entry, rhs:​ Repository.Index.Entry) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
