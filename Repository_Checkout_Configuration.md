# Repository.Checkout.Configuration

``` swift
public struct Configuration
```

## Properties

### `` `default` ``

``` swift
var `default` = try! Configuration()
```

### `disableFilters`

Don't apply filters like CRLF conversion

``` swift
var disableFilters:​ Bool
```

### `directoryMode`

Default is 0755

``` swift
var directoryMode:​ Int
```

### `fileMode`

Default is 0644 or 0755 as dictated by blob

``` swift
var fileMode:​ Int
```

### `strategy`

Default will be a safe checkout

``` swift
var strategy:​ Strategy?
```

### `allowConflicts`

makes SAFE mode apply safe file updates even if there are conflicts (instead of cancelling the checkout).

``` swift
var allowConflicts:​ Bool
```

### `conflictResolution`

``` swift
var conflictResolution:​ ConflictResolution?
```

### `removeUntracked`

means remove untracked files (i.e. not in target, baseline, or index, and not ignored) from the working dir.

``` swift
var removeUntracked:​ Bool
```

### `removeIgnored`

means remove ignored files (that are also untracked) from the working directory as well.

``` swift
var removeIgnored:​ Bool
```

### `updateOnly`

means to only update the content of files that already exist. Files will not be created nor deleted. This just skips applying adds, deletes, and typechanges.

``` swift
var updateOnly:​ Bool
```

### `updateIndex`

\!prevents checkout from writing the updated files' information to the index.

``` swift
var updateIndex:​ Bool
```

### `refreshIndex`

checkout will reload the index and git attributes from disk before any operations.
Set to false to disable.

``` swift
var refreshIndex:​ Bool
```

### `overwriteIgnored`

\!prevents ignored files from being overwritten. Normally, files that are ignored in the working directory are not considered "precious" and may be overwritten if the checkout target contains that file.

``` swift
var overwriteIgnored:​ Bool
```

### `removeExisting`

\!prevents checkout from removing files or folders that fold to the same name on case insensitive filesystems. This can cause files to retain their existing names and write through existing symbolic links.

``` swift
var removeExisting:​ Bool
```
