---
id: 2026-12-24-1
date: 2026-12-24
day: 63
slot: core
track: rust
domain: rust
rung: rust-04
level: B
title: Structs, enums and match
est_min: 25
files_to: 26-rust
status: sent
sent_at: 2026-12-24T06:53:36Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: The Rust Programming Language, ch. 5 Using Structs
  url: https://doc.rust-lang.org/book/ch05-00-structs.html
- title: The Rust Programming Language, ch. 6 Enums and Pattern Matching
  url: https://doc.rust-lang.org/book/ch06-00-enums.html
- title: Rustlings
  url: https://github.com/rust-lang/rustlings
---
# Structs, enums and match

> Rust basics · Beginner · ~25 min · rung 4 of 10 · needs: Borrowing, references and slices (rust-03)

## Why this matters
You model domains for a living: case classes for product types, a sealed trait or a Scala 3 `enum` for sum types, pattern matching to take them apart. Rust hands you the same three tools with everything Scala generates behind your back made explicit — data sits inside the variant, behaviour sits in a separate `impl` block, and `Debug`, `Clone` and `PartialEq` are opted into one derive at a time. Get this rung right and the next one — `Option`, `Result` and `?` — reads as ordinary ADT code rather than Rust ceremony, because those two are just enums from the standard library.

## The idea
Rust builds data from two shapes. A `struct` is a product type — all its fields at once, your case class. An `enum` is a sum type — one variant at a time, your sealed trait. The rest of the lesson is the three places where Rust spells out what Scala generates: the `impl` block, the `derive` attribute, the exhaustiveness check.

### Structs: the same literal, two pieces of sugar

A struct declares named fields; you build one with a struct literal. Two shorthands matter. Where a local already carries the field's name, write it once — the *field init shorthand* (The Rust Programming Language, ch. 5.1 "Defining and Instantiating Structs"). Where one instance differs from another in a field or two, `..other` fills in the rest: Scala's `.copy(stroke = 3.0)`.

```rust
// excerpt from the lab program, step 1
let base = Style::new("default");
let thick = Style { stroke: 3.0, ..base.clone() };
let p = Px(12.5);
println!("step1  base            = {:?}", base);
println!("step1  thick           = {:?}", thick);
println!("step1  tuple struct    = {:?}  .0 = {}", p, p.0);
```

```text
step1  base            = Style { label: "default", stroke: 1.0, filled: false }
step1  thick           = Style { label: "default", stroke: 3.0, filled: false }
step1  tuple struct    = Px(12.5)  .0 = 12.5
```

`thick` took `label` and `filled` from `base` and overrode `stroke`, exactly as `.copy()` would. The `.clone()` is the part Scala never makes you write: "the struct update syntax uses `=` like an assignment; this is because it moves the data" (ch. 5.1, "Creating Instances from Other Instances with Struct Update Syntax"), so without the clone the `String` field moves out of `base` and the next line cannot print it. `Px(12.5)` is a **tuple struct**, fields positional and reached as `.0` — "Tuple structs have the added meaning the struct name provides but don't have names associated with their fields" (ch. 5.1, "Using Tuple Structs without Named Fields").

### impl blocks: `&self`, `&mut self`, `self`

Method bodies live outside the type, in an `impl` block, and the first parameter says what the method does to the receiver — last rung's borrow rules as API design:

> "We chose `&self` here for the same reason we used `&Rectangle` in the function version: We don't want to take ownership, and we just want to read the data in the struct, not write to it. If we wanted to change the instance that we've called the method on as part of what the method does, we'd use `&mut self` as the first parameter."
> — The Rust Project Developers, *The Rust Programming Language*, ch. 5.3 "Method Syntax", https://doc.rust-lang.org/book/ch05-03-method-syntax.html

```rust
// excerpt from the lab program, step 6
let mut c = Shape::Circle { r: 1.5 };
println!("step6  before scale    = {:?}  area = {:.4}", c, c.area());
c.scale(2.0);
println!("step6  after  scale    = {:?}  area = {:.4}", c, c.area());
let label = c.into_label();
println!("step6  into_label      = {:?}  (c has been moved out)", label);
```

