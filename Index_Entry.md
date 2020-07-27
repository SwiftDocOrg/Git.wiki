# Index.Entry

An entry in the index.

``` swift
public final class Entry: Equatable, Comparable, Hashable
```

## Inheritance

`Comparable`, `Equatable`, `Hashable`

## Initializers

### `init(rawValue:)`

``` swift
init(rawValue: git_index_entry)
```

## Properties

### `index`

``` swift
var index: Index?
```

### `rawValue`

``` swift
var rawValue: git_index_entry
```

### `path`

The file path of the index entry.

``` swift
var path: String
```

### `fileSize`

The size of the index entry.

``` swift
var fileSize: Int
```

### `creationTime`

The creation time of the index entry.

``` swift
var creationTime: Date
```

### `modificationTime`

The modification time of the index entry

``` swift
var modificationTime: Date
```

### `blob`

The blob object for the index entry, if any.

``` swift
var blob: Blob?
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Index.Entry, rhs: Index.Entry) -> Bool
```

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: Index.Entry, rhs: Index.Entry) -> Bool
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```
