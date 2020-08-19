# Repository.Clone.Local

``` swift
public enum Local
```

## Enumeration Cases

### `automatic`

``` swift
case automatic
```

  - Auto-detect (default), libgit2 will bypass the git-aware

  - transport for local paths, but use a normal fetch for

  - `file:​//` urls.

### `yes`

Bypass the git-aware transport even for a `file:​//` url.

``` swift
case yes(useHardLinks:​ Bool = true)
```

### `no`

Do no bypass the git-aware transport

``` swift
case no
```

## Properties

### `rawValue`

``` swift
var rawValue:​ git_clone_local_t
```
