# Commit

A commit object.

``` swift
public final class Commit:​ Object
```

## Inheritance

[`Object`](./Object)

## Properties

### `owner`

The repository containing the commit.

``` swift
var owner:​ Repository
```

### `tree`

The tree containing the commit, if any.

``` swift
var tree:​ Tree?
```

### `parents`

The parents of the commit.

``` swift
var parents:​ [Commit]
```

### `message`

The commit message, if any.

``` swift
var message:​ String?
```

### `author`

The signature of the author.

``` swift
var author:​ Signature
```

### `committer`

The signature of the committer.

``` swift
var committer:​ Signature
```

## Methods

### `distance(to:​)`

Calculates the number of unique revisions to another commit.

``` swift
public func distance(to upstream:​ Commit) throws -> (ahead:​ Int, behind:​ Int)
```

#### Parameters

  - upstream:​ - upstream:​ The upstream commit.

#### Returns

A tuple with the number of commits `ahead` and `behind`.

### `isDescendent(of:​)`

Determines whether the commit is a descendent of another commit.

``` swift
public func isDescendent(of ancestor:​ Commit) throws -> Bool
```

#### Parameters

  - ancestor:​ - ancestor:​ The presumptive ancestor.
