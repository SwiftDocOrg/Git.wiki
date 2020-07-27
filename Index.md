# Index

A repository index.

``` swift
public final class Index
```

## Initializers

### `init(_:)`

``` swift
init(_ pointer: OpaquePointer)
```

## Properties

### `pointer`

``` swift
var pointer: OpaquePointer!
```

### `managed`

``` swift
var managed: Bool
```

### `owner`

The repository for the index.

``` swift
var owner: Repository
```

### `path`

The file path to the repository index file.

``` swift
var path: String!
```

### `version`

The index on-disk version.

``` swift
var version: Int
```

Valid return values are 2, 3, or 4.
If 3 is returned, an index with version 2 may be written instead,
if the extension data in version 3 is not necessary.

### `entries`

Returns a sequence of entries in the index.

``` swift
var entries: AnySequence<Entry>
```

## Methods

### `reload(force:)`

Update the contents of an existing index object in memory
by reading from disk.

``` swift
public func reload(force: Bool) throws
```

> Important: If there are changes on disk, unwritten in-memory changes are discarded.

#### Parameters

  - force: - force: If true, this performs a "hard" read that discards in-memory changes and always reloads the on-disk index data. If there is no on-disk version, the index will be cleared. If false, this does a "soft" read that reloads the index data from disk only if it has changed since the last time it was loaded. Purely in-memory index data will be untouched.
