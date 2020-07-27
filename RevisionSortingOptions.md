# RevisionSortingOptions

Options for the order of the sequence returned by
`Repository.revisions(with:)`.

``` swift
public struct RevisionSortingOptions: OptionSet
```

> Seealso: \`Repository.revisions(with:)\`

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: UInt32)
```

## Properties

### `rawValue`

``` swift
var rawValue: UInt32
```

### `time`

Sort the repository contents by commit time.

``` swift
var time
```

### `topological`

Sort the repository contents in topological order
(no parents before all of its children are shown).

``` swift
var topological
```

### `reverse`

Iterate through the repository contents in reverse order.

``` swift
var reverse
```
