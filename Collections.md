This section holds notes on some of the collections in the standard library for Rust.

# `Vec<T>`

Vector is a generic collection that holds a bunch of one type, and is usefull where you would
use `lists` or `arrays` in other languages:

```rust
let mut v: Vec<i32> = Vec::new();   // notice how we specify the type of objects we are going to store


// Vectors come with most of the "tools" we know from other languages:
v.push(2);
v.push(4);
v.push(6);

let x = v.pop() // x is 6

// ... and since Vectors store objects of a known size next to each other in memory - we can index into it!
println!("{}", v[1]); // prints "4"
```

The above method of declaring a vector is a little bit verbose if we know all the values of the vector up front. There
is a macro called `vec!` that makes creating vectors from literal values much more ergonomic:

````rust
let mut v = vec![2, 4, 6];
````

Vectors give you a lot of great low-level control over their behavior, and they have a ton of methods to do just about
anything you could possibly want: insert, remove, split, splice, sort, repeat, binary search and more.

# `HashMap<K, V>`

HashMap is a generic collection where we specify a type for the `key` and a type for the `value`.  You access the values
by key, so this would be similar to `objects` or `dictionaries` in other languages.

> The whoe point of a hash-map is to be able to insert, look up and remove values by key in constant time

```rust
let mut h: HashMap<u8, bool> = HashMap::new();

h.insert(5, true);
h.insert(6, false);

let have_five = h.remove(&5).unwrap();  // Notice that remove function returns an Option enum

```

HashMaps also has methods for getting references to values and iterating through keys, values, or keys AND values -
either as immutable or mutable references.
