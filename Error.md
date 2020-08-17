# Error

A libgit error.

``` swift
public struct Error:​ Swift.Error
```

## Inheritance

`Swift.Error`

## Properties

### `code`

The error code.

``` swift
let code:​ Int
```

Error codes correspond to `git_error_code` constants, like `GIT_ENOTFOUND`.

### `message`

The error message, if any.

``` swift
let message:​ String?
```
