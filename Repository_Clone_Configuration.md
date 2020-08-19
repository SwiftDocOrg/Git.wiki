# Repository.Clone.Configuration

``` swift
public struct Configuration
```

## Properties

### `` `default` ``

``` swift
var `default` = try! Configuration()
```

### `checkoutConfiguration`

``` swift
var checkoutConfiguration:​ Repository.Checkout.Configuration
```

### `fetchConfiguration`

``` swift
var fetchConfiguration:​ Remote.Fetch.Configuration
```

### `bare`

Set to zero (false) to create a standard repo, or non-zero for a bare repo

``` swift
var bare:​ Bool
```

### `local`

Whether to use a fetch or copy the object database.

``` swift
var local:​ Local
```

### `checkoutBranch`

The name of the branch to checkout. NULL means use the remote's default branch.

``` swift
var checkoutBranch:​ String?
```
