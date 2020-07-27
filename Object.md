# Object

A blob, commit, tree, or tag annotation.

``` swift
public class Object
```

> Seealso: \`Blob\`

> Seealso: \`Commit\`

> Seealso: \`Tree\`

> Seealso: \`Tag.Revision\`

## Inheritance

`Equatable`, `Hashable`

## Initializers

### `init(_:)`

``` swift
required init(_ pointer: OpaquePointer)
```

## Properties

### `type`

``` swift
var type: git_object_t
```

### `pointer`

``` swift
var pointer: OpaquePointer!
```

### `managed`

``` swift
var managed: Bool
```

### `id`

The object's ID.

``` swift
var id: ID
```

### `owner`

The repository containing the object.

``` swift
var owner: Repository
```

### `note`

The note attached to the object, if any.

``` swift
var note: Note?
```

## Methods

### `type(of:)`

``` swift
class func type(of pointer: OpaquePointer) -> Object.Type?
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Object, rhs: Object) -> Bool
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```
