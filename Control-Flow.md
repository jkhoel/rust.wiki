
# If

```rust
if num == 5 {
    "five"
} else if num == 4 {
    "four"
} else {
    "some other number"
};
```

- We do not need parentheses around the condition - EVERYTHING between `if` and `{` is the expression
- The condition __must__ evaluate to a boolean beacuse Rust does not like type coercion
- If is an **expression** - not a statement. Statements don't return values, but expressions do:

````rust
let msg = if num == 5 { "five"} else if num == 4 { "four"} else { "something else" };
````
- Note how the tail expression of all the conditions above return the same type!
- Note the semi-colon **after** the we have listed all the branch values and not inside them. This makes it so that branch value gets returned to `msg`. If we did not use the value of the expression, then this semi-colon could be omitted
- Rust does not have ternary if expressions, but instead we can make it into a sort of one-liner like shown above

The `return` statement only applies to function bodies, so putting a return here would return out of the current function


# Loop

Loop is an unconditional loop. It will run until we tell it not to:

```rust
'foo:loop {
    loop {
        loop {
            break 'foo;
        }
    }
}
```

In the example above, we have a bunch of loops nested within a loop labeled `foo`. Then, in the inner most loop we call the `break` statement to exit, but we want it to exit all the way out, so we add the label of the loop we want to exit to it.

This is the same thing, but with `continue`. Remember, `continue` makes us jump back to the start of the current loop - but here we again give it the label `foo` so it will in fact continue the named loop instead:

```rust
'bob:loop {
    loop {
        loop {
            continue 'bob;
        }
    }
}
```

# While

While loops have all the same behaviours as unconditional loops, except they terminate when their condition evaluates to `false`:

```rust
while dizzy() {
    // do stuff
}
```

> Remember, Rust refuses to coerce expressions to false. So in the case above `dizzy()` needs to evaluate to a `boolean`!

If we wanted to, we could recreate a while-loop like this:
```rust
loop {
    if !dizzy() { break }
    // do stuff
}
```

Meaning we could essentially recreate a Do-While like this:

```rust
loop {
    // do stuff
    if !dizzy() { break }   // while dizzy()
}
```

# For

The for loop iterates over any iterable value. `Compound` and `collection` types will typically have a few different ways to get an iterable value for them. Notice how this differs from JS where we dont need to "make" an array iterable:

```rust
for num in [7, 8, 9].iter() {
    // do stuff with num
}
```

The `iter()` method is one of the most common ways to get an iterator. `iter()` iterates over all items in a collection in order if the collection is ordered, or randomly if the collection is unordered.

> The iterator you use determines witch which items are returned and the order that they are returned in!

You can stack methods like map, filter and fold, and they will be lazily evaluated.

Like with variables, you can destructure the items it receives - binding the inside values to variables. These variables local to the body of the for loop:
```rust

let array = [(1,2), (3,4)];

for (x, y) in array.iter() {
    // do stuff with x and y
}
```

The for loop also supports ranges!
```rust

for num in 0..50 {
    // do stuff with numbers 0 up to 49
}

for num in 0..=50 {
    // do stuff with numbers 0 up to and including 50
}
```