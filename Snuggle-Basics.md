## Expressions
Snuggle code is built out of **expressions**, which are pieces of code which *evaluate* to some **value**. For example, the expression `5` evaluates to the value 5, and the expression `3 * 4 + 2` evaluates to the value 14. 

Expressions can be either atomic or composite. `5` is an atomic expression, since it's not made up of smaller parts, but `2 + 3` is a composite expression, because it is made of two smaller expressions - `2` and `3`, combined together with a `+` operator in between.

## Values and Types
Every **value** has a **type**. A type can be thought of as a category of values. Like expressions, there are atomic types, for example:
- `bool` is a type representing booleans. It only has two values, `true` and `false`.
- `i32` is a type representing signed, 32-bit integers. It can hold any whole number from -2^31 to 2^31 - 1, inclusive.

There are also compound types, like:
- `(i32, bool)`, which is a *tuple* containing two values inside it; the values are of types `i32` and `bool` respectively.
- `i32 -> bool`, representing a *function* that accepts an `i32` and returns a `bool`.

If you've used a statically typed programming language before, these should not be too surprising.

## Expression syntax
What are all the different kinds of expressions?

### Atomics
- An integer, like `4` or `2`. Numbers of this form have type `IntLiteral`, which only exists at compile time, and has ""infinite"" precision. You cannot create a variable of type `IntLiteral`.
- A decimal, like `4.5` or `3.0`. Numbers of this form have type `FloatLiteral`, which also only exists at compile time, and also has ""infinite"" precision.
- Qualified numbers, like `4i32`, `2u16`, `3f32`, or `4.7f64`. These are simply the numeric literal followed by one of the 10 built in numeric types, `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `f32`, and `f64`. The number in these types represents the number of bits used. An `i` means a signed integer, a `u` means an unsigned integer, and an `f` means a floating-point (or decimal) number.
- `true` or `false`. These are of type `bool`, and they are the only possible values of type `bool`.
- A string literal, like `"hello world"`. This has type `str`, which refers to a string, which is essentially just a piece of text.
- `;` or `()`. These expressions have a special type, known as "unit", and the *type* is notated as `()`. It is a tuple with no types inside. The type `()` has only one value, hence the name.

### Variable declarations
A typical variable declaration is of the form `var <some name>: <some type> = <some expression>`. It creates a variable in the current scope with the given name. For example:
- `var a: i32 = 3i32`. This creates a variable called `a`, with type `i32`, and sets its value to `3` (as an i32).
- `var b: bool = true`. This creates a variable called `b`, with type `bool`, and sets its value to `true`.

Certain information can be inferred from context. For example, the above could be written differently:
- `var a: i32 = 3`. In this case, Snuggle can figure out that the `3`, which would normally be type `IntLiteral`, should be an `i32`.
- `var a = 3i32`. Here, Snuggle can figure out that `a`'s type should be `i32`, since it knows the right side expression has type `i32`.
- `var b = true`. Similarly, since Snuggle knows that the right side is of type bool, it can know that `b` should have type bool as well.

Notably, you *cannot* say `var a = 3`. `3` has type `IntLiteral`, which means `a` should have type `IntLiteral` - but IntLiteral is not a type that exists at runtime. How many bits should it take up? Is it signed or unsigned? Since no information is given here that can tell us what specific type this is, Snuggle rejects it. Some other languages, including Java and Rust, would assume `i32` in this case, but Snuggle currently does not make such an assumption.

Also notably, it is not possible in Snuggle to declare a variable without initializing it like you can in some other languages. A declaration must always have an `=` sign and provide the variable a starting value.

Example: 
```
var x: i32 = 10
var y: i32 = 15
var z = x + y
```

We haven't covered + yet, but `i32 + i32` is, as you might expect, another `i32`. Since the right side `x + y` is an `i32`, Snuggle knows that `z` should be of type `i32`.

### Assignments
Very straightforwardly, a basic assignment looks like `<some variable name> = <some expression>`. The type of the expression must match the type of the variable. Once an assignment expression finishes, the value stored in the variable will have been set to the value the expression evaluated to.

Example: 
```
var x: f64 = 1.5 //x is *declared*, and given the starting value of 1.5f64
x = 2.4 //Once this assignment is evaluated, x is now 2.4f64.
```

### Method calls
Method calls are a very key concept in Snuggle and other languages. Every *type* has a set of *methods* on it. Methods are essentially blocks of code, which can be *called* in order to run the code inside.

A simple method call expression is of the form: `<some expression>.<some name>(<some expressions, separated by commas>)`.

The first expression, before the `.`, is known as the "receiver". The expressions inside the parentheses are known as the "arguments". When encountering this expression, Snuggle will find the *type* of the receiver, then look up what methods exist for that type. It will look for a method that works with what you've told it, taking into account the *name of the method* that you specified as well as the *types of the arguments*. Here's a simple example.

```
var x: i32 = 10
var y: i32 = x.add(15)
```

Here, we create `x` to be of type `i32`. Then, we create `y` and set it to the result of a method call.

The *receiver* is `x`, and we know the type of `x` is `i32`. So we'll start looking for methods on `i32`, with the name "add", and which are okay with getting a number as the argument. As it turns out, there is exactly one such method, and what it does is... of course, add the two numbers. `y` will have the value `25i32` once it's created.

### Operators

Once you understand method calls, operators follow almost instantly. Operators are *literally just method calls*, only written differently. For example, `a.add(b)` can also be written as `a + b`. `a - b` is actually just `a.sub(b)`. It would get really annoying to write method calls like this all the time, so these operators are shorthand for it. Here's the list of all operators with corresponding method-call forms:

| Binary Operator | Method call     | General Purpose          |
| --------------- | --------------- | ------------------------ |
| `a + b`         | `a.add(b)`      | Addition                 |
| `a - b`         | `a.sub(b)`      | Subtraction              |
| `a * b`         | `a.mul(b)`      | Multiplication           |
| `a / b`         | `a.div(b)`      | Division                 |
| `a % b`         | `a.rem(b)`      | Remainder                |
| `a ** b`        | `a.pow(b)`      | Exponentiation           |
| `a & b`         | `a.band(b)`     | Bitwise AND operation    |
| `a \| b`         | `a.bor(b)`      | Bitwise OR operation     |
| `a ^ b`         | `a.bxor(b)`     | Bitwise XOR operation    |
| `a >> b`        | `a.shr(b)`      | Bit shift right          |
| `a << b`        | `a.shl(b)`      | Bit shift left           |
| `a == b`        | `a.eq(b)`       | Equality check           |
| `a != b`        | `a.eq(b).not()` | Not-equality check       |
| `a > b`         | `a.gt(b)`       | Greater than             |
| `a < b`         | `a.lt(b)`       | Less than                |
| `a >= b`        | `a.ge(b)`       | Greater than or equal to |
| `a <= b`        | `a.le(b)`       | Less than or equal to    |

| Unary Operator  | Method call     | General Purpose          |
| --------------- | --------------- | ------------------------ |
| `-a`            | `a.neg()`       | Negation                 |
| `!a`            | `a.not()`       | Inverting booleans       |
| `~a`            | `a.bnot()`      | Bitwise NOT operation    |
| `#a`            | `a.size()`      | Size of a collection     |
| `*a`            | `a.get()`       | Unwrapping something     |

| Special Operator | Method call     | General Purpose            |
| ---------------- | --------------- | -------------------------- |
| `a()`            | `a.invoke()`    | Calling a function         |
| `a(b, c)`        | `a.invoke(b, c)`| Calling with arguments     |
| `a[]`            | `a.get()`       | Unwrapping (weird version) |
| `a[b, c]`        | `a.get(b, c)`   | Getting with arguments     |

### TODO: Rest of the expressions

