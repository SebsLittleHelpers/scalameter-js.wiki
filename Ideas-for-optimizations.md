# Warm up

Constant-fold `a +[string] b`.

# Longs

Use the Opt TeaVM implementation.

Special case `c * x` when `c` is a literal that is positive and `<= 0xffffL`, i.e., when `c & 0xffffL == c`. In that case, almost all of the `def *` code collapses away, and the implementation can be much more effective.
Note: [here](https://github.com/scala-js/scala-js/blob/43aedf33b2e77684a7c35f17091a48362a73bd2f/tools/shared/src/main/scala/org/scalajs/core/tools/optimizer/OptimizerCore.scala#L1585-L1603) you can find existing examples of calling a method of `RuntimeLong` on a primitive `Long`.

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