# Remote.Fetch.Configuration

``` swift
public struct Configuration
```

## Properties

### `` `default` ``

``` swift
var `default` = try! Configuration()
```

### `updateFetchHead`

Whether to write the results to FETCH\_HEAD. Defaults to on. Leave this default in order to behave like git.

``` swift
var updateFetchHead:​ Bool
```

### `prune`

``` swift
var prune:​ Bool?
```

### `tagFollowing`

``` swift
var tagFollowing:​ TagFollowing?
```

### `customHeaders`

Extra headers for this fetch operation

``` swift
var customHeaders:​ [String]
```
