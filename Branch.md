# Branch

A named reference to a commit.

``` swift
public final class Branch:​ Reference
```

## Inheritance

[`Reference`](./Reference)

## Properties

### `commit`

A pointer to the referenced commit.

``` swift
var commit:​ Commit?
```

### `shortName`

The short name of the branch.

``` swift
var shortName:​ String
```

### `isHEAD`

Whether `HEAD` points to the branch.

``` swift
var isHEAD:​ Bool
```

### `isCheckedOut`

Whether the branch is checked out.

``` swift
var isCheckedOut:​ Bool
```

### `isRemote`

Whether the branch is a remote tracking branch.

``` swift
var isRemote:​ Bool
```

### `isLocal`

Whether the branch is local.

``` swift
var isLocal:​ Bool
```
