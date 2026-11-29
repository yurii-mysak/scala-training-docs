---
id: 2026-11-29-1
date: 2026-11-29
day: 45
slot: core
track: rust
domain: rust
rung: rust-03
level: B
title: Borrowing, references and slices
est_min: 20
files_to: 26-rust
status: sent
sent_at: 2026-11-29T06:54:03Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: The Rust Programming Language, ch. 4.2 References and Borrowing
  url: https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html
- title: The Rust Programming Language, ch. 4.3 The Slice Type
  url: https://doc.rust-lang.org/book/ch04-03-slices.html
- title: 'Rust by Example: Borrowing'
  url: https://doc.rust-lang.org/rust-by-example/scope/borrow.html
---
# Borrowing, references and slices

> Rust basics · Beginner · ~20 min · rung 3 of 10 · needs: Ownership and moves (rust-02)

## Why this matters
You already pass references around all day on the JVM — every Scala object reference is one. What you do not get there is a compiler that knows which alias is allowed to write and when; you buy that property by convention, with immutable case classes, `synchronized`, `AtomicReference` and an actor's single-threaded mailbox. Rust's borrow rules make the same discipline mechanical and check it before the program runs, and the same rule turns `&str` and `&[T]` into zero-copy views over a buffer you do not own.

## The idea
Ownership, from the previous rung: every value has one owning variable, assigning or passing it *moves* it, and when the owner leaves scope the value is dropped — `Drop` runs, the buffer is freed. But a function that only reads a `String` should not have to take it and hand it back. The escape hatch is a reference.

> "A reference is like a pointer in that it’s an address we can follow to access the data stored at that address; that data is owned by some other variable."
> — The Rust Project Developers, *The Rust Programming Language*, ch. 4.2 "References and Borrowing", https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html

The `&` sigil creates one: "These ampersands represent references, and they allow you to refer to some value without taking ownership of it." … "We call the action of creating a reference *borrowing*." (ch. 4.2, "References and Borrowing"). The owner keeps the value and the duty to drop it.

### A shared reference reads, and the owner survives

`&T` is a **shared reference** (the book calls it immutable): any number may exist at once, none may write, and none drops the value when it goes out of scope.

```rust
// excerpt from the lab program, step 1
fn calculate_length(s: &String) -> usize {
    s.len()
}

let s1 = String::from("hello");
let n = calculate_length(&s1);
println!("step1  len={}  owner still usable: {:?}", n, s1);
```

```text
step1  len=5  owner still usable: "hello"
```

`calculate_length` read five bytes of a value it never owned, and the next line still prints `s1`; under move semantics the call would have consumed `s1` and that line would not compile.

### One mutable reference, and nothing else alongside it

`&mut T` is an **exclusive reference**: through it you may write, and while it lives nothing else may touch the value. The book is categorical — "Mutable references have one big restriction: If you have a mutable reference to a value, you can have no other references to that value." (ch. 4.2, "Mutable References"). Two `&mut` borrows at once are rejected as E0499; mixing a `&mut` with a shared one is rejected as E0502:

```rust
let mut s = String::from("hello");
let r1 = &s;
let r2 = &s;
let r3 = &mut s;
println!("{}, {}, and {}", r1, r2, r3);
```

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
  immutable borrow occurs here
  mutable borrow occurs here
  immutable borrow later used here