```text
step6  before scale    = Circle { r: 1.5 }  area = 7.0686
step6  after  scale    = Circle { r: 3.0 }  area = 28.2743
step6  into_label      = "circle r=3"  (c has been moved out)
```

`area(&self)` read without taking; `scale(&mut self)` doubled the radius in place; `into_label(self)` **consumed** `c`, so any later use of `c` is `error[E0382]`. The book calls that third form rare and reserves it for a transformation after which the caller should not keep the original (ch. 5.3, "Method Syntax") — the signature with no JVM equivalent; convention names it `into_*`. A function in an `impl` block with no `self` is an **associated function**, and "Associated functions that aren't methods are often used for constructors … often called `new`, but `new` isn't a special name" (ch. 5.3, "Associated Functions"). `Style::new` and `Shape::rect` are the companion `apply` written by hand.

### Derives: opting in to what a case class gives away

A case class arrives with `toString`, `equals`, `hashCode`, `copy` and `unapply`. A Rust type arrives with none of them; you request each trait with `#[derive(...)]` (The Rust Programming Language, Appendix C, "Derivable Traits").

```rust
// excerpt from the lab program, step 2
let twin = base.clone();
println!("step2  base == twin    = {}", base == twin);
println!("step2  base == thick   = {}", base == thick);
```

```text
step2  base == twin    = true
step2  base == thick   = false
```

`==` compiles only because `PartialEq` was derived, and compares field by field like a case class `equals`; `.clone()` exists only because `Clone` was derived. Drop a derive and those lines stop compiling instead of silently falling back to reference equality — the JVM trap cannot happen here. `Debug` is what `{:?}` prints, deliberately separate from the user-facing `Display` (`{}`), which has no derive at all.

### Enums carry the data, not a wrapper around it

Rust's `enum` is your sealed-trait ADT, and the book argues it the way you would: "Rather than an enum inside a struct, we can put data directly into each enum variant" … "Each variant can have different types and amounts of associated data" (ch. 6.1 "Defining an Enum"). A variant may be unit-like, a tuple (`Circle(f64)`) or struct-like with named fields (`Circle { r: f64 }`); the named form below survives adding a field. Methods come from the same mechanism: "Just as we're able to define methods on structs using `impl`, we're also able to define methods on enums" (ch. 6.1).

```mermaid
flowchart TD
  subgraph SC["Scala 3"]
    S1["enum Shape"] --> S2["case Circle(r: Double)"]
    S1 --> S3["case Rect(w: Double, h: Double)"]
    S2 --> S4["arm: case Circle(r) then Pi * r * r"]
    S3 --> S5["arm: case Rect(w, h) then w * h"]
  end
  subgraph RS["Rust"]
    R1["enum Shape"] --> R2["Circle with field r: f64"]
    R1 --> R3["Rect with fields w: f64, h: f64"]
    R2 --> R4["arm: Shape::Circle r then PI * r * r"]
    R3 --> R5["arm: Shape::Rect w, h then w * h"]
  end
  S4 ~~~ R1
  N["Delete one arm — Scala: E029 warning, then MatchError at run time. Rust: E0004, no binary"]
  R4 --- N
  R5 --- N
```

*Figure 1: one ADT, two languages — two variants carrying their own fields, and an area function with exactly one arm per variant. Both compilers spot a missing arm; only one stops you. Source: the lab's `src/main.rs` and `Lab.scala`, after The Rust Programming Language ch. 6.1, https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html*

### `match` is exhaustive, and the compiler checks it

> "Think of a `match` expression as being like a coin-sorting machine: Coins slide down a track with variously sized holes along it, and each coin falls through the first hole it encounters that it fits into."
> — The Rust Project Developers, *The Rust Programming Language*, ch. 6.2 "The match Control Flow Construct", https://doc.rust-lang.org/book/ch06-02-match.html

