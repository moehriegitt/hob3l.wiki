This will be a description of which sub-dialect of OpenSCAD this tool reads.

## Undefined Type

Type containing one value: `undef`.

## Boolean Type

Type containing two values: `true` or `false`.

## Integer Parameter

For integer parameters, integers and booleans are accepted.

## Float Parameter

For floats parameters, floats, integers, and booleans are accepted.

Possible float constants:
  * `PI` = 3.1415965...

## color(){}

```
color(c,alpha) { ... }
```

  * c: mandatory string || array || undefined
  * alpha: optional 0.0...1.0, default = 1.0

If c==undef, then R,G,B color component are not reset in its children.  The A color component is always set by this modifier.