```

That block is the message and the three labels the book prints for this code (ch. 4.2, "Mutable References"); `cargo build` reproduces it. The payoff, from the same section: "The benefit of having this restriction is that Rust can prevent data races at compile time." The book's *data race* needs three things at once: two or more pointers reaching the same data, at least one of them writing, and no synchronisation (ch. 4.2, "Mutable References"). The borrow rule makes the first two unrepresentable instead of adding a lock — the conditions you dodge on the JVM with immutability or one actor owning the writes, here at no runtime cost.

> "At any given time, you can have *either* one mutable reference *or* any number of immutable references."
> "References must always be valid."
> — The Rust Project Developers, *The Rust Programming Language*, ch. 4.2 "References and Borrowing", "The Rules of References", https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html

### A borrow ends at its last use, not at the closing brace

The rule would be crippling if a borrow lasted to the end of its block. It does not: "Note that a reference’s scope starts from where it is introduced and continues through the last time that reference is used." (ch. 4.2, "Mutable References"). The Rust community calls this **non-lexical lifetimes** (NLL); the book describes the behaviour without using that name. So this compiles, though `r1`, `r2` and `r3` are all names in one block:

```rust
// excerpt from the lab program, step 3
let mut s3 = String::from("hello");
let r1 = &s3;
let r2 = &s3;
println!("step3  shared r1={:?} r2={:?}  <- last use of r1 and r2", r1, r2);
let r3 = &mut s3;
r3.push('!');
println!("step3  exclusive r3={:?}  owner len={}", r3, r3.len());
```

```text
step3  shared r1="hello" r2="hello"  <- last use of r1 and r2
step3  exclusive r3="hello!"  owner len=6
```

The shared borrows die on the first `println!`, so the exclusive borrow may start on the next line; it grows the string from 5 bytes to 6. The book reads its own version the same way (ch. 4.2, "Mutable References"). Move any read of `r1` below `r3` and this becomes the E0502 case above. Rust by Example says it from the other side in "Scoping rules › Borrowing": the owner cannot be moved or destroyed while a borrow is outstanding.

```mermaid
gantt
    title Who may touch s3, and when
    dateFormat HH:mm
    axisFormat %M
    section owner
    s3 owns the buffer :done, own, 00:00, 00:10
    section shared borrows
    r1 shared borrow :active, r1, 00:01, 00:04
    r2 shared borrow :active, r2, 00:02, 00:04
    section exclusive borrow
    mut borrow here is E0502 :crit, bad, 00:03, 00:04
    r3 exclusive borrow :active, r3, 00:05, 00:09
```

*Figure 1: step 3's borrow timeline; the axis is statement order, not wall-clock. The shared borrows overlap each other freely and end at their last use, the exclusive borrow may only start after that, and the red bar marks where a `&mut` would overlap a shared borrow and be rejected as E0502. Source: The Rust Programming Language, ch. 4.2 "References and Borrowing".*

### A reference may never outlive its value

The second rule kills use-after-free: "In Rust, by contrast, the compiler guarantees that references will never be dangling references:" (ch. 4.2, "Dangling References"). A **dangling reference** is an address pointing at memory whose value has been freed. Build a `String` inside a function and return `&s`: the owner is dropped at the closing brace, the returned address survives. The compiler refuses with `error[E0106]: missing lifetime specifier` — "this function's return type contains a borrowed value, but there is no value" / "for it to be borrowed from". No annotation rescues it; return the `String` and move ownership out.

### Slices: a borrowed view into someone else's buffer

A **slice** is a reference to part of a collection rather than to all of it.

> "A *string slice* is a reference to a contiguous sequence of the elements of a `String`, and it looks like this:"
> — The Rust Project Developers, *The Rust Programming Language*, ch. 4.3 "The Slice Type", "String Slices", https://doc.rust-lang.org/book/ch04-03-slices.html

Its type is `&str` (ch. 4.3, "String Slices": "The type that signifies “string slice” is written as `&str`:"); the array form is `&[T]`, and of `&a[1..3]` the book notes "This slice has the type `&[i32]`." (ch. 4.3, "Other Slices"). A slice is a pointer to its first element plus a length, borrowing the buffer it points into.

```rust
// excerpt from the lab program, step 4
let owned = String::from("borrow checker wins");
let w = first_word(&owned);
let nums = vec![1, 2, 3, 4, 5];
let part = &nums[1..4];
println!("step4  first_word={:?} covers bytes 0..{}", w, w.len());
println!("step4  nums={:?} &nums[1..4]={:?} len={}", nums, part, part.len());
```

```text
step4  first_word="borrow" covers bytes 0..6
step4  nums=[1, 2, 3, 4, 5] &nums[1..4]=[2, 3, 4] len=3
```

Nothing was copied: `w` is six bytes of `owned`'s buffer, `part` three `i32`s of the `Vec`'s, both still owned elsewhere — the view-versus-owner split you know from a `ByteString` slice in Akka, except the compiler refuses to let the buffer be freed or grown while a view is alive.

```mermaid
flowchart TD
  subgraph OWN["owned - String, the owner"]
    A1["ptr to byte 0"]
    A2["len = 19"]
    A3["capacity = 19"]
  end
  subgraph BUF["heap buffer, 19 bytes"]
    B0["bytes 0..6 borrow"]
    B1["byte 6 space"]
    B2["bytes 7..14 checker"]
    B3["byte 14 space"]
    B4["bytes 15..19 wins"]
  end
  subgraph SL["second - &str, a borrowed view"]
    C1["ptr to byte 7"]
    C2["len = 7"]
  end
  A1 --> B0
  B0 --> B1 --> B2 --> B3 --> B4
  C1 --> B2
