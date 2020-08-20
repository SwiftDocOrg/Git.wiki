# Repository

``` swift
public final class Repository
```

## Properties

### `commonDirectory`

The repository's working directory.

``` swift
var commonDirectory:​ URL?
```

For example, `path/to/repository/.git`.

### `workingDirectory`

The repository's working directory,
or `nil` if the repository is bare.

``` swift
var workingDirectory:​ URL?
```

For example, `path/to/repository`.

### `index`

The repository index, if any.

``` swift
var index:​ Index?
```

### `head`

The `HEAD` of the repository.

``` swift
var head:​ Head?
```

### `attributes`

``` swift
var attributes:​ Attributes
```

## Methods

### `open(at:​)`

``` swift
public class func open(at url:​ URL) throws -> Repository
```

### `create(at:​bare:​)`

``` swift
public class func create(at url:​ URL, bare:​ Bool = false) throws -> Repository
```

### `discover(at:​acrossFileSystems:​stoppingAt:​)`

``` swift
public class func discover(at url:​ URL, acrossFileSystems:​ Bool = true, stoppingAt ceilingDirectories:​ [String] = []) throws -> Repository
```

### `clone(from:​to:​configuration:​)`

``` swift
@discardableResult public static func clone(from remoteURL:​ URL, to localURL:​ URL, configuration:​ Clone.Configuration = .default) throws -> Repository
```

### `branch(named:​)`

Returns a branch by name.

``` swift
public func branch(named name:​ String) throws -> Branch?
```

### `lookup(_:​)`

Lookup an object by ID.

``` swift
public func lookup<T:​ Object>(_ id:​ Object.ID) throws -> T?
```

#### Parameters

  - id:​ - id:​ The object ID.

#### Throws

An error if no object exists for the

#### Returns

The corresponding object.

### `revision(matching:​)`

Returns the revision matching the provided specification.

``` swift
public func revision(matching specification:​ String) throws -> (Commit?, Reference?)
```

#### Parameters

  - specification:​ - specification:​ A revision specification.
  - Returns:​ - Returns:​ A tuple containing the commit and/or reference matching the specification.

### `distance(from:​to:​)`

Calculates the number of unique revisions between two commits.

``` swift
public func distance(from local:​ Commit, to upstream:​ Commit) throws -> (ahead:​ Int, behind:​ Int)
```

#### Parameters

  - local:​ - local:​ The local commit.
  - upstream:​ - upstream:​ The upstream commit.
  - Returns:​ - Returns:​ A tuple with the number of commits `ahead` and `behind`.

### `add(path:​force:​)`

``` swift
public func add(path:​ String, force:​ Bool = false) throws
```

### `add(paths:​update:​force:​disableGlobExpansion:​)`

``` swift
public func add(paths:​ [String], update:​ Bool = false, force:​ Bool = false, disableGlobExpansion:​ Bool = false) throws
```

### `commit(message:​author:​committer:​)`

``` swift
@discardableResult public func commit(message:​ String, author:​ Signature? = nil, committer:​ Signature? = nil) throws -> Commit
```

### `tag(name:​target:​force:​)`

Creates a lightweight tag.

``` swift
public func tag(name:​ String, target:​ Object, force:​ Bool = false) throws
```

### `tag(name:​target:​tagger:​message:​force:​)`

Creates an annotated tag.

``` swift
public func tag(name:​ String, target:​ Object, tagger:​ Signature? = nil, message:​ String, force:​ Bool = false) throws
```

### `tagNames()`

``` swift
public func tagNames() throws -> [String]
```

### `tagNames(matching:​)`

``` swift
public func tagNames(matching pattern:​ String) throws -> [String]
```

### `revisions(with:​)`

Returns a sequence of revisions according to the specified configuration.

``` swift
public func revisions(with configuration:​ (RevisionWalker) throws -> Void) throws -> AnySequence<Commit>
```

#### Parameters

  - configuration:​ - configuration:​ A closure whose argument can be modified to change which revisions are returned by the sequence, and the order in which they appear.

#### Throws

Any error that occured during configuration.

#### Returns

A sequence of revisions.