Arms bind the parts of the value they match — "This is how we can extract values out of enum variants" (ch. 6.2, "Patterns That Bind to Values") — may carry a **guard**, an `if` after the pattern, and may end in a catch-all `_`. The set is checked: "Matches in Rust are *exhaustive*: We must exhaust every last possibility in order for the code to be valid." (ch. 6.2, "Matches Are Exhaustive").

```rust
// excerpt from the lab program, step 4
for s in &shapes {
    total += s.area();
    println!("step4  {:<23} area = {:>7.4}   class = {}",
             format!("{:?}", s), s.area(), classify(s));
}
```

```text
step4  Circle { r: 1.5 }       area =  7.0686   class = circle
step4  Rect { w: 3.0, h: 4.0 } area = 12.0000   class = other rectangle
step4  Circle { r: 0.5 }       area =  0.7854   class = small circle
step4  Rect { w: 2.0, h: 2.0 } area =  4.0000   class = square
```

`classify` has four arms — two guarded, one plain `Circle`, one `_` — and each row took the first it fitted: `Circle { r: 0.5 }` hit the guard `r < 1.0` and never reached the plain circle arm; `Rect { w: 2.0, h: 2.0 }` passed the `w == h` guard. Note the price of that `_`: it satisfies the checker forever, so a later `Triangle` would quietly be classified "other rectangle".

```mermaid
flowchart TD
  V["value: Rect w=2.0 h=2.0"] --> A1["arm 1 — Circle r, guard r below 1.0"]
  A1 -->|"no fit"| A2["arm 2 — Circle, any r"]
  A2 -->|"no fit"| A3["arm 3 — Rect w h, guard w equals h"]
  A3 -->|"fits, binds w=2.0 h=2.0"| O1["returns: square"]
  A3 -->|"no fit"| A4["arm 4 — underscore, catch-all"]
  A4 --> O2["returns: other rectangle"]
```

*Figure 2: the value falls through the arms in source order and stops at the first whose pattern and guard both hold — the path `Rect { w: 2.0, h: 2.0 }` took in step 4. Adapted from the coin-sorting machine in The Rust Programming Language, ch. 6.2, https://doc.rust-lang.org/book/ch06-02-match.html*

For one variant, a full `match` is noise. `if let` "lets you combine `if` and `let` into a less verbose way to handle values that match one pattern while ignoring the rest" (ch. 6.3, "Concise Control Flow with `if let`").

```rust
// excerpt from the lab program: the one-case match
fn rect_aspect(s: &Shape) -> Option<f64> {
    if let Shape::Rect { w, h } = s {
        Some(w / h)
    } else {
        None
    }
}
```

```text
step5  Circle { r: 1.5 }       aspect = none (not a Rect)
step5  Rect { w: 3.0, h: 4.0 } aspect = 0.750
step5  Circle { r: 0.5 }       aspect = none (not a Rect)
step5  Rect { w: 2.0, h: 2.0 } aspect = 1.000
```

Two shapes bound `w` and `h`; the other two fell to the `else`. **The trade-off**, in the book's words: "However, you lose the exhaustive checking `match` enforces … whether gaining conciseness is an appropriate trade-off for losing exhaustive checking." (ch. 6.3). Use `if let` where you genuinely want one case; use `match` wherever a new variant must force you back into the code.

![Areas of the four shapes, computed by Rust and by Scala](assets/2026-12-24-1-chart-1.png)

*Figure 3: the four shapes of the lab's `Vec<Shape>` and `List[Shape]`, one match arm each — the Rust run (step 4) and the Scala run (step 5) agree to four decimals. Generated from the lab output.*

## Lab
The lab answers one question: when the same four-shape ADT is written in Rust and in Scala 3, do the two compilers treat a missing match arm the same way — and what does each of the struct, `impl`, derive and `match` features actually print?

### Step 1 — scaffold the project