```

*Figure 2: the owner holds ptr, len and capacity for the whole 19-byte buffer; the slice `second` holds a ptr to byte 7 and len 7 into that same buffer — the offsets step 4 printed. Adapted from The Rust Programming Language, ch. 4.3 "The Slice Type", https://doc.rust-lang.org/book/ch04-03-slices.html*

That two-field shape shows up in `size_of`, which the lab prints in step 5:

![Handle widths in bytes](assets/2026-11-29-1-chart-1.png)

*Figure 3: `&String` is a thin pointer of 8 bytes; `&str` and `&[i32]` are 16 — pointer plus length, the fat pointer that makes a slice a bounded view. `String` is 24, carrying a capacity too. Generated from the lab output, step 5.*

String literals are already slices: of `let s = "Hello, world!"` the book says "The type of `s` here is `&str`: It’s a slice pointing to that specific point of the binary." and "This is also why string literals are immutable; `&str` is an immutable reference." (ch. 4.3, "String Literals as Slices"). That data lives in the binary for the whole run, so a literal's lifetime is `'static`, its full type `&'static str`. Hence take `&str`, not `&String`: "Defining a function to take a string slice instead of a reference to a `String` makes our API more general and useful without losing any functionality:" (ch. 4.3, "String Slices as Parameters"). One signature then accepts a literal, a whole `String` via `&s[..]`, or any sub-slice. The chapter summary: "The concepts of ownership, borrowing, and slices ensure memory safety in Rust programs at compile time."

## Lab
The lab answers one question: which combinations of borrows does the compiler actually accept, and what does a slice cost compared with the value it views?

### Step 1 — scaffold the project

```bash
cargo new borrow_lab
cd borrow_lab
```

### Step 2 — the program

Put this in `src/main.rs`. It takes a shared borrow, a mutable borrow, the interleaving of step 3, slices of a `String` and of a `Vec`, and the widths of each handle. Standard library only, no crates.

```rust
// file: main.rs
use std::mem::size_of;

fn calculate_length(s: &String) -> usize {
    s.len()
}

fn change(s: &mut String) {
    s.push_str(", world");
}

fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    for (i, &b) in bytes.iter().enumerate() {
        if b == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    // Step 1 — a shared borrow reads without taking ownership.
    let s1 = String::from("hello");
    let n = calculate_length(&s1);
    println!("step1  len={}  owner still usable: {:?}", n, s1);

    // Step 2 — one mutable borrow writes through the reference.
    let mut s2 = String::from("hello");
    println!("step2  before: len={} value={:?}", s2.len(), s2);
    change(&mut s2);
    println!("step2  after:  len={} value={:?}", s2.len(), s2);

    // Step 3 — borrow timeline: two shared borrows, then one exclusive borrow.
    let mut s3 = String::from("hello");
    let r1 = &s3;
    let r2 = &s3;
    println!("step3  shared r1={:?} r2={:?}  <- last use of r1 and r2", r1, r2);
    let r3 = &mut s3;
    r3.push('!');
    println!("step3  exclusive r3={:?}  owner len={}", r3, r3.len());

    // Step 4 — slices are borrowed views.
    let owned = String::from("borrow checker wins");
    let w = first_word(&owned);
    println!("step4  owned={:?} total_len={}", owned, owned.len());
    println!("step4  first_word={:?} covers bytes 0..{}", w, w.len());
    let base = owned.as_ptr() as usize;
    let second = &owned[7..14];
    println!("step4  slice {:?} offset={} len={}", w, w.as_ptr() as usize - base, w.len());
    println!("step4  slice {:?} offset={} len={}", second,
             second.as_ptr() as usize - base, second.len());
    let lit: &'static str = "borrow checker wins";
    println!("step4  literal first_word={:?} type=&'static str", first_word(lit));
    let nums = vec![1, 2, 3, 4, 5];
    let part = &nums[1..4];
    println!("step4  nums={:?} &nums[1..4]={:?} len={}", nums, part, part.len());

    // Step 5 — how wide is each handle, in bytes?
    println!("step5  String={}  &String={}  &str={}  &[i32]={}",
             size_of::<String>(), size_of::<&String>(),
             size_of::<&str>(), size_of::<&[i32]>());
}
```

### Step 3 — run it

`cargo run` (the output below is the real run):

```text
step1  len=5  owner still usable: "hello"
step2  before: len=5 value="hello"
step2  after:  len=12 value="hello, world"
step3  shared r1="hello" r2="hello"  <- last use of r1 and r2
step3  exclusive r3="hello!"  owner len=6
step4  owned="borrow checker wins" total_len=19
step4  first_word="borrow" covers bytes 0..6
step4  slice "borrow" offset=0 len=6
step4  slice "checker" offset=7 len=7
step4  literal first_word="borrow" type=&'static str
step4  nums=[1, 2, 3, 4, 5] &nums[1..4]=[2, 3, 4] len=3
step5  String=24  &String=8  &str=16  &[i32]=16
```

### Step 4 — break it on purpose

Now add two mutable borrows of the same `String`. Do **not** put this in `main.rs` next to the working code — paste it into `main.rs` on its own, build, then revert:

```rust
let mut s = String::from("hello");
let r1 = &mut s;
let r2 = &mut s;
println!("{}, {}", r1, r2);
```

The build fails. The message and the three labels below are what the book prints for this code (ch. 4.2, "Mutable References"); `cargo build` on your machine reproduces them:

```text
error[E0499]: cannot borrow `s` as mutable more than once at a time
  first mutable borrow occurs here
  second mutable borrow occurs here
  first borrow later used here
