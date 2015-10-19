# Longs

Use the Opt TeaVM implementation.

Special case `c * x` when `c` is a literal that is positive and `<= 0xffffL`, i.e., when `c & 0xffffL == c`. In that case, almost all of the `def *` code collapses away, and the implementation can be much more effective.

Special case `x <</>>/>>> c` for any constant on the right-hand-side, and force-inline the `def <<` to collapse most of the tests.

Special case `c + x` and `c - x` to force-inline the implementation.

Special case `1 + x` and `(-1) + x` to inline `inline_inc` and `inline_dec`.

Inline all bitwise methods: `unary_~`, `|`, `&`, `^` because they're trivial.

Constructing and destructing `Long`s into `hi`/`lo`:

* `i.toLong & 0xffffffffL` is equivalent to `new RuntimeLong(i, 0)`
* `i.toLong << 32` is equivalent to `new RuntimeLong(0, i)`
* `new RuntimeLong(i, 0) | new RuntimeLong(0, j)` is equivalent to `new RuntimeLong(i, j)`
* `long.toInt` is equivalent to `long.lo`
* `(long >>> 32).toInt` and `(long >> 32).toInt` are equivalent to `long.hi`