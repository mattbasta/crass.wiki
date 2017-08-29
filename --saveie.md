The `--saveie` option preserves hacks for Internet Explorer that would otherwise be unuseful for modern browsers.

# Hacks

## Double Hash IDs

```css
##foo {}
```

## Star hacks, slash nine hacks, slash zero hacks

```css
.foo {
  *width: 100px;
  width: 100px\9;
  width: 100px\0;
}
```

## Star HTML hacks

```css
* html .foo {}
```

## Underscore prefixed declarations

```css
.foo {
  _color: red;
}
```