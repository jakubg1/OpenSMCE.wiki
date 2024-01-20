**This page may explain things that are not implemented yet and are set to be upcoming in the future versions of the engine. Implementation details may change.**

Expressions are powerful data units used in configuration files. They can convey very complex logic without bloating the configuration file definitions, but they are also tricky to master due to a complex system of limitations imposed due to their nature.

## Definition
You can define an Expression only where it's explicitly allowed by the configuration file. Always read the field description carefully for a list of contexts you can have in your expression.

**There is no expression validation built in the schema - if they return a wrong type of value, errors will happen!**

Expressions have a few flavors, depending on what kind of value they return. Currently supported return values are numbers, integers, booleans, strings and Vector2's.

Each of such fields can have either a constant (a value of an appropriate type) or an expression of a given flavor.

Since implementing new value types is against the JSON spirit, Expressions utilize strings instead, formatted in the following way:
```
"$expr{<expression>}"
```
For the sake of completeness, this syntax will be preserved throughout the entire page.

Under the hood, in config classes, the `$expr` form is stored in the form of an `Expression` class instance.

## Syntax
The syntax of an Expression is quite simple. There are no functions, `if` blocks, or `for`/`while` loops. However, with what you have, you can most likely still achieve the results you are hoping for.

You can use the following variable types:
- numbers (e.g. `0`, `5`, `-1`, `-3.5`),
- booleans (`false`, `true`),
- strings (e.g. `"hello"`, `""`). You cannot use apostrophes `'` to delimit a string - a good feature idea!
- There is also a limited support for Vector2's. You can only construct them with a `vec2` function (see below), and cannot obtain the X or Y coordinates back.

The following operators are available:
- addition (`+`), e.g. `"$expr{2+2}"` will resolve to `4`,
- subtraction (`-`), e.g. `"$expr{2-4}"` will resolve to `-2`,
- unary minus (`-`), e.g. `"$expr{-4}"` will resolve to `-4`,
- multiplication (`*`), e.g. `"$expr{2*4}"` will resolve to `8`,
- division (`/`), e.g. `"$expr{2/3}"` will resolve to `0.66666666667`,
- power (`^`), e.g. `"$expr{3^4}"` will resolve to `81`,
- modulo (`%`), e.g. `"$expr{18%5}"` will resolve to `3`,
- string concatenation (`..`), e.g. `"$expr{\"hello\" .. \"world\"}"` will resolve to `"helloworld"`,
- equal (`==`), e.g. `"$expr{2==3}"` will resolve to `false`,
- not equal (`!=`), e.g. `"$expr{2!=3}"` will resolve to `true`,
- greater than (`>`), e.g. `"$expr{2>3}"` will resolve to `false`,
- lower than (`<`), e.g. `"$expr{2<3}"` will resolve to `true`,
- greater or equal to (`>=`), e.g. `"$expr{2>=2}"` will resolve to `true`,
- lower or equal to (`<=`), e.g. `"$expr{2<=2}"` will resolve to `true`,
- logic OR (`||`), e.g. `"$expr{true||false}"` will resolve to `true`,
- logic AND (`&&`), e.g. `"$expr{true&&false}"` will resolve to `false`,
- logic NOT (`!`), e.g. `"$expr{!true}"` will resolve to `false`,
- ternary if (`?` `:`), e.g. `"$expr{false ? 2 : 3}"` will resolve to `3`.
- You can also use round brackets in order to manipulate the order of operations.

You can also use the following functions:
- `floor(n)` - rounds a number down, e.g. `"$expr{floor(2.5)}"` will resolve to `2`,
- `ceil(n)` - rounds a number up, e.g. `"$expr{ceil(2.5)}"` will resolve to `3`,
- `round(n)` - rounds to a nearest integer, e.g. `"$expr{round(2.45)}"` will resolve to `2`,
- `random()` - returns a random number in range `[0, 1)`, e.g. `"$expr{random()}"` will resolve to `0.48267382917`,
- `randomf(a, b)` - returns a random number in range `[a, b)`, including non-integer numbers, e.g. `"$expr{randomf(1, 5)}"` will resolve to `2.09681385721`,
- `vec2(x, y)` - returns a Vector2 with defined X and Y axes, e.g. `"$expr{vec2(5, 2)}"` will resolve to `(5, 2)`,
- `sin(theta)` - returns a sine of an angle (in radians), e.g. `"$expr{sin(0)}"` will resolve to `0`,
- `cos(theta)` - returns a cosine of an angle (in radians), e.g. `"$expr{cos(0)}"` will resolve to `1`,
- `tan(theta)` - returns a tangent of an angle (in radians), e.g. `"$expr{tan(0)}"` will resolve to `0`,
- `max(a, b)` - returns the bigger of two values, e.g. `"$expr{max(2, 5)}"` will resolve to `5`,
- `min(a, b)` - returns the lower of two values, e.g. `"$expr{min(2, 5)}"` will resolve to `2`,
- `clamp(a, min, max)` - returns the value of `a` clamped to the given minimum and maximum, e.g. `"$expr{clamp(5, 2, 3)}"` will resolve to `3`,
- `get(name)` - returns a value of a particular Expression Variable. Crashes the game if that variable doesn't exist.
  - **This syntax:** `"$expr{get(\"testval\")}"` **is discouraged! Use the following syntax instead:** `"$expr{[testval]}"`.
- `get(name, def)` - returns a value of a particular Expression Variable. If that variable doesn't exist, returns `def` instead.
  - **This syntax:** `"$expr{getd(\"testval\", 0)}"` **is discouraged! Use the following syntax instead:** `"$expr{[testval|0]}"`.


... To be continued ...