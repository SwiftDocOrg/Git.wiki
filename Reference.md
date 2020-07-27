# Reference

A branch, note, or tag.

``` swift
public class Reference
```

> Seealso: \`Branch\`

> Seealso: \`Note\`

> Seealso: \`Tag\`

## Inheritance

`Equatable`

## Initializers

### `init(_:)`

``` swift
required init(_ pointer: OpaquePointer)
```

## Properties

### `pointer`

``` swift
var pointer: OpaquePointer!
```

### `managed`

``` swift
var managed: Bool
```

### `name`

The reference name.

``` swift
var name: String
```

### `owner`

The repository containing the reference.

``` swift
var owner: Repository
```

### `target`

The target of the reference.

``` swift
var target: Object.ID?
```

## Methods

### `normalize(name:format:)`

``` swift
public static func normalize(name: String, format: Format) throws -> String
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Reference, rhs: Reference) -> Bool
```