```bash
cargo new shapes
cd shapes
```

### Step 2 — the program

Put this in `src/main.rs`. It is standard library only, so it builds in seconds. Every step prints its intermediate values.

```rust
// file: main.rs
// shapes — structs, enums, impl blocks and exhaustive match. Standard library only.

#[derive(Debug, Clone, PartialEq)]
struct Style {
    label: String,
    stroke: f64,
    filled: bool,
}

#[derive(Debug, Clone, Copy, PartialEq)]
struct Px(f64); // tuple struct: one unnamed field, reached as .0

impl Style {
    // associated function: no self, called as Style::new — the companion `apply`
    fn new(label: &str) -> Style {
        let stroke = 1.0;
        Style { label: label.to_string(), stroke, filled: false } // shorthand on `stroke`
    }
}

#[derive(Debug, Clone, PartialEq)]
enum Shape {
    Circle { r: f64 },
    Rect { w: f64, h: f64 },
}

impl Shape {
    // associated function again: Shape::rect(3.0, 4.0)
    fn rect(w: f64, h: f64) -> Shape {
        Shape::Rect { w, h }
    }

    // &self: read the shape, do not take it
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { r } => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }

    // &mut self: write through the reference, in place
    fn scale(&mut self, k: f64) {
        match self {
            Shape::Circle { r } => *r *= k,
            Shape::Rect { w, h } => {
                *w *= k;
                *h *= k;
            }
        }
    }

    // self: consume the shape, the caller cannot use it afterwards
    fn into_label(self) -> String {
        match self {
            Shape::Circle { r } => format!("circle r={}", r),
            Shape::Rect { w, h } => format!("rect {}x{}", w, h),
        }
    }
}

// the one-case match: if let
fn rect_aspect(s: &Shape) -> Option<f64> {
    if let Shape::Rect { w, h } = s {
        Some(w / h)
    } else {
        None
    }
}

// bindings, guards and the catch-all
fn classify(s: &Shape) -> &'static str {
    match s {
        Shape::Circle { r } if *r < 1.0 => "small circle",
        Shape::Circle { .. } => "circle",
        Shape::Rect { w, h } if (w - h).abs() < 1e-9 => "square",
        _ => "other rectangle",
    }
}

fn main() {
    // Step 1 — structs: field init shorthand, update syntax, tuple struct.
    let base = Style::new("default");
    let thick = Style { stroke: 3.0, ..base.clone() };
    let p = Px(12.5);
    println!("step1  base            = {:?}", base);
    println!("step1  thick           = {:?}", thick);
    println!("step1  base after copy = {:?}", base);
    println!("step1  tuple struct    = {:?}  .0 = {}", p, p.0);

    // Step 2 — derives: Debug printed above, Clone and PartialEq here.
    let twin = base.clone();
    println!("step2  base == twin    = {}", base == twin);
    println!("step2  base == thick   = {}", base == thick);

    // Step 3 — an enum with data per variant, printed with {:?}.
    let shapes: Vec<Shape> = vec![
        Shape::Circle { r: 1.5 },
        Shape::rect(3.0, 4.0),
        Shape::Circle { r: 0.5 },
        Shape::rect(2.0, 2.0),
    ];
    println!("step3  {:?}", shapes);

    // Step 4 — area by exhaustive match, one row per shape.
    let mut total = 0.0;
    for s in &shapes {
        total += s.area();
        println!("step4  {:<23} area = {:>7.4}   class = {}",
                 format!("{:?}", s), s.area(), classify(s));
    }
    println!("step4  total area      = {:.4}", total);

    // Step 5 — if let: the Rect-only helper, asked of every shape.
    for s in &shapes {
        match rect_aspect(s) {
            Some(a) => println!("step5  {:<23} aspect = {:.3}", format!("{:?}", s), a),
            None => println!("step5  {:<23} aspect = none (not a Rect)", format!("{:?}", s)),
        }
    }

    // Step 6 — &mut self mutates in place, self consumes.
    let mut c = Shape::Circle { r: 1.5 };
    println!("step6  before scale    = {:?}  area = {:.4}", c, c.area());
    c.scale(2.0);
    println!("step6  after  scale    = {:?}  area = {:.4}", c, c.area());
    let label = c.into_label();
    println!("step6  into_label      = {:?}  (c has been moved out)", label);
}
```

