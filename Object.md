# Object

A blob, commit, tree, or tag annotation.

``` swift
public class Object
```

> 

> 

> 

> 

## Inheritance

`Equatable`, `Hashable`

## Properties

### `owner`

The repository containing the object.

``` swift
var owner:​ Repository
```

### `id`

The object's ID.

``` swift
var id:​ ID
```

### `note`

The note attached to the object, if any.

``` swift
var note:​ Note?
```

## Methods

### `addNote(_:​author:​committer:​force:​)`

``` swift
@discardableResult public func addNote(_ message:​ String, author:​ Signature? = nil, committer:​ Signature? = nil, force:​ Bool = false) throws -> Note?
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Object, rhs:​ Object) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
