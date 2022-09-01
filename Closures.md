---
title: "Closures"
output:
  pdf_docuent:
    path: ./Closures.pdf
---

A `closure` is an anonymous function that can borrow or capture some data from the scope it is nested in. The syntax is
a parameter list between two pipes, without type annotations, followed by a block. This creates an anonymous function called a closure that you can call later.

> The types of the arguments and the return value are all inferred from how you use the arguments and what you return

```rust
let add = |x, y| { x + y};

add(1, 2); // returns 3
```

Closures will borrow a reference to values in the enclosing scope, so we can actually leave the parameters list emtpy:

```rust
let s = "abc".to_string();
let f = || { println!("{}", s)};

f(); // prints "abc" since the println! macro only wants a reference anyway

```

The above is great if the closure never outlives the variable it is referencing. So lets say we were doing
multi-threading for example, then the the compiler would not let us send this over to another thread because that thread
might live longer then this thread.

Luckily, we can force the closure to move any variables it uses into itself and take ownership of them. Here, s is now owned by the closure and it will live until the closure itself goes out of scope and gets dropped:

```rust
let f = || move { println!("{}", s)};
```

## Functional Programming

Closures can be compared to callback functions in certain other languages. Here, we call `.iter()` on a vectore to get
an iterator so that we can use a bunch of methods that use closures:

```rust
let mut v = vec![2, 4, 6];

v.iter()
    .map(|x| x * 3)
    .filter(|x| *x > 10)
    .fold(0, |acc, x| acc + x);     // fold is pretty much like a reducer in JS
```
