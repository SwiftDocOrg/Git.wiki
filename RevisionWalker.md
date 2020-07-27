# RevisionWalker

An interface for configuring which revisions are returned by
`Repository.revisions(with:)`.

``` swift
public protocol RevisionWalker
```

> Seealso: \`Repository.revisions(with:)\`

## Requirements

## pushHead()

Push the repository's `HEAD`.

``` swift
func pushHead() throws
```

## pushGlob(\_:)

Push matching references.

``` swift
func pushGlob(_ glob: String) throws
```

## pushRange(\_:)

Push a range of references.

``` swift
func pushRange(_ range: String) throws
```

## pushReference(named:)

Push a reference by name.

``` swift
func pushReference(named name: String) throws
```

## hideHead()

Hide the repository's `HEAD`.

``` swift
func hideHead() throws
```

## hideGlob(\_:)

Hide matching references.

``` swift
func hideGlob(_ glob: String) throws
```

## hideCommit(with:)

Hide a commit by ID.

``` swift
func hideCommit(with id: Commit.ID) throws
```

## hideReference(named:)

Hide a reference by name.

``` swift
func hideReference(named name: String) throws
```

## sort(with:)

Sort revisions with the provided options.

``` swift
func sort(with options: RevisionSortingOptions) throws
```

## simplifyFirstParent()

Simplify the history such that
no parents other than the first for each commit will be enqueued.

``` swift
func simplifyFirstParent() throws
```
