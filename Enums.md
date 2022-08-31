
Enums are kind of like algebraic data types.

You could always have a named variant with no data, and that would make an enum look pretty much like they do in C:

```rust

enum Color {
    Red, Green, Blue,
}

let color = Color::Red;
```

However, the real power of a Rust enum comes from associating data and methods with the variants. And as such we start
to diverge from enums as we might know them from other languages:

```rust
enum DispenserItem {
    Empty,
    Ammo(u8),
    Things(String, i32),
    Place {x: i32, y: i32},
}
```

A variant can have `no data`, a `single type` of data, `a tuple` of data or an `anonymous struct` of data. If we create
an enum, then the value can be any one of these variants - but only one at the time:

```rust
use DispenserItem::*;

let item = Empty;
// or...
let item = Ammo(15);
// or...
let item = Things("hat".to_string(), 7);
// or...
let item = Place(x: 13, y: 25);
```

We can even implement functions and methods for an enum:
```rust
impl DispenserItem{
    fn display(&self) { 
        // do something
    }
}
```

# Enums with Generics

`Option` is a generic enum in the standard library that we use all the time. The Option enum represents when something
is either absent or present; You either have _Some_ value wrapped in some variant - or you have _None_:

```rust
enum Option<T> {
    Some(T),
    None,
}
```
> If we are trying to react for a null/nil value like in other languages, we probably want to use an Option in Rust

Because enums can represent all kinds of data, we need to use patterns to examine them:

```rust
// If we want to check for a single variant; use the `if let` expression.
// if-let takes a pattern that will match one of the variants. If the pattern matches, then the condition is true and
// the variables inside the pattern are created for the scope of the if-let block. if not, the condition is false:

if let Some(x) = my_variable {
    println!("value is {}", x); // x is created for the scope
}

// However, if we want to handle all variants at once, then we want to use the `match` expression:

match my_variable {
    Some(x) => {
        println!("value is {}", x);
    },
    None => {
        println!("no value");
    },
}

// Match expressions require you to write a branch arm for every possible outcome. However, a single underscore by
// itself is a pattern that matches anything and can be used for a default or catch-all branch:

match my_variable {
    _ => {
        println!("Who cares, right?");
    }
}

// We will often see blocks of code as expressions for each branch arm, but any expression would do - including things 
// like function calls and bare values:

let x = match my_variable {
    Some(x) => x.squared() + 1,
    None => 42,
};

// => Either all branch arms need to return nothing - or all branch arms need to return the same type!
```

Remember that if we actually use the return value of an expression ending in curly-braces - like match, if let, if or a
nested block, then we have to put a semi-colon after the closing bracket (like we do in the last example above).

# More on the Option and Result enums

We wrote the definition of **Option** in one of the examples above. Option is used whenever something _might be absent_.
So here is how we would create a None variant of an Option:

```rust
let mut x: Option<i32> = None; 

// Notice how we specified the type that Some() will wrap inside the angle brackets. If we use use Opation with a
// concrete type, then the compiler will infer the type. So most of the time we could just do the declaration without 
// the type annotation:

let mut x = None;
x = Some(5);

// There is also a nifty helper method that returns true if x is the some variant:
x.is_some(); // true here
x.is_none(); // false, x is declared

// Option implements the IntoIterator trait, so we can treat it similar to a vector of 0 or 1 items. We could put it 
// in a for-loop:

for i in x {
    println!({}, i); // prints 5
}
```

The Result enum is used whenever something might have a useful result, or might have an error:

```rust
#[must_use] 
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```
Notice that the type wrapped by Ok and Err are both generic, but independent of each other.

The `#[must_use]` annotation makes it a compiler warning to silently drop a result. We must do _something_ with it.
Rust strongly encourages us to look at all the possible errors and make a conscious choice what to do with each one.

This code would cause an error `unused std::result::Result that must be used`:

```rust
use std::fs::File;

fn main() {
    File::open("foo");
}
```

We dont use Result in any way. We can fix this by calling the `.unwrap()` method on the result:

```rust
use std::fs::File;

fn main() {
    let res = File::open("foo");
    let f = res.unwrap();  
    
    // If the result of .unwrap() is Ok() then we get the File struct. If the result is Err()  then the program crashes
                                    
}
```

We might want to handle this a little bit more gracefully. We can use the `.expect()` method to write some more
informative message providing some context should an error occur:

```rust
use std::fs::File;

fn main() {
    let res = File::open("foo");
    let f = res.expect("Could not open file");

    // If the error occurs, the app crashes - outputting the string in .expect() in the process 
}
```

Just like Option, we have helper methods that return booleans for Result as well:
```rust
use std::fs::File;

fn main() {
    let res = File::open("foo");
    if res.is_ok() {
        let f = res.unwrap();   // We have already checked that res is OK, so unwrap() will never crash
    } else if res.is_err() {
        // do something else
    }
}
```

We could also do full pattern-matching if we wanted to be super verbose:

```rust
use std::fs::File;

fn main() {
    let res = File::open("foo");
    
    match res {
        Ok(f) => { /* do something */ },
        Err(e) => { /* do something else */ },
    }
}
```