### Step 3 — run it

`cargo run` — this is the real output:

```text
step1  base            = Style { label: "default", stroke: 1.0, filled: false }
step1  thick           = Style { label: "default", stroke: 3.0, filled: false }
step1  base after copy = Style { label: "default", stroke: 1.0, filled: false }
step1  tuple struct    = Px(12.5)  .0 = 12.5
step2  base == twin    = true
step2  base == thick   = false
step3  [Circle { r: 1.5 }, Rect { w: 3.0, h: 4.0 }, Circle { r: 0.5 }, Rect { w: 2.0, h: 2.0 }]
step4  Circle { r: 1.5 }       area =  7.0686   class = circle
step4  Rect { w: 3.0, h: 4.0 } area = 12.0000   class = other rectangle
step4  Circle { r: 0.5 }       area =  0.7854   class = small circle
step4  Rect { w: 2.0, h: 2.0 } area =  4.0000   class = square
step4  total area      = 23.8540
step5  Circle { r: 1.5 }       aspect = none (not a Rect)
step5  Rect { w: 3.0, h: 4.0 } aspect = 0.750
step5  Circle { r: 0.5 }       aspect = none (not a Rect)
step5  Rect { w: 2.0, h: 2.0 } aspect = 1.000
step6  before scale    = Circle { r: 1.5 }  area = 7.0686
step6  after  scale    = Circle { r: 3.0 }  area = 28.2743
step6  into_label      = "circle r=3"  (c has been moved out)
```

### Step 4 — break the match on purpose

Add a third variant and leave `area` alone. Paste this over `src/main.rs` on its own, run `cargo build`, then put the working program back:

```rust
enum Shape {
    Circle { r: f64 },
    Rect { w: f64, h: f64 },
    Triangle { b: f64, h: f64 },
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { r } => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }
}
```

The build stops. This is the real `cargo build` output, trimmed before the `help:` block that offers to insert the missing arm:

```text
error[E0004]: non-exhaustive patterns: `&Shape::Triangle { .. }` not covered
  --> src/main.rs:9:15
   |
 9 |         match self {
   |               ^^^^ pattern `&Shape::Triangle { .. }` not covered
   |
note: `Shape` defined here
  --> src/main.rs:1:6
   |
 1 | enum Shape {
   |      ^^^^^
...
 4 |     Triangle { b: f64, h: f64 },
   |     -------- not covered
   = note: the matched value is of type `&Shape`

For more information about this error, try `rustc --explain E0004`.
error: could not compile `shapes` (bin "shapes") due to 1 previous error
```

### Step 5 — the same model in Scala 3

Save this as `Lab.scala` and run `scala Lab.scala`. `kindOf` is deliberately missing its `Rect` case.

```scala
// file: Lab.scala
// The same model in Scala 3, for the line-by-line comparison.

case class Style(label: String, stroke: Double, filled: Boolean)

enum Shape:
  case Circle(r: Double)
  case Rect(w: Double, h: Double)

  def area: Double = this match
    case Shape.Circle(r)  => math.Pi * r * r
    case Shape.Rect(w, h) => w * h

def rectAspect(s: Shape): Option[Double] = s match
  case Shape.Rect(w, h) => Some(w / h)
  case _                => None

// deliberately missing the Rect case
def kindOf(s: Shape): String = s match
  case Shape.Circle(_) => "circle"

@main def lab(): Unit =
  val base = Style("default", 1.0, false)
  val thick = base.copy(stroke = 3.0)
  println(s"scala  base   = $base")
  println(s"scala  thick  = $thick")
  println(s"scala  base == base.copy() : ${base == Style("default", 1.0, false)}")
  val shapes = List(Shape.Circle(1.5), Shape.Rect(3.0, 4.0), Shape.Circle(0.5), Shape.Rect(2.0, 2.0))
  println(s"scala  $shapes")
  shapes.foreach(s => println(f"scala  ${s.toString}%-22s area = ${s.area}%7.4f  aspect = ${rectAspect(s)}"))
  try println(kindOf(Shape.Rect(2.0, 2.0)))
  catch case e: MatchError => println(s"scala  kindOf(Rect) threw MatchError at run time: ${e.getMessage}")
```

