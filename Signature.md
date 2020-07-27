# Signature

An action signature (e.g. for committers, taggers, etc).

``` swift
public class Signature
```

## Inheritance

`Equatable`, `Hashable`

## Initializers

### `init(rawValue:)`

``` swift
init(rawValue: git_signature)
```

### `init(name:email:time:timeZone:)`

Creates a signature with the specified name, email, time, and time zone.

``` swift
public convenience init(name: String, email: String, time: Date = Date(), timeZone: TimeZone = TimeZone.current) throws
```

#### Parameters

  - name: - name: The name of the signer.
  - email: - email: The email of the signer.
  - time: - time: The time at which the action occurred.
  - timeZone: - timeZone: The time's corresponding time zone.

## Properties

### `rawValue`

``` swift
var rawValue: git_signature
```

### `managed`

``` swift
var managed: Bool
```

### `name`

The name of the signer.

``` swift
var name: String
```

### `email`

The email of the signer.

``` swift
var email: String
```

### `time`

The time at which the action occurred.

``` swift
var time: Date
```

### `timeZone`

The time's corresponding time zone.

``` swift
var timeZone: TimeZone?
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Signature, rhs: Signature) -> Bool
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```
