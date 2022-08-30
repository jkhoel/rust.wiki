# Ownership

Ownership is what makes the safety guarantees that Rust gives possible, and is also where Rust might be most alien or different then what we are used to from other languages.

There are three rules to ownership:
1. Each value has an owner. There is no value in memory that does not have a variable that owns it
2. There is only one owner of a value. Variables my never share ownership, but other variables may _borrow_ the value
3. When the **owner** goes out of scope - the value gets dropped

```rust

let s1 = String::from("abc");
let s2 = s1; // value of s1 gets moved into s2 and s1 gets dropped

println!("{}", s1); // Error: Borrowed or moved value s1


```
We might be used to s1 and s2 pointing to or creating an instance of the same value. But in Rust, since there can only be one owner, the above would mean the value of s1 is now moved to s2. And if we tried to use s1 after this point we would get a compiler error.

So what is happening here is that we are initializing s1 on the **Stack** (ordered, fixed-size, fast) as a [String with a pointer](./Strings.md#str-and-string) pointing to some allocated bytes on the **Heap** (unordered, variable size, slow) currently holding "abc" is located. The length and capacity is 3.

When we move s1's values into s2, the pointer, length and capacity all get copied from s1 and pushed as new values on the stack as part of s2. However, if we stopped here then memory safety would be non-existent; We have two variables pointing to the same memory address on the heap! So Rust instead immediately invalidates and drops s1.

> Dropping a value means: run the destructor, if there is one. Then free the heap portion immediately, and then pop the stack portion. No leaks - no danging pointers! 🥳

## Clone

In the above example; What if we actually wanted a copy of s1 - not move it. Well, we would clone it:
```rust
let s1 = String::from("abc");
let s2 = s1.clone(); // <---

println!("{}", s1); // "abc"
```

Rust reserves the term "copy" for when only stack data is being copied. As soon as there is heap data and pointer updates involved, then we use the term clone.

The above is also true for passing values into functions. Consider the below:
```rust
let s1 = String::from("abc");
do_stuff(s1);

println!("{}", s1); // Error! We moved the value of s1 into do_stuff(), so that value is now owned by s!

fn do_stuff(s: String) {
    // do stuff
}
```

We could solve this challenge by moving s1 back when we are done, like this:

```rust
let mut s1 = String::from("abc");
s1 = do_stuff(s1);

println!("{}", s1); // This would work now

fn do_stuff(s: String) -> String {
    // do stuff then return s as a tail expression
    s
}
```

... but this is usually not the pattern you want. Passing ownership of a value to a function usually means the function is going to consume that value. So luckily - there are better ways! Borrowing❤️

