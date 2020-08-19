# Object

A blob, commit, tree, or tag annotation.

``` swift
public class Object:​ Identifiable
```

> 

> 

> 

> 

## Inheritance

`Equatable`, `Hashable`, `Identifiable`

## Properties

### `id`

The object's ID.

``` swift
var id:​ ID
```

### `owner`

The repository containing the object.

``` swift
var owner:​ Repository
```

### `note`

The note attached to the object, if any.

``` swift
var note:​ Note?
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Object, rhs:​ Object) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
