# Error

A libgit error.

``` swift
public struct Error: Swift.Error
```

## Inheritance

`Swift.Error`

## Initializers

### `init(code:message:)`

``` swift
init<Code: FixedWidthInteger>(code: Code, message: String? = Error.lastErrorMessage)
```

## Properties

### `code`

The error code.

``` swift
let code: Int
```

Error codes correspond to `git_error_code` constants, like `GIT_ENOTFOUND`.

### `message`

The error message, if any.

``` swift
let message: String?
```

### `lastErrorMessage`

``` swift
var lastErrorMessage: String?
```
