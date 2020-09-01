# Reference

A branch, note, or tag.

``` swift
public class Reference
```

> 

> 

> 

## Inheritance

`Equatable`

## Properties

### `name`

The reference name.

``` swift
var name:​ String
```

### `owner`

The repository containing the reference.

``` swift
var owner:​ Repository
```

### `target`

``` swift
var target:​ Object?
```

## Methods

### `normalize(name:​format:​)`

``` swift
public static func normalize(name:​ String, format:​ Format = .normal) throws -> String
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Reference, rhs:​ Reference) -> Bool
```
