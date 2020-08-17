# Repository.Head

The repository `HEAD` reference.

``` swift
public enum Head
```

## Inheritance

`Equatable`

## Enumeration Cases

### `attached`

``` swift
case attached(:​ Branch)
```

### `detached`

``` swift
case detached(:​ Commit)
```

## Properties

### `attached`

``` swift
var attached:​ Bool
```

### `detached`

``` swift
var detached:​ Bool
```

### `branch`

``` swift
var branch:​ Branch?
```

### `commit`

``` swift
var commit:​ Commit?
```
