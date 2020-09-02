# Signature

An action signature (e.g. for committers, taggers, etc).

``` swift
public struct Signature
```

## Inheritance

`Codable`, `CustomStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(name:​email:​time:​timeZone:​)`

Creates a signature with the specified name, email, time, and time zone.

``` swift
public init(name:​ String, email:​ String, time:​ Date = Date(), timeZone:​ TimeZone = TimeZone.current) throws
```

#### Parameters

  - name:​ The name of the signer.
  - email:​ The email of the signer.
  - time:​ The time at which the action occurred.
  - timeZone:​ The time's corresponding time zone.

### `init(from:​)`

``` swift
public init(from decoder:​ Decoder) throws
```

## Properties

### `name`

The name of the signer.

``` swift
var name:​ String
```

### `email`

The email of the signer.

``` swift
var email:​ String
```

### `time`

The time at which the action occurred.

``` swift
var time:​ Date
```

### `timeZone`

The time's corresponding time zone.

``` swift
var timeZone:​ TimeZone?
```

### `description`

``` swift
var description:​ String
```

## Methods

### `` `default`(for:​) ``

``` swift
public static func `default`(for repository:​ Repository) throws -> Signature
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Signature, rhs:​ Signature) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```

### `encode(to:​)`

``` swift
public func encode(to encoder:​ Encoder) throws
```
