## General Optimizations

- `::after` to `:after`, `::before` to `:before`
- Reorder the components of simple selectors
- Convert hex to color names when available and smaller
- Convert color names to hex when smaller
- Sort adjacent groups of statements by specificity (most specific last)
- Basic collapsing of `:not(:nth-child(...))`
 - `:not(:nth-child(even))` -> `:nth-child(odd)`
 - `:not(:nth-child(odd))` -> `:nth-child(even)`

## Combinations

- Combine adjacent media blocks that have identical queries
- Combine identical statements (into second)
- Combine adjacent statements where one statement contains a subset of the other's declarations and the subset statement's total string length is greater than the length of the other statement's selector's string length
 - `x{a:b;c:d long}y{c:d long}` -> `x{a:b}x,y{c:d long}`
 - `x{c:d long}y{a:b;c:d long}` -> `x,y{c:d long}y{a;b}`
- Combine adjacent statements containing an intersection of declarations where the intersection's string length is greater than the length of the two statements' selectors' string length plus one
 - `x{a:b;c:d long value} y{e:f;c:d long value}` -> `x{a:b}y{e:f}x,y{c:d long value}`
- Combine identical or overridden media query expressions

## Deletions

- Remove "all" media type

## Mostly Safe (optional; activate with `--O1`)

- If an element's `max-width` is statically smaller than its `width`, change the `width` to match the `max-width`. (also for other length properties with min/max)
- Combine near statements with identical selectors
- Combine four border declarations into a shorthand declaration and one-offs
 - `border-left:none;border-right:none;border-top:1px solid #fff;border-bottom:none;` -> `border:none;border-top:1px solid #fff`
 - `border:10px 0;border-bottom:5px;border-left:4px solid #ddd;` -> `border:10px 0 5px;border-left:4px solid #ddd`
 - Shorthand must come before one-offs.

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

## Speculative Optimizations

- Shorten IE filter declarations when possible
 - `progid:DXImageTransform.Microsoft.Alpha` -> `alpha`
 - `progid:DXImageTransform.Microsoft.Chroma` -> `chroma`
- Spaces between @blocks and parentheses
 - `@media (` -> `@media(`
- Spaces between closing parentheses and next token
 - `url(...) foo` -> `url(...)foo`
 - Not compatible with all browsers