Real output of `scala Lab.scala` — the compiler warning first, on stderr, then the program's stdout:

```text
-- [E029] Pattern Match Exhaustivity Warning: Lab.scala:19:31 -------------------
19 |def kindOf(s: Shape): String = s match
   |                               ^
   |                         match may not be exhaustive.
   |
   |                         It would fail on pattern case: Shape.Rect(_, _)
   |
   | longer explanation available when compiling with `-explain`
1 warning found
scala  base   = Style(default,1.0,false)
scala  thick  = Style(default,3.0,false)
scala  base == base.copy() : true
scala  List(Circle(1.5), Rect(3.0,4.0), Circle(0.5), Rect(2.0,2.0))
scala  Circle(1.5)            area =  7.0686  aspect = None
scala  Rect(3.0,4.0)          area = 12.0000  aspect = Some(0.75)
scala  Circle(0.5)            area =  0.7854  aspect = None
scala  Rect(2.0,2.0)          area =  4.0000  aspect = Some(1.0)
scala  kindOf(Rect) threw MatchError at run time: Rect(2.0,2.0) (of class Shape$Rect)
```

### Step 6 — Rustlings

Finish with the exercises the curriculum pairs with this rung: `exercises/07_structs` (structs1, structs2, structs3) and `exercises/08_enums` (enums1, enums2, enums3) from [rust-lang/rustlings](https://github.com/rust-lang/rustlings). `structs1`–`structs3` drill the three literal forms and a method on `&self`; `enums1`–`enums3` build a variant list, attach data to variants, and finish with a `match` that must be exhaustive — the same four ideas you just ran, with the compiler as the grader.

### Reading the output

Columns: the `{:?}` rendering of the value (what `Debug` prints — field names included for a struct-like variant), `area` in square units to four decimals (bigger is not better, it is just the number the match arm computed), `class` from `classify`, and `aspect` = `w / h` where the shape is a `Rect` (`none` means the `if let` did not bind).

| line | Rust | Scala | what it proves |
|---|---|---|---|
| struct literal | `Style { label: "default", stroke: 1.0, filled: false }` | `Style(default,1.0,false)` | `#[derive(Debug)]` ≈ the case class `toString`, with field names |
| copy with one field changed | `Style { stroke: 3.0, ..base.clone() }` → `stroke: 3.0` | `base.copy(stroke = 3.0)` → `3.0` | struct update syntax is `.copy`, but it moves unless you clone |
| equality | `base == twin = true`, `base == thick = false` | `base == Style(...) : true` | derived `PartialEq` ≈ case class `equals`, field by field |
| four shapes | `[Circle { r: 1.5 }, Rect { w: 3.0, h: 4.0 }, …]` | `List(Circle(1.5), Rect(3.0,4.0), …)` | data lives in the variant in both languages |
| areas | `7.0686 / 12.0000 / 0.7854 / 4.0000` | `7.0686 / 12.0000 / 0.7854 / 4.0000` | one match arm per variant, identical results |
| one-case match | `aspect = 0.750 / none` | `aspect = Some(0.75) / None` | `if let` ≈ matching a single `case`, the rest ignored |
| missing arm | `error[E0004]` at compile time | `[E029]` warning, then `MatchError` at run time | the one real difference |

The arithmetic, traced. `Circle { r: 1.5 }`: `area = π · r² = 3.14159265 × 1.5² = 3.14159265 × 2.25 = 7.06858347…`, printed as `7.0686` by `{:>7.4}` (four decimals, right-aligned in seven columns). `Rect { w: 3.0, h: 4.0 }`: `3.0 × 4.0 = 12.0000`, and its aspect `3.0 / 4.0 = 0.750`. `Circle { r: 0.5 }`: `3.14159265 × 0.25 = 0.78539816…` → `0.7854`, and because `0.5 < 1.0` the first guarded arm caught it, so `class = small circle`. The total: `7.0686 + 12.0000 + 0.7854 + 4.0000 = 23.8540`, which is what step 4 printed. Step 6 doubles the radius, `1.5 × 2.0 = 3.0`, so the area goes `3.14159265 × 9.0 = 28.27433…` → `28.2743`, exactly four times the original — area scales with the square of a linear factor.

**Verdict on steps 1–3 (Rust run):** every case-class convenience you expect is there, but each one is named: `Debug` for printing, `Clone` for `.clone()`, `PartialEq` for `==`, `..base` for `copy`. Nothing is generated that you did not ask for, and nothing you did ask for behaves differently from Scala.

**Verdict on step 4 (missing arm, Rust):** the compiler names the uncovered pattern (`&Shape::Triangle { .. }`), points at the `match` keyword and at the variant declaration, and refuses to produce a binary. The cost of adding a variant is paid at build time, in the exact places that need editing.

**Verdict on step 5 (missing arm, Scala):** the same gap is a warning — `[E029] … match may not be exhaustive. It would fail on pattern case: Shape.Rect(_, _)` — the program links, runs, and dies on the first `Rect` with `MatchError: Rect(2.0,2.0)`. Identical analysis, different severity. (You get Rust's behaviour in Scala with `-Wconf:msg=match may not be exhaustive:e` or `-Xfatal-warnings`, which is why those flags belong in every build you own.)

### Cause → consequence

1. **Cause.** Rust models data as products (`struct`) and sums (`enum`) and gives neither any behaviour by default: methods are added in `impl` blocks, and standard behaviour such as printing, cloning and equality is requested per trait with `#[derive(...)]`.
2. **Mechanism.** Because every variant is declared in one `enum`, the compiler knows the complete set of cases. `match` is an expression over that closed set, so it can check at compile time that every case is covered, and it reports the uncovered pattern by name (E0004). `if let` is the deliberate opt-out of that check for the one-pattern case, and `_` is the permanent opt-out.
3. **Consequence.** Adding a variant turns into a finite list of compile errors, one per `match` that has to change — the refactor is driven by the build, not by tests or by production stack traces. The same change in Scala produces warnings you can ignore and a `MatchError` at run time, as step 5 shows.
4. **In practice.** Treat `_` arms in Rust the way you treat `case _ =>` in a Scala sealed-trait match: as a decision to stop being told about new cases, acceptable for genuinely open input and dangerous for your own domain model. Where you would reach for `.copy()`, reach for `..other` and remember it moves. Where you would write a companion `apply`, write an associated `new`. And put `-Xfatal-warnings` on the Scala side of your stack so both compilers fail the same build.

## Self-check
1. `Style` derives `Debug, Clone, PartialEq` but not `Copy`, while `Px` derives `Copy` too. What breaks if you drop `Clone` from `Style`, and why can `Px` have `Copy` when `Style` cannot? <details><summary>Answer</summary>Dropping `Clone` breaks two lines: `let thick = Style { stroke: 3.0, ..base.clone() };` and `let twin = base.clone();` — there is no `clone` method unless the trait is derived or implemented, so the build fails with "no method named `clone` found". It also breaks the next line, `println!("step1  base after copy …", base)`, indirectly: without the clone, `..base` moves `base`'s `String` field out and `base` is no longer usable (ch. 5.1, "Creating Instances from Other Instances with Struct Update Syntax"). `Px` can be `Copy` because all of its fields are `Copy` — a single `f64` sits on the stack with no owned heap buffer, so a bitwise duplicate is a valid second value. `Style` holds a `String`, which owns a heap allocation; duplicating it bitwise would give two owners of one buffer and a double free, so `Copy` is not allowed for it.</details>
2. You add `Triangle { b: f64, h: f64 }` to `Shape`. Which of `area`, `classify` and `rect_aspect` stop compiling, and what does that tell you about writing `_` arms? <details><summary>Answer</summary>Only `area` stops compiling — it matches `Circle` and `Rect` explicitly and has no catch-all, so the compiler reports `error[E0004]: non-exhaustive patterns: &Shape::Triangle { .. } not covered`, exactly as step 4 shows. `classify` keeps compiling because its last arm is `_ => "other rectangle"`, so a triangle is silently classified as a rectangle — a wrong answer with no diagnostic. `rect_aspect` keeps compiling too, because `if let` handles one pattern and the `else` absorbs everything else (ch. 6.3: "you lose the exhaustive checking `match` enforces"). The lesson: a `_` arm or an `if let` is a promise that new variants need no attention here. Use them on genuinely open input; in your own domain model prefer listing the variants so the next change is driven by build errors.</details>
3. `scale` takes `&mut self` and `into_label` takes `self`. Rewrite the call `let label = c.into_label();` so that `c` is still usable afterwards, and say what each of the three receiver forms costs the caller. <details><summary>Answer</summary>Clone first: `let label = c.clone().into_label();` — the clone is consumed, `c` survives (this needs `Clone` on `Shape`, which the lab derives). The alternative is to change the signature to `fn label(&self) -> String`, which borrows instead of consuming; `into_label(self)` is only worth having when the conversion should end the original value's life. The three forms, from the caller's side: `&self` costs nothing, the caller keeps the value and may call the method many times, even while other shared borrows are alive; `&mut self` requires the caller's binding to be `mut` and excludes every other borrow for the duration of the call; `self` moves the value into the method, so the caller's binding is dead afterwards and any later use is `error[E0382]: borrow of moved value`. The book calls the `self` form rare and reserves it for transformations "where you want to prevent the caller from using the original instance after the transformation" (ch. 5.3, "Method Syntax").</details>

## Sources
- [The Rust Programming Language, ch. 5 Using Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html) — The Rust Project Developers — §5.1 "Defining and Instantiating Structs": the field init shorthand, struct update syntax and its move semantics, and the definition of tuple structs (accessed 2026-12-24).
- [The Rust Programming Language, ch. 5.3 Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html) — The Rust Project Developers — the quoted passage on choosing `&self`, `&mut self` or `self`, and the definition of associated functions and the `new` convention (accessed 2026-12-24).
- [The Rust Programming Language, ch. 6.1 Defining an Enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html) — The Rust Project Developers — data placed directly in each variant, variants with different types and amounts of data, and methods on enums via `impl` (accessed 2026-12-24).
- [The Rust Programming Language, ch. 6.2 The match Control Flow Construct](https://doc.rust-lang.org/book/ch06-02-match.html) — The Rust Project Developers — the coin-sorting-machine description quoted above, patterns that bind to values, and the statement that matches are exhaustive; the basis of Figure 2 (accessed 2026-12-24).
- [The Rust Programming Language, ch. 6.3 Concise Control Flow with if let](https://doc.rust-lang.org/book/ch06-03-if-let.html) — The Rust Project Developers — the definition of `if let` and the quoted trade-off between conciseness and exhaustive checking (accessed 2026-12-24).
- [Rustlings](https://github.com/rust-lang/rustlings) — The Rust Project Developers — `exercises/07_structs` (structs1–structs3) and `exercises/08_enums` (enums1–enums3), the drill set for step 6 (accessed 2026-12-24).

## Next on this track
Next on Rust basics: **Option, Result and the ? operator** (rung 5 of 10, Beginner).
