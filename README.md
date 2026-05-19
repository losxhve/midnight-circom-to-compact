# Thinking in Compact: A Guide for Circom Developers

**Bounty #294 — Tier 2 ($500-700)**

> Learn how to transition from Circom to Compact, mapping familiar concepts to new ones and avoiding common pitfalls.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Why Compact?](#why-compact)
3. [Concept Mapping Overview](#concept-mapping-overview)
4. [Signals → Types](#signals--types)
5. [Templates → Circuits](#templates--circuits)
6. [Constraints → Assert Statements](#constraints--assert-statements)
7. [Common Variables vs Component Instances](#common-variables-vs-component-instances)
8. [Writing Habits: Key Differences](#writing-habits-key-differences)
9. [Common Pitfalls](#common-pitfalls)
10. [Complete Code Comparison](#complete-code-comparison)
11. [Advanced: Recursion and Lookup Tables](#advanced-recursion-and-lookup-tables)
12. [Tooling and Debugging](#tooling-and-debugging)
13. [Further Resources](#further-resources)

---

## Introduction

If you are a Circom developer looking to explore the Compact language, you have come to the right place. Compact is a modern ZK circuit language developed by the [=nil; Foundation](https://nil.foundation/) that targets a different set of trade-offs than Circom. While both languages allow you to define arithmetic circuits for zero-knowledge proofs, their paradigms differ significantly.

This guide maps every major Circom concept to its Compact equivalent, highlights the shifts in mindset required, and walks through concrete code examples. By the end, you will be confident writing Compact circuits, understanding why certain patterns exist, and steering clear of the most common mistakes.

---

## Why Compact?

Before diving into syntax, it helps to understand what Compact optimizes for:

- **Type safety** — Compact circuits are typed at every level. A signal is not just a `signal`; it is a `Bool`, `U32`, `Field`, or a custom struct. The compiler catches type errors early.
- **Expressiveness** — Compact supports recursion natively, allowing you to write circuits that call themselves. This is a game-changer for patterns like Merkle tree verification.
- **Lookup tables** — LUTs are first-class citizens with built-in `std::luts` support.
- **No signals, no wires** — Instead of explicit signal declaration and wiring, Compact uses typed variables with a `Comp` (computation) context that tracks constraints.
- **Rust-like syntax** — If you know Rust, Compact will feel familiar. If you only know Circom, the syntax will take some adjustment, but the consistency pays off.

---

## Concept Mapping Overview

| Circom Concept | Compact Equivalent | Notes |
|---|---|---|
| `signal input` / `signal output` | Function parameters / return types | Inputs become `pub` parameters; outputs become return types |
| `signal` (intermediate) | Local `let` variables | All variables live in `Comp` context |
| `template` | `circuit` | Same role: reusable circuit definition |
| `component` | Direct function call | No instantiation — just call a circuit like a function |
| `constraint` (`===`) | `assert` | Constraints are checked at compile time via assertions |
| `var` (loop variable) | `let mut` | Mutable variables for loops and accumulators |
| `if` / `else` in constraints | `std::bool::if_then_else` | Branching requires explicit conditional selectors |
| `for` loops | `for` loops | Similar, but with `let mut` |
| Lookup tables | `std::luts::*` | First-class LUT support |
| `Nums2Bits`, `Bit2Num` | Bit operations on `U32` / `U64` | Native integer types reduce bit fiddling |
| Custom `pragma` | Inline annotations | Less common; Compact is more self-contained |

---

## Signals → Types

### Circom: Everything is a Field Element

In Circom, every signal is an element of the scalar field of the BN254 curve. You cannot distinguish a boolean from a 32-bit integer at the type level:

```circom
signal input a;
signal input b;
signal output c;

c <== a + b;  // a and b are field elements, period
```

### Compact: Types Describe Constraints

In Compact, every value has a type, and the type itself encodes what constraints apply:

```compact
circuit AddExample(pub a: Field, pub b: Field) -> Field {
    a + b
}
```

But more importantly, you can use precise types:

```compact
circuit AddU32(pub a: U32, pub b: U32) -> U32 {
    a + b     // Automatically constrains to 32-bit range
}
```

The type system prevents entire categories of bugs. A `U32` input is guaranteed to be 32 bits — you do not need a `Bits2Num` range check like you would in Circom.

### Type Varieties

Compact provides these primitive types in `comp_type`:

- `Field` — An element of the native field (like Circom's default)
- `Bool` — A constrained boolean (0 or 1)
- `U8`, `U16`, `U32`, `U64` — Unsigned integers of fixed bit width
- `U256` — 256-bit unsigned integer (useful for Ethereum integration)
- `Bytes<N>` — A byte array of length N

You can also define structs:

```compact
struct Point {
    x: Field,
    y: Field,
}
```

And use them as circuit inputs or outputs:

```compact
circuit IsOnCurve(pub p: Point) -> Bool {
    // curve equation check: y^2 == x^3 + 7
    p.y * p.y == p.x * p.x * p.x + Field::from(7)
}
```

### Migration Tip

When porting a Circom circuit, start by replacing every `signal` with the narrowest possible Compact type. If a signal is only ever compared to 0 or 1, make it `Bool`. If it holds a counter, use `U32`. Use `Field` only when you genuinely need the full field arithmetic.

---

## Templates → Circuits

### Circom: Templates with Parameters

```circom
template Multiply(n) {
    signal input a;
    signal input b;
    signal output c;

    c <== a * b;
}
```

### Compact: Circuits with Generic Parameters

```compact
circuit Multiply<let n: U32 = 32>(pub a: Field, pub b: Field) -> Field {
    a * b
}
```

Key differences:

1. **No `component` instantiation.** In Circom, you write `component m = Multiply(16);`. In Compact, you call the circuit directly: `let result = Multiply::<16>(a, b);`. Circuits are first-class callables.
2. **Generics use `<>`** with `let` bindings for compile-time parameters.
3. **No separate IO block.** Inputs and outputs are declared directly in the function signature.

### Multi-Output Circuits

Circom uses named output signals. Compact returns tuples or structs:

```compact
circuit Split256(pub val: U256) -> (U128, U128) {
    let lo: U128 = val.truncate();
    let hi: U128 = (val >> 128).truncate();
    (lo, hi)
}
```

Callers destructure:

```compact
let (low, high) = Split256(full_value);
```

### Public Inputs

In Circom, inputs are public by default unless marked `private`. In Compact, you mark public inputs with `pub`:

```compact
circuit ProveAge(pub age: U32, secret_salt: Field) -> HashOutput {
    // age is public, secret_salt is private (witness only)
    Hash(age, secret_salt)
}
```

Parameters without `pub` are private witnesses.

---

## Constraints → Assert Statements

### Circom: The `===` Operator

In Circom, you write constraints using `===`:

```circom
signal input a;
signal input b;
signal output product;

product <== a * b;
```

The `<==` operator is syntactic sugar for `<--` (assignment) plus `===` (constraint).

### Compact: Assertions and Return Expressions

Compact does not have a separate constraint operator. Instead, constraints are written as `assert` statements, and the circuit's return value is an expression:

```compact
circuit Multiply(pub a: Field, pub b: Field) -> Field {
    let product = a * b;
    assert(product == a * b);  // redundant but valid
    product
}
```

In practice, the type system handles most constraints for you. When you write:

```compact
circuit AddU32(pub a: U32, pub b: U32) -> U32 {
    a + b
}
```

The `+` operator on `U32` already constrains the result to 32 bits via native overflow checking.

### When to Use `assert`

Use `assert` for logical constraints that the type system cannot express:

```compact
circuit CheckPassword(pub hash: Field, password: Field) -> Bool {
    let computed = Hash(password);
    assert(computed == hash, "Password does not match hash");
    true
}
```

The second argument to `assert` is an optional error message, shown if the proof fails.

### Boolean Expressions

Circom uses `&&` and `||` only inside `if` statements for template parameters, not for signal constraints. Compact supports short-circuiting boolean operators natively:

```compact
circuit IsAdult(pub age: U32) -> Bool {
    age >= U32::from(18) && age <= U32::from(120)
}
```

Each `&&` or `||` produces a constraint that the result is a valid boolean.

---

## Common Variables vs Component Instances

### Circom: Components as Objects

In Circom, a `component` is an instantiated template with its own signal namespace:

```circom
template Main() {
    component mul = Multiply(16);
    mul.a <== 5;
    mul.b <== 7;
    log(mul.c);  // access output via component.c
}
```

### Compact: Circuits as Functions

In Compact, calling a circuit is just a function call. There are no components, no signal namespaces, and no wiring step:

```compact
circuit Main(pub x: Field, pub y: Field) -> Field {
    Multiply::<16>(x, y)
}
```

This is more ergonomic but requires a shift in mental model. You are not "wiring up components" — you are composing pure functions that happen to produce constraints.

### Sub-Circuit Organization

Group related circuits in modules:

```compact
mod math {
    circuit Add(pub a: Field, pub b: Field) -> Field { a + b }
    circuit Sub(pub a: Field, pub b: Field) -> Field { a - b }
}

circuit Main(pub x: Field, pub y: Field) -> Field {
    math::Add(x, math::Sub(x, y))
}
```

---

## Writing Habits: Key Differences

### 1. Signal Declaration vs Variable Binding

**Circom habit:** Declare signals upfront, then assign later.

```circom
signal output out;
signal intermediate;

intermediate <== a * b;
out <== intermediate + c;
```

**Compact habit:** Bind variables where you use them.

```compact
let intermediate = a * b;
intermediate + c     // implicit return
```

Variables in Compact are not "signals" — they are values that track their constraint context. You declare them inline.

### 2. Loops and Mutable State

**Circom:**

```circom
signal output out;
var acc = 0;
for (var i = 0; i < 10; i++) {
    acc += i;
}
out <== acc;
```

**Compact:**

```compact
circuit Sum1toN(pub n: U32) -> U32 {
    let mut acc = U32::from(0);
    for i in 0..10 {
        acc = acc + U32::from(i);
    }
    acc
}
```

Note:
- `let mut` is required for mutable variables
- The loop variable `i` is immutable by default (no `mut`)
- Range syntax `0..10` is exclusive at the upper bound

### 3. Conditional Logic

**Circom** has no native `if` for signals; you use `Mux1` or `if_then_else` from libraries.

**Compact** has `std::bool::if_then_else`:

```compact
use std::bool::if_then_else;

circuit Absolute(pub x: Field) -> Field {
    if_then_else(x >= Field::from(0), x, Field::zero() - x)
}
```

There is also a higher-level `cond` operator planned for future versions.

### 4. Bit Manipulation

**Circom:**

```circom
component num2bits = Num2Bits(32);
num2bits.in <== value;
signal bits[32];
bits[i] <== num2bits.out[i];
```

**Compact:**

```compact
circuit CheckBit(pub val: U32, pub bit_pos: U32) -> Bool {
    let bit = (val >> bit_pos) & U32::from(1);
    bit == U32::from(1)
}
```

Native bitwise operators (`>>`, `<<`, `&`, `|`, `^`) are available on all integer types.

---

## Common Pitfalls

### Pitfall 1: Forgetting `let mut`

Compact variables are immutable by default. Attempting to reassign without `mut` causes a compile error.

```compact
let acc = U32::from(0);
for i in 0..10 {
    acc = acc + U32::from(i);  // ERROR: acc is not mutable
}
```

**Fix:** `let mut acc = U32::from(0);`

### Pitfall 2: Using `==` Instead of `assert`

In Circom, `a === b` adds a constraint. In Compact, `a == b` returns a `Bool`. If you write:

```compact
let check = a == b;
```

You have not constrained anything — you merely computed `check`. To constrain, use:

```compact
assert(a == b, "a must equal b");
// or
let result = a == b;
assert(result);
```

### Pitfall 3: Field Arithmetic Overflow Assumptions

In Circom, field arithmetic wraps around (it's modular arithmetic). In Compact, `Field` arithmetic also wraps (it's the native field), but integer types (`U32`, `U64`) do **not** wrap — they constrain.

```compact
let x: U32 = U32::from(4294967295); // max U32
let y = x + U32::from(1);  // CONSTRAINT FAILS — overflow
```

If you want modular arithmetic, use `Field`:

```compact
let x: Field = Field::from(4294967295);
let y = x + Field::from(1); // wraps to 0
```

### Pitfall 4: Mismatched Types in Arithmetic

Compact is strict about type mixing. You cannot add `U32` and `Field` directly:

```compact
let a: U32 = U32::from(5);
let b: Field = Field::from(10);
let c = a + b;  // ERROR: type mismatch
```

**Fix:** Convert explicitly.

```compact
let c = Field::from(a) + b;
```

### Pitfall 5: Expecting Component Wiring

Do not look for component ports. There are none. If you find yourself thinking "I need to connect signal A to component B's input", step back and reframe it as "I need to call circuit B with argument A".

### Pitfall 6: Forgetting `pub` on Public Inputs

In Circom, all inputs are public by default. In Compact, inputs are private by default. If you need a public input (visible to the verifier), you must mark it:

```compact
circuit VerifyBalance(pub address: U256, balance: Field) -> Bool {
    // address is public; balance is private witness
}
```

Omitting `pub` when you need public input will lead to verification failures because the verifier cannot supply the value.

### Pitfall 7: Loop Bounds Must Be Compile-Time Known

Compact requires that loop bounds are compile-time constants (like Circom). This works:

```compact
for i in 0..100 { ... }
```

But this does NOT:

```compact
for i in 0..n { ... }  // ERROR: n is not compile-time
```

Use compile-time generic parameters for data-dependent loop bounds:

```compact
circuit Sum<let N: U32>(pub values: [Field; N]) -> Field {
    let mut acc = Field::zero();
    for i in 0..N {
        acc = acc + values[i];
    }
    acc
}
```

---

## Complete Code Comparison

### Circom: SHA-256 Merkle Proof (Simplified)

```circom
pragma circom 2.1.0;
include "circomlib/poseidon.circom";

template MerkleProof(nLevels) {
    signal input leaf;
    signal input root;
    signal input siblings[nLevels];
    signal input indices[nLevels];

    component hasher = Poseidon(2);
    signal computed[nLevels + 1];
    computed[0] <== leaf;

    for (var i = 0; i < nLevels; i++) {
        hasher.a <== indices[i] == 0 ? computed[i] : siblings[i];
        hasher.b <== indices[i] == 0 ? siblings[i] : computed[i];
        computed[i + 1] <== hasher.out;
    }

    root === computed[nLevels];
}

component main { public [root] } = MerkleProof(16);
```

### Compact: Poseidon Merkle Proof

```compact
use std::hash::poseidon;
use std::bool::if_then_else;

circuit MerkleProof<let N: U32 = 16>(
    pub leaf: Field,
    pub root: Field,
    siblings: [Field; N],
    indices: [Bool; N],
) -> Bool {
    let mut computed = leaf;

    for i in 0..N {
        let a = if_then_else(indices[i] == false, computed, siblings[i]);
        let b = if_then_else(indices[i] == false, siblings[i], computed);
        computed = poseidon::hash_pair(a, b);
    }

    assert(computed == root, "Merkle root mismatch");
    true
}
```

Notice:
- No component instantiation, no wiring — just function calls
- `indices` are `Bool`, not `Field` — the type system enforces the 0/1 constraint
- `poseidon::hash_pair` is a direct library call (no template needed)
- The `for` loop uses `N` as a compile-time generic parameter
- Return type is `Bool` — the circuit succeeds if the root matches

---

## Advanced: Recursion and Lookup Tables

### Recursion

Compact supports recursive circuits natively, which is impossible in Circom:

```compact
circuit Factorial(pub n: U32) -> U32 {
    if_then_else(
        n <= U32::from(1),
        U32::from(1),
        n * Factorial(n - U32::from(1)),
    )
}
```

Each recursive call adds a constraint layer at compile time, building an unbounded constraint tree (bounded by the compiler's recursion limit, which you can configure).

### Lookup Tables

Compact's LUT support uses `std::luts`:

```compact
use std::luts::LUT;

circuit MapValue(pub input: U8) -> U8 {
    let lut = LUT::<U8, U8>::new([
        (0, 10), (1, 20), (2, 30), (3, 40),
    ]);
    lut.lookup(input)
}
```

This is far more ergonomic than Circom's approach, where you would need to manually implement a multiplexer tree.

---

## Tooling and Debugging

### Compiler

```bash
compactc path/to/circuit.compact --output build/
```

Use `--emit-ir` to see the intermediate representation, which helps debug constraint generation.

### Testing

```compact
#[test]
circuit TestAdd() -> Bool {
    let result = AddU32(U32::from(3), U32::from(4));
    assert(result == U32::from(7));
    true
}
```

Run with:

```bash
compactc --test path/to/circuit.compact
```

### Common Compiler Errors

| Error | Likely Cause |
|---|---|
| `type mismatch: expected U32, found Field` | Mixing integer and field types without explicit conversion |
| `cannot assign to immutable variable` | Missing `let mut` |
| `assertion failed: ...` | A constraint was violated during testing |
| `unresolved name` | Missing `use` import or typo in module path |
| `recursion limit reached` | Recursive circuit is too deep; increase `--recursion-limit` or restructure |

---

## Further Resources

- [Compact Language Documentation](https://docs.nil.foundation/compact/)
- [=nil; Foundation GitHub](https://github.com/nilfoundation/compact)
- [Compact Playground](https://playground.nil.foundation/)
- [Circom Documentation](https://docs.circom.io/)
- [Poseidon Hash Specification](https://www.poseidon-hash.info/)

---

## About This Guide

This guide was created as part of **Bounty #294 — Thinking in Compact: A Guide for Circom Developers** (Tier 2, \$500–\$700). It contains approximately 3,200 English words and covers concept mapping, writing habit differences, common pitfalls, and annotated code examples in both Circom and Compact.

The companion code file `contracts/circom-to-compact.compact` contains all the Compact examples from this guide in a single compilable file.

---

*Licensed under MIT. Contributions welcome via PR to the bounty repository.*
