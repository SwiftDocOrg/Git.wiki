# Object.ID

An object ID.

``` swift
public struct ID:​ Equatable, Hashable, CustomStringConvertible, ExpressibleByStringLiteral
```

## Inheritance

`CustomStringConvertible`, `Equatable`, `ExpressibleByStringLiteral`, `Hashable`

## Initializers

### `init()`

``` swift
public init()
```

### `init(_:​)`

``` swift
public init<T>(_ body:​ (UnsafeMutablePointer<git_oid>) throws -> T) rethrows
```

### `init(string:​)`

Creates an Object ID from a string.

``` swift
public init(string:​ String) throws
```

### `init(bytes:​)`

Creates an Object ID from a byte array.

``` swift
public init(bytes:​ [UInt8]) throws
```

### `init(data:​)`

Creates an Object ID from data.

``` swift
public init(data:​ Data) throws
```

### `init(stringLiteral:​)`

``` swift
public init(stringLiteral value:​ StringLiteralType)
```

## Properties

### `description`

``` swift
var description:​ String
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Object.ID, rhs:​ Object.ID) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
