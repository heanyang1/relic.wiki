Relic supports a subset of Scheme with several differences:
- There are no boolean type. In most cases, `nil` stands for false and everything else stand for true.
- There are two types of numbers: 64-bit integers and 64-bit floating point numbers.
- Relic only has a `define-syntax-rule` special form to define macros.

There are [a list of supported special forms](https://heanyang1.github.io/relic/relic/symbol/enum.SpecialForm.html#variants) and [a list of supported symbols](https://heanyang1.github.io/relic/relic/symbol/enum.Symbol.html#variants) with some explanation.

You can find some example programs at [the `examples` directory](https://github.com/heanyang1/relic/tree/main/examples).