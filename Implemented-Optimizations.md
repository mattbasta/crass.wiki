This is a mostly-complete list of optimizations that are performed when using the `.optimize()` method of a stylesheet object.

## General Optimizations

- Removal of unnecessary whitespace
- Lower-case identifiers appropriately
 - Descriptor names
 - Element names
 - Hex values
 - Pseudo selectors
 - Function names
- Sort multiselectors
- Alphabetize descriptors (keeping relative order of identical descriptors)
- `:nth-child(2n+1)` -> `:nth-child(odd)`
- Convert colors to their smallest possible representations
- #XXYYZZ -> #XYZ
- Convert most units to their smallest possible representations
- Collapse dimensional declarations where appropriate
 - `x x [ x[ x]]` -> `x`
 - `x y x y` -> `x y`
 - `x y z y` -> `x y z`
 - `x y x` -> `x y`
- Strip units from zero where appropriate
- Strip quotes from URLs when possible
- Attempt to switch quote types on URLs if smaller
- `font-weight: normal` -> `font-weight: 400` (also for `font`)
- `font-weight: bold` -> `font-weight: 700` (also for `font`)
- `none` -> `0` (when possible)
- Convert hex to color names when available and smaller
- Convert color names to hex when smaller

## Deletions

- Remove mis-matched browser-prefixed declarations for browser-prefixed blocks
- Remove duplicate simple selectors within multiple selectors (`.class, .class` -> `.class`)
- Remove duplicate simple selector rules (`.class.class` -> `.class`)

## Combinations

- Combine identical media queries
- Combine identical @keyframes blocks
- Combine keyframes within @keyframes blocks that have the same keyframe selector
- Combine identical statements (into second)

## Mostly Safe (activate with `--O1`)

To use this programmatically, call `stylesheet.optimize({o1: true})`.

- Collapse mutliselectors containing wildcard selectors into just a wildcard selector (`.class, *` -> `*`)
- Remove wildcard selector in simple selectors with other rules (`*.class` -> `.class`)