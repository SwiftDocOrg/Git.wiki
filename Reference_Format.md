# Reference.Format

Normalization options for reference lookup.

``` swift
public enum Format
```

## Enumeration Cases

### `normal`

No particular normalization.

``` swift
case normal
```

### `allowOneLevel`

Control whether one-level refnames are accepted
(i.e., refnames that do not contain multiple `/`-separated components).

``` swift
case allowOneLevel
```

Those are expected to be written only using
uppercase letters and underscore (`FETCH_HEAD`, ...)

### `refspecPattern`

Interpret the provided name as a reference pattern for a refspec
(as used with remote repositories).

``` swift
case refspecPattern
```

If this option is enabled,
the name is allowed to contain a single `*` (<star>)
in place of a one full pathname component
(e.g., `foo/<star>/bar` but not `foo/bar<star>`).

### `refspecShorthand`

Interpret the name as part of a refspec in shorthand form
so the `ONELEVEL` naming rules aren't enforced
and 'master' becomes a valid name.

``` swift
case refspecShorthand
```

## Properties

### `rawValue`

``` swift
var rawValue: git_reference_format_t
```