```

### Reading the output

Every line is one observable fact; there is no aggregate to compute. The columns that matter are `len` (bytes, not characters), `offset` (bytes from the start of the owner's buffer) and the `size_of` row (bytes of the handle itself, not of the data). Smaller `size_of` means a cheaper thing to pass; a larger one is not worse if it buys you bounds.

| line | what it reports | reading |
|---|---|---|
| `step1 len=5 … "hello"` | shared borrow read the length, owner printed afterwards | `&T` does not consume |
| `step2 before=5 → after=12` | write through `&mut String` | one exclusive borrow may mutate |
| `step3 r1="hello" r2="hello"` | two shared borrows alive together | any number of `&T` is fine |
| `step3 r3="hello!" len=6` | `&mut` taken after their last use | NLL lets the borrow end early |
| `step4 "borrow" offset=0 len=6` | slice at the front of the buffer | view, nothing copied |
| `step4 "checker" offset=7 len=7` | slice in the middle of the buffer | views can start anywhere |
| `step4 &nums[1..4]=[2, 3, 4] len=3` | `&[i32]` over a `Vec` | same rule for any collection |
| `step5 24 / 8 / 16 / 16` | widths of the handles | a slice is a fat pointer |

The arithmetic, traced. `owned` is `"borrow checker wins"`: `borrow` is bytes 0,1,2,3,4,5 — six ASCII bytes — a space at byte 6, then `checker` at bytes 7..13, a space at 14, `wins` at 15..18, so `total_len = 6 + 1 + 7 + 1 + 4 = 19`, which is what step 4 printed. `first_word` scans until the first `b' '`, finds it at `i = 6`, and returns `&s[0..6]`, hence `offset=0 len=6`. The second slice `&owned[7..14]` is a half-open range: `14 − 7 = 7` bytes, `offset=7 len=7`, matching the printed line. Step 2 is the same kind of sum: `"hello"` is 5 bytes, `", world"` is 7, and `5 + 7 = 12`.

**Verdict on the run:** every borrow the rules allow — many `&T`, or one `&mut T` after the shared ones are last used — compiled and ran, and the slices are offsets and lengths into buffers that other variables still own. Step 5 shows the price: `&String` is 8 bytes (one pointer), `&str` and `&[i32]` are 16 (pointer + length), and the `String` owner itself is 24 (pointer + length + capacity).

**Verdict on the failure:** the only combination the compiler rejected is the one that would make a data race or a use-after-free expressible. E0499 is reported at compile time, with the three labels pointing at the first borrow, the second borrow, and the later use that keeps the first one alive — no test run, no race detector, no flaky reproduction.

### Cause → consequence

1. **Cause.** A function that only reads a value should not have to own it, so Rust lets you pass `&T` — access without ownership, the owner keeps the drop responsibility.
2. **Mechanism.** To keep that safe the borrow checker enforces two rules: either one `&mut T` or any number of `&T` at one time, and no reference outliving its value. A borrow's span runs from where it is introduced to its last use, so ordinary sequential code is not punished for naming things early.
3. **Consequence.** The two preconditions of a data race — concurrent access where at least one side writes — become unrepresentable, and use-after-free is a compile error (E0499, E0502, E0106) rather than a production incident. Slices fall out of the same rule: a `&str` or `&[T]` is a pointer plus a length into a buffer someone else owns, so sub-string and sub-array work is zero-copy and still bounds-safe.
4. **In practice.** This is the aliasing discipline you enforce by hand on the JVM — immutable case classes, `synchronized`, `AtomicReference`, one actor owning its mutable state — promoted to a type rule the compiler checks for free. When you reach for `&str` instead of `&String`, you are making the same choice as taking a view over a `ByteString` instead of copying it into a new `Array[Byte]`; the difference is that Rust will not let the underlying buffer be grown or freed while your view is alive, which is exactly the bug class a shared mutable `Array` in an Akka message gives you.

## Self-check
1. In step 3, `r1`, `r2` and `r3` are all declared in the same block and `r3` is a `&mut` borrow of the value `r1` and `r2` already borrowed. Why does the compiler accept this, and what single edit would turn it into E0502? <details><summary>Answer</summary>Because a borrow's scope ends at its *last use*, not at the end of the block (ch. 4.2, "Mutable References"): `r1` and `r2` are last used in the `println!` on the line before `r3` is created, so by the time the `&mut` is taken no shared borrow is alive. The community name for this is non-lexical lifetimes. The edit that breaks it: move any use of `r1` or `r2` to *after* `r3` is created — for example printing `r1` at the end — which extends the shared borrows across the exclusive one and produces `error[E0502]: cannot borrow \`s3\` as mutable because it is also borrowed as immutable`.</details>
2. `first_word` could have been written `fn first_word(s: &String) -> &str`. What does taking `&str` buy, and which call sites stop working if you keep `&String`? <details><summary>Answer</summary>With `&str` the function accepts a string literal directly (a literal is already a `&'static str`), a whole `String` written as `&s[..]` or `&s` by deref coercion, and any sub-slice such as `&owned[7..14]` — the book's reason for preferring it is that "Defining a function to take a string slice instead of a reference to a `String` makes our API more general and useful without losing any functionality" (ch. 4.3, "String Slices as Parameters"). Keeping `&String` costs you the literal and the sub-slice call sites: `first_word("borrow checker wins")` and `first_word(&owned[7..14])` no longer compile, because a `&str` is not a `&String` and there is no coercion in that direction. The lab's step 4 exercises exactly those two call sites.</details>
3. A function that builds a `String` locally and returns `&s` is rejected with `error[E0106]: missing lifetime specifier`. Why can no lifetime annotation rescue it, and what is the fix? <details><summary>Answer</summary>Because the annotation would be a claim about something that does not exist. The compiler's own wording is "this function's return type contains a borrowed value, but there is no value" / "for it to be borrowed from" (ch. 4.2, "Dangling References"): the local `String` is dropped at the closing brace and its heap buffer is freed, so the returned address would point at freed memory — a dangling reference, which the second rule of references ("References must always be valid") forbids. A lifetime annotation only relates the output's validity to an input's; with no input to borrow from, there is nothing to relate it to. The fix is to stop borrowing and move: return `String` by value, handing ownership to the caller.</details>

## Sources
- [The Rust Programming Language, ch. 4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) — The Rust Project Developers — the definition of a reference and of borrowing, the one-mutable-or-many-shared restriction and its data-race rationale, the "last time that reference is used" scope rule behind non-lexical lifetimes, the two Rules of References, and the E0499 / E0502 / E0106 messages and labels quoted above (accessed 2026-11-29).
- [The Rust Programming Language, ch. 4.3 The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html) — The Rust Project Developers — the definition of a string slice, the `&str` and `&[i32]` types, string literals as `&str` pointing into the binary and therefore immutable, the argument for taking `&str` rather than `&String` as a parameter, the figure of owner and slice redrawn as Figure 2, and the chapter summary on compile-time memory safety (accessed 2026-11-29).
- [Rust by Example: Borrowing](https://doc.rust-lang.org/rust-by-example/scope/borrow.html) — The Rust Project Developers — section "Scoping rules › Borrowing", the complementary statement that the owner cannot be moved or destroyed while a borrow is outstanding (accessed 2026-11-29).

## Next on this track
Next on Rust basics: **Structs, enums and match** (rung 4 of 10, Beginner).
