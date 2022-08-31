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

... but this is usually not the pattern you want. Passing ownership of a value to a function usually means the function is going to consume that value. So luckily - there are better ways! 

# Borrowing

Let us refactor the above to take a reference to a type (s1) instead:

```rust
let s1 = String::from("abc");
do_stuff(s1);

println!("{}", s1); // "abc"

fn do_stuff(s: &String) {
    // do stuff
}
```

The ampersand before the type indicates a **reference to a type**. This means s1 retains ownership of the value as a reference (a new pointer to s1 is pushed onto the stack) gets moved into the function. At the end of the function this reference goes out of scope and gets dropped - ending our borrowing. After the function call, we can use s1 like normal since the value never moved.

> Rust automatically handles the creation and destruction of pointers for the most parts by using a concept called Lifetimes. Lifetimes can be summed up as a rule that says "References must always be valid", which means the compiler will not let you create a reference that outlives the data. You can never point to null!

If we have a closer look at the example above, we can see that **references default to immutable** and this is true even if the value being referenced is mutable!

However, if we make a _mutable reference_ to a _mutable value_ then we can use the reference to change the value as well. Note the slightly special syntax for this:

```rust

let mut s1 = String::from("abc");
do_stuff(&mut s1);

println!("{}", s1); // "Hi, abc"

fn do_stuff(s: &mut String) {
    s.insert_str(0, "Hi, ");
}
```

Notice how we did not have to dereference the mutable reference in order to alter `s`. The dot operator for a method or a field auto-dereferences down to the actual value! So at least when dealing with the dot operator - we dont have to worry about whether something is a value or a reference or even a reference of a reference.

If we wanted to dereference `s` manually, then we can do so by putting an asterisk immediately before the reference - similar how you use pointers in C or C++. So we could write our do_stuff() function like this instead:

```rust
fn do_stuff(s: &mut String) {
    (*s).insert_str(0, "Hi, ");
    
    // Or if we wanted to replace the entire value for example, we would leave the above line as s.insert_str(); and add:
    *s = String::from("I am a replacement value");
}
```

> Rust has a special rule to keep us safe: <br />"At any given time you can have either exactly one mutable reference or any number of immutable references. This rule applies across all threads."

## Summary

```rust
// If we have a variable x
let x = foo;

//... then &x creates an immutable reference to the value of x; We can borrow the value and use it, but not alter it ...
do_stuff(&x);

// ... and &mut x creates a mutable reference to that variable's value; We borrow the value AND we can alter it
do_stuff(&mut x);
```

We can also go the other way:

```rust
fn do_stuff(x: &mut i32) {
    *x // x is a mutable reference to a value, so dereferencing it will reference a mutable i32
};

// or

fn do_stuff(x: &i32) {
    *x // x is a immutable reference to a value, so dereferencing it will reference an immutable i32
};

```

This all also applies to types, so we could do this for example:

```rust
    // The function "add" that takes *references* to two integer arguments, dereferences them and adds them together, and returns the result.
    println!("1 + 2 = {}, even via references", add(&1, &2));

    fn add(a: &i32, b: &i32) -> i32 {
        *a + *b
    }
```
