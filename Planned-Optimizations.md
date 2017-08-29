## General Optimizations

- Reorder the components of simple selectors
- Basic collapsing of `:not(:nth-child(...))`
 - `:not(:nth-child(even))` -> `:nth-child(odd)`
 - `:not(:nth-child(odd))` -> `:nth-child(even)`
- `:nth-child(1)` -> `:first-child`

## Combinations

- Combine adjacent statements where one statement contains a subset of the other's declarations and the subset statement's total string length is greater than the length of the other statement's selector's string length
 - `x{a:b;c:d long}y{c:d long}` -> `x{a:b}x,y{c:d long}`
 - `x{c:d long}y{a:b;c:d long}` -> `x,y{c:d long}y{a;b}`
- Combine adjacent statements containing an intersection of declarations where the intersection's string length is greater than the length of the two statements' selectors' string length plus one
 - `x{a:b;c:d long value} y{e:f;c:d long value}` -> `x{a:b}y{e:f}x,y{c:d long value}`

## Deletions

- Remove "all" media type

## Unsafe (optional; activate with `--O2`)

- Remove `only` prefix from media queries
- Combine near media blocks when possible
 - `@media X{a{}b{}c{}}@media Y{d{}e{}f{}}@media X{d{}e{}f{}}` -> `@media X{a{}b{}c{}d{}e{}f{}}@media Y{d{}e{}f{}}`
- Combine adjacent descriptors into shorthand when possible
 - Cannot be done when descriptors are duplicated for compatibility
 - Unsafe because it may cause issues with overrides
- Remove obsolete descriptors
 - Will result in dropped support for old browsers
 - Allow choice of browser support
- Combine statements with identical selectors across the whole sheet
 - May cause issues if CSS relies on order rather than specificity
